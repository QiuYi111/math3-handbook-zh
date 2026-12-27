---
title: 单位根
---

阶与$p$互素的单位根产生无分歧扩张。阶为$p$的幂的单位根产生相反情况。

::: theorem thm:lunr-cyclotomic (阶为$p$的单位根) {lean="none: this library has only one step of the proof, the shifted cyclotomic polynomial"}
设 $p$ 为质数，$n \geq 1$，且设 $\zeta \in \bar{\mathbb{Q}}_p$ 为阶为 $p^n$ 的单位根。设 $L = \mathbb{Q}_p(\zeta)$。

1. $L/\mathbb{Q}_p$是完全分歧的，次数为$\varphi(p^n) = p^{n - 1}(p - 1)$。
2. $1 - \zeta$是$L$的一个素元，其范数为$N_{L/\mathbb{Q}_p}(1 - \zeta) = p$，并且$\mathcal{O}_L = \mathbb{Z}_p[\zeta]$。
3. $L/\mathbb{Q}_p$是伽罗瓦扩张，并且$\sigma \mapsto a$与$\sigma(\zeta) = \zeta^a$之间的映射是$\operatorname{Gal}(L/\mathbb{Q}_p) \to (\mathbb{Z}/p^n)^\times$的同构。
:::

::: proof
数$\zeta$是方程的一个根
$$ \Phi_{p^n}(x) = \frac{x^{p^n} - 1}{x^{p^{n - 1}} - 1} = \sum_{j = 0}^{p - 1} x^{jp^{n - 1}} . $$
设 $g(x) = \Phi_{p^n}(x + 1)$。它是首一的、次数为 $p^{n - 1}(p - 1)$ 的多项式。模 $p$ 时有 $(x + 1)^{p^n} - 1 = x^{p^n}$ 和 $(x + 1)^{p^{n - 1}} - 1 = x^{p^{n - 1}}$。因此 $g(x)$ 化简为 $x^{p^{n - 1}(p - 1)}$。常数项是 $g(0) = \Phi_{p^n}(1) = p$。故 $g(x)$ 是以 $\zeta - 1$ 为根的艾森斯坦多项式。由 @thm:lunr-eisenstein 第1部分，$\zeta - 1$ 是一个素元，且 $\mathcal{O}_L = \mathbb{Z}_p[\zeta - 1] = \mathbb{Z}_p[\zeta]$。

$\zeta$的共轭都是$\Phi_{p^n}(x)$的根，因此$1 - \zeta$的范数是$\Phi_{p^n}(1) = p$。

$L$ 包含 $\zeta$ 的所有幂，因此它是伽罗瓦的。映射 $\sigma \mapsto a$ 是到阶为 $\varphi(p^n) = [L : \mathbb{Q}_p]$ 的群的单同态，因此它是同构。
:::

对于$\mathbb{Q}$我们需要所有分圆多项式的不可约性（A5，@thm:cycl-irreducible）。在$\mathbb{Q}_p$上，多项式$\Phi_m(x)$只对特殊的$m$不可约。下一个推论给出其因式的次数。

::: corollary cor:lunr-cyclotomic (所有单位根) {lean="none: Mathlib has no p-adic cyclotomic fields with their ramification index and residue degree"}
设 $m = p^nm'$，其中 $p \nmid m'$ 且 $n \geq 0$，并设 $\zeta_m \in \bar{\mathbb{Q}}_p$ 是阶为 $m$ 的单位根。设 $r$ 为 $p$ 在 $(\mathbb{Z}/m')^\times$ 中的阶。则 $L = \mathbb{Q}_p(\zeta_m)$ 有
$$ e(L/\mathbb{Q}_p) = \varphi(p^n) , \qquad f(L/\mathbb{Q}_p) = r , \qquad \mathcal{O}_L = \mathbb{Z}_p[\zeta_m] . $$ {#eq:lunr-cyclotomic}
它是无分歧域 $\mathbb{Q}_p(\zeta_{m'})$ 与完全分歧域 $\mathbb{Q}_p(\zeta_{p^n})$ 的复合。
:::

::: proof
$\zeta_m$ 的幂包含阶为 $m'$ 和 $p^n$ 的单位根，它们的乘积生成同一个群。因此 $L$ 就是这个复合。域 $\mathbb{Q}_p(\zeta_{m'})$ 是无分歧的，次数为 $r$，其整数环为 $\mathbb{Z}_p[\zeta_{m'}]$（@cor:lunr-each-degree，@thm:lunr-unramified）。数 $p$ 是这个域的一个素元。因此上一证明中的多项式 $g(x)$ 是它上的艾森斯坦多项式，而 @thm:lunr-eisenstein 给出其余部分。
:::

@fig:lunr-cyclotomic展示了两个方向。

::: figure fig:lunr-cyclotomic {fig=t5-lunr-cyclotomic width=0.9}
域$\mathbb{Q}_p(\zeta_m)$以$m = p^nm'$为复合域。向左的步骤完全分岔，其群为$(\mathbb{Z}/p^n)^\times$。向右的步骤无分岔，由$p$在$(\mathbb{Z}/m')^\times$中生成的循环群。下面的例子是$p = 2$和$m = 12$。
:::

对于$m = 12$和$p = 2$，我们有$\mathbb{Q}_2(\zeta_{12}) = \mathbb{Q}_2(i, \zeta_3)$，其中包含$e = 2$和$f = 2$。

::: example ex:lunr-cyclotomic-table (小阶)
该表按 @eq:lunr-cyclotomic 给出 $\mathbb{Q}_p(\zeta_m)$ 的 $e$ 和 $f$。

| $m$ | $p = 2$ | $p = 3$ | $p = 5$ | $p = 7$ |
| --- | --- | --- | --- | --- |
| $3$ | $1$, $2$ | $2$, $1$ | $1$, $2$ | $1$, $1$ |
| $5$ | $1$, $4$ | $1$, $4$ | $4$, $1$ | $1$, $4$ |
| $7$ | $1$, $3$ | $1$, $6$ | $1$, $6$ | $6$, $1$ |
| $9$ | $1$, $6$ | $6$, $1$ | $1$, $6$ | $1$, $3$ |
| $16$ | $8$, $1$ | $1$, $4$ | $1$, $4$ | $1$, $2$ |
| $20$ | $2$, $4$ | $1$, $4$ | $4$, $1$ | $1$, $4$ |
| $21$ | $1$, $6$ | $2$, $6$ | $1$, $6$ | $6$, $1$ |

每一行对应一个次数为 $\varphi(m)$ 的域 $\mathbb{Q}(\zeta_m)$，它在 $p$ 上的位数为 $\frac{\varphi(m)}{ef}$（@thm:lext-tensor）。对于 $m = 7$ 和 $p = 2$，有 $\frac63 = 2$ 个位，它们对应 @ex:lunr-q2-cubic 中 $\eta$ 的两个值。对于 $m = 20$ 和 $p = 5$，有 $\frac84 = 2$ 个位，因为 $i \in \mathbb{Q}_5$。
:::

$p$ 次单位根域是驯的，次数为 $p - 1$。因此由 @thm:lunr-tame，它由一个素元的根生成，这个素元属于 $\mathbb{Q}_p$。是哪一个素元呢？

::: proposition prop:lunr-zeta-p ($p$ 次单位根域) {lean="none: Mathlib has no p-adic cyclotomic fields"}
设 $\zeta$ 是阶为 $p$ 的单位根。则
$$ \mathbb{Q}_p(\zeta) = \mathbb{Q}_p(\sqrt[p - 1]{-p}) . $$ {#eq:lunr-zeta-p}
:::

::: proof
设 $\lambda = 1 - \zeta$。范数公式为 $p = \prod_{j = 1}^{p - 1}(1 - \zeta^j)$。其中
$$ \frac{1 - \zeta^j}{1 - \zeta} = 1 + \zeta + \dots + \zeta^{j - 1} \equiv j \pmod \lambda . $$
因此 $p = \lambda^{p - 1}u$ 乘以 $u \equiv (p - 1)! \equiv -1 \pmod \lambda$，由威尔逊定理（@thm:zn-wilson）。于是 $-u$ 是 $\mathbb{Q}_p(\zeta)$ 的一个主单位。由于 $p - 1$ 与 $p$ 互素，由 @prop:lhen-powers 得 $-u = z^{p - 1}$。因此 $-p = (\lambda z)^{p - 1}$，且 $\mathbb{Q}_p(\zeta)$ 包含 $x^{p - 1} + p$ 的一个根。这是次数为 $p - 1 = [\mathbb{Q}_p(\zeta) : \mathbb{Q}_p]$ 的艾森斯坦多项式。所以这个根生成该域。其他根相差一个阶整除 $p - 1$ 的单位根，这些单位根位于 $\mathbb{Q}_p$ 中。
:::

::: example ex:lunr-zeta-three (小质数)
对于 $p = 3$，该域是 $\mathbb{Q}_3(\sqrt{-3})$。这在 $\mathbb{Q}$ 上已经成立。对于 $p = 5$，它是 $\mathbb{Q}_5(\sqrt[4]{-5})$。在 $\mathbb{Q}$ 上这不成立：域 $\mathbb{Q}(\zeta_5)$ 关于 $\mathbb{Q}$ 是循环的，因此 $\mathbb{Q}(\sqrt5)$ 是它唯一的二次子域。但 $\mathbb{Q}(\sqrt[4]{-5})$ 包含 $\sqrt{-5}$。在 $\mathbb{Q}_5$ 中没有矛盾，因为 $\sqrt{-1} \in \mathbb{Q}_5$。
:::

所有这些扩张都是阿贝尔扩张。在T6中证明了其逆命题：域$\mathbb{Q}_p$的每个有限阿贝尔扩张都包含在某个$\mathbb{Q}_p(\zeta_m)$中。在$\mathbb{Q}$上，这就是 Kronecker–Weber 定理（@thm:cycl-kronecker-weber）。

::: check chk:lunr-cyclotomic
1. 求$\mathbb{Q}_3(\zeta_{45})$中的$e$和$f$。
2. $\Phi_{15}(x)$在$\mathbb{Q}_2$上分解为多少个不可约因式？
3. 计算根单位$\zeta$的阶为$9$时，在$\mathbb{Q}_3$上的$1 - \zeta^3$的赋值，满足$v(3) = 1$。
:::
