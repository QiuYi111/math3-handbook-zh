---
title: 球谐函数
---

## N9 的球谐函数 {#sec:schr-link-n9 link=N9}

N9的$\mathcal{H}_l$是我们所说的$h_\ell$，N9的度为$l$（@def:psv-spherical-harmonic）的球谐函数构成我们的$\mathcal{H}_\ell$。@prop:psv-dimension具有分解$P_\ell = h_\ell \oplus |x|^2 P_{\ell - 2}$，维度$2\ell + 1$以及正交性，并指出度为$\ell$的球谐函数$Y$满足$-\Delta_S Y = \ell(\ell + 1) Y$，其中$\Delta_S$是球面的拉普拉斯算子。由$\Delta = \partial_r^2 + \frac2r \partial_r + \frac{1}{r^2} \Delta_S$可知，$\ell(\ell + 1)/r^2$这一术语来源于@eq:schr-radial；@eq:schr-product避免了$\Delta_S$。@thm:psv-spherical-harmonics是完备性，其证明参见@thm:schr-spherical-harmonics第3部分。

N9 在两个方向上走得更远。$h_\ell$中在绕$x_3$轴的旋转下不变的多项式是$r^\ell p_\ell(x_3/r)$的倍数，其中$p_\ell$是次数为$\ell$的 Legendre 多项式，见@eq:psv-axial。N9 由导数$p_\ell^{(m)}$得到$h_\ell$的一组基，它们是$r^{\ell - m} p_\ell^{(m)}(x_3/r)$乘以$(x_1 + i x_2)^m$的实部和虚部（@fig:psv-harmonics）。$1/|x - y|$在这些多项式中的展开@eq:psv-generating解决了球内的 Dirichlet 问题。氢原子两者都不需要：@thm:schr-hydrogen的证明只用到$\mathcal{H}_\ell$的维数和完备性。在圆盘中，N9 对鼓（@thm:psv-disc）分离变量，那里用 Bessel 函数代替我们的径向多项式$v_{n\ell}$。

::: check chk:schr-link-n9
1. 根据球面上的$\Delta(x_1 x_2) = 0$和极坐标下的$\Delta$公式，在球面上验证$-\Delta_S Y = 6 Y$对$Y = x_1 x_2$是否成立。
2. 写出$H$的特征向量：它对应$n = 3$和$\ell = 2$，且角部分只依赖于$x_3/r$。$2$次勒让德多项式是$(3c^2 - 1)/2$。
:::
