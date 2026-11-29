---
title: "Turso 一个基于 SQLite 的云数据库，适合快速构建 Web 应用"
date: 2026-09-23
draft: false
slug: "turso-sqlite-cloud-database"
tags: ["Tutorials"]
---

Turso 是一个基于 SQLite 构建的云数据库平台，它保留了 SQLite 简单、轻量的特点，同时增加了云端数据库能力，让开发者可以快速创建和管理数据库。

简单理解：

> Turso = SQLite + 云数据库 + 现代 Web 应用开发能力。

## Turso 价格

Turso 提供免费版本，对于个人开发者和测试项目比较友好。

![Turso价格](/images/2026/Snipaste_2026-09-21_15-04-12.png)

## Free

价格：$0/month

包含：

- 数据库数量：100 个
- 存储空间：5GB
- Monthly Rows Read：500 Million
- Monthly Rows Written：10 Million
- Monthly Syncs：3GB
- Point-In-Time Restore：1 天

## Developer

价格：$4.99/month

包含：

- 无限数据库
- 9GB 存储
- Monthly Rows Read：2.5 Billion
- Monthly Rows Written：25 Million
- 更多备份和恢复能力

## Turso 使用方法

### 创建 Database

进入 Turso 控制台。

点击：

```text
Create Database
```

创建新的数据库。

![创建数据库](/images/2026/Snipaste_2026-09-21_15-04-33.png)

填写数据库信息。

### Name

数据库名称。

例如：

```text
user
```

### Group

选择数据库所在区域。

例如：

```text
default
(AWS US East Virginia)
```

点击：

```text
Create Database
```

即可创建数据库。

创建完成后，可以获得连接信息：

```text
DATABASE_URL

AUTH_TOKEN
```

项目中通过这些信息连接 Turso。

##  创建数据表

创建数据库以后，需要创建数据表。

Turso 提供两种方式：

- Schema 页面创建
- SQL Console 创建

进入：

```text
Schema
```

点击：

```text
New entity
```

创建新的数据表。

![创建数据表](/images/2026/Snipaste_2026-09-21_15-15-14.png)

例如创建一个用户表：

表名：

```text
users
```


最终生成：

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT,
    email TEXT,
    created_at DATETIME
);
```

## 总结

Turso 的主要特点：

- 基于 SQLite，简单易上手
- 创建数据库速度快
- 支持云端访问
- 免费额度适合个人项目
- 支持多个数据库


对于独立开发者来说，如果正在开发：

- AI 工具站
- 小型 SaaS
- Landing Page
- Chrome 插件
- 在线工具

Turso 是一个不错的数据库选择。