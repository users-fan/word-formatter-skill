# 懒人文档修改辅助器 — Claude Code Skill

> 📦 用中文自然语言一句话格式化 Word (.docx) 文档。
> 这是 **[Claude Code Skill](https://docs.anthropic.com/en/docs/claude-code)** + 配套后端服务。

[![Skill](https://img.shields.io/badge/Claude%20Code-Skill-FFDE00?logo=anthropic)](https://docs.anthropic.com/en/docs/claude-code)
[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 效果演示

```
你：/word-format 标题黑体二号加粗居中，正文宋体小四1.5倍行距首行缩进2字符

Claude：✅ 解析出 4 条格式化指令:
        · 标题字体: 黑体 二号 加粗
        · 标题段落: 居中
        · 正文字体: 宋体 小四
        · 正文段落: 1.5倍行距 首行缩进0.74cm

        已格式化 report.docx → report_formatted.docx
```

```
你：用论文模板格式化这篇毕业论文

Claude：📋 套用「学术论文」模板:
        标题黑体三号加粗居中，一级标题黑体四号加粗...
        共 7 条指令，确认执行？(y/n)
```

## 目录

- [快速开始](#快速开始)
- [安装指南](#安装指南)
- [功能全览](#功能全览)
- [指令大全](#指令大全)
- [模板系统](#模板系统)
- [配套 Skill](#配套-skill)
- [API 参考](#api-参考)
- [后端配置](#后端配置)
- [开发与测试](#开发与测试)
- [常见问题](#常见问题)

---

## 快速开始

### 前置条件

- **Python 3.10+** 已安装
- **Claude Code** 已安装（[安装指南](https://docs.anthropic.com/en/docs/claude-code/overview)）
- Git（可选，用于安装和更新）

### 30 秒体验

```bash
# 1. 克隆后端服务
git clone https://github.com/users-fan/word-formatter.git
cd word-formatter
pip install -r requirements.txt

# 2. 启动服务
python server.py
# → 懒人文档修改辅助器 — http://localhost:8765

# 3. 安装 Skill
git clone https://github.com/users-fan/word-formatter-skill.git
cp -r word-formatter-skill/.claude/ word-formatter/

# 4. 在 Claude Code 中打开 word-formatter 项目，说:
#    "标题黑体二号加粗居中"
```

---

## 安装指南

### 安装 Skill

**方式 A：项目级**（推荐，每个项目独立）

```bash
git clone https://github.com/users-fan/word-formatter-skill.git
cp -r word-formatter-skill/.claude/skills/ /你的项目/.claude/
cp word-formatter-skill/CLAUDE.md /你的项目/
```

**方式 B：全局级**（所有项目共用）

```bash
git clone https://github.com/users-fan/word-formatter-skill.git
cp -r word-formatter-skill/.claude/skills/ ~/.claude/
```

### 安装后端服务

```bash
git clone https://github.com/users-fan/word-formatter.git
cd word-formatter
pip install -r requirements.txt
```

### 验证安装

```bash
# 检查服务
curl http://localhost:8765/api/health
# → {"status":"ok","backend":"rule_based","version":"1.0"}

# 测试解析
curl -X POST http://localhost:8765/api/parse \
  -H "Content-Type: application/json" \
  -d '{"instruction":"标题 黑体 二号 加粗","context":{},"scope":"all"}'
# → {"success":true,"commands":[...]}
```

---

## 功能全览

### 字体格式化

| 参数 | 支持的取值 | 示例 |
|---|---|---|
| 字体名 | 宋体/黑体/楷体/仿宋/微软雅黑 等 **50+ 种** | `宋体` `Times New Roman` `JetBrains Mono` |
| 字号 | 初号～小五（中文号数）+ Npt（数字） | `三号` `小四` `12pt` `22pt` |
| 加粗 | 加粗/粗体/bold / 不加粗/取消加粗 | `加粗` `不加粗` |
| 斜体 | 斜体/italic / 不斜体/取消斜体 | `斜体` `取消斜体` |
| 下划线 | 下划线/underline / 不下划线 | `下划线` `去掉下划线` |
| 颜色 | 红色/蓝色/绿色/黑色/白色/灰色/深红/深蓝 + `#RRGGBB` | `红色` `#FFD700` |

### 段落格式化

| 参数 | 支持的取值 | 示例 |
|---|---|---|
| 对齐 | 居中/左对齐/右对齐/两端对齐/分散对齐 | `居中` `两端对齐` |
| 行距(倍数) | N倍行距/单倍行距/双倍行距 | `1.5倍行距` `双倍行距` |
| 行距(固定) | 行距N磅 / 行距Npt | `行距20磅` `行距28pt` |
| 段前间距 | 段前N磅 / 段前Npt | `段前12磅` `段前6` |
| 段后间距 | 段后N磅 / 段后Npt | `段后6磅` `段后12pt` |
| 首行缩进 | 首行缩进N字符 / N厘米 / 中文数字 | `首行缩进2字符` `首行缩进0.74厘米` |

### 页面设置

| 参数 | 支持的取值 | 示例 |
|---|---|---|
| 页边距 | 统一/分别/简化三种写法 | `页边距2.5` `上下2.5左右3.0` `上边距3.0下边距2.0` |
| 纸张 | A4/A3/A5/B5/信纸/Letter | `A4` `B5` |
| 页眉 | 页眉：文本 | `页眉：第一章 绪论` |
| 页脚 | 页脚：文本 | `页脚：机密文件 - 第X页 -` |
| 页码 | 12 种位置 + 默认 | `页码底部居中` `页码右下角` `添加页码` |

### 表格格式化

| 参数 | 支持的取值 | 示例 |
|---|---|---|
| 边框 | 单线/双线/虚线/点线/无线 | `表格边框单线` `表格双线` `表格无线` |
| 表头 | 加粗/背景色 | `表头加粗` `表头背景灰色` `表头背景蓝色` |
| 对齐 | 单元格居中 | `单元格居中` `表格居中` |

### 图片格式化

| 参数 | 支持的取值 | 示例 |
|---|---|---|
| 尺寸 | 宽N厘米/高N厘米/Ncm×Mcm | `图片宽10厘米高8厘米` `图片5cm×3cm` |
| 预设 | 全宽/半宽/缩略图 | `图片全宽` `图片一半宽度` `图片缩略图` |
| 比例 | 保持比例/等比/拉伸 | `图片宽10保持比例` `图片拉伸` |
| 对齐 | 居中/左对齐/右对齐 | `图片居中` `图片左对齐` |

### 导出

| 格式 | 说明 |
|---|---|
| DOCX | 默认，保留所有格式 |
| PDF | 通过 reportlab 生成，支持中文 |
| TXT | 纯文本，提取段落内容 |

---

## 指令大全

### 完整示例

**单目标指令**

```
标题 黑体 二号 加粗
正文 宋体 小四
正文 居中 1.5倍行距 首行缩进2字符
全文 微软雅黑 五号
标题 黑体 三号 加粗 居中 红色
代码 Consolas 五号
```

**多目标指令（用逗号或顿号分隔）**

```
标题黑体二号加粗居中，正文宋体小四1.5倍行距首行缩进2字符
正文宋体小四，标题黑体三号加粗居中
正文宋体小四1.5倍行距，标题黑体二号加粗，表格边框单线表头加粗
代码JetBrains Mono五号，正文宋体小四，标题黑体三号
```

**页面指令**

```
页边距上下2.5左右3.0
A4 页边距2.54 页码右下角
页眉：第一章 绪论，页脚：机密文件
A4 页边距上下2.5左右3.0 页码底部居中
```

**表格指令**

```
表格边框单线 表头加粗
表格双线 表头加粗 表头背景灰色
表格单线 表头加粗 单元格居中
表格无线 单元格居中
表格虚线 表头背景蓝色 单元格居中
```

**超长复合指令**

```
标题黑体二号加粗居中斜体，正文宋体小四1.5倍行距首行缩进2字符段前12磅段后6磅两端对齐，表格边框单线表头加粗表头背景灰色单元格居中，页边距上下2.5左右3.0A4，页码底部居中，页眉：第一章绪论页脚：机密文件，图片宽8厘米居中保持比例
```

### 字号对照表

| 中文字号 | pt | 典型用途 |
|---|---|---|
| 初号 | 42 | 封面标题 |
| 小初 | 36 | 大标题 |
| 一号 | 26 | 大标题 |
| 小一 | 24 | 标题 |
| **二号** | **22** | **论文标题/公文标题** |
| 小二 | 18 | 副标题 |
| **三号** | **16** | **一级标题** |
| 小三 | 15 | 二级标题 |
| **四号** | **14** | **正文(公文)** |
| **小四** | **12** | **正文(论文/报告)** |
| **五号** | **10.5** | **正文/脚注** |
| 小五 | 9 | 表格/注释 |

### 完整字体列表

**中文字体（20种）**：宋体(SimSun)、黑体(SimHei)、楷体(KaiTi)、仿宋(FangSong)、微软雅黑(Microsoft YaHei)、等线(DengXian)、新宋体(NSimSun)、华文楷体(STKaiti)、华文宋体(STSong)、华文黑体(STHeiti)、华文细黑(STXihei)、华文中宋(STZhongsong)、华文仿宋(STFangsong)、华文隶书(STLiti)、华文行楷(STXingkai)、隶书(LiSu)、幼圆(YouYuan)、微软正黑体(Microsoft JhengHei)、方正舒体(FZShuTi)、方正姚体(FZYaoTi)

**英文字体（13种）**：Arial、Times New Roman、Calibri、Cambria、Georgia、Verdana、Tahoma、Courier New、Impact、Comic Sans MS、Trebuchet MS、Segoe UI、Helvetica

**等宽/代码字体（15种）**：Consolas、JetBrains Mono、Fira Code、Source Code Pro、Cascadia Code、Menlo、Monaco、Lucida Console、Inconsolata、DejaVu Sans Mono、Liberation Mono、Ubuntu Mono、SF Mono、Anonymous Pro、Courier

---

## 模板系统

一条命令套用整套预设格式，无需逐项指定。

### 内置模板

| 快捷词 | 适用场景 | 展开指令（摘要） |
|---|---|---|
| `用论文模板` | 毕业论文、期刊投稿 | 标题黑体三号、正文宋体小四、1.5倍行距 |
| `用公文模板` | 红头文件、通知、请示 | 标题方正小标宋二号、正文仿宋三号 |
| `用报告模板` | 年终总结、述职报告 | 标题黑体二号、多级标题、段前段后 |
| `用手册模板` | API文档、技术规范 | 微软雅黑标题、等线正文、代码块 |
| `用简历模板` | 个人简历 | 紧凑排版、小标题加粗 |
| `用合同模板` | 劳动合同、服务协议 | 仿宋正文、签名区楷体 |
| `用小说模板` | 网文投稿、小说 | 宋体五号、章节目录格式 |
| `用信函模板` | 商务信函、邀请函 | 称呼/落款/日期格式 |

### 自定义模板

```
你：把我当前的格式保存为模板 "我的报告模板"

Claude：✅ 已保存模板 "我的报告模板"：
       标题黑体二号加粗，正文宋体小四1.5倍行距...
       下次说「用我的报告模板」即可复用
```

---

## 配套 Skill

本仓库提供 **4 个互相配合的 Claude Code Skills**：

| Skill | 文件 | 功能 |
|---|---|---|
| `word-format` | `.claude/skills/word-format.md` | **核心**：格式化文档，解析指令并修改 .docx |
| `doc-template` | `.claude/skills/doc-template.md` | **模板**：10 套预设模板，一条命令套用 |
| `doc-review` | `.claude/skills/doc-review.md` | **审查**：自动检测排版问题并生成报告 |
| `doc-batch` | `.claude/skills/doc-batch.md` | **批量**：对文件夹下所有 .docx 批量处理 |

### 配合使用

```
# 典型工作流
用户：帮我看看这篇论文的排版有什么问题
Claude：[调用 doc-review] → 发现 5 个问题

用户：修复这些问题，用论文模板
Claude：[调用 doc-template] → 展开模板 + [调用 word-format] → 执行

用户：把我们项目 reports/ 下所有文档都按这个格式处理
Claude：[调用 doc-batch] → 批量处理 8 个文件
```

---

## API 参考

### 基础信息

```
Base URL:    http://localhost:8765
默认端口:    8765
协议:       HTTP + JSON
```

### 端点列表

#### `GET /api/health` — 健康检查

```bash
curl http://localhost:8765/api/health
```
```json
{"status":"ok","backend":"rule_based","version":"1.0"}
```

#### `GET /api/backends` — 后端列表

```bash
curl http://localhost:8765/api/backends
```
```json
{
  "current": "rule_based",
  "backends": [
    {"name":"rule_based","description":"离线规则匹配 — 无需任何 AI"},
    {"name":"openai_compat","description":"AI 后端 — OpenAI/DeepSeek/硅基流动/通义千问"}
  ]
}
```

#### `POST /api/backends/switch` — 切换后端

```bash
curl -X POST http://localhost:8765/api/backends/switch \
  -H "Content-Type: application/json" \
  -d '{"name":"openai_compat"}'
```
```json
{"success":true,"current":"openai_compat","message":"已切换到 openai_compat"}
```

#### `POST /api/parse` — 解析指令（预览模式）

```bash
curl -X POST http://localhost:8765/api/parse \
  -H "Content-Type: application/json" \
  -d '{"instruction":"标题黑体二号加粗居中","context":{},"scope":"all"}'
```
```json
{
  "success": true,
  "commands": [
    {
      "command_type": "font",
      "target": "heading",
      "params": {"name":"SimHei","size":22,"bold":true},
      "description": "标题字体: 黑体 二号 加粗"
    },
    {
      "command_type": "paragraph",
      "target": "heading",
      "params": {"alignment":"center"},
      "description": "标题段落: 居中"
    }
  ],
  "warnings": []
}
```

#### `POST /api/format-file` — 格式化文件（执行模式）

```bash
curl -X POST http://localhost:8765/api/format-file \
  -F "file=@input.docx" \
  -F "instruction=标题黑体二号加粗，正文宋体小四" \
  -F "export_format=docx" \
  -o output.docx
```

响应头说明：

| 响应头 | 说明 |
|---|---|
| `Content-Type` | `application/vnd.openxmlformats-officedocument...` (docx) / `application/pdf` / `text/plain` |
| `Content-Disposition` | 下载文件名 |
| `X-Commands` | 执行的命令描述列表 (JSON) |
| `X-Summary` | 执行摘要 |
| `X-Details` | 详细执行结果 |
| `X-Warnings` | 警告信息 |

#### 静态文件

| 路径 | 内容 |
|---|---|
| `GET /` | Web 界面 (index.html) |
| `GET /style.css` | 样式表 |
| `GET /app.js` | 前端逻辑 |
| `GET /manifest.xml` | WPS 插件清单 |
| `GET /icon.png` | 图标 (32×32) |
| `GET /icon@2x.png` | 图标 (64×64) |

### 错误码

| HTTP 状态 | 含义 |
|---|---|
| 200 | 成功 |
| 400 | 请求错误（非 .docx 文件、无法解析指令） |
| 422 | 参数校验失败（缺少必填字段） |
| 500 | 服务端错误（后端超时/崩溃） |

---

## 后端配置

### 规则后端（默认，离线）

`config.yaml`:
```yaml
backend:
  name: rule_based
  command: python backends/rule_based_backend.py
  timeout: 10
```

特点：**无需联网，无需 API Key**，基于 500+ 条正则规则。

### AI 后端（OpenAI 兼容）

`config.yaml`:
```yaml
backend:
  name: openai_compat
  command: python backends/openai_compat_backend.py
  timeout: 60
  env:
    API_KEY: sk-your-key-here
    BASE_URL: https://api.openai.com/v1
    MODEL: gpt-4o-mini
    TEMPERATURE: "0.1"
```

支持的 AI 服务商：

| 服务商 | BASE_URL |
|---|---|
| OpenAI | `https://api.openai.com/v1` |
| DeepSeek | `https://api.deepseek.com/v1` |
| 硅基流动 (SiliconFlow) | `https://api.siliconflow.cn/v1` |
| 通义千问 (Qwen) | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| 其他 OpenAI 兼容 | 任意 `/v1` 端点 |

### 切换后端

```bash
# 命令行
curl -X POST http://localhost:8765/api/backends/switch \
  -H "Content-Type: application/json" \
  -d '{"name":"openai_compat"}'

# 或在 Web 界面 http://localhost:8765 直接选择
```

---

## 开发与测试

### 运行综合测试套件

```bash
# 全部测试 (335 用例，46 个套件)
python tests/comprehensive_test.py

# 仅解析器单元测试 (无需服务，秒级完成)
python tests/comprehensive_test.py --unit

# 仅 API 集成测试
python tests/comprehensive_test.py --api

# 原有单元测试
pytest tests/ -v
```

### 项目结构

```
word-formatter/
├── server.py                         # FastAPI 服务入口
├── config.yaml                       # 后端配置
├── requirements.txt                  # Python 依赖
├── backends/
│   ├── rule_based_backend.py         # 离线规则后端 (500+正则)
│   └── openai_compat_backend.py      # AI 兼容后端
├── app/
│   ├── models/format_command.py      # 数据模型
│   └── services/
│       ├── command_validator.py      # 命令校验器
│       ├── formatting_engine.py      # 格式化执行引擎
│       └── backend_runner.py         # 后端调用器
├── www/                             # Web 前端
├── scripts/
│   ├── doc_review.py                # 文档审查脚本
│   └── doc_version.sh               # Git 版本管理
└── tests/
    └── comprehensive_test.py         # 综合测试 (335用例)
```

---

## 常见问题

### Q: 支持 WPS 吗？
A: 支持两种模式：
- **独立模式**：通过浏览器上传 `.docx`，使用 `python-docx` 处理，不需要 WPS
- **WPS 插件模式**：在 WPS 内嵌浏览器中直接操作文档，支持撤销

### Q: 需要联网吗？
A: 默认**完全离线**。规则后端基于 500+ 正则规则，不需要网络。只有切换到 AI 后端时才需要联网。

### Q: 支持 .doc 格式吗？
A: 不支持旧版 `.doc` 格式。用 Word/WPS 另存为 `.docx` 即可。

### Q: 修改后会丢失原文件吗？
A: 不会。格式化后的文件是新文件，Hooks 还配置了自动备份到 `.backups/`。

### Q: 可以撤销吗？
A: WPS 插件模式下支持撤销（undo）。独立模式下建议先用 `/api/parse` 预览确认再执行。

### Q: 表格/图片能处理吗？
A: 支持。表格：边框样式、表头加粗、背景色、单元格对齐。图片：尺寸调整、对齐、等比例缩放。

### Q: AI 后端和规则后端有什么区别？
A: 规则后端更快（毫秒级）、完全离线、免费。AI 后端能理解更复杂的自然语言（如"把字体调大一点"），但需要 API Key 和联网。

### Q: 如何添加自定义字体？
A: 编辑 `backends/rule_based_backend.py` 中的 `FONT_MAP` 字典，添加你的映射关系后重启服务。

### Q: 端口被占用怎么办？
A: 修改 `server.py` 最后一行的端口号，或设置环境变量：`PORT=8766 python server.py`

---

## 许可证

MIT License

---

> 🤖 此 Skill 配套 [Claude Code](https://claude.ai/code) 使用。
> 完整的后端服务代码位于 [word-formatter](https://github.com/users-fan/word-formatter)。