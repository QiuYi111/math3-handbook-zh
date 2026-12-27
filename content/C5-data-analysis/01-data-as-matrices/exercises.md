---
title: 练习
---

::: exercise exr:dmx-encode-three {level=1}
一列包含颜色：红、绿、蓝、绿、红、红。其独热编码为 $E$。包含截距项和该变量的设计矩阵需要多少列？$[\mathbf{1} \ E]$的秩是多少？
:::

::: exercise exr:dmx-mahalanobis-2x2 {level=1}
设 $S = \begin{bmatrix} 4 & 2 \\ 2 & 3 \end{bmatrix}$，$x = (2, 1)$ 和 $y = (0, 0)$。计算 $d_M(x, y)$，并与 $\lVert x - y \rVert_2$ 比较。为何马哈拉诺比斯距离更小？
:::

::: exercise exr:dmx-rescaled-copy {level=1}
设$u \in \mathbb{R}^n$为方差为正的列向量，设$v = a u + b \mathbf{1}$与$a \ne 0$。证明$u$与$v$的样本相关系数等于$a$的符号。
:::

::: exercise exr:dmx-one-hot-rank {level=2}
再从$[\mathbf{1} \ E]$的 Gram 矩阵证明@prop:dmx-one-hot-rank。设$E$和$F$分别是两个变量的独热编码，水平数分别为$k$和$l$，且全部 $kl$ 对水平都出现过。证明$[\mathbf{1} \ E \ F]$的秩为$k + l - 1$。
:::

::: exercise exr:dmx-mahalanobis-invariance {level=2}
用第二种方法证明@thm:dmx-mahalanobis-invariance。用 Cholesky 因子$L_X$和$L_Y$对$X$和$Y$做白化，再证明$Q = L_Y^{-1} A L_X$是正交矩阵。
:::

::: exercise exr:dmx-gram-distance {level=2}
由$d_{ij} = (e_i - e_j)^{\mathsf T} G (e_i - e_j)$出发，利用$\mathbb{R}^n$的标准基向量$e_i$证明@thm:dmx-gram-distance。然后证明$J \mathbf{1} = 0$，并推导出$-\frac12 J D J = J G J = X_c X_c^{\mathsf T}$。
:::

::: exercise exr:dmx-mean-imputation {level=2}
在@prop:dmx-mean-imputation中，用常数$c$填补$n - m$个空位，代替$\bar{x}_m$。证明填补后的列对其均值的离差平方和为$(m - 1) s_m^2 + \frac{m(n - m)}{n} (\bar{x}_m - c)^2$。哪个$c$使方差最小？
:::

::: exercise exr:dmx-distance-concentration {level=3}
在@thm:dmx-distance-concentration中，让$n = n_d$随$d$一起增长。证明当$n_d / d \to 0$时，结论成立。若$\xi$有界，用 Hoeffding 不等式证明$\log(n_d)/d \to 0$就够了。
:::

::: exercise exr:dmx-whitening {level=3}
证明@prop:dmx-whitening。另证主成分分析白化$\Lambda^{-1/2} V^{\mathsf T}(x_i - \bar{x})$与Cholesky白化之间相差一个正交矩阵。
:::

::: exercise exr:dmx-ball-volume {level=3}
证明@prop:dmx-ball-volume。通过在极坐标下对前两个坐标进行积分，推导出$V_d = V_{d-2} \cdot 2\pi/d$，并验证$d = 1$和$d = 2$的公式。由斯特林公式推导出$V_d \to 0$和$V_d/2^d \to 0$。
:::

::: exercise exr:dmx-star {level=3}
设星形树的中心为$c$，叶点为$a_1, a_2, a_3$，中心到叶点的路径距离为 1，叶点之间的距离为 2。证明这些距离满足三角不等式。利用三角不等式取等号的情形，说明欧氏空间中不存在具有这些距离的点。
:::

::: exercise exr:dmx-schoenberg {level=4 source=schoenberg1935}
设$D$是大小为$n$的不相似度矩阵。证明 Schoenberg 定理：存在点$x_1, \ldots, x_n \in \mathbb{R}^k$使$d_{ij} = \lVert x_i - x_j \rVert_2^2$成立，当且仅当$-\frac12 J D J$是半正定矩阵，且秩至多为$k$。
:::

::: exercise exr:dmx-rubin {level=4 source=rubin1976}
设数据的分布有参数$\theta$，给定数据时$R$的分布另有一个参数$\phi$。证明在 MAR 条件下，由$X_{\mathrm{obs}}$和$R$得到的$\theta$的似然，与忽略$R$时由$X_{\mathrm{obs}}$得到的似然成正比。举一个 MNAR 的例子，说明忽略$R$会使均值估计产生偏差。
:::

::: exercise exr:dmx-compute-shares {level=2 compute=true}
使用`examples/C5/describe`计算四种企鹅测量值在原始数据、标准化数据以及以千克为单位的数据中的方差份额。解释每个第一主方向。
:::

::: exercise exr:dmx-lean {level=2 lean=true}
在 Lean 中用 Mathlib 证明：对任意实矩阵$X$，$X^{\mathsf T} X$ 是半正定的。使用`Matrix.posSemidef_conjTranspose_mul_self`。
:::

::: lean exr:dmx-lean
:::

::: exercise exr:dmx-iris-correlation {level=1 compute=true}
计算四种鸢尾花测量值的样本相关矩阵。哪一对变量的相关性最大？再分别在每种物种内进行计算，并进行比较。
:::

::: exercise exr:dmx-penguin-mahalanobis {level=2 compute=true}
对每种企鹅物种，计算每只企鹅到其物种均值的马哈拉诺比斯距离，使用该物种的协方差矩阵。每种物种中，哪只企鹅距离最远？它是错误数据还是真实个体？
:::

::: exercise exr:dmx-digits-ratio {level=2 compute=true}
@sec:dmx-dimension得到，数字图像中最大距离与最小距离之比的中位数为 4.12。在$[0, 1]$上取 1797 个点，其$d$个坐标独立且从均匀分布中抽取。求使该比值的中位数低于 4.12 的最小$d$，并说明这个$d$对数字图像意味着什么。
:::

## 讨论

- 你会在什么情况下要求他们停止这种做法？
- 均值填补是许多程序的默认方法。在接受它之前，你会检查什么？
- 数据无法区分MAR与MNAR。在报告中如何为其中一种情况辩护？
