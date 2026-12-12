OverTLS 独立服务器一键安装脚本

这是为 Ubuntu 编写的安装与管理脚本，**不是重新实现一个 OverTLS 协议程序**。代理核心来自官方项目：

- https://github.com/ShadowsocksR-Live/overtls
- 默认固定版本：`v0.3.18`

脚本不连接、不安装到你的博客服务器；需要你下载后在目标服务器运行。

## 1. 兼容范围——不能承诺“所有版本、所有 CPU”

| 项目 | 处理方式 |
|---|---|
| 操作系统 | Ubuntu 20.04 及以后版本，有运行中的 systemd、可用的 apt 软件源 |
| Intel / AMD 64 位 | 上游 `x86_64-unknown-linux-musl` |
| ARM64 / AArch64 | 上游 `aarch64-unknown-linux-musl` |
| ARMv7 | 上游 `armv7-unknown-linux-musleabihf` |
| 其他架构 | 明确报错停止，不下载错误架构，不自行执行未经验证的源码构建 |
| 老 Ubuntu、EOL 软件源 | 不自动修改 old-releases 源；20.04 以前拒绝安装。20.04 等旧版本的扩展安全维护须自行安排 |
| Docker、无 systemd 的 WSL、chroot | 不支持此脚本部署方式 |
| 网络 | 本版监听 IPv4。需要公网 IPv4、指向它的域名 A 记录；IPv6-only 不在本版支持范围 |

musl 包有助于降低 glibc 版本差异，但不能解决所有内核、CPU 指令集、内存、虚拟化和系统依赖问题。脚本会先执行核心程序版本检查，失败即停止；这也不等于对所有 CPU 负载路径做了验证。

**未在各个 Ubuntu/CPU 实机上完成全矩阵安装测试，不能保证全平台可用。** ARM64/ARMv7 包根据上游发布信息适配，未在本次环境实机运行。

## 2. 准备条件

1. 自己拥有或被授权管理的独立服务器，可通过 SSH 登录并执行 sudo。
2. 一个域名，例如 `proxy.example.com`，其 A 记录直接指向服务器公网 IPv4。
3. 如果 DNS 托管在 Cloudflare，本脚本的独立直连方案应使用 **DNS only / 灰色云朵**，不是通过橙色代理回源。删除指向其他主机或无法使用的 AAAA 记录。
4. 默认 TCP/9443 未被占用；若已占用可在安装时填写其他端口。
5. 在本机防火墙及云平台安全组放行你选择的 TCP 端口。脚本**不会自动更改防火墙或安全组**。
6. 若选自动证书，需要可从公网访问且本机空闲的 TCP/80，用于首次签发和后续续期。脚本不会停止现有 Nginx/Apache 来抢占端口。

> 不要为了部署代理，直接修改正在运行博客的域名代理状态。本脚本面向独立服务器与独立代理域名。

## 3. 一键安装

下载 `overtls-setup.sh`，通过 SFTP/SSH 上传到目标服务器，例如放到当前用户目录。先阅读脚本，再运行：

```bash
sudo bash ./overtls-setup.sh
```

这条命令先显示菜单：

```text
1. 安装 OverTLS
2. 卸载 OverTLS
3. 查看配置（JSON，含密钥）
4. 升级服务端
5. 退出
```

输入 `1` 后才会开始交互安装，询问：

- 服务器域名；
- 公网 TLS TCP 端口，默认 **9443**（回车采用，仍可手动更改）；
- 证书方式：`1` 自动申请 Let's Encrypt，或 `2` 使用已有证书；
- 自动证书需要你填写邮箱并确认协议；已有证书需要你填写证书和私钥文件路径；
- 访问密钥：`1` 自动生成，或 `2` 手动输入并重复确认。手动密钥要求 24–128 位字母、数字、下划线或短横线，输入不回显。请使用密码管理器生成的随机字符串，而非生日等易猜内容。

上述安装提问均为中文，不会内置你的域名、邮箱或访问密钥。OverTLS 此模式不需要传统用户名/密码；秘密隧道路径是实际访问凭据。脚本创建的 Linux 服务账户只是内部低权限运行账户，不是给客户端登录用的用户名。

脚本会识别 CPU、安装依赖、从官方发布页下载、校验 SHA256、创建专用低权限用户、生成随机隧道路径、设置 systemd 开机启动和证书检查定时器，并检查本机 TLS 访问。

它不会自动安装客户端到手机，也不会自动开通云安全组。首次运行需要 apt、GitHub，以及自动证书模式下的 ACME 服务可达。

### 模式 1：自动申请证书

填写域名和邮箱，并明确同意 Let's Encrypt 订户协议。使用 certbot 的 standalone HTTP-01 验证，不修改网站配置。

- 原始证书：`/etc/letsencrypt/live/overtls-你的域名/`
- 每日定时尝试续期并同步到程序专用目录。
- 端口 80 未来仍需空闲、可公网访问。
- DNS 解析或验证失败时会停止，不关闭证书校验、不降级成明文。

### 模式 2：使用已有证书

输入原始 fullchain PEM 证书和未加密 PEM 私钥的绝对路径。脚本检查：

- 证书格式和剩余有效期；
- 是否匹配域名；
- 是否能连接到系统信任的公网根证书；
- 是否与私钥配对。

**Cloudflare Origin CA 源站证书、自签证书不适合本脚本的普通客户端直连场景，默认拒绝安装。** 这与博客放在 Cloudflare 代理后使用源站证书不同。脚本不会开启客户端 `dangerous_mode` 或跳过验证。

原始文件不被覆盖。已有证书仍需你原有的签发工具负责续期；本脚本每天从原路径检查并同步新的有效证书。

证书变更后的同步会重新启动代理服务，可能短暂中断现有连接。

## 4. 客户端使用与保密

安装成功后，安装结束会直接输出包含 `tunnel_path`、`server_settings`、`client_settings` 的完整 JSON，保存为 `/etc/overtls-oneclick/config.json`，权限为 0600；不会输出 SSR 链接。服务端和客户端都能使用这种组合格式，各自读取对应部分。证书字段只包含服务器文件路径，不包含私钥内容。

单独的客户端配置仍保存在：

```text
/etc/overtls-oneclick/client.json
```

该文件只允许 root 读取。可以用支持 OverTLS 的客户端导入相应配置。不同 GUI 客户端的支持情况和字段界面可能不同，不保证所有通用代理客户端都支持。

重新显示并保存完整 JSON 配置：

```bash
sudo overtls-oneclick share
```

这会显示包含访问凭据的 JSON 配置，**不要把它贴到公开博客、截图、群聊或工单中**。隧道路径本身就是此默认模式的访问凭据，知道路径的人可能使用你的代理。

在安装有相应版本 OverTLS 的本地电脑运行：

```bash
overtls-bin -r client -c client.json
```

本地监听为 `127.0.0.1:1080`，支持 mixed HTTP/SOCKS 入口。可用下列方式测试：

```bash
curl --proxy socks5h://127.0.0.1:1080 https://example.com/
```

导入软件必须明确支持 OverTLS JSON；不同 GUI 客户端的导入格式可能不同。网址字段使用普通字符串，不要混入 Markdown 链接语法。

## 5. 管理命令

```bash
# 状态及监听端口
sudo overtls-oneclick status

# 重新启动
sudo overtls-oneclick restart

# 手动触发续期/同步（不会无条件强制重新签发）
sudo overtls-oneclick renew

# 查看日志
sudo journalctl -u overtls-oneclick -n 100 --no-pager

# 查看证书定时器
systemctl list-timers overtls-oneclick-renew.timer

# 显示完整 JSON 配置：注意保密
sudo overtls-oneclick share

# 卸载：需要再次确认
sudo overtls-oneclick uninstall
```

安装器不会无人值守自动升级代理核心。菜单 `4` 或 `sudo overtls-oneclick upgrade` 可以查询官方最新稳定版本、确认后升级；默认首次安装仍固定下述版本。默认 v0.3.18 的三个架构包含固定 SHA256，并同时核对 GitHub 发布元数据。若明确选择其他版本，可在首次安装前设置：

```bash
sudo env OVERTLS_VERSION=vX.Y.Z bash ./overtls-setup.sh
```

将 `vX.Y.Z` 替换为实际存在的稳定版本；其他版本未回归测试，必须有上游 SHA256 元数据，否则停止。GitHub 校验和能检查下载一致性，不是独立第三方签名或供应链绝对安全保证。

重复执行安装会拒绝覆盖已有目录，不会擅自更换隧道路径和证书。想重新安装时，先导出并安全保存配置，再明确卸载；新安装会生成新的隧道凭据，需要重新导入客户端。

## 6. 文件与服务

| 内容 | 位置 |
|---|---|
| 核心程序 | `/usr/local/lib/overtls-oneclick/overtls-bin` |
| 服务端配置 | `/etc/overtls-oneclick/server.json` |
| 客户端配置 | `/etc/overtls-oneclick/client.json` |
| 组合 JSON 导出 | `/etc/overtls-oneclick/config.json` |
| 受保护的证书/私钥副本 | `/etc/overtls-oneclick/fullchain.pem`、`privkey.pem` |
| 安装元数据 | `/etc/overtls-oneclick/install.json` |
| 管理脚本 | `/usr/local/sbin/overtls-oneclick` |
| 静态默认页 | `/var/lib/overtls-oneclick/site/` |
| 专用账户 | `overtls-oneclick`，不可交互登录 |

服务为 `overtls-oneclick.service`、`overtls-oneclick-web.service`、`overtls-oneclick-renew.timer`。非隧道请求转发到仅监听 `127.0.0.1` 的本地静态页面，端口从 18080–18199 中选取，不需要向公网开放这个本地端口。

卸载只删除这套安装器管理的目录、账户和服务；不删除你提供的原始证书/私钥、certbot 证书及账户，也不卸载 apt 包或改变防火墙。这些保留项仍可能含私钥，若不再需要应自行核对后处理。

## 7. 常见问题

- **9443 被占用**：选择其他公网端口，或自行规划现有服务；脚本不会停止、覆盖 Nginx。
- **证书申请失败**：检查域名 A 记录、公网 TCP/80、云安全组、残留 AAAA 和 DNS 代理状态。
- **提示证书不匹配/不受信任**：检查配套私钥、证书完整链与域名，不要通过关闭验证绕过。
- **本机检查通过，客户端仍连不上**：本机检测不等于公网可达，检查安全组、UFW、实际 DNS 和客户端配置。
- **安装失败后重试**：若已经创建本安装器目录，会停止自身服务并保留文件供排查；运行 `sudo bash ./overtls-setup.sh uninstall` 明确清理后再重试。已安装的 apt 依赖、申请的证书不会自动回滚。
- **证书续期失败**：查看 `sudo journalctl -u overtls-oneclick-renew.service`；自动模式依赖 TCP/80，可调整主机环境后手动 renew。
- **UDP 功能**：上游有 UDP 转发功能，但本次集成测试只验证 TCP；不宣称所有 UDP 应用均可用。服务端公网入口按本部署为 TCP/TLS，不应据此盲目开放 UDP/9443。

## 8. 实际测试范围

已完成：Bash 语法检查、ShellCheck warning 级检查、端口输入/占用检测、错误系统拒绝测试，以及下载并验证官方 x86_64 musl 核心后进行的本地 TLS、HTTP fallback 和 SOCKS5 TCP 隧道集成测试。

已在X86、arm64服务器上测试完成安装。

请仅在你拥有或获授权的环境中使用，遵守适用法律和服务商使用条款。

### 修订：安装末尾默认页 404

已修正默认 index.html 因 umask 077 被创建为仅 root 可读的问题，新版明确设置公开页面为 0644。私钥、配置和目录访问限制没有放宽。旧安装可仅修正该 HTML 文件权限并重新启用三个服务/定时器，不必重签证书或卸载。

### 不同客户端配置字段

导出 JSON 同时保留新版 listen URI 和旧版 listen_host/listen_port/listen_user/listen_password，以处理旧核心缺少字段的解析错误。这不保证所有版本之间的传输协议兼容，未在 v2rayN 实机验证。若仍不能连接，需要检查 v2rayN 实际调用的 OverTLS 核心版本及双方协议兼容性；不能将本地监听密码误认为服务端访问密码。


## 9. 菜单版管理与升级

不带参数运行脚本默认显示 1–5 菜单；输入错误选项会重新提示，操作成功、取消或失败后返回菜单。每个操作在独立子进程执行，保留错误停止与回滚逻辑；不因菜单捕获退出码而忽略安装命令失败。

```bash
# 新下载脚本：进入菜单
sudo bash ./overtls-setup.sh

# 安装了菜单版后的入口
sudo overtls-oneclick

# 保留不经菜单的显式命令
sudo bash ./overtls-setup.sh install
sudo bash ./overtls-setup.sh uninstall
sudo bash ./overtls-setup.sh share
sudo bash ./overtls-setup.sh upgrade
```

升级选项只处理本安装器管理且当前运行正常的服务。默认查询上游最新稳定版，显式 `OVERTLS_VERSION` 可指定目标。下载仍要通过 SHA256 与可执行检查，不支持的架构或不完整发布会停止。升级不重新生成访问密钥，不改变 server/client 配置、端口和证书。

替换前将核心、配置、元数据和管理脚本备份到 `/var/backups/overtls-oneclick/upgrade-时间-进程号/`，权限仅 root 可访问。更新后重启服务并检查本机 TLS 与默认页；升级提交前发生错误或正常收到 INT/TERM 信号，会尝试恢复旧核心、元数据和旧管理脚本并重新启动服务。断电、SIGKILL、磁盘故障等无法保证自动回滚，备份保留以便手动恢复。

本机健康检查不验证新旧版本与手机/桌面客户端的传输协议兼容性，升级后仍需实际连接测试。服务重启会中断连接。备份保留旧访问凭据与私钥副本，**不要放入网站目录或公开分享**；卸载不会自动清除这些备份。

若已是官方最新版本，选项 4 显示“你使用的是最新版本，没有可用的升级。”，不替换核心、不重启服务、不修改管理脚本。若当前版本高于官方稳定版，不自动降级。接口 404、限流、断网或无效响应都会明确提示无法检查更新，不会误报最新版。只运行下载后的菜单不会自动升级系统或代理核心。

本次菜单/升级验证使用了隔离目录和模拟的下载、服务控制、健康检查，验证选择分发、失败后返回菜单、卸载删除管理入口后菜单继续使用，以及升级成功提交/失败回滚和原凭据不变；未在真实 Ubuntu 上进行生产升级演练。

## 默认9443端口修订

新版新安装时回车采用9443，生成的`server.json`中`server_settings.listen_port`和`client.json`中`client_settings.server_port`同步采用9443。客户端本地SOCKS/HTTP监听仍为1080，不应改为9443；本地fallback端口保持原逻辑。请在主机防火墙及云安全组放行TCP/9443。自动证书仍需要TCP/80，不是把验证端口改成9443。

本脚本的代理域名继续使用Cloudflare灰云直连。普通橙云不支持HTTPS 9443，不能直接套用其他站点的橙云配置。

**已安装服务不会因替换脚本或升级核心而切换端口。** 不要对已安装服务重复执行安装；迁移已有端口需要同时调整服务端、客户端、安装元数据和防火墙，保留密钥及证书并安排短暂重启。本修订只改变新安装默认值，未操作远程服务器。
