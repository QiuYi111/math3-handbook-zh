---
title: 平面分区与菱形铺砖
---

一个D1的划分是若干个数的弱递减序列。一个平面划分是弱递减的数组。本节计算那些能放进盒子里的平面划分的数量。它们有三个面：立方体堆叠、用菱形铺满六边形、以及不相交的格点路径族。这些路径将计数转化为一个行列式。

## 盒中的平面分拆

::: definition def:lgv-plane-partition (平面分割)
设$a, b, c \ge 1$。$a \times b \times c$盒中的**平面分拆**是一个$a \times b$整数组$\pi = (\pi_{ij})$，其中$0 \le \pi_{ij} \le c$，并且沿每行和每列都不增：$\pi_{ij} \ge \pi_{i,j+1}$且$\pi_{ij} \ge \pi_{i+1,j}$。我们用$\operatorname{PP}(a, b, c)$表示这种平面分拆的个数。
:::

::: lean def:lgv-plane-partition
:::

每行$\pi$是一个最多有$b$个部分、每个部分至多为$c$的划分，如@def:integer-partition所示，若去掉零项。因此对于$a = 1$，计数就是这样的划分的个数，即$\operatorname{PP}(1, b, c) = \binom{b + c}{b}$（@exr:lgv-one-row）。该数组
$$ \pi = \begin{pmatrix} 2 & 2 & 1 \\ 2 & 1 & 0 \end{pmatrix} $$
是一个位于$2 \times 3 \times 2$盒中的平面分割。在盒子底面的$(i, j)$正方形上放置$\pi_{ij}$个单位立方体，如@fig:lgv-cubes所示。条件说明这些立方体被推入后角：每个立方体的堆叠中都包含其后方、左侧和下方的立方体。

::: figure fig:lgv-cubes {fig=d2-lgv-cubes width=0.8}
平面分拆$\pi$就是在$2 \times 3 \times 2$盒的角上叠放的八个立方体。把$\pi$的行沿底面的一条轴摆放，列沿另一条轴摆放；$\pi_{ij}$是方块$(i, j)$上堆叠的高度。三个方向的面染成不同颜色。
:::

这张图显示了数组所隐藏的一种对称性。盒子里的一组立方体构成这种堆叠的条件是：对于每一个立方体，它都包含所有坐标更小或相等的立方体。这个条件将三个轴视为同等对待，因此$\operatorname{PP}(a, b, c)$在对$a$、$b$和$c$进行排列时保持不变。

## 菱形铺砖

从远处沿方向$(1, 1, 1)$观察，将堆叠在平面上的图形画成眼睛所见的样子。设$e_1$、$e_2$和$e_3$为平面内的三个单位向量，彼此夹角为$120°$，其中$e_3$指向上方。将空间中的点$(x, y, z)$映射到点$x e_1 + y e_2 + z e_3$。立方体变为一个六边形$H(a, b, c)$，其内角为$120°$，各边分别为$a$、$b$、$c$、$a$、$b$、$c$。每一个在空间中平行于两个坐标轴的单位正方形映射为一个菱形，其边长为1，夹角分别为$60°$和$120°$。这样的菱形称为[菱形]{.idx}。

::: definition def:lgv-lozenge-tiling (菱形密铺)
平面上与$e_1$、$e_2$和$e_3$平行、经过点$u e_1 + v e_2$且具有$u, v \in \mathbb{Z}$的直线将平面分割成单位三角形。菱形是由两个共用一条边的单位三角形组成的。一个**菱形镶嵌**是指一组覆盖区域且内部无公共点的菱形。
:::

::: lean def:lgv-lozenge-tiling
:::

菱形有两条边分别平行于三个向量中的两个，因此有三种类型的菱形。注意 $e_1 + e_2 + e_3 = 0$。所以菱形的短对角线平行于第三个向量，且每个单位三角形的每条边都分别位于三个方向上。从方向 $(1, 1, 1)$ 看，眼睛可以看到每一堆的顶部以及朝向 $+x$ 和朝向 $+y$ 的面。在没有立方体的地方，它看到地板和两个后墙。这些面构成了 $H(a, b, c)$ 的菱形镶嵌，如 @fig:lgv-lozenges 所示。共有 $ab$ 个顶部，$bc$ 个朝向 $+x$ 的面，以及 $ca$ 个朝向 $+y$ 的面。

::: figure fig:lgv-lozenges {fig=d2-lgv-lozenges width=0.62}
平面分割$\pi$可视为六边形的菱形镶嵌$H(2, 3, 2)$，每种菱形用不同颜色标记。堆叠的顶部与底面形成一种颜色的菱形。
:::

## 路径族

这些路径来自一个关于两条并排格路的引理。对于一条格路，其向东的步 E 的高度依次是这些步 E 的$y$坐标。

::: lemma lem:lgv-side-by-side (并排的路径) {lean="none: needs planar lattice-path geometry"}
设$L$为从$(x_0, y_0)$出发的格路，其步 E 的高度为$h_1 \le \dots \le h_r$。设$L'$为从$(x_0 + 1, y'_0)$出发的格路，满足$y'_0 \le y_0$，其步 E 的高度为$h'_1 \le \dots \le h'_{r'}$，且$r' \ge r$。那么$L$与$L'$不相交，当且仅当对所有$t = 1, \dots, r$，都有$h'_t < h_t$。这时，在两条路径都到达的每个高度上，$L'$的所有点都在$L$的所有点右侧。
:::

::: proof
在它达到的某个高度$h$处，$L$包含满足$x_0 + \lvert \{ t : h_t < h \} \rvert \le x \le x_0 + \lvert \{ t : h_t \le h \} \rvert$的点$(x, h)$，而$L'$包含同样的点，只是将$x_0 + 1$换成$h'_t$后也满足相同条件。

假设对所有$t \le r$，都有$h'_t < h_t$。每个满足$h_t \le h$的$t$都满足$h'_t < h$。因此，$L'$在高度$h$处的最小$x$至少为$x_0 + 1 + \lvert \{ t : h_t \le h \} \rvert$，这比$L$的最大$x$大一。所以$L'$的点都在右边，两条路径不相交。

反过来，设对某个$t \le r$，有$h'_t \ge h_t$，取满足该式的最小$t$。令$h = h_t$。两条路径都经过高度$h$，因为$y'_0 \le y_0 \le h \le h'_t$。对$s < t$，有$h'_s < h_s \le h$；对$s \ge t$，有$h'_s \ge h'_t \ge h$。因此$L'$在高度$h$处的最小$x$是$x_0 + 1 + (t - 1) = x_0 + t$。$L$在高度$h_1, \dots, h_t$处的步 E 都不超过$h$。所以$L$在这些高度上的最大$x$至少是$x_0 + t$，而最小$x$至多是$x_0 + t - 1$。于是点$(x_0 + t, h)$同时在两条路径上。
:::

::: proposition prop:lgv-plane-partition-tiling (平面分割的三幅图) {lean="none: three bijections, long"}
对$i = 1, \dots, a$，令$A_i = (i, -i)$、$B_i = (i + b, c - i)$。$a \times b \times c$盒中的平面分割、$H(a, b, c)$的菱形铺砌，以及从$A_i$到$B_i$的$i = 1, \dots, a$条互不相交的格路$L_i$的列表，三者之间存在一一对应。
:::

::: proof
平面分区与路径。将$\pi$的第$i$行送至从$A_i$出发的路径$L_i$，其步骤E位于高度$\pi_{ib} - i \le \pi_{i,b-1} - i \le \dots \le \pi_{i1} - i$。这些高度介于$-i$与$c - i$之间，因此$L_i$包含$b$个步骤E和$c$个步骤N，并终止于$B_i$。每一组在$\{0, \dots, c\}$中取值的非严格递减行列表对应一条从$A_i$到$B_i$的路径列表，反之亦然。对$L = L_i$和$L' = L_{i+1}$应用@lem:lgv-side-by-side，该路径从$A_i + (1, -1)$出发。条件$h'_t < h_t$表示为$\pi_{i+1,j} - i - 1 < \pi_{ij} - i$，即$\pi_{i+1,j} \le \pi_{ij}$。因此，当第$i$行与第$i + 1$行满足列上的条件时，$L_i$与$L_{i+1}$不会恰好相交。路径$L_i$的高度范围从$-i$到$c - i$，因此路径$L_i$与$L_j$共同达到的高度$i < j$，也被所有它们之间的路径所达到。若所有邻居$L_i$、$L_{i+1}$彼此避开，则在每个这样的高度上，路径从左到右按顺序排列为$L_i, L_{i+1}, \dots, L_j$，因此没有两条路径相交。

*铺放与路径。* 一个菱形，若其一边平行于$e_1$，则称为第一类或第二类菱形：其边分别平行于$e_1, e_2$或$e_1, e_3$。该菱形有两条边平行于$e_1$，即上边和下边。取一条平行于$e_1$的边，位于$H(a, b, c)$内部。其下方的单位三角形没有其他边平行于$e_1$。因此，在铺放中，该三角形位于跨越该边的第三类菱形内，或者位于第一类或第二类菱形中，且该边为其上边。同样地，上方的三角形也满足此性质。因此，要么该边是第三类菱形的短对角线，要么它是第一类或第二类菱形的下边，同时也是另一菱形的上边。位于六边形两侧长度为$a$的边上的一条边，仅包含一个三角形，因此它始终属于第二类。

因此，从长为$a$的上边上的每条边开始，都有一条第一、二类菱形组成的链向下延伸。链中每个菱形都由上边通到下边，最后到达长为$a$的下边。每跨过一个第一类菱形，边移动$e_2$；跨过一个第二类菱形，边移动$-e_3$。取固定点$p_0$。把一条边的左端点写成$p_0 + u e_2 - v e_3$，其中$u$和$v$是整数。于是这条链是坐标为$(u, v)$的格路，第一类对应 E，第二类对应 N。适当选取$p_0$，上边的各边从下端开始数，落在$A_1, \dots, A_a$；下边的各边落在$B_1, \dots, B_a$。两条链不共用边，所以路径不相交。

反过来，取互不相交的路径$L_1, \dots, L_a$，沿它们放置第一、二类菱形。这些菱形中有两个不可能重叠，因为如果有公共三角形，两条链在该三角形的平行于$e_1$的边上都会存在。在$H(a, b, c)$中，除上述三角形外，每个单位三角形平行于$e_1$的那条边都不在路径上，因此这条边不在边界上。于是该三角形只能与这条边对面的相邻三角形配对，组成第三类菱形，这是完成铺砌的唯一方式。因此，铺砌与路径族互相确定。
:::

@fig:lgv-lozenge-paths显示了@fig:lgv-lozenges的铺砌中的两条链。链$k$在盒子的板$k - 1 \le x \le k$中延伸。它沿着$\pi$的第$k$行的轮廓走：行中每个条目对应一个顶面，每下降一步对应一个侧面。

::: figure fig:lgv-lozenge-paths {fig=d2-lgv-lozenge-paths width=0.62}
@fig:lgv-lozenges的铺砌及其两条着色的菱形链。每条链都从右上边的某条边出发，经过三个顶面和两个侧面，最后到达左下边。
:::

## 麦克马洪公式

::: theorem thm:lgv-macmahon-box (麦克马洪盒公式) {lean="none: rests on LGV and a determinant evaluation"}
对于$a, b, c \ge 1$，
$$ \operatorname{PP}(a, b, c) = \det \left( \binom{b + c}{b - i + j} \right)_{i,j=1}^{a} = \prod_{i=1}^{a} \prod_{j=1}^{b} \prod_{k=1}^{c} \frac{i + j + k - 1}{i + j + k - 2} . $$ {#eq:lgv-macmahon}
:::

::: proof
点$A_1, \dots, A_a$按东南顺序排列，$B_1, \dots, B_a$也一样。从$A_i$到$B_j$的路径有$b - i + j$步 E 和$c + i - j$步 N，所以由@eq:lgv-lattice-count，路径矩阵就是@eq:lgv-macmahon中的矩阵。由@prop:lgv-plane-partition-tiling、@lem:lgv-crossing和@thm:lgv-noncrossing-count，该矩阵的行列式给出平面分割的个数。

我们证明$a = 1$时的乘积，$a = 2$的情形留作@exr:lgv-macmahon-two的习题。当$a = 1$时，对$k$的乘积可以逐项相消：$\prod_{k=1}^{c} \frac{j + k}{j + k - 1} = \frac{j + c}{j}$。于是$\prod_{j=1}^{b} \frac{j + c}{j} = \binom{b + c}{b}$，这正是$1 \times 1$矩阵的行列式。

交换$a$、$b$和$c$时，乘积不变，$\operatorname{PP}(a, b, c)$也不变。所以由情形$a = 1$和$a = 2$也能得到情形$c = 1$和$c = 2$。
:::

对所有$a$都成立的乘积公式需要计算行列式，过程较长，这里不再给出；见 [@stanley1999，第 7 章]。测试`TestBox`对所有$a, b, c \le 5$核对@eq:lgv-macmahon中的三个数。其中的平面分割计数遍历所有可能的行，乘积用有理数精确计算：

```go file=examples/D2/lgv/box.go region=macmahon
p := big.NewRat(1, 1)
for i := 1; i <= a; i++ {
    for j := 1; j <= b; j++ {
        for k := 1; k <= c; k++ {
            p.Mul(p, big.NewRat(int64(i+j+k-1), int64(i+j+k-2)))
        }
    }
}
```

::: corollary cor:lgv-tilings-of-hexagon (六边形的铺砌) {lean="none: rests on MacMahon"}
$H(a, b, c)$的菱形铺砌数为@eq:lgv-macmahon中的乘积。特别地，$H(1, 1, 1)$有 2 种铺砌，$H(2, 2, 2)$有 20 种，$H(3, 3, 3)$有 980 种。
:::

::: proof
第一个结论是取@thm:lgv-macmahon-box时的@prop:lgv-plane-partition-tiling。当$a = b = c = n$时，乘积为$\prod_{i,j,k=1}^{n} \frac{i + j + k - 1}{i + j + k - 2}$，对$n = 1, 2, 3$分别得到 2、20 和 980。
:::

$H(1, 1, 1)$的两种铺砖方式是：六边形被视为一个立方体，或视为一个空角。行列式也给出了几行中的数值：对于$a = b = c = 2$，其值为$\binom{4}{2}^2 - \binom{4}{1}\binom{4}{3} = 36 - 16 = 20$。

::: check chk:lgv-plane-partitions
1. 列出$2 \times 2 \times 1$框中的六个平面分割，并验证$\operatorname{PP}(2, 2, 1) = \det \begin{pmatrix} 3 & 1 \\ 3 & 3 \end{pmatrix}$。
2. 找出图@fig:lgv-cubes中平面分割$\pi$对应的两条路径，它们分别从$A_1 = (1, -1)$和$A_2 = (2, -2)$出发。
:::
