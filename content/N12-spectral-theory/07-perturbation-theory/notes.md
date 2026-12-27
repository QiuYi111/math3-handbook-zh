---
title: 补充阅读
---

## 历史

薛定谔在他 1926 年系列论文的第三篇中引入了量子力学的微扰级数，并用它计算了氢的斯塔克效应[@schrodinger1926c]。Rellich 在从 1937 年开始的五篇论文中使该级数严格化[@rellich1937]。第一篇讨论有界算子的解析族，后面一篇提出了@thm:krel-kato-rellich中的相对界条件。Kato 通过对预解式作围道积分，给出了级数收敛的条件，并给出收敛半径的下界[@kato1949b]。1951 年，他证明了原子哈密顿量是自伴的，依据的正是如今以他和 Rellich 命名的定理[@kato1951]。Hardy 在 1920 年证明了他不等式的离散形式，并陈述了积分形式[@hardy1920】；其证明以及在$\mathbb{R}^n$中的形式是后来才给出的。Bender 和 Wu 在 1969 年发现了非谐振子级数的增长规律[@benderwu1969]。Simon 的综述[@simon1991]讲述了 Rellich 之后五十年的故事。

## 后续去向

第八章证明@eq:krel-anharmonic中的$H(\beta)$具有紧预解式，并研究$-\Delta + V$的本质谱，它在相对紧扰动下不变。第十章求氢的束缚态。分卷 C14 用@exr:krel-atoms处理原子和分子。@thm:krel-kato中的势能对应的$-\Delta + V$适用 Trotter 公式（@thm:ston-trotter）。

## 其他参考书

[@kato1966, 第 IV、V、VII、VIII 章] 是标准参考书，其中第七章讲解析族，第八章讲渐近级数与预解式收敛。[@reedsimon1975, 第 X.2 节和第 X.4 节] 证明 Kato-Rellich 定理和 KLMN 定理，并将它们应用于薛定谔算子；[@reedsimon1978, 第 XII 章] 讨论解析族、非谐振子与斯塔克效应。[@teschl2014] 第六章讲相对界与预解式收敛，第十章讲单粒子薛定谔算子，包括氢原子。

Mathlib 在 Banach 代数中有紧算子`IsCompactOperator`和谱界`spectrum.subset_closedBall_norm`。它没有带相对界的无界算子，没有闭算子的 Riesz 投影，也没有 Kato-Rellich 定理[@mathlib2026]。@exr:krel-lean-step证明了@prop:krel-relative-resolvent第一部分背后的实不等式。
