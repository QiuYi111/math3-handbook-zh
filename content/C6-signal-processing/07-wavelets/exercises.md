---
title: 练习
---

::: exercise exr:wvlt-haar-four {level=1}
计算$(2, 6, 5, 1)$的哈尔变换，分两步进行@eq:wvlt-haar-step，并检验能量。
:::

::: exercise exr:wvlt-rebuild {level=1}
一条长度为$4$的记录，其最后的平均值为$6$，最后的差值为$-2$，且第一步的差值为$(\sqrt2, 0)$，所有数值均含有因子@eq:wvlt-haar-step。求该记录。
:::

::: exercise exr:wvlt-count {level=1}
设$f$在直线上是常数，只有一个跳跃点；设$\psi$是抽头数为$L$的滤波器对应的小波，如@thm:wvlt-cohen。当$L = 2$、$4$、$8$时，$\langle \psi_{j, k}, f \rangle$中满足$0 \le j < 10$的系数最多有几个可以非零？
:::

::: exercise exr:wvlt-haar-step {level=2}
证明 @prop:wvlt-haar-step。
:::

::: exercise exr:wvlt-haar-error {level=2}
设$|f(x) - f(y)| \le K|x - y|$在$[0, 1]$上成立，并设$P_j f$在每个长度为$2^{-j}$的区间上取$f$的平均值。证明$\lVert f - P_j f \rVert \le \frac{K}{\sqrt{12}} \, 2^{-j}$在$L^2([0, 1])$中成立，且当$f(x) = Kx$时取等号。函数@ex:wvlt-jump-third的误差是多少？
:::

::: exercise exr:wvlt-spline {level=2}
二次B样条函数是 $\varphi = \mathbf{1}_{[0, 1)} * \mathbf{1}_{[0, 1)} * \mathbf{1}_{[0, 1)}$。求其细化方程、滤波器 $h$ 以及 $m_0$ 在 $\pi$ 处的零阶数。平移后的函数是否正交？
:::

::: exercise exr:wvlt-orthogonal-hat {level=2}
设$\varphi$为@ex:wvlt-hat和$\hat\varphi_{\perp} = \hat\varphi/\sqrt F$的帽子函数。证明$\varphi_\perp$满足细化方程，求出其中的函数$m_0$，并验证@eq:wvlt-cmf。
:::

::: exercise exr:wvlt-check-four {level=2}
手动验证滤波器@eq:wvlt-four的和为$\sqrt2$，满足@eq:wvlt-cmf-taps，且满足$\sum_n g[n] = \sum_n n \, g[n] = 0$。为何这能提供关于斜坡信号的细节$0$？
:::

::: exercise exr:wvlt-lifting {level=2}
证明 @prop:wvlt-lifting。
:::

::: exercise exr:wvlt-lifting-filters {level=2}
把@eq:wvlt-lifting-five-three写成$s[k] = \sum_n u[n] \, x[2k + n]$和$d[k] = \sum_n v[n] \, x[2k + n]$。证明：由$x[n] = \alpha n + \beta$可推出$d = 0$和$s[k] = x[2k]$。
:::

::: exercise exr:wvlt-symmetric {level=3}
分三步证明@prop:wvlt-symmetric。

1. 利用@eq:wvlt-cmf-taps以及第一个和最后一个非零抽头，证明$M$是奇函数。
2. 设 $e[k] = h[2k]$ 和 $o[k] = h[2k + 1]$。证明 $|\hat e| = |\hat o|$，并推导出在每一个频率下成立的 $|\hat e|^2 = \frac12$。
3. 证明$e$只有一个非零抽头。
:::

::: exercise exr:wvlt-six-taps {level=3}
求用于$p = 3$、有$6$个抽头的滤波器的闭式表达。写出$r(\omega) = \alpha + \beta e^{-i\omega} + \gamma e^{-2i\omega}$，并从$\alpha + \gamma$的方程开始。
:::

::: exercise exr:wvlt-partition {level=3}
设$h$为一个有限滤波器，满足$m_0(0) = 1$和$m_0(\pi) = 0$，设$\varphi \in L^2(\mathbb{R})$具有有界支撑，并满足@eq:wvlt-refinement和$\int \varphi = 1$。设$S(x) = \sum_k \varphi(x - k)$。证明对几乎每一个$x$，有$S(x) = S(2x)$，并由$S$的傅里叶系数推得$S = 1$几乎处处成立。这是@prop:wvlt-strang-fix在$p = 1$上的情形，无需无穷乘积。
:::

::: exercise exr:wvlt-two-dimensions {level=3}
证明 @prop:wvlt-two-dimensions。
:::

::: exercise exr:wvlt-cohen {level=4 source=cohen1990}
对和为$\sqrt2$的有限共轭镜像滤波器，证明@ex:wvlt-stretched之后所述的科恩条件。

1. 设存在这样的集合$K$。修改@thm:wvlt-cohen的证明：不用区间，改为在$2^n K$处截断有限乘积，并证明$\varphi$的平移是正交的。
2. 设这些平移是正交归一的。利用$\sum_k |\hat\varphi(\xi + k)|^2 = 1$和$\hat\varphi$的连续性，找出一个集合$K$，使变换在该集合上没有零点。
3. 证明：@ex:wvlt-stretched的滤波器不存在这样的集合$K$。
:::

::: exercise exr:wvlt-symmetric-pairs {level=4 source=cohendaubechiesfeauveau1992}
设$1 \le q < p$，$y = \sin^2 \frac\omega2$，$m_0 = (1 - y)^q$，且$\tilde m_0 = (1 - y)^{p - q} B_p(y)$，其中$B_p$来自@eq:wvlt-smallest。

1. 证明@eq:wvlt-two-filters成立。两个对称滤波器各有多少个抽头？如果存在，$\psi$和$\tilde\psi$分别具有多少个消失矩？
2. 证明@eq:wvlt-product与$m_0$的乘积为$(\operatorname{sinc} \xi)^{2q}$。
3. 设$p = 2$，$q = 1$。证明在$[0, 1]$上$B_2(y) \, B_2(4y(1 - y)) < 6.5$成立。由此推出：当$|\xi| \ge 1$时，$\tilde m_0$的乘积至多为$C |\xi|^{-0.64}$，所以$\tilde\varphi \in L^2(\mathbb{R})$。
4. 对于这一组数据，证明$\langle \tilde\varphi, \varphi(\cdot - k) \rangle$等于$1$当且仅当$k = 0$成立，且等于$0$当且仅当$k \ne 0$成立。
:::

::: exercise exr:wvlt-compute {level=2 compute=true}
由$B_p$的零点计算$p = 2, \dots, 10$的滤波器@thm:wvlt-daubechies。输出方程@eq:wvlt-cmf-taps和$\sum_n n^m g[n] = 0$（$m < p$）中的最大误差。为什么第二个误差随$p$增大？
:::

::: exercise exr:wvlt-lean {level=1 lean=true}
在 Lean 4 中用 Mathlib 陈述并证明：对实数$a$、$b$，有$\big( \frac{a + b}{\sqrt2} \big)^2 + \big( \frac{a - b}{\sqrt2} \big)^2 = a^2 + b^2$。引理`div_pow`、`Real.sq_sqrt`和策略`ring`就足够了。
:::

::: lean exr:wvlt-lean
:::

## 讨论一下

- 向朋友说明数字$7$、$-2$、$-1$、$3$、$-1$、$-2$、$1$、$1$如何描述这个块信号，以及你会先丢掉其中哪一个。
- 与小组讨论：具有许多消失矩的小波，还是短小波？想想语音、照片以及心跳曲线。
- 用一个关于$y$中多项式的故事，来讲@thm:wvlt-daubechies的证明。
- 项目：用 5 抽头和 3 抽头这一对滤波器变换一张照片，把细小细节设为$0$，找出眼睛能看出的第一批误差。
