---
title: "像 Git 管理代码一样管理数据库，Neon 让个人开发者拥有云端 PostgreSQL"
date: 2026-09-21
draft: false
slug: "neon-cloud-postgresql"
tags: ["Tutorials"]
---

Neon 是我目前在用的数据库产品。

https://neon.com/pricing

它把数据库引入了类似 Git 的管理方式，让 PostgreSQL 数据库也可以创建分支、独立测试，非常适合小型 SaaS 项目。

## Neon 是什么？

Neon 是一个 Serverless PostgreSQL 数据库服务。

Neon 提供的是一个云端 PostgreSQL 数据库，同时加入了现代化开发体验：

- 自动扩缩容
- 数据库自动休眠
- 数据库分支
- 用户认证

当项目没有访问时，可以自动降低资源消耗；

有用户访问时，再自动恢复运行。

## 价格

Neon 提供免费和按量付费两种主要方式。

![Neon价格](/images/2026/Snipaste_2026-09-21_11-25-33.png)

## Free 免费计划

适合：

- 学习 PostgreSQL
- 个人项目
- MVP 产品
- 小型工具站

免费计划包含：

- 100 个数据库项目
- 每个项目每月 100 CU-hours 计算额度
- 每个项目 0.5 GB 存储空间
- 最大 2 CU（8 GB RAM）
- 支持数据库分支
- 自动休眠

对于刚开始开发的 AI 工具或者独立项目来说，免费版本已经可以满足很多场景。

## Launch 计划

Launch 采用按使用量计费。

典型费用：

约 $15 / 月起。

主要增加：

- 更高计算资源
- 更大存储空间
- 更多运行时间
- 更适合正式上线的小型 SaaS

## 使用 Neon 创建数据库

进入 Neon 后，第一步就是创建 Project。

![创建数据库分支](/images/2026/Snipaste_2026-09-21_13-42-48.png)

创建项目时，需要配置：

- Project name
- PostgreSQL 版本
- Region 地区

创建完成后，就会得到一个 PostgreSQL 数据库连接地址。

也可以用 DataGrip 直接连接管理，很方便。

## 创建数据库分支

Neon 最大的特色功能之一，就是 Database Branching。

它可以像 Git 一样创建数据库分支。

![创建数据库分支](/images/2026/Snipaste_2026-09-21_13-44-23.png)

例如：生产环境：production，开发环境：dev。

## Neon 支持 Google Auth 用户管理

除了数据库功能，Neon 还提供了用户认证能力。

![Neon Auth](/images/2026/Snipaste_2026-09-21_14-15-00.png)

开启 Neon Auth 后，可以快速接入：

- Google 登录
- GitHub 登录
- Email 登录

## 总结

Neon 最大的特点，是把数据库开发方式变得更加现代化。

现在：代码有 Git，数据库也可以有 Branch。

它不仅提供 PostgreSQL 数据库，更提供了一套适合快速开发、快速测试、快速上线的数据库工作方式。