---
title: 本章小结
---

- $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$ 是 $f \in L^1(\mathbb{R}^n)$（@def:ftr-fourier-transform）的傅里叶变换，它是 $f$ 在周期越来越长时的傅里叶系数的极限。矩形函数 $e^{-|x|}$、高斯函数和柯西密度的傅里叶变换分别为 $\frac{\sin \pi\xi}{\pi\xi}$、$\frac{2}{1 + 4\pi^2\xi^2}$、$e^{-\pi\xi^2}$ 和 $e^{-2\pi|\xi|}$（@ex:ftr-four）。
- 该变换被$\lVert f \rVert_1$所限制，是均匀连续的，并在无穷远处趋于$0$（@thm:ftr-riemann-lebesgue）。它将平移变为调制，将缩放因子为$\delta$的缩放变为缩放因子为$\frac1\delta$的缩放（@prop:ftr-rules），并且保持径向函数的径向性（@prop:ftr-radial）。
- 变换将卷积变为乘积（@thm:ftr-convolution），导数变为乘以$2\pi i \xi_j$，乘以$x_j$变为导数（@prop:ftr-derivative）。$f$的光滑性变为$\hat f$的衰减。
- 高斯函数$e^{-\pi|x|^2}$是其自身的变换，而$e^{-\pi\delta|x|^2}$的变换为$\delta^{-n/2} e^{-\pi|\xi|^2/\delta}$（@thm:ftr-gaussian）。
- 快速衰减函数的施瓦茨空间 $\mathcal{S}(\mathbb{R}^n)$（@def:ftr-schwartz）在变换（@thm:ftr-schwartz-invariant）作用下连续映射到自身，并且在 $L^1$（@prop:ftr-schwartz-dense）中稠密。
- 乘法公式$\int \hat f g = \int f \hat g$（@thm:ftr-multiplication）与高斯核给出在$\mathcal{S}(\mathbb{R}^n)$上的傅里叶逆公式$f(x) = \int \hat f(\xi) e^{2\pi i x\cdot\xi} \, d\xi$，当$f, \hat f \in L^1$（@def:ftr-inverse，@thm:ftr-inversion）时几乎处处成立。因此$\hat f$决定了$f$（@cor:ftr-injective）。
- 反演将$e^{-|x|}$行变为柯西行，恢复每个点处的框为瑕积分（@prop:ftr-dirichlet-integral），并得到$\int (\frac{\sin \pi\xi}{\pi\xi})^2 \, d\xi = 1$（@eq:ftr-sinc-square）。在$\mathbb{R}^n$中，$e^{-|x|}$的变换为@eq:ftr-exp-rn，球的贝塞尔变换为@eq:ftr-ball。
- 梯形法则计算变换与反变换（@alg:ftr-quadrature，@alg:ftr-inverse，@alg:ftr-table）；对于$e^{-|x|}$以步长$h$，其误差接近$\frac{h^2}{6}$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\hat f(\xi)$ | 兰兰在$L^1(\mathbb{R}^n)$中对$f$的傅里叶变换，$f(x) e^{-2\pi i x \cdot \xi} \, dx$的积分 | @sec:ftr-examples |
| $\mathcal{S}(\mathbb{R}^n)$ | 施瓦茨空间：定义在 $\mathbb{R}^n$ 上的快速衰减光滑函数空间 | @sec:ftr-schwartz |
| $\check{f}$ | 兰兰的逆傅里叶变换为$f$，即$f(\xi) e^{2\pi i x \cdot \xi} \, d\xi$的积分 | @sec:ftr-inversion |
