---
title: 核与值域
---

设$T \in B(X, Y)$。其核$\ker T = \{ x \in X : T x = 0 \}$是闭集$\{0\}$在连续映射下的原像，因此是$X$的闭子空间。其值域$T(X)$是$Y$的子空间，但未必是闭的。在有限维情形下，每个子空间都是闭的（@cor:nsp-finite-dim），所以这是新问题。

## $V$的值域

$V$的值域，是一个比$L^2[0, 1]$多一阶导数的函数空间。

::: proposition prop:bop-volterra-range ($V$的值域)
算子$V$在$L^2[0, 1]$上是一一对应的。它的值域是
$$ R = \{ F : F \text{ is absolutely continuous on } [0, 1], \ F(0) = 0, \ F' \in L^2[0, 1] \} , $$
以及$R$上的$V^{-1} F = F'$。其值域在$L^2[0, 1]$中稠密，但不是闭的。
:::

::: proof
设$f \in L^2[0, 1]$，于是$f \in L^1[0, 1]$，并设$F = V f$。由@thm:ldiff-ftc的第1部分，$F' = f$几乎处处成立。因此$F$满足同一定理的第2部分，并且是绝对连续的，满足$F(0) = 0$和$F' \in L^2$。特别地，由$V f = 0$得到$f = 0$几乎处处成立，所以$V$是单射。反过来，设$F \in R$。由@thm:ldiff-ftc的第2部分，$F(x) = \int_0^x F' = V(F')(x)$。

考虑稠密性。设$u \in L^2[0, 1]$且$\varepsilon > 0$。将$u$以$0$延拓到$\mathbb{R}$上。由@thm:lsp-dense，存在连续函数$g$，在$[0, 1]$上满足$\lVert u - g \rVert < \varepsilon$。定义在$[0, 1]$上的连续函数是折线的一致极限，因此可取$g$为一条折线。再把$g$在$[0, \delta]$上的部分替换为从$(0, 0)$到$(\delta, g(\delta))$的线段。这在长度为$\delta$的集合上使$g$的改变至多为$2 \lVert g \rVert_\infty$，从而在$L^2$中的改变至多为$2 \lVert g \rVert_\infty \sqrt\delta$。新折线属于$R$，并且当$\delta$足够小时，它与$u$的差在$2 \varepsilon$之内。

常数$1$不属于$R$。连续函数$F$若几乎处处等于$1$，则处处等于$1$，所以$F(0) \ne 0$。稠密的子空间若是闭的，就是整个空间，所以$R$不闭。
:::

::: lean prop:bop-volterra-range
:::

@fig:bop-range展示了$R$中的函数如何逼近$R$之外的函数。阶梯函数$u = \mathbb{1}_{[1/2, 1]}$在$\frac12$处跳跃。斜坡函数$F_n$在$\frac12$之前取$0$，到$\frac12 + \frac1n$处线性上升到$1$，之后保持为$1$。于是$F_n = V f_n$，其中$f_n = n \, \mathbb{1}_{[1/2, 1/2 + 1/n]}$，且$\lVert F_n - u \rVert^2 = \int_0^{1/n} (1 - n t)^2 \, dt = 1/(3n)$。因此当$L^2$中有$F_n \to u$，而$\lVert f_n \rVert = \sqrt{n} \to \infty$。

::: figure fig:bop-range {fig=n7-bop-range width=0.7}
阶梯函数$\mathbb{1}_{[1/2, 1]}$不在$V$的值域中；斜坡函数$F_n$（$n = 4, 8, 16$）属于该值域。斜坡函数在$L^2[0, 1]$中趋于阶梯函数，且$\lVert F_n - \mathbb{1}_{[1/2, 1]} \rVert = 1/\sqrt{3n}$。
:::

所以，对阶梯函数$u$，方程$V f = u$无解；对附近的$F_n$，方程有解$f_n$，但解的范数很大。数据的微小变化引起解的巨大变化。这类方程称为病态方程。第一类积分方程$T f = g$（其中积分算子为$T$）通常是病态的。

## 有下界的算子

$M$的值域稠密，理由相同。若$u \in L^2[0, 1]$在$[0, \delta]$上为$0$，则$u = M (u/x)$，且$|u/x| \le |u|/\delta$。这样的$u$是稠密的，因为当$\delta \to 0$时$\lVert u - u \, \mathbb{1}_{[\delta, 1]} \rVert \to 0$。但$1$不在值域中。所以$M$的值域不闭。在两个例子中，单位向量序列都被映到接近$0$。下一个定理表明，这是唯一的障碍。

算子$T \in B(X, Y)$称为有下界的，如果存在$c > 0$，使对所有$x \in X$都有$\lVert T x \rVert \ge c \lVert x \rVert$。此时$T$是单射。

::: theorem thm:bop-closed-range (有下界推出值域闭)
设$X$是Banach空间，$T \in B(X, Y)$有下界，下界常数为$c$。则$T$的值域是$Y$中的闭集，且$T$是从$X$到其值域上的可逆算子，满足$\lVert T^{-1} \rVert \le 1/c$。
:::

::: proof
设$Y$中有$T x_n \to y$。则$\lVert x_n - x_m \rVert \le c^{-1} \lVert T x_n - T x_m \rVert$，所以$(x_n)$是$X$中的Cauchy序列。它收敛到某个$x$，由连续性，$T x = \lim T x_n = y$。所以$y$在值域中。值域上的逆算子$T^{-1}$是线性的，且对所有满足$y = T x$的【y】都有$\lVert T^{-1} y \rVert \le c^{-1} \lVert y \rVert$。
:::

::: lean thm:bop-closed-range
:::

右移算子满足$\lVert S x \rVert = \lVert x \rVert$，所以它有下界，且$c = 1$。它的值域$\{ x : x_1 = 0 \}$是闭的。算子$M$没有下界。函数$f_n = \sqrt{n} \, \mathbb{1}_{[0, 1/n]}$满足$\lVert f_n \rVert = 1$和$\lVert M f_n \rVert^2 = n \int_0^{1/n} x^2 \, dx = 1/(3 n^2)$。$V$也没有下界：取$f_n(x) = \sqrt2 \cos(n \pi x)$，则$\lVert f_n \rVert = 1$，而$V f_n = \sqrt2 \sin(n \pi x)/(n \pi)$的范数为$1/(n\pi)$。

当$Y$也是Banach空间时，@thm:bop-closed-range的逆命题成立。单射且值域闭的算子有下界。证明需要第5章的开映射定理。如果没有完备性，定理不成立：以$\ell^2$的范数看$c_{00}$，映射$x \mapsto x$进入$\ell^2$保持范数，而它的值域$c_{00}$不闭。

::: check chk:bop-kernel-range
1. 求左移算子$S^*$在$\ell^2$上的核与值域。它们是闭集吗？
2. $x^{1/2}$是否在$V$的值域中？$x^{3/4}$呢？
3. $M + I$有下界吗？$M - \frac12 I$有下界吗？
:::
