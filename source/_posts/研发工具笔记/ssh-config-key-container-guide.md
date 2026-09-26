---
title: SSH config 配置指南：密钥登录、跳板机与 Docker 容器直连
permalink: posts/ssh-config-key-container-guide/
tags:
  - SSH
  - OpenSSH
  - Docker
  - Windows
  - Linux
categories:
  - 研发工具笔记
description: >-
  从 Windows 的 .ssh/config 入手，理解连接别名、公钥认证、配置优先级、ProxyJump 和端口转发，并配置通过 Linux 宿主机直接
  SSH 登录 Docker 容器。
toc: true
toc_number: false
katex: false
mathjax: false
mermaid: false
top_img: false
abbrlink: 27958
date: 2026-09-26 13:20:00
updated: 2026-09-26 13:20:00
---

把服务器地址、端口、用户名和密钥写进 SSH 配置后，连接命令可以缩短为 `ssh dev-server`。容器也可以获得自己的别名，例如 `ssh container-dev`，连接时自动经过宿主机。

**不知道服务器密码，不一定妨碍登录：已有的公钥授权可以完成认证。** 但本地写上一个密钥路径，并不等于服务器已经允许使用它。

本文根据一次 Windows → Linux 宿主机 → Docker 容器的配置过程整理。所有地址、账号和名称均已替换：宿主机使用文档占位地址 `192.0.2.10`、账号 `dev`、SSH 端口 `22`；容器名为 `demo-container`。请替换成自己的实际值。

<!-- more -->

## 1. `.ssh` 是目录，`config` 是文件

Windows OpenSSH 的用户配置通常位于 `%USERPROFILE%\.ssh\config`。可以在 PowerShell 中打开它；首次使用时先创建 `.ssh` 目录：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh" | Out-Null
notepad "$env:USERPROFILE\.ssh\config"
```

保存为无扩展名的 `config`，不要变成 `config.txt`。Windows OpenSSH 的配置查找规则见 [Microsoft 文档](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-server-configuration)。

| 文件 | 用途 |
| --- | --- |
| `config` | 本机 SSH 客户端的连接规则 |
| `id_ed25519_lab` | 私钥，保留在本机 |
| `id_ed25519_lab.pub` | 配对的公钥，授权时提供给服务器 |
| `known_hosts` | 已确认的服务器主机身份记录 |
| 远程账号的 `authorized_keys` | 允许登录该账号的公钥列表 |

Linux 服务端的 `/etc/ssh/sshd_config` 决定谁能登录、允许什么认证。它与本机 `config` 的职责不同。

## 2. 一份可以读懂的基础配置

```sshconfig
Host dev-server
    HostName 192.0.2.10
    User dev
    Port 22
    IdentityFile ~/.ssh/id_ed25519_lab
    IdentitiesOnly yes

Host *
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

执行 `ssh dev-server` 时，`Host` 匹配输入的别名，`HostName` 提供实际地址。别名无须注册为域名。`User` 是远程账号，`Port` 是 SSH 服务端口，`IdentityFile` 指向本机身份文件。

`IdentitiesOnly yes` 限制额外身份的尝试，有助于避免代理中密钥过多；它**不等于禁用 ssh-agent**，代理仍可以为配置指定的密钥完成签名。[OpenSSH 身份配置说明](https://man.openbsd.org/ssh_config#IdentitiesOnly)

几个容易用错的规则：

- 一行一个配置项；`#` 表示注释。缩进只帮助阅读，一段持续到下一个 `Host` 或 `Match`。
- 关键字不区分大小写，参数值不能一概忽略大小写。
- 多个段可以同时匹配。多数选项采用**最先取得的值**，所以具体规则在前，`Host *` 默认值放最后。
- 不是所有选项都覆盖或只取一条：多个 `IdentityFile`、端口转发等会累积，重复段可能带来额外行为。
- 带空格的路径使用双引号，例如 `IdentityFile "C:/Users/Example User/.ssh/id_ed25519_lab"`。

通常命令行参数先于用户配置，用户配置先于系统默认配置。例如 `ssh -p 22222 dev-server` 本次使用 `22222`，不会修改文件。完整语法参见 [ssh_config 手册](https://man.openbsd.org/ssh_config)。

例如，同一别名出现两次，第一段写了 `Port 22`，第二段写了 `Port 22222` 和此前未设置的 `IdentitiesOnly yes`：最终端口仍是 `22`，而 `IdentitiesOnly yes` 会补充生效。排查时要看每个选项的来源，不能把后一个 `Host` 当成整段覆盖。

`Host` 也支持通配模式，例如 `Host dev-*` 匹配所有以 `dev-` 开头的连接名称。配置较多时，可以在文件开头用 `Include config.d/*.conf` 拆分文件；相对路径从用户的 `.ssh` 目录查找，包含文件所在的位置同样参与首次取值规则。[Include 说明](https://man.openbsd.org/ssh_config#Include)

同一个别名写成两段也可能解析成功：前一段设置地址和用户，后一段补充尚未设置的选项。不过，后面的同名字段未必能修改前面的值。维护时最好合并重复段，并用 `ssh -G` 检查最终结果。直接输入 IP 连接通常不会匹配只写了别名的段，因此日常应统一使用连接别名。

## 3. 不知道密码时，如何使用密钥

先尝试已有连接：

```powershell
ssh dev-server
```

如果成功，就可以继续使用已有授权；无需为“不知道密码”而重新设置服务器密码。首次连接时应通过管理员或可信控制台核对主机指纹。

尚无合适密钥时，在 Windows 生成一对；如果目标文件已存在，不要覆盖：

```powershell
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\id_ed25519_lab"
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_lab.pub"
```

生成过程中的 **passphrase 是本地私钥口令**，与远程账号密码不同。`ssh-agent` 可以缓存已解锁的身份，减少重复输入。密钥生成和管理可参考 [Microsoft 公钥认证文档](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)。

公钥还必须被写入目标账号的 `~/.ssh/authorized_keys`。通过已有登录、管理控制台或管理员，以目标 Linux 用户执行：

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
printf '\n' >> ~/.ssh/authorized_keys
cat >> ~/.ssh/authorized_keys <<'EOF'
粘贴刚才显示的完整公钥行，替换本行
EOF
```

这里用 `>>` 追加，保留已有授权。文件及目录应归目标用户所有，公钥整行不能被换行拆开。公钥授权格式和权限要求见 [OpenSSH 服务端手册](https://man.openbsd.org/sshd.8#AUTHORIZED_KEYS_FILE_FORMAT)。

如果既不能登录，也没有管理入口，就需要管理员安装公钥；`IdentityFile` 只负责选钥匙，不负责授予访问权限。**私钥不要上传到宿主机、容器或代码仓库。**

## 4. 先确认容器是否有 SSH 服务

在宿主机执行：

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
docker exec -it -u root demo-container sh
```

`docker exec` 是通过 Docker 在已有容器中运行进程，能够进入 shell 不代表容器已经运行 `sshd`。[Docker exec 文档](https://docs.docker.com/reference/cli/docker/container/exec/)

下面仅适用于**可修改的 Ubuntu/Debian 开发容器**，并假设里面还没有监听 `22` 的 SSH 服务。已有服务时应检查它的配置，避免再启动一个实例。示例使用 `root`；实际可以换成现有普通账号，并同步调整公钥目录与本地 `User`。

在容器中安装服务、生成容器自己的主机密钥，并准备授权文件：

```bash
apt-get update
apt-get install -y openssh-server
mkdir -p /run/sshd /root/.ssh
chmod 700 /root/.ssh
touch /root/.ssh/authorized_keys
chmod 600 /root/.ssh/authorized_keys
printf '\n' >> /root/.ssh/authorized_keys
cat >> /root/.ssh/authorized_keys <<'EOF'
粘贴本机 id_ed25519_lab.pub 的完整公钥行，替换本行
EOF
chown -R root:root /root/.ssh
ssh-keygen -A
```

安装软件包的方法见 [Ubuntu OpenSSH 文档](https://ubuntu.com/server/docs/how-to/security/openssh-server/)。有些环境会在安装时自动启动服务，应先检查是否已有实例占用端口。

为这次开发容器单独创建 `/etc/ssh/sshd_config_lab`；若该文件已存在，先检查再编辑，不要盲目覆盖：

```sshdconfig
Port 22
HostKey /etc/ssh/ssh_host_ed25519_key
PidFile /run/sshd-lab.pid
AuthorizedKeysFile .ssh/authorized_keys
PubkeyAuthentication yes
AuthenticationMethods publickey
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
UsePAM yes
Subsystem sftp internal-sftp
```

这里仅接受公钥认证；`prohibit-password` 允许 root 使用公钥，仍禁用其密码登录。账号还必须通过 PAM 等已有访问检查。[服务端认证配置说明](https://man.openbsd.org/sshd_config.5)

检查成功后启动：

```bash
/usr/sbin/sshd -t -f /etc/ssh/sshd_config_lab
/usr/sbin/sshd -f /etc/ssh/sshd_config_lab
```

`-t` 成功时通常没有输出，有报错就先修复。容器未必运行 systemd，因此这里不依赖 `systemctl`。手动启动的进程**不会自动变成重启后的启动步骤**；长期使用应把安装与配置纳入镜像，把运行目录准备、首次生成主机密钥和启动纳入入口流程，并按需要持久化授权与主机密钥。以 SSH 为主进程时可用 `exec /usr/sbin/sshd -D -e -f /etc/ssh/sshd_config_lab`；已有业务入口要按原有进程管理方式整合。

## 5. 根据网络条件选择容器连接方式

### 5.1 已有容器没有发布端口：通过容器 IP

普通 Linux Docker bridge 网络下，宿主机通常可以访问容器 IP，无须先添加 `-p`。在宿主机查询：

```bash
docker inspect -f '{{range $name, $network := .NetworkSettings.Networks}}{{printf "%s %s\n" $name $network.IPAddress}}{{end}}' demo-container
```

选取宿主机可达的地址，假设为 `172.17.0.2`。在本机 `Host *` 前加入：

```sshconfig
Host container-dev
    HostName 172.17.0.2
    Port 22
    User root
    ProxyJump dev-server
    IdentityFile ~/.ssh/id_ed25519_lab
    IdentitiesOnly yes
    HostKeyAlias container-dev
```

然后执行 `ssh container-dev`。路径如下：

```text
Windows → dev-server 的 SSH → 容器 IP:22
```

宿主机需要允许相应 TCP 转发，防火墙也要放行这条内部路径。容器 IP 可能随重建、网络变更而变化；这套假设不直接适用于 Docker Desktop、host 网络或所有 rootless 网络。[Docker bridge 网络说明](https://docs.docker.com/engine/network/drivers/bridge/)

**两跳独立认证：** `dev-server` 使用宿主机账号及其授权；`container-dev` 使用容器账号及其授权。示例共用一把密钥，但两边都要安装公钥，也可以分别配置不同密钥。ProxyJump 由本机客户端完成目标认证，无需把私钥复制到跳板机，也无需开启 `ForwardAgent`。[SSH 跳板选项](https://man.openbsd.org/ssh.1#J)

宿主机的用户目录和容器的用户目录是两个不同位置。除非专门配置了挂载，宿主机上的公钥授权不会自动进入容器。连接报错时应先看日志中的目标账号：如果宿主机已经认证成功，而容器拒绝公钥，就检查容器内该账号的授权文件，无须重新生成宿主机密钥。

### 5.2 已有环回端口映射：通过宿主机 `127.0.0.1`

如果 `docker ps` 显示 `127.0.0.1:2222->22/tcp`，只需将上一段改为：

```sshconfig
Host container-dev
    HostName 127.0.0.1
    Port 2222
    User root
    ProxyJump dev-server
    IdentityFile ~/.ssh/id_ed25519_lab
    IdentitiesOnly yes
    HostKeyAlias container-dev
```

此处的 `127.0.0.1` 由跳板机访问，指宿主机自身。`HostKeyAlias` 为容器提供稳定的主机身份记录名称，不能代替密钥校验。

创建新容器时可使用 `-p 127.0.0.1:2222:22` 指定映射。**`docker run -p` 创建新容器，不能给现有容器补映射。** 重建前要保留卷、环境变量、启动参数等；已有容器可以先使用上一节的 IP 方案。[Docker run 文档](https://docs.docker.com/reference/cli/docker/container/run/)

### 5.3 发布端口已能从电脑访问：直接连接

如果宿主机可达地址的 `2222` 已映射到容器 `22`，可以把 `HostName` 改为 `192.0.2.10`、保留 `Port 2222`，并删除 `ProxyJump`。此时只认证容器账号，不需要登录宿主机。

这要求现有端口绑定、路由和防火墙允许访问。本文默认采用环回映射加跳板，不需要为此把容器端口开放到所有网络接口。[Docker 端口发布说明](https://docs.docker.com/engine/network/port-publishing/)

如果使用旧于 Docker Engine 28.0.0 的版本，还需留意官方记录的历史例外：同一二层网络上的其他机器可能访问发布到 localhost 的端口。不要仅凭 `127.0.0.1` 的写法判断旧版本的隔离效果。

## 6. 端口转发与保活如何理解

以下配置可放入 `Host dev-server`；按需求选用：

```sshconfig
LocalForward 127.0.0.1:8080 127.0.0.1:8080
RemoteForward 127.0.0.1:7890 127.0.0.1:7890
ExitOnForwardFailure yes
```

| 配置 | 监听位置 | 转发目的地 |
| --- | --- | --- |
| `LocalForward` | 本机 `127.0.0.1:8080` | 由远程服务器访问其自身 `127.0.0.1:8080` |
| `RemoteForward` | 请求在远程服务器 `127.0.0.1:7890` 监听 | 由本机访问自己的 `127.0.0.1:7890` |

远程转发的实际监听范围还受服务端 `GatewayPorts` 控制：默认 `no` 限制为回环地址，`yes` 会强制通配地址监听，`clientspecified` 允许客户端选择地址。应以远端实际监听结果为准，不要为这个场景启用 `GatewayPorts yes`。[服务端监听规则](https://man.openbsd.org/sshd_config#GatewayPorts)

表中的“远程服务器”是这条 SSH 连接的最终目标。如果把转发写在 `Host container-dev` 下并连接容器，远程的 `127.0.0.1` 就指容器自己的网络环境；`ProxyJump` 宿主机只负责中转。

因此，远程程序可通过第二条隧道使用本机代理，但程序仍需配置代理地址。只运行转发可执行 `ssh -NT dev-server`；同一监听端口不要被多条连接重复占用。`ExitOnForwardFailure` 能发现监听建立失败，不能保证最终目的服务可用。[SSH 转发参数](https://man.openbsd.org/ssh.1#L)

`ServerAliveInterval 30` 与 `ServerAliveCountMax 3` 用于检测服务器长期无响应，**不会自动重新连接**。更多代理实践可见本站的[远程 VS Code 与 Docker 代理配置](/posts/codex-remote-ssh-docker-proxy/)。

## 7. 按顺序排查

```powershell
ssh -G container-dev
ssh -v dev-server
ssh -v container-dev
```

先检查解析出的地址、端口、用户、密钥和跳板，再确认宿主机认证，最后检查容器。`-G` 输出配置并退出，不建立 SSH 登录连接；但如果配置包含 `Match exec`，解析时可能执行相应本地命令，所以不要把陌生配置当作纯数据运行。`-v` 显示连接及认证过程，必要时增加到 `-vvv`。[SSH 命令说明](https://man.openbsd.org/ssh.1#G)

| 现象 | 优先检查 |
| --- | --- |
| `Could not resolve hostname` | 别名拼写、配置是否误存为 `.txt`、实际使用的 SSH 客户端 |
| `Connection timed out` | 地址、路由、端口和防火墙；先确认失败发生在哪一跳 |
| `Connection refused` | 目标端口没有监听、容器 sshd 未启动或映射指向错误 |
| `Permission denied (publickey)` | 当前登录账号、公钥是否授权到该账号、权限和服务端限制 |
| `Too many authentication failures` | 指定正确 `IdentityFile` 并使用 `IdentitiesOnly yes` |
| `administratively prohibited` | 跳板机转发策略、账号或公钥上的转发限制 |
| `Address already in use` | 另一条 SSH 隧道或服务已占用监听端口 |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | 容器重建或目标变化；先核对新指纹，再处理对应旧记录 |
| 容器重启后无法登录 | sshd 是否纳入启动流程、IP 是否改变、授权文件是否保留 |

主机密钥警告不应通过关闭校验来处理。确认容器确实重建后，若使用上面的 `HostKeyAlias`，可执行 `ssh-keygen -R container-dev` 移除该名称的旧记录，再核对新指纹连接。
