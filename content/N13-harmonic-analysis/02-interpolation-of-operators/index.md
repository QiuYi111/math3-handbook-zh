---
title: 插值：Riesz-Thorin 和 Marcinkiewicz 定理
---

傅里叶变换有两个无需费力就得到的界。对$f \in L^1(\mathbb{R}^n)$，积分给出$\lVert \hat f \rVert_\infty \le \lVert f \rVert_1$。对$f \in L^2(\mathbb{R}^n)$，Plancherel 定理给出$\lVert \hat f \rVert_2 = \lVert f \rVert_2$。该变换在介于这两个空间之间的$L^{4/3}(\mathbb{R}^n)$上起什么作用？

取直线上的块 $f = 1_{[-1/2, 1/2]}$。它有 $\lVert f \rVert_{4/3} = 1$。它的变换是 $\frac{\sin \pi\xi}{\pi\xi}$，且 $\int \big( \frac{\sin \pi\xi}{\pi\xi} \big)^4 d\xi = \frac23$，所以 $\lVert \hat f \rVert_4 = (\frac23)^{1/4} = 0.9036$，这比 $\lVert f \rVert_{4/3}$ 小。N8 的豪斯多夫-杨不等式（@thm:plch-hausdorff-young）说：对每个 $f$，有 $\lVert \hat f \rVert_4 \le \lVert f \rVert_{4/3}$。N8 用到了它但没证明。本章从这两个界推出它。在 @fig:hip-opening 中，一个界是正方形上的一个点，两个已知点给出它们之间的线段。

::: figure fig:hip-opening {fig=n13-hip-opening width=0.62}
把界 $\lVert \hat f \rVert_q \le C \lVert f \rVert_p$ 画成点 $(\frac1p, \frac1q)$。已知两个点：$L^1 \to L^\infty$在$(1, 0)$，$L^2 \to L^2$在$(\frac12, \frac12)$。Riesz–Thorin 定理给出线段上的所有点。线段的中点 $(\frac34, \frac14)$ 是 $L^{4/3} \to L^4$。
:::

这个方法对每个具有两个这类界的线性算子都适用。另一种形式适用于极大函数这类非线性算子。

## 学习目标

学完本章后，你可以：

- 从一个类型图中读取，由另外两个类型所推出的边界关系。
- 证明三条线定理，并说明它允许的生长类型。
- 证明里斯兹-托林定理，并推导豪斯多夫-杨不等式以及卷积的杨不等式。
- 用 Schur 判别法估计算子的界，并求出核 $\frac{1}{x + y}$ 的精确范数；
- 证明 Marcinkiewicz 定理，并说明它的常数在端点处怎样增长。
- 运用递减重排和 Lorentz 空间；
- 证明 Hardy–Littlewood–Sobolev 不等式；
- 对一族依赖于复参数的算子进行插值；
- 计算矩阵从 $\ell^p$ 到 $\ell^q$ 的范数。

## 预备知识

第一章需要：分布函数 $d_f$（@def:hmx-distribution）和弱 $L^p$ 空间（@def:hmx-weak-lp）。N6 需要：Hölder 不等式（@thm:lsp-holder）、简单函数的稠密性（@thm:lsp-dense）、层饼公式（@prop:fub-layer-cake）、Tonelli 定理（@thm:fub-tonelli）和极大函数（@prop:ldiff-maximal-lp）。N5 需要：最大模原理（@cor:cif-maximum-boundary）和 @prop:res-keyhole 的积分。N8 需要：Plancherel 定理（@thm:plch-plancherel）。

除非文中说明是实函数，所有函数都取复值。简单函数只取有限多个值。$S(\mu)$ 是在有限测度集 $\mu$ 之外为零的简单函数构成的空间。数 $p'$ 是 $p$ 的共轭指数，满足 $1' = \infty$、$\infty' = 1$ 和 $\frac{1}{\infty} = 0$。
