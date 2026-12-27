---
title: 一个局部域的无分歧扩张
---

本节中$K$是一个局部域，且$k = \mathbb{F}_q$。有限域恰好有每个次数的一个扩张，且由单位根生成。上一节的定理可推广到$K$。

::: corollary cor:lunr-each-degree (每个次数恰有一个无分歧扩张) {lean="none: the proof needs the correspondence between unramified extensions and residue extensions, which Mathlib does not have"}
设 $n \geq 1$。

1. 在 $\bar K$ 中，恰有一个 $K$ 的 $n$ 次无分歧扩张 $K_n$。对每个 $q^n - 1$ 次单位根 $\zeta$，都有 $K_n = K(\zeta)$。
2. $K_n/K$ 是伽罗瓦扩张，且是循环的。它的群由自同构 $\varphi$ 生成，且
$$ \varphi(x) \equiv x^q \pmod{\mathfrak{m}_{K_n}} \quad \text{for all } x \in \mathcal{O}_{K_n} . $$ {#eq:lunr-frobenius}
对于每个阶与$q$互素的单位根$\zeta \in K_n$，我们有$\varphi(\zeta) = \zeta^q$。
3. $K_m \subseteq K_n$当且仅当 $m$整除 $n$。
4. 设$\zeta \in \bar K$为阶为$m$的单位根，且$m$与$q$互素。则$K(\zeta) = K_r$，其中$r$是$q$在$(\mathbb{Z}/m)^\times$中的阶。
:::

::: proof
*第一部分.* 存在 $\mathbb{F}_q$ 的一个扩张 $\mathbb{F}_{q^n}$，且它是伽罗瓦扩张（@thm:ffld-existence，@thm:ffld-galois-cyclic）。该定理给出一个 $n$ 次无分歧扩张 $L$，它也是伽罗瓦扩张。设 $L'$ 是 $\bar K$ 中的另一个。由 @thm:ffld-uniqueness 可知，它们的剩余域都同构于 $\mathbb{F}_{q^n}$。在 $\bar K$ 的剩余域中，两个 $\mathbb{F}_{q^n}$ 的副本相等，因为它们都是 $x^{q^n} - x$ 的根的集合。所以 $L$ 和 $L'$ 在 $K$ 上同构。伽罗瓦扩张等于 $\bar K$ 中每个与它同构的扩张，所以 $L = L'$。

域 $K_n$ 包含 $q^n - 1$ 个阶整除 $q^n - 1$ 的单位根，每个非零类中恰有一个（@prop:lhen-roots-of-unity）。因此所有 $q^n - 1$ 次单位根 $\zeta \in \bar K$ 都在 $K_n$ 中。$\zeta$ 的类生成群 $\mathbb{F}_{q^n}^\times$，所以它在 $\mathbb{F}_q$ 上生成 $\mathbb{F}_{q^n}$。由 @thm:lunr-unramified 的第2部分得 $K_n = K(\zeta)$。

*第二部分。* 这个群同构于 $\operatorname{Gal}(\mathbb{F}_{q^n}/\mathbb{F}_q)$由 @cor:lunr-galois得出，且是循环群，其生成元为 $\alpha \mapsto \alpha^q$。自同构 $\varphi$具有这种约化。$\varphi(\zeta)$和$\zeta^q$都是阶与$q$互素的单位根，属于同一类，因此它们相等。

*第三部分.* 如果$K_m \subseteq K_n$，则次数$m$整除$n$。如果$m$整除$n$，则$q^m - 1$整除$q^n - 1$，且由第一部分得包含关系。

*第四部分.* $m$ 整除 $q^r - 1$，所以 $K(\zeta) \subseteq K_r$。由第1部分和 @cor:lunr-galois 可知，扩张 $K_r/K$ 是循环扩张。满足 $0 \leq i < r$ 的幂 $\varphi^i(\zeta) = \zeta^{q^i}$ 两两不同。所以 $\zeta$ 有 $r$ 个共轭，且 $[K(\zeta) : K] = r$。
:::

自同构 $\varphi$ 称为 $K_n/K$ 的 *Frobenius 自同构*。它提升剩余域的 Frobenius 自同构 $\alpha \mapsto \alpha^q$，但它不是映射 $x \mapsto x^q$。它固定 $K$ 的所有元素。

::: figure fig:lunr-residue {fig=t5-lunr-residue width=0.9}
左边是 $K$ 与 $K_{12}$ 之间的域，右边是 $\mathbb{F}_q$ 与 $\mathbb{F}_{q^{12}}$ 之间的域。两者都是 $12$ 的因数格。约化把一个格映到另一个格。对 $K = \mathbb{F}_q((t))$ 和 $\mathbb{Q}_p$ 的扩张，图示相同。
:::

@fig:lunr-residue展示了$n = 12$的对应关系。

::: example ex:lunr-q3 ($\mathbb{Q}_3$的二次无分歧扩张)
这里 $q = 3$，且 $K_2 = \mathbb{Q}_3(\zeta_8)$。$3$ 模 $4$ 的阶是 $2$，因此也是 $K_2 = \mathbb{Q}_3(i)$。数 $-2 \equiv 1 \pmod 3$ 是 $\mathbb{Z}_3$ 中的平方，记为 $-2 = c^2$，且 $\sqrt2 = \pm ci$。所以 $\sqrt2 \in K_2$，而 $\zeta_8 = \frac{1 + i}{\sqrt2}$ 是单位根的公式。Frobenius 自同构满足 $\varphi(i) = i^3 = -i$ 和 $\varphi(\zeta_8) = \zeta_8^3$。整数环是 $\mathbb{Z}_3[i]$，因为 $1, i$ 的类构成 $\mathbb{F}_9$ 的一组基。
:::

::: example ex:lunr-q2-cubic ($\mathbb{Q}_2$ 的三次无分歧扩张)
这里 $q^3 - 1 = 7$，所以 $K_3 = \mathbb{Q}_2(\zeta)$，其中 $\zeta$ 是 $7$ 次单位根。$\zeta$ 的共轭是 $\zeta$、$\varphi(\zeta) = \zeta^2$ 和 $\varphi^2(\zeta) = \zeta^4$。设 $\eta = \zeta + \zeta^2 + \zeta^4$ 为 $\zeta$ 的迹，它是 $\mathbb{Z}_2$ 中的数。另外三个幂的和是 $\eta' = \zeta^3 + \zeta^5 + \zeta^6 = -1 - \eta$。在乘积 $\eta\eta'$ 中，六个幂各出现一次，而 $1$ 出现三次，因此 $\eta\eta' = 3 - 1 = 2$。所以
$$ \eta^2 + \eta + 2 = 0 . $$
这个多项式在 $\mathbb{Z}_2$ 中有两个根，模 $2$ 的每个类中恰有一个。我们选择 $\zeta$，使 $\eta$ 为偶数。步骤 $\eta \mapsto -2 - \eta^2$ 给出 $0, -2, -6, -38$ 和 $\eta \equiv -38 \equiv 26 \pmod{64}$。

三个乘积 $\zeta^{1 + 2}$、$\zeta^{1 + 4}$、$\zeta^{2 + 4}$ 的和为 $\eta'$，且 $\zeta^{1 + 2 + 4} = 1$。所以 $\zeta$ 在 $\mathbb{Q}_2$ 上的最小多项式是
$$ x^3 - \eta x^2 - (1 + \eta)x - 1 , $$
它的约化是 $x^3 + x + 1$。多项式 $x^3 + x + 1$ 本身的根生成同一个域，但它们不是单位根。由 @thm:lunr-unramified 的第2部分可知，任一多项式的根都给出环 $\mathcal{O}_{K_3}$。
:::

## 单位的范数

设 $L = K_n$。$L$ 的一个单位的范数是 $K$ 的一个单位。每个单位都是范数吗？在分歧扩张中，这不对：$\mathbb{Q}_3(\sqrt3)$ 的范数是 $a^2 - 3b^2$，而形如 $1$ 的单位模 $3$。在非分歧扩张中，这在滤层的每一层上都成立。

::: proposition prop:lunr-norm-units (非分歧情形下单位的范数) {lean="none: the proof is long and is left to a later pass"}
设$K$为局部域，且$L = K_n$。则
$$ N_{L/K}(U_L^{(i)}) = U_K^{(i)} \quad \text{for all } i \geq 0 . $$ {#eq:lunr-norm-units}
一个元素$x \in K^\times$是来自$L^\times$的范，当且仅当$n$整除$v_K(x)$。因此，范群在$K^\times$中的指数为$n$。
:::

::: proof
我们考察滤层商上的范数。元素 $\pi$ 是两个域的统一化参数。范数是 $0 \leq j < n$ 中共轭 $\varphi^j(y)$ 的乘积，并且把 $U_L^{(i)}$ 映到 $U_K^{(i)}$。

*第 0 层。* 对类 $\alpha$ 中的 $y \in U_L$，$N_{L/K}(y)$ 的类是 $\alpha^{1 + q + \dots + q^{n - 1}} = \alpha^{(q^n - 1)/(q - 1)}$。群 $\mathbb{F}_{q^n}^\times$ 是阶为 $q^n - 1$ 的循环群。因此这个幂映射的像有 $q - 1$ 个元素，它就是 $\mathbb{F}_q^\times$。

*第 $i \geq 1$ 层。* 对 $y = 1 + \pi^iz$ 且 $z$ 属于类 $\alpha$ 的情形，我们得到
$$ N_{L/K}(y) = \prod_{j = 0}^{n - 1}(1 + \pi^i\varphi^j(z)) \equiv 1 + \pi^i\sum_{j = 0}^{n - 1}\varphi^j(z) \pmod{\pi^{i + 1}} . $$
和的类是 $\alpha + \alpha^q + \dots + \alpha^{q^{n - 1}}$。这个关于 $\alpha$ 的多项式的次数为 $q^{n - 1}$，所以它在 $\mathbb{F}_{q^n}$ 上不恒为零。它是从 $\mathbb{F}_q$ 到 $\mathbb{F}_q$ 的线性映射，所以是满射。

*所有层合起来。* 设 $u \in U_K^{(i)}$。我们找到满足 $u/N_{L/K}(y_i) \in U_K^{(i + 1)}$ 的 $y_i \in U_L^{(i)}$，然后对这个商找到 $y_{i + 1} \in U_L^{(i + 1)}$，依此类推。乘积 $y = y_iy_{i + 1}y_{i + 2} \cdots$ 收敛且属于 $U_L^{(i)}$。范数是连续的，因此 $N_{L/K}(y) = u$。

*所有元素。* $L^\times$ 的每个元素都可写成 $\pi^jy$，其中 $y$ 是单位，其范数为 $\pi^{nj}N_{L/K}(y)$。因此，范数就是满足 $j \in \mathbb{Z}$ 和 $u \in U_K$ 的元素 $\pi^{nj}u$。
:::

@fig:lunr-norm-units 展示了各层上的映射。在第 7 章中，同样的方法给出分歧扩张的指数。在那里，有一层不是满射。

::: figure fig:lunr-norm-units {fig=t5-lunr-norm-units width=0.85}
次数为 $n$ 的非分歧扩张在单位群各层上的范数。在第 $0$ 层的商 $\mathbb{F}_{q^n}^\times$ 上，它是有限域的范数。在每个更高的层上，它是迹映射 $\mathbb{F}_{q^n} \to \mathbb{F}_q$。所有这些映射都是满射。
:::

::: example ex:lunr-norm-three (3 作为范数)
在 $\mathbb{Q}_2(\sqrt5)$ 中，取 $\omega = \frac{1 + \sqrt5}2$，$a + b\omega$ 的范数是 $a^2 + ab - b^2$。由该命题，$\mathbb{Z}_2$ 的每个单位都具有这种形式，其中 $a, b \in \mathbb{Z}_2$。对 $3$，我们模 $8$ 来寻找：$a = 3$ 和 $b = 1$ 给出 $11 \equiv 3$。商 $\frac3{11} \equiv 1 \pmod 8$ 是 $\mathbb{Z}_2$ 中的平方 $c^2$，因此 $3$ 是 $c(3 + \omega)$ 的范数。数 $2$ 不是范数，因为它的赋值是奇数。
:::

::: check chk:lunr-local
1. 设 $K = \mathbb{Q}_2$。对阶为 $7$、$11$ 和 $15$ 的每个单位根，找出最小的 $n$，使 $K_n$ 包含一个该阶的单位根。
2. 在 $\mathbb{Q}_5^\times$ 中，来自 $\mathbb{Q}_5(\sqrt2)$ 的范数构成的子群是否比平方数群大？
3. 证明$\varphi(x) = x^q$在$x = 1 + \pi$情况下不成立。
:::
