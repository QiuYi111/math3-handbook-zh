---
title: 普朗歇尔定理
---

盒子 $\chi = \mathbf{1}_{[-1/2, 1/2]}$ 的变换为 $\hat \chi(\xi) = \frac{\sin \pi \xi}{\pi \xi}$。第五章发现，该变换的平方在直线（@eq:ftr-sinc-square）上的积分是 $1$。盒子的平方在该直线上的积分也是 $1$（@fig:plch-opening）。本章证明：一个函数与其变换的平方积分总是相等，并利用这一性质为每一个平方可积函数给出一个变换。

::: figure fig:plch-opening {fig=n8-plch-opening width=0.95}
左边：$\chi^2$，方框的面积是$1$。右边：$\big(\frac{\sin \pi \xi}{\pi \xi}\big)^2$在$[-4, 4]$上。阴影部分覆盖$[-4, 4]$的面积是$0.9747$，覆盖整条线的面积是$1$。
:::

函数$\frac{\sin \pi x}{\pi x}$是平方可积的，但不可积，因此@def:ftr-fourier-transform的积分无法定义其变换。它的变换应为矩形函数。普朗歇尔定理使其精确化：该变换将$L^2(\mathbb{R}^n)$映射到自身，并保持长度和角度。

## 目标

学完本章后，你可以：

- 证明 Schwartz 函数的乘法公式$\lVert \hat f \rVert_2 = \lVert f \rVert_2$。
- 将变换扩展为$L^2(\mathbb{R}^n)$的酉算子，并将其计算为球域上积分的极限；
- 计算诸如$\int (\sin x / x)^4 \, dx$这样的积分，可从函数或其自相关函数的模长出发；
- 求用埃尔米特函数表示的变换的本征值，并证明这些本征值构成一个完备正交归一系；
- 用乘子定义希尔伯特变换，并以主值形式写出它；
- 陈述霍尔德-杨不等式，并说明指数$p > 2$为何需要第八章。

## 先决条件

第五章需要使用变换$L^1$（@def:ftr-fourier-transform）及其规则（@prop:ftr-rules），高斯函数（@thm:ftr-gaussian），施瓦茨空间$\mathcal{S}(\mathbb{R}^n)$（@def:ftr-schwartz）及其密度（@prop:ftr-schwartz-dense），乘法公式（@thm:ftr-multiplication）以及傅里叶逆变换（@thm:ftr-inversion）。从N6部分需要霍尔德不等式（@thm:lsp-holder）以及$L^p$（@thm:lsp-riesz-fischer）的完备性。还需要控制收敛定理（@thm:mct-dominated）、菲比定理（@thm:fub-fubini）和里斯子列定理（@prop:lsp-riesz-subsequence）。从N7部分需要完备正交系（@def:hilb-complete-system）和帕塞瓦尔恒等式（@thm:hilb-parseval）。第六章第三节使用了来自N3的均匀连续映射的延拓（@thm:cmpl-extension），第六章第六节使用了来自N5的狄利克雷积分（@prop:res-dirichlet-integral）和主值（@def:res-principal-value）。

如同@def:ftr-fourier-transform，$\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$适用于$f \in L^1(\mathbb{R}^n)$。在$L^2(\mathbb{R}^n)$上，内积为$\langle f, g \rangle = \int \overline{f} g$，对$f$呈共轭线性，如同N7，且$\lVert f \rVert_2^2 = \langle f, f \rangle$。
