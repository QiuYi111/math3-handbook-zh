---
title: 代数闭包不完整
---

$\mathbb{Q}_p$的绝对值恰好以一种方式扩展到$\bar{\mathbb{Q}}_p$。$\bar{\mathbb{Q}}_p$中的每一个有限扩张都是完备的。它们的并集则不是。

::: proposition prop:lext-not-complete (一个没有极限的级数) {lean="none: the proof needs the roots of unity of order prime to p in finite extensions of the p-adic numbers, which this library has not stated yet"}
对于$n \geq 1$，设$a_n \in \bar{\mathbb{Q}}_p$为阶为$p^{n!} - 1$的单位根。级数$\sum_{n \geq 1} a_np^n$在$\bar{\mathbb{Q}}_p$中没有极限。所以$\bar{\mathbb{Q}}_p$不完备。
:::

::: proof
各项趋于 $0$，因此部分和构成一个柯西序列。假设它们有极限 $\alpha \in \bar{\mathbb{Q}}_p$。令 $E = \mathbb{Q}_p(\alpha)$ 和 $d = [E : \mathbb{Q}_p]$。

**所有 $a_n$ 都在 $E$ 中。** 设 $\sigma$ 是 $\bar{\mathbb{Q}}_p$ 关于 $E$ 的一个自同构。它保持绝对值，因此是连续的，并且
$$ 0 = \sigma(\alpha) - \alpha = \sum_{n \geq 1} \bigl( \sigma(a_n) - a_n \bigr)p^n . $$
假设$\sigma(a_n) \neq a_n$对某个$n$成立，设$m$为最小的一个。数$\sigma(a_m)$和$a_m$是$x^N - 1$的不同根，且满足$N = p^{m!} - 1$，该多项式在模$p$下可分离。因此它们在剩余域中属于不同的类，且$\lvert \sigma(a_m) - a_m \rvert = 1$成立。则含$n = m$的项大小为$p^{-m}$，其余各项均更小。因此该和不等于$0$，矛盾。故每个$\sigma$都固定所有$a_n$。由于$\mathbb{Q}_p$的特征为$0$，可知$a_n \in E$。

**残差域太大了。** 兰兰在$E$的残差域中的$a_n$类的阶是$p^{n!} - 1$，也太大了。因此残差域至少有$p^{n!}$个元素，且对所有$n$都有$n! \leq f(E/\mathbb{Q}_p) \leq d$。这是不可能的。
:::

该证明仅在最后一步使用了快速增长。任何其阶与$p$互素且无上界的单位根序列均适用。

所以我们再次完成。完备化在代数上是闭合的，还是必须继续？下一个定理说明这个过程到这里就结束了。

::: theorem thm:lext-complex (代数闭域的完备化) {lean="none: this library has the statement only in characteristic zero"}
设$M$是一个具有非阿基米德绝对值的代数闭域。则其完备化$\hat M$也是代数闭域。
:::

::: proof
设$g \in \hat M[x]$为首一且不可约的次数为$n \geq 1$的多项式。设$\alpha$是$g(x)$在$\hat M$的一个有限扩张中的根，其绝对值来自@thm:lext-extension。由于$M$在$\hat M$中稠密，存在次数为$n$的首一多项式$g_j \in M[x]$，满足$\lVert g - g_j \rVert \to 0$。每个$g_j(x)$在$M$上可分解为一次因式的乘积。由@lem:lext-continuity知，它有一个根$\beta_j \in M$，其中
$$ \lvert \alpha - \beta_j \rvert \leq \bigl( \lVert g - g_j \rVert \cdot \max(1, \lvert \alpha \rvert)^{n - 1} \bigr)^{1/n} \to 0 . $$
所以$\alpha$是$M$中一个序列的极限。完整的域$\hat M$在$\hat M(\alpha)$中闭合，因此$\alpha \in \hat M$和$n = 1$。
:::

::: definition def:lext-complex (域 $\mathbb{C}_p$)
**p 进复数域**$\mathbb{C}_p$是$\bar{\mathbb{Q}}_p$对其绝对值的完备化。
:::

::: lean def:lext-complex
:::

所以$\mathbb{C}_p$完备且代数闭，$\bar{\mathbb{Q}}_p$在它之中稠密。它与$\bar{\mathbb{Q}}_p$（@prop:lcmp-invariants）具有相同的值群和剩余域。值群是$p^{\mathbb{Q}}$，剩余域是$\bar{\mathbb{F}}_p$。@fig:lext-complex展示了从$\mathbb{Q}$到$\mathbb{C}_p$的三个步骤。

::: figure fig:lext-complex {fig=t5-lext-complex width=0.95}
从$\mathbb{Q}$到$\mathbb{C}_p$。一个完备化会添加极限，并保持值域和剩余域。代数闭包会添加根，使两者都变大。经过第二次完备化后，该域既是完备的，又是代数闭的。
:::

这一步有代价，如表所示。它将四个字段与$\mathbb{R}$和$\mathbb{C}$进行比较。

| 领域 | 完备 | 算术闭合 | 值群 | 剩余域 | 局部紧致 |
|---|---|---|---|---|---|
| $\mathbb{Q}$, $p$-adic | 否 | 否 | $p^{\mathbb{Z}}$ | $\mathbb{F}_p$ | 否 |
| $\mathbb{Q}_p$ | 是 | 否 | $p^{\mathbb{Z}}$ | $\mathbb{F}_p$ | 是 |
| $\bar{\mathbb{Q}}_p$ | 否 | 是 | $p^{\mathbb{Q}}$ | $\bar{\mathbb{F}}_p$ | 否 |
| $\mathbb{C}_p$ | 是 | 是 | $p^{\mathbb{Q}}$ | $\bar{\mathbb{F}}_p$ | 否 |
| $\mathbb{R}$ | 是 | 否 | | | 是 |
| $\mathbb{C}$ | 是 | 是 | | | 是 |

域$\mathbb{C}$相对于$\mathbb{R}$的次数为$2$。但$\mathbb{C}_p$相对于$\mathbb{Q}_p$的次数是无限的，因此它不是局部域。残差域是无限的，所以单位球不紧致（@thm:lcmp-locally-compact）。在$\mathbb{C}_p$中，可以使用幂级数进行分析，第4章以对数开始了这一内容。本卷其余部分主要使用$\mathbb{Q}_p$的有限扩张，每一个这样的扩张都是完备的。

::: check chk:lext-complex
1. 设@prop:lext-not-complete中的$s_m = \sum_{n = 1}^{m} a_np^n$。域$\mathbb{Q}_p(s_m)$是哪个域？它的次数是多少？
2. @thm:lext-complex的证明并不依赖$g(x)$是可分的。这一点在何种特征下很重要？
3. $\mathbb{C}_p$是否为$\mathbb{Q}_p$的可数多个有限扩张的完备化之并？
:::
