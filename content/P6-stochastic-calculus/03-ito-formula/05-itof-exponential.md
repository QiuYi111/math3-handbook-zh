---
title: 随机指数
---

在普通微积分中，若连续函数$a$有有限变差，则方程$z(t) = 1 + \int_0^t z(s) \, da(s)$的解为$z = e^{a - a(0)}$。对于半鞅$X$，指数$e^{X - X_0}$不再适用：由伊藤公式可得$d e^{X} = e^{X} \, dX + \frac12 e^{X} \, d\langle X \rangle$，必须去掉第二项。

::: theorem thm:itof-exponential (随机指数)
设$X$为连续半鞅，并令
$$ \mathcal{E}(X)_t = \exp \Big( X_t - X_0 - \frac12 \langle X \rangle_t \Big) . $$ {#eq:itof-exponential}
1. $Z = \mathcal{E}(X)$解$Z_t = 1 + \int_0^t Z_s \, dX_s$，且它是唯一的连续半鞅解。
2. 若$X$是连续局部鞅，则$\mathcal{E}(X)$是正的连续局部鞅且为超级鞅，满足$\mathbb{E} \, \mathcal{E}(X)_t \le 1$。它为鞅当且仅当$\mathbb{E} \, \mathcal{E}(X)_t = 1$对所有$t$成立。
:::

::: proof
1. 令$Y = X - X_0 - \frac12 \langle X \rangle$，这是一个半鞅，满足$Y_0 = 0$，其鞅部分与$X$相同，且$\langle Y \rangle = \langle X \rangle$。对$e^y$应用伊藤公式，得
$$ e^{Y_t} = 1 + \int_0^t e^{Y_s} \, dY_s + \frac12 \int_0^t e^{Y_s} \, d\langle X \rangle_s = 1 + \int_0^t e^{Y_s} \, dX_s . $$
为唯一性，设$V$是另一个连续半鞅，且满足$V_t = 1 + \int_0^t V \, dX$。对$e^{-y}$应用伊藤公式得$d(Z^{-1}) = Z^{-1} (-dX + d\langle X \rangle)$。$V$与$Z^{-1}$的鞅部分分别为$\int V \, dM$和$-\int Z^{-1} \, dM$，故由@prop:itoi-stopping(2)得$d\langle V, Z^{-1} \rangle = -V Z^{-1} \, d\langle X \rangle$。由乘积法则，
$$ d(V Z^{-1}) = V Z^{-1} (-dX + d\langle X \rangle) + Z^{-1} V \, dX - V Z^{-1} \, d\langle X \rangle = 0 . $$
所以 $V Z^{-1} = V_0 Z_0^{-1} = 1$，和 $V = Z$。
2. 若$X$是局部鞅，则$\int Z \, dX$也是局部鞅，因此$Z$是正的连续局部鞅，且满足$Z_0 = 1$。由@prop:qvs-supermartingale(2)结合$c = 0$可知，它是下鞅（超鞅），所以$\mathbb{E} Z_t \le \mathbb{E} Z_0 = 1$。鞅的均值恒定。反之，若对所有$t$和$s < t$都有$\mathbb{E} Z_t = 1$，则$Z_s - \mathbb{E}[Z_t \mid \mathcal{F}_s] \ge 0$的均值为$0$，因此它几乎必然为零，于是$Z$是鞅。
:::

$\mathcal{E}(X)$是$X$的**随机指数**，也称Doléans-Dade指数。它是半鞅微积分中的指数：其微分为$d\mathcal{E}(X) = \mathcal{E}(X) \, dX$。对于$X = \sigma B + \mu t$，它是$\exp(\sigma B_t + (\mu - \sigma^2/2) t)$，即第5章和第11章中的几何布朗运动：按均值计算，它按$\mu$的速率增长；而沿几乎每条路径，它按$\mu - \sigma^2/2$的速率增长。第7章将$\mathcal{E}$用作测度变换的密度，在那里，第2部分中的问题，即均值是否保持为$1$，是核心问题。

::: proposition prop:itof-exp-bm (布朗运动的指数鞅)
对于每一个实数$\theta$，过程$\mathcal{E}(\theta B)_t = \exp(\theta (B_t - B_0) - \theta^2 t/2)$是鞅。
:::

::: proof
由@thm:itof-exponential(2)可知，只需证明均值为$1$。变量$B_t - B_0$服从均值为$0$、方差为$t$（@def:brown-brownian）的正态分布，因此配方得$\theta y - y^2/(2t) = -(y - \theta t)^2/(2t) + \theta^2 t/2$，
$$ \mathbb{E} \, e^{\theta (B_t - B_0)} = \frac{1}{\sqrt{2\pi t}} \int_{\mathbb{R}} e^{\theta y - y^2/(2t)} \, dy = e^{\theta^2 t/2} . $$
所以对所有$t$，$\mathbb{E} \, \mathcal{E}(\theta B)_t = 1$成立。
:::

平均值保持$1$，然而几乎每条$\mathcal{E}(B)$路径都趋向于$0$。$\mathcal{E}(B)_t = e^{B_t - t/2}$在$B_0 = 0$中的中位数是$e^{-t/2}$，因为$B_t$的中位数为$0$；在$t = 4$时变为$0.1353$，而平均值为$1$。平均值由罕见的高升路径所带动。@fig:itof-exponential展示了这一点，而@exr:itof-exp-sup计算了最大值的规律：$\mathbb{P}(\sup_t \mathcal{E}(B)_t \ge a) = 1/a$对于$a \ge 1$。

::: figure fig:itof-exponential {fig=p6-itof-exponential width=0.95}
(a) 八条 $\mathcal{E}(B)_t = e^{B_t - t/2}$ 在 $[0, 4]$ 上的路径；其中大多数接近 $0$，有一条略微高于 $3$。 (b) $\mathcal{E}(B)_t$ 在 $4000$ 路径上的样本均值（实线）和中位数 $e^{-t/2}$（虚线），中位数下降至 $0.1353$。样本均值始终在两个标准误差 $((e^t - 1)/4000)^{1/2}$ 范围内保持在 $1$（$0.116$ 在 $t = 4$，此时样本均值为 $0.87$）。
:::

对任意$\theta$，$\theta B$的指数都是鞅；有界的循序可测过程$H$所对应的$\int H \, dB$的指数也是鞅（@exr:itof-exp-bounded）。对于无界的$H$，这一性质可能不成立。第3.6节中的倒距离是一个正的局部鞅，其均值会下降，因此它是随机指数，并且是严格局部鞅。事实上，由@thm:itof-exponential(1)可知，每个满足$N_0 = 1$的正连续局部鞅$N$都可写成$\mathcal{E}(L)$，其中$L = \int N^{-1} \, dN$。这是因为方程$N = 1 + \int N \, dL$的解唯一。

::: check chk:itof-exponential
1. 计算$\mathcal{E}(X)$，其中$X_t = 2 B_t + t$，并写出其微分。
2. 证明：对连续半鞅$X$和$Y$，$\mathcal{E}(X) \, \mathcal{E}(Y) = \mathcal{E}(X + Y + \langle X, Y \rangle)$成立。
:::
