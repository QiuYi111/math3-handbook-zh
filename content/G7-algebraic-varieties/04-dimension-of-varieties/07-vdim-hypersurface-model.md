---
title: 超曲面已足够
---

## 投影一条空间曲线

设$\operatorname{char} k \ne 2$，设$X \subseteq \mathbb{A}^3$为曲线$y^2 = x + 1$，$z^2 = x - 1$。通过$(x, y, z) \mapsto (x, u)$沿$u = y + z$投影到一个平面。我们有$u^2 = 2x + 2yz$和$(yz)^2 = x^2 - 1$。所以$(u^2 - 2x)^2 = 4(x^2 - 1)$，即
$$ u^4 - 4xu^2 + 4 = 0 . $$ {#eq:vdim-plane-model}
在$X$上我们有$(y + z)(y - z) = 2$，所以$u \ne 0$和
$$ y = \tfrac12\Bigl( u + \frac2u \Bigr) , \qquad z = \tfrac12\Bigl( u - \frac2u \Bigr) . $$
因此没有丢失信息：这条空间曲线同构于平面曲线@eq:vdim-plane-model。一般地，我们会在一个较小的闭集上丢失一点信息。但每个不可约簇都与一个超曲面双有理等价。

## 可分扩张

证明使用了原始元素定理，这需要可分离扩张。以下是在特征 $p$ 下可能出现的问题的例子。取具有函数域 $k(y)$ 的直线，令 $x = y^p$。则 $x$ 是 $k(y)$ 关于 $k$ 的超越基，但 $k(y)$ 不可分离地扩张到 $k(x)$。另一选择 $y$ 是一个良好的选择。良好的选择总是存在。

::: lemma lem:vdim-separating (可分超越基) {lean="none: Mathlib has separable extensions and transcendence bases, but not a separating transcendence basis chosen among the generators over a perfect field"}
设$k$是完美域，$K = k(a_1, \dots, a_m)$是有限生成扩张域。那么$a_i$中的某些元素构成$K$在$k$上的超越基，使得$K$是这些元素在$k$上生成的域的有限可分扩张。
:::

::: proof
对$m$作归纳。当$m = 0$时，取空集。若$a_1, \dots, a_m$代数无关，则取全部元素。否则令$G \in k[T_1, \dots, T_m]$为满足$G(a_1, \dots, a_m) = 0$的非零多项式，且总次数最小。断言存在某个$i$，使得$\partial G/\partial T_i \ne 0$。

假设所有偏导数都是$0$。由于$G$不是常数，这在特征$0$下不可能。在特征$p$下，$G$中所有指数都被$p$整除。域$k$是完美域，所以$G$的所有系数都是$p$次幂（A5，@thm:sepn-perfect-fields）。于是存在$k$上的多项式$H$，使得$G = H^p$。从而$H(a_1, \dots, a_m) = 0$，且$H$的次数小于$G$，矛盾。

设$\partial G/\partial T_i \ne 0$，并设$L$是$k$上由所有满足$j \ne i$的$a_j$生成的域。将$T$代入$i$所得的多项式$g(T) = G(a_1, \dots, T, \dots, a_m) \in L[T]$在$a_i$处取零。它在$a_i$处的导数为$(\partial G/\partial T_i)(a_1, \dots, a_m)$。该导数不是$0$，因为$\partial G/\partial T_i$非零且次数小于$G$。所以$a_i$是$g$的单根。$a_i$在$L$上的最小多项式整除$g$，所以$a_i$也是它的单根，且$a_i$在$L$上可分。由归纳法，满足$j \ne i$的某些$a_j$构成$L$在$k$上的超越基，使得$L$是它们所生成的域$E$上的有限可分扩张。于是$K = L(a_i)$是$E$上的有限可分扩张（A5，@cor:sepn-separable-tower）。
:::

代数闭域是完美域（A5，@def:sepn-perfect），所以该引理对这里的$k$成立。

::: theorem thm:vdim-hypersurface-model (每个代数簇都双有理等价于一个超曲面) {lean="none: Mathlib has no birational equivalence of varieties and no primitive element theorem combined with a separating transcendence basis"}
设$X$是不可约准射影簇，维数为$r$。则$X$双有理等价于$\mathbb{A}^{r + 1}$中的一个不可约超曲面，也双有理等价于$\mathbb{P}^{r + 1}$中的一个不可约超曲面。
:::

::: proof
域$K = k(X)$在$k$上有限生成。由@lem:vdim-separating，存在$K$在$k$上的超越基$t_1, \dots, t_r$，使得$K$是$E = k(t_1, \dots, t_r)$上的有限可分扩张。由本原元定理，存在$u \in K$，使得$K = E(u)$（A5，@thm:sepn-primitive-element）。

将$u$在$E$上的最小多项式乘以一个公分母，再除以系数的最大公因式，得到多项式$G \in k[t_1, \dots, t_r][T]$，满足$G(u) = 0$。它在$E$上不可约，且系数没有公因子。由高斯引理，它在$k[t_1, \dots, t_r, T]$上不可约。因此$Y = V(G) \subseteq \mathbb{A}^{r + 1}$是不可约超曲面（@prop:avar-hypersurface）。

考虑同态$k[t_1, \dots, t_r, T] \to K$，其中$T \mapsto u$。若$H$在其核中，则$G$在$E[T]$中整除$H$，由高斯引理，在$k[t_1, \dots, t_r, T]$中也整除。所以核为$(G)$，且$k[Y]$同构于$K$的子环$k[t_1, \dots, t_r, u]$。此环的分式域为$E(u) = K$。所以$k(Y) \cong k(X)$，且$X$与$Y$双有理（@cor:mrat-birational）。对$\mathbb{P}^{r + 1}$取$Y$的射影闭包，由@cor:pvar-hypersurface-closure，它是超曲面。
:::

特别地，每条不可约曲线都双有理等价于一条平面曲线。该定理把关于$X$的一般点的许多问题归结为一个方程。第5章用它证明代数簇的大多数点是光滑的。它并不说明$X$与某个超曲面同构，换一种$u$的选择可能得到另一个超曲面。直线和尖点$y^2 = x^3$都是函数域为$k(t)$的曲线的模型，但它们不同构（@ex:avar-cusp）。

::: check chk:vdim-hypersurface-model
1. 由曲线$y^2 = x + 1$、$z^2 = x - 1$沿$(x, y, z) \mapsto (y, z)$投影得到的平面曲线是什么？
2. 设 $\operatorname{char} k = p$。$k(t)$的元素$a_1 = t^p$和$a_2 = t^{p + 1}$中，哪一个构成如@lem:vdim-separating所述的分离超越基？
3. @thm:vdim-hypersurface-model的证明在哪里用到$K$在$E$上可分？
:::
