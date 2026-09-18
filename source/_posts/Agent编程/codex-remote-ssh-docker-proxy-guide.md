---
title: 在远程 VS Code 和 Docker 容器中使用 Codex：本地代理与登录配置
permalink: posts/codex-remote-ssh-docker-proxy/
tags:
  - Codex
  - VS Code
  - Remote-SSH
  - Docker
  - SSH
  - 代理
categories:
  - Agent编程
description: >-
  将 Windows 本地代理通过 SSH 转发给远程 Linux 和 host 网络 Docker 容器，配置 VS Code Codex 扩展及
  CLI，使用设备代码完成登录，并排查代理、端口和环境变量问题。
toc: true
toc_number: false
katex: false
mathjax: false
mermaid: false
top_img: false
abbrlink: 27233
date: 2026-09-18 14:20:00
updated: 2026-09-18 14:20:00
---

在 Windows 上能访问 Codex，连接远程服务器或进入 Docker 容器之后却无法登录，通常需要分别处理两件事：**让实际运行 Codex 的进程能够访问外网，以及让登录流程顺利完成。**

本文使用 Windows 本地 HTTP 代理，通过 SSH 将代理提供给远程 Linux；再以名为 `ltc` 的 Docker 容器为例，说明如何在容器内使用 Codex。推荐使用设备代码登录，省去浏览器回调端口的转发。

**验证边界：** 本文整理于 2026 年 9 月，核对过 Codex `0.154.0-alpha.6.2` 的启动实现，以及 VS Code 扩展读取 `http.proxy` 的行为。在 Linux 宿主机和 host 网络容器中，通过该隧道请求认证发现端点均返回 HTTP 200。账号授权仍需用户本人完成；连通性测试不能代替登录状态和实际对话验证。

<!-- more -->

## 1. 先分清三个运行位置

| 位置 | 本文中的作用 | 需要配置的内容 |
| --- | --- | --- |
| Windows 本地电脑 | 运行代理、SSH 客户端和浏览器 | 本地代理端口、SSH 隧道 |
| 远程 Linux 宿主机 | 运行 VS Code Remote-SSH 服务和宿主机上的 Codex | 远程 VS Code 设置或 Codex 环境变量 |
| Docker 容器 `ltc` | 运行容器内的 VS Code 服务和 Codex | 容器内的扩展、代理设置和登录状态 |

这里假设本地代理提供 **HTTP 或 mixed 代理端口 `127.0.0.1:7890`**。如果使用的是其他端口，请替换命令；如果只有 SOCKS 端口，不能直接把它当成 HTTP 代理使用。系统 VPN 的虚拟网卡也不一定提供这个 HTTP 端口。

示例服务器地址 `203.0.113.10` 是文档占位地址，SSH 用户名使用 `dev`，连接别名使用 `dev-server`。使用前替换成自己的地址和用户。

两种端口转发的方向不同：

```text
访问外网：
远程 Codex → 远程 127.0.0.1:7890
           → SSH RemoteForward / -R
           → Windows 127.0.0.1:7890 → 外网

普通浏览器登录的回调（可选）：
Windows 浏览器 → Windows localhost:1455
               → SSH LocalForward / -L
               → 远程 localhost:1455 → Codex 登录进程
```

`7890` 负责代理出网，`1455` 负责普通网页登录的本地回调。**设备代码登录 `codex login --device-auth` 不需要转发 `1455`。** 设备代码登录的可用性取决于账号或工作区设置，详见 [Codex 官方认证文档](https://developers.openai.com/codex/auth/#login-on-headless-devices)。

## 2. 在 Windows 建立一条专用代理隧道

### 2.1 确认本地代理正在监听

在 Windows PowerShell 中运行：

```powershell
Get-NetTCPConnection -State Listen -LocalPort 7890
```

应该能看到本地监听。也可以直接通过代理发起请求：

```powershell
curl.exe --proxy http://127.0.0.1:7890 --noproxy localhost,127.0.0.1,::1 --connect-timeout 5 --max-time 20 -sS -o NUL -w "http=%{http_code} connect=%{http_connect}\n" https://auth.openai.com/.well-known/openid-configuration
```

本文环境中的正常结果为 `http=200 connect=200`。`connect=200` 表示 HTTP 代理接受了 CONNECT 请求；最终请求是否成功还要看 `http`。测试显式指定 `--noproxy`，避免已有 `NO_PROXY` 环境变量让认证域名绕过代理。

### 2.2 配置普通 SSH 连接

编辑 Windows 用户目录下的 `.ssh/config`，例如 `%USERPROFILE%\.ssh\config`，加入或合并：

```sshconfig
Host dev-server
    HostName 203.0.113.10
    User dev
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

这份主流程配置不包含端口转发。VS Code 使用 `Remote-SSH: Connect to Host...` 连接 `dev-server` 即可。

### 2.3 让一个独立 SSH 连接维护代理转发

在 Windows PowerShell 中执行，保持该窗口运行：

```powershell
ssh -NT -o ExitOnForwardFailure=yes -R 127.0.0.1:7890:127.0.0.1:7890 dev-server
```

这里的第一个 `127.0.0.1:7890` 是远程 Linux 上的监听地址，后一个是 Windows 上 SSH 客户端连接的代理地址。`-N` 不执行远程命令，`-T` 不分配终端；命令保持前台运行且没有输出是正常现象。

**同一个远程监听端口只由一条隧道维护。** 如果此前已在这个 Host 条目中配置 `RemoteForward 7890 127.0.0.1:7890`，改用本方案时应移除对应条目，并关闭旧的转发连接，避免手动命令与配置重复。VS Code 可能建立多条 SSH 连接，将固定端口转发交给独立连接更容易排查。

`ExitOnForwardFailure=yes` 可以让监听建立失败时立即退出，但不能保证本地代理或最终网站可用，仍需执行下一节的请求测试。参见 [OpenSSH 的转发失败处理说明](https://man.openbsd.org/ssh_config#ExitOnForwardFailure)。

### 2.4 原来 SSH 配置中的几行是什么意思

下面是另一种把转发写入 SSH 配置的形式，用于理解已有配置；**不要与上面的专用隧道同时使用相同端口**：

```sshconfig
RemoteForward 127.0.0.1:7890 127.0.0.1:7890
LocalForward 127.0.0.1:1455 127.0.0.1:1455
ServerAliveInterval 60
ServerAliveCountMax 3
```

| 配置 | 用途 |
| --- | --- |
| `RemoteForward` | 将远程端口接到本地代理，供远程 Codex 出网 |
| `LocalForward` | 将本地端口接到远程登录回调，只有需要该回调时才配置 |
| `ServerAliveInterval 60` | 连接无数据时，按该间隔发送保活消息 |
| `ServerAliveCountMax 3` | 达到连续未响应的保活阈值后断开连接 |

保活不能自动重连。电脑休眠、VPN 切换或网络断开后，可能需要重新运行隧道命令。

## 3. 在远程宿主机验证代理

以下命令在远程 Linux 上运行：

```bash
ss -lntp 'sport = :7890'

curl --proxy http://127.0.0.1:7890 \
  --noproxy localhost,127.0.0.1,::1 \
  --connect-timeout 5 --max-time 20 \
  -sS -o /dev/null \
  -w 'http=%{http_code} connect=%{http_connect}\n' \
  https://auth.openai.com/.well-known/openid-configuration
```

应看到远程环回监听，以及请求成功的 HTTP 状态。`ss -p` 显示其他用户的进程信息时可能需要管理员权限；只确认监听可用 `ss -lnt`。

如果没有 `ss`，Debian/Ubuntu 安装 `iproute2`，RHEL/CentOS 系列安装 `iproute`：

```bash
# Debian / Ubuntu
sudo apt-get update
sudo apt-get install -y iproute2

# RHEL 系列，按系统选择 dnf 或 yum
sudo dnf install -y iproute
```

本文路径使用 SSH 的环回转发，不要求本地代理开启“允许局域网连接”。服务器默认 `GatewayPorts=no` 会限制远程转发的监听范围；如果管理员改成 `yes`，可能强制通配地址监听，因此仍应检查实际监听地址。不要为这条 host 网络容器路径开启 `GatewayPorts=yes`。参见 [OpenSSH 服务端配置](https://man.openbsd.org/sshd_config#GatewayPorts)。

如果远程 `7890` 已被其他连接占用，可以换一个远程端口，例如：

```powershell
# Windows PowerShell：远程改用 17890，本地代理仍是 7890
ssh -NT -o ExitOnForwardFailure=yes -R 127.0.0.1:17890:127.0.0.1:7890 dev-server
```

此时远程和容器中的代理地址都应改成 `http://127.0.0.1:17890`。

## 4. 让远程 VS Code 的 Codex 使用代理

### 4.1 配置当前远程窗口的设置

确认 VS Code 已连接 `dev-server`，在命令面板打开 `Preferences: Open Remote Settings (JSON)`，向已有 JSON 合并：

```json
{
  "http.proxy": "http://127.0.0.1:7890"
}
```

保留其他设置，然后执行 `Developer: Reload Window`，重新启动 Codex 扩展。应修改远程设置，而不是只修改 Windows 本地设置或将这项机器配置提交到项目的 `.vscode/settings.json`。

核对的 Codex 扩展实现会读取 VS Code 的 `http.proxy`，将其作为 `HTTP_PROXY` 和 `HTTPS_PROXY` 传给后端。OpenAI 维护者也说明过这一支持方式，参见 [代理配置讨论](https://github.com/openai/codex/discussions/5471)。如果升级后行为有变化，应结合当前扩展版本复核。

### 4.2 终端里的 `export` 适合验证 CLI

如果从终端直接启动 Codex，可以在同一个 Bash 会话中设置：

```bash
export HTTP_PROXY=http://127.0.0.1:7890
export HTTPS_PROXY=http://127.0.0.1:7890
export http_proxy="$HTTP_PROXY"
export https_proxy="$HTTPS_PROXY"
export NO_PROXY=localhost,127.0.0.1,::1
export no_proxy="$NO_PROXY"
```

`HTTPS_PROXY` 的值仍是 `http://...`，因为这里连接的是提供 CONNECT 隧道的 HTTP 代理。这不代表关闭目标 HTTPS 连接的 TLS 校验。

这些变量只影响当前 shell 后续启动的子进程，不能修改已经运行的 VS Code 扩展进程。出现“终端 curl 正常，插件依然失败”时，应检查两者是否真的使用了相同代理。

### 4.3 可选：在 Codex 自己的 `.env` 中保存配置

如果希望这个运行用户的 CLI 和扩展后端启动时都读取代理，可以使用 Codex 配置目录中的 `.env`。先确定目录：

```bash
CODEX_CONFIG_DIR="${CODEX_HOME:-$HOME/.codex}"
mkdir -p "$CODEX_CONFIG_DIR"
touch "$CODEX_CONFIG_DIR/.env"
chmod 600 "$CODEX_CONFIG_DIR/.env"
printf '%s\n' "$CODEX_CONFIG_DIR/.env"
```

用编辑器打开打印出的文件，合并下面的键；已经存在的同名键应更新，避免反复追加：

```dotenv
HTTP_PROXY=http://127.0.0.1:7890
HTTPS_PROXY=http://127.0.0.1:7890
http_proxy=http://127.0.0.1:7890
https_proxy=http://127.0.0.1:7890
NO_PROXY=localhost,127.0.0.1,::1
no_proxy=localhost,127.0.0.1,::1
```

这是 **`$CODEX_HOME/.env`，默认是当前运行用户的 `~/.codex/.env`**，不是工作项目里的任意 `.env`。root 用户默认路径为 `/root/.codex/.env`。如果已有 `NO_PROXY` 包含内网域名，应保留需要直连的条目。

**版本说明：** Codex `0.154.0-alpha.6.2` 的启动代码会读取该文件，忽略其中以 `CODEX_` 开头的变量，并用其他键覆盖已有同名环境变量。因此不能在此文件中设置 `CODEX_HOME` 本身；如果同时配置了 VS Code `http.proxy`，两处代理地址应保持一致。配置后重新启动 Codex；使用扩展时可执行 `Developer: Reload Window`。这一行为有 [固定版本源码依据](https://github.com/openai/codex/blob/b5bffd3ec4db487e7e3dec59663875b0ef7b72ca/codex-rs/arg0/src/lib.rs#L299-L323)，其他版本使用前应复核。

## 5. 使用设备代码登录

### 5.1 找到正在使用的 Codex CLI

在实际运行 Codex 的环境中执行：

```bash
command -v codex
codex --version
```

如果已经安装 CLI，可以直接运行后续 `codex` 命令。如果只有 VS Code 扩展，终端找不到 `codex` 不代表扩展缺失。

在目标远程或容器的 VS Code 终端中，可以用以下命令定位扩展目录：

```bash
code --locate-extension openai.chatgpt
```

检查该目录下的 `bin/`，选择与 `uname -m` 对应的 Linux 二进制。本文验证的 ARM64 环境使用 `bin/linux-aarch64/codex`。也可以在默认的 VS Code Server 扩展目录中列出候选路径：

```bash
find "$HOME/.vscode-server/extensions" -type f \
  -path '*/openai.chatgpt-*/bin/*/codex'
```

选择当前使用的扩展版本和 CPU 架构，把实际完整路径代入：

```bash
CODEX_BIN='/替换为实际扩展目录/bin/linux-aarch64/codex'
"$CODEX_BIN" --version
"$CODEX_BIN" login --device-auth
```

扩展内部目录可能随版本变化，不应把某个版本号写死在长期脚本里。自定义 VS Code Server 安装目录时，优先使用定位命令。参见 [VS Code 远程排障文档](https://code.visualstudio.com/docs/remote/troubleshooting)。

### 5.2 完成授权并确认状态

已有 CLI 时，在远程终端执行：

```bash
codex login --device-auth
```

按终端提示，在 Windows 浏览器中打开给出的官方登录地址，登录自己的账号并输入本次设备代码。不要把设备代码或凭据贴到公开文章、Issue 或聊天记录中。

如果账号提示设备代码登录未启用，按官方文档在 ChatGPT 安全设置中启用；受管理的工作区可能需要管理员允许。授权完成后，在**同一用户、同一 `CODEX_HOME`** 下检查：

```bash
codex login status
```

若使用扩展内置二进制，对应命令是 `"$CODEX_BIN" login status`。随后重新加载 VS Code 窗口，在 Codex 中发送一个简单请求，确认真实使用链路正常。

CLI 与 IDE 扩展可以共享登录缓存，前提是使用相同的用户和 Codex 配置目录。宿主机与容器没有共享该目录时，需要分别登录。详见 [Codex 认证与凭据存储说明](https://developers.openai.com/codex/auth/)。

## 6. 在 `ltc` 容器中使用 Codex

### 6.1 先检查容器网络模式

在远程宿主机运行：

```bash
docker inspect ltc --format '{{.HostConfig.NetworkMode}}'
```

本文验证的 `ltc` 输出为 `host`。Linux 的 host 网络模式让容器与宿主机共享网络命名空间，因此容器可以直接访问宿主机的 `127.0.0.1:7890`。参见 [Docker host 网络说明](https://docs.docker.com/engine/network/drivers/host/)。

先从容器内部测试：

```bash
docker exec ltc curl --proxy http://127.0.0.1:7890 \
  --noproxy localhost,127.0.0.1,::1 \
  --connect-timeout 5 --max-time 20 \
  -sS -o /dev/null \
  -w 'http=%{http_code} connect=%{http_connect}\n' \
  https://auth.openai.com/.well-known/openid-configuration
```

容器需要安装 `curl`。若镜像没有它，应按镜像发行版安装后再测试，不能将“命令不存在”当成网络失败。

### 6.2 将 VS Code 附加到已有容器

1. 在 Windows 保持本地代理和专用 SSH 隧道运行。
2. 使用 VS Code Remote-SSH 连接宿主机。
3. 在已安装 Dev Containers 扩展的 VS Code 中执行 `Dev Containers: Attach to Running Container...`，选择 `ltc`。
4. 在容器窗口确认 Codex 扩展已安装到该容器环境。
5. 打开容器窗口的 Remote Settings，按第 4 节合并 `http.proxy`；如果需要 CLI 共用配置，也可在容器运行用户的 Codex 目录内配置 `.env`。
6. 在容器终端执行设备代码登录，检查 `login status`，然后重新加载容器窗口并测试 Codex。

这条路径可以附加到已有运行容器，无需为了配置代理重新创建容器。容器有自己的远程设置和扩展安装位置，宿主机的设置文件不会自动成为容器设置。参见 [VS Code 附加容器文档](https://code.visualstudio.com/docs/devcontainers/attach-container)。

注意三个容易混淆的细节：

- `docker exec ltc ...` 默认使用容器配置的用户，而 VS Code 可以配置另一个 `remoteUser`。代理 `.env` 和登录应使用实际运行扩展的用户。
- host 网络共享网络命名空间，**不等于共享文件系统**。宿主机的 `/root/.codex` 与容器中的同名目录通常是两份文件。
- 容器重启通常保留可写层；删除后重建则可能丢失配置和登录缓存。需要持久化时，为该用户的 Codex 目录配置受控卷或挂载，凭据不要写入镜像或 Git 仓库。

### 6.3 如果输出是 `bridge` 或自定义网络

bridge 容器的 `127.0.0.1` 指向容器自身，不能直接套用上述代理地址。即使增加 `host.docker.internal` 或找到宿主机网关地址，也无法连接一个只监听宿主机 `127.0.0.1` 的服务。

这时需要单独设计容器可达的代理入口，例如在宿主机指定的 Docker 网桥地址上设置受限转发，或者让 SSH 隧道直接终止在容器内。前者需要验证监听地址、访问范围和防火墙，后者需要容器具备对应 SSH 连接能力。不要仅将地址改成 `0.0.0.0` 就认为配置完成，也不应为了套用示例直接重建正在工作的容器。网络隔离原理见 [Docker 网络文档](https://docs.docker.com/engine/network/)。

## 7. 需要普通浏览器登录时，再处理 1455

如果使用普通 `codex login`，登录进程可能在远程 `localhost:1455` 等待浏览器回调。此时可以在 Windows 另外建立本地转发：

```powershell
ssh -NT -o ExitOnForwardFailure=yes -L 127.0.0.1:1455:127.0.0.1:1455 dev-server
```

这条命令可以与第 2 节的 `-R 7890` 专用隧道并存，前提是本地 `1455` 尚未被其他程序或 VS Code 自动转发占用。启动回调转发后，在目标远程环境执行 `codex login`，再使用本地浏览器完成流程。官方提供了这种 [远程登录回调转发方式](https://developers.openai.com/codex/auth/#login-on-headless-devices)。

遇到端口占用时，分别检查：

```powershell
# Windows：本地回调转发端口
Get-NetTCPConnection -State Listen -LocalPort 1455
```

```bash
# 远程 Linux：Codex 回调监听端口
ss -lntp 'sport = :1455'
```

host 网络容器与宿主机也共享 `1455`，不要同时在两边启动需要相同端口的登录流程。先确认现有监听由谁创建，再关闭不再使用的登录或转发；不要直接终止所有 SSH 或 VS Code 进程。

访问 `http://localhost:1455/` 返回 404，并不能说明登录失败：根路径可能没有处理器。应以正确回调是否完成，以及 `codex login status` 的结果判断。若 IPv4/IPv6、已有自动转发或端口冲突使回调难以排查，可以在账号允许的情况下改用设备代码登录。

## 8. 常见问题速查

| 现象 | 优先检查 |
| --- | --- |
| `remote port forwarding failed for listen port 7890` | 远程端口是否已有隧道监听；SSH 配置和手动命令是否重复；服务端是否允许转发 |
| 远程 curl 连接 `127.0.0.1:7890` 被拒绝 | 隧道是否还在运行；监听端口是否改成了 `17890` 等其他值 |
| 远程端口在监听，但请求失败 | Windows 本地代理是否开启；代理端口类型是否为 HTTP/mixed；SSH 是否报告目标连接失败 |
| `connect=200`，但最终 HTTP 不是 200 | CONNECT 成功不代表目标请求成功；结合目标响应判断，不能只凭 403 断言代理未生效 |
| 终端 curl 成功，Codex 插件失败 | 正确远程窗口里的 `http.proxy`；Codex `.env` 是否覆盖了地址；扩展是否已重新启动 |
| 宿主机正常，容器无法连接 | `docker inspect` 的网络模式；容器里 `127.0.0.1` 实际指向哪里 |
| 宿主机已登录，容器仍未登录 | 运行用户及 `CODEX_HOME` 是否相同；是否实际共享凭据目录 |
| `codex: command not found` | 是否只安装了扩展；通过扩展定位命令查找内置 CLI |
| 设备代码登录被禁用 | 账号安全设置或工作区策略；必要时使用官方普通浏览器回调流程 |
| 浏览器回调失败或 `1455` 被占用 | 本地转发和远端监听是否对应；是否同时在 host 容器与宿主机登录 |
| 重连或电脑休眠之后又无法访问 | 本地代理和专用 SSH 隧道是否需要重新启动 |

验收时依次确认：远程环境经代理请求成功、同一用户下 `codex login status` 显示已登录、实际 Codex 请求成功。三个结果分别验证网络、授权缓存和使用链路，排查时也应按这个顺序缩小范围。
