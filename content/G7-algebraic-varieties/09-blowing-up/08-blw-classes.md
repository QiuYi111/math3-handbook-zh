---
title: 吹胀若干点后的平面上的曲线
---

## 曲线的类

设$p_1, \dots, p_r$是$\mathbb{P}^2$中互不相同的点，设$\sigma : S \to \mathbb{P}^2$是在这些点处的吹胀，例外曲线为$E_1, \dots, E_r$。$S$上的不可约曲线要么是某个$E_i$，要么是不可约平面曲线的严格变换。我们像对平面曲线那样允许重数。因此，$S$上的*曲线*是不可约曲线的有限和，系数为$\ge 0$，不全为$0$。形式$F$的严格变换是其不可约因子的严格变换之和，每个因子按其出现的次数相加。

::: definition def:blw-class (曲线的类）{lean="none: Mathlib 中没有吹胀后平面上平面曲线的严格变换，因此它们在 Z^(r + 1) have no statement there"}
设$F$是次数为$d$的平面曲线，重数为$m_i = m_{p_i}(F)$。它的严格变换在**爆破平面上的类**为$(d; m_1, \dots, m_r) \in \mathbb{Z}^{r + 1}$。$E_i$的类是$(0; 0, \dots, -1, \dots, 0)$，在位置$i$处为$-1$。曲线之和的类是各曲线类之和。对两个类，我们令
$$ (d; m_1, \dots, m_r) \cdot (d'; m_1', \dots, m_r') = dd' - \sum_{i = 1}^r m_im_i' . $$ {#eq:blw-form}
曲线的*自交数*是此乘积对它的类与自身求值所得的值。
:::

这与前面一致，因为形式相乘时次数和重数相加。$E_i$的类是这样选取的：使总变换具有简单的类。它包含$E_i$，重数为$m_i$（@exr:blw-total），所以它的类是
$$ (d; m_1, \dots, m_r) + \sum_i m_i(0; 0, \dots, -1, \dots, 0) = (d; 0, \dots, 0) . $$ {#eq:blw-total-class}

在$S$的每个点$q$附近，$S$上的曲线$C$在平面的局部坐标中有一个方程$f$（@cor:blw-smooth-surface）。对$q$附近具有方程$f$和$g$的两条曲线$C$和$D$，我们如平面中一样令$i_q(C, D) = \dim_k \mathcal{O}_{S, q}/(f, g)$。

::: theorem thm:blw-classes (公共点与类) {lean="none: Mathlib has no curves on a blown-up plane with their intersection numbers, so the formula with the classes has no statement there"}
设$C$和$D$是$S$上的曲线，且无公共成分。则
$$ \sum_{q \in S}i_q(C, D) = [C] \cdot [D] , $$ {#eq:blw-classes}
其中$[C]$和$[D]$是类。特别地，$[C] \cdot [D] \ge 0$；而当且仅当$C$和$D$不相交时，该值为$0$。
:::

::: proof
两边对$C$和对$D$都是可加的（@thm:bzt-rules）。所以设$C$和$D$都不可约。

*两条严格变换.* 设$C$和$D$来自次数为$d$和$d'$的形式$F$和$G$。在曲线$E_i$之外，映射$\sigma$是同构。由@eq:blw-noether-step，$i_q(C, D)$对$q \in E_i$求和等于$i_{p_i}(F, G) - m_im_i'$。当$m_i$或$m_i'$等于$0$时，这也成立。由贝祖定理（@thm:bzt-bezout）可得
$$ \sum_{q \in S}i_q(C, D) = \sum_{p \in \mathbb{P}^2}i_p(F, G) - \sum_i m_im_i' = dd' - \sum_i m_im_i' . $$

*严格变换与$E_i$。* 两个类的乘积是$m_i$。若$m_i = 0$，则两曲线不相交。否则，取$p_i$作为坐标原点，使得$x = 0$不是$F$的切线。在第一个坐标卡中，$E_i$的方程是$x = 0$。由@lem:blw-ring，数$\dim \mathcal{O}_q/x\mathcal{O}_q$之和等于$\dim \mathcal{O}_1/x\mathcal{O}_1 = m_i$。

两条特殊曲线。$E_i$和$E_j$与$i \ne j$互不相交，且它们的类的乘积是$0$。
:::

## 负曲线

曲线$E_i$的自交数为$-1$。

::: corollary cor:blw-negative (无法移动的曲线) {lean="none: Mathlib has no curves on a blown-up plane with their classes, so this corollary has no statement there"}
设$C$是$S$上的不可约曲线，且$[C] \cdot [C] < 0$。则$C$是$S$上类为$[C]$的唯一曲线。
:::

::: proof
设$D$是满足$[D] = [C]$的曲线。则$[C] \cdot [D] < 0$，所以$C$和$D$有公共分支，它是$C$。因此$D = C + D'$，其中$D'$是$0$或类为$0$的曲线。次数为$0$的曲线是形如$\sum n_iE_i$的和，其类为$(0; -n_1, \dots, -n_r)$。所以$D' = 0$。
:::

::: example ex:blw-hexagon (六边形)
像@prop:blw-cremona中那样吹胀三个坐标点。直线$x = 0$经过$p_2$和$p_3$，所以$L_1$的类是$(1; 0, 1, 1)$。同样，$L_2$的类是$(1; 1, 0, 1)$，$L_3$的类是$(1; 1, 1, 0)$。@fig:blw-cremona中六边形的六条边，自交数都是$-1$。两条不同边的乘积，对相邻的边为$1$，例如$L_1 \cdot E_2 = 1$；对其他边为$0$，例如$L_1 \cdot L_2 = 1 - 1 = 0$。
:::

取平面上的六个点，其中无三点共线，且不共二次曲线。它们给出$-1$条类为$27$的曲线：即$6$条曲线$E_i$、$15$条过其中两点的直线，以及$6$条过其中五点的二次曲线。在第11章中，它们成为三次曲面上的$27$条直线。

## 曲线之外

曲面可能沿整条曲线都是奇异的，因此只吹胀点不足以使其光滑化。也可以沿光滑子簇吹胀。平野-中野定理@hironaka1964在所有维数下都成立。设$X$是定义在特征为$0$的域上的不可约射影簇。则存在一个光滑射影簇$X'$以及一个双有理态射$X' \to X$，它在$X$的光滑点上是同构。它是沿光滑子簇的一系列吹胀的复合。我们不证明也不使用这个定理。

::: check chk:blw-classes
1. 如果吹胀一个节点三次曲线的节点，求它的严格变换的自交数。
2. 设 $r = 1$。证明过 $p_1$ 的直线在 $S$ 上给出互不相交的曲线，其自交数为 $0$。
3. 两条二次曲线经过相同的四个点$p_1, \dots, p_4$，我们对这些点进行吹胀。它们的严格变换有多少个公共点？
:::
