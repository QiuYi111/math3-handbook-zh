---
title: 练习
---

::: exercise exr:sim-inverse-practice {level=1}
对每个分布，求分位数函数$F^{-1}$，并用逆变换法求$u = 0.25$的样本。

1. 密度 $f(x) = 2x$ 在 $[0, 1]$。
2. 柯西分布，其中$F(x) = \frac12 + \frac1\pi \arctan x$，定义在$\mathbb{R}$上。
3. Logistic 分布，其中$F(x) = 1 / (1 + e^{-x})$，定义在$\mathbb{R}$上。
:::

::: exercise exr:sim-lcg-hand {level=1}
运行生成器$x_{k+1} = a x_k \bmod 7$，从种子1开始，先用$a = 3$，再用$a = 2$。每种情况下找出周期。从种子0开始会怎样？在$\{1, \dots, 6\}$中，哪些乘数$a$会产生周期6？
:::

::: exercise exr:sim-discrete-order {level=1}
在$\{1, 2, 3, 4\}$上的分布，其中$p(k) = k / 10$。

1. 用@sec:sim-discrete的表格法画出$U = 0.35$和$U = 0.72$。
2. 求线性搜索在值按顺序 1, 2, 3, 4 检查时的平均比较次数，以及在值按顺序 4, 3, 2, 1 检查时的平均比较次数。
:::

::: exercise exr:sim-sample-size {level=1}
一次模拟要估计概率$p$，其值接近$0.3$。要使 95% 置信区间的半宽为$0.005$，需要多少样本？若要对所有$p$都适用，需要多少样本？半宽缩小一半时，样本数怎样变化？
:::

::: exercise exr:sim-chi-squared-hand {level=1}
某采样器按$\{0, 1, 2\}$上的分布$(0.5, 0.3, 0.2)$抽取了 1000 次，得到计数$(540, 280, 180)$。按@def:sim-chi-squared计算$X^2$。在水平$0.05$上，检验是否拒绝该分布？
:::

::: exercise exr:sim-alias-hand {level=2}
依照@alg:alias-method构建法则$\left(\frac12, \frac13, \frac1{12}, \frac1{12}\right)$在$\{0, 1, 2, 3\}$上的别名表，每组列表以最后一个元素作为Go语言的做法。用@eq:sim-alias-law验证该别名表是否符合该法则。
:::

::: exercise exr:sim-integral-transform {level=2}
证明@thm:inverse-transform的第2部分。对于$0 < u < 1$，设$y = F^{-1}(u)$。证明$F(y) = u$，并证明$\{F(X) \ge u\} = \{X \ge y\}$，从而得出$\mathbb{P}(F(X) \le u) = u$。
:::

::: exercise exr:sim-antithetic-square {level=2}
用$2n$个均匀数估算$\int_0^1 u^2 \, du = \frac13$。

1. 求普通估计量的方差。
2. 求具有$n$对的反向估计量的方差，以及两者的比值。
3. 对$h(u) = (u - \frac12)^2$重复操作。为什么@prop:sim-antithetic在这里无济于事？
:::

::: exercise exr:sim-metropolis-hand {level=2}
设$\pi(i) \propto i$在$\{1, 2, 3, 4\}$上。该提议以概率$\frac12$转移到$i - 1$或$i + 1$，超出$\{1, 2, 3, 4\}$的提议被拒绝。写出@alg:metropolis的转移矩阵。验证详细平衡，并说明为何链收敛于$\pi$。
:::

::: exercise exr:sim-ks-free {level=2}
证明@prop:sim-ks-free。将$X_k = F^{-1}(U_k)$用独立的均匀分布$U_k$（@thm:inverse-transform）表示，说明$F_n(x) = G_n(F(x))$，并说明$F$所有取值的上确界等于$[0, 1]$所有取值的上确界。
:::

::: exercise exr:sim-lean {level=2 lean=true}
在 Mathlib 中，`volume`在`ℝ`上是勒贝格测度，在`volume`下，均匀随机数$U$是`Set.Ioc 0 1`中的一个点。证明@thm:inverse-transform中需要测度的那一步：若$G$在$(0, 1]$和$F \le 1$上满足交换规则$G(u) \le x \iff u \le F(x)$，则使$G(U) \le x$成立的集合的测度为$F(x)$。

```lean
open MeasureTheory Set

example (F G : ℝ → ℝ) (hF : ∀ x, F x ≤ 1)
    (hG : ∀ u ∈ Ioc (0 : ℝ) 1, ∀ x, G u ≤ x ↔ u ≤ F x) (x : ℝ) :
    volume {u : ℝ | u ∈ Ioc 0 1 ∧ G u ≤ x} = ENNReal.ofReal (F x) := by
  sorry
```
:::

::: lean exr:sim-lean
:::

::: exercise exr:sim-envelope-compute {level=2 compute=true}
使用`examples/P1/sampling`中的函数`Reject`，用均匀提议分布对$\operatorname{Beta}(2, 4)$进行抽样：一次用正确的常数$M = 2.109375$，一次用$M = 1.5$，后者会在众数附近破坏@eq:sim-envelope。每次抽取$10^5$个样本，比较均值和距离$D_n$与上界$1.36 / \sqrt n$。第二种采样器遵循什么规律？
:::

::: exercise exr:sim-metropolis-compute {level=2 compute=true}
在@ex:sim-two-humps的两个峰上运行`examples/P1/sampling`的 Metropolis 链，分别取$w = 0.5$和$w = 2.5$，运行$2 \cdot 10^5$步。丢弃前 1000 步，将朴素标准误差与 20 个批次的`BatchMeans`误差进行比较。运行$n$个相关状态相当于$n_{\text{eff}} = n \, (\text{naive SE} / \text{batch SE})^2$个独立样本。计算两种步长下的$n_{\text{eff}}$。
:::

::: exercise exr:sim-rejection-general {level=3}
证明@thm:rejection-correct的两个推广。

1. 离散分布：设$p$和$q$为可数集上的分布，对所有$x$都有$p(x) \le M q(x)$。当$V M q(Y) \le p(Y)$时接受提议$Y \sim q$，其中$V$服从均匀分布。证明输出的分布为$p$，且接受率为$\frac1M$。
2. 未归一化的密度：设$\tilde f = c f$，其中含一个未知常数$c > 0$，以及$\tilde f \le \tilde M g$。当$V \tilde M g(Y) \le \tilde f(Y)$时接受。证明输出的密度为$f$，并求出接受率。
:::

::: exercise exr:sim-box-muller-full {level=3}
证明@thm:box-muller。写出逆映射$(z_1, z_2) \mapsto (u_1, u_2)$，其中$u_1 = e^{-(z_1^2 + z_2^2)/2}$、$u_2 = \theta / (2\pi)$，$\theta \in [0, 2\pi)$是$(z_1, z_2)$的角。计算其雅可比行列式，并利用@thm:jd-change-of-variables得到$(Z_1, Z_2)$的密度。
:::

::: exercise exr:sim-polar-method {level=3}
在@ex:sim-polar-method中，设$(V_1, V_2)$在去掉圆心的单位圆盘上均匀分布，并写出$V_1 = \sqrt S \cos \Theta$、$V_2 = \sqrt S \sin \Theta$。

1. 证明$S$在$(0, 1)$上是均匀分布的，$\Theta$在$[0, 2\pi)$上是均匀分布的，且它们相互独立。
2. 结合@thm:box-muller可得：极坐标法返回两个相互独立的标准正态数。
3. 证明每对输出所用的均匀数对的平均个数为$\frac4\pi$。
:::

::: exercise exr:sim-control-optimal {level=3}
证明@eq:sim-control。然后取$h(u) = e^u$、$c(u) = u$，其中$U$在$(0, 1)$上均匀分布。计算$b^*$和$\rho_{hc}^2$，并验证控制变量能消除 98% 的方差。
:::

::: exercise exr:sim-antithetic-monotone {level=3}
设$h$关于$\mathbb{E}[h(U)^2] < \infty$单调。证明$\operatorname{Cov}(h(U), h(1 - U)) \le 0$，这是@prop:sim-antithetic的最后一项结论。取$U$的一个独立副本$V$，考察$\big( h(U) - h(V) \big) \big( h(1 - U) - h(1 - V) \big)$的符号。
:::

::: exercise exr:sim-hastings {level=3}
设$\pi > 0$是有限集上的分布，$Q$是转移矩阵，当且仅当$Q(i, j) > 0$时有$Q(j, i) > 0$。从$i$出发，以概率$j$提出$Q(i, j)$，并以概率
$$ a(i, j) = \min\Big( 1, \frac{\pi(j) \, Q(j, i)}{\pi(i) \, Q(i, j)} \Big) . $$
证明该链满足关于$\pi$的细致平衡条件，因此由@prop:detailed-balance-stationary可知$\pi$是平稳分布。证明该算法只需知道$\pi$到常数倍。
:::

::: exercise exr:sim-importance {level=3}
重要性抽样。设$f$和$g$是密度，在$h f \ne 0$处有$g > 0$，并设$Y_1, \dots, Y_n$独立，密度为$g$。

1. 证明$\hat\theta = \frac1n \sum_k h(Y_k) f(Y_k) / g(Y_k)$是$\theta = \mathbb{E}_f[h(X)]$的无偏估计量，并求其方差。
2. 对于$h \ge 0$和$\theta > 0$，说明$g = h f / \theta$给出的方差为0。为什么程序不能使用这个$g$？
3. 设$p = \mathbb{P}(Z > 4) \approx 3.167 \cdot 10^{-5}$，其中$Z \sim \mathcal N(0, 1)$。取$g$为$\mathcal N(4, 1)$的密度，证明权重为$f(y) / g(y) = e^{8 - 4y}$。证明单项的方差为$e^{16} (1 - \Phi(8)) - p^2$。比较相对误差为 10% 时所需的样本数与简单估计量。
:::

::: exercise exr:sim-alias-split {level=3}
证明@alg:alias-method结束时表格正确，且最多有$n - 1$列的别名与它自身的值不同。提示：证明尚未完成的列的高度之和始终等于这些列的个数。
:::

::: exercise exr:sim-randu-planes {level=4}
本题研究 RANDU，即$x_{k+1} = 65539 \, x_k \bmod 2^{31}$，依据 Marsaglia [@marsaglia1968]。

1. 推导@eq:sim-randu-planes，并证明整数$c$是$-5, \dots, 9$之一。
2. 证明相邻的两个平面$9x - 6y + z = c$之间的距离为$1 / \sqrt{118}$。
3. 对独立的均匀随机变量$U_0, U_1, U_2$，和$S = 9 U_0 - 6 U_1 + U_2$的密度为$f_S$。解释为什么位于平面$c$上的 RANDU 三元组所占比例应接近$f_S(c)$。计算$f_S(-5)$和$f_S(2)$，并与@sec:sim-testing中$10^6$个三元组的计数 9356 和 111655 比较。
4. Marsaglia 证明了：对于模为$m$的任意线性同余生成器，其三元组位于至多$(6m)^{1/3}$个平行平面上。计算$m = 2^{31}$时的这个上界，并与 15 比较。
:::
