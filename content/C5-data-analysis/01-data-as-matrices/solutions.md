---
title: 答案与解法
---

## 自我检测

::: answer chk:dmx-opening
1. $n = 342$ 和 $p = 4$。元素$x_{23}$是矩阵中第二只鸟的鳍长，为 186 毫米。
2. $X_c$的第$j$列之和等于$\sum_i x_{ij} - n \bar{x}_j = 0$，这是由$\bar{x}_j$的定义得到的。
3. 单位是克²（g²），因为它是质量偏差平方的平均值。
:::

::: answer chk:dmx-variables
1. 以列 a、b、c 而言，行是 $(1, 0, 0)$、$(0, 1, 0)$、$(1, 0, 0)$、$(0, 0, 1)$、$(0, 1, 0)$。
2. 三个岛屿列相加等于截距列，因此设计矩阵的列是线性相关的，$X^{\mathsf T} X$是奇异的（@prop:dmx-one-hot-rank）。
3. 若月与月之间预期呈稳定趋势，则为数值型；若只看顺序，则为序数型；若把月份当成季节，则为分类型，因为这时十二月到一月的距离和到十一月的距离一样。
:::

::: answer chk:dmx-scaling
1. $(2 - 10)/4 = -2$ 和 $(16 - 10)/4 = 1.5$。
2. 其对角线元素为 $s_{jj}/(s_j s_j) = 1$。
3. $S$的第3行和第3列除以10，$s_{33}$除以100。$R$不变，由@prop:dmx-correlation-scaling可知。$S$的第一个主方向发生变化。
:::

::: answer chk:dmx-distances
1. $x - y = (-1, 2, 1)$，因此欧几里得距离是 $\sqrt 6$，曼哈顿距离是 4。余弦值是 $4/(3\sqrt 5) \approx 0.596$。
2. $\sqrt{2^2/4 + 3^2/9} = \sqrt 2$.
3. $d_{12} = g_1 + g_2 - 2 g_{12} = 2$.
:::

::: answer chk:dmx-missing
1. 非随机缺失：某个位置缺失的机会，取决于这个缺失的收入值本身。
2. 之前：均值为 4，方差为$8/2 = 4$。填入两个 4 后：偏差平方和仍为 8，所以方差为$8/4 = 2 = \frac{2}{4} \cdot 4$。
3. 在 MAR 下，哪些位置缺失取决于已观测到的值，因此完整的行会过多地代表这些列的某些取值。在 Auto MPG 中，轻的汽车缺少马力数据，所以完整行对应的汽车平均更重。
:::

::: answer chk:dmx-dimension
1. $\pi/4 \approx 0.785$.
2. $\xi - \xi'$的均值为 0，方差为 $\sigma^2 + \sigma^2$，其平方的均值等于其方差。
3. 不对。各个坐标并不独立，而且所有距离都是$10 \lvert \xi - \xi' \rvert$，所以这个比值的变化规律与一维情形一样。
:::

::: answer chk:dmx-plots
1. $6 \cdot 5/2 = 15$.
2. 每条轴都按自己的取值范围缩放，因此某列中的一个值$t$到了下一条轴上就变成$1 - t$。所有线都在两条轴的正中间交于一点。
3. 可以。在$\{-1, 1\}^3$的每个角附近放一团点，把满足$x y z = 1$的角上的点作为一组，把满足$x y z = -1$的角上的点作为另一组。在每个坐标平面上，两组都分别出现在正方形的四个角上；在空间中，一组的每个角到另一组中至少有一个角的距离不小于 2。
:::

## 解法

::: solution exr:dmx-encode-three
用红、绿、蓝作为各列，$E$的各行分别为$(1, 0, 0)$、$(0, 1, 0)$、$(0, 0, 1)$、$(0, 1, 0)$、$(1, 0, 0)$、$(1, 0, 0)$。设计矩阵需要截距和两个指示变量，共 3 列。由@prop:dmx-one-hot-rank可知，$[\mathbf{1} \ E]$的秩为 3。
:::

::: solution exr:dmx-mahalanobis-2x2
$\det S = 8$和$S^{-1} = \frac18 \begin{bmatrix} 3 & -2 \\ -2 & 4 \end{bmatrix}$。于是$x^{\mathsf T} S^{-1} x = \frac18 (12 - 8 + 4) = 1$，所以$d_M(x, y) = 1$，但这与$\lVert x \rVert_2 = \sqrt 5 \approx 2.24$矛盾。$S$的特征值为$(7 \pm \sqrt{17})/2$，约为 5.56 和 1.44。向量$x$几乎沿着 5.56 对应的特征向量方向，也就是数据分布最广的方向，所以这样的步长并不异常。
:::

::: solution exr:dmx-rescaled-copy
中心化后的各列满足$v_c = a u_c$，所以$s_{uv} = a s_u^2$，并且$s_v = \lvert a \rvert s_u$。于是$r = a s_u^2/(s_u \cdot \lvert a \rvert s_u) = a/\lvert a \rvert$。
:::

::: solution exr:dmx-one-hot-rank
设$c_j \ge 1$表示第$j$个水平上的项数。则$E^{\mathsf T} E = \operatorname{diag}(c)$，因为$E$中任意两列都不会在同一行同时为 1。这个矩阵可逆，所以$E$的秩为$k$。$[\mathbf{1} \ E]$的 Gram 矩阵是$\begin{bmatrix} n & c^{\mathsf T} \\ c & \operatorname{diag}(c) \end{bmatrix}$，因为$\sum_j c_j = n$，它的第一行等于其余各行之和。所以它的秩为$k$，而一个矩阵的秩等于它的 Gram 矩阵的秩。

对于两个变量，$\mathbf{1} = E \mathbf{1}$，所以$[\mathbf{1} \ E \ F]$和$[E \ F]$的秩相同。设$E a + F b = 0$。水平为$(i, j)$的项的对应行为$a_i + b_j = 0$。所有水平组合都会出现，所以对任意$i$和$j$，都有$a_i = -b_j$，于是$a = \alpha \mathbf{1}$，$b = -\alpha \mathbf{1}$。$[E \ F]$的零空间维数为 1，所以秩为$k + l - 1$。
:::

::: solution exr:dmx-mahalanobis-invariance
各行满足$y_i - \bar{y} = A(x_i - \bar{x})$，因此$S_Y = A S_X A^{\mathsf T} = A L_X L_X^{\mathsf T} A^{\mathsf T}$。然后
$$ Q Q^{\mathsf T} = L_Y^{-1} A L_X L_X^{\mathsf T} A^{\mathsf T} L_Y^{-\mathsf T} = L_Y^{-1} S_Y L_Y^{-\mathsf T} = I . $$
对于$x, x'$，像的差是$A(x - x')$，且$L_Y^{-1} A (x - x') = Q L_X^{-1}(x - x')$。由@prop:dmx-whitening及$Q$的正交性，
$$ d_{M,Y}(A x + b, A x' + b) = \lVert Q L_X^{-1}(x - x') \rVert_2 = \lVert L_X^{-1}(x - x') \rVert_2 = d_{M,X}(x, x') . $$
:::

::: solution exr:dmx-gram-distance
$X^{\mathsf T} e_i = x_i$，所以 $(e_i - e_j)^{\mathsf T} X X^{\mathsf T} (e_i - e_j) = \lVert x_i - x_j \rVert_2^2 = d_{ij}$。展开左边得 $g_{ii} + g_{jj} - 2 g_{ij}$。

$J \mathbf{1} = \mathbf{1} - \frac1n \mathbf{1} (\mathbf{1}^{\mathsf T} \mathbf{1}) = 0$，且$J$是对称的，所以$\mathbf{1}^{\mathsf T} J = 0$。然后$J g \mathbf{1}^{\mathsf T} J = 0$和$J \mathbf{1} g^{\mathsf T} J = 0$，所以$J D J = -2 J G J$。最后$J X = X - \mathbf{1} \bar{x}^{\mathsf T} = X_c$，所以$J G J = J X (J X)^{\mathsf T} = X_c X_c^{\mathsf T}$。
:::

::: solution exr:dmx-mean-imputation
设$\Delta = \bar{x}_m - c$。填补后的这一列均值为$\mu = (m \bar{x}_m + (n - m) c)/n$，所以$\bar{x}_m - \mu = (n - m)\Delta/n$，并且$c - \mu = -m \Delta/n$。由观测值可得$\sum_{i \le m}(x_i - \mu)^2 = (m - 1) s_m^2 + m (\bar{x}_m - \mu)^2$。再加上这$n - m$个填补值，
$$ (m - 1) s_m^2 + \frac{m (n - m)^2 + (n - m) m^2}{n^2} \Delta^2 = (m - 1) s_m^2 + \frac{m (n - m)}{n} \Delta^2 . $$
最小值出现在$c = \bar{x}_m$，即均值填补。
:::

::: solution exr:dmx-distance-concentration
@thm:dmx-distance-concentration的证明把坏事件的概率上界估计为$n_d \tau^2/(d \delta^2)$，当$n_d/d \to 0$时它趋于 0。若$a \le \xi \le b$，则$0 \le y_k \le (b - a)^2$，由 Hoeffding 不等式可得
$$ P\Big( \Big\lvert \frac1d \sum_k y_k - 2\sigma^2 \Big\rvert \ge \delta \Big) \le 2 \exp\Big( -\frac{2 d \delta^2}{(b - a)^4} \Big) . $$
对$n_d$个点使用并界，得到$2 \exp(\log n_d - 2 d \delta^2/(b - a)^4)$，当$\log(n_d)/d \to 0$时它趋于 0。
:::

::: solution exr:dmx-whitening
$w_i$的均值为$L^{-1}(\frac1n \sum_i x_i - \bar{x}) = 0$。它们的协方差为
$$ \frac{1}{n - 1} \sum_i L^{-1} (x_i - \bar{x})(x_i - \bar{x})^{\mathsf T} L^{-\mathsf T} = L^{-1} S L^{-\mathsf T} = L^{-1} L L^{\mathsf T} L^{-\mathsf T} = I . $$
由于 $w_i - w_j = L^{-1}(x_i - x_j)$，我们得到 $\lVert w_i - w_j \rVert_2^2 = (x_i - x_j)^{\mathsf T} L^{-\mathsf T} L^{-1} (x_i - x_j) = (x_i - x_j)^{\mathsf T} S^{-1} (x_i - x_j)$。一个正交的 $Q$ 保持均值为 0，将协方差 $I$ 映射到 $Q I Q^{\mathsf T} = I$，并保持长度。

设 $P = \Lambda^{-1/2} V^{\mathsf T}$，于是有 $P S P^{\mathsf T} = \Lambda^{-1/2} \Lambda \Lambda^{-1/2} = I$。令 $Q = P L$。则 $Q Q^{\mathsf T} = P L L^{\mathsf T} P^{\mathsf T} = P S P^{\mathsf T} = I$，且 $P(x_i - \bar{x}) = Q L^{-1}(x_i - \bar{x}) = Q w_i$。
:::

::: solution exr:dmx-ball-volume
固定 $(x_1, x_2)$ 且满足 $r^2 = x_1^2 + x_2^2 \le 1$ 时，单位球的截面是 $\mathbb{R}^{d-2}$ 中半径为 $\sqrt{1 - r^2}$ 的球，其体积为 $V_{d-2}(1 - r^2)^{(d-2)/2}$。在极坐标下，
$$ V_d = V_{d-2} \int_0^{2\pi} \!\! \int_0^1 (1 - r^2)^{(d-2)/2} \, r \, dr \, d\theta = V_{d-2} \cdot 2\pi \cdot \frac1d . $$
该公式给出$V_d / V_{d-2} = \pi \, \Gamma(d/2)/\Gamma(d/2 + 1) = 2\pi/d$，比值相同。它对$d = 1$成立，因为$\pi^{1/2}/\Gamma(3/2) = 2$；对$d = 2$也成立，因为$\pi/\Gamma(2) = \pi$。以 2 为步长归纳，可证明它对所有$d$成立。

斯特林公式给出：当$d$很大时，有$\Gamma(d/2 + 1) \ge (d/(2e))^{d/2}$，因此$V_d \le (2\pi e/d)^{d/2} \to 0$且$V_d/2^d \le (\pi e/(2d))^{d/2} \to 0$。为证其递减，令$f_d = V_d/2^d$。因为$\log \Gamma$是凸函数，所以$\Gamma(x + \frac12) \le \Gamma(x)^{1/2} \Gamma(x + 1)^{1/2} = \Gamma(x + 1) x^{-1/2}$。取$x = d/2$代入，当$d \ge 2$时可得$f_d / f_{d-1} = \frac{\sqrt\pi}{2} \Gamma(\frac{d+1}{2})/\Gamma(\frac d2 + 1) \le \sqrt{\pi/(2d)} < 1$。
:::

::: solution exr:dmx-star
三角形有两种。中心与两个叶构成的三角形，三边为 1、1、2，且$2 \le 1 + 1$。三个叶构成的三角形，三边为 2、2、2。因此三角不等式成立。

假设点$c, a_1, a_2, a_3$是$\mathbb{R}^k$中满足这些距离的点。则$\lVert a_1 - a_2 \rVert = 2 = \lVert a_1 - c \rVert + \lVert c - a_2 \rVert$。欧几里得范数的三角不等式取等号，当且仅当$a_1 - c$和$c - a_2$方向相同。因此$c$位于从$a_1$到$a_2$的线段上，到两者距离均为 1，从而$c = \frac12(a_1 + a_2)$。同理$c = \frac12(a_1 + a_3)$。故$a_2 = a_3$，与$\lVert a_2 - a_3 \rVert = 2$矛盾。
:::

::: hint exr:dmx-schoenberg
一个方向用@exr:dmx-gram-distance。另一个方向，用$Y \in \mathbb{R}^{n \times k}$将$-\frac12 J D J = Y Y^{\mathsf T}$因式分解，并利用$d_{ii} = 0$证明$Y$的行具有平方距离$d_{ij}$。
:::

::: hint exr:dmx-rubin
将联合密度写作$f(X_{\mathrm{obs}}, X_{\mathrm{mis}} \mid \theta) \, g(R \mid X_{\mathrm{obs}}, X_{\mathrm{mis}}, \phi)$，并对$X_{\mathrm{mis}}$积分。在 MAR 下，因子$g$可以提到积分号外。对于 MNAR，当数值超过阈值时恰好缺失。
:::

::: solution exr:dmx-compute-shares
用`examples/C5/dataset`加载企鹅数据，保留 342 只完整的企鹅。对每种数据版本的协方差，计算`Shares`和`FirstDirection`在`examples/C5/describe`中所占的比例。三个版本是$X$、$X$（质量列除以 1000）以及`Standardize`的输出。测试`TestFirstDirections`用于检查以下数值。

| 数据 | 方差占比（百分比） | 第一方向 |
| --- | --- | --- |
| 原始数据 | 99.989, 0.008, 0.0025, 0.0004 | $(0.004, -0.001, 0.015, 1.000)$ |
| 质量（千克） | 91.97, 6.94, 1.02, 0.07 | $(0.265, -0.078, 0.960, 0.048)$ |
| 标准化 | 68.84, 19.31, 9.13, 2.71 | $(0.455, -0.400, 0.576, 0.548)$ |

以克为单位时，质量的方差远远最大，第一方向就是质量轴。以千克为单位时，鳍肢的方差最大，为 197.7 平方毫米，并占主导。标准化后，各变量都参与，第一方向反映鸟的体型。
:::

::: solution exr:dmx-lean
对于实矩阵，共轭转置$X^{\mathsf H}$等于转置，且`simpa`使这一改写成立。该引理需要将实数视为星有序环，第二个导入提供了这一实例。

```lean
import Mathlib.LinearAlgebra.Matrix.PosDef
import Mathlib.Algebra.Order.Star.Real

open Matrix

example {n p : ℕ} (X : Matrix (Fin n) (Fin p) ℝ) : (Xᵀ * X).PosSemidef := by
  simpa using Matrix.posSemidef_conjTranspose_mul_self X
```
:::

::: solution exr:dmx-iris-correlation
相关性最大的是花瓣长度与花瓣宽度，为 0.963；其次是萼片长度与花瓣长度，为 0.872。在各物种内部，花瓣长度与花瓣宽度的相关系数分别为：山鸢尾（setosa）0.332，变色鸢尾（versicolor）0.787，维吉尼亚鸢尾（virginica）0.322。总体相关性主要来自物种间的差异：山鸢尾的小花与维吉尼亚鸢尾的大花之间的差异。
:::

::: solution exr:dmx-penguin-mahalanobis
最远的鸟就是这些。

| 物种 | 鸟数 | 最大的$d_M$ | 喙长、喙深、鳍肢、体重 |
| --- | --- | --- | --- |
| 阿德利企鹅（Adelie） | 151 | 3.92 | 34.6, 21.1, 198, 4400 |
| 帽带企鹅（Chinstrap） | 68 | 5.06 | 58.0, 17.8, 181, 3700 |
| 白眉企鹅（Gentoo） | 123 | 4.16 | 44.4, 17.3, 219, 5250 |

这只帽带企鹅的喙是该物种中最长的，为 58.0 毫米，鳍肢为 181 毫米，接近最短。在该物种中，这两项的相关性为 0.47，所以这一组合较为罕见，但两个数值都不是不可能出现。只有野外记录才能判断这是否是错误，而马哈拉诺比斯距离告诉我们该检查哪只企鹅。
:::

::: solution exr:dmx-digits-ratio
每组$d$的三个随机样本得到这些中位数。

| $d$ | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- |
| 中位数比 | 5.06 至 5.09 | 4.49 至 4.51 | 4.03 至 4.08 | 3.70 至 3.73 |

最小的$d$是 10。从这个意义上说，数字图像的距离分布相当于大约 10 个独立坐标，而不是 64 个。它们的像素高度相关，图像集中在低维集合附近。所以最近邻法对它们仍然有效。若有 64 个独立坐标，中位数接近 1.61，比值趋向于 1，正如@thm:dmx-distance-concentration所预测的。
:::
