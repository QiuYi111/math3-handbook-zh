---
title: 第一个达尔奎斯特障碍
---

$k$步法有$2k + 1$个自由系数，阶$p$要求$p + 1$个线性条件（@thm:lmm-order-conditions）。所以存在$2k$阶隐式方法和$2k - 1$阶显式方法。当$k = 2$时，显式方法是@prop:lmm-unstable-example，它无用。这并非偶然。

## 障碍

::: theorem thm:lmm-first-barrier (第一个达尔奎斯特障碍) {lean="none: the proof needs a power series at the point 1 and the root condition, and it is long"}
一个零稳定的线性$k$步方法具有阶数
$$ p \le k + 2 \ \text{ if } k \text{ is even} , \qquad p \le k + 1 \ \text{ if } k \text{ is odd} , \qquad p \le k \ \text{ if the method is explicit} . $$
:::

这个界称为**第一个达尔奎斯特障碍**[@dahlquist1956]。它把按系数计数的阶数减半。@fig:lmm-barrier比较了两个界，并标出了本章的方法。Adams-Bashforth 方法达到显式界$p = k$。$k$步 Adams-Moulton 方法阶为$k + 1$，即$k$为奇数时的界；Milne-Simpson 方法有$k = 2$和$p = 4$，即$k$为偶数时的界。

::: figure fig:lmm-barrier {fig=c1-lmm-barrier width=0.8}
$k$步方法在给定$k$时的最高阶$p$。无稳定性要求时界为$2k$（灰色虚线）。零稳定方法的第一个达尔奎斯特障碍（黑色阶梯线）为：$k$为奇数时$k + 1$，$k$为偶数时$k + 2$；显式方法为$k$（下一条线）。圆点：$p = k$上的 Adams-Bashforth 和 BDF（BDF 直到$k = 6$），$p = k + 1$上的 Adams-Moulton，$(2, 4)$处的 Milne-Simpson，以及显式界之上一个三阶不稳定显式方法（空心圈）。
:::

## 一步和两步的证明

*一步。* 一致性给出$\rho(\zeta) = \zeta - 1$，所以$\alpha = (-1, 1)$。由@eq:lmm-constants，$C_1 = 1 - \beta_0 - \beta_1$，$C_2 = \frac{1}{2} - \beta_1$，$C_3 = \frac{1}{6} - \frac{1}{2} \beta_1$。二阶需要$\beta_1 = \frac{1}{2}$，于是$C_3 = -\frac{1}{12} \ne 0$。所以$p \le 2 = k + 1$，梯形法达到此阶。显式方法有$\beta_1 = 0$，所以$C_2 = \frac{1}{2}$，$p \le 1$。

两步。一致性给出$\rho(1) = 0$，所以对实数$a$有$\rho(\zeta) = (\zeta - 1)(\zeta - a)$，并且$\alpha = (a, -1 - a, 1)$。根条件成立当且仅当$-1 \le a < 1$。三个条件$C_1 = C_2 = C_3 = 0$关于$\beta_0, \beta_1, \beta_2$是线性的，它们的解为
$$ \beta_2 = \frac{5 + a}{12} , \qquad \beta_1 = \frac{2 (1 - a)}{3} , \qquad \beta_0 = -\frac{1 + 5a}{12} , $$
可将之代入@eq:lmm-constants验证。因此，对每一个$a$，恰好存在一种阶数至少为3的方法。对于它
$$ C_4 = \frac{-(1 + a) + 16}{24} - \frac{\beta_1 + 8 \beta_2}{6} = \frac{15 - a}{24} - \frac{16}{24} = -\frac{1 + a}{24} . $$
所以阶数为4当且仅当$a = -1$。这是Milne-Simpson方法，其$C_5 = -\frac{1}{90} \ne 0$。每个零稳定的二步法阶数至多为4$= k + 2$。对显式方法，$\beta_2 = 0$迫使$a = -5$，而该方法不具零稳定性（@exr:lmm-explicit-two）。$\square$

## 一般证明的思路

一般证明把单位圆盘映射到半平面。令$\zeta = (1 + z)/(1 - z)$，它把$\lvert \zeta \rvert < 1$映射到$\operatorname{Re} z < 0$，把$\zeta = 1$映射到$z = 0$，并令
$$ r(z) = \Big( \frac{1 - z}{2} \Big)^{k} \rho \Big( \frac{1 + z}{1 - z} \Big) , \qquad s(z) = \Big( \frac{1 - z}{2} \Big)^{k} \sigma \Big( \frac{1 + z}{1 - z} \Big) . $$
两者都是次数不超过$k$的多项式。由@eq:lmm-expansion（取$y = e^{t}$），该方法阶数为$p$当且仅当$\rho(e^{h}) - h \sigma(e^{h}) = O(h^{p + 1})$；换用新变量后写成
$$ \frac{r(z)}{\log \frac{1 + z}{1 - z}} - s(z) = O(z^{p}) . $$
零稳定性使$r$的根都在闭左半平面内，所以$r$的所有系数同号；再由$\rho(1) = 0$得$r(0) = 0$。$z / \log \frac{1 + z}{1 - z}$的幂级数为$\frac{1}{2} - \mu_2 z^{2} - \mu_4 z^{4} - \dots$，其中所有$\mu_{2j} > 0$均为正。于是左侧$z^{p}$的系数是同号项之和，当$p$超过屏障时，它不可能为零[@hairer1993，第III.3节]。同样的证明表明：阶数为$k + 2$的方法，$\rho$的根全在单位圆上。

## 处在屏障上的方法

阶数为最高阶$k + 2$的方法，代价是根落在圆上。Milne-Simpson方法有寄生根$-1$。在$y' = \lambda y$时，该方法的方程变为$\rho(\zeta) - h \lambda \sigma(\zeta)$而不是$\rho$，这个根移到约$-1 + h \lambda / 3$。对$\lambda < 0$，它的模超过1，寄生解按$e^{\lvert \lambda \rvert t/3}$增长，而真解$e^{\lambda t}$衰减。该方法收敛，所以在固定区间上，其影响随$h \to 0$消失，但在长区间上它会占据主导。这称为[弱不稳定]{.idx}。显式中点法则也是如此（@exr:lmm-leapfrog）。程序不会把这类方法用于衰减问题。

## 后向差分公式

BDF$k$的阶数为$k$，低于屏障，它的长处不在这里（见第12章）。但它只对较小的$k$零稳定。

::: proposition prop:lmm-bdf-zero-stable (BDF的零稳定性) {lean="none: the proof needs the roots of six polynomials for k at most 6 and a different argument for k at least 7, and it is long"}
BDF$k$在$k \le 6$时零稳定，在$k \ge 7$时不零稳定。
:::

::: proof
对$k \le 6$，我们用精确系数计算$\rho$的根。根1是单根；当$k = 2, \dots, 6$时，其余根的最大模依次为$\frac{1}{3}$、$0.426$、$0.561$、$0.709$和$0.863$，每个都远小于1。对$k = 7$和$8$，同样的计算得到根的模为$1.022$和$1.184$。对所有$k \ge 7$，该结论由Cryer的定理保证[@cryer1972]。
:::

@fig:lmm-bdf-roots给出最大寄生根的模随$k$的变化。例如对BDF3，$\rho(\zeta) = (\zeta - 1)(\zeta^{2} - \frac{7}{11} \zeta + \frac{2}{11})$，两个复根的模为$\sqrt{2/11} \approx 0.426$。这就是刚性程序在5阶或6阶就停止的原因。

::: figure fig:lmm-bdf-roots {fig=c1-lmm-bdf-roots width=0.75}
图$\rho$给出BDF1至BDF8中除1以外各根的最大模，横轴是步数$k$。数值从BDF1的0上升到BDF6的$0.863$，在$k = 7$处以$1.022$穿过单位圆（虚线）；$k = 7$和$8$对应的点用强调色标出。
:::

::: check chk:lmm-first-barrier
1. 三步的零稳定显式方法最高能到几阶？隐式方法呢？
2. 上述二步族中哪个$a$对应二步Adams-Moulton方法？
3. 零稳定的三步法能有5阶吗？
:::
