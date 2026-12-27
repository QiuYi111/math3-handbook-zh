---
title: 超平面的罗思引理
---

第8章对分母很大的有理点处的指数进行界定（@thm:drot-roth-lemma）。这里，高度很大的超平面的乘积取代了这个点。在每个块中我们保留两个坐标，超平面就变成一个分数。

## 两个坐标

设$S$是$\mathbb{Q}^n$中的有理超平面，其本原法向量为$N$，并设$H = \lvert N\rvert$为最大的$\lvert N_k\rvert$。选取$a$，使$\lvert N_a\rvert = H$。对于$b \neq a$，令$g_b = \gcd(N_a, N_b)$。

::: lemma lem:dsub-two-coordinates (一对好的坐标) {lean="none: Mathlib has no heights of subspaces"}
存在$b \neq a$使得$\lvert N_a\rvert/g_b \geq H^{1/(n-1)}$。
:::

::: proof
我们证明$\prod_{b\neq a}g_b \leq \lvert N_a\rvert^{n-2}$；那么最小的$g_b$至多为$\lvert N_a\rvert^{(n-2)/(n-1)}$。设$\ell$是一个素数，$\ell^e$是$\ell$在$N_a$中的幂次。由于$N$是本原的，有某个$N_b$不能被$\ell$整除，于是$\ell \nmid g_b$。其余$n - 2$个数$g_b$每个至多含有因子$\ell^e$。所以对每个$\ell$，乘积中$\ell$的幂次至多为$\ell^{(n-2)e}$。
:::

那么$-N_b/N_a = p/q$是最简分数，且$q = \lvert N_a\rvert/g_b \geq H^{1/(n-1)}$。当$n = 2$时，乘积只有一个因子$g_b = 1$，且$q = H$。

::: example ex:dsub-two-coordinates (并非每一对都是好的)
设$N = (6, 10, 15)$，所以$H = 15$，$a = 3$且$H^{1/2} = 3.87\ldots$。这里$g_1 = 3$和$g_2 = 5$，它们的乘积$15$至多为$15^{n-2} = 15$。数对$(3, 1)$给出$-\frac6{15} = -\frac25$，其中$q = 5$，因此它是好的。数对$(3, 2)$给出$-\frac{10}{15} = -\frac23$，其中$q = 3 < 3.87$。
:::

@fig:dsub-two-coordinates展示了这个平面的两条迹线。

::: figure fig:dsub-two-coordinates {fig=t8-dsub-two-coordinates width=0.9}
平面$6x_1 + 10x_2 + 15x_3 = 0$与坐标平面$x_2 = 0$交于一条经过$(5, 0, -2)$的直线（左图），并与平面$x_1 = 0$交于一条经过$(0, 3, -2)$的直线（右图）。第一条直线给出分数$-\frac25$，分母为$5 \geq \sqrt{15}$。
:::

## 引理

::: theorem thm:dsub-roth-lemma (超平面的罗思引理) {lean="none: Mathlib has no generalized Wronskians"}
设$n \geq 2$，$m \geq 1$，$\omega$为实数，$r_1, \dots, r_m$为正整数。设$S_1, \dots, S_m$为$\mathbb{Q}^n$中的有理超平面，其本原法向量为$N_h$，且$H_h = \lvert N_h\rvert$。设$P \neq 0$的系数为整数，且是$r$次的多齐次多项式。假设

1. $0 < \omega \leq 10^{-2^{m-1}}$;
2. 对所有$1 \leq h < m$有$r_{h+1} \leq \omega r_h$；
3. 对所有$2 \leq h \leq m$有$H_h^{r_h} \geq H_1^{(n-1)r_1}$，且$H_1^{\omega/(n-1)} \geq 64$；
4. $H(P) \leq H_1^{\omega r_1/(n-1)}$.

那么$P$沿$S_1 \times \dots \times S_m$的指标至多为$10\,\omega^{2^{1-m}}$。
:::

这些假设就是@thm:drot-roth-lemma的假设，只是用$d_h = r_h$和$H_h$代替了$q_h$，并在第3条和第4条中有因子$n - 1$。这个因子补偿了@lem:dsub-two-coordinates中的损失。

::: proof
设$\theta_0$为$P$沿$S = S_1 \times \dots \times S_m$的索引。对每个$h$，选取$a = a_h$和$b = b_h$由@lem:dsub-two-coordinates确定，并令$p_h/q_h = -N_{hb}/N_{ha}$化为最简形式。设$X_D$为每个块的另一组$n - 2$坐标。

*步骤1：超平面的坐标。* 在块$h$中使用坐标$y_h = N_h \cdot X_h$、$X_{hb}$和$X_D$，这是可行的，因为$N_{ha} \neq 0$。于是$S_h$就是$y_h = 0$。取@eq:dsub-expansion中的$w_h = e_a$。它向$y_h$加上$t_hN_{ha}$，而不改变其他坐标。因此，$\theta_0$是这样一个$j$的最小权重：使得$y^j$在$P$中的系数（关于$X_{hb}$和$X_D$的多项式）不是$0$。

*步骤2：一对坐标。* 写成$P = \sum_\mu X_D^\mu P_\mu$，其中$P_\mu$是关于$X_{ha}$和$X_{hb}$的多项式。它们有整数系数，满足$H(P_\mu) \leq H(P)$，且$P_\mu$在块$h$这一对变量中的次数至多为$r_h$。选取$\mu$，满足$P_\mu \neq 0$，使得对每个满足$\nu \leq \mu$的$\nu \neq \mu$（每个分量都满足），都有$P_\nu = 0$。在新坐标$X_{ha} = (y_h - N_{hb}X_{hb} - \dots)/N_{ha}$中（其中省略号代表$X_D$中的项），$X_D^\nu P_\nu$只对满足$\nu' \geq \nu$的幂$X_D^{\nu'}$有贡献。由$\mu$的选取，$X_D^\mu$的系数在$X_{ha} = (y_h - N_{hb}X_{hb})/N_{ha}$处为$R = P_\mu$。$y^j$在$R$中的系数就是$X_D^\mu$在$P$中关于$y^j$的系数的系数。因此，当权重低于$\theta_0$时，它是$0$。

*步骤3：一个分数。* 设$G(x_1, \dots, x_m) = P_\mu$在$X_{ha} = x_h$和$X_{hb} = 1$处取值。则$G \neq 0$，因为$P_\mu$关于每一对变量都是齐次的。它有整数系数，关于$x_h$的次数至多为$r_h$，且$H(G) \leq H(P)$。取$X_{hb} = 1$，得到$y_h = N_{ha}(x_h - p_h/q_h)$。于是，$G$在$(p_1/q_1, \dots, p_m/q_m)$处关于$j$的泰勒系数，等于$R$在$X_{hb} = 1$处的系数中$y^j$的系数的$\prod_hN_{ha}^{j_h}$倍。当权重低于$\theta_0$时，它为$0$；而在权重$1/r_h$处，它是$\operatorname{ind}G \geq \theta_0$。

*步骤4：假设。* 将$d_h = r_h$代入后，@thm:drot-roth-lemma的假设1和假设2在这里也即为1和2。由于$H_h^{1/(n-1)} \leq q_h \leq H_h$，假设3给出$q_h^{r_h} \geq H_h^{r_h/(n-1)} \geq H_1^{r_1} \geq q_1^{r_1}$和$q_1^\omega \geq H_1^{\omega/(n-1)} \geq 64$。假设4给出$H(G) \leq H_1^{\omega r_1/(n-1)} \leq q_1^{\omega r_1}$。因此$\theta_0 \leq \operatorname{ind}G \leq 10\,\omega^{2^{1-m}}$。
:::

在@sec:dsub-three中，$S_h$是$S(Q_h)$的@prop:dsub-dichotomy平面，具有$H_h$至少$Q_h^\gamma/\sqrt n$。

::: check chk:dsub-roth-lemma
1. 对于$N = (4, 6, 9)$，求$a$和数值$g_b$，并找出一个好的$b$。
2. 为何证明不能在第二步采用$X_D = 0$，即$\mu = 0$？
3. @thm:dsub-roth-lemma的哪一个假设对$P = (N_1 \cdot X_1)^{r_1}$和$m = 1$不成立？这个$P$的索引是什么？
:::
