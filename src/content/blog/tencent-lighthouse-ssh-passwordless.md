---
title: 从零配好 SSH 远程连接腾讯云轻量服务器
description: SH 远程连接腾讯云轻量服务器指南：免密登录 + VSCode Remote-SSH + Agent 协作模板
pubDate: 2026-12-19
updatedDate: ''
categories:
  - 运维笔记
tags: []
---

# 从零配好 SSH 远程连接腾讯云轻量服务器（含 VSCode Remote-SSH 与 Agent 提示词模板）

今天在我的腾讯云服务器上部署 OpenSteward 时，我顺手重置了云端个人知识库 [WeKnora](https://github.com/Tencent/WeKnora)（腾讯开源的，企业级知识库，感兴趣可以去玩一下）。我用 Gemini 帮我估算了一下，两个一起部署可能有点吃力，而且这个服务是直接拿腾讯云服务器的模板起的，后面环境不一定适配 OpenSteward，所以干脆把云服务器重置了。结果用 VSCode 的 SSH 远程连接时连不上服务器了。让 WorkBuddy（同家产品应该更熟悉一点 HH）帮忙排查了一下，是重装之后登录用户从 `root` 变成了 `ubuntu`、SSH 端口从 `36000` 回到了 `22`、`authorized_keys` 被清空、主机指纹也换了，几个问题叠在一起。所以这里想写一篇配置 SSH 远程连接指南，先把原理讲清楚，再给出一套可以直接发给 Agent 的提示词，把相关信息填进去让它帮你完成操作。

## 0. 先讲原理：一次 SSH 连接发生了什么

SSH 连接可以拆成两段：先建立一条加密通道，再在这条通道上完成身份认证。

**建立通道。** 客户端先和服务器端口做 TCP 握手，连上之后双方交换版本号，协商出这次会话用的加密密钥，然后客户端要校验服务器是不是真的。最后这步靠的就是 `known_hosts`：第一次连一台服务器时，服务器会把自己的主机公钥（指纹）发过来，你输入 `yes` 确认后它被记到本地 `~/.ssh/known_hosts`；以后每次连接都会比对，对不上就直接断开。重装系统会重新生成主机密钥，所以旧的记录必然冲突。

**身份认证。** 常见两种：密码和公钥。密码不用多说，每次都要输，公网 22 端口还天天被扫。公钥认证是这样工作的：

1. 本地用 `ssh-keygen` 生成一对密钥，私钥留在自己电脑上，公钥是一串可以随便给人看的文本。
2. 把公钥追加到服务器上某个用户的 `~/.ssh/authorized_keys` 文件里。
3. 连接时，服务器拿这个文件里的公钥加密一段随机数据发给客户端，客户端用私钥签名再发回去，服务器用公钥验签。验过了就放行。

私钥全程不出本机，网络上也不传输任何密码，这就是「免密」的意思。也正因为验证发生在服务器那头的 `authorized_keys` 上，服务器一旦被重置、这个文件被清空，你手里的私钥再正确也没用。

**`~/.ssh/config` 是什么。** 它是本地的连接配置，把 IP、用户、端口、用哪把私钥打包成一个别名。之后 `ssh 别名` 就能连，VSCode 的 Remote-SSH 插件也是直接读这份文件，不用在图形界面里重复填。

**重装后为什么连不上。** 把上面的原理对一下就很清楚，重装同时改掉了四样东西：

| 变化 | 对应原理里的环节 |
| --- | --- |
| 登录用户 `root` → `ubuntu`（Ubuntu 24.04 镜像默认用户） | 公钥要装在登录用户家目录的 `authorized_keys`，装错用户等于没装 |
| SSH 端口 `36000` → `22` | 端口是连接入口，新系统 sshd 监听回默认 22，旧端口上根本没有 SSH 服务 |
| `authorized_keys` 被清空 | 服务器上没有你的公钥了，私钥自然验不过 |
| 主机指纹更换 | 重装重新生成主机密钥，本地 `known_hosts` 旧记录对不上 |

这四项对齐了，连接就通了。下面按从零开始配的顺序写。

## 1. 开始前准备的信息

| 信息 | 在哪看 | 说明 |
| --- | --- | --- |
| 服务器公网 IP | 轻量控制台实例列表 | 例如 `123.206.98.125` |
| 系统镜像和版本 | 实例详情 | 决定默认用户名，Ubuntu 是 `ubuntu`，Debian/CentOS 常见 `root` 或 `lighthouse` |

| SSH 端口 | 控制台防火墙规则，或登录后 \`sudo sshd -T \ | grep ^port\` | 默认 `22` |

| 登录方式 | 重置时选的密码或密钥 | 首次配置推荐用控制台网页终端，不需要密码 |
| 本地系统 | 自己的电脑 | Windows、macOS、Linux 都自带 OpenSSH，命令基本一致 |

## 2. 准备本地密钥对

本地还没有密钥的话，先生成一对。打开终端（Windows 用 PowerShell 或 Git Bash 都行）：

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

按提示回车即可。它会问保存路径，默认是 `~/.ssh/id_ed25519`（Windows 下就是 `C:\Users\你的用户名\.ssh\id_ed25519`）；接着问 passphrase，可以留空，也可以设一个，设了以后每次用私钥都要输一遍。生成完目录里多两个文件：`id_ed25519` 是私钥，`id_ed25519.pub` 是公钥。

看一下公钥内容：

```bash
cat ~/.ssh/id_ed25519.pub
```

输出是一行文本，大致长这样：

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIH2HVEsWa1xrIMtuaqNwe4grJY9cD09pgU5timLyILEd you@example.com
```

这行就是要贴到服务器上的东西。私钥文件不要发给任何人，也不要提交到 Git 仓库。

如果你之前已经生成过密钥，跳过这一步，记下私钥路径和公钥指纹即可（`ssh-keygen -lf ~/.ssh/id_ed25519.pub`）。

## 3. 把公钥部署到服务器

三种方式任选一种，推荐第一种。

### 方式 A：控制台网页终端粘贴（推荐）

重装后的机器你未必知道密码，就算知道，把密码发来发去也麻烦。腾讯云轻量控制台的实例页有 **OrcaTerm 网页终端**，点开就是已登录状态，走的是控制台自己的通道，不依赖本地 SSH。

进去先确认当前是谁：

```bash
whoami
```

我这次看到的是 `ubuntu`，提示符是 `ubuntu@VM-0-2-ubuntu:~$`。然后把下面整段贴进去执行，把单引号里的内容换成你自己的公钥（就是上一步 `cat` 出来的那一整行）：

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh \
&& echo 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIH2HVEsWa1xrIMtuaqNwe4grJY9cD09pgU5timLyILEd you@example.com' >> ~/.ssh/authorized_keys \
&& chmod 600 ~/.ssh/authorized_keys \
&& sort -u ~/.ssh/authorized_keys -o ~/.ssh/authorized_keys \
&& echo KEY_INSTALLED
```

看到 `KEY_INSTALLED` 就成了。每一段都有原因：

- `mkdir -p ~/.ssh`：新系统里这个目录可能还不存在
- `chmod 700 ~/.ssh`、`chmod 600 ~/.ssh/authorized_keys`：sshd 默认开启 `StrictModes`，会检查家目录、`.ssh` 和 `authorized_keys` 的属主与权限，只要 group 或 other 有写权限就直接拒绝公钥登录，这是最常见的坑
- `>>` 追加而不是 `>` 覆盖：控制台或模板可能已经往里写过东西，覆盖掉会丢
- `sort -u`：去重，重复粘贴也不会堆出一串一样的行

如果网页终端里你已经 `sudo -i` 切到了 root，先 `exit` 回 `ubuntu` 再执行。公钥写在谁家目录，就决定哪个用户能免密登录；给 `ubuntu` 用的公钥写到 `/root/.ssh/authorized_keys` 是无效的。

### 方式 B：本地 ssh-copy-id

本地能直接用密码登录的时候，这条最省事：

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 22 ubuntu@123.206.98.125
```

输一次服务器密码，它会自动建目录、追加公钥、改权限。Windows 的 PowerShell 里不一定带 `ssh-copy-id`，用 Git Bash 或者回到方式 A。

### 方式 C：控制台创建或绑定密钥

在轻量控制台的「SSH 密钥」页面新建密钥对，控制台会生成一对密钥并让你下载私钥（只给一次下载机会，存好），或者直接导入本地已有的公钥。然后按提示绑定到实例，有的实例要求先关机才能绑。重装时也可以直接选择用哪个密钥。

这种方式适合一次管好几台机器，缺点是私钥由控制台生成，本地得额外保管一份。

## 4. 编写本地 `~/.ssh/config`

编辑 `~/.ssh/config`（没有就新建），加入这一段：

```sshconfig
Host TencentCloud-CVM (这里替换你想要的名字)
    HostName xxx.xxx.xx.xxx（这里替换服务器机器的ip）
    User ubuntu （这里根据你服务器上部署实际用户是root还是ubuntu填写）
    Port 22 （默认）
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    ConnectTimeout 10
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

各项作用：

| 配置项 | 作用 |
| --- | --- |
| `Host` | 自定义别名，之后 `ssh TencentCloud-CVM` 就能连 |
| `HostName` | 服务器公网 IP |
| `User` | 登录用户，Ubuntu 24.04 是 `ubuntu` |
| `Port` | SSH 端口，重装后默认 `22` |
| `IdentityFile` | 私钥路径，写 `~/.ssh/id_ed25519` 即可，Windows 下 OpenSSH 也认这个写法 |
| `IdentitiesOnly yes` | 只用指定的这把私钥，避免把 ssh-agent 里别的密钥挨个试一遍导致认证次数超限 |
| `ConnectTimeout 10` | 连接超时 10 秒，网络不通时不会干等 |
| `ServerAliveInterval 30` | 每 30 秒发一个保活包 |
| `ServerAliveCountMax 3` | 连续 3 次没响应才断开，闲置时不容易掉线 |

注释单独占一行，别写在配置值后面；文件末尾留一个换行。同一个文件里已有的其他 `Host`（比如 GitHub 的）不用动。

## 5. 首次连接与主机指纹

第一次连用 `accept-new`，自动把新主机指纹记进 `known_hosts`，不用手动输 `yes`：

```bash
ssh -o StrictHostKeyChecking=accept-new TencentCloud-CVM
```

连上后看到 `ubuntu@VM-0-2-ubuntu:~$` 就对了。

如果这台机器的 IP 之前连过、系统重装过，连接时会直接报 `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED`，因为旧指纹还在 `known_hosts` 里。删掉旧记录再连：

```bash
# 非 22 端口在 known_hosts 里带方括号，比如这次旧的 36000
ssh-keygen -R "[123.206.98.125]:36000"

# 22 端口直接写 IP
ssh-keygen -R 123.206.98.125
```

`ssh-keygen -R` 会顺手把原文件备份成 `known_hosts.old`。

## 6. 验证免密登录

先看最终生效的参数，不真正发起连接：

```bash
ssh -G TencentCloud-CVM | grep -E "^(hostname|user|port|identityfile|identitiesonly) "
```

输出：

```text
user ubuntu
hostname 123.206.98.125
port 22
identitiesonly yes
identityfile ~/.ssh/id_ed25519
```

再跑一条命令验证纯密钥登录：

```bash
ssh -o BatchMode=yes TencentCloud-CVM "echo OK; whoami; hostname; head -2 /etc/os-release"
```

输出：

```text
OK
ubuntu
VM-0-2-ubuntu
PRETTY_NAME="Ubuntu 24.04.4 LTS"
```

`BatchMode=yes` 会禁用所有交互式提示，密码、passphrase、确认指纹都不允许。它能直接跑出结果，就说明免密登录已经真正成立，而不是恰好有个 agent 或密码提示在兜底。

## 7. VSCode Remote-SSH

1. 扩展市场装 **Remote - SSH**，扩展 ID 是 `ms-vscode-remote.remote-ssh`
2. 在 `settings.json` 里登记一下主机平台，首次连接不会弹窗问你是 Linux 还是 Windows：

```json
"remote.SSH.remotePlatform": {
    "TencentCloud-CVM": "linux"
}
```

3. 按 `F1` 输入 `Remote-SSH: Connect to Host...`，选 `TencentCloud-CVM`；或者点左侧的远程资源管理器图标，在里面点这台主机。

Remote-SSH 读的就是 `~/.ssh/config`，所以上面配好之后这里不用再填 IP、用户和密钥。首次连接会在服务器上装 vscode-server，服务器要能访问外网。

## 8. 可选：安全加固

能免密登录之后，建议把密码登录和 root 登录关掉。公网 22 端口每天都有人扫，留着密码认证等于多开一扇门。

```bash
sudo tee /etc/ssh/sshd_config.d/99-hardening.conf > /dev/null <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
EOF

sudo sshd -t && sudo systemctl reload ssh
```

几个注意点：

- 改之前保留当前已经登录的 SSH 窗口别关，另开一个窗口确认 `ssh TencentCloud-CVM` 能连上，再关旧的
- `sshd -t` 先校验语法，通过了再 `reload`，不要直接 restart
- 生效值用 `sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication)'` 核对
- 万一改坏了进不去，用控制台 OrcaTerm 网页终端改回来就行，它不走 SSH

## 9. 重装系统后的恢复清单

以后再重置服务器，只需要重做三件事：

1. 确认新系统的默认用户（Ubuntu 是 `ubuntu`）和 SSH 端口（通常回到 `22`）
2. 用 OrcaTerm 把本地公钥重新写进新用户的 `~/.ssh/authorized_keys`
3. 改本地 `~/.ssh/config` 里的 `User` 和 `Port`，再用 `ssh-keygen -R` 清掉旧指纹

密钥本身不用重新生成。

## 10. 命令速查

```bash
# 生成密钥
ssh-keygen -t ed25519 -C "you@example.com"

# 查看公钥
cat ~/.ssh/id_ed25519.pub

# 服务器端安装公钥（OrcaTerm 里以登录用户身份执行）
mkdir -p ~/.ssh && chmod 700 ~/.ssh \
&& echo 'ssh-ed25519 AAAA...你的公钥...' >> ~/.ssh/authorized_keys \
&& chmod 600 ~/.ssh/authorized_keys \
&& sort -u ~/.ssh/authorized_keys -o ~/.ssh/authorized_keys

# 有密码时复制公钥
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@服务器IP

# 清理旧主机指纹
ssh-keygen -R "[服务器IP]:旧端口"
ssh-keygen -R 服务器IP

# 查看生效配置
ssh -G 别名 | grep -E "^(hostname|user|port|identityfile|identitiesonly) "

# 验证免密
ssh -o BatchMode=yes 别名 "echo OK"
```

## 11. 附：让 Agent 帮你连服务器，要提供什么

前面这些步骤不难，但每次重装都要来一遍也烦。我现在更习惯把这事直接丢给 Agent，把信息说清楚，它改配置、给命令、做验证，我只负责在控制台粘贴和确认。想让它一次做对，把下面四块信息给全就行。

**服务器侧**

- 云厂商和产品：腾讯云轻量应用服务器（Lighthouse）
- 公网 IP
- 系统镜像和版本：比如 Ubuntu 24.04 LTS，这决定默认用户
- 登录用户名：`ubuntu` / `root` / `lighthouse`
- SSH 端口：`22` 或自定义端口
- 认证方式：控制台网页终端 / 服务器密码 / 已绑定密钥，三选一
- 是否刚重装或重置过

**本地侧**

- 操作系统：Windows / macOS / Linux
- 有没有现成密钥：没有就让 Agent 生成；有就给路径和指纹
- 想用的 Host 别名
- 是否需要 VSCode Remote-SSH

**授权边界**

- 允许改本地 `~/.ssh/config` 和 `known_hosts`，其他 Host 不要动
- 服务器端只写 `authorized_keys`，还是要顺手改 `sshd_config` 做加固
- 改之前备份现有 config

**交付要求**

- 改完用 `ssh -G` 和 `ssh -o BatchMode=yes` 验证
- 说明改了哪些文件、最终生效的参数、VSCode 里怎么连

### 填空模板

```text
帮我配置 SSH 免密登录并让 VSCode Remote-SSH 可用。

【服务器】
- 云厂商/产品：腾讯云轻量应用服务器
- 公网 IP：
- 系统镜像与版本：
- 登录用户：
- SSH 端口：
- 认证方式（控制台网页终端 / 密码 / 已绑定密钥）：
- 是否刚重装：是/否

【本地】
- 操作系统：
- 是否已有密钥（路径/指纹）：
- 期望的 Host 别名：
- 是否需要 VSCode Remote-SSH：

【授权与边界】
- 允许你修改本地 ~/.ssh/config 和 known_hosts，其他 Host 不要动
- 服务器端只允许写入 authorized_keys，不要改 sshd_config
- 改前备份现有 config

【验证与汇报】
- 改完用 ssh -G 和 ssh -o BatchMode=yes 验证
- 告诉我你改了哪些文件、最终生效参数、以及我在 VSCode 里怎么连

【安全约定】
- 不要把密码或私钥发在对话里；需要服务器操作时，给我一条可在控制台网页终端粘贴的命令，我自己执行
```

### 本次实际填写的示例

```text
帮我配置 SSH 免密登录，并让 VSCode Remote-SSH 能用。

【服务器】
- 腾讯云轻量应用服务器，公网 IP 123.206.98.125
- 刚重置，系统 Ubuntu 24.04 LTS
- OrcaTerm 网页终端进去是 ubuntu@VM-0-2-ubuntu
- SSH 端口应该是默认 22
- 认证方式：控制台网页终端粘贴公钥，我不提供密码

【本地】
- Windows，本地还没有 SSH 密钥，帮我生成一对
- Host 别名用 TencentCloud-CVM
- 需要 VSCode Remote-SSH

【授权与边界】
- 可以改本地 ~/.ssh/config 和 known_hosts，其他 Host 不要动
- 服务器端只需要把公钥写进 ubuntu 用户的 authorized_keys，不要改 sshd_config
- 改之前备份现有 config

【验证与汇报】
- 改完验证免密登录，告诉我改了哪些文件、最终生效参数、VSCode 里怎么连
```

### 一句话版本

```text
帮我配 SSH 免密连腾讯云轻量服务器：IP <IP>，Ubuntu 24.04，用户 ubuntu，端口 22，刚重装；我本地 Windows 还没有密钥，你帮我生成。别让我发密码，需要服务器操作就给我一条能在控制台网页终端粘贴的命令。改完验证并汇报。
```

### 两条原则

**密码和私钥不进对话。** Agent 没法在非交互终端里替你输密码，把密码贴进聊天还会留在对话记录里。所以需要服务器端操作时，让它给你一条能直接在 OrcaTerm 粘贴的命令，你自己执行，它只负责读你贴回来的输出。

**让 Agent 先看再改。** 它可以读你本地的 `~/.ssh/config`、`known_hosts` 和公钥指纹，很多信息不用你手填；改 config 之前让它备份一份，改完用 `BatchMode=yes` 实测通过再收工。
