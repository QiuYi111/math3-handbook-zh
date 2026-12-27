---
title: 链接：切比雪夫多项式与共轭梯度法
---

在二次函数上，本章中的每种方法都将矩阵的多项式作用于第一项误差。C1 和 C3 找到最佳这样的多项式，从而给出了加速的另一种视角。后续章节不依赖本节内容。

## 方法作为多项式 {#sec:nest-link-cg link=C1,C3}

设 $f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$，其中 $A$关于其特征值在 $[\mu, L]$和 $0 < \mu < L$上对称。则 $\nabla f(x) = A(x - x^*)$。采用模型 @def:nest-first-order-model的方法，并代入 $e_0 = x_0 - x^*$。通过对 $k$进行归纳，梯度 $\nabla f(y_j)$满足 $j < k$，位于由 $A e_0, \dots, A^k e_0$张成的克雷洛夫子空间中，因此 @eq:nest-krylov成立。
$$ x_k - x^* = p_k(A) \, e_0 , \qquad \deg p_k \le k , \quad p_k(0) = 1 . $$ {#eq:nest-poly}
这是@thm:itm-cg-chebyshev证明的第一步。以步长$1/L$进行梯度下降法具有$p_k(\lambda) = (1 - \lambda/L)^k$。含重球项的方法具有$p_{k+1} = (1 + \beta - \alpha\lambda) p_k - \beta p_{k-1}$，与$p_0 = p_{-1} = 1$相关，$2 \times 2$块@eq:nest-block。由于$A$具有正交特征基且$f(x) - f^* = \frac12 (x - x^*)^{\mathsf T} A (x - x^*)$，
$$ f(x_k) - f^* \le \max_{\mu \le \lambda \le L} p_k(\lambda)^2 \, \bigl( f(x_0) - f^* \bigr) . $$ {#eq:nest-poly-bound}
那么问题就是：一个具有$p(0) = 1$的多项式在$[\mu, L]$上可以多小？

### 切比雪夫的答案

切比雪夫多项式 $T_k$ 的 N3（在 C1 中为 @def:bap-chebyshev-t）在 $\lvert T_k \rvert \le 1$ 上有定义，并在 $[-1, 1]$ 外部快速增长。映射 $y(\lambda) = (L + \mu - 2\lambda)/(L - \mu)$ 将 $[\mu, L]$ 映射到 $[-1, 1]$，并将 $0$ 映射到 $\sigma = (\kappa + 1)/(\kappa - 1) > 1$。该多项式
$$ c_k(\lambda) = \frac{T_k(y(\lambda))}{T_k(\sigma)} $$ {#eq:nest-chebyshev}
次数为$k$，在$0$处取值$1$，且在$[\mu, L]$上满足$\lvert c_k \rvert \le 1/T_k(\sigma)$。由最小性性质（@thm:bap-chebyshev-minimal，形式为@eq:cit-chebyshev-p的C3），不存在次数不超过$k$且具有$p(0) = 1$的其他多项式，在该处的最大值更小。@thm:itm-cg-chebyshev的证明计算了$\sigma + \sqrt{\sigma^2 - 1} = (\sqrt\kappa + 1)/(\sqrt\kappa - 1)$，所以
$$ \frac{1}{T_k(\sigma)} \le 2 \Bigl( \frac{\sqrt\kappa - 1}{\sqrt\kappa + 1} \Bigr)^k . $$ {#eq:nest-chebyshev-bound}
这是重球项在@thm:nest-heavy-ball-quadratic中的因子。其平方是下界@thm:nest-lower-strong的因子，其最坏函数为二次函数。因此，在二次函数上该因子无法改进。@fig:nest-chebyshev展示了$c_8$在$\kappa = 100$经过八次梯度步之后的情形。

::: figure fig:nest-chebyshev {fig=c4-nest-chebyshev width=0.8}
$c_8$的@eq:nest-chebyshev次多项式用于$[\mu, L] = [1, 100]$，以及经过八步梯度迭代、步长为$1/L$的$(1 - \lambda/100)^8$次多项式。在$[1, 100]$上方的阴影带内，$c_8$在九个点处达到$\pm 0.386$。梯度多项式在$\lambda = 1$（点）处为$0.923$。
:::

表格给出了函数$\lvert p_8 \rvert$在$[1, 100]$上的最大值。上界@eq:nest-chebyshev-bound为$2 (9/11)^8 = 0.402$。

| 方法 | $\max_{[1, 100]} \lvert p_8 \rvert$ |
| --- | --- |
| 梯度下降法，步长 $1/L$ | $0.923$ |
| 动量恒定，@alg:nest-agd-strong | $0.775$ |
| 重球 @thm:nest-heavy-ball-quadratic | $3.12$ |
| 切比雪夫多项式 $c_8$ | $0.386$ |

重球具有正确的因子$9/11$，但起始条件不佳。在$\lambda = L$处，其块具有双重特征值$-9/11$，递推关系给出$p_k(L) = (1 + 20k/11)(-9/11)^k$，该结果在$k = 8$处为$3.12$。因子$k$来自一个若尔当块，因此谱半径（@thm:man-gelfand）仅在极限情况下给出收敛速率。

### 切比雪夫迭代法与动量法

多项式$c_k$满足三项递推关系$T_k$，C3将其转化为切比雪夫迭代（@def:cit-chebyshev-iteration）。借助$\gamma = 2/(\mu + L)$和$r_k = -\nabla f(x_k)$，其步长为
$$ x_{k+1} = x_k - \omega_{k+1} \gamma \, \nabla f(x_k) + (\omega_{k+1} - 1)(x_k - x_{k-1}) , $$ {#eq:nest-chebyshev-step}
一个重球步长 @eq:nest-heavy-ball，配合 $\alpha_k = \omega_{k+1} \gamma$ 和 $\beta_k = \omega_{k+1} - 1$，它们随 $k$ 变化。权重 $\omega_{k+1} = 1/\bigl( 1 - \omega_k/(4\sigma^2) \bigr)$ 初始为 $\omega_1 = 1$ 和 $\omega_2 = 1/\bigl( 1 - 1/(2\sigma^2) \bigr)$，从 $\omega_2$ 起逐渐减小至该映射的固定点 $\omega_\infty = 2(\kappa + 1)/(\sqrt\kappa + 1)^2$。在极限情况下
$$ \beta_\infty = \omega_\infty - 1 = \Bigl( \frac{\sqrt\kappa - 1}{\sqrt\kappa + 1} \Bigr)^2 , \qquad \alpha_\infty = \omega_\infty \gamma = \frac{4}{(\sqrt L + \sqrt\mu)^2} , $$
@thm:nest-heavy-ball-quadratic的参数。因此，Polyak 的重球法是带有系数固定在其极限值的 Chebyshev 迭代法。固定系数会失去最佳初始值，如表所示。

两种方法都需要$\mu$和$L$，多项式视角仅适用于二次函数。Nesterov的方法对每一个$L$-光滑、$\mu$-强凸函数都能保持其收敛速度。它以指数中的一个常数为代价：其对差距的保证因子为$1 - 1/\sqrt\kappa$，而$c_k$在@eq:nest-poly-bound中的因子约为$1 - 4/\sqrt\kappa$。

### 共轭梯度法

A2 的共轭梯度法针对手头的矩阵而非区间选择最优多项式。由@thm:nla-cg-optimal，其$x_k$在 Krylov 空间上极小化$\lVert x - x^* \rVert_A$。因此它至少和$c_k$一样好，从而给出@eq:itm-cg-bound。

- 共轭梯度法在不知$\mu$和$L$的情况下达到切比雪夫速率。
- 当特征值形成聚类时，它们的速度会更快。具有$m$个不同特征值的多项式，其根为$e_m = 0$。在@eq:gdes-valley上，该方法从任意初始值出发，在$2$步内结束，而常量动量法需要$84$步，来自$(1, 1)$（`TestCounts`检查了$84$）。
- 他们仅适用于二次函数，因为证明中使用了所有梯度都是一个矩阵像的事实。非线性变体会失去最优性 [@nocedal2006, 第5章]。

::: check chk:nest-link-cg
设 $\mu = 1$ 和 $L = 4$。写出 $c_2$ 的 @eq:nest-chebyshev，并在 $[1, 4]$ 上求其最大值。将其与界 @eq:nest-chebyshev-bound 以及步长为 $2/(\mu + L)$ 的两个梯度步进行比较。然后找出两步 $h_0$ 和 $h_1$，使得以它们为步长的两个梯度步具有多项式 $c_2$。
:::
