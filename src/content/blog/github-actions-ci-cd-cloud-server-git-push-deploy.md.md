---
title: 给云服务器项目配上 GitHub Actions CI/CD：git push 自动上线实操与踩坑记录
description: 以 OpenSteward 部署到腾讯云为例，手把手记录如何配置 GitHub Actions 自动构建、rsync 增量同步、PM2 重启与健康检查，以及实操踩过的 4 个坑
pubDate: 2026-12-20
updatedDate: 2026-12-20
categories:
  - 运维笔记
tags: []
---

我给我的 OpenSteward 配置了 GitHub Actions 的 CI/CD 流水线，以前每次改完代码都要手动 SSH 登录腾讯云拉代码、重新构建、重启服务，现在只需要本地 `git push`，几分钟后线上就自动更新好了。这篇博客既是实操步骤记录，也是一份给个人项目配自动部署的通用参考，换成 Vue、React、Next.js 或 Go / Python 项目套路基本一致。

## 先看整体流程

不用把 CI/CD 想得太复杂，本质上就是**每次你 `git push` 后，GitHub 免费给你租一台临时 Ubuntu 电脑（Runner），帮你把成品编译好并送到你的云服务器上换上**：

```plain
本地 git push main
   ↓
GitHub Runner（海外免费 Ubuntu）
   ├── 1. 拉取代码、安装依赖、构建产物（dist/）
   ├── 2. 拿 GitHub Secrets 里的 SSH 私钥连接腾讯云
   ├── 3. rsync 增量同步变化的文件（绝不覆盖服务器 .env 和 data/）
   └── 4. PM2 重启服务 + /api/health 健康检查

```

## 第一步：服务器先手动跑通一次

CI/CD 负责的是“**以后每次更新**”，前提是你的服务器第一次已经能把项目正常跑起来：

- 装好运行环境（我这里是 Node.js 24 LTS + PM2 + Caddy）；
- 在项目目录（如 `~/apps/OpenSteward`）装好依赖、配好 `.env`；
- 用 `PM2`（或 `systemd` / `Docker`）把服务跑起来，并确认健康检查接口 `http://127.0.0.1:3000/api/health` 正常返回。

> **重要提醒**：CI/CD 推上去的只是编译后的产物（如 `dist/`、`web/dist/`），后端运行时依然依赖服务器上的 `node_modules/`、`.env` 和 `data/`（数据库），**千万不要删掉服务器上的原项目目录**。

## 第二步：生成部署专用的 SSH 密钥对

不要直接拿自己日常的 root 私钥往 GitHub 里塞，建议在腾讯云服务器上专门为 CI/CD 生成一对**无密码**部署密钥：

```plain
ssh-keygen -t ed25519 -C "github-actions-opensteward" -f ~/.ssh/opensteward_deploy -N ""
# 把公钥（锁）追加到服务器允许登录列表
cat ~/.ssh/opensteward_deploy.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
# 查看私钥（钥匙），等下完整复制进 GitHub
cat ~/.ssh/opensteward_deploy

```

## 第三步：填写 GitHub Secrets

打开 GitHub 仓库 → **Settings → Secrets and variables → Actions → New repository secret**，把不能写进代码的敏感信息锁进去：

| Secret 名称 | 必填 | 说明 |
| --- | --- | --- |
| `DEPLOY_HOST` | 是 | 腾讯云服务器公网 IP |
| `DEPLOY_USER` | 是 | SSH 登录用户名（如 `ubuntu`） |
| `DEPLOY_SSH_KEY` | 是 | 上一步生成的**私钥全文**（必须保留首尾 `BEGIN` / `END` 两行） |
| `DEPLOY_PORT` | 否 | SSH 端口，默认 `22` |
| `DEPLOY_PATH` | 否 | 服务器项目目录，默认 `~/apps/OpenSteward` |

## 第四步：编写 `.github/workflows/ci-cd.yml`

整个配置其实就是 4 段结构：**触发条件 → 安装并构建 → 传产物（`rsync`）→ 重启进程并做健康检查**。

我最终跑通并优化后的配置核心思路如下：

```mdx
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch: # 支持在 GitHub 页面手动一键触发

concurrency:
  group: opensteward-ci-cd-${{ github.ref }}
  cancel-in-progress: true # 连续 push 时自动取消旧部署，防撞车

jobs:
  build:
    name: Build (Backend / Web / Agent Runner)
    runs-on: ubuntu-latest
    env:
      ELECTRON_SKIP_BINARY_DOWNLOAD: '1' # 云端无需下载桌面端 Electron 二进制
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '24'
          cache: 'npm'
      - run: |
          npm install
          npm --prefix web install
          npm --prefix container/agent-runner install
      - run: npm run build:all
      - if: github.ref == 'refs/heads/main' && (github.event_name == 'push' || github.event_name == 'workflow_dispatch')
        run: |
          tar --exclude='*.map' -czf opensteward-release.tar.gz \
            dist web/dist container/agent-runner/dist package.json package-lock.json
      - if: github.ref == 'refs/heads/main' && (github.event_name == 'push' || github.event_name == 'workflow_dispatch')
        uses: actions/upload-artifact@v4
        with:
          name: opensteward-release
          path: opensteward-release.tar.gz
          retention-days: 7

  deploy:
    name: Deploy to Tencent Cloud (rsync + PM2)
    needs: build
    if: github.ref == 'refs/heads/main' && (github.event_name == 'push' || github.event_name == 'workflow_dispatch')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: opensteward-release
      - name: Incremental sync via rsync & restart PM2
        env:
          DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
          DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
          DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          DEPLOY_PORT: ${{ secrets.DEPLOY_PORT || '22' }}
          DEPLOY_PATH: ${{ secrets.DEPLOY_PATH || '~/apps/OpenSteward' }}
        run: |
          set -euo pipefail
          mkdir -p "$HOME/.ssh"
          printf '%s\n' "$DEPLOY_SSH_KEY" > "$HOME/.ssh/deploy_key"
          chmod 600 "$HOME/.ssh/deploy_key"
          SSH_OPTS="-i $HOME/.ssh/deploy_key -p $DEPLOY_PORT -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ServerAliveInterval=15"

          REMOTE_DIR="$(ssh $SSH_OPTS "${DEPLOY_USER}@${DEPLOY_HOST}" "mkdir -p ${DEPLOY_PATH} && cd ${DEPLOY_PATH} && pwd")"
          mkdir -p release_unpacked
          tar -xzf opensteward-release.tar.gz -C release_unpacked

          # 增量同步（-c 按内容哈希比对），绝不覆盖 .env 和 data/
          rsync -azc --delete --stats -e "ssh $SSH_OPTS" \
            release_unpacked/dist/ "${DEPLOY_USER}@${DEPLOY_HOST}:${REMOTE_DIR}/dist/"
          rsync -azc --delete --stats -e "ssh $SSH_OPTS" \
            release_unpacked/web/dist/ "${DEPLOY_USER}@${DEPLOY_HOST}:${REMOTE_DIR}/web/dist/"
          rsync -azc --delete --stats -e "ssh $SSH_OPTS" \
            release_unpacked/container/agent-runner/dist/ "${DEPLOY_USER}@${DEPLOY_HOST}:${REMOTE_DIR}/container/agent-runner/dist/"
          rsync -azc -e "ssh $SSH_OPTS" \
            release_unpacked/package.json release_unpacked/package-lock.json \
            "${DEPLOY_USER}@${DEPLOY_HOST}:${REMOTE_DIR}/"

          # 重启并最多等待 30s 健康检查
          ssh $SSH_OPTS "${DEPLOY_USER}@${DEPLOY_HOST}" "bash -s" <<EOF
          set -euo pipefail
          cd '${REMOTE_DIR}'
          if pm2 describe opensteward >/dev/null 2>&1; then
            pm2 restart opensteward --update-env
          else
            pm2 start dist/index.js --name opensteward
          fi
          pm2 save
          for i in \$(seq 1 15); do
            if curl -sf http://127.0.0.1:3000/api/health; then
              echo "Deploy succeeded."
              exit 0
            fi
            sleep 2
          done
          pm2 logs opensteward --lines 30 --nostream || true
          exit 1
          EOF

```

## 第五步：`git push` 验证与日常使用

配置提交到 `main` 后，打开 GitHub 仓库的 **Actions** 标签就能看到整条流水线：

- **绿色对勾**：构建、同步、重启、健康检查全过，直接强制刷新线上页面看效果；
- **红色叉号**：点进报错的步骤看日志；如果只是改完 Secret 或网络抖动，右上角点 **Re-run failed jobs** 就行，不用重新 Build。
- **唯一需要手动进服务器的情况**：如果新增/升级了 `package.json` 里的第三方依赖，或者修改了 `.env` 环境变量，记得 SSH 上服务器补跑一次 `npm install` 并 `pm2 restart opensteward --update-env`。

## 这次实际踩过的 4 个坑（重点避雷）

1. **`ssh.ParsePrivateKey: ssh: no key found`**
填 `DEPLOY_SSH_KEY` 时我一开始顺手把首尾的 `-----BEGIN OPENSSH PRIVATE KEY-----` 和 `-----END OPENSSH PRIVATE KEY-----` 删掉了，结果直接解析失败。记住**私钥一定要完整复制，包括首尾两行和末尾换行**。
2. **海外 Runner 往国内腾讯云传全量 SCP 太慢（19–22 分钟）**
前端 `web/dist` 里包含 KaTeX 字体、Mermaid 等静态资源，合计约 24 MB；用全量 SCP 每次都重传整个压缩包，跨境单流限速非常痛苦。
改成 **`rsync -azc --delete --exclude='*.map'`**（`-c` 按文件内容哈希比对，避免 CI 每次重新编译生成新时间戳导致误重传）后，实测 **24.3 MB 产物只传了 1.6 MB（传输量降了 14.5 倍）**，整条流水线总耗时直接从 **22m35s 降到了 4m18s**。
3. **连续推送导致两个部署撞车（`rsync exit code 23`）**
旧部署在服务器上执行 `rm -rf dist web/dist` 的同时，新部署正在往里面 `rsync` 写入，直接报 `No such file or directory`。加上 `concurrency.cancel-in-progress: true` 后，新推送会自动取消旧任务，彻底解决。
4. **重启后 `sleep 3 && curl` 误报 `exit status 7`**
PM2 重启完成不代表 Node 服务已经初始化完数据库并开始监听 3000 端口，等 3 秒直接 `curl` 会提前判定失败。改成 **最多 15 次 × 2 秒的重试循环** 后，既稳又快。

_(附：Actions 页面偶尔会看到 `Node.js 20 is deprecated` 的黄字 Warning，这是 GitHub 官方插件 `@v4` 本身的运行环境提示，不影响部署，后续有空再升到对应新版即可。)_

## 写在最后

折腾完这一套下来，最大的感受是：**CI/CD 并不是什么高深运维，它就是把你原本每次手动重复敲的那几条命令，写成一份可复现、可回溯的 YAML 剧本交给 GitHub 去跑。** 第一次配可能会在 SSH 密钥、增量同步和健康检查上踩点小坑，但一旦跑通，后面每次改代码只要 `git push` 就能安心等着绿勾上线，体验真的太爽了。
