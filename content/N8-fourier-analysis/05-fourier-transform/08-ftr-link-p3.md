---
title: 链接：P3 中的特征函数
---

本节将本章与P3的特征函数进行比较。后续章节不依赖于此内容。

## 特征函数与密度 {#sec:ftr-p3-link link=P3}

P3第6章给$\mathbb{R}$上的分布律$\mu$配上它的特征函数$\varphi(t) = \int e^{itx} \, d\mu(x)$（@def:chf-characteristic）。如果$\mu$有密度$f$，那么$\varphi(t) = \int f(x) e^{itx} \, dx$，与@eq:ftr-transform比较可得
$$ \varphi(t) = \hat f\Big( {-\frac{t}{2\pi}} \Big) , \qquad \hat f(\xi) = \varphi(-2\pi \xi) . $$ {#eq:ftr-chf}
所以，除$t$的符号和因子$2\pi$外，N8的傅里叶变换就是密度的特征函数，而@prop:chf-density就是它的反演定理。作代换$t = -2\pi \xi$，@prop:chf-density中的公式$f(x) = \frac{1}{2\pi} \int e^{-itx} \varphi(t) \, dt$就变成$f(x) = \int \hat f(\xi) e^{2\pi i x \xi} \, d\xi$，即@thm:ftr-inversion的第2部分。

两个结果的出发点不同。@prop:chf-density只假设$\mu$是概率分布，且$\varphi \in L^1$，并证明$\mu$有连续密度。@thm:ftr-inversion的第2部分假设对任意$n$都有$\mathbb{R}^n$上的密度$f \in L^1$，它可以取复值，且$\hat f \in L^1$。证明也不同：P3由@thm:chf-inversion推出@prop:chf-density，而它的证明依赖狄利克雷积分；本章把$f$与高斯函数$G_\delta$做卷积，并用乘法公式。

其他结果也相应地成立。

- 唯一性。@thm:chf-uniqueness说$\varphi$决定$\mu$，对所有分布律都成立。@cor:ftr-injective说$\hat f$决定$f$，但只对具有密度的分布律成立。P3中的证明经过@thm:chf-inversion，它还原了$\mu$对区间赋予的测度。
- 区间。@thm:chf-inversion的核是$\frac{e^{-ita} - e^{-itb}}{it} = \int_a^b e^{-itu} \, du$，除$t$的符号外，它就是$\mathbf{1}_{[a,b]}$的特征函数。当$[a, b] = [-\frac12, \frac12]$，$\mu$是集中在$x$的点质量时，@thm:chf-inversion等于@prop:ftr-dirichlet-integral。两半$\frac12 \mu(\{a\})$和$\frac12 \mu(\{b\})$是方框在跳跃点处的值$\frac12$。
- 和。相互独立的$X + Y$与$X$、$Y$的密度为$f * g$。@prop:chf-sum的规则$\varphi_{X+Y} = \varphi_X \varphi_Y$则为@thm:ftr-convolution。
- 兰兰与柯西。@ex:chf-laplace-cauchy把密度$\frac12 e^{-|x|}$的特征函数$\frac{1}{1 + t^2}$反转，得到柯西项。这是第5.7节代入后的@eq:ftr-exp-inverted。
- 三角形。将$\hat \Lambda = \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$与$\xi = \frac{x}{2\pi}$互换可得$\Lambda(t) = \int \frac{1 - \cos x}{\pi x^2} e^{itx} \, dx$。这是@prop:chf-polya的第1部分。

高斯行也匹配：@thm:ftr-gaussian经伸缩后，结合@eq:ftr-chf得到标准正态密度的特征函数$e^{-t^2/2}$。

::: check chk:ftr-link-p3
1. 求均匀分布于$[-\frac12, \frac12]$区间上的随机变量的特征函数，使用盒子法。
2. 为什么@cor:ftr-injective不能证明@thm:chf-uniqueness？
3. 指数定律在$x > 0$上的密度为$e^{-x}$。求$\hat f$和$\varphi$，并解释为何$\varphi$不可积。
:::
