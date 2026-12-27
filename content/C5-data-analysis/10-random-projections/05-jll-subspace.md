---
title: 子空间嵌入
---

这个引理保持有限个距离，但最小二乘的残差$Xb - y$构成一个子空间。在本节和下一节中，$n$是高矩阵的行数，$V$是$\mathbb{R}^n$的一个子空间，其维数为$d$，随机矩阵$S$是$m \times n$。

## 定义

::: definition def:jll-subspace-embedding (子空间嵌入)
设$V$是$\mathbb{R}^n$和$0 < \varepsilon < 1$的子空间。一个$m \times n$阶矩阵$S$是$\varepsilon$-**子空间嵌入**对于$V$当且仅当
$$ (1 - \varepsilon) \lVert v \rVert^2 \le \lVert S v \rVert^2 \le (1 + \varepsilon) \lVert v \rVert^2 \quad \text{for every } v \in V . $$ {#eq:jll-embedding}
:::

::: lean def:jll-subspace-embedding
:::

设 $U$ 矩阵 $n \times d$ 的列构成 $V$ 的一组正交归一基。每个 $v \in V$ 是 $Uc$ 与 $\lVert v \rVert = \lVert c \rVert$ 的乘积，因此 @eq:jll-embedding 限制了 $U^{\mathsf T} S^{\mathsf T} S U$ 的瑞利商。根据 @thm:rayleigh，当 $SU$ 的奇异值位于 $[\sqrt{1 - \varepsilon}, \sqrt{1 + \varepsilon}]$ 时，该结论成立，或当
$$ \lVert U^{\mathsf T} S^{\mathsf T} S U - I \rVert \le \varepsilon . $$ {#eq:jll-embedding-norm}

该引理不直接适用，因为$V$中有无穷多个向量。由线性性质可知，只需保留$V$的单位向量，这些单位向量构成一个球面，而有限集合可以近似表示这个球面。

## 球体的展开图

设$S^{d-1}$是$\mathbb{R}^d$的单位球面。给定$\rho > 0$，如果每个$y \in S^{d-1}$到某个$t \in T$的距离都小于$\rho$（@def:cpt-epsilon-net），就称集合$T \subseteq S^{d-1}$是一个$\rho$-网。

::: theorem thm:jll-net (球面上的网)
设$d \ge 1$和$\rho > 0$。球面$S^{d-1}$有一个$\rho$-网$T \subseteq S^{d-1}$，其点数至多为$(1 + 2/\rho)^d$个。
:::

::: proof
如果对所有不同的$t, t' \in T$都有$\lVert t - t' \rVert \ge \rho$，就称$T \subseteq S^{d-1}$是分离的。那么由三角不等式，对每个$t \in T$，开球$B(t, \rho/2)$两两不相交，并且都在$B(0, 1 + \rho/2)$内。半径为$r$的球体积是$c_d r^d$，并且
$$ \lvert T \rvert \, c_d \Big( \frac{\rho}{2} \Big)^d \le c_d \Big( 1 + \frac{\rho}{2} \Big)^d , \qquad \text{so} \qquad \lvert T \rvert \le \Big( 1 + \frac{2}{\rho} \Big)^d . $$
逐个添加球面上的点，保持集合分离。上面的界保证这个过程会停止，得到一个分离集$T$，不能再加任何点。于是每个$y \in S^{d-1}$都存在某个$t \in T$使$\lVert y - t \rVert < \rho$，所以$T$是$\rho$-网。
:::

::: lean thm:jll-net
:::

@fig:jll-net画出了圆上一个网。

::: figure fig:jll-net {fig=c5-jll-net width=0.9}
单位圆$S^1$在$\rho = 0.5$下的网：十二个等距点，这是能使用的最大点数，再多的话，相邻点之间的距离就无法保持在 0.5 以上。左图：以这些点为中心、半径为 0.5 的圆覆盖了整个圆。右图：半径为 0.25 的圆互不重叠，并且都包含在半径为 1.25 的圆（虚线）内，如@thm:jll-net的证明中那样。
:::

当$d = 2$且$\rho = \frac12$时，定理允许$5^2 = 25$个点，而@fig:jll-net中的网有12个点。体积论证浪费了一些面积，但下一个证明只需要形式$C^d$。

一个网可以控制对称矩阵的范数。

::: lemma lem:jll-net-norm (网上的范数)
设$A$为一个对称$d \times d$矩阵，设$T$为$S^{d-1}$的一个$\frac14$-网。则
$$ \lVert A \rVert \le 2 \max_{t \in T} \lvert t^{\mathsf T} A t \rvert . $$
:::

::: proof
由@thm:rayleigh，$\lVert A \rVert = \lvert y^{\mathsf T} A y \rvert$对某个单位向量$y$成立。取$t \in T$，其中$\lVert y - t \rVert < \frac14$。则
$$ y^{\mathsf T} A y - t^{\mathsf T} A t = (y - t)^{\mathsf T} A y + t^{\mathsf T} A (y - t) , $$
每一项的绝对值至多为 $\lVert y - t \rVert \, \lVert A \rVert \le \frac14 \lVert A \rVert$。因此 $\lVert A \rVert = \lvert y^{\mathsf T} A y \rvert \le \lvert t^{\mathsf T} A t \rvert + \frac12 \lVert A \rVert$，这给出了上界。
:::

::: lean lem:jll-net-norm
:::

## 随机矩阵嵌入子空间

::: theorem thm:jll-subspace (高斯子空间嵌入) {lean="none: the proof applies the chi-squared tail bound thm:jll-chi-squared at each point of a net, and Mathlib has no chi-squared law"}
设$V$是$\mathbb{R}^n$的一个子空间，维数为$d$，设$0 < \varepsilon < 1$和$0 < \delta < 1$，并设
$$ m \ge \frac{24}{\varepsilon^2} \Big( d \ln 9 + \ln \frac{2}{\delta} \Big) . $$ {#eq:jll-subspace-rows}
设$G$为一个$m \times n$维的独立标准正态随机矩阵，且设$S = G/\sqrt{m}$。则以至少$1 - \delta$的概率，$S$是$V$的一个$\varepsilon$-子空间嵌入。
:::

::: proof
设$U$如上所述，$A = U^{\mathsf T} S^{\mathsf T} S U - I$是$d \times d$对称矩阵。由@eq:jll-embedding-norm，只需证明$\lVert A \rVert \le \varepsilon$。取$S^{d-1}$的一个$\frac14$-网$T$，点数至多$9^d$（@thm:jll-net，取$\rho = \frac14$）。

对$t \in T$，向量$Ut$是$\mathbb{R}^n$中的单位向量，并且$t^{\mathsf T} A t = \lVert S U t \rVert^2 - 1 = Q/m - 1$，其中由@eq:jll-chi得$Q = \lVert G U t \rVert^2 \sim \chi^2(m)$。把@thm:jll-chi-squared中的$\varepsilon$换成$\varepsilon/2$。由于$\varepsilon < 1$，
$$ \frac{(\varepsilon/2)^2}{2} - \frac{(\varepsilon/2)^3}{3} = \frac{\varepsilon^2}{8} - \frac{\varepsilon^3}{24} \ge \frac{\varepsilon^2}{8} - \frac{\varepsilon^2}{24} = \frac{\varepsilon^2}{12} , $$
所以$P(\lvert t^{\mathsf T} A t \rvert \ge \varepsilon/2) \le 2 e^{-m \varepsilon^2 / 24}$。对$T$用并集界，
$$ P\Big( \max_{t \in T} \lvert t^{\mathsf T} A t \rvert \ge \frac{\varepsilon}{2} \Big) \le 2 \cdot 9^d e^{-m \varepsilon^2/24} \le \delta , $$
其中最后一步是@eq:jll-subspace-rows。在该事件之外，@lem:jll-net-norm给出$\lVert A \rVert < 2 \cdot \varepsilon/2 = \varepsilon$。
:::

这是关于网中$9^d$个点的引理的证明，代替了$n$个数据点。因此$m$随$d / \varepsilon^2$增长，且与$n$无关。该证明仅使用尾界@eq:jll-one-vector，所以符号矩阵可以嵌入具有相同行数的子空间。

## 葡萄酒

P. Cortez 等人收集了来自葡萄牙的1599款红葡萄酒数据，每款葡萄酒有11项测量值及其质量评分，评分为0到10分 [@cortez2009]。矩阵 $[\mathbf{1} \ X \ y]$ 有13列且列满秩，因此其列空间 $V$ 的维数为 $d = 13$。

对于$\varepsilon = 0.5$和$\delta = 0.1$，@eq:jll-subspace-rows要求$m = 3030$行，超过数据的1599行。@fig:jll-subspace展示了高斯矩阵的作用。

::: figure fig:jll-subspace {fig=c5-jll-subspace width=1}
葡萄酒数据中，$SU$相对于$m$的13个奇异值，其中$S$是单个高斯矩阵前$m$行（种子为17），除以$\sqrt{m}$。粗线表示最大的和最小的奇异值，虚线是根据Gordon定理得到的$1 \pm \sqrt{13/m}$。最大的奇异值在$m = 20$和$m = 120$时接近上虚线，最小的奇异值在$m = 780$时低于下虚线。该定理是关于均值的。
:::

在$m = 200$处，奇异值介于0.784与1.216之间，因此$\varepsilon = 0.479$，即$1 - 0.784^2$与$1.216^2 - 1$中的较大者。在$m = 800$处，奇异值介于0.873与1.087之间，且$\varepsilon = 0.238$。

$m \times d$矩阵$GU$的元素独立且服从标准正态分布。当$m \ge d$时，戈登定理说明它的最小奇异值的期望至少为$\sqrt{m} - \sqrt{d}$，最大奇异值的期望至多为$\sqrt{m} + \sqrt{d}$[@vershynin2018]。所以平均而言，只要$m$接近$4d/\varepsilon^2$就够了；常数24和$\ln 9$是使用网与并集界的代价。

::: check chk:jll-subspace
1. 为何只需检验@eq:jll-embedding在$V$的单位向量上成立？
2. $S^0 = \{-1, 1\}$的一个$\rho$-网是什么？@thm:jll-net对$d = 1$给出什么界？
3. 设$U$的各列正交归一，设$G$的元素独立且服从标准正态分布。为什么$GU$的元素也独立且服从标准正态分布？
:::
