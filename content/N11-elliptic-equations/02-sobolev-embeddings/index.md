---
title: Sobolev 不等式与 Rellich-Kondrachov 定理
---

用细针把鼓皮向上顶。把一个点抬高$1$需要多少能量？取$\mathbb{R}^n$中以球$B_\varepsilon$为底、高为$1$的锥$u(x) = (1 - |x|/\varepsilon)_+$。它的斜率是$1/\varepsilon$，因此能量为$\int |\nabla u|^2 \, dx = \omega_n \varepsilon^{n-2}$。在直线上，这是$2/\varepsilon$，细尖峰代价很大。在空间中，这是$\frac{4\pi}{3} \varepsilon$，细尖峰几乎不耗费什么能量。所以，能量有界并不能限制函数在$\mathbb{R}^3$上的高度。它还能限制能量以外的量吗？

能。细尖峰体积很小，而$u$的高次幂会在高度与体积之间权衡。@fig:esm-opening表明，对某个幂次，两种效应正好抵消。

::: figure fig:esm-opening {fig=n11-esm-opening width=0.95}
(a) $\mathbb{R}^3$中的鼓包$u(x) = (1 - |x|^2)_+^2$，沿过$0$的直线画出，以及更细的鼓包$u(2x)$和$u(4x)$。(b) 对这三个鼓包，从左到右依次是：梯度在$L^2$中的范数，以及函数在$L^4$、$L^6$和$L^{10}$中的范数。每个范数都除以其对第一个鼓包的值。只有$L^6$中的范数与梯度范数以相同的速度下降。
:::

嵌入是指范数之间的不等式：每个$u \in W^{1,p}$属于第二个空间，且$u$在第二个空间中的范数至多是第一个范数的常数倍。本章找出所有将空间$W^{k,p}$嵌入到空间$L^q$以及嵌入到霍尔德连续函数空间中的情形。然后它提出更进一步的问题：从空间$W^{1,p}(U)$中的有界序列中，我们希望提取出一个在空间$L^q(U)$中收敛的子列。这种紧致性是本书其余部分产生解、特征值和常数的关键工具。

## 目标

学完本章后，你可以：

- 通过缩放求嵌入的指数，并以一个例子说明无法得到更好的指数；
- 证明$p < n$的索伯列夫不等式和$p > n$的莫雷不等式；
- 说明函数$W^{k,p}(U)$存在于哪些空间中，并解释定义域的重要性。
- 从$W^{1,p}(U)$中的有界序列中提取收敛子列，并说明这在哪些方面不成立；
- 若函数的平均值为$0$，或它在一大集合上为零，则用梯度来估计函数；
- 求径向函数的最佳常数，以及具有狭窄走廊的区域的常数。

## 先决条件

第一章：近似（@prop:esb-local-approximation）、延拓（@thm:esb-extension）和利普希茨域（@def:esb-lipschitz-domain）。N6：Hölder不等式（@thm:lsp-holder）、极坐标（@thm:cvar-polar）和Kolmogorov-Riesz定理（@thm:lsp-kolmogorov-riesz）。N3：Arzelà-Ascoli定理（@thm:asc-arzela-ascoli）和Hölder连续函数。

第一章的记号保持不变。特别地，$B_r(x)$是开球，$p'$是$p$的共轭指数，测试函数是$C_c^\infty(U)$中的元素。$\mathbb{R}^n$中单位球的体积是$\omega_n$，因此球面面积是$n \omega_n$。对可测集$E$，若$0 < |E| < \infty$且$u \in L^1(E)$，则均值为
$$ u_E = \frac{1}{|E|} \int_E u \, dx , \qquad\text{and}\qquad u_{x,r} = u_{B_r(x)} . $$
$D^2 u$是二阶弱导数矩阵，$|D^2 u|$是其平方和的平方根。$C$是一个常数，可以逐行改变。我们会说明它依赖于什么。
