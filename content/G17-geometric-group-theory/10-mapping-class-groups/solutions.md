---
title: 答案与解法
---

## 自我检测

::: answer chk:mcgs-opening
1. 我们有$T^{-1}(\theta, t) = (\theta - t, t)$。从外圈走向内圈时，$t$从$1$降到$0$，所以角度增大。朝中心走、且朝着角度增大的方向走的人会右转。所以$T^{-1}$无论从哪一侧来，都会右转。
2. 线段上的角从$\theta$增大到$\theta + 3$。所以这个整数是$3$。
:::

::: answer chk:mcgs-curves
1. 这里 $\binom pq = \binom32$。用 $a = \binom10$ 可得 $|3 \cdot 0 - 2 \cdot 1| = 2$ 个交叉点，用 $b = \binom01$ 可得 $|3 \cdot 1 - 2 \cdot 0| = 3$。
2. 一条曲线将球面分成两个圆盘。其中一个圆盘至多包含三个标记点中的一个。
:::

::: answer chk:mcgs-definition
1. 地图$-1$反转每条曲线的方向。它对$H_1(\mathbb{T})$的作用是$-1$，而恒等变换的作用是$1$。对无方向的曲线而言，该作用无法分辨差异。
2. 两种类型。两部分的亏格分别是$1$和$3$，或$2$和$2$。根据@prop:mcgs-change的第3部分，亏格决定了类型。亏格为$0$的部分会是一个圆盘。
:::

::: answer chk:mcgs-twists
1. $T_a^3(b) = 3a + b$和$T_a^{-1}(b) = b - a$。由@eq:mcgs-algebraic，它们与$b$分别至少相交$3$次和1次。公式给出$|3| \cdot 1^2 = 3$和$|-1| \cdot 1^2 = 1$。
2. $i(T_a^2(b), b) = 2 \cdot 3^2 = 18$.
:::

::: answer chk:mcgs-generators
1. @thm:mcgs-birman需要负的欧拉示性数，且$2 - 2g - n = 0$适用于$(1, 0)$。这并无损失，因为@thm:mcgs-torus可直接给出$(1, 1)$的群。
2. 两条曲线两次相交，且符号相同。在两次相交之间，$b$向右移动了$1$，并上升了$\frac12$。一段弧$a$闭合了这一部分，方向向上或向下。因此，$c$的斜率为$\frac11$或$\frac01$。在这两种情况下，它分别与$a$和$b$各相交一次。
:::

::: answer chk:mcgs-lantern
1. 设$L$位于$S_2$中。剩余部分的欧拉示性数为$-2 - (-2) = 0$。如果所有$d_j$都非平凡，则剩余部分中没有圆盘，因此它由两个环带组成。每个环带连接$L$中的两个圆。如果其中一个连接$d_2$和$d_3$，那么曲线$y$把$S_2$分开。同样地，在另外两种情形下，$z$或$x$会把相应曲面分开。所以这七个扭转不全共轭。
2. 指数为$2$的子群是正规子群。商群的阶为$2$，所以是阿贝尔群，且到它的映射非平凡。这与@thm:mcgs-perfect矛盾。
:::

::: answer chk:mcgs-homology
1. 设$c = b_1 - b_2$为$c_1$的类。则$a_1 \cdot c = -1$、$a_2 \cdot c = 1$和$b_1 \cdot c = b_2 \cdot c = 0$。所以$a_1 \mapsto a_1 - b_1 + b_2$和$a_2 \mapsto a_2 + b_1 - b_2$，而在基$a_1, b_1, a_2, b_2$中，矩阵是
$$ \begin{pmatrix} 1 & 0 & 0 & 0 \\ -1 & 1 & 1 & 0 \\ 0 & 0 & 1 & 0 \\ 1 & 0 & -1 & 1 \end{pmatrix} . $$
2. 公式@eq:mcgs-transvection只包含曲线的类。由@cor:mcgs-twist-facts，两扭动相等当且仅当$a$和$b$同伦。
:::

::: answer chk:mcgs-graphs
1. 有六个顶点。三个点中每两个之间由一类弧连接，这给出$3$个。每个点上有一类环，它把另外两点分开，这又给出$3$个。
2. 设$\pi$为交叉点。每种选择对应一条路径$(a, c, b)$，包含一个独角兽弧$c = [\alpha, \pi]_a \cup [\pi, \beta]_b$。因此，四种选择给出了从$a$的一端到$\pi$，再至$b$一端的四种路径方式。
:::

::: answer chk:mcgs-classification
1. 迹是$6 > 2$，所以该类是伪阿诺索夫类。拉伸因子是$\frac12(6 + \sqrt{32}) = 3 + 2\sqrt2 = 5.828$。
2. 它是可约的，因为它保持$a$和$b$。若$a$和$b$不同伦，它就不是周期的：正如@prop:mcgs-not-hyperbolic的证明中那样，此时$T_a^kT_b^k = 1$只在$k = 0$时成立。若它们同伦，该类是$T_a^2$，也具有无限阶。
:::

## 练习题

::: solution exr:mcgs-slopes
根据@prop:mcgs-torus-curves，这些数是$|1 \cdot 4 - 2 \cdot 3| = 2$、$|2 \cdot 3 - 5 \cdot (-1)| = 11$和$|5 \cdot 5 - 8 \cdot 3| = 1$。
:::

::: solution exr:mcgs-diagonal-twist
该类是$c = a + b$。由$a \cdot b = -1$和$b \cdot a = 1$可得$a \cdot c = -1$和$b \cdot c = 1$。所以@eq:mcgs-transvection给出$T_c(a) = a - c = -b$和$T_c(b) = b + c = a + 2b$。矩阵的列就是这些像：
$$ T_c = \begin{pmatrix} 0 & 1 \\ -1 & 2 \end{pmatrix} . $$
换一种方式，由@eq:mcgs-conjugation可得$T_c = T_aT_bT_a^{-1}$，并且
$$ \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -1 & 2 \end{pmatrix} . $$
:::

::: solution exr:mcgs-finite-order
迹是 $1$、$3$ 和 $-2$。由 @prop:mcgs-torus-classes可知，第一个矩阵的阶为 $6$。第二个矩阵的阶为无穷，因为 $|t| > 2$。第三个矩阵是 $-T_a^{-1}$。它不是 $\pm 1$，所以它的阶也是无穷。
:::

::: solution exr:mcgs-regions
交叉点以及它们之间的弧构成$S_2$上的一个图。它有$n$个顶点和$2n$条边，因为每个顶点处汇集了四条边的端点。各区域都是圆盘，所以$n - 2n + F = -2$，共有$F = n - 2$个这样的区域。

在每个区域的每个角上，一条位于$a$的边与一条位于$b$的边相接。所以边交替出现，其数目为偶数。只有两条边的区域是二边形，但曲线是紧的。所以每个圆盘至少有$4$条边。

由于$F \geq 1$，我们有$n \geq 3$。每条边被算作两次边，所以所有圆盘共有$4n$条边。当$n = 4$时，两个圆盘的边数之和为$16$。（实际上，$n = 3$不会出现。）一般来说，各圆盘的边数减去$4$后，其和为$4n - 4(n - 2) = 8$。
:::

::: solution exr:mcgs-conjugation
设$r(\theta, t) = (-\theta, t)$为圆环的反射，则
$$ rTr^{-1}(\theta, t) = rT(-\theta, t) = r(-\theta + t, t) = (\theta - t, t) = T^{-1}(\theta, t) . $$
设$\varphi$是$T_a$定义中的同胚。映射$f\varphi$反转定向，所以$\psi = f\varphi r$保持定向。它把中间圆周映到$f(a)$。所以我们可以用$\psi$作为$T_{f(a)}$定义中的同胚。在圆环上
$$ fT_af^{-1} = f\varphi T\varphi^{-1}f^{-1} = \psi r^{-1}Tr\psi^{-1} = \psi T^{-1}\psi^{-1} , $$
因为$r^{-1} = r$。两侧之外都是恒等映射。这是$T_{f(a)}^{-1}$。

在环面上取$f = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$，它保持$a$。然后
$$ fT_af^{-1} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = T_a^{-1} . $$
:::

::: solution exr:mcgs-conjugate-twists
辫关系@eq:mcgs-braid-relation给出$(T_aT_b)T_a = T_bT_aT_b = T_b(T_aT_b)$。所以$T_b = (T_aT_b)T_a(T_aT_b)^{-1}$。

设$a$和$a'$是$S_g$上任意两条非分离曲线。由@lem:mcgs-connected，存在曲线$a = v_0, v_1, \dots, v_m = a'$满足$i(v_j, v_{j+1}) = 1$。关于两个相邻曲线的扭动共轭，所以$T_a$与$T_{a'}$共轭。该引理的证明中会剪开曲面、用弧连接点，但没有用到@prop:mcgs-change。
:::

::: solution exr:mcgs-orders
矩阵$1$的阶为$1$，矩阵$-1$的阶为$2$。设$M \neq \pm 1$的迹为$t$。由@prop:mcgs-torus-classes可知，若$|t| < 2$成立，则其阶为$3$、$4$或$6$；若$|t| = 2$成立，则其阶为无穷。若$|t| > 2$成立，矩阵$M^k$具有特征值$\pm\lambda^k \neq \pm 1$（对应$k \geq 1$），因此其阶也为无穷。

用@eq:mcgs-torus-twists，我们计算迹为$1$的$T_aT_b = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$和迹为$0$的$T_aT_bT_a = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$。这给出所有阶：

| 阶 | 元素 |
| --- | --- |
| $1$ | $(T_aT_b)^6$ |
| $2$ | $(T_aT_bT_a)^2 = -1$ |
| $3$ | $(T_aT_b)^2$ |
| $4$ | $T_aT_bT_a$ |
| $6$ | $T_aT_b$ |
:::

::: solution exr:mcgs-pants
*思路。* 我们用关于$d_0$和$d_1$的扭动，把一条弧的像移回这条弧。然后沿该弧剪开，得到一个圆环。

三个扭转变换生成。让$f$固定$\partial R$上的每个点，让$e$是从$d_0$到$d_1$的一条弧。弧$f(e)$具有相同的端点。根据提示，存在一条从$f(e)$到$e$的同伦，其中端点沿圆周滑动。将其延拓为$R$上的连续族同胚$H_s$，使得$H_0 = \mathrm{id}$与$H_1(f(e)) = e$保持不变，并且旋转圆周$d_0, d_1$而固定$d_2$。在结束时，每个圆周都完成了若干次完整的转动，因此$H_1$固定了$\partial R$。在$d_0$和$d_1$附近的细环形区域中，我们可以逆转这些转动。因此，$H_1$在边界固定的条件下同伦于一个乘积$T_{d_0}^pT_{d_1}^q$。

因此，$h = T_{d_0}^pT_{d_1}^qf$把$e$映到一条与$e$同伦、端点固定的弧。对$h$作同位素变形，使它固定$e$的每一点。沿$e$切开$R$，得到环带。它的一条边界圆周是$d_2$。映射$h$保持定向，因此不交换$e$的两侧，并给出这个环带的一个保持边界不动的同胚。由@prop:mcgs-annulus可知，它是扭转的若干次幂，且这个幂为$T_{d_2}^k$。所以$f = T_{d_0}^{-p}T_{d_1}^{-q}T_{d_2}^k$。

*它们是独立的。* 三个扭转位于互不相交的环带中，因此它们可交换。设$T_{d_0}^pT_{d_1}^qT_{d_2}^r = 1$。把一个圆盘粘到$d_2$上。则$R$变成环带。扭转$T_{d_2}$变为$1$，而$T_{d_0}$和$T_{d_1}$都变为左扭转$T$，它生成$\operatorname{Mod}(A) \cong \mathbb{Z}$。所以$p + q = 0$。同理$p + r = 0$和$q + r = 0$。前两者之和减去第三个，得到$2p = 0$，因而$p = q = r = 0$。
:::

::: solution exr:mcgs-free
设$X_a$是满足$i(c, b) > i(c, a)$的同痕类$c$的集合，$X_b$是满足$i(c, a) > i(c, b)$的同痕类的集合。它们互不相交。它们非空：$i(a, b) = n > 0 = i(a, a)$表明$a \in X_a$，同理可得$b \in X_b$。

设 $c \in X_b$ 和 $k \neq 0$。由于 $T_a^k(a) = a$，我们有 $i(T_a^k(c), a) = i(c, a)$。由 @eq:mcgs-twist-formula
$$ i(T_a^k(c), b) \geq |k|\, n\, i(a, c) - i(b, c) \geq 2\, i(a, c) - i(b, c) > i(a, c) = i(T_a^k(c), a) . $$
所以 $T_a^k(X_b) \subseteq X_a$。将 $a$ 和 $b$ 交换后得到 $T_b^k(X_a) \subseteq X_b$。由 @lem:hypg-ping-pong 知，扭动 $T_a$ 和 $T_b$ 是一个自由群的基。
:::

::: solution exr:mcgs-centre
*计划。* 中心元素保持每条曲线。因此它保持双曲面分解成的各个部分，是若干扭转的乘积。穿过这种分解的曲线表明所有指数都是$0$。

*它保持每条曲线。* 设$f$属于中心，设$c$是一条本质曲线。由@eq:mcgs-conjugation得$T_{f(c)} = fT_cf^{-1} = T_c$。因此$f(c)$与$c$同位，由@cor:mcgs-twist-facts可知。

*一种分解。* 取$2g - 2 \geq 4$条裤子曲面$R_0, \dots, R_{2g-3}$，下标模$2g - 2$。把$R_j$的一个圆周与$R_{j+1}$粘合，一个与$R_{j-1}$粘合，一个与$R_{j+g-1}$粘合，使结果保持定向。它是闭的、连通的，欧拉示性数为$-(2g - 2)$，因此它就是$S_g$。设$u_1, \dots, u_{3g-3}$为粘合所用的曲线。不同裤子曲面的三条曲线集合互不相同，因为$g \geq 3$。没有一条曲线$u_j$是平凡的，也没有两条彼此同位。否则，某些块会合起来构成圆盘或环带，但这种并集的欧拉示性数为负。

*我们可以移动$f$，使它把每个$u_j$映到自身。* 我们逐条曲线来做。设$u_j$之前的曲线都已处理完。它们与$u_j$及$f(u_j)$不相交。把$f(u_j)$推过二角形区域，直到它与$u_j$不相交。二角形区域内不含其他曲线$u_l$，因为$u_l$非平凡。于是由@thm:mcgs-homotopy-isotopy的第2部分，$f(u_j)$与$u_j$围成一个环带。它不含$u_l$，因为$u_l$不与$u_j$同位。因此我们可以在这个环带内把$f(u_j)$移到$u_j$。

*指数。* 现在$f$把每个$R_l$映到具有同样三条曲线的块，因此$f(R_l) = R_l$。该映射保持$R_l$的定向，从而保持其边界圆周的方向。于是也可得到$f$固定每条$u_j$上的每一点。由@exr:mcgs-pants可知，$f$在每个$R_l$上是绕边界圆周的扭转之积。综合起来得$f = T_{u_1}^{k_1} \cdots T_{u_{3g-3}}^{k_{3g-3}}$。

固定$j$。沿所有满足$l \neq j$的$u_l$切开$S_g$。在含有$u_j$的块中，这条曲线是本质的。由@lem:mcgs-partner可知，该块中存在一条曲线$v$，它与$u_j$紧致且与之相交。它与其他$u_l$不相交。因此$v = f(v) = T_{u_j}^{k_j}(v)$，且
$$ 0 = i(T_{u_j}^{k_j}(v), v) = |k_j|\, i(u_j, v)^2 . $$
因此对每个$j$都有$k_j = 0$，并且$f = 1$。
:::

::: solution exr:mcgs-braids
*计划。* 点的运动结束时是一个映射类。我们证明这个映射是良定义的、满射的且单射的。

*映射。* 设$\gamma$是一个回路$P_t$，满足$P_0 = P_1 = P$；设$h_t$如该事实中所述属于它。则$h_1(P) = P$。设$\Psi(\gamma)$为$h_1$在$\operatorname{Mod}(D)$中的类。

这不依赖于$h_t$的选择。若$h_t'$是另一个，则对每个$t$，$h_t^{-1}h_t'$把$P$映到$P$。这是从$\mathrm{id}$到$h_1^{-1}h_1'$、经由@def:mcgs-group中映射的同位素变形。它也不依赖于在其同伦类中$\gamma$的选择。对回路的同伦$\gamma_s$，该事实给出映射$h_{t,s}$，而$h_{1,s}$是保持$P$的同位素变形。

*乘积。* 设$\gamma\gamma'$是先走$\gamma$、再走$\gamma'$的回路。映射$h_t$后接$h'_th_1$属于它，因为$h'_th_1(P) = h'_t(P) = P'_t$。所以$\Psi(\gamma\gamma') = \Psi(\gamma')\Psi(\gamma)$。顺序反了，因为映射的乘积从右往左读，回路的乘积从左往右读。因此$\gamma \mapsto \Psi(\gamma)^{-1}$是同态$B_n \to \operatorname{Mod}(D)$。

*满射。* 设$f$表示$\operatorname{Mod}(D)$中的一个类。若忽略$P$，则@lem:mcgs-alexander给出从$\mathrm{id}$到$f$、固定边界的同位素变形$h_t$。于是$P_t = h_t(P)$是一个回路，且$\Psi$把它映到$f$。

*单射。* 设$\Psi(\gamma) = 1$。则存在从$h_1$到$\mathrm{id}$、保持$P$不动的同位素变形。先走$h_t$，再走这个同位素变形，点先沿$\gamma$运动，然后静止。因此可以假设$h_1 = \mathrm{id}$。对$0 \leq s < 1$，设
$$ h_{t,s}(x) = (1 - s)\, h_t\!\left( \frac{x}{1 - s} \right) \ \text{ if } |x| \leq 1 - s , \qquad h_{t,s}(x) = x \ \text{ if } |x| \geq 1 - s , $$
且$h_{t,1} = \mathrm{id}$。它对$(t, s, x)$连续，在$s = 1$处也连续，因为$|h_{t,s}(x) - x| \leq 2(1 - s)$。每个$h_{t,s}$都是同胚，且$h_{0,s} = h_{1,s} = \mathrm{id}$。所以$t \mapsto h_{t,s}(P)$是对每个$s$的$n$点集的回路。对$s = 0$，它是$\gamma$；对$s = 1$，它是常值。因此$\gamma = 1$在$B_n$中成立。
:::

::: solution exr:mcgs-humphries
*计划。* 我们在亏格为$3$、有一个洞的曲面的基本群中计算。若$h(b_i) = b_{i+2}$，则由@eq:mcgs-conjugation得$T_{b_{i+2}} = hT_{b_i}h^{-1}$。所以关于$b_{i+2}$的扭转是分别关于$b_i$、$b_{i+1}$以及曲线$a_j, c_j$的扭转之积。借助$i = 1, 2, \dots, g - 2$，我们得到关于$b_3, \dots, b_g$的所有扭转。

*模型。* 曲线$a_i, b_i, c_i, a_{i+1}, b_{i+1}, c_{i+1}, a_{i+2}, b_{i+2}$位于亏格为$3$、有一个边界圆周的部分$H \subseteq S_g$中。我们对下标$i, i + 1, i + 2$记作$1, 2, 3$。我们在$\partial H$上选取基点，并选取构成自由群$\pi_1(H)$的一组基的回路$a_j, b_j$，使得边界是$j = 1, 2, 3$所对应的交换子$a_jb_ja_j^{-1}b_j^{-1}$之积。这个词中出现的是$c_j = b_j^{-1}a_{j+1}b_{j+1}a_{j+1}^{-1}$。所以回路$c_j$沿边界的一段走，是简单回路。它与$b_j$和$b_{j+1}$一起围出一条裤子曲面，如@fig:mcgs-chain所示。如@alg:mcgs-twist所述，左扭转改变后续的字母，其余字母不变：

| 扭转 | 图像 |
| --- | --- |
| $T_{a_j}$ | $b_j \mapsto b_ja_j$ |
| $T_{b_j}$ | $a_j \mapsto a_jb_j^{-1}$ |
| $T_{c_j}$ | $a_j \mapsto a_jc_j$, $\ b_j \mapsto c_j^{-1}b_jc_j$, $\ a_{j+1} \mapsto c_j^{-1}a_{j+1}$ |

所有这些映射都保持边界词。

*乘积。* 从$b_1$开始。我们把曲线写成循环词，取最方便的方向。

| 扭转 | 图像 | 扭转 | 图像 |
| --- | --- | --- | --- |
| $a_1$ | $a_1b_1$ | $c_1$ | $a_1b_1^{-1}a_2b_2a_2^{-1}a_3$ |
| $c_1$ | $a_1a_2b_2a_2^{-1}$ | $a_2$ | $a_1b_1^{-1}a_2b_2a_3$ |
| $a_2$ | $a_1a_2b_2$ | $a_1$ | $b_1^{-1}a_2b_2a_3$ |
| $b_2$ | $a_1a_2$ | $c_1$ | $a_2a_3$ |
| $c_2$ | $a_1a_2b_2^{-1}a_3b_3a_3^{-1}$ | $b_2$ | $a_2b_2^{-1}a_3$ |
| $a_3$ | $a_1a_2b_2^{-1}a_3b_3$ | $a_2$ | $b_2^{-1}a_3$ |
| $a_2$ | $a_1b_2^{-1}a_3b_3$ | $c_2$ | $a_3^{-1}b_3$ |
| $c_2$ | $a_1a_3$ | $a_3$ | $b_3$ |

先读左半部分，从上到下，再读右半部分。因此乘积
$$ h = T_{a_3}T_{c_2}T_{a_2}T_{b_2}T_{c_1}T_{a_1}T_{a_2}T_{c_1} \cdot T_{c_2}T_{a_2}T_{a_3}T_{c_2}T_{b_2}T_{a_2}T_{c_1}T_{a_1} $$
它把$b_1$映到一条与$b_3$同伦（方向可反）的曲线。由@thm:mcgs-homotopy-isotopy可知，它与$b_3$同位。在曲线$b_j$中，只有$b_2$出现在$h$中，与所声称的一致。

中间曲线$a_1a_3$绕过第一个和第三个洞。这解释了$h$的选择：路径的后半段是前半段反射后再反向走一遍。测试`TestHumphries`在`examples/G17/mapping_class`中重复这一计算，并检查$hT_{b_1} = T_{b_3}h$在所有字母上成立。
:::

::: solution exr:mcgs-growth
词变得太长，所以我们只保留类$pa + qb$。由@prop:mcgs-torus-curves可知，该曲线与$a$有$|q|$个交点。扭转$T_a$给$p$加上$q$，而$T_b$从$q$中减去$p$。

```go file=examples/G17/mapping_class/growth.go region=growth
// Growth starts with the curve a, applies random twists, and returns the number of digits of the
// intersection number with a after each 100 steps. The curve has the class p*a + q*b.
func Growth(seed int64, steps int) []int {
    rng := rand.New(rand.NewSource(seed))
    p, q := big.NewInt(1), big.NewInt(0)
    var digits []int
    for i := 1; i <= steps; i++ {
        switch rng.Intn(4) {
        case 0:
            p.Add(p, q) // the twist about a
        case 1:
            p.Sub(p, q)
        case 2:
            q.Sub(q, p) // the twist about b
        case 3:
            q.Add(q, p)
        }
        if i%100 == 0 {
            digits = append(digits, len(new(big.Int).Abs(q).String()))
        }
    }
    return digits
}
```

种子$1$的输出为：

| 步骤 | $100$ | $200$ | $300$ | $400$ | $500$ | $600$ | $700$ | $800$ | $900$ | $1000$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $i(\cdot, a)$的数字 | $6$ | $10$ | $12$ | $13$ | $19$ | $24$ | $29$ | $33$ | $36$ | $41$ |

位数的增长大致与步数成正比：$100$步约有$4$位。因此交点数指数增长，每步约乘$1.1$倍。这个实验并非证明。对种子$2$和$3$，最终分别得到$53$和$40$位。
:::

::: solution exr:mcgs-lean
所有条目都是具体的整数，因此Lean可以通过计算决定这两个等式。最后一个定理说明没有更小的幂能成立。

```lean
def Ta : Matrix (Fin 2) (Fin 2) ℤ := !![1, 1; 0, 1]
def Tb : Matrix (Fin 2) (Fin 2) ℤ := !![1, 0; -1, 1]

theorem braid : Ta * Tb * Ta = Tb * Ta * Tb := by decide

theorem order_six : (Ta * Tb) ^ 6 = 1 := by decide

theorem order_six_least : ∀ k ∈ Finset.Icc 1 5, (Ta * Tb) ^ k ≠ 1 := by decide
```
:::
