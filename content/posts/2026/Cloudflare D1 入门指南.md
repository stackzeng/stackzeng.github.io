---
title: "Cloudflare D1 入门指南"
date: 2026-09-24
draft: false
slug: "cloudflare-d1-getting-started"
tags: ["Tutorials"]
---

Cloudflare D1 是 Cloudflare 推出的 Serverless SQL 数据库服务。

D1 是一个运行在 Cloudflare 网络中的 SQLite 数据库，可以和 Cloudflare Workers、Pages 等服务结合，用于快速构建 Web 应用。

## 价格和免费额度

![创建 D1 Database](/images/2026/Snipaste_2026-09-21_15-48-59.png)

Cloudflare D1 提供免费额度，个人开发者和小型项目通常可以直接使用免费版本。

D1 的计费方式主要根据：

- 数据读取量（Rows Read）
- 数据写入量（Rows Written）
- 数据存储空间（Storage）

进行计算。

## 免费额度

Cloudflare Workers Free 计划包含 D1 免费额度：

| 项目   | 免费额度      |
| ---- | --------- |
| 数据读取 | 每天 500 万行 |
| 数据写入 | 每天 10 万行  |
| 数据存储 | 5 GB      |

## 超出免费额度后的价格

如果项目规模增长，可以升级到 Workers Paid 计划。

付费后的价格：

| 项目 | 价格 |
| --- | --- |
| 数据读取 | 每月包含 250 亿行，超出后 $0.001 / 百万行 |
| 数据写入 | 每月包含 5000 万行，超出后 $1 / 百万行 |
| 数据存储 | 包含 5 GB，超出后 $0.75 / GB/月 |

D1 不按照数据库运行时间收费。

也就是说：

- 没有请求时不会产生计算费用
- 不需要购买固定配置服务器
- 只根据实际使用量计费

## 使用方法

### 创建 Database

进入 Cloudflare Dashboard：

Workers & Pages

↓

D1 SQL Database

点击：

Create database

进入创建页面。

![创建 D1 Database](/images/2026/Snipaste_2026-09-21_15-32-00.png)

填写数据库名称。

例如：user

Cloudflare D1 支持自动选择数据库位置：Location

系统会根据当前情况选择合适的数据区域。

如果项目有数据合规要求，也可以选择：

Specify jurisdiction

指定数据库运行和存储的位置。

完成配置后点击：

Create

即可创建一个新的 D1 Database。

## 创建 Table

创建 Database 后，需要创建数据表用于存储业务数据。

进入 D1 数据库管理页面：

点击：

Create table

进入创建表页面。

![创建 D1 Table](/images/2026/Snipaste_2026-09-21_15-33-59.png)

首先填写：Table name

也可以通过 SQL 创建：

CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

创建完成后，可以使用 SQL 操作数据。

插入数据：

INSERT INTO users(name,email)
VALUES
('Tom','tom@example.com');

查询数据：

SELECT * FROM users;

## D1 的优势

最大的优势是和 cloudflare 的生态完美贴合，非常方便。

## 总结

Cloudflare D1 是一个简单、轻量、易使用的 Serverless SQL 数据库。

它基于 SQLite，与 Cloudflare Workers 深度结合，非常适合：

- AI 工具站
- 独立开发项目
- 小型 SaaS
- Web 应用 MVP