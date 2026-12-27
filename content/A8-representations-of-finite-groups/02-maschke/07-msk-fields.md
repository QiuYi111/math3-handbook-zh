---
title: 域何时起作用
---

马斯切克定理适用于每一个特征不整除$|G|$的域。但不可约部分依赖于域，且在$\mathbb{F}_p$中当$p \mid |G|$时，该定理不成立。

绕$r$旋转$120^\circ$的变换，给出$C_3$在$\mathbb{R}^2$上的一个表示。其特征多项式$x^2 + x + 1$没有实根，所以$r$没有实特征直线，且$\mathbb{R}^2$在$\mathbb{R}$上不可约。在$\mathbb{C}$上，根$\omega$和$\omega^2$给出两条不变直线，分别由$(1, -i)$和$(1, i)$张成，如@fig:msk-real-complex所示。多项式$x^2 + x + 1$在$\mathbb{Q}$上也不可约，所以整数矩阵$\begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$给出$C_3$在$\mathbb{Q}$上度数为$2$的不可约表示。由中国剩余定理，$\mathbb{Q}[C_3] \cong \mathbb{Q}[x]/(x^3 - 1) \cong \mathbb{Q} \times \mathbb{Q}(\omega)$，这个平面就是因子$\mathbb{Q}(\omega)$。

::: figure fig:msk-real-complex {fig=a8-msk-real-complex width=0.95}
左图：旋转$120^\circ$会使$\mathbb{R}^2$中的每一条直线移动。右图：在$\mathbb{C}$上，它的特征值$\omega$和$\omega^2$都在单位圆上，特征向量分别为$(1, -i)$和$(1, i)$。
:::

现在取三角形的平面，配上$S_3$的整数矩阵，在不同特征的域上考察。@fig:msk-fields列出了结果。

- 特征 $0$：$k[S_3] \cong k \times k \times M_2(k)$ 对于 $k = \mathbb{Q}, \mathbb{R}, \mathbb{C}$（A6，@prop:artw-cs3），且该平面在每种情况下均不可约。
- $\mathbb{F}_5$和$\mathbb{F}_7$：$p \nmid 6$，所以$k[S_3]$是半单的。检查所有直线可知，这个平面没有不变直线。
- $\mathbb{F}_2$: $2 \mid 6$，所以$\mathbb{F}_2[S_3]$不是半单的，由@prop:msk-converse。符号表示等于平凡表示，因为$-1 = 1$。平面没有不变直线。
- $\mathbb{F}_3$：向量$v_1 - v_2$被$r$固定，因为$r(v_1 - v_2) = v_2 - v_3 = v_1 + 2v_2 = v_1 - v_2$。每个反射都把它变成它的相反向量，所以它的直线是符号表示。这是唯一的不变直线，所以它没有不变补空间。在$\mathbb{F}_3$上，这个平面不再是$V_0$：在$V_0$中，不变直线是$(1, 1, 1)$所在的直线，而那是平凡表示。

::: figure fig:msk-fields {fig=a8-msk-fields width=0.95}
$S_3$的平面取在特征为$p$的域上。当$p = 0, 5, 7$时，代数$k[S_3]$是半单的，平面不可约。当$p = 2$时，符号表示等于平凡表示；当$p = 3$时，平面有一条不变直线，但没有补空间。
:::

还剩两个问题。在$\mathbb{R}$上，不可约表示的$\operatorname{End}_G$可以等于$\mathbb{R}$、$\mathbb{C}$或四元数；第10章用特征标的检验来区分它们。当$p$整除$|G|$时，$\mathbb{F}_p$上的表示不一定能拆开，第11章先来看它们。

::: check chk:msk-fields
1. 旋转$90^\circ$在$\mathbb{R}$上不可约吗？在$\mathbb{C}$上呢？
2. 在$\mathbb{F}_3$上，哪些平面内的向量被$s_3$固定？
3. 在$\mathbb{F}_3$上，$S_3$的符号表示和平凡表示不同吗？
:::
