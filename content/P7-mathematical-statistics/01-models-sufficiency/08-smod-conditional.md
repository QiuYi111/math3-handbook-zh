---
title: 指数族中的条件分布规律
---

通常我们只关心一个数值，其余参数则成为干扰。在指数族中，条件化可以消除这些干扰。

::: theorem thm:smod-conditional-family (条件化消除了一个参数) {lean="none: Mathlib has no exponential families"}
设$\{P_{\theta,\zeta} : (\theta, \zeta) \in \Omega\}$，带$\emptyset \ne \Omega \subseteq \mathbb{R} \times \mathbb{R}^k$，为一个指数族，其密度函数为
$$ \exp\big( \theta \, U(x) + \langle \zeta, T(x) \rangle - A(\theta, \zeta) \big) \, h(x) , \qquad U \colon \mathcal{X} \to \mathbb{R} , \quad T \colon \mathcal{X} \to \mathbb{R}^k . $$
固定$(\theta_0, \zeta_0) \in \Omega$，令$\Theta_1$为$\Omega$中出现的所有$\theta$构成的集合，令$\lambda(t, \cdot)$为在$P_{\theta_0, \zeta_0}$下给定$T$时$U$的正则条件分布律。令$m_\theta(t) = \int e^{(\theta - \theta_0) u} \, \lambda(t, du)$。

1. 存在一个集合$N \subset \mathbb{R}^k$，使得该模型中$T \in N$为零，而对所有$\theta \in \Theta_1$和所有$t \notin N$，$m_\theta(t) < \infty$成立。对于每一个$\theta \in \Theta_1$以及每一个满足$(\theta, \zeta) \in \Omega$的$\zeta$，在给定$T = t$的条件下，$U$的条件分布为$t \notin N$。
$$ \kappa_\theta(t, du) = \frac{e^{(\theta - \theta_0) u}}{m_\theta(t)} \, \lambda(t, du) . $$ {#eq:smod-conditional}
这是一个在$\theta$中不包含$\zeta$的指数族。
2. 对于每个固定的$\theta \in \Theta_1$，在$P_{\theta,\zeta}$下的$T$的分布构成一个指数族，其自然参数为$\zeta$。
:::

::: proof
记$P_0$为$P_{\theta_0, \zeta_0}$，记$P_0^T$为$T$的分布律。由@thm:cexp-regular-exists可知，核$\lambda$存在。对$(\theta, \zeta) \in \Omega$，密度之比为$\frac{dP_{\theta,\zeta}}{dP_0} = c \, e^{(\theta - \theta_0) U + \langle \zeta - \zeta_0, T \rangle}$，其中$c > 0$为常数。由@thm:cexp-disintegration可知，对博雷尔集$B \subseteq \mathbb{R}$和$C \subseteq \mathbb{R}^k$，
$$ P_{\theta,\zeta}(U \in B, \, T \in C) = \int_C c \, e^{\langle \zeta - \zeta_0, t \rangle} \Big( \int_B e^{(\theta - \theta_0) u} \, \lambda(t, du) \Big) P_0^T(dt) . $$ {#eq:smod-joint-law}
取$B = \mathbb{R}$时，这说明$T$的分布律关于$P_0^T$有密度$c \, e^{\langle \zeta - \zeta_0, t \rangle} m_\theta(t)$，这正是第 2 部分。它的积分为$1$，所以对$P_0^T$-几乎所有$t$都有$m_\theta(t) < \infty$。

零测集可能仍依赖于$\theta$。对每个$t$，由关于测度$\lambda(t, \cdot)$的@prop:smod-natural-space可知，集合$\{\theta : m_\theta(t) < \infty\}$是一个区间。选取可数集$D \subseteq \Theta_1$，使得$\Theta_1$的每个点属于$D$，或位于$D$的两个点之间。令$N$为所有满足：存在某个$\theta \in D$，使得$m_\theta(t) = \infty$的$t$。它是零测集；并且对$t \notin N$，所有满足$\theta \in \Theta_1$的$m_\theta(t)$都是有限的，且为正。令$\kappa_\theta$如@eq:smod-conditional中所定义（对$t \notin N$），而对$t \in N$则取集中在$0$上的单位质量。由@eq:smod-joint-law和第 2 部分
$$ P_{\theta,\zeta}(U \in B, \, T \in C) = \int_C \kappa_\theta(t, B) \, c \, e^{\langle \zeta - \zeta_0, t \rangle} m_\theta(t) \, P_0^T(dt) = \int_C \kappa_\theta(t, B) \, P_{\theta,\zeta}^T(dt) . $$
所以$\kappa_\theta$是$U$在$T$下的正则条件律，对每一个$\zeta$都成立。
:::

::: example ex:smod-two-poisson (两个泊松计数)
设$X_1$和$X_2$是两个独立的泊松计数，均值分别为$\lambda_1$和$\lambda_2$。指数为$x_1 \ln \lambda_1 + x_2 \ln \lambda_2 = \theta x_1 + \zeta (x_1 + x_2)$，其中$\theta = \ln(\lambda_1/\lambda_2)$，$\zeta = \ln \lambda_2$。当$\theta_0 = 0$时，给定总和为$t$后，$X_1$的条件分布律是二项分布，试验次数为$t$，成功概率为$\frac12$，这是由两个盒子情形的@eq:smod-given-sum得到的。由@eq:smod-conditional可知，$\theta$的权重与$\binom{t}{u} e^{\theta u}$成正比。这就是试验次数为$t$、成功概率为$e^\theta/(1 + e^\theta) = \lambda_1/(\lambda_1 + \lambda_2)$的二项分布。
:::

::: example ex:smod-table (一个四格表格)
设治疗在$20$名病人中帮助了$12$名，安慰剂在$20$名病人中帮助了$5$名。两个成功数$X$和$Y$相互独立，服从二项分布，成功概率分别为$p$和$p'$。指数为$\theta x + \zeta (x + y)$，其中$\zeta = \ln \frac{p'}{1 - p'}$，$\psi = e^\theta = \frac{p/(1 - p)}{p'/(1 - p')}$是优势比。给定$X + Y = 17$后，表格的所有边际都被固定，并且
$$ P(X = x \mid X + Y = 17) = \frac{1}{m(\psi)} \binom{20}{x} \binom{20}{17 - x} \psi^x , \qquad 0 \le x \le 17 . $$ {#eq:smod-table}
当$\psi = 1$时，均值为$8.5$，取值$12$的概率为$0.0220$，取值$12$或更大的概率为$0.0268$。@fig:smod-conditional给出了$\psi$取三个值时的分布律。
:::

::: figure fig:smod-conditional {fig=p7-smod-conditional width=0.95 panels=3}
给定边际后表格第一格的分布律，对应优势比$\psi = 1$、$3$和$4.5$。值$4.5$是表格本身的优势比。深色条标记观测值$12$。均值分别为$8.5$、$11.2$和$12.1$。
:::

::: example ex:smod-normal-given-squares (给定平方和的正态样本)
对来自$N(m, \sigma^2)$的样本（$n \ge 2$），指数为$\theta U + \zeta T$，其中$U = \sum_i x_i$，$\theta = m/\sigma^2$，$T = \sum_i x_i^2$，$\zeta = -\frac{1}{2\sigma^2}$。当$m = 0$时，分布律在旋转下不变，因此给定$T = t$后，样本在半径为$\sqrt t$的球面上服从均匀分布。于是$W = U/\sqrt{nT}$是单位球面上均匀点的一个坐标，其密度在$(-1, 1)$上正比于$(1 - w^2)^{(n-3)/2}$。对一般的$\theta$，给定$T = t$后$W$的条件密度正比于$e^{\theta \sqrt{nt} \, w} (1 - w^2)^{(n-3)/2}$，不含$\zeta$。
:::

当$\theta = 0$时，即变化率相同、处理无效或均值等于$0$时，给定$T$后$U$的分布律是完全已知的。第 4 章根据这一事实构造最佳无偏检验。

::: check chk:smod-conditional
1. 对两个泊松计数，已知总和为$6$，且$\theta = \ln 2$，求$X_1 = 6$的条件概率。
2. 在@ex:smod-table中交换两列，使得$X$统计失败情况。$\psi$会发生什么变化？
3. 为什么定理中的$\lambda(t, \cdot)$被归于模型的一条法则之下，而不是归于$\mu$？
:::
