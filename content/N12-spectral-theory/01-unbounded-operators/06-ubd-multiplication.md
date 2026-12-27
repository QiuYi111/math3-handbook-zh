---
title: 乘法算子
---

对于$[0, 1]$上的连续$g$，N7发现$L^2[0, 1]$（@def:bop-multiplication）上乘法算子$M_g$的谱是$g$的值域（@cor:gelf-multiplication）。对于可测$g$，这个集合忽略零测集，因为零测集不改变$M_g$。本节中，$(X, \mu)$是$\sigma$-有限测度空间，$g \colon X \to \mathbb{C}$可测。

## 本质值域

::: definition def:ubd-essential-range (本质值域)
$g$的**本质值域**是所有满足下列条件的$z \in \mathbb{C}$的集合：
$$ \mu \{ x \in X : |g(x) - z| < \varepsilon \} > 0 \qquad \text{for every } \varepsilon > 0 . $$ {#eq:ubd-essential-range}
我们写成 $\operatorname{ess\,ran} g$。
:::

若$g = h$几乎处处成立，则两者本质值域相同（@fig:ubd-essential-range）。当$\mu$为Lebesgue测度、$g$在区间上连续时，本质值域是值域的闭包。一般地，它是闭集：若$z$不在其中，则某个圆盘$|w - z| < \varepsilon$的原像测度为$0$。于是，以$z$为圆心、半径$\varepsilon / 2$的圆盘中任何点$w$也不在其中。对实值$g$，它包含于$\mathbb{R}$；当对某个$C$有$|g| \le C$几乎处处成立时，$|g|$的本质上确界是使$z$属于其中最大的$|z|$。

::: figure fig:ubd-essential-range {fig=n12-ubd-essential-range width=0.8}
定义在$[0, 1]$上的函数$g(x) = x^2$，在零测集$x = \frac1k$（空心点）处改为$\frac32$。它的值域是去掉点$\frac{1}{k^2}$的$[0, 1]$，再加上$\frac32$。纵轴上的本质值域为$[0, 1]$，它包含值域之外的点。
:::

$g$的值几乎处处落在其本质范围内，因为$\operatorname{ess\,ran} g$的补集是可数多个中心和半径均为有理数的圆盘的并集，这些圆盘的原像测度为$0$。特别地，当$\mu(X) > 0$成立时，本质范围非空。

## 乘法算子的谱

::: theorem thm:ubd-multiplication-spectrum (乘法算子的谱)
设$(X, \mu)$为$\sigma$-有限且$g$可测。则
$$ \sigma(M_g) = \operatorname{ess\,ran} g , $$ {#eq:ubd-multiplication-spectrum}
$z$是$M_g$的特征值当且仅当$\mu \{ g = z \} > 0$。此时特征空间是集合$\{ g = z \}$上的$L^2$。
:::

::: proof
设$z \notin \operatorname{ess\,ran} g$。存在$\varepsilon > 0$，使$|g - z| \ge \varepsilon$几乎处处成立，于是$h = 1/(z - g)$几乎处处满足$|h| \le 1/\varepsilon$。对$f \in L^2$，设$u = h f$。则$u \in L^2$且$g u = z u - f \in L^2$，所以$u \in D(M_g)$且$(z - M_g) u = f$。若$(z - M_g) u = 0$，则$(z - g) u = 0$几乎处处成立且$u = 0$，因为$|z - g| \ge \varepsilon$。所以$z - M_g$是从$D(M_g)$到$L^2$的双射，其逆为$M_h$，范数至多为$1/\varepsilon$，且$z \in \rho(M_g)$。

设 $z \in \operatorname{ess\,ran} g$。对每个 $n$，集合 $E_n = \{ |g - z| < \frac1n \}$具有正测度，且由于 $\mu$是 $\sigma$-有限的，它包含一个集合 $F_n$，满足 $0 < \mu(F_n) < \infty$。设 $f_n = \mu(F_n)^{-1/2} \mathbf{1}_{F_n}$。则 $\lVert f_n \rVert = 1$，$|g f_n| \le (|z| + 1) f_n$，所以 $f_n \in D(M_g)$，且 $\lVert (z - M_g) f_n \rVert \le \frac1n$。若 $z$在 $\rho(M_g)$中，则
$$ 1 = \lVert R(z) (z - M_g) f_n \rVert \le \frac{\lVert R(z) \rVert}{n} $$
对所有$n$成立，这是假的。所以$z \in \sigma(M_g)$。

对于特征值，$(z - M_g) f = 0$表示$f = 0$几乎处处在$\{ g = z \}$之外成立。如果该集合的测度为$0$，则$f = 0$。如果其测度为正，那么每一个在该集合外为零的$f \in L^2$都是特征向量或$0$，其中一个是某个正测度有限子集的指示函数。
:::

证明的后半部分表明，谱中每个点都是近似特征值，如@def:sptr-approximate。与$A_0$的谱不同，只要$L^2(X, \mu) \ne 0$，$M_g$的谱总不空；当$g$为实值时，其谱为实数集。第4章表明，每个自伴算子都酉等价于乘以实函数的乘法算子，因此该定理描述了每个自伴算子的谱。

::: example ex:ubd-position-spectrum
$L^2(\mathbb{R})$上的位置算子$M_x$满足$\sigma(M_x) = \mathbb{R}$，因为每个区间长度为正。每个集合$\{ x = z \}$都是单点集，测度为$0$，所以$M_x$没有特征值。
:::

::: example ex:ubd-step-multiplication
设$g(x) = x$定义在$[0, 1]$上，$g(x) = 2$定义在$(1, 2]$上，$M_g$作用在$L^2(0, 2)$上。它的谱是$\operatorname{ess\,ran} g = [0, 1] \cup \{ 2 \}$（@fig:ubd-multiplication）。值$2$在$(1, 2]$上取值，其长度为$1$，所以它是特征值，且其特征子空间$L^2(1, 2)$是无限维的。所以$2$是一个非零的孤立特征值，重数为无限，而紧算子不可能有这样的特征值。
:::

::: figure fig:ubd-multiplication {fig=n12-ubd-multiplication width=0.8}
函数$g$在$[0, 1]$上等于$x$，在$(1, 2]$上等于$2$。纵轴上的是$\sigma(M_g)$：近似特征值区间$[0, 1]$和孤立特征值$2$。
:::

::: pitfall
$M_g$的谱不是$g$的值域，即使$g$有界也是如此。在零测集上改变$g$会改变值域，但不改变$M_g$。对于$(0, 1)$上的$g(x) = x$，其值域不包含谱中的点$0$和$1$。
:::

::: check chk:ubd-multiplication
1. 求$M_g$在$L^2(0, 3)$上的谱和特征值，其中$g(x) = \lfloor x \rfloor$。
2. $0$是否在$M_x$作用于$L^2(0, 1)$的谱中？它是否是特征值？
3. 设$g$取值于$\{ z : \operatorname{Re} z > 0 \}$且可测。是否必有$0 \notin \sigma(M_g)$？
:::
