# 贝叶斯统计

[English](README.md)

这是为**北京林业大学经济管理学院统计系方良老师的《贝叶斯统计》课程**整理的个人学习资料，包括课堂笔记、板书电子转录、习题解答和考试速查表，使用中文编写并以 LaTeX 排版。

本仓库是学生个人整理的学习资料，不代表学校或任课教师的官方发布。课件、教材文件和课堂照片均未包含在仓库中。板书电子转录目录提供照片索引和清单供本地核对，但这些引用不代表照片已在仓库中公开。

## 阅读资料

| 资料 | 内容范围 | PDF | LaTeX 源码 |
| --- | --- | --- | --- |
| [课堂笔记](bayes_notes/README.zh-CN.md) | 绪论、第一章，以及第二章至 2.6 节 | [阅读](bayes_notes/main.pdf) | [总入口](bayes_notes/main.tex) |
| [板书电子转录](board_transcription/README.zh-CN.md) | 按小节整理的现有课堂板书 | [阅读](board_transcription/main.pdf) | [总入口](board_transcription/main.tex) |
| [第一章习题](homework_chapter1/README.zh-CN.md) | 1.1–1.3、1.5–1.10、1.12、1.15 和 1.19 | [阅读](homework_chapter1/main.pdf) | [源码](homework_chapter1/main.tex) |
| [第二章习题](homework_chapter2/README.zh-CN.md) | 2.1–2.10 | [阅读](homework_chapter2/main.pdf) | [源码](homework_chapter2/main.tex) |
| [考试速查稿](exam_reference/README.zh-CN.md) | 第一、二章三页 A4 参考稿，含正态联合模型 | [阅读](exam_reference/main.pdf) | [源码](exam_reference/main.tex) |

每个目录均包含独立的 `main.tex`、编译后的 `main.pdf` 和中英双语 README。笔记与板书转录优先采用老师的板书记号；习题解答按似然、先验、后验核和所求结果的顺序展开。板书转录尽量保留原记号，并将已知的模糊处另行记录。

## 课程内容

仓库覆盖绪论与前两章。课堂笔记包含下列主题；板书转录和考试速查稿的范围较窄，具体见各自说明。

| 章节或小节 | 主题 |
| --- | --- |
| 绪论 | 经典统计与贝叶斯统计、贝叶斯公式、引例、发展与应用 |
| 1.1–1.2：信息与贝叶斯公式 | 总体信息、样本信息、先验信息，离散与连续参数的后验分布 |
| 1.3：共轭先验 | 正态、二项、Gamma/Beta 与倒 Gamma 模型，后验参数更新 |
| 1.4–1.5：超参数与多参数模型 | 先验矩与分位数、正态均值和方差联合模型、多元正态均值模型 |
| 1.6：充分统计量 | 条件分布、因子分解、利用充分统计量进行后验推断 |
| 2.1–2.2：条件观点与估计 | 后验均值、中位数、众数、损失函数与后验均方误差 |
| 2.3：区间估计 | 可信区间、单侧可信限与最高后验密度区间 |
| 2.4：假设检验 | 后验概率、Bayes 因子、决策损失、简单与复合假设 |
| 2.5：预测 | 先验预测与后验预测、二项及正态模型的例题 |
| 2.6：似然原理 | 成比例的似然、不同抽样或停止方案 |

[照片索引](board_transcription/source_index.md)记录现有板书的覆盖范围，[转录核对记录](board_transcription/transcription_checks.md)记录读法疑点和来源差异。1.4 和例 2.2.6 已收入课堂笔记，但没有收入独立的板书转录。

## 仓库结构

```text
.
├── bayes_notes/
│   ├── README.md / README.zh-CN.md
│   ├── main.tex / main.pdf
│   ├── intro.tex
│   ├── chapter1.tex
│   └── chapter2.tex
├── board_transcription/
│   ├── README.md / README.zh-CN.md
│   ├── main.tex / main.pdf
│   ├── intro.tex
│   ├── chapter1/section1_*.tex
│   ├── chapter2/section2_*.tex
│   ├── administrative.tex
│   ├── source_index.md
│   ├── source_manifest.csv
│   └── transcription_checks.md
├── homework_chapter1/
│   ├── README.md / README.zh-CN.md
│   └── main.tex / main.pdf
├── homework_chapter2/
│   ├── README.md / README.zh-CN.md
│   └── main.tex / main.pdf
├── exam_reference/
│   ├── README.md / README.zh-CN.md
│   └── main.tex / main.pdf
├── CONTRIBUTING.md / CONTRIBUTING.zh-CN.md
├── LICENSE
└── README.md / README.zh-CN.md
```

上面并列的文件名表示不同文件。编译总入口时，需同时保留其引用的分章、分节源码。

## 编译

安装包含 XeLaTeX、`latexmk`、`ctex` 及所需中文字体的 TeX 发行版。在相应资料目录下运行：

```powershell
Set-Location bayes_notes
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

在其他文档目录中也可使用同一命令。`.aux`、`.log`、`.xdv` 等编译中间文件由 Git 忽略；正式 PDF 保留在仓库中。

当前源码在 Windows、TeX Live 2025 下编译。速查稿显式指定 `fontset=windows`；其他系统应选择可用中文字体集（如 `fandol`）并检查生成排版。

## 来源与数学约定

主要课程来源为方良老师的绪论、第一章、第二章课件，以及课堂板书照片。核对使用的教材为**茆诗松、汤银才编著《贝叶斯统计》第 2 版**。[考试速查稿说明](exam_reference/README.zh-CN.md)列有教材小节和页码索引。

带解释的课堂笔记以板书为主，并标明课件补充内容；独立板书转录保留来源记号，差异另行记录，不静默改正。习题解答沿用课堂计算步骤。Gamma 分布采用率参数化，正态分布的第二个参数表示方差；公式需结合支持集和矩存在条件阅读。

各目录 README 说明具体范围。原始照片、教材文件和课件由各自的资料所有者保存，本仓库不再分发。纠错方式见[参与说明](CONTRIBUTING.zh-CN.md)。

## 参与整理

纠错、转录约定和编译检查见 [参与说明](CONTRIBUTING.zh-CN.md)。提交信息采用全英文 [Conventional Commits](https://www.conventionalcommits.org/)。

## 许可证

仓库作者的原创贡献采用 [知识共享署名 4.0 国际许可协议（CC BY 4.0）](LICENSE)。允许分享、修改及商业使用，但须适当署名、提供许可证链接并注明修改。署名时请注明 KaiDecker，并链接到[本仓库](https://github.com/KaiDecker/bayesian-statistics)。

教材、讲义和板书等第三方内容不在此许可范围内，其权利仍归原权利人。此许可仅适用于仓库作者有权授权的贡献。
