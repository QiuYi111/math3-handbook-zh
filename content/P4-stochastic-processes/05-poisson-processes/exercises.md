---
title: 练习
---

::: exercise exr:ppp-clarke-three {level=1}
将克拉克的$576$计数建模为独立的$\operatorname{Poisson}(0.9323)$随机变量。求恰好被击中$3$次的正方形的期望个数及其标准差。观测到的个数$35$与均值相差多少个标准差？
:::

::: exercise exr:ppp-quake-month {level=1}
设大地震构成一个泊松过程，速率为每年$15.2$次。求一个月内没有地震的概率、$90$天内没有地震的概率，以及平均间隔天数。
:::

::: exercise exr:ppp-sum {level=1}
设$(N_t)$和$(N'_t)$是直线上两个相互独立的泊松过程，速率分别为$\lambda$和$\lambda'$。用定义证明$(N_t + N'_t)$是速率为$\lambda + \lambda'$的泊松过程。已知$N_1 + N'_1 = n$时，$N_1$的分布是什么？
:::

::: exercise exr:ppp-conditional {level=2}
@prop:ppp-conditional的逆命题。设$\kappa$有限，给定$\kappa$，令$\kappa$个点相互独立，且都服从分布$\mu$。设$0 < p = \mu(A) < 1$、$q = 1 - p$和$H(x) = \mathbb{E}[(1 - x)^\kappa]$对$x \in [0, 1]$成立。

1. 证明 $\mathbb{E}[(1 - x)^{N(A)} (1 - y)^{N(A^c)}] = H(px + qy)$。
2. 设$N(A)$与$N(A^c)$相互独立。证明：对$u \in [0, p]$和$v \in [0, q]$，有$H(u + v) = H(u) H(v)$。由此推出$\kappa$服从泊松分布。
:::

::: exercise exr:ppp-thinning {level=2}
对@thm:ppp-existence的证明中构造的过程，利用计数证明@prop:ppp-thinning。先设$\Lambda(S) < \infty$，证明各对$(X_i, \varepsilon_i)$相互独立，且在$S \times \{0, 1\}$上服从同一分布。
:::

::: exercise exr:ppp-polar {level=2}
设$N$是$\mathbb{R}^2$上的速率为$\lambda$的齐次泊松过程。

1. 证明各点到原点的距离具有强度$2 \pi \lambda r \, dr$，并且角度是$[0, 2\pi)$上相互独立的均匀标记。
2. 用这一点，按到原点距离的顺序对圆盘内的点进行抽样。
3. 在$\mathbb{R}^3$中，求到最近点的距离的分布和均值。
:::

::: exercise exr:ppp-time-change {level=2}
证明@prop:ppp-time-change的第 1 部分。对$0 < y < m(\infty)$使用$g(y) = \min\{t : m(t) \ge y\}$。然后求第一个点$T_1$的分布。
:::

::: exercise exr:ppp-compound-sum {level=2}
设$(X_t)$是复合泊松过程，满足$\mathbb{E}[\xi_1^2] < \infty$。

1. 用@thm:ppp-campbell证明$\operatorname{Cov}(X_s, X_t) = \lambda \min(s, t) \, \mathbb{E}[\xi_1^2]$。
2. 再次求$X_t$的均值和方差，这次对$N_t$取条件。
3. 对@ex:ppp-ruin中的索赔，求一年内总索赔额的均值和标准差，以及$X_6$与$X_{12}$的相关系数。
:::

::: exercise exr:ppp-largest {level=2}
索赔的分布函数为$F$，到达速率为$\lambda$。证明到时刻$t$为止，最大索赔不超过$y \ge 0$的概率为$\exp(-\lambda t (1 - F(y)))$。对@ex:ppp-ruin中的索赔，求一年中最大索赔的中位数。
:::

::: exercise exr:ppp-gamma {level=2}
对@ex:ppp-gamma中的过程$(X_t)$，设$\varphi_t(u) = \mathbb{E}[e^{iuX_t}]$，$t > 0$。

1. 证明 $\varphi_t'(u) = \frac{it}{1 - iu} \varphi_t(u)$ 和 $\varphi_t(0) = 1$。
2. 证明$\operatorname{Gamma}(t, 1)$的特征函数满足同一方程。由此推出$X_t$的分布。
:::

::: exercise exr:ppp-coal-year {level=2 compute=true}
对煤炭数据拟合一个两层速率模型，其变化发生在某一年年初，年份为$1852, \ldots, 1962$。使用@eq:ppp-profile。给出最佳年份、两个速率以及相对于恒定速率的增益，并与@ex:ppp-coal比较。列出增益与最佳值相差不超过$2$的年份。
:::

::: exercise exr:ppp-existence {level=3}
在$[0, \infty)$上的齐次泊松点过程的基础上，构造$\mathbb{R}$上的每个泊松点过程：找一个可测映射$g \colon [0, \Lambda(\mathbb{R})) \to \mathbb{R}$，它把勒贝格测度推到 σ-有限测度$\Lambda$。对质量有限的各部分，使用分位数函数（@thm:quantile-transform）。
:::

::: exercise exr:ppp-lines {level=3}
对$p \in \mathbb{R}$和$\theta \in [0, \pi)$，设$\ell(p, \theta)$为直线$\{x : x_1 \cos\theta + x_2 \sin\theta = p\}$。令各对$(p, \theta)$构成强度为$\lambda \, dp \, d\theta$的泊松点过程。

1. 求与以原点为圆心、半径为$r$的圆盘相交的直线数量的分布。
2. 用@thm:ppp-mapping证明直线的分布在平移下不变。
3. 证明穿过长度为$L$的线段的直线数量服从分布$\operatorname{Poisson}(2 \lambda L)$。
:::

::: exercise exr:ppp-size-bias {level=3}
设$N$是满足$\Lambda(S) < \infty$的泊松点过程，设$B$是 Borel 集，$g \colon S \times \mathbb{N} \to [0, \infty)$可测。

1. 将@thm:ppp-campbell的第 1 部分推广到$\mathbb{E}\big[\sum_i g(X_i, N(B))\big] = \int \mathbb{E}\big[g(x, N(B) + \mathbf{1}_B(x))\big] \, \Lambda(dx)$。
2. 随机取一次击中伦敦的位置。证明该模型预测其所在的正方形内被击中$1 + \lambda \approx 1.93$次；这里是指比值$\mathbb{E}[N(B)^2] / \mathbb{E}[N(B)]$的意义。与克拉克的表格比较。最后一类是一个正方形，$537$次击中就是它的计数。
:::

::: exercise exr:ppp-lundberg {level=3}
设索赔服从$(0, \infty)$上的任意分布，均值为$\mu$，并设$c > \lambda \mu$。假设对某个$R > 0$，有$\lambda (\mathbb{E}[e^{R \xi_1}] - 1) = cR$。

1. 最多存在一个这样的 $R$。
2. 破产的概率至多为$e^{-Ru}$。
3. 当所有索赔都等于$1$，且$\lambda = 1$、$c = 1.25$时，求$R$。将$u = 5$的界与@ex:ppp-ruin比较。
:::

::: exercise exr:ppp-kingman {level=4 source=kingman1993}
金曼的书讨论了一般空间上的泊松过程。设$(S, \mathcal{S})$为可测空间，$\Lambda$为其上的 σ-有限测度。用计数@eq:ppp-counts和@def:ppp-poisson的两个性质来定义泊松过程，并把其中的$\mathcal{B}(S)$换为$\mathcal{S}$。

1. 证明@thm:ppp-existence中的哪些步骤无需修改？
2. 设对角线 $\{(x, y) : x = y\}$属于 $\mathcal{S} \otimes \mathcal{S}$，且 $\Lambda$无原子 $\{x\}$。证明从步骤 1 和 2 中得到的过程点几乎必然互不相同。
3. 设$\mathcal{S}$包含$\mathbb{R}$的所有可数子集及其补集。证明对角线不在$\mathcal{S} \otimes \mathcal{S}$中。
:::

::: exercise exr:ppp-horse-kicks {level=4 source=bortkiewicz1898}
兰兰给出普鲁士军队按军团和年份统计的被马踢死的人数。在十个军团持续$20$年，共计$200$个军团年期间，发生$0, 1, 2, 3, 4$次死亡的案例有$109, 65, 22, 3, 1$例。

1. 与均值相同的泊松分布进行比较。
2. 假设军团$j$有它自己每年的速率$r_j$，并随机抽取一个军团年。证明其计数的方差等于均值加上速率的方差。
3. 样本方差对速率的离散程度说明了什么？
4. 查阅原始文献，求出各军团的总数。本章的哪个定理给出了它们的分布？它们为第 3 部分补充了什么？
:::

::: exercise exr:ppp-lean-sum {level=2 lean=true}
Mathlib 中给出了两个泊松分布的卷积为 `ProbabilityTheory.poissonMeasure_conv_poissonMeasure`。证明关于两个变量的 @lem:ppp-poisson-sum。

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} [IsProbabilityMeasure P]
    {X Y : Ω → ℕ} (a b : NNReal) (hX : Measurable X) (hY : Measurable Y)
    (hXY : IndepFun X Y P) (ha : P.map X = poissonMeasure a)
    (hb : P.map Y = poissonMeasure b) :
    P.map (X + Y) = poissonMeasure (a + b) := by
  sorry
```
:::
