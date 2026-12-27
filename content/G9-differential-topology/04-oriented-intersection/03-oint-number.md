---
title: 这个数
---

现在我们按符号计数点。证明参见第3章，@eq:oint-sum-zero替代了端点的偶数个。

## 定义

::: definition def:oint-intersection-number (有向交数) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$X$是紧定向流形，$N$是流形，二者都没有边界。设$Z \subseteq N$是没有边界且为$N$的闭子集的子流形，具有定向法丛，并设$\dim X + \dim Z = \dim N$。设$f \colon X \to N$连续。选取与$f$同伦且横截于$Z$的光滑映射$g$。$f$与$Z$的**定向相交数**为
$$ I(f, Z) = \sum_{x \in g^{-1}(Z)} \operatorname{sign}(x) \in \mathbb{Z} , $$ {#eq:oint-number}
其中$\operatorname{sign}(x)$是点$x$的前像定向。对于具有$\dim S + \dim Z = \dim N$的紧致定向子流形$S \subseteq N$及其包含映射$i$，我们记为$S \cdot Z = I(i, Z)$。
:::

这样的$g$存在，且$g^{-1}(Z)$是有限集，原因见于@def:mint-intersection-number之后。若它为空集，则和为$0$。模$2$后符号消失，因此$I(f, Z) \equiv I_2(f, Z)$成立。$X$的新定向会改变该数的符号，正常丛的新定向也会改变符号。

什么必须定向？定义需要$X$和$Z$的法丛，不需要$N$的定向。在大多数情况下，$N$和$Z$是定向的。那么法丛具有@def:oint-preimage-orientation的定向，符号是@eq:oint-sign的符号。

::: theorem thm:oint-homotopy (这个数是一个同伦不变量) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$X$、$N$和$Z$如@def:oint-intersection-number所述。

1. 若$g_0, g_1 \colon X \to N$光滑、同伦且与$Z$横截相交，则对$g_0$和$g_1$的和@eq:oint-number相等。
2. 所以$I(f, Z)$是良定义的，同伦连续映射具有相同的数值。
:::

::: proof
@thm:mint-homotopy的证明给出一个光滑映射$H \colon [0, 1] \times X \to N$，满足$H \pitchfork Z$在$g_0$上等于$\{0\} \times X$，且在$g_1$上等于$\{1\} \times X$。集合$W = H^{-1}(Z)$是一个维度为$1$的紧致流形，并由@def:oint-preimage-orientation可知它是定向的。作为定向边界，$\partial([0, 1] \times X) = \{1\} \times X - \{0\} \times X$。因此由@lem:oint-boundary-sign和@eq:oint-sum-zero
$$ 0 = \sum_{x \in (\partial H)^{-1}(Z)} \operatorname{sign}(x) = \sum_{x \in g_1^{-1}(Z)} \operatorname{sign}(x) - \sum_{x \in g_0^{-1}(Z)} \operatorname{sign}(x) . $$
第二部分如同第三章：定义所允许的两个映射$f$是同伦的。
:::

@fig:oint-cancel展示了曲线$W$。从一侧到另一侧的一段弧连接两个同号的点。一段返回原侧的弧连接两个异号的点。因此，点只能成对抵消$+1$，$-1$。

::: figure fig:oint-cancel {fig=g9-oint-cancel width=0.85}
曲线$W = H^{-1}(Z)$在$[0, 1] \times X$中，其中$X$是圆弧，$Z$的余维数为$1$。该曲线的方向使得在点$+1$处指向上的法向量、在点$-1$处指向下的法向量，以及方向$W$构成正则基。下弧上的点$+1$和$-1$相互抵消。
:::

::: theorem thm:oint-boundary (延伸的映射) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$V$为一个带边界的紧致定向流形$X = \partial V$，且具有边界定向。设$N$和$Z$如@def:oint-intersection-number所述。若$f \colon X \to N$可延拓为连续映射$F \colon V \to N$，则$I(f, Z) = 0$。
:::

::: proof
如同证明@thm:mint-boundary一样，$F$同伦于一个光滑的$H \colon V \to N$，具有$H \pitchfork Z$和$\partial H \pitchfork Z$，且$\partial H$同伦于$f$。集合$H^{-1}(Z)$是一个维度为$1$的紧致有向流形。由@lem:oint-boundary-sign和@eq:oint-sum-zero可知，$(\partial H)^{-1}(Z)$上各点的符号之和为$0$。
:::

::: example ex:oint-torus (在环面上的直线曲线)
设$f$是类为$(a, b)$的$T^2 = \mathbb{R}^2/\mathbb{Z}^2$上的一个环，$Z_{(c, d)}$是过$\mathbf{0}$和$(c, d)$且具有此方向的直线的像，如图@ex:mint-torus所示。对于$ad - bc \neq 0$，该直线环与$Z_{(c, d)}$有$|ad - bc|$个交点。在每一个交点处，符号为$\det \begin{pmatrix} a & c \\ b & d \end{pmatrix}$。若$ad - bc = 0$，则该环的平移会避开$Z_{(c, d)}$。所以
$$ I(f, Z_{(c, d)}) = ad - bc . $$ {#eq:oint-torus}
兰兰的@fig:oint-opening(b)的类型是$(1, 0)$，子午线的类型是$(0, 1)$。数值是$1$，我们已计数完毕。
:::

## 两张地图与因子的交换

我们常常希望交换相遇的两个对象。规则需要对子空间添加一条线：$B \oplus A = (-1)^{ab} A \oplus B$。对于同伦类的映射，我们转而采用对角线，如第三章所述。对角线$\Delta \subset N \times N$的定向由$N$通过$z \mapsto (z, z)$给出。

::: proposition prop:oint-symmetry (两张地图，以及交换) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$X$和$Y$为紧致的，$N$为一个带定向且无边界的流形，具有$\dim X = p$、$\dim Y = q$和$p + q = \dim N = n$。对于连续映射$f \colon X \to N$和$g \colon Y \to N$，令
$$ I(f, g) = (-1)^{q} \, I(f \times g, \Delta) . $$ {#eq:oint-two-maps}

1. 这个数值仅依赖于$f$和$g$的同伦类。如果$f$和$g$是光滑的且$f \times g \pitchfork \Delta$成立，则它是所有满足$(x, y)$与$f(x) = g(y) = z$的配对的符号$df_x(T_xX) \oplus dg_y(T_yY)$在$T_zN$中的和。
2. $I(g, f) = (-1)^{pq} I(f, g)$.
3. 如果$g$是紧致定向子流形$Z$的包含关系，则$I(f, g) = I(f, Z)$。因此，对于维度为$p$和$q$的紧致定向子流形，有$Z \cdot S = (-1)^{pq} S \cdot Z$。
4. 如果$S$是奇数维$p$和$n = 2p$的有向紧致子流形，则$S \cdot S = 0$。
:::

::: proof
1. 第一个命题是@thm:oint-homotopy。设$A$和$B$分别为$df_x$和$dg_y$在正基下的矩阵。由@eq:oint-sign可知，$(x, y)$在$I(f \times g, \Delta)$中的符号等于由列$(A, \mathbf{0})$、$(\mathbf{0}, B)$和$(I, I)$构成的矩阵的行列式符号。将下部的$n$行从上部各行中减去：
$$ \det \begin{pmatrix} A & 0 & I \\ 0 & B & I \end{pmatrix} = \det \begin{pmatrix} A & -B & 0 \\ 0 & B & I \end{pmatrix} = \det \begin{pmatrix} A & -B \end{pmatrix} = (-1)^q \det \begin{pmatrix} A & B \end{pmatrix} . $$ {#eq:oint-diagonal-det}
定义中的因子$(-1)^q$消去了这个符号。

2. 兰兰在$\tau(u, v) = (v, u)$上，本在$N \times N$上，小金在$\sigma(x, y) = (y, x)$上，且在$X \times Y$上。则$\tau \circ (f \times g) = (g \times f) \circ \sigma$成立。映射$\tau$在$\Delta$上是恒等映射，它将$N \times N$的定向乘以$(-1)^{n^2} = (-1)^n$。因此，它将$\Delta$的法向丛的定向乘以$(-1)^n$，且$I(\tau \circ (f \times g), \Delta) = (-1)^n I(f \times g, \Delta)$成立。映射$\sigma$将定向乘以$(-1)^{pq}$，所以$I((g \times f) \circ \sigma, \Delta) = (-1)^{pq} I(g \times f, \Delta)$成立。共同
$$ I(g, f) = (-1)^p I(g \times f, \Delta) = (-1)^{p + pq + n} I(f \times g, \Delta) = (-1)^{p + q + n + pq} I(f, g) , $$
$p + q + n = 2n$是偶数。

3. 使$f$与$Z$正交。由@prop:mint-symmetry的证明可知$f \times g$与$\Delta$正交，且点$(x, z)$对应于$f^{-1}(Z)$的点。由第1部分及@eq:oint-sign可知符号也一致。第二个结论是两个包含关系的第2部分。

4. 由第2部分可知，数$S \cdot S = I(i, i)$等于$(-1)^{p^2} S \cdot S = - S \cdot S$。
:::

数字$S \cdot S$是$S$的自交数。要计算它，需将一个$S$的副本移动，使其与另一个副本横截相交。第4部分需要所有前提假设。一个闭合曲线在定向曲面上具有$C \cdot C = 0$。莫比乌斯带的核心的自交数为$1$模$2$，由@prop:mint-one-sided得出，而该整数在此处未定义。在维度$4$中，一个曲面的自交数可以是任意整数。

::: example ex:oint-projective-plane (复射影平面中的直线与二次曲线)
复向量空间具有天然的定向：对于一个基$v_1, \dots, v_m$在$\mathbb{C}$上的基$v_1, iv_1, \dots, v_m, iv_m$是正的。一个复基变换$A$具有实行列式$|\det A|^2 > 0$，因此该行列式与基无关。若$A \oplus B$是若干复子空间的和，则这些定向相互匹配。所以，*维度互补的相交复子流形在每一点处以符号$+1$相交*。

在$\mathbb{C}P^2$中，设$L$为直线$y = 0$，$L'$为直线$x = 0$，坐标为$[x, y, z]$。它们只在$[0, 0, 1]$处相交，且在该处横截相交。群$\mathrm{GL}(3, \mathbb{C})$是路径连通的，因此$L$的包含映射同伦于像为$L'$的映射。因此$L \cdot L = L \cdot L' = 1$。设$C$为二次曲线$xz = y^2$。它是一条光滑曲线：在$z \neq 0$附近是$x = y^2$的图像，其中$z = 1$；在$x \neq 0$附近是$z = y^2$的图像。它与$L$交于$[1, 0, 0]$和$[0, 0, 1]$。交点处的切线是直线$z = 0$和$x = 0$，它们都不是$L$。因此$C \cdot L = 2$。
:::

## 次数作为交点数

设$X$是紧致、定向且无边界的，$N$是连通定向的，且$\dim X = \dim N = n$。对带符号$+1$的$y \in N$，有数$I(f, \{y\})$。若$f$是光滑的且$y$是它的正则值，则它是满足$f(x) = y$的点$x$上$\det df_x$的符号之和。由@prop:oint-symmetry的第3部分，对从一点到$y$的映射$c_y$，它等于$I(f, c_y)$。$N$中从$y$到$y'$的道路是$c_y$到$c_{y'}$的同伦，因此这个数与$y$无关。我们称它为次数$\deg f$。下一个引理说明，它就是我们从 G4 和 G5 中熟知的次数。

::: lemma lem:oint-degree-homology (次数的三种定义) {lean="none: Mathlib has no degree of maps between manifolds"}
设$M$和$N$是$n \geq 1$维的紧致、连通、定向且无边界的流形，设$f \colon M \to N$连续。

1. 若$f$光滑，则$\deg f$为@def:drc-degree的次数，因此对$N$上的所有$n$-形式$\omega$有$\int_M f^* \omega = \deg f \int_N \omega$。
2. 在$H_n(N)$中我们有$f_*[M] = \deg f \cdot [N]$，对于方向类而言。
:::

::: proof
1. 由@thm:pou-sard可知，$y$是一个正则值。由@prop:drc-degree-count可知，G4的度数是$\det df_x$在$f^{-1}(y)$上的符号之和，且该和为$I(f, \{y\})$。

2. 两边都只依赖于$f$的同伦类，因此可设$f$光滑，且有正则值$y$和$f^{-1}(y) = \{x_1, \dots, x_r\}$。选取互不相交的开球$B_i$，分别围绕各$x_i$，使得$f$将每个开球微分同胚地映到开集上。如同球面情形下@lem:cell-local-sum的证明，$H_n(M, M \setminus f^{-1}(y))$是诸群$H_n(M \mid x_i)$的直和，且$[M]$映到局部定向之和$\mu_{x_i}$，这些局部定向由正坐标卡给出。在坐标卡中，由$f(t\mathbf{x})/t$，$f$在$x_i$附近同伦于线性映射$df_{x_i}$，途中不出现其他零点。线性同构$A$在$H_n(\mathbb{R}^n \mid \mathbf{0})$上的作用由$\det A$的符号给出：群$GL_n(\mathbb{R})$有两个路径连通分支，而反射的作用为$-1$（@thm:cell-degree-properties）。因此$f_*$将$\mu_{x_i}$送到$\operatorname{sign}(\det df_{x_i}) \, \mu_y$。$f_*[M]$映到$H_n(N \mid y) \cong \mathbb{Z}$中的$\deg f \cdot \mu_y$，而$[N]$映到$\mu_y$。由@thm:pdual-fundamental-class，群$H_n(N)$由$[N]$生成，故结论成立。
:::

所以$\deg(g \circ f) = \deg g \cdot \deg f$，且恒等映射的次数为$1$。若$N$连通但不可定向，我们仍可在一点处为$T_yN$取定向并计数。此时该数为$0$。取从$y$到$y$的一条闭路，它反转定向。证明@lem:oint-move-points中的微分同胚$\phi_t$可以沿这条闭路搬运$y$和$T_yN$的定向。映射$f$与$\phi_1 \circ f$同伦，故它们在$y$处的计数相同。但$\phi_1 \circ f$的符号与$f$相反，所以该计数等于自身的相反数。对于投影$S^2 \to \mathbb{R}P^2$，一点的两个原像是对径点，符号相反，因为$S^2$的对径映射的次数为$-1$。

## 映射到方向的次数

本章余下部分需要映射到$\mathbb{R}^{n+1}$的方向的次数。$n = 0$的情形也允许。球面$S^0 = \{1, -1\}$不连通。我们定义从有限个带符号点到$S^0$的映射的次数为：映到$1$的那些点的符号之和。

::: lemma lem:oint-direction (边界上的次数) {lean="none: Mathlib has no degree of maps between manifolds"}
设$W$是$n + 1 \geq 1$维的紧定向带边流形。设$F \colon W \to \mathbb{R}^{n+1}$连续，在$\partial W$上无零点，且有有限个零点$p_1, \dots, p_r$。设$B_1, \dots, B_r$是位于坐标卡中互不相交的闭球，满足$p_i$在$B_i$内，$B_i$在$W \setminus \partial W$内。设$u = F/|F|$。

1. $\deg \bigl( u|_{\partial W} \bigr) = \sum_i \deg \bigl( u|_{\partial B_i} \bigr)$，其中$\partial W$和$\partial B_i$按边界定向。
2. 若$F$在$p_i$附近光滑，且$dF_{p_i}$可逆，则$\deg(u|_{\partial B_i})$是$\det dF_{p_i}$在$T_{p_i}W$的一个正基中的符号。
:::

::: proof
1. 把各球内部从$W$中删去。余下的$W'$是紧致定向流形，其定向边界为$\partial W - \partial B_1 - \dots - \partial B_r$。映射$u$定义在$W'$上。对$S^n$中的$Z = \{y\}$应用@thm:oint-boundary，$u|_{\partial W'}$与$y$的个数为$0$。当$n = 0$时，取$y = 1$。

2. 由关于流形$B_i$的第 1 部分，我们可以在正坐标卡中取$p_i = \mathbf{0}$附近的一个小圆球。令$A = dF_{\mathbf{0}}$，并令$c > 0$为$|A\mathbf{v}|$在$|\mathbf{v}| = 1$时的最小值。对小的$\mathbf{x} \neq \mathbf{0}$，有$|F(\mathbf{x}) - A\mathbf{x}| < c|\mathbf{x}|$，所以对$t \in [0, 1]$，$(1 - t) F(\mathbf{x}) + tA\mathbf{x}$不为$\mathbf{0}$。因此$u$在小球面上同伦于$A\mathbf{x}/|A\mathbf{x}|$。行列式为正的矩阵群是路径连通的。因此，若$\det A > 0$，可把$A$换为$I$；若$\det A < 0$，则换为对角矩阵$R$，其对角元为$-1, 1, \dots, 1$。$S^n$的恒等映射的次数为$1$，而$R$的次数为$-1$：在点$\mathbf{e}_{n+1}$上（当$n = 0$时为$1$）只有一个原像，其符号为$-1$。
:::

::: check chk:oint-number
1. 一个映射$f \colon S^2 \to S^2$有一个正则值，且有三个原像。可能的度数是多少？
2. 在$4$维定向流形中，两个定向曲面$S$和$T$横截相交。$S \cdot T$与$T \cdot S$有何关系？若是在定向曲面中两条曲线呢？
3. 设$W$是带两个洞的圆盘，$u \colon \partial W \to S^1$在外圆上的次数为$2$。两个内圆也按逆时针方向，次数分别为$5$和$d$。对哪些$d$，$u$能延拓到$W$？
:::
