---
title: 弗罗贝尼乌斯自同态
---

$\mathbb{F}_q$上的点很难通过计数来单独指出。一个更好的想法是将所有特征为$p$的有限域合并到一个域中，并在其中寻找$E(\mathbb{F}_q)$作为某个映射的不动点。

## 闭包上的点

固定$\mathbb{F}_q$的一个代数闭包$\overline{\mathbb{F}}_q$（@def:aclo-closure）。它也是$\mathbb{F}_p$的代数闭包。由@prop:aclo-fpbar知，对每个$n \ge 1$它恰好包含一个含$q^n$个元素的域，即方程$x^{q^n} - x$的根组成的集合。我们把它记作$\mathbb{F}_{q^n}$，当$m \mid n$时记作$\mathbb{F}_{q^m} \subseteq \mathbb{F}_{q^n}$。$\overline{\mathbb{F}}_q$的每个元素都属于某个$\mathbb{F}_{q^n}$。所以$E(\overline{\mathbb{F}}_q)$是有限群$E(\mathbb{F}_{q^n})$的并，它的每个点阶数都有限。

::: definition def:ecff-frobenius (弗罗贝尼乌斯自同态)
设$E$是定义在$\mathbb{F}_q$上的椭圆曲线。$E$的**弗罗贝尼乌斯自同态**是给定的映射$\varphi : E(\overline{\mathbb{F}}_q) \to E(\overline{\mathbb{F}}_q)$。
$$ \varphi(x, y) = (x^q, y^q) , \qquad \varphi(O) = O . $$
:::

当$q = p$时，该映射把每个坐标取为$p$次幂，这就是@def:ffld-frobenius的弗罗贝尼乌斯自同构$\operatorname{Fr}$。当$q = p^k$时，它在每个坐标上分别是$\operatorname{Fr}^k$。

::: proposition prop:ecff-frobenius-hom (弗罗贝尼乌斯是一个同态)
设$E$是定义在$\mathbb{F}_q$上的椭圆曲线。

（a）$\varphi$将$E(\overline{\mathbb{F}}_q)$映射到自身，且它是一个双射。

(b) $\varphi(P + Q) = \varphi(P) + \varphi(Q)$ 对所有点 $P$ 和 $Q$ 成立。

（c）对每一个$n \ge 1$，点$P$位于$E(\mathbb{F}_{q^n})$当且仅当$\varphi^n(P) = P$。因此$E(\mathbb{F}_{q^n})$是同态$\varphi^n - 1 : P \mapsto \varphi^n(P) - P$的核。
:::

::: proof
设$\sigma(a) = a^q$作用在$\overline{\mathbb{F}}_q$上。它是环同态，因为它是弗罗贝尼乌斯映射的幂（@prop:idom-frobenius-hom）；因为它定义在域上，所以它是单射。它把每个有限域$\mathbb{F}_{q^n}$映入自身，是单射，因而是满射。由于每个元素都在某个$\mathbb{F}_{q^n}$里，$\sigma$是$\overline{\mathbb{F}}_q$的自同构。由@prop:ffld-roots-xq知，对每个$a \in \mathbb{F}_q$都有$\sigma(a) = a$，所以$\sigma$固定$E$的系数$a_i$。

(a) 将$\sigma$应用于方程$y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6$。由于$\sigma$保持和与积，并且固定每个$a_i$，因此数对$(\sigma(x), \sigma(y))$满足相同的方程。所以$\varphi(P)$位于$E$上。逆映射同时将两个坐标应用$\sigma^{-1}$，因此$\varphi$是双射。

*（b）.* 由@prop:glaw-formulas可知，$P + Q$是通过$P$和$Q$的坐标利用系数在$\mathbb{F}_q$中的有理表达式计算得出的。选择$P = O$、$Q = -P$、$P = Q$中的情形或一般情形，取决于这些表达式之间的相等关系，例如$x_1 = x_2$或$y_1 + y_2 + a_1x_2 + a_3 = 0$。自同构$\sigma$保持所有这些相等关系，并且与所有系数被它固定的有理表达式可交换。因此，将$\sigma$作用于$P + Q$的坐标，即可得到$\varphi(P) + \varphi(Q)$的坐标。在具有$O$的情形中，由于$\varphi(O) = O$，该相等关系成立。

*（c）* 我们有$\varphi^n(x, y) = (x^{q^n}, y^{q^n})$。元素$a \in \overline{\mathbb{F}}_q$满足$a^{q^n} = a$当且仅当它是$x^{q^n} - x$的根，也就是说$a \in \mathbb{F}_{q^n}$。所以$\varphi^n(P) = P$当且仅当两个坐标都在$\mathbb{F}_{q^n}$中，且$\varphi^n(O) = O$。映射$\varphi^n - 1$是同态，因为它是两个到阿贝尔群的同态之差。
:::

所以$E(\mathbb{F}_q)$是$\varphi$的不动点集，而$\mathbb{F}_{q^2}$上的点就是被$\varphi^2$固定的点。考虑$\mathbb{F}_5$上的$y^2 = x^3 + x + 1$。直接计数$\mathbb{F}_{25}$上的点得到 27 个点。其中 9 个被$\varphi$固定，另外 18 个两两互换，因为$\varphi^2$在$E(\mathbb{F}_{25})$上是恒等映射（@fig:ecff-frobenius）。

::: figure fig:ecff-frobenius {fig=t4-ecff-frobenius width=0.85}
$\mathbb{F}_{25}$上$y^2 = x^3 + x + 1$的 27 个点，含$\mathbb{F}_{25} = \mathbb{F}_5(t)$和$t^2 = 2$。第一行：$E(\mathbb{F}_5)$的 9 个点，包括$O$，它们被$\varphi$固定。下方：其余 18 个点，分成 9 对，箭头表示$\varphi$把每对中的两点互换。
:::

## 迹

::: definition def:ecff-trace (弗罗贝尼乌斯迹)
设$E$是定义在$\mathbb{F}_q$上的椭圆曲线。$E$的**弗罗贝尼乌斯迹**是整数
$$ a = q + 1 - \#E(\mathbb{F}_q) . $$
对于素数$q = p$，我们也写作$a_p$。
:::

这个名字来自@lem:ecff-char-poly：$\varphi$满足$\varphi^2 - a\varphi + q = 0$。在$p \nmid n$的$E[n]$上（这是一个秩为 2 的自由$\mathbb{Z}/n$-模，@prop:ecff-degree(d)），$\varphi$由一个$2 \times 2$矩阵给出，在模$n$意义下其迹为$a$[@silverman2009，第V.2节]。曲线$y^2 = x^3 + x + 1$在$\mathbb{F}_5$上的弗罗贝尼乌斯迹$a_5 = 6 - 9 = -3$。

## 自同态

映射$\varphi$只是其中一员。本章中，$E$的*自同态*是一个同态$\psi : E(\overline{\mathbb{F}}_q) \to E(\overline{\mathbb{F}}_q)$，它的坐标由以$\overline{\mathbb{F}}_q$为系数的$x$和$y$的有理函数给出。例如$\varphi$、零映射，以及对$m \in \mathbb{Z}$的倍乘$[m] : P \mapsto mP$。@prop:glaw-formulas中的公式表明，自同态的相加与复合仍是自同态。所以自同态构成一个环，加法对值相加，乘法是复合。第9章研究这个环。我们记$m$为$[m]$，记$\psi\chi$为复合$\psi \circ \chi$。那么$\varphi^n - 1$是一个自同态，它的核就是$E(\mathbb{F}_{q^n})$。

::: check chk:ecff-frobenius
1. 证明对每一个整数$m$，$\varphi$与$[m]$可交换。
2. 映射$(x, y) \mapsto (x^2, y^2)$是否是$\mathbb{F}_5$上把$y^2 = x^3 + x + 1$映到自身的映射？
3. 曲线$y^2 = x^3 - x$在$\mathbb{F}_7$上有8个点。求其弗罗贝尼乌斯迹。
:::
