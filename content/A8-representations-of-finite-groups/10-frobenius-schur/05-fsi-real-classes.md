---
title: 实类与实特征
---

## 实类

由@prop:chor-basic得$\chi(g^{-1}) = \overline{\chi(g)}$，所以当$g$与$g^{-1}$共轭时，特征在$g$处的值是实数。

::: definition def:fsi-real-class (实类)
元素$g \in G$满足$g$与$g^{-1}$共轭，就称为**实元素**。如果一个共轭类包含其中每个元素的逆元，就称为**实类**。
:::

::: lean def:fsi-real-class
:::

由@sec:ctab-columns可知，$g^{-1}$的列是$g$的列的共轭，所以一个类是实类，当且仅当它的列都是实数。在$S_n$中，每个类都是实类，因为$\sigma$与$\sigma^{-1}$有相同的循环类型。在$A_4$中，$1$和$(1\ 2)(3\ 4)$的类是实类，而$(1\ 2\ 3)$与$(1\ 3\ 2)$的类互为逆类。在$C_7$中，只有$1$的类是实类（@fig:fsi-real-classes）。

::: figure fig:fsi-real-classes {fig=a8-fsi-real-classes width=0.95}
类上的映射$C \mapsto C^{-1}$。左图：$A_4$，它保持$1$和$(1\ 2)(3\ 4)$的类不变，并交换两个$3$-循环类。右图：$C_7$，它只保持$1$不变，并交换$g^k$与$g^{7 - k}$。
:::

在$A_4$中有两个实类和两个实值特征：$1$和$\psi$。在$C_7$中有一个实类和一个实值特征。这不是偶然的。

::: proposition prop:fsi-real-count (实特征与实类) {lean="none: the proof needs Brauer's permutation lemma on the character table, which is left to a later pass"}
$G$的实值不可约特征的个数，等于$G$的实类的个数。
:::

::: proof
设$\chi_1, \dots, \chi_r$为不可约特征，$g_1, \dots, g_r$为各类的代表元，设$X$为表，满足$X_{st} = \chi_s(g_t)$。复共轭会置换各行：$\overline{\chi_s}$是不可约特征，所以存在置换$\alpha$，使$\overline{\chi_s} = \chi_{\alpha(s)}$成立。它也置换各列：$\overline{\chi(g_t)} = \chi(g_t^{-1}) = \chi(g_{\beta(t)})$，其中$g_{\beta(t)}$是$g_t^{-1}$所在类的代表元。设$P$和$Q$分别为$\alpha$和$\beta$的置换矩阵，于是$PX$的第$s$行是$X$的第$\alpha(s)$行，$XQ$的第$t$列是$X$的第$\beta(t)$列。则
$$ \overline{X} = PX = XQ . $$
由@thm:chor-orthogonality可知，$X$的行线性无关，所以$X$可逆，且$P = XQX^{-1}$成立。相似矩阵的迹相同。$P$的迹是满足$\alpha(s) = s$的$s$的个数，即实值$\chi_s$的个数。$Q$的迹是实类的个数。
:::

这个论证被称为 *Brauer 置换引理*。若按$\alpha$置换可逆矩阵的行，所得矩阵与按$\beta$置换其列所得的矩阵相同，则$\alpha$与$\beta$固定点的个数相同。@fig:fsi-conjugation展示了$A_4$的这两个置换。该命题并没有给出特征与类之间的对应。

::: figure fig:fsi-conjugation {fig=a8-fsi-conjugation width=0.85}
在$A_4$的表上做复共轭，会交换行$\chi_2$与$\chi_3$，并交换$(1\ 2\ 3)$与$(1\ 3\ 2)$对应的列。每个置换都固定两行（或两列）。
:::

## 奇数阶群

::: corollary cor:fsi-odd-order (奇数阶群) {lean="none: the proof rests on the count of the real valued irreducible characters by the real classes, which is left to a later pass"}
设$|G|$为奇数。则平凡特征是$G$唯一的实值不可约特征。其余每个不可约特征都是复类型。
:::

::: proof
设$g$为实元素，且$hgh^{-1} = g^{-1}$。则$h^2 g h^{-2} = g$，所以$h^2$与$g$可交换。$h$的阶$m$为奇数，所以$h = (h^2)^{(m + 1)/2}$也与$g$可交换。于是$g = hgh^{-1} = g^{-1}$，且$g^2 = 1$。由于$|G|$为奇数，故$g = 1$。因此$1$的类是唯一的实类；由@prop:fsi-real-count可知，平凡特征是唯一的实值不可约特征。
:::

因此，其余不可约特征成对出现，每一对满足$\chi \ne \overline{\chi}$，类的个数为奇数。@exr:fsi-odd-squares用指示量给出了另一个证明。

::: check chk:fsi-real-classes
1. 证明$D_4$和$Q_8$的每个类都是实类。
2. 求$C_6$的实类及实值特征。
3. 一个阶为$15$的群有多少个实值不可约特征？
:::
