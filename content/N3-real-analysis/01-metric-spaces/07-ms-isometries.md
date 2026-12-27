---
title: 保距映射
---

两个度量空间可能以新的形式表示为同一个空间。区间$[0, 1]$和区间$[5, 6]$作为集合不同，但平移$x \mapsto x + 5$将第一个区间的每一个距离对应到第二个区间的相同距离。本卷所提出的问题仅涉及距离，因此这两个区间是相同的。

::: definition def:ms-isometry (等距变换)
设$(X, d_X)$和$(Y, d_Y)$为度量空间。如果$f \colon X \to Y$满足下列说法，就称它是**等距嵌入**：
$$ d_Y(f(x), f(x')) = d_X(x, x') \quad \text{for all } x, x' \in X . $$
**等距变换** 是一个满射的等距嵌入 $Y$。当存在从 $X$ 到 $Y$ 的等距变换时，两个空间是 **等距的**。
:::

::: lean def:ms-isometry
:::

等距嵌入是单射的：如果$f(x) = f(x')$，则$d_X(x, x') = 0$，所以$x = x'$。因此，等距映射是双射，其逆映射是从$Y$到$X$的等距映射。两个等距嵌入的复合仍是等距嵌入。任何仅以度量表述的度量空间性质，例如有界性或集合的直径，对于两个等距空间来说都相同。

等距嵌入$f \colon X \to Y$使$X$成为$Y$的子空间$f(X)$的等距复制。由@exr:ms-kuratowski可知，每个度量空间都与有界函数空间$B(X)$的某个子空间等距。

## 直线的等距变换

::: example ex:ms-isometries-line (直线的等距变换)
$\mathbb{R}$到自身的等距变换是映射$x \mapsto x + c$和$x \mapsto -x + c$，其中$c$是实数。

两种情况都保持距离，因为$|(x + c) - (y + c)| = |x - y|$和$|(-x + c) - (-y + c)| = |x - y|$。反过来，设$f$是$\mathbb{R}$在自身上的等距嵌入，定义$c = f(0)$和$g(x) = f(x) - c$。则$g$保持距离且$g(0) = 0$，所以对每个$x$都有$|g(x)| = |x|$。因此$g(1) = 1$或$g(1) = -1$。

假设 $g(1) = 1$。对每个 $x$，数 $g(x)$是 $x$ 或 $-x$，且 $|g(x) - 1| = |x - 1|$。若 $g(x) = -x$ 与 $x \ne 0$，则得到 $|x + 1| = |x - 1|$，所以 $x = 0$，这是错误的。因此 $g(x) = x$ 且 $f(x) = x + c$。同样地，$g(1) = -1$ 得到 $f(x) = -x + c$。
:::

证明显示了更多：$\mathbb{R}$在自身上的等距嵌入已经是满射。这在其他空间中不成立。映射$x \mapsto x + 1$是$[0, \infty)$在自身上的等距嵌入，但其像集$[1, \infty)$遗漏了$0$。

::: example ex:ms-isometric-embeddings (等距嵌入)
1. 映射$x \mapsto (x, 0)$是$\mathbb{R}$在平面中的等距嵌入，这里的平面可分别采用度量$d_1$、$d_2$或$d_\infty$中的任意一个。
2. 映射$x \mapsto (x_1, x_2, \ldots, x_n, 0, 0, \ldots)$是$\mathbb{R}^n$（采用度量$d_2$）到$\ell^2$中的等距嵌入。同样地，$\mathbb{R}^n$（采用度量$d_1$）可嵌入$\ell^1$，$\mathbb{R}^n$（采用度量$d_\infty$）可嵌入$\ell^\infty$。
3. 数列是定义在$\mathbb{N}$上的函数。因此，有界数列是$B(\mathbb{N})$中的一个点，$\ell^\infty$的距离$d_\infty$就是$B(\mathbb{N})$的一致距离。所以$\ell^\infty$和$B(\mathbb{N})$是同一个度量空间。
4. 采用$d_1$的平面与采用$d_\infty$的平面等距。映射$f(x_1, x_2) = (x_1 + x_2, x_1 - x_2)$是从$(\mathbb{R}^2, d_1)$到$(\mathbb{R}^2, d_\infty)$的等距变换，因为对实数$s$和$t$有$\max(|s + t|, |s - t|) = |s| + |t|$。它把@fig:ms-opening中菱形的顶点$(\pm 1, 0)$和$(0, \pm 1)$映射到正方形的四个顶点$(\pm 1, \pm 1)$。
:::

## 乘积度量

平面是$\mathbb{R} \times \mathbb{R}$的乘积，其三个度量$d_1$、$d_2$和$d_\infty$均由各因子上的距离构造而成。相同的构造方法适用于任意两个度量空间。

::: definition def:ms-product-metric (乘积度量)
设$(X, d_X)$和$(Y, d_Y)$为度量空间。对于笛卡尔积$X \times Y$（@def:cartesian-product）中的点$p = (x, y)$和$q = (x', y')$，记$a = d_X(x, x')$和$b = d_Y(y, y')$，并定义
$$ d_1(p, q) = a + b , \qquad d_2(p, q) = \sqrt{a^2 + b^2} , \qquad d_\infty(p, q) = \max(a, b) . $$
这三个函数是$X \times Y$上的**乘积度量**。
:::

::: lean def:ms-product-metric
:::

::: proposition prop:ms-product-metric (乘积度量是度量)
函数$d_1$、$d_2$和$d_\infty$是$X \times Y$上的度量，且
$$ d_\infty \le d_2 \le d_1 \le 2\, d_\infty . $$ {#eq:ms-product-comparison}
:::

::: proof
正性与对称性来自$d_X$和$d_Y$：这三个数都恰好为 0，当且仅当$a = b = 0$，即当且仅当$x = x'$且$y = y'$。对于三角不等式，取第三个点$r = (x'', y'')$，记$a' = d_X(x', x'')$、$b' = d_Y(y', y'')$、$a'' = d_X(x, x'')$和$b'' = d_Y(y, y'')$。两个因子的三角不等式给出$a'' \le a + a'$和$b'' \le b + b'$。

对于$d_1$，将两个不等式相加。对于$d_\infty$，注意$a'' \le a + a' \le \max(a, b) + \max(a', b')$，同样适用于$b''$。对于$d_2$，函数$\sqrt{s^2 + t^2}$随着$s \ge 0$和$t \ge 0$增大而增大，所以
$$ d_2(p, r) = \sqrt{a''^2 + b''^2} \le \sqrt{(a + a')^2 + (b + b')^2} \le \sqrt{a^2 + b^2} + \sqrt{a'^2 + b'^2} . $$
最后一步是平面（@prop:ms-euclidean-triangle）中向量$(a, b)$和$(a', b')$关于$d_2$的三角不等式。

这个比较对任意两个满足$a, b \ge 0$的数都成立，如@eq:ms-plane-comparison所示：$\max(a, b)^2 \le a^2 + b^2 \le (a + b)^2$，以及$a + b \le 2 \max(a, b)$。
:::

::: lean prop:ms-product-metric
:::

采用这三种度量中的任意一种，所得乘积都使映射$x \mapsto (x, y_0)$成为$X$到$X \times Y$中的等距嵌入，其中$y_0 \in Y$固定。该构造借助相同公式$\sum a_i$、$(\sum a_i^2)^{1/2}$和$\max a_i$推广到$n$个因子，比较结果变为$d_\infty \le d_2 \le d_1 \le n\, d_\infty$。

## 相差常数倍时球相同的度量

这三种乘积度量给出不同的球，但其中一个度量下的每个球，都包含另一个度量下与它同心的球。由@eq:ms-product-comparison可知，对每个点$p$和每个$r > 0$，
$$ B_1(p, r) \subseteq B_2(p, r) \subseteq B_\infty(p, r) \subseteq B_1(p, 2r) , $$
其中下标表示球所用的度量。距离越大，球越小，因此球的顺序与度量的顺序相反。在平面上，这就是@fig:ms-opening中菱形在圆盘内、圆盘在正方形内，以及两倍大的正方形在菱形内。

一般地，若同一集合$X$上的两个度量$d$和$d'$满足：存在常数$c > 0$和$C > 0$，使得
$$ c\, d(x, y) \le d'(x, y) \le C\, d(x, y) \quad \text{for all } x, y \in X . $$ {#eq:ms-comparable}
然后对每个点$B_d(x, r/C) \subseteq B_{d'}(x, r) \subseteq B_d(x, r/c)$和每个$x$，都有$r > 0$。因此，一个集合在$d$下是有界的，当且仅当它在$d'$下是有界的。第二章表明，这样的度量也具有相同的开集、相同的收敛序列和相同的极限。因此，关于$\mathbb{R}^n$的许多命题可以使用$d_1$、$d_2$或$d_\infty$中证明最简短的那个。

并非每一个集合上的两个度量都能以这种方式相互比较。在$\mathbb{R}$上，通常的度量与@ex:ms-metric-from-injection的度量$|\arctan x - \arctan y|$不可比：前者使$\mathbb{R}$无界，后者使其有界。度量@exr:ms-truncated-metric的$\min(|x - y|, 1)$也是有界的，但它与通常度量具有相同的细小邻域。第二章将具有相同开集的度量称为等价的，这比@eq:ms-comparable是一个更弱的条件。

::: check chk:ms-isometries
1. 映射$x \mapsto 2x$是否是$\mathbb{R}$在自身上的等距嵌入？映射$x \mapsto (\cos x, \sin x)$是否是$\mathbb{R}$在具有$d_2$的平面上的等距嵌入？
2. 计算乘积空间$\mathbb{R} \times \{0, 1\}^3$中点$(0, 000)$与$(3, 110)$之间的$d_1$、$d_2$和$d_\infty$，其中$\{0, 1\}^3$采用汉明距离。
3. 求常数$c$和$C$，使$c\, d_2 \le d_1 \le C\, d_2$在$\mathbb{R}^2$上成立，并说明更小的$C$不成立。
:::
