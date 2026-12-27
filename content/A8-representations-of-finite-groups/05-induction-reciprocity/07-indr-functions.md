---
title: 用函数表示诱导
---

张量积$\mathbb{C}[G] \otimes_{\mathbb{C}[H]} W$是诱导表示的一个模型。另一个模型用$G$上的函数，不需要选择陪集代表。

::: proposition prop:indr-function-model (把诱导表示看作函数)
设$\sigma: H \to \mathrm{GL}(W)$为一个表示。设$F$为函数空间$f: G \to W$，满足对所有$h \in H$和$x \in G$有$f(hx) = \sigma(h)f(x)$，且满足$(g \cdot f)(x) = f(xg)$。则$F$是$G$的一个表示，且
$$ \Psi(f) = \frac{1}{|H|}\sum_{x \in G} x \otimes f(x^{-1}) $$
是一个同构$\Psi: F \to \operatorname{Ind}_H^G W$。
:::

::: proof
若$f \in F$，则$(g \cdot f)(hx) = f(hxg) = \sigma(h)f(xg)$，所以$g \cdot f \in F$。又$(g' \cdot (g \cdot f))(x) = f(xg'g)$，因此这是一个作用。对$h \in H$，$xh \otimes f(h^{-1}x^{-1}) = xh \otimes \sigma(h)^{-1}f(x^{-1}) = x \otimes f(x^{-1})$。所以每一项在每个陪集$xH$上取常值，且$\Psi(f) = \sum_i g_i \otimes f(g_i^{-1})$。代入$x = gy$得$\Psi(g \cdot f) = g\Psi(f)$。

右陪集$Hg_i^{-1}$覆盖$G$，且$f(hg_i^{-1}) = \sigma(h)f(g_i^{-1})$。所以$f \mapsto (f(g_i^{-1}))_i$是双射$F \to W^t$，且$\dim F = [G : H]\dim W$。若$\Psi(f) = 0$，则每个$f(g_i^{-1})$都是$0$，因为和$\bigoplus_i g_i \otimes W$是直和。所以$f = 0$，且$\Psi$是等维空间之间的单射。
:::

::: lean prop:indr-function-model
:::

对$H = 1$和$W = \mathbb{C}$，$F$是$G$上全体函数构成的空间，而$g \cdot \delta_y = \delta_{yg^{-1}}$是$y$的指示函数$\delta_y$。映射$\Psi$把$\delta_y$映到$\mathbb{C}[G]$的基向量$e_{y^{-1}}$。因此，在两种模型中$\operatorname{Ind}_1^G 1$都是正则表示。

函数模型给出第二个伴随。对$G$的表示$V$，映射$\phi \mapsto (v \mapsto \phi(v)(1))$是同构$\operatorname{Hom}_G(V, F) \cong \operatorname{Hom}_H(\operatorname{Res}V, W)$。其逆映射把$\alpha$映到$v \mapsto (x \mapsto \alpha(xv))$。所以$\operatorname{Ind}$既是$\operatorname{Res}$的左伴随，也是其右伴随。对无限群及无限指数子群，两种模型不同。

::: check chk:indr-functions
1. 设$H = G$。证明$f \mapsto f(1)$是同构$F \to W$。
2. 设$H = \{1, (1\ 2)\}$在$S_3$中，且$W = \mathbb{C}$取平凡作用。$\dim F$是什么？
3. 在同一情形下，求$F$中在$G$作用下不变的函数。
:::
