---
title: 迭代函数系统
---

第4章的康托尔集由它的两个副本组成，每个副本都是原集的 1/3 大小。许多其他集合也是自身的较小副本的并集，收缩原理可以构造所有这些集合。现在空间中的点是集合，因此我们先需要集合之间的距离。

## 豪斯多夫距离

设$(X, d)$为一个度量空间，设$\mathcal{K}(X)$为$X$中所有非空紧致子集的集合。对于$A \subseteq X$和$\varepsilon \ge 0$，设$A_\varepsilon = \{ x \in X : d(x, A) \le \varepsilon \}$为距离$A$不超过$\varepsilon$的所有点的集合，其中$d(x, A)$是点到集合的距离（@def:ms-distance-to-set）。

::: definition def:cmap-hausdorff-distance (豪斯多夫距离)
$A, B \in \mathcal{K}(X)$的**Hausdorff 距离**是
$$ d_H(A, B) = \max \Big( \sup_{a \in A} d(a, B), \ \sup_{b \in B} d(b, A) \Big) . $$
:::

::: lean def:cmap-hausdorff-distance
:::

所以$d_H(A, B) \le \varepsilon$当且仅当$A \subseteq B_\varepsilon$和$B \subseteq A_\varepsilon$。单个包含关系不够。在@fig:cmap-hausdorff-distance中，圆盘靠近线段，而线段的一个端点远离圆盘。

::: figure fig:cmap-hausdorff-distance {fig=n3-cmap-hausdorff-distance width=0.7}
单位圆盘$A$和从$(-0.8, 0)$到$(2.8, 0)$的线段$B$，以及$\varepsilon = 1.1$时对应的邻域$A_\varepsilon$和$B_\varepsilon$。集合$B_\varepsilon$包含$A$，而$A_\varepsilon$不包含$B$的右段，因此$d_H(A, B) > 1.1$。距离为$1.8$，即从$B$的右端点，到$A$中离它最近的点之间那条虚线段的长。
:::

::: proposition prop:cmap-hausdorff-metric (豪斯多夫距离是一个度量)
Hausdorff 距离是 $\mathcal{K}(X)$ 上的一个度量。
:::

::: proof
紧集是有界的（@prop:cpt-closed-bounded），所以$d_H(A, B)$是有限的。它由其形式可知是对称的。如果$d_H(A, B) = 0$，那么对每个$a \in A$都有$d(a, B) = 0$。因此$a$位于$B$的闭包内，即为$B$。同样地，$B \subseteq A$，所以$A = B$。

对于三角不等式，设 $A, B, C \in \mathcal{K}(X)$ 和 $a \in A$。由 @cor:mcont-nearest-point 知存在一个 $b \in B$，满足 $d(a, b) = d(a, B)$。然后
$$ d(a, C) \le d(a, b) + d(b, C) \le d_H(A, B) + d_H(B, C) . $$
$d(c, A)$的界限与$c \in C$相同，只是交换了$A$与$C$的角色。
:::

::: lean prop:cmap-hausdorff-metric
:::

::: example ex:cmap-hausdorff-cantor (康托集的阶段)
设$C_n$为康托尔集$C$（@def:cpt-cantor-set）的各阶段。$C_n$中的每个点都落在$C_n$的一个区间里，该区间长为$3^{-n}$，端点属于$C$，因此$d(x, C) \le \tfrac12 3^{-n}$。由于$C \subseteq C_n$，可得$d_H(C_n, C) \le \tfrac12 3^{-n}$，且在$\mathcal{K}(\mathbb{R})$中$C_n \to C$。另一方面，对每个$n \ge 1$都有$d_H(C_n, [0, 1]) = \tfrac16$：点$\tfrac12$到$C_n$的距离为$\tfrac16$，并且$[0, 1]$中没有点离它更远。
:::

豪斯多夫在其1914年的著作中定义了这个距离[@hausdorff1914]。它的主要性质正是收缩原理所需要的。

::: theorem thm:cmap-hausdorff-complete (紧集构成一个完备空间)
若$X$是完备的，则$\mathcal{K}(X)$在豪斯多夫距离下也是完备的。
:::

::: proof
设$(A_n)$是$\mathcal{K}(X)$中的柯西序列。由三角不等式，一个有收敛子列的柯西序列收敛到同一个极限。因此我们可以取子列，并假设对每个$k$有$d_H(A_k, A_{k+1}) < 2^{-k}$。于是对$j > k$有$d_H(A_k, A_j) < 2^{1-k}$。设
$$ A = \{ x \in X : d(x, A_k) \to 0 \text{ as } k \to \infty \} . $$

*第1步：$A_k$中的每个点都接近$A$。* 设$x_k \in A_k$。由于$d(x_k, A_{k+1}) < 2^{-k}$，存在$x_{k+1} \in A_{k+1}$使$d(x_k, x_{k+1}) < 2^{-k}$。依此类推。由@prop:cmpl-geometric-steps，序列$(x_j)_{j \ge k}$是柯西序列，因此有极限$x$，且$d(x_k, x) \le 2^{1-k}$。由于$d(x, A_j) \le d(x, x_j) \to 0$，点$x$属于$A$。所以$A$非空，且对每个$y \in A_k$都有$d(y, A) \le 2^{1-k}$。

*第2步：$A$中的每个点都接近$A_k$。* 设$x \in A$和$j > k$。取$z \in A_j$为离$x$最近的点，则$d(z, A_k) \le d_H(A_j, A_k) < 2^{1-k}$，因此$d(x, A_k) \le d(x, A_j) + 2^{1-k}$。令$j \to \infty$，得$d(x, A_k) \le 2^{1-k}$。只要知道$A$是紧集，结合第1步就有$d_H(A_k, A) \le 2^{1-k}$。

*第3步：$A$是紧集。* 函数$x \mapsto d(x, A_k)$是利普希茨函数，利普希茨常数为$1$（@prop:ms-distance-to-set-lipschitz）。令$y_m \in A$，且$y_m \to y$。由第2步得$d(y, A_k) \le d(y, y_m) + d(y_m, A_k) \le d(y, y_m) + 2^{1-k}$，因此$d(y, A_k) \to 0$，进而$y \in A$。所以$A$是闭集，由@thm:cmpl-closed-subspace可知它是完备的。给定$\varepsilon > 0$，取$k$使$2^{1-k} < \varepsilon$，再取紧集$A_k$的有限$\varepsilon$-网$N$。由第2步，$A$中每个点与$A_k$的距离不超过$2^{1-k}$，因此与$N$的距离不超过$2\varepsilon$。所以$A$是全有界的，由@cor:cpt-closed-totally-bounded可知它是紧集。由第1步和第2步得$d_H(A_k, A) \le 2^{1-k} \to 0$。
:::

::: lean thm:cmap-hausdorff-complete
:::

## 迭代函数系统

::: definition def:cmap-ifs (迭代函数系统)
设$X$为完备度量空间。**迭代函数系统**是$X$上有限多个收缩映射$f_1, \dots, f_m$，每个都定义在$X$上。它的哈钦森算子把集合$A \subseteq X$送到
$$ H(A) = f_1(A) \cup f_2(A) \cup \cdots \cup f_m(A) . $$
:::

::: lean def:cmap-ifs
:::

::: theorem thm:cmap-hutchinson (哈钦森定理)
设$f_1, \dots, f_m$是定义在完备度量空间$X$上的迭代函数系统，收缩常数为$L_1, \dots, L_m$，且设$L = \max_i L_i$。则$H$将$\mathcal{K}(X)$映射到自身，且
$$ d_H(H(A), H(B)) \le L \, d_H(A, B) \qquad (A, B \in \mathcal{K}(X)) . $$
因此存在唯一的非空紧集$F$，满足$H(F) = F$，且$H^n(B) \to F$对每个$B \in \mathcal{K}(X)$都按豪斯多夫距离成立。
:::

::: proof
由@thm:mcont-compact-image知每个$f_i(A)$都是紧集，而有限个紧集的并仍是紧集。所以$H(A) \in \mathcal{K}(X)$。设$d_H(A, B) = r$，再设$y \in H(A)$，不妨设$y = f_i(a)$，其中$a \in A$。存在$b \in B$使$d(a, b) \le r$，于是有$d(y, f_i(b)) \le L_i r \le Lr$使$f_i(b) \in H(B)$。所以$d(y, H(B)) \le Lr$。交换$A$和$B$后同样可得，这就证明了该界。其余部分由@thm:cmap-banach和@thm:cmap-hausdorff-complete得出。
:::

::: definition def:cmap-attractor (吸引子)
由@thm:cmap-hutchinson得到的集合$F$是该迭代函数系统的**吸引子**。
:::

在$\mathbb{R}$上，两个映射$x/3$和$x/3 + \tfrac23$的吸引子是康托尔集（@exr:cmap-cantor-ifs）。平面上的三个映射$f_i(x) = \tfrac12 (x + v_i)$，对三角形的顶点$v_1, v_2, v_3$而言，吸引子是谢尔宾斯基三角形。@fig:cmap-sierpinski从正方形开始迭代，而这个正方形甚至不在三角形内部。

::: figure fig:cmap-sierpinski {fig=n3-cmap-sierpinski width=1}
三个映射$x \mapsto \tfrac12 (x + v_i)$对应三角形的顶点$v_i$，并以正方形$B$为起点，得到集合$B$、$H(B)$、$H^2(B)$、$H^3(B)$和$H^5(B)$。每一步把每个副本换成三个大小减半的副本。无论初始集合是什么，这些集合都在豪斯多夫距离下收敛于谢尔宾斯基三角形。
:::

平面的仿射映射$x \mapsto Ax + b$能生成许多形状。这类映射的常数，是其矩阵在欧几里得范数下的范数$\lVert A \rVert$。四个仿射映射的常数分别为$0.16$、$0.85$、$0.34$和$0.38$，它们生成@fig:cmap-fern中的巴恩斯利蕨形图[@barnsley1993]。

::: figure fig:cmap-fern {fig=n3-cmap-fern width=0.45}
巴恩斯利四个仿射映射的吸引子，用$50\,000$个点通过混沌游戏绘制，每个点标记一个小方块。整片蕨叶、每片叶子，以及叶子上的每片小叶，都彼此相似。
:::

## 绘制一个吸引子

两个算法都能绘制吸引子。第一个算法追踪一个点，每一步随机选一个映射作用在该点上。

::: algorithm alg:cmap-chaos-game (混沌游戏)
1. 给定收缩映射$f_1, \dots, f_m$，概率$p_1, \dots, p_m > 0$，一个点$x_0$，以及数$N$和$s$
2. 对于$k = 1, \dots, N + s$
3. | 随机选择一个下标$i$，概率为$p_i$
4. | 令$x_k = f_i(x_{k-1})$
5. 返回 $x_{s+1}, \dots, x_{s+N}$
:::

```go file=examples/N3/ifs/ifs.go region=chaos
i := s.pick(rng)
x = s.Maps[i].Apply(x)
if k > skip {
    out = append(out, x)
}
```

每个点都趋近于吸引子$F$。因为$f_i(F) \subseteq F$，
$$ d(f_i(x), F) \le d \big( f_i(x), f_i(F) \big) \le L \, d(x, F) , $$
这是因为$F$中距离$x$最近的点，其像位于$f_i(F)$中。所以$d(x_k, F) \le L^k d(x_0, F)$，前$s$步之后，各点与$F$的距离都不到一个像素。这些点会填满$F$，这是概率论的一条定理：以概率$1$，这些点会接近$F$的每一点。@fig:cmap-chaos-game展示了谢尔宾斯基三角形的前一千个点。这种随机迭代法由巴恩斯利和登科提出[@barnsleydemko1985]。

::: figure fig:cmap-chaos-game {fig=n3-cmap-chaos-game width=0.55}
混沌游戏为谢尔宾斯基三角形生成的前$1000$个点，起点在三角形外。最初几个点用虚线连接，它们逐渐接近三角形，每一步到三角形的距离减半。后面的点则散布在整个三角形上。
:::

第二个算法在一组像素上迭代哈钦森算子。

::: algorithm alg:cmap-set-iteration (集合的迭代)
1. 给定收缩映射$f_1, \dots, f_m$，一个划分成像素的窗口，以及一组像素$S_0$
2. 对于$n = 0, 1, 2, \dots$
3. | 令$S_{n+1}$为所有包含点$f_i(c)$的像素组成的集合，其中下标$i$遍历各映射，$c$是$S_n$中某个像素的中心
4. | 如果$S_{n+1} = S_n$，就停止并返回$S_{n+1}$
:::

```go file=examples/N3/ifs/ifs.go region=sets
for j := 0; j < g.NY; j++ {
    for i := 0; i < g.NX; i++ {
        if !g.On[j*g.NX+i] {
            continue
        }
        c := g.Centre(i, j)
        for _, f := range s.Maps {
            next.Mark(f.Apply(c))
        }
    }
}
```

设$\delta$为像素对角线长度的一半，并把一组像素看作它们中心组成的集合。第3步计算$H(S_n)$，每个点的移动距离至多为$\delta$，因此$d_H(S_{n+1}, H(S_n)) \le \delta$。由三角不等式和@thm:cmap-hutchinson，
$$ d_H(S_{n+1}, F) \le \delta + L \, d_H(S_n, F) , \qquad \text{so} \qquad d_H(S_n, F) \le L^n d_H(S_0, F) + \frac{\delta}{1 - L} . $$
测试使用谢尔宾斯基三角形，三个顶点为$(0, 0)$、$(1, 0)$和$(0, 1)$，画在$2^k \times 2^k$个像素的网格上。测试验证迭代停在$3^k$个像素$(i, j)$上，其中$i$和$j$没有共同的二进制位$1$。当$k = 8$时，迭代在$9$步后停止。

::: check chk:cmap-fractals
1. 在$\mathbb{R}$中找出$d_H(\{ 0 \}, [0, 1])$和$d_H([0, 1], [0, 2])$。
2. 求系统$f_1(x) = x/2$、$f_2(x) = x/2 + \tfrac12$在$\mathbb{R}$上的吸引子。
3. 求谢尔宾斯基三角形三个映射的不动点，并证明这些不动点都在吸引子中。
:::
