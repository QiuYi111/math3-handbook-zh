---
title: 练习
---

::: exercise exr:linm-spline-dim {level=1}
三次多项式样条有5个内部结点。它有多少个系数？写出它的截断幂基。具有相同结点的线性样条有多少个系数？
:::

::: exercise exr:linm-huber-value {level=1}
设$c = 1.5$，残差为$-4$、$-1$、$0.5$和$3$。计算$\sum_i \rho_c(r_i)$、值$\psi_c(r_i)$和IRLS权重$w_i = \min(1, c/\lvert r_i \rvert)$。
:::

::: exercise exr:linm-median-compute {level=1 compute=true}
设$y$是392辆完整汽车的燃油经济性。求$\sum_i \lvert y_i - q \rvert$的所有极小化点及最小值，并与均值处的值比较。然后求$\sum_i \rho_{0.1}(y_i - q)$的极小化点，并验证@thm:linm-quantile-minimizer的条件。
:::

::: exercise exr:linm-centring {level=2}
用另一种方法证明@thm:linm-centring。由$X^{\mathsf T} X$的迹和行列式算出它的两个特征值，并写出$\kappa_2(X)$的闭式表达。然后令$x$中心化，并用$s > 0$缩放。证明$\kappa_2([\mathbf{1} \ s x]) = 1$当且仅当$s = 1/\sqrt{v}$，并核对@sec:linm-computing中重量以磅和以千磅为单位时的数值。
:::

::: exercise exr:linm-huber-convex {level=2}
证明@prop:linm-huber-convex：说明$\rho_c' = \psi_c$连续且非减，推出$\rho_c$和$F$是凸函数，并说明$F$的梯度为零点是极小化点。
:::

::: exercise exr:linm-breakdown-median {level=2}
证明@thm:linm-breakdown的第2部分。说明如果被替换的$n$个数少于$\lceil n/2 \rceil$，中位数仍在原数的最小值和最大值之间。说明替换$\lceil n/2 \rceil$个数就能把中位数带到任意远。当$n$为偶数时，中位数是中间两个值的平均值。
:::

::: exercise exr:linm-quantile-lp-write {level=2}
取三点$(0, 1)$、$(1, 0)$和$(2, 4)$，以及$\tau = 1/2$。把规划@eq:linm-quantile-lp写成@def:lpsx-standard-form的标准形式，写出矩阵、右端项和成本。然后用@thm:linm-quantile-lp从通过两点的三条直线中找出中位数线，并把它残差绝对值之和与最小二乘线比较。
:::

::: exercise exr:linm-irls-general {level=3}
设$\rho$为偶函数且可导，满足$\rho(0) = 0$，假设$g(u) = \rho(\sqrt u)$在区间$[0, \infty)$上是凹函数，且$w(r) = \rho'(r)/r$为正，并在0处有有限极限$w(0)$。设$X$的秩为$p$。证明IRLS（@def:linm-irls）的一步不会增加$\sum_i \rho(y_i - x_i^{\mathsf T} \beta)$。验证该条件对Huber损失函数在$\rho(r) = \sqrt{1 + r^2} - 1$和$\rho(r) = \log(1 + r^2)$情形下成立，并分别求出$w$。
:::

::: exercise exr:linm-quantile-subgradient {level=3}
设$F_\tau$如@eq:linm-quantile-objective和$r = y - X\beta$所述。利用C4第2章的次梯度，证明$\beta$是$F_\tau$的极小化点，当且仅当存在数$a_i \in [0, 1]$，使得当$r_i > 0$时$a_i = 1$，当$r_i < 0$时$a_i = 0$，且$X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$。再证明当$X$有一列全为1时@eq:linm-quantile-count成立。
:::

::: exercise exr:linm-quantile-dual {level=3}
由@def:lpsx-dual导出@eq:linm-quantile-lp的标准形式的对偶@eq:linm-quantile-dual。说明$a = d + (1 - \tau)\mathbf{1}$满足$0 \le a_i \le 1$和$X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$。然后令$X = \mathbf{1}$，设$y_i$互不相同，其中有$y_i$个秩为$R_i$。对每个$\tau$求出最优的$a_i(\tau)$，并说明$\int_0^1 a_i(\tau)\, d\tau = (R_i - 1/2)/n$。
:::

::: exercise exr:linm-bases-same {level=3}
设$B_{0,k}, \ldots, B_{K+k,k}$为次数为$k$的B样条，其结点序列的简单内点为$\xi_1, \ldots, \xi_K$，两端各重复$k + 1$次。已知Marsden [@marsden1970]的恒等式：对每个实数$y$和每个$x$∈$[a, b]$，
$$ (x - y)^k = \sum_{j} \psi_j(y)\, B_{j,k}(x) , \qquad \psi_j(y) = (t_{j+1} - y) \cdots (t_{j+k} - y) . $$
证明$1, x, \ldots, x^k$以及每一个$(x - \xi_m)_+^k$都是B-样条的组合。对于第二个部分，将求和在$\psi_j(\xi_m)$为0的B-样条处断开。推得B-样条线性无关。
:::

::: exercise exr:linm-koenker {level=4 source=koenker1978}
设$\hat\beta(\tau; y, X)$为$F_\tau$的任意一个极小值点。证明可以选取极小值点使得：
1. $\hat\beta(\tau; \lambda y, X) = \lambda \hat\beta(\tau; y, X)$ 用于 $\lambda > 0$；
2. $\hat\beta(\tau; -y, X) = -\hat\beta(1 - \tau; y, X)$;
3. $\hat\beta(\tau; y + X\gamma, X) = \hat\beta(\tau; y, X) + \gamma$ 对应每一个 $\gamma \in \mathbb{R}^p$；
4. 对每一个可逆的 $p \times p$ 矩阵 $A$，都有 $\hat\beta(\tau; y, XA) = A^{-1} \hat\beta(\tau; y, X)$。

然后假设 $y_i = x_i^{\mathsf T} \beta + e_i$ 存在误差，且这些误差与 $x_i$ 无关。解释为何不同 $\tau$ 对应的总体回归分位数线是平行的，并说明 @fig:linm-quantile 的线条对该汽车模型有何含义。
:::

::: exercise exr:linm-huber {level=4 source=huber1964}
设$0 < \varepsilon < 1$和$c > 0$满足$\varepsilon/(1 - \varepsilon) = 2\varphi(c)/c - 2\Phi(-c)$，其中$\varphi$和$\Phi$是标准正态密度与分布函数。设$f_0(x) = (1 - \varepsilon)(2\pi)^{-1/2} e^{-\rho_c(x)}$。证明$f_0$是一个密度，并且对密度$h$有$f_0 = (1 - \varepsilon)\varphi + \varepsilon h$。证明密度$f_0(x - \mu)$中位置参数$\mu$的最大似然估计是Huber估计量，其截断点为$c$。计算$\varepsilon$在$c = 1.345$处的值。Huber证明了该$f_0$是污染正态族中最不利的成员。
:::

::: exercise exr:linm-poly-table {level=2 compute=true}
计算表@sec:linm-basis中RSS和映射条件数的列。然后在双精度下计算原始条件数。从哪个阶数开始你的数值与表格不符，原因是什么？
:::

::: exercise exr:linm-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，设`K`是实内积空间`E`的一个子空间，并给出了正交投影。陈述并证明：对任意`y`，残差`y - K.starProjection y`属于`Kᗮ`，且与每个`w ∈ K`正交，即满足@sec:linm-opening。找出 Mathlib 中给出该结论的引理。
:::

::: lean exr:linm-lean
:::

::: exercise exr:linm-log-log {level=2 compute=true}
用最小二乘法拟合$\log y$关于$\log w$和$\log \text{hp}$的回归，其中$w$为重量（单位：磅）；再仅关于$\log w$拟合。报告系数和$R^2$。当重量增加1%时，燃油经济性变化百分之几？
:::

::: exercise exr:linm-model-year {level=2 compute=true}
将车型年份加入以汽车重量（单位：千磅）和马力为自变量的燃油经济性拟合中。报告系数和$R^2$，然后去掉马力变量重新拟合。在固定重量条件下，每增加一年，燃油经济性提高了多少？为什么这与1970年至1982年间平均燃油经济性的变化不同？
:::

::: exercise exr:linm-quantile-fuel-use {level=3 compute=true}
拟合燃料消耗量$100/y$关于重量（单位：千磅）在$\tau = 0.1$、$0.5$和$0.9$处的回归分位数。报告各条直线、每条线以下的汽车数量，以及在2000磅和5000磅时0.9分位数线与0.1分位数线的差距。与@fig:linm-quantile比较并解释变化。
:::

## 谈谈它

1. 十次多项式具有比三次样条更高的$R^2$。你应报告哪一个？为什么？
2. 同事移除Cook距离最大的五辆汽车并重新拟合。这种做法在什么情况下是诚实的？在什么情况下不是？
3. Huber估计量在正态模型下损失了5%的效率。何时这是个合理的代价？
4. 一家汽车杂志想指出哪些车“相对其重量表现差”。它应该用最小二乘线、Huber线，还是0.1回归分位数？
5. 汽车的产地是根据其名称推断出来的，因为文件没有解释其编码。读者对一个依赖这种推断步骤的结果应该有多大信任？
