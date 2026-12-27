---
title: 练习
---

::: exercise exr:hkk-triangle {level=1}
证明高为 $1$ 的等边三角形面积为 $\frac{1}{\sqrt3}$，并且一根单位长度的针可以在它里面转动，直到两端互换位置。
:::

::: exercise exr:hkk-three-steps {level=1}
构造 $k = 3$ 和 $\alpha = \frac34$ 时的树。计算上界 @eq:hkk-perron，以及最后一个心形和所有耳状部分的面积之和。最后一个细三角形沿底边的哪一段移动？精确面积是 $0.407 \, |T|$。为什么它比面积之和小？
:::

::: exercise exr:hkk-crossing {level=1}
两条宽为$\delta$的带状区域在平面内以角度$\theta \in (0, \frac\pi2]$相交。求它们公共部分的面积。
:::

::: exercise exr:hkk-product {level=1}
设 $B$ 是 $\mathbb{R}^2$ 中的贝西科维奇集，且 $n \ge 3$。证明 $B \times [0, 1]^{n-2}$ 是 $\mathbb{R}^n$ 中的贝西科维奇集。
:::

::: exercise exr:hkk-deltoid {level=2}
1. 用积分 $\frac12 \int_0^{2\pi} \operatorname{Im}(\bar z z') \, d\theta$ 计算 @ex:hkk-deltoid 中三尖瓣线内部的面积。
2. 证明三尖瓣线是一条简单闭曲线，并且例子中所有单位线段都位于它内部的闭区域中。提示：考虑所有满足 $\frac14(u_1 + u_2 + u_3)$、$|u_i| = 1$ 和 $u_1 u_2 u_3 = 1$ 的点。
:::

::: exercise exr:hkk-best-ratio {level=2 source=schoenberg1962}
1. 证明 $\alpha^{2k} + 2(1 - \alpha)$ 在 $\alpha_k = k^{-1/(2k-1)}$ 处取最小值，并且最小值除以 $\frac{\log k}{k}$ 趋于 $1$。
2. 现在让第 $i$ 步有它自己的比值 $\alpha_i$。证明最后的心形和所有耳状部分合起来的面积为 $\big( P_k^2 + 2 \sum_{i=1}^k (P_{i-1} - P_i)^2 \big) |T|$，其中 $P_i = \alpha_1 \cdots \alpha_i$。
3. 证明这个因子的最小值是 $\frac{2}{k+2}$。哪些比值能达到它？
:::

::: exercise exr:hkk-pal {level=2}
1. 在把帕尔构造与面积 $0.01$、间距为 $1$ 的线连接起来时，针沿交叉线滑动多远？
2. 设一根单位长度的针在测度为 $0$ 的集合 $K$ 中连续移动。证明它的方向不变。
:::

::: exercise exr:hkk-kakeya-l1 {level=2}
1. 证明 $\lVert K_\delta f \rVert_\infty \le \lVert f \rVert_\infty$ 和 $\lVert K_\delta f \rVert_{L^1(S^{n-1})} \le C \delta^{-(n-1)} \lVert f \rVert_1$。
2. 证明第二个界中 $\delta$ 的幂次不能改得更好。
:::

::: exercise exr:hkk-lower {level=2}
设 $0 < \delta \le \frac14$。在平面上，当 $|x| \le 1$ 时令 $f(x) = \min(\frac1\delta, \frac{1}{|x|})$，其余地方令 $f = 0$。计算 $\lVert f \rVert_2$，并求 $K_\delta f$ 的一个下界。由此推出 @thm:hkk-cordoba 中对数项的幂次 $\frac12$ 不能再小。
:::

::: exercise exr:hkk-dimension {level=3}
证明 @lem:hkk-dimension。
:::

::: exercise exr:hkk-slices {level=3}
证明 @lem:hkk-slices。用函数 $\varepsilon^{1/p} f(x') e^{-(\varepsilon x_n)^2/p}$ 和 $\varepsilon^{1/p'} g(x') e^{-(\varepsilon x_n)^2/p'}$ 检验 $m$。
:::

::: exercise exr:hkk-tubes {level=3}
1. 在平面上，设 $T_1, \dots, T_N$ 是宽为 $\delta \le \frac12$ 的管状区域，它们的方向之间的夹角至少为 $\delta$。证明 $\big| \bigcup T_j \big| \ge \frac{c N \delta}{\log(1/\delta)}$。
2. 将三角形$T$切割成$2^k$个薄三角形，如图@thm:hkk-perron所示。证明它们的任意平移后的并集面积至少为$\frac ck |T|$。
:::

::: exercise exr:hkk-partial-sums {level=3}
对于$f \in L^p(\mathbb{T}^2)$，设$S_N f$为傅里叶级数在$|k| \le N$上的部分和。设$1 \le p < \infty$和$p \ne 2$。证明存在一个函数$f \in L^p(\mathbb{T}^2)$，使得$S_N f$在$L^p$中不收敛。
:::

::: exercise exr:hkk-box {level=3}
证明 @prop:hkk-restriction-kakeya。
:::

::: exercise exr:hkk-wolff {level=4 source=wolff1995}
设 $T_1, \dots, T_N$ 是 $\mathbb{R}^3$ 中宽为 $\delta \le \frac12$ 的管状区域，它们的方向之间的夹角至少为 $\delta$，并设 $N \ge c_0 \delta^{-2}$。设 $\theta_{jk} \in [0, \frac\pi2]$ 是 $T_j$ 和 $T_k$ 所在的直线之间的夹角。假设存在 $\theta_0 > 0$，使得重叠至少有一半来自大夹角：
$$ \sum_{\theta_{jk} \ge \theta_0} |T_j \cap T_k| \ge \frac12 \sum_{j, k} |T_j \cap T_k| . $$
证明并集的体积至少为$c \, \delta^{1/2} \, (\log \frac1\delta)^{-1/2}$，其中$c$依赖于$c_0$和$\theta_0$。
:::

::: exercise exr:hkk-finite-fields {level=4 source=dvir2009}
设 $F$ 是一个有 $q$ 个元素的域，并且 $K \subseteq F^n$ 在每个方向上都含有一条直线：对每个 $b \in F^n$，$b \ne 0$，存在 $a \in F^n$，使得对所有 $t \in F$ 都有 $a + tb \in K$。证明
$$ |K| \ge \binom{q + n - 1}{n} \ge \frac{q^n}{n!} . $$
:::

::: exercise exr:hkk-search {level=2 compute=true}
设 $k = 6$。从六个相等的比值 $\alpha_6$ 出发，每次只改动一个比值，条件是树的精确面积下降。把结果与 $\frac{2}{k+2}$ 以及 @exr:hkk-best-ratio 中的比值进行比较。然后计算 $k = 3$ 时比值 $\frac23$、$\frac78$、$\frac23$ 对应的面积。$\frac{2}{k+2}$ 是最小面积吗？
:::

::: exercise exr:hkk-lean {level=2 lean=true}
设 $\alpha_k = 1 - \frac{\log k}{k}$。在 Lean 中证明：当 $k \to \infty$ 时，$\alpha_k^{2k} + 2(1 - \alpha_k) \to 0$。
:::

::: lean exr:hkk-lean
:::

## 谈谈它

- 将一张纸剪成八个薄三角形，并像@fig:hkk-step所示那样滑动它们。测量堆叠后阴影能变得多小。
- 向朋友解释，为什么直径为 $1$ 的圆盘不是针的最佳活动区域。
- 讨论：正方形是乘法器，而圆盘不是。是边界上的哪个性质决定了这一点？
