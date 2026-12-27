---
title: 可求长集上的面积公式与余面积公式
---

第3.3节和第3.6节在 $\mathbb{R}^m$ 的子集上积分。现在的积分区域是可求长集。在曲面上，导数只在切平面方向上才有意义，而这里这些方向也足够了。

## 切向导数

设$E \subset \mathbb{R}^n$在紧集上测度有限，且为$m$-可求长的；设$f \colon \mathbb{R}^n \to \mathbb{R}^k$为利普希茨函数。只在$E$上给定的利普希茨映射，可按@thm:lipf-kirszbraun延拓到$\mathbb{R}^n$。

::: lemma lem:rcfb-tangential (切向导数)
在$\mathcal{H}^m$-几乎每一个$x \in E$处，函数$f$限制在仿射平面$x + T_xE$上，在$x$处可微。若$g = g_i$是@lem:rcfb-pieces的图形映射，则其导数满足
$$ D(f \circ g)(u) = d^E f(g(u)) \circ Dg(u) \qquad \text{for almost every } u \in g^{-1}(E) . $$ {#eq:rcfb-chain}
两个利普希茨映射若在$E$上相等，则在几乎每一个$x \in E$处导数相同。
:::

这里 $d^E f(x) \colon T_xE \to \mathbb{R}^k$ 表示这个导数，即 $f$ 在 $x$ 处的切向导数。其雅可比矩阵 $J^E f(x) = J_{d^E f(x)}$ 是 @def:arco-jacobian 的雅可比矩阵，使用 $T_xE$ 的正交归一基来计算。

::: proof
设$G$为图形，$g$为其图形映射。映射$f \circ g$是利普希茨的，因此由@thm:lipf-rademacher，它在几乎每一个$u$处可微。映射$g$把零测集映为零测集。其逆映射的利普希茨常数为$1$，所以也把零测集映为零测集。因此，在几乎每一个$x = g(u) \in E \cap G$处，该导数存在，且$T_xE = T_xG$。对$w \in \mathbb{R}^m$，令$v = Dg(u)w \in T_xG$。由于$g(u + w) = x + v + o(|w|)$，且$f$是利普希茨的，
$$ f(x + v) = f(g(u + w)) + o(|w|) = f(x) + D(f \circ g)(u) w + o(|w|) . $$
$v$与$w$的范数可比较。因此，$f$在$x$处沿$x + T_xG$可微，且@eq:rcfb-chain。对于最后这一结论，令$h$为两个映射之差。则$h \circ g = 0$在$g^{-1}(E)$上成立，且在该集合的几乎每一个点处有$D(h \circ g) = 0$（@exr:lipf-level）。
:::

$f$的全导数可能在$E$的任何一点都不存在：考虑定义在轴$x_2 = 0$上的函数$|x_2|$。切向导数无法察觉该函数的尖点。

::: theorem thm:rcfb-area (可求长集上的面积公式)
设$E \subset \mathbb{R}^n$为$m$-可求长的，且在紧集上测度有限；设$f \colon \mathbb{R}^n \to \mathbb{R}^N$为利普希茨函数，满足$N \ge m$；设$h \ge 0$是$E$上的可测函数。则
$$ \int_E h \, J^E f \, d\mathcal{H}^m = \int_{\mathbb{R}^N} \sum_{x \in E, \, f(x) = y} h(x) \, d\mathcal{H}^m(y) . $$ {#eq:rcfb-area}
对于$h = 1$，右边的被积函数是$E$中满足$f$映到$y$的点的个数。
:::

::: proof
取@lem:rcfb-pieces的满足$\varepsilon = 1$的片段$K_i$，并令$A_i = g_i^{-1}(K_i)$。零测集$Z \subset E$在左边不产生影响。右边同样没有影响，因为$f(Z)$是零测集。因此，只需对每个$K_i$分别证明公式，再相加即可。我们把$g_i$、$A_i$、$K_i$记作$g$、$A$、$K$。由@thm:lipf-kirszbraun，把$g$延拓为$\mathbb{R}^m$上的利普希茨映射，这在$A$附近不改变任何东西。

@eq:rcfb-chain中的线性映射具有雅可比式$J(f \circ g)(u) = J^E f(g(u)) \, Jg(u)$，因为$Dg(u)$是映射到$T_xE$的同构。映射$g$是单射的。因此@cor:arco-change，首先对$g$，然后对$f \circ g$，成立。
$$ \int_K h \, J^E f \, d\mathcal{H}^m = \int_A h(g(u)) \, J(f \circ g)(u) \, du = \int_{\mathbb{R}^N} \sum_{u \in A, \, f(g(u)) = y} h(g(u)) \, d\mathcal{H}^m(y) . $$
最后一个求和遍历点 $x = g(u) \in K$ 且满足 $f(x) = y$。
:::

::: example ex:rcfb-shadow (可求长集的影子)
设$E \subset \mathbb{R}^2$为$1$-可求长的，且$0 < \mathcal{H}^1(E) < \infty$成立，并设$p_\theta(x) = x \cdot (\cos \theta, \sin \theta)$。若$T_xE$与方向的夹角为$\alpha(x)$，则$J^E p_\theta(x) = |\cos(\theta - \alpha(x))|$。若投影$p_\theta(E)$是零测集，则@eq:rcfb-area的右边为$0$。因此，对几乎每一个$x \in E$，$T_xE$都垂直于方向$\theta$。这对两个不同的方向不可能同时成立。故除至多一个例外，对所有$\theta \in [0, \pi)$，$p_\theta(E)$的长度都为正。
:::

## 切片

::: theorem thm:rcfb-coarea (可求长集上的余面积公式)
设$E \subset \mathbb{R}^n$为$m$-可求长的，且在紧集上测度有限；设$1 \le k \le m$，并设$f \colon \mathbb{R}^n \to \mathbb{R}^k$为利普希茨函数。则对$E$上每个可测函数$h \ge 0$，
$$ \int_E h \, J^E f \, d\mathcal{H}^m = \int_{\mathbb{R}^k} \Big( \int_{E \cap f^{-1}(y)} h \, d\mathcal{H}^{m-k} \Big) dy . $$ {#eq:rcfb-coarea}
设$k < m$。则对几乎每一个$y \in \mathbb{R}^k$，切片$E_y = E \cap f^{-1}(y)$是$(m - k)$-可求长的，且在紧集上测度有限；并且对$\mathcal{H}^{m-k}$-几乎每一个$x \in E_y$，$T_xE_y = \ker d^E f(x)$成立。
:::

::: proof
*零测集。* 若$\mathcal{H}^m(Z) = 0$，则由艾伦伯格不等式（@thm:arco-eilenberg），对几乎每一个$y$有$\mathcal{H}^{m-k}(Z \cap f^{-1}(y)) = 0$。

*$h = 1$的情形。* 固定$\varepsilon > 0$，取@lem:rcfb-pieces的片段。令$A_i = g_i^{-1}(K_i)$。如前，把$g_i$延拓为$\mathbb{R}^m$上的利普希茨映射，在$A_i$附近不变。令$\Phi_i = f \circ g_i$和
$$ a_\varepsilon(y) = \sum_i \mathcal{H}^{m-k} \big( A_i \cap \Phi_i^{-1}(y) \big) , \qquad b(y) = \mathcal{H}^{m-k} \big( E \cap f^{-1}(y) \big) . $$
余面积公式（@thm:arco-coarea）表明，$a_\varepsilon$可测，且$\int a_\varepsilon \, dy = \sum_i \int_{A_i} J\Phi_i \, du$成立。设$q = \sqrt{1 + \varepsilon^2}$。我们按$q$的幂次进行比较。

- 由@eq:rcfb-graph-map和@prop:haus-lipschitz，对几乎每一个$y$有$a_\varepsilon \le b \le q^{m-k} a_\varepsilon$。
- 设$L = d^E f(x)$和$S = Dg_i(u)$满足$x = g_i(u)$。则$J_{LS}^2 = \det(L S S^{\mathsf T} L^{\mathsf T})$。算子$S S^{\mathsf T}$在$T_xE$上的特征值介于$1$与$q^2$之间。因此$J_L \le J_{LS} \le q^k J_L$。
- 同样地，$1 \le Jg_i \le q^m$，因此$\mathcal{H}^m \llcorner K_i$与$A_i$上勒贝格测度在$g_i$下的像，至多相差因子$q^m$。

合起来，$\int a_\varepsilon \, dy$介于$q^{-m} \int_E J^E f \, d\mathcal{H}^m$与$q^k \int_E J^E f \, d\mathcal{H}^m$之间。对$\varepsilon = \frac1j \to 0$，第一行表明$b$几乎处处是可测函数的极限，因此$b$可测。它还给出$\int b \, dy = \int_E J^E f \, d\mathcal{H}^m$。

*一般$h$。* 将其用于$E$的可测子集。由@cor:rcfb-locality，这些子集有相同的切平面。这是指示函数的情形。求和与递增极限可得到所有$h \ge 0$。

*切片。* 设$k < m$。在公式中取$E \cap B(0, R)$、$R = 1, 2, \dots$，左边是有限的。所以对几乎每一个$y$，切片在紧集上测度有限。

集合$E \setminus \bigcup_i K_i$是零测集，它的几乎所有的切片也是零测集。因此我们固定$i$，并把$g$、$A$、$K$和$U$写成$g_i$、$A_i$、$K_i$和$U_i$。设$\Phi \colon \mathbb{R}^m \to \mathbb{R}^k$是定义在$U$上的Lipschitz映射，满足$\Phi = f \circ g$（@thm:lipf-kirszbraun）。由@thm:lipf-lusin可知，存在属于类$C^1$的映射$\Phi_j$，使得$\mathbb{R}^m$中的几乎每一个点都位于集合$\{\Phi = \Phi_j, \, D\Phi = D\Phi_j\}$之中。我们省略$A$的三个子集：

- 其余点构成的零测集；
- @eq:rcfb-chain不成立处的零测集；
- 集合 $Z = A \cap \{J\Phi = 0\}$。

几乎所有的零测集的切片都是零测集，由@thm:arco-eilenberg可知。$Z$也是如此，因为$\int \mathcal{H}^{m-k}(Z \cap \Phi^{-1}(y)) \, dy = \int_Z J\Phi \, du = 0$。$A \cap \Phi^{-1}(y)$中的其他所有点都包含在其中一个集合中。
$$ N_j = \{ u \in U : \Phi_j(u) = y, \ J\Phi_j(u) \ne 0 \} . $$
由隐函数定理（@thm:bder-implicit-function），$N_j$是$C^1$类子流形，维数为$m - k$，切空间为$\ker D\Phi_j(u)$。映射$g$是$C^1$类的，$Dg(u)$是单射，$g^{-1}$是利普希茨的。因此$g(N_j)$也是$C^1$类子流形，其在$x = g(u)$处的切空间为$Dg(u) \ker D\Phi_j(u)$。映射$g$把维数为$m - k$的零测集映为零测集。因此对几乎每一个$y$，集合$g(N_j)$覆盖$K \cap f^{-1}(y)$的几乎全部。由@thm:rcfb-c1，该切片是可求长的。

*切片的切平面。* 设$u$是我们没有略去的点之一，且$D\Phi(u) = D\Phi_j(u)$。由@eq:rcfb-chain，$D\Phi(u) = d^E f(x) \circ Dg(u)$，且$Dg(u)$是同构映射到$T_xE$上。因此$Dg(u) \ker D\Phi(u) = \ker d^E f(x)$。这是$g(N_j)$在$x$处的切空间。由@thm:rcfb-tangent第2部分，对几乎每个这样的点，它就是切片在该点的近似切平面。
:::

对于$k = m$，对几乎每一个$y$，切片在每个紧集上有限，且该定理与面积公式一致。@fig:rcfb-coarea展示了一个被函数的水平面切割的曲面。

::: example ex:rcfb-sphere-height (球面及其高度)
设$E \subset \mathbb{R}^3$为单位球面，$f(x) = x_3$。切向导数是$e_3$到切平面的投影，所以$J^E f(x) = \sqrt{1 - x_3^2}$。高度$t$处的切片是周长$2\pi \sqrt{1 - t^2}$的圆。该定理给出
$$ \int_E \sqrt{1 - x_3^2} \, d\mathcal{H}^2 = \int_{-1}^1 2\pi \sqrt{1 - t^2} \, dt = \pi^2 . $$
以$h = (1 - x_3^2)^{-1/2}$为基准，左边变为球的表面积，右边是$\int_{-1}^1 2\pi \, dt = 4\pi$。这是阿基米德关于球带面积的定理。
:::

::: figure fig:rcfb-coarea {fig=n20-rcfb-coarea width=0.9}
(a) 曲面及其高度的水平面。(b) 单位球面在高度$t$处的截面长度。该曲线下的面积是$J^E f$在球面上的积分，其值为$\pi^2$。
:::

## 开集中的集合

后续章节在开集$\Omega \subset \mathbb{R}^n$中讨论。设$E \subset \Omega$为$m$-可求长的，且在$\Omega$的每个紧子集上测度有限；设$f$是$\Omega$上的映射，在$\Omega$的每个紧子集上为利普希茨。则对$E$和$f$，@thm:rcfb-tangent、@lem:rcfb-tangential、@thm:rcfb-area和@thm:rcfb-coarea成立，且切片在$\Omega$的每个紧子集上测度有限。

确实，$\Omega$是可数多个开球$B_1, B_2, \dots$在$\Omega$中的闭包的并集。集合$E \cap B_j$具有有限测度，且由@thm:lipf-kirszbraun可知，在$\mathbb{R}^n$上存在一个利普希茨映射$f_j$，其在$B_j$上满足$f_j = f$。对于$x \in B_j$，函数$E$在$x$处的切平面及其切向导数仅依赖于$E \cap B_j$和$f_j$。因此，前两个结论在每个开球内成立。对于公式，使用互不相交的部分$E \cap B_j \setminus (B_1 \cup \dots \cup B_{j-1})$，这些部分由@cor:rcfb-locality具有相同的切平面，并将它们相加。$B_j$中的截面是$E \cap B_j$被$f_j$截取得到的截面。$\Omega$的紧子集包含在有限个开球中。

同样地，下一节中的@thm:rcfb-measure对定义在$\Omega$上的Radon测度$\mu$也成立：将其应用于测度$\mu \llcorner B_j$，并令$E$为它所给出的集合的并集，其中每个集合都与$B_j$取交。在重叠部分，这些函数几乎处处相等，因为两者都等于$\Theta^m(\mu, x)$。

::: check chk:rcfb-area
1. 设$E$是平面上的一条线段，夹角为$\alpha$和$f(x, y) = x$。$J^E f$是什么？
2. 在@ex:rcfb-sphere-height中，$J^E f = 0$在哪些点上？
3. 为什么共面积公式的证明需要$\varepsilon \to 0$，而面积公式的证明不需要？
:::
