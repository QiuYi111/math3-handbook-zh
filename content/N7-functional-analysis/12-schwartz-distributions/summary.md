---
title: 本章小结
---

- 半范数是可能在非零向量上为零的范数（@def:lcvx-seminorm）。一个分离的半范数族构成一个局部凸空间（@def:lcvx-locally-convex）。线性映射连续当且仅当每个目标半范数被有限个源半范数所控制（@prop:lcvx-continuity），且Hahn-Banach定理成立（@thm:lcvx-hahn-banach）。在$\mathbb{R}^{\mathbb{N}}$上的任何范数都不连续（@cor:lcvx-no-norm）。
- 可数族给出度量 @eq:lcvx-metric（@thm:lcvx-frechet-metric）。此类完备空间称为弗雷歇空间（@def:lcvx-frechet），其中成立开映射定理和巴拿赫-斯坦豪斯定理（@thm:lcvx-frechet-baire）。
- 兰兰函数是光滑且具有紧支集的（@prop:lcvx-bump）。测试函数$\mathcal{D}(\Omega)$在某个紧集上收敛，并且所有阶导数一致收敛（@def:lcvx-test-function）。平滑核可对函数进行平滑化，并表明$C_c^\infty(\Omega)$在$L^p(\Omega)$中稠密（@thm:lcvx-mollifier-density）。
- 一个分布是定义在$C_c^\infty(\Omega)$上的线性泛函，且满足有界条件@eq:lcvx-distribution-bound（@def:lcvx-distribution）。局部可积函数、测度、$\delta_a$和$\operatorname{pv} \frac{1}{x}$都是分布（@prop:lcvx-function-determined，@prop:lcvx-principal-value）。其阶数可以是无穷大（@prop:lcvx-order），而支撑在一点的分布是$\delta$的有限阶导数之和（@prop:lcvx-point-support）。
- 每一个分布都有所有阶导数，且满足$\langle \partial^\alpha u, \varphi \rangle = (-1)^{|\alpha|} \langle u, \partial^\alpha \varphi \rangle$（@def:lcvx-derivative）。因此$H' = \delta$和$(\log |x|)' = \operatorname{pv} \frac{1}{x}$（@prop:lcvx-heaviside）。弱极限给出$\sin(n x) \to 0$和$n \mathbf{1}_{[0, 1/n]} \to \delta$（@prop:lcvx-limits）。
- 一个基本解满足 $L E = \delta$（@def:lcvx-fundamental）。对于平面和空间中的拉普拉斯算子，这些分别是 $\frac{1}{2\pi} \log |x|$ 和 $-\frac{1}{4 \pi |x|}$（@thm:lcvx-fundamental-laplace）。然后 $u = E * f$ 解了 $L u = f$（@prop:lcvx-solve），且每个常系数算子都有一个基本解（@thm:lcvx-malgrange-ehrenpreis）。
- 在非空开集$U$上的全纯函数空间$H(U)$是 Fréchet 空间，其中闭有界集是紧的，因此没有范数能给出它的拓扑（@prop:lcvx-holomorphic-frechet）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $X'$ | 局部凸空间上的连续线性泛函 $X$ | @sec:lcvx-seminorms |
| $C_c^\infty(\Omega)$ | $\Omega$中的光滑紧支函数 | @sec:lcvx-test-functions |
| $\mathcal{D}_K$ | 支集含于紧集$K$的检验函数，具有范数$p_m$ | @sec:lcvx-test-functions |
| $\mathcal{D}(\Omega)$ | 在一个开集上的检验函数空间 $\Omega$ | @sec:lcvx-test-functions |
| $\rho_\varepsilon$ | 光滑化函数 $\varepsilon^{-n} \rho(x / \varepsilon)$ | @sec:lcvx-test-functions |
| $\mathcal{D}'(\Omega)$ | 开集上的分布空间 $\Omega$ | @sec:lcvx-distributions |
| $\langle u, \varphi \rangle$ | 分布$u$在检验函数$\varphi$上的值 | @sec:lcvx-distributions |
| $\delta_a$ | 在$a$处的狄拉克δ函数，具有$\langle \delta_a, \varphi \rangle = \varphi(a)$ | @sec:lcvx-distributions |
| $\operatorname{pv} \frac{1}{x}$ | $1/x$的主值，是定义在$\mathbb{R}$上的一个分布 | @sec:lcvx-distributions |
| $\operatorname{supp} u$ | 分布的支撑集 $u$ | @sec:lcvx-distributions |
| $\partial^\alpha u$ | 分布的导数 $u$ | @sec:lcvx-derivatives |
| $H$ | Heaviside函数，$(0, \infty)$的指示函数 | @sec:lcvx-derivatives |
| $u * f$ | 分布与检验函数的卷积 | @sec:lcvx-fundamental |
| $H(U)$ | 在一个非空开集上的全纯函数空间 $U$ | @sec:lcvx-link-n5 |
