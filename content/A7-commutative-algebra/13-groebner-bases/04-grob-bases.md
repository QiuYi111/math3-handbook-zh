---
title: 格罗布纳基
---

用$xy - 1$和$y^2 - 1$做除法时漏掉了$x - y$，因为$x$既不是$xy$的倍数，也不是$y^2$的倍数。我们要找不遗漏任何首项单项式的生成元。

::: definition def:grob-basis (格罗布纳基)
固定一个单项式序，设$I$是$P$的理想。$I$的**格罗布纳基**是$G$中$I$的非零元素组成的有限集，其首项单项式生成$\operatorname{in}(I)$。
:::

::: lean def:grob-basis
:::

由A4@lem:noeth-monomial-membership可知，该条件是说：对每个非零$f \in I$，存在某个满足$g \in G$的$\mathrm{LM}(g)$整除$\mathrm{LM}(f)$。空集是$(0)$的格罗布纳基。$\{1\}$是$P$的一个元素。非零主理想$(g)$的格罗布纳基是$\{g\}$，因为$\mathrm{LM}(hg) = \mathrm{LM}(h)\,\mathrm{LM}(g)$。集合$\{xy - 1, y^2 - 1\}$不是它所生成的理想的格罗布纳基。该定义取决于序。

::: proposition prop:grob-exists (每一个理想都有一个格罗布纳基。)
固定一个单项式顺序，设$I$是$P$的一个理想。

1. $I$有一个格罗布纳基。
2. $I$的每个格罗布纳基都生成$I$。
:::

::: proof
*第一部分。* 若$I = (0)$，取空集。否则对满足$f \in I$的$\mathrm{LM}(f)$所成的单项式集合应用迪克森引理（A4，@thm:noeth-dickson）。其中有限多个，即$\mathrm{LM}(g_1), \dots, \mathrm{LM}(g_s)$，其中$g_i \in I$，生成$\operatorname{in}(I)$。

*第二部分。* 设$f \in I$，用格罗布纳基$G$的元素除$f$，余式为$r$。则$r = f - \sum_i q_i g_i$属于$I$。若$r \ne 0$，则$\mathrm{LM}(r) \in \operatorname{in}(I)$能被某个$\mathrm{LM}(g_i)$整除，这与@thm:grob-division的性质1矛盾。所以$r = 0$，且$f$属于由$G$生成的理想。
:::

::: lean prop:grob-exists
:::

A4用这个论证在字典序下证明了希尔伯特基定理（@prop:noeth-leading-terms）。它没有给出求$G$的方法，因为$\operatorname{in}(I)$涉及$I$的所有元素。

::: proposition prop:grob-unique-remainder (余式唯一)
固定一个单项式顺序。设$G$是理想$I$的一个格罗布纳基，且设$f \in P$。

1. 恰好存在一个$r \in P$，使得$f - r \in I$成立，且$r$中的任何一项都不在$\operatorname{in}(I)$中。
2. 这个$r$就是用$G$中任意顺序的元素除$f$除以$G$所得的余式。
:::

::: proof
用$G$除$f$，余式为$r$。则$f - r \in I$由@eq:grob-division得到。对满足$g \in G$的$\mathrm{LM}(g)$，$r$的任何一项都不能被它整除。这些单项式生成$\operatorname{in}(I)$，所以$r$的任何一项都不在$\operatorname{in}(I)$中。这证明了存在性。

设$r'$也具有这两个性质。则$r - r' = (f - r') - (f - r)$属于$I$。若它不等于$0$，其首项单项式属于$\operatorname{in}(I)$。但该单项式出现在$r$或$r'$中，矛盾。所以$r = r'$。这证明了第一部分。对$G$的任意顺序，该余式都具有这两个性质，这证明了第二部分。
:::

::: lean prop:grob-unique-remainder
:::

第一部分没有用到$G$。所以$r$只取决于$f$、$I$和单项式序，我们称它为*$f$模$I$的余式*。

::: corollary cor:grob-membership (成员关系判定)
设$G$是$I$的格罗布纳基，且设$f, f' \in P$。则$f \in I$当且仅当它除以$G$的余式为$0$。更一般地，$f - f' \in I$当且仅当$f$与$f'$的余式相同。
:::

::: proof
设$r, r'$为两个余式。若$r = r'$，则$f - f' = (f - r) - (f' - r')$属于$I$。若$f - f' \in I$，则$f - r'$也属于$I$，因此$r'$同时具有$f$的余式的两个性质，故$r' = r$。当$f' = 0$时，有$r' = 0$，这就是第一个结论。
:::

::: lean cor:grob-membership
:::

## 一个楼梯

在$k[x, y]$中取分次字典序，设$I = (x^3 - y^2,\ xy^2 - x)$。方程
$$ x^2(xy^2 - x) - (y^2 - 1)(x^3 - y^2) = y^4 - y^2 $$ {#eq:grob-staircase}
给出一个元素，其首项单项式$y^4$既不是$x^3$也不是$xy^2$的倍数。@sec:grob-buchberger将证明$x^3 - y^2$、$xy^2 - x$、$y^4 - y^2$构成格罗布纳基。所以$\operatorname{in}(I) = (x^3, xy^2, y^4)$。@fig:grob-staircase把$\operatorname{in}(I)$的单项式画成被阶梯围住的区域。模$I$的余式是阶梯下方八个单项式的组合，即$1, y, y^2, y^3, x, xy, x^2, x^2y$。

::: figure fig:grob-staircase {fig=a7-grob-staircase width=0.6}
点$(a, b)$代表$x^a y^b$。阴影区域包含$\operatorname{in}(I) = (x^3, xy^2, y^4)$的单项式。其角上的实心点是这三个元素的首项单项式。八个空心点是$\operatorname{in}(I)$之外的单项式。
:::

例如，除法将$x^4$变为$xy^2$，再变为$x$，并将$y^5$变为$y^3$。因此，$x^4 + y^5$的余数是$x + y^3$，而$x^4 + y^5$不在$I$中。

::: check chk:grob-bases
1. $\{x - y,\ x - z\}$是否是它所生成的理想在字典序下的格罗布纳基？
2. 设$G$是$I$的格罗布纳基，且$g \in I$非零。$G \cup \{g\}$是$I$的格罗布纳基吗？
3. 用阶梯判断$x^3y^2 - y^2$是否属于$I = (x^3 - y^2, xy^2 - x)$。
:::
