---
title: 补充阅读
---

## 历史

庞加莱 1890 年在关于三体问题的论文中证明了该定理 [@poincare1890]。泽梅洛 1896 年用它反驳热的机械理论，玻尔兹曼同年作了回应 [@zermelo1896; @boltzmann1896]。Kac 1947 年为平稳随机变量序列求出了平均返回时间 [@kac1947]。诱导变换出自 Kakutani 1943 年的论文 [@kakutani1943]。Halmos 和 Rokhlin 在 1944 年和 1948 年研究了“一般”保测映射 [@halmos1944; @rokhlin1948]，关于塔的引理以 Rokhlin 命名。Hopf 分解以 1937 年一本早期遍历论著作的作者命名 [@hopf1937]。

范德瓦尔登 1927 年通过对有限着色的双重归纳证明了他的定理 [@waerden1927]。用回归给出的证明归功于 Furstenberg 和 Weiss，他们 1978 年的论文还讨论了几个可交换的映射 [@furstenbergweiss1978]。

## 它的去向

关于集合的列在第 6 章讲连分数时会再出现。第 8 章用塔讨论熵，第 9 章用于同构。第 11 章用测度证明多重回归，并由此证明 Szemerédi 定理。

## 参考书

[@petersen1983第 2.3 节]用测度讲回归，第 4.3 节讲范德瓦尔登定理。[@einsiedler2011第 2 章]把回归和遍历性放在同一章。[@furstenberg1981第 1、2 章]是紧空间中回归及其在着色中应用的出处。计数法的证明见[@graham1990]。

Mathlib 中有庞加莱定理：`MeasureTheory.Conservative.ae_mem_imp_frequently_image_mem`适用于保守映射，对有限测度有`MeasureTheory.MeasurePreserving.conservative`。@prop:prc-soon接近`MeasureTheory.MeasurePreserving.exists_mem_iterate_mem_of_measure_univ_lt_mul_measure`，而@thm:prc-vdw可由`Combinatorics.exists_mono_homothetic_copy`推出 [@mathlib2026]。
