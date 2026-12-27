---
title: 平面晶格与晶体学限制
---

棋盘平移的向量是形如@ex:wpg-chessboard的点$(m, n)$，其中$m + n$为偶数。向量$(2, 0)$和$(0, 2)$属于这个集合，但它们不能生成整个集合：$(1, 1)$无法表示为它们的倍数之和。向量$(1, 1)$和$(1, -1)$可以生成整个集合。本节研究这类向量集合，如何选取合适的基，以及哪些旋转能将这些集合映射到自身。

::: definition def:wpg-lattice (平面格点)
**平面格**是向量集合 $\Lambda = \mathbb{Z}\mathbf{u} + \mathbb{Z}\mathbf{v}$，其中 $\mathbf{u}$ 和 $\mathbf{v}$ 线性无关。数对 $\mathbf{u}, \mathbf{v}$ 是 $\Lambda$ 的一组基。顶点为 $0$、$\mathbf{u}$、$\mathbf{u} + \mathbf{v}$ 和 $\mathbf{v}$ 的平行四边形是 $\Lambda$ 的一个[单胞]{.idx}。
:::

::: lean def:wpg-lattice
:::

所以$\mathbb{Z}^2$是一个平面格。由@lem:wpg-discrete-translations可知，具有两个独立平移的离散群的平移集合$\Lambda$也是平面格。集合$\mathbb{Z}(1, 0) + \mathbb{Z}(\sqrt{2}, 0)$不是平面格：它的向量都在一条直线上，并且可以无限接近$0$。作为抽象群，平面格是秩为$2$的自由阿贝尔群（@def:fab-free-abelian）。

若$\mathbf{u}', \mathbf{v}'$是另一组基，则$\mathbf{u}' = a\mathbf{u} + b\mathbf{v}$和$\mathbf{v}' = c\mathbf{u} + d\mathbf{v}$，其中$a, b, c, d$为整数；反过来也一样。这两个整数矩阵互为逆矩阵，所以它们的行列式都是整数，且乘积为$1$，即$ad - bc = \pm 1$。因此，一个单胞的面积$|\det(\mathbf{u}, \mathbf{v})|$与基的选择无关。它就是[格点的面积]{.idx}。

格点的群是$H(\Lambda) = \{A \in O(2) : A\Lambda = \Lambda\}$。它总是包含$-I$。我们用$C_n$表示$n$旋转矩阵$R_{2\pi k/n}$的循环群，用$D_n$表示阶为$2n$的二面体群，包含这些旋转和$n$个反射矩阵，如@thm:ipl-leonardo所示。

::: definition def:wpg-reduced-basis (约化基)
平面格的**约化基**是满足$\lVert \mathbf{u} \rVert \le \lVert \mathbf{v} \rVert$和$2|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert^2$的一组基$\mathbf{u}, \mathbf{v}$。
:::

::: lean def:wpg-reduced-basis
:::

棋盘格子的基$(1, 1)$、$(1, -1)$是约化基。$\mathbb{Z}^2$的基$(1, 0)$、$(1, 1)$不是约化基，因为$2 (1, 0) \cdot (1, 1) = 2 > 1$。

::: proposition prop:wpg-reduced-basis (约化基) {lean="none: the proof is long and is left to a later pass"}
1. 每个平面格都有约化基。
2. 设$\mathbf{u}, \mathbf{v}$为一个简化基。则$\mathbf{u}$是$\Lambda$中的最短非零向量，而$\mathbf{v}$是$\Lambda$中不在直线$\mathbb{R}\mathbf{u}$上的最短向量。位于该直线外、长度为$\lVert \mathbf{v} \rVert$的$\Lambda$的向量是$\pm\mathbf{v}$，若$2\mathbf{u} \cdot \mathbf{v} = \varepsilon \lVert \mathbf{u} \rVert^2$与$\varepsilon = \pm 1$成立，则再加上$\pm(\mathbf{v} - \varepsilon\mathbf{u})$。
:::

::: proof
从任意一组基开始。如果$\mathbf{v}$更短，就交换$\mathbf{u}$和$\mathbf{v}$。令$k$为最接近$\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2$的整数，并把$\mathbf{v}$换成$\mathbf{v} - k\mathbf{u}$。这仍是一组基，且现在$|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert^2 / 2$。若$\lVert \mathbf{v} \rVert \ge \lVert \mathbf{u} \rVert$，这组基就约化了。否则交换并重复。每次交换都使$\mathbf{u}$严格变短，而一个圆盘里只有有限个$\Lambda$的向量，所以过程会停止。

(2) 设 $\mathbf{w} = a\mathbf{u} + b\mathbf{v}$，其中整数为 $a$ 和 $b$。由 $2|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert^2$ 得到
$$\lVert \mathbf{w} \rVert^2 = a^2 \lVert \mathbf{u} \rVert^2 + 2ab\, \mathbf{u} \cdot \mathbf{v} + b^2 \lVert \mathbf{v} \rVert^2 \ge (a^2 - |ab|) \lVert \mathbf{u} \rVert^2 + b^2 \lVert \mathbf{v} \rVert^2.$$
设 $b \ne 0$。若 $|a| \ge |b|$，则右边至少为 $b^2 \lVert \mathbf{v} \rVert^2$。若 $|a| < |b|$，则 $a^2 - |ab| \ge -b^2/4$ 和 $\lVert \mathbf{u} \rVert \le \lVert \mathbf{v} \rVert$ 给出至少 $\frac{3}{4} b^2 \lVert \mathbf{v} \rVert^2$。在两种情况下均有 $\lVert \mathbf{w} \rVert \ge \lVert \mathbf{v} \rVert$，且仅当 $|b| = 1$ 时取等。对于 $b = \pm 1$，该界为 $\lVert \mathbf{w} \rVert^2 \ge |a|(|a| - 1) \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2$，因此需要满足 $|a| \le 1$ 才能取等。对于 $|a| = 1$，需要满足 $2ab\, \mathbf{u} \cdot \mathbf{v} = -\lVert \mathbf{u} \rVert^2$，这正是 $\mathbf{w} = \pm(\mathbf{v} - \varepsilon\mathbf{u})$ 的情形。若 $b = 0$，则有 $\lVert \mathbf{w} \rVert = |a| \lVert \mathbf{u} \rVert$。因此，没有非零向量比 $\mathbf{u}$ 更短。
:::

::: example ex:wpg-reduce (手算约化基)
取 $\mathbf{u} = (5, 3)$ 和 $\mathbf{v} = (8, 5)$。则 $\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2 = 55/34$，所以 $k = 2$ 和 $\mathbf{v} - 2\mathbf{u} = (-2, -1)$。这比 $\mathbf{u}$ 短，所以交换：$\mathbf{u} = (-2, -1)$，$\mathbf{v} = (5, 3)$。现在比值是 $-13/5$，$k = -3$ 和 $\mathbf{v} + 3\mathbf{u} = (-1, 0)$。再交换：$\mathbf{u} = (-1, 0)$，$\mathbf{v} = (-2, -1)$。比值是 $2$ 和 $\mathbf{v} - 2\mathbf{u} = (0, -1)$，它不比 $\mathbf{u}$ 短。约化基 $(-1, 0)$，$(0, -1)$ 表明这个格是 $\mathbb{Z}^2$。这与 $\det(\mathbf{u}, \mathbf{v}) = 25 - 24 = 1$ 一致。
:::

约化基能告诉我们格对应的群。@fig:wpg-lattices展示了五种情况。

::: theorem thm:wpg-five-lattices (平面晶格的五种类型) {lean="none: the proof is long and is left to a later pass"}
设$\mathbf{u}, \mathbf{v}$为平面格$\Lambda$的一组约化基。则$H(\Lambda)$由下表给出。

| 类型 | 约化基 | $H(\Lambda)$ |
| --- | --- | --- |
| 斜 | $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ 和 $0 < 2\lvert \mathbf{u} \cdot \mathbf{v} \rvert < \lVert \mathbf{u} \rVert^2$ | $C_2$ |
| 矩形 | $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ 和 $\mathbf{u} \cdot \mathbf{v} = 0$ | $D_2$ |
| 中心矩形 | $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ 和 $2\lvert \mathbf{u} \cdot \mathbf{v} \rvert = \lVert \mathbf{u} \rVert^2$，或 $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ 和 $0 < 2\lvert \mathbf{u} \cdot \mathbf{v} \rvert < \lVert \mathbf{u} \rVert^2$ | $D_2$ |
| 正方形 | $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ 和 $\mathbf{u} \cdot \mathbf{v} = 0$ | $D_4$ |
| 六边形 | $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ 和 $2\lvert \mathbf{u} \cdot \mathbf{v} \rvert = \lVert \mathbf{u} \rVert^2$ | $D_6$ |

在矩形情形中，$\Lambda$有一组向量位于$H(\Lambda)$的镜面直线上。在中心矩形情形中，$\Lambda$中位于镜面直线上的向量只张成一个指数为$2$的子群。
:::

::: proof
$H(\Lambda)$中的每个$A$都保持长度，所以它置换最短的非零向量。我们用@prop:wpg-reduced-basis中的列表。

设 $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$。最短的向量是 $\pm\mathbf{u}$，所以$H(\Lambda)$中的每个 $A$ 都保持直线 $\mathbb{R}\mathbf{u}$。那么 $A$ 是 $\pm I$ 或 $\pm\sigma$，其中 $\sigma$ 是固定 $\mathbf{u}$ 的反射矩阵。因为 $\sigma\mathbf{u} = \mathbf{u}$，且
$$\sigma\mathbf{v} = \frac{2\,\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert^2}\, \mathbf{u} - \mathbf{v},$$
$\sigma$在$H(\Lambda)$中当且仅当$2\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2$为整数，即$0$或$\pm 1$。这给出了$C_2$在斜的情况下的结果，以及$D_2$在另外两种情况下的结果。镜面是$\mathbb{R}\mathbf{u}$和垂直于它的直线。若$\mathbf{u} \cdot \mathbf{v} = 0$，则$\mathbf{u}$和$\mathbf{v}$位于这些镜面上。若$2\mathbf{u} \cdot \mathbf{v} = \varepsilon \lVert \mathbf{u} \rVert^2$，则$a\mathbf{u} + b\mathbf{v}$垂直于$\mathbf{u}$当且仅当$a + \varepsilon b/2 = 0$，因此$b$为偶数。镜面上的向量则位于$\mathbb{Z}\mathbf{u} + 2\mathbb{Z}\mathbf{v}$中。

设 $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$。若 $2\mathbf{u} \cdot \mathbf{v} = \varepsilon \lVert \mathbf{u} \rVert^2$，最短向量为 $\pm\mathbf{u}$、$\pm\mathbf{v}$ 和 $\pm(\mathbf{v} - \varepsilon\mathbf{u})$：六个位于角度为 $60^\circ$ 的向量，构成正六边形的顶点。$H(\Lambda)$ 的每一个元素都是该六边形的对称操作，因此 $H(\Lambda) \subseteq D_6$。六边形的每一个对称操作将 $\mathbf{u}$ 和 $\mathbf{v}$ 映射到顶点，这些顶点位于 $\Lambda$，因此 $H(\Lambda) = D_6$。若 $\mathbf{u} \cdot \mathbf{v} = 0$，最短向量 $\pm\mathbf{u}$、$\pm\mathbf{v}$ 是正方形的顶点，同样地，$H(\Lambda) = D_4$ 也是如此。否则，最短向量 $\pm\mathbf{u}$、$\pm\mathbf{v}$ 构成一个非正方形的菱形。它的对称操作是 $\pm I$，以及关于直线 $\mathbb{R}(\mathbf{u} + \mathbf{v})$ 和 $\mathbb{R}(\mathbf{u} - \mathbf{v})$ 的反射，这些对称操作保持 $\Lambda$，因此 $H(\Lambda) = D_2$。向量 $a\mathbf{u} + b\mathbf{v}$ 仅当 $a = \pm b$ 时位于这些直线上，且这些向量张成 $\mathbb{Z}(\mathbf{u} + \mathbf{v}) + \mathbb{Z}(\mathbf{u} - \mathbf{v})$，其索引为 $2$。
:::

::: figure fig:wpg-lattices {fig=g2-wpg-lattices width=1}
平面晶格的五种类型。在每幅图中，两条箭头表示一个简化基，阴影的平行四边形是它所张成的单元。
:::

::: definition def:wpg-lattice-type (格类型) {lean="none: the definition uses the group of the symmetries of a lattice, which this library has not defined yet"}
平面格$\Lambda$在$H(\Lambda) = C_2$时是斜的，在$H(\Lambda) = D_4$时是方的，在$H(\Lambda) = D_6$时是六角的。若$H(\Lambda) = D_2$，当它有一组位于$H(\Lambda)$的两条镜面上的向量基时，它是矩形的；若没有这样的基，它是中心矩形的。这就是五种**格类型**。
:::

这一定义只用到$\Lambda$，而@thm:wpg-five-lattices从任何简化基都能读出类型。@ex:wpg-chessboard的棋盘格具有简化基$(1, 1)$、$(1, -1)$，所以它是方的。具有基$(2, 0)$、$(1, 3)$的格是中心矩形的：这组基是简化基，$\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$且$2\mathbf{u} \cdot \mathbf{v} = 4 = \lVert \mathbf{u} \rVert^2$。

现在讲主要的限制，即**晶体学限制**。正五边形具有阶为$5$的旋转，但没有任何格具有这样的旋转。

::: theorem thm:wpg-crystallographic (晶体学限制) {lean="none: the proof is long and is left to a later pass"}
如果旋转矩阵$R_\theta$把一个平面格$\Lambda$映到自身，那么$R_\theta$的阶是$1$、$2$、$3$、$4$或$6$。
:::

::: proof
设$\mathbf{u}, \mathbf{v}$为$\Lambda$的一组基。向量$R_\theta\mathbf{u}$和$R_\theta\mathbf{v}$位于$\Lambda$中，因此线性映射$R_\theta$在基$\mathbf{u}, \mathbf{v}$下的矩阵$M$的元素都是整数。迹与基的选取无关，所以$\operatorname{tr} M = \operatorname{tr} R_\theta = 2\cos\theta$是整数。于是$2\cos\theta$等于$-2$、$-1$、$0$、$1$或$2$，而$\theta$要么是$2\pi$的倍数，要么模$2\pi$等于$\pm 2\pi/3$、$\pm\pi/2$、$\pm\pi/3$、$\pi$之一。相应的阶是$1$、$3$、$4$、$6$和$2$。
:::

第二种证明是几何方法。设$\mathbf{u}$为$\Lambda$的一个最短非零向量，并设$\rho = R_\theta$保持$\Lambda$不变。若$0 < \theta < \pi/3$，则$\rho\mathbf{u} - \mathbf{u}$是$\Lambda$的一个非零向量，长度为$2\sin(\theta/2)\lVert \mathbf{u} \rVert < \lVert \mathbf{u} \rVert$。所以不存在转角小于$60^\circ$的旋转能保持$\Lambda$不变，这就排除了阶$n \ge 7$。当$n = 5$时，向量$\mathbf{u} + \rho^2\mathbf{u}$的长度为$2|\cos 72^\circ| \lVert \mathbf{u} \rVert < \lVert \mathbf{u} \rVert$。@fig:wpg-crystallographic同时展示了这两种情形。

::: figure fig:wpg-crystallographic {fig=g2-wpg-crystallographic width=0.75}
为什么没有格具有阶为$5$或$8$的旋转。这里$\mathbf{u}$是格的最短向量。（a）如果绕$72^\circ$的旋转$\rho$保持该格，那么$\mathbf{u} + \rho^2\mathbf{u}$将是格中更短的向量。（b）如果绕$45^\circ$的旋转保持该格，那么$\rho\mathbf{u} - \mathbf{u}$将是格中更短的向量。
:::

::: pitfall pit:wpg-unreduced-basis
判断格类型时，只能根据简化基。基$(1, 0)$、$(1, 1)$之间的夹角为$45^\circ$，而且两向量长度不同，看起来像是斜的。但它张成的是$\mathbb{Z}^2$，它是方的。这一定理对非简化基不提供任何信息。
:::

::: check chk:wpg-lattices
1. 基$(3, 0)$、$(1, 2)$是简化基吗？它生成的格是什么类型？
2. 由基$(2, 1)$、$(1, 3)$生成的格的面积是多少？
3. 转角为$90^\circ$的旋转能保持一个六角格不变吗？
:::
