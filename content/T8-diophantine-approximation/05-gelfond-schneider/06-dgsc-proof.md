---
title: 格尔丰德证明的结尾
---

继续使用@sec:dgsc-gelfond中的数据。对每个$k$，有函数$R$、阶$r \geq n$和点$l_0$。$R$在所有点$1, \dots, m$处的低于$r$阶的所有导数都为零，且$\rho = \lambda^{-r}R^{(r)}(l_0)$是$K$中的非零元素。我们对$\lvert\rho\rvert$作两次估计。

所有常数$C_3, C_4, \dots$都至少为$1$。它们可以依赖于$\alpha$、$\beta$、$\lambda$、$\gamma$和$K$，等等，也可以依赖于$m$、$c$和$H$。它们不依赖于$k$，因此也不依赖于$n$、$q$或$r$。我们经常用到
$$ n \leq r, \qquad q \leq n \leq r, \qquad q^2 = 2mn \leq 2mr . $$ {#eq:dgsc-sizes-of-q}

## 下界

::: lemma lem:dgsc-lower (导数并不太小) {lean="none: a step of the proof on paper"}
存在一个常数$C_4$，满足$\lvert\rho\rvert \geq C_4^{-r}r^{-(d-1)r}$。
:::

::: proof
数$c^{r + 2mq}\rho$是一个代数整数，且$r + 2mq \leq (1 + 2m)r$。因此$\operatorname{den}(\rho) \leq c^{(1+2m)r}$。和@eq:dgsc-derivatives有$q^2$项。由@prop:dgsc-auxiliary
$$ \operatorname{house}(\rho) \leq q^2 \cdot C_2^nn^{n/2} \cdot (qH)^r \cdot H^{2mq} \leq 2mr \cdot C_2^rr^{r/2} \cdot (2mr)^{r/2}H^r \cdot H^{2mr} \leq C_3^rr^r . $$
一个因子$r^{r/2}$来自系数$\eta_{ab}$，另一个来自幂$(a + b\beta)^r$。刘维尔不等式（@lem:dgsc-liouville）给出
$$ \lvert\rho\rvert \geq \operatorname{den}(\rho)^{-d}\operatorname{house}(\rho)^{-(d-1)} \geq c^{-(1+2m)dr}C_3^{-(d-1)r}r^{-(d-1)r} . $$
:::

## 上界

::: lemma lem:dgsc-upper (导数很小) {lean="none: a step of the proof on paper"}
存在一个常数$C_6$，满足$\lvert\rho\rvert \leq C_6^rr^{(3-m)r/2}$。
:::

::: proof
函数$R$在$1, \dots, m$的每一点处至少有$r$阶零点。因此由@prop:cif-factor可知，存在一个整函数$G$，满足$R(z) = G(z)\prod_{l=1}^m(z - l)^r$。函数
$$ T(z) = \frac{R(z)}{(z - l_0)^r}\prod_{l \neq l_0}\Bigl(\frac{l_0 - l}{z - l}\Bigr)^r $$
也是整函数，因为它是一个常数乘以$G$。该乘积在$1$处为$z = l_0$。$R$在$l_0$处的泰勒级数从次数为$r$的项开始，因此$T(l_0) = R^{(r)}(l_0)/r!$。

设$t = m(1 + r/q)$。圆$\lvert z\rvert = t$包含点$1, \dots, m$（@fig:dgsc-circles）。由柯西积分公式（@thm:cif-integral-formula）
$$ \frac{R^{(r)}(l_0)}{r!} = \frac{1}{2\pi i}\oint_{\lvert z\rvert = t}\frac{R(z)}{(z - l_0)^{r+1}}\prod_{l \neq l_0}\Bigl(\frac{l_0 - l}{z - l}\Bigr)^r\,dz . $$ {#eq:dgsc-cauchy}

*分母。* 在圆上，对每个$\lvert z - l\rvert \geq t - m = mr/q$，以及$l$，有$\lvert l_0 - l\rvert \leq m$。因此，每个$m - 1$的商的绝对值最多为$q/r$。

*函数。* 在圆$\lvert(a + b\beta)\lambda z\rvert \leq q(1 + \lvert\beta\rvert)\lvert\lambda\rvert t$上，并且$qt = m(q + r) \leq 2mr$。所以
$$ \lvert R(z)\rvert \leq q^2 \cdot C_2^nn^{n/2} \cdot e^{2m(1 + \lvert\beta\rvert)\lvert\lambda\rvert r} \leq C_5^rr^{r/2} . $$

*合在一起。* 圆的长度是$2\pi t$。因此
$$ \frac{\lvert R^{(r)}(l_0)\rvert}{r!} \leq t \cdot C_5^rr^{r/2} \cdot \Bigl(\frac{q}{mr}\Bigr)^{r+1}\Bigl(\frac qr\Bigr)^{(m-1)r} \leq 2C_5^rr^{r/2}\Bigl(\frac qr\Bigr)^{mr} , $$
因为$t \cdot \frac{q}{mr} = \frac{q + r}{r} \leq 2$且$m \geq 1$。由@eq:dgsc-sizes-of-q得$q/r \leq (2m)^{1/2}r^{-1/2}$。取$r! \leq r^r$和$\rho = \lambda^{-r}R^{(r)}(l_0)$，得到
$$ \lvert\rho\rvert \leq \lvert\lambda\rvert^{-r} \cdot r^r \cdot 2C_5^rr^{r/2} \cdot (2m)^{mr/2}r^{-mr/2} \leq C_6^rr^{r + r/2 - mr/2} . $$
:::

::: figure fig:dgsc-circles {fig=t8-dgsc-circles width=0.75}
情形$m = 4$、$q = 8$、$r = 8$。该函数在$1, 2, 3, 4$处至少有$r$阶零点。积分圆的半径为$m(1 + r/q) = 8$。它到这些零点的距离至少为$mr/q = 4$。
:::

## 矛盾

::: proof (@thm:dgsc-main的证明)
由@prop:dgsc-logarithms，只需证明本节中的数$\alpha$、$\beta$、$\gamma$不存在。取$m = 2d + 2$，上界的指数为$(3 - m)/2 = \frac12 - d$。这两个引理合起来一行就得到
$$ C_4^{-r}r^{-(d-1)r} \leq \lvert\rho\rvert \leq C_6^rr^{-(d-\frac12)r}, \qquad\text{so}\qquad r^{r/2} \leq (C_4C_6)^r . $$ {#eq:dgsc-balance}
因此$r \leq (C_4C_6)^2$。但$r \geq n = 2mk^2$，而$k$是任意的，且$C_4$和$C_6$不依赖于$k$。当$k$充分大时，这就产生矛盾。
:::

$r$的幂次起决定作用，常数无关紧要（@fig:dgsc-sizes）。下面的说明中，每一行给出一个形如$r^{er}$的因子及其指数$e$。

| 来源 | 指数$e$ | 界 |
| --- | --- | --- |
| 系数$\eta_{ab}$ | $\frac12$ | 两者都有 |
| 房子里的幂 $(a + b\beta)^r$ | $\frac12$ | 较低 |
| 阶乘 $r!$ | $1$ | 上界 |
| $m$个$r$阶零点 | $-\frac m2$ | 上界 |

这栋房子的指数是$\frac12 + \frac12 = 1$，利奥维尔不等式再乘以$-(d-1)$。上界（的）指数是$\frac12 + 1 - \frac m2$。要得到矛盾，需$\frac32 - \frac m2 < -(d-1)$，即$m > 2d + 1$。因此，$m = 2d + 2$是使这一论证成立的最少点数。当$m = 2d + 1$时，$r$的幂相等，就要由常数来决定。

::: figure fig:dgsc-sizes {fig=t8-dgsc-sizes width=0.8}
@eq:dgsc-balance在情形$d = 2$下关于$\frac1r\log_{10}\lvert\rho\rvert$的两个界，并以$C_4 = C_6 = 10$作为示例数值。斜率分别为$-(d-1)$和$-(d - \frac12)$。在$r = 10^4$的右侧，没有数$\rho$能同时满足两个界。
:::

每个假设在证明中都有其作用。数$\beta$必须是代数数，这样$(a + b\beta)^r$才属于一个数域。它必须是无理数，这样各指数才互不相同（@lem:dgsc-first-order）。而$\lambda \neq 0$使我们可以除以$\lambda^r$。

::: check chk:dgsc-proof
1. 在证明的哪一步中，$r$是使函数值非零的*最小*阶这一点很重要？
2. 为何选取一个半径随$r/q$增长的圆，而不是固定半径的圆？
3. @eq:dgsc-balance中$d = 1$的两个指数分别是什么，也就是有理数$\alpha$、$\beta$、$\gamma$的指数？为什么这种情形从一开始就是空的？
:::
