# 《基本结构》插图

本目录的六幅编号图和四幅无编号图各有一个独立的 LaTeX `standalone` 文档。中英书稿通过 `standalone` 宏包共用这些 TikZ 源文件。每幅图均可单独编译为矢量 PDF。

在 `part3/` 下运行以下命令可编译六幅编号插图和四幅无编号图。

```sh
mkdir -p output/figures
for source in images/tikz/*.tex; do
  tectonic --untrusted --outdir output/figures "$source"
done
```
