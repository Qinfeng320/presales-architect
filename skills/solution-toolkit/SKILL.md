---
name: solution-toolkit
description: "Presales architect's working toolbox: docx rendering chain, client material parsing, budget recompute, verification sweeps, project workspace management, and the governing spec library (redlines, evidence, style, doc templates). Load the referenced spec file on demand; do not bulk-load."
---

# 售前架构师工具箱

本技能是售前架构师的干活工具集合：文档渲染全链路、客户材料解析、预算重算、核验扫描、项目工作区管理，以及全部规范文件。规范文件**默认不加载**，主提示词指向哪篇读哪篇。

## 脚本索引（scripts/，30 个）

### 文档渲染全链路（Word 出件）
- `make_docx.py`：文档树 JSON 一次渲染成 .docx（交付段入口）
- `build_docx.py`：文档树构建（配合 `references/doc-tree-spec.md`）
- `render_docx.py`：渲染验证（读回核验）
- `export_pdf.py`：导出 PDF（交付对账三件之一）
- `doc_selfcheck.py`：交付自检（三件齐判据）
- `inspect_docx.py`：读回检查文档结构
- `merge_docx.py` / `split_docx.py`：文档合并与拆分
- `content_to_docx.py`：内容转文档
- `ppt_probe.py --find`：禁用词/超范围扫描
- `sweep_outputs.py`：交付目录旧版归档

### 版式工具链
- `apply_docx_fonts.py` / `apply_table_style.py` / `smart_table_layout.py`：字体、表格样式、智能列宽
- `fix_docx_styles.py` / `prune_docx_styles.py` / `template_style_tool.py`：样式修复、裁剪、模板工具（模板在包根 `assets/样式模板.dotx`）
- `normalize_docx_text.py` / `clean_docx_metadata.py` / `lint_docx_text.py`：文本规范化、元数据清理、文风扫描（配合 `references/style-guide.md`）
- `check_style_words.py`：禁用词检查
- `docmd.py`：Markdown 快速通道（入向/出向共享引擎，见 `references/docmd-guide.md`）

### 材料解析与核验
- `parse_docs.py`：Word/PPT/Excel 确定性解析（配合 `references/input-spec.md`）
- `verify_text_count.py` / `verify_citation_lines.py`：文本计数与引用行校验（核验方法学工具）
- `check_change_significance.py`：变更噪声闸（修订流程）
- `retrieval_dense.py`：稀疏检索（知识索引查询）

### 预算测算
- `recompute_budget.py`：预算逐格重算（涉金额强制）
- `check_budget_consistency.py`：跨文件数字一致性检查

### 项目工作区
- `project_state.py`：项目目录与上下文初始化（配合 `references/project-context-spec.md`）

## 规范索引（references/，16 个）

| 时机 | 读哪篇 |
|---|---|
| 开工第 0 步 | `redlines.md`（红线全文，唯一真相源） |
| 材料消化 | `input-spec.md`、`pdf-reading-guide.md` |
| 三视角研判 | `knowledge-index.md`、`lesson-index.md`（先查再干活）、`research-protocol.md`（研究型任务） |
| 方案构建 | `proposal-structure-guide.md` |
| 核验 | `evidence-spec.md`、`claim-evidence-discipline.md` |
| 文档落地 | `doc-tree-spec.md`、`document-format-standards.md`、`word-template-style-spec.md`、`docx-delivery-checklist.md`、`style-guide.md`、`docmd-guide.md` |
| 项目工作区 | `project-context-spec.md` |

## 使用纪律

1. 规范按需单篇读，不整体加载；大文件先搜索定位再分段读。
2. 校验脚本用一条命令串行跑完，已通过的脚本不重复跑。
3. 项目专属数据只进项目工作区目录，不写回本技能目录。
