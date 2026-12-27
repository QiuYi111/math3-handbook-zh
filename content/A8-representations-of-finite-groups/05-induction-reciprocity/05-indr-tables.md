---
title: 通过诱导得到特征表
---

线性特征很容易找到：它们来自阿贝尔商群$G/[G, G]$（@prop:rgal-linear-abelianization）。次数更大的特征更难找。从子群诱导可得到次数为$[G : H]\psi(1)$的特征，它们的范数说明它们离不可约特征有多远。本节用这种方法建立四个表。

## 交错群$A_4$

群$A_4$有四个共轭类$1$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$和$(1\ 3\ 2)$，大小依次为$1, 3, 4, 4$。$3$-轮换$(1\ 2\ 3)$和$(1\ 3\ 2)$在$A_4$中不共轭：$(1\ 2\ 3)$在$A_4$中的中心化子就是它生成的子群，所以它的共轭类有$12/3 = 4$个元素。由双换位构成的子群$V_4$是正规的，且$A_4/V_4 \cong C_3$由$(1\ 2\ 3)$的像生成。所以$A_4$有三个一维特征$1$、$\lambda$和$\bar\lambda$，它们在$V_4$上取$\lambda(1\ 2\ 3) = \omega$和$\lambda = 1$。

由@thm:chor-basis知，$A_4$有四个不可约特征；由@cor:chor-sum-squares知，第四个特征的次数为$d$，满足$12 = 3 + d^2$，所以$d = 3$。诱导可以找出它。设$\mu$是$V_4$的线性特征，在$(1\ 2)(3\ 4)$处取$\mu = 1$，在$(1\ 3)(2\ 4)$、$(1\ 4)(2\ 3)$处取$\mu = -1$。设$\psi = \operatorname{Ind}_{V_4}^{A_4}\mu$。$(1\ 2)(3\ 4)$的共轭类是三个双换位的集合，它包含在$V_4$中。由@thm:indr-induced-character知，
$$ \psi(1) = 3, \qquad \psi((1\ 2)(3\ 4)) = \tfrac{12}{4 \cdot 3}(1 - 1 - 1) = -1, $$
并且在$3$-轮换处$\psi = 0$。于是$\langle \psi, \psi \rangle = \frac{1}{12}(9 + 3) = 1$，所以$\psi$不可约。

| 共轭类 | $1$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 3\ 2)$ |
|---|---|---|---|---|
| 大小 | $1$ | $3$ | $4$ | $4$ |
| $1$ | $1$ | $1$ | $1$ | $1$ |
| $\lambda$ | $1$ | $1$ | $\omega$ | $\omega^2$ |
| $\bar\lambda$ | $1$ | $1$ | $\omega^2$ | $\omega$ |
| $\psi$ | $3$ | $-1$ | $0$ | $0$ |

群$A_4$在$\{1, 2, 3, 4\}$上是双传递的，因为$4$的稳定子$A_3$在$\{1, 2, 3\}$上是传递的。它的置换特征是$4, 0, 1, 1$，且由@thm:indr-doubly-transitive知$\pi - 1 = \psi$。同一个特征以两种方式出现。

## 从$A_4$到$S_4$

把$S_4$的五个不可约特征限制到$A_4$。两个线性特征都限制为$1$。特征$\chi_2 = 2, 0, 2, -1, 0$限制为$2, 2, -1, -1$，即$\lambda + \bar\lambda$。特征$\chi_3$和$\chi_3' = \operatorname{sgn} \cdot \chi_3$在偶置换上相同，且都限制为$\psi$。@fig:indr-s4-a4画出了这些限制。互反律从下往上读出它们：
$$ \operatorname{Ind}1 = 1 + \operatorname{sgn}, \qquad \operatorname{Ind}\lambda = \operatorname{Ind}\bar\lambda = \chi_2, \qquad \operatorname{Ind}\psi = \chi_3 + \chi_3'. $$

::: figure fig:indr-s4-a4 {fig=a8-indr-s4-a4 width=0.9}
$S_4$的不可约特征（上）和$A_4$的不可约特征（下），每条边对应限制的一个组成成分。每个重数都是$1$。两个特征$\lambda$和$\bar\lambda$只与$\chi_2$相连，而$\psi$与次数为$3$的两个特征都相连。
:::

箭头也可以反方向走。假设已知$A_4$的表，而不知道$S_4$的表。类公式给出$\operatorname{Ind}\lambda$在$S_4$的类上的值。$(1\ 2\ 3)$在$S_4$中的类有$8$个元素，全都在$A_4$中：四个取$\lambda = \omega$，四个取$\lambda = \omega^2$。所以
$$ \operatorname{Ind}\lambda((1\ 2\ 3)) = \tfrac{24}{12 \cdot 8}(4\omega + 4\omega^2) = -1, \qquad \operatorname{Ind}\lambda = 2, 0, 2, -1, 0. $$
它的范数是$\frac{1}{24}(4 + 3 \cdot 4 + 8) = 1$，所以它不可约。同样，$\operatorname{Ind}\psi = 6, 0, -2, 0, 0$的范数是$\frac{1}{24}(36 + 3 \cdot 4) = 2$。它是两个不可约特征之和，而所有次数的平方和迫使这两个特征的次数都为$3$。其中一个是对点的作用的$\pi - 1 = \chi_3$，另一个是$\operatorname{Ind}\psi - \chi_3$。利用$\operatorname{Ind}1 = 1 + \operatorname{sgn}$，从$A_4$诱导就得到$S_4$的整个表。

## 阿贝尔子群

::: proposition prop:indr-abelian-subgroup (度数与阿贝尔子群) {lean="none: the proof needs Frobenius reciprocity for representations and a linear constituent of the restriction to A, which is left to a later pass"}
设$A$是$G$的阿贝尔子群。则对每个$\chi \in \operatorname{Irr}(G)$，有$\chi(1) \le [G : A]$。
:::

::: proof
由@cor:indr-constituent知，对某个$\lambda \in \operatorname{Irr}(A)$，$\chi$是$\operatorname{Ind}_A^G\lambda$的一个组成成分。由@thm:rgal-abelian-degree-one知，$\lambda(1) = 1$。所以$\chi(1) \le [G : A]$。
:::

若群有一个指数为$2$的阿贝尔子群，则它的不可约特征标度数只有$1$和$2$。这涵盖了二面体群和$Q_8$。这个界往往远不紧：在$A_5$中，最大阿贝尔子群的阶为$5$，而界$12$远大于最大的度数$5$。

## 二面体群

设$D_n = \langle r, s \rangle$，其中$r^n = s^2 = 1$，$srs^{-1} = r^{-1}$，其阶为$2n$，并设$\zeta = e^{2\pi i/n}$。旋转构成循环子群$C_n = \langle r \rangle$，其指数为$2$，线性特征标为$\lambda_k(r^j) = \zeta^{jk}$，其中$k = 0, \dots, n - 1$。$r^j$在$D_n$中的共轭类是$\{r^j, r^{-j}\}$，共轭类公式给出$\operatorname{Ind}\lambda_k(r^j) = \zeta^{jk} + \zeta^{-jk}$，当$r^j = r^{-j}$时也成立。在反射处，有$\operatorname{Ind}\lambda_k = 0$。所以$\operatorname{Res}\operatorname{Ind}\lambda_k = \lambda_k + \lambda_{-k}$，由互反关系得$\langle \operatorname{Ind}\lambda_k, \operatorname{Ind}\lambda_k \rangle = \langle \lambda_k, \lambda_k + \lambda_{-k} \rangle$。当$2k \not\equiv 0 \pmod n$时，这是$1$，否则为$2$。这些值还表明$\operatorname{Ind}\lambda_k = \operatorname{Ind}\lambda_{-k}$。当$n$为奇数时，值$k = 1, \dots, (n - 1)/2$给出$(n - 1)/2$个度为$2$的不可约特征标。由互反关系，对$1 \le k < l \le (n - 1)/2$有$\langle \operatorname{Ind}\lambda_k, \operatorname{Ind}\lambda_l \rangle = \langle \lambda_k, \lambda_l + \lambda_{-l} \rangle = 0$，所以这些特征标互不相同。加上两个线性特征标，得$2 + 4 \cdot \frac{n - 1}{2} = 2n$。所以这就是全部。当$n$为偶数时，由@exr:indr-dihedral处理。

## 阶为20的群

设$F_{20}$是$\mathbb{Z}/5$上映射$x \mapsto ax + b$构成的群，其中$a \ne 0$。平移$x \mapsto x + b$构成正规子群$T \cong C_5$，而$a$给出同构$F_{20}/T \cong (\mathbb{Z}/5)^{\times}$，这是由$2$生成的阶为$4$的循环群。@fig:indr-f20展示了两个元素作用在五个点上的情况。

::: figure fig:indr-f20 {fig=a8-indr-f20 width=0.85}
群$F_{20}$作用在$\mathbb{Z}/5$的点上，画成五边形。左图：平移$x \mapsto x + 1$转动五边形，没有不动点。右图：映射$x \mapsto 2x$固定$0$，并按循环$1 \to 2 \to 4 \to 3 \to 1$移动其余的点。
:::

这些共轭类由共轭得到。用$x \mapsto cx$共轭$x \mapsto x + b$得到$x \mapsto x + cb$，所以四个非平凡平移构成一个共轭类。满足$a \ne 1$的映射$x \mapsto ax + b$固定点$b/(1 - a)$，并且通过平移与$x \mapsto ax$共轭。所以对每个$a \ne 1$，五个映射$x \mapsto ax + b$构成一个共轭类。这样得到五个共轭类：$\{1\}$，$4$个平移，以及$x \mapsto 4x$、$x \mapsto 2x$和$x \mapsto 3x$的共轭类，每个大小为$5$。

有四个线性特征标，来自$F_{20}/T \cong C_4$。记$a = 2^{\ell}$。则对$k = 0, 1, 2, 3$有$\chi_k(x \mapsto ax + b) = i^{k\ell}$。第五个特征标的度为$4$，因为$20 = 4 \cdot 1 + 16$。设$\theta$为$T$的特征标，满足$\theta(x \mapsto x + b) = \zeta^b$，其中$\zeta = e^{2\pi i/5}$。共轭类公式给出$\operatorname{Ind}_T^{F_{20}}\theta(1) = 4$，而在平移处
$$ \operatorname{Ind}\theta(x \mapsto x + 1) = \tfrac{20}{5 \cdot 4}(\zeta + \zeta^2 + \zeta^3 + \zeta^4) = -1. $$
其他的共轭类不与$T$相交，所以$\operatorname{Ind}\theta = 4, -1, 0, 0, 0$。它的范数为$\frac{1}{20}(16 + 4) = 1$，特征标表是完整的（@fig:indr-f20-table）。

::: figure fig:indr-f20-table {fig=a8-indr-f20-table width=0.95}
$F_{20}$的特征标表，按$1$、$x + 1$、$4x$、$2x$和$3x$的共轭类列出，类大小标在上方。四个线性特征标来自商群$C_4$，在$T$上为常数。最后一行由$T$诱导得到，在阴影格中$T$之外取值为$0$。
:::

群$F_{20}$在$\mathbb{Z}/5$上也是二重传递的。平移使它传递。固定$0$的稳定子群$\{x \mapsto ax\}$在其余四个点上传递。平移没有不动点，其他每个元素固定一个点。所以$\pi = 5, 0, 1, 1, 1$，且$\pi - 1 = 4, -1, 0, 0, 0$又是诱导特征标。@exr:indr-affine-p对$\mathbb{Z}/p$做同样的事情，其中$p$为素数。

::: check chk:indr-tables
1. 计算 $\operatorname{Ind}_{C_3}^{A_4}1$，其中 $C_3 = \langle (1\ 2\ 3) \rangle$，并将其分解。
2. 用@prop:indr-abelian-subgroup来限制$Q_8$的不可约特征标的度数。
3. 证明 $\operatorname{Ind}_T^{F_{20}}\theta^2 = \operatorname{Ind}_T^{F_{20}}\theta$。
:::
