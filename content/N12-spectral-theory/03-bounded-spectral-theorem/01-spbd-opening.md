---
title: 没有特征向量的对角矩阵
---

乘法算子 $M_x$，在 $(M_x f)(x) = x f(x)$ 上作用于 $L^2[0, 1]$，是有界的且自伴的，其谱为 $[0, 1]$（@prop:sptr-multiplication）。它没有特征向量：若 $x f(x) = \lambda f(x)$ 几乎处处成立，则 $f = 0$ 在除空集 $\{ x = \lambda \}$ 之外的所有地方成立，因此 $f = 0$ 属于 $L^2$。然而 $M_x$ 是对角算子的模型。它的“对角元素”是各个点对应的数 $x \in [0, 1]$，每个点一个，而“基”是这些连续的点，其中任何一个点都不承载关于 $L^2$ 的非零函数。

第二个例子是离散情形。在$\ell^2(\mathbb{Z})$上让
$$ (\Delta u)(n) = u(n + 1) + u(n - 1) - 2 u(n) , \qquad A = -\Delta . $$ {#eq:spbd-laplacian}
平移$u(n) \mapsto u(n \pm 1)$是酉算子，所以$\lVert A \rVert \le 4$；又由求和指标平移得$\langle u, A v \rangle = \langle A u, v \rangle$，所以$A$自伴。函数$e^{in\theta}$构成$L^2(\mathbb{T})$的完备正交规范系，测度为$d\theta / 2\pi$，所以由帕塞瓦尔恒等式（@thm:hilb-parseval），傅里叶级数
$$ (U u)(\theta) = \sum_{n \in \mathbb{Z}} u(n) e^{in\theta} $$
是$\ell^2(\mathbb{Z})$到$L^2(\mathbb{T}, d\theta / 2\pi)$的酉映射。因$\sum_n u(n + 1) e^{in\theta} = e^{-i\theta} (U u)(\theta)$，
$$ (U A u)(\theta) = (2 - e^{-i\theta} - e^{i\theta}) (U u)(\theta) = (2 - 2 \cos \theta) (U u)(\theta) . $$ {#eq:spbd-laplacian-symbol}
所以$U A U^{-1}$是乘以$g(\theta) = 2 - 2 \cos \theta$的算子。其谱是$g$的本质值域$[0, 4]$（@thm:ubd-multiplication-spectrum），且无特征值，因为每个水平集$\{ g = \lambda \}$至多有两个点。

什么取代了特征值？取单位向量$\delta_0$，具有$U \delta_0 = 1$。对于每一个多项式$p$，
$$ \langle \delta_0, p(A) \delta_0 \rangle = \int_{-\pi}^{\pi} p(2 - 2 \cos \theta) \, \frac{d\theta}{2\pi} = \int_0^4 p(\lambda) \, \frac{d\lambda}{\pi \sqrt{\lambda (4 - \lambda)}} . $$ {#eq:spbd-arcsine}
第二个等式中，将$\lambda = 2 - 2 \cos \theta$代入$(0, \pi)$。然后得到$d\lambda = 2 \sin \theta \, d\theta$和$\sin \theta = \frac12 \sqrt{\lambda (4 - \lambda)}$，而一半的$(-\pi, 0)$给出相同的积分。密度是反正弦分布（@fig:spbd-opening）。它在向量对矩阵特征值的权重中起作用，即权重$|\langle e_j, x \rangle|^2$，并且是$\delta_0$在@sec:spbd-borel意义下的谱测度。

“对角”将具有两种含义。首先，$A$与乘法算子单位等价，如@eq:spbd-laplacian-symbol（@sec:spbd-multiplication）。其次，$A = \int \lambda \, dE(\lambda)$对于一个测度$E$，其值为正交投影，是$\sum_j \lambda_j P_j$（@sec:spbd-theorem）的连续情形。两者都源于@eq:spbd-arcsine的测度。

::: check chk:spbd-opening
1. 由$A \delta_0$计算$\langle \delta_0, A^2 \delta_0 \rangle$，再由@eq:spbd-arcsine的第一积分计算一次。
2. 求$U \delta_1$。@eq:spbd-arcsine对于$\delta_1$的度量是否与$\delta_0$的相同？
:::
