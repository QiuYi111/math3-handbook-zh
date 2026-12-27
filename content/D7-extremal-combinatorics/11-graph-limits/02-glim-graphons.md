---
title: 图谱与密度
---

## 矩阵作为函数

::: definition def:glim-graphon (图元)
**图元**是一个博雷尔函数$W \colon [0, 1]^2 \to [0, 1]$，且对所有$x, y$都有$W(x, y) = W(y, x)$。几乎处处相等的两个图元视为同一个图元。
:::

把$[0, 1]$中的点看作一个无限图的顶点，把$W(x, y)$看作边$xy$的概率。我们像画矩阵那样画图元：$x$从上到下，$y$从左到右。有时我们需要取值超出$[0, 1]$的函数，例如计算两个图元的差。*有界对称函数*是有界博雷尔函数$U \colon [0, 1]^2 \to \mathbb{R}$，且满足$U(x, y) = U(y, x)$。

每个图都给出一个图元。设$G$的顶点为$1, \dots, n$。从左到右把$[0, 1]$分成区间$I_1, \dots, I_n$，每个区间长为$\frac{1}{n}$，其中$I_i = [\frac{i-1}{n}, \frac{i}{n})$，并把点1加入$I_n$。若$ij$是$G$的边，则当$x \in I_i$且$y \in I_j$时令$W_G(x, y) = 1$；否则令$W_G(x, y) = 0$。@fig:glim-graphon是一个例子。

::: figure fig:glim-graphon {fig=d7-glim-graphon width=1}
（a）顶点为$1, \dots, 5$、边为$12, 13, 23, 34, 45$的图。（b）它的邻接矩阵。（c）图元$W_G$，取值为1的地方涂黑。$x$轴向下，$y$轴向右。
:::

更一般地，设$J_1, \dots, J_k$是将$[0, 1]$划分为若干区间的一个划分。在每个区间$J_i \times J_j$上取常值的函数称为以这些区间为块的*分段常值函数*。$W_G$是以$n^2$个区间$I_i \times I_j$为块、取值为0和1的分段常值函数。它在区间$I_i \times I_i$上取值为0，因为$G$中没有环。

## 小图的密度

回顾@sec:szrl-quasirandom可知，$\hom(H, G)$是把$H$的顶点映到$G$的顶点、并把$H$的每条边映到$G$的边的映射个数。全部映射的个数是$v(G)^{v(H)}$。

::: definition def:glim-hom-density (同态密度)
设$H$是一个图，$U$是一个有界对称函数。$H$在$U$中的**同态密度**是
$$ t(H, U) = \int_{[0, 1]^{V(H)}} \ \prod_{ab \in E(H)} U(x_a, x_b) \ \prod_{a \in V(H)} dx_a . $$ {#eq:glim-hom-density}
对于至少有一个顶点的图$G$，有$t(H, G) = \dfrac{\hom(H, G)}{v(G)^{v(H)}}$。
:::

$H$的每个顶点对应一个变量，每条边对应一个因子。因此，$t(H, G)$是从$H$到$G$的随机映射把边映到边的概率。对于图元，我们为$H$的每个顶点$a$随机选一个点$x_a$。然后让$H$的每条边以概率$W(x_a, x_b)$出现，所有选择相互独立。$t(H, W)$就是所有边都出现的概率。

如果$H$没有边，乘积为空，于是$t(H, U) = 1$。$H$的孤立顶点对应的积分变量不出现，所以它不改变结果。如果$H$是$H_1$和$H_2$的不交并，那么由@thm:fub-fubini可得
$$ t(H, U) = t(H_1, U) \, t(H_2, U) . $$ {#eq:glim-disjoint-union}

::: proposition prop:glim-step-density (分段函数的密度)
设$U$是一个阶梯函数，块为$J_i \times J_j$，其中$J_i$的长为$\alpha_i$，在$1 \le i, j \le k$上取值为$u_{ij}$。则
$$ t(H, U) = \sum_{\theta \colon V(H) \to \{1, \dots, k\}} \ \prod_{a \in V(H)} \alpha_{\theta(a)} \prod_{ab \in E(H)} u_{\theta(a) \theta(b)} . $$ {#eq:glim-step-density}
特别地，对每个至少有一个顶点的图$G$，有$t(H, W_G) = t(H, G)$。
:::

::: proof
立方体$[0, 1]^{V(H)}$是所有盒子$\prod_a J_{\theta(a)}$的并集，其中$\theta$取遍所有映射。在每个这样的盒子上，被积函数的值为常数$\prod_{ab} u_{\theta(a)\theta(b)}$，盒子的体积为$\prod_a \alpha_{\theta(a)}$。当$U = W_G$时，所有$\alpha_i$都等于$\frac{1}{n}$，并且当$\theta$把边映到边时乘积为1，否则为0。因此总和为$n^{-v(H)} \hom(H, G)$。
:::

@fig:glim-density展示了有两条边的路径的求和。共有$2^3 = 8$个盒子。

::: figure fig:glim-density {fig=d7-glim-density width=1}
顶点为$a, c, b$、边为$ac$和$cb$的路径$P$在阶梯函数中的密度。（a）函数$W$，块的长为$\frac{1}{3}$和$\frac{2}{3}$。（b）$a$、$c$、$b$的八个块的选择。条形宽是盒子的体积，高是$W$的两个值的乘积。黑色面积是$t(P, W) = \frac{17}{54} \approx 0.315$。
:::

对图中的路径，有一个更简便的方法。图元$W$中点$x$的*度*是
$$ d_W(x) = \int_0^1 W(x, y) \, dy . $$ {#eq:glim-degree}
如果固定中间顶点所在的点$x$，两条边就相互独立，因此$t(P, W) = \int_0^1 d_W(x)^2 \, dx$。在图中，第一段上的度为$\frac{1}{3} \cdot 1 + \frac{2}{3} \cdot \frac{1}{2} = \frac{2}{3}$，第二段上的度为$\frac{1}{3} \cdot \frac{1}{2} + \frac{2}{3} \cdot \frac{1}{2} = \frac{1}{2}$。结果是$\frac{1}{3} \cdot \frac{4}{9} + \frac{2}{3} \cdot \frac{1}{4} = \frac{17}{54}$。

## 三个极限

::: example ex:glim-product (图元xy)
设$W(x, y) = xy$。变量$x_a$在顶点$a$的每条边对应的因子中各出现一次，所以积分可以分解：
$$ t(H, W) = \int \prod_{a} x_a^{d(a)} \, dx = \prod_{a \in V(H)} \frac{1}{d(a) + 1} , $$ {#eq:glim-product-density}
其中$d(a)$是$a$在$H$中的度。边密度是$t(K_2, W) = \frac{1}{4}$。4-圈的密度是$\left( \frac{1}{3} \right)^4 = \frac{1}{81}$。边密度为$\frac{1}{4}$的随机图只有$\left( \frac{1}{4} \right)^4 = \frac{1}{256}$。由柯西-施瓦茨不等式，边密度相同的图元都不可能低于这个数，@sec:glim-sidorenko则探讨对哪些图$H$这也成立。
:::

::: example ex:glim-half-graph (半图)
设$W(x, y) = 1$当$x + y \ge 1$时成立，否则$W(x, y) = 0$。这就是@fig:glim-opening中的图（b）。边密度是三角形面积$\frac{1}{2}$，且$d_W(x) = x$。三角形$K_3$的密度是立方体中满足$x + y \ge 1$、$x + z \ge 1$和$y + z \ge 1$的点$(x, y, z)$所成集合的体积。令$x' = 1 - x$，同样令$y'$和$z'$。那么这三个数中任意两个之和都不超过1。要么三个数都不超过$\frac{1}{2}$，得到$\frac{1}{8}$；要么恰有一个数$s > \frac{1}{2}$，另外两个都不超过$1 - s$。所以
$$ t(K_3, W) = \frac{1}{8} + 3 \int_{1/2}^1 (1 - s)^2 \, ds = \frac{1}{8} + \frac{1}{8} = \frac{1}{4} . $$

图的图元$F_n$接近$W$。设$x \in I_i$和$y \in I_j$。若$i + j \ge n + 2$，则$x + y \ge 1$，且两个函数在$i \ne j$处均为1。若$i + j \le n$，则两者在零测集外均为0。这两个函数最多在每个$n$块中与$i + j = n + 1$不同，以及在至多$\frac{n}{2}$个与$i = j$和$i + j \ge n + 2$的块中不同。因此$\lVert W_{F_n} - W \rVert_1 \le \frac{1}{2n} + \frac{1}{2n} = \frac{1}{n}$。

$H_n$是由@sec:szrl-bounds决定的半边图，顶点为$a_1, \dots, a_n, b_1, \dots, b_n$；当$i \le j$时，$a_i$与$b_j$相邻。按$a_n, \dots, a_1, b_1, \dots, b_n$的顺序排列，它的矩阵有两个白块，另外两个块看起来像$F_n$，但去掉对角线上的白色格子。它的极限边密度为$\frac{1}{4}$，且不含三角形。如果对每个$i$，把$a_{n+1-i}$与$b_i$视为同一点，并删去自环，就得到$F_n$。这正是它名字中“折叠”的含义。
:::

::: example ex:glim-growing (增长图)
增长图中顶点$i < j$之间有边的概率是$\frac{i}{j}$。若$\frac{i}{n}$接近$x$，且$\frac{j}{n}$接近$y$，则这个概率接近$\frac{x}{y}$。所以期望的极限是
$$ W(x, y) = \frac{\min(x, y)}{\max(x, y)} , $$ {#eq:glim-growing}
并取$W(0, 0) = 0$。@exr:glim-growing证明了这一点，并为下一节的距离作准备。下面是两个密度函数以及$W$的度函数。对边的情形，利用对称性，取$x < y$：
$$ t(K_2, W) = 2 \int_0^1 \int_0^y \frac{x}{y} \, dx \, dy = 2 \int_0^1 \frac{y}{2} \, dy = \frac{1}{2} . $$
对于三角形，三个点有6种排列顺序，而对于$x < y < z$，其乘积为$\frac{x}{y} \cdot \frac{x}{z} \cdot \frac{y}{z} = \frac{x^2}{z^2}$。所以
$$ t(K_3, W) = 6 \int_0^1 \frac{1}{z^2} \int_0^z \int_0^y x^2 \, dx \, dy \, dz = 6 \int_0^1 \frac{1}{z^2} \cdot \frac{z^4}{12} \, dz = \frac{1}{6} . $$
度数是$d_W(x) = \int_0^x \frac{y}{x} \, dy + \int_x^1 \frac{x}{y} \, dy = \frac{x}{2} + x \log \frac{1}{x}$。最后的顶点度数为$\frac{1}{2}$，最大度数是$e^{-1/2} \approx 0.607$，位于$x = e^{-1/2}$。
:::

这些例子给出了@eq:glim-three-triangles的数值，只要我们接受：当图序列趋近于一个图元时，密度会收敛。下一节将证明这一点。

::: pitfall pit:glim-homs-and-copies (映射不是复制品)
$t(H, G)$计算的是映射的个数，$H$中不同的顶点可能映射到$G$中的同一个顶点。非单射的映射个数最多为$\binom{v(H)}{2} n^{v(H) - 1}$。因此，对于满足$n \to \infty$的图序列，这个差异在极限中消失。对固定的图，它仍有影响。4-圈在$K_2$中的密度为$\frac{2}{16} = \frac{1}{8}$，尽管$K_2$中不含4-圈。
:::

::: check chk:glim-graphons
1. 求 $G$ 图中@fig:glim-graphon的$t(K_3, G)$和$t(P, G)$，其中$P$是有两条边的路径。
2. 设$W(x, y) = xy$。在$W$中，四边形图和有四条边的星图，哪一个密度更大？
3. 把$G$的每个顶点换成$m$个互不相邻的顶点，把每条边换成两组之间的全部$m^2$条边。证明所有密度都不变。
:::
