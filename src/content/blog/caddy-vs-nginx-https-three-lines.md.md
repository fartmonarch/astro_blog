---
title: 以前配 Nginx 折腾半天 HTTPS，现在 Caddy 3 行搞定了
description: 部署 OpenSteward 到腾讯云服务器时实操对比 Caddy 与 Nginx，顺便聊聊 Cloudflare DNS 小黄云绕海外变慢的小坑。
pubDate: 2026-12-20
updatedDate: ''
categories:
  - 运维笔记
tags: []
---

今天让 Antigravity 帮我把 OpenSteward 部署到我的云服务器上，发现它反向代理用的不是大家最常提的 Nginx，而是 Caddy。之前我对 Caddy 也有点印象，但一直没真正在自己项目里用起来；这次实操下来，才算真正搞明白了它和 Nginx 的区别。写这篇博客记录一下两者的主要差异、什么时候该选谁，以及这次在 Cloudflare DNS 解析上踩到的一个小坑。

## 一、为什么发现了 Caddy

以前一提到给服务器配域名和 HTTPS，脑子里的条件反射就是：

> 装 Nginx → 写一堆 `server {}` 配置 → 装 Certbot 申请 Let's Encrypt 证书 → 再惦记着配置自动续签，顺便还要确认 WebSocket 请求头有没有漏转。

这次部署 `OpenSteward`（一个带实时流式对话、依赖 WebSocket 的 Node.js 应用）时，配置文件里只给了我 **3 行**：

```plain
steward.fartmonarch.xyz {
    reverse_proxy 127.0.0.1:3000
}

```

然后 `sudo systemctl reload caddy`，HTTPS 证书自动签好了，HTTP 自动跳 HTTPS，连 WebSocket 长连接都默认通了。那一刻确实有点被惊艳到——原来自己平时在 Nginx 上折腾半天的活，换个工具真就是 3 行的事。

## 二、它们到底是干嘛用的？先用大白话讲反向代理

不管 Nginx 还是 Caddy，在我的这次部署里，它们干的都是同一件事：**反向代理（Reverse Proxy）**。

可以把它理解成写字楼大厅里的**前台保安**：

```plain
访客浏览器 --HTTPS/WSS (443)--> [ Caddy / Nginx ] --HTTP/WS (3000)--> [ Node.js 服务 ]

```

- 真正干活的 OpenSteward 服务只安安静静跑在服务器内部 `127.0.0.1:3000` 上，**不直接暴露给公网**。
- 外部访客统一敲 `https://steward.fartmonarch.xyz`（443 端口）的门，由“前台”负责：
    1. **门面与安全**：统一处理 HTTPS 加密解密（SSL 证书）；
    2. **转发请求**：把普通网页请求和 WebSocket 长连接转给后端的 3000 端口；
    3. **多服务共存**：以后同一台服务器上再加别的服务，只要再绑一个二级域名，前台按域名分流就行，不用把各种奇怪端口（`:3000`、`:8080`）露在外面。

## 三、Nginx vs Caddy：核心区别对比

把这次的 3 行 Caddy 配置换成等价的 Nginx 配置，直观感受一下差别：

**Caddy（`/etc/caddy/Caddyfile`）：**

```plain
steward.fartmonarch.xyz {
    reverse_proxy 127.0.0.1:3000
}

```

**Nginx（还需要额外用 Certbot 申请和维护证书）：**

```mdx
server {
    listen 80;
    server_name steward.fartmonarch.xyz;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name steward.fartmonarch.xyz;

    ssl_certificate     /etc/letsencrypt/live/steward.fartmonarch.xyz/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/steward.fartmonarch.xyz/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```

对于带实时流式响应的应用，用 Nginx 如果漏掉了 `Upgrade` 和 `Connection "upgrade"` 这两行，就会出现“网页能打开，但 AI 消息死活不流式返回”的经典问题；而 Caddy 默认就把这些处理好了。

| 对比维度 | Caddy | Nginx |
| --- | --- | --- |
| **配置语法** | 极简（Caddyfile），对个人开发者极其友好 | 语法偏底层、较冗长，但控制粒度极细 |
| **HTTPS 证书** | **开箱即用**，自动申请 + 自动续签 | 需搭配 Certbot / acme.sh 或手动配证书 |
| **WebSocket 支持** | 默认原生透明转发 | 需手动写 `Upgrade` / `Connection` 等头 |
| **极限性能与内存** | 足够应付绝大多数中小站点与个人服务 | C 语言编写，超高并发极限性能与生态更强 |
| **学习成本 / 资料** | 上手极快，国内中文资料相对少一些 | 老牌行业标准，几乎所有报错都能搜到现成答案 |

## 四、这次部署的小坑：Cloudflare DNS 小黄云 vs 灰云

我的域名 `fartmonarch.xyz` 托管在 Cloudflare 上（之前在国内已经完成备案，主站 `www` 绑着 Vercel 上的 Astro 博客）。这次给 OpenSteward 加了二级域名 `steward.fartmonarch.xyz`，解析时顺手留意了一个经典坑：

- **小黄云（Proxied / 开启代理）**：流量会先绕到 Cloudflare 的边缘节点，再回源到你的国内腾讯云服务器。对于**国内已备案域名 + 国内服务器**来说，这样反而容易绕道海外节点，导致访问延迟变高、偶发连接变慢。
- **灰云（DNS Only / 仅 DNS）**：Cloudflare 只负责把域名解析到你的腾讯云公网 IP，国内用户直接连你的服务器。再配合服务器上的 **Caddy 自动签发 Let's Encrypt 免费 HTTPS 证书**，既保证了全站 HTTPS，又是直连最低延迟。

所以如果你也是**国内服务器 + 已备案域名**，建议先切到**灰云（仅 DNS）**，把 HTTPS 和反向代理安心交给 Caddy。

（小提示：别忘了在云服务器的防火墙/安全组里放行 `TCP 80` 和 `TCP 443`，`80` 端口不仅用于 HTTP 跳转，也是 Caddy 自动申请证书校验必需的。）

## 五、总结：不吹不黑，什么时候用谁？

折腾下来我的判断很简单，没有什么“谁彻底取代谁”，纯粹看场景：

- **优先用 Caddy 的场景**：
    - 个人项目、Side Project、Demo 演示站；
    - 轻量服务器（比如 2H4G）快速上线一个带 HTTPS 和 WebSocket 的服务；
    - 不想把时间浪费在折腾 SSL 证书续签和冗长模板配置上。
- **优先用 Nginx 的场景**：
    - 超高并发生产网关、需要非常细致的缓存/限流/自定义模块调优；
    - 团队已有成熟的 Nginx 运维规范和监控体系；
    - 一些历史老项目本身就基于 Nginx 跑着。

对我这种个人开发者 + 腾讯云 2H4G 部署轻量 AI 工作台的场景来说，**Caddy 3 行配置 + 灰云直连** 真的省心太多。以后新起小项目，我大概率都会先上 Caddy 了。
