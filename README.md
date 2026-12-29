# Bio Reading Atlas — 生命科学文献精读与发育图谱合集

统一托管人类胚胎发育相关文献的双栏精读批注、交互式发育分期图谱与开放获取参考资料（GitHub Pages 纯静态多目录站点）。

## 线上入口

- **总导航首页**：https://pwo-china.github.io/bio-reading-atlas/
- **人类胚胎脊髓神经管形成与尾部发育（eLife 2023/2024）— 双栏精读批注**：
  - 双栏精读直达：https://pwo-china.github.io/bio-reading-atlas/elife-2024-spinal-cord/#bilingual-reading
  - 页面顶部入口：https://pwo-china.github.io/bio-reading-atlas/elife-2024-spinal-cord/
- **人类胚胎发育卡内基分期 (CS1–CS23) 综合甘特图**：
  - 图谱入口：https://pwo-china.github.io/bio-reading-atlas/carnegie-stage-gantt/
  - 同目录包含结构化数据表（`carnegie_stages_cs1_cs23.csv`、`somites_batch_summary.csv`）、引文文件（`REFERENCES.md`、`references.bib`）以及 2 篇 CC BY 4.0 开放获取原文 PDF。

## 目录结构

```text
.
├── .nojekyll
├── index.html                        # 总导航目录页（零外部依赖）
├── README.md
├── elife-2024-spinal-cord/
│   └── index.html                    # eLife 2023/2024 双栏精读批注
└── carnegie-stage-gantt/
    ├── index.html                    # CS1–CS23 综合甘特图
    ├── README.md
    ├── REFERENCES.md
    ├── references.bib
    ├── carnegie_stages_cs1_cs23.csv
    ├── somites_batch_summary.csv
    ├── Flierman_2023_Life_PMC10222295_CC-BY-4.0.pdf
    └── deBakker_2018_PLOSONE_PMC6197658_CC-BY-4.0.pdf
```

## 后续新增静态页规范

1. 在仓库根目录新建小写连字符子目录，例如 `my-new-paper/`，放入 `index.html` 及所需附件。
2. 在根目录 `index.html` 的 `<main class="grid">` 中增加一张对应的导航卡片，指向 `./my-new-paper/`（或带 `#anchor` 的锚点）。
3. 提交并推送至 `main` 分支，GitHub Pages 将自动发布。
