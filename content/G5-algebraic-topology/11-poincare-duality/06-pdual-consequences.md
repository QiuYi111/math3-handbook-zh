---
title: 对偶性的后果
---

本节推导出@thm:pdual-closed的结论。上同调在互补维度之间通过杯积配对，且该配对是完美的。它给出了贝蒂数的对称性、奇维流形的欧拉示性数、交积形式以及$\mathbb{C}P^n$的环结构。

设$M$为闭$n$维流形。每个紧流形的同调群都是有限生成的[@hatcher2002，推论A.8和A.9]。因此，@def:shom-betti的贝蒂数$b_k = b_k(M)$有定义，且对每个域$F$，$H_k(M; F)$的维数有限。

## 配对

由@prop:pdual-cap-cup的第2部分可知，$\langle a \smile b, [M] \rangle = \langle b, a \frown [M] \rangle$。因此，杯积的配对是对偶映射后接求值。

::: theorem thm:pdual-pairing (杯积配对) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$M$为一个闭的$R$-定向$n$-流形，考虑
$$ H^k(M; R) \times H^{n-k}(M; R) \to R , \qquad (a, b) \mapsto \langle a \smile b, [M] \rangle . $$ {#eq:pdual-pairing}
1. 若$R$是域，则配对是非退化的。对每一个$a \ne 0$，存在$b$使得$\langle a \smile b, [M] \rangle \ne 0$成立，且对每一个$b \ne 0$，存在$a$具有相同的性质。
2. 若$R = \mathbb{Z}$，设$\mathcal{T}^k$为$H^k(M)$的挠子群。则该配对诱导出$H^k(M) / \mathcal{T}^k$与$H^{n-k}(M) / \mathcal{T}^{n-k}$之间的配对。其在任意两个基下的矩阵为方阵，行列式为$\pm 1$。
:::

::: proof
1. 设 $a \ne 0$。则 $D a = a \frown [M] \ne 0$由 @thm:pdual-closed得出。余链 $\operatorname{Hom}(C_k(M), R)$是 $C_k(M; R)$上的 $R$-线性映射，且向量空间精确序列的对偶仍是精确序列。因此，求值映射 $H^{n-k}(M; R) \to \operatorname{Hom}_R(H_{n-k}(M; R), R)$是同构，且存在某个 $b$满足 $\langle b, D a \rangle \ne 0$。对于另一侧，$a \smile b = \pm b \smile a$由 @thm:cup-commutative得出，同样的论证也适用于 $b$。
2. 一个挠类在循环上的值是$\mathbb{Z}$中的挠元，因此它是$0$。故配对可传到商群上。由@eq:coh-uct-z，求值给出同构$H^{n-k}(M) / \mathcal{T}^{n-k} \cong \operatorname{Hom}(H_{n-k}(M), \mathbb{Z})$。每个到$\mathbb{Z}$的同态都消去$H_{n-k}(M)$中的挠元。由@thm:pdual-closed，$D$诱导出同构$H^k(M) / \mathcal{T}^k \cong H_{n-k}(M) / \text{torsion}$。二者合起来给出从$H^{n-k}(M) / \mathcal{T}^{n-k}$到$\operatorname{Hom}(H^k(M) / \mathcal{T}^k, \mathbb{Z})$的同构$b \mapsto (a \mapsto \langle b, D a \rangle)$。这两个群都是同秩的自由群。在基下，该映射的矩阵就是配对的矩阵；而一个给出$\mathbb{Z}^r$同构的整数矩阵，其行列式为$\pm 1$。
:::

第1部分对每个满足$F = \mathbb{Z}/2$的闭流形成立。在$\mathbb{R}P^2$上，配对$H^1 \times H^1 \to \mathbb{Z}/2$的矩阵是$(1)$，因此$\alpha \smile \alpha \ne 0$，这与@ex:cup-rp2一致。

## 贝蒂数与欧拉示性数

::: corollary cor:pdual-betti-symmetry (贝蒂数的对称性) {lean="none: the proof needs Poincaré duality, which Mathlib does not have"}
设$M$为闭连通可定向$n$维流形。则对每个$k$，$b_k = b_{n-k}$，且$H_k(M)$与$H_{n-k-1}(M)$的挠子群同构。对每个闭流形$M$，$\dim H_k(M; \mathbb{Z}/2) = \dim H_{n-k}(M; \mathbb{Z}/2)$。
:::

::: proof
设$T_j$为$H_j(M)$的挠子群。由@thm:pdual-closed和@eq:coh-uct-z可知，
$$ H_k(M) \cong H^{n-k}(M) \cong \mathbb{Z}^{b_{n-k}} \oplus T_{n-k-1} . $$
有限生成阿贝尔群是其挠子群与一个自由群的直和，且两者都在同构意义下唯一确定。因此$b_k = b_{n-k}$和$T_k \cong T_{n-k-1}$。最后一条结论由@thm:pdual-closed取$\mathbb{Z}/2$并结合@thm:pdual-pairing证明中的域情形得出。
:::

对闭连通可定向$3$维流形，这给出$H_3 \cong \mathbb{Z}$，$H_2 \cong \mathbb{Z}^{b_1}$，以及$H_0 \cong \mathbb{Z}$。所有挠元都在$H_1$中。透镜空间$L(m, r)$有$H_\bullet = \mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$。对$\mathbb{R}P^2$，群$\mathbb{Z}, \mathbb{Z}/2, 0$不具有这种对称性，但$1, 1, 1$在$\mathbb{Z}/2$上的维数具有。

::: example ex:pdual-three-torus (三维环面)
由@prop:cup-tn可知，$H^*(T^3)$的基为$1$；$\alpha_1, \alpha_2, \alpha_3$；$\alpha_{23}, \alpha_{13}, \alpha_{12}$；$\alpha_{123}$，其中$\alpha_{jk} = \alpha_j \alpha_k$。因此$H^3(T^3) \cong \mathbb{Z}$。由@eq:coh-uct-z可知，$H^3(T^3)$是$\mathbb{Z}^{b_3}$与$H_2(T^3)$的挠子群之和。故$b_3 = 1$，且由@thm:pdual-top-homology的第2部分可知，$T^3$可定向。选取满足$\langle \alpha_{123}, [T^3] \rangle = 1$的定向。

贝蒂数为$1, 3, 3, 1$，正如@cor:pdual-betti-symmetry所要求的。@thm:pdual-pairing的配对$H^1 \times H^2 \to \mathbb{Z}$将$(a, b)$映为$\langle a \smile b, [T^3] \rangle$。乘积$\alpha_i \alpha_j \alpha_k$在有两个指标相等时为$0$，因为$\alpha_i^2 = 0$。否则它为$\pm \alpha_{123}$，且每交换两个相邻指标，符号改变一次。因此
$$ \alpha_1 \alpha_{23} = \alpha_{123} , \qquad \alpha_2 \alpha_{13} = - \alpha_{123} , \qquad \alpha_3 \alpha_{12} = \alpha_{123} . $$
在基$\alpha_1, \alpha_2, \alpha_3$和$\alpha_{23}, \alpha_{13}, \alpha_{12}$下，配对的矩阵是对角矩阵，对角元为$1, -1, 1$。其行列式为$-1$，因此该配对是幺模的，正如@thm:pdual-pairing所述。对偶映射将$H^2$的基$\alpha_{23}, \alpha_{13}, \alpha_{12}$映为$H_1(T^3)$的基，将$H^1$的基$\alpha_1, \alpha_2, \alpha_3$映为$H_2(T^3)$的基。
:::

闭流形的欧拉示性数为$\chi(M) = \sum_k (-1)^k b_k$。由@thm:cell-euler-invariance可知，当$M$是有限CW复形时，它就是@def:cell-euler的个数。

::: proposition prop:pdual-odd-euler (奇数维) {lean="none: the proof needs Poincaré duality, which Mathlib does not have"}
设$M$为一个闭的$n$维流形。则$\chi(M) = \sum_k (-1)^k \dim H_k(M; \mathbb{Z}/2)$。若$n$为奇数，则$\chi(M) = 0$。
:::

::: proof
设$t_k$为$H_k(M)$中偶数阶循环直和项的个数。由@thm:coh-uct-homology可知，$H_k(M; \mathbb{Z}/2)$是$H_k(M) \otimes \mathbb{Z}/2$与$\operatorname{Tor}(H_{k-1}(M), \mathbb{Z}/2)$的直和，二者维数分别为$b_k + t_k$和$t_{k-1}$。在交错和中，每个$t_k$以符号$(-1)^k$出现一次，又以符号$(-1)^{k+1}$出现一次，因此$t_k$两两抵消。现在设$n$为奇数，且$d_k = \dim H_k(M; \mathbb{Z}/2)$。则由@cor:pdual-betti-symmetry有$d_k = d_{n-k}$，且$(-1)^{n-k} = - (-1)^k$。因此$k$和$n - k$的项两两抵消，和为$0$。
:::

证明无需考虑定向。例如，$\mathbb{R}P^3$有$b_\bullet = 1, 0, 0, 1$和$\chi = 0$，并且每个闭的$3$维流形都有$\chi = 0$。在偶数维时没有这样的规则：$\chi(S^2) = 2$和$\chi(T) = 0$。

## 相交形式

设$M$为偶数维$n = 2m$的闭定向流形，设$\mathcal{T}^m$为$H^m(M)$的挠子群。

::: definition def:pdual-intersection-form (相交形式) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
$M$的**相交形式**是双线性形式
$$ Q_M \colon H^m(M) / \mathcal{T}^m \times H^m(M) / \mathcal{T}^m \to \mathbb{Z} , \qquad Q_M(a, b) = \langle a \smile b, [M] \rangle . $$ {#eq:pdual-intersection-form}
:::

由@thm:cup-commutative，$Q_M(b, a) = (-1)^{m^2} Q_M(a, b) = (-1)^m Q_M(a, b)$。所以当$m$为偶数时，$Q_M$是对称的。当$m$为奇数时，$2 \, Q_M(a, a) = 0$，所以$Q_M$是交替的（@def:form-alternating）。由@thm:pdual-pairing，其矩阵的行列式为$\pm 1$：该形式是幺模的。改变定向会改变$Q_M$的符号。当$m$为偶数时，$Q_M$在$\mathbb{R}$上的符号差（@def:form-signature）等于$M$的符号差$\sigma(M)$。

这个名字来自曲线。在环面上，$\alpha$和$\beta$与环路$a$和$b$对偶。由@prop:cup-surfaces，$Q_T(\alpha, \beta) = 1$，所以
$$ Q_T = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} . $$
两条曲线相交一次，如@fig:pdual-intersection-torus和@fig:cup-intersection所示。一般而言，$Q_M(a, b)$以带符号的方式计算与$a$和$b$对偶的两个闭链的交叉点数，但本章不证明这一点。

::: figure fig:pdual-intersection-torus {fig=g5-pdual-intersection-torus width=0.75}
把环面看成对边粘合的方形。曲线$a$和$b$相交一次。在$a$和$b$的对偶基$\alpha$、$\beta$下，$Q_T$的矩阵行列式为$1$。
:::

对于曲面$M_g$，@prop:cup-surfaces给出块矩阵，其对角线上有$g$个块$Q_T$。曲线$a_i$和$b_i$相交一次，不同柄上的曲线不相交（@fig:pdual-genus-two-form）。在域上，@thm:form-symplectic-basis说明每个非退化的交替形式都有这种形状的矩阵。对于$\mathbb{C}P^2$，下面的@prop:pdual-cpn表明$x^2$生成$H^4$，所以取$\langle x^2, [\mathbb{C}P^2] \rangle = 1$的定向时有$Q_{\mathbb{C}P^2} = (1)$，进而有$\sigma(\mathbb{C}P^2) = 1$。

::: figure fig:pdual-genus-two-form {fig=g5-pdual-genus-two-form width=0.85}
亏格为$2$的曲面，带有曲线$a_1$、$b_1$、$a_2$、$b_2$。每条$a_i$与$b_i$相交一次，其他各对曲线不相交。相交形式的矩阵有两个块。
:::

::: algorithm alg:pdual-pairing (配对矩阵)
1. 输入：以有序单纯复形给出的闭曲面，以及模数$\ell$，其中当$\mathbb{Z}$时$\ell = 0$
2. 用@alg:pdual-orient找出基本类$z$；若$\ell = 0$且三角形无法一致定向，则停止
3. 计算次数为$1$的上循环$\alpha_1, \ldots, \alpha_r$，使其上同调类构成$H^1$的一组基
4. 对于每一对$(i, j)$，通过@alg:cup-aw计算$\alpha_i \smile \alpha_j$，并设$t_{i j} = (\alpha_i \smile \alpha_j)(z)$，再模$\ell$约化。
5. 返回矩阵$(t_{i j})$及其行列式
:::

`examples/G5/duality/duality.go`中的函数`Pairing`和`Det`按此算法进行。在环面上，当顶点数为$7$时，它们给出$\left( \begin{smallmatrix} 0 & -1 \\ 1 & 0 \end{smallmatrix} \right)$（在不同于$\alpha$、$\beta$的基下），行列式为$1$。在顶点数为$11$的亏格$2$曲面上，$4 \times 4$矩阵的行列式为$1$。在顶点数为$6$的$\mathbb{R}P^2$上，当$\ell = 0$时程序停止，而当$\ell = 2$时给出$(1)$。

## 射影空间的环

::: proposition prop:pdual-cpn (用对偶性求射影空间的环) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
1. $H^*(\mathbb{C}P^n) \cong \mathbb{Z}[x] / (x^{n+1})$，其中$x$是$H^2(\mathbb{C}P^n)$的生成元。
2. $H^*(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2[\alpha] / (\alpha^{n+1})$，其中$\alpha$是$H^1(\mathbb{R}P^n; \mathbb{Z}/2)$的生成元。
:::

::: proof
*第一部分.* 空间$\mathbb{C}P^n$是紧致豪斯多夫空间，集合$\{ z_i \ne 0 \}$是开集，且同胚于$\mathbb{C}^n$。所以它是闭的$2n$维流形。由@prop:cell-cpn，它在不超过$2n$的每个偶数维都有一个胞腔，其$2$维骨架为$\mathbb{C}P^1 = S^2$。其余胞腔的维数至少为$4$，所以由@prop:svk-higher-cells得$\pi_1(\mathbb{C}P^n) \cong \pi_1(S^2) = 1$。再由@prop:pdual-orientation-cover可知$\mathbb{C}P^n$可定向。由@prop:cell-cpn和@prop:coh-free-case，当$0 \le k \le n$时$H^{2k}(\mathbb{C}P^n) \cong \mathbb{Z}$，其他群为$0$。

我们对$n$归纳证明$x^k$生成$H^{2k}(\mathbb{C}P^n)$，其中$k \le n$。当$n = 1$时成立。设$n \ge 2$，并设$i \colon \mathbb{C}P^{n-1} \to \mathbb{C}P^n$为包含映射。它包含除最高维胞腔外的所有胞腔，所以$\mathbb{C}P^{n-1}$是$\mathbb{C}P^n$的$(2n-1)$维骨架。由@lem:cell-skeleta的第一部分，$H_j(\mathbb{C}P^n, \mathbb{C}P^{n-1})$当$j = 2n$时为$\mathbb{Z}$，否则为$0$。所以把@thm:coh-uct用于自由复形$C_\bullet(\mathbb{C}P^n, \mathbb{C}P^{n-1})$，可得当$j < 2n$时$H^j(\mathbb{C}P^n, \mathbb{C}P^{n-1}) = 0$。由该对的精确序列，$i^*$在不超过$2n - 2$的次数上是同构。它保持上积，所以由归纳法，当$k \le n - 1$时$x^k$生成$H^{2k}(\mathbb{C}P^n)$。现在$H^2$和$H^{2n-2}$都是$\mathbb{Z}$，没有挠，且@thm:pdual-pairing的第二部分说明它们的配对有$1 \times 1$矩阵，行列式为$\pm 1$。所以$\langle x \smile x^{n-1}, [\mathbb{C}P^n] \rangle = \pm 1$，且$x^n$生成$H^{2n}$。因此对所有$k \le n$，$x^k$生成$H^{2k}$，并且由$H^{2n+2} = 0$得$x^{n+1} = 0$。

*第二部分.* 与$\mathbb{C}P^n$类似，空间$\mathbb{R}P^n$是紧致豪斯多夫空间，集合$\{ x_i \ne 0 \}$是开集且同胚于$\mathbb{R}^n$，所以它是闭的$n$维流形。同样的归纳法适用于$\mathbb{R}P^{n-1} \subset \mathbb{R}P^n$、次数$0$到$n$之间@prop:coh-rpn的群$\mathbb{Z}/2$，以及@thm:pdual-pairing的第一部分，取$\mathbb{Z}/2$。空间$\mathbb{R}P^n$不一定可定向，但其$\mathbb{Z}/2$基本类由@thm:pdual-fundamental-class存在。由于$H^1 = \{ 0, \alpha \}$和$\alpha^{n-1} \ne 0$，非退化性给出$\alpha^{n-1} \smile \alpha \ne 0$。
:::

此证明仅使用上积与对偶，而不涉及第10.5节中@thm:cup-projective的几何内容。

::: proposition prop:pdual-wedge (一个不是流形的楔形体) {lean="none: the proof needs the cup product, which Mathlib does not have"}
$\mathbb{C}P^2$不同伦等价于$S^2 \vee S^4$。更一般地，$S^2 \vee S^4$不同伦等价于任何闭的$4$维流形。
:::

::: proof
设$X = S^2 \vee S^4$。它的群为$\mathbb{Z}$、$0$、$\mathbb{Z}$、$0$、$\mathbb{Z}$，与$\mathbb{C}P^2$相同。由@prop:cup-wedge，每个类$a \in H^2(X)$的平方都是某个$c \in H^2(S^2)$的$r^* (c \smile c)$，且$c \smile c \in H^4(S^2) = 0$。所以任意两个次数为$2$的类的乘积都是$0$。假设$X$同伦等价于闭的$4$维流形$M$。那么$M$连通，且$H_4(M) \cong \mathbb{Z}$，所以由@thm:pdual-top-homology可知$M$可定向。于是配对$H^2(M) \times H^2(M) \to \mathbb{Z}$在$\mathbb{Z} \times \mathbb{Z}$上是$0$，但由@thm:pdual-pairing，其行列式必须为$\pm 1$。这导致矛盾。特别地，$M = \mathbb{C}P^2$不可能。
:::

::: check chk:pdual-consequences
1. 求闭连通可定向$4$维流形$M$的所有贝蒂数，其中$b_1 = 1$，$b_2 = 3$，并求$\chi(M)$。
2. 写出矩阵$Q_{M_2}$并计算其行列式。
3. 在$n = 2$时对@prop:pdual-cpn的证明中，是哪个配对表明$x^2$生成$H^4(\mathbb{C}P^2)$？
:::
