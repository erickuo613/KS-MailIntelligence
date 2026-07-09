# 定时自动化配置模板

## 概述

用户可选择设定定时自动化，让邮件智能处理每天自动运行，生成简报文档。

## 可选方案

### 方案 A：每日早间简报（推荐）

每天早上 9:00 自动收取并处理邮件，生成当日邮件简报。

```json
{
  "name": "每日邮件智能简报",
  "scheduleType": "recurring",
  "rrule": "FREQ=DAILY;BYHOUR=9;BYMINUTE=0",
  "prompt": "执行邮件智能处理：1. 通过 netease-mail 连接器收取最新未读邮件；2. 调用 mail_list_folders 读取邮箱文件夹结构作为分类参考；3. 对每封邮件进行分类判定（优先匹配已有文件夹分类）、紧急度分级（四级：紧急/重要/一般/参考）、内容与附件摘要；4. 智能选择输出格式（邮件≤10用分级列表，10-30用表格，>30用简报文档）；5. 如有紧急邮件，在输出开头醒目标注；6. 生成简报文档保存到工作目录并使用 present_files 展示给用户。",
  "status": "ACTIVE",
  "modelId": "default"
}
```

### 方案 B：早晚两次简报

每天早上 9:00 和下午 17:00 各执行一次。

```json
{
  "name": "早晚邮件智能简报",
  "scheduleType": "recurring",
  "rrule": "FREQ=DAILY;BYHOUR=9,17;BYMINUTE=0",
  "prompt": "执行邮件智能处理：同方案 A 的完整流程。注意这是第X次执行（9点=早间/17点=晚间），在简报标题中标注时间段。",
  "status": "ACTIVE"
}
```

### 方案 C：每周一次综合简报

每周一早上 8:00 执行，汇总整周邮件。

```json
{
  "name": "每周邮件综合简报",
  "scheduleType": "recurring",
  "rrule": "FREQ=WEEKLY;BYDAY=MO;BYHOUR=8;BYMINUTE=0",
  "prompt": "执行邮件智能处理：1. 通过 netease-mail 连接器收取最近7天的所有邮件（使用 mail_search 按日期范围搜索）；2. 其余流程同方案 A；3. 输出格式默认使用简报文档，按分类分章节，汇总一周趋势。",
  "status": "ACTIVE"
}
```

## 定时自动化创建流程

1. 询问用户偏好哪个方案（A/B/C），或自定义时间
2. 询问是否需要指定工作目录（cwds）
3. 询问是否需要指定模型
4. 使用 `automation_update` 工具的 `mode="create"` 创建自动化

## 创建示例命令

使用 `automation_update` 工具：

```
automation_update(
  mode="create",
  name="每日邮件智能简报",
  scheduleType="recurring",
  rrule="FREQ=DAILY;BYHOUR=9;BYMINUTE=0",
  prompt="执行邮件智能处理：1. 通过 netease-mail 连接器收取最新未读邮件；2. 调用 mail_list_folders 读取邮箱文件夹结构作为分类参考；3. 对每封邮件进行分类判定、紧急度分级、内容与附件摘要；4. 智能选择输出格式；5. 如有紧急邮件醒目标注；6. 生成简报文档并使用 present_files 展示。",
  status="ACTIVE"
)
```

## 有效性控制

可设定自动化的有效期间：

- `validFrom`: 开始日期（如 "2026-07-10"）
- `validUntil`: 结束日期（如出差期间暂停，设 "2026-08-01" 暂停至出差结束）

## 暂停与恢复

- 暂停：`automation_update(mode="update", id="<automation_id>", status="PAUSED")`
- 恢复：`automation_update(mode="update", id="<automation_id>", status="ACTIVE")`
- 删除：`automation_update(mode="delete", id="<automation_id>")`

**⚠️ 绝不使用 rm、sqlite3 或任何文件系统操作来删除自动化。必须使用 automation_update 工具。**
