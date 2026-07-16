# 懒人文档修改辅助器 — Claude Code Skill

用自然语言一句话格式化 Word 文档。

> 📦 这是一个 **[Claude Code Skill](https://docs.anthropic.com/en/docs/claude-code)**，不是独立应用。
> 完整的服务端代码在 [word-formatter](https://github.com/user-fan/word-formatter)（待创建）。

## 效果演示

```
你：/word-format 帮我把这个报告标题改成黑体二号加粗居中，正文宋体小四1.5倍行距
Claude：✅ 已处理 report.docx → 标题(3处)黑体22pt加粗居中 + 正文(28段)宋体12pt 1.5倍行距
       文件已保存：formatted_report.docx
```

## 安装

### 1. 克隆 Skill 仓库

```bash
git clone https://github.com/user-fan/word-formatter-skill.git
cd word-formatter-skill
```

### 2. 注册 Skill

将 `.claude/skills/word-format.md` 复制到你项目的 `.claude/skills/` 目录，或者全局配置：

```bash
# 项目级（推荐）
cp -r .claude/skills/ /你的项目/.claude/

# 全局级
cp -r .claude/skills/ ~/.claude/
```

### 3. 安装服务端

Skill 需要"懒人文档修改辅助器"后端服务运行在 `localhost:8765`。

```bash
git clone https://github.com/user-fan/word-formatter.git
cd word-formatter
pip install -r requirements.txt
python server.py
```

## 支持的指令

| 类别 | 示例指令 |
|---|---|
| 🎨 字体 | `标题 黑体 二号 加粗` `正文 宋体 小四` `全文 微软雅黑 五号` |
| 📐 段落 | `居中` `1.5倍行距` `首行缩进两个字符` `段前12磅` |
| 🎯 多目标 | `正文宋体小四，标题黑体三号加粗居中` |
| 📄 页面 | `页边距上下2.5左右3.0` `A4` `页码右下角` |
| 📊 表格 | `表格边框单线` `表头加粗` `单元格居中` |
| 🏷️ 页眉页脚 | `页眉：第一章 绪论` `页脚：- 页码 -` |

## 文件结构

```
word-formatter-skill/
├── README.md              ← 你正在看的
├── CLAUDE.md              ← Skill 使用说明（给 Claude 看的）
├── .claude/
│   └── skills/
│       └── word-format.md ← Skill 定义（Claude Code 加载）
└── .gitignore
```

## 常见问题

**Q: 支持 WPS 吗？**  
A: 独立模式通过 `python-docx` 处理 `.docx`，不需要 WPS。WPS 插件模式可在 WPS 内嵌浏览器中直接操作文档。

**Q: 需要联网吗？**  
A: 默认使用离线规则后端，不需要。可选切换到 AI 后端（OpenAI/DeepSeek 等）。

**Q: 支持 .doc 格式吗？**  
A: 不支持。请用 Word 另存为 `.docx` 格式。
