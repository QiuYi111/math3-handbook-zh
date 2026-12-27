---
title: 无分歧扩张
---

::: definition def:lunr-unramified (无分歧扩张)
有限扩张$L/K$称为**无分歧扩张**，当且仅当$e(L/K) = 1$，且剩余扩张$\ell/k$可分。$K$的一个代数扩张称为无分歧的，是指其中每个有限扩张$K$都是无分歧的。
:::

::: lean def:lunr-unramified
:::

若$k$是完美域，例如有限域，则第二个条件总是成立。由@thm:lext-ef可知，次数为$n$的有限扩张，若其剩余扩张可分，则它无分歧当且仅当$f = n$。

这样的扩张很容易构造。取一个$k$上的可分不可约多项式，以任意方式将其系数提升到$\mathcal{O}_K$。令人惊讶的是，提升方式的选择对所得域没有影响。

::: theorem thm:lunr-unramified (无分歧扩张与剩余域) {lean="none: Mathlib has unramified algebras, but not the lift of a residue extension to an unramified extension"}
设$K$完备，具有离散赋值，剩余域为$k$。

1. 对每个有限可分扩张$\ell/k$，都存在无分歧扩张$L/K$，其剩余域在$k$上与$\ell$同构。
2. 设$L/K$为有限无分歧扩张，剩余域为$\ell = k(\alpha)$，设$a \in \mathcal{O}_L$是$\alpha$所在的类中的任意元素。则$L = K(a)$且$\mathcal{O}_L = \mathcal{O}_K[a]$。
3. 设$L/K$为有限且无分歧的，设$M \subseteq \bar K$是$K$的任意代数扩张，其剩余域为$m$。每个从$L \to M$到$K$的同态都给出一个从$\ell \to m$到$k$的同态。此映射
$$ \operatorname{Hom}_K(L, M) \to \operatorname{Hom}_k(\ell, m) $$ {#eq:lunr-reduction}
是双射。
:::

::: proof
*第 1 部分。* 由本原元定理（@thm:sepn-primitive-element），$\ell = k(\alpha)$。设$h \in k[x]$是$\alpha$的极小多项式，次数为$n$。设$g \in \mathcal{O}_K[x]$是次数为$n$的首一多项式，且满足$\bar g = h$。取$g(x)$在$\bar K$中的一个根$a$，并令$L = K(a)$。则$a$关于$\mathcal{O}_K$是整的，所以$a \in \mathcal{O}_L$，其所在的类是$h(x)$的一个根。因此$L$的剩余域包含$\ell$的一个副本，且$f(L/K) \geq n$。但$f(L/K) \leq [L : K] \leq n$。故$[L : K] = f(L/K) = n$，剩余域就是这个副本，且$e(L/K) = 1$。

*第 2 部分。* 设$n = [L : K] = [\ell : k]$。$1, a, \dots, a^{n - 1}$所在的类构成$\ell$在$k$上的一组基，且$\pi$是$L$的一个素元。由@thm:lext-ef，这些元素是$\mathcal{O}_L$在$\mathcal{O}_K$上的一组基，也是$L$在$K$上的一组基。

*第 3 部分。* 设$a$如第 2 部分中所述，它在$K$上的极小多项式为$g(x)$。该多项式次数为$n$，系数在$\mathcal{O}_K$中。由于$\bar g(\alpha) = 0$，且$\alpha$在$k$上的次数为$n$，所以约化多项式$\bar g(x)$是$\alpha$的极小多项式。它是可分的。

一个关于 $K$ 的同态 $\sigma \colon L \to M$ 由 $g(x)$ 在 $M$ 中的一个根 $b = \sigma(a)$ 给出。它保持绝对值，因此将 $\mathcal{O}_L$ 映射到 $\mathcal{O}_M$，将 $\mathfrak{m}_L$ 映射到 $\mathfrak{m}_M$。残差域的同态 $\bar\sigma$ 由 $\bar g(x)$ 在 $m$ 中的根 $\bar\sigma(\alpha) = \bar b$ 给出。因此，我们必须证明 $\bar g(x)$ 的每一个根 $\beta \in m$ 都恰好属于 $g(x)$ 在 $M$ 中的一个根的类。设 $b_0 \in \mathcal{O}_M$ 属于类 $\beta$。域 $K(b_0)$ 关于 $K$ 是有限的，因此是完备的。由于 $\beta$ 是一个单根，故 $\lvert g(b_0) \rvert < 1 = \lvert g'(b_0) \rvert$。根据 @prop:lhen-newton，$g(x)$ 在 $K(b_0)$ 中存在一个属于类 $\beta$ 的根。同一类中的两个不同根将导致 $\bar g(x)$ 出现重根，因为 $\bar g(x)$ 是所有根 $b \in \bar K$ 的 $x - \bar b$ 的乘积。这是不可能的。
:::

该定理指出，$K$的无分歧扩张与$k$的可分离扩张在所有同态下是相同的。我们最常使用的后果如下。

::: corollary cor:lunr-galois (唯一性与自同构) {lean="none: the proof needs the correspondence between unramified extensions and residue extensions, which Mathlib does not have"}
设$L$和$L'$是$K$的有限无分歧扩张，其剩余域分别为$\ell$和$\ell'$。

1. $L$ 和 $L'$ 在 $K$ 上同构当且仅当 $\ell$ 和 $\ell'$ 在 $k$ 上同构。
2. $L/K$是可分离的。
3. $L/K$是Galois当且仅当$\ell/k$是Galois。在这种情况下，约化是一个同构$\operatorname{Gal}(L/K) \to \operatorname{Gal}(\ell/k)$。
:::

::: proof
1. 这些双射@eq:lunr-reduction保持复合运算，并将单位元映射为单位元。因此，它们将逆同构映射为逆同构，方向上皆然。
2. 在定理的第3部分中，$\bar g(x)$是可分离的，所以$g(x)$是可分离的，且$L = K(a)$。
3. $L$相对于$K$的自同构个数，等于$\ell$相对于$k$的自同构个数，根据定理第3部分及$M = L$。这两个扩张具有相同的次数$n$，且都是可分离的，每个扩张是伽罗瓦扩张当且仅当这个数目是$n$。约化保持复合运算，因此是群的同构。
:::

::: example ex:lunr-two-roots (同一域的两个名字)
数字$3$和$5$不是模$7$的平方数。因此$\mathbb{Q}_7(\sqrt3)$和$\mathbb{Q}_7(\sqrt5)$是次数为$2$的无分歧扩张，且它们的剩余域均为$\mathbb{F}_{49}$。由推论可知二者同构，作为$\bar{\mathbb{Q}}_7$的子域，它们相等，因为它们是伽罗瓦扩张。这一点我们可以直接看出。商$\frac53 \equiv 4 \pmod 7$是模$7$的平方数，所以$\frac53 = c^2$与$c \in \mathbb{Z}_7$成立，且$\sqrt5 = \pm c\sqrt3$成立。
:::

::: example ex:lunr-laurent (幂级数)
设 $K = k((t))$，其中 $k$ 是任意域，并设 $\ell/k$ 是有限可分离扩张。域 $\ell((t))$ 的剩余域为 $\ell$，素元为 $t$，它在 $K$ 上的次数为 $[\ell : k]$：$\ell$ 在 $k$ 上的一组基也是 $\ell((t))$ 在 $k((t))$ 上的一组基。因此，这就是剩余域为 $\ell$ 的无分歧扩张。当 $k = \mathbb{Q}$ 时，每个数域 $\ell$ 都给出一个这样的扩张。当 $k = \mathbb{C}$ 时，除 $K$ 外没有无分歧扩张。
:::

::: pitfall pit:lunr-inseparable (一个指数$e = 1$并不够)
设 $k = \mathbb{F}_2(s)$，$K = k((t))$。域 $K(\sqrt s)$ 和 $K(\sqrt{s + t})$ 在 $K$ 上的次数为 $2$，$e = 1$，且剩余域相同，为 $\ell = k(\sqrt s)$。它们不同构：$K(\sqrt s) = \ell((t))$，且 $\ell((t))$ 中平方数的 $t$ 的指数都是偶数，因此 $s + t$ 在那里不是平方。剩余扩张不可分离，此时提升是关键的。这就是定义要求扩张 $\ell/k$ 可分离的原因。
:::

::: check chk:lunr-unramified
1. 设 $g(x) = x^3 + x + 1 + 2h(x)$ 与 $h \in \mathbb{Z}_2[x]$ 的次数至多为 $2$。证明这些多项式给出 $\mathbb{Q}_2$ 的同一扩张。它的次数和整数环是什么？
2. 证明第3部分中，哪一步使用了$\ell/k$是可分的这一性质？
3. $\mathbb{Q}_7(\sqrt[3]2)/\mathbb{Q}_7$ 是否无分歧？它是否是伽罗瓦扩张？
:::
