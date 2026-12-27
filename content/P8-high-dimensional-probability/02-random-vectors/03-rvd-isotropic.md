---
title: 各个方向都相同
---

长度是随机向量的一个性质。另一个性质是它在各个方向上的大小。对单位向量$x$，投影$\langle X, x \rangle$是一个随机变量，它的二阶矩是
$$ \mathbb{E} \langle X, x \rangle^2 = \mathbb{E} \big[ x^{\mathsf T} X X^{\mathsf T} x \big] = x^{\mathsf T} \Sigma \, x , \qquad \Sigma = \mathbb{E} \big[ X X^{\mathsf T} \big] . $$ {#eq:rvd-sigma}
矩阵$\Sigma$的元素为$\mathbb{E}[X_i X_j]$。当$\mathbb{E} \lvert X \rvert^2 < \infty$时它存在，并且由@eq:rvd-sigma可知它是半正定的（@def:positive-semidefinite）。若$X$的均值为$0$，它就是协方差矩阵。我们不减去均值，因为下面的长度和乘积直接用二阶矩。

::: definition def:rvd-isotropic (各向同性随机向量) {lean="none: a definition of this chapter, not in Mathlib"}
在$\mathbb{R}^n$中的$X$且具有$\mathbb{E} \lvert X \rvert^2 < \infty$的随机向量兰兰称为**各向同性随机向量**如果
$$ \mathbb{E} \big[ X X^{\mathsf T} \big] = I_n . $$
:::

::: proposition prop:rvd-isotropic (三个性质) {lean="none: a new tie, planned for the trace identity"}
设随机向量$X$在$\mathbb{R}^n$中，且满足$\mathbb{E} \lvert X \rvert^2 < \infty$。

1. $X$是各向同性的，当且仅当对每个$x \in \mathbb{R}^n$都有$\mathbb{E} \langle X, x \rangle^2 = \lvert x \rvert^2$。
2. 如果$X$是各向同性的，则$\mathbb{E} \lvert X \rvert^2 = n$。
3. 如果$X$和$Y$在$\mathbb{R}^n$中相互独立且各向同性，则$\mathbb{E} \langle X, Y \rangle^2 = n$。
:::

::: proof
@exr:rvd-isotropic-proof要求给出证明。第1部分利用“二次型决定其对称矩阵”。第2部分取迹。第3部分先对$Y$取平均。
:::

第1部分说明各向同性与正交基的选择无关。由第3部分，乘积$\langle X, Y \rangle$的量级为$\sqrt n$。所以两个长度接近$\sqrt n$的独立各向同性向量几乎正交，和@sec:rvd-opening中的高斯向量一样。

任何分布的矩阵$\Sigma$可逆时，经过一个线性变换都会变成各向同性的。由@eq:rvd-sigma，$\Sigma$可逆，当且仅当不存在非零方向$\langle X, x \rangle$（$x \ne 0$）使投影几乎处处为$0$。对半正定矩阵，$x^{\mathsf T} \Sigma x = 0$推出$\Sigma x = 0$。于是$\Sigma$正定，并有正定的平方根（@thm:spec-square-root）。取$\Sigma^{-1/2} = (\Sigma^{1/2})^{-1}$，
$$ \mathbb{E} \big[ \Sigma^{-1/2} X \, (\Sigma^{-1/2} X)^{\mathsf T} \big] = \Sigma^{-1/2} \, \Sigma \, \Sigma^{-1/2} = I_n . $$ {#eq:rvd-whitening}
在统计学中，这种映射被称为去相关化。@fig:rvd-isotropic展示了映射前后的一团数据。

::: figure fig:rvd-isotropic {fig=p8-rvd-isotropic width=1.0 panels=2}
(a) 从均值为$0$、矩阵为$\Sigma$的分布中抽取的 400 个点的样本，该矩阵的行是$(4, 1.5)$和$(1.5, 1)$。曲线是椭圆$x^{\mathsf T} \Sigma^{-1} x = 1$，其两条半轴是$\Sigma$的特征向量。(b) 经过映射$\Sigma^{-1/2}$后的同样的点。椭圆现在是单位圆。
:::

各向同性仅涉及二阶矩。它不约束尾部行为，也不使长度集中。

::: example ex:rvd-mixture (长度随机的各向同性向量)
设$\xi$与$g$相互独立，取值分别为$0$和$\sqrt2$，每种取值的概率为$\frac12$，且设$X = \xi g$。则$\mathbb{E}[X X^{\mathsf T}] = \mathbb{E}[\xi^2] \, I_n = I_n$，因此$X$是各向同性的。但$\lvert X \rvert = 0$以概率$\frac12$成立，否则$\lvert X \rvert = \sqrt2 \, \lvert g \rvert$接近$\sqrt{2n}$。当$n$较大时，其长度接近$\sqrt n$，例如在$0.7 \sqrt n$与$1.3 \sqrt n$之间，仅以极小概率偏离。坐标$\xi g_i$是子高斯分布且互不相关，但它们同时都是$0$。因此@thm:rvd-norm需要独立性。
:::

::: check chk:rvd-isotropic
1. 向量$(\varepsilon, \varepsilon)$带有一个随机符号$\varepsilon$，它是各向同性的吗？
2. 设$X$在$\mathbb{R}^n$中是各向同性的，且设$A$是一个实$m \times n$矩阵。$\mathbb{E} \lvert AX \rvert^2$是什么？
3. 各向同性向量的均值可以是$(1, 0, \ldots, 0)$吗？可以是$(2, 0, \ldots, 0)$吗？
:::
