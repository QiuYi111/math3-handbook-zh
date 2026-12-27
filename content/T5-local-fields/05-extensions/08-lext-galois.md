---
title: 伽罗瓦扩张
---

设 $K$ 和 $v$ 如上一节所述，并设 $L/K$ 是有限伽罗瓦扩张，其伽罗瓦群为 $G$。那么 $G$ 作用在 $L$ 中位于 $v$ 之上的各位置上。对 $\sigma \in G$ 和一个位置 $w$，设 $\sigma w$ 是满足以下条件的位置：
$$ \lvert x \rvert_{\sigma w} = \lvert \sigma^{-1}(x) \rvert_w . $$ {#eq:lext-action}
所以 $\lvert \sigma(x) \rvert_{\sigma w} = \lvert x \rvert_w$，并且 $\sigma$ 可延拓为 $K_v$ 上的一个同构 $L_w \to L_{\sigma w}$。$w$ 的分解群是 $D_w = \{\sigma \in G : \sigma w = w\}$。对于数域的一个素理想，这就是 T2（@def:ramk-decomposition）中的群。

::: theorem thm:lext-decomposition (伽罗瓦群与位置) {lean="none: Mathlib has the transitive action on the primes over a prime, but not the action on places and the decomposition groups of completions"}
设 $L/K$ 是有限伽罗瓦扩张，其伽罗瓦群为 $G$，并设 $v$ 是 $K$ 的一个非平凡位置。

1. 群 $G$ 传递地置换 $v$ 上方的各位置。
2. 对每个 $w \mid v$，扩张 $L_w/K_v$ 是伽罗瓦扩张。每个 $\sigma \in D_w$ 都可延拓为 $L_w$ 的一个自同构，从而得到同构 $D_w \cong \operatorname{Gal}(L_w/K_v)$。
3. 如果 $v$ 是离散的，那么 $v$ 上方的所有位置都有相同的 $e$ 和相同的 $f$。设 $v$ 上方有 $g$ 个位置，则 $[L : K] = gef$ 和 $\lvert D_w \rvert = ef$。
:::

::: proof
1. 假设 $w$ 和 $w'$ 位于不同的轨道上。设 $c \in K$，满足 $\lvert c \rvert_v > 1$。在 $v$ 上方，不同的位置互不等价，因此由 @thm:labs-weak-approximation 可知，存在 $x \in L$，它在所有 $\sigma w$ 处都接近 $0$，在所有 $\sigma w'$ 处都接近 $c$。我们选取它，使它与所选值的距离足够近，以致对所有 $\sigma \in G$ 都有 $\lvert x \rvert_{\sigma w} < 1$ 和 $\lvert x \rvert_{\sigma w'} > 1$。设 $y = \prod_{\sigma \in G} \sigma(x) = N_{L/K}(x)$。那么
$$ \lvert y \rvert_w = \prod_{\sigma \in G} \lvert \sigma(x) \rvert_w = \prod_{\sigma \in G} \lvert x \rvert_{\sigma^{-1}w} < 1 , $$
同样地，$\lvert y \rvert_{w'} > 1$。但 $y \in K$，所以这两个数都等于 $\lvert y \rvert_v$。这是矛盾。
2. 设 $n = [L : K]$，并设 $g$ 是 $v$ 上方的位置个数。由第 1 部分可知，所有完备化 $L_w$ 在 $K_v$ 上同构，因此由 @thm:lext-tensor 可得 $[L_w : K_v] = n/g$。群 $D_w$ 是长度为 $g$ 的轨道上一个点的稳定子，所以 $\lvert D_w \rvert = n/g$。元素 $\sigma \in D_w$ 保持 $L$ 的绝对值，因此可唯一延拓为 $L_w$ 的一个连续自同构，并在 $K_v$ 上为恒等映射。映射 $D_w \to \operatorname{Aut}(L_w/K_v)$ 是单射，因为 $L \subseteq L_w$。因此 $L_w$ 在 $K_v$ 上至少有 $[L_w : K_v]$ 个自同构。所以 $L_w/K_v$ 是伽罗瓦扩张，且该映射是同构（@thm:ftgt-galois-equiv）。
3. 同构 $L_w \to L_{\sigma w}$ 在 $K_v$ 上保持 $e$ 和 $f$。其余由 @cor:lext-local-norm 的第 3 部分得出。
:::

所以，数域的伽罗瓦扩张对每个位置都给出一个局部域的伽罗瓦扩张。在相差共轭的意义下，它的群是整体群的子群：$D_{\sigma w} = \sigma D_w\sigma^{-1}$。对于数域的素理想，由 @prop:ramk-decomposition 我们还知道 $D_w$ 的结构。在第六章中，我们将对所有局部域求出这个结构。

这个群还给出多项式的因式。设 $L$ 是可分多项式 $h \in K[x]$ 的分裂域。多项式 $h(x)$ 在 $K_v$ 上的不可约因式对应于 $D_w$ 作用在 $h(x)$ 的根上所得的轨道，因为 $D_w$ 是 $h(x)$ 在 $K_v$ 上的伽罗瓦群。

::: example ex:lext-cubic-group ($x^3 - 10$的分裂域)
设 $L = \mathbb{Q}(\sqrt[3]{10}, \zeta)$，其中 $\zeta$ 的阶为 $3$。群 $G$ 是三个根的对称群。由 @ex:lext-cube-root-ten 可得群 $D_w$，至多相差共轭。

| $v$ | $x^3 - 10$在$K_v$上的因式 | $D_w$ | $e$ | $f$ | $L$的位置 |
|---|---|---|---|---|---|
| $2$, $5$ | 次数 $3$ | $G$, 阶 $6$ | $3$ | $2$ | $1$ |
| $3$ | 次数 $1$, $2$ | 阶 $2$ | $2$ | $1$ | $3$ |
| $7$ | 次数 $3$ | 阶 $3$ | $1$ | $3$ | $2$ |
| $11$ | 次数 $1$, $2$ | 阶 $2$ | $1$ | $2$ | $3$ |
| $37$ | 次数 $1$, $1$, $1$ | 阶 $1$ | $1$ | $1$ | $6$ |
| $\infty$ | 次数 $1$, $2$ | 阶 $2$ | | | $3$ |

对于 $p = 2$ 和 $p = 5$，域 $\mathbb{Q}_p$ 不包含 $\zeta$，因为 $p \equiv 2 \pmod 3$。所以剩余次数是 $2$，局部次数是 $6$。对于 $p = 7$，有 $\zeta \in \mathbb{Q}_7$，局部次数是 $3$。
:::

::: example ex:lext-zeta-eight (一个模每个素数都可约的多项式)
多项式 $x^4 + 1$ 是 $\mathbb{Q}$ 上阶为 $8$ 的一个单位根 $\zeta$ 的极小多项式。域 $L = \mathbb{Q}(\zeta)$ 的伽罗瓦群是 $G \cong (\mathbb{Z}/8)^\times$，其中每个元素的阶为 $1$ 或 $2$。

设 $p$ 是奇数。那么 $x^4 + 1$ 模 $p$ 可分离。因此该多边形只有一条斜率为 $0$ 的边，并且 $e = 1$。在剩余域上平凡的自同构 $L_w$（在 $\mathbb{Q}_p$ 上）固定 $\zeta$，因为 $x^4 + 1$ 的根属于不同的剩余类。所以 $D_w$ 同构于有限域的一个自同构群，并且是循环群。因此 $D_w$ 的阶为 $1$ 或 $2$，而 $x^4 + 1$ 在 $\mathbb{Q}_p$ 上至少有两个因式。所以它模 $p$ 也可约。对于 $p = 2$，它模 $2$ 等于 $(x + 1)^4$。

在 $\mathbb{Q}_2$ 上，这个多项式不可约：$(z + 1)^4 + 1 = z^4 + 4z^3 + 6z^2 + 4z + 2$ 只有一条斜率为 $-\frac14$ 的边。所以在位置 $2$ 处，$D_w = G$，且 $e = 4$。
:::

::: check chk:lext-galois
1. 设$L/K$是伽罗瓦扩张，次数为$n$，且$v$在它上面恰好有$n$个分量。$D_w$和$L_w$是什么？
2. 设 $L = \mathbb{Q}(\sqrt2, \sqrt3)$。求 $D_w$ 在 $2$、$3$、$5$ 和 $23$ 处的值。
3. $\mathbb{Q}(\sqrt[3]{10})$ 对 $\mathbb{Q}$ 的扩张在 $3$ 上具有不同的 $e$。这说明了什么关于该扩张的情况？
:::
