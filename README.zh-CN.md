# nxnative × Nextendo Network：马力欧卡丁车 世界联机

[English](README.md)

> 本仓库（补丁、代码和说明）由 [Claude Code](https://claude.com/claude-code) 生成，仓库作者参与并在自己的设备上实测。

这是给 [nxnative](https://github.com/seedds/nxnative) 的补丁，让 **马力欧卡丁车 世界 1.8.0**（Switch 2，`0400C3F00006E000`）在 iOS 上通过 [Nextendo Network](https://nextendo.network) 联机。补丁做三件事：主机能真正联网，游戏需要的在线服务都可用，iOS 启动界面加上 Nextendo 登录。

在 `7a2f79bc` 上，nxnative 是离线运行的：nifm 永远没网，socket 只在进程内通信，SSL 和 DNS 都是空实现。这个补丁在旁边加了一个可选的联机模式，默认关闭。关闭时主机的行为和原来完全一样。

> **上游后来有了进展。** 现在的 `main` 已经有自己的可选联网模式（`DM_NETWORK=lan` / `online`），下面查清的几个问题上游也各自修好了，见[和上游 `main` 的关系](#和上游-main-的关系)。

## 现状

在 iPad Pro（M1，8 GB）上用马力欧卡丁车 世界 1.8.0 测过：

- Nextendo 登录、和真人匹配都正常。
- NAT 检测、中继、完整跑一场比赛、比赛中途退出都没问题。
- Nextendo 上的人很少，有时要等很久，或者匹配不到人。

没有测过：

- 其他游戏。
- macOS。主机部分不分平台，但登录界面只做在 iOS 启动界面里。

## 内容

| 文件 | |
|---|---|
| `patches/nextendo-online-mkw-7a2f79bc.patch` | 基于 nxnative `7a2f79bc`：主机的联网和在线服务，加上 iOS 启动界面的登录 |

不含任何游戏文件、密钥和令牌。client ID 也需要自己申请（见“设置”）。

## 打补丁和编译

```sh
cd nxnative
git checkout 7a2f79bc
git apply /path/to/patches/nextendo-online-mkw-7a2f79bc.patch
# 然后照常编译 0400C3F00006E000 的 iOS App
```

补丁会在 `dm/ios/Sources/` 新增 `NextendoLogin.swift`。

## 设置

1. **Nextendo 账号**：注册后要验证邮箱并绑定 Discord，否则服务器不允许联机。
2. **client ID**：
   - 在 Nextendo Developers 注册一个公开客户端应用（PKCE，不需要密钥）。
   - 权限只勾 **`game.matchmaking`**，请求了应用不允许的权限会报 scope 错误。
   - 回调地址是 `http://127.0.0.1:47830/callback`，Nextendo 接受任何本机端口。
3. **App 的环境变量**：在 App 的 `Documents/env.txt` 里写下面两行，也可以在编译时直接写进包里：
   ```
   DM_XC_NX_CLIENT=nxc_xxxxxxxxxxxx
   DM_XC_CORE_MASK=0x3f
   ```
   马力欧卡丁车 世界**必须**设 `DM_XC_CORE_MASK=0x3f`，不然退出联机时会闪退（原因见下文）。
4. **在 App 里**：
   - 启动界面最上面多了一节 **Online**。打开 **Online play (Nextendo)**，点 **Sign in to Nextendo**。
   - 登录在 Nextendo 官方页面进行，App 碰不到密码。登录信息存在钥匙串里，30 天有效，每次使用自动续期。
   - 点 **Play** 时，App 会先取当天的游戏令牌和网络配置。
   - 进游戏后照常进联机模式就行。

## 查清的问题

其中三个现在上游 `main` 已经修好了（见下一节）。

| 现象 | 原因 | 补丁的处理 |
|---|---|---|
| connect 之后游戏马上关掉 socket，报 2321-4992 | SDK 的 C 库（musl）把 errno 放在线程本地区域 +0x1d8，按 **Linux** 编号比较；主机记的是 BSD 编号，也没往那里写 | 联机时把错误码换成 Linux 编号写进去，`SO_ERROR` 也一样 |
| Pia 解析域名时闪退 | `nn::socket::GetAddrInfo`（C++ 的 `AddrInfo` 版本）是 **Linux** 字段顺序 | 这个接口按 Linux 顺序返回 |
| 改完后 gRPC 的解析线程闪退 | C 接口 `nnsocketGetAddrInfo` 是 **BSD** 顺序 | 两个接口分开处理 |
| STUN 成功后报网络错误，没有错误码 | 联机入口要求好友列表就绪 | 好友服务报告可用 |
| 比赛中途退出联机时闪退 | 主机回答的核心掩码是 `7`（3 个核），游戏的 NPDM 声明的是 0–5 号核。gRPC 按 3 个核分配统计数组，3–5 号核上的线程写到数组外面，踩坏了链表 | `DM_XC_CORE_MASK=0x3f`。上游 `main` 现在对所有 Switch 2 游戏都回答 `0x3f` |

## 和上游 `main` 的关系

截至 2026 年 12 月，`main` 已经有自己的可选联网功能。这个补丁做得比它早：

| 本补丁（基于 `7a2f79bc`） | `main` 上 |
|---|---|
| 真实 TCP/UDP socket | `DM_NETWORK=lan` / `online`（#3324） |
| Linux errno 写到线程本地区域 +0x1d8 | 写到游戏自己的 `__errno_location`（#3433） |
| 两种 addrinfo 顺序 | 系统 DNS，按 SDK 决定布局（#3504） |
| `DM_XC_CORE_MASK=0x3f` | Switch 2 报告 6 个应用核（`f0183b60a9`） |
| nifm 报告设备 IP | 报告默认路由走的网卡（#3436） |

第三方联机服务暂时不进 `main`。维护者的建议是把 Nextendo 的登录、证书、服务规则放在下游（#2589、#3257、#951）。所以这个仓库之后的打算是改成建在 `DM_NETWORK=online` 之上，只保留 Nextendo 相关的部分：

- 启动界面登录
- 域名规则
- CA 证书
- id token
- 好友可用

在那之前，照上面的说明在 `7a2f79bc` 上打补丁。

## 哪些是通用的，哪些要一个游戏一个游戏来

**通用**（理论上 Nextendo 支持的 NPLN 游戏都能用）：
- 真实 socket
- Linux errno
- 两种 addrinfo 顺序
- 域名规则
- CA 证书
- nifm / nsd / 网络时钟
- id token 里的 `nnex`
- 启动界面的登录

**每个游戏不同**（按现在的写法）：
- id token 里的 `aud`（游戏自己的客户端 ID，马车世界是 `ed9e2f05d286f7b8`）和 `tv`（版本号 `1.8.0`），现在写死在 `hle_account.c` 里，需要改成按游戏读取，比如从游戏配置里读。
- 游戏自己的联机前提条件。马车世界要求好友列表就绪，别的游戏可能检查别的东西。
- 服务器端：Nextendo 要支持这个游戏和这个版本。

所以加一个新游戏主要是补数据和测试，不一定要新写主机代码，但每个游戏都要有人实际试过。

## 致谢

- [Nextendo Network](https://nextendo.network)：联机服务，以及给模拟器和重编译项目的文档。
- [anarqz/mkwmp](https://github.com/anarqz/mkwmp)（GPL-3.0）：PC 版的马车世界联机，参考了它对 Nextendo 接口和游戏联机前提条件的说明，没有复制它的代码。
- [nxnative](https://github.com/seedds/nxnative)（MIT）。

## 许可

和 nxnative 一样用 MIT 许可，见 [LICENSE](LICENSE)。

本项目和任天堂、Nextendo Network 都没有关系。请使用自己合法 dump 的游戏。
