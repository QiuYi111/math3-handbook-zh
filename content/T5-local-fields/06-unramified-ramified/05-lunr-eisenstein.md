---
title: 完全分歧扩张
---

由@cor:lunr-inertia-field可知，扩张的第二步$L/L_0$有$f = 1$。现在研究这种情况。

::: definition def:lunr-totally-ramified (完全分歧扩张)
具有离散赋值的完备域的有限扩张$L/K$称为**完全分歧扩张**，如果$f(L/K) = 1$。此时$e(L/K) = [L : K]$。
:::

::: lean def:lunr-totally-ramified
:::

在开头，六个有分歧的域都来自同一形式的多项式。

::: definition def:lunr-eisenstein (赋值域上的艾森斯坦多项式)
$K$上的**艾森斯坦多项式**是首一多项式
$$ g(x) = x^n + a_{n - 1}x^{n - 1} + \dots + a_1x + a_0 , \qquad v_K(a_i) \geq 1 \text{ for all } i , \quad v_K(a_0) = 1 . $$ {#eq:lunr-eisenstein}
:::

::: lean def:lunr-eisenstein
:::

对于$K = \mathbb{Q}_p$和整数$a_i$，这些是艾森斯坦准则（A4，@thm:irrt-eisenstein）中的首一多项式。在那里面，它们被用来证明一个多项式不可约。在这里，它们描述了一类完整的扩张。

艾森斯坦多项式的牛顿多边形只有一条边，从$(0, 1)$到$(n, 0)$，如@fig:lunr-eisenstein所示。它没有其他整点。

::: figure fig:lunr-eisenstein {fig=t5-lunr-eisenstein width=0.95}
左图： Eisenstein 多项式 $x^5 + 2x^3 + 4x + 2$ 在 $\mathbb{Q}_2$ 上的牛顿多边形。除端点外的所有点均位于斜率为 $-\frac15$ 的边之上。右图：根 $\Pi$ 的幂的赋值。元素 $1, \Pi, \dots, \Pi^4$ 填充了介于 $1$ 与 $\pi$ 之间的各级，因此它们构成整数环的一组基。
:::

::: theorem thm:lunr-eisenstein (完全分歧扩张) {lean="none: this library has only the irreducibility of an Eisenstein polynomial, not the extension and its ring of integers"}
设$K$为完备域，配备离散赋值，且$n \geq 1$。

1. 设$g(x)$是$K$上次数为$n$的艾森斯坦多项式，$\Pi \in \bar K$是其根，且$L = K(\Pi)$。则$g(x)$不可约，$L/K$是次数为$n$的完全分歧扩张，$\Pi$是$L$的一致化子，且$\mathcal{O}_L = \mathcal{O}_K[\Pi]$。
2. 设$L/K$是次数为$n$的完全分歧扩张，$\Pi$是$L$的任一致化子。则$L = K(\Pi)$且$\mathcal{O}_L = \mathcal{O}_K[\Pi]$，并且$\Pi$的最小多项式是次数为$n$的艾森斯坦多项式。
:::

::: proof
*第一部分.* 牛顿多边形有一条斜率为 $-\frac1n$的边，所以 $v(\Pi) = \frac1n$（@thm:lext-newton-polygon）。$L$的值群包含 $\frac1n$。因此
$$ n \leq e(L/K) \leq [L : K] \leq \deg g = n . $$
所以$g(x)$是$\Pi$的最小多项式，且$e(L/K) = n$。值群是$\frac1n\mathbb{Z}$，所以$\Pi$是一致化子。由@thm:lext-ef取$f = 1$和$w_1 = 1$，幂$1, \Pi, \dots, \Pi^{n - 1}$是$\mathcal{O}_L$在$\mathcal{O}_K$上的一组基。

*第二部分.* 我们有$e(L/K) = n$，所以$v(\Pi) = \frac1n$。再由@thm:lext-ef可知，幂$1, \dots, \Pi^{n - 1}$是$\mathcal{O}_L$在$\mathcal{O}_K$上的一组基，也是$L$在$K$上的一组基。所以$\Pi$的次数为$n$。设$g(x)$为其最小多项式。它的$n$个根都是$\Pi$的共轭，其赋值均为$\frac1n$。系数$a_{n - i}$除符号外是$i$个根乘积之和。所以当$i \geq 1$时，$v(a_{n - i}) \geq \frac in > 0$，且该赋值是整数或$\infty$。所有根的乘积是$\pm a_0$，所以$v(a_0) = 1$。
:::

结合上一节，这描述了所有剩余扩张可分的有限扩张。

::: corollary cor:lunr-structure (两步) {lean="none: the proof needs the largest unramified subfield, which Mathlib does not have"}
设$L/K$是有限扩张，且剩余扩张可分。则$L = K(a, \Pi)$，其中$a \in \mathcal{O}_L$生成$L_0 = K(a)$，其剩余类在$k$上生成$\ell$，$\Pi$是$L_0$上次数为$e(L/K)$的艾森斯坦多项式的根。我们有$\mathcal{O}_L = \mathcal{O}_K[a, \Pi]$。
:::

::: proof
域$L_0$就是@cor:lunr-inertia-field中的那个域，$a$如@thm:lunr-unramified所述。扩张$L/L_0$是次数为$e(L/K)$的完全分歧扩张，所以定理的第二部分适用。最后，$\mathcal{O}_L = \mathcal{O}_{L_0}[\Pi]$且$\mathcal{O}_{L_0} = \mathcal{O}_K[a]$。
:::

::: pitfall pit:lunr-eisenstein (是多项式是艾森斯坦的，而不是域)
多项式$x^2 - 3$不是$\mathbb{Q}_2$上的艾森斯坦多项式，但$\mathbb{Q}_2(\sqrt3)$是完全分歧扩张。根$\sqrt3$是单位，不是一致化子。一致化子$\sqrt3 - 1$的艾森斯坦多项式是$x^2 + 2x - 2$。平移并不总有用：$x^2 - 12$在$\mathbb{Q}_2$上的一个根的赋值是$1$。这里我们先除以$2$，然后再平移。
:::

::: example ex:lunr-uniformizer (如何寻找一致化子)
设$L = \mathbb{Q}_2(\sqrt2, \sqrt3)$。$2$、$3$和$6$的平方类是$5$的平方类，所以$L$不含无分歧二次扩张。因此$L$是次数为$4$的完全分歧扩张，其一致化子的赋值是$\frac14$。我们已知两个赋值为$\frac12$的元素：数$\sqrt2$和$\sqrt3 - 1$。它们的商是单位，
$$ w = \frac{\sqrt3 - 1}{\sqrt2} , \qquad w^2 = 2 - \sqrt3 , \qquad w^4 - 4w^2 + 1 = 0 . $$
剩余域是$\mathbb{F}_2$，所以$w \equiv 1$，且$\Pi = w - 1$的赋值为正。其多项式是
$$ (x + 1)^4 - 4(x + 1)^2 + 1 = x^4 + 4x^3 + 2x^2 - 4x - 2 . $$
这是一个艾森斯坦多项式。所以$v(\Pi) = \frac14$和$\mathcal{O}_L = \mathbb{Z}_2[\Pi] = \mathbb{Z}_2[w]$。这种方法是通用的：将两个具有相同赋值的元素相除，减去商类的一个代表，再查看其赋值。
:::

::: example ex:lunr-splitting ($x^3 - 2$的分裂域)
设$\alpha = \sqrt[3]2$和$\zeta = \zeta_3$。我们求得$M = \mathbb{Q}_p(\alpha, \zeta)$中三个素数的$e$和$f$。

*$p = 3$.* 这里$2$是单位，且$2^3 \equiv 2 \pmod 3$。所以我们取$\beta = \alpha - 2$。它是
$$ (x + 2)^3 - 2 = x^3 + 6x^2 + 12x + 6 , $$
一个艾森斯坦多项式的根。所以$v(\beta) = \frac13$，且$\mathbb{Q}_3(\alpha)$是次数为$3$的完全分歧扩张。数$\zeta - 1$是$(x + 1)^2 + (x + 1) + 1 = x^2 + 3x + 3$的根，所以$v(\zeta - 1) = \frac12$。于是$\frac{\zeta - 1}\beta$的赋值是$\frac16$。所以$e(M/\mathbb{Q}_3) \geq 6$，且$M$是次数为$6$的完全分歧扩张。这个元素是一致化子，其最小多项式是次数为$6$的艾森斯坦多项式。

*$p = 5$.* 我们有$3^3 = 27 \equiv 2 \pmod 5$，导数$3x^2$在$3$处是单位。所以$\mathbb{Q}_5$中恰有一个$2$的立方根。$5$模$3$的阶为$2$，所以$M = \mathbb{Q}_5(\zeta)$是次数为$2$的无分歧扩张。

*$p = 7$.* 模 $7$的立方是 $0, 1, -1$。所以 $x^3 - 2$在模 $7$下不可约，且 $M = \mathbb{Q}_7(\alpha)$是次数为 $3$的无分歧扩张，包含 $\zeta$，因为 $\mathbb{Q}_7$包含它。

对于$p = 2$，我们在@ex:lext-ef-six中得到了$e = 3$和$f = 2$。四组$(e, f)$都来自$\mathbb{Q}$上的同一个多项式。
:::

::: check chk:lunr-eisenstein
1. 哪些多项式$x^3 + 6x + 3$、$x^3 + 3x + 9$和$x^3 - 3x + 1$是关于$\mathbb{Q}_3$的艾森斯坦多项式？证明第三个多项式也产生一个完全分岐扩张。
2. 设$g(x)$是定义在$K$上的次数为$n$的艾森斯坦多项式。对于哪些有限扩张$M/K$，它仍是定义在$M$上的艾森斯坦多项式？
3. 设$\Pi$是$x^3 - 2x + 2$在$\mathbb{Q}_2$上的一个根。用基$1, \Pi, \Pi^2$表示$\frac2\Pi$。
:::
