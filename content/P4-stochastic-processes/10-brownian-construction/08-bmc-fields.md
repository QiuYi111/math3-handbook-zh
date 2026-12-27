---
title: 域及其他过程
---

时间可以被一个正方形或立方体上的点所替代。以$t \in [0, 1]^d$为索引的家族$(X_t)$通常称为随机场。一条路径则成为覆盖$[0, 1]^d$的随机表面。链式方法相同，但网格的划分$2^{-n}$现在大约有$2^{nd}$步，且矩量条件必须满足所有这些步骤。

::: theorem thm:bmc-chentsov-fields (立方体上的科尔莫戈罗夫-切恩佐夫定理) {lean="none: the Kolmogorov-Chentsov theorem on the cube is not in Mathlib"}
设$(X_t)_{t \in [0, 1]^d}$为一组实值随机变量，且假设有$\alpha, \beta, C > 0$个满足……
$$ \mathbb{E} \lvert X_t - X_s \rvert^\alpha \le C \lvert t - s \rvert^{d + \beta} \qquad \text{for all } s, t \in [0, 1]^d . $$ {#eq:bmc-field-moment}
则$X$存在一个修正$\tilde X$，使得每条路径$t \mapsto \tilde X_t$在$[0, 1]^d$上关于每个阶数$\gamma \in (0, \beta/\alpha)$都是赫尔德连续的。
:::

::: proof
设$D_n$为$[0, 1]^d$中坐标都是$2^{-n}$的倍数的点组成的集合，且$D = \bigcup_n D_n$。称$D_n$中的两个点为邻点，若它们只在一个坐标上相差$2^{-n}$。邻点对至多有$d (2^n + 1)^d \le d \, 2^{d(n+1)}$对。令$M_n$为这些邻点对中$\lvert X_u - X_v \rvert$的最大值。像@eq:bmc-max-step中那样，
$$ \mathbb{E}[M_n^\alpha] \le d \, 2^{d(n+1)} \cdot C \, 2^{-n(d + \beta)} = d \, 2^d C \, 2^{-n \beta} . $$
所以对于$0 < \gamma < \beta/\alpha$，数$K = \sup_n 2^{n \gamma} M_n$几乎必然为有限数，如同@eq:bmc-steps所示。

*链式法。* 设$K < \infty$，设$s \ne t$为$D$中的点，且设$r = \max_i \lvert t_i - s_i \rvert$。若$r < 1$，选$m \ge 0$使$2^{-(m+1)} \le r < 2^{-m}$。对$n \ge m$，设$s_n \in D_n$为坐标把$s$各坐标向下舍入到$2^{-n}$的倍数得到的点，设$t_n$为把$t$同样处理得到的点。$s_{n+1}$的每个坐标要么等于$s_n$的对应坐标，要么比它大$2^{-(n+1)}$。每次只改一个坐标。这样得到一条在$D_{n+1}$的邻点之间连接的链，至多$d$步，且始终在$[0, 1]^d$内，因此$\lvert X_{s_{n+1}} - X_{s_n} \rvert \le d M_{n+1}$。$s_m$和$t_m$的坐标至多相差$2^{-m}$，因为$r < 2^{-m}$。所以$\lvert X_{t_m} - X_{s_m} \rvert \le d M_m$。由于当$n$足够大时有$s_n = s$和$t_n = t$，
$$ \lvert X_t - X_s \rvert \le d M_m + 2d \sum_{n > m} M_n \le \frac{2d K}{1 - 2^{-\gamma}} \, 2^{-m \gamma} \le \frac{2^{1 + \gamma} d K}{1 - 2^{-\gamma}} \, \lvert t - s \rvert^\gamma , $$
因为 $2^{-m} \le 2r \le 2 \lvert t - s \rvert$。若 $r = 1$，则经过 $s$ 和 $t$ 的中点，该点位于 $D$。

*修正。* 证明@thm:bmc-kolmogorov-chentsov的第3步和第4步无需改动。集合$D$可数且稠密，在$D$上的路径可以延拓到$[0, 1]^d$。取$\tau_n(t)$，把点$t$在$D_n$中向下舍入，就得到$X_{\tau_n(t)} \to X_t$依概率成立。
:::

参数空间仅通过数值$d$进入。一个大的$d$需要高阶矩。高斯过程具有所有矩，对于这类过程，只需对增量的方差进行限制即可。

::: corollary cor:bmc-continuous-examples (连续高斯过程) {lean="none: the proof rests on the Kolmogorov-Chentsov theorem on the cube, which is not in Lean yet"}
1. 设$(X_t)_{t \in [0, 1]^d}$是均值为$0$的高斯过程，且对所有$s, t$有$\mathbb{E}(X_t - X_s)^2 \le c \, \lvert t - s \rvert^{2H}$，其中$c > 0$和$H \in (0, 1]$是常数。则$X$有一个修正，其路径对每个低于$H$的阶数都是赫尔德连续的。
2. 布朗运动片是$[0, 1]^d$上均值为$0$、协方差为$\prod_i \min(s_i, t_i)$的高斯过程，它有一个修正是这样的：其路径对每个低于$\frac12$的阶数都是赫尔德连续的。
3. 平稳 Ornstein–Uhlenbeck 过程是$[0, \infty)$上均值为$0$、协方差为$e^{-\lambda \lvert t - s \rvert}$的高斯过程，其中$\lambda > 0$。它有一个修正：对每个$[0, T]$及每个低于$\frac12$的阶数，其路径都是赫尔德连续的。
4. 指标为$H \in (0, 1)$的分数布朗运动是$[0, \infty)$上均值为$0$、协方差为$\frac12 (s^{2H} + t^{2H} - \lvert t - s \rvert^{2H})$的高斯过程。它有一个修正：对每个$[0, T]$及每个低于$H$的阶数，其路径都是赫尔德连续的。
:::

::: proof
1. 增量$X_t - X_s$服从正态分布，均值为$0$。因此由@eq:bmc-double-factorial，对每个正整数$m \ge 1$，
$$ \mathbb{E} \lvert X_t - X_s \rvert^{2m} = (2m - 1)!! \, \big(\mathbb{E} (X_t - X_s)^2\big)^m \le (2m - 1)!! \, c^m \, \lvert t - s \rvert^{2mH} . $$ {#eq:bmc-gauss-moment}
当$2mH > d$时，这就是@eq:bmc-field-moment，其中取$\alpha = 2m$和$\beta = 2mH - d$。定理给出的阶数低于$\beta/\alpha = H - \frac{d}{2m}$，当$m \to \infty$时它趋于$H$。不同$m$对应的修正都是连续的，因此它们不可区分。在同一个零测集之外它们全都一致，在那里我们得到所有低于$H$的阶数。在零测集上令路径等于$0$。

2. 设$R_t = [0, t_1] \times \cdots \times [0, t_d]$，并设$\lvert A \rvert$为$A$的体积。协方差为$\lvert R_s \cap R_t \rvert = \int \mathbf{1}_{R_s} \mathbf{1}_{R_t}$，因此由图@eq:brown-min-psd可知它是半正定的，且由@cor:kext-existence可知该过程存在。它的增量满足
$$ \mathbb{E} (X_t - X_s)^2 = \lvert R_t \rvert + \lvert R_s \rvert - 2 \lvert R_s \cap R_t \rvert = \lvert R_s \setminus R_t \rvert + \lvert R_t \setminus R_s \rvert \le \sum_{i=1}^d \lvert t_i - s_i \rvert \le \sqrt d \, \lvert t - s \rvert . $$ {#eq:bmc-sheet-increment}
确实，若点$u$在其中一方盒子中而不在另一方，则它的某个坐标$u_i$位于$s_i$和$t_i$之间，而这些点在$[0, 1]^d$中构成的薄片体积为$\lvert t_i - s_i \rvert$。所以第1部分在$H = \frac12$时适用。

3. 增量的方差是$2 (1 - e^{-\lambda \lvert t - s \rvert}) \le 2 \lambda \lvert t - s \rvert$。因此与第1部分一样，矩条件@eq:bmc-moment在整个$[0, \infty)$上以$\alpha = 2m$和$\beta = m - 1$成立。现在对每个$m \ge 2$都可应用@thm:bmc-kolmogorov-chentsov，再像第1部分那样把各部分$m$合并起来。

4. 增量的方差是$s^{2H} + t^{2H} - (s^{2H} + t^{2H} - \lvert t - s \rvert^{2H}) = \lvert t - s \rvert^{2H}$。因此对每个$m > \frac{1}{2H}$，@eq:bmc-moment以$\alpha = 2m$和$\beta = 2mH - 1$成立，且$\beta/\alpha = H - \frac{1}{2m} \to H$。
:::

本卷第9章定义了第3部分和第4部分中的过程，并证明它们的协方差是半正定的。指标$H$很小时，低阶矩帮不上忙。当$H = 0.1$时，方差界中的指数为$0.2$，而从$m = 6$起，@eq:bmc-gauss-moment才给出高于$1$的指数。

对于$d = 2$，布朗运动片是一个随机表面，如同@fig:bmc-sheet所示。

::: figure fig:bmc-sheet {fig=p4-bmc-sheet width=1.0}
布朗运动片$X_{(x, y)}$的模拟，把$[0, 1]^2$上的它画成一个曲面，使用 numpy 随机种子$5$，网格为$32 \times 32$个格子。每个面积$a$的格子都给其右上方所有点加上一个独立的$N(0, a)$变量。曲面在两条边$x = 0$和$y = 0$上为$0$。
:::

::: example ex:bmc-sheet-sections (布朗运动片的截面)
设$d = 2$，并固定$x > 0$。过程$y \mapsto X_{(x, y)}$是高斯过程，协方差为$x \min(y, y')$，因此$x^{-1/2} X_{(x, y)}$是$y$上的布朗运动。曲面中每个平行于坐标轴的截面都是缩放后的布朗路径。由@prop:bmc-not-holder，第2部分中的阶数$\frac12$无法再提高。
:::

::: check chk:bmc-fields
1. 一个$[0, 1]^3$上的高斯场满足$\mathbb{E}(X_t - X_s)^2 \le \lvert t - s \rvert$。从哪个偶数阶矩起，可以应用@thm:bmc-chentsov-fields？
2. 求$[0, 1]^2$上布朗运动片的$\operatorname{Var} X_{(1/2, 1/2)}$和$\operatorname{Cov}(X_{(1/2, 1)}, X_{(1, 1/2)})$。
3. 在链式法中，为什么$s_m$和$t_m$在每个坐标上至多相差一步？
:::
