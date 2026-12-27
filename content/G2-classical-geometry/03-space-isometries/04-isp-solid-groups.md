---
title: 立体图形的群
---

一个立方体有$24$种方式放回它的盒子中。本节我们找出把每个柏拉图立体映到自身的旋转，数出它们的个数，并确定这些旋转构成的群。它们是交错群$A_4$、对称群$S_4$，以及A3的交错群$A_5$。

设$P$是凸多面体。它的对称群$\operatorname{Sym}(P)$是所有满足$g(P) = P$的等距变换$g$构成的群（见@def:grp-symmetry）。它的旋转群$\operatorname{Rot}(P)$是由保向等距变换构成的子群。对称变换把顶点映到顶点，因为顶点是$P$中不在$P$中另外两个点之间的点。所以它固定顶点的重心。对于@thm:isp-five-solids的模型，这个重心是$0$，因此每个对称变换都是$O(3)$中的矩阵，每个旋转都是$SO(3)$中的矩阵。

::: lemma lem:isp-conjugate (共轭旋转) {lean="none: this library has not stated it yet"}
如果$g$在$SO(3)$中，则$g R_{\mathbf{u}, \theta} g^{-1} = R_{g\mathbf{u}, \theta}$。
:::

::: proof
映射$g$把基$\mathbf{v}, \mathbf{w}, \mathbf{u}$送到正交归一基$g\mathbf{v}, g\mathbf{w}, g\mathbf{u}$。因为$\det g = 1$，所以$g\mathbf{v} \times g\mathbf{w} = g\mathbf{u}$。$g R_{\mathbf{u}, \theta} g^{-1}$在新基下的矩阵就是$R_{\mathbf{u}, \theta}$在旧基下的矩阵。
:::

所以共轭的旋转有相同的旋转角。一个旋转的共轭，是绕其轴线的像、按相同角度旋转得到的旋转。

## 用有向边计数

$P$的有向边是选定了起点的一条边。有$E$条边的多面体有$2E$条有向边，$P$的旋转把有向边映到有向边。

::: proposition prop:isp-order (旋转群的阶数) {lean="none: the statement uses the edges of a convex polyhedron, which this library has not defined yet"}
设$P$是凸多面体，有$E$条边，且$0$在它的内部。如果$P$的一个旋转群$G$能把每条有向边移到任何另一条有向边，那么$G = \operatorname{Rot}(P)$且$|G| = 2E$。
:::

::: proof
设$g$在$\operatorname{Rot}(P)$中固定从$v$到$w$的有向边。则$g$固定$v$和$w$。过$v$和$w$的直线不经过内部点$0$，所以$v$和$w$线性无关。由@thm:isp-euler，非恒等旋转$g \ne I$只能固定其轴上的向量，所以$g = I$。因此$\operatorname{Rot}(P)$中有向边的稳定子是平凡的。由@thm:act-orbit-stabilizer，每个轨道有$|\operatorname{Rot}(P)|$个元素。$G$作用下的轨道包含全部$2E$条有向边，所以$2E \le |G| \le |\operatorname{Rot}(P)| = 2E$。
:::

$P$的一个旋转群$G$具有下面两个性质时，能把每条有向边移到任何另一条有向边。第一，它把每个顶点移到任何另一个顶点。第二，对于有$q$条边的顶点$v$，它有一个绕经过$v$的轴的旋转，把$v$处的$q$条边循环移动。要把有向边$(v, w)$移到$(v', w')$，先把$v$移到$v'$，再绕$v'$旋转，直到$w$的像become$w'$。

::: proposition prop:isp-dual-group (一个立体图形及其对偶) {lean="none: the statement uses regular polyhedra, which this library has not defined yet"}
设$P$是正多面体，中心为$0$，对偶为$P^*$。$P$的旋转也是$P^*$的旋转。如果$P$的一个旋转群$G$能把$P$的每条有向边移到任何另一条有向边，那么$G$对$P^*$也能做到这一点，从而$\operatorname{Rot}(P) = \operatorname{Rot}(P^*)$。
:::

::: proof
$P$的一个旋转$g$把面映到面，并保持长度，所以它把面的中心映到像面的中心。它置换$P^*$的顶点，所以$g(P^*) = P^*$。$P^*$的一条边连接着$P$的边$e$所选的$P$两个面的中心。从外面沿着$P$的有向边$(v, w)$看$P$，设$f$是左边这个面。映射$(v, w) \mapsto$（$P^*$垂直于$e$的边，从$f$的中心出发）是从$P$的有向边到$P^*$的有向边的双射。旋转保持左右关系，所以这个双射与$G$可交换，从而$G$能把$P^*$的每条有向边移到任何另一条有向边。现在由@prop:isp-order得到$\operatorname{Rot}(P) = G = \operatorname{Rot}(P^*)$。
:::

## 四面体群

::: theorem thm:isp-tetrahedral (四面体的旋转) {lean="none: the statement uses the rotation group of a polyhedron, which this library has not defined yet"}
四面体的旋转群有$12$个元素，与$A_4$同构。它是**四面体群**$\mathcal{T}$。
:::

::: proof
设$v_1 = (1, 1, 1)$，$v_2 = (1, -1, -1)$，$v_3 = (-1, 1, -1)$，$v_4 = (-1, -1, 1)$。由@ex:isp-cyclic给出的循环矩阵$C$固定$v_1$，把$v_2 \mapsto v_3 \mapsto v_4 \mapsto v_2$，所以它把$v_1$处的三条边循环移动。半转$\operatorname{diag}(1, -1, -1)$、$\operatorname{diag}(-1, 1, -1)$和$\operatorname{diag}(-1, -1, 1)$把$v_1$分别映到$v_2$、$v_3$和$v_4$，并把四个顶点的集合映到自身。根据@prop:isp-order后面的说明，这些旋转生成的群$\mathcal{T}$能把每条有向边移到任何另一条有向边，所以$|\mathcal{T}| = 2 \cdot 6 = 12$，并且$\mathcal{T}$就是整个旋转群。

群$\mathcal{T}$作用在四个顶点上。固定全部四个顶点的旋转固定三个线性无关的向量，所以它是$I$。因此这个作用给出单同态$\mathcal{T} \to S_4$，它的像是$12$阶子群。由@lem:cls-s4-twelve，这个像是$A_4$。
:::

@fig:isp-tetrahedron-axes画出了这些轴。$12$个旋转是：恒等变换，绕四条经过一个顶点及其对面中心的直线旋转$\pm 2\pi/3$的旋转，以及三个半转。半转的轴是经过对边中点的直线。也就是$1 + 8 + 3 = 12$。在$A_4$中，它们是恒等置换、八个$3$-循环和三个两个不相交对换的乘积。

::: figure fig:isp-tetrahedron-axes {fig=g2-isp-tetrahedron-axes width=0.9}
四面体群的轴。（a）经过一个顶点及其对面中心的轴，绕它旋转$\pm 2\pi/3$能把四面体映到自身。（b）经过两条对边中点的轴，对应一个半转。四面体有四个第一类轴和三个第二类轴。
:::

## 八面体群

::: theorem thm:isp-octahedral (立方体的旋转) {lean="none: the statement uses the rotation group of a polyhedron, which this library has not defined yet"}
立方体的旋转群有$24$个元素，且同构于$S_4$。它也是八面体的旋转群。它是**八面体群**$\mathcal{O}$。
:::

::: proof
绕三个坐标轴旋转$\pi/2$的旋转把立方体$(\pm 1, \pm 1, \pm 1)$映到自身，并把每个顶点移到任何另一个顶点。矩阵$C$固定$(1, 1, 1)$，并把该处的三条边循环移动。所以由@prop:isp-order，旋转群的阶是$2 \cdot 12 = 24$；由@prop:isp-dual-group，它也是八面体的旋转群。

立方体有四条对角线，即上一证明中经过$0$和$v_1$、$v_2$、$v_3$、$v_4$的直线。立方体的旋转置换这些对角线，由此得到同态$\mathcal{O} \to S_4$。设$g$在其核中。则$g v_i = \varepsilon_i v_i$，其中$\varepsilon_i = \pm 1$。由$v_1 + v_2 + v_3 + v_4 = 0$，得到$v_4 = -(v_1 + v_2 + v_3)$。对$g$作用：
$$-\varepsilon_4 (v_1 + v_2 + v_3) = \varepsilon_4 v_4 = g v_4 = -(\varepsilon_1 v_1 + \varepsilon_2 v_2 + \varepsilon_3 v_3).$$
向量$v_1, v_2, v_3$线性无关，所以四个符号都相同，即$g = \pm I$。由$\det(-I) = -1$，得到$g = I$。这个同态是单射，又$|\mathcal{O}| = 24 = |S_4|$，所以它是同构。
:::

$24$个旋转是：恒等变换；绕三条经过对面中心的直线分别旋转$\pi/2$、$\pi$或$3\pi/2$的$9$个旋转。其余的是绕四条对角线的$8$个旋转，旋转角为$\pm 2\pi/3$；以及绕对边中点连线的$6$个半转。@fig:isp-cube-diagonals说明四分之一转如何移动对角线。在$S_4$中，四分之一转是一个$4$-循环。

::: figure fig:isp-cube-diagonals {fig=g2-isp-cube-diagonals width=0.9}
立方体的四条对角线，经过$v_i$的对角线标为$i$。（a）立方体。（b）绕竖直轴旋转四分之一圈后，这些对角线按$4$-循环$(1\,2\,4\,3)$移动。
:::

## 二十面体群

由@thm:isp-five-solids，这个十二面体包含立方体$(\pm 1, \pm 1, \pm 1)$，因为这八个点都在它的顶点中。这个立方体的每条边都是一个五边形面的对角线。@fig:isp-icosahedron-cubes画出了这样得到的五个立方体。

::: theorem thm:isp-icosahedral (二十面体的旋转) {lean="none: the statement uses the rotation group of a polyhedron, which this library has not defined yet"}
二十面体的旋转群有$60$个元素，且同构于$A_5$。它也是十二面体的旋转群。它是**二十面体群**$\mathcal{I}$。
:::

::: proof
矩阵$C$和三个带两个负号的半转$\operatorname{diag}(\pm 1, \pm 1, \pm 1)$把二十面体和十二面体映到自身。它们把二十面体的顶点$a = (0, 1, \varphi)$移到全部十二个顶点上。绕$a$旋转$2\pi/5$的矩阵是
$$R = \frac{1}{2} \begin{pmatrix} \varphi^{-1} & -\varphi & 1 \\ \varphi & 1 & \varphi^{-1} \\ -1 & \varphi^{-1} & \varphi \end{pmatrix},$$
如@prop:isp-trace-angle所示：它的迹是$(\varphi^{-1} + 1 + \varphi)/2 = \varphi = 1 + 2\cos(2\pi/5)$。它将两个立体映射到自身，并将$a$的五个邻点循环置换。由@prop:isp-order可知，二十面体的旋转群$\mathcal{I}$有$2 \cdot 30 = 60$个元素，由@prop:isp-dual-group可知，它也是十二面体的旋转群。

$60$个元素是：恒等变换；绕$6$条经过对顶点的轴旋转的$24$个$5$阶旋转；以及绕$10$条经过对面中心的轴旋转的$20$个$3$阶旋转。其余$15$个是绕经过对边中点的轴的半转。群$\mathcal{I}$能把每个顶点、面和边移到任何另一个顶点、面和边。所以由@lem:isp-conjugate，共轭类的大小是$1$、$12$、$12$、$20$和$15$。旋转角为$\pm 2\pi/5$的旋转构成一个类，旋转角为$\pm 4\pi/5$的旋转构成$12$的另一个类。正规子群$N$是若干个类的并，其中含有$1$，且$|N|$整除$60$。在$1$上加上$12$、$12$、$15$、$20$中的某些数，所得的和能整除$60$的，只有$1$和$60$。所以$\mathcal{I}$是单群。

立方体 $(\pm 1, \pm 1, \pm 1)$ 在 $\mathcal{I}$ 中的稳定子包含 $\mathcal{T}$，它由 $C$ 和半转生成。它是立方体的旋转群 $\mathcal{O}$ 的一个子群。它并非整个 $\mathcal{O}$，因为四分之一转 $(x, y, z) \mapsto (-y, x, z)$ 把十二面体的顶点 $(0, \varphi, \varphi^{-1})$ 移到 $(-\varphi, 0, \varphi^{-1})$，而后者不是顶点。因此稳定子是 $\mathcal{T}$，阶为 $12$，而立方体的轨道有 $60 / 12 = 5$ 个立方体。在它们上的作用给出同态 $\mathcal{I} \to S_5$。其核是正规子群，且不等于 $\mathcal{I}$，因此由于 $\mathcal{I}$ 是单群，它是平凡的。像的阶为 $60$，且在 $S_5$ 中的指数为 $2$，因此它是正规的（@prop:hom-index-two），并由 @cor:alt-normal-sn 可知它是 $A_5$。
:::

证明给出了$A_5$是单群的第二个证明，除了@thm:alt-a5-simple之外。几何学求出班级大小，班级大小则完成其余部分。

::: figure fig:isp-icosahedron-cubes {fig=g2-isp-icosahedron-cubes width=1}
十二面体中的五个立方体。每幅图绘制了十二面体及其一个内接立方体，该立方体的边是五边形面的对角线。十二面体的每个顶点都位于两个立方体上。
:::

::: check chk:isp-solid-groups
1. 有多少个旋转能将正八面体映射到自身？它是哪个群？
2. 兰兰对四面体的旋转固定一个顶点，且不是$I$。它的阶是什么？
3. 为什么二十面体群恰好有 $15$ 次半转？
:::
