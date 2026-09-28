# 哈尔滨工业大学本部博士开题报告 LaTeX 模板

基于 [HiThesis](https://github.com/hithesis/hithesis) 修改，用于**哈尔滨工业大学本部博士学位开题报告**。项目可上传至 Overleaf，使用 XeLaTeX 编译。正文、图片、表格和公式均为排版示例，提交前需替换。

## 参考来源与适用范围

- 模板代码来源：[HiThesis 项目](https://github.com/hithesis/hithesis)。保留原项目文件中的版权声明；使用与再分发请遵守[上游说明](https://github.com/hithesis/hithesis#whats-hithesis)中的许可条款。
- 封面、章节及正文格式以提供的《格式要求.doc》为主要依据；行距、公式和编号另参考《行距公式格式等.pdf》。两者有冲突时，以 Word 要求为准。
- 仅针对**哈尔滨校区博士开题报告**配置；其他校区、学位类型或中期报告需另行核对格式。

## 在 Overleaf 使用

1. 将项目文件打包为 ZIP 并上传到 Overleaf，新建项目。
2. 将 `report.tex` 设为主文件，编译器选择 **XeLaTeX**。
3. 点击 **Recompile**。修改参考文献后，Overleaf 会自动运行所需的 BibTeX 编译步骤。

## 填写封面

编辑 `front/coverart.tex` 中的 `\hitsetup{...}`：

| 项目 | 配置项 |
| --- | --- |
| 报告题目 | `ctitlecover={题目}` |
| 学位论文 / 实践成果 | `ctype={学位论文}` 或 `ctype={实践成果}` |
| 学院（部） | `caffil={学院名称}` |
| 学科/专业学位类别 | `csubject={学科或类别}` |
| 研究生 | `cauthor={姓名}` |
| 学号 | `cstudentid={学号}` |
| 导师 | `csupervisor={姓名及职称}` |

日期默认取编译当天；需要固定日期时，在同一配置块中填写 `cdate={2026年9月28日},`。

## 编写正文

- 在 `body/report_doctor_opening.tex` 中替换示例文字，沿用已有的 `\section`、`\subsection` 和 `\subsubsection` 结构。该文件已按要求列出十个部分。
- 图片放入 `figures/`，修改正文中的 `\includegraphics` 文件名、图题和引用标签；表格与公式可直接参照现有示例。
- 在 `reference.bib` 中填写真实文献，正文用 `\cite{文献键}` 引用。示例文献和示例数据均需核对或替换。
- 《格式要求.doc》要求全文不少于 1.5 万字，其中第 1.2、2.3 节各不少于 1000 字，第 3.1 节不少于 2000 字，第 3.2 节不少于 3000 字。当前示例仅供检查格式，不满足正式报告字数。

编译入口为 `report.tex`；正文写在 `body/report_doctor_opening.tex`。一般无需修改 `hithesisart.cls` 或 `hithesisart.cfg`。

## 字体

不提供额外中文字体文件时，模板使用 Overleaf 可用的 Fandol 字体编译。如需使用宋体、黑体和楷体原字体，可在具有使用权的前提下，将 `simsun.ttc`、`simhei.ttf`、`simkai.ttf` 放入项目的 `fonts/` 目录，再重新编译。

## 备注：
本项目格式可能存在错误与不足，若发现可与作者联系，欢迎提交更新代码！
