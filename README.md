# 中文抖音 CLI · douyin-cli-zh

面向中文开发者的抖音命令行工具入门、使用示例与常见问题。围绕抖音热搜、公开视频信息、JSON 数据导出、HTTP API 和 MCP，帮助你把命令行接入自己的工作流。

**当前定位：中文文档与示例仓库。** 本仓库尚未提供独立 CLI 程序；以下 `douyin` 命令来自 [tamnd/douyin-cli](https://github.com/tamnd/douyin-cli)。我们整理中文使用路径，保留上游来源，不代表抖音或字节跳动官方。

## 快速开始

先安装 Go，并确保 Go 的 bin 目录在 PATH 中。按上游说明安装：

```bash
go install github.com/tamnd/douyin-cli/cmd/douyin@latest
douyin --help
douyin hot
```

macOS 用户也可按上游提供的 Homebrew 方式安装：

```bash
brew install tamnd/tap/douyin
```

## 常用命令

| 需求 | 命令 | 说明 |
| --- | --- | --- |
| 看抖音热搜 | `douyin hot` | 热搜榜 |
| 看视频热榜前十 | `douyin hot --tab video -n 10` | 限制结果数量 |
| 导出 JSON | `douyin hot -o json > hot.json` | 保存到本地 |
| 选择字段 | `douyin hot --fields rank,word,hot_value` | 排名、关键词和热度 |
| 查询视频 | `douyin video <视频链接或ID>` | 可能受登录态或风控影响 |
| 搜索关键词 | `douyin search 美食 -n 20` | 可能受登录态或风控影响 |
| 启动 HTTP 服务 | `douyin serve` | 上游默认端口 8080 |
| 启动 MCP 服务 | `douyin mcp` | stdio 模式 |

尖括号内容需要替换成你的实际参数，不要原样执行。

## 能用到什么程度

上游说明热搜接口可公开读取；视频、用户、作品、评论和搜索接口可能受到平台风控、网络环境及会话状态限制。安装成功不代表所有接口都可用。本仓库尚未逐项进行实时接口验证，不承诺免登录读取全部数据。

遇到空响应或验证页面，先阅读 [常见问题](docs/faq.md)，不要把异常响应当成正常数据，也不要通过高频重试增加请求压力。

## 文档导航

- [中文使用指南](docs/usage.md)
- [常见问题与能力边界](docs/faq.md)
- [贡献说明](CONTRIBUTING.md)
- [上游项目与许可证](https://github.com/tamnd/douyin-cli)

## 与 douyin-open-cli 的区别

这里介绍的 `douyin` 是社区工具，主要读取公开网页数据。`douyin-open-cli` 是另一个命令行客户端，涉及开放接口与账号授权，不能混用命令、登录态或权限说明。本仓库不提供账号凭证，也不承诺视频发布、自动评论或 AI 分身功能。

## 参与与反馈

欢迎通过 Issues 提交中文文档建议、安装问题和脱敏后的报错。请附操作系统、CLI 版本、执行命令和预期结果。不要提交 Cookie、Token、手机号或私人数据。

计划补充：跨平台安装说明、真实环境验证记录、常见错误排查。功能完成后再标注可用。

搜索关键词：中文抖音 CLI、抖音命令行工具、Douyin CLI、抖音热搜、JSON 导出、MCP 中文指南。

## 许可与致谢

本仓库原创文档采用 MIT 许可证。上游程序由 tamnd/douyin-cli 提供，采用 Apache-2.0 许可证，其权利与许可独立适用。本仓库未复制上游程序源码。
