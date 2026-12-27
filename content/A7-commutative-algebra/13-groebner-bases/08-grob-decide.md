---
title: 格罗布纳基能决定什么
---

有了布赫贝格算法，许多关于$P$的理想的问题都变成有限计算。成员判定就是@cor:grob-membership，理想相等就是@thm:grob-reduced。本节增加零点、根理想和交集的内容，然后讨论计算量。如果给定多项式的系数位于$k$的子域中，比如$\mathbb{C}$中的$\mathbb{Q}$，那么所有计算都在该子域内进行。

## 零点与根理想

设$f_1, \dots, f_s \in P$。由零点定理（@cor:nlst-any-field），它们在代数闭包$\overline{k}$上没有公共零点，当且仅当它们生成$P$。这又等价于它们的约化格罗布纳基为$\{1\}$。

::: proposition prop:grob-radical-membership (根理想的成员判定)
设$I = (f_1, \dots, f_s)$是$P$的理想，设$f \in P$，并引入新变量$t$。在$P[t]$上任取一个单项式序。则$f \in \operatorname{rad}(I)$当且仅当$(f_1, \dots, f_s, 1 - tf)$在$P[t]$中的约化格罗布纳基为$\{1\}$。
:::

::: proof
由拉比诺维奇技巧（@lem:nlst-rabinowitsch），$f \in \operatorname{rad}(I)$当且仅当$1$属于$P[t]$中的理想$(f_1, \dots, f_s, 1 - tf)$。理想等于整个环，当且仅当它的约化格罗布纳基为$\{1\}$。
:::

::: lean prop:grob-radical-membership
:::

该命题在任意域上都成立。它判断$f$是否在$f_1, \dots, f_s$于$\overline{k}$中的所有公共零点处都取零。

*证书。* 如果基为$\{1\}$，则存在$g_i$使得$1 = \sum_i g_i f_i$。为求出它们，记录每个新元素是怎样由生成元得到的。取$f_1 = x^2$和$f_2 = 1 - xy$，按字典序计算。前两步是
$$ S(f_1, f_2) = y f_1 + x f_2 = x , \qquad S(x, f_2) = y \cdot x + f_2 = 1 . $$
将第一个方程代入第二个方程：
$$ 1 = y^2 f_1 + (1 + xy) f_2 . $$
这是$d = 2$的@ex:nlst-degree的证书。不需要次数上界，因此该方法取代了在@alg:nlst-certificate中搜索的做法。把$y$看作新变量$t$。于是同样的计算表明$x \in \operatorname{rad}((x^2))$。

## 交集与商理想

::: proposition prop:grob-intersection (理想的交集)
设$I = (f_1, \dots, f_s)$和$J = (h_1, \dots, h_m)$是$P$的理想，并引入新变量$t$。设$U$是$P[t]$中由所有$t f_i$和所有$(1 - t) h_j$生成的理想。则$I \cap J = U \cap P$。
:::

::: proof
设 $f \in I \cap J$。则 $tf$ 和 $(1 - t)f$ 位于 $U$ 中，它们的和 $f$ 也是如此。

反过来，设$f \in U \cap P$，则$f = \sum_i a_i t f_i + \sum_j b_j (1 - t) h_j$，其中$a_i, b_j \in P[t]$。由于$f$不含$t$，我们可以给$t$代入任意值。代入$t = 1$得$f = \sum_i a_i(1) f_i \in I$，代入$t = 0$得$f = \sum_j b_j(0) h_j \in J$。
:::

::: lean prop:grob-intersection
:::

所以，$U$在字典序下、以$t$为最大变量的格罗布纳基，由@thm:grob-elimination给出了$I \cap J$的格罗布纳基。对于$k[x, y]$中的$I = (x)$和$J = (x^2, y)$，$U = (tx, (1 - t)x^2, (1 - t)y)$在字典序下以$t > x > y$为最大变量的约化基是
$$ tx, \qquad ty - y, \qquad x^2, \qquad xy . $$
所以$(x) \cap (x^2, y) = (x^2, xy)$，这是第4章中的素分解。对于$f \ne 0$，商理想$(I : f)$可由$I \cap (f)$通过把生成元除以$f$得到（@exr:grob-quotient）。

## 计算成本

@thm:grob-algorithm没有给出步数的上界，而且基可能比输入大得多。在字典序下，@exr:grob-mayr-meyer的生成元次数为$d$，而它的基中含有次数为$d^{n - 1}$的元素。赫尔曼关于成员关系的一般上界是关于$n$的双指数。在@eq:nlst-hermann中我们看到过证书的情况。

有更好的方法可以避开这种情况吗？梅尔和迈尔的答案是否定的[@mayrmeyer1982]。对于整数$n, d \ge 2$，他们构造了一个理想，其生成元的次数至多为$cd$，变量个数至多为$cn$，其中$c$为常数。该理想中的某个元素是生成元的组合，但系数次数是$n$的双指数。我们按[@swanson2003]的叙述陈述这一结果，不予证明。所以成员关系是可判定的，但不存在在所有情况下都能写出系数的快速算法。许多实际用到的理想远达不到这种最坏情况。合理选择顺序会有帮助，而grevlex往往能得到较小的基。

@fig:grob-map展示了本章各部分之间的依赖关系。

::: figure fig:grob-map {fig=a7-grob-map width=0.85}
本章内容地图。每个箭头表示一个部分为下一部分所用。单项式序与除法引出格罗布纳基，布赫贝格算法计算这些基。下面两行列出它们能决定的问题。
:::

::: check chk:grob-decide
1. $x + y \in \operatorname{rad}((x^2, y^3))$吗？哪个格罗布纳基能判定它，又是$x + y$的哪次幂能手工证明它？
2. $x^2 + 1$和$x^2 + y^2$在$\mathbb{R}^2$中有公共零点吗？$(x^2 + 1, x^2 + y^2)$在$\mathbb{R}[x, y]$中的约化格罗布纳基是否等于$\{1\}$？
3. 用@prop:grob-intersection求$k[x, y]$中的$(x) \cap (y)$。
:::
