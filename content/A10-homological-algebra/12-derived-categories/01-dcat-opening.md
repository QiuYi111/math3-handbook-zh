---
title: 一个复形，多种分解
---

## 一个群，四个复形

设$P$为在度数$-1$和$0$上的复形$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$。设$P'$为在相同度数上的$P \oplus (\mathbb{Z} \xrightarrow{1} \mathbb{Z})$，设$I$为在度数$0$和$1$上的$\mathbb{Q}/\mathbb{Z} \xrightarrow{2} \mathbb{Q}/\mathbb{Z}$。投影$P' \to P \to \mathbb{Z}/2$与包含映射$\mathbb{Z}/2 \to \mathbb{Q}/\mathbb{Z}$给出准同构
$$ P' \to P \to \mathbb{Z}/2 \to I . $$ {#eq:dcat-four}

::: example ex:dcat-four (没有反向映射)
在$\mathsf{K}(\mathsf{Ab})$中，@eq:dcat-four的第一个箭头有逆，因为它的核是可缩的。另外两个没有逆。每个同态$\mathbb{Z}/2 \to \mathbb{Z}$都是$0$，所以$\operatorname{Hom}(\mathbb{Z}/2, P) = 0$。每个同态$\mathbb{Q}/\mathbb{Z} \to \mathbb{Z}/2$都是$0$，因为$\mathbb{Q}/\mathbb{Z}$是可除的。出于同样的原因，$\operatorname{Hom}(I, P) = 0$。因此，在$\mathsf{K}(\mathsf{Ab})$中复形$P$、$\mathbb{Z}/2$和$I$两两不同构。
:::

尽管如此，同调代数中的任何问题都不应依赖于它们之间的选择。第四章的导函子使用$I$，第五章中$\operatorname{Ext}$的平衡将$P$与$I$作比较，结果一致。我们想要一个范畴，其中@eq:dcat-four由同构构成，而其余部分不变。

## 什么必须相等

设$F\colon \mathsf{Ch}(\mathcal{A}) \to \mathcal{D}$为任意将准同构映射为同构的函子。它无法区分同伦态射。

::: proposition prop:dcat-homotopy (同伦被强制要求) {lean="none: this library has it only for the functor to the derived category, not for every functor that inverts the quasi-isomorphisms"}
如果$F$将每一个准同构映射为同构，那么$F(f) = F(g)$对同伦态射$f, g\colon A \to B$成立。
:::

::: proof
设$C$为满足$C^i = A^i \oplus A^{i+1} \oplus A^i$的复形，且
$$ d(a, a', b) = (da + a',\ -da',\ db - a') . $$ {#eq:dcat-cylinder}
于是$d^2 = 0$，因为$d(da + a') - da' = 0$和$d(db - a') + da' = 0$。映射$p(a, a', b) = a + b$是态射$C \to A$。包含映射$i_0(a) = (a, 0, 0)$和$i_1(b) = (0, 0, b)$是满足$pi_0 = pi_1 = 1$的态射。对$s(a, a', b) = (0, b, 0)$，我们得到$1 - i_0p = -(ds + sd)$。所以$p$是同伦等价，因而是准同构。所以$F(i_0) = F(p)^{-1} = F(i_1)$。

设 $f - g = ds + sd$。则 $h(a, a', b) = fa + sa' + gb$是态射 $C \to B$，因为 $dfa + dsa' + dgb$与$f(da + a') - sda' + g(db - a')$相差 $dsa' + sda' - (f - g)a' = 0$。现在 $hi_0 = f$且$hi_1 = g$，所以 $F(f) = F(h)F(i_0) = F(h)F(i_1) = F(g)$。
:::

所以这样的函子经过$\mathsf{K}(\mathcal{A})$分解，我们可以从同伦范畴开始。这大有帮助。在$\mathsf{K}(\mathcal{A})$中，准同构具有分数演算，而在$\mathsf{Ch}(\mathcal{A})$中一般没有。

## 上同调还不够

也可以尝试把一个复形换成它的上同调对象。这样会丢失太多信息。在度数$0$和$1$上，复形$\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$和$\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2$具有相同的上同调，即$\mathbb{Z}/2$两次。在环$\mathbb{Z}$上，它们在导出范畴中同构；而在环$\mathbb{Z}/4$上则不同构（@ex:dcat-z4-complex）。所以导出范畴记住了上同调对象如何粘合，而这种粘合取决于环。

::: check chk:dcat-opening
1. 给出$P' \to P$的一个同伦逆。
2. 在$\mathsf{K}(\mathsf{Ab})$中有哪些态射$\mathbb{Z}/2 \to I$？
3. 设$X$为一个零调复形，设$F$如@prop:dcat-homotopy中那样是可加的。$F(X)$是什么？
:::
