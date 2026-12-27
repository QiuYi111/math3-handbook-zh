---
title: 等特征
---

若$K$具有特征$p > 0$，则$p = 0$在$\mathcal{O}_K$和$k$中成立。因此$k$也具有特征$p$。若$K$具有特征$0$，则$k$可能具有特征$0$或素数特征$p$。若$K$和$k$具有相同的特征，我们说$K$具有**等特征**；若$K$具有特征$0$而$k$具有特征$p > 0$，则称它具有**混合特征**。

| $K$的特征 | $k$的特征 | 名称 | 例子 |
| --- | --- | --- | --- |
| $0$ | $0$ | 等特征 $0$ | $\mathbb{Q}((t))$ |
| $p$ | $p$ | 等特征 $p$ | $\mathbb{F}_p((t))$ |
| $0$ | $p$ | 混合特征 | $\mathbb{Q}_p$ |

在混合特征下，不存在能表示$k$的域$k_0 \subset \mathcal{O}_K$。域$k_0$会包含$\mathbb{Q}$，但$\frac1p \notin \mathcal{O}_K$。在等特征下，这样的域存在。

::: theorem thm:lcdv-equal-characteristic (等特征) {lean="none: Mathlib has no coefficient fields of complete discrete valuation rings"}
设$K$和$k$具有相同的特征，且$k$是完全域。

1. 环$\mathcal{O}_K$包含一个域$k_0$，通过约化可同构地映射到$k$。
2. 对每一个这样的$k_0$，取逆同构$s: k \to k_0$，并对每个一致化元$\pi$，考虑映射
$$ k[[t]] \to \mathcal{O}_K , \qquad \sum_{i \geq 0} a_it^i \mapsto \sum_{i \geq 0} s(a_i)\pi^i , $$ {#eq:lcdv-equal}
是一个环同构。它推广为一个同构 $k((t)) \cong K$。
3. 若特征为$p > 0$，则只有一个$k_0$，且$s(a) = [a]$。
:::

::: proof
**特征为$p$的域。** 根据@thm:lcdv-teichmuller的第4部分，映射$a \mapsto [a]$保持和与积。因此，其像是一个域$k_0$，如第1部分所述。对于每一个如第1部分所述的域，映射$s$是乘法的，所以$s(a) = [a]$由该定理中的唯一性得出。

**特征为$0$的域。** 每个整数$n \neq 0$在$k$中不是$0$，因此是$\mathcal{O}_K$中的单位，且$\mathbb{Q} \subset \mathcal{O}_K$。在$\mathcal{O}_K$中，一列域的并仍然是$\mathcal{O}_K$中的域。由Zorn引理（@thm:cho-zorn）可知，存在包含$\mathbb{Q}$的极大域$k_0$，位于$\mathcal{O}_K$中。约化在$k_0$上是单射。设$k_1 \subseteq k$为其像，并假设某个$a \in k$不在$k_1$中。我们扩张$k_0$，得到矛盾。

若$a$在$k_1$上是超越的，取$x \in \mathcal{O}_K$属于类$a$。对$k_0$上的每个非零多项式$g$，$g(x)$的类是$\bar g(a) \neq 0$。因此$g(x)$是单位，且域$k_0(x)$包含于$\mathcal{O}_K$。

若$a$在$k_1$上是代数的，设$\bar g$是它在$k_1$上的最小多项式，并设$g$是$k_0$上的首一多项式，其约化为$\bar g$。在特征$0$下，$\bar g$的根$a$是单根。由@prop:lhen-newton可知，存在$g$的根$\xi \in \mathcal{O}_K$属于类$a$。环$k_0[\xi]$是域，因为$g$在$k_0$上不可约，且它包含于$\mathcal{O}_K$。它比$k_0$大，因为$a \notin k_1$。

**同构。** 域$k_0$是$k$的一个代表集，且包含$0$。因此映射@eq:lcdv-equal由@thm:lcmp-expansion可知是双射。它保持加法，因为$s$保持加法，极限也保持加法。由级数的乘积公式（@cor:lcmp-product），
$$ \Bigl( \sum_i s(a_i)\pi^i \Bigr) \Bigl( \sum_j s(b_j)\pi^j \Bigr) = \sum_n \Bigl( \sum_{i + j = n} s(a_i)s(b_j) \Bigr) \pi^n = \sum_n s \Bigl( \sum_{i + j = n} a_ib_j \Bigr) \pi^n , $$
因此它保持乘法。这两个域是这两个环的分式域。
:::

如第1部分所述的域$k_0$称为*系数域*。@fig:lcdv-equal比较了这两种情形。$\mathbb{F}_5((t))$中的各位数字逐位相加，而$\mathbb{Q}_5$中的各位数字有进位。

::: figure fig:lcdv-equal {fig=t5-lcdv-equal width=0.95}
各位数字为$3, 4$和$4, 3$的两个元素之和。左图：在$\mathbb{F}_5((t))$中，各位数字属于一个域，且$(3 + 4t) + (4 + 3t) = 2 + 2t$。右图：在$\mathbb{Q}_5$中，相同的各位数字给出$23 + 19 = 42 = 2 + 3 \cdot 5 + 1 \cdot 5^2$，每一位都有进位。
:::

::: example ex:lcdv-completion-quadratic ($\mathbb{Q}(t)$的一个完备化)
设$K$是$\mathbb{Q}(t)$在不可约多项式$P = t^2 - 2$处的完备化。剩余域为$\mathbb{Q}[t]/(t^2 - 2) = \mathbb{Q}(\sqrt2)$，$t$的类是$2$的一个平方根。元素$t$不是$2$在$K$中的平方根，因为$t^2 = 2 + P$。我们对此加以修正。级数
$$ \Bigl( 1 + \frac P2 \Bigr)^{-1/2} = 1 - \frac P4 + \frac{3P^2}{32} - \cdots $$
收敛，因为它的各项赋值至少为$0, 1, 2, \ldots$。由$t$和该级数所得的乘积$\theta$满足$\theta^2 = (2 + P)(1 + \frac P2)^{-1} = 2$。因此$k_0 = \mathbb{Q}(\theta)$是系数域，且$K = \mathbb{Q}(\theta)((P)) \cong \mathbb{Q}(\sqrt2)((X))$。
:::

::: example ex:lcdv-completion-function-field ($\mathbb{F}_q(t)$的完备化)
设$K$是$\mathbb{F}_q(t)$在次数为$d$的首一不可约多项式$P$处的完备化。剩余域有$q^d$个元素。由定理可知$K \cong \mathbb{F}_{q^d}((X))$，其中$P$对应于$X$。无穷远点的剩余域为$\mathbb{F}_q$，一致化元为$1/t$，因此在那里有$K = \mathbb{F}_q((1/t))$。这证明了@ex:lcmp-better-digits所预期的内容。数字域是$[a]$的集合，且对类$a$中的任意$x$，有$[a] = \lim x^{q^{dn}}$。
:::

在特征$0$下，系数域通常不唯一（@exr:lcdv-other-coefficient-field）。$k$是完全域这一假设对第1部分并非必要。Cohen于1946年证明，每个包含域的完备Noether局部环都包含一个系数域 [@cohen1946]。当特征为$p$的$k$不是完全域时，Teichmüller映射在$k$上没有定义，证明在某组$k$的适当意义下选取它们的提升。此时系数域不唯一。我们不使用这一结果。

::: check chk:lcdv-equal
1. 为何$\mathbb{Q}_p$中不含与$\mathbb{F}_p$同构的域？
2. 设$K$是$\mathbb{F}_2(t)$在$P = t^2 + t + 1$处的完备化。$K$是什么？如何在$K$中计算一个阶为$3$的元素？
3. $\mathbb{Q}(t)$在$t^2 - 2$处的完备化是否同构于$\mathbb{Q}((X))$？
:::
