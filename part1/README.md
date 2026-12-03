# 第一部分《代数基础》 · Part I: Foundations of Algebra

据莫斯科继续数学教育中心出版社 2020 年俄文电子版译出，ISBN 978-5-4439-3264-4。电子版据第四版照版重印本制作，ISBN 978-5-4439-4117-2。

## 源码与编译

- 两版共用 [TikZ 图件](images/tikz/) 和 [俄中英术语库](glossary.json)。模板作者和许可见 [模板出处](templates/SOURCES.md)。
- 两版分别从 [book-zh.tex](book-zh.tex) 和 [book-en.tex](book-en.tex) 编译，按章载入 `tex/zh/` 和 `tex/en/`。准备 Tectonic、[根目录所列字体](../README.md)和[官方 `SNmono.cls`](templates/SOURCES.md)。
- 中译本的[习题详解](tex/zh/exercise-solutions.tex)按正文六章分文件，置于附录之后。PDF 中题号可在题面与解答之间双向跳转。

在本目录编译。

```sh
mkdir -p output/pdf
tectonic --untrusted --outdir output/pdf book-zh.tex
tectonic --untrusted --outdir output/pdf book-en.tex
```
