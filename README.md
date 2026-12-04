# 抖音 CLI · douyin-cli

抖音开放 CLI 与 Skill 安装、扫码登录，以及社区抖音命令行工具的使用指南和示例。

**当前定位：文档与示例仓库，尚未提供独立 CLI 程序。** 本项目独立维护，不代表抖音或字节跳动官方。

## 让 AI Agent 安装并引导登录

复制下面这段话，发送给支持执行命令和读取 Skill 的 AI Agent：

```text
参考这份指南安装抖音开放 CLI 和 Skill，并引导我登录：
https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md

请按我的操作系统执行安装，展示本次登录二维码，等我在抖音 App 中扫码确认后，再检查登录是否成功。
```

- **安装内容**：抖音开放 CLI 与配套 Skill，支持的平台详见安装指南。这是开发工具安装入口，不是抖音手机 App 下载地址。
- **授权方式**：使用抖音 App 扫描 Agent 展示的二维码，并确认授权。
- **登录有效期**：以 CLI 返回的实际授权状态为准。需要重新授权时，由 Agent 展示新的二维码，你仍需扫码确认。
- **关于 24 小时**：当前安装指南中的 24 小时指普通命令检查更新的间隔，不能据此认定登录会话有效期为 24 小时。

来源：[抖音开放 CLI 安装指南](https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md)。

安装后可查看帮助或手动登录：

```bash
douyin-open-cli --help
douyin-open-cli auth login
douyin-open-cli auth status
```

## 社区工具 douyin

以下 `douyin` 命令来自 [tamnd/douyin-cli](https://github.com/tamnd/douyin-cli)，与上面的 `douyin-open-cli` 是不同工具。安装命令、账号授权和能力范围不能混用。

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

- [使用指南](docs/usage.md)
- [常见问题与能力边界](docs/faq.md)
- [贡献说明](CONTRIBUTING.md)
- [上游项目与许可证](https://github.com/tamnd/douyin-cli)

## 与 douyin-open-cli 的区别

这里介绍的 `douyin` 是社区工具，主要读取公开网页数据。`douyin-open-cli` 是另一个命令行客户端，涉及开放接口与账号授权，不能混用命令、登录态或权限说明。本仓库不提供账号凭证，也不承诺视频发布、自动评论或 AI 分身功能。

## 参与与反馈

欢迎通过 Issues 提交文档建议、安装问题和脱敏后的报错。请附操作系统、CLI 版本、执行命令和预期结果。不要提交 Cookie、Token、手机号或私人数据。

计划补充：跨平台安装说明、真实环境验证记录、常见错误排查。功能完成后再标注可用。

搜索关键词：抖音 CLI、抖音命令行工具、Douyin CLI、抖音热搜、JSON 导出、MCP 指南。

## 许可与致谢

本仓库原创文档采用 MIT 许可证。上游程序由 tamnd/douyin-cli 提供，采用 Apache-2.0 许可证，其权利与许可独立适用。本仓库未复制上游程序源码。
