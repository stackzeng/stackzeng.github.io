---
title: "Cloudflare 部署避坑：后台配置的环境变量突然没了"
date: 2026-09-20
draft: false
slug: "cloudflare-env-vars-lost"
tags: ["Tutorials"]
---

最近部署一个网站时，我遇到了一个问题：

我明明已经在 Cloudflare 的 **Settings → Variables and Secrets** 里配置好了环境变量，结果重新部署一次之后，发现其中一些变量居然被删掉了。

一开始还以为是 Cloudflare 的问题，后来排查才发现，问题出在项目里的：

`wrangler.jsonc`

而这个文件，还是 AI 写代码的时候顺手帮我生成并配置的。

## 为什么环境变量会被删掉？

如果项目使用 Wrangler 部署，比如：

```bash
npx wrangler deploy
````

那么 `wrangler.jsonc` 会成为 Cloudflare Worker 的部署配置。

例如 AI 给项目生成了：

```
{
  "vars": {
    "APP_ENV": "production"
  }
}
```

与此同时，你又在 Cloudflare 后台手动配置了：

```
APP_ENV=production
API_URL=https://api.example.com
```

下一次执行：

```
npx wrangler deploy
```

就会出现：APP_ENV 还在，但：API_URL 没了。

Wrangler 会根据 `wrangler.jsonc` 中的 `vars` 更新远程环境变量。

如果某个普通环境变量只存在于 Cloudflare Dashboard，却没有写进 Wrangler 配置，部署时会被删除。

AI 帮你修改项目时，可能顺手往 `wrangler.jsonc` 塞一些配置，但你自己又习惯在 Cloudflare 后台维护环境变量。

两套配置混在一起，很容易出现覆盖问题。

## `keep_vars` 是干什么的？

Cloudflare 提供了一个配置：

```
{
  "keep_vars": true
}
```

它的作用就是：

**部署的时候，保留 Cloudflare Dashboard 中已经存在的普通环境变量。**

如果你的环境变量主要在 Cloudflare 后台管理，这个配置会比较有用。

## Secret 会不会一起被删？

这里还有一个非常重要的区别。

Cloudflare 中的变量大致可以分成：

```
Variable
Secret
```

普通的 `Variable` 会受到 Wrangler `vars` 配置影响。

但 Secret 默认不会因为普通的 wrangler deploy 被删除。

比如 Cloudflare 后台有：

```
OPENAI_API_KEY=********
DATABASE_URL=********
```

即使你的 `wrangler.jsonc` 里面完全没有这两个 Secret，正常执行：

```
npx wrangler deploy
```

它们仍然会保留。

所以可以简单记住：

```
普通变量 vars
→ 会被 Wrangler 覆盖或删除

Secret
→ 默认会保留
```

`keep_vars` 主要解决的是普通变量的问题。

## 项目里的最佳实践

经过这次踩坑，我现在更倾向于把业务配置统一放到 Cloudflare 后台管理。

`wrangler.jsonc` 里开启：

```
{
  "keep_vars": true
}
```

然后业务相关的普通环境变量，例如：

```
APP_ENV
API_URL
SITE_URL
```

统一放到 Cloudflare：

```
Settings → Variables and Secrets
```

API Key、数据库密码等敏感信息，例如：

```
OPENAI_API_KEY
DATABASE_URL
STRIPE_SECRET_KEY
```

同样放到这里，只是类型设置成 **Secret**。

这样做之后，配置关系会非常清晰：

```
wrangler.jsonc
→ keep_vars: true
→ 负责保留 Cloudflare 后台配置

Cloudflare Settings
→ 普通环境变量
→ Secret
→ 业务配置统一在这里管理
```

最大的好处就是避免同时维护两套配置。

以后新增、修改业务环境变量，只需要去 Cloudflare Dashboard 操作，不需要再同步修改 `wrangler.jsonc`。

同时也可以避免 AI 修改代码时，顺手改了 `wrangler.jsonc` 中的 `vars`，导致下一次部署把线上配置覆盖掉。

对于经常用 AI 写代码、又直接通过 Wrangler 部署项目的场景，这种方式会省心很多。
