---
title: 多个未知数
---

牛顿法也适用于方程组。导数变为矩阵，其行列式取代$f'(a)$。$z = (z_1, \dots, z_n) \in K^n$的范数是$\lVert z \rVert = \max \lvert z_i \rvert$。

::: theorem thm:lhen-several (多元Hensel引理) {lean="none: Mathlib has Hensel's lemma only for one unknown"}
设$K$完备，$F = (f_1, \dots, f_n)$是$\mathcal{O}[x_1, \dots, x_n]$中的多项式组。设$M(x)$是导数$\partial f_i/\partial x_j$构成的矩阵，并设$J(x) = \det M(x)$。取$a \in \mathcal{O}^n$，满足
$$ \lVert F(a) \rVert < \lvert J(a) \rvert^2 . $$ {#eq:lhen-several}
那么存在唯一的$\xi \in \mathcal{O}^n$，满足$F(\xi) = 0$和$\lVert \xi - a \rVert < \lvert J(a) \rvert$。它满足
$$ \lVert \xi - a \rVert \leq \frac{\lVert F(a) \rVert}{\lvert J(a) \rvert} , \qquad \lvert J(\xi) \rvert = \lvert J(a) \rvert . $$ {#eq:lhen-several-distance}
:::

::: proof
*思路。* 我们作牛顿步$h = -M(a)^{-1}F(a)$，证明$\lVert F \rVert$会变得很小，而$\lvert J \rvert$不变。然后取极限。

*两个估计。* 令$\delta = \lvert J(a) \rvert$，则$0 < \delta \leq 1$。对$x, h \in \mathcal{O}^n$，按$h$的幂展开，得
$$ F(x + h) = F(x) + M(x)h + R , \qquad \lVert R \rVert \leq \lVert h \rVert^2 , $$ {#eq:lhen-several-taylor}
因为$R$的系数在$\mathcal{O}$中，而且每一项关于$h$的次数至少是$2$。同样有$\lvert J(x + h) - J(x) \rvert \leq \lVert h \rVert$。设$M^*(x)$是伴随矩阵，所以$M^*(x)M(x) = J(x)I$。它的元素都在$\mathcal{O}$中。如果$J(x) \neq 0$，那么对每个$z \in K^n$，都有
$$ \lVert M(x)^{-1}z \rVert = \lVert J(x)^{-1}M^*(x)z \rVert \leq \lvert J(x) \rvert^{-1}\lVert z \rVert . $$ {#eq:lhen-several-inverse}

*一步。* 令$t = \lVert F(a) \rVert/\delta^2 < 1$，$h = -M(a)^{-1}F(a)$。由@eq:lhen-several-inverse得$\lVert h \rVert \leq t\delta < \delta$。所以$a' = a + h$属于$\mathcal{O}^n$，且$\lvert J(a') \rvert = \delta$。由@eq:lhen-several-taylor得$F(a') = R$，所以$\lVert F(a') \rVert \leq t^2\delta^2$。于是$a'$满足@eq:lhen-several，其中$\delta$不变，而用$t^2$或更小的值代替$t$。

*极限。* 重复这一步，得到序列$a_0 = a, a_1, a_2, \dots$，满足$\lVert a_{i + 1} - a_i \rVert \leq \delta t^{2^i}$和$\lVert F(a_i) \rVert \leq \delta^2t^{2^i}$。它按每个坐标都是柯西序列。它的极限$\xi \in \mathcal{O}^n$满足$F(\xi) = 0$和$\lVert \xi - a \rVert \leq \delta t = \lVert F(a) \rVert/\delta$。因为这个值小于$\delta$，所以有$\lvert J(\xi) \rvert = \delta$。

*唯一性。* 设$\xi$和$\xi + h$都是零点，且它们到$a$的距离都小于$\delta$。那么$\lVert h \rVert < \delta$和$\lvert J(\xi) \rvert = \delta$。由在$\xi$处的@eq:lhen-several-taylor得$M(\xi)h = -R$，再由@eq:lhen-several-inverse得
$$ \lVert h \rVert \leq \delta^{-1}\lVert R \rVert \leq \delta^{-1}\lVert h \rVert^2 . $$
若$h \neq 0$，则得$\delta \leq \lVert h \rVert$，矛盾。
:::

当$n = 1$时，这正是@prop:lhen-newton，只是那里的距离是精确已知的。对于多个未知数，我们只有距离的一个上界。如果$J(a)$是单位，那么条件说的是：$a$是模$\mathfrak{m}$的零点，且阵可逆，而这个零点恰好以一种方式提升。

## 模最大理想不互素的因数

因式分解$f = gh$是关于$g$和$h$的系数的方程组。它对应的是哪个行列式？

::: corollary cor:lhen-resultant (利用结式进行提升) {lean="none: the proof needs Hensel's lemma in several unknowns, which Mathlib does not have"}
设$K$为完备的，设$f, g_0, h_0 \in \mathcal{O}[x]$，其中$g_0$是首一多项式，且$\deg(f - g_0h_0) < \deg f$。假设
$$ \lVert f - g_0h_0 \rVert < \lvert \operatorname{Res}(g_0, h_0) \rvert^2 . $$ {#eq:lhen-resultant-condition}
那么存在$g, h \in \mathcal{O}[x]$，满足$f = gh$，其中$g$是首一的，次数与$g_0$相同，并且满足$\deg h = \deg h_0$和
$$ \lVert g - g_0 \rVert , \ \lVert h - h_0 \rVert \ \leq \ \frac{\lVert f - g_0h_0 \rVert}{\lvert \operatorname{Res}(g_0, h_0) \rvert} . $$ {#eq:lhen-resultant-distance}
:::

::: proof
设 $d = \deg f$ 和 $m = \deg g_0$。关于次数的假设说明 $\deg h_0 = d - m$ 成立，且 $h_0$ 的首项系数为 $f$。我们寻找 $g = g_0 + u$ 和 $h = h_0 + w$，满足 $\deg u < m$ 和 $\deg w < d - m$。则 $u$ 和 $w$ 的 $d$ 系数为未知量。在 $f - gh$ 中，$x^d$ 的系数恒为 $0$，其余的 $d$ 构成方程。

$gh$在点$u = w = 0$处关于$u$和$w$的线性部分是$(u, w) \mapsto g_0w + h_0u$。我们在次数小于$d$的多项式上计算其行列式。因为$g_0$是首一的，满足$j < d - m$的$g_0x^j$与满足$i < m$的$x^i$构成$\mathcal{O}$上的一组基。从通常的基$1, x, \dots, x^{d - 1}$变到这组基的行列式为$\pm1$。在这组基下，$w \mapsto g_0w$对应的部分是恒等映射。$u \mapsto h_0u$对应的部分，模去$g_0$的倍数后，就是$\mathcal{O}[x]/(g_0)$上乘以$h_0$的映射。因此由@eq:lhen-resultant，行列式为$\pm\operatorname{Res}(g_0, h_0)$。现在@thm:lhen-several给出结论。
:::

若$\operatorname{Res}(g_0, h_0)$是单位，就回到模约化后互素的情形。对于$g_0 = x - a$，设$h_0$是$f(x) = (x - a)h_0(x) + f(a)$中的商。则$\operatorname{Res}(g_0, h_0) = h_0(a) = f'(a)$，而@eq:lhen-resultant-condition正是牛顿法的条件。所以当$m = 1$时，推论给出了根在@prop:lhen-newton中的存在性。

::: example ex:lhen-cubic-second (两个隐藏的根)
我们完成@ex:lhen-cubic-first。因式$Q(x)$满足$Q(x) \equiv x(x + 2) \pmod 8$。取$g_0 = x$和$h_0 = x + 2$。则$\operatorname{Res}(x, x + 2) = 2$，且
$$ \lVert Q(x) - x(x + 2) \rVert \leq \tfrac18 < \tfrac14 = \lvert 2 \rvert_2^2 . $$
所以$Q(x) = (x - \alpha)(x - \beta)$，并有$\alpha, \beta \in \mathbb{Z}_2$。这两个因式到$x$和$x + 2$的距离都不超过$\frac18 : \frac12 = \frac14$，因此$\alpha \equiv 0$和$\beta \equiv 2 \pmod 4$。它们是模$256$的根$44$和$42$。

我们也可以直接从@eq:lhen-cubic-split出发。对于$g_0 = x$和$h_0 = (x - 1)(x + 2)$，结式为$h_0(0) = -2$，误差为$8$。对于$g_0 = x + 2$和$h_0 = x(x - 1)$，结式为$h_0(-2) = 6$。对于$g_0 = x - 1$和$h_0 = x(x + 2)$，结式为$h_0(1) = 3$。这三种情形下误差都足够小。
:::

::: example ex:lhen-double-factor (该条件排除了什么)
设$f(x) = x^2 - 5$在$\mathbb{Z}_5$上，且$g_0 = h_0 = x$。误差为$5$，结式为$0$，所以推论给不出结论。这是必然的，因为$f(x)$不可约。对于$f(x) = x^2 - 12$在$\mathbb{Z}_2$上，取$g_0 = x - 2$和$h_0 = x + 2$。误差为$8$，结式为$4$，且$\frac18$不小于$\frac1{16}$。确实，$12 = 4 \cdot 3$在$\mathbb{Q}_2$中不是平方数。对于$x^2 - 68$，误差为$64$，且$\frac1{64} < \frac1{16}$。所以$68 = 4 \cdot 17$是平方数。
:::

::: pitfall pit:lhen-more-unknowns (未知数比方程多)
@thm:lhen-several需要的方程个数与未知数个数相同。如果方程较少，先给其余未知数在$\mathcal{O}$中取值，再用导数矩阵中一个行列式足够大的方块部分。如果方程比未知数多，怎么选都没用。方程$x = 0$和$x = p^m$在模$p^m$下有公共零点，在$\mathbb{Z}_p$中却没有零点。
:::

::: check chk:lhen-several
1. 证明$x^2 + y^2 = 5$、$xy = 7$在$\mathbb{Z}_5^2$中有且仅有一个解，满足$x \equiv 1$和$y \equiv 2 \pmod 5$。
2. 计算 $\operatorname{Res}(x^2 + 2, x^2 + 3)$。它对 @ex:lhen-quartic说了什么？
3. 对于哪些$c \in \mathbb{Z}_2$，当@cor:lhen-resultant与$g_0 = x - 1$和$h_0 = x + 1$成立时，能说明$x^2 - 1 - c$在$\mathbb{Q}_2$上分裂？
:::
