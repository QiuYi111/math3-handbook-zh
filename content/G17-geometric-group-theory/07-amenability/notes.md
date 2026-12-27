---
title: 补充阅读
---

## 历史

豪斯多夫 [@hausdorff1914] 以及后来的巴拿赫和塔斯基 [@banachtarski1924] 把一个球面和一个球分成有限多块，再拼成两个。巴拿赫已证明，在直线和平面中这种事不可能 [@banach1923]。1929 年冯·诺依曼看出原因在于运动群，他研究了带有不变测度的群 [@vonneumann1929c]。塔斯基证明了悖论是唯一的障碍 [@tarski1938]。婚姻引理可追溯到霍尔 [@hall1935]。

Følner 用边界很小的有限集刻画了这些群 [@folner1955]。Day 在 1950 年前后引入了*可均质*（amenable）一词，后来又引入初等可均质群 [@day1957]。Kesten 于 1959 年用范数和返回概率证明了他的判据 [@kesten1959]，[@kesten1959b]。Chou 证明：若存在一个可均质、有限生成且无限的挠群，则初等可均质群严格小于可均质群 [@chou1980]。Grigorchuk 找到了这样一个群 [@grigorchuk1985]。第一类不可均质且不含秩$2$自由子群的群归功于 Olshanskii [@olshanskii1980] 和 Adian [@adian1983]。

## 后续内容

第 8 章讨论具有性质 (T) 的群，它们与可均质群截然不同：具有这一性质的可均质群必为有限群。G30 用可均质群和具有性质 (T) 的群来研究格。

N16 把可均质群定义为一个可数群，存在有限集$F_n$，使得对每个$g$都有$|gF_n \mathbin{\triangle} F_n| / |F_n| \to 0$。那里群从左侧相乘。对于有限生成群，这就是我们对集合$F_n^{-1}$的定义。一个生成元使集合的改变量至多是其边界的 2 倍，$k$个生成元的乘积则至多是其边界的$2k$倍。N51 讨论局部紧群，P4 讨论随机游走。

## 其他书籍

Druţu 和 Kapovich 在 [@drutukapovich2018, 第 17、18 章] 中讨论了可均质群和悖论分解，Löh 在 [@loh2017, 第 9 章] 中也有论述。Tomkowicz 和 Wagon 追溯了从悖论到群的历史 [@tomkowiczwagon2016]。关于局部紧群和酉表示，见 Bekka、de la Harpe 和 Valette [@bekka2008, 附录 G]。

Mathlib 中有作为`IsFoelner`的 Følner 滤子，而`IsFoelner.amenable`是@thm:amen-measure的一半 [@mathlib2026]。只有一个伙伴时@lem:amen-marriage的有限情形是`Finset.all_card_le_biUnion_card_iff_exists_injective`。我们在那里没有找到 Kesten 的判据，也没有找到 Tarski 的定理。
