---
title: 一致有界
---

一个连续函数族可以在每一点有界，却在某点附近每个区间上无界。巴尔（Baire）定理限制了这种情况的发生：在完备空间中，若一个函数族在每一点有界，则必存在某个球，在该球上整体有界。对于线性算子，一个球的有界性足以保证整个函数族的有界性。这就是巴拿赫与斯坦豪斯（Banach and Steinhaus）定理，它表明某些连续函数的傅里叶级数发散。

## 在每一点有界，在一个球上有界

::: proposition prop:baire-osgood (奥斯古德定理)
设$X$为非空完备度量空间，设$\mathcal{F}$为一族连续函数$X \to \mathbb{R}$，使得对每个$x \in X$，$\sup_{f \in \mathcal{F}} |f(x)| < \infty$成立。则存在非空开球$B$和数$n$，使得对一切$f \in \mathcal{F}$和一切$y \in B$，$|f(y)| \le n$成立。这样的球的并集在$X$中稠密。
:::

::: proof
对于$n \ge 1$设$A_n = \{ x \in X : |f(x)| \le n \text{ for all } f \in \mathcal{F} \}$。它是闭集$\{ x : |f(x)| \le n \}$的交集，因此是闭集。由假设可知，每个$x$都属于某个$n$中的$A_n$，所以$X = \bigcup_n A_n$。由@cor:baire-category的第3部分可知，集合$\bigcup_n \operatorname{int} A_n$是稠密的。其每个点都有一个在其内部的球，该球包含于某个$A_n$中，在该球上所有$|f|$的值都不超过$n$。
:::

该命题由奥斯古德提出，他于1897年对区间上的连续函数序列证明了它@osgood1897。同巴伊尔定理一样，完备性是必需的。下面的函数族@ex:baire-c00定义在一个不完备的空间上，它在每一点有界，但在任何球上都不一致有界。

## 巴拿赫与斯坦豪斯定理

对线性映射，一个球上的界由线性性质扩展到整个空间。我们使用第7章（@def:nsp-bounded-operator，@def:nsp-operator-norm）中的有界线性映射和算子范数。

::: theorem thm:baire-uniform-boundedness (一致有界原理)
设$V$为巴拿赫空间，设$W$为赋范空间，设$(T_i)_{i \in I}$为一族有界线性映射$V \to W$。

1. 若 $\sup_{i} \lVert T_i x \rVert < \infty$ 对每个 $x \in V$ 成立，则 $\sup_{i} \lVert T_i \rVert < \infty$。
2. 若$\sup_{i} \lVert T_i \rVert = \infty$，则满足$\sup_{i} \lVert T_i x \rVert = \infty$的点$x \in V$组成的集合在$V$中是余集，特别地是稠密的。
:::

::: proof
对于$n \ge 1$令$A_n = \{ x \in V : \lVert T_i x \rVert \le n \text{ for all } i \in I \}$。每个函数$x \mapsto \lVert T_i x \rVert$都是连续的，因为$\big| \lVert T_i x \rVert - \lVert T_i y \rVert \big| \le \lVert T_i \rVert \, \lVert x - y \rVert$。所以$A_n$是闭集。我们证明：若某个$A_n$包含一个以$B(x_0, r)$为中心、半径为$r > 0$的球，则对每个$i$有$\lVert T_i \rVert \le 2n/r$。

设 $\lVert u \rVert \le 1$ 和 $0 < s < r$。则 $x_0$ 和 $x_0 + su$ 位于 $B(x_0, r)$ 中，因此由 $T_i$ 的线性性，
$$ s \lVert T_i u \rVert = \lVert T_i(x_0 + su) - T_i x_0 \rVert \le n + n = 2n . $$
所以$\lVert T_i u \rVert \le 2n/s$，令$s \to r$可得$\lVert T_i u \rVert \le 2n/r$。这就给出了$\lVert T_i \rVert$的界。

1. 在假设$V = \bigcup_n A_n$下，由@cor:baire-category可知，某个$A_n$具有非空内部。因此某个$A_n$包含一个球，且$\sup_i \lVert T_i \rVert \le 2n/r$。
2. 如果范数无界，则没有$A_n$包含球。所以每个闭集$A_n$的内部为空，因而是无处稠密的。满足$\sup_i \lVert T_i x \rVert < \infty$的点构成稀疏集$\bigcup_n A_n$。其补集是余集，并且由@cor:baire-category可知是稠密的。
:::

::: lean thm:baire-uniform-boundedness
:::

巴拿赫与斯坦豪斯将第二部分称为奇点凝聚原理 [@banachsteinhaus1927]。

::: corollary cor:baire-pointwise-limit (有界线性映射的逐点极限)
设$V$为巴拿赫空间，$W$为赋范空间，$T_k \colon V \to W$为有界线性映射，使得对每个$x \in V$，$T x = \lim_k T_k x$存在。则$T$是有界线性映射，且$\lVert T \rVert \le \sup_k \lVert T_k \rVert < \infty$。
:::

::: proof
映射$T$是线性的，因为极限保持加法和数乘。收敛序列有界，所以对每个$x$，$\sup_k \lVert T_k x \rVert < \infty$成立；由@thm:baire-uniform-boundedness知$C = \sup_k \lVert T_k \rVert$有限。于是$\lVert T x \rVert = \lim_k \lVert T_k x \rVert \le C \lVert x \rVert$。
:::

::: lean cor:baire-pointwise-limit
:::

$V$的完备性是必需的。

::: example ex:baire-c00 (不完备空间上逐点有界的函数族)
设$c_{00}$为只有有限个非零项的实数序列空间，配备上确界范数。它不完备。设$T_n x = n x_n$，这是一个线性映射$c_{00} \to \mathbb{R}$，满足$|T_n x| \le n \lVert x \rVert_\infty$。对序列$e_n$，其第$n$项为$1$，其余项为$0$，故$|T_n e_n| = n$，所以$\lVert T_n \rVert = n$。对固定的$x \in c_{00}$，当$n$足够大时$x_n = 0$，故$\sup_n |T_n x| < \infty$。该族在每一点有界，但其范数无界。它在每个球$B(x_0, r)$上也无界：当$n$足够大时，$x_0 + \tfrac{r}{2} e_n$在这个球内，且$T_n$在该点取值为$\tfrac{nr}{2}$。
:::

## 傅里叶级数发散的连续函数

一个在$[-\pi, \pi]$上的连续函数$f$的傅里叶系数为
$$ a_k = \frac{1}{\pi} \int_{-\pi}^{\pi} f(t) \cos kt \, dt , \qquad b_k = \frac{1}{\pi} \int_{-\pi}^{\pi} f(t) \sin kt \, dt , $$
其傅里叶级数为$\tfrac{a_0}{2} + \sum_{k \ge 1} (a_k \cos kx + b_k \sin kx)$。它在$x = 0$处的部分和为
$$ S_n f(0) = \frac{a_0}{2} + \sum_{k=1}^n a_k = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(t) D_n(t) \, dt , \qquad D_n(t) = 1 + 2 \sum_{k=1}^n \cos kt . $$ {#eq:baire-dirichlet-kernel}
函数$D_n$是狄利克雷核。恒等式$2 \cos kt \sin \tfrac{t}{2} = \sin (k + \tfrac12) t - \sin (k - \tfrac12) t$使求和相消，得到$D_n(t) = \sin((n + \tfrac12) t)/\sin \tfrac{t}{2}$，其中$0 < |t| \le \pi$。

设$V$为在$[-\pi, \pi]$上具有$f(-\pi) = f(\pi)$的连续函数$f$的空间，以最大范数定义。它是$C[-\pi, \pi]$的一个闭子空间，因此是一个巴拿赫空间。对每一个$n$，映射$\varphi_n(f) = S_n f(0)$在$V$上是线性的。

::: proposition prop:baire-lebesgue-constants (某点处的部分和)
线性映射$\varphi_n \colon V \to \mathbb{R}$是有界的，且
$$ \lVert \varphi_n \rVert = \frac{1}{2\pi} \int_{-\pi}^{\pi} |D_n(t)| \, dt \ge \frac{4}{\pi^2} \log(n + 1) . $$ {#eq:baire-lebesgue-constants}
:::

::: proof
设$L_n = \tfrac{1}{2\pi} \int_{-\pi}^{\pi} |D_n|$。由@eq:baire-dirichlet-kernel，$|\varphi_n(f)| \le L_n \lVert f \rVert_\infty$，所以$\lVert \varphi_n \rVert \le L_n$。为证反向不等式，注意$D_n$在有限个点变号，这些点就是它在$[-\pi, \pi]$中的$2n$个零点。设$g$为$D_n$的符号函数，在这些零点附近长为$2\eta$的区间上改为连续函数，从$-1$线性变到$1$或反过来。则$g \in V$，因为$D_n$是偶函数，且$\lVert g \rVert_\infty \le 1$。由于$|D_n| \le 2n + 1$，$|\varphi_n(g) - L_n| \le \tfrac{1}{2\pi} \cdot 2n \cdot 2\eta \cdot 2(2n + 1)$，当$\eta \to 0$时它趋于$0$。所以$\lVert \varphi_n \rVert \ge L_n$。

为估计下界，对$t \in [0, \pi]$使用$\sin \tfrac{t}{2} \le \tfrac{t}{2}$，利用$D_n$的偶性，并作代换$u = (n + \tfrac12) t$：
$$ \int_{-\pi}^{\pi} |D_n| = 2 \int_0^\pi \frac{|\sin (n + \frac12) t|}{\sin \frac{t}{2}} \, dt \ge 4 \int_0^\pi \frac{|\sin (n + \frac12) t|}{t} \, dt = 4 \int_0^{(n + \frac12)\pi} \frac{|\sin u|}{u} \, du . $$
在$[(k - 1)\pi, k\pi]$上，被积函数至少为$|\sin u|/(k\pi)$，其积分值为$2/(k\pi)$。对$k = 1, \dots, n$求和：
$$ \int_{-\pi}^{\pi} |D_n| \ge \frac{8}{\pi} \sum_{k=1}^n \frac1k \ge \frac{8}{\pi} \log(n + 1) , $$
通过将和与$\int_1^{n+1} dx/x$进行比较。除以$2\pi$。
:::

数$L_n$称为勒贝格常数。它们按$\log n$的阶增长，所以$\sup_n \lVert \varphi_n \rVert = \infty$，且@thm:baire-uniform-boundedness的第2部分适用。

::: corollary cor:baire-fourier-divergence (傅里叶级数发散)
具有$f$的连续函数$f(-\pi) = f(\pi)$，其傅里叶级数在$0$处的部分和无界，构成$V$中的一个余集。特别地，存在一个连续函数，其傅里叶级数在$0$处发散。
:::

证明并未给出这样的函数的具体表达式，但它表明这类函数是典型的。

::: check chk:baire-uniform-boundedness
1. 设$T_n \colon \mathbb{R} \to \mathbb{R}$为$T_n x = n x$。该族在每一点有界吗？
2. 在@thm:baire-uniform-boundedness的证明中，为什么$x_0 + su$位于球$B(x_0, r)$内？
3. 计算 $D_1(t)$ 和 $L_1 = \tfrac{1}{2\pi} \int_{-\pi}^{\pi} |1 + 2 \cos t| \, dt$。
:::
