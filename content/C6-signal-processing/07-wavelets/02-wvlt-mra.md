---
title: 细节空间
---

设$V_j$是$L^2(\mathbb{R})$中在每个区间$[k 2^{-j}, (k + 1) 2^{-j})$上都为常数的函数空间。$V_j$上的正交投影取这些区间上的平均值。当$j$增加$1$时，空间变大，而从$V_j$到$V_{j + 1}$的一步增添了某一尺度上的细节（@fig:wvlt-spaces）。马拉特和迈耶发现，这些空间仅凭少数几条性质就足以建立一套理论。

::: definition def:wvlt-mra (多分辨率分析) {lean="none: Mathlib has no dilation and translation operators on L^2 of the line as maps on the closed subspaces, so a multiresolution analysis has no short definition there"}
一个**多分辨率分析**是若干个闭子空间$V_j \subseteq L^2(\mathbb{R})$、$j \in \mathbb{Z}$，具有以下四个性质。

1. 对所有 $j$，都有 $V_j \subseteq V_{j + 1}$。
2. $f(x)$在$V_j$中当且仅当$f(2x)$在$V_{j + 1}$中。
3. $\bigcap_j V_j = \{0\}$，且$\bigcup_j V_j$在$L^2(\mathbb{R})$中是稠密的。
4. 存在一个$\varphi \in V_0$，使得函数$\varphi(x - k)$、$k \in \mathbb{Z}$构成$V_0$的正交归一基。

函数$\varphi$是这一族的**缩放函数**。
:::

由性质2可知，函数$\varphi_{j, k}$、$k \in \mathbb{Z}$是$V_j$的正交归一基。我们用$P_j$表示在$V_j$上的正交投影。

::: figure fig:wvlt-spaces {fig=c6-wvlt-spaces width=0.95}
一个函数在$[0, 1]$上（细线）及其在$V_2$、$V_3$、$V_4$和$V_5$上的投影，以哈尔尺度函数为例（粗线）。每个投影在长度为$2^{-j}$的区间上取函数的平均值。在跳跃点附近，每种尺度上都有一个区间的误差保持较大。
:::

::: example ex:wvlt-shannon-spaces (两种情形)
1. 上面的阶梯函数取$\varphi = \mathbf{1}_{[0, 1)}$。这就是哈尔的多分辨率分析。
2. 设$V_j$为满足以下条件的$f \in L^2(\mathbb{R})$构成的空间：对几乎所有$|\xi| > 2^{j - 1}$都有$\hat f(\xi) = 0$。由@thm:smpl-orthonormal，函数$\operatorname{sinc}(x - k)$是$V_0$的一组正交归一基。所以$\varphi = \operatorname{sinc}$是尺度函数，这就是香农的多分辨率分析。投影$P_j$就是采样率为$2^j$的采样前的理想滤波器。
:::

## 尺度方程

由于$\varphi \in V_0 \subseteq V_1$，函数$\varphi$是$V_1$的基$\varphi_{1, n}(x) = \sqrt2 \, \varphi(2x - n)$的组合。因此存在一个$h \in \ell^2(\mathbb{Z})$，使得
$$ \varphi(x) = \sqrt2 \sum_{n \in \mathbb{Z}} h[n] \, \varphi(2x - n) , \qquad h[n] = \langle \varphi_{1, n}, \varphi \rangle . $$ {#eq:wvlt-refinement}
这是**尺度方程**。它说明$\varphi$由它自身的较小副本组成。对哈尔小波有$h[0] = h[1] = \frac{1}{\sqrt2}$，因为一个方框是两个半方框。序列$h$是一个滤波器，我们在其频率响应中乘以因子$\frac{1}{\sqrt2}$：
$$ m_0(\omega) = \frac{1}{\sqrt2} \, \hat h(\omega) = \frac{1}{\sqrt2} \sum_n h[n] \, e^{-in\omega} . $$ {#eq:wvlt-m0}
$\varphi(2x - n)$的变换为$\frac12 e^{-i\pi n \xi} \hat\varphi(\frac\xi2)$，依据平移规则和尺度变换规则（@prop:ftr-rules）。这些规则在$L^2(\mathbb{R})$上也成立，因为两边作为$L^2$中的元素都连续依赖于$\varphi$，如同@eq:plch-rules的情况。所以@eq:wvlt-refinement变成一个乘积：
$$ \hat\varphi(\xi) = m_0(\pi\xi) \, \hat\varphi\big( \tfrac\xi2 \big) . $$ {#eq:wvlt-refinement-hat}

::: proposition prop:wvlt-refinement (正交平移) {lean="none: the orthonormal translates and the refinement equation need the periodization of the Fourier transform on L^2 and the dilation operator, which Mathlib does not have"}
设 $\varphi \in L^2(\mathbb{R})$。

1. 平移族$\varphi(x - k)$，$k \in \mathbb{Z}$，正交归一当且仅当
$$ \sum_{k \in \mathbb{Z}} |\hat\varphi(\xi + k)|^2 = 1 \quad \text{for almost every } \xi . $$ {#eq:wvlt-orthonormal}
2. 若它们是正交归一的，且$\varphi$满足@eq:wvlt-refinement，其中$h \in \ell^2(\mathbb{Z})$，那么
$$ |m_0(\omega)|^2 + |m_0(\omega + \pi)|^2 = 1 \quad \text{for almost every } \omega . $$ {#eq:wvlt-cmf}
3. 若再加上$\varphi \in L^1(\mathbb{R})$和$|\hat\varphi(0)| = 1$，则$\varphi_{j, k}$、$k \in \mathbb{Z}$的闭包$V_j$构成以$\varphi$为尺度函数的多分辨率分析。
:::

::: proof
*第一部分。* 平移$\varphi(x - k)$的变换是$e^{-2\pi i k \xi} \hat\varphi(\xi)$。由普朗歇尔定理
$$ \int_{\mathbb{R}} \overline{\varphi(x)} \, \varphi(x - k) \, dx = \int_{\mathbb{R}} |\hat\varphi(\xi)|^2 e^{-2\pi i k\xi} \, d\xi = \int_0^1 F(\xi) \, e^{-2\pi i k \xi} \, d\xi , \qquad F(\xi) = \sum_l |\hat\varphi(\xi + l)|^2 . $$
函数$F$的周期为$1$，且在$[0, 1]$上可积。平移族正交归一，当且仅当$F$的第$k$个傅里叶系数在$k = 0$时为$1$，在$k \ne 0$时为$0$。由@thm:fser-uniqueness，这意味着$F = 1$几乎处处成立。

*第二部分。* 把$2\xi$代入$F$，并使用@eq:wvlt-refinement-hat。函数$m_0$的周期为$2\pi$，所以$l$为偶数的项带有因子$|m_0(2\pi\xi)|^2$，$l$为奇数的项带有因子$|m_0(2\pi\xi + \pi)|^2$：
$$ 1 = F(2\xi) = \sum_l \big| m_0(2\pi\xi + \pi l) \big|^2 \, \big| \hat\varphi\big( \xi + \tfrac l2 \big) \big|^2 = |m_0(2\pi\xi)|^2 F(\xi) + |m_0(2\pi\xi + \pi)|^2 F\big( \xi + \tfrac12 \big) . $$
右边对$F$的两个取值都等于$1$。

*第三部分。* 函数$\varphi_{j, k}$是$V_j$的一组正交归一基，所以性质2和性质4成立。由@eq:wvlt-refinement得$\varphi_{j, k} = \sum_n h[n] \, \varphi_{j + 1, 2k + n}$，所以性质1成立。对性质3，只需对一个稠密集中的每个$f$，证明当$j \to \infty$时$P_j f \to f$成立，当$j \to -\infty$时$P_j f \to 0$成立，因为$\lVert P_j \rVert \le 1$。于是，属于所有$V_j$的函数$f$满足$f = P_j f \to 0$。

首先设$\hat f$有界，且当$|\xi| > R$时$\hat f(\xi) = 0$，并设$2^j \ge 2R$。由普朗歇尔定理
$$ \langle \varphi_{j, k}, f \rangle = 2^{-j/2} \int_{|\xi| \le 2^{j - 1}} \overline{\hat\varphi(2^{-j} \xi)} \, \hat f(\xi) \, e^{2\pi i k 2^{-j} \xi} \, d\xi . $$
这些是定义在长度为$2^j$区间上的函数的傅里叶系数。因此帕塞瓦尔恒等式给出
$$ \lVert P_j f \rVert^2 = \sum_k |\langle \varphi_{j, k}, f \rangle|^2 = \int_{\mathbb{R}} |\hat\varphi(2^{-j} \xi)|^2 \, |\hat f(\xi)|^2 \, d\xi . $$ {#eq:wvlt-projection}
这里$|\hat\varphi| \le 1$由第一部分得到，$\hat\varphi$连续且$|\hat\varphi(0)| = 1$。由控制收敛定理，当$j \to \infty$时$\lVert P_j f \rVert^2 \to \lVert f \rVert^2$，所以$\lVert f - P_j f \rVert^2 = \lVert f \rVert^2 - \lVert P_j f \rVert^2 \to 0$。

现在设$f$为$0$在$[-R, R]$之外，且设$2^j R < \frac12$。由柯西-施瓦茨不等式，
$$ \lVert P_j f \rVert^2 \le \lVert f \rVert^2 \sum_k \int_{-R}^R |\varphi_{j, k}(x)|^2 \, dx = \lVert f \rVert^2 \sum_k \int_{-2^j R}^{2^j R} |\varphi(y - k)|^2 \, dy . $$
该和是函数$|\varphi|^2$在到$\mathbb{Z}$的距离不超过$2^j R$的所有点上的积分。当$j \to -\infty$时，由占优收敛定理，它趋于$0$。
:::

第3部分中的两类函数在$L^2(\mathbb{R})$中都是稠密的。方程@eq:wvlt-cmf仅是对滤波器的条件。这类滤波器在小波出现之前就已经为工程师所熟知。

::: definition def:wvlt-conjugate-mirror (共轭镜像滤波器)
一个序列$h \in \ell^2(\mathbb{Z})$是**共轭镜像滤波器**，如果$m_0 = \frac{1}{\sqrt2} \hat h$满足@eq:wvlt-cmf。
:::

::: lean def:wvlt-conjugate-mirror
:::

就抽头而言，@eq:wvlt-cmf说明$h$与其按偶数平移后的结果正交：
$$ \sum_n \overline{h[n]} \, h[n + 2k] = \begin{cases} 1 & k = 0 , \\ 0 & k \ne 0 . \end{cases} $$ {#eq:wvlt-cmf-taps}
事实上，左边是$|\hat h|^2$的指标为$2k$的傅里叶系数，只是指标可能差一个符号。和式$|\hat h(\omega)|^2 + |\hat h(\omega + \pi)|^2$恰好只保留偶数指标处的系数，并把它们加倍。

若$h$是具有有限个抽头的共轭镜像滤波器，且$\hat\varphi$连续并满足$\hat\varphi(0) \ne 0$，则@eq:wvlt-refinement-hat在$\xi = 0$处给出
$$ m_0(0) = 1 , \qquad \sum_n h[n] = \sqrt2 , \qquad m_0(\pi) = 0 , $$ {#eq:wvlt-sum}
最后一个值来自@eq:wvlt-cmf。因此$h$会传递缓慢的信号并阻止频率$\pi$。它是一个低通滤波器。

::: example ex:wvlt-hat (帽子函数；见图)
设$\varphi(x) = \max(0, 1 - |x - 1|)$，它是在$[0, 2]$上的一个帽子函数。由图形可见，它由三个宽度减半的帽子函数组成：
$$ \varphi(x) = \tfrac12 \varphi(2x) + \varphi(2x - 1) + \tfrac12 \varphi(2x - 2) , \qquad h = \tfrac{1}{2\sqrt2} \, (1, 2, 1) . $$
所以$\varphi$满足一个细化方程，其中$m_0(\omega) = \big( \frac{1 + e^{-i\omega}}{2} \big)^2$。但
$$ |m_0(\omega)|^2 + |m_0(\omega + \pi)|^2 = \cos^4 \tfrac\omega2 + \sin^4 \tfrac\omega2 = 1 - \tfrac12 \sin^2 \omega , $$
所以这些平移不是正交归一的。事实上，$\lVert \varphi \rVert^2 = \frac23$，且$\int \varphi(x) \varphi(x - 1) \, dx = \frac16$。和$F(\xi) = \frac23 + \frac13 \cos 2\pi\xi$介于$\frac13$与$1$之间。具有变换$\hat\varphi/\sqrt F$的函数，由第1部分知，其平移是正交归一的，但在任何有界区间之外，它都不为$0$。
:::

::: check chk:wvlt-mra
1. 在哈亚族中，对于哪个情况，$j$等于$\mathbf{1}_{[1/4, 1)}$在$V_j$中？
2. 尺度函数$\operatorname{sinc}$对应的$m_0$和$h$是什么？
3. $h = (\frac12, \frac12, \frac12, -\frac12)$是共轭镜像滤波器吗？$\sum_n h[n] = \sqrt2$是吗？
:::
