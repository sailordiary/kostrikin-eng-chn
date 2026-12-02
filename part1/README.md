# 第一部分《代数基础》 · Part I: Foundations of Algebra

据莫斯科继续数学教育中心出版社 2020 年俄文电子版译出，ISBN 978-5-4439-3264-4。电子版据第四版照版重印本制作，ISBN 978-5-4439-4117-2。

## 源码与编译

- 俄文校核稿、分块清单、中英对照稿及校勘记录在 `work/`。运行 `work/translation_status.py` 可检查哪些分块已通过结构校验。
- 两版共用 [TikZ 图件](images/tikz/) 和 [俄中英术语库](glossary.json)。模板作者和许可见 [模板出处](templates/SOURCES.md)。
- 两版分别从 [book-zh.tex](book-zh.tex) 和 [book-en.tex](book-en.tex) 编译，按章载入 `tex/zh/` 和 `tex/en/`。准备 Tectonic、[根目录所列字体](../README.md)和[官方 `SNmono.cls`](templates/SOURCES.md)。
- 中译本旁注存于 [margin-notes-zh.json](margin-notes-zh.json)。重建时按原版页码和定位句生成正文标号与 `tex/zh/margin-notes.tex`。
- 中译本的[习题详解](tex/zh/exercise-solutions.tex)按正文六章分文件，置于附录之后。PDF 中题号可在题面与解答之间双向跳转。

在本目录编译。

```sh
mkdir -p output/pdf
tectonic --untrusted --outdir output/pdf book-zh.tex
tectonic --untrusted --outdir output/pdf book-en.tex
```

## 从分块稿重建

在本地译稿工作区运行 `build_book.py` 可重建两版 LaTeX。Python 环境可复用第二分册的 `work/.venv`。试编可用 `build_book.py --sample p018-024 p259-265`，然后编译 `sample-zh.tex` 与 `sample-en.tex`。整书验收时，为以上 Tectonic 命令添加 `--keep-intermediates --keep-logs`，再运行 `work/verify-full-book.py output/pdf`。
