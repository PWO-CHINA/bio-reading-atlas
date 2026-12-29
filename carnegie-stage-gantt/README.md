# 人类胚胎发育卡内基分期 (CS1–CS23) 综合甘特图

**Carnegie Stages (CS1–CS23) Integrated Embryonic Development Gantt Atlas**

一个面向发育生物学与生物医学研究的纯静态交互式 HTML 甘特图谱，将人类胚胎发育卡内基分期（CS1–CS23）与**体节数量演变（含来源批次区分与误差棒）**、**顶臀长（CRL）**、**六大系统 18 项发育事件与形态变化**以及**文献实拍显微/标本图像**整合于单一可视化页面中。

## 核心特性
- **主时间轴综合甘特图**：支持在 **Hill (2007/2018) 金标准（1–60 天）** 与 **O'Rahilly & Müller (1987)（1–57 天）** 两套时间轴标定间实时切换，支持六大发育系统筛选。
- **全序列文献显微标本图谱（CS1–CS23）**：直接裁切并内嵌自开放获取文献 Flierman et al. (2023) *Life* Fig. 1（CC BY 4.0），支持顶部吸顶悬浮选期条、连续滑块与键盘 `←`/`→` 快捷键随时切期。
- **体节来源批次与误差棒可视化**：明确区分 **批次 A（CS9–CS12，Carnegie 标准区间）** 与 **批次 B（CS13–CS23，Kyoto 标本库 Tojima 2018 3D 切片实测，n=42）**，支持切换 `均值 ± SD` 与 `极值范围（Min–Max）` 误差棒，直观解释 CS16 体节峰值（39–41 对）及 CS17–CS22 平台期小样本波动。
- **参考文献与标定标准对比**：提供多篇权威文献胚胎日龄标定差异对比曲线与完整引文列表。

## 仓库文件说明
- `index.html`：独立自包含交互式网页（已将 24 张文献显微图以 Base64 内嵌，零后端依赖，GitHub Pages 开箱即用）。
- `carnegie_stages_cs1_cs23.csv`：CS1–CS23 分期日龄、CRL、体节、形态变化与发育事件结构化数据表。
- `somites_batch_summary.csv`：CS9–CS23 体节数量分批次统计表（含样本量 `n`、均值、标准差 SD 与极值范围）。
- `REFERENCES.md` / `references.bib`：完整参考文献清单（含官方 PMC / PubMed / DOI 链接）及 BibTeX 引文库。
- `Flierman_2023_Life_PMC10222295_CC-BY-4.0.pdf` (2069 KB, CC BY 4.0 Open Access)
- `deBakker_2018_PLOSONE_PMC6197658_CC-BY-4.0.pdf` (1373 KB, CC BY 4.0 Open Access)

## 图像与文献版权声明（Attribution & License）
- **CS1–CS23 显微与标本缩略图**：裁切自 Flierman, Tijsterman, Rousian & de Bakker (2023), *Life (Basel)* 13(5):1084 (`PMC10222295`), Fig. 1，遵循 **CC BY 4.0** 开放获取协议。
- **CS13–CS23 全体节 3D 重建图版**：引用自 Tojima et al. (2018), *Journal of Anatomy* 232(5):806–811 (`PMC5879970`), Fig. 2，仅用于非营利学术学习与研究展示，原图版权归原作者及 Wiley / Anatomical Society 所有。
- 非 CC BY 开放再分发协议的参考文献未在本公开仓库中托管全文 PDF，请通过 `REFERENCES.md` 中的官方 PMC / PubMed 链接访问原文。
