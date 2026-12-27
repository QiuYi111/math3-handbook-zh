---
title: 最大非分歧扩张
---

我们能否把 $K$ 的所有非分歧扩张合到一个域里？为此需要：非分歧扩张的复合仍是非分歧的。

::: proposition prop:lunr-composite (塔与复合) {lean="none: this library has not stated the parts on the composite of two extensions yet"}
设$K$完备且带有离散赋值，所有域都是$K$在$\bar K$中的有限扩张。

1. 设 $K \subseteq L \subseteq M$。则 $M/K$ 非分歧，当且仅当 $L/K$ 和 $M/L$ 都非分歧。
2. 如果 $L/K$ 非分歧，则对每个 $M$，$LM/M$ 都非分歧。
3. 如果 $L/K$ 和 $L'/K$ 都非分歧，则 $LL'/K$ 非分歧。
:::

::: proof
1. 由 @prop:lext-tower 知 $e(M/K) = e(M/L)e(L/K)$，所以左边等于 $1$ 当且仅当两个因子都等于 $1$。$M/K$ 的剩余域扩张可分离，当且仅当 $M/L$ 和 $L/K$ 的剩余域扩张都可分离（@cor:sepn-separable-tower）。
2. 设 $L = K(a)$ 和 $g(x)$ 如 @thm:lunr-unramified 中所述，因此 $\bar g(x)$ 可分离。则 $LM = M(a)$。设 $h(x)$ 为 $a$ 在 $M$ 上的最小多项式。它整除 $g(x)$，且其系数属于 $\mathcal{O}_M$。因此 $\bar h(x)$ 整除 $\bar g(x)$，且可分离。如果 $\bar h(x)$ 是两个正次数因子的乘积，那么它们互素，@thm:lhen-factorization 就会给出 $h(x)$ 的因式分解。因此 $\bar h(x)$ 不可约。$a$ 的类在 $M$ 的剩余域 $m$ 上的次数为 $\deg h = [LM : M]$。于是 $f(LM/M) = [LM : M]$、$e(LM/M) = 1$，且剩余域 $m(\bar a)$ 在 $m$ 上可分离。
3. 由第2部分可知，扩张$LL'/L'$是无分歧的。现在使用第1部分。
:::

因此，在给定的域中，非分歧扩张中有一个最大的。

::: corollary cor:lunr-inertia-field (最大非分歧部分) {lean="none: Mathlib has the inertia group of a prime, but not the largest unramified subfield of an extension of complete fields"}
设 $L/K$ 有限，且其剩余域扩张 $\ell/k$ 可分离。存在域 $L_0$，满足 $K \subseteq L_0 \subseteq L$，它在 $K$ 上非分歧，并且包含 $K$ 在 $L$ 中的每个非分歧扩张。其剩余域是 $\ell$，且
$$ [L_0 : K] = f(L/K) , \qquad [L : L_0] = e(L/K) = e(L/L_0) , \qquad f(L/L_0) = 1 . $$ {#eq:lunr-two-steps}
:::

::: proof
由 @thm:lunr-unramified 的第 1 部分，存在非分歧扩张 $L'$，带有 $k$ 上的同构 $\ell' \to \ell$。由第 3 部分，它来自同态 $L' \to L$。设 $L_0$ 为其像。它非分歧，剩余域为 $\ell$，因此其次数为 $f(L/K)$。其他等式由 $n = ef$ 和 @prop:lext-tower 得出。

设 $E \subseteq L$ 在 $K$ 上非分歧。则由命题，$EL_0$ 非分歧，且其剩余域包含在 $\ell$ 中。所以 $[EL_0 : K] \leq [\ell : k] = [L_0 : K]$。因此 $E \subseteq L_0$。
:::

::: example ex:lunr-two-parts (同一个域的两种方式)
设 $L = \mathbb{Q}_2(\sqrt2, \sqrt{10})$。它包含 $\sqrt5$，所以 $L_0 = \mathbb{Q}_2(\sqrt5)$，且 $e = f = 2$。域 $\mathbb{Q}_2(\sqrt2)$ 和 $\mathbb{Q}_2(\sqrt{10})$ 都有 $e = 2$ 和 $f = 1$，但它们的复合却有 $f = 2$。因此，命题的第 3 部分对 $f = 1$ 没有类似结论。也不存在满足 $f = 1$ 的最大子域，且 $L$ 是 $L_0$ 与这两个域中每一个的复合。
:::

::: definition def:lunr-maximal (最大非分歧扩张) {lean="none: the definition uses the unramified extensions of a complete field inside an algebraic closure, which this library has not stated yet"}
$K$ 的**最大非分歧扩张** $K^{ur}$ 是 $K$ 在 $\bar K$ 中所有有限非分歧扩张的并。
:::

由命题第 3 部分，$K^{ur}$ 中任意两个元素都同属于一个有限非分歧扩张。因此 $K^{ur}$ 是一个域，且 $K$ 在 $\bar K$ 中的扩张非分歧，当且仅当它包含在 $K^{ur}$ 中。

::: theorem thm:lunr-maximal (剩余域与伽罗瓦群) {lean="none: the statement uses the maximal unramified extension, which this library has not stated yet"}
设$K$为完备域，并带有离散赋值。设$\bar k$为$\bar K$的剩余域，设$k_s$为$\bar k$中关于$k$可分离的元素构成的集合。

1. $K^{ur}/K$ 是伽罗瓦扩张。$K^{ur}$ 的赋值群与 $K$ 的赋值群相同，剩余域是 $k_s$。
2. 这个约化是一个同构 $\operatorname{Gal}(K^{ur}/K) \to \operatorname{Gal}(k_s/k)$。
3. 设 $K$ 是局部域，且 $k = \mathbb{F}_q$。则 $K^{ur}$ 由 $\bar K$ 中阶与 $q$ 互素的单位根生成。存在唯一的 $\varphi \in \operatorname{Gal}(K^{ur}/K)$，满足对所有这些 $\zeta$ 都有 $\varphi(\zeta) = \zeta^q$，且
$$ \widehat{\mathbb{Z}} \to \operatorname{Gal}(K^{ur}/K) , \qquad 1 \mapsto \varphi , $$ {#eq:lunr-profinite}
是一个拓扑群同构。
:::

::: proof
*第 1 部分。* 每个有限非分歧扩张 $L$ 由 @cor:lunr-galois 可知在 $K$ 上可分离。$\bar K$ 在 $K$ 上的自同构保持绝对值，因此把 $L$ 映成一个非分歧扩张。所以它把 $K^{ur}$ 映到自身，故 $K^{ur}/K$ 是正规的。赋值群是各 $L$ 的赋值群的并，它们都等于 $K$ 的赋值群。剩余域是各 $L$ 的剩余域的并，故包含在 $k_s$ 中。现在设 $\alpha \in k_s$ 在 $k$ 上的最小多项式为 $h(x)$，并设 $g(x) = \prod_i(x - a_i)$ 是 $h(x)$ 的一个首一提升。则 $h(x) = \prod_i(x - \bar a_i)$，所以对某个 $i$ 有 $\alpha = \bar a_i$。由 @thm:lunr-unramified 第 1 部分的证明，域 $K(a_i)$ 非分歧。

*第 2 部分。* 令 $E$ 遍历 $K$ 在 $K^{ur}$ 中的所有有限伽罗瓦扩张。由 @cor:lunr-galois，剩余域遍历 $k$ 的有限伽罗瓦扩张，且 $\operatorname{Gal}(E/K)$ 同构于剩余域的群。我们得到 $k_s$ 中所有有限伽罗瓦扩张 $\ell = k(\alpha)$，因为第 1 部分中的域 $K(a_i)$ 的剩余域是 $\ell$。这些同构与限制相容。因此它们给出逆极限之间的同构，而这两个逆极限就是两个伽罗瓦群（@thm:igal-galois-limit）。

*第三部分.* 由@cor:lunr-each-degree$K^{ur}$是域$K_n$的并集，且由这些单位根生成。$K_n$的弗罗贝尼乌斯自同构在@eq:lunr-frobenius下相容，从而得到$\varphi$。该群是循环群$\operatorname{Gal}(K_n/K) \cong \mathbb{Z}/n$的逆极限，其生成元为$\varphi$。这个极限是$\widehat{\mathbb{Z}}$。
:::

所以局部域与其剩余域有相同的非分歧理论。第 3 部分中的群是 $\bar{\mathbb{F}}_q$ 在 $\mathbb{F}_q$ 上的群。对 $q = p$ 的情形，A5 中已算出（@thm:igal-galois-fp）。

::: example ex:lunr-maximal-laurent (另外两个剩余域)
对于$K = \mathbb{R}((t))$，唯一的非分歧扩张是$K$和$\mathbb{C}((t))$，因此$K^{ur} = \mathbb{C}((t))$且该群有两个元素。对于$K = \mathbb{Q}((t))$，该群是$\mathbb{Q}$的绝对伽罗瓦群。在这种情况下，$K^{ur}$不是$\bar{\mathbb{Q}}((t))$：级数$\sum_{n \geq 1} \sqrt[n]2\,t^n$的系数具有无界次数，因此它不属于任何有限扩张$\ell((t))$。对于局部域$K^{ur}$也不完备（@exr:lunr-not-complete）。
:::

@fig:lunr-maximal将$K^{ur}$放在$\bar K$之下的位置。所有在$K^{ur}$之上的步骤都是分歧的。接下来的两节研究它们。

::: figure fig:lunr-maximal {fig=t5-lunr-maximal width=0.95}
局部域$K$（特征为$0$）上的塔。第一步加入阶与$p$互素的单位根。第二步加入根$\sqrt[m]{\pi}$，其中$p \nmid m$，这些域的并集是@sec:lunr-tame的最大驯扩张。最后一步只有次数为$p$的幂的有限部分。右边是值群和剩余域。
:::

::: check chk:lunr-maximal
1. 求 $L_0$ 对 $L = \mathbb{Q}_3(\sqrt3, \sqrt{-3})$ 的导数。
2. 设$L/K$不分歧，$M/K$有限。证明：若$K$是局部域，则$[LM : M]$整除$[L : K]$。
3. 元素$\varphi$在$\operatorname{Gal}(K^{ur}/K)$中生成一个同构于$\mathbb{Z}$的子群。指出一个不在该子群中的元素。
:::
