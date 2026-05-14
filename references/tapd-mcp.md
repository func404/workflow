# TAPD MCP 对接参考

## 当前状态

TAPD MCP 工具的可用性取决于 OpenClaw 的 MCP 配置。
如果 TAPD MCP 已配置，workflow 可以直接调用读取需求单。

## 配置方式

在 OpenClaw 配置中添加 TAPD MCP server：

```json
{
  "mcp": {
    "servers": {
      "tapd": {
        "command": "...",
        "args": ["..."],
        "env": {
          "TAPD_API_USER": "...",
          "TAPD_API_PASSWORD": "..."
        }
      }
    }
  }
}
```

## 降级方案

如果 TAPD MCP 不可用：
1. 用户直接提供需求单内容（复制粘贴）
2. 用户提供 TAPD 页面截图
3. 用户口述需求要点

工作流不依赖 TAPD MCP，它只是一个输入源。
缺少它时用其他方式获取需求内容即可，后续阶段不变。
