# 代数学引论 · Introduction to Algebra

[第二部分《线性代数》 / Part II: Linear Algebra](part2/) 收录 A. I. 柯斯特利金的《线性代数》中英译稿。据莫斯科继续数学教育中心出版社 2020 年俄文电子版译出，ISBN 978-5-4439-3265-1。[俄文底本馆藏记录](https://rusneb.ru/catalog/000199_000009_012711217/)

## 编译

安装 [Tectonic](https://tectonic-typesetting.github.io/)。编译英文版前，从 [Springer Nature 官方模板压缩包](https://cms-resources.apps.public.k8s.springernature.io/springer-cms/rest/v1/content/27837776/data/v1) 提取 `SNmono.cls` 6.00 到 `part2/`。

- 中文版字体为 Noto Serif、Noto Serif CJK SC、Noto Sans CJK SC、Noto Sans Mono CJK SC 和 AR PL UKai CN。
- 英文版字体为 Times New Roman（常规、粗体、斜体与粗斜体）、Nimbus Sans Narrow 和 Noto Serif CJK SC。

```sh
cd part2
mkdir -p output/pdf
tectonic --untrusted --outdir output/pdf book-zh.tex
tectonic --untrusted --outdir output/pdf book-en.tex
```

分章稿、术语表和模板出处分别见 [LaTeX 源码](part2/tex/)、[中英术语库](part2/glossary.json) 和 [模板版权与许可](part2/templates/SOURCES.md)。
