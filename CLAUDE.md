# 懒人文档修改辅助器 — Claude Code Skill

用自然语言格式化 Word 文档。这个 Skill 封装了"懒人文档修改辅助器"的 API，让 Claude 能自主操作 `.docx` 文件。

## 前置条件

需要"懒人文档修改辅助器"服务运行在 `http://localhost:8765`。
如果未运行，自动启动：

```bash
cd E:/YingYong/word-formatter && python server.py &
```

## API 接口

### 健康检查
```
GET http://localhost:8765/api/health
→ {"status":"ok","backend":"rule_based","version":"1.0"}
```

### 解析指令（不修改文件，仅预览）
```
POST http://localhost:8765/api/parse
Content-Type: application/json
{"instruction": "用户自然语言", "context": {}, "scope": "all"}

→ {
    "success": true,
    "commands": [
      {"command_type":"font","target":"heading","params":{...},"description":"标题字体: 黑体 二号 加粗"}
    ],
    "warnings": []
  }
```

### 格式化文件（上传 + 修改 + 下载）
```
POST http://localhost:8765/api/format-file
Content-Type: multipart/form-data
  file:         文件路径（仅 .docx）
  instruction:  自然语言指令
  export_format: "docx" | "pdf" | "txt"

→ 返回处理后的文件（二进制流）
  响应头 X-Commands: 执行的命令列表
  响应头 X-Summary:  执行摘要
  响应头 X-Details:  详细结果
  响应头 X-Warnings: 警告信息
```

## 支持的指令类型

| 类型 | 示例 |
|---|---|
| 字体 | `标题 黑体 二号 加粗` `正文 宋体 小四` |
| 段落 | `居中` `1.5倍行距` `首行缩进两个字符` |
| 多目标 | `正文宋体小四，标题黑体三号加粗居中` |
| 页面 | `页边距上下2.5左右3.0` `A4` `页码右下角` |
| 表格 | `表格边框单线` `表头加粗` |
| 页眉页脚 | `页眉：第一章` `页脚：-页码-` |

## 工作流程

当用户要求格式化文档时：

1. **确认服务运行** — `curl http://localhost:8765/api/health`，不行就启动
2. **理解指令** — 将用户需求翻译为上述自然语言指令
3. **执行** — 调用 `/api/format-file` 上传文档，或 `/api/parse` 仅预览
4. **反馈** — 告诉用户改了什么，输出文件在哪

## 文件路径

服务端代码位于 `E:/YingYong/word-formatter/`，这个 repo 只含 Skill 定义。
