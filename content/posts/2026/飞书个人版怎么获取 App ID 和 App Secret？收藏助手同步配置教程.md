---
title: "飞书个人版怎么获取 App ID 和 App Secret？收藏助手同步配置教程"
date: 2026-12-08
description: "从创建飞书自建应用、开通多维表格权限，到复制 App ID 和 App Secret，完成网站与关键词收藏助手的飞书同步配置。"
slug: "feishu-app-id-secret-setup"
---

「网站与关键词收藏助手」可以把收藏的网站和关键词同步到你自己的飞书多维表格。

配置时需要准备三项内容：**App ID、App Secret 和飞书多维表格链接**。

前两项从飞书开放平台复制，表格链接从浏览器地址栏复制。

下面以飞书个人版为例，从创建应用开始配置。

## 1. 创建飞书自建应用

打开<a href="https://open.feishu.cn/app?lang=zh-CN" target="_blank" rel="noopener noreferrer">飞书开放平台开发者后台</a>，用你的飞书账号登录，点击 **「创建企业自建应用」**。

飞书个人版也使用这个入口。

应用名称可以填写「网站与关键词收藏助手」，描述可以写「将收藏的网站和关键词同步到飞书多维表格」。

选择一个图标，然后点击「创建」。

![在飞书个人版创建企业自建应用](/images/2026/Snipaste_2026-12-06_12-45-05.png)

## 2. 添加机器人能力

进入刚创建的应用，点击左侧的 **「添加应用能力」**。

在「按能力添加」中找到「机器人」，点击「添加」。

添加这项能力后，应用才能作为文档应用加入你创建的多维表格。

<a href="https://open.feishu.cn/document/server-docs/docs/docs-overview?lang=zh-CN" target="_blank" rel="noopener noreferrer">飞书云文档授权说明</a>

![在飞书开发者后台为自建应用添加机器人能力](/images/2026/Snipaste_2026-12-06_12-46-48.png)

## 3. 开通多维表格权限

点击左侧 **「权限管理 → 开通权限」**，切换到 **「应用身份权限」**，搜索 `bitable:app`。勾选「查看、评论、编辑和管理多维表格」，然后确认开通。

插件会用这项权限读取和写入收藏。插件的 CSV 导出直接读取本地收藏，因此可以让下方的 `bitable:app:readonly` 保持未勾选。

<a href="https://open.feishu.cn/document/server-docs/docs/bitable-v1/app-table-record/create?lang=zh-CN" target="_blank" rel="noopener noreferrer">飞书新增记录接口的权限说明</a>

![开通 bitable:app 多维表格应用身份权限](/images/2026/Snipaste_2026-12-06_12-50-18.png)

如果是知识库的 wiki 多维表格，搜索 `wiki:node:read`，勾选「查看知识空间节点信息」。

![开通 bitable:app 多维表格应用身份权限](/images/2026/Snipaste_2026-12-09_10-29-42.png)

## 4. 发布应用版本

打开左侧的 **「版本管理与发布」**，点击「创建版本」。

首次发布可以填写版本号 `1.0.0`，更新说明填写「启用收藏同步」。

如果页面要求选择移动端和桌面端的默认能力，两项都选「机器人」。

保存后提交发布。截图中的个人版应用显示「本次发布免审核」，提交后即可上线。发布完成后，确认页面顶部显示「已启用」。

<a href="https://open.feishu.cn/changelog?abilityType=Tool&lang=zh-CN" target="_blank" rel="noopener noreferrer">飞书个人用户自建应用说明</a>

![在版本管理与发布中填写飞书应用版本信息](/images/2026/Snipaste_2026-12-06_12-54-05.png)

## 5. 在多维表格里打开「添加文档应用」

回到飞书云盘，新建一份空白的 **「多维表格」**，例如命名为「网站与关键词收藏」。

打开它，点击右上角的 **「… → 更多 → 添加文档应用」**。

开发者后台的权限决定应用可以调用哪些接口。这一步决定应用可以访问哪一份多维表格。

<a href="https://open.feishu.cn/document/server-docs/docs/docs-overview?lang=zh-CN" target="_blank" rel="noopener noreferrer">飞书云文档授权说明</a>

![从飞书多维表格右上角菜单打开添加文档应用](/images/2026/Snipaste_2026-12-06_12-54-53.png)

## 6. 搜索自建应用并授权

在「文档应用」面板里，搜索第 1 步填写的应用名称，选中对应结果。添加后，给应用授予 **「可管理」** 权限，以便插件创建数据表并读写收藏。

随后复制这份多维表格的浏览器地址。

插件需要的是**完整链接**，路径应包含 `/base/`，例如 `https://my.feishu.cn/base/示例ID`。 <a href="https://open.feishu.cn/document/docs/bitable-v1/faq?lang=zh-CN" target="_blank" rel="noopener noreferrer">飞书多维表格权限常见问题</a>

![在文档应用面板搜索网站与关键词收藏助手](/images/2026/Snipaste_2026-12-06_12-55-03.png)

## 7. 复制 App ID 和 App Secret

回到飞书开发者后台，打开刚发布的应用，点击左侧的 **「凭证与基础信息」**。

在「应用凭证」区域，分别点击 **App ID** 和 **App Secret** 旁边的复制图标。

App ID 通常以 `cli_` 开头。

App Secret 是应用密钥，可以直接用复制按钮获取。请把它粘贴到自己的插件设置里，避免发到聊天、公开文章或截图中。

![在凭证与基础信息页面复制 App ID 和 App Secret](/images/2026/Snipaste_2026-12-06_19-06-30.png)

## 8. 粘贴到插件并开启同步

打开「网站与关键词收藏助手」的收藏管理页，点击左侧 **「设置」**，找到「飞书同步」。按以下对应关系填写：

| 插件输入框 | 填写内容 |
| --- | --- |
| App ID | 第 7 步复制的 App ID |
| App Secret | 第 7 步复制的应用密钥 |
| 飞书多维表格链接 | 第 6 步复制的完整 `/base/` 链接 |

![在收藏助手设置页填写 App ID、App Secret 和多维表格链接](/images/2026/Snipaste_2026-12-06_19-05-24.png)

上图是旧版设置界面。当前版本填好后，先点 **「测试连接」**。如果 Chrome 弹出访问飞书开放平台的授权提示，点击允许。

看到「读取和写入均成功」后，再点 **「保存配置」**，插件就会自动同步。测试时写入的是一条专用测试记录，实际收藏会在保存配置后开始同步。

## 测试失败时先检查什么

- **应用鉴权失败**：从同一个自建应用重新复制 App ID 和 App Secret，确认两项没有填反。
- **搜索不到文档应用**：确认应用已添加机器人、已开通 `bitable:app`，并且版本已经发布。再检查开发者后台和多维表格是否使用同一个飞书账号。
- **能读取但不能写入**：回到目标多维表格，检查是否已把应用添加为文档应用并授予「可管理」权限。
