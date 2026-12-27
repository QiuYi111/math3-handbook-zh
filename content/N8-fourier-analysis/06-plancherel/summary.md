---
title: 本章小结
---

- 变换保持 $L^2$ 在 $\mathcal{S}(\mathbb{R}^n)$（@thm:plch-schwartz）上的范数，且箱体与 $\frac{\sin \pi \xi}{\pi \xi}$ 具有相同的能量。
- 该变换从$\mathcal{S}(\mathbb{R}^n)$延伸到一个单位算子$L^2(\mathbb{R}^n)$，即傅里叶-普朗歇尔变换（@def:plch-transform-l2）。它在$L^1 \cap L^2$上与积分一致，并且是截断变换（@thm:plch-plancherel、@prop:plch-limit）的$L^2$极限。
- 兰兰函数$h_n$满足$\hat h_n = (-i)^n h_n$（@prop:plch-hermite-transform），其归一化形式是$L^2(\mathbb{R})$（@thm:plch-hermite-basis）的完备正交基。该变换的特征值为$1, -i, -1, i$，且$\mathcal{F}^4 = I$（@cor:plch-eigenvalues）。
- 两个$L^2$函数的乘积的变换是它们变换的卷积（@prop:plch-product），自相关是能量谱$|\hat f|^2$的逆变换（@prop:plch-autocorrelation）。这得到$\int (\frac{\sin x}{x})^4 \, dx = \frac{2\pi}{3}$。
- 希尔伯特变换是乘子 $-i \operatorname{sgn}(\xi)$。它在 $H^2 = -I$（@thm:plch-hilbert-unitary）下是酉算子，并且是与 $\frac{1}{\pi x}$（@prop:plch-principal-value）做主值卷积的主值。
- 对于$1 \le p \le 2$，变换将$L^p$映射到$L^{p'}$，范数至多为$1$（@thm:plch-hausdorff-young）。缩放和啁啾现象表明，没有其他指数对成立。
- 这些算法通过一个稳定的递推关系计算埃尔米特函数（@alg:plch-hermite），比较函数与其变换的范数（@alg:plch-check），并利用快速傅里叶变换计算希尔伯特变换（@alg:plch-hilbert）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{F}$ | 兰兰在$L^2(\mathbb{R}^n)$上的傅里叶-普朗歇尔变换 | @sec:plch-extension |
| $H_n$ | 第$n$个埃尔米特多项式 | @sec:plch-hermite |
| $h_n$ | 第$n$个埃尔米特函数 | @sec:plch-hermite |
| $e_n$ | 标准埃尔米特函数 | @sec:plch-hermite |
| $A_f$ | $f$的自相关 | @sec:plch-convolution |
| $H$ | 赫尔伯特变换 | @sec:plch-hilbert |
| $p'$ | 共轭指数 $p/(p - 1)$ | @sec:plch-lp |
