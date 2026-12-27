---
title: 轨道与稳定子
---

以原点为中心，将平面旋转四分之一圈，观察网格上的点。点$(2, 1)$转到$(-1, 2)$，再转到$(-2, -1)$，然后转到$(1, -2)$，最后回到原处。这四个点就是$(2, 1)$可以到达的位置，而网格上的25个点恰好分成这样的若干组（@fig:act-grid-orbits）。

::: figure fig:act-grid-orbits {fig=a3-act-grid-orbits width=0.5}
绕原点旋转90度的4个旋转组成的群，作用在满足$|x|, |y| \leq 2$的25个点$(x, y)$上。同一种颜色的点构成一个轨道。原点本身是一个单点轨道，其余24个点构成6个轨道，每个轨道有4个点。虚线正方形连接的是$(2, 1)$所在的轨道。
:::

## 轨道

::: definition def:act-orbit (轨道)
让$G$作用于$X$，并设$x \in X$。$x$的**轨道**是集合
$$ G \cdot x = \{ g \cdot x : g \in G \} $$
点$x$在$G$的元素作用下所到达的所有点组成的集合。
:::

::: proposition prop:act-orbits-partition (轨道构成一个划分)
设$G$作用于$X$。当对某个$g \in G$有$y = g \cdot x$时，称$x \sim y$成立，这个关系是等价关系，其等价类就是轨道。因此，轨道构成$X$的一个划分：每个点恰好属于一个轨道。
:::

::: proof
这个关系是自反的，因为$x = e \cdot x$。它是对称的：如果$y = g \cdot x$，那么$x = g^{-1} \cdot y$。它是传递的：如果$y = g \cdot x$且$z = h \cdot y$，那么$z = (hg) \cdot x$。$x$的等价类就是所有$g \cdot x$组成的集合，即轨道$G \cdot x$。等价关系的等价类构成一个划分（@thm:equivalence-partition）。
:::

证明中每条群的规则各使用一次：恒等元用于自反性，逆元用于对称性，乘积用于传递性。子群的陪集是一个特例。子群$H$通过$h \cdot x = xh^{-1}$作用于$G$（@pit:act-right-multiplication），而元素$x$的轨道是左陪集$xH$。所以@prop:act-orbits-partition再次证明了@prop:cos-cosets-partition。

## 稳定子与不动点

::: definition def:act-stabilizer (稳定子)
让$G$作用于$X$，并设$x \in X$。$x$的**稳定子**是集合
$$ G_x = \{ g \in G : g \cdot x = x \} $$
固定$x$的元素。
:::

::: proposition prop:act-stabilizer-subgroup (稳定子是子群)
让$G$作用于$X$。则：

1. 每个稳定子$G_x$都是$G$的子群；
2. 对于$g \in G$，$g \cdot x$的稳定子是$g G_x g^{-1}$。
:::

::: proof
1. $e \cdot x = x$，所以$e \in G_x$。如果$g, h \in G_x$，那么$(gh) \cdot x = g \cdot (h \cdot x) = g \cdot x = x$，且$g^{-1} \cdot x = g^{-1} \cdot (g \cdot x) = x$。所以由@prop:cos-subgroup-test，$G_x$是子群。
2. @exr:act-stabilizer-conjugate要求你证明这一部分。
:::

一个轨道上的点具有共轭的稳定子。不同轨道上点的稳定子可以是不同的群，如下例所示。

::: definition def:act-fixed-points (不动点与传递作用)
让$G$作用于$X$。

1. 对于$g \in G$，$g$的**不动点集**是$X^g = \{ x \in X : g \cdot x = x \}$。被$G$中每一个元素固定的点的集合是$X^G$。
2. 当作用是**传递**时，意味着只有一个轨道，即对于所有$x, y \in X$，存在一个$g \in G$使得$g \cdot x = y$成立。
:::

点$x$属于$X^G$，当且仅当它的轨道是$\{x\}$，也就是$G_x = G$。作用的核是所有稳定子的交集。

::: example ex:act-orbit-examples (轨道与稳定子)
1. 网格上的四分之一转（@fig:act-grid-orbits）：每个轨道有1个或4个点。原点的稳定子是整个群，其他任一点的稳定子都是$\{e\}$。半转的不动点集是原点。
2. $S_n$在$\{1, \dots, n\}$上的作用是传递的。$n$的稳定子是对固定$n$的置换，它同构于$S_{n - 1}$。
3. 子群$\langle (1\ 2), (3\ 4\ 5) \rangle$在$S_5$中对$\{1, \dots, 5\}$的作用有两个轨道$\{1, 2\}$和$\{3, 4, 5\}$。
4. $\mathrm{GL}_n(\mathbb{R})$在$\mathbb{R}^n$上的作用有两个轨道：$\{\mathbf{0}\}$，以及所有非零向量组成的集合，因为每个非零向量都是某个可逆矩阵的第一列。$\mathbf{e}_1$的稳定子是第一列为$\mathbf{e}_1$的可逆矩阵的集合。
5. $G$通过左乘作用在自身上是可迁的，因为$(yx^{-1}) \cdot x = y$。每个稳定子都是$\{e\}$，因为$gx = x$推出$g = e$。
6. $G$作用在$H$的左陪集上是可迁的，因为$(ba^{-1}) \cdot aH = bH$。陪集$H$的稳定子就是$H$本身，$aH$的稳定子是$aHa^{-1}$。
7. $G$通过共轭作用在自身上：$x$的轨道是它所有共轭元组成的集合，$x$的稳定子是满足$gx = xg$的所有$g$组成的集合。不动点是中心中的元素。@sec:act-class-equation研究了这一作用。
:::

## 寻找轨道的算法

要找出$x$在由某些置换生成的群作用下的轨道，不必列出整个群。我们从$x$出发，不断应用生成元，直到不再出现新的点为止。群的每个元素都是生成元及其逆元组成的词（@prop:cos-words）。在有限群中，$s$的逆是幂$s^{m - 1}$，其中$m$是$s$的阶，因此由生成元组成的词能到达每个点$g \cdot x$，搜索就能找出整个轨道。在此过程中，对每个新点我们记录到达它的生成元和它来自的点。这个记录叫作Schreier向量。

::: algorithm alg:act-orbit (轨道与施雷尔向量)
输入：置换群$s_1, \dots, s_k$的生成元（该群作用于$X$），以及一个点$x$。输出：轨道$G \cdot x$，以及对其中每个点$y \neq x$，一个生成元编号$\mathrm{gen}(y)$和一个点$\mathrm{from}(y)$，满足$s_{\mathrm{gen}(y)}(\mathrm{from}(y)) = y$。

1. 将$x$放入列表$O$，并标记为已查看。
2. 依次取$O$中的点$y$。对每个生成元$s_j$：
   | 如果$z = s_j(y)$未被查看，就标记它为已查看，令$\mathrm{gen}(z) = j$和$\mathrm{from}(z) = y$，并把$z$加到$O$的末尾。
3. 当$O$中的每个点都被取到后停止。返回$O$。
:::

```go file=examples/A3/orbit/orbit.go region=orbit
seen := make([]bool, n)
seen[x] = true
orbit = []int{x}
for next := 0; next < len(orbit); next++ {
    y := orbit[next]
    for k, s := range gens {
        z := s[y] // the generator s moves y to z
        if !seen[z] {
            seen[z] = true
            gen[z], from[z] = k, y
            orbit = append(orbit, z)
        }
    }
}
```

无论群多大，这个算法至多进行$k|X|$步。Schreier向量对轨道中的每个点$y$给出群的一个元素$u_y$，满足$u_y \cdot x = y$：从$y$沿$\mathrm{from}$回溯到$x$，沿途把生成元乘起来。软件包中的函数`Transversal`完成这个工作。第6章用这些元素求稳定子的生成元，这是Schreier-Sims方法的第一步，该方法用于求置换群的阶。

::: check chk:act-orbits
1. 求$\langle (1\ 3)(2\ 4\ 5) \rangle$在$\{1, \dots, 6\}$上的轨道。
2. 在$D_4$作用于正方形顶点的情形中，求顶点1和顶点2的稳定子，并用$g = r$验证@prop:act-stabilizer-subgroup的第2部分。
3. $D_4$在顶点上的作用是可迁的吗？$\langle r^2 \rangle$的作用呢？
:::
