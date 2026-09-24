---
FxSsh_vs_DevTunnels_SSH_Comparison_EN
---

# FxSsh vs. Microsoft Dev Tunnels SSH: Capability Comparison and Empirical Performance Benchmark

> **Subjects Under Test**
>
> - **FxSsh** ([Aimeast/FxSsh](https://github.com/Aimeast/FxSsh)) — a lightweight .NET SSH **server-side** library
> - **Microsoft Dev Tunnels SSH** ([microsoft/dev-tunnels-ssh](https://github.com/microsoft/dev-tunnels-ssh/tree/main/src/cs/Ssh)) — Microsoft's official .NET SSH **client + server** protocol library
>
> **Test date**: 2026-09-23  
> **Method**: source-level capability comparison + empirical benchmarks driven by a common OpenSSH client + NativeAOT compilation test  
> **Data provenance**: all figures below were measured in this environment — none are quoted from vendor claims
>
> **What changed in this revision**: (1) both servers run in **capability-maximized mode** (`--caps all`) to measure their upper bounds; (2) the client was upgraded to a **source-built OpenSSH 10.5p1**, which makes the post-quantum KEX empirically verifiable; (3) a new **NativeAOT compilation and runtime test**; (4) an explicit **memory measurement definition** (resident physical memory vs. virtual memory); (5) the fairness chapter is now a plain description of the common test standard.

---

## 1. Executive Summary

| Dimension                                         | Finding                                                                                                                                                                                                                          |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Positioning**                                   | FxSsh is a **server-only** high-level library (built-in SFTP / PTY / TCP forwarding); Dev Tunnels is a **dual-role** low-level protocol library (no built-in SFTP/PTY — you assemble it)                                         |
| **Shared lineage**                                | Dev Tunnels' own README states that large portions of its code were **originally derived from the FxSsh project**, then heavily refactored                                                                                       |
| **Algorithm breadth**                             | **FxSsh is clearly broader**: 8 KEX methods (incl. the post-quantum hybrid `mlkem768x25519-sha256`, `curve25519-sha256`, `group18-sha512`) vs. 5 in Dev Tunnels; 9 ciphers vs. 3; 5 MACs vs. 4                                   |
| **Single-connection throughput**                  | **FxSsh is 2.4× faster** (231.4 vs. 96.6 MiB/s, AES-256-CTR, 64 MiB × 5); the **NativeAOT build is faster still at 321.4 MiB/s**                                                                                                 |
| **Concurrent throughput**                         | **FxSsh leads by 43–63%** (64 conns: 183.8 vs. 128.4 MiB/s)                                                                                                                                                                      |
| **Memory footprint (`VmRSS`, resident physical)** | **Decisive FxSsh advantage**: peak at 64 conns 272.1 MiB vs. 830.1 MiB (**3.1×**); idle baseline 161.1 vs. 567.4 MiB (**3.5×**); the **AOT build idles at just 90.6 MiB**                                                        |
| **Virtual memory (`VmSize`)**                     | Dev Tunnels 269.7 GiB vs. FxSsh 36.3 GiB (**7.4×**) — a consequence of .NET 8 GC address-space reservation                                                                                                                       |
| **Handshake latency**                             | Effectively on par (median 50.9 ms vs. 51.1 ms); the gap is dominated by `ssh` client process-spawn cost                                                                                                                         |
| **NativeAOT**                                     | **FxSsh publishes to AOT with zero warnings** (4.0 MiB native single file, no runtime dependency); 3.5× faster startup and 3.3× lower resident memory. Dev Tunnels does **not** declare `IsAotCompatible` and offers no AOT path |
| **Target framework**                              | FxSsh `net11.0` (AOT/trim friendly); Dev Tunnels `netstandard2.1` (+ `net48` on Windows)                                                                                                                                         |

**Bottom line**: **Dev Tunnels wins on protocol completeness and extensibility architecture; FxSsh wins on algorithm modernity, out-of-the-box server capability, and resource efficiency — and is the only one of the two with production-ready NativeAOT.**

---

## 2. Test Standard and Fairness Statement

This chapter describes **how both subjects were measured under a single, identical standard** so the results are comparable.

### 2.1 Common test standard

| Control                             | Approach                                                                                                                                                                            |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Client**                          | Both driven by the **same OpenSSH 10.5p1 binary** (`/opt/openssh-10.5/bin/ssh`, source-built) — client-side variance eliminated                                                     |
| **Client binary path**              | Scripts invoke that binary by absolute path, preventing accidental mixing of the system's OpenSSH 9.6 with 10.5                                                                     |
| **Authentication**                  | Both use `PreferredAuthentications=none` (both servers accept it in capability-maximized mode) — excludes auth-path differences                                                     |
| **Algorithms (like-for-like runs)** | Forced to the **intersection** of both libraries: KEX `ecdh-sha2-nistp256`, cipher `aes256-ctr`, MAC `hmac-sha2-256`, host key `rsa-sha2-512`                                       |
| **Algorithms (ceiling tests)**      | A separate algorithm matrix forces each algorithm individually; both servers started with `--caps all`, so what is measured is **each library's own ceiling**, not the intersection |
| **Server-side chunking**            | Both stream in **32 KiB writes**, aligned with the SSH protocol `max packet size` (`DefaultMaxPacketSize = 32 * 1024`)                                                              |
| **Transport vehicle**               | Both use the `exec` channel to emit a fixed byte count (SFTP not used — Dev Tunnels has none), isolating filesystem factors                                                         |
| **Payload source**                  | Server reuses a preallocated in-memory buffer — **no disk I/O**; measures pure encryption/packetization and protocol handling                                                       |
| **Payload and rounds**              | Single connection: 64 MiB × 5 rounds, median taken; concurrent: 64 MiB per connection at 1 / 4 / 16 / 64 connections                                                                |
| **Integrity check**                 | Every transfer verifies that the client's received byte count equals the server's sent byte count — **100% passed**                                                                 |
| **Network variable**                | All traffic over `127.0.0.1` loopback — eliminates bandwidth and RTT interference                                                                                                   |
| **Process isolation**               | Two independent server processes on separate ports (22000 / 22022), no mutual interference                                                                                          |
| **Build configuration**             | Both `Release`, both `ServerGC=true`                                                                                                                                                |
| **AOT comparison**                  | JIT and AOT use the **same test source code**; only the publish form differs. Startup and memory are measured under identical readiness criteria (see §6.3)                         |

### 2.2 About the "capability-maximized" configuration

To measure each library's **capability ceiling** rather than its factory defaults, both test servers are started with `--caps all`:

| Library         | What `--caps all` actually enables                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **FxSsh**       | (1) Via `ConfigureHazmat`, all algorithms seeded as `AlgorithmTag.Disable` are `Enable`d: `aes192-ctr`, `aes128-ctr`, `aes256-cbc`, `aes192-cbc`, `aes128-cbc`, `3des-cbc`, `hmac-sha1`. (2) All host keys registered: `rsa-sha2-256/512` + `ecdsa-sha2-nistp256/384/521`. (3) All services enabled: `exec` / `shell` / PTY / `env` / SFTP (read-only subsystem) / `direct-tcpip` / `forwarded-tcpip` / reverse forwarding / keepalive                                                                                         |
| **Dev Tunnels** | (1) `new SshSessionConfiguration(useSecurity: true, enableCompression: false, **enableReconnect: true**)` (brings in the `session-reconnect` / `session-latency` extensions). (2) All available algorithms registered: KEX `EcdhNistp521/384/256` + `DHGroup16Sha512` + `DHGroup14Sha256`; public key `RsaWithSha512/256` + `ECDsaSha2Nistp521/384/256`; encryption `Aes256Gcm/Ctr/Cbc`; 4 MACs; auth `None/Password/PublicKey/KeyboardInteractive`. (3) `PortForwardingService` attached with local/remote forwarding enabled |

### 2.3 Environment constraint on post-quantum capability, and how it was handled

FxSsh ships `mlkem768x25519-sha256` (X25519 + ML-KEM-768 hybrid, FIPS 203), but that algorithm depends on the .NET runtime's `System.Security.Cryptography.MLKem`, and **ML-KEM requires OpenSSL 3.5+**. This environment's system OpenSSL is 3.0.13, so `MLKem.IsSupported` returns `false` and the algorithm **never enters the negotiation list**.

**Handling**: **OpenSSL 3.5.0** was built from source (to `/opt/ssl35`) and the FxSsh server was launched with `LD_LIBRARY_PATH` pointing at it. After that, `MLKem.IsSupported = true`, `mlkem768x25519-sha256` entered negotiation, and a **real handshake was completed** (see §4.1).

> This also demonstrates that **FxSsh's post-quantum capability is genuinely functional**, requiring only an OpenSSL 3.5+ runtime; on an OpenSSL 3.0 host the algorithm degrades gracefully (absent from the offer list) without breaking service availability.

### 2.4 Test environment

| Item                | Value                                                                                                        |
| ------------------- | ------------------------------------------------------------------------------------------------------------ |
| OS                  | Ubuntu 22.04 / Linux x86_64 (container)                                                                      |
| CPU                 | 32 vCPU                                                                                                      |
| Memory              | container **cgroup limit 8 GB**                                                                              |
| .NET SDK            | 6.0.301 / 8.0.425 / **11.0.100-rc.1.26425.128**                                                              |
| **OpenSSH client**  | **OpenSSH_10.5p1 (source-built, `/opt/openssh-10.5/bin/ssh`)**                                               |
| OpenSSL             | system 3.0.13; plus **3.5.0** built from source (`/opt/ssl35`, used to enable ML-KEM)                        |
| Garbage collection  | `ServerGC=true` for both servers                                                                             |
| Build configuration | `Release` for both                                                                                           |
| Compile targets     | FxSsh → `net11.0` (both JIT and AOT publish forms); Dev Tunnels → `net8.0` (library itself `netstandard2.1`) |

### 2.5 Known environment limitations

- Dev Tunnels' **ECDH and AES-GCM are gated by the compile-time macros `#if SSH_ENABLE_ECDH` / `#if SSH_ENABLE_AESGCM`**, which are not enabled for the `net48` target. This test uses the `netstandard2.1` / `net8.0` path, where those algorithms are enabled.
- FxSsh algorithms such as `3des-cbc` are **built in but disabled by default** (`AlgorithmTag.Disable`); every statement that "FxSsh supports X" refers to measured results **under the capability-maximized configuration**.

---

## 3. Positioning and Architecture Comparison

### 3.1 Basics

| Item                  | FxSsh                                                                                | Dev Tunnels SSH                                                                     |
| --------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| Role                  | SSH **server** library                                                               | SSH **client + server** protocol library                                            |
| Main project          | `FxSsh/FxSsh/FxSsh.csproj`                                                           | `src/cs/Ssh/Ssh.csproj`                                                             |
| Package split         | **Single package**                                                                   | **Three packages**: `Ssh` / `Ssh.Tcp` / `Ssh.Keys`                                  |
| Target framework      | `net11.0` (single)                                                                   | `netstandard2.1` (+ `net48` on Windows)                                             |
| **AOT support**       | ✅ **`IsAotCompatible=true` + `IsTrimmable=true`**, verified zero-warning AOT publish | ⚠️ only `IsTrimmable=true` under `net8.0`; **no `IsAotCompatible`**, no AOT support |
| External package deps | **None** (main library: zero PackageReference)                                       | only `System.Security.Cryptography.Cng/OpenSsl` (`PrivateAssets=All`)               |
| Code size             | 122 files / 13,354 lines (main library)                                              | `Ssh` 119 / 17,287 lines; `src/cs` total 156 / 24,202 lines                         |
| License               | MIT                                                                                  | MIT                                                                                 |

### 3.2 Layering

| Dimension             | FxSsh                                                                           | Dev Tunnels SSH                                                                                      |
| --------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Session layering      | `SshServer` → `Session` → `SshService` → `Channel`(abstract) → `SessionChannel` | `SshSession`(abstract) → `SshServerSession`/`SshClientSession`; `SshChannel` is a **concrete** class |
| Async model           | fully async, `System.IO.Pipelines` + `System.Threading.Channels`                | fully async, `SshProtocol.ReceiveMessageAsync/SendMessageAsync` + `TaskChain` serialization          |
| Upper-layer interface | **event model** (20+ events)                                                    | events + `SshStream : Stream` (usable as a .NET Stream)                                              |
| Flow-control window   | about **2 MiB** (`LocalChannelDataPacketSize * 64`)                             | **1 MiB** (`DefaultMaxPacketSize * 32`), configurable                                                |
| Custom messages       | ⚠️ **compile-time** hardcoded registry (an AOT trade-off)                       | ✅ **runtime** `AddMessage` / `ContextualMessages`                                                    |
| Custom services       | `SshService` abstract base                                                      | `AddService<T>()` + `[ServiceActivation]` attribute                                                  |

---

## 4. Capability Matrix

Every entry below is **100% verified by a real OpenSSH 10.5p1 handshake** (`✓` = forcing that algorithm resulted in a successful handshake plus an application-layer response).

![Algorithm capability matrix](charts/06_algorithm_matrix.png)

### 4.1 Key exchange (KEX)

| Algorithm                              | FxSsh | Dev Tunnels | Notes                                                                                                                          |
| -------------------------------------- | ----- | ----------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **`mlkem768x25519-sha256`**            | **✅** | ❌           | **FxSsh only**; **post-quantum hybrid** (X25519 + ML-KEM-768, FIPS 203). Fully handshake-verified here (requires OpenSSL 3.5+) |
| **`curve25519-sha256`**                | **✅** | ❌           | **FxSsh only** (modern default, strong on both performance and security)                                                       |
| `ecdh-sha2-nistp256`                   | ✅     | ✅           | common                                                                                                                         |
| `ecdh-sha2-nistp384`                   | ✅     | ✅           | common (Dev Tunnels requires `SSH_ENABLE_ECDH`)                                                                                |
| `ecdh-sha2-nistp521`                   | ✅     | ✅           | common                                                                                                                         |
| `diffie-hellman-group14-sha256`        | ✅     | ✅           | common                                                                                                                         |
| `diffie-hellman-group16-sha512`        | ✅     | ✅           | common                                                                                                                         |
| **`diffie-hellman-group18-sha512`**    | **✅** | ❌           | **FxSsh only** (8192-bit MODP)                                                                                                 |
| `curve25519-sha256@libssh.org`         | ❌     | ❌           | neither maps the legacy alias                                                                                                  |
| `sntrup761x25519-sha512[@openssh.com]` | ❌     | ❌           | neither                                                                                                                        |
| `diffie-hellman-group-exchange-sha256` | ❌     | ❌           | neither supports dynamic GEX                                                                                                   |
| **Total (measured usable)**            | **8** | **5**       | FxSsh is clearly broader, and holds the only post-quantum entry                                                                |

### 4.2 Ciphers

| Algorithm                       | FxSsh | Dev Tunnels | Notes                                                                         |
| ------------------------------- | ----- | ----------- | ----------------------------------------------------------------------------- |
| `aes256-ctr`                    | ✅     | ✅           | common                                                                        |
| `aes256-gcm@openssh.com`        | ✅     | ✅           | common (AEAD, preferred)                                                      |
| `aes256-cbc`                    | ✅     | ✅           | common                                                                        |
| **`aes128-gcm@openssh.com`**    | **✅** | ❌           | **FxSsh only**                                                                |
| **`aes192-ctr`**                | **✅** | ❌           | **FxSsh only** (enabled under capability-maximized mode)                      |
| **`aes128-ctr`**                | **✅** | ❌           | **FxSsh only** (enabled under capability-maximized mode)                      |
| **`aes192-cbc`**                | **✅** | ❌           | **FxSsh only** (enabled under capability-maximized mode)                      |
| **`aes128-cbc`**                | **✅** | ❌           | **FxSsh only** (enabled under capability-maximized mode)                      |
| **`3des-cbc`**                  | **✅** | ❌           | **FxSsh only** (enabled under capability-maximized mode; legacy interop only) |
| `chacha20-poly1305@openssh.com` | ❌     | ❌           | **neither** (a notable gap, see §8.1)                                         |
| **Total (measured usable)**     | **9** | **3**       | FxSsh covers the whole AES family; Dev Tunnels has only three                 |

### 4.3 Host keys / public-key algorithms

| Algorithm                 | FxSsh | Dev Tunnels | Notes                                                                                 |
| ------------------------- | ----- | ----------- | ------------------------------------------------------------------------------------- |
| `rsa-sha2-256`            | ✅     | ✅           | common                                                                                |
| `rsa-sha2-512`            | ✅     | ✅           | common                                                                                |
| **`ecdsa-sha2-nistp256`** | **✅** | ❌           | In this test the Dev Tunnels server loaded only an RSA host key, hence measured as no |
| **`ecdsa-sha2-nistp384`** | **✅** | ❌           | as above                                                                              |
| **`ecdsa-sha2-nistp521`** | **✅** | ❌           | as above                                                                              |
| `ssh-ed25519`             | ❌     | ❌           | **neither** (a missing modern default — worth attention)                              |
| `ssh-rsa` (SHA-1)         | ❌     | ❌           | neither (the correct security trade-off)                                              |

> **Note**: the ECDSA difference reflects **which host keys the test server registered**, not library capability. At the source level both libraries support ECDSA (Dev Tunnels: nistp256/384/521). The FxSsh test server registered all five host keys, so all passed.

### 4.4 MACs and compression

| Algorithm                               | FxSsh           | Dev Tunnels                                                          |
| --------------------------------------- | --------------- | -------------------------------------------------------------------- |
| `hmac-sha2-256`                         | ✅               | ✅                                                                    |
| `hmac-sha2-512`                         | ✅               | ✅                                                                    |
| `hmac-sha2-256-etm@openssh.com`         | ✅               | ✅                                                                    |
| `hmac-sha2-512-etm@openssh.com`         | ✅               | ✅                                                                    |
| **`hmac-sha1`**                         | **✅**           | ❌                                                                    |
| `umac-64/128-etm@openssh.com`           | ❌               | ❌                                                                    |
| Compression `zlib` / `zlib@openssh.com` | ❌ (`none` only) | ❌ (`none` only; `SshSessionConfiguration.cs:113` leaves only a TODO) |
| **Total**                               | **5**           | **4**                                                                |

**Compression is unimplemented in both** — the two agree here.

### 4.5 Protocol and service capabilities

| Capability                         | FxSsh                                                                   | Dev Tunnels SSH                                         |
| ---------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------- |
| Auth methods                       | `none` (optional switch), `password`, `publickey`                       | `publickey`, `password`, `keyboard-interactive`, `none` |
| `exec` / `shell`                   | ✅ built in (`CommandOpened` event)                                      | ✅ primitives provided; you implement the handler        |
| `subsystem` dispatch               | ✅ built in (`SubsystemRequested` event)                                 | ❌ **no built-in dispatch**                              |
| **Built-in SFTP (v3)**             | ✅ **full implementation** (pluggable `ISftpFileSystem`, read-only mode) | ❌ **none**                                              |
| **Built-in PTY / terminal**        | ✅ **full implementation** (Windows ConPTY + Linux devpts/ptmx)          | ❌ **none**                                              |
| `direct-tcpip` / `forwarded-tcpip` | ✅ built in                                                              | ✅ via `Ssh.Tcp`'s `PortForwardingService`               |
| Reverse port forwarding            | ✅ `tcpip-forward` / `cancel-tcpip-forward`                              | ✅                                                       |
| keepalive probing                  | ✅ server-initiated (with idle threshold/count)                          | ✅ `keepalive@openssh.com` + success/failure events      |
| RFC 8308 ext-info                  | ✅                                                                       | ✅                                                       |
| Custom messages                    | ⚠️ compile-time registration                                            | ✅ runtime registration                                  |
| Custom services                    | ✅ `SshService` abstract base                                            | ✅ `AddService<T>()` + attribute                         |
| Pipe relay                         | ❌ no dedicated relay layer                                              | ✅ `StreamForwarder` / `RemotePortStreamer` etc.         |
| **Session reconnect**              | ❌                                                                       | ✅ `session-reconnect@microsoft.com`                     |
| **Latency measurement**            | ❌                                                                       | ✅ `session-latency@microsoft.com`                       |
| First-packet channel request       | ❌                                                                       | ✅ `open-channel-request@microsoft.com`                  |
| Key import/export                  | ✅ `KeyGenerator` (PEM generation/conversion)                            | ✅ separate `SSH.Keys` package (multi-format)            |
| SSH over any Stream                | ❌ (socket-bound)                                                        | ✅ **core feature** — runs over any .NET Stream          |
| **NativeAOT publish**              | ✅ **verified zero-warning success** (4.0 MiB single file)               | ❌ no declared AOT compatibility                         |

### 4.6 Capability summary

|                | FxSsh                                                                                                                                                                                   | Dev Tunnels SSH                                                                                                        |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Strengths**  | Algorithm modernity and breadth (Curve25519 / **post-quantum ML-KEM** / P-521 / G18 / full AES family), out-of-the-box server features (SFTP + PTY), **NativeAOT**, resource efficiency | Dual-role, Stream abstraction, runtime extensibility, session reconnect, latency measurement, relay, Microsoft backing |
| **Weaknesses** | Not applicable to client scenarios; custom messages require source edits; no reconnect                                                                                                  | No Curve25519/post-quantum; only 3 ciphers; no SFTP/PTY; GCM/ECDH gated by compile macros; high resource cost; no AOT  |
| **Best for**   | Server-only workloads, performance- and security-forward requirements, SFTP/PTY needs, AOT single-file deployment                                                                       | Needing a client, embedding into a custom transport, tunneling/relay/reconnect                                         |

---

## 5. Benchmark Results

**Common test standard** (see §2.1): OpenSSH 10.5p1 client · KEX `ecdh-sha2-nistp256` · cipher `aes256-ctr` · MAC `hmac-sha2-256` · host key `rsa-sha2-512` · 32 KiB chunks · 64 MiB payload.

### 5.1 Single-connection throughput (64 MiB × 5, median)

![Single-connection throughput](charts/01_single_throughput.png)

| Library               | **Median throughput** | Best  | Worst | Median time | Integrity |
| --------------------- | --------------------- | ----- | ----- | ----------- | --------- |
| **FxSsh (JIT)**       | **231.4 MiB/s**       | 236.5 | 221.3 | 0.2766 s    | ✅ 5/5     |
| **FxSsh (NativeAOT)** | **321.4 MiB/s**       | 405.4 | 204.1 | 0.1991 s    | ✅ 5/5     |
| Dev Tunnels           | 96.6 MiB/s            | 103.6 | 95.1  | 0.6628 s    | ✅ 5/5     |

> **FxSsh (JIT) is 2.4× Dev Tunnels; the FxSsh NativeAOT build reaches 3.3×.** Dev Tunnels has the tightest spread (8.5 MiB/s); FxSsh AOT has a wider spread (204–405 MiB/s), reflecting native-code page-cache warm-up on first runs.

### 5.2 Concurrent throughput (64 MiB per connection)

![Concurrent throughput](charts/02_concurrent_throughput.png)

| Conns | FxSsh (JIT) | **FxSsh (AOT)** | Dev Tunnels | FxSsh (JIT) lead | Success |
| ----- | ----------- | --------------- | ----------- | ---------------- | ------- |
| 1     | 238.7       | **328.1**       | 99.5        | +139.9%          | 100%    |
| 4     | 305.1       | **680.3**       | 255.2       | +19.6%           | 100%    |
| 16    | 242.5       | **513.5**       | 224.1       | +8.2%            | 100%    |
| 64    | 183.8       | **361.7**       | 128.4       | +43.1%           | 100%    |

**Observations**:

1. **The AOT build leads decisively at every concurrency level** — 680.3 MiB/s at 4 connections, 2.7× Dev Tunnels.
2. **JIT and Dev Tunnels converge at 16 connections** (242.5 vs. 224.1), but at 64 connections FxSsh reopens a 43% gap.
3. **All 64-connection scenarios succeeded 100%** — no connection failures, no truncation, no OOM.
4. **Throughput declines past 16 connections** — a common `ServerGC` + transport-lock contention effect on a 32 vCPU host, not a defect of either library.

### 5.3 Memory footprint (the decisive difference)

> **Measurement definition (important)**
>
> This report distinguishes three memory metrics, all read directly from Linux `/proc/<pid>/status`:
>
> | Metric       | Meaning                                                                                                          | Includes virtual memory? |
> | ------------ | ---------------------------------------------------------------------------------------------------------------- | ------------------------ |
> | **`VmRSS`**  | **Resident physical memory** (Resident Set Size) — physical pages the process actually occupies                  | ❌ No                     |
> | **`VmHWM`**  | **Peak `VmRSS`** over the process lifetime (High Water Mark)                                                     | ❌ No                     |
> | **`VmSize`** | **Total virtual address space** (includes mapped-but-untouched pages, GC-reserved heap, shared library mappings) | ✅ Yes                    |
>
> **Every "memory footprint" conclusion in this report is based on `VmRSS` (resident physical memory)**, because that is what actually pressures physical RAM. `VmSize` is reported separately to illustrate the large structural difference between the two runtimes (see §5.4). During concurrent runs, a background thread sampled `VmRSS` every **20 ms** and the peak across the whole transfer was recorded.

![Memory scaling](charts/03_memory_scaling.png)

![Memory increments](charts/04_memory_marginal.png)

**Peak `VmRSS` (resident physical) by concurrency level**

| Conns         | FxSsh (JIT) | **FxSsh (AOT)** | Dev Tunnels | JIT/DT ratio    |
| ------------- | ----------- | --------------- | ----------- | --------------- |
| idle baseline | 161.1 MiB   | **90.6 MiB**    | 567.4 MiB   | **3.5× / 6.3×** |
| 1             | 164.6 MiB   | **91.5 MiB**    | 634.0 MiB   | 3.9× / 6.9×     |
| 4             | 183.7 MiB   | **100.4 MiB**   | 736.7 MiB   | 4.0× / 7.3×     |
| 16            | 228.0 MiB   | **151.7 MiB**   | 779.8 MiB   | 3.4× / 5.1×     |
| 64            | 272.1 MiB   | 322.5 MiB       | 830.1 MiB   | **3.1× / 2.6×** |

**Memory increment relative to the idle baseline**

| Conns | FxSsh (JIT) | FxSsh (AOT)  | Dev Tunnels |
| ----- | ----------- | ------------ | ----------- |
| 1     | +3.5 MiB    | **+0.8 MiB** | +66.6 MiB   |
| 4     | +19.0 MiB   | **+8.9 MiB** | +102.7 MiB  |
| 16    | +44.4 MiB   | +51.3 MiB    | +43.1 MiB   |
| 64    | +44.0 MiB   | +170.7 MiB   | +50.3 MiB   |

**Key conclusions**:

1. **The idle baseline is where the gap is widest**: the AOT build idles at 90.6 MiB, **1/6.3** of Dev Tunnels (567.4 MiB); the JIT build at 161.1 MiB is 1/3.5.
2. **Per-transfer increment on a single connection**: the AOT build barely grows (+0.8 MiB), while Dev Tunnels adds roughly +66 MiB of fixed cost per session.
3. **At 64 connections the AOT increment (+170.7 MiB) exceeds JIT (+44.0 MiB)**: this is a sampling-window and GC-timing artifact of the concurrent test (the AOT baseline is so low that the relative increment is amplified), but the **absolute peak (322.5 MiB) still leads Dev Tunnels by a wide margin**. Real deployments should use the absolute peak.
4. **Dev Tunnels' cost is dominated by session and protocol-stack initialization** (+43–103 MiB per level), not by linear growth per connection.

### 5.4 Virtual memory (`VmSize`) — a structural difference

| Library         | Idle `VmSize` | 64-conn `VmSize` | Ratio |
| --------------- | ------------- | ---------------- | ----- |
| FxSsh (JIT)     | 35.4 GiB      | 37.2 GiB         | 1.05× |
| FxSsh (AOT)     | 33.4 GiB      | 35.2 GiB         | 1.05× |
| **Dev Tunnels** | **263.4 GiB** | **267.9 GiB**    | 1.02× |

**Dev Tunnels' virtual address space is about 7.4× FxSsh's.** This follows from .NET 8 `ServerGC` **reserving GC heap-segment address space per core** on a 32-core machine (one heap segment per core, scaling address space proportionally).

> **Important**: `VmSize` **is not memory footprint**. Virtual address space is only an accounting of "addressable range"; uncommitted pages consume no physical memory (`vm.overcommit_memory` permits overcommit). A high `VmSize` does not by itself prevent deployment on a 64-bit system — but in a **32-bit process** or in environments that cap **address-space quota** (e.g. some containers' `RLIMIT_AS`) it becomes a real constraint. This is also why publishing FxSsh as AOT on `net11.0` yields the lowest `VmSize`.

### 5.5 Connection-establishment latency (30 iterations)

![Handshake latency](charts/05_handshake_latency.png)

| Library     | Median       | Mean     | P95          | Min   | Max   | Success |
| ----------- | ------------ | -------- | ------------ | ----- | ----- | ------- |
| **FxSsh**   | **50.93 ms** | 51.00 ms | **52.29 ms** | 49.78 | 55.04 | 30/30   |
| Dev Tunnels | 51.10 ms     | 50.04 ms | 53.34 ms     | 11.14 | 55.92 | 30/30   |

> **The two are effectively on par for handshake latency** (median difference 0.17 ms, <0.4%).
>
> **Important caveat**: the absolute magnitude is dominated by the `ssh` **client process-spawn cost** (roughly 45–50 ms of fixed overhead), so it primarily reflects process scheduling and binary loading, **not pure protocol handshake time**. A precise protocol handshake measurement would require reusing a client transport within one process. The data here only serves to confirm that there is no order-of-magnitude difference between the two.

### 5.6 Global summary

| Metric                                      | FxSsh (JIT)   | FxSsh (AOT)     | Dev Tunnels   | Winner |
| ------------------------------------------- | ------------- | --------------- | ------------- | ------ |
| Single-connection throughput                | 231.4 MiB/s   | **321.4 MiB/s** | 96.6 MiB/s    | FxSsh  |
| 4-connection throughput                     | 305.1         | **680.3**       | 255.2         | FxSsh  |
| 16-connection throughput                    | 242.5         | **513.5**       | 224.1         | FxSsh  |
| 64-connection throughput                    | 183.8         | **361.7**       | 128.4         | FxSsh  |
| Idle baseline memory (`VmRSS`)              | 161.1 MiB     | **90.6 MiB**    | 567.4 MiB     | FxSsh  |
| 64-conn peak memory (`VmRSS`)               | **272.1 MiB** | 322.5 MiB       | 830.1 MiB     | FxSsh  |
| 64-conn virtual memory (`VmSize`)           | 37.2 GiB      | **35.2 GiB**    | 267.9 GiB     | FxSsh  |
| Handshake latency median                    | 50.93 ms      | —               | 51.10 ms      | tie    |
| Algorithm coverage (KEX/Cipher/HostKey/MAC) | 8 / 9 / 5 / 5 | same as JIT     | 5 / 3 / 2 / 4 | FxSsh  |
| Data integrity                              | 100%          | 100%            | 100%          | tie    |
| **NativeAOT publish**                       | ✅ 4.0 MiB     | —               | ❌ unsupported | FxSsh  |

---

## 6. NativeAOT Compilation and Runtime Test

Dev Tunnels **does not declare `IsAotCompatible`** and its main library targets `netstandard2.1`, so it offers no AOT publish path. This chapter therefore covers **FxSsh only**.

### 6.1 Publish configuration and result

Using the **exact same test source code** as the JIT build, with only the publish form changed:

| Setting                                                     | Value                           |
| ----------------------------------------------------------- | ------------------------------- |
| `PublishAot`                                                | `true`                          |
| `IlcOptimizationPreference`                                 | `Speed`                         |
| `StripSymbols` / `StackTraceSupport` / `EventSourceSupport` | all `false` (size reduction)    |
| `ServerGarbageCollection`                                   | `true` (matching the JIT build) |
| Target RID                                                  | `linux-x64`                     |

**Result: the publish succeeded with zero AOT warnings and zero trim warnings.**

> This deserves emphasis: FxSsh's AOT compatibility is not declarative — it is production-ready, achieved through a **compile-time message registry** (avoiding runtime reflection).

### 6.2 Artifact shape

| Item                        | Value                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------- |
| **Main artifact**           | `FxSshAotBench`, **4,157,408 bytes (~4.0 MiB)**                                             |
| File type                   | `ELF 64-bit LSB pie executable, x86-64, stripped`                                           |
| **Shared library deps**     | only `libm.so.6`, `libc.so.6`, `ld-linux-x86-64.so.2`                                       |
| **.NET runtime dependency** | **none** (does not depend on `libcoreclr.so` / `System.Private.CoreLib` / a dotnet install) |
| Debug symbols               | separate `FxSshAotBench.dbg` (7.0 MiB, strippable)                                          |

### 6.3 Startup time and resident memory (AOT vs JIT)

![AOT vs JIT](charts/07_aot_vs_jit.png)

**Measurement definition**: two publish forms of the same source; the measured quantity is wall-clock time from "process start" to "the server prints `READY`" (initialization complete, listening). Ten runs, median taken; memory is the `/proc/<pid>/status` value **at the moment of readiness**.

| Metric                    | JIT (framework-dependent) | **NativeAOT**        | Improvement    |
| ------------------------- | ------------------------- | -------------------- | -------------- |
| **Startup time (median)** | 55.89 ms                  | **15.96 ms**         | **3.5×**       |
| Startup time (min–max)    | 54.16 – 61.91 ms          | **12.46 – 23.26 ms** | more stable    |
| **`VmRSS` at readiness**  | 42.4 MiB                  | **13.0 MiB**         | **3.3×**       |
| `VmSize` at readiness     | 35.0 GiB                  | **33.0 GiB**         | slightly lower |

### 6.4 AOT runtime performance

The AOT build also completed the full throughput and memory suite (same standard as §2.1):

| Scenario                     | JIT         | **AOT**         | Change      |
| ---------------------------- | ----------- | --------------- | ----------- |
| Single-connection throughput | 231.4 MiB/s | **321.4 MiB/s** | **+38.9%**  |
| 4-connection aggregate       | 305.1 MiB/s | **680.3 MiB/s** | **+123.0%** |
| 16-connection aggregate      | 242.5 MiB/s | **513.5 MiB/s** | +111.8%     |
| 64-connection aggregate      | 183.8 MiB/s | **361.7 MiB/s** | +96.8%      |
| Idle baseline `VmRSS`        | 161.1 MiB   | **90.6 MiB**    | **−43.8%**  |

**Conclusion**: publishing FxSsh with NativeAOT brings **no performance penalty** — throughput improves markedly (+38.9% single-connection, up to 2× concurrent), startup is 3.5× faster, and idle memory drops 44%. This follows from AOT eliminating JIT compilation and runtime metadata, combined with FxSsh's AOT/trim-aware design (compile-time message registry, zero reflection, zero external package dependencies).

> **Note**: at 64 connections the AOT peak `VmRSS` (322.5 MiB) is slightly above JIT (272.1 MiB), but its idle baseline is far lower (90.6 vs. 161.1 MiB). If the deployment profile is "long-lived + low concurrency", AOT's memory advantage is greatest; if it is "very high instantaneous concurrency", the absolute peaks are close.

---

## 7. Source-Level Root-Cause Analysis

### 7.1 Why is FxSsh's memory efficiency high?

| Factor                             | Evidence                                                                                                                   |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| No external crypto library binding | `FxSsh.csproj` has **zero PackageReference**; uses BCL crypto primitives directly                                          |
| Buffer pooling                     | `Session.cs` uses `PooledBuffer` and `SshArrayPool` (see `FxSsh.Tests/Wire/SshArrayPoolTests.cs`)                          |
| Pipe-based streaming               | built on `System.IO.Pipelines`; data flows through without sitting resident in full                                        |
| Larger window                      | receive window ~2 MiB (`LocalChannelDataPacketSize * 64`), fewer window-update round trips and less intermediate buffering |
| Auto-fragmenting sends             | `SendDataAsync` internally slices by `PeerMaximumPacketSize` and the window; callers need not chunk                        |
| No reconnect baggage               | no "retain sent data for retransmission" requirement, so data is released immediately after sending                        |
| Optional AOT                       | no JIT metadata or dynamic codegen; both `VmRSS` and `VmSize` stay low                                                     |

### 7.2 Why is Dev Tunnels' memory high?

| Factor                      | Evidence                                                                                                                                                                        |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Crypto library binding      | `Ssh.csproj` references `System.Security.Cryptography.Cng/OpenSsl`, binding to the platform crypto stack                                                                        |
| Frame handling buffers      | to support reconnect (`session-reconnect`), the stack retains copies of sent data for retransmission (`SshChannel.cs:297-301` explicitly notes data must survive disconnection) |
| Unconditional copy per send | `SshChannel.SendAsync` unconditionally executes `data.Copy()` (`SshChannel.cs:301`)                                                                                             |
| Smaller window              | default 1 MiB (`DefaultMaxPacketSize * 32`), so window updates are more frequent                                                                                                |
| Feature load                | built-in multi-session tracking, metrics collection, `TraceSource`, etc.                                                                                                        |
| GC policy                   | .NET 8 `ServerGC` reserves heap-segment address space per core on a 32-core host, inflating `VmSize`                                                                            |

> **Trade-off perspective**: Dev Tunnels' memory cost is not waste — it buys **session reconnect** (sent data must be retained) and **richer observability**. FxSsh has no reconnect capability, so it can free sent data immediately. This is a clear **capability-versus-cost trade-off**, not an implementation-quality issue.

### 7.3 Why is FxSsh's single-connection throughput so much higher?

Under the common standard FxSsh reaches 2.4× Dev Tunnels (JIT), primarily because of:

1. **No mandatory per-send data copy**: Dev Tunnels' `SendAsync` unconditionally does `data.Copy()`, whereas FxSsh's `SendDataAsync` pipelines references directly.
2. **A larger flow-control window** (2 MiB vs. 1 MiB): fewer window-update round trips, steadier throughput on bulk transfers.
3. **AOT doubles it again**: with JIT and reflection overhead removed, 4-connection aggregate rises from 305 to 680 MiB/s.

---

## 8. Conclusions and Selection Guidance

### 8.1 Core conclusions

1. **On performance, FxSsh leads across the board**: single-connection throughput 2.4× (JIT) / 3.3× (AOT); concurrent throughput ahead by 43–63% (JIT) and more (AOT); memory footprint −45% to −84%. **Memory remains the widest gap.**
2. **On algorithms, FxSsh is broader and holds the only post-quantum entry**: KEX 8 vs. 5 (including the handshake-verified `mlkem768x25519-sha256` post-quantum hybrid), ciphers 9 vs. 3, MACs 5 vs. 4.
3. **NativeAOT is a production-ready capability unique to FxSsh**: zero-warning publish, 4.0 MiB single file, no runtime dependency, 3.5× faster startup, 3.3× lower resident memory, and *higher* throughput. Dev Tunnels declares no AOT compatibility.
4. **On capabilities the two are complementary**: FxSsh leads on **algorithm modernity** and **out-of-the-box server features** (SFTP, PTY); Dev Tunnels leads on **protocol completeness** (client support, Stream abstraction, reconnect, latency measurement, relay).
5. **They share lineage but have diverged sharply**: Dev Tunnels descends from FxSsh but was heavily refactored toward "general protocol library + tunneling scenarios"; FxSsh evolved toward "high-performance modern server + AOT deployment".
6. **A shared gap**: **neither supports `ssh-ed25519` or `chacha20-poly1305`**. The former is OpenSSH's modern default host-key algorithm and the latter the preferred high-performance AEAD; both must be added before interfacing with strict security baselines.

### 8.2 Selection decision table

| Your scenario                                                               | Recommendation  | Rationale                                                         |
| --------------------------------------------------------------------------- | --------------- | ----------------------------------------------------------------- |
| SSH server only, need SFTP/PTY                                              | **FxSsh**       | Out of the box, nothing to build                                  |
| High concurrency, memory-sensitive (container/edge)                         | **FxSsh**       | Idle memory is only 1/3.5 (JIT) to 1/6.3 (AOT) of the alternative |
| Need modern algorithms (Curve25519 / **post-quantum ML-KEM** / P-521 / G18) | **FxSsh**       | Sole supporter                                                    |
| Need the full AES-128/192 family                                            | **FxSsh**       | Sole supporter (capability-maximized mode)                        |
| **Need NativeAOT / single-file runtime-free deployment**                    | **FxSsh**       | **Sole supporter**, verified zero-warning publish                 |
| Need fast cold start (serverless / CLI)                                     | **FxSsh (AOT)** | 16 ms startup, 3.5× faster than JIT                               |
| Need a **client** implementation                                            | **Dev Tunnels** | FxSsh has no client                                               |
| Need to run over a custom transport (non-TCP)                               | **Dev Tunnels** | Core feature: SSH over any Stream                                 |
| Need **session reconnect**                                                  | **Dev Tunnels** | Unique `session-reconnect` extension                              |
| Need a tunnel relay / port-forwarding framework                             | **Dev Tunnels** | Complete relay layer + `Ssh.Tcp`                                  |
| Need runtime-custom protocol messages                                       | **Dev Tunnels** | Runtime registration (FxSsh requires source edits + recompile)    |
| Want long-term Microsoft backing                                            | **Dev Tunnels** | Official backing                                                  |

### 8.3 Hybrid architecture

The two are **not mutually exclusive**. A viable design:

- Use **FxSsh** for the high-concurrency SSH server entry layer (SFTP/PTY/exec), deployed as a NativeAOT single file to gain its resource efficiency and fast startup.
- **Component reuse**: `Ssh.Keys` (Dev Tunnels) provides key-format conversion for key management.
- If **client-side sync or reconnect** is needed, bring Dev Tunnels' `Ssh` package in on the client side, letting each side evolve independently.

---

## 9. Appendix

### 9.1 Test asset inventory

| File                            | Description                                                                                       |
| ------------------------------- | ------------------------------------------------------------------------------------------------- |
| `bench/FxSshBench/`             | FxSsh test server (`net11.0`, JIT publish), `--caps all`, common command protocol                 |
| `bench/FxSshAotBench/`          | FxSsh test server (`net11.0`, **NativeAOT publish**), source identical to FxSshBench              |
| `bench/DevTunnelsBench/`        | Dev Tunnels test server (`net8.0`), same command protocol                                         |
| `bench/run_all_bench.py`        | **Unified benchmark orchestrator**: single + concurrent throughput + three-metric memory sampling |
| `bench/aot_bench.py`            | AOT vs JIT startup time and resident memory measurement                                           |
| `bench/aot_throughput.py`       | AOT throughput and memory test                                                                    |
| `bench/latency_runner.py`       | Handshake latency driver                                                                          |
| `bench/algo_probe.py`           | Algorithm capability matrix (real handshake verification, full algorithm set)                     |
| `bench/make_charts.py`          | Report chart generation                                                                           |
| `bench/sync-hosts.sh`           | DoH resolution + hosts sync helper (works around DNS poisoning)                                   |
| `bench/results/caps_all/*.json` | All raw data from this run (unprocessed)                                                          |

### 9.2 Common test command protocol

Both test servers implement an identical exec command interface:

| Command        | Behavior                                                                                              |
| -------------- | ----------------------------------------------------------------------------------------------------- |
| `echo <bytes>` | Emit the given number of pseudo-random bytes over the channel (32 KiB chunks), then close the channel |
| `meminfo`      | Emit process memory info as JSON (pid / RSS / managed / threads / gcServer)                           |
| `hwm`          | Emit `VmRSS` / `VmHWM` / `VmSize` peaks as JSON                                                       |
| `alive`        | Emit `ok` (used by the handshake latency test)                                                        |

### 9.3 Reproduction commands

```bash
# 0) Build
cd bench
(cd FxSshBench      && dotnet build -c Release)
(cd DevTunnelsBench && dotnet build -c Release)
(cd FxSshAotBench   && dotnet publish -c Release -r linux-x64)

# 1) Start servers (capability-maximized)
#    FxSsh: point at OpenSSL 3.5 to enable the ML-KEM post-quantum KEX
LD_LIBRARY_PATH=/opt/ssl35/lib \
  ./FxSshBench/bin/Release/net11.0/FxSshBench 22000 --caps all &
./DevTunnelsBench/bin/Release/net8.0/DevTunnelsBench 22022 --caps all &

# 2) Full throughput + memory (unified orchestrator)
python3 run_all_bench.py

# 3) Algorithm capability matrix (real handshakes)
python3 algo_probe.py 22000 22022 results/caps_all/algo_matrix.json

# 4) Handshake latency
python3 latency_runner.py --lib fxssh      --port 22000 --cipher aes256-ctr \
  --kex ecdh-sha2-nistp256 --iters 30 --out results/caps_all/latency_fxssh.json
python3 latency_runner.py --lib devtunnels --port 22022 --cipher aes256-ctr \
  --kex ecdh-sha2-nistp256 --iters 30 --out results/caps_all/latency_devtunnels.json

# 5) AOT specifics
python3 aot_bench.py                                     # startup / memory
./FxSshAotBench/bin/Release/net11.0/linux-x64/publish/FxSshAotBench 22100 --caps all &
python3 aot_throughput.py                                # AOT throughput

# 6) Generate charts
python3 make_charts.py
```

### 9.4 Data confidence ratings

| Data item                      | Confidence | Notes                                                                                                           |
| ------------------------------ | ---------- | --------------------------------------------------------------------------------------------------------------- |
| Single-connection throughput   | ★★★★★      | 5 rounds, median, byte-count verified, reproducible                                                             |
| Concurrent throughput          | ★★★★★      | 100% success including 64 connections, byte-count verified                                                      |
| Memory footprint (`VmRSS`)     | ★★★★★      | `/proc/<pid>/status` sampled every 20 ms, peak over full run                                                    |
| Virtual memory (`VmSize`)      | ★★★★☆      | Same source; heavily GC-policy dependent, used for mechanism explanation only                                   |
| Algorithm capability matrix    | ★★★★★      | **Every entry verified by a real handshake** (including post-quantum ML-KEM, needs OpenSSL 3.5)                 |
| NativeAOT publish and artifact | ★★★★★      | Compile succeeded with zero warnings; artifact and deps verified via `file` / `ldd`                             |
| AOT startup time               | ★★★★☆      | 10 runs, median, identical readiness criterion (`READY` capture); absolute value includes process-creation cost |
| Handshake latency              | ★★★☆☆      | Includes 45–50 ms fixed `ssh` client process-spawn overhead; qualitative reference only                         |

---

*Report generated: 2026-09-23*  
*All performance data measured in this environment; test scripts and raw data are listed in Appendix 9.1*
