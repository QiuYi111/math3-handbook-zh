---
title: 维度灾难
---

企鹅生活在$\mathbb{R}^4$中，数字图像在$\mathbb{R}^{64}$中，基因表达谱在$\mathbb{R}^{20000}$中。平面上的图能帮助我们理解距离，但在高维空间中，这类图有好几幅会误导人。R. 贝尔曼把这种困难称为**维度灾难**[@bellman1961]。他的意思是，每根轴上取 10 个点的网格共有$10^d$个点，所以用数据填满空间所需的项数随$d$呈指数增长。本节介绍维度灾难的另外两个方面。

## 立方体的大部分在它的顶点处。

设$V_d$为$\mathbb{R}^d$中单位球的体积。这个球包含在立方体$[-1, 1]^d$内，立方体的体积为$2^d$。

::: proposition prop:dmx-ball-volume (立方体中的球)
单位球在$\mathbb{R}^d$中的体积是
$$ V_d = \frac{\pi^{d/2}}{\Gamma(d/2 + 1)} , $$
其中$\Gamma$是伽马函数。随着$d \to \infty$，立方体$[-1, 1]^d$中落在球内的比例$V_d / 2^d$趋于 0，同时$V_d \to 0$也趋于 0。
:::

::: lean prop:dmx-ball-volume
:::

@exr:dmx-ball-volume用关于$d$的数学归纳法证明该公式，并用斯特林公式求极限。这些比例在平面中为 0.785，在空间中为 0.524，在$d = 5$中为 0.164，在$d = 10$中为$2.5 \times 10^{-8}$，在$d = 20$中为 0.0025。在$\mathbb{R}^{20}$的立方体中均匀随机取一点，它几乎从不落在球内；它靠近边界，也靠近某个顶点，而顶点到中心的距离是$\sqrt{d}$，面到中心的距离是 1。

## 距离趋于集中

第二个方面涉及随机点之间的距离。在高维空间中，这些距离几乎都相等。

::: theorem thm:dmx-distance-concentration (距离的集中性) {lean="none: Mathlib has the laws of large numbers for one sequence, but not the limit in the dimension of the ratio of the largest and the smallest of n distances, with new coordinates for each d"}
设$\xi$是随机变量，方差为$\sigma^2 > 0$，且$\operatorname{E} \xi^4 < \infty$。对每个$d$，设$q$和$x_1, \ldots, x_n$是$\mathbb{R}^d$中相互独立的随机向量，它们的$(n + 1)d$个坐标都是$\xi$的独立副本。设$D_{\max}$和$D_{\min}$分别是距离$\lVert x_i - q \rVert_2$中的最大值和最小值。那么对固定的$n$和任意$\varepsilon > 0$，
$$ \lim_{d \to \infty} P\Big( \frac{D_{\max}}{D_{\min}} > 1 + \varepsilon \Big) = 0 . $$
:::

::: proof
证明思路：每个平方距离除以$d$后，是$d$个相互独立项的均值，所以由切比雪夫不等式，它接近其期望值；再用一个联合界就能同时处理全部$n$个距离。

固定$i$，把$\lVert x_i - q \rVert_2^2 = \sum_{k = 1}^{d} y_k$写成$y_k = (x_{ik} - q_k)^2$的形式。这些$y_k$相互独立，且与$(\xi - \xi')^2$同分布，其中$\xi'$是独立副本。它们的均值是$\operatorname{E}(\xi - \xi')^2 = 2\sigma^2$。因为$(a - b)^4 \le 8(a^4 + b^4)$，它们的方差$\tau^2$至多为$\operatorname{E}(\xi - \xi')^4 \le 16 \operatorname{E} \xi^4 < \infty$。均值$\frac1d \sum_k y_k$的期望为$2\sigma^2$，方差为$\tau^2/d$。令$\delta > 0$。由切比雪夫不等式（@thm:chebyshev-inequality），
$$ P\Big( \Big\lvert \frac{\lVert x_i - q \rVert_2^2}{d} - 2\sigma^2 \Big\rvert \ge \delta \Big) \le \frac{\tau^2}{d \delta^2} . $$
这$n$个点中至少有一个点发生上述情况的概率不超过$n \tau^2/(d \delta^2)$。在这个事件之外，即当$\delta < 2\sigma^2$时，所有平方距离都在$d(2\sigma^2 - \delta)$与$d(2\sigma^2 + \delta)$之间，所以
$$ \frac{D_{\max}}{D_{\min}} \le \sqrt{\frac{2\sigma^2 + \delta}{2\sigma^2 - \delta}} . $$
给定$\varepsilon$，选取足够小的$\delta$，使右边不超过$1 + \varepsilon$。于是$P(D_{\max}/D_{\min} > 1 + \varepsilon) \le n \tau^2/(d \delta^2)$，而当$d \to \infty$时该式趋于 0。
:::

这个证明给出的信息不止于极限。若坐标在$[0, 1]$上均匀分布，则$2\sigma^2 = \frac16$，$\tau^2 = \frac{7}{180}$，所以平方距离除以$d$后的相对离散程度为$\sqrt{7/180}/(1/6)/\sqrt{d} \approx 1.18/\sqrt{d}$。该比值以$1/\sqrt{d}$的速率趋近 1。这个界还允许$n$增长，只要$n/d \to 0$；@exr:dmx-distance-concentration改进了这一点。@fig:dmx-concentration给出了一个模拟结果。

::: figure fig:dmx-concentration {fig=c5-dmx-concentration width=0.85}
从一个随机点到另外 100 个随机点的最大距离与最小距离之比，所有点的坐标都在$[0, 1]$上均匀分布，横轴为维数$d$。曲线是 50 次试验的中位数，色带从第 10 百分位延伸到第 90 百分位。两个坐标轴都是对数刻度。
:::

中位数比值分别为：$d = 2$16.5，$d = 10$2.56，$d = 100$1.34，$d = 1000$1.09。

## 这对最近邻意味着什么

最近邻方法根据与新数据项最近的数据项来预测它的标签。如果所有距离几乎相等，最近的数据项和新数据项并不比其他数据项更相似，于是该方法基本上只能靠猜。该定理假设各坐标相互独立且服从同一分布，真实数据并不满足这一条件。数字图像的像素之间强烈相关，这些图像位于维数远低于 64 的集合附近。

数字数据体现了这种差别。对 1797 张图像中的每一张，计算它到其余 1796 张图像的最大距离与最小距离之比。这些比值的中位数是 4.12，80% 的图像比值在 3.03 到 5.57 之间。而 1797 个具有 64 个独立均匀坐标的点，其中位数约为 1.61。可见数字数据表现得像维数低得多的数据，最近邻方法在它们上面效果很好。第五章会用到这一点；本卷第四部分还会回到维数高、结构维数低的数据。

::: check chk:dmx-dimension
1. 正方形$[-1, 1]^2$中位于单位圆内的部分占多少？
2. 证明中，为什么$(\xi - \xi')^2$的均值等于$2\sigma^2$？
3. $\mathbb{R}^{100}$中一个点的各坐标都是同一个随机数的副本。该定理适用吗？
:::
