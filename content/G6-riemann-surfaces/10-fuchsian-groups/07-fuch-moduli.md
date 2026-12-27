---
title: 模空间
---

一个亏格为$g \geq 1$的紧致曲面不能由$g$确定。本节探讨亏格为$g$的曲面有多少个。对于$g = 1$，我们已有完整答案。

## 环面

::: proposition prop:fuch-moduli-tori (环面的空间) {lean="none: the proof lifts a biholomorphic map between tori to an affine map of the plane, and Mathlib has no such lifting"}
映射$\tau \mapsto \mathbb{C}/\Lambda_\tau$是$H/\operatorname{PSL}(2, \mathbb{Z})$到双全纯等价类之下的环面集合的双射。所以$j$把这个集合与$\mathbb{C}$一一对应。
:::

::: proof
每个晶格都与某个$\Lambda_\tau$相似，其中$\tau \in H$，而相似的晶格给出双全纯的环面。反之，设$f \colon \mathbb{C}/\Lambda \to \mathbb{C}/\Lambda'$是双全纯的。它与$\mathbb{C} \to \mathbb{C}/\Lambda$复合后可提升为一个映射$\tilde{f} \colon \mathbb{C} \to \mathbb{C}$，而$f^{-1}$的一个提升给出一个逆映射，至多差一个平移。因此$\tilde{f}(z) = az + b$。对于$\omega \in \Lambda$，差$\tilde{f}(z + \omega) - \tilde{f}(z) = a \omega$在$\Lambda'$中。所以$a \Lambda \subset \Lambda'$；对$f^{-1}$同理，得到$a \Lambda = \Lambda'$。由@prop:ell-similar-lattices可知，晶格$\Lambda_\tau$和$\Lambda_{\tau'}$相似，当且仅当$\tau$和$\tau'$处于同一轨道。最后的结论就是@prop:fuch-j-invariant。
:::

因此，环面依赖于一个复参数。正方形环面和六边形环面是两个椭圆点$i$和$\rho$。它们是具有额外自同构且固定$0$的环面。

## 亏格至少为 2

设$\mathcal{M}_g$为亏格为$g$的紧黎曼面在双全纯映射下的等价类组成的集合，即亏格为$g$的**黎曼面模空间**。黎曼发现，亏格为$g \geq 2$的曲面依赖于$3g - 3$个复参数。这个数也可以由黎曼-罗赫定理得到。*全纯二次微分*局部可写成$f(z) \, dz^2$，其中$f$是全纯的。除以$\omega^2$后，对于满足$K = (\omega)$的全纯微分$\omega \neq 0$，这些函数正是$L(2K)$中的函数。

::: proposition prop:fuch-moduli-count (二次微分) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
在亏格为$g \geq 2$的紧黎曼面上，全纯二次微分构成一个维度为$l(2K) = 3g - 3$的向量空间。
:::

::: proof
由@prop:rroc-canonical得$\deg 2K = 4g - 4$，它大于$2g - 2$。所以由@prop:rroc-large-degree得$l(2K) = 4g - 4 + 1 - g = 3g - 3$。
:::

对于$g = 1$，我们有$K = 0$和$l(2K) = 1$，这又是参数的个数。以下事实我们不加证明地陈述。对于$X$，$X$的二次微分描述其复结构的小变化[@teichmuller1940]，而$\mathcal{M}_g$是一个复维数为$3g - 3$的空间。它和$H/\operatorname{PSL}(2, \mathbb{Z})$一样存在奇点，后者在$i$和$\rho$处有特殊点，这里的一些曲面带有自同构。通过加标记可以去掉这些奇点。$X$的一个*标记*是一个保持定向的同胚$M_g \to X$，这里只计同伦类。**泰希米勒空间**$\mathcal{T}_g$是带有标记的曲面模去与标记相容的双全纯映射得到的集合。对于$g \geq 2$，它与$\mathbb{R}^{6g - 6}$同胚；而$\mathcal{M}_g$是它模去一个离散群得到的商。对于$g = 1$，空间$\mathcal{T}_1$是$H$，群是$\operatorname{PSL}(2, \mathbb{Z})$。

芬切尔（Fenchel）和尼尔森（Nielsen）[@fenchelnielsen2003]给出的坐标使数$6g - 6$变得可见。我们也不加证明地陈述它们。一个亏格为$g$、带有双曲度量的曲面，可以沿$3g - 3$条互不相交的闭测地线剪开，得到$2g - 2$条*裤子*，即带三个洞的球面（@fig:fuch-pants）。每条裤子有三条边界曲线，且$\frac{1}{2} \cdot 3 (2g - 2) = 3g - 3$。三条长度决定一条裤子，并且所有长度都可能出现。每条曲线还多一个数：扭转。总共有$3g - 3$个长度和$3g - 3$个扭转。面积与@thm:fuch-area相符。一条裤子由两个直角六边形组成。由@cor:fuch-polygon-area，每个六边形的面积为$4 \pi - 3 \pi = \pi$，所以这个大曲面的面积为$2 \pi (2g - 2)$。

::: figure fig:fuch-pants {fig=g6-fuch-pants width=0.95}
(a) 亏格为$2$的曲面上的三条闭测地线。(b) 它们把曲面剪成两条裤子。长度$\ell_1, \ell_2, \ell_3$和三个扭转（箭头）在带有标记的情况下决定这个曲面。扭转是实数，也计算整圈的扭转。
:::

::: check chk:fuch-moduli
1. $\mathbb{C}/(\mathbb{Z} + 2i \mathbb{Z})$和$\mathbb{C}/(\mathbb{Z} + \frac{i}{2} \mathbb{Z})$是否是双全纯等价的？
2. 亏格为$3$的曲面有几个实参数？有几条测地线能把这样的曲面剪成裤子？一共剪成几条裤子？
:::
