---
title: 实数的情形：用单个行列式处理
---

设$\alpha > 0$为一个实代数数，且满足$\alpha \neq 1$，设$\beta$为一个无理的实代数数。在本节中，$\alpha^\beta$是正数$e^{\beta\log\alpha}$。我们证明它是一个超越数。

假设$\gamma = \alpha^\beta$是代数数。设$T_0, T_1, S \geq 2$为整数，且满足$T_0T_1 = S^2$，并令$L = S^2$。我们取$L$个函数
$$ f_{ij}(x) = x^i\alpha^{jx} \qquad (0 \leq i < T_0, \ 0 \leq j < T_1) $$ {#eq:dgsc-functions}
以及$L$个点$\xi = s + t\beta$，其中$0 \leq s, t < S$。这些点互不相同。若$s + t\beta = s' + t'\beta$且$t \neq t'$，则$\beta = (s' - s)/(t - t')$是有理数。若$t = t'$，则$s = s'$。@fig:dgsc-points展示了这些点。所有值都是代数数：
$$ f_{ij}(s + t\beta) = (s + t\beta)^i\alpha^{js}\gamma^{jt} . $$ {#eq:dgsc-values}

::: figure fig:dgsc-points {fig=t8-dgsc-points width=0.9}
$16$点位于$s + t\sqrt2$处，具有$0 \leq s, t \leq 3$。每一行有一个$t$的值。在最下面的线上，所有点都聚集在一起，且没有两个点重合。
:::

设$\Delta$为$L \times L$阶矩阵的行列式，其元素为$f_{ij}(\xi)$。由$L$个函数在$L$个点处的取值构成的行列式称为**插值行列式**。该计划分为四个步骤。

1. 行列式$\Delta$是数域中的一个元素。
2. 并非零，因为这些函数的共同实数零点很少。
3. 它很小，因为它是一个解析函数在$1$处的值，该函数在$0$处有高阶零点。
4. 根据刘维尔不等式，它并非这么小。

这是洛朗的方法[@laurent1994]。较早的证明利用西格尔引理构造一个辅助函数。这里不需要这样的函数。

## 不为零

我们计数实零点时计入重数。若函数及其前$m - 1$阶导数都在$x$处为零，则称该函数在$x$处有至少$m$重的零点。

::: lemma lem:dgsc-real-zeros (很少有实数零点) {lean="none: Mathlib has Rolle's theorem but no count for exponential polynomials"}
设$w_1, \dots, w_k$为互不相同的实数，设$P_1, \dots, P_k$为非零实系数多项式，其中$k \geq 1$。设$D = \sum_j(1 + \deg P_j)$。则函数
$$ F(x) = P_1(x)e^{w_1x} + \dots + P_k(x)e^{w_kx} $$
至多有$D - 1$个实数零点（计重数）。
:::

::: proof
我们对 $D$ 进行归纳。若 $D = 1$，则 $F(x) = ce^{w_1x}$ 中有 $c \neq 0$，且不存在零点。设 $D \geq 2$。因子 $e^{-w_1x}$ 不改变零点及其重数。因此可假设 $w_1 = 0$，此时其他的 $w_j$ 都不是 $0$。我们有
$$ F'(x) = P_1'(x) + \sum_{j \geq 2}\bigl(P_j' + w_jP_j\bigr)(x)\,e^{w_jx} . $$
对于$j \geq 2$，多项式$P_j' + w_jP_j$的次数为$P_j$。若$\deg P_1 \geq 1$，则$P_1'$的次数减少一。若$P_1$为常数，则该项消失，且$k \geq 2$。在两种情况下，$F'$都是以$D - 1$代替$D$的同一类函数。因此，$F'$最多有$D - 2$个零点。

假设$F$有$D$个零（计重数）。则存在点$x_1 < \dots < x_r$和整数$m_i \geq 1$，其和为$D$，使得$F$在$x_i$处至少有$m_i$重零点。其导函数在$x_i$处至少有$m_i - 1$重零点。根据罗尔定理（@thm:rolle），它在每一个$r - 1$个区间内都有另一个零点。这给出了$\sum(m_i - 1) + (r - 1) = D - 1$个$F'$的零点，矛盾。
:::

在@fig:dgsc-real-zeros中，多项式是$1$和$-x^2$，因此$D = 1 + 3 = 4$，最多有三个实数零点。它们是$2$、$4$和$-0.76666\ldots$，所以这个界限被达到了。对于复数零点，并没有这样的界限：$e^x - 1$的零点是$2\pi ik$。这就是为什么本节的方法适用于实数$\alpha$和$\beta$。

::: figure fig:dgsc-real-zeros {fig=t8-dgsc-real-zeros width=0.9}
左：$F(x) = 2^x - x^2$及其三个零点。右：商式$1 - x^22^{-x}$具有相同的零点。其导数在每个间隔内有一个零点，位于$0$和$2/\log2 = 2.885\ldots$。
:::

::: lemma lem:dgsc-nonzero (行列式不为零) {lean="none: a step of the proof on paper"}
设$\alpha > 0$与$\alpha \neq 1$，设$L = T_0T_1$，且设$\xi_1, \dots, \xi_L$为互不相同的实数。则在这些点处，$L$个函数@eq:dgsc-functions的插值行列式不为零。
:::

::: proof
如果它为零，则各行线性相关。所以存在不全为零的实数$c_{ij}$，使得$F(x) = \sum c_{ij}x^i\alpha^{jx}$在所有$\xi_\mu$处为零。合并相同$j$的项，得到次数小于$T_0$的多项式乘以$e^{jx\log\alpha}$。数$j\log\alpha$互不相同，因为$\log\alpha \neq 0$。至多有$T_1$个多项式不为零。所以$D \leq T_0T_1 = L$，且$F$至多有$L - 1$个实零点。但它有$L$个零点。
:::

## 小的

::: lemma lem:dgsc-small (插值行列式很小) {lean="none: a step of the proof on paper; the maximum principle is in Mathlib"}
设$f_1, \dots, f_L$为整函数，设$\xi_1, \dots, \xi_L \in \mathbb{C}$，且设$R \geq \max_\mu\lvert\xi_\mu\rvert$。设$\Delta = \det\bigl(f_\nu(\xi_\mu)\bigr)$和$E \geq 1$。则
$$ \lvert\Delta\rvert \leq E^{-L(L-1)/2}\,L!\,\prod_{\nu=1}^L\max_{\lvert z\rvert \leq ER}\lvert f_\nu(z)\rvert . $$ {#eq:dgsc-small}
:::

::: proof
考虑单变量整函数$\Psi(z) = \det\bigl(f_\nu(z\xi_\mu)\bigr)$。则$\Psi(1) = \Delta$。

*在$0$处的零点。* 设$f_\nu(z) = \sum_na_{\nu n}z^n$。矩阵的第$\nu$行是$\sum_na_{\nu n}z^n(\xi_1^n, \dots, \xi_L^n)$。行列式对每一行都是线性的。所以在$\Psi$中$z^m$的系数是下列各数之和
$$ a_{1n_1}a_{2n_2} \cdots a_{Ln_L}\det\bigl(\xi_\mu^{n_\nu}\bigr) \qquad (n_1 + \dots + n_L = m) . $$
如果两个$n_\nu$相等，则这个行列式有两个行相等，因此其值为零。如果它们互不相等，则$m \geq 0 + 1 + \dots + (L-1) = L(L-1)/2$。所以$\Psi$在$0$处至少有$L(L-1)/2$阶零点，或者它处处为零。

*最大值原理。* 我们可以假设$\Psi \neq 0$。由@prop:cif-factor得$\Psi(z) = z^{L(L-1)/2}G(z)$，其中$G$是整函数。在圆盘$\lvert z\rvert \leq E$上，$\lvert G\rvert$的最大值在圆周上取得（@cor:cif-maximum-boundary）。所以
$$ \lvert\Delta\rvert = \lvert G(1)\rvert \leq \max_{\lvert z\rvert = E}\lvert G(z)\rvert = E^{-L(L-1)/2}\max_{\lvert z\rvert = E}\lvert\Psi(z)\rvert . $$
行列式$\Psi(z)$是$L!$个乘积之和，每个乘积包含每行一个因子（@thm:det-formula）。对于$\lvert z\rvert = E$，第$\nu$行的因子是函数$f_\nu$在绝对值不超过$ER$的某点上的取值。
:::

::: example ex:dgsc-four-points (四个函数和四个点)
设 $\alpha = 2$、$\beta = \sqrt2$ 和 $T_0 = T_1 = S = 2$。函数为 $1$、$x$、$2^x$、$x2^x$，点为 $0$、$1$、$\sqrt2$、$1 + \sqrt2$。行列式为 $\Delta = 0.21512\ldots$，它不为零，正如 @lem:dgsc-nonzero 所述。函数 $\Psi$ 在 $0$ 处的零点阶数至少为 $4 \cdot 3/2 = 6$。因此，若 $z$ 很小，则将 $z$ 减半应会使 $\Psi(z)$ 约等于 $2^6 = 64$。数值为
$$ \Psi(\tfrac12) = 1.40461\ldots \cdot 10^{-3}, \quad \Psi(\tfrac14) = 1.43146\ldots \cdot 10^{-5}, \quad \Psi(\tfrac18) = 1.81042\ldots \cdot 10^{-7} . $$
最后一个商是 $79.06\ldots$ 程序用区间计算 $\Delta$，因此其符号得以证明。
:::

## 大，以及矛盾

::: lemma lem:dgsc-large (关于行列式的利乌维尔不等式) {lean="none: a step of the proof on paper"}
设$K = \mathbb{Q}(\alpha, \beta, \gamma)$和$d = [K : \mathbb{Q}]$。设$b \geq 1$是一个整数，使得$b\alpha$、$b\beta$和$b\gamma$都是代数整数。设$H \geq 1$至少为$\operatorname{house}(\alpha)$、$\operatorname{house}(\gamma)$和$1 + \operatorname{house}(\beta)$中最大的一个。若$\Delta \neq 0$，则
$$ \frac{\log\lvert\Delta\rvert}{L} \geq -d(T_0 + 2T_1S)\log b - (d-1)\bigl(\log L + T_0\log(SH) + 2T_1S\log H\bigr) . $$ {#eq:dgsc-large}
:::

::: proof
@eq:dgsc-values是关于$\alpha$、$\beta$、$\gamma$的多项式，且系数为整数。其次数至多为$T_0 + 2T_1S$。因此，$b^{T_0 + 2T_1S}$乘以该表达式是一个代数整数，而$b^{L(T_0 + 2T_1S)}\Delta$也是一个代数整数。$K$的一个嵌入将该表达式映射到一个绝对值不超过$(SH)^{T_0}H^{2T_1S}$的数，因为$\lvert s + t\sigma(\beta)\rvert \leq SH$。行列式包含$L! \leq L^L$个$L$项的乘积。所以$\operatorname{house}(\Delta) \leq \bigl(L(SH)^{T_0}H^{2T_1S}\bigr)^L$。现在使用@lem:dgsc-liouville。
:::

::: proposition prop:dgsc-real-case (实数情况) {lean="none: not in Mathlib"}
设$\alpha > 0$和$\beta$是实代数数，其中$\alpha \neq 1$和$\beta$是无理数。那么正数$\alpha^\beta$是超越数。
:::

::: proof
假设$\gamma = \alpha^\beta$是代数数。取$E = e$和$R = S(1 + \lvert\beta\rvert)$。对$\lvert z\rvert \leq eR$，有$\lvert f_{ij}(z)\rvert \leq (eR)^{T_0}e^{T_1eR\lvert\log\alpha\rvert}$。由$L! \leq L^L$，@lem:dgsc-small给出
$$ \frac{\log\lvert\Delta\rvert}{L} \leq -\frac{L-1}{2} + \log L + T_0\log(eR) + eT_1R\lvert\log\alpha\rvert . $$ {#eq:dgsc-upper}
由@lem:dgsc-nonzero得$\Delta \neq 0$，所以@eq:dgsc-large也成立。现在选取整数$n \geq 2$
$$ S = n^2, \qquad T_0 = n^3, \qquad T_1 = n, \qquad L = n^4 . $$ {#eq:dgsc-choice}
则$T_0T_1 = S^2 = L$。数$T_0$和$T_1S$都等于$n^3$，并且$\log S = 2\log n$。把这两个界合起来得到
$$ \frac{n^4 - 1}{2} \leq Cn^3\log n $$
其中常数$C$只依赖于$\alpha$、$\beta$、$d$、$b$、$H$，而不依赖于$n$。当$n$充分大时，上式不成立。
:::

选择@eq:dgsc-choice是一种折中。收益是指数中多出的$L/2$；代价分别来自$x$的幂，为$T_0\log S$，以及来自指数，为$T_1S$。两项都必须小于$L = T_0T_1 = S^2$。因此$T_1$必须大于$\log S$，且小于$S$。

::: example ex:dgsc-large-n (多大才算大？)
设$\alpha = 2$和$\beta = \sqrt2$。假设$\gamma = 2^{\sqrt2}$是域$K$中的代数整数，其次数为$4$，且满足$\operatorname{house}(\gamma) \leq 3$。则$b = 1$和$H = 3$是允许的。表格中列出了$\frac1L\log\lvert\Delta\rvert$的两个界限。

| $n$ | $L$ | 下界 @eq:dgsc-large | 上界 @eq:dgsc-upper |
| --- | --- | --- | --- |
| $10$ | $10^4$ | $-2.3731 \cdot 10^4$ | $6.045 \cdot 10^3$ |
| $50$ | $6250000$ | $-4.1700 \cdot 10^6$ | $-1.3432 \cdot 10^6$ |
| $100$ | $10^8$ | $-3.7519 \cdot 10^7$ | $-3.4359 \cdot 10^7$ |
| $108$ | $136048896$ | $-4.7844 \cdot 10^7$ | $-4.8128 \cdot 10^7$ |
| $200$ | $1.6 \cdot 10^9$ | $-3.3342 \cdot 10^8$ | $-6.6379 \cdot 10^8$ |

在$n = 108$处，上界首次小于下界。所以这样的$\gamma$不存在。证明用了一个行数超过$10^8$的行列式，但我们没有真正计算它。
:::

::: check chk:dgsc-real
1. $D$在@lem:dgsc-real-zeros中对于$x^2 + (x + 1)3^x - 5^x$是什么？引理说明了什么？
2. 在@prop:dgsc-real-case的证明中，哪里用到了$\alpha$是实数？
3. 为什么取$T_0 = T_1 = S$不能得出矛盾？
:::
