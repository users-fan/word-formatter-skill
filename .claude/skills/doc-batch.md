---
name: doc-batch
description: 批量文档处理 — 对一个文件夹下的所有 docx 文件批量应用相同格式化指令。触发词：批量格式化、批量处理、所有文档、整个文件夹、批量导出
---

# 批量文档处理 Skill

对多个 `.docx` 文件同时应用相同的格式化指令，节省逐個处理的时间。

## 触发条件

- 用户说 "把这个文件夹里的所有文档都..."
- 用户说 "批量处理/格式化这些文件"
- 用户说 "全部改成..." 并指定了一个目录
- 用户说 "把这几个文件都格式化一下"

## 执行步骤

### 步骤 1：扫描文档

```bash
# 列出目标文件夹下所有 .docx 文件
find /path/to/folder -name "*.docx" -type f
```

向用户展示找到的文件列表并确认：
```
📂 找到 8 个 .docx 文件：
  1. report_2024Q1.docx (45KB)
  2. report_2024Q2.docx (52KB)
  3. report_2024Q3.docx (48KB)
  ...
  是否全部处理？还是选择部分？
```

### 步骤 2：确认指令

让用户输入或选择格式化指令（也可用 `doc-template` 的模板）：

```
对以上 8 个文件执行: "标题黑体二号加粗，正文宋体小四1.5倍行距"
确认？(y/n)
```

### 步骤 3：批量执行

```bash
# 对每个文件调用 format-file API
OUTDIR="E:/YingYong/word-formarter/batch_output"
mkdir -p "$OUTDIR"

for f in /path/to/folder/*.docx; do
  basename=$(basename "$f")
  echo "处理: $basename ..."
  curl -s -X POST http://localhost:8765/api/format-file \
    -F "file=@$f" \
    -F "instruction=标题黑体二号加粗，正文宋体小四1.5倍行距" \
    -F "export_format=docx" \
    -o "$OUTDIR/$basename"
  echo " ✓"
done

echo "完成！输出目录: $OUTDIR"
```

### 步骤 4：生成汇总报告

```
📊 批量处理完成
═════════════════
总文件:      8
成功:        8 ✅
失败:        0
跳过:        0
输出目录:    E:/YingYong/word-formarter/batch_output/
耗时:        12.3s

详细日志:    batch_output/batch_log.json
```

## 高级用法

### 按模式匹配

```bash
# 仅处理文件名含 "draft" 的文档
for f in /path/to/*draft*.docx; do ... done

# 仅处理 2024 年的文档
for f in /path/to/*2024*.docx; do ... done
```

### 不同子文件夹用不同格式

```
用户: 把 reports/ 用报告模板，contracts/ 用合同模板
```

### 批量导出 PDF

所有 `export_format=docx` 改为 `export_format=pdf` 即可批量导出 PDF。

### 失败重试

失败的文档自动重试 2 次，仍失败则记录到错误日志并继续处理下一个。

## 与其他 Skill 关系

- 批量处理前可用 `doc-review` 先审查所有文档
- 批量处理时可指定 `doc-template` 中的模板名
- 底层调用 `word-format` Skill 的 API

## 安全措施

- **默认不覆盖原文件**：输出到 `batch_output/` 目录
- **自动备份**：原文件备份到 `.backups/`
- **错误隔离**：一个文件失败不影响其他文件
- **进度显示**：实时显示 `[3/8] 处理中...`
