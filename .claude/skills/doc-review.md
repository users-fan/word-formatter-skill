---
name: doc-review
description: 文档审查助手 — 自动检测 docx 排版问题并生成修复建议。触发词：检查文档、审查排版、排版问题、格式检查、有没有问题、文档审查
---

# 文档审查助手 Skill

自动检测 `.docx` 文档的排版问题，生成结构化审查报告，并可一键修复。

## 触发条件

- 用户说 "帮我检查/审查/看看这个文档"
- 用户说 "这个文档排版有问题吗"
- 用户说 "格式检查"
- 格式化完成后想验证结果
- 提交论文/报告前的最终检查

## 检测项目

### A. 字体问题
| 检测项 | 说明 | 严重程度 |
|---|---|---|
| 字体混用 | 同一目标类型的段落使用了不同字体 | ⚠ 警告 |
| 字号不统一 | 正文出现多种字号（标题除外） | ⚠ 警告 |
| 缺少加粗 | 标题未加粗 | ⚠ 警告 |
| 西文字体 | 正文混用了非衬线字体（英文场景推荐Times New Roman） | 💡 建议 |

### B. 段落问题
| 检测项 | 说明 | 严重程度 |
|---|---|---|
| 缺少首行缩进 | 正文字段缺少2字符缩进 | ❌ 错误 |
| 行距不统一 | 正文行距不一致 | ⚠ 警告 |
| 孤行控制 | 段落首行或末行孤立 | 💡 建议 |
| 对齐不一致 | 同一级别段落对齐方式不同 | ⚠ 警告 |

### C. 页面问题
| 检测项 | 说明 | 严重程度 |
|---|---|---|
| 页边距不规范 | 与常见标准（A4 2.54cm）差距过大 | ⚠ 警告 |
| 纸张大小 | 非标准 A4 | 💡 建议 |
| 缺少页码 | 多页文档无页码 | ❌ 错误 |
| 页眉页脚 | 缺少必要信息（如论文需页眉） | 💡 建议 |

### D. 标题层级
| 检测项 | 说明 | 严重程度 |
|---|---|---|
| 标题跳跃 | 从Heading 1直接跳到Heading 3 | ⚠ 警告 |
| 标题格式不一致 | 同级标题格式不同 | ⚠ 警告 |
| 缺少标题 | 长文档无标题层级 | 💡 建议 |

### E. 表格问题
| 检测项 | 说明 | 严重程度 |
|---|---|---|
| 缺少边框 | 数据表格无边框 | ⚠ 警告 |
| 表头未加粗 | 表头行未加粗 | 💡 建议 |
| 表格对齐 | 数字列未右对齐 | 💡 建议 |

## 执行步骤

### 步骤 1：读取文档结构

用 python-docx 读取文档，提取结构化信息：

```python
from docx import Document
from docx.shared import Pt, Cm
from collections import Counter

doc = Document("/path/to/doc.docx")

# 收集字体统计
fonts_used = []
sizes_used = []
for p in doc.paragraphs:
    for run in p.runs:
        if run.font.name:
            fonts_used.append(run.font.name)
        if run.font.size:
            sizes_used.append(run.font.size.pt)

# 收集样式统计
styles_used = Counter(p.style.name for p in doc.paragraphs if p.style)

# 检查页边距
for section in doc.sections:
    top = section.top_margin.cm
    left = section.left_margin.cm

# 检查是否有页码（通过 XML）
# 检查标题层级连续性
```

### 步骤 2：生成审查报告

按严重程度分组输出：

```
📋 文档审查报告 — document.docx
══════════════════════════════════

❌ 错误 (建议立即修复):
  [1] 文档共 12 页，缺少页码
  [2] 第3-5段正文缺少首行缩进

⚠ 警告 (建议修复):
  [3] 正文区域发现 3 种字号: 10.5pt(8段) 11pt(2段) 12pt(15段)
      → 建议统一为 12pt(小四)
  [4] 第2章标题未加粗（其他章节标题均为加粗）
  [5] 页边距为 上3.0cm/下2.0cm 不对称
      → 建议统一为 2.54cm

💡 建议 (可选优化):
  [6] 英文摘要建议使用 Times New Roman
  [7] 表格中的数字列建议右对齐
  [8] 长文档建议添加页眉(章节名)

📊 统计:
  段落: 45  表格: 3  字体: 2种(SimSun, SimHei)  字号: 3种
  标题层级: Heading 1(1) → Heading 2(3) → 缺少 Heading 3

══════════════════════════════════
需要我自动修复以上问题吗？(输入 "修复全部" 或 "修复 1,2,4")
```

### 步骤 3：修复（用户确认后）

根据用户选择的修复项，生成对应的格式化指令并调用 `word-format` Skill 执行。

## 审查脚本

可以直接调用的 Python 审查脚本（接收 docx 路径，输出 JSON 报告）：

```python
# 用法: python scripts/doc_review.py /path/to/doc.docx
import sys, json
from docx import Document
from docx.shared import Pt, Cm

def review_docx(path: str) -> dict:
    doc = Document(path)
    issues = {"errors": [], "warnings": [], "suggestions": []}
    
    # ... 检测逻辑 ...
    
    return issues

if __name__ == "__main__":
    issues = review_docx(sys.argv[1])
    print(json.dumps(issues, ensure_ascii=False, indent=2))
```

## 与其他 Skill 关系

- 审查发现问题 → 生成修复指令 → 交给 `word-format` 执行
- 修复前可先用 `doc-template` 选择合适的模板
- 批量检查时配合 `doc-batch` Skill
