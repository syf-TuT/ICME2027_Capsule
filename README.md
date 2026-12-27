# Capsule · ICME 2027 匿名初投稿

本工程使用 ICME 2027 Regular Paper 模板。主稿和补充材料相互独立，均可直接编译。

## 投稿文件

| 用途 | 文件 | 本次检查结果 |
| --- | --- | --- |
| 主论文 | [submission/main.pdf](submission/main.pdf) | 6 页，含 23 条参考文献 |
| 补充材料上传 | [submission/supplementary.zip](submission/supplementary.zip) | 仅含一份匿名 PDF，小于 20 MB |
| 补充材料预览 | [submission/supplementary.pdf](submission/supplementary.pdf) | 10 页，含案例、实验明细、协议与目标函数 |
| CMT 摘要 | [abstract.txt](abstract.txt) | 与主稿同源的纯文本，按空格计 147 词 |

投稿系统中上传主稿 PDF 和补充材料 ZIP。仅供编辑的 `overleaf-source.zip` 包含两份文稿的源码，不要将它作为补充材料提交。提交前请确认 ICLR 审稿已经结束或已撤稿，且没有实质重合的在审稿件。请由作者复核 AI 使用声明、参考文献和提交信息。详见 [ICME 2027 初投稿说明](https://2027.ieeeicme.org/authors/initial-author-instructions)。

## Overleaf

上传 `overleaf-source.zip` 新建项目，选择 pdfLaTeX 和近期 TeX Live 版本。将主文档设为 `main.tex` 编译主稿，切换到 `supplementary.tex` 编译补充材料。两个入口共用 `common.tex`、`references.bib`、`figures/` 以及模板类和样式文件。无需 ICLR 工程。

## 本地编译

本次使用 TeX Live 2026 的 pdfLaTeX 和 BibTeX 在独立目录编译。已安装完整 TeX Live 的环境可在工程根目录运行以下命令。

```sh
pdflatex -halt-on-error main.tex
bibtex main
pdflatex -halt-on-error main.tex
pdflatex -halt-on-error main.tex
pdflatex -halt-on-error main.tex

pdflatex -halt-on-error supplementary.tex
bibtex supplementary
pdflatex -halt-on-error supplementary.tex
pdflatex -halt-on-error supplementary.tex
```

输出到当前目录。改稿后复查页数和交叉引用，再替换 `submission/` 中的对应文件并重建补充材料 ZIP。编辑摘要后请同步更新纯文本。主稿中的补充材料编号采用显式文字，修改章节或图表顺序时请按 [修改记录](CHANGELOG.md) 的对应表复核。

## 交付检查

两份 PDF 均为 US Letter，所有字体已嵌入，无加密。双盲模式下标题区显示 Anonymous ICME Submission，PDF 作者字段为匿名占位语。已检查全部页面、插图与 PDF 元数据，未发现作者身份信息、越界、未解析的引用或缺失字形。未上传到 CMT 或 Overleaf。
