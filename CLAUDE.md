# 懒人文档修改辅助器 — Claude Code Skill (AI 参考)

这个是给 Claude 看的项目文档。完整的人类文档在 [README.md](README.md)。

## 项目概述

"懒人文档修改辅助器" 是一个 Word 文档格式化工具。用户用中文自然语言描述排版意图（如"标题黑体二号加粗居中"），系统自动修改 `.docx` 文件。

## 架构

```
用户自然语言 → Skill(word-format) → HTTP API(localhost:8765) → 后端解析 → python-docx执行 → 返回格式化文件
```

- **前端**: Claude Code Skill（这个 repo）
- **API 层**: FastAPI + Uvicorn (端口 8765) — `server.py`
- **解析层**: 可插拔后端（规则 / AI）
- **执行层**: python-docx 修改文档

## 4 个 Skills（互相配合）

| Skill | 触发条件 | 做什么 |
|---|---|---|
| `word-format` | 用户想修改文档格式 | 核心：解析指令 + 执行格式化 |
| `doc-template` | 用户说"用XX模板" | 展开模板预设为完整指令 |
| `doc-review` | 用户说"检查/审查排版" | 用 Python 检测文档问题 |
| `doc-batch` | 用户说"批量/所有文档" | 遍历文件夹批量调用 API |

### Skill 调用链

当多个 Skill 同时匹配时，按这个顺序协作：
```
doc-review（检查）→ doc-template（选模板）→ word-format（执行）
doc-batch 是 word-format 的批量包装
```

## API 快速参考

### 核心端点

```bash
# 健康检查
GET  /api/health          → {"status":"ok","backend":"rule_based","version":"1.0"}

# 后端管理
GET  /api/backends        → {"current":"rule_based","backends":[...]}
POST /api/backends/switch  ← {"name":"rule_based"}

# 解析预览（不修改文件）
POST /api/parse           ← {"instruction":"...", "context":{}, "scope":"all"}
                           → {"success":true, "commands":[...], "warnings":[...]}

# 执行格式化（上传+修改+下载）
POST /api/format-file     ← multipart: file + instruction + export_format
                           → 二进制文件流
```

### export_format 取值
- `docx` — 默认，Office Open XML
- `pdf` — 通过 reportlab 生成
- `txt` — 纯文本

### 响应头（format-file 专用）
- `X-Commands` — JSON 格式的命令描述列表
- `X-Summary` — 执行摘要
- `X-Details` — 详细结果
- `X-Warnings` — JSON 格式的警告

## 指令语法

### 格式模型
```
[目标] [字体名] [字号] [加粗/斜体/下划线] [颜色] [对齐] [行距] [段前/段后] [缩进]
```

### 目标词
- `标题` → heading (自动识别或 Heading 样式)
- `正文` → normal (排除标题)
- `全文` → all (所有段落)
- `表格` → tables
- `图片` → images
- `代码` → code (等宽字体段落)

### 多目标分隔
用 `，` `,` 或 `、` 分隔不同目标的指令：
```
标题黑体三号加粗居中，正文宋体小四1.5倍行距首行缩进2字符
```

### Command Type 速查

| command_type | 产生的效果 |
|---|---|
| `font` | 修改 runs 的字体名/大小/加粗/斜体/下划线/颜色 |
| `paragraph` | 修改段落对齐/行距/段前段后/缩进 |
| `page` | 修改节(section)的页边距/纸张/页眉页脚/页码 |
| `table` | 修改表格边框/表头加粗/背景色/对齐 |
| `image` | 修改 inline+anchor 图片的尺寸/对齐 |

## 工作流（标准）

### 模式 1：独立模式（文件上传下载）
```
1. 用户提供 .docx 文件路径 或 拖拽文件
2. 用户用自然语言描述格式需求
3. 先调用 /api/parse 预览要执行的命令
4. 展示给用户确认
5. 调用 /api/format-file 执行
6. 告知用户输出文件路径
```

### 模式 2：WPS 插件模式（在 WPS 内）
```
1. 用户打开 WPS 文档，内嵌浏览器连接 localhost:8765
2. 用户输入指令 → 解析 → 展示确认面板 → 执行
3. WPS COM API 直接操作文档，支持撤销
```

### 模式 3：模板模式
```
1. 用户说"用论文模板"
2. 匹配 doc-template Skill
3. 展开模板为完整指令字符串
4. 交给 word-format 执行
```

## 规则后端能力边界

规则后端 (`rule_based_backend.py`) 基于关键词匹配，特点是确定性强、零延迟、离线。

**能处理**：
- 明确的格式关键词：字体名、中文字号、pt、加粗/斜体/下划线/颜色
- 标准页面参数：页边距、纸张、页眉页脚、页码位置
- 表格参数：边框样式、表头加粗、背景色、对齐
- 图片参数：尺寸、预设、对对齐

**不能处理**（需切换到 AI 后端）：
- 模糊指令："让文档看起来更专业"
- 上下文理解："把字号调大一点"
- 跨段落推理："标题应该比正文大"

## 字号映射

| 中文字号 | pt | | 中文字号 | pt |
|---|---|---|---|---|
| 初号 | 42 | | 小初 | 36 |
| 一号 | 26 | | 小一 | 24 |
| 二号 | 22 | | 小二 | 18 |
| 三号 | 16 | | 小三 | 15 |
| 四号 | 14 | | 小四 | 12 |
| 五号 | 10.5 | | 小五 | 9 |

## 模板快捷词（doc-template Skill）

| 快捷词 | 核心指令 |
|---|---|
| 论文模板 | 标题黑体三号加粗居中，正文宋体小四1.5倍行距首行缩进2字符，页边距上下2.5左右3.0A4，页码底部居中 |
| 公文模板 | 标题方正小标宋二号加粗居中，正文仿宋三号1.5倍行距首行缩进2字符，页边距上下3.7左右2.8A4 |
| 报告模板 | 标题黑体二号加粗居中，一级标题黑体三号加粗，正文宋体小四1.5倍行距首行缩进2字符段前6磅 |

完整模板列表见 `doc-template` Skill 定义。

## 错误处理

| HTTP 状态 | 原因 | 处理方式 |
|---|---|---|
| 400 | 非 .docx 文件 / 空指令无法解析 | 提示用户换文件 / 换指令 |
| 422 | 缺少必填字段 (instruction/file) | 补充参数 |
| 500 | 后端超时/崩溃 | 检查后端进程 / 重启 |

## 启动服务

```bash
# 检查是否已运行
curl -s http://localhost:8765/api/health 2>/dev/null | grep -q '"ok"'

# 若未运行
cd E:/YingYong/word-formarter && python server.py &
sleep 3
```

## 文件位置

- 服务端代码：`E:/YingYong/word-formarter/`
- Skill 定义：`.claude/skills/word-format.md`
- 配置文件：`config.yaml`
- 备份目录：`.backups/`
