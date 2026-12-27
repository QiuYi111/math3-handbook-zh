---
title: 乘积法则
---

对于两个数列$x_k$和$y_k$，乘积在一步中的变化是
$$ x_{k+1} y_{k+1} - x_k y_k = x_k \, \Delta_k y + y_k \, \Delta_k x + \Delta_k x \, \Delta_k y , $$
其中$\Delta_k x = x_{k+1} - x_k$。@fig:itof-product把这三项画成矩形的几部分。对有限变差路径，角项$\Delta_k x \, \Delta_k y$在极限下加起来为$0$，将恒等式对$k$求和就成为分部积分（@thm:bv-parts）。对半鞅，角项加起来是协变差。

::: figure fig:itof-product {fig=p6-itof-product width=0.6}
$xy$在一步内的变化。边长为$x_k$和$y_k$的矩形增长为边长为$x_{k+1}$和$y_{k+1}$的矩形。增加的面积是条带$x_k \, \Delta_k y$、条带$y_k \, \Delta_k x$和角落$\Delta_k x \, \Delta_k y$。
:::

::: theorem thm:itof-product (伊藤乘积法则)
设$X$和$Y$为连续半鞅。则几乎必然地，对所有$t \ge 0$，
$$ X_t Y_t = X_0 Y_0 + \int_0^t X_s \, dY_s + \int_0^t Y_s \, dX_s + \langle X, Y \rangle_t . $$ {#eq:itof-product}
:::

::: proof
固定 $t$，取 $[0, t]$ 的划分 $0 = t_0 < \dots < t_n = t$，其细度趋于 $0$。将上述恒等式与 $x_k = X_{t_k}$、$y_k = Y_{t_k}$ 相加：
$$ X_t Y_t - X_0 Y_0 = \sum_k X_{t_k} (Y_{t_{k+1}} - Y_{t_k}) + \sum_k Y_{t_k} (X_{t_{k+1}} - X_{t_k}) + \sum_k (X_{t_{k+1}} - X_{t_k})(Y_{t_{k+1}} - Y_{t_k}) . $$
$X$和$Y$是连续适应的，所以由@prop:itoi-riemann可知，前两个和在依概率意义下趋于$\int_0^t X \, dY$和$\int_0^t Y \, dX$。由@thm:qvs-semimartingale-bracket可知，最后一项和在依概率意义下趋于$\langle X, Y \rangle_t$。依概率意义下的极限在相差一个零测集的意义下也是唯一的，所以@eq:itof-product对这个$t$几乎必然成立。于是它对所有有理数$t$同时几乎必然成立；又因为两边在$t$上都是连续的，所以它对所有$t$都成立。
:::

这是**伊藤乘积法则**。它通常以微分形式书写，$d(XY) = X \, dY + Y \, dX + d\langle X, Y \rangle$，其中$d\langle X, Y \rangle = dX \, dY$是两个增量的乘积。如果两个过程中的一个具有有限变差，则$\langle X, Y \rangle = 0$成立，此时法则退化为普通微积分的法则。当$Y = X$成立时，有@eq:itoi-square。反之，@eq:itof-product可通过极化从@eq:itoi-square推出：将@eq:itoi-square应用于$X + Y$和$X - Y$，相减后除以$4$，并使用@eq:qvs-polarization计算括号项。

乘积法则也给出了$XY$的分解。若$X = X_0 + M + A$且$Y = Y_0 + N + C$，则$XY$的鞅部分为$\int X \, dN + \int Y \, dM$，其有限变差部分为$\int X \, dC + \int Y \, dA + \langle M, N \rangle$。因此，两个连续局部鞅的乘积是局部鞅，当且仅当它们的协变差为零。

::: example ex:itof-correlated (两个相关的布朗运动)
设$B^1$和$B^2$为滤子下的独立布朗运动，设$-1 \le \rho \le 1$，并令$W = \rho B^1 + \sqrt{1 - \rho^2} \, B^2$为具有$\langle B^1, W \rangle_t = \rho t$（@ex:qvs-correlated）的布朗运动。由@thm:itof-product，
$$ B^1_t W_t = \int_0^t B^1_s \, dW_s + \int_0^t W_s \, dB^1_s + \rho t . $$
因为$\mathbb{E} \int_0^t (B^1_s)^2 \, ds = t^2/2$，两个被积函数在$[0, t]$上都是积分器$L^2$中的元素，所以这两个积分是$[0, t]$上的鞅，均值为$0$（@thm:itoi-integral），且$\mathbb{E} [B^1_t W_t] = \rho t$。这就是两个坐标的协方差，无需它们的联合分布即可求得。当$\rho = 0$时，乘积$B^1 B^2$是鞅。
:::

时间过程$t$具有有限变差，因此该法则给出$t B_t = \int_0^t s \, dB_s + \int_0^t B_s \, ds$，就像对光滑函数那样；@exr:itof-tb要求给出细节。两个独立布朗运动的法则是@exr:itof-independent。

::: check chk:itof-product
1. 用$d(B_t^2) = 2 B_t \, dB_t + dt$，按乘积法则写出$d(B_t^2 \, e^{t})$。
2. 对于一个连续局部鞅 $M$ 和一个有限变差过程 $A$，$\langle M, A \rangle$是什么？乘积法则对 $MA$ 有何说明？
:::
