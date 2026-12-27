---
title: 线性相位
---

一个滤波器有增益，也有延迟。如果各频率的延迟不同，人声中的各个音调就会错开，尖锐的咔嗒声会变成一声短促的啁啾。对称的抽头可以避免这种情况。

::: definition def:fltr-linear-phase (线性相位滤波器)
设$h$是实信号，在$0 \le n \le M$之外$h[n] = 0$。如果抽头$h$是对称的，即对所有$n$都有$h[M - n] = h[n]$；或者反对称，即对所有$n$都有$h[M - n] = -h[n]$，那么这个滤波器是**线性相位滤波器**。它有$M + 1$个抽头。我们说它具有[线性相位]{.idx}，并区分四种类型：

| | $M$ 偶数 | $M$ 奇数 |
| --- | --- | --- |
| 对称 | 类 I | 类 II |
| 反对称 | 类型 III | 类型 IV |
:::

::: lean def:fltr-linear-phase
:::

将因子$e^{-i\omega M/2}$提出响应之外。对于对称抽头，项$n$和$M - n$组合成余弦；对于反对称抽头，组合成正弦：
$$ \hat h(\omega) = e^{-i\omega M/2} A(\omega), \quad A(\omega) = \sum_{n=0}^{M} h[n] \cos \big( (n - \tfrac M2)\, \omega \big) \qquad \text{(symmetric)}, $$ {#eq:fltr-symmetric}
$$ \hat h(\omega) = i\, e^{-i\omega M/2} A(\omega), \quad A(\omega) = \sum_{n=0}^{M} h[n] \sin \big( (\tfrac M2 - n)\, \omega \big) \qquad \text{(antisymmetric)}. $$ {#eq:fltr-antisymmetric}
实函数$A$是该滤波器的[幅度]{.idx}。幅度的大小就是增益，它可以为负。在$A(\omega) \ne 0$处，有$\frac{\hat h'}{\hat h} = -\frac{iM}{2} + \frac{A'}{A}$。因此由@def:ltis-group-delay，在每个这样的频率处群延迟都是$\frac M2$。

设$h$是类型 I，设通带外有$\hat x = 0$，且在那里$\lvert A - 1 \rvert \le \delta_p$。$h * x$和延迟信号$S^{M/2} x$的变换相差一个因子$A - 1$。因此由帕塞瓦尔恒等式得到
$$ \lVert h * x - S^{M/2} x \rVert_2 \le \delta_p\, \lVert x \rVert_2 . $$ {#eq:fltr-delay-error}
输出就是输入，只是晚了$\frac M2$步，相对误差至多为$\delta_p$。

::: proposition prop:fltr-four-types (四种类型及其零点) {lean="none: the four types of linear-phase filters with their polynomials in cos and their forced zeros need trigonometric identities and the Chebyshev polynomials in a form that Mathlib does not give as a short proof"}
设$h$为一个线性相位滤波器，具有$M + 1$个抽头和幅度$A$。存在一个实系数多项式$p$，具有以下性质。

(a) 类型 I：$A(\omega) = p(\cos \omega)$带$\deg p \le \frac M2$。每一个这样的$p$都出现。

(b) 类型 II：$A(\omega) = \cos \frac{\omega}{2} \cdot p(\cos \omega)$，所以 $A(\pi) = 0$。

(c) 类型 III：$A(\omega) = \sin \omega \cdot p(\cos \omega)$，所以 $A(0) = A(\pi) = 0$。

(d) 类型 IV：$A(\omega) = \sin \frac{\omega}{2} \cdot p(\cos \omega)$，因此 $A(0) = 0$。
:::

::: proof
（a）设 $K = \frac M2$。@eq:fltr-symmetric的$n = K \pm k$项相等，所以
$$ A(\omega) = \sum_{k=0}^{K} a_k \cos k\omega , \qquad a_0 = h[K], \quad a_k = 2h[K - k] \ (k \ge 1). $$ {#eq:fltr-type-one}
这里 $\cos k\omega = T_k(\cos \omega)$ 与次数为 $k$ 的切比雪夫多项式 $T_k$。多项式 $T_0, \dots, T_K$ 是次数不超过 $K$ 的多项式的基。因此，每一个次数为 $p$ 的多项式都恰好属于一个列表 $a_0, \dots, a_K$，且恰好属于一个对称多项式 $h$。

（c）同样地，$h[K] = 0$和$A(\omega) = \sum_{k=1}^{K} 2h[K - k] \sin k\omega$。商$\frac{\sin k\omega}{\sin \omega}$是$\cos \omega$的多项式。这适用于$k = 1$和$k = 2$，而$\sin (k+1)\omega = 2 \cos \omega \sin k\omega - \sin (k-1)\omega$给出下一个$k$。

(d) 现在这些数$\frac M2 - n$是$\pm(k + \frac12)$与整数$k \ge 0$这样的组合，而$A$是函数$\sin (k + \frac12)\omega$的线性组合。由
$$ \sin (k + \tfrac12)\omega - \sin (k - \tfrac12)\omega = 2 \cos k\omega \, \sin \tfrac{\omega}{2} $$
我们通过归纳法可知，每一个都是$\sin \frac{\omega}{2}$乘以$\cos \omega$的多项式。

（b）同样的论证适用于余弦，结果是 @exr:fltr-type-two。
:::

零点与滤波器的抽头值无关。低通滤波器必须具有$A(0) \approx 1$，因此属于类型I或II。高通滤波器需要$A(\pi) \approx 1$，因此属于类型I或IV。若希望具有对称性，则电话滤波器的抽头数必须为奇数。类型III符合@prop:ltis-hilbert-filter的希尔伯特滤波器，其响应在$0$和$\pi$处改变符号。

::: example ex:fltr-types (每种类型一个滤波器)
@fig:fltr-types展示了四个短滤波器，它们的最大增益均为$1$。

| 类型 | 抽头数 | 幅度 | 强制零点 |
| --- | --- | --- | --- |
| I | $\frac16 (1, 4, 1)$ | $\frac13 (2 + \cos \omega)$ | 无 |
| II | $\frac18 (1, 3, 3, 1)$ | $\cos^3 \frac{\omega}{2}$ | $\pi$ |
| III | $\frac12 (1, 0, -1)$ | $\sin \omega$ | $0$ 和 $\pi$ |
| IV | $\frac18 (-1, 3, -3, 1)$ | $\sin^3 \frac{\omega}{2}$ | $0$ |

对于类型 II，和 @eq:fltr-symmetric 等于 $\frac14 \cos \frac{3\omega}{2} + \frac34 \cos \frac{\omega}{2}$，而 $\cos 3t = 4 \cos^3 t - 3 \cos t$ 得到第三列。
:::

::: figure fig:fltr-types {fig=c6-fltr-types width=1}
@ex:fltr-types中四个滤波器的抽头（a）到（d）及其幅度（e）到（h）。大圆点标出该类型强制产生的零点。
:::

一个一型低通滤波器$h$有一个对应滤波器。滤波器$S^{M/2} \delta - h$具有幅度$1 - A$，因此它是一个高通滤波器，其两个误差互换。

::: check chk:fltr-linear-phase
1. 滤波器$(1, -1)$属于哪种类型？强制产生的是哪个零点？
2. 一个类型 I 滤波器有 91 个抽头，每秒处理 8000 个样本。输出延迟多少毫秒？
3. 设$h$和$g$关于$M + 1$和$N + 1$对称。为何$h * g$是对称的？$h * h$在$h$为IV型时属于何种类型？
:::
