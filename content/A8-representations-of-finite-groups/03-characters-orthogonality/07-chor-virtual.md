---
title: 虚拟角色
---

特征的和与积仍是特征，但差不是。在$S_3$中，$\operatorname{sgn} - 1$在反射处取值为$-2$，在$1$处取值为$0$。具有这个特征的表示，其度为$0$，所以它是$0$，其特征为$0$。差仍然有用，因为可以用它减去特征中已经知道的部分。

::: definition def:chor-virtual (虚特征)
$G$的一个**虚特征**是两个特征的差$\chi - \psi$，这两个特征属于$G$。虚特征构成集合$R(G) \subset \mathcal{C}(G)$。
:::

::: lean def:chor-virtual
:::

每一个特征都是不可约特征的和，因此虚特征是不可约特征的整数线性组合$\sum_{\chi}a_\chi\chi$，其中系数满足$a_\chi \in \mathbb{Z}$。这些系数由@thm:chor-basis唯一确定。所以$R(G)$是一个以$\operatorname{Irr}(G)$为基的自由阿贝尔群。由@prop:chor-constructions可知它对乘积封闭，因此构成一个环，即虚特征环。一个虚特征是真正的特征，当且仅当所有其系数均至少为$0$。

::: proposition prop:chor-virtual-irreducible (虚特征的不可约性) {lean="none: the proof needs that the irreducible characters are an orthonormal basis of the virtual characters, which is left to a later pass"}
设 $\theta \in R(G)$ 且 $\langle \theta, \theta \rangle = 1$ 和 $\theta(1) > 0$。则 $\theta$ 是一个不可约特征。
:::

::: proof
用整数表示$\theta = \sum_\chi a_\chi\chi$，即$a_\chi$。由@thm:chor-orthogonality，得$\langle \theta, \theta \rangle = \sum_\chi a_\chi^2$。整数平方和为$1$，当且仅当其中一个$a_\chi$为$\pm 1$、其余为$0$。所以对某个$\chi \in \operatorname{Irr}(G)$，有$\theta = \pm\chi$。因为$\theta(1) > 0$且$\chi(1) > 0$，所以符号为$+$。
:::

两个条件都不可少。虚特征$-\chi$的范数为$1$，但它不是特征，$\theta(1) > 0$将其排除。范数为$1$但不在$R(G)$中的类函数，例如$\frac{1}{\sqrt{2}}(1 + \operatorname{sgn})$，也不一定是特征。

该命题无需查表即可求出不可约特征。在$S_4$中，取第3.4节的边特征$\varepsilon = 6, 2, 2, 0, 0$和点特征$\pi = 4, 2, 0, 1, 0$。则$\varepsilon - \pi = 2, 0, 2, -1, 0$，其范数为$\frac{1}{24}(4 + 0 + 3 \cdot 4 + 8 \cdot 1 + 0) = 1$，在$1$处的值为$2$。所以$\varepsilon - \pi$是不可约特征，事实上它就是$\chi_2$。在$S_3$中，平面特征减去平凡特征后的对称平方$3, 1, 0$为$2, 0, -1$，即平面特征本身。第四章用此法完成$A_5$的特征表，第五章则用诱导特征构造虚特征。

立方体给出第二个例子。设$\varphi = 3, 1, 3, 0, 1$是$S_4$在三个相对面交换上的特征，由第3.4节，它是$1 + \chi_2$。则$\varepsilon - \varphi = 3, 1, -1, 0, -1$，范数为$\frac{1}{24}(9 + 6 + 3 + 0 + 6) = 1$，在$1$处的值为$3$。所以它不可约。它是$\chi_3$，这里无需借助点即可求出。

范数也衡量虚特征离不可约特征有多远。若$\langle \theta, \theta \rangle = 2$，则$\theta = \pm\chi \pm \psi$对两个不同的不可约特征$\chi$和$\psi$成立，因为$1 + 1$是把$2$写成整数平方和的唯一方式。对$S_4$，虚特征$\theta = \pi - 1 - \operatorname{sgn} = 2, 2, -2, -1, 0$的范数为$\frac{1}{24}(4 + 24 + 12 + 8 + 0) = 2$。由$\langle \theta, \chi_3 \rangle = 1$，它是$\chi_3 - \operatorname{sgn}$，而不是特征。

::: check chk:chor-virtual
1. $2, 0, -1$减去$1, 1, 1$是$S_3$的一个特征吗？
2. 证明对所有$\theta, \psi \in R(G)$，$\langle \theta, \psi \rangle$均为整数。
3. 把$\chi_3 \cdot \chi_3$写成$\operatorname{Irr}(S_4)$中的整系数线性组合，其中$S_4$。
:::
