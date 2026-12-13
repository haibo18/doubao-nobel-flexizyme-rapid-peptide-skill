# Flexizyme、FIT 遗传密码重编程与 RaPID 非标准大环肽筛选平台

- **日期 / Date:** 2026-12-14 06:10 (Asia/Shanghai)
- **学科 / Field:** 化学（化学生物学 / 多肽药物发现）
- **状态 / Status:** Open — formal statement, NOT proved（开放命题，仅形式化占位，未完成证明）
- **课题英文:** Flexizyme RNA aminoacylation ribozymes, FIT genetic-code reprogramming, and the RaPID macrocyclic-nonstandard-peptide mRNA-display discovery platform (Hiroaki Suga)

> 诚实边界（必读）：本仓库记录一个「有望获诺贝尔奖」的公开候选课题。「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 1. 研究背景

天然核糖体只能用 20 种蛋白源（proteinogenic）氨基酸合成肽链，且氨酰-tRNA 合成酶（ARS）的底物专一性与核糖体的延伸规则把可并入的「积木」限制在很小范围。传统扩展遗传密码主要走「正交 ARS/tRNA 对 + 琥珀终止子抑制」路线（如 Schultz 组），一次通常只能并入一两种与天然氨基酸结构相近的非天然氨基酸，难以大规模引入 N-甲基氨基酸、D-氨基酸、β/γ-氨基酸或构建大环骨架。

日本东京大学化学家 **菅裕明（Hiroaki Suga，1963-02-21 生）** 从「RNA 世界/人工核酶」的基础问题出发，绕开蛋白质 ARS，用**人工进化得到的 RNA 催化剂（核酶，ribozyme）** 给 tRNA 装载非天然氨基酸，再把这套酰化技术与重构的无细胞翻译体系、mRNA 展示（mRNA display）融合，形成一整套「遗传密码重编程 + 万亿级非标准环肽筛选」平台。

三条相互衔接的技术主线：

1. **flexizyme（柔性酰化核酶）**：一类由体外进化得到的人工 RNA，只识别 tRNA 3′ 端 RCCA-3′（R=G/A，第 73 位判别碱基），对氨基酸/羟基酸侧链与多种 tRNA 都有广谱兼容性，可把活化羧酸（氰甲基酯 CME、双苄酯 DBE 等）酰接到 tRNA 末端 A76 的羟基上，制备几乎不受限的 acyl-tRNA。
2. **FIT（Flexible In-vitro Translation，柔性体外翻译）**：在重构的无细胞翻译体系中**省去特定 ARS**，腾出对应密码子，加入 flexizyme 预酰化的非标准 acyl-tRNA，把空位密码子重新指定（reassign）给非蛋白源积木，从而在核糖体上表达含 N-甲基、D-、β/γ-氨基酸乃至大环骨架的非标准肽。
3. **RaPID（Random nonstandard Peptide Integrated Discovery，非标准肽集成发现）**：把上述非标准肽文库与 mRNA display（每条肽经嘌呤霉素接头与其编码 mRNA 共价连接）耦合，针对任意目标蛋白多轮亲和富集，约一至两周即可从万亿（10¹²）量级文库中筛出高亲和力、高选择性的全新结合肽。

## 2. 关键研究者与机构

- **Hiroaki Suga（菅裕明）**，1963-02-21 生；冈山大学工学学士（1986）、工学硕士（1989）；MIT 化学博士（1994，导师 Satoru Masamune 正宗悟，课题为催化抗体）；1994–1997 于哈佛医学院/麻省总医院 Jack W. Szostak 实验室做博士后（RNA 世界与人工核酶方向）；1997 年起任纽约州立大学布法罗分校（SUNY Buffalo）助理教授，2002 年获终身教职副教授；2003 年转入东京大学先端科学技术研究中心（RCAST），2005 年任教授，2010 年起任东京大学大学院理学系研究科化学教授。
- 平台合作与产业化：创办 **PeptiDream Inc.**（东京，2006 年东证上市，现 Prime Market，与全球多家药企合作开发非标准肽疗法/肽偶联药物 PDC），2017 年另创 MiraBiologics Inc.；团队成员含 Shoji、Miyagawa、Kawakami、Katoh、Goto 等。

## 3. 里程碑论文与证据

1. **Saito, Kourouklis & Suga (2001)**，*EMBO Journal* 20:1797–1806，《An in vitro evolved precursor tRNA with aminoacylation activity》：从随机 RNA 序列池经体外进化（in vitro selection）得到首个具 tRNA 氨基酸酰化活性的前体 tRNA 核酶，为 flexizyme 的起点。
2. **Bessho, R. & Suga (2002)**，*Nature Biotechnology* 20(7):723–728：可编程核酶为非天然氨基酸装载 tRNA 的系统。
3. **Murakami, Saito & Suga (2003)**，*Chemistry & Biology* 10:655–662：45 nt、对多种 tRNA 与苯丙氨酸类似物广谱的 tRNA 酰化催化剂，后命名为 **flexizyme**。
4. **Murakami, Ohta, Goto, Sako & Suga (2006)**，*Nucleic Acids Symposium Series* 50:35–36（DOI 10.1093/nass/nrl018）：flexizyme 体系配合无细胞翻译，经琥珀/移码抑制或有义密码子抑制定点并入非天然氨基酸与羟基酸。
5. **Yamagishi, Shoji, Miyagawa, Kawakami, Katoh, Goto & Suga (2011)**，*Chemistry & Biology* 18(12):1562–1570（DOI 10.1016/j.chembiol.2011.09.013）：**RaPID 首篇**。核糖体表达「天然产物样」大环 N-甲基肽 de novo 文库（N-(2-氯乙酰基)-D-色氨酸 ClAc-D-Trp 引发下游 Cys 巯基分子内硫醚成环），偶联 mRNA display，选出抗泛素连接酶 E6AP 的大环 N-甲基肽 CM11-1（Kd≈0.60 nM），强抑制 p53 的多聚泛素化，证明平台可快速给出针对任意治疗靶点的强效结合物。

**前驱（诚实说明）**：mRNA display 技术由 Roberts & Szostak（1997）提出，是体外展示/选择的通用方法，**非 Suga 原创**；Suga 的原创贡献在于用 flexizyme+FIT 把非标准/大环肽的遗传密码重编程能力与 mRNA display 融合为 RaPID。

## 4. 应用场景与生产工艺

- **应用**：非标准肽/「中分子药物（middle molecule）」全新抑制剂与激动剂发现、蛋白-蛋白相互作用阻断、肽偶联药物（PDC）、难成药靶点的大环配体；N-甲基化/D-构型/大环骨架带来结构刚性、高靶标亲和力、抗蛋白酶降解与一定的膜透性。
- **工艺要点**：
  1. flexizyme 催化：活化羧酸的 CME/DBE 酯在 Mg²⁺ 存在下对 tRNA 3′-端 A76 羟基酰化，制得高纯度、无竞争酰化的非标准 acyl-tRNA；
  2. FIT 重编程：重构体系中去除对应 ARS，将目标密码子指定给预置 acyl-tRNA，核糖体据此合成 N-甲基/D-/βγ-非标准肽，ClAc-D-Trp 与下游 Cys 分子内关环形成不可还原硫醚大环；
  3. mRNA display 选择：肽-嘌呤霉素-mRNA 共价文库针对生物素化靶标多轮亲和富集、扩增、测序，迭代得到 nM 级高选择性结合肽。

## 5. 待解命题（定性档案，非单一可证定理）

在给定目标蛋白与 FIT 体系下，能否建立可预测的设计规则：由可并入积木库（N-甲基/D-/βγ-/芳环类似物）、密码子重编程方案、成环化学与文库多样性，定量映射到可富集肽的亲和力、选择性、抗酶解稳定性与透膜性，并把筛选成功率与周期从经验驱动推向可预测设计。

## 6. 预期贡献

- 为传统小分子与抗体之间的「中分子」区间提供可快速迭代的全新配体发现引擎；
- 把遗传密码从 20 种天然氨基酸扩展到任意化学积木，服务化学生物学与合成生物学；
- 平台已通过 PeptiDream 等公司与全球药企合作进入新药管线，体现从基础核酶到产业的转化。

## 7. 局限与风险

- 「有望获奖」为公开热度与影响力选题判断，**不预测获奖、非原创成果**；Suga 迄今未获诺贝尔化学奖，本方向无 Clarivate 引文桂冠背书，2023 Wolf 化学奖为与 Chuan He、Jeffery W. Kelly 共享。
- mRNA display 为成熟通用展示法，原创归属需与 Roberts/Szostak 等区分；平台商业成功不等同于单一科学定理获奖。
- 重编程效率、积木可及性、环化区域选择性与透膜/口服性仍受经验约束；筛选出的结合肽到临床候选需长周期药学开发。
- `candidateStatement` 为占位 True、`sorry` 未完成证明，云端无 Lean/Mathlib，不保证 lake build。

## 8. 关键资料 References

- Wolf Foundation: 2023 Wolf Prize in Chemistry（Chuan He / Hiroaki Suga / Jeffery W. Kelly）— https://wolffund.org.il/congratulations-2023-wolf-prize-laureates-were-announced/
- The University of Tokyo: Professor Hiroaki Suga wins 2023 Wolf Prize in Chemistry — https://www.u-tokyo.ac.jp/focus/en/articles/z0106_00854.html
- Japan Academy Prize (2024) to Hiroaki Suga, work outline (flexizyme / FIT / RaPID) PDF — https://www.japan-acad.go.jp/pdf/youshi/114en/suga_hiroaki.pdf
- Saito, Kourouklis & Suga 2001, EMBO J. 20:1797–1806（首个体外进化酰化核酶）
- Murakami, Saito & Suga 2003, Chemistry & Biology 10:655–662（flexizyme）
- Murakami, Ohta, Goto, Sako & Suga 2006, Nucleic Acids Symp. Ser. 50:35–36, DOI 10.1093/nass/nrl018 — https://academic.oup.com/nass/article/50/1/35/1340822
- Yamagishi, Shoji, Miyagawa, Kawakami, Katoh, Goto & Suga 2011, Chemistry & Biology 18(12):1562–1570, DOI 10.1016/j.chembiol.2011.09.013（RaPID 首篇，抗 E6AP 大环肽）— https://www.cell.com/cell-chemical-biology/fulltext/S1074-5521(11)00354-1
- Stanford Sarafan ChEM-H speaker biography (Suga CV, awards, PeptiDream/MiraBiologics) — https://chemh.stanford.edu/events/macrocyclic-peptides-and-neobiologics-therapeutic-innovation
- American Peptide Society Suga Group profile (flexizyme / FIT / RaPID 自述) — https://www.americanpeptidesociety.org/global-peptide-groups/suga-group/

## 9. 仓库结构

```
doubao-nobel-flexizyme-rapid-peptide-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 与中文章节逐条对齐的英文版
├── Topic.lean        # Lean 4 开放命题 stub（namespace NobelDaily, sorry 未证）
├── lakefile.toml     # lake 配置，lean_lib NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 10. 许可 License

本仓库内容采用 **Apache License 2.0**。This repository is licensed under
the Apache License 2.0. 仅供公开课题记录与研究追踪，不构成医疗或投资建议。
