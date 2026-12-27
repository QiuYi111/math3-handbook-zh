---
title: 商上的测度
---

旋转使球面$S^2$运动，平面运动使平面上的直线运动。二者都是空间$G/H$。何时$G/H$上存在被$G$保持的测度？它又如何与$\mu_G$和$\mu_H$相协调？

设$H$是$G$的闭子群，$\pi \colon G \to G/H$是到陪集空间的映射。由@thm:gsub-quotient可知，$G/H$是流形。若在$G/H$上的 Radon 测度$\lambda$满足对所有$g \in G$及所有 Borel 集$A$都有$\lambda(gA) = \lambda(A)$，则称它是$G$-不变的。设$C_c(M)$是$M$上连续实值函数的紧支撑空间。

## 在陪集上的积分

对于$f \in C_c(G)$，我们对陪集$gH$进行积分：
$$ f^H(gH) = \int_H f(gh) \, d\mu_H(h) . $$ {#eq:lhaa-fiber}
另一个陪集元素$gh'$给出相同的值，因为$\mu_H$是左不变的。

::: lemma lem:lhaa-fiber (余类上的积分) {lean="none: the proof is long and is left to a later pass"}
映射$f \mapsto f^H$是从$C_c(G)$到$C_c(G/H)$的线性映射。对每个$F \ge 0$∈$C_c(G/H)$，存在某个$f \ge 0$使得$f^H$成立。
:::

::: proof
设$S$是$f$的支撑集。若$g$保持在紧集$C$内，则只对紧集$C^{-1}S \cap H$中的$h$才有$f(gh) \ne 0$。在$C$上，函数$f(gh)$关于$g$连续，且关于该紧集中的$h$一致连续。因此$g \mapsto f^H(gH)$在$G$上连续，从而$f^H$在$G/H$上连续。其支撑集包含于$\pi(S)$。

设$F \in C_c(G/H)$的支撑集为$L$。$G$中闭包紧的开集在$\pi$下的像覆盖$L$，且只需有限多个。因此存在紧集$C \subseteq G$，使得$\pi(C) \supseteq L$。由@thm:rmk-urysohn-lch可知，存在$C_c(G)$中的函数$u \ge 0$，使得在$C$上$u = 1$。于是在$L$上$u^H > 0$。令$f(g) = u(g)F(gH)/u^H(gH)$在$u^H(gH) > 0$时成立，否则$f(g) = 0$。这是连续的，因为开集$\{u^H \circ \pi > 0\}$和$G \setminus \pi^{-1}(L)$覆盖$G$。它的支撑集包含于$u$的支撑集内。因子$F/u^H$在陪集上为常数，所以$f^H = Fu^H/u^H = F$。若$F \ge 0$，则$f \ge 0$。
:::

## 定理

::: theorem thm:lhaa-quotient-measure (商空间上的不变测度) {lean="none: the proof is long and is left to a later pass"}
设$H$是李群$G$的闭子群。$G/H$上存在$G$-不变的 Radon 测度$\lambda \ne 0$，当且仅当满足以下条件：
$$ \Delta_G(h) = \Delta_H(h) \qquad \text{for all } h \in H . $$ {#eq:lhaa-quotient-condition}
此时它在相差一个正因子的意义下唯一。取适当的因子后，对所有$f \in C_c(G)$及$G$上所有 Borel 函数$f \ge 0$，都有
$$ \int_G f \, d\mu_G = \int_{G/H} \Big( \int_H f(gh) \, d\mu_H(h) \Big) d\lambda(gH) . $$ {#eq:lhaa-weil}
:::

@eq:lhaa-weil是**魏尔积分公式**：我们先对纤维$gH$进行积分，然后对$G/H$进行积分（@fig:lhaa-fibres）。

::: proof
*必要性。* 设$\lambda \ne 0$是不变的。泛函$\Lambda(f) = \int f^H \, d\lambda$在$C_c(G)$上是正的，且不为$0$的倍数（@lem:lhaa-fiber）。将$f$左平移后它不变。由@thm:rmk-riesz可知，它是某个 Radon 测度的积分，而该测度是左 Haar 测度。因此可以将$\lambda$乘以一个正因子，使$\Lambda(f) = \int f \, d\mu_G$成立。对$f \in C_c(G)$来说，这就是@eq:lhaa-weil。它给出所有$F \in C_c(G/H)$的$\int F \, d\lambda$的值，因为存在$f$使得$F = f^H$。所以$\lambda$在相差一个因子的意义下唯一。

固定$k \in H$和$f \in C_c(G)$，使$\int f \, d\mu_G \ne 0$成立，并令$f_1(g) = f(gk^{-1})$。由@eq:lhaa-right-translate可知，在$G$和$H$中分别有$\int f_1 \, d\mu_G = \Delta_G(k)\int f \, d\mu_G$和$f_1^H = \Delta_H(k)f^H$。现在，由@eq:lhaa-weil对$f$和$f_1$可得$\Delta_G(k) = \Delta_H(k)$。

*充分性。* 我们希望把$\int f^H \, d\lambda$定义为$\int f \, d\mu_G$。为此必须证明$f^H = 0$蕴含$\int f \, d\mu_G = 0$。设$f^H = 0$且$\varphi \in C_c(G)$。函数$\varphi(g)f(gh)$在$G \times H$上连续且紧支撑，两个测度都是 σ-有限的。因此可以交换积分（@thm:fub-fubini）：
$$ 0 = \int_G \varphi(g)f^H(gH) \, dg = \int_H\!\int_G \varphi(g)f(gh) \, dg \, dh = \int_H \Delta_G(h)^{-1} \int_G \varphi(gh^{-1})f(g) \, dg \, dh . $$
最后一步用到@eq:lhaa-right-translate。我们再次交换积分。由条件，对$\Delta_G$可以写$\Delta_H$，并由@eq:lhaa-inversion对$H$写$\int_H \varphi(gh^{-1})\Delta_H(h)^{-1} \, dh = \varphi^H(gH)$。所以对所有$\varphi$都有$0 = \int_G f(g)\varphi^H(gH) \, dg$。由@thm:rmk-urysohn-lch和@lem:lhaa-fiber可知，存在$\varphi$，使它在紧集$\pi(\operatorname{supp} f)$上满足$\varphi^H = 1$。因此$\int f \, d\mu_G = 0$。

所以$f^H \mapsto \int f \, d\mu_G$是$C_c(G/H)$上的线性泛函。由@lem:lhaa-fiber可知它为正，且$G$保持它。由那里的唯一性，@thm:rmk-riesz的测度$\lambda$不变，且@eq:lhaa-weil对$f \in C_c(G)$成立。

*Borel 函数。* 设$A \subseteq G$是 Borel 集。由@thm:fub-tonelli在$G \times H$上可知，函数$g \mapsto \int_H 1_A(gh) \, dh$是 Borel 函数。它在陪集上为常数，并由@thm:gsub-bundle可知$\pi$有光滑局部截面，所以它是$G/H$上的 Borel 函数。因此@eq:lhaa-weil的右端在$f = 1_A$下是$A$上的测度。对紧集$A$，该测度有限，因为存在$f \in C_c(G)$使$1_A \le f$。所以它是 Radon 测度（@thm:rmk-regular），在$C_c(G)$上与$\mu_G$有相同的积分，且它是$\mu_G$。这给出了带因子$\ge 0$的示性函数之和的公式，并由单调极限推广到所有 Borel $f \ge 0$。
:::

::: figure fig:lhaa-fibres {fig=g12-lhaa-fibres width=1.0}
对映射$ax + b$和由平移$x \mapsto x + b$构成的子群$H$，此公式就是 Weil 公式。(a) $G$上紧支撑函数$f$的水平曲线。水平线是纤维$gH$。(b) 它沿纤维的积分$f^H$，是$a$的函数。按$da/a$对$f^H$积分，等于按$da \, db/a^2$对$f$积分。
:::

若$H$是紧的，则条件成立，因为此时两边在$H$上都为$1$。若$G$和$H$都是单模群，条件也成立。

::: example ex:lhaa-quotients (矩阵群的两个商空间)
**球面。** $O(n)$作用在$S^{n-1} = O(n)/O(n - 1)$上，且面积测度$\sigma$不变。所以在相差一个因子的意义下，它是唯一的不变测度。对$f = F \circ \pi$，由@eq:lhaa-weil得$\int_{O(n)} F(g\mathbf{e}_1) \, dg = \int F \, d\lambda$。因此，若$g$在$O(n)$中按$\mu_{O(n)}$随机取值，则它的第一列$g\mathbf{e}_1$是球面上的均匀点。

**没有测度的直线。** $SL(2, \mathbb{R})$作用在射影直线上，即$\mathbb{R}^2$中过$0$的直线所组成的集合。直线$\mathbb{R}\mathbf{e}_1$的稳定子$H$由满足$a \ne 0$的矩阵$h = \begin{pmatrix} a & b \\ 0 & 1/a \end{pmatrix}$组成。在带有基$\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$的$\mathfrak{h}$上，$\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$映射$\operatorname{Ad}(h)$的行列式为$a^2$。所以$\Delta_H(h) = a^{-2}$，但由@prop:lhaa-unimodular有$\Delta_G = 1$。射影直线上除了$0$之外，没有不变拉东测度。
:::

::: example ex:lhaa-lines (随机直线)
设$M$为平面上形如$x \mapsto Ax + v$的运动群，其中$A \in SO(2)$。直线由单位法向量$(\cos\varphi, \sin\varphi)$确定，其中$0 \le \varphi < \pi$，并配一个数$p \in \mathbb{R}$：
$$ \ell(p, \varphi) = \{ (x_1, x_2) : x_1\cos\varphi + x_2\sin\varphi = p \} . $$ {#eq:lhaa-line}
群$M$在直线集合上传递作用。测度$dp \, d\varphi$是不变的。绕$0$旋转角度$\alpha$会给$\varphi$加上$\alpha$。如果$\varphi$把$[0, \pi)$移走，就把$(p, \varphi)$换成$(-p, \varphi - \pi)$，这样测度保持不变。按$v$平移会给$p$加上$v_1\cos\varphi + v_2\sin\varphi$，并且不改变$\varphi$。所以它在每条直线$\varphi = \text{const}$上保持测度不变。

与以$0$为圆心、半径为$r$的圆盘相交的直线，正是满足$|p| \le r$的直线。它们的测度为$2r \cdot \pi$，即圆周的长度。对于边界曲线光滑的凸集，由@exr:lhaa-crofton可知，与它相交的直线测度等于该曲线的长度。因此，在与圆盘相交的直线中随机取一条，它也与圆盘内的凸集$B$相交的概率为$L(\partial B)/(2\pi r)$（@fig:lhaa-lines）。
:::

::: figure fig:lhaa-lines {fig=g12-lhaa-lines width=0.6}
六十条随机直线与半径为$1$的圆盘相交。$\varphi$在$[0, \pi)$上均匀分布，$p$在$[-1, 1]$上均匀分布。椭圆的半轴为$0.7$和$0.4$，长度为$3.52$。因此，一条直线与它相交的概率为$3.52/(2\pi) \approx 0.560$。这里，$60$条直线中有$36$条与它相交。
:::

::: check chk:lhaa-quotients
1. 设 $G = \mathbb{R}^2$ 和 $H = \mathbb{Z}^2$。环面 $G/H$ 上的$\lambda$是什么？@eq:lhaa-weil说明了什么？
2. 设$H$是$G$的闭正规子群。证明$G/H$有不变测度，因此$\Delta_G = \Delta_H$在$H$上成立。
3. 在半径为$r$的圆上选取两个均匀且独立的点，并用直线把它们连起来。这是否符合@ex:lhaa-lines中的规律？
:::
