---
title: Karhunen-Loève 展开
---

协方差为$\Sigma$的高斯向量，在$\Sigma$的特征向量构成的基下的坐标相互独立（@thm:spectral-real）。$[0, 1]$上的过程也有同样的性质，只是用函数代替向量，用积分代替矩阵乘积。本节中，$L^2$是$[0, 1]$上的平方可积函数空间。

::: proposition prop:gpr-mercer (梅瑟定理) {lean="none: Mercer's theorem is not in Mathlib"}
设$K$是$[0, 1]$上的连续协方差函数。则存在有限个或可数个数$\lambda_1 \ge \lambda_2 \ge \cdots > 0$和连续函数$e_1, e_2, \ldots$，它们构成$L^2$中的标准正交系，并满足
$$ \int_0^1 K(s, t) \, e_k(t) \, dt = \lambda_k e_k(s) , \qquad K(s, t) = \sum_k \lambda_k e_k(s) e_k(t) , $$ {#eq:gpr-mercer}
其中级数在$[0, 1]^2$上绝对且一致收敛。
:::

这是梅瑟1909年的定理@mercer1909。这里不予证明。@exr:gpr-mercer给出了从紧自伴算子的谱定理出发的步骤。取$s = t$并再积分一次，@eq:gpr-mercer给出
$$ \int_0^1 K(t, t) \, dt = \sum_k \lambda_k . $$ {#eq:gpr-trace}

::: theorem thm:gpr-karhunen-loeve (Karhunen-Loève 定理) {lean="none: the proof rests on Mercer's theorem, which is not in Lean yet"}
设$K$是定义在$[0, 1]$上的连续协方差函数，其中$\lambda_k$和$e_k$如@prop:gpr-mercer所述。

1. 设$(X_t)_{0 \le t \le 1}$是协方差为$K$、路径几乎必然连续的高斯过程，均值为零。则变量
$$ Z_k = \frac{1}{\sqrt{\lambda_k}} \int_0^1 X_t \, e_k(t) \, dt $$ {#eq:gpr-coefficients}
是相互独立且服从标准正态分布的，且
$$ \sup_{0 \le t \le 1} \mathbb{E}\Big[ \Big( X_t - \sum_{k \le n} \sqrt{\lambda_k} \, Z_k \, e_k(t) \Big)^2 \Big] = \sup_{0 \le t \le 1} \sum_{k > n} \lambda_k e_k(t)^2 \to 0 . $$ {#eq:gpr-kl}
2. 反之，设$Z_1, Z_2, \ldots$相互独立且服从标准正态分布。对每个$t$，级数$\sum_k \sqrt{\lambda_k} Z_k e_k(t)$在均方意义下收敛，其部分和构成协方差为$K$、均值为零的高斯过程。
:::

第1部分中的级数是$X$的 **Karhunen-Loève 展开**。

::: proof
我们两次用到同一个事实。若均值为零的正态变量$V_m$几乎必然或均方收敛到$V$，且$\operatorname{Var} V_m \to v$，则$V \sim \mathcal{N}(0, v)$，其中$\mathcal{N}(0, 0)$是常数$0$的分布。为看出这一点，让$m \to \infty$在$\mathbb{E}[e^{iuV_m}] = e^{-u^2 \operatorname{Var}(V_m)/2}$的两边都成立。

1. 对于路径不连续的那些零测集，规定$X = 0$。@eq:gpr-coefficients中的积分是黎曼和$R_{k,m} = \frac1m \sum_{j=1}^{m} X_{j/m} e_k(j/m)$的极限，因此$Z_k$是随机变量。当$K$时，由于$e_k$连续，对$m \to \infty$，
$$ \mathbb{E}[R_{k,m} R_{l,m}] \to \int_0^1 \!\! \int_0^1 K(s, t) e_k(s) e_l(t) \, ds \, dt = \lambda_k \mathbf{1}\{k = l\} , \qquad \mathbb{E}[X_t R_{k,m}] \to \lambda_k e_k(t) . $$
考虑$X_t$、$Z_1, \ldots, Z_n$的线性组合$V$。它是$X_t$和$\lambda_k^{-1/2} R_{k,m}$的同样线性组合$V_m$的极限。这些组合均值为零，服从正态分布或为常数，且方差收敛。因此$V$服从正态分布或为常数，方差取极限值。由@prop:lind-gaussian-linear，向量$(X_t, Z_1, \ldots, Z_n)$是高斯向量，且
$$ \mathbb{E}[Z_k Z_l] = \mathbf{1}\{k = l\} , \qquad \mathbb{E}[X_t Z_k] = \sqrt{\lambda_k} \, e_k(t) . $$
第一个等式说明$Z_k$独立且服从标准正态分布（@prop:lind-uncorrelated-independent）。结合两个等式，展开平方可得@eq:gpr-kl中的均值为$K(t, t) - \sum_{k \le n} \lambda_k e_k(t)^2$。它等于$\sum_{k > n} \lambda_k e_k(t)^2$，并由@prop:gpr-mercer一致趋于$0$。

2. 设$S_n(t)$为部分和。对$m < n$，有$\mathbb{E}[(S_n(t) - S_m(t))^2] = \sum_{m < k \le n} \lambda_k e_k(t)^2$，因此部分和在均方意义下是柯西序列，并有极限$X_t$。每个组合$\sum_i a_i X_{t_i}$都是$\sum_i a_i S_n(t_i)$在均方意义下的极限，因此它服从正态分布或为常数。最后$\mathbb{E}[X_s X_t] = \lim_n \sum_{k \le n} \lambda_k e_k(s) e_k(t) = K(s, t)$。
:::

定理并未断言级数几乎在每条路径上都一致收敛。第10章证明了级数@eq:gpr-wiener-series几乎在每条路径上一致收敛，因此桥的展开也有这一性质。

::: example ex:gpr-bridge-expansion (用正弦级数表示桥)
设$K(s, t) = \min(s, t) - st$，设$f$连续且$u(s) = \int_0^1 K(s, t) f(t) \, dt$。则
$$ u(s) = (1 - s) \int_0^s t f(t) \, dt + s \int_s^1 (1 - t) f(t) \, dt . $$
所以$u(0) = u(1) = 0$，求两次导数得$u'' = -f$。若$u = \lambda f$且$\lambda > 0$，则$\lambda f'' = -f$且$f(0) = f(1) = 0$，因此$f$是$\sin(k \pi t)$的倍数，其中$k \ge 1$且$\lambda = 1/(k^2 \pi^2)$。反之，对$f = \sin(k \pi t)$，函数$f/(k^2\pi^2)$的二阶导数为$-f$，两端值均为$0$，与$u$相同，因此两者相等。@prop:gpr-mercer的列表包含所有这些函数。若$f$与所有$e_k$正交，则由@eq:gpr-mercer得$u = 0$。因此
$$ e_k(t) = \sqrt2 \sin(k \pi t) , \qquad \lambda_k = \frac{1}{k^2 \pi^2} , \qquad X_t = \sqrt2 \sum_{k \ge 1} Z_k \frac{\sin(k \pi t)}{k \pi} . $$ {#eq:gpr-bridge-series}
这里@eq:gpr-trace等于$\frac16 = \sum_k 1/(k^2 \pi^2)$，这就是欧拉的$\sum 1/k^2 = \pi^2/6$。

现在设$B$是$[0, 1]$上的布朗运动，并设$Z_0 = B_1$。由@prop:gpr-bridge，$B_t = t Z_0 + X_t$，其中桥$X$与$Z_0$独立。所以对每个$t$，在均方意义下，
$$ B_t = t Z_0 + \sqrt2 \sum_{k \ge 1} Z_k \frac{\sin(k \pi t)}{k \pi} , $$ {#eq:gpr-wiener-series}
其中$Z_0, Z_1, \ldots$独立，且服从标准正态分布
:::

布朗运动本身的 Karhunen-Loève 展开与上面不同。它的函数和数为
$$ e_k(t) = \sqrt2 \sin\big( (k - \tfrac12) \pi t \big) , \qquad \lambda_k = \frac{1}{(k - \frac12)^2 \pi^2} \qquad (k \ge 1) , $$ {#eq:gpr-brownian-eigen}
这由同样的方法得到（@exr:gpr-eigenvalues）。总和$\int_0^1 \mathbb{E}[B_t^2] \, dt = \frac12$是各个$\lambda_k$之和。第一项$4/\pi^2 \approx 0.405$占它的$81$%，前四项合计占$95$%，前$50$项合计占$99.6$%（@fig:gpr-karhunen）。

::: figure fig:gpr-karhunen {fig=p4-gpr-karhunen width=1.0 panels=2}
$[0, 1]$上的布朗运动。（a）前四个特征函数$e_1, \ldots, e_4$。（b）用numpy种子$5$模拟的一条路径，包含其展开式的前$50$项，以及前$4$项之和。
:::

::: check chk:gpr-karhunen
1. 对于$K(s, t) = 1$，数$\lambda_k$和函数$e_k$是什么？
2. 哪一节的假设使@eq:gpr-coefficients中的积分有意义？
3. 为什么@eq:gpr-wiener-series和@eq:gpr-brownian-eigen不矛盾？
:::
