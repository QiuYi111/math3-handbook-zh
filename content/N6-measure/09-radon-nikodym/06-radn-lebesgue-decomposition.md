---
title: 勒贝格分解
---

一个测度不必关于$\mu$绝对连续，也不必与之奇异。测度$\delta_0 + m$在$\mathbb{R}$上既不关于$m$绝对连续，又不与之奇异，但它可以分解为一部分绝对连续和一部分奇异的部分。这种情况总是如此。

::: theorem thm:radn-lebesgue-decomposition (勒贝格分解)
设$\mu$和$\nu$是$(X, \mathcal{A})$上的σ-有限测度。存在唯一的测度$\nu_a$和$\nu_s$，满足
$$ \nu = \nu_a + \nu_s , \qquad \nu_a \ll \mu , \qquad \nu_s \perp \mu . $$
:::

::: proof
设 $\rho = \mu + \nu$，一个σ-有限测度。由于 $\mu \ll \rho$，由 @thm:radn-radon-nikodym得 $u = \frac{d\mu}{d\rho} \ge 0$。设 $S = \{u = 0\}$，并定义 $\nu_s(A) = \nu(A \cap S)$ 和 $\nu_a(A) = \nu(A \setminus S)$。则 $\mu(S) = \int_S u \, d\rho = 0$ 且 $\nu_s(X \setminus S) = 0$，因此 $\nu_s \perp \mu$。若 $\mu(A) = 0$，则 $\int_A u \, d\rho = 0$，故在 $A$ 上几乎处处有 $u = 0$ $\rho$（@prop:lint-zero-ae）。由于 $u > 0$ 在 $A \setminus S$ 上成立，此集合是 $\rho$-零集，因而也是 $\nu$-零集，且 $\nu_a(A) = 0$。所以 $\nu_a \ll \mu$。

对于唯一性，设$\nu = \lambda_a + \lambda_s$是另一个这样的和，其中$\mu(S') = 0$和$\lambda_s(X \setminus S') = 0$。令$T = S \cup S'$，则$\mu(T) = 0$。对于$A \in \mathcal{A}$，$\nu_a(A \cap T) = \lambda_a(A \cap T) = 0$和$\nu_s(A \setminus T) = \lambda_s(A \setminus T) = 0$。因此$\nu_s(A) = \nu(A \cap T) = \lambda_s(A)$和$\nu_a(A) = \nu(A \setminus T) = \lambda_a(A)$。
:::

这对$(\nu_a, \nu_s)$是$\nu$关于$\mu$的**勒贝格分解**。由@thm:radn-radon-nikodym知，$\nu_a = g \cdot \mu$对某个$g \ge 0$成立，所以
$$ \nu(A) = \int_A g \, d\mu + \nu_s(A) . $$ {#eq:radn-lebesgue-decomposition}

在直线上取$\mu = m$时，奇异部分还可以进一步分解。定义在$\mathbb{R}$上的**奇异连续测度**是波莱尔测度$\lambda$，它满足$\lambda \perp m$，且对每个点$x$都有$\lambda(\{x\}) = 0$。若它在有界集上有限，则其分布函数是连续的。康托测度就是一个例子（@ex:radn-lebesgue-dirac-cantor）。

::: proposition prop:radn-line-decomposition (直线上测度的三个部分)
设$\nu$是$\mathbb{R}$上的波莱尔测度，且在每一有界集上有限。则$\nu = \nu_{ac} + \nu_{sc} + \nu_d$，其中$\nu_{ac} \ll m$，$\nu_{sc}$是奇异连续测度，且$\nu_d = \sum_{x \in D} \nu(\{x\}) \delta_x$，这里$D = \{x : \nu(\{x\}) > 0\}$。这三个部分都是唯一的。
:::

::: proof
测度$\nu$是σ-有限的，因为$\nu([-k, k]) < \infty$。集合$D \cap [-k, k]$中，质量至少为$\frac1j$的点至多有$j \nu([-k, k])$个，所以$D$是可数的。关于$m$作勒贝格分解$\nu = \nu_a + \nu_s$，并令$\nu_{ac} = \nu_a$。由于$\nu_a$不给点分配质量，$\nu_s$的原子就是$\nu$的原子。因此$\nu_d(A) = \nu_s(A \cap D)$，而$\nu_{sc}(A) = \nu_s(A \setminus D)$是奇异连续测度。关于唯一性，$\nu_{sc} + \nu_d \perp m$，所以由@thm:radn-lebesgue-decomposition得$\nu_{ac} = \nu_a$，而$\nu_d$由各点的质量确定。
:::

@fig:radn-decomposition用分布函数画出了一个概率测度在$[0, 1]$上的三个部分。$F$的跳跃部分给出$\nu_d$，康托阶梯给出$\nu_{sc}$，其余光滑部分给出$\nu_{ac}$。

::: figure fig:radn-decomposition {fig=n6-radn-decomposition width=0.95}
定义在$[0, 1]$上的分布函数$F(x) = 0.4 x^2 + 0.35 c(x) + 0.15 \cdot \mathbf{1}_{[0.5, 1]}(x) + 0.1 \cdot \mathbf{1}_{[0.8, 1]}(x)$，其中$c$是康托函数，以及它的三个部分。绝对连续部分的密度为$0.8 x$。奇异连续部分为$0.35 \mu_c$。原子部分在$0.5$处有质量$0.15$，在$0.8$处有质量$0.1$。
:::

::: check chk:radn-lebesgue-decomposition
1. 求$\nu = \delta_0 + \delta_1$相对于$\mu = \delta_0 + m$的勒贝格分解。
2. 对@fig:radn-decomposition中的测度，求$\nu_{ac}([0, \frac12])$、$\nu_{sc}([0, \frac12])$和$\nu_d([0, \frac12])$。
3. 在定理的证明中，为何每一个$\rho$-零集也是$\nu$-零集？
:::
