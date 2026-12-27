---
title: 许多几乎正交的向量
---

在$\mathbb{R}^n$中，至多有$n$个两两正交的非零向量，因为它们线性无关。假设我们接受所有绝对值小于固定小数$\varepsilon$的余弦值，例如当$\varepsilon = 0.1$时，接受$84.3$到$95.7$度之间的夹角。最多能容纳多少个向量？答案是$n$的指数级。

::: proposition prop:rvd-almost-orthogonal (指数级多的方向) {lean="none: a random construction, and no file is planned"}
设 $0 < \varepsilon < 1$，设 $N \ge 1$为整数，且满足 $N \le e^{n \varepsilon^2 / 4}$。存在单位向量 $x_1, \ldots, x_N$属于 $\mathbb{R}^n$，使得对所有 $i \ne j$都有 $\lvert \langle x_i, x_j \rangle \rvert < \varepsilon$。
:::

我们随机选取立方体的顶点，并证明这种选择以正概率成功。

::: proof
设$x_1, \ldots, x_N$的坐标是独立的随机符号，除以$\sqrt n$。这些是单位向量。对于$i \ne j$，$n \langle x_i, x_j \rangle$是$n$个独立变量的和：两个独立符号的乘积仍是独立的符号。由@thm:hoeffding，取值于$[-1, 1]$。
$$ \mathbb{P}\big( \lvert \langle x_i, x_j \rangle \rvert \ge \varepsilon \big) \le 2 e^{-n \varepsilon^2/2} . $$
有$\frac{N(N-1)}{2}$组配对。由并集界限（@thm:union-bound）可知，至少有一组配对出现$\lvert \langle x_i, x_j \rangle \rvert \ge \varepsilon$的概率至多为$N(N-1) \, e^{-n \varepsilon^2/2}$。该值小于$N^2 e^{-n \varepsilon^2/2} \le 1$。因此，以正概率不存在这样的配对，这样的向量是存在的。
:::

对于$n = 10{,}000$和$\varepsilon = 0.1$，上限是$e^{25}$，超过$7 \cdot 10^{10}$个向量。

对于$n = 50$和$\varepsilon = 0.3$，该命题给出$N = 3$，但贪心搜索能找到超过$200$个向量（@exr:rvd-greedy）。当$n$很大时，关键在于阶数：维度达到$\varepsilon^{-2} \log N$的量级就足以容纳$N$个向量。第三章对随机投影下$N$个任意点的距离给出了相同的条件。

在@fig:rvd-angles中，随机数对之间的角度随着$n$的增长而聚集在$90$度附近。

::: figure fig:rvd-angles {fig=p8-rvd-angles width=0.9}
在维度$n = 3$、$30$和$300$中，两个独立随机方向之间夹角的密度。它与$\sin^{n-2} \alpha$成正比。虚线位于$80$度和$100$度处。夹角落在两虚线之间的概率分别为$0.17$（当$n = 3$时）、$0.65$（当$n = 30$时）和$0.997$（当$n = 300$时）。
:::

图中的密度由@prop:rvd-coordinates得到。由旋转不变性，我们可以固定其中一个方向为$e_1$。角$y$的余弦的密度与$(1 - y^2)^{(n-3)/2}$成正比，由$y = \cos \alpha$得$\lvert dy \rvert = \sin \alpha \, d\alpha$，所以角的密度与$\sin^{n-2} \alpha$成正比。

余弦值远小于$1/\sqrt n$时，相较于正交基几乎不会带来增益。

::: example ex:rvd-rank (微小的余弦无助。)
设$x_1, \ldots, x_N$是$\mathbb{R}^n$中的单位向量，且对$i \ne j$有$\lvert \langle x_i, x_j \rangle \rvert \le \varepsilon$，设$G$是它们的内积矩阵。它至多有$n$个不等于$0$的特征值，这些特征值之和为$\operatorname{tr} G = N$。由柯西-施瓦茨不等式，有$N^2 \le n \operatorname{tr}(G^2)$和$\operatorname{tr}(G^2) = \sum \langle x_i, x_j \rangle^2 \le N + N^2 \varepsilon^2$。所以
$$ N \, (1 - n \varepsilon^2) \le n . $$
当$\varepsilon = \frac{1}{2 \sqrt n}$时，这给出$N \le \frac43 n$。
:::

::: check chk:rvd-almost-orthogonal
1. 在哪个维度下，该命题给出一百万个具有$\varepsilon = 0.1$的向量？
2. 为什么证明要用到所有两两乘积，虽然不同对的乘积并不独立？
3. 找出$\mathbb{R}^n$中的$2n$个单位向量，使得对所有$i \ne j$都有$\langle x_i, x_j \rangle \le 0$。为什么它们不违背本节对完全正交向量的界？
:::
