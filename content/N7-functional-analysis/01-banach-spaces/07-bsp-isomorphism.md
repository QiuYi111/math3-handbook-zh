---
title: 同构
---

两个赋范空间何时相同？有两种自然的回答。经过线性的“重命名”后，这两个空间可以有相同的开集和相同的收敛序列；或者，它们连距离也相同。

::: definition def:bsp-isomorphism (赋范空间的同构)
**赋范空间的同构**是一个线性双射$T \colon X \to Y$，并带有常数$0 < a \le b$，使得
$$ a \lVert x \rVert \le \lVert T x \rVert \le b \lVert x \rVert \quad \text{for all } x \in X . $$
如果这样的$T$存在，则$X$与$Y$同构。如果$T$保持范数，即$\lVert T x \rVert = \lVert x \rVert$，则它是等距同构，并且这两个空间是等距的。
:::

::: lean def:bsp-isomorphism
:::

由@thm:nsp-bounded-continuous可知，右边的等式不等式说明$T$是连续的，左边的等式不等式说明$T^{-1}$是连续的，且$\lVert T^{-1} \rVert \le 1/a$。因此，同构是一个双向都连续的线性双射。在有限维空间中，任意两种范数都是等价的（@prop:nsp-norms-equivalent），所以任意两个$n$维赋范空间之间的任意线性双射都是同构（@cor:nsp-finite-dim）。同构保持完备性、可分性，以及具有Schauder基的性质。等距同构还保持单位球的形状，例如严格凸性。

## 空间$c$和$c_0$

::: proposition prop:bsp-c-c0 (收敛序列与零序列)
收敛序列构成的空间$c$与$c_0$同构，同构映射$T$满足$\lVert T \rVert \le 2$与$\lVert T^{-1} \rVert \le 2$。这两个空间不等距。
:::

::: proof
对于$x \in c$，记其极限为$L$，设$T x = (L, x_1 - L, x_2 - L, \ldots)$。它是线性的，且$T x \in c_0$。每一项的绝对值至多为$2 \lVert x \rVert_\infty$，因为$|L| \le \lVert x \rVert_\infty$。对于$y \in c_0$，序列$S y$的项为$(S y)_n = y_{n+1} + y_1$，它收敛于$y_1$，且$T S y = y$、$S T x = x$。此外$\lVert S y \rVert_\infty \le 2 \lVert y \rVert_\infty$。因此$T$是同构，且$T^{-1} = S$。

设$u$是凸集$K$中的一点。如果它不是$K$中两个不同点的中点，就称它是$K$的极点；第7.7节研究这些点。等距同构把单位球映到单位球，并保持中点，所以它把极点映到极点。点$\mathbf{1} = (1, 1, \ldots)$是$c$的单位球的极点。事实上，若$\mathbf{1} = \frac12 (y + z)$且$|y_n|, |z_n| \le 1$，则对每个$n$都有$y_n = z_n = 1$。$c_0$的单位球没有极点。对于其中的$x$，由于$x_n \to 0$，所以存在一个$N$使得$|x_N| < \frac12$。于是$x \pm \frac12 e_N$是该球中的两个不同点，且中点为$x$。
:::

::: lean prop:bsp-c-c0
:::

$T$背后的分解是$x = (x - L \mathbf{1}) + L \mathbf{1}$，它把$c$写成$c_0$加上过$\mathbf{1}$的直线，如@sec:bsp-quotient所示。然后$T$把沿$\mathbf{1}$方向的坐标放到零序列的前面。在$c$的基$\mathbf{1}, e_1, e_2, \ldots$中（@exr:bsp-basis-c），$T$列出了$x$的系数。

::: example ex:bsp-c-c0-attained (界可以达到)
设$x_n = 1 - \frac2n$，则$x = (-1, 0, \frac13, \frac12, \frac35, \ldots)$。它收敛于$L = 1$，且$\lVert x \rVert_\infty = 1$，在$n = 1$处取值。它的像的各项为$(T x)_{n+1} = x_n - 1 = -\frac2n$：
$$ T x = (1, -2, -1, -\tfrac23, -\tfrac12, -\tfrac25, \ldots) . $$
所以$\lVert T x \rVert_\infty = 2 = 2 \lVert x \rVert_\infty$，且$\lVert T \rVert = 2$，在$x$处取得。@fig:bsp-c-c0显示$x$与$T x$。对于逆映射，$y = (1, 1, 0, 0, \ldots) \in c_0$满足$T^{-1} y = (y_{n+1} + y_1)_n = (2, 1, 1, \ldots)$。所以$\lVert T^{-1} y \rVert_\infty = 2 = 2 \lVert y \rVert_\infty$，且$\lVert T^{-1} \rVert = 2$也能取得。
:::

::: figure fig:bsp-c-c0 {fig=n7-bsp-c-c0 width=0.95}
左图：收敛序列$x_n = 1 - 2/n$的前十二项，它们逐渐趋近位于极限$L = 1$处的虚线。右图：零序列$T x$的前十三项。它的第一项为$L$，第二项$x_1 - L = -2$给出$\lVert T x \rVert_\infty = 2 \lVert x \rVert_\infty$。
:::

## 巴拿赫的问题

巴拿赫在他的书中提问：哪些无限维可分巴拿赫空间彼此同构 [@banach1932]？数
$$ d(X, Y) = \inf \{ \lVert T \rVert \, \lVert T^{-1} \rVert : T \colon X \to Y \text{ an isomorphism} \} $$
衡量两个同构的空间离等距有多远。它现在称为巴拿赫-马祖尔距离。由@prop:bsp-c-c0，$d(c, c_0) \le 4$。@exr:bsp-c-c0-norms改变$T$的第一项，把这一数值降到$d(c, c_0) \le 3$，并证明对每个从$c$到$c_0$的同构$S$，都有$\lVert S \rVert \, \lVert S^{-1} \rVert > 1$。我们这里只提一下这个距离的名称。

::: check chk:bsp-isomorphism
1. 对序列$x$（其中$x_n = 1 + \frac1n$）计算$T x$，$T$如@prop:bsp-c-c0的证明中所述。
2. 证明$(1, 0, 0, \ldots)$不是$c$的单位球的极点。
3. 为什么巴拿赫空间绝不会与一个不完备的赋范空间同构？
:::
