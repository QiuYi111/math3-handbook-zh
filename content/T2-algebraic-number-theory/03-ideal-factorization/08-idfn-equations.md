---
title: 两个方程
---

我们回到@sec:idfn-opening中的方程。证明现在形式正确：分解理想，在其中取立方根，再问它属于哪一类。

::: proposition prop:idfn-two-equations (两个方程) {lean="none: the two Diophantine equations need the class groups of the quadratic fields for -5 and -26, which Mathlib does not compute"}
1. 方程$y^2 + 5 = x^3$没有整数解。
2. 设$x, y$是整数，且满足$y^2 + 26 = x^3$。那么对$\mathbb{Z}[\sqrt{-26}]$中以$x$为范数的理想$\mathfrak{a}$，有$(y + \sqrt{-26}) = \mathfrak{a}^3$，并且$\mathfrak{a}$属于$(1)$、$\mathfrak{q}$或$\mathfrak{q}'$中的一类的理想类。使$\mathfrak{a}$为主理想的解是$(35, 207)$和$(35, -207)$。当$(3, 1)$和$(3, -1)$时，理想$\mathfrak{a}$是$\mathfrak{q}$和$\mathfrak{q}'$。
:::

::: proof
设$d = 5$或$d = 26$，设$R = \mathbb{Z}[\sqrt{-d}]$，且设$y^2 + d = x^3$。令$\delta = y + \sqrt{-d}$和$\delta' = y - \sqrt{-d}$，因此$\delta\delta' = x^3$。

首先我们证明$(\delta)$和$(\delta')$互素。同时整除两者的素理想$\mathfrak{p}$包含$x$和$\delta - \delta' = 2\sqrt{-d}$。于是$\mathfrak{p}$中的素数$p$整除$x$，也整除$\operatorname{N}(2\sqrt{-d}) = 4d$。设$p = 2$。那么$8 \mid x^3$，所以$y^2 \equiv -d \pmod 4$。但$-5 \equiv 3$和$-26 \equiv 2 \pmod 4$都不是平方数。设$p$为奇素数。那么$p = 5$或$p = 13$，并且$p$整除$y^2 = x^3 - d$，所以$p^2$整除$x^3 - y^2 = d$。这与事实矛盾。

由@prop:idfn-product-power，$(\delta) = \mathfrak{a}^3$，其中$\mathfrak{a}$是$R$的理想。它的范数满足$(\operatorname{N}\mathfrak{a})^3 = \operatorname{N}(\delta) = x^3$，所以$\operatorname{N}\mathfrak{a} = x$。$\mathfrak{a}$的理想类满足$[\mathfrak{a}]^3 = 1$。

假设$\mathfrak{a} = (\varepsilon)$是主理想。那么$\delta = \pm\varepsilon^3$，因为$\pm 1$是$R$仅有的单位（@ex:nfld-quadratic-units）。由于$-1 = (-1)^3$，我们可以选取$\varepsilon = a + b\sqrt{-d}$，使得$\delta = \varepsilon^3$。$\sqrt{-d}$的系数给出
$$ b\,(3a^2 - db^2) = 1 , $$ {#eq:idfn-coefficient}
所以$b = \pm 1$和$3a^2 = d \pm 1$符号相同。

1. 当$d = 5$时，类群的阶为$2$（A7，@prop:dede-class-z-sqrt-5）。由@lem:idfn-power-principal，$\mathfrak{a}$是主理想。但$3a^2 = 6$和$3a^2 = 4$都没有整数解。所以不存在解$(x, y)$。
2. 当$d = 26$时，由@prop:idfn-class-26，$\mathfrak{a}$的类是$1$、$[\mathfrak{q}]$或$[\mathfrak{q}']$。若$\mathfrak{a}$是主理想，那么$3a^2 = 27$，且$b = 1$，要么$3a^2 = 25$，这是不可能的。所以$a = \pm 3$、$x = a^2 + 26 = 35$和$y = a^3 - 78a = \mp 207$。反过来，这两组数都满足方程，并且$\mathfrak{a}$是主理想$(\pm 3 + \sqrt{-26})$。最后的说法是$\mathfrak{q}^3 = (1 + \sqrt{-26})$及其共轭，只差单位$-1$。
:::

解$(3, 1)$之所以缺失，是因为它的理想$\mathfrak{q}$属于另一个理想类。对$-5$来说不存在这样的类，因为阶为$2$的群中没有阶为$3$的元素。

## 方法止步之处

是否存在更多满足$\mathfrak{a} \sim \mathfrak{q}$或$\mathfrak{a} \sim \mathfrak{q}'$的解？共轭把$y$变成$-y$，并交换这两个类。所以设$\mathfrak{a} \sim \mathfrak{q}$。由@lem:idfn-conjugate，$\mathfrak{a}\mathfrak{q}'$是主理想，生成元为$\gamma$。数$\gamma$在$\mathfrak{q}' = \mathbb{Z}3 + \mathbb{Z}\beta'$中，所以$\gamma = 3s + t\beta'$，其中$s, t$是整数。由
$$ (\gamma)^3 = \mathfrak{a}^3\mathfrak{q}'^3 = (y + \sqrt{-26})(\beta') $$
必要时改变$\gamma$的符号，可得$\gamma^3 = (y + \sqrt{-26})\beta'$。我们将$\gamma^3$展开并除以$\beta'$：
$$ \frac{\gamma^3}{\beta'} = (s^3 + 27s^2t + 9st^2 - 25t^3) + (s^3 - 9st^2 - 2t^3)\sqrt{-26} . $$
所以，这类中的解对应于以下方程的整数解
$$ s^3 - 9st^2 - 2t^3 = 1 , $$ {#eq:idfn-thue}
其中 $x = \operatorname{N}(\gamma)/3 = 3s^2 + 2st + 9t^2$。数对 $(s, t) = (1, 0)$ 给出 $(x, y) = (3, 1)$。

@eq:idfn-thue是三次域中的一个方程。多项式 $x^3 - 9x - 2$ 的常数项的因数 $\pm 1, \pm 2$ 中没有它的根，所以它不可约。设 $\theta$ 是一个根，如 @eq:idfn-theta 所示。$s - t\sigma(\theta)$ 在 $\mathbb{Q}(\theta)$ 的三个嵌入 $\sigma$ 下的乘积为 $s^3 - 9st^2 - 2t^3$。所以，@eq:idfn-thue 要求范数为 $1$、形如 $s - t\theta$ 的单位。第七章刻画了这种域的所有单位，但单位有无穷多个；要找出不含 $\theta^2$ 项的单位，需要超出本书的方法。

::: remark rem:idfn-all-solutions (完整解答)
方程 $y^2 + 26 = x^3$ 除 $(3, \pm 1)$ 和 $(35, \pm 207)$ 外没有别的整数解。我们不给证明。Gebel、Pethő 和 Zimmer 用椭圆曲线理论求出了所有满足 $0 < \lvert k \rvert \leq 10000$ 的 $k$ 对应的方程 $y^2 = x^3 + k$ 的全部整数解 [@gebelpethozimmer1998]。
:::

第一章的问题就此解决。第一个证明找出了理想有生成元的平方数，另一种情形则由类群给出解释。在 @exr:idfn-minus-13 中，同样的证明完全解决了 $y^2 + 13 = x^3$，因为类群的阶为 $2$。第六章一次性处理所有这类方程 $y^2 + d = x^3$。

::: check chk:idfn-equations
1. @prop:idfn-two-equations的证明在哪里用到 $y^2 + d$ 是立方而不是平方？
2. 为什么对 $d = 7$ 来说，互素这一步不成立？方程 $y^2 + 7 = x^3$ 有解 $(2, 1)$。
3. 设 $(x, y) = (35, 207)$。按 $\varepsilon^3 = 207 + \sqrt{-26}$ 求 $\varepsilon$，并检验它的范数。
:::
