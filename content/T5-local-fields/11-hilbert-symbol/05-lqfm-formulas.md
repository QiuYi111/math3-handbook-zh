---
title: 公式
---

设$q$为奇数。对单位$u \in U_K$，定义$\left(\frac u\pi\right)$为$1$（若$u$在$k$中的类是平方），否则为$-1$。当$K = \mathbb{Q}_p$且$u$为整数时，这就是勒让德符号$\left(\frac up\right)$。由于$k^{\times 2}$在$k^\times$中的指数为$2$，该符号关于$u$是乘性的。另外$\left(\frac{-1}\pi\right) = (-1)^{(q - 1)/2}$，因为$k^\times$是阶为$q - 1$的循环群。

对$\mathbb{Z}_2$的单位$u$，令$e(u)$和$o(u)$是$2$进整数模$2$的类
$$ e(u) = \frac{u - 1}2 , \qquad o(u) = \frac{u^2 - 1}8 . $$ {#eq:lqfm-eo}
它们仅依赖于 $u$ 模 $8$：

| $u$对$8$的类 | $1$ | $3$ | $5$ | $7$ |
| --- | --- | --- | --- | --- |
| $e(u)$的值 | $0$ | $1$ | $0$ | $1$ |
| $o(u)$的值 | $0$ | $1$ | $1$ | $0$ |

$e$ 的值在子群 $\{1, 5\}$ 上等于 $0$，而在其外部等于 $1$。$o$ 的值在子群 $\{1, 7\}$ 上等于 $0$，而在其外部等于 $1$。这两个子群的指数均为 $2$。因此，模 $2$ 时，我们有 $e(uw) = e(u) + e(w)$ 和 $o(uw) = o(u) + o(w)$。

::: theorem thm:lqfm-formulas (希尔伯特符号的公式) {lean="none: the proof needs the square classes of a local field, which this library has not stated yet"}
1. 设$K$是一个局部域，其剩余域含有奇数个元素$q$。设$a = \pi^\alpha u$和$b = \pi^\beta w$，其中$\alpha, \beta \in \mathbb{Z}$为单位$u, w$。则
$$ (a, b) = (-1)^{\alpha\beta\frac{q - 1}2} \left( \frac u\pi \right)^\beta \left( \frac w\pi \right)^\alpha . $$ {#eq:lqfm-odd}
2. 设$K = \mathbb{Q}_2$，并设$a = 2^\alpha u$和$b = 2^\beta w$，其中$u, w \in \mathbb{Z}_2^\times$为单位。则
$$ (a, b) = (-1)^{e(u)e(w) + \alpha\,o(w) + \beta\,o(u)} . $$ {#eq:lqfm-two}
:::

::: proof
由@thm:lqfm-symbol可知，只需了解$K^\times/K^{\times 2}$的生成元上的符号。

*奇数 $q$.* 我们需要三个值。

- $(u, w) = 1$，因为$\langle u, w, -1 \rangle$是秩为$3$的单位型，且由@prop:lqfm-unimodular可知它是各向同性的。
- $(\pi, w) = \left(\frac w\pi\right)$。若$w$是平方数，则两者均为$1$。若不然，设$\pi x^2 + wy^2 = z^2$有本原的$(x, y, z)$。则$z^2 \equiv wy^2 \pmod \pi$推出$\pi \mid y$和$\pi \mid z$。于是得到$\pi^2 \mid \pi x^2$和$\pi \mid x$，矛盾。所以$(\pi, w) = -1$。
- $(\pi, \pi) = (\pi, -1) = \left(\frac{-1}\pi\right) = (-1)^{(q - 1)/2}$由@eq:lqfm-rules得出。

现在 $(\pi^\alpha u, \pi^\beta w) = (\pi, \pi)^{\alpha\beta}(u, \pi)^\beta(\pi, w)^\alpha(u, w)$。这是 @eq:lqfm-odd。

*素数$2$。* 模平方的单位由$-1$和$5$生成。域$\mathbb{Q}_2(\sqrt5)$是非分歧的，因此由@prop:lunr-norm-units，对每个单位$w$都有$(5, w) = 1$，且$(5, 2) = -1$。接下来，$(-1, -1) = -1$，因为$x^2 + y^2 + z^2$在$\mathbb{Q}_2$上是各向异性的（@sec:lqfm-opening）。又因为$2 \cdot 1^2 - 1 \cdot 1^2 = 1^2$，所以$(2, -1) = 1$。于是$(2, 2) = (2, -1) = 1$。

每个单位$u$都等于$(-1)^{e(u)}5^j$乘以一个平方数，其中$j$为某个数。所以$(u, w) = (-1, -1)^{e(u)e(w)} = (-1)^{e(u)e(w)}$。映射$w \mapsto (2, w)$和$w \mapsto (-1)^{o(w)}$都是同态。它们在$-1$处的值都是$1$，在$5$处的值都是$-1$，所以它们相等。现在$(2^\alpha u, 2^\beta w) = (2, 2)^{\alpha\beta}(2, w)^\alpha(u, 2)^\beta(u, w)$就是@eq:lqfm-two。
:::

::: example ex:lqfm-three-minus-one (符号 $(3, -1)_v$)
这些是@sec:lqfm-opening的符号。

- $v = 2$：两个数都带有 $e(3) = e(-1) = 1$ 的单位。所以是 $(3, -1)_2 = -1$。
- $v = 3$：这里 $3 = 3^1 \cdot 1$ 和 $-1$ 是一个单位。所以 $(3, -1)_3 = \left(\frac{-1}3\right) = -1$。
- $v = \infty$：数 $3$ 为正数。所以 $(3, -1)_\infty = 1$。
- $v = p > 3$：两个数都是单位。所以$(3, -1)_p = 1$。
:::

::: example ex:lqfm-ternary-signs (具有较大数值的圆锥曲线)
$3x^2 + 5y^2 = 7z^2$在哪里有零点？由@eq:lqfm-ternary取$c = -7$，在$v$处的符号是$(21, 35)_v$。只有$2, 3, 5, 7$和$\infty$可能出错。

- $v = \infty$: 两个数都是正数，所以符号是 $1$。
- $v = 2$：$e(21) = 0$，且这两个数都是单位数，所以符号是$1$。
- $v = 3$：$21 = 3 \cdot 7$，以及$35 \equiv 2$不是模$3$的平方数。符号为$-1$。
- $v = 5$：$35 = 5 \cdot 7$，以及$21 \equiv 1$是模$5$的平方。符号为$1$。
- $v = 7$：$21 = 7 \cdot 3$和$35 = 7 \cdot 5$。该公式给出$(-1)^{3}\left(\frac37\right)\left(\frac57\right) = -(-1)(-1) = -1$。

所以坏的位置是$3$和$7$。在 T2 中，勒让德算法给出了相同的列表（@alg:padl-legendre）。
:::

## 表格

对每个$p$，该符号是一张定义在平方类上的有限表格。@fig:lqfm-table给出了$p = 2$、$3$和$5$的表格。

::: figure fig:lqfm-table {fig=t5-lqfm-table width=1.0}
这是$\mathbb{Q}_2$、$\mathbb{Q}_3$和$\mathbb{Q}_5$的平方类上的希尔伯特符号。实心方框表示值$-1$，空方框表示值$1$。这些表格是对称的。第一行为空，其余每一行中有一半的方框是实心的。
:::

::: example ex:lqfm-table (如何阅读$\mathbb{Q}_2$的表格)
前四行和列是单位的$1, 3, 5, 7$类。在这个区块中只有$e$起作用，因此$(u, w) = -1$当且仅当$u$和$w$都模$4$同余于$3$。类$5$恰好在与它同列的奇数赋值的列中取$-1$。在$2$那一行中，实心方框位于$3$、$5$、$6 = 2 \cdot 3$和$10 = 2 \cdot 5$处。

对角线不为空。我们有$(a, a) = (a, -1)$，而对$a = 3, 7, 6, 14$来说，这个值等于$-1$。对$p = 3$，各个类是$1$、$-1$、$3$和$-3$，且$(3, 3) = (3, -1) = -1$。对$p = 5$，数$-1$是平方数，因此对角线为空。
:::

::: pitfall pit:lqfm-diagonal (一个数与自身的符号)
符号$(a, a)$不一定是$1$。正确的规则是$(a, -a) = 1$和$(a, a) = (a, -1)$。方程$z^2 = ax^2 + ay^2$有非零解，当且仅当$a$是$K(\sqrt{-1})$的范数，也就是$a$是$K$中两个平方数之和。
:::

## 仅从平方数出发的证明

对于$\mathbb{Q}_p$我们不需要第七章的定理。这些公式可以从平方中得到，且表明该符号是乘性的。

::: proposition prop:lqfm-direct ($\mathbb{Q}_p$的直接证明) {lean="none: the proof needs the unit forms and the squares of the p-adic numbers, which this library has not stated yet"}
奇数$q$的局部域的公式@eq:lqfm-odd和$\mathbb{Q}_2$的公式@eq:lqfm-two可由@prop:lqfm-norm、@prop:lqfm-unimodular以及平方数的刻画推出。对$\mathbb{Q}_p$，这就是@prop:padl-squares。它们推出@thm:lqfm-symbol在这些域上的结论。
:::

::: proof
*思路。* 现在不用符号的乘法性。我们只用$N_a$是一个群（这在每个域上都成立），以及由此推出的规则@eq:lqfm-rules。两个公式的两边都只依赖于$\alpha$和$\beta$模$2$的值，所以我们取$\alpha, \beta \in \{0, 1\}$。

*奇数 $q$.* 情况 $\alpha = \beta = 0$是单位形式 $\langle u, w, -1 \rangle$。上一证明中对 $(\pi, w)$ 的论证适用于每个统一化元，也适用于 $\pi u$。因此 $(\pi u, w) = \left(\frac w\pi\right)$，这就是情况 $\alpha = 1$，$\beta = 0$。对于 $\alpha = \beta = 1$，规则 $(a, b) = (a, -ab)$ 给出 $(\pi u, \pi w) = (\pi u, -\pi^2uw) = (\pi u, -uw) = \left( \frac{-uw}\pi \right)$，这正是 @eq:lqfm-odd 的右边。

*素数$2$，两个单位。* 若$u \equiv 1 \pmod 8$，则$u$是平方数，且$(u, w) = 1$。若$u \equiv 5 \pmod 8$，则$u + 4w \equiv 1 \pmod 8$是平方数。所以$z^2 = ux^2 + wy^2$在$x = 1$、$y = 2$、$(u, w) = 1$处有零点。由对称性，若其中一个单位模$4$同余于$1$，则$(u, w) = 1$成立。若两者都模$4$同余于$3$，则本原零点满足$x^2 + y^2 + z^2 \equiv 0 \pmod 4$，这不可能。所以$(u, w) = (-1)^{e(u)e(w)}$。

*素数$2$，符号$(2, w)$。* 设$z^2 = 2x^2 + wy^2$有本原零点$(x, y, z)$。若$y$或$z$为偶数，则另一个也为偶数，$4$整除$2x^2$，且$x$为偶数。所以$y$和$z$为奇数，且$1 \equiv 2x^2 + w \pmod 8$。由于$2x^2$模$8$同余于$0$或$2$，得$w \equiv \pm1 \pmod 8$。反之，设$w \equiv \pm1 \pmod 8$。则$w$或$2 + w$模$8$同余于$1$，所以它是平方数，于是有零点。所以$(2, w) = (-1)^{o(w)}$。

*素数$2$，符号$(2u, w)$。* 若$(u, w) = 1$或$(2, w) = 1$，则数$u$和$2$中的一个属于群$N_w$。所以$2u \in N_w$当且仅当另一个也属于$N_w$，且$(2u, w) = (2, w)(u, w)$。最后一种情形是$(u, w) = (2, w) = -1$。此时$w \equiv 3 \pmod 4$且$w \not\equiv \pm1 \pmod 8$，所以$w \equiv 3 \pmod 8$。又$u$模$8$同余于$3$或$7$。可取$w = 3$，且$u = 3$或$u = -1$。方程$6 + 3 = 3^2$和$-2 + 3 = 1^2$表明$(2u, w) = 1$。所以所有情形下$(2u, w) = (-1)^{e(u)e(w) + o(w)}$。

*素数$2$，符号$(2u, 2w)$。* 同上，$(2u, 2w) = (2u, -4uw) = (2u, -uw)$。指数是$e(u)e(-uw) + o(-uw)$。这里$e(-uw) = 1 + e(u) + e(w)$，且$e(u)^2 = e(u)$。因此模$2$时第一项是$e(u)e(w)$。第二项是$o(u) + o(w)$，因为$o(-1) = 0$。这就是@eq:lqfm-two。

*定理。* 勒让德符号是乘性的，$e$和$o$是加性的。所以两个公式对$a$和$b$都是乘性的。设$a$不是平方数，且$\alpha \in \{0, 1\}$。对奇数$q$，取单位$\eta$，使它在$k$中的类不是平方数。则$(\pi u, \eta) = -1$；若$u$不是平方数，则$(u, \pi) = -1$。对$\mathbb{Q}_2$，有$(2u, 5) = -1$、$(5, 2) = -1$，且当$u \equiv 3 \pmod 4$时$(u, -1) = -1$。
:::

所以对于$\mathbb{Q}_p$，第6节和第7节只需用到第3章及平方数。对于$\mathbb{Q}_2$的有限扩张，不存在这种简短形式的公式。此时需根据其规则来计算符号，如在@exr:lqfm-gaussian中针对域$\mathbb{Q}_2(i)$的情形所示。

::: check chk:lqfm-formulas
1. 计算在$\mathbb{Q}_2$、$\mathbb{Q}_3$和$\mathbb{Q}_5$上的$(2, 5)$、$(6, 10)$和$(-1, 15)$。
2. 对于哪些奇素数 $p$成立 $(p, p)_p = 1$？这些素数的 $(p, p)_2$是多少？
3. 找出$x^2 + 2y^2 = 5z^2$的所有坏位置。
:::
