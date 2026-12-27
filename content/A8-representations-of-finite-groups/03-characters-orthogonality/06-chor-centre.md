---
title: 群代数的中心
---

类函数在$G$中有一个群代数内的对应元素：系数在类上为常数的元素$\sum_g a_g g$。本节说明这些元素构成$\mathbb{C}[G]$的中心，且不可约特征标给出中心的一个由幂等元构成的基。

::: proposition prop:chor-class-sums (班级总和) {lean="none: the proof needs the centre of the group algebra and its basis of class sums, which Mathlib does not describe, and is left to a later pass"}
对于一个类 $C$ 的 $G$，其 **类和** 为 $z_C = \sum_{g \in C}g \in \mathbb{C}[G]$。类和构成中心 $Z(\mathbb{C}[G])$ 的一组基。一个乘积 $z_Cz_D$ 是一个和 $\sum_E a_{CDE}z_E$，带有整数 $a_{CDE} \ge 0$。
:::

::: proof
第一个命题是A6的一部分，@thm:artw-sum-of-squares。我们回顾其证明。一个元素$x = \sum_g a_g g$是中心元，当且仅当$hxh^{-1} = x$对所有$h \in G$成立，因为$G$张成$\mathbb{C}[G]$。现在$hxh^{-1} = \sum_g a_g\,hgh^{-1}$，所以$x$是中心元当且仅当$a_{hgh^{-1}} = a_g$对所有$g, h$成立。这些$x$是类和的组合，而类和是独立的，因为各类互不相交。对于第二个命题，$z_Cz_D = \sum_{x \in C, y \in D}xy$是中心元且其系数属于$\mathbb{Z}_{\ge 0}$。因此其系数$a_{CDE}$在每个类$E$上为常数。
:::

所以$Z(\mathbb{C}[G])$的维度是$r$，即类别数，与$\mathcal{C}(G)$相同。在$S_3$中，结合$z_1 = 1$，以及$z_2$三个反射的和与$z_3 = r + r^2$，得到$z_3^2 = 2z_1 + z_3$，因为$r^2 \cdot r^2 = r$和$r \cdot r = r^2$。

## 中心幂等元

::: theorem thm:chor-central-idempotents (中心幂等元) {lean="none: the proof needs the centre of the group algebra and its basis of class sums, which Mathlib does not describe, and is left to a later pass"}
对于$\chi \in \operatorname{Irr}(G)$放入
$$ e_\chi = \frac{\chi(1)}{|G|}\sum_{g \in G}\overline{\chi(g)}\,g. $$
1. $e_\chi$是$\mathbb{C}[G]$的核心。
2. 在每一个表示$V$中，$e_\chi$作用于同型分量$V_\chi$上的投影，即特征为$\chi$的所有不可约子表示之和，沿其他同型分量的和进行作用。
3. 对于$e_\chi e_\psi = 0$、$\chi \ne \psi$、$e_\chi^2 = e_\chi$和$\sum_{\chi \in \operatorname{Irr}(G)}e_\chi = 1$。
:::

::: proof
1. 系数$\overline{\chi(g)}$在各类上为常数，所以$e_\chi$是类和的和，由@prop:chor-class-sums可知它是中心元。
2. 设$W$不可约，特征标为$\psi$，矩阵为$\sigma$。元素$e_\chi$与每个$h \in G$可交换，所以$\sigma(e_\chi)$与每个$\sigma(h)$可交换。由A6，@prop:ssm-schur-closed，$\sigma(e_\chi) = cI$。其迹为$c\psi(1) = \frac{\chi(1)}{|G|}\sum_g \overline{\chi(g)}\psi(g) = \chi(1)\langle \psi, \chi \rangle$。由@thm:chor-orthogonality，当$\psi = \chi$时$c = 1$，否则$c = 0$。由马施克定理（第2章），$V$是不可约子表示的直和，$e_\chi$在特征标为$\chi$的子表示上是恒等映射，在其余上是$0$。它们之和是$V_\chi$，由A6，@prop:ssm-isotypic，它与分解无关。
3. 由第2部分可知，在每个不可约表示中，元素$e_\chi e_\psi$、$e_\chi^2 - e_\chi$和$\sum_\chi e_\chi - 1$的作用均为$0$。因此，它们在正则表示$\mathbb{C}[G]$中的作用为$0$，而正则表示是若干不可约表示的直和。元素$x$在$\mathbb{C}[G]$上作用为左乘法，且作用为$x \cdot 1 = x$。因此，一个作用为$0$的元素是$0$。
:::

所以$\mathbb{C}[G] = \bigoplus_\chi e_\chi\mathbb{C}[G]$，是两个双边理想的直和。这些是A6的因子$M_{n_i}(\mathbb{C})$，@thm:artw-sum-of-squares，而$e_\chi$是它们的单位元。由@cor:chor-regular，$\chi$在$\mathbb{C}[G]$中的同型分量的维数为$\chi(1)^2$。$e_\chi$在$\mathbb{C}[G]$上的迹证实了这一点：只有$1$的系数有贡献，它给出$\frac{\chi(1)}{|G|}\chi(1) \cdot |G| = \chi(1)^2$。

对于$S_3$，
$$ e_1 = \tfrac{1}{6}\textstyle\sum_g g, \qquad e_{\operatorname{sgn}} = \tfrac{1}{6}\textstyle\sum_g \operatorname{sgn}(g)\,g, \qquad e_\chi = \tfrac{1}{3}(2 - r - r^2). $$
因为$r^3 = 1$，$(2 - r - r^2)^2 = 6 - 3r - 3r^2$，所以$e_\chi^2 = e_\chi$。在平面上，$I + \rho(r) + \rho(r)^2 = 0$，因为$\rho(r)$的特征值是$\omega$和$\bar\omega$，它们是$x^2 + x + 1$的根。所以$e_\chi$在那里作用为$\frac{1}{3}(2I + I) = I$。在平凡表示上它作用为$\frac{1}{3}(2 - 1 - 1) = 0$。@fig:chor-idempotent展示了这三个元素在正则表示上的作用。

::: figure fig:chor-idempotent {fig=a8-chor-idempotent width=0.95}
$\mathbb{C}[S_3]$的三个中心幂等元，作为正则表示上的$6 \times 6$矩阵，所用的基依次对应维数为$1$、$1$和$4$的同型分量。每个在一个块上是恒等映射，在其余块上是$0$，所以秩分别为$1$、$1$和$4$，三个矩阵之和为$I$。
:::

## 主要人物

设$\chi \in \operatorname{Irr}(G)$在$V$上有表示$\rho$。由第2部分的论证，每个中心元素$z$在$V$上作用为标量。

::: definition def:chor-central-character (中心特征)
$\chi \in \operatorname{Irr}(G)$的**中心特征**是映射$\omega_\chi: Z(\mathbb{C}[G]) \to \mathbb{C}$，满足$\rho(z) = \omega_\chi(z)I$。
:::

::: lean def:chor-central-character
:::

它是一个代数同态，因为$\rho$是。在$\rho(z_C) = \omega_\chi(z_C)I$中取迹得到$|C|\chi(g) = \chi(1)\omega_\chi(z_C)$对$g \in C$，所以
$$ \omega_\chi(z_C) = \frac{|C|\,\chi(g)}{\chi(1)}. $$
对于$S_3$，在$z_1, z_2, z_3$上，平凡特征给出$1, 3, 2$，符号特征给出$1, -3, 2$，平面特征给出$1, 0, -1$。每一份列表都满足$z_3^2 = 2z_1 + z_3$：对于平面特征，$(-1)^2 = 2 - 1$。第七章表明这些值是代数整数，且$\chi(1)$整除$|G|$。

::: check chk:chor-centre
1. 计算线性特征 $\chi$ 对 $C_n$ 的作用值 $e_\chi$，以及它对特征 $\psi$ 的标量作用。
2. $e_\chi$在$S_4$的正则表示中对$\chi = \chi_3$的迹是什么？
3. 求置换类和中$\chi_2$的$S_4$的中心元素。
:::
