---
title: 一个连续但没有导数的函数
---

函数$|x|$连续，但在0处没有导数。把平移后的副本相加，如$|x| + |x - 1| + |x - 2|$所示，会得到更多折角，但仍是有限个。直到19世纪中叶，许多数学家还认为连续函数在大多数点处有导数。Weierstrass于1872年给出了反例：一个余弦波级数的和，每一项的频率更高、振幅更小。@fig:fs-weierstrass-function展示了它的部分和。

::: figure fig:fs-weierstrass-function {fig=n1-weierstrass-function width=1}
Weierstrass函数$W(x) = \sum_{k \ge 0} 2^{-k} \cos(3^k \pi x)$在$[0, 2]$上的部分和。(a) 前1项（点线）、2项（虚线）和3项（实线）之和。每增加一项，波形数量变为三倍，高度减半。(b) 前6项之和。其余各项的贡献至多为$2^{-6} + 2^{-7} + \cdots = 2^{-5}$，因此这幅图像与$W$的图像相差不超过$0.032$。
:::

取$M_k = 2^{-k}$的M判别法立刻表明$W$连续。证明它没有导数则更难（@exr:fs-weierstrass-nowhere）。我们用锯齿函数代替余弦函数构造一个函数，证明同样的结论，其斜率容易计算。设$s(x)$为$x$到最近整数的距离。于是$s(x) = x$在$[0, \tfrac12]$上成立，$s(x) = 1 - x$在$[\tfrac12, 1]$上成立，且$s(x + 1) = s(x)$。在每个区间$[\tfrac m2, \tfrac{m+1}2]$上，其中$m$为整数，$s$是线性的，斜率为$1$或$-1$。

::: definition def:fs-takagi (Takagi函数)
**Takagi函数**为
$$ T(x) = \sum_{k=0}^\infty \frac{s(2^k x)}{2^k} , \qquad x \in \mathbb{R} . $$ {#eq:fs-takagi}
:::

各项满足$0 \le s(2^k x)/2^k \le 2^{-k-1}$和$\sum_{k \ge 0} 2^{-k-1} = 1$，所以级数在每个$x$处收敛，且$0 \le T(x) \le 1$。每一项都连续，因为$|s(x) - s(y)| \le |x - y|$：对每个整数$m$，有$|x - m| \le |x - y| + |y - m|$，所以$s(x) \le |x - y| + s(y)$，$x$与$y$互换后同理。由@cor:fs-termwise知$T$在每个$[a, b]$上连续，从而在$\mathbb{R}$上连续。其图像见@fig:fs-blancmange。

::: example ex:fs-takagi-values (Takagi函数的值)
1. $T(0) = 0$，且$T(x + 1) = T(x)$，因为$2^k$是整数。
2. $T(\tfrac12) = s(\tfrac12) = \tfrac12$，因为当$k \ge 1$时$2^k \cdot \tfrac12$是整数。同理$T(\tfrac14) = s(\tfrac14) + \tfrac12 s(\tfrac12) = \tfrac14 + \tfrac14 = \tfrac12$。
3. $T(\tfrac13) = \tfrac23$。对每个$k$，数$2^k$除以3的余数是1或2，所以$s(2^k/3) = \tfrac13$，从而$T(\tfrac13) = \tfrac13 \sum_{k \ge 0} 2^{-k} = \tfrac23$。这是$T$的最大值[@allaart2012]。
:::

::: figure fig:fs-blancmange {fig=n1-blancmange width=1}
高木函数。(a)@eq:fs-takagi的前 1、2、3 项之和$T_1$、$T_2$和$T_3$（分别为虚线、点线、点划线），以及$T$（实线）。每个部分和都是一条折线，折角永远不会停止。(b) 在$[\tfrac14, \tfrac12]$上的$T$。在那里，对$t \in [0, 1]$有$T(\tfrac14 + \tfrac t4) = \tfrac12 + \tfrac14 T(t)$，所以这个观察窗内包含整条曲线图像的一份复制，高度为原来的四分之一，位于高度为$\tfrac12$的虚线处。
:::

为说明$T$没有导数，我们比较弦的斜率。端点分别位于$x$两侧的可导函数的弦，斜率接近$f'(x)$。

::: lemma lem:fs-straddle (跨越一个点的弦)
设$f$在$x$处可导，且$u_n \le x \le v_n$满足$u_n < v_n$和$v_n - u_n \to 0$。则
$$ \frac{f(v_n) - f(u_n)}{v_n - u_n} \to f'(x) . $$
:::

::: proof
对$y \ne x$，令$r(y) = \dfrac{f(y) - f(x)}{y - x} - f'(x)$，并令$r(x) = 0$。由@def:derivative，当$y \to x$时$r(y) \to 0$，且对所有$y$有$f(y) = f(x) + f'(x)(y - x) + r(y)(y - x)$。用$y = u_n$处的式子减去$y = v_n$处的式子，再除以$v_n - u_n$：
$$ \frac{f(v_n) - f(u_n)}{v_n - u_n} - f'(x) = r(v_n)\frac{v_n - x}{v_n - u_n} + r(u_n)\frac{x - u_n}{v_n - u_n} . $$
两个分数都属于$[0, 1]$，所以右边的绝对值至多为$|r(v_n)| + |r(u_n)|$。由$|v_n - x| \le v_n - u_n$和$|x - u_n| \le v_n - u_n$，$u_n$和$v_n$都趋于$x$，所以由@cor:cont-sequential知$r(u_n) \to 0$和$r(v_n) \to 0$。
:::

::: lean lem:fs-straddle
:::

::: theorem thm:fs-takagi-nowhere (Takagi函数没有导数)
Takagi函数$T$在$\mathbb{R}$上连续，且在$\mathbb{R}$的任何点处都不可导。
:::

::: proof
连续性如上所示。固定$x \in \mathbb{R}$，对于$n \ge 1$，令$j_n$为满足$u_n = j_n/2^n \le x < (j_n + 1)/2^n = v_n$的整数。设$D_n$为$T$在$u_n$与$v_n$之间的斜率。由@eq:fs-takagi，
$$ D_n = \frac{T(v_n) - T(u_n)}{2^{-n}} = \sum_{k=0}^\infty 2^{n-k} \big( s(2^k v_n) - s(2^k u_n) \big) . $$
对于$k \ge n$，数值$2^k u_n$和$2^k v_n$是整数，因此该项为0。对于$k < n$，点$2^k u_n$和$2^k v_n$是$2^{k-n}$的相邻倍数。每个半整数$\tfrac m2$都是$2^{k-n}$的倍数，因为$n - k \ge 1$，所以不存在严格位于这两个点之间的半整数。因此，在这两点之间的区间上，$s$是线性的，斜率为$\pm 1$，且$s(2^k v_n) - s(2^k u_n) = \pm 2^{k-n}$。所以
$$ D_n = \sum_{k=0}^{n-1} (\pm 1) , $$
$n$项之和，每项为$1$或$-1$。当$n$为偶数时，这个和是偶数；当$n$为奇数时，它是奇数。所以$D_{n+1} - D_n$是奇数，且对所有$n$都有$|D_{n+1} - D_n| \ge 1$。数列$(D_n)$不是柯西列，因此它没有极限。如果$T$在$x$处有导数，那么由@lem:fs-straddle可得$D_n \to T'(x)$。因此$T$在$x$处没有导数。
:::

对于$x = \tfrac13$，初始斜率是$D_1, \dots, D_6 = 1, 0, 1, 0, 1, 0$，而对于$x = 0$，它们是$D_n = n$。在两种情况下，靠近$x$的弦并不趋于一个固定斜率。每个图形窗口都包含整个图形的一个副本，如同@fig:fs-blancmange(b)所示，因此角点在每一尺度上都会重复。

::: pitfall pit:fs-chord-straddle
@lem:fs-straddle需要两端分别位于$x$两侧的弦。对于位于同一侧的弦，其斜率可能不趋近于$f'(x)$。设$f(x) = x^2 \sin(1/x)$为$x \ne 0$和$f(0) = 0$，并取$\sin$自第16章。则$|f(x)| \le x^2$给出$f'(0) = 0$。对于$u_n = 1/(2\pi n + \pi/2)$和$v_n = 1/(2\pi n - \pi/2)$，两者均为正，有$f(u_n) = u_n^2$和$f(v_n) = -v_n^2$，且这些弦的斜率趋近于$-2/\pi$，而非0（@exr:fs-one-sided-chords）。因此在上述证明中，点$u_n \le x < v_n$必须跨越$x$。
:::

::: check chk:fs-nowhere-differentiable
1. 计算 $T(\tfrac18)$ 和 $T(\tfrac34)$。
2. 计算证明中$x = 0$的斜率$D_1$、$D_2$和$D_3$。
3. 为什么M检验表明魏尔斯特拉斯函数$W$的@fig:fs-weierstrass-function是连续的？
:::
