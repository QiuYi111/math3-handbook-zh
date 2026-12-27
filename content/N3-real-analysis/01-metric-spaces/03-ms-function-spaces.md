---
title: 序列空间与函数空间
---

@sec:ms-distances中的三个距离在实数序列$x = (x_1, x_2, x_3, \dots)$以及区间上的函数中都有对应形式，其中求和换成级数或积分，最大值换成上确界。唯一的新问题是级数可能发散，上确界可能为无穷大。因此，下面每个空间只包含使距离为有限数的序列或函数。

## 三个序列空间

::: definition def:ms-sequence-spaces (空间$\ell^1$、$\ell^2$和$\ell^\infty$)
设$x = (x_k)$和$y = (y_k)$为实数序列，指标为$k = 1, 2, 3, \dots$。

1. $\ell^1$是由满足$\sum_{k=1}^\infty |x_k|$为有限数的序列组成的集合，配备度量$d_1(x, y) = \sum_{k=1}^\infty |x_k - y_k|$。
2. $\ell^2$是由满足$\sum_{k=1}^\infty x_k^2$为有限数的序列组成的集合，配备度量$d_2(x, y) = \big( \sum_{k=1}^\infty (x_k - y_k)^2 \big)^{1/2}$。
3. $\ell^\infty$是有界序列的集合，配备度量$d_\infty(x, y) = \sup_k |x_k - y_k|$。

这些是本章的**序列空间**。我们记作$\lVert x \rVert_1 = d_1(x, 0)$、$\lVert x \rVert_2 = d_2(x, 0)$和$\lVert x \rVert_\infty = d_\infty(x, 0)$。
:::

每个距离值都是有限数。对于$\ell^1$，各项$|x_k - y_k| \le |x_k| + |y_k|$之和收敛，所以比较判别法（@thm:comparison-test）给出有限的$d_1(x, y)$。对于$\ell^2$，不等式$(s - t)^2 \le 2s^2 + 2t^2$（即$(s + t)^2 \ge 0$的另一种形式）起到同样的作用。对于$\ell^\infty$，若对所有$k$都有$|x_k| \le M$和$|y_k| \le M'$，则$|x_k - y_k| \le M + M'$。名称$\ell^p$属于一个空间族，其中每个$p \ge 1$对应一个空间，@exr:ms-lp-spaces讨论了这个空间族。

::: example ex:ms-sequence-spaces (会员与非会员)
1. 序列$x_k = 1/k$属于$\ell^2$，因为$\sum 1/k^2$收敛。它不属于$\ell^1$，因为调和级数发散。
2. 序列$x_k = 2^{-k}$属于这三个空间，且$\lVert x \rVert_1 = 1$，$\lVert x \rVert_2 = (1/3)^{1/2}$，$\lVert x \rVert_\infty = 1/2$。
3. 常数序列$x_k = 1$属于$\ell^\infty$，但不属于另外两个空间。
4. 设$e^{(n)}$是第$n$个位置为1、其余位置为0的序列。当$m \ne n$时，$d_1(e^{(m)}, e^{(n)}) = 2$，$d_2(e^{(m)}, e^{(n)}) = \sqrt{2}$和$d_\infty(e^{(m)}, e^{(n)}) = 1$。因此，这三个空间中每个都含有无穷多个彼此距离固定的点。在$\mathbb{R}^n$中，由波尔查诺-魏尔斯特拉斯定理，这在有界集合内不可能发生；第4章会回到这一差别。
:::

这些例子提示包含关系$\ell^1 \subseteq \ell^2 \subseteq \ell^\infty$，而这些关系成立。属于$\ell^2$的序列满足$x_k^2 \to 0$，所以它有界。属于$\ell^1$的序列对所有足够大的$k$都有$|x_k| \le 1$，于是$x_k^2 \le |x_k|$，所以比较判别法推出它属于$\ell^2$。

对于$\ell^1$和$\ell^\infty$，三角不等式来自直线上的情形，跟在平面上一样。对于$\ell^1$，把不等式$|x_k - z_k| \le |x_k - y_k| + |y_k - z_k|$对$k$求和。对于$\ell^\infty$，右边对每个$k$至多为$d_\infty(x, y) + d_\infty(y, z)$，所以左边的上确界至多为这个和。对于$\ell^2$，需要级数的柯西-施瓦茨不等式。

::: theorem thm:ms-cauchy-schwarz-sequences (序列的柯西-施瓦茨不等式)
设$x$和$y$属于$\ell^2$。则级数$\sum_{k=1}^\infty x_k y_k$绝对收敛，且
$$ \Big| \sum_{k=1}^\infty x_k y_k \Big| \le \lVert x \rVert_2 \, \lVert y \rVert_2 . $$
此外，$d_2$满足三角不等式，所以$\ell^2$连同度量$d_2$构成度量空间。
:::

::: proof
对每一个$n$，将@lem:ms-cauchy-schwarz-sums应用于$|x_1|, \dots, |x_n|$和$|y_1|, \dots, |y_n|$得到
$$ \sum_{k=1}^n |x_k y_k| \le \Big( \sum_{k=1}^n x_k^2 \Big)^{1/2} \Big( \sum_{k=1}^n y_k^2 \Big)^{1/2} \le \lVert x \rVert_2 \, \lVert y \rVert_2 . $$
$\sum |x_k y_k|$的部分和递增且有界，所以该级数收敛，其和至多为$\lVert x \rVert_2 \lVert y \rVert_2$。因此$\sum x_k y_k$绝对收敛（@def:absolute-convergence），而由$|\sum x_k y_k| \le \sum |x_k y_k|$可得该不等式。

对于三角不等式，取$x$、$y$和$z$代入$\ell^2$。每个$n$、@prop:ms-euclidean-triangle代入$\mathbb{R}^n$给出
$$ \Big( \sum_{k=1}^n (x_k - z_k)^2 \Big)^{1/2} \le \Big( \sum_{k=1}^n (x_k - y_k)^2 \Big)^{1/2} + \Big( \sum_{k=1}^n (y_k - z_k)^2 \Big)^{1/2} \le d_2(x, y) + d_2(y, z) . $$
设 $n \to \infty$。左边趋近于 $d_2(x, z)$，因为平方根是连续的，且右边的上界与 $n$无关。所以 $d_2(x, z) \le d_2(x, y) + d_2(y, z)$。正性与对称性可直接从公式中看出。
:::

## 有界函数与统一距离

设 $X$ 为任意集合，设 $B(X)$ 为集合 $f \colon X \to \mathbb{R}$ 上的有界函数集合。N1 定义了有界函数 (@def:uniform-norm) 的一致范数 $\lVert f \rVert_X = \sup_{x \in X} |f(x)|$，并用它来度量一致收敛。这里我们用 $\lVert f \rVert_\infty$ 表示该范数，如同对序列的情况。两个有界函数之间的一致距离为
$$ d_\infty(f, g) = \lVert f - g \rVert_\infty = \sup_{x \in X} |f(x) - g(x)| , $$
两图之间垂直间隙的上确界（@fig:ms-uniform-distance）。

::: figure fig:ms-uniform-distance {fig=n3-ms-uniform-distance width=0.6}
函数$f(x) = \tfrac32 - (x - 1)^2$和$g(x) = \tfrac{x}{2}$在$[0, 2]$上的图像。两图之间最大的垂直距离出现在$x = \tfrac34$，此时$f - g = \tfrac{17}{16}$。因此$d_\infty(f, g) = \tfrac{17}{16}$。
:::

::: theorem thm:ms-uniform-distance (有界函数的空间)
对于每个集合$X$，统一距离$d_\infty$是$B(X)$上的一个度量。
:::

::: proof
两个有界函数的差是有界的，因此$d_\infty(f, g)$是一个有限数，且至少为0。若$d_\infty(f, g) = 0$，则对每个$x$都有$|f(x) - g(x)| \le 0$，所以$f = g$。由于$|f(x) - g(x)| = |g(x) - f(x)|$，具有对称性。对于三角不等式，将@prop:fs-norm-rules的规则$\lVert u + v \rVert_\infty \le \lVert u \rVert_\infty + \lVert v \rVert_\infty$应用于$u = f - g$和$v = g - h$，其和为$f - h$。
:::

对于$X = \{1, 2, 3, \dots\}$定义在$X$上的函数是一个序列，且$B(X)$是$\ell^\infty$。对于$X = \{1, \dots, n\}$，$B(X)$是$\mathbb{R}^n$与$d_\infty$。因此$B(X)$包含了前面例子中最大距离的情形。

在$B(X)$的语言中，有界函数序列$f_n$在$X$上一致收敛于$f$当且仅当$d_\infty(f_n, f) \to 0$，由@prop:fs-uniform-norm。因此，此前N1视为独立概念的均匀收敛，实际上是某个度量空间中点列的收敛。

## $L^1$距离

均匀距离考察两个图形之间的最大间隙。另一种距离则通过积分来考虑所有间隙。设$C[a, b]$为连续函数$f \colon [a, b] \to \mathbb{R}$的集合，并定义
$$ d_1(f, g) = \int_a^b |f(x) - g(x)| \, dx . $$
这是两条曲线之间的面积（@fig:ms-l1-distance）。函数$|f - g|$连续，因此积分存在（@thm:continuous-integrable）。

::: figure fig:ms-l1-distance {fig=n3-ms-l1-distance width=0.6}
与@fig:ms-uniform-distance相同的两个函数。图中两曲线之间的阴影区域是$d_1(f, g)$。两曲线交于$x = (3 + \sqrt{17})/4$，因此该区域分为两部分，其值约为$1.44$。
:::

::: proposition prop:ms-l1-distance ($L^1$距离)
函数$d_1$是$C[a, b]$上的一个度量。
:::

::: proof
非负函数的积分是非负的，所以$d_1(f, g) \ge 0$，对称性显然。对于三角不等式，将$|f - h| \le |f - g| + |g - h|$在$[a, b]$上积分，并利用积分的线性性和单调性（@thm:integral-properties）。对于正性，令$f \ne g$。则$|f - g|$是连续的、非负的，并且在某点为正。因此其积分由@prop:ri-positive-integral为正，且$d_1(f, g) > 0$。
:::

正性证明使用了连续性。在可积函数的更大集合中，那个在点$a$处取值为1、其余地方为0的函数与零函数不同，但它们之间的面积为0。因此$d_1$在这个集合上不是度量，修补这一缺陷导致得到勒贝格空间$L^1$，第13章将遇到这个空间。

两个指标在$C[a, b]$方面方向上进行比较。间隙$|f - g|$在每一点处最多为$d_\infty(f, g)$，所以
$$ d_1(f, g) \le (b - a)\, d_\infty(f, g) . $$ {#eq:ms-l1-uniform}
反过来，没有这样的不等式。在$[0, 1]$上，函数$f_n(x) = x^n$满足$d_1(f_n, 0) = 1/(n + 1)$，该式趋于 0，而对所有$n$，$d_\infty(f_n, 0) = 1$都成立。因此序列$f_n$在度量$d_1$下趋于 0，在度量$d_\infty$下却不趋于 0。与$\mathbb{R}^n$上的三种距离不同，同一函数空间上的两个自然度量可能对哪些序列收敛有不同看法。

::: check chk:ms-function-spaces
1. 设 $x_k = 1/k$ 和 $y_k = 1/(k + 1)$。在 $\ell^\infty$ 中计算 $d_\infty(x, y)$，并利用裂项法求和 $\sum_k |x_k - y_k|$。为何此和不是 $\ell^1$ 的距离？
2. 计算 $f(x) = x$ 和 $g(x) = x^2$ 在 $[0, 1]$ 上的 $d_\infty(f, g)$ 和 $d_1(f, g)$。
3. $x_k = 1/\sqrt{k}$是否在$\ell^2$中？是否在$\ell^\infty$中？
:::
