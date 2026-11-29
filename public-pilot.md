# 公开资料标注试读

2026 年 11 月 29 日从官方站点抽查三处原文。每条记录包含字段、提取值、定位、短引文及复核说明。试读用于校验标注设计，双人裁定、模型对照、用时及 token 用量留待正式试验。

| 资料 | 字段与提取值 | 原文定位及复核 |
|---|---|---|
| G01 FDA / ICH M14 | `study_design` 适用于利用真实世界数据开展的非干预性安全性研究 | 页面摘要首段及次段，关键词 “non-interventional studies”。标注为指南适用范围，具体队列或试验设计留空。 |
| G09 EMA 数据质量框架 | `data_source` 行政或理赔数据可作为适用数据示例 | PDF 印刷第 4 页，§1.2 “administrative or claims data”。原文列举可能的数据来源；实际使用的数据集留空。 |
| R01 RECORD 报告规范 | `quality_check` 应引用用于筛选研究人群的编码或算法的验证研究 | 正文 Methods (Participants)，RECORD Item 6.2，关键词 “Any validation studies of the codes or algorithms”。要求对象是流程和方法，实际验证结果另行核对。 |

标注记录应同时保留「字段类别」和「摘录对象」，以免把指南适用范围、可能的数据来源或报告要求写成一项研究的事实。正式评测会冻结完整段落，并把试读来源归入调试组。

来源 [FDA / ICH M14](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/m14-general-principles-planning-designing-analyzing-and-reporting-non-interventional-studies-utilize) · [EMA 数据质量框架](https://www.ema.europa.eu/en/documents/other/data-quality-framework-eu-medicines-regulation-application-real-world-data_en.pdf) · [RECORD 正文](https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1001885)
