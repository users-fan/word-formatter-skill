---
name: word-format
description: 用自然语言格式化 Word (.docx) 文档 — 修改字体、段落、页面、表格、页眉页脚
---

# Word 文档格式化 Skill

当用户需要修改或格式化 `.docx` 文件时，调用此 Skill。

## 触发条件

- 用户提到"格式化文档"、"修改Word"、"调整排版"、"改字体"等
- 用户直接输入排版指令如"标题黑体二号加粗"
- 用户上传或指定了一个 `.docx` 文件并想修改

## 执行步骤

### 步骤 1：确保服务运行

```bash
curl -s http://localhost:8765/api/health 2>/dev/null
# 如果返回 {"status":"ok"} → 继续
# 如果失败 → 启动服务:
cd E:/YingYong/word-formatter && python server.py &
sleep 3
```

### 步骤 2：理解用户意图

将用户的排版需求翻译为中文自然语言指令。规则：
- **字体**：字体名 + 字号（中文字号或 pt）+ 加粗/斜体/下划线 + 颜色
- **段落**：对齐方式 + 行距 + 段前段后 + 缩进
- **页面**：页边距 + 纸张大小 + 页码位置
- **表格**：边框样式 + 表头加粗 + 对齐
- 多目标用逗号或"、"分隔，如：`标题黑体三号加粗居中，正文宋体小四1.5倍行距`

### 步骤 3：执行

**如果用户提供了 `.docx` 文件路径**（独立模式）：
```bash
curl -X POST http://localhost:8765/api/format-file \
  -F "file=@/path/to/doc.docx" \
  -F "instruction=标题黑体二号加粗居中" \
  -F "export_format=docx" \
  -o /path/to/formatted_output.docx
```

**如果用户只是想知道会改什么**（预览模式）：
```bash
curl -X POST http://localhost:8765/api/parse \
  -H "Content-Type: application/json" \
  -d '{"instruction":"标题黑体二号加粗","context":{},"scope":"all"}'
```

**如果用户打开了 WPS 文档**（WPS 插件模式）：
- 说明当前处于 Claude 环境，WPS COM API 不可用，请将文档另存为 `.docx` 后使用独立模式。

### 步骤 4：反馈结果

- 告诉用户执行了哪些命令（从响应头或 JSON 中提取 `commands[].description`）
- 如果有 `warnings`，报告给用户
- 如果下载了文件，告知保存路径

## 字号映射

| 中文字号 | pt | 中文字号 | pt |
|---|---|---|---|
| 初号 | 42 | 小初 | 36 |
| 一号 | 26 | 小一 | 24 |
| 二号 | 22 | 小二 | 18 |
| 三号 | 16 | 小三 | 15 |
| 四号 | 14 | 小四 | 12 |
| 五号 | 10.5 | 小五 | 9 |

## 字体映射

| 中文名 | 英文名 |
|---|---|
| 宋体 | SimSun |
| 黑体 | SimHei |
| 楷体 | KaiTi |
| 仿宋 | FangSong |
| 微软雅黑 | Microsoft YaHei |
| Times New Roman | Times New Roman |
| Arial | Arial |

## 注意事项

- 仅支持 `.docx` 格式（Office 2007+）
- 对 `.doc` 格式，提示用户用 Word 另存为 `.docx`
- 如果后端是 `rule_based`（默认），离线运行无需 API Key
- 如果是 AI 后端，需先在 `config.yaml` 配置 API Key
