---
title: "用 Cloudflare Email Routing 免费搞定域名邮箱"
date: 2026-09-20
draft: false
slug: "cloudflare-email-routing-domain-email"
tags: ["Tutorials"]
---

网站上总不能一直留自己的 Gmail，最好能有一个 `support@自己的域名.com`。

Cloudflare 自带了一个 **Email Routing** 功能，可以给自己的域名创建自定义邮箱地址，然后把收到的邮件自动转发到平时使用的 Gmail、Outlook 等邮箱。

做下简单记录。

## 1. 开启 Email Routing

进入 Cloudflare 后台：

`Compute → Email Service → Email Routing`

可以看到 **Onboard Domain**。

![开启 Cloudflare Email Routing](/images/2026/Snipaste_2026-09-20_10-12-48.png)

点击以后，选择需要配置邮箱的域名。

![选择需要配置的域名](/images/2026/Snipaste_2026-09-20_10-13-05.png)

Cloudflare 会引导完成这个域名的 Email Routing 配置。

## 2. 添加自己的真实邮箱

接下来进入：

`Email Routing → Destination addresses`

这里填写自己真正接收邮件的邮箱，比如 Gmail。

![添加真实收件邮箱](/images/2026/Snipaste_2026-09-20_10-16-51.png)

添加以后，需要完成邮箱验证。

这个地址不会展示给网站用户，它只是 Cloudflare 最终转发邮件的目标邮箱。

## 3. 创建 support 邮箱

最后进入 Routing Rules，创建一条新的规则。

比如：

`support@你的域名.com`

Action 选择：

`Send to an email`

Destination 再选择刚才验证过的真实邮箱。

![创建 support 邮箱转发规则](/images/2026/Snipaste_2026-09-20_10-25-35.png)

保存以后，整个链路就完成了：

`用户 → support@你的域名.com → Cloudflare → 你的 Gmail`

之后网站的 Contact、Privacy、用户反馈、售后支持，都可以统一使用这个域名邮箱。

## 很适合个人开发者

如果只是想给自己的工具站准备一个：

- support@
- hello@
- contact@
- admin@

Cloudflare Email Routing 基本就够用了。

它更像一个**域名邮箱转发器**，适合用来接收邮件。

对于刚上线的小工具站，我一般会先把 Email Routing 配好。