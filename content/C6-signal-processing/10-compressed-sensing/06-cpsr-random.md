---
title: 随机矩阵也这样做
---

如何找到一个具有小常数$\delta_{2k}$的矩阵？对于给定的矩阵，这个常数很难计算。但我们可以证明，几乎所有的随机类型矩阵都是良好的。该证明分为三个步骤：一个向量，然后是一个子空间，最后是所有$k$列的集合。

本节中$A$是一个实$m \times N$矩阵，其元素是均值为$0$、方差为$\frac1m$的独立正态变量。

## 一个向量

固定$x \in \mathbb{R}^N$，且$\lVert x \rVert = 1$。$Ax$的每一项是独立正态变量之和$\sum_j a_{ij} x_j$，因此服从均值为$0$、方差为$\frac1m \sum_j x_j^2 = \frac1m$的正态分布。所以$\lVert Ax \rVert^2$是$m$个独立标准正态变量平方的平均值，其期望为$1$。

::: lemma lem:cpsr-concentration (集中性) {lean="none: the concentration of the norm of a Gaussian vector needs the moment generating function of the chi-squared law and a Chernoff bound, which Mathlib does not combine"}
设 $\lVert x \rVert = 1$ 和 $0 < t < 1$。则
$$ \mathbb{P}\big( \big| \lVert Ax \rVert^2 - 1 \big| \ge t \big) \le 2 \exp\Big( -m \Big( \frac{t^2}{4} - \frac{t^3}{6} \Big) \Big) . $$ {#eq:cpsr-concentration}
:::

证明采用切尔诺夫方法（@thm:chernoff-bound）。对于标准正态变量$g$，当$\lambda < \frac12$时，$g^2$的矩生成函数为$(1 - 2\lambda)^{-1/2}$。将其中$m$个相乘，并为两边各选一个合适的$\lambda$（@exr:cpsr-concentration）。@fig:cpsr-concentration将该界与实验进行比较。

::: figure fig:cpsr-concentration {fig=c6-cpsr-concentration width=0.95}
左图：对一个单位向量$x$，$10\,000$个有$m = 64$行的随机矩阵的$\lVert Ax \rVert^2$的直方图。右图：满足$\big| \lVert Ax \rVert^2 - 1 \big| \ge t$的矩阵所占比例（实线）与引理给出的界（虚线），采用对数刻度。
:::

在$t = 0.4$处，比例为$0.026$，界为$0.306$。这个界不紧，但它随$m$指数下降，而这正是我们需要的。

## 一个子空间

对于由$s$个列组成的一组$S$，我们必须同时控制所有支撑在$S$上的单位向量，而这样的向量有无穷多个。但当$x$发生微小变化时，$\lVert Ax \rVert$变化很小。所以有限个网格点就足够了。

::: lemma lem:cpsr-net (球面上的网) {lean="none: the net on the sphere needs a volume comparison of balls in R^s for a maximal separated set, which Mathlib does not give in this form"}
设$0 < \rho \le 1$。存在一个集合$Q$，它至多有$\big( 1 + \frac2\rho \big)^s$个点，位于$\mathbb{R}^s$的单位球面上，使得球面上每个点到$Q$中某点的距离都小于$\rho$。
:::

集合$Q$是@def:cpt-epsilon-net意义下的网。证明时，取尽可能多的点，使任意两点之间的距离都至少为$\rho$。以这些点为中心、半径为$\frac\rho2$的球两两不相交，并且都位于半径为$1 + \frac\rho2$的球内。比较体积就得到数目（@exr:cpsr-net）。@fig:cpsr-net展示了平面情形。

::: figure fig:cpsr-net {fig=c6-cpsr-net width=0.5}
单位圆上的一个网，$\rho = \frac12$。它的$12$个点两两距离至少为$\rho$，所以以这些点为中心、半径为$\frac\rho2$的圆互不重叠。它们全都位于半径为$1 + \frac\rho2$的虚线圆内。而引理允许$25$个点。
:::

::: lemma lem:cpsr-subspace (从网到子空间) {lean="none: the bound on the operator norm from the values on a net needs the spectral theorem for a symmetric matrix and a nearest net point, which has no short proof from Mathlib"}
设$B$为对称的$s \times s$矩阵，设$Q$为如@lem:cpsr-net所述的网，且$\rho = \frac14$。若对所有$q \in Q$都有$|\langle q, Bq \rangle| \le \frac\delta2$，则$\lVert B \rVert \le \delta$。
:::

::: proof
根据谱定理，存在一个单位向量$u$，满足$|\langle u, Bu \rangle| = \lVert B \rVert$。选取$q \in Q$，使其满足$\lVert u - q \rVert < \frac14$。则
$$ \langle u, Bu \rangle = \langle q, Bq \rangle + \langle u - q, Bu \rangle + \langle q, B(u - q) \rangle , $$
所以 $\lVert B \rVert \le \frac\delta2 + 2 \cdot \frac14 \lVert B \rVert$。因此 $\frac12 \lVert B \rVert \le \frac\delta2$。
:::

## 所有列的集合

::: theorem thm:cpsr-gaussian (正规矩阵具有较小的等距常数) {lean="none: the isometry constants of Gaussian matrices need the concentration lemma, the nets and a union bound over all supports, which the Lean files do not state"}
设$1 \le s \le N$、$0 < \delta < 1$、$0 < \eta < 1$。如果
$$ m \ge \frac{24}{\delta^2} \Big( s \log \frac{9eN}{s} + \log \frac2\eta \Big) , $$ {#eq:cpsr-rows}
那么以至少$1 - \eta$的概率有$\delta_s \le \delta$。
:::

::: proof
设$S$为一组$s$个索引，且设$B = A_S^{\mathsf T} A_S - I$。对于支撑在$S$上且满足$\lVert x \rVert = 1$的向量$x$，有$\langle x_S, B x_S \rangle = \lVert Ax \rVert^2 - 1$。因此$\delta_s \le \delta$意味着$\lVert B \rVert \le \delta$对每一个$S$成立。

取单位球面$\mathbb{R}^s$上的一个网$Q$，其中$\rho = \frac14$。它至多有$9^s$个点。对其中一点，利用@lem:cpsr-concentration，取$t = \frac\delta2$，可以估计$|\langle q, Bq \rangle| > \frac\delta2$的概率为
$$ 2 \exp\Big( -m \Big( \frac{\delta^2}{16} - \frac{\delta^3}{48} \Big) \Big) \le 2 \exp\Big( - \frac{m \delta^2}{24} \Big) , $$ {#eq:cpsr-one-point}
因为$\frac{\delta^3}{48} \le \frac{\delta^2}{48}$。若这个界在$Q$的所有点上都成立，则由@lem:cpsr-subspace得$\lVert B \rVert \le \delta$。

这样的集合$S$共有$\binom Ns$个，且$\binom Ns \le \frac{N^s}{s!} \le \big( \frac{eN}{s} \big)^s$，因为$e^s \ge \frac{s^s}{s!}$。由并集界（@thm:union-bound）得，
$$ \mathbb{P}(\delta_s > \delta) \le \Big( \frac{eN}{s} \Big)^s \cdot 9^s \cdot 2 \exp\Big( -\frac{m\delta^2}{24} \Big) . $$
由@eq:cpsr-rows可知$\frac{m \delta^2}{24} \ge s \log \frac{9eN}{s} + \log \frac2\eta$，右边至多为$\eta$。
:::

取$s = 2k$，$\delta < \frac13$，就满足了里程碑中的假设。固定$\delta$和$\eta$，并令$2k \le N$。那么以至少$1 - \eta$的概率，$m \ge C k \log \frac Nk$次随机测量就足够用于所有$k$-稀疏向量。常数$C$只依赖$\delta$和$\eta$。测量次数与未知数的个数$k$成正比，而长度$N$只以对数的形式出现。

::: example ex:cpsr-rows (证明需要什么，实际又需要什么)
设$N = 256$、$k = 8$、$\eta = 0.01$。对于$\delta = \frac13$，条件@eq:cpsr-rows在$s = 16$下要求$m \ge 21\,777$。这等于$85$乘以$N$，而定理对我们的$64 \times 256$矩阵没有任何说明。即使取@sec:cpsr-stable中最好的条件$\delta = \frac{1}{\sqrt2}$，也仍要求$4840$行。

当$N$很大时，该定理变得有用。设$N = 10^6$，$k = 10$和$\delta = \frac13$。则它要求$61\,698$行，相当于$6$%的$N$。

实验问的是一个更容易的问题。对每个$m$，我们抽取$200$组随机矩阵和随机向量，其中向量有$8$个非零分量，如@ex:cpsr-vector所示，并统计基追踪找回该向量的次数。

| $m$ | 16 | 24 | 32 | 40 | 48 | 56 | 64 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 找到的向量，共 $200$ | 0 | 2 | 43 | 140 | 195 | 200 | 200 |

取$m = 56$，即$7k$，所有向量都能找回（@fig:cpsr-experiment）。
:::

::: figure fig:cpsr-experiment {fig=c6-cpsr-experiment width=0.7}
在$\mathbb{R}^{256}$中，基追踪用$m$次随机测量找回有$8$个非零分量的随机向量的比例，其中每种情形共$200$个随机向量。
:::

差别这么大，有三个原因。网和并集界的估计比较宽松。定理讨论的是所有向量，而实验用的是随机向量。小的等距常数是空域性质的充分条件，但不是必要条件。如下一节所示，形式$k \log \frac Nk$是对的，但证明中给出的常数不对。

## 其他随机矩阵

正态变量并非必不可少。只用两种状态的机器可以改用随机符号。

::: proposition prop:cpsr-signs (随机符号) {lean="none: the concentration for random signs needs a bound on the moment generating function of a Rademacher chaos, which Mathlib does not have"}
设$A$的各个元素相互独立，取值为$\frac{1}{\sqrt m}$和$-\frac{1}{\sqrt m}$，每种取值的概率均为$\frac12$。设$\lVert x \rVert = 1$和$0 < t \le \frac12$。则
$$ \mathbb{P}\big( \big| \lVert Ax \rVert^2 - 1 \big| \ge t \big) \le 2 \exp\Big( - \frac{m t^2}{6} \Big) . $$ {#eq:cpsr-signs}
因此，这些矩阵也满足@thm:cpsr-gaussian，在相同的条件@eq:cpsr-rows下成立。
:::

第二个结论由第一个结论推出：取$t = \frac\delta2$，界为$2 \exp(-\frac{m\delta^2}{24})$，即@eq:cpsr-one-point的右边，其余证明不再用到元素的任何其他性质。对于第一个结论，令$Z = \sum_j x_j \varepsilon_j$，其中$\varepsilon_j$是独立的随机符号。$Z$的偶次矩不超过标准正态变量的偶次矩，由此得到上尾估计。对下尾估计，只需要$\mathbb{E} Z^2 = 1$和$\mathbb{E} Z^4 \le 3$（@exr:cpsr-signs）[@achlioptas2003]。

## 在另一组基下稀疏的信号

一张照片作为灰度值列表并不稀疏，但它的小波系数接近稀疏。设$f = Bx$，其中$B$是正交矩阵，$x$是$k$-稀疏向量。我们用随机矩阵$A$测量$f$。数据为$y = Af = (AB) x$，因此关于$x$的问题矩阵是$AB$。

若$A$的元素是相互独立、方差相同的正态变量，则$AB$的元素也是相互独立、方差相同的正态变量。$AB$的各行相互独立，且在每一行中，与$B$的正交列对应元素相乘得到的量服从联合正态分布且互不相关，因此相互独立。所以@thm:cpsr-gaussian对$AB$同样成立，且行数相同。

这有实际意义。测量机器不必知道信号在哪个基下是稀疏的。基只在事后的计算中用到。如果明年有人找到了更好的基，旧数据还可以再次使用。

::: check chk:cpsr-random
1. 为什么$\mathbb{E} \lVert Ax \rVert^2 = \lVert x \rVert^2$对两种类型的随机矩阵都成立？
2. 当$\delta = \frac13$时，若将$\eta = 0.01$换成$\eta = 10^{-6}$，@eq:cpsr-rows的右边会增大多少？
3. 我们通过$f = Bx$的前$m$行来测量$B^{\mathsf T}$。哪些稀疏向量$x$会丢失？
:::
