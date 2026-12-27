---
title: 希尔伯特变换
---

在$L^2(\mathbb{R})$上，希尔伯特变换将傅里叶变换乘以$-i \operatorname{sgn} \xi$。因此它保持每一个范数$\lVert f \rVert_2$不变。它对其他范数$\lVert f \rVert_p$又做了什么？如同@exr:plch-hilbert-interval所示，块$1_{[0, 1]}$的变换为
$$ H 1_{[0,1]}(x) = \frac1\pi \log \Big| \frac{x}{x - 1} \Big| . $$ {#eq:hht-block}
@fig:hht-opening 说明了这一点。这个块属于每个 $L^p$。它的变换无界，因为在 $0$ 和 $1$ 处有对数奇点。它不可积，因为当 $|x|$ 很大时它接近 $\frac{1}{\pi x}$。所以 $H$ 在 $L^\infty$ 和 $L^1$ 上都不是有界的。但对每个满足 $1 < p < \infty$ 的 $p$，$|H 1_{[0,1]}|^p$ 的积分是有限的。

::: figure fig:hht-opening {fig=n13-hht-opening width=0.8}
块$1_{[0,1]}$（虚线）及其希尔伯特变换。该变换在$0$处趋于$-\infty$，在$1$处趋于$\infty$，在$x = 2$处取值为$\frac{1}{\pi} \log 2 = 0.2206$。曲线$\frac{1}{\pi x}$（细线）显示衰减情况。
:::

本章证明了$H$在$L^p(\mathbb{R})$上关于$1 < p < \infty$是有界的，并找出在$p = 1$处剩余的部分。核函数$\frac{1}{\pi x}$不可积，因此无法从核函数的大小得出有界性。每一个证明都必须利用核函数在$0$两侧部分相互抵消这一性质。

## 目标

学完本章后，你可以：

- 用代数恒等式证明$H$在$L^p$上的界，并给出$p = 2, 4, 8, \dots$中的常数。
- 用将$f$分为好部分和坏部分的方法，证明弱界$p = 1$。
- 对每个有限测度的集合$E$，求满足$|H 1_E| > \alpha$的集合的测度；
- 同时控制核的所有截断，并对几乎每个$x$求出极限$Hf(x)$；
- 推出傅里叶级数和傅里叶积分在$L^p$中对$1 < p < \infty$收敛；
- 证明拉德马赫和门绍夫定理，并说明卡拉松定理补充了什么；
- 把这些界转移到序列上；
- 计算希尔伯特变换及其水平集。

## 预备知识

从N8需要$L^2(\mathbb{R})$上的希尔伯特变换（@def:plch-hilbert，@thm:plch-hilbert-unitary，@prop:plch-principal-value）和傅里叶级数（@def:fser-partial-sum，@thm:fejr-fejer）。从第1章需要弱$L^p$（@def:hmx-weak-lp）、初升太阳引理（@lem:hmx-rising-sun）和@thm:hmx-majorant。从第2章需要Riesz–Thorin定理（@thm:hip-riesz-thorin）和受限弱型（@thm:hip-restricted）。从N6需要极大函数（@thm:ldiff-maximal-inequality，@prop:ldiff-maximal-lp）和依测度收敛（@prop:lsp-modes）。

除非文中说明是实值的，否则所有函数都取复值。$\log$是自然对数。对$f \in L^2(\mathbb{R})$，我们用$\hat f$表示N8中的变换$\mathcal{F} f$。$S(\mathbb{R})$是在某个有限测度集合外为零的简单函数构成的空间。
