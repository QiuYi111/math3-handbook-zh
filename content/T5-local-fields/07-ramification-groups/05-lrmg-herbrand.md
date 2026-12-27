---
title: 商群与 Herbrand 函数
---

设$H$是$G$的正规子群，其不变域为$M$。因此有$H = \operatorname{Gal}(L/M)$和$G/H = \operatorname{Gal}(M/K)$。对于该子群，有$H_i = H \cap G_i$。对于商群，人们或许希望$(G/H)_i$是$G_i$的像。但这不成立。

::: example ex:lrmg-quotient-fails (商群的个数不同)
设 $L = \mathbb{Q}_2(\zeta_8)$ 和 $M = \mathbb{Q}_2(\sqrt2)$，且有 $\sqrt2 = \zeta + \zeta^{-1}$。则有 $H = \{1, \sigma_7\}$。$G_3 = \{1, \sigma_5\}$ 在 @ex:lrmg-zeta-eight 中的像为 $G/H$ 在 $\operatorname{Gal}(M/\mathbb{Q}_2)$ 中，因为 $\sigma_5(\sqrt2) = -\sqrt2$。但由 @ex:lrmg-quadratic-two 知 $\mathbb{Q}_2(\sqrt2)$ 的断裂为 $2$，因此有 $(G/H)_3 = 1$。$L$ 的断裂 $3$ 变为 $M$ 的断裂 $2$。
:::

我们寻找把 $3$ 变为 $2$ 的规则。第一步是写出 $M/K$ 的函数 $i_{G/H}$ 的公式。

::: proposition prop:lrmg-quotient-function (商函数) {lean="none: the proof needs one generator for the ring of integers, which this library has not stated yet"}
对每个 $s \in G/H$
$$ i_{G/H}(s) = \frac1{e(L/M)} \sum_{\sigma \mapsto s} i_G(\sigma) , $$ {#eq:lrmg-quotient-sum}
其中 $\sigma$ 遍历 $G$ 中像为 $s$ 的元素。
:::

::: proof
对于 $s = 1$，两边都是 $\infty$。设 $s \neq 1$。$L/K$、$L/M$ 和 $M/K$ 的剩余扩张都是可分的。由 @thm:lrmg-monogenic 知存在 $x$ 和 $y$，满足 $\mathcal{O}_L = \mathcal{O}_K[x]$ 和 $\mathcal{O}_M = \mathcal{O}_K[y]$。固定一个像为 $s$ 的 $\sigma$。其余的是满足 $\tau \in H$ 的 $\sigma\tau$。在 $M$ 上有 $v_L = e(L/M)v_M$。所以结论是下面两个元素
$$ a = \sigma(y) - y , \qquad b = \prod_{\tau \in H} (\sigma\tau(x) - x) $$
具有相同的赋值。我们证明在 $\mathcal{O}_L$ 中每个都整除另一个。设 $g(X) = \prod_{\tau \in H}(X - \tau(x))$ 是 $x$ 在 $M$ 上的最小多项式。它的系数在 $\mathcal{O}_M$ 中。我们用 $\sigma g$ 表示对系数施加 $\sigma$ 后得到的多项式。因此有 $\sigma g(X) = \prod_\tau (X - \sigma\tau(x))$，且 $\sigma g(x) = \pm b$。

*$a$ 整除 $b$。* $g(X)$ 的每个系数 $c$ 都是以 $\mathcal{O}_K$ 为系数的 $y$ 的多项式。因此，如同 @lem:lrmg-one-element 的证明所示，$a$ 整除 $\sigma(c) - c$。故 $a$ 整除 $\sigma g(x) - g(x) = \pm b$。

*$b$ 整除 $a$。* 写出 $y = r(x)$，其中 $r \in \mathcal{O}_K[X]$。多项式 $r(X) - y$ 的系数在 $\mathcal{O}_M$ 中，且以 $x$ 为根。把它除以首一多项式 $g(X)$，得到 $r(X) - y = g(X)h(X)$，其中 $h \in \mathcal{O}_M[X]$。现在对系数施加 $\sigma$。$r$ 的系数不变，因此有 $r(X) - \sigma(y) = \sigma g(X) \cdot \sigma h(X)$。当 $X = x$ 时，这正是 $y - \sigma(y) = \pm b \cdot \sigma h(x)$。
:::

在例子 $e(L/M) = 2$ 中，像为 $s \neq 1$ 的元素是 $\sigma_3$ 和 $\sigma_5$。所以 $i_{G/H}(s) = \frac{2 + 4}2 = 3$，断点为 $2$，符合预期。

## 函数

@eq:lrmg-quotient-sum的和是一个平均值，积分能很好地描述它。

::: definition def:lrmg-herbrand (赫尔布拉德函数)
**赫布兰函数**为 $L/K$
$$ \varphi_{L/K}(u) = \int_0^u \frac{dt}{[G_0 : G_t]} \quad (u \geq 0) , \qquad \varphi_{L/K}(u) = u \quad (-1 \leq u \leq 0) . $$ {#eq:lrmg-herbrand}
:::

::: lean def:lrmg-herbrand
:::

对于$-1 < t \leq 0$我们有$G_t = G_0$，因此两部分使用相同的被积函数。该函数连续且严格递增，其斜率仅变得更小。它将$[-1, \infty)$映射到$[-1, \infty)$，因为斜率至少为$\frac1{\lvert G_0 \rvert}$。对于整数$m \geq 0$我们有
$$ \varphi_{L/K}(m) = \frac1{\lvert G_0 \rvert} \bigl( \lvert G_1 \rvert + \lvert G_2 \rvert + \dots + \lvert G_m \rvert \bigr) . $$ {#eq:lrmg-herbrand-sum}
我们用$\psi_{L/K}$表示反函数。不要将$\varphi_{L/K}$与欧拉函数$\varphi(m)$或弗罗贝尼乌斯自同构混淆：后者总是与一个扩张相关联。

::: example ex:lrmg-herbrand-eight ($\mathbb{Q}_2(\zeta_8)$的函数)
$G_1, G_2, G_3, G_4$ 的阶依次为 $4, 2, 2, 1$。所以 $\varphi_{L/K}(1) = 1$、$\varphi_{L/K}(2) = \frac32$、$\varphi_{L/K}(3) = 2$ 和 $\varphi_{L/K}(4) = \frac94$。该函数的斜率为 $1$、$\frac12$ 和 $\frac14$，拐点位于断点 $1$ 和 $3$，如 @fig:lrmg-herbrand 所示。对于 $x^3 - 3$ 在 $\mathbb{Q}_3$ 上的分裂域，$G_0, \dots, G_4$ 的阶依次为 $6, 3, 3, 3, 1$。所以 $\varphi(3) = \frac96 = \frac32$。
:::

::: figure fig:lrmg-herbrand {fig=t5-lrmg-herbrand width=0.95}
$\mathbb{Q}_2(\zeta_8)/\mathbb{Q}_2$ 的赫布兰函数。斜率为 $\frac1{[G_0 : G_u]}$。它在断点 $u = 1$ 和 $u = 3$ 处改变。这两处的值分别是 $1$ 和 $2$。
:::

::: lemma lem:lrmg-herbrand-sum (把函数写成和的形式) {lean="none: the proof is long and is left to a later pass"}
对所有 $u \geq -1$
$$ \varphi_{L/K}(u) + 1 = \frac1{\lvert G_0 \rvert} \sum_{\sigma \in G} \min\bigl( i_G(\sigma), u + 1 \bigr) . $$ {#eq:lrmg-min-sum}
:::

::: proof
两边都是 $u$ 的连续函数。在 $u = 0$ 处，和式数的是满足 $i_G(\sigma) \geq 1$ 的 $\sigma$。这些是 $G_0$ 的元素，所以两边都等于 $1$。如果 $u > -1$ 不是整数，两边在该点都有导数。在右边，每个满足 $i_G(\sigma) > u + 1$ 的 $\sigma$ 贡献 $\frac1{\lvert G_0 \rvert}$，其余项贡献 $0$。所以导数是 $\frac{\lvert G_u \rvert}{\lvert G_0 \rvert}$。这正是左边的导数。
:::

## Herbrand 定理

::: theorem thm:lrmg-herbrand (Herbrand 定理) {lean="none: the proof needs the function of the quotient, which this library has not stated yet"}
设$H$是$G$的正规子群，其不变域为$M$。对任意$u \geq -1$，$G_u$在$G/H$中的像为
$$ G_uH/H = (G/H)_{\varphi_{L/M}(u)} . $$ {#eq:lrmg-herbrand-theorem}
:::

::: proof
元素 $s = 1$ 同时在两边。对于 $s \in G/H$ 且 $s \neq 1$ 的情形，设 $m(s)$ 为 $\sigma$ 中像为 $s$ 的元素所对应的 $i_G(\sigma)$ 的最大值。我们首先证明
$$ i_{G/H}(s) - 1 = \varphi_{L/M}(m(s) - 1) . $$ {#eq:lrmg-largest}
设$\sigma$的像为$s$和$i_G(\sigma) = m = m(s)$。对于$\tau \in H$，我们断言$i_G(\sigma\tau) = \min(i_G(\tau), m)$。若$i_G(\tau) \geq m$，则由@prop:lrmg-lower的第2部分可知$i_G(\sigma\tau) \geq m$，且其值至多为$m$，这是由$m$的选择所保证的。若$i_G(\tau) < m$，则$i_G(\sigma\tau) \geq i_G(\tau)$。更大的值是不可能的，因为$\tau = \sigma^{-1} \cdot \sigma\tau$也会随之增大。这证明了该断言。现在$i_G(\tau) = i_H(\tau)$，且$e(L/M) = \lvert H_0 \rvert$。因此，对于扩张$L/M$，有@prop:lrmg-quotient-function和@lem:lrmg-herbrand-sum。
$$ i_{G/H}(s) = \frac1{\lvert H_0 \rvert} \sum_{\tau \in H} \min(i_H(\tau), m) = \varphi_{L/M}(m - 1) + 1 . $$

其余是一连串等价的陈述。元素$s$位于$G_u$的像中，当且仅当$m(s) \geq u + 1$。由于$\varphi_{L/M}$是严格递增的，这意味着$\varphi_{L/M}(m(s) - 1) \geq \varphi_{L/M}(u)$。由@eq:lrmg-largest可知，这就是$i_{G/H}(s) \geq \varphi_{L/M}(u) + 1$。而这正是$s \in (G/H)_{\varphi_{L/M}(u)}$的定义。
:::

在例题中，$\varphi_{L/M}$是群$H = \{1, \sigma_7\}$的函数，断点为$1$。所以$\varphi_{L/M}(3) = 1 + \frac12(3 - 1) = 2$。这是从$3$到$2$的变化。

::: proposition prop:lrmg-tower (塔) {lean="none: the proof needs Herbrand's theorem, which this library has not stated yet"}
设$H$是$G$的正规子群，其不变域为$M$。则
$$ \varphi_{L/K} = \varphi_{M/K} \circ \varphi_{L/M} , \qquad \psi_{L/K} = \psi_{L/M} \circ \psi_{M/K} . $$ {#eq:lrmg-tower}
:::

::: proof
第一个公式的两边都是连续的，在$0$处的值都为$0$。因此我们比较斜率：对所有$u > -1$，除去一个没有极限点的集合。令$w = \varphi_{L/M}(u)$。右端的斜率为
$$ \frac{\lvert (G/H)_w \rvert}{e(M/K)} \cdot \frac{\lvert H_u \rvert}{e(L/M)} . $$
由赫尔布朗定理得$(G/H)_w \cong G_u/(G_u \cap H) = G_u/H_u$。因此乘积为$\frac{\lvert G_u \rvert}{e(L/K)}$，即左侧的斜率。第二个公式成立，因为$\psi$是反函数。
:::

::: check chk:lrmg-herbrand
1. 计算$\varphi_{L/M}$，其中$L = \mathbb{Q}_2(\zeta_8)$和$M = \mathbb{Q}_2(i)$。像中$G_1$在$\operatorname{Gal}(M/\mathbb{Q}_2)$中对应的数是多少？
2. 设$L/M$为温和扩张，且$e(L/M) = e'$。$\varphi_{L/M}(u)$对于$u \geq 0$是多少？
3. 验证@eq:lrmg-quotient-sum对于$L = \mathbb{Q}_3(\zeta_9)$、$M = \mathbb{Q}_3(\zeta_3)$以及非平凡的$s$。
:::
