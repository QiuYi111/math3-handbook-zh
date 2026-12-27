---
title: 压缩映射与不动点定理
---

映射$f \colon X \to X$的[不动点]{.idx}是满足$f(p) = p$的点$p$。N1的压缩映射是将一个区间映到自身的映射，它以因子$L < 1$（@def:contraction）缩小所有距离。该定义只用到距离，因此在每个度量空间中都有意义。

::: definition def:cmap-contraction (压缩映射)
设$(X, d)$为一个度量空间。映射$f \colon X \to X$称为**压缩映射**，或简称压缩，如果存在一个数$L$，使得$0 \le L < 1$且
$$ d(f(x), f(y)) \le L \, d(x, y) \qquad \text{for all } x, y \in X . $$ {#eq:cmap-contraction}
这样的数$L$是$f$的压缩常数。
:::

::: lean def:cmap-contraction
:::

压缩映射是利普希茨常数小于$1$（@def:mcont-lipschitz）的利普希茨映射，因此是连续的。在@fig:cmap-shrinking-images中，平面内一个圆盘经压缩映射后的像不断缩小，最终汇聚于一点。

::: figure fig:cmap-shrinking-images {fig=n3-cmap-shrinking-images width=0.55}
一个圆盘$D$及其在映射$f$下的像$f(D), \dots, f^5(D)$。该映射将平面绕原点旋转$40^\circ$，按因子$0.6$缩小，再平移向量$(1, 0.4)$。每一步半径都按因子$0.6$缩小，这些圆盘最终汇聚到$f$的不动点$p$。
:::

用$f^n$表示$f$的$n$次复合，其中$f^0$是恒等映射。对点$x_0$，序列$x_n = f^n(x_0)$是$x_0$的迭代序列，且$x_{n+1} = f(x_n)$。

::: theorem thm:cmap-banach (巴拿赫不动点定理)
设$(X, d)$为非空完备度量空间，$f \colon X \to X$为压缩常数是$L$的压缩映射。则：

1. $f$有且仅有一个不动点 $p$；
2. 对于每一个$x_0 \in X$，迭代序列$x_n = f^n(x_0)$收敛到$p$；
3. 先验界对每个$n$成立：
$$ d(x_n, p) \le \frac{L^n}{1 - L} \, d(x_0, x_1) . $$ {#eq:cmap-apriori}
:::

::: proof
对$n \ge 1$，@eq:cmap-contraction给出$d(x_n, x_{n+1}) = d(f(x_{n-1}), f(x_n)) \le L \, d(x_{n-1}, x_n)$。由归纳法得$d(x_n, x_{n+1}) \le L^n d(x_0, x_1)$。由@prop:cmpl-geometric-steps（取$C = d(x_0, x_1)$和$r = L$），数列$(x_n)$是柯西数列，且对$m > n$有$d(x_n, x_m) \le L^n d(x_0, x_1)/(1 - L)$。空间$X$完备，因此$x_n$有极限$p$。

映射$f$连续，所以$f(x_n) \to f(p)$。但$f(x_n) = x_{n+1} \to p$，而一个序列至多有一个极限（@prop:mtop-limit-unique）。所以$f(p) = p$。若$q$是另一个不动点，则$d(p, q) = d(f(p), f(q)) \le L \, d(p, q)$。由于$L < 1$，这推出$d(p, q) = 0$，因此$q = p$。这就证明了第1和第2部分。对于第3部分，在$d(x_n, x_m)$的界中令$m \to \infty$，并利用距离的连续性。
:::

::: lean thm:cmap-banach
:::

先验界能预先说明多少步可达到所需精度。第二个界利用迭代的最后一步，通常要精确得多。

::: proposition prop:cmap-a-posteriori (后验界)
设$f$、$L$和$p$如@thm:cmap-banach中所述。则对每个$x \in X$
$$ d(x, p) \le \frac{d(x, f(x))}{1 - L} , $$ {#eq:cmap-distance-bound}
且迭代项对$n \ge 1$满足$d(x_n, p) \le \dfrac{L}{1 - L} \, d(x_{n-1}, x_n)$。
:::

::: proof
由三角不等式得$d(x, p) \le d(x, f(x)) + d(f(x), f(p)) \le d(x, f(x)) + L \, d(x, p)$。把最后一项移到左边，再除以$1 - L$。对于第二个界，由$d(x_n, p) = d(f(x_{n-1}), f(p)) \le L \, d(x_{n-1}, p)$，在@eq:cmap-distance-bound中取$x = x_{n-1}$得$d(x_{n-1}, p) \le d(x_{n-1}, x_n)/(1 - L)$。
:::

::: lean prop:cmap-a-posteriori
:::

由@eq:cmap-distance-bound，若点被$f$移动得很少，它就离不动点很近；因此$d(x, f(x))$可以检验任何来源的任何近似解。

## 区间情形

$\mathbb{R}$中的闭区间$I$是完备空间$\mathbb{R}$的闭集，因此由@thm:cmpl-closed-subspace知其完备。取$X = I$，由@thm:cmap-banach和@prop:cmap-a-posteriori可得到N1的@thm:contraction-fixed-point。N1用导数求压缩常数：若$g$将$I$映到自身，且在$I$上$|g'| \le L < 1$，则$g$是压缩映射，压缩常数为$L$（@prop:num-derivative-contraction）。

对于$[0, 1]$上的$g = \cos$，函数值属于$[\cos 1, 1] \subseteq [0, 1]$，且$|g'| = |\sin| \le \sin 1 \approx 0.8415$。@fig:cmap-opening展示了从$x_0 = 0$出发的迭代，@exr:cmap-cosine比较了这两个界。

同样的方法适用于平面，使用最大范数$|(x, y)|_\infty = \max(|x|, |y|)$及其产生的距离。

::: example ex:cmap-plane-system (二元方程组)
考虑方程组
$$ x = \tfrac13 \sin(x + y) , \qquad y = \tfrac13 \cos(x - y) . $$
设$\mathbb{R}^2$上的$f(x, y) = \big( \tfrac13 \sin(x + y), \tfrac13 \cos(x - y) \big)$。正弦和余弦是利普希茨常数为$1$的利普希茨函数，所以
$$ \tfrac13 |\sin(x + y) - \sin(x' + y')| \le \tfrac13 \big( |x - x'| + |y - y'| \big) \le \tfrac23 \, |(x, y) - (x', y')|_\infty , $$
第二个坐标也满足同样的界。因此$f$是完备空间$(\mathbb{R}^2, d_\infty)$上的压缩映射，压缩常数$L = \tfrac23$，该方程组恰有一个解。由$(0, 0)$知第一次迭代为$(0, \tfrac13)$，所以先验界要达到误差小于$10^{-6}$，需要$(\tfrac23)^n \le 10^{-6}$，即$n \ge 35$。后验界$2 \, d_\infty(x_{n-1}, x_n)$在$n = 14$时小于$10^{-6}$。解精确到小数点后六位为$(0.154873, 0.328331)$。
:::

## 两个条件

@thm:cmap-banach的两个条件都重要。映射$f(x) = x/2$在空间$(0, 1]$上以$L = \tfrac12$为收缩因子，且没有不动点，因为它的迭代收敛到$0$，而该点位于空间之外。这个空间不完备。

因子$L < 1$必须对所有点对都相同。仅仅$f$缩小每个距离是不够的。

::: example ex:cmap-no-fixed-point (一个缩小距离却没有不动点的映射)
设$f(x) = \sqrt{x^2 + 1}$在$\mathbb{R}$上。其导数$x/\sqrt{x^2 + 1}$的大小小于$1$，因此中值定理给出$|f(x) - f(y)| < |x - y|$对$x \ne y$成立。但对每个$x$都有$f(x) > |x| \ge x$，所以$f$无不动点。比值$|f(x) - f(y)|/|x - y|$当$x$和$y$趋于$\infty$时趋近于$1$，因此不存在常数$L < 1$成立。
:::

@sec:cmap-beyond显示，在紧空间上，较弱的条件$d(f(x), f(y)) < d(x, y)$就足够了。

::: check chk:cmap-banach
1. $f(x) = x/2 + 1$是$\mathbb{R}$的压缩映射吗？求其不动点和$f^n(0)$。
2. $f(x) = x^2$是$[0, \tfrac13]$的收缩形式吗？是$[0, 1]$的收缩形式吗？
3. 压缩常数$L = \tfrac12$的压缩映射把点$x$移动$d(x, f(x)) = 10^{-3}$。估计点$x$到不动点的距离。
:::
