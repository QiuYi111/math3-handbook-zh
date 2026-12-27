---
title: 交错群
---

群$A_n$在$S_n$中的指数为$2$，符号$\varepsilon$是核为$A_n$的线性特征。因此，@cor:mck-index-two描述了每个$\chi^\lambda$限制到$A_n$的情形。由@prop:symr-conjugate可知，其中的条件$\chi^\lambda\varepsilon = \chi^\lambda$意味着$\chi^{\lambda'} = \chi^\lambda$，即$\lambda' = \lambda$。满足$\lambda' = \lambda$的划分称为自共轭划分。

::: proposition prop:symr-alternating-split ($A_n$的特征) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
设 $n \ge 2$，设 $\lambda$是 $n$的一个划分。

1. 若$\lambda' \ne \lambda$，则$\operatorname{Res}_{A_n}\chi^\lambda = \operatorname{Res}_{A_n}\chi^{\lambda'}$不可约。
2. 如果$\lambda' = \lambda$，那么$\operatorname{Res}_{A_n}\chi^\lambda$是两个不同不可约特征的和，这些特征在$S_n$下共轭，且度数为$\chi^\lambda(1)/2$。
3. 第1部分和第2部分中的特征就是$A_n$的全部不可约特征，且互不相同：满足$\lambda \ne \lambda'$的每一对$\{\lambda, \lambda'\}$对应一个，满足$\lambda = \lambda'$的每个$\lambda$对应两个。
:::

::: proof
第1部分和第2部分是@cor:mck-index-two在满足上述条件时的情形。在第1部分中，$\operatorname{Res}\chi^{\lambda'} = \operatorname{Res}(\varepsilon\chi^\lambda) = \operatorname{Res}\chi^\lambda$，因为在$A_n$上$\varepsilon = 1$。对于第3部分，设$\chi$和$\psi$是$S_n$的不可约特征。由@thm:indr-frobenius-reciprocity和@prop:indr-push-pull可得，
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\psi \rangle_{A_n} = \langle \chi, \psi \cdot \operatorname{Ind}_{A_n}^{S_n} 1 \rangle = \langle \chi, \psi + \varepsilon\psi \rangle . $$
除非$\chi = \psi$或$\chi = \varepsilon\psi$，否则这是$0$。所以，来自不同对$\{\lambda, \lambda'\}$的限制没有共同的成分。$A_n$的每个不可约特征$\theta$都是某个限制的成分：取$\operatorname{Ind}\theta$的一个成分$\chi$，则$\langle \operatorname{Res}\chi, \theta \rangle = \langle \chi, \operatorname{Ind}\theta \rangle \ne 0$。
:::

$A_n$的不可约特征的个数等于$A_n$的类的个数。$S_n$在$A_n$中的一个类分裂成$A_n$的两个类，当且仅当它的循环长度都是奇数且互不相同（A3，@prop:alt-class-split）。分裂的特征与自共轭划分相对应，分裂的类与$n$分成互不相同的奇数部分的分拆相对应，所以这两个数应该相等。下面给出一个双射。设$\lambda = \lambda'$，并设$d$是对角线上方格$(i, i)$的个数。$(i, i)$处的钩是方格$(i, i)$，连同它第$i$行中它右边的方格，以及它第$i$列中它下方的方格。对$i \le d$，它的钩有$2(\lambda_i - i) + 1$个方格，因为$\lambda'_i = \lambda_i$。这$d$个钩把图切开，它们的长度是奇数，且严格递减。反过来，奇数长度$h_1 > \dots > h_d$可以还原出一个自共轭图的嵌套钩。@fig:symr-alternating显示了$2 \le n \le 6$的自共轭划分。

::: figure fig:symr-alternating {fig=a8-symr-alternating width=0.95}
当$2 \le n \le 6$时的自共轭划分：$(2, 1)$、$(2, 2)$、$(3, 1, 1)$和$(3, 2, 1)$，它们的对角钩用不同色调标出。每项下方是$A_n$中分裂的类，其循环长度等于钩长，以及由$\chi^\lambda$得到的$A_n$的两个特征的次数。
:::

对$A_4$，配对$\{(4), (1^4)\}$和$\{(3, 1), (2, 1, 1)\}$给出次数为$1$和$3$的特征。自共轭的$(2, 2)$给出两个次数为$1$的特征，即$A_4$在@sec:mck-clifford中的两个阶为$3$的线性特征，并且$(1\ 2\ 3)$的类分裂。对$A_5$，三组配对给出次数$1, 4, 5$，而$(3, 1, 1)$给出两个次数为$3$的特征，如@thm:ctab-a5所示。$5$-循环所在的类分裂，钩长为$5$。对$A_6$，各配对给出次数$1, 5, 9, 10, 5$，唯一的自共轭划分$(3, 2, 1)$给出两个次数为$8$的特征。循环长度为$5, 1$的类分裂。平方之和为$1 + 25 + 81 + 100 + 25 + 64 + 64 = 360$。

::: check chk:symr-alternating
1. 求出$8$的自共轭划分，以及与之对应的互不相同的奇数部分的分拆。
2. $A_7$有多少个不可约特征？
3. 为什么$\chi^{(3, 2, 1)}$在$(1\ 2)$处为零？
:::
