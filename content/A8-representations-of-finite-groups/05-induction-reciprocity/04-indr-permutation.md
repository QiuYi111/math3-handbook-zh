---
title: 置换特征
---

设$G$作用于有限集$X$。@def:rgal-permutation的置换表示$\mathbb{C}X$有一个基$e_x$，满足$ge_x = e_{gx}$。$g$的矩阵是置换矩阵，其迹等于$g$所固定的点数。本节把这类特征看作诱导特征，并用互反性来分解它们。

## 不动点

::: definition def:indr-permutation-character (置换特征)
设$G$作用于有限集$X$。该作用的**置换特征**是指$\mathbb{C}X$的特征$\pi$，其中
$$ \pi(g) = |\{x \in X : gx = x\}|. $$
:::

::: lean def:indr-permutation-character
:::

设该作用是传递的，$x_0 \in X$，并设$H$是$x_0$的稳定子。映射$gH \mapsto gx_0$是双射$G/H \to X$，且与$G$的作用相容。由@prop:indr-induced-perm，
$$ \pi = \operatorname{Ind}_H^G 1. $$
如果作用有多个轨道，$\pi$就是各轨道置换特征之和。由互反性，对传递作用有$\langle \pi, 1 \rangle_G = \langle 1, \operatorname{Res}1 \rangle_H = 1$。一般地，$\langle \pi, 1 \rangle$是轨道个数，也就是用特征语言表述的伯恩赛德引理（A3，@thm:act-burnside）。

## 作用的秩

群 $G$ 通过 $g(x, y) = (gx, gy)$ 作用于 $X \times X$。当 $G$ 在 $X$ 上是传递的时，对角线 $\{(x, x)\}$ 构成一个轨道。

::: definition def:indr-rank (秩)
设$G$传递地作用在有限集$X$上。**传递作用的秩**是$G$在$X \times X$上的轨道数。
:::

::: lean def:indr-rank
:::

::: definition def:indr-doubly-transitive (双重传递作用)
设$G$作用于有限集$X$，且$|X| \ge 2$。若对任意两对不同点$(x, y)$和$(x', y')$，都存在$g \in G$使得$gx = x'$且$gy = y'$，则称该作用为**双重传递作用**，或称$2$-传递。
:::

::: lean def:indr-doubly-transitive
:::

双重传递作用都是传递的。它的秩为$2$：在$X \times X$上的轨道是对角线和所有由不同点组成的无序对构成的集合。反过来，秩为$2$的传递作用都是双重传递的。

::: proposition prop:indr-rank (置换特征的范数)
设$G$传递地作用于有限集$X$，置换特征为$\pi$，$H$为某一点的稳定子。则$\langle \pi, \pi \rangle$是该作用的秩，同时也等于$H$在$X$上的轨道数。
:::

::: proof
$\pi$的取值都是整数。元素$g$固定点对$(x, y)$当且仅当它同时固定$x$和$y$，因此$g$固定$X \times X$中的$\pi(g)^2$个点。对$X \times X$用伯恩赛德引理，
$$ \langle \pi, \pi \rangle = \frac{1}{|G|}\sum_{g \in G}\pi(g)^2 $$
是$G$在$X \times X$上的轨道数。对于第二个结论，对$\pi = \operatorname{Ind}_H^G 1$用互反性：
$$ \langle \pi, \pi \rangle_G = \langle 1, \operatorname{Res}\pi \rangle_H = \frac{1}{|H|}\sum_{h \in H}\pi(h). $$
由对$H$的伯恩赛德引理，这是$H$在$X$上的轨道数。
:::

::: lean prop:indr-rank
:::

::: theorem thm:indr-doubly-transitive (双重传递作用) {lean="none: the proof needs that a permutation character of rank 2 is 1 plus an irreducible character, which rests on the decomposition into irreducible characters and is left to a later pass"}
设$G$传递地作用于有限集$X$，且$|X| \ge 2$，置换特征为$\pi$。则$\pi - 1$是特征，并且它不可约当且仅当该作用是双重传递的。
:::

::: proof
由于$\langle \pi, 1 \rangle = 1$，平凡特征是$\pi$的构成部分，重数为$1$。因此$\theta = \pi - 1$是特征，次数为$|X| - 1 \ge 1$。设秩为$r$。由@prop:indr-rank，
$$ \langle \theta, \theta \rangle = \langle \pi, \pi \rangle - 2\langle \pi, 1 \rangle + \langle 1, 1 \rangle = r - 2 + 1 = r - 1. $$
由@thm:chor-irreducibility，$\theta$不可约当且仅当$r - 1 = 1$，也就是当作用的秩为$2$时。
:::

同样的计数还能得出更多结论。若秩为$3$，则$\langle \pi, \pi \rangle = 3$，这是各重数的平方和，其中平凡特征对应的重数为$1$。所以$\pi$是$1$与两个不同不可约特征之和。

## 计算置换特征

::: algorithm alg:indr-perm-char (置换特征与秩)
输入：$G$的各个类及其大小、每个类的一个代表元（作为包含$X$的有限集上的置换），以及$X$的点。输出：在这些类上的置换特征$\pi$，以及$\langle \pi, \pi \rangle$。

1. 从$s = 0$开始。
2. 对于每个类 $C$ 及其代表 $g$，统计满足 $gx = x$ 的点 $x \in X$ 的数量，得到 $\pi(C)$。将 $|C|\,\pi(C)^2$ 加到 $s$ 上。
3. 返回$\pi$和$s/|G|$。
:::

```go file=examples/A8/induce/induce.go region=perm-char
pi := make([]characters.Cyc, len(cl.Rep))
var sum int64
for c, x := range cl.Rep {
    var fixed int64
    for _, p := range pts {
        if cl.G.Elems[x][p] == p {
            fixed++
        }
    }
    pi[c] = characters.Int(m, fixed)
    sum += int64(cl.Size[c]) * fixed * fixed
}
return pi, sum / int64(len(cl.G.Elems))
```

费用是：每个类各一次测试，每个点各一次测试。对包做一次测试，计算$S_5$在$10$个点对上的作用，结果为@exr:indr-compute。

## $S_4$的三个作用

我们用$S_4$的五个不可约特征，它们来自@sec:chor-decompose，并用到大小依次为$1, 6, 3, 8, 6$的五个类$1$、$(1\ 2)$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$、$(1\ 2\ 3\ 4)$。@fig:indr-permutation展示了三个作用，以及$(1\ 2)$所固定的对象。

::: figure fig:indr-permutation {fig=a8-indr-permutation width=0.95}
$S_4$在四面体各部分上的三个作用，四面体的顶点为$1, 2, 3, 4$：在顶点上的作用、在边上的作用，以及在三对对边上的作用。被$(1\ 2)$固定的对象用强调色画出。每个作用下方是它在五个类上的置换特征，以及它的秩。
:::

在四个点上，$\pi = 4, 2, 0, 1, 0$且$\langle \pi, \pi \rangle = \frac{1}{24}(16 + 6 \cdot 4 + 8 \cdot 1) = 2$。$S_n$在$\{1, \dots, n\}$上的作用对$n \ge 2$是双传递的，所以$\pi - 1$不可约。对$S_4$而言，这是$\chi_3$。

在六条边上，$\pi = 6, 2, 2, 0, 0$且$\langle \pi, \pi \rangle = \frac{1}{24}(36 + 6 \cdot 4 + 3 \cdot 4) = 3$。有序边对的三个轨道在@fig:indr-rank中可见：两条相等的边（$6$对），两条有公共顶点的边（$24$对），以及两条对边（$6$对）。边$\{1, 2\}$的稳定子是$\{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$。它在边上的轨道是$\{1, 2\}$、$\{3, 4\}$，以及其余四条边。所以$\pi$是$1$与两个不同不可约特征之和。@sec:chor-decompose找出了它们：$\pi = 1 + \chi_2 + \chi_3$。

::: figure fig:indr-rank {fig=a8-indr-rank width=0.95}
$S_4$在有序对上的轨道。左图：点的$16$个有序对$(i, j)$，分成两个轨道：$i = j$和$i \ne j$。右图：边的$36$个有序对，分成三个轨道：相等的边、有公共顶点的边、对边。每个轨道颜色不同，计数是轨道的大小。
:::

在三对对边上，$\pi = 3, 1, 3, 0, 1$，且$\langle \pi, \pi \rangle = \frac{1}{24}(9 + 6 + 27 + 6) = 2$。所以$S_4$的这个作用是双传递的，且$\pi - 1 = 2, 0, 2, -1, 0 = \chi_2$。

## $A_5$的Sylow子群

群$A_5$有$24$个阶为$5$的元素，所以它有$6$个阶为$5$的子群，$A_5$通过共轭作用于这些子群。由第二Sylow定理（析取 A3，@thm:syl-second），该作用是传递的。由第三Sylow定理（析取 A3，@thm:syl-third），其中一子群$P$的稳定子$N(P)$的阶为$60/6 = 10$。它的元素包括$5$个$P$的元素和$5$个阶为$2$的元素。

元素$g$固定子群$Q$，当且仅当$g \in N(Q)$。$6$个正规化子包含$6 \cdot 5 = 30$个由一个对合和一个正规化子组成的对。$A_5$的$15$个对合彼此共轭，所以每个对合都在$2$个正规化子中。阶为$3$的元素不在任何正规化子中，因为$3$不整除$10$。阶为$5$的元素只在它所生成的子群的正规化子中。在$1$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$、$(1\ 2\ 3\ 4\ 5)$、$(1\ 3\ 5\ 2\ 4)$的共轭类上，其大小分别为$1, 15, 20, 12, 12$，
$$ \pi = 6, 2, 0, 1, 1, \qquad \langle \pi, \pi \rangle = \tfrac{1}{60}(36 + 15 \cdot 4 + 12 + 12) = 2. $$
所以该作用是双传递的，$\pi - 1 = 5, 1, -1, 0, 0$是$A_5$的一个次数为$5$的不可约特征。它是第4章$A_5$表的一行。

## 有限域上平面中的直线

设$q$为素数幂，令$\mathrm{GL}_2(\mathbb{F}_q)$作用于$\mathbb{F}_q^2$中过$0$的$q + 1$条直线。两条不同的直线$\langle u \rangle$和$\langle v \rangle$给出基$u, v$，且任何一个基都可以映到另一个基。所以该作用是双传递的，$\pi - 1$是次数为$q$的不可约特征。

当$q = 3$时，有$4$条直线，且$|\mathrm{GL}_2(\mathbb{F}_3)| = 48$（@fig:indr-lines）。直线$\langle (1, 0) \rangle$的稳定子是上三角矩阵群，阶为$2 \cdot 2 \cdot 3 = 12$，且$48/12 = 4$。矩阵固定一条直线，当且仅当这条直线由某个特征向量张成。矩阵$\pm I$固定全部$4$条直线。具有特征值$1$和$-1$的$12$个矩阵固定$2$条直线。只有一个特征值和一个特征线的$16$个矩阵固定$1$条直线，而在$\mathbb{F}_3$中没有特征值的$18$个矩阵一条也不固定。于是$\langle \pi, \pi \rangle = \frac{1}{48}(2 \cdot 16 + 12 \cdot 4 + 16) = 2$，正如定理所预测。作用的核是$\{I, -I\}$，所以该作用给出一个到$S_4$的阶为$24$的子群上的映射，这个子群是$S_4$。

::: figure fig:indr-lines {fig=a8-indr-lines width=0.8}
$\mathbb{F}_3^2$的九个点和过$0$的四条直线。矩阵$U = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$固定直线$\langle (1, 0) \rangle$（用强调色标出），并如箭头所示循环置换其余三条直线。所以$\pi(U) = 1$。
:::

::: check chk:indr-permutation
1. 在$S_4$中，对边对$\{\{1, 2\}, \{3, 4\}\}$的稳定子阶为$8$。求它在三对边对上的轨道，以及该作用的秩。
2. 求$C_n$在自身上由左乘作用的秩。
3. 设$G$双传递地作用于$n$个点的集合。证明$n(n - 1)$整除$|G|$。
:::
