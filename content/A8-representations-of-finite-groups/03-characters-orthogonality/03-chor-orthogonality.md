---
title: 正交关系
---

$S_3$的不可约特征为$1$、$\operatorname{sgn}$，以及平面表示的特征$2, 0, -1$。把每个共轭类按它的大小加权，即$1, 3, 2$，再逐行取乘积。于是得到$1 \cdot 1 + 3 \cdot (-1) + 2 \cdot 1 = 0$和$1 \cdot 2 + 3 \cdot 0 + 2 \cdot (-1) = 0$。本节解释这些零点。

## 内积

::: definition def:chor-inner-product (类函数的内积)
特征，更一般地，类函数$\varphi, \psi \in \mathcal{C}(G)$的**内积**（character inner product）定义为
$$ \langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_{g \in G}\varphi(g)\overline{\psi(g)}. $$
:::

::: lean def:chor-inner-product
:::

这是$\mathcal{C}(G)$上的埃尔米特内积，因为对任意$\varphi \ne 0$都有$\langle \varphi, \varphi \rangle = \frac{1}{|G|}\sum_g |\varphi(g)|^2 > 0$。它关于第一个变元是线性的，关于第二个变元是共轭线性的。A2中的@def:cip-hermitian-inner-product把线性变元放在第二位，所以这里的$\langle \varphi, \psi \rangle$在那里记为$\langle \psi, \varphi \rangle$。取类$C_1, \dots, C_r$，记号$\varphi(C)$表示它在$C$上的值，则
$$ \langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_{k=1}^{r}|C_k|\,\varphi(C_k)\overline{\psi(C_k)}. $$
对于特征$\psi$，由@prop:chor-basic得$\overline{\psi(g)} = \psi(g^{-1})$，所以$\langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_g \varphi(g)\psi(g^{-1})$。这个公式中没有共轭。

## 正交归一性

::: theorem thm:chor-orthogonality (正交关系)
设$\chi$和$\psi$分别是$G$的不可约表示$V$和$W$的特征。则$\langle \chi, \chi \rangle = 1$；当$V$和$W$不等价时，$\langle \chi, \psi \rangle = 0$。这些就是**正交关系**。
:::

::: proof
设$\rho$和$\sigma$分别为$V$和$W$在固定基下的矩阵，次数为$n$和$m$。对于线性映射$X: V \to W$，定义
$$ X^{\circ} = \frac{1}{|G|}\sum_{g \in G}\sigma(g)X\rho(g)^{-1}. $$
对$h \in G$，由$\sigma(h)X^{\circ}\rho(h)^{-1} = \frac{1}{|G|}\sum_g \sigma(hg)X\rho(hg)^{-1} = X^{\circ}$，因为当$g$取遍该范围时，$hg$也取遍$G$。所以$X^{\circ}$是缠绕映射。由@thm:rgal-modules可知，$V$和$W$是单$\mathbb{C}[G]$-模，且$X^{\circ}$是模同态。

假设$V$和$W$不等价。则由舒尔引理A6得$X^{\circ} = 0$，@thm:ssm-schur。取$X$为矩阵单位$E_{kj}$，在$(k, j)$位置为$1$，其余位置为$0$。则$X^{\circ}$的$(i, l)$位置的元素给出
$$ \frac{1}{|G|}\sum_{g}\sigma(g)_{ik}\,\rho(g^{-1})_{jl} = 0 \quad \text{for all } i, k, j, l. $$
取$k = i$和$l = j$，并对$i$和$j$求和。左边成为$\frac{1}{|G|}\sum_g \psi(g)\chi(g^{-1}) = \langle \psi, \chi \rangle$。所以$\langle \psi, \chi \rangle = 0$，其共轭$\langle \chi, \psi \rangle$也为$0$。

现在设$W = V$和$\sigma = \rho$。由A6，@prop:ssm-schur-closed，$X^{\circ} = cI$对某个数$c$成立，因为$\mathbb{C}$是代数闭域。$X^{\circ}$的每一项的迹都是$\operatorname{tr}X$，所以$nc = \operatorname{tr}X$。取$X = E_{kj}$，这给出$X^{\circ} = \frac{\delta_{kj}}{n}I$，其$(i, l)$位置的元素为
$$ \frac{1}{|G|}\sum_{g}\rho(g)_{ik}\,\rho(g^{-1})_{jl} = \frac{\delta_{kj}\delta_{il}}{n}. $$
取$k = i$和$l = j$，并对$i$和$j$求和。左边成为$\langle \chi, \chi \rangle$，右边成为$\sum_{i, j}\delta_{ij}/n = n/n = 1$。
:::

::: lean thm:chor-orthogonality
:::

证明比定理给出的更多：矩阵元素本身是正交的。@fig:chor-orthogonality验证了$S_3$的定理。平面特征的范数是$\frac{1}{6}(1 \cdot 4 + 3 \cdot 0 + 2 \cdot 1) = 1$。

::: figure fig:chor-orthogonality {fig=a8-chor-orthogonality width=0.95}
左：$S_3$的不可约特征，按$1$、$(1\ 2)$、$(1\ 2\ 3)$类排成行，上方标出类的大小$1, 3, 2$。右：内积矩阵$\langle \chi_i, \chi_j \rangle$，每项是三个乘积之和，按类大小加权后除以$6$。它是单位矩阵。
:::

## 重数

同样的平均方法给出了缠绕映射空间的维数。

::: proposition prop:chor-hom-dim (缠绕映射的维数)
设$V$和$W$是$G$的表示，则$\dim \operatorname{Hom}_G(V, W) = \langle \chi_V, \chi_W \rangle = \langle \chi_W, \chi_V \rangle$。
:::

::: proof
设表示$U$的矩阵为$\tau(g)$，令$p = \frac{1}{|G|}\sum_g \tau(g)$。则对每个$h$，有$\tau(h)p = p$，所以$p$将$U$映入$U^G$，且$p$固定$U^G$的每个向量。因此$p$是到$U^G$上的投影，且$\dim U^G = \operatorname{tr}p = \frac{1}{|G|}\sum_g \chi_U(g)$，这正是第二章的公式。由@thm:rgal-hom-invariants得$\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$。由@prop:chor-constructions知$\operatorname{Hom}(V, W)$的特征为$\overline{\chi_V}\chi_W$。所以$\dim \operatorname{Hom}_G(V, W) = \frac{1}{|G|}\sum_g \chi_W(g)\overline{\chi_V(g)} = \langle \chi_W, \chi_V \rangle$。这是实数，因此等于它的共轭$\langle \chi_V, \chi_W \rangle$。
:::

::: lean prop:chor-hom-dim
:::

由马斯克定理（第二章），每个表示$V$都是不可约表示的直和。设$W_1, \dots, W_k$不可约且两两不等价，特征为$\chi_1, \dots, \chi_k$，并设$V \cong W_1^{a_1} \oplus \dots \oplus W_k^{a_k}$。则由@prop:chor-constructions得$\chi_V = a_1\chi_1 + \dots + a_k\chi_k$。

::: corollary cor:chor-multiplicity (由特征求重数) {lean="none: the proof needs the decomposition of a representation into irreducible ones and the fact that the character determines the representation, which is left to a later pass"}
在这个分解中，$a_i = \langle \chi_V, \chi_i \rangle$。因此，在$V$的每一个分解中，等价于不可约$W$的项的个数是$\langle \chi_V, \chi_W \rangle$。
:::

::: proof
由@thm:chor-orthogonality，$\langle \chi_V, \chi_i \rangle = \sum_j a_j\langle \chi_j, \chi_i \rangle = a_i$。一个不可约$W$不等价于任何一个$W_i$，具有$\langle \chi_V, \chi_W \rangle = 0$，且出现$0$次。
:::

这个数是$W$在$V$中的重数，如同A6中的@prop:ssm-isotypic。这里它由对$G$的一次求和得到。

::: corollary cor:chor-determines (特征决定表示) {lean="none: the proof needs the decomposition of a representation into irreducible ones and the fact that the character determines the representation, which is left to a later pass"}
$G$的两个表示若有相同的特征，则它们等价。
:::

::: proof
设$V$和$V'$有相同的特征$\chi$。由@cor:chor-multiplicity，每个不可约表示$W$在两者中都以重数$\langle \chi, \chi_W \rangle$出现。所以两者都等价于同一个不可约表示的直和。
:::

这回答了第3.1节的问题。两个具有相同迹的$S_3$的表示是等价的，且矩阵$P$存在。该推论需要域$\mathbb{C}$：在特征为$p$的域上，$I_p$的迹为$0$，因此迹无法察觉重数。

::: theorem thm:chor-irreducibility (不可约性检验)
一个表示$V \ne 0$是不可约的，当且仅当$\langle \chi_V, \chi_V \rangle = 1$。
:::

::: proof
由上面的分解，$\langle \chi_V, \chi_V \rangle = \sum_{i, j}a_ia_j\langle \chi_i, \chi_j \rangle = a_1^2 + \dots + a_k^2$。$a_i$是非负整数，不全为$0$。和等于$1$当且仅当只有一个$a_i$等于$1$，其余均为$0$，也就是$V$不可约。
:::

::: lean thm:chor-irreducibility
:::

正方形的平面在$D_4$的类$1$、$r^2$、$\{r, r^3\}$、$\{s, sr^2\}$、$\{sr, sr^3\}$上的特征为$2, -2, 0, 0, 0$，这些类的大小为$1, 1, 2, 2, 2$。它的范数为$\frac{1}{8}(4 + 4) = 1$，因此不可约。$S_4$的标准表示的范数为$\frac{1}{24}(9 + 6 \cdot 1 + 3 \cdot 1 + 0 + 6 \cdot 1) = 1$，因此也不可约。一般地，范数为$2$意味着有两个不等价的直和项；范数为$4$意味着有四个两两不等价的不可约直和项，或有一个出现两次的不可约直和项。

::: check chk:chor-orthogonality
1. 证明$Q_8$的次数为$2$的特征范数为$1$。
2. 一个特征的范数为$3$。关于这个表示，你能说什么？
3. $S_3$的哪个表示具有特征$4, 0, -2$？
:::
