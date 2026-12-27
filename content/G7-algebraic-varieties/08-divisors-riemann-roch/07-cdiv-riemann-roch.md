---
title: 黎曼-罗赫定理
---

## 定理

::: theorem thm:cdiv-riemann-roch (黎曼-罗赫定理) {lean="none: Mathlib has no Riemann-Roch theorem for curves, which needs the duality of repartitions that is not there either"}
设$C$为一个亏格为$g$的光滑射影曲线，设$K$为一个典范除子。对于$C$上的每一个除子$D$，
$$ l(D) - l(K - D) = \deg D + 1 - g . $$ {#eq:cdiv-riemann-roch}
:::

::: proof
由指数的定义，该断言是$i(D) = l(K - D)$。设$K = \operatorname{div}\omega$。由@prop:cdiv-dual，$\Omega$中的每个元素都是$f\omega$，其中$f \in k(C)$唯一。对于$f \ne 0$，我们有
$$ f\omega \in \Omega(D) \iff D \le \operatorname{div}(f\omega) = \operatorname{div} f + K \iff f \in L(K - D) . $$ {#eq:cdiv-serre-duality}
所以$f \mapsto f\omega$是到$L(K - D) \to \Omega(D)$的同构，且由@eq:cdiv-omega-dimension得$l(K - D) = \dim_k\Omega(D) = i(D)$。
:::

这是**曲线上的黎曼-罗赫定理**。数$i(D)$曾是极部条件的维数。现在它是同一条曲线上函数空间的维数。方程是对称的：如果把$D$换成$K - D$，两边的符号都改变。

::: corollary cor:cdiv-canonical-degree ($K$的次数，以及精确的界) {lean="none: Mathlib has no Riemann-Roch theorem for curves, so the degree of the canonical divisor has no statement there"}
1. $l(K) = g$ 和 $\deg K = 2g - 2$。
2. 如果 $\deg D \ge 2g - 1$，那么 $l(D) = \deg D + 1 - g$。
:::

::: proof
1. 对于$D = 0$，定理给出$1 - l(K) = 1 - g$。对于$D = K$，它给出$l(K) - 1 = \deg K + 1 - g$，所以$\deg K = 2g - 2$。
2. 这里 $\deg(K - D) < 0$，所以 $l(K - D) = 0$。
:::

界限$2g - 1$不能改进，因为$l(K) = g$大于$\deg K + 1 - g = g - 1$。次数分三个范围（@fig:cdiv-duality）。在中间的范围$0 \le \deg D \le 2g - 2$中，数$l(D)$可以只依赖于$D$，不必由它的次数决定。

::: figure fig:cdiv-duality {fig=g7-cdiv-duality width=0.95}
亏格$g = 4$的次数轴。映射$D \mapsto K - D$是关于$g - 1$的反射（原文如此）。它把满足$l(D) = 0$的区域$\deg D < 0$与满足$l(K - D) = 0$的区域$\deg D > 2g - 2$互换。
:::

::: lemma lem:cdiv-canonical-test (典范除子的判别法) {lean="none: Mathlib has no Riemann-Roch theorem for curves, so this test for canonical divisors has no statement there"}
若除子$D$满足$\deg D = 2g - 2$且$l(D) \ge g$，则它是典范除子。
:::

::: proof
由定理，$l(K - D) = l(D) - (2g - 2) - 1 + g \ge 1$。所以存在非零的$f$，满足$\operatorname{div} f + K - D \ge 0$。这个有效除子的次数为$0$，所以它是$0$，且$D = K + \operatorname{div} f$。若$K = \operatorname{div}\omega$，则$D = \operatorname{div}(f\omega)$。
:::

::: example ex:cdiv-hyperelliptic-canonical ($y^2 = h(x)$的典范类)
设$\operatorname{char} k \ne 2$，$\deg h = 2m + 1$仅有单根，且$m \ge 1$。其亏格为$m$。空间$L((2m - 2)O)$以$1, x, \dots, x^{m - 1}$为基，因为函数$y$具有更大的极点阶数$2m + 1$。因此其维数为$m$，且$K = (2m - 2)O$是典范除子。对于$m = 1$，有$K = 0$。对于$m \ge 2$，映射$\varphi_K = [1 : x : \dots : x^{m - 1}]$将$(x, y)$和$(x, -y)$映射到同一点。它不是嵌入。
:::

## 大次数除子给出的映射

::: proposition prop:cdiv-large-degree (基点与嵌入) {lean="none: Mathlib has no Riemann-Roch theorem and no maps phi_D of curves to projective space, so this statement is not there"}
设$D$是亏格为$g$的曲线上的一个除子。

1. 若$\deg D \ge 2g$，则$|D|$无基点。
2. 若$\deg D \ge 2g + 1$，则$\varphi_D$是从$C$到$\mathbb{P}^r$中一条光滑射影曲线上的同构，满足$r = \deg D - g$，其超平面截面的次数为$\deg D$。
:::

::: proof
1. $D$与$D - p$的次数至少为$2g - 1$。所以由@cor:cdiv-canonical-degree得$l(D - p) = l(D) - 1$。
2. $D - p - q$的次数至少为$2g - 1$。所以对所有$p$和$q$，$l(D - p - q) = l(D) - 2$成立，我们应用@prop:cdiv-embedding。此处$r = l(D) - 1 = \deg D - g$。
:::

所以每一条光滑射影曲线，若其亏格为$g$，则与某条次数为$2g + 1$、位于$\mathbb{P}^{g + 1}$中的曲线同构。当亏格为$0$时，它是$\mathbb{P}^1$中的一条直线。当亏格为$1$时，它是平面上的一条三次曲线。

::: corollary cor:cdiv-affine (去掉一个点，曲线就成为仿射的) {lean="none: Mathlib has no Riemann-Roch theorem and no affine varieties among quasi-projective ones, so this corollary has no statement there"}
设$p \in C$。则$C \setminus \{ p \}$是仿射簇。
:::

::: proof
设$n = 2g + 1$。除子$np$是$C \subseteq \mathbb{P}^r$在嵌入$\varphi_{np}$下的超平面截面，因为$np \in |np|$。所以$C \setminus \{ p \}$是某个超平面的补集的闭子集，而该补集为$\mathbb{A}^r$。
:::

## 亏格零与亏格一

::: proposition prop:cdiv-low-genus (低亏格曲线) {lean="none: Mathlib has no Riemann-Roch theorem for curves, so the curves of genus 0 and 1 have no statement there"}
设$C$是一条亏格为$g$的光滑射影曲线。

1. $g = 0$当且仅当$C \cong \mathbb{P}^1$。
2. 若$g = 1$，则$C$同构于一条光滑平面三次曲线，且$K = 0$是典范除子。
:::

::: proof
1. 这条曲线的亏格为$0$（@ex:cdiv-genus）。设$g = 0$和$p \in C$。则由@cor:cdiv-canonical-degree得$l(p) = 2$，因此存在非常数函数$f \in L(p)$。它有一个单极点，且由@cor:cdiv-one-pole得$C \cong \mathbb{P}^1$。
2. 除子$0$的次数为$2g - 2 = 0$，且$l(0) = 1 = g$成立。因此它是典范除子（@lem:cdiv-canonical-test）。设$D = 3p$，其中$p$是一个点。由于$3 = 2g + 1$，$\varphi_D$把$C$嵌入为一条光滑曲线$C' \subseteq \mathbb{P}^2$，它的直线截面次数为$3$。素理想$I(C')$不等于$0$，所以它包含一个不可约形式$F$。集合$V(F)$不可约，维数为$1$（@thm:vdim-hypersurface），并且包含$C'$。所以$C' = V(F)$。由@prop:tspc-smooth-form，$F$是一个光滑形式。它的直线截面次数为$\deg F$（@thm:bzt-bezout），所以$\deg F = 3$。
:::

亏格为$1$时，光滑三次曲线有无穷多个类。反过来，每条光滑平面三次曲线的亏格为$1$（@thm:cdiv-plane-genus）。在亏格为$1$且选定一个点$O$的曲线上，由$p \mapsto p - O$可知，点与次数为$0$的类相对应（@exr:cdiv-cubic-classes）。因此这些点构成一个群。

| 亏格 | $\deg K$ | 模型 |
| --- | --- | --- |
| $0$ | $-2$ | 直线 |
| $1$ | $0$ | 一条光滑平面三次曲线，由$3p$嵌入 |
| $2$ | $2$ | 一条次数为$5$、位于$\mathbb{P}^3$中的曲线，由$5p$嵌入 |
| $3$ | $4$ | 一条次数为$7$、位于$\mathbb{P}^4$中的曲线，由$7p$嵌入 |

表中的模型并不总是最简单的。下一节将说明，光滑平面四次曲线的亏格为$3$。亏格为$2$的曲线没有光滑的平面模型，但它有到直线的次数为$2$的映射（@exr:cdiv-genus-two）。

::: check chk:cdiv-riemann-roch
1. 设$C$的亏格为$3$，且$\deg D = 4$。$l(D)$可以取哪些值？对哪些$D$，它最大？
2. 设$C$的亏格为$2$，且$p \in C$。证明：$l(2p) = 2$当且仅当$2p$是典范除子。
3. 设$C$的亏格为$1$。求$l(D)$对$C$上所有除子$D$的取值。
:::
