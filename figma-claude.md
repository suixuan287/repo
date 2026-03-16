# Figma MCP 服务器安装指令

## 执行步骤

### 1. 安装 Figma 插件

```bash
claude plugin install figma@claude-plugins-official
```

### 2. 添加 MCP 服务器

在当前项目根目录执行以下命令：

```bash
claude mcp add figma-developer-mcp --transport http https://figma.dev/mcp/server
```

### 3. 验证配置

检查 `.claude/settings.json` 是否包含以下配置：

```json
{
  "mcpServers": {
    "figma-developer-mcp": {
      "transport": "http",
      "url": "https://figma.dev/mcp/server"
    }
  }
}
```

如果文件不存在或配置缺失，手动创建/补充上述内容。

### 4. 完成

配置完成后，首次调用 Figma 工具时会自动弹出浏览器进行 OAuth 认证。
