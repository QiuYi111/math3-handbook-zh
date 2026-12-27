---
title: 小群的特征标表
---

## 循环群与直积

设$G = C_n = \langle g \rangle$且$\zeta = e^{2\pi i/n}$。每个类只有一个元素，由@thm:rgal-abelian-degree-one知$n$个不可约特征都是一维的。一维特征由它在$g$处的值决定，该值是$n$次单位根。所以特征是$\chi_j(g^k) = \zeta^{jk}$，其中$j = 0, \dots, n - 1$，而特征标表是矩阵$(\zeta^{jk})_{j,k}$。其加权表$U = n^{-1/2}(\zeta^{jk})$正是离散傅里叶变换的矩阵。

两个群的直积的特征标表是两表相乘。对$G$的特征$\chi$和$H$的特征$\psi$，设$\chi \times \psi$为$G \times H$上的函数$(g, h) \mapsto \chi(g)\psi(h)$。

::: proposition prop:ctab-direct-product (直积) {lean="none: the proof needs that the products of the irreducible characters of two groups are all the irreducible characters of their direct product, which is left to a later pass"}
$G \times H$的不可约特征正是$\chi \times \psi$，其中$\chi \in \operatorname{Irr}(G)$且$\psi \in \operatorname{Irr}(H)$，并且它们两两不同。
:::

::: proof
设$\chi$和$\psi$分别是$\rho$在$V$上的特征、以及$\sigma$在$W$上的特征。则$(g, h) \mapsto \rho(g) \otimes \sigma(h)$是$G \times H$在$V \otimes W$上的表示，且$\operatorname{tr}(A \otimes B) = \operatorname{tr}A \operatorname{tr}B$。所以$\chi \times \psi$是特征。对$G \times H$求和可拆成两个和的乘积，所以
$$ \langle \chi \times \psi, \chi' \times \psi' \rangle_{G \times H} = \langle \chi, \chi' \rangle_G\,\langle \psi, \psi' \rangle_H . $$
因此$\chi \times \psi$两两正交且范数为1，所以它们不可约且两两不同。在$G \times H$中的共轭分别作用在两个因子上，所以$G \times H$的类是类两两相乘得到的$C \times D$。类的个数等于特征$\chi \times \psi$的个数，而@thm:chor-basis表明没有别的不可约特征。
:::

所以$G \times H$的表是两个表的Kronecker积。@exr:ctab-klein以这种方式写出了$C_2 \times C_2$的表。

## 二面体群

设$D_n = \langle r, s : r^n = s^2 = 1,\ srs^{-1} = r^{-1} \rangle$，其阶为$2n$。由于$sr^ks^{-1} = r^{-k}$且$r(r^ks)r^{-1} = r^{k+2}s$，类如下所示。

- 当$n$为奇数时：$\{1\}$，对$1 \le k \le (n-1)/2$的每一对$\{r^k, r^{-k}\}$，以及全部$n$个反射。共$(n + 3)/2$个类。
- 当$n$为偶数时：$\{1\}$，$\{r^{n/2}\}$，对$1 \le k < n/2$的每一对$\{r^k, r^{-k}\}$，反射$r^{2k}s$，以及反射$r^{2k+1}s$。共$n/2 + 3$个类。

对易子$srs^{-1}r^{-1} = r^{-2}$表明$D_n' = \langle r^2 \rangle$。当$n$为奇数时，它是$\langle r \rangle$，指数为$2$，两个一维特征分别把$s$映为$\pm 1$，把$r$映为$1$。当$n$为偶数时，它的指数为$4$，四个一维特征把$r$和$s$各自独立地映为$\pm 1$。

对于$1 \le j < n/2$，设$\rho_j(r) = \operatorname{diag}(\zeta^j, \zeta^{-j})$，并设$\rho_j(s)$交换两个基向量。这些矩阵有关系式，其特征标为
$$ \psi_j(r^k) = 2\cos(2\pi jk/n), \qquad \psi_j(r^ks) = 0 . $$
写出$\psi_j(r^k) = \zeta^{jk} + \zeta^{-jk}$。则$|\psi_j(r^k)|^2 = 2 + \zeta^{2jk} + \zeta^{-2jk}$，且最后两项对$k$求和为$0$，因为$\zeta^{2j} \ne 1$。所以$\langle \psi_j, \psi_j \rangle = 2n/2n = 1$，且$\psi_j$不可约。$\psi_j(r) = 2\cos(2\pi j/n)$的值随范围内的$j$不同而不同。计数到此完成：当$n$为奇数时，有$2 + (n-1)/2$个特征标；当$n$为偶数时，有$4 + (n/2 - 1)$个。两者都等于共轭类的个数。作为验证，取平方得$2 + 4(n-1)/2 = 2n$和$4 + 4(n/2 - 1) = 2n$。

设$\varphi = (1 + \sqrt{5})/2$为黄金比，满足$\varphi^2 = \varphi + 1$。则$2\cos(2\pi/5) = \varphi - 1$和$2\cos(4\pi/5) = -\varphi$。@fig:ctab-dihedral给出$D_5$和$D_6$的表。

::: figure fig:ctab-dihedral {fig=a8-ctab-dihedral width=0.95}
左：$D_5$的表，含类$1$、$\{r, r^4\}$、$\{r^2, r^3\}$及五个反射。次数为$2$的两行在$r$和$r^2$处分别取值$\varphi - 1$和$-\varphi$，两种顺序各一。右：$D_6$的表，含四个一维行和两个次数为$2$的行。
:::

## 阶为8的两个群

群$D_4$和$Q_8$是阶为$8$的两个非交换群（@thm:cls-order-eight）。它们的表相同。

::: proposition prop:ctab-d4-q8 (D4 和 Q8 有相同的特征标表) {lean="none: the statement is a computation with a concrete character table, which is left to a later pass"}
群$D_4$和$Q_8$不同构。在类代表的对应$1 \leftrightarrow 1$，$r^2 \leftrightarrow -1$，$r \leftrightarrow i$，$s \leftrightarrow j$，$rs \leftrightarrow k$下，它们的特征标表相同。
:::

::: proof
群$D_4$有五个阶为$2$的元素，即$r^2$和四个反射。群$Q_8$只有一个，即$-1$。所以它们不同构。

设$G$为任一群，$z$为元素$r^2$或$-1$。两种情形下都有$Z(G) = \{1, z\}$，且类为$\{1\}$、$\{z\}$和三个类$\{x, zx\}$。商群$G/Z(G)$的阶为$4$，而$r$和$s$的像，或$i$和$j$的像，是两个不同的阶为$2$的元素。循环群$C_4$只有一个阶为$2$的元素，所以商群为$C_2 \times C_2$。它是交换群，故$G' \subseteq Z(G)$；又因$G$非交换，故$G' \ne 1$。因此$G' = Z(G)$，由@prop:ctab-derived知$G$有四个一维特征标。它们是$C_2 \times C_2$的四个特征标的提升，且在类的对应下相匹配。

第五个特征标$\psi$满足$\psi(1)^2 = 8 - 4$，所以$\psi(1) = 2$。由4.2节的公式，对四个一维特征标$\lambda$有$\psi(g) = -\frac{1}{2}\sum_\lambda \lambda(g)$。在$z$处，每个$\lambda$都是$1$，所以$\psi(z) = -2$。在$g \notin Z(G)$处，和是$C_2 \times C_2$的四个特征标在非$1$元素处之和，由列正交性，其值为$0$。所以$\psi$在两个群中取值$2, -2, 0, 0, 0$。
:::

@fig:ctab-d4-q8给出共同的表。正方形平面给出$\psi$在$D_4$上的表示。对于$Q_8$，矩阵$i \mapsto \operatorname{diag}(i, -i)$和$j \mapsto \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$给出$\psi$，其中$k \mapsto \begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix}$。

::: figure fig:ctab-d4-q8 {fig=a8-ctab-d4-q8 width=0.95}
左：正方形，四分之一转$r$和一条镜像$s$。中：一张表，有两行类名，分别对应$D_4$和$Q_8$。右：单位$i, j, k$，满足$ij = k$，$jk = i$和$ki = j$。
:::

## 群 A4

由@prop:alt-class-split，因$C_{S_4}((1\ 2\ 3)) = \langle (1\ 2\ 3)\rangle \subseteq A_4$，$A_4$中八个$3$-轮换分成两个大小为$4$的类，即$(1\ 2\ 3)$的类和$(1\ 3\ 2)$的类。加上$\{1\}$和三个双换位，$A_4$有四个共轭类。克莱因群$V_4$是正规子群，且$A_4/V_4 \cong C_3$由$(1\ 2\ 3)$的像生成。设$\omega = e^{2\pi i/3}$。则$C_3$的三个特征标提升为$\chi_1 = 1$，并在$\chi_2((1\ 2\ 3)) = \omega$和$\chi_3((1\ 2\ 3)) = \omega^2$下得到$\chi_2$和$\chi_3$。两者在$V_4$上都为$1$。

最后一个特征标$\psi$满足$\psi(1)^2 = 12 - 3 = 9$，所以$\psi(1) = 3$。4.2节的公式给出$\psi(g) = -\frac{1}{3}(1 + \chi_2(g) + \chi_3(g))$。在$(1\ 2\ 3)$处为$-\frac{1}{3}(1 + \omega + \omega^2) = 0$，在$(1\ 2)(3\ 4)$处为$-1$。所以$\psi = 3, 0, -1, 0$。它是$S_4$的特征标$\pi - 1$限制到$A_4$所得；正四面体的旋转在$\mathbb{R}^3$上给出它。@fig:ctab-a4给出这张表。

::: figure fig:ctab-a4 {fig=a8-ctab-a4 width=0.95}
左：单位圆上的三次单位根$1, \omega, \omega^2$。右：$A_4$的表。除$1$外的两个一维行在两个$3$-轮换类上分别取值$\omega$和$\omega^2$，次数为$3$的行是$3, 0, -1, 0$。
:::

::: check chk:ctab-small
1. $D_8$有多少个共轭类？有多少个次数为$2$的特征标？
2. 证明$C_6 \cong C_2 \times C_3$给出的表与公式$\zeta^{jk}$给出的表相同，至多相差行和列的顺序。
3. $A_4$中哪些元素不与它们的逆元共轭？
:::
