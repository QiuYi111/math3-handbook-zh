---
title: 笛沙格与帕普斯
---

关于点和直线有两个定理，它们在每个平面$\mathbf{P}^2(F)$中都成立，但并非在每个射影平面中都成立。它们说明哪些平面来自域。

如果三条直线$AA'$、$BB'$、$CC'$都经过点$O$，那么两个三角形$ABC$和$A'B'C'$就是关于点$O$透视的。当三个点
$$P = AB \cap A'B', \quad Q = AC \cap A'C', \quad R = BC \cap B'C'$$
共线时，这两个三角形关于一条直线透视。这里$AB \cap A'B'$是两条直线的公共点。三角形就是三个不共线的点。

## 笛沙格定理

::: theorem thm:rpp-desargues (笛沙格定理) {lean="none: the proof is long and is left to a later pass"}
设$ABC$和$A'B'C'$是$\mathbf{P}^2(F)$中的两个三角形，且关于点$O$透视。假设直线$AA'$、$BB'$、$CC'$互不相同，且$O$不同于六个顶点。那么这两个三角形关于一条直线透视。
:::

::: proof
首先，$AB \ne A'B'$，否则$A$、$A'$、$B$、$B'$共线，从而$AA' = BB'$。所以$P$有定义，$Q$和$R$也有定义。

设$o$是$O$的一个向量，$a$、$a'$是$A$、$A'$的向量。点$A'$在直线$OA$上，且不同于$O$和$A$，所以$a' = \lambda a + \mu o$，其中$\lambda, \mu \ne 0$。我们把$a$换成$(\lambda / \mu) a$，把$a'$换成$a' / \mu$。这些向量给出相同的点，而且现在$a' = a + o$。同理，我们选取$b$、$b'$、$c$、$c'$，使得$b' = b + o$且$c' = c + o$。

于是$a - b = a' - b'$。这个向量既在$a$和$b$的张成中，即直线$AB$上，也在$a'$和$b'$的张成中，即直线$A'B'$上。它不$0$，因为$A \ne B$。所以$P = [a - b]$；同理$Q = [a - c]$，且$R = [b - c]$。现在
$$(a - c) - (a - b) = b - c,$$
所以这三个向量线性相关；由@thm:rpp-collinear-det知，$P$、$Q$、$R$共线。
:::

@fig:rpp-desargues展示了这个构形的十个点和十条直线。十个点中每个点都在三条直线上，每条直线上有三个点。

::: figure fig:rpp-desargues {fig=g2-rpp-desargues width=0.6}
德萨格定理。三角形$ABC$和$A'B'C'$从$O$处透视。三对对应边分别相交于$P$、$Q$和$R$，这三点共线，该直线用彩色画出。
:::

这个定理还有第二个证明，它只用关联关系，而且是在高一个维度的空间里进行。射影空间$\mathbf{P}^3(F)$的点是$F^4$的$1$维子空间，直线是$2$维子空间，平面是$3$维子空间。

::: proposition prop:rpp-desargues-space (空间中的德沙格定理) {lean="none: the proof is long and is left to a later pass"}
设$ABC$和$A'B'C'$是位于$\mathbf{P}^3(F)$中的两个三角形，且关于点$O$透视，满足条件@thm:rpp-desargues。若$ABC$的平面$\pi$与$A'B'C'$的平面$\pi'$互不相同，则这两个三角形关于直线$\pi \cap \pi'$透视。
:::

::: proof
直线$AA'$和$BB'$相交于$O$，因此它们确定一个平面，且$A$、$B$、$A'$、$B'$都在这个平面内。平面内两条不同的直线相交，所以$AB$和$A'B'$相交于一点$P$。这点在$AB$上，所以在$\pi$中；也在$A'B'$上，所以在$\pi'$中。同理，$Q$和$R$都在$\pi \cap \pi'$中。$F^4$的两个不同维数为$3$的子空间相交于一个维数为$3 + 3 - 4 = 2$的子空间，它是一条直线。
:::

要证明平面定理，可将一个三角形从平面中抬起，应用该命题，再投影回去。这就是@exr:rpp-desargues-lift。德萨格定理的对偶是它的逆命题。

::: corollary cor:rpp-dual-desargues (德沙格定理的逆定理) {lean="none: the proof needs the theorem of Desargues, which this library has not stated yet"}
在$\mathbf{P}^2(F)$中，若两个三角形关于一条直线透视，则在对偶条件下它们关于一个点透视。
:::

::: proof
一个三角形由三条不共点的直线和它们的三个交点组成。所以三角形的对偶仍是三角形。“从一点透视”的对偶是“从一条直线透视”，反过来也一样。所以该逆命题是@thm:rpp-desargues的对偶命题。$\mathbf{P}^2(F)$的对偶与$\mathbf{P}^2(F)$同构，如@sec:rpp-duality所示，所以对偶定理在$\mathbf{P}^2(F)$中成立。
:::

::: definition def:rpp-desarguesian (德萨格平面)
一个射影平面称为**德萨格平面**，如果对其中每一对三角形，命题@thm:rpp-desargues都成立。
:::

::: lean def:rpp-desarguesian
:::

我们也把@thm:rpp-desargues的陈述称为**德萨格定理**，即使是在问它是否在另一个平面中成立时也这么称呼。@ex:rpp-moulton-plane中的莫尔顿平面表明，它不能由公理推出。

::: theorem thm:rpp-moulton (莫尔顿平面不是德萨格平面) {lean="none: the statement uses the Moulton plane, which this library has not defined yet"}
扩展的莫尔顿平面是一个射影平面，其中德萨格定理不成立。因此，它不与任何域$F$的$\mathbf{P}^2(F)$同构。
:::

我们不给出莫尔顿平面是仿射平面的证明@moulton1902。@fig:rpp-moulton展示了一个不成立的构型，@exr:rpp-moulton-fails用具体数值检验了其中一个。在$x$轴上方，莫尔顿平面的直线就是普通的直线，所以此处的构型不会失败。要使构型失败，需要一对斜率为负的边在轴下方相交。

::: figure fig:rpp-moulton {fig=g2-rpp-moulton width=0.85}
莫尔顿平面中一个不成立的德萨格构型。两个三角形从$O$处透视。斜率为负的边在$x$轴处弯折。经过$P$和$Q$的莫尔顿直线（画成虚线）不经过$R$。
:::

## 帕普斯定理

第二个定理有两条线，每条线上有三个点，它们交叉连接，如@fig:rpp-pappus所示。

::: theorem thm:rpp-pappus (帕普斯定理) {lean="none: the proof is long and is left to a later pass"}
设$\ell \ne m$为$\mathbf{P}^2(F)$中相交于$O$的两条直线。设$A_1$、$A_2$、$A_3$是$\ell$上三个不同的点，$B_1$、$B_2$、$B_3$是$m$上三个不同的点，它们都不同于$O$。对每个$i \ne j$，设$C_{ij}$为$A_i B_j$与$A_j B_i$的交点。那么$C_{12}$、$C_{13}$、$C_{23}$共线。
:::

::: proof
向量$a_1$、$b_1$、$o$是线性无关的，因为它们对应$A_1$、$B_1$、$O$，且$B_1$不在直线$OA_1 = \ell$上。我们使用这个基下的坐标。那么$\ell$是直线$y = 0$，$m$是直线$x = 0$。$\ell$上异于$O$的每个点都形如$A_i = [1 : 0 : s_i]$，$m$上异于$O$的每个点都形如$B_j = [0 : 1 : t_j]$。$s_i$互不相同，$t_j$也互不相同。

直线$A_i B_j$的方程是$z = s_i x + t_j y$，因为两个点都满足这个方程。对$i \ne j$，令
$$c_{ij} = (t_i - t_j,\ s_i - s_j,\ s_i t_i - s_j t_j).$$
它不是$0$，因为$s_i \ne s_j$。它位于$A_i B_j$上，因为
$$s_i (t_i - t_j) + t_j (s_i - s_j) = s_i t_i - s_j t_j,$$
由同样的计算，将$i$与$j$互换，可知它也位于$A_j B_i$上。这两条直线不同，所以$C_{ij} = [c_{ij}]$。又$c_{23} = c_{13} - c_{12}$，因此三个向量线性相关，这些点共线。
:::

::: figure fig:rpp-pappus {fig=g2-rpp-pappus width=0.8}
帕普斯定理。点$A_1$、$A_2$、$A_3$共线，点$B_1$、$B_2$、$B_3$在另一条直线上。线段$A_i B_j$和$A_j B_i$交于三点，这三点共线，该直线用彩色画出。
:::

这个计算用到了$s_i t_j = t_j s_i$，它是所显示恒等式的中间一项。我们也把@thm:rpp-pappus的陈述称为**帕普斯定理**，在其他平面中也这么称呼。

::: definition def:rpp-pappian (帕普斯平面)
如果一个射影平面中，对任意直线$\ell \ne m$和任意这样的点，命题@thm:rpp-pappus都成立，那么这个射影平面称为帕普斯平面。
:::

::: lean def:rpp-pappian
:::

::: theorem thm:rpp-hessenberg (黑森伯格定理) {lean="none: the proof is long and is left to a later pass"}
每个帕普斯射影平面都是德萨格平面。
:::

格哈德·赫森堡于1905年仅用关联关系证明了这一点@hessenberg1905。我们不给出证明。逆命题不成立，原因在坐标中。

## 不可交换的坐标

$\mathbf{P}^2(F)$的构造所需的比域要少。除环是这样的环：$1 \ne 0$成立，且每个非零元素都有逆元，但乘积不一定可交换。四元数是形如$a + bi + cj + dk$的表达式，其中$a$、$b$、$c$、$d$都是实数，相乘按以下规则进行
$$i^2 = j^2 = k^2 = -1, \quad ij = k = -ji, \quad jk = i = -kj, \quad ki = j = -ik.$$
它们构成一个除环，其中有$ij \ne ji$。

对除环$D$，平面$\mathbf{P}^2(D)$的点是集合$\{ v\lambda : \lambda \in D \}$，其中$v$取$D^3$的非零列，标量乘在右边。它的直线是满足$ax + by + cz = 0$的点$[x : y : z]$组成的集合，其中$(a, b, c)$是非零行，系数乘在左边。只要标量始终在一边，线性代数在$D$上的进行方式就与在域上一样，P1 到 P3 都成立。我们接受这一点。@thm:rpp-desargues的证明从不交换两个因子的次序，所以$\mathbf{P}^2(D)$是德萨格平面。在坐标图$z = 1$中，直线是$x = k$和$y = mx + k$，其中$m$在$x$的左边。

::: theorem thm:rpp-pappus-commutative (帕普斯与交换性) {lean="none: the proof is long and is left to a later pass"}
设$D$为一个除环。$\mathbf{P}^2(D)$中帕普斯定理成立，当且仅当$D$可交换。
:::

::: proof
若$D$可交换，则它是一个域，@thm:rpp-pappus适用。现在设$a, c \in D$，且$ac \ne ca$。那么$a$和$c$既不是$0$也不是$1$，并且$a \ne c$。在坐标图$z = 1$中，取直线$\ell$为$x$轴，直线$m$为$y$轴，则
$$A_1 = (1, 0),\ A_2 = (a, 0),\ A_3 = (c, 0), \qquad B_1 = (0, 1),\ B_2 = (0, a^{-1}),\ B_3 = (0, c^{-1}).$$
对于$p, q \ne 0$，经过$(p, 0)$和$(0, q)$的直线是$y = -qp^{-1}x + q$。它的斜率是$-qp^{-1}$，且经过直线$z = 0$上的点$[1 : -qp^{-1} : 0]$。

直线$A_1 B_2$和$A_2 B_1$的斜率都是$-a^{-1}$，所以$C_{12} = [1 : -a^{-1} : 0]$。同样，$C_{13} = [1 : -c^{-1} : 0]$。这是直线$z = 0$上两个不同的点，所以过它们的直线是$z = 0$。直线$A_2 B_3$和$A_3 B_2$的斜率分别为$-c^{-1}a^{-1} = -(ac)^{-1}$和$-a^{-1}c^{-1} = -(ca)^{-1}$。两者不同，所以这两条线在仿射图中相交，且$C_{23}$不在$z = 0$上。帕普斯定理不成立。
:::

在四元数上取$a = i$和$c = j$。因此，四元数上的$\mathbf{P}^2$是一个德萨格平面，但不是帕普斯平面。

::: remark rem:rpp-coordinatization (从除环出发的平面)
还有更多结论。每个德萨格平面都同构于$\mathbf{P}^2(D)$，其中$D$是某个除环@hilbert1902。因此，由@thm:rpp-hessenberg和@thm:rpp-pappus-commutative可知，帕普斯平面正是域上的平面$\mathbf{P}^2(F)$。约瑟夫·韦德伯恩于1905年证明，每个有限除环都可交换@wedderburn1905。所以，在有限平面中，德萨格定理蕴含帕普斯定理，有限德萨格平面正是平面$\mathbf{P}^2(\mathbb{F}_q)$。
:::

::: check chk:rpp-desargues-pappus
1. 德萨格定理的构型有多少个点和多少条直线（把$O$和直线$PQR$也算在内）？
2. 在@thm:rpp-desargues的证明中，设$o = (0, 0, 1)$，$a = (1, 0, 1)$和$b = (0, 1, 1)$。求点$P$。
3. 在四元数的$\mathbf{P}^2$中，对$a = i$和$c = j$，求@thm:rpp-pappus-commutative的证明中直线$A_2 B_3$和$A_3 B_2$的斜率。
:::
