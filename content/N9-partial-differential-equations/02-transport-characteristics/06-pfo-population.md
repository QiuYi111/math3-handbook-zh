---
title: 一个按年龄划分的人口群体
---

设$u(a, t)$是按年龄划分的人口密度：$\int_{a_1}^{a_2} u(a, t) \, da$表示在时间$t$时年龄在$a_1$到$a_2$之间的个体数。过一年后，所有活着的个体都年长一岁。所以密度沿年龄轴以速度$1$移动。如果年龄为$a$的个体以速率$\mu(a)$死亡，那么
$$ u_t + u_a = -\mu(a) u , \qquad a > 0 , \; t > 0 . $$ {#eq:pfo-age}
在时间$0$时，密度$u(a, 0) = g(a)$已知。还有第二个边界，即年龄$a = 0$。个体在那里出生进入，出生人数取决于人口本身：
$$ u(0, t) = \int_0^\infty \beta(a) u(a, t) \, da , $$ {#eq:pfo-births}
其中$\beta(a)$是年龄为$a$的个体的生育速率。

特征线是直线$a - t = \text{const}$，即个体的生命线。@fig:pfo-ages表明它们从两条不同的坐标轴出发。对角线上方的直线属于在时间$0$之后出生的人，下方的直线属于在时间$0$活着的人。沿每条直线都有$z' = -\mu(a)z$。令
$$ S(a) = \exp \Big( -\int_0^a \mu(s) \, ds \Big) , $$
新生儿中活到年龄$a$的部分。

::: figure fig:pfo-ages {fig=n9-pfo-ages width=0.7}
$(a, t)$平面上的生命线。在$a = t$对角线以下，生命线从初始人口开始（$t = 0$）；在对角线以上，生命线从出生开始（$a = 0$）。每条线代表出生时间相同的个体集合（$t - a$）。
:::

::: proposition prop:pfo-population (年龄与生长) {lean="none: Mathlib has no solution of the age-structured population model with the renewal equation"}
设$\mu, \beta \colon [0, \infty) \to [0, \infty)$，其中$\mu$连续。设$\beta$有界且分段连续，在某个$[0, A]$之外为零，且$\int \beta > 0$。

1. 设$u$是@eq:pfo-age在$[0, \infty) \times [0, \infty)$上的$C^1$解，且满足$u(a, 0) = g(a)$，并设$B(t) = u(0, t)$。则
$$ u(a, t) = \begin{cases} g(a - t) \, \dfrac{S(a)}{S(a - t)} & \text{if } a \ge t , \\ B(t - a) \, S(a) & \text{if } a < t . \end{cases} $$ {#eq:pfo-age-solution}
2. 设$r \in \mathbb{R}$，且设$w \in C^1([0, \infty))$满足$w(0) = 1$。函数$e^{rt}w(a)$满足@eq:pfo-age和@eq:pfo-births当且仅当$w(a) = e^{-ra}S(a)$和
$$ \int_0^\infty e^{-ra} \beta(a) S(a) \, da = 1 . $$ {#eq:pfo-lotka}
3. 方程@eq:pfo-lotka有且仅有一个实根$r_0$。该根为正、零或负，取决于$R_0 - 1$，其中$R_0 = \int_0^\infty \beta(a) S(a) \, da$。
4. 设 $w_0(a) = e^{-r_0 a} S(a)$。若 $u$ 如第1部分所述，并满足 @eq:pfo-births，且若 $c_1 w_0 \le g \le c_2 w_0$ 以常数 $0 \le c_1 \le c_2$ 给出，则对所有 $a, t \ge 0$ 有 $c_1 e^{r_0 t}w_0(a) \le u(a, t) \le c_2 e^{r_0 t}w_0(a)$。
:::

::: proof
第1部分。沿一条生命线，函数$z(s) = u(a_0 + s, t_0 + s)$满足$z' = -\mu(a_0 + s)z$，所以$z(s) = z(0) \frac{S(a_0 + s)}{S(a_0)}$。对于$a \ge t$，取$(a_0, t_0) = (a - t, 0)$和$s = t$。对于$a < t$，取$(a_0, t_0) = (0, t - a)$和$s = a$，并利用$S(0) = 1$。

第2部分。对于$u = e^{rt} w(a)$，方程@eq:pfo-age化为$w' = -(r + \mu(a))w$。取$w(0) = 1$，其解为$w = e^{-ra}S(a)$。于是@eq:pfo-births除以$e^{rt}$等于@eq:pfo-lotka。

第3和第4部分见@exr:pfo-population。
:::

$R_0$是一个新生儿一生中平均生育的子女数。第4部分说明，当人口初始值介于$w_0$的两个正倍数之间时，人口按$e^{r_0 t}$增长。所以增长率由一个数的单独方程@eq:pfo-lotka给出，我们不需要解@eq:pfo-age。

::: example ex:pfo-constant-death (一个恒定的死亡率)
设$\mu > 0$为常数，因此$S(a) = e^{-\mu a}$。先设$\beta = \beta_0$在所有年龄上为常数。这个$\beta$在年龄很大时不为零，但@eq:pfo-lotka中的积分在$r > -\mu$时收敛，方程变成$\frac{\beta_0}{r + \mu} = 1$。所以$r_0 = \beta_0 - \mu$，即出生率减去死亡率。

现在设生育只发生在年龄$15$到$45$之间，那里每年$\beta = 0.1$，并设每年死亡$\mu = 0.01$。那么
$$ R_0 = 0.1 \, \frac{e^{-0.15} - e^{-0.45}}{0.01} = 2.2308 . $$
一个出生之后，会有超过两个出生，但大约需要$30$年。当$\sigma = r + 0.01$时，方程@eq:pfo-lotka是$0.1 (e^{-15\sigma} - e^{-45\sigma}) = \sigma$。其正根为$\sigma = 0.03845$，因此$r_0 = 0.0284$。人口每年增长$e^{r_0} = 1.0289$倍，每$\frac{\log 2}{r_0} = 24.4$年翻一番。
:::

@eq:pfo-age-solution中的两个公式必须在对角线$a = t$上衔接。一个$C^1$解满足$g(0) = B(0)$，所以$g(0) = \int \beta g$。它还需要$g'(0) + \mu(0)g(0) = \int \beta(a) \big( g'(a) + \mu(a)g(a) \big) \, da$，这来自@eq:pfo-age在$(0, 0)$处的值和@eq:pfo-births在$t = 0$处的导数。如果初始人口不满足第一个条件，那么$u$在对角线处跳跃，这个跳跃沿第一个新生儿的生命线向上传播。下一节说明这种函数在整个空间上仍是方程$u_t + b \cdot \nabla u = 0$的解，是在什么意义下说的。

::: check chk:pfo-population
1. 设$\mu = 0$，且无人在$t = 0$之后出生。$u(a, t)$是什么？
2. 设 $\mu$ 为常数，$\beta = \beta_0$ 在所有年龄下保持不变，且总 $P(t) = \int_0^\infty u \, da$ 为有限值。对 @eq:pfo-age 关于 $a$ 积分，求得满足 $u \to 0$ 为 $a \to \infty$ 且积分可求导的解，并求出 $P(t)$。
3. 出生率 $\beta$ 在所有年龄上翻倍。$r_0$ 也会翻倍吗？
:::
