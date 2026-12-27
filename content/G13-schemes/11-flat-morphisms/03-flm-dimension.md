---
title: 维数
---

## 某点的计数

平面的吹胀有一个纤维过大。本节的定理把“过大”变成了一个数。

::: theorem thm:flm-dimension (平坦族中的维数) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to S$是局部诺特方案之间的平坦态射，$x \in X$和$s = f(x)$。则
$$ \dim\mathcal{O}_{X,x} = \dim\mathcal{O}_{S,s} + \dim\mathcal{O}_{X_s,x} . $$ {#eq:flm-dimension}
:::

::: proof
纤维$X_s$在$x$处的局部环是$\mathcal{O}_{X,x} \otimes_{\mathcal{O}_{S,s}} \kappa(s) = \mathcal{O}_{X,x}/\mathfrak{m}_s\mathcal{O}_{X,x}$（@eq:fpr-fibre及一次局部化）。同态$\mathcal{O}_{S,s} \to \mathcal{O}_{X,x}$是诺特局部环之间的平坦局部同态。因此该论断就是@eq:flt-dimension。
:::

这三个数是$x$和$s$处局部环的维数，而非整体维数。在$xy = t$和闭点$x = (0, 0)$处，它们是$2 = 1 + 1$。在直线$y = 0$的泛点处，它们是$1 = 1 + 0$，因为该点是$t = 0$上方纤维的某个分量的泛点。

::: example ex:flm-blow-up (平面的吹胀并不平坦)
设$\beta : X \to \mathbb{A}^2_k$是在$o$处的吹胀，它有两个坐标图@ex:mph-blow-up，并设$E = \beta^{-1}(o) \cong \mathbb{P}^1_k$。我们对点$x \in E$（@fig:flm-dimension）计算等式@eq:flm-dimension的两边。

基点始终是$o$，且$\dim\mathcal{O}_{\mathbb{A}^2,o} = 2$。设$x$是$E$的闭点。则$x$是坐标图$\mathbb{A}^2_k$中的闭点，所以$\dim\mathcal{O}_{X,x} = 2$（@prop:mph-dimension）。该纤维是$E$，且$\dim\mathcal{O}_{E,x} = 1$。但$2 \neq 2 + 1$。现在设$x$是$E$的泛点。在某个坐标图里，$E$是平面中的一条直线，所以$\dim\mathcal{O}_{X,x} = 1$。$E$的局部环是域，且$1 \neq 2 + 0$。因此$\beta$在$E$的任何一点都不平坦。在$E$之外，它是同构，因而在那里平坦。
:::

::: figure fig:flm-dimension {fig=g13-flm-dimension width=0.95}
左图：平面上的吹胀，原点上方的纤维为$E$。右图：$E$的一个闭点处的计数。源对应的列，其高度为$2$。平坦态射需要基与纤维之和$2 + 1$。
:::

对任意局部诺特方案之间的态射，@eq:flm-dimension的左边至多等于右边（@prop:kpit-fibre-dimension）。所以纤维可以过大，但绝不会过小。

## 纤维维数相同

对于域上的方案，我们可以从陈述中去掉局部环。回想一下，$\dim_x X$是经过$x$的分量的最大维数（@eq:mph-local-dimension）。

::: corollary cor:flm-equal-dimension (所有纤维的维数相同) {lean="none: the proof is long and is left to a later pass"}
设$X$和$S$是域$k$上有限型的不可约方案，设$f : X \to S$是$k$上的平坦态射。则
$$ \dim_x X_{f(x)} = \dim X - \dim S \quad\text{for all } x \in X . $$ {#eq:flm-equal-dimension}
所以每个非空纤维的每个分量，维数都是$\dim X - \dim S$。
:::

::: proof
设$s = f(x)$。把@eq:mph-dimension-at-point用于$k$上的$X$、用于$k$上的、$S$以及用于$\kappa(s)$上的$X_s$，我们得到
$$ \begin{aligned} \dim X &= \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x), \\ \dim S &= \dim\mathcal{O}_{S,s} + \operatorname{trdeg}_k\kappa(s), \\ \dim_x X_s &= \dim\mathcal{O}_{X_s,x} + \operatorname{trdeg}_{\kappa(s)}\kappa(x) . \end{aligned} $$
用第一行减去第二行。由@thm:flm-dimension，局部维数之差为$\dim\mathcal{O}_{X_s,x}$。超越次数之差为$\operatorname{trdeg}_{\kappa(s)}\kappa(x)$，因为它们在塔式中相加。于是得到第三行。对于最后一条结论，取$x$为纤维某个分量的泛点。
:::

与@thm:mph-fibre-dimension比较。在那里，$f$可以是任何像稠密的态射，维数$\dim X - \dim S$只是一个下界，并且在一个开集上取等。平坦性则在处处取等。

逆命题不成立。节点的正规化，其纤维维数为$0 = 1 - 1$，但它不平坦（@exr:flm-node）。如果基是正则的，且源不太差，那么逆命题成立。这就是@exr:flm-miracle，它涵盖了光滑簇之间的所有态射。

::: check chk:flm-dimension
1. 计算$\mathbb{A}^1_{\mathbb{Z}} \to \operatorname{Spec}\mathbb{Z}$在$(5, x^2 + 2)$点及$(x)$点处的三个数@eq:flm-dimension。
2. 设$S$为平面，$i : \operatorname{Spec} k \to S$为原点的闭浸入。哪些数违反了该定理？
3. $\mathbb{A}^3_k \to \mathbb{A}^2_k$，$(x, y, z) \mapsto (1 + xy, x + z + xyz)$，哪个纤维是空的？其余纤维在$k$中坐标为闭点的上方，维数是多少？$\mathbb{A}^3_k \to \mathbb{A}^2_k$在$k$上的平坦态射，能有一个维数为$2$的纤维吗？
4. @cor:flm-equal-dimension的证明中，哪里用到了$X$不可约？给出一个在直线上的平坦族，其纤维含有不同维数的分量。
:::
