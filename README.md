# sing-box 多协议一键安装与管理脚本

一个面向 Linux 服务器的 sing-box 多协议部署工具，用于快速安装、配置和管理 sing-box、Cloudflare Argo 隧道及相关协议。

脚本默认部署：

- VLESS Reality
- VMess WebSocket（配合 Argo 隧道）
- Hysteria2
- TUIC v5
- WireGuard 出站

还可以通过菜单按需添加：

- AnyTLS
- SOCKS5
- Shadowsocks 2022

> 本项目是第三方部署脚本，与 sing-box、Cloudflare、Nginx 等项目的官方团队无关。请仅在你有权管理的服务器和网络上使用。

## 特性

- 自动识别 Linux 架构并下载对应组件
- 自动生成密钥、UUID、端口和 sing-box 配置
- 支持 systemd 和 Alpine OpenRC
- 支持 Cloudflare Argo 临时隧道和固定隧道
- 支持节点信息、二维码和多客户端订阅链接
- 支持服务启动、停止、重启和卸载
- 支持分流规则、自定义出站和额外协议管理
- 不执行系统软件升级，也不自动刷新软件源索引
- 不包含推广链接、社交群组链接或远程 SSH 工具箱

## 支持环境

### 推荐系统

| 系统 | 支持情况 | 软件管理方式 |
| --- | --- | --- |
| Debian / Ubuntu | 推荐 | `apt` + `systemd` |
| CentOS / Rocky Linux / AlmaLinux | 可用，建议使用仍受维护的版本 | `yum` 或 `dnf` + `systemd` |
| Fedora | 理论可用 | `dnf` + `systemd` |
| Alpine Linux | 可用，但需预先安装 Bash 和 curl | `apk` + OpenRC |

CentOS 7 已停止维护，不推荐使用。

### 推荐架构

- `x86_64` / `amd64`
- `aarch64` / `arm64`

脚本还声明支持 `i386`、`i686`、`armv7l` 和 `s390x`，但实际能否安装取决于第三方二进制下载服务是否提供对应文件。

### 运行要求

- 必须是 Linux 环境
- 必须使用 `root` 用户运行
- 必须使用 Bash
- 系统必须提供 `systemd` 或 Alpine `OpenRC`
- 软件管理命令必须是 `apt`、`dnf`、`yum` 或 `apk` 之一
- 需要访问外部网络以下载组件、订阅规则和连接 Cloudflare
- 云服务器安全组或上级防火墙需要放行实际使用的 TCP/UDP 端口

### 不支持或未适配

- Windows、macOS、Android、iOS
- OpenWrt
- Arch Linux、Manjaro、openSUSE
- 没有 `systemd` 或 `OpenRC` 的普通容器
- 未安装 Bash 的 BusyBox 环境

## 获取脚本

项目仓库地址：

<https://github.com/xiongjingqi30-sketch/sing-box>

```bash
git clone https://github.com/xiongjingqi30-sketch/sing-box.git
cd sing-box
```

也可以直接下载脚本：

```bash
curl -fsSL \
  https://raw.githubusercontent.com/xiongjingqi30-sketch/sing-box/main/sing-box-installer.sh \
  -o /tmp/sing-box-installer.sh
```

## 快速安装

### 一键运行

下面的命令会下载脚本、以 root 权限启动安装，并让安装后的 `sb` 命令始终从当前 GitHub 仓库获取最新脚本：

```bash
curl -fsSL https://raw.githubusercontent.com/xiongjingqi30-sketch/sing-box/main/sing-box-installer.sh -o /tmp/sing-box-installer.sh && sudo SINGBOX_INSTALLER_URL='https://raw.githubusercontent.com/xiongjingqi30-sketch/sing-box/main/sing-box-installer.sh' bash /tmp/sing-box-installer.sh
```

运行后进入交互菜单，选择：

```text
1
```

### 一键无交互安装

如果希望直接完成安装而不进入菜单，在命令末尾增加 `--install`：

```bash
curl -fsSL https://raw.githubusercontent.com/xiongjingqi30-sketch/sing-box/main/sing-box-installer.sh -o /tmp/sing-box-installer.sh && sudo SINGBOX_INSTALLER_URL='https://raw.githubusercontent.com/xiongjingqi30-sketch/sing-box/main/sing-box-installer.sh' bash /tmp/sing-box-installer.sh --install
```

### 安装流程

脚本安装期间会：

1. 检查 root 权限和系统架构。
2. 安装缺少的 Nginx、jq、tar、OpenSSL、lsof 等依赖。
3. 下载 sing-box、Argo 和二维码组件。
4. 生成 Reality 密钥、UUID、证书及协议配置。
5. 创建并启动 `sing-box` 和 `argo` 服务。
6. 生成节点信息、二维码和订阅链接。
7. 创建 `sb` 管理命令。

## 脚本参数

| 参数 | 说明 |
| --- | --- |
| 无参数 | 进入交互式管理菜单 |
| `-i`, `--install` | 无交互安装 sing-box |
| `-u`, `--uninstall` | 卸载 sing-box、Nginx 及相关服务 |
| `-c`, `--check` | 查看节点信息和订阅链接 |
| `-r`, `--restart` | 重新获取 Argo 临时隧道并更新订阅 |
| `-h`, `--help` | 显示帮助信息 |

安装完成后可以使用：

```bash
sb
sb -c
sb -r
sb -u
```

如果运行脚本时设置了 `SINGBOX_INSTALLER_URL`，`sb` 会作为在线入口，每次从指定地址获取脚本。未设置该变量时，`sb` 会运行安装时保存的脚本副本：

```bash
sudo SINGBOX_INSTALLER_URL="https://raw.githubusercontent.com/xiongjingqi30-sketch/sing-box/main/sing-box-installer.sh" \
  bash /tmp/sing-box-installer.sh
```

通过管道或 `/dev/fd` 方式直接执行脚本时，脚本无法可靠保存自身，因此会跳过 `sb` 快捷命令的创建。需要 `sb` 时请先下载脚本文件再运行，或设置 `SINGBOX_INSTALLER_URL`。

## 交互菜单

| 选项 | 功能 |
| --- | --- |
| `1` | 安装 sing-box |
| `2` | 卸载 sing-box |
| `3` | 启动、停止或重启 sing-box |
| `4` | 管理 Argo 临时隧道或固定隧道 |
| `5` | 查看节点信息、二维码和订阅链接 |
| `6` | 修改端口、UUID、目标域名等节点配置 |
| `7` | 管理节点订阅 |
| `8` | 管理 WARP、规则分流、全局出站和自定义代理出站 |
| `9` | 增加或删除 SOCKS5、AnyTLS、Shadowsocks 2022 协议 |
| `0` | 退出脚本 |

## 可选环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `PORT` | 随机端口 | VLESS Reality 监听端口，相关协议端口会依次顺延 |
| `ARGO_PORT` | `8001` | 本地 Argo/VMess WebSocket 端口 |
| `CFIP` | `cdns.doon.eu.org` | 生成节点时使用的 Cloudflare 优选地址 |
| `CFPORT` | `443` | 生成节点时使用的 Cloudflare 端口 |
| `SINGBOX_INSTALLER_URL` | 空 | `sb` 快捷命令在线获取脚本时使用的地址 |

示例：

```bash
sudo PORT=23443 ARGO_PORT=18001 bash /tmp/sing-box-installer.sh --install
```

## 安装后的文件与服务

| 路径或服务 | 用途 |
| --- | --- |
| `/etc/sing-box/` | 程序、配置、证书和节点信息 |
| `/etc/sing-box/conf/` | sing-box JSON 配置目录 |
| `/etc/sing-box/sb.log` | sing-box 日志 |
| `/etc/sing-box/argo.log` | Argo 日志 |
| `/etc/systemd/system/sing-box.service` | systemd 下的 sing-box 服务 |
| `/etc/systemd/system/argo.service` | systemd 下的 Argo 服务 |
| `/etc/init.d/sing-box` | Alpine OpenRC 服务 |
| `/etc/init.d/argo` | Alpine OpenRC 服务 |
| `/etc/nginx/conf.d/sing-box.conf` | Nginx 配置 |
| `/usr/bin/sb` | 管理脚本快捷命令 |

常用检查命令：

```bash
systemctl status sing-box
systemctl status argo
```

Alpine：

```bash
rc-service sing-box status
rc-service argo status
```

## 防火墙和端口

脚本会尝试通过 `iptables`、`firewalld` 等工具处理本机端口，但不会修改云服务商安全组。

部署完成后需要自行确认：

- VLESS Reality 使用的 TCP 端口已放行
- Hysteria2 使用的 UDP 端口已放行
- TUIC 使用的 UDP 端口已放行
- 增加额外协议时，其对应端口已放行
- 使用固定 Argo 隧道时，Cloudflare Tunnel 的端口和服务配置一致

如果服务器位于 NAT 后，还需要在云平台或路由器上设置端口映射。

## 软件依赖行为

为减少对现有系统的影响，本脚本已移除以下自动操作：

- `apt upgrade`
- `dnf update`
- `yum update`
- `apk upgrade`
- `apt update`
- `dnf/yum makecache`
- `apk update`
- CentOS 下自动升级 `ca-certificates`

脚本只会在功能需要时调用 `apt install`、`dnf install`、`yum install` 或 `apk add` 安装缺失依赖。

如果系统是最小化镜像且软件包索引为空，安装缺失依赖可能失败。此时需要由管理员自行刷新软件源，例如 Debian/Ubuntu 执行 `apt update`，Alpine 执行 `apk update`，然后重新运行脚本。

启动安装前还应确保 `curl`、Bash 和基础网络命令已经存在。最小化 Alpine 可先执行：

```bash
apk add --no-cache bash curl
```

## 第三方网络依赖

当前脚本仍会访问以下第三方服务或开源资源：

- `<架构>.eooce.com`：下载 sing-box、Argo 和 qrencode 二进制文件
- `sublink.eooce.com`：将节点配置转换为 Clash/Mihomo、sing-box 和 Surge 订阅链接
- Cloudflare：提供 Argo 隧道及 WireGuard 出站连接
- GitHub 与 `main.ssss.nyc.mn`：下载分流规则集
- `ip.sb`、`ipinfo.io`、`ipapi.co` 等：查询 IP 或运营商信息

这些地址属于第三方服务，不是本仓库自建服务。它们的可用性、隐私政策、二进制内容和长期稳定性不受本仓库控制。脚本中也可能因功能需要继续出现这些域名。

## 安全提示

- 脚本以 root 权限运行，并会修改系统服务、Nginx、防火墙和 `/etc`。
- sing-box、Argo、qrencode 从第三方地址下载，脚本没有校验文件哈希或数字签名。
- 自动生成订阅链接时，服务器地址和配置信息会被发送到第三方订阅转换服务。
- 分流规则会从远程地址下载。
- 原脚本会将 `/etc/sing-box` 设置为较宽权限；如自行部署，建议根据实际读写需求收紧目录和私钥权限。
- 在生产环境使用前，建议审查完整脚本，并固定和校验下载的二进制文件。
- 不要通过公共、未知或来路不明的 fork 直接执行高权限脚本。

## 卸载

交互方式：

```bash
sudo bash /tmp/sing-box-installer.sh
```

选择 `2`，按提示确认。

或者：

```bash
sudo sb -u
```

脚本会停止并删除相关服务和 `/etc/sing-box`，具体是否卸载 Nginx 取决于所选卸载方式和提示。

## 常见问题

### 提示必须在 root 下运行

使用 `sudo -i` 切换到 root，或通过 `sudo bash 脚本路径` 运行。

### 提示 Unsupported init system

系统既没有可用的 `systemctl`，也没有 `rc-update`。请更换为受支持的 systemd 或 Alpine OpenRC 系统。

### 依赖安装失败

脚本不会自动刷新软件源索引。先根据系统手动刷新索引，再重新运行脚本。

### 节点无法连接

依次检查服务状态、日志、脚本分配的端口、本机防火墙和云服务商安全组。Hysteria2 和 TUIC 使用 UDP，TCP 端口放行不能替代 UDP 放行。

### 没有生成 sb 命令

通过管道或进程替换运行脚本时不会保存脚本副本。下载脚本到本地后重新运行，或设置 `SINGBOX_INSTALLER_URL`。

### Argo 临时隧道失效

临时隧道域名可能变化，可执行 `sudo sb -r` 或选择菜单中的 Argo 管理功能重新获取。生产环境建议配置自己的固定隧道。

## 免责声明

本项目按“现状”提供，不保证第三方下载地址、协议实现、订阅转换服务或网络线路持续可用，也不对因使用本脚本造成的配置损坏、服务中断、数据丢失或合规问题承担责任。

使用前请确认所在地区的法律法规、服务器供应商条款以及目标网络的使用政策。请勿将本脚本用于未经授权的网络访问。

## 许可证

仓库维护者应根据代码来源和实际授权情况添加 `LICENSE` 文件。对于脚本下载的第三方软件，请分别遵守其各自许可证；仅声明本仓库许可证不能替代第三方许可证。
