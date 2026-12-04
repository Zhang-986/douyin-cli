# 中文使用指南

## 查看帮助

```bash
douyin --help
douyin hot --help
```

命令参数以你安装版本的帮助为准。

## 热搜导出

```bash
douyin hot -o json > hot.json
```

先检查退出状态和文件内容再交给后续程序。重定向会覆盖同名文件，保存历史记录时请使用不同文件名。

安装 jq 后，可以使用上游支持的管道输出：

```bash
douyin hot | jq
```

## HTTP 与 MCP

```bash
douyin serve
```

服务启动后，上游提供 `/healthz` 与 `/v1/openapi.json`。先在本机查看接口定义，再按实际 schema 调用。对外部署前应自行配置访问控制，避免无鉴权暴露服务。

MCP 客户端可使用下面的启动参数，具体配置文件结构以客户端为准：

```json
{
  "command": "douyin",
  "args": ["mcp"]
}
```

客户端需要能在 PATH 中找到 `douyin`，否则将 command 改成可执行文件绝对路径。

这些示例整理自上游 README，尚未完成本仓库的端到端验证。
