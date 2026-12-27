---
title: 奇异同调
---

单纯同调需要把空间切割成单纯形，但两种切割是否给出同调群并不明显。奇异同调一次性考虑所有从单纯形到空间的映射。它不需要选择切割，所以从一开始就是空间的不变量，连续映射也会作用于它。代价是规模：链群是不可数集上的自由群，我们无法直接计算。

## 奇异链

::: definition def:shom-singular (奇异同调群)
设$X$为一个空间。维度为$n$的**奇异单纯形**在$X$中是映射$\sigma \colon \Delta^n \to X$。以奇异$n$-单纯形为基的自由阿贝尔群$C_n(X)$称为**奇异链**群，其度数为$n$。奇异单纯形的边界是
$$ \partial \sigma = \sum_{i=0}^{n} (-1)^i \, \sigma \circ \delta_i , $$ {#eq:shom-singular-boundary}
并按线性性延拓到链上，且对$n < 0$规定$C_n(X) = 0$。$X$的**奇异同调**是$H_n(X) = H_n(C(X))$。
:::

这里，映射是连续函数，如同第一章所述。奇异单纯形不必是单射的：常值映射$\Delta^n \to X$是一个奇异单纯形。奇异$n$-单纯形的集合$X_n$，在$d_i \sigma = \sigma \circ \delta_i$下满足@eq:shom-delta-identity。事实上，对于$i < j$，@eq:shom-face-identity给出
$$ d_i d_j \sigma = \sigma \circ \delta_j \circ \delta_i = \sigma \circ \delta_i \circ \delta_{j-1} = d_{j-1} d_i \sigma . $$
所以由@prop:shom-dd得$\partial \partial = 0$，因此$C(X)$是一个链复形。

一个奇异$1$-单纯形就是一条路径。我们通过$(1 - s, s) \leftrightarrow s$把$\Delta^1$与$I = [0, 1]$等同。于是$\delta_0$把点$\Delta^0$送到$e_1 = 1$，$\delta_1$把它送到$e_0 = 0$。因此从$x$到$y$的路径$f$的边界是$\partial f = y - x$，这里用一个点表示取该值的奇异$0$-单纯形。闭路径是$1$-闭链。一个奇异$2$-单纯形$\tau$有三条边$\tau \circ \delta_0$、$\tau \circ \delta_1$和$\tau \circ \delta_2$，它们分别是从$\tau(e_1)$到$\tau(e_2)$、从$\tau(e_0)$到$\tau(e_2)$、从$\tau(e_0)$到$\tau(e_1)$的路径。

## 诱导映射

设$f \colon X \to Y$是一个映射。它把$X$中的每个奇异单纯形$\sigma$送到$Y$中的奇异单纯形$f \circ \sigma$。再按线性性延拓到$f_\sharp \colon C_n(X) \to C_n(Y)$。

::: lemma lem:shom-functor (映射作用于同调。)
映射$f_\sharp$是一个链映射。所以$f$诱导了同态$f_* \colon H_n(X) \to H_n(Y)$。对于映射$f \colon X \to Y$和$g \colon Y \to Z$，有$(g \circ f)_* = g_* \circ f_*$和$(\mathrm{id}_X)_* = \mathrm{id}$。
:::

::: proof
对于一个奇异单纯形 $\sigma$，
$$ \partial f_\sharp \sigma = \sum_i (-1)^i f \circ \sigma \circ \delta_i = f_\sharp \partial \sigma . $$
所以$f_\sharp$是一个链映射，而@prop:shom-chain-map-homology给出$f_*$。另外$(g \circ f)_\sharp = g_\sharp \circ f_\sharp$和$(\mathrm{id}_X)_\sharp = \mathrm{id}$在每个单纯形上成立，因此在链上也成立，并且通过@prop:shom-chain-map-homology传递到同调中。
:::

所以同胚的空间有同构的同调群：如果$f$有逆映射$g$，那么$g_* f_* = \mathrm{id}$和$f_* g_* = \mathrm{id}$。用范畴的语言说，$H_n$是从空间到阿贝尔群的函子，而$\pi_1$是从带基点的空间到群的函子（@def:fgrp-induced）。

## 路径连通分量

一个奇异单纯形的像是路径连通的，因为$\Delta^n$是凸的。所以它落在$X$（@def:tcon-path-component）的某一个路径连通分支里。这使得链复形分成若干部分。

::: lemma lem:shom-components (同调在路径连通分量上分解) {lean="none: this library has not stated it yet"}
设$X_\alpha$是$X$的路径连通分支，$i_\alpha \colon X_\alpha \to X$是包含映射。则映射$(i_\alpha)_*$给出一个同构。
$$ \bigoplus_\alpha H_n(X_\alpha) \cong H_n(X) . $$
:::

::: proof
$X$中的每个奇异单纯形恰好落在一个$X_\alpha$里，所以$C_n(X) = \bigoplus_\alpha C_n(X_\alpha)$。$X_\alpha$中单形的边界是$X_\alpha$中的链，所以$\partial$保持这个分解。闭链和边界也按同样方式分解，它们的商也分解。
:::

::: theorem thm:shom-h0 (零度上的同调)
对每个空间$X$，$H_0(X)$是以$X$的路径连通分支为基的自由阿贝尔群。$H_0(X)$中两个点属于同一个类，当且仅当它们位于同一个路径连通分支中。
:::

::: proof
由@lem:shom-components可以假设$X$路径连通且非空。每个$0$-链都是闭链，因为$C_{-1}(X) = 0$。用$\varepsilon(\sum_x m_x x) = \sum_x m_x$定义$\varepsilon \colon C_0(X) \to \mathbb{Z}$。它是满射。对一条路径$f$，得到$\varepsilon(\partial f) = \varepsilon(y - x) = 0$，所以$B_0(X) \subseteq \ker \varepsilon$。

固定一个点 $x_0$。对每个点 $x$，选择一条从 $x_0$ 到 $x$ 的路径 $\gamma_x$。$\ker \varepsilon$ 中的链 $c = \sum_x m_x x$ 是
$$ c = \sum_x m_x x - \Big( \sum_x m_x \Big) x_0 = \sum_x m_x (x - x_0) = \partial \Big( \sum_x m_x \gamma_x \Big) . $$
所以$\ker \varepsilon = B_0(X)$，并且$\varepsilon$诱导出同构$H_0(X) \cong \mathbb{Z}$，它把每个点的类送到$1$。
:::

例如，具有离散拓扑的三个点的集合有三个路径连通分量，所以$H_0 \cong \mathbb{Z}^3$。G1的拓扑正弦曲线是连通的但有两个路径连通分量，所以$H_0 \cong \mathbb{Z}^2$。同调看到的是路径连通分量，而不是连通分量。

## 一点的同调

::: theorem thm:shom-point (一点的同调)
对于只有一个点$P$的空间，$H_0(P) \cong \mathbb{Z}$，并且对$n \ne 0$有$H_n(P) = 0$。
:::

::: proof
在每个次数$n \ge 0$上，恰好有一个奇异单纯形，即常值映射$\sigma_n$。所以$C_n(P) = \mathbb{Z} \sigma_n$。$\sigma_n$的每个面都是$\sigma_{n-1}$，所以
$$ \partial \sigma_n = \sum_{i=0}^{n} (-1)^i \sigma_{n-1} = \begin{cases} \sigma_{n-1} & n \ge 2 \text{ even} , \\ 0 & n \text{ odd} . \end{cases} $$
这个复数是
$$ \cdots \xrightarrow{\ 1\ } \mathbb{Z} \xrightarrow{\ 0\ } \mathbb{Z} \xrightarrow{\ 1\ } \mathbb{Z} \xrightarrow{\ 0\ } \mathbb{Z} \to 0 , $$
以$\partial_1 = 0$、$\partial_2 = 1$、$\partial_3 = 0$等表示。当$n$为奇数时，得到$\ker \partial_n = \mathbb{Z}$和$\operatorname{im} \partial_{n+1} = \mathbb{Z}$，因此$H_n = 0$。当$n \ge 2$为偶数时，得到$\ker \partial_n = 0$。在$0$次时，有$\ker \partial_0 = \mathbb{Z}$和$\operatorname{im} \partial_1 = 0$，所以$H_0 = \mathbb{Z}$。
:::

## 约化同调

度为$0$时，一个点的群$\mathbb{Z}$很麻烦：一个空间只有在它为空时，各维同调才全为平凡群。约化同调去掉了这个群。

::: definition def:shom-reduced (约化同调) {lean="none: Mathlib has singular homology, but not reduced homology"}
设$X$为非空空间。增广链复形$\tilde{C}(X)$在每个维数$n \ne -1$上都与$C(X)$一致，并且它有$\tilde{C}_{-1}(X) = \mathbb{Z}$，增广映射为$\varepsilon \colon C_0(X) \to \mathbb{Z}$，即$\varepsilon(\sum m_x x) = \sum m_x$，视作$\partial_0$。它的同调就是$X$的**约化同调**$\tilde{H}_n(X)$。
:::

该复形是链复形，因为由@thm:shom-h0的证明可知$\varepsilon \partial_1 = 0$。它只在维数$0$和$-1$上与$C(X)$不同。所以对$n \ge 1$有$\tilde{H}_n(X) = H_n(X)$，并且$\tilde{H}_0(X) = \ker \varepsilon / B_0(X)$。映射$\varepsilon$是满射，所以$\tilde{H}_{-1}(X) = 0$。序列$0 \to \tilde{H}_0(X) \to H_0(X) \to \mathbb{Z} \to 0$是正合的，并且因为$\mathbb{Z}$是自由群而分裂：一个点的类映射到$1$。所以
$$ H_0(X) \cong \tilde{H}_0(X) \oplus \mathbb{Z} . $$
由@thm:shom-h0，$\tilde{H}_0(X)$是秩比路径连通分支数少一的自由群。由@thm:shom-point，对一切$n$有$\tilde{H}_n(P) = 0$。映射$f \colon X \to Y$满足$\varepsilon \circ f_\sharp = \varepsilon$，因此它也在约化同调上诱导映射。

## 奇异单纯集

奇异单形$X_n$的集合连同面映射$d_i$构成一个Δ复形$S(X)$。它们还有更多的结构。将位置$i$和$i + 1$处的坐标相加的映射$s_i \colon \Delta^{n+1} \to \Delta^n$给出退化映射$\sigma \mapsto \sigma \circ s_i$：从$X_n$到$X_{n+1}$。带有面映射和退化映射、且满足这些映射恒等式的集合构成一个单纯集，而$S(X)$称为$X$的奇异单纯集。F6 把单纯集看作有限有序集范畴上的函子。

德尔塔复形$S(X)$的空间$|S(X)|$中，每个映射$\Delta^n \to X$对应一个$n$-单形。映射$\sigma$本身定义了一个映射$|S(X)| \to X$，$[\sigma, t] \mapsto \sigma(t)$。可以证明它诱导所有同伦群上的同构，所以每个空间在相差这样的映射意义下，都是某个德尔塔复形的空间。

另一个连接空间与复形的桥梁是开覆盖的神经。设$\mathcal{U}$是$X$的开覆盖。它的神经是以$\mathcal{U}$为顶点集的单纯复形，其单形是有公共点的有限非空族。例如，用三个开弧覆盖$S^1$，每两个弧相交，但三者没有公共点。这样的神经是三角形的边界，即一个圆。设覆盖是有限的，且$X$是仿紧的，例如度量空间。当覆盖中各集合的所有非空有限交都可缩时，神经的空间与$X$同伦等价。这就是神经定理，我们引用[@hatcher2002，推论 4G.3]。F6 将再讨论范畴的神经。

::: check chk:shom-singular
1. 设$\sigma \colon \Delta^2 \to X$为常数，其值为$x$。计算$\partial \sigma$。
2. $\mathbb{R}$的子空间$\{ 0 \} \cup [1, 2] \cup \{ 1/n : n \ge 2 \}$的$H_0$是什么？请以基数形式给出它的秩。
3. 设$X$为两个不相交圆的并集。$\tilde{H}_0(X)$是什么？
:::
