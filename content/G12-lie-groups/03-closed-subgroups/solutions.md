---
title: 答案与解法
---

## 自我检测

::: answer chk:gsub-opening
1. 点$(t, 3t/5)$在$\mathbb{Z}^2$中首次出现于$t = 5$。因此该直线在第一个方向上绕$5$圈，在第二个方向上绕$3$圈。
2. $n = 12$，高度为$-0.0294$。
3. 它不是闭的。它的闭包是所有$(t, 0)$构成的圆。
:::

::: answer chk:gsub-closed
1. 在最后一步。元素$\exp(m_kX_k)$属于$H$，它们的极限$\exp(tX)$属于$H$，因为$H$是闭的。
2. $\operatorname{Ad}(s)X = sXs^{-1} = X$表明$X$与$\operatorname{diag}(1, 1, 2)$可交换。因此$X$有一个$2 \times 2$块和一个$1 \times 1$块，维数为$5$。
3. 由@eq:gsub-slice有$H \cap W = \{e\}$，所以通过平移，$H$的每一点都有一个邻域，其中不含$H$的其他点。对紧集$C$，集合$C \cap H$是紧的，因为$H$是闭集。它的每一点在该集合中都是开集，所以它是有限的。
:::

::: answer chk:gsub-lie-subgroups
1. 例如$\{ (t, \sqrt 2 \, t) : |t| < 1/2 \}$。它包含$(0, 0)$，$T^2$中$(0, 0)$的每个开邻域都包含该直线满足$|t| \ge 1$的回归点。
2. 是的。它是可数的，因此作为离散空间它是一个维数为$0$、具有可数基的流形。包含映射是浸入，其李代数为$0$。
3. $F(K)$是李子群，且$K$具有可数基，因为有限多个坐标图即可覆盖它。$F(K)$是紧致的，因此是闭集。由@prop:gsub-embedded-closed可知它是嵌入的。
:::

::: answer chk:gsub-quotients
1. 一个陪集由行列式相同的所有矩阵组成。维数为$1$，该群为$\mathbb{R}^\times$，依据是$\det$和@cor:gsub-quotient-group的第 2 部分。
2. $\mathfrak{h} = \mathfrak{g}$，所以$G/H$具有维度$0$。它是一组离散的点。
3. 从$\mathbb{C}^*$到$\mathbb{R}_{>0}$的同态映射$z \mapsto |z|$。
:::

::: answer chk:gsub-orbits
1. $e_1$的稳定子由第一列为$e_1$的矩阵组成。其维数为$2$，轨道$\mathbb{R}^2 \setminus \{0\}$的维数为$4 - 2 = 2$。一条直线的稳定子上三角矩阵组成。其维数为$3$，轨道即射影直线的维数为$1$。
2. 它是$O(n)$，有两个连通分支。
3. $16 - 4 - 1 - 1 = 10$.
:::

::: answer chk:gsub-bundles
1. 该正合序列$\pi_1(SU(2)) \to \pi_1(SO(3)) \to \pi_0(H) \to \pi_0(SU(2))$是$1 \to \pi_1(SO(3)) \to \{\pm I\} \to 1$。所以$\pi_1(SO(3))$有两个元素。
2. 正合序列$\pi_1(G/H) \to \pi_0(H) \to \pi_0(G)$两端的群都是平凡群。所以$\pi_0(H)$是平凡群。
3. 映射$(m, h) \mapsto s(m)h$是光滑的。其逆映射$g \mapsto \big( \pi(g), s(\pi(g))^{-1}g \big)$也是光滑的。
:::

::: answer chk:gsub-pi1
1. 球是$S^2$，而@lem:gsub-sphere-maps需要$m \ge 3$。所以$\pi_1(SO(2)) \to \pi_1(SO(3))$是满射但不是单射。
2. $\mathbb{Z} \times \mathbb{Z}/2$，由@prop:fgrp-product得出。
3. $V_2(\mathbb{C}^3) = SU(3)/SU(1) = SU(3)$.
:::

::: answer chk:gsub-polar
1. $A^*A = 4I$，所以$P = 2I$和$k = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$。在形式$ke^X$中，我们有$X = (\ln 2)I$。
2. 这些条件是 $\det A - 1$ 的实部和虚部，以及 $\det A^* = \overline{\det A}$。因此 @thm:gsub-polar 适用，取 $K = SU(n)$；由 @thm:gsub-pi1-classical 可知它是单连通的。
3. $K = U(1) \times U(1)$，即对角酉矩阵。所以$\pi_1(U(1, 1)) \cong \mathbb{Z}^2$。
:::

::: answer chk:gsub-computing
1. $X_iv = e_i \times v$。这些向量张成平面 $v^\perp$，所以维数是 $2$。
2. $(A^*)^{-1} = A$，所以 $X_1 = A$，程序在第一步后停止。
3. $X_1 = \frac12(a + 1/a)I$，误差为$\frac12(a + 1/a) - 1 = (a - 1)^2/(2a)$。这里$\tau = |a - 1|/(a + 1)$，且$2\tau^2/(1 - \tau^2) = 2(a - 1)^2/(4a)$，两者相同。
:::

## 练习题

::: solution exr:gsub-slopes
点$(t, t/2)$在$\mathbb{Z}^2$中当且仅当$t$是$2$的倍数。因此斜率为$1/2$的直线是一个长度为$\sqrt{4 + 1} = \sqrt 5$的圆，且等于它自身的闭包。数$\pi$不是有理数，所以高度$n\pi$模$1$都互不相同。@ex:gsub-closures论证只用了这一点，因此斜率为$\pi$的直线的闭包是$T^2$。
:::

::: solution exr:gsub-stiefel-dimensions
$\dim O(4) - \dim O(2) = 6 - 1 = 5$和$\dim U(3) - \dim U(1) = 9 - 1 = 8$。用计数法：一个实$4 \times 2$矩阵有$8$个元素，而$A^{\mathsf{T}}A = I$给出$3$个关于对称矩阵$A^{\mathsf{T}}A$的方程。一个复$3 \times 2$矩阵有$12$个实元素。厄米特矩阵$A^*A$给出$1 + 1 + 2 = 4$个实方程。
:::

::: solution exr:gsub-su3-so3
$SO(3)$是$SU(3)$中的闭集，所以$SU(3)/SO(3)$是维数为$8 - 3 = 5$的流形。它是紧空间的像，因此是紧的。切空间是$\mathfrak{su}(3)/\mathfrak{so}(3)$。矩阵$X = A + iB$（其中$A, B$是实数）属于$\mathfrak{su}(3)$，当且仅当$A$是斜对称矩阵且$B$是对称矩阵，其迹为$0$。因此切空间同构于迹为$0$的实对称矩阵$B$构成的空间。
:::

::: solution exr:gsub-stabilizers-so3
若$Ae_3 = e_3$，则$A$将平面$e_3^\perp$映射到自身，并且$A = \operatorname{diag}(B, 1)$与$B \in SO(2)$。商空间$SO(3)/SO(2)$是轨道$S^2$。若$A$将直线映射到自身，则$A = \operatorname{diag}(B, \varepsilon)$与$\varepsilon = \pm 1$，$B \in O(2)$和$\det B = \varepsilon$。因此，稳定子同构于$O(2)$。商空间是过$0$的直线集合，即射影平面$\mathbb{R}P^2$。
:::

::: solution exr:gsub-hausdorff
如果$H$是闭集，则用@thm:gsub-quotient。如果$G/H$是豪斯多夫空间，则它的点$eH$是闭集。映射$\pi$连续，因此$H = \pi^{-1}(eH)$是闭集。
:::

::: solution exr:gsub-connected-quotient
设$H$和$G/H$连通。在序列$\pi_0(H) \to \pi_0(G) \to \pi_0(G/H)$中，@thm:gsub-exact-sequence的首项和末项都只有一个元素。因此$\pi_0(G)$的每个元素都映到基点，并来自$\pi_0(H)$。故$\pi_0(G)$只有一个元素。对$H$，逆命题不成立：$\mathbb{Z} \subset \mathbb{R}$不连通。对$G/H$，命题成立，因为$G/H$是$G$的连续像。
:::

::: solution exr:gsub-complex-structures
设$J$与$J^2 = -I$正交。则$J^{\mathsf{T}} = J^{-1} = -J$。因此$u = Je_1$是具有$u \cdot e_1 = 0$的单位向量，是球面$S^2$上的点$e_1^\perp = \mathbb{R}^3$。$J$将平面$E$（由$e_1$和$u$张成）映射到自身，因而也将$E^\perp$映射到自身。在$E^\perp$上，它是沿一个方向旋转$90^\circ$。基$e_1, u, w, Jw$（含$w \in E^\perp$）恰好在一个方向上具有$\mathbb{R}^4$的定向。因此，对每一个$u \in S^2$，都存在唯一一个具有正确定向的$J$。

设$\mathcal{J}$为这些$J$的集合。固定$e_1$的$\mathbb{R}^4$的旋转群$SO(3)$通过$AJA^{-1}$作用在$\mathcal{J}$上，且$J \mapsto Je_1$满足$AJA^{-1}e_1 = A(Je_1)$。由于$SO(3)$在$S^2$上传递，且该映射是双射，它在$\mathcal{J}$上也传递。$J$与$Je_1$的稳定子相等。因此由@prop:gsub-orbit可知，$\mathcal{J}$作为紧轨道，是矩阵空间中的嵌入子流形，且$\mathcal{J} \cong SO(3)/SO(2) \cong S^2$。对$\mathbb{R}^4$作反射，可把$\mathcal{J}$映到另一方向的集合。全体正交$J$构成的空间是两个不相交球面的并。
:::

::: solution exr:gsub-opq-compact
由矩阵 $\operatorname{diag}(B, C)$ 构成的群 $K = O(p) \times O(q)$ 是紧子群。设 $L \supseteq K$ 是紧子群，且 $A \in L$。$R = \operatorname{diag}(-I_p, I_q) = -I_{p,q}$ 属于 $K$。由 $A^{\mathsf{T}}I_{p,q}A = I_{p,q}$ 得 $A^{-1} = I_{p,q}A^{\mathsf{T}}I_{p,q}$。所以 $B = RA^{-1}RA = A^{\mathsf{T}}A$ 属于 $L$。它是正定的。若它有特征值 $\lambda \ne 1$，则当 $m \in \mathbb{Z}$ 时，幂 $B^m \in L$ 将无界。因此 $A^{\mathsf{T}}A = I$。于是 $A$ 与 $I_{p,q}$ 可交换，并且 $A \in K$，与 @cor:gsub-components 的证明相同。
:::

::: solution exr:gsub-gl-pi1
由@thm:gsub-polar有$GL(n, \mathbb{R}) \cong O(n) \times \mathfrak{p}$，其中$\mathfrak{p}$是对称矩阵的空间。恒等分支是$SO(n) \times \mathfrak{p}$。由@thm:gsub-pi1-classical可知，它的基本群在$n = 1$时平凡，在$n = 2$时为$\mathbb{Z}$，在$n \ge 3$时为$\mathbb{Z}/2$。
:::

::: solution exr:gsub-frames
$T^1S^2$是斯蒂费尔流形$V_2(\mathbb{R}^3)$，即正交向量对$(p, v)$的集合。群$SO(3)$的作用是传递的。若$A$固定$p$和$v$，则它固定$p \times v$，并且$A = I$。因此由@prop:gsub-orbit，$A \mapsto (Ae_1, Ae_2)$是微分同胚$SO(3) \to T^1S^2$。

映射$(p, v) \mapsto p$是$A \mapsto Ae_1$，即以$SO(2)$为结构群的主丛。设$s$是连续的右逆。则$(p, h) \mapsto s(p)h$是同胚$S^2 \times SO(2) \to SO(3)$，逆映射为$A \mapsto (Ae_1, s(Ae_1)^{-1}A)$。但$\pi_1(S^2 \times SO(2)) \cong \mathbb{Z}$，而$\pi_1(SO(3)) \cong \mathbb{Z}/2$，矛盾。如果$S^2$上的连续向量场$X$没有零点，则$p \mapsto (p, X(p)/|X(p)|)$就是这样的映射。因此$S^2$上的每个连续向量场都有零点。
:::

::: solution exr:gsub-so12
该群保持$c = x_0^2 - x_1^2 - x_2^2$。由@thm:gsub-polar可知，它由$K = S(O(1) \times O(2))$和推动变换$e^X$生成。矩阵$D = \operatorname{diag}(-1, 1, -1)$属于$SO(1, 2)$。$(x_1, x_2)$的旋转和推动变换先把每个点移到满足$x_2 = 0$的点，再沿$x_0, x_1$平面中的双曲线或射线移动。由此得到以下轨道：

| 轨道 | 点 | 稳定子 |
| --- | --- | --- |
| $\{0\}$ | $0$ | $SO(1, 2)$ |
| $c > 0$，两支 | $(\sqrt c, 0, 0)$ | $SO(2)$ |
| $c = 0$，去掉$0$的锥面 | $(1, 1, 0)$ | $\mathbb{R}$ |
| $c < 0$，一支 | $(0, 0, \sqrt{-c})$ | $SO(1, 1)$ |

矩阵$D$交换两支，也交换两个半锥面。固定$(\sqrt c, 0, 0)$的矩阵把平面$x_0 = 0$映到自身，所以它具有$\operatorname{diag}(1, B)$的形式，其中$B \in SO(2)$。固定$(0, 0, \sqrt{-c})$的矩阵具有$\operatorname{diag}(B, 1)$的形式，其中$B \in SO(1, 1)$。设$A$固定$v = (1, 1, 0)$。则$A$把由$v$和$e_2$张成的平面$v^\perp$映到自身，并且$Ae_2 = \varepsilon e_2 + sv$，其中$\varepsilon = \pm 1$。令$w = (1, -1, 0)$。$Aw$与自身、与$v$、与$Ae_2$的乘积分别为$0$、$2$和$0$。对于$Aw = \alpha v + \beta w + \gamma e_2$，第二个乘积给出$\beta = 1$，第三个给出$\gamma = 2\varepsilon s$，第一个给出$4\alpha = \gamma^2$。所以$\alpha = s^2$，而$\det A = \varepsilon$给出$\varepsilon = 1$。这些矩阵构成一个群，同构于$\mathbb{R}$，参数为$s$。

恒等分支不交换两支。它的轨道有：$\{0\}$；$c > 0$时的各个单支；两个半锥面；以及$c < 0$时的双曲面。对最后这些双曲面，稳定子$SO(1, 1)$的恒等分支，它同构于$\mathbb{R}$。表中其他稳定子都在恒等分支内，唯独点$0$处的$c = 0$除外。
:::

::: solution exr:gsub-sp-u
设$A \in Sp(2n, \mathbb{R}) \cap O(2n)$。由$A^{\mathsf{T}}J_nA = J_n$和$A^{\mathsf{T}} = A^{-1}$得$J_nA = AJ_n$。把$\mathbb{R}^{2n}$中的向量写成$(x, y)$，并将它与$x + iy \in \mathbb{C}^n$等同。则$J_n(x, y) = (y, -x)$就是乘以$-i$。所以与$J_n$交换的正交矩阵就是保持$|x|^2 + |y|^2$的复线性映射，而这些映射构成$U(n)$。反之，每个这样的映射都满足$A^{\mathsf{T}}J_nA = J_n$。群$Sp(2n, \mathbb{R})$由多项式方程定义，且在$A \mapsto A^{\mathsf{T}}$下不变。因此由@thm:gsub-polar可知，$K = U(n)$是极大紧子群，且$Sp(2n, \mathbb{R}) \cong U(n) \times \mathfrak{p}$。所以它是连通的，基本群为$\pi_1(U(n)) \cong \mathbb{Z}$。最后，$\dim \mathfrak{p} = n(2n + 1) - n^2 = n^2 + n$。
:::

::: solution exr:gsub-lagrangian
在拉格朗日子空间$L$上，形式$v^*w$取实值。因此实空间$L$的标准正交基也是$\mathbb{C}^n$在$\mathbb{C}$上的标准正交基，且存在$g \in U(n)$使$L = g\mathbb{R}^n$。反之，每个$g\mathbb{R}^n$都是拉格朗日子空间。所以$U(n)$的作用是传递的。把$\mathbb{R}^n$映到自身的酉矩阵是实矩阵，因此$\mathbb{R}^n$的稳定子是$O(n)$，且$\Lambda(n) = U(n)/O(n)$。

$SU(n)$是单连通的，$SO(n)$是连通的。由精确序列$\pi_1(SU(n)) \to \pi_1(SU(n)/SO(n)) \to \pi_0(SO(n))$可知，空间$SU(n)/SO(n)$是单连通的。

对$h \in O(n)$，有$(\det h)^2 = 1$。所以$d(gO(n)) = (\det g)^2$是良定义的光滑映射$d \colon \Lambda(n) \to U(1)$。满足$0 \le t \le 1$的路径$\operatorname{diag}(e^{i\pi t}, 1, \dots, 1)$终点在$O(n)$。它在$\Lambda(n)$中给出一个环路，该环路满足$d = e^{2\pi it}$。所以$d_* \colon \pi_1(\Lambda(n)) \to \mathbb{Z}$是满射。

它是单射。设$\gamma$是基点处的环路，且$d_*[\gamma] = 0$；设$g$是$\gamma$到$U(n)$的提升，且$g(0) = I$。则$(\det g(t))^2 = e^{i\varphi(t)}$，其中$\varphi$连续，且$\varphi(0) = \varphi(1) = 0$。由于$\det g(0) = 1$，有$\det g(t) = e^{i\varphi(t)/2}$。令$g_s(t) = g(t)\operatorname{diag}(e^{-is\varphi(t)/2}, 1, \dots, 1)$。$g_s(t)$的陪集给出从$\gamma$到$g_1$环路的同伦，且$g_1(t) \in SU(n)$，$g_1(1) = g(1) \in SO(n)$。所以$\gamma$同伦于$SU(n)/SO(n)$中某个环路的像，而这个环路可以收缩。因此$\pi_1(\Lambda(n)) \cong \mathbb{Z}$。
:::

::: solution exr:gsub-transitive-subgroup
$L$是闭子群，因此是李群，且光滑地作用在$G/H$上。对$g \in G$，存在$l \in L \cap gH$，于是$l \cdot eH = gH$。所以作用是传递的。$eH$在$L$中的稳定子是$L \cap H$。由@prop:gsub-orbit的第3部分，$L/(L \cap H) \to G/H$是微分同胚。此证明没有用到$G$是紧的这一条件。

取@eq:gsub-stiefel中的球面，其中$H$是单位向量$e$的稳定子。子群$L$与$H$的每个陪集恰交于一点，当且仅当它在球面上是传递的。

1. $G = SO(2n)$ 和 $L = SU(n)$ 对于 $n \ge 2$：$S^{2n-1} = SO(2n)/SO(2n - 1) = SU(n)/SU(n - 1)$。
2. $G = SO(4n)$ 和 $L = Sp(n)$ 对于 $n \ge 1$：$S^{4n-1} = SO(4n)/SO(4n - 1) = Sp(n)/Sp(n - 1)$。
3. $G = SU(2n)$ 和 $L = Sp(n)$ 对于 $n \ge 2$：$S^{4n-1} = SU(2n)/SU(2n - 1) = Sp(n)/Sp(n - 1)$。
:::

::: solution exr:gsub-sphere-groups
1．当$n \ge 2$时，$SO(n)$在$S^{n-1}$上的作用是传递的，稳定子为$SO(n - 1)$。$SO(1)$平凡，$S^0$有两个点。当$n \ge 2$时，$SU(n)$在$S^{2n-1}$上的作用是传递的，稳定子为$SU(n - 1)$。$SU(1)$平凡，而$S^1$不是一个点。对所有$n \ge 1$，$Sp(n)$在$S^{4n-1}$上的作用都是传递的，稳定子为$Sp(n - 1)$。这些作用是传递的，其证明见@sec:gsub-orbits：把$v$扩充为标准正交基；如果行列式必须是$1$，就改变最后一个向量。

2．设$E$是满足$x \in \mathbb{R}$和$y \in \mathbb{H}$的矩阵$M = \begin{pmatrix} x & y \\ \bar y & -x \end{pmatrix}$构成的实空间，维数为$5$。则$M^2 = (x^2 + |y|^2)I$。对单位向量$v = (a, b) \in \mathbb{H}^2$，矩阵
$$ 2vv^* - I = \begin{pmatrix} |a|^2 - |b|^2 & 2a\bar b \\ 2b\bar a & |b|^2 - |a|^2 \end{pmatrix} $$
兰兰在$E$中与$x^2 + |y|^2 = (|a|^2 + |b|^2)^2 = 1$共存。$E$的每一个单位向量$(x, y)$都是这样产生的。对于$x \ne -1$，取$a = \sqrt{(1 + x)/2}$和$b = \bar y/(2a)$；对于$x = -1$，取$a = 0$和$b = 1$。对于$g \in Sp(2)$，有$g(2vv^* - I)g^* = 2(gv)(gv)^* - I$。因此，$Sp(2)$作用于$E$的单位球面$S^4$上，并且是传递的，因为它在单位向量$v$上是传递的。$2e_1e_1^* - I = \operatorname{diag}(1, -1)$的稳定子由与该矩阵可交换的$g$组成，即对角矩阵。它等于$Sp(1) \times Sp(1)$，且为$10 - 6 = 4$。

3．由@prop:gsub-orbit得$G/H \cong S^m$。对$m \ge 3$，群$\pi_1(S^m)$是平凡的，且每个映射$S^2 \to S^m$都同伦于常值映射（@lem:gsub-sphere-maps）。因此@thm:gsub-exact-sequence给出正合序列。
$$ 1 \to \pi_1(H) \to \pi_1(G) \to 1 , \qquad 1 \to \pi_0(H) \to \pi_0(G) = 1 . $$
因此$H$与$\pi_1(H) \cong \pi_1(G)$有联系。设$G = T^n = \mathbb{R}^n/\mathbb{Z}^n$。设$\mathfrak{h} \subseteq \mathbb{R}^n$是$H$的李代数。映射$\exp \colon \mathfrak{h} \to H$是同态，且由@thm:gexp-abelian可知它是满射。所以$H \cong \mathfrak{h}/\Lambda$与$\Lambda = \mathfrak{h} \cap \mathbb{Z}^n$。空间$\mathfrak{h}$是单连通的。因此由$\mathfrak{h} \to \mathfrak{h}/\Lambda$的正合序列得$\Lambda \cong \pi_1(H) \cong \pi_1(T^n) \cong \mathbb{Z}^n$。这样$\Lambda \subseteq \mathbb{Z}^n$有$n$个在$\mathbb{Z}$上线性无关的元素。它们也在$\mathbb{R}$上线性无关，因为它们的行列式不为$0$。所以$\mathfrak{h} = \mathbb{R}^n$且$H = G$，因此$G/H$是一个点，而不是$S^m$。
:::

::: solution exr:gsub-arcwise
把习题中所说的曲线$c$称为$H$-曲线，并设$\mathfrak{h}$为所有$c'(0)$组成的集合。

*$\mathfrak{h}$是子代数。* 若$c, d$是$H$-曲线，则$c(t)d(t)$也是，且在$0$处的导数为$c'(0) + d'(0)$。曲线$c(t)^{-1}$给出$-c'(0)$。对$\lambda > 0$，取$\varphi \colon [0, 1] \to [0, 1]$为光滑曲线，使它在$0$附近满足$\varphi(t) = \lambda t$。则$c(\varphi(t))$给出$\lambda c'(0)$。所以$\mathfrak{h}$是向量空间。对$h \in H$，曲线$hd(t)h^{-1}$给出$\operatorname{Ad}(h)\mathfrak{h} \subseteq \mathfrak{h}$。所以$\operatorname{Ad}(c(s))d'(0)$是$\mathfrak{h}$中的曲线。由@thm:gliea-ad，它在$s = 0$处的导数为$[c'(0), d'(0)]$，所以它在$\mathfrak{h}$中。

由@prop:lgp-subalgebra可知，第四章将完整证明存在一个连通李子群$H'$，属于$G$，其李代数为$\mathfrak{h}$。我们证明$H = H'$。

*$H \subseteq H'$。* 设$c$是$H$-曲线。对$t < 1$，曲线$s \mapsto c(t)^{-1}c(t + s)$的值在$H$中，且起点为$e$。像上面那样改变参数后，它就是$H$-曲线。所以向量$X(t) = d(L_{c(t)^{-1}})c'(t)$在$\mathfrak{h}$中。对$t = 1$，这由连续性成立。考虑李群$H'$中的方程$u'(t) = d(L_{u(t)})X(t)$，其中$u(0) = e$。它的解存在的时间不依赖于起点，因为左平移把解变为解，且$[0, 1]$是紧的。所以$u$在$[0, 1]$上存在。在$G$中，曲线$u$和$c$是同一方程具有相同初值的解，所以由@lem:gexp-left-velocity的第3部分得$c = u$。因此$c(1) \in H'$，且$c$作为$H'$中的曲线是光滑的。

*$H' \subseteq H$。* 选取$H$-曲线$c_1, \dots, c_k$，使$c_i'(0)$构成$\mathfrak{h}$的一组基。由上一步，它们是$H'$中的光滑曲线。把它们延拓为$H'$中某个区间$(-\varepsilon, 1]$上的光滑曲线。映射$(t_1, \dots, t_k) \mapsto c_1(t_1) \cdots c_k(t_k)$映入$H'$，它在$0$处的微分可逆。所以在$0$附近，它是到$H'$的某个开集上的微分同胚。使所有$t_i > 0$的点的像构成$H'$的一个非空开子集，并且包含在$H$中。所以$H$是$H'$的子群，且有内点。由平移，$H$在$H'$中是开的。因$H'$连通，由@prop:gliea-components得$H = H'$。

如果曲线仅是连续的，证明方法就不同。注释中提到了这一点。
:::

::: solution exr:gsub-cubic-orbits
李代数通过算子$x_j\partial_i$作用，其中$i \ne j$和$x\partial_x - y\partial_y$，以及$y\partial_y - z\partial_z$，符号可正可负。函数`FormOrbitDimension`对`examples/G12/subgroups`构造这八个$10 \times 10$矩阵，并调用`OrbitDimension`。

| 形式 | 曲线 | 维度 |
| --- | --- | --- |
| $0$ | 整个平面 | $0$ |
| $x^3$ | 一条三重直线 | $3$ |
| $x^2y$ | 一条二重直线和一条直线 | $5$ |
| $x^3 + y^3$ | 过一个点的直线，其中两条是复直线 | $6$ |
| $xyz$ | 一个三角形 | $6$ |
| $x(x^2 + yz)$ | 一条圆锥曲线和一条横截它的直线 | $7$ |
| $y(x^2 - yz)$ | 一个圆锥曲线和一条切线 | $7$ |
| $y^2z - x^3 - x^2z$ | 一个有二重点的三次曲线 | $8$ |
| $y^2z - x^3$ | 一条有尖点的三次曲线 | $8$ |
| $x^3 + y^3 + z^3$ | 一条光滑的三次曲线 | $8$ |

轨道的维数至多为$\dim SL(3, \mathbb{R}) = 8$。所以$10$维空间中没有开轨道。
:::

::: solution exr:gsub-lean
$H$外的每个点$g$都有邻域$\{ x : g^{-1}x \in H \}$。若这样的$x$在$H$中，则$g = x(g^{-1}x)^{-1}$在$H$中。

```lean
import Mathlib.Topology.Algebra.Group.Basic

example {G : Type*} [Group G] [TopologicalSpace G] [IsTopologicalGroup G]
    (H : Subgroup G) (h : IsOpen (H : Set G)) : IsClosed (H : Set G) := by
  rw [← isOpen_compl_iff, isOpen_iff_mem_nhds]
  intro g hg
  have h1 : (fun x => g⁻¹ * x) ⁻¹' (H : Set G) ∈ nhds g :=
    (h.preimage (by fun_prop)).mem_nhds (by simp [H.one_mem])
  filter_upwards [h1] with x hx hxH
  exact hg (by simpa using H.mul_mem hxH (H.inv_mem hx))
```
:::
