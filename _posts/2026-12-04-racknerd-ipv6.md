---
layout: post
title: "移动家宽连 RackNerd IPv4 经常超时，我迁到洛杉矶后配了四条线路"
date: 2026-12-04 11:00:00 +0800
permalink: /2026/12/04/racknerd-ipv6.html
categories: [网络与服务器]
tags: [RackNerd, IPv6, Cloudflare, Clash]
---

我一开始买的是 RackNerd 圣何塞机房，看中的是流量给得多。结果在我家中国移动宽带上，IPv4 的 SSH 经常超时，代理端口有时也连不上。同一台 VPS 从另一台海外服务器却能连通。这个对照帮我把问题缩小到家宽到 VPS 的连接。

后来我迁到洛杉矶 DC-03，申请了原生 IPv6，再给 RackNerd 配了四种接入方式。现在 RackNerd 跑日常流量，DediOne 独立备用。DediOne 在我这条家宽上的表现一直比较稳。

## 买 VPS 前先问机房，再看运营商线路

我当时问了客服，圣何塞这台加不了原生 IPv6，迁到洛杉矶 DC-03 后才申请成功。如果买 RackNerd 的美国机房并且需要 IPv6，我会优先问洛杉矶。RackNerd 官方也列出了法国，因此下单前要确认具体机房和套餐。［[RackNerd KVM VPS 与 IPv6 说明](https://racknerd.com/kvm-vps)］

移动、电信和联通到同一个机房，表现可能差很多。商品页写「亚洲优化」时，我会问清楚优化的是哪家运营商、去程还是回程。能拿到测试 IP，就在自己家宽的晚高峰测一下。除了 Ping，也要测实际要用的 TCP 端口和 HTTPS。

我选择的是重建 VPS。旧机数据会被清掉，所以迁移前先备份代理、监控和应用配置，数据库另外导出。新机器开通后，再逐项恢复和测试，把 SSH 别名切到新地址并核对主机指纹。

## RackNerd 的四条线路

| 线路 | 实际路径 | 配置 |
|---|---|---|
| **IPv4 直连** | 客户端 → RackNerd 公网 IPv4 | VPS 跑 Shadowsocks，客户端填公网 IPv4、代理端口、加密方式和密码。我家移动宽带直连仍偶尔超时，这条保留作备选。 |
| **IPv6 直连** | 客户端 → RackNerd 公网 IPv6 | 通过工单申请地址后，把一个公网 IPv6 和默认路由写进 VPS 的持久网络配置。Shadowsocks 监听 IPv6，客户端复制一份节点并换成 IPv6 地址。ClashFX 要检查运行中的 IPv6 开关，我遇到过 YAML 已启用、核心实际仍关闭的情况。 |
| **CF 转发** | 客户端 → Cloudflare → Nginx → Shadowsocks WebSocket | Cloudflare 子域名开启代理，源站 A 记录指向新 VPS。客户端用 Shadowsocks 加 `v2ray-plugin`，启用 WebSocket 和 TLS。Nginx 在 443 端口接入，将对应 WebSocket 路径转到本机后端。客户端的 Host、域名和路径要对上。 |
| **CFPilot 转发** | 客户端 → CFPilot Pages 数据面 → RackNerd 的认证出口代理 → 目标网站 | 部署两个 Pages 项目，分别上传 CFPilot 官方数据面和控制面，绑定同一个专用 KV，两边配置相同的 UUID 和 WebSocket 路径。控制面提供面板和订阅，客户端使用 VLESS + WebSocket + TLS 接入数据面。数据面通过 `HTTP_PROXY` 连接 RackNerd 上由 Nginx 提供 TLS、Squid 提供认证的 CONNECT 代理。出口域名使用 DNS only，凭据存在 Pages Secret。 |

普通 CF 转发可以保留 IPv4 回源，客户端仍可以通过 IPv6 连接 Cloudflare。CFPilot 通过 Squid 出口时，目标网站看到的是 RackNerd 的 IP。四条线路最后都依赖同一台 VPS，所以我保留 DediOne 作为整机或机房故障时的独立备份。［[Cloudflare IPv6 兼容性](https://developers.cloudflare.com/network/ipv6-compatibility/) · [CFPilot 部署说明](https://github.com/xmwengxing/CFPilot#部署)］

## CFPilot 的一个 TLS 坑

当时 HTTP 能过，HTTPS 却报 TLS 错。抓包发现，这个版本在拼带认证的 CONNECT 请求时多写了一个换行。Squid 建好隧道后，把多余的换行发给了目标网站。网站在 TLS 握手前收到明文，回了 `400 Bad Request`，客户端才显示成 TLS 错误。

修正后重新部署，我验证了两件事：通过节点访问 HTTPS 测速地址返回 `204`，以及通过 HTTPS 查询的出口确实是 RackNerd。以后更新 CFPilot 数据面，我也会重新测这两项。

## 客户端怎么用

Clash 的 `VPS` 选择组里只有 `RackNerd 自动` 和 `DediOne`。RackNerd 自动组按 IPv4 直连、IPv6 直连、CF 转发、CFPilot 转发的顺序探测可用线路。手机用 Shadowrocket，先扫码导入节点，再加载带同名策略组的分流配置。

我现在的做法很简单，平时用 RackNerd 的大流量套餐，出现整机或线路问题就切 DediOne。每条线路都从实际用它的网络测一遍。端口能连以后，再通过节点打开 HTTPS 和查询出口。

*文章已省略实际 IP、域名、账号、工单号和连接凭据。*
