---
title: 射影空间与格拉斯曼流形
---

@sec:smf-four-examples的射影平面中的点是直线。本节用射影平面自身的坐标，为它以及$k$维子空间的空间赋予光滑结构。

## 实射影空间

::: definition def:smf-real-projective-space (实射影空间)
**实射影空间**$\mathbb{R}P^n$是$\mathbb{R}^{n+1}$中所有过$0$的直线的集合。我们用$[\mathbf{x}] = [x^1 : \dots : x^{n+1}]$表示过$\mathbf{x} \ne \mathbf{0}$的直线，于是对每个$\lambda \ne 0$都有$[\mathbf{x}] = [\lambda\mathbf{x}]$。它的拓扑是 G1 中轨道空间$S^n/\{ \pm 1 \}$的拓扑，其双射为$\mathbf{x} \in S^n$时的$\{ \pm \mathbf{x} \} \mapsto [\mathbf{x}]$。
:::

::: lean def:smf-real-projective-space
:::

$x^1, \dots, x^{n+1}$是点$[\mathbf{x}]$的齐次坐标。它们不是图表意义下的坐标，因为所有非零倍数都表示同一个点。图表来源于除以其中一个坐标。对于$i = 1, \dots, n + 1$令
$$ U_i = \{ [\mathbf{x}] : x^i \ne 0 \} , \qquad \varphi_i[\mathbf{x}] = \Big( \frac{x^1}{x^i}, \dots, \frac{x^{i-1}}{x^i}, \frac{x^{i+1}}{x^i}, \dots, \frac{x^{n+1}}{x^i} \Big) . $$ {#eq:smf-affine-chart}
该值与直线上$\mathbf{x}$的选取无关，因为因子$\lambda$会被约掉。点$\varphi_i[\mathbf{x}]$记录了直线与仿射平面$x^i = 1$的交点，如$n = 2$时的@fig:smf-projective所示。这些是$\mathbb{R}P^n$的仿射坐标图。

::: figure fig:smf-projective {fig=g4-smf-projective width=0.6}
$\mathbb{R}P^2$的仿射坐标图。一条过$0$的直线$\ell$与平面$x = 1$、$y = 1$、$z = 1$各交于一点，这些交点分别给出它在三个坐标图中的坐标。虚线$\ell'$位于平面$x = 0$内。它与平面$x = 1$没有交点，所以不在定义域$U_1$中。
:::

::: theorem thm:smf-projective (射影空间是一个流形) {lean="none: Mathlib has the projective space of a vector space, but not its structure as a manifold"}
$\mathbb{R}P^n$是紧致的拓扑$n$-流形，且$n + 1$个仿射坐标图构成它的光滑图集。它们的过渡映射是
$$ \varphi_j \circ \varphi_i^{-1}(\mathbf{u}) = \varphi_j[\mathbf{v}] , \qquad \mathbf{v} = (u^1, \dots, u^{i-1}, 1, u^i, \dots, u^n) , $$
这里是$\mathbf{u}$中满足$v^j \ne 0$的那些点所成的开集。
:::

::: proof
设$\pi \colon S^n \to \mathbb{R}P^n$、$\pi(\mathbf{x}) = [\mathbf{x}]$为商映射。由@prop:spq-orbit-open可知它是开映射，因为$\mathbb{R}P^n$是群$\{ \pm 1 \}$的轨道空间。

紧、可数基、 Hausdorff。$\mathbb{R}P^n = \pi(S^n)$是紧的，因为它是紧空间的连续像。$S^n$的一个可数基的像构成$\mathbb{R}P^n$的一个可数基，因为$\pi$是开集且映射连续。设$[\mathbf{x}] \ne [\mathbf{y}]$与$\mathbf{x}, \mathbf{y} \in S^n$，因此$\mathbf{y} \ne \pm\mathbf{x}$。令$2\varepsilon$为$\lVert \mathbf{x} - \mathbf{y} \rVert$与$\lVert \mathbf{x} + \mathbf{y} \rVert$中的较小值，令$B_{\mathbf{x}}$和$B_{\mathbf{y}}$分别为$S^n$中距离$\mathbf{x}$和$\mathbf{y}$小于$\varepsilon$的点的集合。则$\pi(B_{\mathbf{x}})$和$\pi(B_{\mathbf{y}})$是开集。它们互不相交：若存在公共点，则会得到$\mathbf{z} \in B_{\mathbf{x}}$与$\mathbf{z}$或$-\mathbf{z}$在$B_{\mathbf{y}}$中，从而导致$\lVert \mathbf{x} \mp \mathbf{y} \rVert < 2\varepsilon$。

*图表。* 集合$U_i$是开集，它是开集$\{ x^i \ne 0 \}$在$S^n$下的像。映射$\varphi_i \circ \pi$在此集合上连续。由于$\pi$是开集、连续且满射，因此它是商映射，所以$\varphi_i$是连续的。映射$\mathbf{u} \mapsto \pi(\mathbf{v}/\lVert \mathbf{v} \rVert)$，其中$\mathbf{v}$如题述，是从$\mathbb{R}^n$到$U_i$的连续映射。它是$\varphi_i$的逆：经过点$\mathbf{v}$的直线，在位置$i$处的坐标为$1$，而$\mathbf{v}$的其他坐标为$\mathbf{u}$。因此$\varphi_i$是$U_i$到$\mathbb{R}^n$的同胚。每条直线都有某个坐标$x^i \ne 0$，所以$U_i$覆盖了$\mathbb{R}P^n$。

*过渡映射。*公式由$\varphi_i^{-1}(\mathbf{u}) = [\mathbf{v}]$得出。点$[\mathbf{v}]$落在$U_j$中恰好当$v^j \ne 0$，这是开条件。在这个集合上，$\varphi_j[\mathbf{v}]$的坐标为$v^k/v^j$，它们是$\mathbf{u}$的仿射函数之商，分母不为$0$。所以过渡映射光滑。
:::

::: example ex:smf-rp2-transition ($\mathbb{R}P^2$的过渡映射)
用$[x : y : z]$表示$\mathbb{R}P^2$中的点。坐标图$\varphi_3[x : y : z] = (x/z, y/z) = (s, t)$和坐标图$\varphi_1[x : y : z] = (y/x, z/x)$的过渡映射为
$$ \varphi_1 \circ \varphi_3^{-1}(s, t) = \varphi_1[s : t : 1] = \Big( \frac{t}{s}, \frac{1}{s} \Big) , \qquad s \ne 0 , $$
如@sec:smf-four-examples所示。它的雅可比行列式是$1/s^3$。与$S^2$的立体投影过渡映射不同，这个行列式在$s > 0$时为正，在$s < 0$时为负。第九章表明这种变号无法避免，因为$\mathbb{R}P^2$不可定向。
:::

对于$n = 1$，空间$\mathbb{R}P^1$有两个仿射坐标图$[x : y] \mapsto y/x$和$[x : y] \mapsto x/y$，在$s \ne 0$上，过渡映射是$s \mapsto 1/s$。这些是圆的坐标图：$S^1$的立体投影坐标图也有相同的过渡映射$u \mapsto 1/u$。G1 找到了同胚$\mathbb{R}P^1 \cong S^1$，而@exr:smf-rp1使其成为第二章意义下的微分同胚。

## 格拉斯曼空间

过$0$的直线是$1$维子空间。这个想法对每个维度的子空间都适用。

::: definition def:smf-grassmannian (格拉斯曼流形（Grassmannian）)
设$0 < k < n$。**格拉斯曼流形**$\mathrm{Gr}(k, \mathbb{R}^n)$是$\mathbb{R}^n$的所有$k$维线性子空间构成的集合。
:::

::: lean def:smf-grassmannian
:::

所以$\mathrm{Gr}(1, \mathbb{R}^{n+1})$是集合$\mathbb{R}P^n$。为了找坐标图，固定一个分解$\mathbb{R}^n = P \oplus Q$，其中$\dim P = k$，$\dim Q = n - k$。令$U_Q$为满足$S \cap Q = \{ \mathbf{0} \}$的所有$k$维子空间$S$的集合。每个这样的$S$恰好是一个线性映射$A \colon P \to Q$的图像：
$$ S = \{ \mathbf{p} + A\mathbf{p} : \mathbf{p} \in P \} . $$ {#eq:smf-grassmann-graph}
事实上，$S$沿$Q$到$P$的投影是单射，因为它的核是$S \cap Q = \{ \mathbf{0} \}$。由维数可知，它满射到$P$。映射$A$把$\mathbf{p}$送到$\mathbf{p}$上点$S$的$Q$分量。反过来，每个线性映射$A \colon P \to Q$的图像都在$U_Q$中。设$\varphi_{P,Q}(S) = A$。取$P$和$Q$的基，把从$P$到$Q$的线性映射空间等同于$\mathbb{R}^{k(n-k)}$。

在坐标系中，选取$n$个指标中的$k$个，构成集合$I$。令$P$由满足$i \in I$的坐标向量$\mathbf{e}_i$张成，$Q$由其余坐标向量张成。子空间$S$是某个秩为$k$的$n \times k$矩阵$X$的列空间。那么$S \in U_Q$当且仅当由指标属于$I$的行组成的$k \times k$矩阵$X_I$可逆。矩阵$X X_I^{-1}$也张成$S$，且指标属于$I$的行构成单位矩阵。其余$n - k$行构成矩阵$A$的$(n - k) \times k$子矩阵。

::: proposition prop:smf-grassmannian-dimension (格拉斯曼流形是$k(n - k)$维流形。) {lean="none: Mathlib has no smooth structure on the Grassmannian"}
坐标图$(U_Q, \varphi_{P,Q})$（对所有满足$\mathbb{R}^n = P \oplus Q$且$\dim P = k$的分解）满足@thm:smf-chart-lemma的条件。所以$\mathrm{Gr}(k, \mathbb{R}^n)$是$k(n - k)$维光滑流形。当$k = 1$时，它就是$\mathbb{R}P^{n-1}$，拓扑和光滑结构都相同。
:::

::: proof
条件1成立：$\varphi_{P,Q}$是从$U_Q$到整个线性映射空间$P \to Q$的双射。

条件2和3。设$S \in U_Q$为$A$的图，设$\mathbb{R}^n = P' \oplus Q'$为另一个分裂，其投影为$\pi_{P'}$和$\pi_{Q'}$。映射$L_A = \pi_{P'} \circ (\mathrm{id} + A) \colon P \to P'$将$\mathbf{p}$送到$P'$部分的点$\mathbf{p} + A\mathbf{p}$（属于$S$）。它的核是所有满足$\mathbf{p} + A\mathbf{p} \in Q'$的$\mathbf{p}$的集合，因此$S \in U_{Q'}$当且仅当$L_A$可逆，即当$\det L_A \ne 0$在基底下成立。这是关于$A$的一个开条件，因为$\det L_A$是$A$各分量的多项式。在此集合上，
$$ \varphi_{P',Q'} \circ \varphi_{P,Q}^{-1}(A) = \pi_{Q'} \circ (\mathrm{id} + A) \circ L_A^{-1} , $$
因为$S$中$P'$分量为$\mathbf{p}'$的点是$(\mathrm{id} + A) L_A^{-1} \mathbf{p}'$。由克莱姆法则，$L_A^{-1}$的各元素是$A$各元素的多项式除以$\det L_A$。所以过渡映射是光滑的。

条件4成立：这$\binom{n}{k}$个坐标图已经覆盖，因为每个秩为$k$的$n \times k$矩阵都有可逆的$k \times k$行子矩阵。

条件5。设$S, S'$是$k$维子空间。我们逐步选取子空间$Q$的基$\mathbf{q}_1, \dots, \mathbf{q}_{n-k}$。在第$m$步之前，和$S + \mathrm{span}(\mathbf{q}_1, \dots, \mathbf{q}_{m-1})$与$S' + \mathrm{span}(\mathbf{q}_1, \dots, \mathbf{q}_{m-1})$的维数都是$k + m - 1 < n$。实向量空间不能是两个真子空间的并（@exr:smf-two-subspaces），所以有某个$\mathbf{q}_m$不属于其中任何一个。最后，$Q$与$S$和$S'$都只在$\mathbf{0}$处相交。对于任一与$Q$互补的$P$，同一个坐标图定义域$U_Q$包含$S$和$S'$。

对于$k = 1$和$n + 1$代替$n$，具有$I = \{ i \}$的坐标图是仿射坐标图@eq:smf-affine-chart：经过$\mathbf{x}$且具有$x^i \ne 0$的直线由$\mathbf{x}/x^i$张成。它们在@thm:smf-projective的拓扑下是同胚。@thm:smf-chart-lemma的证明表明，一种拓扑中，覆盖族坐标图的定义域是开集，且这些坐标图是同胚，则就是引理中的拓扑。因此两种拓扑一致，相应的光滑结构也一致。
:::

最小的新例子是$\mathrm{Gr}(2, \mathbb{R}^4)$，即$\mathbb{R}^4$中过$0$的平面，它是$2 \cdot 2 = 4$维流形。$\mathbb{R}^3$中过$0$的平面不给出新内容：平面由它的法线确定，而$\mathrm{Gr}(2, \mathbb{R}^3)$又是$\mathbb{R}P^2$（@exr:smf-gr-dual）。每个格拉斯曼流形都是紧致的（@exr:smf-gr-compact）。

::: check chk:smf-projective
1. 求$\mathbb{R}P^2$的三个仿射坐标图中，过$(2, -4, 2)$的直线的坐标。
2. $\mathbb{R}P^2$中哪些点不在两个图表$U_1$和$U_2$之中？
3. 求$\mathrm{Gr}(2, \mathbb{R}^4)$中由$(1, 1, 0, 1)$和$(0, 1, 1, 0)$张成的平面在坐标图$I = \{ 1, 2 \}$下的矩阵。
:::
