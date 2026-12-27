---
title: Paley图
---

@def:srg-conference-graph中的会议图具有无理特征值，因此整数性条件对它们没有限制。数论为每个满足$p \equiv 1 \pmod 4$的素数$p$给出了这样的图。我们使用模$p$的剩余$0, 1, \dots, p - 1$（@def:congruence）。非零剩余$x$若对某个$y$满足$x \equiv y^2 \pmod p$，则称为[模p平方]{.idx}。

::: proposition prop:srg-squares-mod-p (模一个素数的平方数)
设$p$为奇素数，则：

1. $p - 1$个非零剩余中恰有$(p - 1)/2$个是平方数；
2. 两个平方数的乘积是平方数，一个平方数与一个非平方数的乘积是非平方数，两个非平方数的乘积是平方数；
3. 如果$p \equiv 1 \pmod 4$，那么$-1$是平方数。
:::

::: proof
1. 若$x^2 \equiv y^2$，则$p$整除$(x - y)(x + y)$，由@thm:euclid-lemma得$x \equiv y$或$x \equiv -y$。由于$p$是奇数，故对$y \not\equiv 0$有$y \not\equiv -y$。因此每个平方数在非零剩余中恰有两个平方根，平方数的个数为$(p - 1)/2$。
2. 平方的乘积等于根的乘积的平方。设 $q = y^2$ 为一个非零平方数，其逆元为 $y$ 的逆元 $y'$（@prop:inverse-mod-n）。若 $qt$ 是一个平方数 $z^2$，则 $t = (y'z)^2$ 也是一个平方数。因此，平方数乘以非平方数得到非平方数。固定一个非平方数 $t$。映射 $x \mapsto tx$ 是单射，因此它将 $(p - 1)/2$ 个平方数映到 $(p - 1)/2$ 个非平方数。所以每个非平方数都具有 $tq$ 的形式，其中 $q$ 是平方数，且 $(tq)(tq') = t^2qq'$ 是平方数。
3. 将$1, \dots, p - 1$中的每个$x$与$-x$配对。则$(p - 1)! \equiv (-1)^{(p - 1)/2}\, m^2$，其中$m = ((p - 1)/2)!$。指数$(p - 1)/2$是偶数。威尔逊定理（@exr:pc-wilson）给出$(p - 1)! \equiv -1$，所以$-1 \equiv m^2$。
:::

::: lean prop:srg-squares-mod-p
:::

对于$p = 13$，平方是$1, 4, 9, 3, 12, 10$，$1, \dots, 6$的平方。对于$p \equiv 3 \pmod 4$，$-1$不是平方（@exr:srg-minus-one）。

::: definition def:srg-paley-graph (Paley图)
设 $p$ 为一个素数，且 $p \equiv 1 \pmod 4$ 成立。**Paley图** $P(p)$ 的顶点是模 $p$ 的剩余类，当 $x - y$ 为非零平方数时，$x$ 与 $y$ 相邻。
:::

::: lean def:srg-paley-graph
:::

由于$-1$是平方数，$y - x = (-1)(x - y)$是平方数当且仅当$x - y$是平方数，且该规则是对称的。每个顶点有$(p - 1)/2$个邻点。图$P(5)$是$C_5$，因为模5的平方数是$1$和$4$。@fig:srg-paley展示了$P(13)$。

::: figure fig:srg-paley {fig=d3-srg-paley width=0.85}
Paley图 $P(13)$。每个顶点 $x$ 与 $x \pm 1$、$x \pm 3$ 和 $x \pm 4$ 相邻。（a）相邻顶点 0 和 1 有 $a = 2$ 个公共邻点 4 和 10。（b）不相邻顶点 0 和 2 有 $c = 3$ 个公共邻点 1、3 和 12。
:::

::: proposition prop:srg-paley-self-complementary (帕莱图是自互补的)
设$t$是模$p$的非平方数。映射$x \mapsto tx$是从$P(p)$到其补集的同构。
:::

::: proof
这个映射是一一对应的，因为$t$有反函数。对于$x \ne y$，由@prop:srg-squares-mod-p可知，$tx - ty = t(x - y)$是非平方数当且仅当$x - y$是平方数。因此，相邻顶点映射到不相邻的顶点，不相邻的顶点映射到相邻的顶点。
:::

::: lean prop:srg-paley-self-complementary
:::

::: theorem thm:srg-paley (帕莱图是强正则图) {lean="none: needs quadratic character sums over ZMod p; the proof is long"}
设$p$是一个满足$p \equiv 1 \pmod 4$的素数。帕莱图$P(p)$是一个会议图，参数为
$$ \Big(p, \ \frac{p - 1}{2}, \ \frac{p - 5}{4}, \ \frac{p - 1}{4}\Big) . $$
:::

::: proof
有两类映射是$P(p)$的自同构：保持所有差值不变的平移映射$x \mapsto x + b$，以及乘以非零平方数$q$的映射$x \mapsto qx$，它把每个差值都乘以一个平方数。设$\{x, y\}$为一条边。平移$-x$把它映射到$\{0, y - x\}$，再乘以平方数$y - x$的逆（仍是平方数），就映射到$\{0, 1\}$。自同构保持公共邻居的个数，所以每对相邻顶点的公共邻居数都和$\{0, 1\}$一样多。固定一个非平方数$t$。同理，每对不相邻的顶点都映射到$\{0, t\}$，因为两个非平方数的商是平方数。因此$P(p)$是强正则图，具有参数$k = (p - 1)/2$，并满足$a$和$c$。

由$p - 2k = 1$和@prop:srg-complement可知，补集的参数为$(p, k, c - 1, a + 1)$。由@prop:srg-paley-self-complementary可知，补集与$P(p)$有相同的参数，因此$c = a + 1$。把$k(k - a - 1) = kc$代入@eq:srg-relation，得到$c = k - a - 1$。于是$a + 1 = k - a - 1$，由此得$a = (k - 2)/2 = (p - 5)/4$和$c = (p - 1)/4$。
:::

对于$p = 13$，这是$(13, 6, 2, 3)$，如@fig:srg-paley所示。该定义适用于任意含$q \equiv 1 \pmod 4$个元素的有限域。对于$q = 9$，它给出参数为$(9, 4, 1, 2)$的帕莱图$P(9)$，即$3 \times 3$棋盘的车图。证明中没有计算任何一个三角形。对称性使计数保持不变，而自补映射确定了它们的值。对于$p \equiv 3 \pmod 4$，同样的规则给出一个竞赛图：当$y - x$是平方数时，有从$x$到$y$的弧（@exr:srg-paley-tournament）。

::: check chk:srg-paley
1. 列出模 17 的平方数，并给出 $P(17)$的参数。
2. 找出一个模 13 的非平方数$t$，并验证$x \mapsto tx$把$P(13)$的边$\{0, 1\}$映射到非边。
3. 证明@prop:srg-squares-mod-p给出的是哪个数$m$的平方，其中$m^2 \equiv -1 \pmod{13}$？
:::
