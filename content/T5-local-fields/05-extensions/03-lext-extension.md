---
title: 绝对值的延拓
---

现在我们来构造延拓。阿基米德完备域的情形很简单。由@thm:labs-archimedean，该域是$\mathbb{R}$或$\mathbb{C}$，带有通常绝对值的某个幂。唯一的真有限扩张是$\mathbb{R}$上的$\mathbb{C}$，且$\lvert z \rvert = \lvert z\bar z \rvert^{1/2} = \lvert N_{\mathbb{C}/\mathbb{R}}(z) \rvert^{1/2}$。所以公式在那里成立。本节余下部分中，绝对值都是非阿基米德的。

我们需要一个不生成$L$的元素的范数。设$a \in L$在$K$上的最小多项式为$f(x) = x^m + \dots + a_1x + a_0$，且设$n = [L : K]$。作为$K(a)$上的向量空间，$L$是$n/m$个$K(a)$的和。因此，乘以$a$在$L$上的行列式为
$$ N_{L/K}(a) = \bigl( (-1)^ma_0 \bigr)^{n/m} , $$ {#eq:lext-norm-power}
由@prop:fext-norm-multiplicative的第 4 部分。

::: theorem thm:lext-extension (绝对值的延拓)
设$K$完备，且配备非阿基米德绝对值，设$L$是$K$的有限次数$n$的扩张。则
$$ \lvert a \rvert = \lvert N_{L/K}(a) \rvert^{1/n} , \qquad a \in L , $$ {#eq:lext-extension}
是$L$上唯一延拓$K$的绝对值的绝对值。它是非阿基米德的，且$L$完备。赋值环$\mathcal{O}_L$是$\mathcal{O}_K$在$L$中的整闭包。
:::

::: proof
**计划。** 唯一性与完备性由@cor:lext-unique得到。关于存在性，我们证明满足$\lvert a \rvert \leq 1$的元素正是整元素。这些元素构成一个环，由此得到三角不等式。

**整元素。** 设$B$是$\mathcal{O}_K$在$L$中的整闭包。我们断言，对$a \in L$，
$$ a \in B \iff N_{L/K}(a) \in \mathcal{O}_K . $$ {#eq:lext-integral}
设$f(x)$是$a$的极小多项式，其常数项为$a_0$。按@eq:lext-norm-power，$a$的范数属于$\mathcal{O}_K$当且仅当$a_0$。若$a \in B$，则由@lem:intx-minpoly可得$f(x) \in \mathcal{O}_K[x]$，因为赋值环是整闭的。因此$a_0 \in \mathcal{O}_K$。反之，设$a_0 \in \mathcal{O}_K$。多项式$f(x)$是不可约的首一多项式，故由@cor:lhen-ends的第2部分可得$f(x) \in \mathcal{O}_K[x]$。这一步需要完备域。因此$a \in B$。

**绝对值。** 函数 @eq:lext-extension 是乘性的，仅在 $0$ 处取值为 $0$；对 $c \in K$，它给出 $\lvert c^n \rvert^{1/n} = \lvert c \rvert$。设 $a, b \in L$，其中 $\lvert a \rvert \leq \lvert b \rvert$ 且 $b \neq 0$。则 $\lvert a/b \rvert \leq 1$，所以由 @eq:lext-integral 得 $a/b \in B$。集合 $B$ 是一个环，所以 $1 + a/b \in B$，且 $\lvert 1 + a/b \rvert \leq 1$。两边乘以 $\lvert b \rvert$，得到 $\lvert a + b \rvert \leq \lvert b \rvert = \max(\lvert a \rvert, \lvert b \rvert)$。再由 @eq:lext-integral 得 $\mathcal{O}_L = B$。
:::

::: lean thm:lext-extension
:::

绝对值不依赖于我们进行计算的数域 $L$。如果 $a$ 关于 $K$ 的最小多项式是 $x^m + \dots + a_0$，则
$$ \lvert a \rvert = \lvert a_0 \rvert^{1/m} , \qquad v(a) = \tfrac1m v(a_0) . $$ {#eq:lext-from-minpoly}
这也可以从@eq:lext-norm-power得出。因此，绝对值可以扩展到每一个代数扩张，无论是有限还是无限。

::: corollary cor:lext-conjugates (代数闭包)
设$K$是完备的非阿基米德域，设$\bar K$是$K$的一个代数闭包。

1. 在 $\bar K$ 上恰有一个绝对值，它是 $K$ 上绝对值的延拓。
2. 设 $M$ 和 $M'$ 是介于 $K$ 与 $\bar K$ 之间的域，且设 $\sigma \colon M \to M'$ 是在 $K$ 上恒等的同态。则对所有 $x \in M$，有 $\lvert \sigma(x) \rvert = \lvert x \rvert$。特别地，在 $K$ 上共轭的元素有相同的绝对值。
3. 如果 $K$ 的赋值是离散的，且 $v = v_K$ 在 $K$ 上，则 $v(\bar K^\times) = \mathbb{Q}$。
:::

::: proof
1. $\bar K$ 中任意两个元素都在 $K$ 的一个有限扩张中，所以 @eq:lext-from-minpoly 在 $\bar K$ 上定义了一个绝对值。它是唯一的，因为在每个有限扩张上都唯一。
2. 元素$x$和$\sigma(x)$在$K$上的最小多项式相同。
3. 由 @eq:lext-from-minpoly 可知，这些赋值都是有理数。$x^m = \pi$ 的一个根的赋值为 $\frac1m$，因此所有有理数都会出现。
:::

::: lean cor:lext-conjugates
:::

::: example ex:lext-sizes (四种尺寸)
1. 在 $\mathbb{Q}_2$ 上，元素 $6 + \sqrt2$ 的范数是 $34$。所以 $\lvert 6 + \sqrt2 \rvert = \lvert 34 \rvert^{1/2} = 2^{-1/2}$。
2. 设 $\zeta$ 是 $\bar{\mathbb{Q}}_3$ 中的 $3$ 次单位根，并设 $a = \zeta - 1$。则 $a$ 是 $(x + 1)^2 + (x + 1) + 1 = x^2 + 3x + 3$ 的一个根。它在 $\mathbb{Q}_3$ 上不可约，因为其判别式 $-3$ 的赋值是奇数，且它不是平方。所以 $\lvert \zeta - 1 \rvert = 3^{-1/2}$。
3. 设 $a \in \bar{\mathbb{Q}}_2$ 是 $x^2 - x + 8$ 的一个根。这个多项式在 $\mathbb{Q}_2$ 上可约：模 $2$ 时它是 $x(x - 1)$，由 Hensel 引理可知它在 $\mathbb{Z}_2$ 中有两个根。它们的积为 $8$，和为 $1$，所以一个的大小是 $\frac18$，另一个的大小是 $1$。公式 @eq:lext-from-minpoly 不适用于这个多项式。
:::

::: pitfall pit:lext-minimal (首先检查这个多项式是否不可约)
最后一个例子说明了常见的错误。只有多项式在 $K$ 上不可约时，常数项才给出根的大小；对可约多项式，它只给出所有根大小的乘积。@sec:lext-newton-polygon 说明了如何不做因式分解就求出所有根的大小。
:::

::: check chk:lext-extension
1. 计算 $\lvert 2 + i \rvert$ 在 $\mathbb{Q}_5(i)$ 中的值。为何答案不能由 $2 + i$ 在 $\mathbb{Q}$ 上的范数 $5$ 决定？
2. 哪个定理的假设对$\mathbb{Q}(\sqrt2)$和$7$-进绝对值不成立，以及哪一步证明失败了？
3. 设$K$是完备且非阿基米德的，设$a \in \bar K$且$\lvert a \rvert < 1$。证明$a$的最小多项式的所有系数（除首项外）都在$\mathfrak{m}_K$中。
:::
