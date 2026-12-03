# 代数学引论 · Introduction to Algebra

[第一部分《代数基础》 / Part I: Foundations of Algebra](part1/) 收录 A. I. 柯斯特利金的《代数基础》中英译稿。据莫斯科继续数学教育中心出版社 2020 年俄文电子版译出，ISBN 978-5-4439-3264-4。附录有五组未决问题的双语译者注。

[第二部分《线性代数》 / Part II: Linear Algebra](part2/) 收录 A. I. 柯斯特利金的《线性代数》中英译稿。据莫斯科继续数学教育中心出版社 2020 年俄文电子版译出，ISBN 978-5-4439-3265-1。[俄文底本馆藏记录](https://rusneb.ru/catalog/000199_000009_012711217/)

[第三部分《基本结构》 / Part III: Basic Structures of Algebra](part3/) 收录 A. I. 柯斯特利金的《基本结构》中英全卷译稿。据莫斯科继续数学教育中心出版社 2020 年俄文电子版译出，ISBN 978-5-4439-3266-8。附录有七组未决问题的双语译者注。

## 编译

安装 [Tectonic](https://tectonic-typesetting.github.io/)。编译英文版前，从 [Springer Nature 官方模板压缩包](https://cms-resources.apps.public.k8s.springernature.io/springer-cms/rest/v1/content/27837776/data/v1) 提取 `SNmono.cls` 6.00 到要编译的分册目录。

- 中文版字体为 Noto Serif、Noto Serif CJK SC、Noto Sans CJK SC、Noto Sans Mono CJK SC 和 AR PL UKai CN。
- 英文版字体为 Times New Roman（常规、粗体、斜体与粗斜体）、Nimbus Sans Narrow 和 Noto Serif CJK SC。

在对应分册目录下运行以下命令。

```sh
mkdir -p output/pdf
tectonic --untrusted --outdir output/pdf book-zh.tex
tectonic --untrusted --outdir output/pdf book-en.tex
```

| 分册 | LaTeX | 术语表 | 模板版权与许可 | 习题解答 |
| --- | --- | --- | --- | --- |
| 第一部分 | [源码](part1/tex/) | [术语表](part1/glossary.json) | [模板](part1/templates/SOURCES.md) | [177 道](part1/tex/zh/exercise-solutions.tex) |
| 第二部分 | [源码](part2/tex/) | [术语表](part2/glossary.json) | [模板](part2/templates/SOURCES.md) | [154 道](part2/tex/zh/exercise-solutions.tex) |
| 第三部分 | [源码](part3/tex/) | [术语表](part3/glossary.json) | [模板](part3/templates/SOURCES.md) | [141 道](part3/tex/zh/exercise-solutions.tex) · [底本的 52 条答案与提示](part3/tex/zh/exercise-answers.tex) |

前两部分的中文 PDF 和第三部分的中英 PDF 中，习题题面和已有解答可通过题号双向跳转。[PDF 下载](https://github.com/sailordiary/kostrikin-eng-chn/releases)
