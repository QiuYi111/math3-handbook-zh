---
title: 作用与齐性空间
---

群$SO(3)$移动$S^2$的点，并且能把每个点移到每个其他点。固定北极$N = e_3$的旋转是绕$z$轴的旋转，构成$SO(2)$的一个副本。旋转$A$和$B$把$N$移到同一点，当且仅当$A^{-1}B$固定$N$，即$B \in A \, SO(2)$。所以$S^2$的点与$SO(3)$中$SO(2)$的陪集一一对应，如同@thm:erl-homogeneous中那样。本节说明这一对应是光滑的。

::: definition def:lgp-smooth-action (光滑作用)
李群$G$在流形$M$上的**光滑作用**是光滑映射$G \times M \to M$，$(g, x) \mapsto g \cdot x$，且对所有$g, h \in G$和$x \in M$，满足$e \cdot x = x$和$g \cdot (h \cdot x) = (gh) \cdot x$。
:::

::: lean def:lgp-smooth-action
:::

轨道$G \cdot x$和稳定子$G_x$就是底层群作用的轨道和稳定子（@def:act-stabilizer）；若只有一个轨道，则作用是传递的。对每个$g$，映射$\theta_g(x) = g \cdot x$是微分同胚，其逆为$\theta_{g^{-1}}$。一些例子：

1. $\mathrm{GL}_n(\mathbb{R})$通过$A \cdot x = Ax$作用在$\mathbb{R}^n$上，有两个轨道$\{0\}$和$\mathbb{R}^n \setminus \{0\}$。其子群$SO(n)$作用在每个球面$\lVert x \rVert = r$上。
2. 仿射群通过$(a, b) \cdot x = ax + b$作用在$\mathbb{R}$上。$0$的稳定子是子群$b = 0$，它是$\mathbb{R}_{>0}$的一个副本。
3. 同一个群通过$(a, b) \cdot z = az + b$作用在上半平面$\{ z \in \mathbb{C} : \operatorname{Im} z > 0 \}$上。每个$z = x + iy$都恰好是某一个群元素的$(y, x) \cdot i$，所以作用是传递的，稳定子都是平凡的，轨道映射$(a, b) \mapsto (a, b) \cdot i$把该群与上半平面等同。
4. 一个李群通过左平移作用在自身上，也通过共轭$C_g$作用在自身上。
5. $S^1$通过$\lambda \cdot (z_1, z_2) = (\lambda z_1, \lambda z_2)$作用在$S^3 \subset \mathbb{C}^2$上。轨道是@prop:sie-hopf-map中霍普夫映射的圆，所有稳定子都是平凡的。

::: proposition prop:lgp-sphere-quotient (球面作为商空间) {lean="none: this library has not stated it yet"}
映射$\pi \colon SO(3) \to S^2$，$\pi(A) = A e_3$，是满射浸入，过$A$的纤维是陪集$A \, SO(2)$，其中$SO(2)$是绕$z$轴的旋转群。
:::

::: proof
映射$\pi$是线性映射的限制，所以是光滑的。每个单位向量$u$都是某个$A \in SO(3)$的第三列：把$u$补成标准正交基$(v, w, u)$，若行列式为$-1$，就交换$v$和$w$。所以$\pi$是满射。由@prop:lgp-exp-local，$d\pi_I(\hat{\mathbf{w}}) = \hat{\mathbf{w}} e_3 = \mathbf{w} \times e_3$，而$\mathbf{w}$遍历$\mathbb{R}^3$时，这些向量填满平面$e_3^{\perp} = T_{e_3} S^2$。所以$d\pi_I$是满射。对$B \in SO(3)$，$\pi \circ L_B = B \circ \pi$，其中$B$作为微分同胚作用在$S^2$上。在$I$处求导：$d\pi_B \circ d(L_B)_I = B \circ d\pi_I$，它是满射，所以$d\pi_B$是满射。最后，$\pi(A) = \pi(B)$意味着$A^{-1} B e_3 = e_3$，即$A^{-1}B \in SO(2)$（@lem:smf-axis）。
:::

$\pi$的纤维是圆，$S^2$中每点一个。旋转$A$是一个正标准正交标架$(Ae_1, Ae_2, Ae_3)$，$\pi$把标架送到它的第三个向量。过$u$的纤维是$u$处相差绕$u$转动的标架圆（@fig:lgp-sphere-quotient）。同一映射把$SO(3)$等同于$S^2$的单位切丛。事实上，$Ae_1$是$S^2$在$Ae_3$处的单位切向量，于是$Ae_2 = Ae_3 \times Ae_1$就确定了。

::: figure fig:lgp-sphere-quotient {fig=g4-lgp-sphere-quotient width=1.0}
从$SO(3)$到$S^2$的满射浸入$\pi(A) = Ae_3$，其中旋转画成标架$(Ae_1, Ae_2, Ae_3)$。（a）四个点上的标架：每个标架放在点$Ae_3$，即它的像。（b）一个点$u$上的纤维，它是陪集$A \, SO(2)$中的六个标架，彼此只差绕$u$的转动。
:::

该模式对每一个传递作用都成立。

::: definition def:lgp-homogeneous-space (光滑齐性空间)
李群$G$的**光滑齐性空间**是流形$M$，带有$G$在其上传递的光滑作用。它就是@def:erl-homogeneous-space意义下的齐性空间，再加上光滑性。
:::

::: lean def:lgp-homogeneous-space
:::

::: theorem thm:lgp-homogeneous (齐性空间是商空间) {lean="none: the proof needs the closed subgroup theorem, which Mathlib does not have"}
设$G$光滑且传递地作用在$M$上，设$x \in M$，并设$H = G_x$。

1. $H$是$G$的一个闭子群，因此是一个李群。
2. 轨道映射$\pi_x \colon G \to M$，$\pi_x(g) = g \cdot x$，是满射浸入，其纤维是陪集$gH$。所以$\dim M = \dim G - \dim H$。
3. 一个函数$f$在$M$上是光滑的，当且仅当$f \circ \pi_x$在$G$上是光滑的。
:::

我们给出一个概要。第一部分成立，因为$H = \pi_x^{-1}(x)$是闭的，闭子群定理适用，其版本适用于任意李群。对第二部分，纤维是@thm:erl-homogeneous的陪集。关系$\pi_x \circ L_g = \theta_g \circ \pi_x$表明，如同在@prop:lgp-sphere-quotient的证明中，$d\pi_x$在每一点的秩都是$r$。若$r < \dim M$，则秩定理（@thm:sie-rank-theorem）表明$\pi_x$把每个小开集映到零测集。由于$G$是这类集合的可数并，其像将是零测集，于是$\pi_x$不会是满射。细节见@lee2013。第三部分由第二部分通过@cor:sie-characteristic推出。所以$M$是@thm:erl-homogeneous的集合$G/H$，其光滑结构使$G \to G/H$成为满射浸入。

该定理将本卷中的许多流形从群出发重建。

1. $S^n = SO(n+1)/SO(n)$，由@prop:lgp-sphere-quotient的论证，把$e_3$换成$e_{n+1}$。维数相符：$\frac{(n+1)n}{2} - \frac{n(n-1)}{2} = n$。
2. $\mathbb{R}P^n = SO(n+1)/H$，其中$SO(n+1)$作用在过$0$的直线上，$H$是$e_{n+1}$所在直线的稳定子。$H$中的矩阵形如$\operatorname{diag}(B, \pm 1)$，其中$\det B = \pm 1$，所以$B \mapsto \operatorname{diag}(B, \det B)$是$O(n) \cong H$的同构。
3. @def:smf-grassmannian的格拉斯曼流形$G(k, n)$是$O(n) / \big( O(k) \times O(n - k) \big)$，其中$O(n)$作用在$\mathbb{R}^n$中的$k$维平面上，由$e_1, \dots, e_k$张成的平面的稳定子是分块对角群。维数是$\frac{n(n-1)}{2} - \frac{k(k-1)}{2} - \frac{(n-k)(n-k-1)}{2} = k(n - k)$，如同@prop:smf-grassmannian-dimension中那样。
4. @def:hyb-hyperboloid的双曲平面$\mathbf{H}^2$是$O^+(2, 1) / O(2)$。由@lem:hyb-transitive，群$O^+(2, 1)$在上半叶上传递作用，$e_3$的稳定子是由$\operatorname{diag}(Q, 1)$给出的矩阵群，其中$Q \in O(2)$（@fig:lgp-hyperboloid）。

::: figure fig:lgp-hyperboloid {fig=g4-lgp-hyperboloid width=1.0}
双曲平面作为齐性空间。（a）$x^2 + y^2 - z^2 = -1$的上半叶。$e_3$的稳定子$O(2)$沿水平圆移动点，而$xz$平面中的推促$B_r$使$e_3$沿双曲线移动。先推促再旋转可以到达每一点。（b）仿射群作用在上半平面上：子群$b = 0$把$i$沿虚轴向上移动，子群$a = 1$沿水平线移动点。网格显示$i$在$(a, b)$作用下的像。
:::

上半平面也是$\mathbf{H}^2$的模型（@thm:pdh-half-plane-isometries）。例3说明仿射群在它上面可迁地作用，且稳定子平凡。映射$z \mapsto az + b$在$a > 0$时是半平面的等距变换，因此仿射群是一个$2$维的等距变换群，它对$\mathbf{H}^2$的作用就像群对自身的作用一样。

## 作用的场

一个光滑作用将每个$v \in \mathfrak{g}$转化为在$M$上的向量场，即$v$的**无穷小生成元**：
$$ V_v(x) = \frac{d}{dt} \Big|_{t = 0} \exp(tv) \cdot x . $$ {#eq:lgp-generator}
由@thm:lgp-exponential，其流动为$\theta_t(x) = \exp(tv) \cdot x$。对于$SO(3)$在$\mathbb{R}^3$上的作用、以$v = \hat{\mathbf{a}}$作用，@prop:lgp-rodrigues给出$V_v(\mathbf{x}) = \hat{\mathbf{a}} \mathbf{x} = \mathbf{a} \times \mathbf{x}$，即第五章的旋转场$V_{\mathbf{a}}$。

现在可以解释@sec:lgp-lie-algebra的符号了。设矩阵群按$A \cdot x = Ax$作用于$\mathbb{R}^n$，所以$V_A(x) = Ax$。取@prop:vff-bracket-coordinates中的$[X, Y] = DY \, X - DX \, Y$，
$$ [V_A, V_B](x) = BAx - ABx = -[A, B] x = -V_{[A, B]}(x) . $$
所以$A \mapsto V_A$反转了括号，而$[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$正是$SO(3)$的这条规律。原因在于：流动$\exp(tA) \cdot x$是左乘，而左不变场的流动$g \exp(tA)$是右乘（@thm:lgp-exponential）。左作用的无穷小生成元，是把右不变场搬到$M$上得到的；而右不变场的括号与左不变场的相反。事实上，反演$\iota$满足$d\iota_e = -\mathrm{id}$，它把每个左不变场$v^L$送到右不变场$-v^R$，所以$[v^R, w^R] = -[v, w]^R$（@exr:lgp-right-invariant）。有些书为了避开这个符号，改用右不变场来定义$\mathfrak{g}$的括号。

::: check chk:lgp-actions
1. 求$SO(2)$在$\mathbb{R}^2$上的旋转作用的轨道与稳定子。哪些轨道是形式为$SO(2)/H$的齐性空间？
2. 证明$SL(2, \mathbb{R})$通过$z \mapsto \frac{az + b}{cz + d}$作用于上半平面，且$i$的稳定子是$SO(2)$。$\dim SL(2, \mathbb{R}) - \dim SO(2)$是什么？
3. 计算仿射群按$x \mapsto ax + b$作用于$\mathbb{R}$时的无穷小生成元，其中$v_1 = \partial/\partial a$和$v_2 = \partial/\partial b$在$(1, 0)$处，并计算它们的括号。
:::
