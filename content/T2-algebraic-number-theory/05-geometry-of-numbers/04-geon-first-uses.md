---
title: 首次应用
---

在回到数域之前，我们先在$\mathbb{Z}$上用三个问题检验这个定理。每个问题中我们都选取一个格和一个凸集，并比较两个体积。

## 平方和

T1 用其他方法证明了以下定理（T1、@thm:sqs-two-squares-prime和@thm:sqs-four-squares）。在这里，相同的步骤同时证明了这两个定理。

::: proposition prop:geon-squares (两平方和与四平方和)
1. 每个满足$p \equiv 1 \pmod 4$的素数都是两个平方数之和。
2. 每一个非负整数都可以表示为四个平方数的和。
:::

::: proof
1. 存在一个整数$u$满足$u^2 \equiv -1 \pmod p$。设$\Lambda$是由满足$y \equiv ux \pmod p$的$(x, y) \in \mathbb{Z}^2$构成的格。它的共体积为$p$（@ex:geon-congruence）。开圆盘$x^2 + y^2 < 2p$是凸的，并且关于原点对称，面积为$2\pi p > 4p$。因此它包含$\Lambda$中的一个点$(x, y) \neq 0$。我们有$x^2 + y^2 \equiv x^2(1 + u^2) \equiv 0 \pmod p$和$0 < x^2 + y^2 < 2p$。所以$x^2 + y^2 = p$。
2. 由欧拉恒等式（T1，@prop:sqs-euler-identity）可知，四个平方数之和的乘积仍为四个平方数之和，且$0$与$1$均为此类形式。因此，只需研究一个素数$p$。存在整数$r$和$s$，使得
$$ r^2 + s^2 + 1 \equiv 0 \pmod p . $$
对于$p = 2$，取$r = 1$和$s = 0$。对于奇素数$p$，模$p$的$\frac{p+1}{2}$个平方数与$-1 - s^2$的$\frac{p+1}{2}$个剩余类合计为$p + 1$个类，因此有一个类同时属于这两个集合。令
$$ \Lambda = \{ (x, y, z, w) \in \mathbb{Z}^4 : z \equiv rx + sy, \; w \equiv sx - ry \pmod p \} . $$
它是一个满同态$\mathbb{Z}^4 \to (\mathbb{Z}/p\mathbb{Z})^2$的核。因此由@prop:geon-index可知，它是格，共体积为$p^2$。对于其中的点
$$ z^2 + w^2 \equiv (rx + sy)^2 + (sx - ry)^2 = (r^2 + s^2)(x^2 + y^2) \equiv -(x^2 + y^2) \pmod p , $$
所以$p$整除$x^2 + y^2 + z^2 + w^2$。半径为$R$的$\mathbb{R}^4$中的球的体积为$\frac{\pi^2}{2}R^4$（N2，@thm:volume-ball）。对于$R^2 = 2p$的开球，其体积为$2\pi^2p^2 = 19.7\ldots p^2$，大于$2^4\operatorname{covol}(\Lambda) = 16p^2$。因此该球内存在$\Lambda$中一个不同于$0$的点。该点的四个平方和是$p$的倍数，介于$0$和$2p$之间，所以它是$p$。
:::

::: lean prop:geon-squares
:::

::: example ex:geon-seven ($p = 7$的四平方格)
取$r = 2$和$s = 3$，因为$4 + 9 + 1 = 14$。晶格由$z \equiv 2x + 3y$和$w \equiv 3x - 2y \pmod 7$给出，其共体积为$49$。半径为$R^2 = 14$的球体体积为$98\pi^2 = 967.2\ldots$，且$16 \cdot 49 = 784$。对于$x = y = 1$，得到$z \equiv 5 \equiv -2$和$w \equiv 1$。点$(1, 1, -2, 1)$给出$7 = 1 + 1 + 4 + 1$。
:::

在二维情况下，体积比是 $\frac{\pi}{2} = 1.57\ldots$，在四维情况下是 $\frac{\pi^2}{8} = 1.23\ldots$。因此两个证明都成立，但第二个证明空间很有限。

## 线性形式

::: proposition prop:geon-linear-forms (闵可夫斯基关于线性形式的定理) {lean="none: the theorem of Minkowski on linear forms needs the volume of a box under a linear map and a compactness argument, which Mathlib does not package"}
设$L_i(x) = \sum_j a_{ij}x_j$（$i = 1, \dots, n$）为实系数线性形式，且$D = \det(a_{ij}) \neq 0$。设$c_1, \dots, c_n$为正数，满足$c_1c_2 \cdots c_n \geq \lvert D \rvert$。则存在$x \in \mathbb{Z}^n$，$x \neq 0$，使得
$$ \lvert L_1(x) \rvert \leq c_1, \qquad \lvert L_i(x) \rvert < c_i \quad (i = 2, \dots, n) . $$
:::

这就是**闵可夫斯基关于线性形式的定理**。所有满足$x \in \mathbb{R}^n$且对一切$i$有$\lvert L_i(x) \rvert \leq c_i$的点构成的集合是一个平行六面体，体积为$2^nc_1 \cdots c_n/\lvert D \rvert \geq 2^n$。因此，若@cor:geon-compact，则得到除一处外处处取$\leq$的结论。要使除一处外处处为严格不等式，还需一步，即@exr:geon-linear-forms。不可能处处都是严格不等式，$L_i(x) = x_i$且$c_i = 1$的形式即说明了这一点。

狄利克雷逼近定理（T1, @prop:cfr-dirichlet）可立即得出。T1 用鸽巢原理或连分数对一个数证明了该定理，本节的方法则同时处理多个数。

::: corollary cor:geon-dirichlet (多个数的狄利克雷定理) {lean="none: the proof uses the theorem of Minkowski on linear forms, which Mathlib does not have"}
设$x_1, \dots, x_m$为实数，$N \geq 1$为整数。则存在整数$q, p_1, \dots, p_m$，使得$1 \leq q \leq N^m$，且对一切$i$有$\lvert qx_i - p_i \rvert < \frac1N$。
:::

::: proof
取$q, p_1, \dots, p_m$中变量的$m + 1$个线性形式$L_1 = q$和$L_{i+1} = qx_i - p_i$。它们的矩阵是三角矩阵，对角线为$1, -1, \dots, -1$，所以$\lvert D \rvert = 1$。令$c_1 = N^m$，$c_2 = \dots = c_{m+1} = \frac1N$。乘积为$1$，且@prop:geon-linear-forms给出不全为$0$的整数，满足$\lvert q \rvert \leq N^m$和$\lvert qx_i - p_i \rvert < \frac1N$。若$q = 0$，则$\lvert p_i \rvert < \frac1N \leq 1$，于是所有$p_i = 0$，矛盾。若$q < 0$，则把所有符号变号。
:::

对于$x_1 = \sqrt2$、$x_2 = \sqrt3$和$N = 10$，推论给出了一些$q \leq 100$，其误差均小于$0.1$。这样的$q$中最小的是$41$。这里$41\sqrt2 = 57.98\ldots$和$41\sqrt3 = 71.01\ldots$，因此分数$\frac{58}{41}$和$\frac{71}{41}$接近$\sqrt2$和$\sqrt3$，且具有同一个公分母。

::: check chk:geon-first-uses
1. 写出$13$的两个平方数之和的表示，并取格$y \equiv 5x \pmod{13}$。
2. 为什么@prop:geon-squares的第一部分证明对$p \equiv 3 \pmod 4$不成立？
3. 在@cor:geon-dirichlet中取$m = 1$，$x_1 = \sqrt2$和$N = 5$。求$q$和$p_1$。
:::
