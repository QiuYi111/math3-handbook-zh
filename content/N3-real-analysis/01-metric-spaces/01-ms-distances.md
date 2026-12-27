---
title: 直线与平面中的距离
---

在实数轴上，两个数$x$与$y$之间的距离是$|x - y|$，即它们之间的线段长度。N1 在极限的每一个定义中都使用了这个距离：$a_n \to L$表示$|a_n - L|$变得很小（且保持很小）（@def:sequence-limit）。关于它的三个事实完成了大部分工作。对所有实数$x$，都有$y$和$z$：

1. $|x - y| \ge 0$，以及仅用于 $x = y$ 的 $|x - y| = 0$；
2. $|x - y| = |y - x|$;
3. $|x - z| \le |x - y| + |y - z|$.

前两条由绝对值的性质得出（@prop:reals-abs-rules）。第三条是将范数 N1 的三角不等式（@thm:reals-triangle）应用于两个数 $x - y$ 和 $y - z$，其和为 $x - z$。换句话说，第三条规则说明：经过第三点 $y$ 的绕路永远不比从 $x$ 直接到 $z$ 短（@fig:ms-triangle）。

::: figure fig:ms-triangle {fig=n3-ms-triangle width=0.9}
三角不等式$d(x, z) \le d(x, y) + d(y, z)$的一个旁路。（a）从$x$经$y$到$z$的路径比直线路径更长。（b）当$y$位于$x$到$z$的线段上时，绕路没有代价，两边相等。
:::

## 平面上的三个距离

平面上的一个点是一对实数 $x = (x_1, x_2)$。下面提到的两个点 $x$ 和 $y$ 之间的距离，结合了两个坐标差 $|x_1 - y_1|$ 和 $|x_2 - y_2|$。

欧几里得距离是从$x$到$y$的线段长度，根据勾股定理：
$$ d_2(x, y) = \sqrt{(x_1 - y_1)^2 + (x_2 - y_2)^2} . $$
出租车距离是从 $x$ 到 $y$ 的最短路径长度，该路径仅平行于坐标轴移动，如同城市中由方格组成的街道上的汽车行驶：
$$ d_1(x, y) = |x_1 - y_1| + |x_2 - y_2| . $$
最大距离是两个差值中的较大者：
$$ d_\infty(x, y) = \max \big( |x_1 - y_1|, |x_2 - y_2| \big) . $$
一个棋子在棋盘上从方格$x$移动到方格$y$需要$d_\infty(x, y)$步，因为每一步最多使一个坐标改变1。

::: example ex:ms-three-distances (两点间的三个距离)
设 $x = (1, 2)$ 和 $y = (4, 6)$。坐标之差为 $3$ 和 $4$。所以 $d_2(x, y) = \sqrt{9 + 16} = 5$、$d_1(x, y) = 3 + 4 = 7$ 和 $d_\infty(x, y) = \max(3, 4) = 4$。
:::

在例子$d_\infty \le d_2 \le d_1$中，这对任意两点都成立。写出$a = |x_1 - y_1|$和$b = |x_2 - y_2|$。然后$\max(a, b)^2 \le a^2 + b^2 \le (a + b)^2$，平方根保持非负数的顺序。也$a + b \le 2 \max(a, b)$。所以
$$ d_\infty(x, y) \le d_2(x, y) \le d_1(x, y) \le 2\, d_\infty(x, y) . $$ {#eq:ms-plane-comparison}
这些不等式解释了@fig:ms-opening。到原点的$d_1$-距离不超过1的所有点的集合位于圆内，而圆又位于到原点的$d_\infty$-距离不超过1的所有点构成的正方形内。

出租车距离在两点之间有多种最短路径，如@fig:ms-taxicab-paths所示，而欧几里得距离只有一条，即线段。

::: figure fig:ms-taxicab-paths {fig=n3-ms-taxicab-paths width=0.6}
从$p = (0, 0)$到$q = (4, 3)$的四条最短街道路径。每一条路径向右走4个街区，向上走3个街区，顺序不同，因此长度为$7 = d_1(p, q)$。这样的路径共有$\binom{7}{3} = 35$条。虚线段的长度为$5 = d_2(p, q)$，但它跨越了街区。
:::

## 平面上的三角不等式

每条距离都满足直线上的三条距离法则。前两条法则从三条距离的公式中可以清楚看出。对于三角不等式，$d_1$和$d_\infty$可由直线性质得出。取平面上三个点$x$、$y$和$z$，对每个坐标分别应用直线上的三角不等式：
$$ |x_i - z_i| \le |x_i - y_i| + |y_i - z_i| \qquad (i = 1, 2) . $$
将两个不等式相加得 $d_1(x, z) \le d_1(x, y) + d_1(y, z)$。对于 $d_\infty$，每一边的右边至多为 $d_\infty(x, y) + d_\infty(y, z)$，因此两个左边中较大的一个也至多等于这个和。

对于$d_2$，坐标在平方根内混合，我们需要一个额外的不等式。我们将其表述为适用于任意长度列表$n$的形式，因为@sec:ms-function-spaces需要这种形式。

::: lemma lem:ms-cauchy-schwarz-sums (求和的柯西-施瓦茨不等式)
对于实数 $a_1, \dots, a_n$ 和 $b_1, \dots, b_n$，
$$ \Big| \sum_{k=1}^n a_k b_k \Big| \le \Big( \sum_{k=1}^n a_k^2 \Big)^{1/2} \Big( \sum_{k=1}^n b_k^2 \Big)^{1/2} . $$
:::

::: proof
放入$A = \sum a_k^2$、$B = \sum b_k^2$和$C = \sum a_k b_k$。若$A = 0$，则每个$a_k$为0，两边均为0。设$A > 0$。对每个实数$t$，平方和
$$ q(t) = \sum_{k=1}^n (t a_k + b_k)^2 = A t^2 + 2 C t + B $$
至少为 0。取 $t = -C/A$，其中二次式 $q$ 取得最小值。则 $q(-C/A) = B - C^2/A \ge 0$，所以 $C^2 \le AB$。开平方得 $|C| \le \sqrt{A}\sqrt{B}$。
:::

::: lean lem:ms-cauchy-schwarz-sums
:::

::: proposition prop:ms-euclidean-triangle (欧几里得距离的三角不等式)
对于$x$、$y$和$z$点，属于$\mathbb{R}^n$，满足$d_2(x, y) = \big( \sum_{k=1}^n (x_k - y_k)^2 \big)^{1/2}$，
$$ d_2(x, z) \le d_2(x, y) + d_2(y, z) . $$
:::

::: proof
将$a_k = x_k - y_k$和$b_k = y_k - z_k$结合，得到$a_k + b_k = x_k - z_k$。由@lem:ms-cauchy-schwarz-sums可知，
$$ \sum (a_k + b_k)^2 = \sum a_k^2 + 2 \sum a_k b_k + \sum b_k^2 \le \sum a_k^2 + 2 \Big(\sum a_k^2\Big)^{1/2} \Big(\sum b_k^2\Big)^{1/2} + \sum b_k^2 . $$
右边是$(\sum a_k^2)^{1/2} + (\sum b_k^2)^{1/2}$的平方。所以$d_2(x, z)^2 \le \big(d_2(x, y) + d_2(y, z)\big)^2$，两边开平方得到结论。
:::

::: lean prop:ms-euclidean-triangle
:::

相同的公式定义了$d_1$、$d_2$和$d_\infty$在$\mathbb{R}^n$上的表达式，对每一个$n$，求和与最大值取遍$n$个坐标。上述证明对每一个$n$均无需修改。代替@eq:ms-plane-comparison的是$d_\infty \le d_2 \le d_1 \le n\, d_\infty$，因为$n$项的和至多是其中最大一项的$n$倍。

## 三条规则

到目前为止的所有距离都遵循相同的三条规则。线或平面的其他性质并未出现在N1中关于极限唯一性或收敛序列有界的证明里。因此，下一节将这三条规则作为任意集合上距离的定义。

::: check chk:ms-distances
1. 计算平面中点$(-1, 3)$和$(2, -1)$的$d_1$、$d_2$和$d_\infty$。
2. 求平面内所有满足$d_1(x, 0) = d_\infty(x, 0)$的点$x$。
3. 检验点$(0, 0)$和$(1, 1)$处的@eq:ms-plane-comparison，并求出$d_1(x, y) = 2\, d_\infty(x, y)$成立的时刻。
:::

## R^n 上的范数 {#sec:ms-norms-link link=N2}

N2 以范数的形式遇到这三种距离。向量的范数度量它的长度，两点之间的距离是它们之差的范数。欧氏范数给出$d_2$，1 范数给出$d_1$，最大范数给出$d_\infty$。在 N2 中，这些范数是等价范数：每个范数至多是另一个范数的常数倍，如@eq:ms-plane-comparison所示。第 7 章研究任意维数空间上的范数，并说明在函数空间上，两个范数不一定等价。
