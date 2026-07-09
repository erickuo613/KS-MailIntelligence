# netease-mail 连接器配置指南

## 前置条件

- 网易灵犀办公 / 163 邮箱账号
- 客户端授权码（非登录密码）
- Python 3.10+ 环境

## 第一步：获取授权码

1. 登录网易邮箱网页版（https://mail.163.com 或灵犀办公 https://lingxi.office.163.com）
2. 进入"设置" → "POP3/SMTP/IMAP"
3. 开启 IMAP 服务
4. 点击"客户端授权码"生成授权码
5. 保存授权码（后续配置需要）

## 第二步：安装 netease-mail-mcp

```bash
pip install netease-mail-mcp
```

或使用 pipx（推荐）：

```bash
pipx install netease-mail-mcp
```

## 第三步：创建配置文件

创建 `~/.netease-mail-mcp/config.yaml`：

```yaml
mail:
  account: "your_email@163.com"
  auth_code: "your_auth_code_here"
  name: "你的昵称"

imap:
  server: "imap.163.com"
  port: 993

smtp:
  server: "smtp.163.com"
  port: 465
```

**注意：** auth_code 是授权码，不是邮箱登录密码。

## 第四步：配置 WorkBuddy MCP

编辑 `~/.workbuddy/mcp.json`，添加 netease-mail 服务：

```json
{
  "mcpServers": {
    "netease-mail": {
      "command": "netease-mail-mcp",
      "args": [],
      "cwd": "~/.netease-mail-mcp"
    }
  }
}
```

如果使用源码模式：

```json
{
  "mcpServers": {
    "netease-mail": {
      "command": "python",
      "args": ["-m", "netease_mail_mcp.server"],
      "cwd": "/path/to/netease-mail-mcp"
    }
  }
}
```

## 第五步：在 WorkBuddy 中启用连接器

1. 打开 WorkBuddy 的"连接器管理"页面（右上角）
2. 找到 `netease-mail` 连接器
3. 点击"Trust"按钮启用

## 连接器可用工具一览

| 工具名 | 功能 | 本技能使用场景 |
|--------|------|---------------|
| `mail_list` | 分页列出邮件，支持未读筛选 | Step 2: 收取邮件列表 |
| `mail_get` | 获取完整邮件内容（正文+附件信息） | Step 3: 获取邮件详情进行摘要 |
| `mail_search` | 按关键词/发件人/日期搜索 | 用户指定搜索场景 |
| `mail_list_folders` | 列出所有文件夹及统计 | Step 1: 读取分类规则 |
| `mail_download_attachment` | 下载附件（Base64） | Step 3c: 下载关键附件 |
| `mail_mark_read` | 标记已读 | 处理完毕后可选标记已读 |
| `mail_move` | 移动邮件到文件夹 | 可选: 按分类自动归档 |
| `mail_send` | 发送邮件 | 不使用（由 email-sender 技能负责） |
| `mail_reply` | 回复邮件 | 不使用（由 email-sender 技能负责） |
| `mail_delete` | 删除邮件 | 不使用（需用户明确授权） |

## 常见问题

- **授权码错误**：确保使用的是"客户端授权码"而非登录密码
- **IMAP 未开启**：需要在邮箱网页版设置中开启 IMAP 服务
- **连接超时**：检查网络环境是否允许访问 imap.163.com:993
- **企业灵犀邮箱**：如果使用灵犀办公的企业邮箱，IMAP/SMTP 服务器地址可能不同，请咨询灵犀管理员获取正确的服务器配置
