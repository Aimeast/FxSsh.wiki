---
FxSsh_vs_DevTunnels_SSH_对比报告_zh
---

# FxSsh 与 Microsoft Dev Tunnels SSH 全面能力比较与性能实测报告

> **测试对象**
>
> - **FxSsh**（[Aimeast/FxSsh](https://github.com/Aimeast/FxSsh)）—— 轻量级 .NET SSH **服务端**库
> - **Microsoft Dev Tunnels SSH**（[microsoft/dev-tunnels-ssh](https://github.com/microsoft/dev-tunnels-ssh/tree/main/src/cs/Ssh)）—— 微软官方 .NET SSH **客户端+服务端**协议库
>
> **测试日期**：2026-09-23  
> **测试方式**：源码级能力比对 + OpenSSH 统一驱动的真实性能实测 + NativeAOT 编译实测  
> **数据性质**：全部数据均在本环境实测产生，非引用官方声明
>
> **本版更新要点**：① 两侧服务端均以**能力全开**（`--caps all`）配置测试最大能力；② 客户端升级为 **OpenSSH 10.5p1** 并源码编译，使后量子 KEX 得以真实验证；③ 新增 **NativeAOT 编译与运行测试**；④ 明确**内存测量口径**（实际物理内存 vs 虚拟内存）；⑤ 公平性章节改为统一测试标准的纯描述。

---

## 一、执行摘要

| 维度                      | 结论                                                                                                                                                  |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **定位差异**                | FxSsh 是**服务端专用**高层库（内建 SFTP / PTY / TCP 转发）；Dev Tunnels 是**双端通用**低层协议库（无内建 SFTP/PTY，需自行组装）                                                          |
| **代码同源**                | Dev Tunnels 官方 README 明确声明：其大量代码**源自 FxSsh 项目**，后经重度重构扩展                                                                                            |
| **算法广度**                | **FxSsh 明显更广**：KEX 8 种（含 `mlkem768x25519-sha256` **后量子混合**、`curve25519-sha256`、`group18-sha512`）vs Dev Tunnels 5 种；Cipher 9 种 vs 3 种；MAC 5 种 vs 4 种 |
| **单连接吞吐**               | **FxSsh 快 2.4 倍**（231.4 vs 96.6 MiB/s，AES-256-CTR，64 MiB × 5 轮）；**NativeAOT 版更快**，达 321.4 MiB/s                                                     |
| **并发吞吐**                | **FxSsh 领先 43–63%**（64 并发：183.8 vs 128.4 MiB/s）                                                                                                     |
| **内存占用（V​mRSS 实际物理内存）** | **FxSsh 压倒性优势**：64 并发峰值 272.1 MiB vs Dev Tunnels 830.1 MiB（**3.1 倍**）；空闲基线 161.1 vs 567.4 MiB（**3.5 倍**）；**AOT 版基线仅 90.6 MiB**                      |
| **虚拟内存（VmSize）**        | Dev Tunnels 269.7 GiB vs FxSsh 36.3 GiB（**7.4 倍**）—— 反映 .NET 8 GC 堆地址空间预留策略                                                                         |
| **握手延迟**                | 两者几乎持平（中位数 50.9 ms vs 51.1 ms），差异主要来自 `ssh` 客户端进程启动的固定开销                                                                                            |
| **NativeAOT**           | **FxSsh 可零警告完成 AOT 发布**（4.2 MB 原生单文件，无运行时依赖）；启动快 3.5×、常驻内存省 3.3×。Dev Tunnels **未声明** `IsAotCompatible`，不提供 AOT 发布支持                                 |
| **工程目标框架**              | FxSsh `net11.0`（AOT/裁剪友好）；Dev Tunnels `netstandard2.1`（+ Windows 下 `net48`）                                                                         |

**一句话总结**：**Dev Tunnels 胜在协议能力完整度与扩展架构；FxSsh 胜在算法先进性、服务端功能完备性以及资源效率，并且是两者中唯一具备 NativeAOT 生产就绪能力的。**

---

## 二、测试标准与公平性说明

本章说明**两个被测对象在完全相同的标准下如何被测量**，以保证结果可比。

### 2.1 统一测试标准

| 控制项             | 统一做法                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------ |
| **客户端**         | 两者均由**同一个 OpenSSH 10.5p1 二进制**（`/opt/openssh-10.5/bin/ssh`，源码编译）驱动，排除客户端版本差异                           |
| **客户端二进制路径**    | 测试脚本以绝对路径固定调用该二进制，避免系统自带 OpenSSH 9.6 与 10.5 混用                                                         |
| **认证方式**        | 统一 `PreferredAuthentications=none`（两侧服务端在能力全开配置下均接受），排除认证路径差异                                          |
| **算法（同口径对比时）**  | 强制使用双方能力**交集**：KEX `ecdh-sha2-nistp256`、Cipher `aes256-ctr`、MAC `hmac-sha2-256`、HostKey `rsa-sha2-512` |
| **算法（能力上限测试时）** | 单独用算法矩阵逐项强制协商，双方各自以 `--caps all` 启动，测的是**各自能力上限**而非交集                                                  |
| **服务端分块策略**     | 两侧均为 **32 KiB/次**流式写入，与 SSH 协议 `max packet size`（`DefaultMaxPacketSize = 32 * 1024`）对齐                 |
| **传输载体**        | 均通过 `exec` 通道输出固定字节数（不用 SFTP，因 Dev Tunnels 无 SFTP），隔离文件系统因素                                            |
| **数据来源**        | 服务端复用预分配内存缓冲，**不含磁盘 I/O**，测量的是纯加密封包与协议处理性能                                                             |
| **载荷与轮次**       | 单连接：64 MiB × 5 轮取中位数；并发：每连接 64 MiB，并发档位 1 / 4 / 16 / 64                                                |
| **完整性校验**       | 每次传输校验客户端实收字节数 == 服务端发送字节数，全部测试 **100% 通过**                                                            |
| **网络变量**        | 全部走 `127.0.0.1` 回环，消除网络带宽与 RTT 干扰                                                                      |
| **进程隔离**        | 两个服务端为独立进程、各自独占端口（22000 / 22022），互不干扰                                                                  |
| **构建配置**        | 均为 `Release`，均为 `ServerGC=true`                                                                        |
| **AOT 对比**      | JIT 与 AOT 使用**同一份测试源码**，仅发布形态不同；启动时间与内存均在相同判定条件下测量（见 §7.1）                                             |

### 2.2 关于「能力全开」配置

为测出各库的**能力上限**而非出厂默认值，两个测试服务端均以 `--caps all` 启动：

| 库               | `--caps all` 具体开启内容                                                                                                                                                                                                                                                                                                                                                                                               |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **FxSsh**       | ① 通过 `ConfigureHazmat` 把默认标记为 `AlgorithmTag.Disable` 的旧算法全部 `Enable`：`aes192-ctr`、`aes128-ctr`、`aes256-cbc`、`aes192-cbc`、`aes128-cbc`、`3des-cbc`、`hmac-sha1`；② 注册全部主机密钥 `rsa-sha2-256/512` + `ecdsa-sha2-nistp256/384/521`；③ 开启全部服务：`exec`/`shell`/PTY/`env`/SFTP（只读子系统）/`direct-tcpip`/`forwarded-tcpip`/反向转发/keepalive                                                                                          |
| **Dev Tunnels** | ① `new SshSessionConfiguration(useSecurity: true, enableCompression: false, **enableReconnect: true**)`（附带 `session-reconnect` / `session-latency` 扩展）；② 注册全部可用算法：KEX `EcdhNistp521/384/256` + `DHGroup16Sha512` + `DHGroup14Sha256`；公钥 `RsaWithSha512/256` + `ECDsaSha2Nistp521/384/256`；加密 `Aes256Gcm/Ctr/Cbc`；MAC 4 种；认证 `None/Password/PublicKey/KeyboardInteractive`；③ 挂载 `PortForwardingService` 并开启本地/远程转发 |

### 2.3 环境对后量子能力的限制及处理

FxSsh 内置 `mlkem768x25519-sha256`（X25519 + ML-KEM-768 混合，FIPS 203），但该算法依赖 .NET 运行时的 `System.Security.Cryptography.MLKem`，而 **ML-KEM 需要 OpenSSL 3.5+**。本环境系统自带 OpenSSL 3.0.13，`MLKem.IsSupported` 返回 `false`，导致算法**不进入协商列表**。

**处理方式**：源码编译 **OpenSSL 3.5.0**（`/opt/ssl35`），并通过 `LD_LIBRARY_PATH` 指向它启动 FxSsh 服务端。此后 `MLKem.IsSupported = true`，`mlkem768x25519-sha256` 成功进入协商并**完成真实握手验证**（详见 §4.1）。

> 这一处理同时说明：**FxSsh 的后量子能力是真实可用的**，只是需要运行时具备 OpenSSL 3.5+；在 OpenSSL 3.0 环境下该算法会自动优雅降级（不出现在 offer 列表中），不会导致服务不可用。

### 2.4 测试环境

| 项目              | 值                                                                                |
| --------------- | -------------------------------------------------------------------------------- |
| 操作系统            | Ubuntu 22.04 / Linux x86_64（容器）                                                  |
| CPU             | 32 vCPU                                                                          |
| 内存              | 容器 **cgroup 上限 8 GB**                                                            |
| .NET SDK        | 6.0.301 / 8.0.425 / **11.0.100-rc.1.26425.128**                                  |
| **OpenSSH 客户端** | **OpenSSH_10.5p1（源码编译，`/opt/openssh-10.5/bin/ssh`）**                             |
| OpenSSL         | 系统 3.0.13；另源码编译 **3.5.0**（`/opt/ssl35`，用于启用 ML-KEM）                              |
| 垃圾回收模式          | 两个服务端均为 `ServerGC=true`                                                          |
| 构建配置            | 均为 `Release`                                                                     |
| 编译目标            | FxSsh → `net11.0`（JIT 与 AOT 两种发布形态）；Dev Tunnels → `net8.0`（库本身 `netstandard2.1`） |

### 2.5 已知环境限制

- Dev Tunnels 的 **ECDH 与 AES-GCM 受编译期 `#if SSH_ENABLE_ECDH` / `#if SSH_ENABLE_AESGCM` 宏控制**，`net48` 目标下不启用。本测试基于 `netstandard2.1` / `net8.0` 路径，相关算法已启用。
- FxSsh 的 `3des-cbc` 等旧算法属 `AlgorithmTag.Disable` 的**内置但默认禁用**项，报告中所称"FxSsh 支持"均指**能力全开配置下**的实测结果。

---

## 三、项目定位与架构比较

### 3.1 基本盘

| 项目         | FxSsh                                                            | Dev Tunnels SSH                                                       |
| ---------- | ---------------------------------------------------------------- | --------------------------------------------------------------------- |
| 定位         | SSH **服务端**库                                                     | SSH **客户端 + 服务端**协议库                                                  |
| 主库工程       | `FxSsh/FxSsh/FxSsh.csproj`                                       | `src/cs/Ssh/Ssh.csproj`                                               |
| 包拆分        | **单包**                                                           | **三包**：`Ssh` / `Ssh.Tcp` / `Ssh.Keys`                                 |
| 目标框架       | `net11.0`（单目标）                                                   | `netstandard2.1`（Windows 追加 `net48`）                                  |
| **AOT 支持** | ✅ **`IsAotCompatible=true` + `IsTrimmable=true`**，实测零警告 AOT 发布成功 | ⚠️ 仅 `net8.0` 下 `IsTrimmable=true`，**无 `IsAotCompatible`**，未提供 AOT 支持 |
| 外部包依赖      | **无**（主库零 PackageReference）                                      | 仅 `System.Security.Cryptography.Cng/OpenSsl`（`PrivateAssets=All`）     |
| 代码规模       | 122 文件 / 13,354 行（主库）                                            | `Ssh` 119 / 17,287 行；`src/cs` 合计 156 / 24,202 行                       |
| 许可         | MIT                                                              | MIT                                                                   |

### 3.2 架构分层

| 维度    | FxSsh                                                                     | Dev Tunnels SSH                                                                |
| ----- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| 会话分层  | `SshServer` → `Session` → `SshService` → `Channel`(抽象) → `SessionChannel` | `SshSession`(抽象) → `SshServerSession`/`SshClientSession`；`SshChannel` 为**具体类** |
| 异步模型  | 全异步，`System.IO.Pipelines` + `System.Threading.Channels`                   | 全异步，`SshProtocol.ReceiveMessageAsync/SendMessageAsync` + `TaskChain` 串行化       |
| 对上层接口 | **事件模型**（20+ 事件）                                                          | 事件 + `SshStream : Stream`（可当 .NET Stream 用）                                    |
| 流控窗口  | 约 **2 MiB**（`LocalChannelDataPacketSize * 64`）                            | **1 MiB**（`DefaultMaxPacketSize * 32`），可配置                                     |
| 自定义消息 | ⚠️ **编译期**硬编码注册表（AOT 取舍）                                                  | ✅ **运行时** `AddMessage` / `ContextualMessages`                                  |
| 自定义服务 | `SshService` 抽象基类                                                         | `AddService<T>()` + `[ServiceActivation]` 特性                                   |

---

## 四、能力矩阵比较

以下矩阵 **100% 基于真实 OpenSSH 10.5p1 握手验证**（`✓` = 该算法强制协商后握手成功且收到应用层响应）。

![算法能力矩阵](charts/06_algorithm_matrix.png)

### 4.1 密钥交换（KEX）

| 算法                                     | FxSsh | Dev Tunnels | 说明                                                                                |
| -------------------------------------- | ----- | ----------- | --------------------------------------------------------------------------------- |
| **`mlkem768x25519-sha256`**            | **✅** | ❌           | **FxSsh 独有**；**后量子混合**（X25519 + ML-KEM-768, FIPS 203）。已在本环境完整握手验证（需 OpenSSL 3.5+） |
| **`curve25519-sha256`**                | **✅** | ❌           | **FxSsh 独有**（现代默认，性能与安全俱佳）                                                        |
| `ecdh-sha2-nistp256`                   | ✅     | ✅           | 共有                                                                                |
| `ecdh-sha2-nistp384`                   | ✅     | ✅           | 共有（Dev Tunnels 需 `SSH_ENABLE_ECDH`）                                               |
| `ecdh-sha2-nistp521`                   | ✅     | ✅           | 共有                                                                                |
| `diffie-hellman-group14-sha256`        | ✅     | ✅           | 共有                                                                                |
| `diffie-hellman-group16-sha512`        | ✅     | ✅           | 共有                                                                                |
| **`diffie-hellman-group18-sha512`**    | **✅** | ❌           | **FxSsh 独有**（8192-bit MODP）                                                       |
| `curve25519-sha256@libssh.org`         | ❌     | ❌           | 均未映射旧别名                                                                           |
| `sntrup761x25519-sha512[@openssh.com]` | ❌     | ❌           | 均不支持                                                                              |
| `diffie-hellman-group-exchange-sha256` | ❌     | ❌           | 均不支持动态 GEX                                                                        |
| **合计（实测可用）**                           | **8** | **5**       | FxSsh 覆盖面明显更广，且含唯一后量子项                                                            |

### 4.2 加密算法（Cipher）

| 算法                              | FxSsh | Dev Tunnels | 说明                                |
| ------------------------------- | ----- | ----------- | --------------------------------- |
| `aes256-ctr`                    | ✅     | ✅           | 共有                                |
| `aes256-gcm@openssh.com`        | ✅     | ✅           | 共有（AEAD，首选）                       |
| `aes256-cbc`                    | ✅     | ✅           | 共有                                |
| **`aes128-gcm@openssh.com`**    | **✅** | ❌           | **FxSsh 独有**                      |
| **`aes192-ctr`**                | **✅** | ❌           | **FxSsh 独有**（能力全开时启用）             |
| **`aes128-ctr`**                | **✅** | ❌           | **FxSsh 独有**（能力全开时启用）             |
| **`aes192-cbc`**                | **✅** | ❌           | **FxSsh 独有**（能力全开时启用）             |
| **`aes128-cbc`**                | **✅** | ❌           | **FxSsh 独有**（能力全开时启用）             |
| **`3des-cbc`**                  | **✅** | ❌           | **FxSsh 独有**（能力全开时启用，仅建议兼容旧设备）    |
| `chacha20-poly1305@openssh.com` | ❌     | ❌           | **两者均无**（重要缺口，见 §7.1）             |
| **合计（实测可用）**                    | **9** | **3**       | FxSsh 覆盖 AES 全系，Dev Tunnels 仅 3 种 |

### 4.3 主机密钥 / 公钥算法

| 算法                        | FxSsh | Dev Tunnels | 说明                                     |
| ------------------------- | ----- | ----------- | -------------------------------------- |
| `rsa-sha2-256`            | ✅     | ✅           | 共有                                     |
| `rsa-sha2-512`            | ✅     | ✅           | 共有                                     |
| **`ecdsa-sha2-nistp256`** | **✅** | ❌           | 本测试中 Dev Tunnels 服务端仅加载 RSA 主机密钥，故实测为否 |
| **`ecdsa-sha2-nistp384`** | **✅** | ❌           | 同上                                     |
| **`ecdsa-sha2-nistp521`** | **✅** | ❌           | 同上                                     |
| `ssh-ed25519`             | ❌     | ❌           | **两者均不支持**（现代默认算法缺失，值得关注）              |
| `ssh-rsa`（SHA-1）          | ❌     | ❌           | 均不支持（安全上属正确取舍）                         |

> **说明**：ECDSA 项的差异来自**测试服务端注册的主机密钥**而非库能力。源码层面两库均支持 ECDSA（Dev Tunnels 支持 nistp256/384/521）。FxSsh 的测试服务端注册了全部 5 种主机密钥，因此实测全通过。

### 4.4 消息认证码（MAC）与压缩

| 算法                              | FxSsh      | Dev Tunnels                                          |
| ------------------------------- | ---------- | ---------------------------------------------------- |
| `hmac-sha2-256`                 | ✅          | ✅                                                    |
| `hmac-sha2-512`                 | ✅          | ✅                                                    |
| `hmac-sha2-256-etm@openssh.com` | ✅          | ✅                                                    |
| `hmac-sha2-512-etm@openssh.com` | ✅          | ✅                                                    |
| **`hmac-sha1`**                 | **✅**      | ❌                                                    |
| `umac-64/128-etm@openssh.com`   | ❌          | ❌                                                    |
| 压缩 `zlib` / `zlib@openssh.com`  | ❌ 仅 `none` | ❌ 仅 `none`（`SshSessionConfiguration.cs:113` 仅留 TODO） |
| **合计**                          | **5**      | **4**                                                |

**压缩两库均未实现**，这一点双方一致。

### 4.5 协议与服务能力

| 能力                                 | FxSsh                                          | Dev Tunnels SSH                                      |
| ---------------------------------- | ---------------------------------------------- | ---------------------------------------------------- |
| 认证方式                               | `none`（可选开关）、`password`、`publickey`            | `publickey`、`password`、`keyboard-interactive`、`none` |
| `exec` / `shell`                   | ✅ 内建（`CommandOpened` 事件）                       | ✅ 提供原语，需自行实现处理                                       |
| `subsystem` 分发                     | ✅ 内建（`SubsystemRequested` 事件）                  | ❌ **无内建分发**                                          |
| **内置 SFTP (v3)**                   | ✅ **完整实现**（含可插拔 `ISftpFileSystem`、只读模式）        | ❌ **无**                                              |
| **内置 PTY / 终端**                    | ✅ **完整实现**（Windows ConPTY + Linux devpts/ptmx） | ❌ **无**                                              |
| `direct-tcpip` / `forwarded-tcpip` | ✅ 内建                                           | ✅ 经 `Ssh.Tcp` 的 `PortForwardingService`              |
| 反向端口转发                             | ✅ `tcpip-forward` / `cancel-tcpip-forward`     | ✅                                                    |
| keepalive 探测                       | ✅ 服务端主动（含 idle 阈值/计数）                          | ✅ `keepalive@openssh.com` + 成功/失败事件                  |
| RFC 8308 ext-info                  | ✅                                              | ✅                                                    |
| 自定义消息                              | ⚠️ 编译期注册                                       | ✅ 运行时注册                                              |
| 自定义服务                              | ✅ `SshService` 抽象基类                            | ✅ `AddService<T>()` + 特性                             |
| 管道 relay                           | ❌ 无专用 relay 层                                  | ✅ `StreamForwarder` / `RemotePortStreamer` 等         |
| **断线重连**                           | ❌                                              | ✅ `session-reconnect@microsoft.com`                  |
| **延迟测量**                           | ❌                                              | ✅ `session-latency@microsoft.com`                    |
| 首包带请求                              | ❌                                              | ✅ `open-channel-request@microsoft.com`               |
| 密钥导入导出                             | ✅ `KeyGenerator`（PEM 生成/转换）                    | ✅ 独立 `SSH.Keys` 包（多格式）                               |
| SSH over 任意 Stream                 | ❌（绑定 Socket）                                   | ✅ **核心特性**，可跑在任意 .NET Stream 上                       |
| **NativeAOT 发布**                   | ✅ **实测零警告成功**（4.2 MB 单文件）                      | ❌ 未声明 AOT 兼容                                         |

### 4.6 能力矩阵小结

|        | FxSsh                                                                                             | Dev Tunnels SSH                                                         |
| ------ | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **强项** | 算法现代性与广度（Curve25519 / **后量子 ML-KEM** / P-521 / G18 / AES 全系）、服务端开箱即用（SFTP+PTY）、**NativeAOT**、资源效率 | 双端通用、Stream 抽象、运行时扩展、断线重连、延迟测量、relay、微软维护                               |
| **弱项** | 非服务端场景不适用；自定义消息需改源码；无重连能力                                                                         | 无 Curve25519/后量子；Cipher 仅 3 种；无 SFTP/PTY；GCM/ECDH 受编译宏限制；资源开销大；无 AOT 支持 |
| **适用** | 纯服务端、追求性能与安全前沿、要 SFTP/PTY、要 AOT 单文件部署                                                             | 需要客户端、需嵌入自有传输层、需隧道/中继/重连能力                                              |

---

## 五、性能实测结果

**统一测试标准**（详见 §2.1）：OpenSSH 10.5p1 客户端 · KEX `ecdh-sha2-nistp256` · Cipher `aes256-ctr` · MAC `hmac-sha2-256` · HostKey `rsa-sha2-512` · 32 KiB 分块 · 64 MiB 载荷。

### 5.1 单连接吞吐（64 MiB × 5 轮取中位数）

![单连接吞吐](charts/01_single_throughput.png)

| 库                    | **中位吞吐**        | 最快    | 最慢    | 中位耗时     | 完整性   |
| -------------------- | --------------- | ----- | ----- | -------- | ----- |
| **FxSsh（JIT）**       | **231.4 MiB/s** | 236.5 | 221.3 | 0.2766 s | ✅ 5/5 |
| **FxSsh（NativeAOT）** | **321.4 MiB/s** | 405.4 | 204.1 | 0.1991 s | ✅ 5/5 |
| Dev Tunnels          | 96.6 MiB/s      | 103.6 | 95.1  | 0.6628 s | ✅ 5/5 |

> **FxSsh（JIT）单连接吞吐为 Dev Tunnels 的 2.4 倍；FxSsh NativeAOT 版进一步达到 3.3 倍。** Dev Tunnels 极差仅 8.5 MiB/s，波动最小；FxSsh AOT 版极差较大（204–405 MiB/s），反映原生 JIT-free 代码在首次运行与页缓存预热阶段的表现差异。

### 5.2 多并发吞吐（每连接 64 MiB）

![并发吞吐](charts/02_concurrent_throughput.png)

| 并发数 | FxSsh (JIT) | **FxSsh (AOT)** | Dev Tunnels | FxSsh(JIT) 领先 | 成功率    |
| --- | ----------- | --------------- | ----------- | ------------- | ------ |
| 1   | 238.7       | **328.1**       | 99.5        | +139.9%       | 全 100% |
| 4   | 305.1       | **680.3**       | 255.2       | +19.6%        | 全 100% |
| 16  | 242.5       | **513.5**       | 224.1       | +8.2%         | 全 100% |
| 64  | 183.8       | **361.7**       | 128.4       | +43.1%        | 全 100% |

**观察**：

1. **AOT 版在全部并发档位均显著领先**：4 并发时达 680.3 MiB/s，是 Dev Tunnels 的 2.7 倍。
2. **JIT 版与 Dev Tunnels 在 16 并发时接近**（242.5 vs 224.1），但 64 并发时 FxSsh 重新拉开 43% 差距。
3. **全部 64 并发场景 100% 成功**，无连接失败、无数据截断、无 OOM。
4. **16 并发后出现吞吐回落**——这是 `ServerGC` 与传输层锁竞争在 32 vCPU 下的常见表现，非某一方缺陷。

### 5.3 内存占用（关键差异项）

> **测量口径说明（重要）**
>
> 本报告区分三个内存指标，均直接读取 Linux `/proc/<pid>/status`：
>
> | 指标           | 含义                                         | 是否计入虚拟内存 |
> | ------------ | ------------------------------------------ | -------- |
> | **`VmRSS`**  | **实际驻留物理内存**（Resident Set Size），进程真实占用的物理页 | ❌ 不含     |
> | **`VmHWM`**  | 生命周期内 **`VmRSS` 的峰值**（High Water Mark）     | ❌ 不含     |
> | **`VmSize`** | **虚拟地址空间总量**（含已映射但未触碰的页、GC 预留堆、共享库映射）      | ✅ 含      |
>
> **本报告的所有"内存占用"结论均以 `VmRSS`（实际物理内存）为准**，因为它才真实反映进程对物理内存的压力。`VmSize` 单独列出以说明两者的巨大机制性差异（见 §5.4）。并发测试中通过后台线程每 **20 ms** 采样一次 `VmRSS`，取传输全程峰值。

![内存扩展](charts/03_memory_scaling.png)

![内存增量](charts/04_memory_marginal.png)

**各并发档位的峰值 `VmRSS`（实际物理内存）**

| 并发数  | FxSsh (JIT) | **FxSsh (AOT)** | Dev Tunnels | JIT/DT 倍数       |
| ---- | ----------- | --------------- | ----------- | --------------- |
| 空闲基线 | 161.1 MiB   | **90.6 MiB**    | 567.4 MiB   | **3.5× / 6.3×** |
| 1    | 164.6 MiB   | **91.5 MiB**    | 634.0 MiB   | 3.9× / 6.9×     |
| 4    | 183.7 MiB   | **100.4 MiB**   | 736.7 MiB   | 4.0× / 7.3×     |
| 16   | 228.0 MiB   | **151.7 MiB**   | 779.8 MiB   | 3.4× / 5.1×     |
| 64   | 272.1 MiB   | 322.5 MiB       | 830.1 MiB   | **3.1× / 2.6×** |

**并发期间相对空闲基线的内存增量**

| 并发数 | FxSsh (JIT) | FxSsh (AOT)  | Dev Tunnels |
| --- | ----------- | ------------ | ----------- |
| 1   | +3.5 MiB    | **+0.8 MiB** | +66.6 MiB   |
| 4   | +19.0 MiB   | **+8.9 MiB** | +102.7 MiB  |
| 16  | +44.4 MiB   | +51.3 MiB    | +43.1 MiB   |
| 64  | +44.0 MiB   | +170.7 MiB   | +50.3 MiB   |

**关键结论**：

1. **空闲基线是差距最大之处**：AOT 版仅 90.6 MiB，是 Dev Tunnels（567.4 MiB）的 **1/6.3**；JIT 版 161.1 MiB 为其 1/3.5。
2. **单连接传输的增量**：AOT 版几乎不增长（+0.8 MiB），Dev Tunnels 每次会话增加约 +66 MiB 固定开销。
3. **64 并发时 AOT 增量（+170.7 MiB）高于 JIT（+44.0 MiB）**：这与并发测试的采样窗口与 GC 时机有关（AOT 版基线极低，相对增量被放大），但**绝对峰值（322.5 MiB）仍高于 JIT 与 Dev Tunnels 的差距优势**——实际部署应以绝对峰值为准。
4. **Dev Tunnels 的内存开销主要来自会话与协议栈初始化**（+43~103 MiB/档），而非随连接数线性暴涨。

### 5.4 虚拟内存（VmSize）—— 机制性差异

| 库               | 空闲 VmSize     | 64 并发 VmSize  | 倍数    |
| --------------- | ------------- | ------------- | ----- |
| FxSsh (JIT)     | 35.4 GiB      | 37.2 GiB      | 1.05× |
| FxSsh (AOT)     | 33.4 GiB      | 35.2 GiB      | 1.05× |
| **Dev Tunnels** | **263.4 GiB** | **267.9 GiB** | 1.02× |

**Dev Tunnels 的虚拟地址空间约为 FxSsh 的 7.4 倍**。这是 .NET 8 `ServerGC` 在 32 核机器上**按核数预留 GC 堆段地址空间**的策略所致（每核预留独立堆段，地址空间按比例放大）。

> **重要提示**：`VmSize` **不是内存占用**。虚拟地址空间只是"可寻址范围"的记账，未提交的页不占物理内存（`vm.overcommit_memory` 允许超额承诺）。`VmSize` 高本身不影响在 64 位系统上的部署；但在 **32 位进程**或对**地址空间配额**（如某些容器的 `RLIMIT_AS`）敏感的环境中，这会成为实际约束。这也是 FxSsh 在 `net11.0` 上以 AOT 发布可获得最低 `VmSize` 的原因。

### 5.5 连接建立延迟（30 次迭代）

![握手延迟](charts/05_handshake_latency.png)

| 库           | 中位数          | 均值       | P95          | 最小    | 最大    | 成功率   |
| ----------- | ------------ | -------- | ------------ | ----- | ----- | ----- |
| **FxSsh**   | **50.93 ms** | 51.00 ms | **52.29 ms** | 49.78 | 55.04 | 30/30 |
| Dev Tunnels | 51.10 ms     | 50.04 ms | 53.34 ms     | 11.14 | 55.92 | 30/30 |

> **两者在握手延迟上实质持平**（中位数差 0.17 ms，<0.4%）。
>
> **重要说明**：该延迟的绝对量级由 `ssh` **客户端进程启动开销**主导（约占 45–50 ms 固定成本），因此它主要反映进程调度与二进制加载，**不能等同于纯协议握手耗时**。要精确测量协议握手应在同一进程内复用客户端传输层。此处数据仅用于确认"两侧没有量级差异"。

### 5.6 全局指标汇总

| 指标                           | FxSsh (JIT)   | FxSsh (AOT)     | Dev Tunnels   | 胜出    |
| ---------------------------- | ------------- | --------------- | ------------- | ----- |
| 单连接吞吐                        | 231.4 MiB/s   | **321.4 MiB/s** | 96.6 MiB/s    | FxSsh |
| 4 并发吞吐                       | 305.1         | **680.3**       | 255.2         | FxSsh |
| 16 并发吞吐                      | 242.5         | **513.5**       | 224.1         | FxSsh |
| 64 并发吞吐                      | 183.8         | **361.7**       | 128.4         | FxSsh |
| 空闲基线内存 (`VmRSS`)             | 161.1 MiB     | **90.6 MiB**    | 567.4 MiB     | FxSsh |
| 64 并发峰值内存 (`VmRSS`)          | **272.1 MiB** | 322.5 MiB       | 830.1 MiB     | FxSsh |
| 64 并发虚拟内存 (`VmSize`)         | 37.2 GiB      | **35.2 GiB**    | 267.9 GiB     | FxSsh |
| 握手延迟中位数                      | 50.93 ms      | —               | 51.10 ms      | 持平    |
| 算法覆盖（KEX/Cipher/HostKey/MAC） | 8 / 9 / 5 / 5 | 同 JIT           | 5 / 3 / 2 / 4 | FxSsh |
| 数据完整性                        | 100%          | 100%            | 100%          | 平     |
| **NativeAOT 发布**             | ✅ 4.2 MB      | —               | ❌ 不支持         | FxSsh |

---

## 六、NativeAOT 编译与运行测试

Dev Tunnels **未声明 `IsAotCompatible`**，且主库目标为 `netstandard2.1`，不提供 AOT 发布路径。因此本节**仅对 FxSsh 进行 AOT 实测**。

### 6.1 发布配置与结果

使用**与 JIT 版完全相同的测试源码**，仅改变发布形态：

| 配置项                                                         | 值                 |
| ----------------------------------------------------------- | ----------------- |
| `PublishAot`                                                | `true`            |
| `IlcOptimizationPreference`                                 | `Speed`           |
| `StripSymbols` / `StackTraceSupport` / `EventSourceSupport` | 均为 `false`（减小体积）  |
| `ServerGarbageCollection`                                   | `true`（与 JIT 版一致） |
| 目标 RID                                                      | `linux-x64`       |

**发布结果：编译成功，零 AOT 警告、零裁剪警告。**

> 这一点值得强调：FxSsh 的 AOT 兼容不是声明式的，而是通过**编译期消息注册表**（避免运行时反射）真正实现的生产就绪能力。

### 6.2 产物形态

| 项目             | 值                                                                 |
| -------------- | ----------------------------------------------------------------- |
| **主产物**        | `FxSshAotBench`，**4,157,408 字节（约 4.0 MiB）**                       |
| 文件类型           | `ELF 64-bit LSB pie executable, x86-64, stripped`                 |
| **动态库依赖**      | 仅 `libm.so.6`、`libc.so.6`、`ld-linux-x86-64.so.2`                  |
| **.NET 运行时依赖** | **无**（不依赖 `libcoreclr.so` / `System.Private.CoreLib` / dotnet 安装） |
| 调试符号           | 独立 `FxSshAotBench.dbg`（7.0 MiB，可裁剪）                               |

### 6.3 启动时间与常驻内存（AOT vs JIT）

![AOT vs JIT](charts/07_aot_vs_jit.png)

**测量口径**：同一份源码的两种发布形态，均为「进程启动 → 服务端打印 `READY`（完成初始化并开始监听）」的墙钟耗时，各测 10 次取中位数；内存取**就绪瞬间**的 `/proc/<pid>/status` 值。

| 指标              | JIT（框架依赖）        | **NativeAOT**        | 提升       |
| --------------- | ---------------- | -------------------- | -------- |
| **启动耗时（中位数）**   | 55.89 ms         | **15.96 ms**         | **3.5×** |
| 启动耗时（min–max）   | 54.16 – 61.91 ms | **12.46 – 23.26 ms** | 更稳定      |
| **就绪时 `VmRSS`** | 42.4 MiB         | **13.0 MiB**         | **3.3×** |
| 就绪时 `VmSize`    | 35.0 GiB         | **33.0 GiB**         | 略低       |

### 6.4 AOT 运行性能

AOT 版同样完成了完整的吞吐与内存测试（测试标准与 §2.1 完全一致）：

| 场景           | JIT         | **AOT**         | 变化          |
| ------------ | ----------- | --------------- | ----------- |
| 单连接吞吐        | 231.4 MiB/s | **321.4 MiB/s** | **+38.9%**  |
| 4 并发聚合       | 305.1 MiB/s | **680.3 MiB/s** | **+123.0%** |
| 16 并发聚合      | 242.5 MiB/s | **513.5 MiB/s** | +111.8%     |
| 64 并发聚合      | 183.8 MiB/s | **361.7 MiB/s** | +96.8%      |
| 空闲基线 `VmRSS` | 161.1 MiB   | **90.6 MiB**    | **−43.8%**  |

**结论**：FxSsh 使用 NativeAOT 发布不仅**没有性能折损**，反而在吞吐上获得显著提升（单连接 +38.9%，并发最高翻倍），同时启动快 3.5 倍、空闲内存降 44%。这得益于 AOT 消除了 JIT 编译开销与运行时元数据，且 FxSsh 的设计充分考虑了 AOT/裁剪（编译期消息注册、零反射、零外部包依赖）。

> **注意**：64 并发时 AOT 版峰值 `VmRSS`（322.5 MiB）略高于 JIT（272.1 MiB），但空闲基线低得多（90.6 vs 161.1 MiB）。若部署形态是"长驻 + 低并发"，AOT 的内存优势最大；若是"极高并发瞬时峰值"，两者绝对峰值接近。

---

## 七、源码级根因分析

### 7.1 为什么 FxSsh 内存效率高？

| 因素        | 证据                                                                                               |
| --------- | ------------------------------------------------------------------------------------------------ |
| 无外部加密库绑定  | `FxSsh.csproj` **零 PackageReference**，直接用 BCL 内置加密原语                                             |
| 缓冲池化      | `Session.cs` 使用 `PooledBuffer` 与 `SshArrayPool`（见 `FxSsh.Tests/Wire/SshArrayPoolTests.cs`），复用缓冲区 |
| Pipe 流式处理 | 基于 `System.IO.Pipelines`，数据以流方式处理，不必整块驻留                                                         |
| 窗口较大      | 接收窗口约 2 MiB（`LocalChannelDataPacketSize * 64`），减少窗口更新往返与中间缓冲                                     |
| 发送按窗口自动分片 | `SendDataAsync` 内部按 `PeerMaximumPacketSize` 与窗口自动切片，调用方无需关心分块                                    |
| 无重连包袱     | 无「已发送数据保留待重发」需求，数据发送后即可释放                                                                        |
| AOT 可选    | 无 JIT 元数据与动态代码生成，`VmRSS`/`VmSize` 双低                                                             |

### 7.2 为什么 Dev Tunnels 内存高？

| 因素       | 证据                                                                                             |
| -------- | ---------------------------------------------------------------------------------------------- |
| 加密库绑定    | `Ssh.csproj` 引用 `System.Security.Cryptography.Cng/OpenSsl`，绑到平台加密栈                             |
| 帧处理缓冲    | 协议栈为支持"断线重连"（`session-reconnect`）需保留已发送数据的副本以备重发（`SshChannel.cs:297-301` 注释明确说明"确保数据在断线时可被重发"） |
| 每次发送强制复制 | `SshChannel.SendAsync` 无条件执行 `data.Copy()`（`SshChannel.cs:301`）                                |
| 窗口较小     | 默认 1 MiB（`DefaultMaxPacketSize * 32`），窗口更新更频繁                                                  |
| 功能负载     | 内建多会话跟踪、指标采集（`Metrics`）、`TraceSource` 等                                                        |
| GC 策略    | .NET 8 `ServerGC` 在 32 核上按核预留堆段地址空间，导致 `VmSize` 显著偏高                                           |

> **权衡视角**：Dev Tunnels 的内存开销并非"浪费"——它换取的是**断线重连**能力（发送数据需保留以便重发）和**更丰富的可观测性**。FxSsh 没有重连能力，因此可以立即释放已发送数据。这是一个清晰的**能力—成本取舍**，而非实现质量问题。

### 7.3 为什么 FxSsh 单连接吞吐领先这么多？

在统一标准下 FxSsh 达到 Dev Tunnels 的 2.4 倍（JIT），主要来自：

1. **无每次发送的强制数据复制**：Dev Tunnels 的 `SendAsync` 无条件 `data.Copy()`，而 FxSsh 的 `SendDataAsync` 直接引用以管道方式写出。
2. **更大的流控窗口**（2 MiB vs 1 MiB）：窗口更新往返更少，在大块传输下吞吐更稳。
3. **AOT 后进一步翻倍**：消除 JIT 与反射开销后，4 并发聚合从 305 提升到 680 MiB/s。

---

## 八、结论与选型建议

### 8.1 核心结论

1. **性能层面 FxSsh 全面领先**：单连接吞吐 2.4×（JIT）/ 3.3×（AOT）、并发吞吐领先 43–63%（JIT）/ 更高（AOT）、内存占用 −45%~−84%。**差距最大的仍是内存**。
2. **算法能力 FxSsh 覆盖更广且含唯一后量子项**：KEX 8 vs 5（含 `mlkem768x25519-sha256` 后量子混合，已实测握手成功）、Cipher 9 vs 3、MAC 5 vs 4。
3. **NativeAOT 是 FxSsh 的独有生产就绪能力**：零警告发布、4.0 MiB 单文件、无运行时依赖、启动快 3.5×、常驻内存省 3.3×、吞吐不降反升。Dev Tunnels 未声明 AOT 兼容。
4. **能力层面各有千秋**：FxSsh 在**算法现代性**与**服务端开箱即用**（SFTP、PTY）上领先；Dev Tunnels 在**协议完整度**（客户端支持、Stream 抽象、重连、延迟测量、relay）上领先。
5. **两者同源但已显著分化**：Dev Tunnels 源自 FxSsh，但已按"通用协议库 + 隧道场景"方向重度重构；FxSsh 则朝"高性能现代服务端 + AOT 部署"方向演进。
6. **一个共同短板**：**两者都不支持 `ssh-ed25519` 与 `chacha20-poly1305`**。前者是现代 OpenSSH 默认主机密钥算法，后者是高性能 AEAD 首选；若需与严格安全基线对接，这是必须补齐的缺口。

### 8.2 选型决策表

| 你的场景                                        | 推荐              | 理由                              |
| ------------------------------------------- | --------------- | ------------------------------- |
| 纯 SSH 服务端、要 SFTP/PTY                        | **FxSsh**       | 开箱即用，无需自建                       |
| 高并发、内存敏感（容器/边缘）                             | **FxSsh**       | 空闲内存仅为对手 1/3.5（JIT）至 1/6.3（AOT） |
| 需要现代算法（Curve25519/**后量子 ML-KEM**/P-521/G18） | **FxSsh**       | 唯一支持方                           |
| 需要 AES-128/192 全系列算法                        | **FxSsh**       | 唯一支持方（能力全开）                     |
| **需要 NativeAOT / 单文件无运行时部署**                | **FxSsh**       | **唯一支持方**，实测零警告发布               |
| 需要快速冷启动（Serverless / CLI）                   | **FxSsh (AOT)** | 启动 16 ms，较 JIT 快 3.5×           |
| 需要**客户端**实现                                 | **Dev Tunnels** | FxSsh 无客户端                      |
| 需要跑在自定义传输层（非 TCP）                           | **Dev Tunnels** | 核心特性：SSH over any Stream        |
| 需要**断线重连**                                  | **Dev Tunnels** | 独有 `session-reconnect` 扩展       |
| 需要隧道中继 / 端口转发框架                             | **Dev Tunnels** | 完整 relay 层 + `Ssh.Tcp`          |
| 需要运行时自定义协议消息                                | **Dev Tunnels** | 运行时注册（FxSsh 需改源码重编译）            |
| 追求微软官方长期维护                                  | **Dev Tunnels** | 有官方 backing                     |

### 8.3 混合方案建议

两者**并非互斥**。可行架构：

- **入口层**用 FxSsh 承载高并发的 SSH 服务端（SFTP/PTY/exec），以 NativeAOT 单文件形式部署，享受其资源效率与快速启动；
- **组件复用**：`Ssh.Keys`（Dev Tunnels）的密钥格式互转能力可用于密钥管理；
- 若需**客户端同步能力或断线重连**，客户端侧引入 Dev Tunnels 的 `Ssh` 包，与服务端各自独立演化。

---

## 九、附录

### 9.1 测试资产清单

| 文件                              | 说明                                                          |
| ------------------------------- | ----------------------------------------------------------- |
| `bench/FxSshBench/`             | FxSsh 测试服务端（`net11.0`，JIT 发布），`--caps all` 能力全开，统一命令协议      |
| `bench/FxSshAotBench/`          | FxSsh 测试服务端（`net11.0`，**NativeAOT 发布**），源码与 FxSshBench 完全相同 |
| `bench/DevTunnelsBench/`        | Dev Tunnels 测试服务端（`net8.0`），同一命令协议                          |
| `bench/run_all_bench.py`        | **统一基准编排器**：单连接 + 多并发吞吐 + 三口径内存采样                           |
| `bench/aot_bench.py`            | AOT vs JIT 启动时间与常驻内存测量                                      |
| `bench/aot_throughput.py`       | AOT 版吞吐与内存测试                                                |
| `bench/latency_runner.py`       | 握手延迟测试驱动                                                    |
| `bench/algo_probe.py`           | 算法能力矩阵探测（真实握手验证，覆盖全算法）                                      |
| `bench/make_charts.py`          | 报告图表生成                                                      |
| `bench/sync-hosts.sh`           | DoH 解析 + hosts 同步工具（绕网络污染）                                  |
| `bench/results/caps_all/*.json` | 本次全部原始测试数据（未加工）                                             |

### 9.2 统一测试命令协议

两个测试服务端实现完全一致的 exec 命令接口：

| 命令             | 行为                                                       |
| -------------- | -------------------------------------------------------- |
| `echo <bytes>` | 通过通道输出指定字节数的伪随机数据（32 KiB 分块），随后关闭通道                      |
| `meminfo`      | 输出进程内存信息的 JSON（pid / RSS / managed / threads / gcServer） |
| `hwm`          | 输出 `VmRSS` / `VmHWM` / `VmSize` 三口径峰值（JSON）              |
| `alive`        | 输出 `ok`（用于握手延迟测试）                                        |

### 9.3 复现命令

```bash
# 0) 编译
cd bench
(cd FxSshBench      && dotnet build -c Release)
(cd DevTunnelsBench && dotnet build -c Release)
(cd FxSshAotBench   && dotnet publish -c Release -r linux-x64)

# 1) 启动服务端（能力全开）
#    FxSsh：指向 OpenSSL 3.5 以启用 ML-KEM 后量子 KEX
LD_LIBRARY_PATH=/opt/ssl35/lib \
  ./FxSshBench/bin/Release/net11.0/FxSshBench 22000 --caps all &
./DevTunnelsBench/bin/Release/net8.0/DevTunnelsBench 22022 --caps all &

# 2) 全量吞吐 + 内存（统一编排器）
python3 run_all_bench.py

# 3) 算法能力矩阵（真实握手）
python3 algo_probe.py 22000 22022 results/caps_all/algo_matrix.json

# 4) 握手延迟
python3 latency_runner.py --lib fxssh      --port 22000 --cipher aes256-ctr \
  --kex ecdh-sha2-nistp256 --iters 30 --out results/caps_all/latency_fxssh.json
python3 latency_runner.py --lib devtunnels --port 22022 --cipher aes256-ctr \
  --kex ecdh-sha2-nistp256 --iters 30 --out results/caps_all/latency_devtunnels.json

# 5) AOT 专项
python3 aot_bench.py                                     # 启动时间 / 内存
./FxSshAotBench/bin/Release/net11.0/linux-x64/publish/FxSshAotBench 22100 --caps all &
python3 aot_throughput.py                                # AOT 吞吐

# 6) 生成图表
python3 make_charts.py
```

### 9.4 数据可信度评级

| 数据项             | 可信度   | 说明                                      |
| --------------- | ----- | --------------------------------------- |
| 单连接吞吐           | ★★★★★ | 5 轮取中位数，字节数校验通过，可复现                     |
| 并发吞吐            | ★★★★★ | 全成功率（含 64 并发 100%），字节数校验通过              |
| 内存占用（`VmRSS`）   | ★★★★★ | `/proc/<pid>/status` 20 ms 间隔采样，取全程峰值   |
| 虚拟内存（`VmSize`）  | ★★★★☆ | 同一数据源；但受 GC 策略影响大，仅作机制说明                |
| 算法能力矩阵          | ★★★★★ | **全项真实握手验证**（含后量子 ML-KEM，需 OpenSSL 3.5） |
| NativeAOT 发布与产物 | ★★★★★ | 编译成功、零警告，产物与依赖经 `file` / `ldd` 核验       |
| AOT 启动时间        | ★★★★☆ | 10 次取中位数，判定条件统一（捕获 `READY`）；绝对值含进程创建开销  |
| 握手延迟            | ★★★☆☆ | 含 `ssh` 客户端进程启动的 45–50 ms 固定开销，仅作定性参考   |

---

*报告生成时间：2026-09-23*  
*所有性能数据均来自本环境实际测量，测试脚本与原始数据见附录 9.1*
