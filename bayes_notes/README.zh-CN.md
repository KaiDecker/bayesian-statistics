# 贝叶斯统计课堂笔记

[English](README.md) · [仓库首页](../README.zh-CN.md)

[阅读 PDF](main.pdf) · [编辑 LaTeX 总入口](main.tex)

本目录包含课程笔记的完整 LaTeX 源码及编译后的 PDF。

## 内容范围

- 绪论
- 第一章：先验分布与后验分布
- 第二章：贝叶斯推断，至 2.6 节“似然原理”

笔记优先采用老师板书中的记号和推导。课件用于核对例题编号；板书内容不完整时，仅在正文明确标注的地方补充推导。`main.tex` 通过 `intro.tex`、`chapter1.tex` 和 `chapter2.tex` 引入分章内容。

## 来源与纠错

笔记依据北京林业大学方良老师的《贝叶斯统计》课程整理，以课件和课堂板书照片为主要来源；教材核对使用茆诗松、汤银才编著《贝叶斯统计》第 2 版。

与忠实转录版本对照时，可查看板书目录中的[照片索引](../board_transcription/source_index.md)和[辨读记录](../board_transcription/transcription_checks.md)。报告修正时，请注明章节、例题或公式，并说明建议改法的依据。

## 编译

在本目录运行：

```sh
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

需要安装包含 XeLaTeX、`latexmk`、`ctex` 和所需中文字体的 TeX 发行版。原始课件和课堂照片不包含在仓库中。
