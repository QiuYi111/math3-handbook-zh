---
title: 该定理
---

## 分次环

这些数$i_p(F, G)$来自局部环。它们的和来自整个平面的一个环，即分次环$S/(F, G)$，其中$S = k[x, y, z]$。我们用$S_m$表示次数为$m$的齐次式连同$0$，用$S_m = 0$表示$m < 0$。

::: lemma lem:bzt-graded (二曲线的分次环）{lean="none: S/(F, G 各分次部分的维数) need the Koszul exact sequence of two forms without a common factor, which Mathlib does not give for graded pieces"}
设$F, G \in S$是次数为$d, e \ge 1$且无公因式的齐次式，且$A = S/(F, G)$。

1. 对所有$m \ge d + e - 2$，$\dim_k A_m = de$。
2. 设$L$是线性形式，使得$F$、$G$和$L$在$\mathbb{P}^2$中没有公共零点。如果$H \in S$且$LH \in (F, G)$，那么$H \in (F, G)$。
:::

::: proof
*第一部分.* 对$C \in S_{m - d - e}$和$(P, Q) \in S_{m - d} \times S_{m - e}$，考虑映射
$$ 0 \longrightarrow S_{m - d - e} \xrightarrow{\ C \,\mapsto\, (CG, -CF)\ } S_{m - d} \times S_{m - e} \xrightarrow{\ (P, Q) \,\mapsto\, PF + QG\ } S_m \longrightarrow A_m \longrightarrow 0 . $$ {#eq:bzt-koszul}
这个序列是正合的。如果$PF + QG = 0$，那么$G$整除$PF$，从而$G$整除$P$。取$P = CG$，就得到$Q = -CF$。其余部分由定义推出。

令$D(j) = \frac{1}{2}(j + 1)(j + 2)$。那么对所有$j \ge -2$，$\dim S_j = D(j)$，因为$D(-1) = D(-2) = 0$。当$m \ge d + e - 2$时，这四个次数都至少为$-2$，所以
$$ \dim A_m = D(m) - D(m - d) - D(m - e) + D(m - d - e) . $$
在这个表达式中，$D$的常数项和一次项相互抵消。其中$\frac{1}{2}j^2$这一项给出$\frac{1}{2}\bigl(m^2 - (m - d)^2 - (m - e)^2 + (m - d - e)^2\bigr) = de$。

*第二部分.* 选取坐标，使$L = z$，并记$P_0 = P(x, y, 0)$为$P \in S$。令$zH = PF + QG$。那么在$k[x, y]$中，$P_0F_0 + Q_0G_0 = 0$。齐次式$F_0$和$G_0$在$\mathbb{P}^1$中没有公共零点。因此两者都非零，因为另一个有零点，并且它们没有公因式。所以存在$C \in k[x, y]$，使得$P_0 = CG_0$和$Q_0 = -CF_0$。令$P' = P - CG$和$Q' = Q + CF$。那么$P'F + Q'G = zH$，且$P'_0 = Q'_0 = 0$。于是$z$同时整除$P'$和$Q'$，且$H = (P'/z)F + (Q'/z)G$。
:::

对两条三次曲线，当$m = 0, 1, 2, \dots$时，$\dim A_m$为$1, 3, 6, 8, 9, 9, 9, \dots$。数$9$从$m = 4 = d + e - 2$开始出现，并一直保持不变。

## 计数

本章的主要结果是**射影平面曲线的贝祖定理**。

::: theorem thm:bzt-bezout (贝祖) {lean="none: Mathlib has no intersection numbers of plane curves with their sum over the points of P^2, so Bezout's theorem has no statement there"}
设$F, G \in k[x, y, z]$是次数为$d, e \ge 1$且无公因式的齐次式。允许有重因式，特征任意。那么$F$与$G$在$\mathbb{P}^2$中只有有限个公共点，且
$$ \sum_{p \in \mathbb{P}^2} i_p(F, G) = de . $$
:::

为了证明，我们选取一条无穷远直线，使它不经过任何公共点。那么仿射环$k[x, y]/(f, g)$能看到所有这些点。我们把它与各分次部分$A_m$比较，并把它分解成局部环。

::: proof
*公共点只有有限个。* 去齐次化后的$f$和$g$没有公因式（@lem:pvar-homogenization），所以$V(f, g)$是有限的（@prop:avar-plane-closed）。另外两个仿射部分也是如此。

*不经过这些点的直线。* 在给定点处为零的线性形式，在线性形式空间$k^3$中构成一个平面。域$k$是无限的，所以有限多个平面不能覆盖$k^3$。因此存在线性形式$L$，它在任何公共点处都不为零。公式两边与坐标无关，所以可以假设$L = z$。

*仿射环。* 令$B = k[x, y]/(f, g)$。对$m \ge d + e - 2$，考虑线性映射
$$ \varphi_m : A_m \to B , \qquad H \mapsto H(x, y, 1) . $$
它是单射。因为如果$H(x, y, 1) = af + bg$，那么乘以$z$的高次幂，就得到$z^rH = PF + QG$，其中$P, Q \in S$。使用$r$次@lem:bzt-graded的第二部分，得到$H \in (F, G)$。因此$\varphi_m$的像$B_m$的维数是$de$。由于$H$和$zH$有相同的像，所以$B_m \subseteq B_{m + 1}$，从而所有$B_m$都相等。每个多项式都可以写成$H(x, y, 1)$，其中$H$是某个高次齐次式。所以$B = B_m$且$\dim_k B = de$。

*局部环。* 由于$\dim_k B$是有限的，$B$是阿廷环（@prop:nart-finite-algebra），并且它是其各极大理想处局部化的乘积（@thm:nart-structure）。$B$的极大理想对应于点$p \in V(f, g)$（@thm:avar-dictionary）。局部化与取商交换，因此
$$ k[x, y]/(f, g) \;\cong\; \prod_{p \in V(f, g)} \mathcal{O}_p/(f, g)\mathcal{O}_p . $$ {#eq:bzt-product}
左边的维数是$de$。右边是这些数$i_p(F, G)$的和。在其他所有点处，这个数是$0$。
:::

所以两条曲线必相交，公共点至多有$de$个。次数分别为$d$和$e$的两条曲线，若公共点多于$de$个，则它们有公共分支。

乘积公式@eq:bzt-product对每一对满足以下条件的$f, g$成立：它们的公共点都不在无穷远直线上。它说明的不只是个数：我们可以在每个公共点处选取一个模$(f, g)$的值，并且存在一个多项式同时取到这些值。我们在@sec:bzt-noether中用到这一点。

::: pitfall pit:bzt-points (少于乘积的点数)
该定理按重数计数，而且这些点可以在无穷远处。曲线$yz^3 = x^4$和$yz^3 = x^4 + y^4$的次数为$4$。在公共点处有$y = 0$，然后有$x = 0$。所以只有一个公共点，其重数为$16$。
:::

## 利用结果式证明

较早的证明通过消去一个变量来证明，并说明如何求出这些点。设点$[0 : 1 : 0]$不在$F$上，也不在$G$上。这可以通过坐标变换做到，因为有限条曲线不能覆盖$\mathbb{P}^2$。于是
$$ F = \alpha y^d + a_1y^{d - 1} + \dots + a_d , \qquad G = \beta y^e + b_1y^{e - 1} + \dots + b_e , $$
其中$\alpha, \beta \in k$且不为$0$，线性形式$a_i, b_i \in k[x, z]$的次数为$i$或$0$。设$R(x, z) = \operatorname{Res}_y(F, G)$为关于$y$的结式（A5,@def:splf-resultant）。它是西尔维斯特矩阵（A5,@exr:splf-sylvester）的行列式，因而是系数$a_i$和$b_i$的多项式。经过$[0 : 1 : 0]$的直线就是满足$[a : c] \in \mathbb{P}^1$的直线$cx = az$。

::: proposition prop:bzt-resultant (结果式的根) {lean="none: Mathlib has the resultant of two polynomials, but not its homogeneous form in two variables with the orders of its zeros as sums of intersection numbers"}
设$F, G \in k[x, y, z]$为次数是$d, e \ge 1$且没有公因式的形式，并设$[0 : 1 : 0]$不在其中任何一个上。则$R = \operatorname{Res}_y(F, G)$是关于$x$和$z$的非零形式，次数为$de$。它在$[a : c]$处的零点阶数为$\sum_p i_p(F, G)$，其中$p$遍历直线$cx = az$上的各点。
:::

::: proof
*次数。*$k(x, z)$中关于$y$的任一正次数公因式，都可以取成$k[x, z][y]$中的本原多项式。那么它在$k[x, y, z]$中同时整除$F$和$G$（A4,@lem:pring-divides-primitive），这是不允许的。因此$F$和$G$在$y$中没有公共根，并且$R \ne 0$。在$k(x, z)$的一个扩域中，设$\xi_1, \dots, \xi_d$为$F$的根，$\eta_1, \dots, \eta_e$为$G$的根。对一个新的变量$t$，有$F(tx, y, tz) = t^dF(x, y/t, z)$。所以$F(tx, y, tz)$的根是$t\xi_i$，同样可得$t\eta_j$。因此
$$ R(tx, tz) = \alpha^e\beta^d\prod_{i, j}(t\xi_i - t\eta_j) = t^{de}R(x, z) . $$

*阶。* 设$c \ne 0$；情形$a \ne 0$与$x$、$z$互换时相同。我们可以取$c = 1$。把$x$换成$x + az$，会固定$[0 : 1 : 0]$，并把直线移到$x = 0$。于是设$a = 0$，令$z = 1$，并令$f, g \in k[x][y]$为去齐次化后的多项式。设$\Lambda = k[x]_{(x)}$，这是一个以$x$为素元的主理想整环。由于$\alpha$是单位，$M = \Lambda[y]/(f)$是自由$\Lambda$-模，基为$1, y, \dots, y^{d - 1}$。设$\mu : M \to M$为乘以$g$的映射。乘以$y$的特征多项式为$f/\alpha$，其根$\xi_i$满足$z = 1$。所以$\det \mu = \prod_i g(\xi_i)$，并且
$$ R(x, 1) = \alpha^e \det \mu . $$

由Smith标准形（A4,@thm:snf-smith），$M$有两组基，使$\mu$在这两组基下为对角矩阵，对角元为$u_ix^{n_i}$和单位$u_i$。没有对角元是$0$，因为$\det \mu \ne 0$。因此$R(x, 1)$在$0$处的阶为$\sum n_i$。这也是$M/gM$的维数，而它是一些空间$\Lambda/(x^{n_i})$的和。

环$M/gM = \Lambda[y]/(f, g)$有有限维数，且$x$的某次幂在其中为$0$。因此它的极大理想属于直线$x = 0$上$f$与$g$的公共点$p$，并在这些点处的局部化是$\mathcal{O}_p/(f, g)$。由@thm:nart-structure可知，其维数等于这条直线上的数$i_p(f, g)$之和。
:::

次数为$de$的形式的各零点阶数之和为$de$。这就再次证明了@thm:bzt-bezout。

::: example ex:bzt-ellipses (两个椭圆)
设$k = \mathbb{C}$，取@ex:pvar-two-ellipses中的二次曲线$F = x^2 + 4y^2 - 4z^2$和$G = 4x^2 + y^2 - 4z^2$。在$y$中，它们是$4y^2 + a$和$y^2 + b$，其中$a = x^2 - 4z^2$、$b = 4x^2 - 4z^2$。第一个方程的根为$\pm\eta$，其中$\eta^2 = -a/4$。所以结式为
$$ R = 4^2\,(\eta^2 + b)^2 = (4b - a)^2 = 9(5x^2 - 4z^2)^2 . $$
它在$x = \pm 2/\sqrt{5}$处的零点阶为$2$。每个这样的零点上方有两个公共点，各重数为$1$（@fig:bzt-resultant）。在特征$5$下，结式为$9 \cdot 16z^4$，所有公共点都在直线$z = 0$上。
:::

::: figure fig:bzt-resultant {fig=g7-bzt-resultant width=0.66}
两个椭圆，下方是它们的结式$9(5x^2 - 4)^2$的图象，位于它自己的轴上。它的两个二重根各自位于两个公共点的下方。
:::

::: check chk:bzt-theorem
1. 两条没有公因式的四次曲线在同一点$p$处都有结点，各有四条互不相同的切线。它们最多还能在多少个其他点相交？
2. @thm:bzt-bezout的证明在哪里用到了$F$和$G$没有公因式？
3. 计算$y - x^2$和$y^2 - x^3$的$\operatorname{Res}_y$。为什么它的次数不等于$2 \cdot 3$？缺少哪个点？
:::
