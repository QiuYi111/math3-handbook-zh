---
title: 有界逆定理
---

第三章手工构造了算子的逆，并发现有些一一对应的算子（如$V$）其逆不是有界的。在这些例子中，值域不是闭的。开映射定理表明，若逆算子在整个巴拿赫空间上都有定义，则它一定有界。

::: theorem thm:omap-bounded-inverse (有界逆定理)
设$X$和$Y$是巴拿赫空间，并设$T \in B(X, Y)$。

1. 如果$T$是双射，那么$T^{-1}$有界。
2. 如果$T$是单射且值域是闭集，那么$T$从下方有界。
:::

::: proof
1. 根据@thm:omap-open-mapping的第2部分，$x = T^{-1} y$满足$\lVert x \rVert \le c \lVert y \rVert$。
2. 值域$R$是$Y$的闭子空间，因此是巴拿赫空间。第1部分适用于$T \colon X \to R$，且$\lVert x \rVert \le \lVert T^{-1} \rVert \, \lVert T x \rVert$。
:::

::: lean thm:omap-bounded-inverse
:::

第1部分是**有界逆定理**，第2部分是第3章中承诺的@thm:bop-closed-range的逆命题。两者合起来说明：巴拿赫空间之间的单射算子有闭值域，当且仅当它从下方有界。当$T$有核时，@thm:omap-open-mapping的第2部分在每个陪集$x + \ker T$中选出一个好的解。在第5.3节的例子中，$D$的核是常数函数，最佳常数$\frac32$来自每个陪集$V g + C$中的最佳选择。

例如，设$\varphi \in C[0, 1]$，并在$L^2[0, 1]$上设$(M_\varphi f)(x) = \varphi(x) f(x)$。若$\varphi$的零点构成零测集，则$M_\varphi$是单射。若在$[0, 1]$上$|\varphi| \ge c > 0$，则$\lVert M_\varphi f \rVert \ge c \lVert f \rVert$，且值域是闭的。现在设$\varphi$的零点构成零测集，并设$\varphi(x_0) = 0$。那么对每个$\varepsilon > 0$，存在$x_0$的一个区间$I$，使得在$I$上$|\varphi| < \varepsilon$。函数$f = \mathbb{1}_I / \sqrt{|I|}$满足$\lVert f \rVert = 1$和$\lVert M_\varphi f \rVert \le \varepsilon$。所以$M_\varphi$不从下方有界，由第2部分可知其值域不闭。第3章中的算子$M$就是$\varphi(x) = x$的情形。

## 比较范数

向量空间上的两个范数等价，如果其中一个不超过另一个的常数倍。

::: proposition prop:omap-equivalent-norms (两个完备范数)
设$\lVert \cdot \rVert_a$和$\lVert \cdot \rVert_b$是向量空间$X$上的范数，且$X$对两者都完备。若对所有$x$都有$\lVert x \rVert_b \le C \lVert x \rVert_a$，则这两个范数等价。
:::

::: proof
从$(X, \lVert \cdot \rVert_a)$到$(X, \lVert \cdot \rVert_b)$的恒等映射是巴拿赫空间之间的有界双射。它的逆有界，因此有界逆定理给出@thm:omap-bounded-inverse；所以$\lVert x \rVert_a \le C' \lVert x \rVert_b$。
:::

::: lean prop:omap-equivalent-norms
:::

在$C[0, 1]$上，$\lVert f \rVert_1 \le \lVert f \rVert_\infty$；而最大值范数是完备的。所以该命题可以判定$\lVert \cdot \rVert_1$在$C[0, 1]$上是否完备，正如@exr:omap-l1-incomplete要求你检验的那样。

## 可积函数的傅里叶系数

对$f \in L^1[-\pi, \pi]$，设$a_k$和$b_k$为它的傅里叶系数，因子$\frac{1}{\pi}$如N3所示，并设$F f = (a_0, a_1, b_1, a_2, b_2, \ldots)$。那么$|a_k|, |b_k| \le \frac{1}{\pi} \lVert f \rVert_1$，所以$F$是到$\ell^\infty$的有界算子，且$\lVert F \rVert \le \frac{1}{\pi}$。

::: proposition prop:omap-fourier-not-onto (傅里叶映射不是满射)
映射$F$是从$L^1[-\pi, \pi]$到$c_0$的单射算子，且不是到$c_0$的满射。
:::

::: proof
*到$c_0$中。* 区间$[c, d]$的示性函数满足$a_k = (\sin k d - \sin k c)/(k \pi)$、$b_k = (\cos k c - \cos k d)/(k \pi)$（对$k \ge 1$），这些系数趋于$0$。所以$F$把阶梯函数映到$c_0$中。由@thm:lsp-dense，阶梯函数在$L^1[-\pi, \pi]$中稠密；$F$有界，且$c_0$在$\ell^\infty$中闭。所以$F$把$L^1[-\pi, \pi]$映到$c_0$中。

*单射。* 设$F f = 0$，并设$G(x) = \int_{-\pi}^x f$。则$G$连续且$G(-\pi) = 0 = \pi a_0 = G(\pi)$。分部积分表明，$G$的系数$a_k$和$b_k$在$k \ge 1$上为$0$。由@thm:hilb-trig-complete，$G$是常数，所以$G = 0$，并且由@thm:ldiff-lebesgue-differentiation，$f = G' = 0$几乎处处成立。@exr:omap-fourier-injective给出了细节。

*不是满射的。* 如果 $F$ 映射到 $c_0$ 是满射，那么 @thm:omap-bounded-inverse 将给出一个常数 $C$，且对所有 $f$ 都有 $\lVert f \rVert_1 \le C \lVert F f \rVert_\infty$。@eq:baire-dirichlet-kernel 的 Dirichlet 核 $D_n = 1 + 2 \sum_{k=1}^n \cos k t$ 在 $0 \le k \le n$ 处有 $a_k = 2$，其余所有系数为 $0$。因此 $\lVert F D_n \rVert_\infty = 2$，尽管 $\lVert D_n \rVert_1 = 2 \pi L_n \to \infty$ 由 @eq:baire-lebesgue-constants 所保证。
:::

::: lean prop:omap-fourier-not-onto
:::

第一部分是黎曼-勒贝格引理。证明$F$不是满射，未发现位于$F$值域之外的零序列。$L^1$中函数的系数以多种速率趋于$0$，正如@fig:omap-fourier所示。

::: figure fig:omap-fourier {fig=n7-omap-fourier width=0.7}
三个函数在$L^1[-\pi, \pi]$中对数尺度上的最大值：$|a_k|$和$|b_k|$，分别为$|t|$（约$1/k^2$）、$[0, \pi]$的指示函数（约$1/k$）以及$|t|^{-1/2}$（约$1/\sqrt{k}$）。零序列$1 / \log(k + 1)$趋于$0$的速度比这三个函数都慢。该图并不表示这个序列位于范围之外。
:::

## 每一个可分的巴拿赫空间都是$\ell^1$的商空间。

::: proposition prop:omap-quotient-ell1 ($\ell^1$的商)
设$X \ne \{0\}$为可分的巴拿赫空间。存在$\ell^1$的一个闭子空间$M$，使得$\ell^1 / M$与$X$同构。
:::

::: proof
单位球$X$是可分的，因为它是一个可分度量空间的子集。设$(x_k)$在其中稠密，并令$T a = \sum_k a_k x_k$（$a \in \ell^1$）。该级数绝对收敛，且$\lVert T a \rVert \le \lVert a \rVert_1$。设$y \in B_X$满足$y \ne 0$，并令$\varepsilon > 0$。选取$k$使$\lVert x_k - y / \lVert y \rVert \rVert < \varepsilon$。则$a = \lVert y \rVert e_k$位于$\ell^1$的单位球内，且$\lVert T a - y \rVert < \varepsilon$。因此$T(B_{\ell^1})$的闭包包含$B_X$，而@thm:omap-open-mapping证明的步骤2在$\delta = 1$时表明$T$是满射的。

设$M$为$T$的核，它是一个闭子空间。映射$\tilde T [a] = T a$在$\ell^1 / M$上良定义，是线性的且双射。该映射是有界的，因为对每个$m \in M$都有$\lVert T a \rVert = \lVert T (a - m) \rVert \le \lVert a - m \rVert_1$。由@thm:bsp-ellp-complete和@thm:bsp-quotient-banach，空间$\ell^1 / M$是巴拿赫空间。由@thm:omap-bounded-inverse可知，$\tilde T$是同构（@def:bsp-isomorphism）。
:::

::: lean prop:omap-quotient-ell1
:::

事实上 $\tilde T$保持范数（@exr:omap-quotient-isometric）。

::: check chk:omap-bounded-inverse
1. $L^2[0, 1]$上的沃尔泰拉算子$V$有界且单射，其逆算子无界。这为何不违背@thm:omap-bounded-inverse？
2. 在$\ell^1$上，$\lVert x \rVert_\infty \le \lVert x \rVert_1$。证明这两个范数不等价。那么$(\ell^1, \lVert \cdot \rVert_\infty)$呢？
3. 设$D x = (x_k / k)$为$\ell^2$上的算子。证明$D$是单射，且值域稠密。它是满射吗？
:::
