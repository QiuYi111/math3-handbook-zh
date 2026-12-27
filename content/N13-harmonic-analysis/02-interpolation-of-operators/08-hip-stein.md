---
title: 依赖于$z$的算子
---

在@thm:hip-riesz-thorin的证明中，函数$f_z$和$h_z$随$z$变化，而$T$不变。斯坦因看到$T$也可以解析地依赖于$z$。

::: definition def:hip-analytic-family (解析族) {lean="none: Mathlib has no families of operators on simple functions"}
对带状区域$S$中的每个$z$，令$T_z$为从$S(\mu)$到$Y$上函数的线性映射，把每个有限测度集映到可积函数。若对所有$f \in S(\mu)$和$h \in S(\nu)$，函数$H(z) = \int_Y (T_z f) \, h \, d\nu$在$S$上连续、在$S$内全纯，且$|H(z)| \le \exp( A e^{a |\operatorname{Im} z|} )$，则称映射$T_z$为**有可容许增长的解析算子族**。常数$A \ge 0$和$0 \le a < \pi$可依赖于$f$和$h$。
:::

增长条件是@prop:hip-growth。

::: theorem thm:hip-stein (斯坦因插值定理) {lean="none: Mathlib has no interpolation theorem for operators"}
设$\nu$是$\sigma$-有限的，设$1 \le p_0, p_1, q_0, q_1 \le \infty$，且设$(T_z)$是解析算子族，具有可容许增长。假设存在$c \ge 0$，使
$$ \lVert T_{iy} f \rVert_{q_0} \le M_0 \, e^{c|y|} \lVert f \rVert_{p_0} , \qquad \lVert T_{1 + iy} f \rVert_{q_1} \le M_1 \, e^{c|y|} \lVert f \rVert_{p_1} $$
对所有$f \in S(\mu)$和$y \in \mathbb{R}$成立。则对如@eq:hip-theta中的$0 < \theta < 1$和$p, q$，
$$ \lVert T_\theta f \rVert_q \le e^{c \sqrt{\theta (1 - \theta)}} \, M_0^{1-\theta} M_1^{\theta} \, \lVert f \rVert_p \qquad (f \in S(\mu)) . $$ {#eq:hip-stein}
:::

新出现的是边上的因子$e^{c|y|}$（@fig:hip-strip）。我们用这样一个函数把它消去：在$|y|$较大时它很小，在$\theta$处取值为$1$。

::: figure fig:hip-strip {fig=n13-hip-strip width=0.8}
斯坦因定理中的带状区域，以及两侧的界。因子$e^{\kappa (z - \theta)^2}$在点$\theta$处为$1$，阴影表示$|y|$较大时其模如何减小。
:::

::: proof
设$f \in S(\mu)$和$h \in S(\nu)$满足$\lVert f \rVert_p = \lVert h \rVert_{q'} = 1$。设$f_z$和$h_z$如@thm:hip-riesz-thorin的证明中所述，且在$p = \infty$成立时满足$f_z = f$。定义
$$ F(z) = \int_Y (T_z f_z) \, h_z \, d\nu = \sum_{k,l} |a_k|^{P(z)} |b_l|^{Q(z)} e^{i(\alpha_k + \beta_l)} \int_{B_l} T_z 1_{A_k} \, d\nu . $$
每一项都是一个有界指数函数与定义中的函数的乘积。因此$F$在$S$上连续，在内部全纯，并满足@eq:hip-growth，其中某个$A$和某个$a < \pi$。在两边，霍尔德不等式如前给出$|F(iy)| \le M_0 e^{c|y|}$和$|F(1 + iy)| \le M_1 e^{c|y|}$。

设$\kappa > 0$和$G(z) = F(z) \, e^{\kappa (z - \theta)^2}$。对于$z = x + iy$，新因子的模为$e^{\kappa (x - \theta)^2 - \kappa y^2} \le e^{\kappa}$，所以$G$也满足增长条件。由于$c|y| - \kappa y^2 \le \frac{c^2}{4\kappa}$，
$$ |G(iy)| \le M_0 \, e^{\kappa \theta^2 + \frac{c^2}{4\kappa}} , \qquad |G(1 + iy)| \le M_1 \, e^{\kappa (1 - \theta)^2 + \frac{c^2}{4\kappa}} . $$
由@prop:hip-growth得$(1 - \theta) \theta^2 + \theta (1 - \theta)^2 = \theta (1 - \theta)$，
$$ |F(\theta)| = |G(\theta)| \le M_0^{1-\theta} M_1^\theta \, \exp\Big( \kappa \, \theta (1 - \theta) + \frac{c^2}{4\kappa} \Big) . $$
对于$c > 0$，指数在$\kappa = \frac{c}{2 \sqrt{\theta(1 - \theta)}}$处最小，其值为$c \sqrt{\theta (1 - \theta)}$。对于$c = 0$，设$\kappa \to 0$。现在$F(\theta) = \int (T_\theta f) h \, d\nu$，而@lem:hip-converse给出@eq:hip-stein。
:::

这是**斯坦因插值定理**。该因子至多为$e^{c/2}$。

::: example ex:hip-bessel (乘数的幂)
在$\mathbb{R}$上，令$T_z f$为变换是$(1 + \xi^2)^{-z} \hat f(\xi)$的函数。对于$f, h \in S(\mu)$，Plancherel 定理给出$\int (T_z f) \overline{h} \, dx = \int (1 + \xi^2)^{-z} \hat f \, \overline{\hat h} \, d\xi$。这个关于$z$的函数在$S$上以$\lVert f \rVert_2 \lVert h \rVert_2$为界，由占优收敛，它连续；由 Fubini 定理和@thm:cif-morera，它在$S$内部全纯。

对于$\operatorname{Re} z = 0$，乘子的模为$1$，所以$\lVert T_{iy} f \rVert_2 = \lVert f \rVert_2$。对于$\operatorname{Re} z = 1$，函数$T_{1+iy} f$是$f$与一个模至多为$\int \frac{d\xi}{1 + \xi^2} = \pi$的函数的卷积。所以$\lVert T_{1+iy} f \rVert_\infty \le \pi \lVert f \rVert_1$。取$c = 0$，定理给出$\lVert T_\theta f \rVert_{p'} \le \pi^\theta \lVert f \rVert_p$，对$\frac1p = \frac{1 + \theta}{2}$成立。对于$\theta = \frac12$，从$L^{4/3}$到$L^4$的范数至多为$\sqrt\pi = 1.7725$。
:::

::: check chk:hip-stein
1. 设$T_z = e^{z^2} T$，其中$T$在$L^2$上的范数为$1$。求最佳的$M_0$、$M_1$，满足$c = 0$，并把$T_\theta$的界与其范数比较。
2. 为何不能在定理中使用族 $T_z = \exp(-i e^{\pi i z}) \, T$？
:::
