---
title: 链接：半单李代数
---

本节面向读过A9的读者，此处所有李代数都在 $\mathbb{C}$ 上有限维。A9证明了庞加莱-伯克霍夫-维特定理（@thm:pbw-theorem），因此 @thm:lieh-resolution 的解析由此完备。当 $0$ 是李代数 $\mathfrak{g} \neq 0$ 唯一的可解理想时，它就是半单的（@def:nsol-semisimple）。对这些代数，我们证明怀特海德引理，然后证明A9中陈述的列维定理。

::: theorem thm:lieh-whitehead-semisimple (怀特海引理) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
设$\mathfrak{g}$是定义在$\mathbb{C}$上的半单李代数，$M$是有限维的$\mathfrak{g}$-模。则$H^1(\mathfrak{g}, M) = 0$和$H^2(\mathfrak{g}, M) = 0$。若$M$是简单且非平凡的，则$H^q(\mathfrak{g}, M) = 0$对所有$q$成立。
:::

::: proof
设 $M$ 是简单且非平凡的。在 $M$ 上作用为 $0$ 的元素构成理想 $I \neq \mathfrak{g}$。由 @cor:kill-ideals 和 @thm:kill-simple-ideals，$\mathfrak{g} = I \oplus I'$，其中 $I' \cong \mathfrak{g}/I$ 是半单理想，且 $M$ 是忠实的 $I'$-模。设 $\beta$ 是 $M$ 在 $I'$ 上的迹形式，其对偶基 $x_i$ 和 $y_i$ 属于 $I'$，并令 $c = \sum_i x_iy_i \in U(I') \subseteq U(\mathfrak{g})$。证明 @prop:ssla-casimir-commutes 中的计算只用到括号，所以它在 $U(I')$ 中成立。由于 $[I, I'] = 0$，$c$ 在 $U(\mathfrak{g})$ 的中心里。又 $\varepsilon(c) = 0$。由 @prop:ssla-casimir-scalar，$c$ 在 $M$ 上的作用为标量 $\dim I'/\dim M \neq 0$。所以由 @lem:lieh-central 得 $H^q(\mathfrak{g}, M) = 0$。

对平凡模，由 @cor:kill-ideals 得 $[\mathfrak{g}, \mathfrak{g}] = \mathfrak{g}$，所以 $H^1(\mathfrak{g}, \mathbb{C}) = 0$。对维数归纳，如同 @thm:lieh-whitehead，对所有 $M$ 都有 $H^1(\mathfrak{g}, M) = 0$。这也正是 @prop:ssla-whitehead。

设 $f \in C^2(\mathfrak{g}, \mathbb{C})$ 是上链。由 $\varphi(x)(z) = f(x, z)$ 定义 $\varphi\colon \mathfrak{g} \to \mathfrak{g}^\ast = \operatorname{Hom}(\mathfrak{g}, \mathbb{C})$。由 @eq:lieh-hom-module 得 $(x\varphi(y))(z) = -f(y, [x, z])$。利用 @eq:lieh-low 中的 $df = 0$，得到
$$ \big(x\varphi(y) - y\varphi(x) - \varphi([x, y])\big)(z) = f([x, z], y) - f([y, z], x) - f([x, y], z) = 0 . $$
所以 $\varphi$ 是到 $\mathfrak{g}^\ast$ 的导子，因此存在 $\lambda \in \mathfrak{g}^\ast$ 使 $\varphi(x) = x\lambda$。这意味着 $f(x, z) = -\lambda([x, z]) = (d\lambda)(x, z)$。所以 $H^2(\mathfrak{g}, \mathbb{C}) = 0$，再用归纳法得到 $H^2(\mathfrak{g}, M) = 0$。
:::

@cor:lieh-reducible 的证明只需 $H^1 = 0$。所以这是外尔定理（@thm:ssla-weyl）的第二种证明。由 $H^2 = 0$ 得到一个新定理。根基 $\operatorname{Rad}\mathfrak{g}$ 是 $\mathfrak{g}$ 的最大可解理想（@def:nsol-radical）。

::: theorem thm:lieh-levi (莱维) {lean="none: the proof needs the Levi decomposition, which Mathlib does not have"}
设 $\mathfrak{g}$ 是一个在 $\mathbb{C}$ 上有限维的李代数，其导出子为 $\mathfrak{r}$。则 $\mathfrak{g}$ 有一个子代数 $\mathfrak{s}$，使得 $\mathfrak{g} = \mathfrak{s} \oplus \mathfrak{r}$ 作为向量空间成立。
:::

::: proof
我们对 $\dim \mathfrak{r}$ 进行归纳。若 $\mathfrak{r} = 0$ 或 $\mathfrak{r} = \mathfrak{g}$，则无需证明。否则 $\mathfrak{g}/\mathfrak{r}$ 是半单的（@prop:nsol-quotient-semisimple）。

第一种情况：$\mathfrak{r}$是阿贝尔的。则$\mathfrak{g}$是$\mathfrak{g}/\mathfrak{r}$由阿贝尔代数$\mathfrak{r}$的扩张。其类属于$H^2(\mathfrak{g}/\mathfrak{r}, \mathfrak{r}) = 0$，因此可由@thm:lieh-extensions分裂。取$\mathfrak{s}$为分裂的像。

第二种情形：$\mathfrak{r}' = [\mathfrak{r}, \mathfrak{r}] \neq 0$。由雅可比恒等式可知，$\mathfrak{r}'$是$\mathfrak{g}$的一个理想，且$\mathfrak{r}' \neq \mathfrak{r}$，因为$\mathfrak{r}$是可解的。$\mathfrak{g}/\mathfrak{r}'$的导出理想是$\mathfrak{r}/\mathfrak{r}'$，其维数更小。由归纳法可知，对包含$\mathfrak{r}'$的$\mathfrak{g}$的子代数$\mathfrak{l}$，有$\mathfrak{g}/\mathfrak{r}' = \mathfrak{l}/\mathfrak{r}' \oplus \mathfrak{r}/\mathfrak{r}'$。这里$\mathfrak{l}/\mathfrak{r}' \cong \mathfrak{g}/\mathfrak{r}$是半单的，因此$\mathfrak{r}'$是$\mathfrak{l}$的导出理想。再次由归纳法得$\mathfrak{l} = \mathfrak{s} \oplus \mathfrak{r}'$。于是$\mathfrak{g} = \mathfrak{l} + \mathfrak{r} = \mathfrak{s} + \mathfrak{r}$，而$\mathfrak{s} \cap \mathfrak{r} \subseteq \mathfrak{l} \cap \mathfrak{r} = \mathfrak{r}'$给出$\mathfrak{s} \cap \mathfrak{r} = 0$。
:::

这是韦德伯恩主定理再次出现，其中极小理想代替了$J$，而$H^2(\mathfrak{g}/\mathfrak{r}, -)$代替了$HH^2(A/J, -)$。在@ex:nsol-levi-affine中可以看到$\mathfrak{s} \cong \mathfrak{sl}_2$和$\mathfrak{r} = \mathbb{C}^2$。

::: check chk:lieh-semisimple
1. 求 $\mathfrak{s}$ 和 $\mathfrak{r}$ 对 $\mathfrak{g} = \mathfrak{gl}_n(\mathbb{C})$ 的值。
2. $\mathfrak{s}$在@ex:nsol-levi-affine中是唯一的吗？
:::
