---
title: 唯一存在
---

方程$2x + 1 = 7$在$\mathbb{R}$中有解，即$x = 3$。它不止于此：它有且仅有一个解。方程$x^2 = 4$也在$\mathbb{R}$中有解，但它有两个解。数学常常需要说“有且仅有一个”，例如当它提到“方程的解”或“最大的元素”时。量词@sec:for-all-there-exists可以表达这种含义。

::: definition def:unique-existence (唯一存在)
设$P(x)$是定义在域$D$上的谓词。陈述$\exists! \, x \, P(x)$，“存在唯一一个$x$使得$P(x)$”，表示
$$ \exists x \, \bigl( P(x) \wedge \forall y \, (P(y) \Rightarrow y = x) \bigr) . $$
当$P$的真值集恰好包含一个对象时，该命题成立。我们称这个命题为$x$的**唯一存在**，且满足$P(x)$。
:::

::: lean def:unique-existence
:::

这个定义包含两个部分。见证者$x$具有性质$P$，且每一个具有性质$P$的$y$都等于$x$。因此，存在一个具有该性质的对象，且没有第二个对象。@fig:quant-unique-point展示了真值集可能出现的三种情况：没有对象、恰好一个对象，以及多个对象。

::: figure fig:quant-unique-point {fig=f1-unique-point width=1}
数轴上的三个谓词及标出的真值集。(a) $x^2 = -1$：没有点，所以$\exists$和$\exists!$不成立。(b) $2x + 1 = 7$：恰好有一个点，所以$\exists!$成立。(c) $x^2 = 4$：有两个点，所以$\exists$成立，而$\exists!$不成立。
:::

## 存在性与唯一性

$\exists! \, x \, P(x)$的证明有两步，最好将它们分开写出。

1. 存在性：找出一个$a$满足$P(a)$。
2. 唯一性：假设$P(b)$和$P(c)$都成立，证明$b = c$。

第二步使用定义的另一种形式：$\exists! \, x \, P(x)$与
$$ \exists x \, P(x) \; \wedge \; \forall b \, \forall c \, \bigl( P(b) \wedge P(c) \Rightarrow b = c \bigr) . $$
第一部分说明至少存在一个具有该性质的对象。第二部分说明，具有该性质的两个对象总是同一个对象，因此至多存在一个。你证明这两种形式在@exr:quant-unique-forms中一致。

::: example ex:quant-unique-linear (有且仅有一个解)
我们证明 $\exists! \, x \in \mathbb{R}, \; 2x + 1 = 7$。

1. 存在性：$x = 3$给出$2 \cdot 3 + 1 = 7$。
2. 唯一性：假设$2b + 1 = 7$和$2c + 1 = 7$。则$2b + 1 = 2c + 1$，所以$2b = 2c$，因此$b = c$。

所以这个方程有且仅有一个实数解。
:::

::: example ex:quant-unique-domain (定义域再次决定)
命题$\exists! \, x \in \mathbb{R}, \; x^2 = 4$为假，因为 2 和$-2$是两个不同的解。命题$\exists! \, x \in \mathbb{N}, \; x^2 = 4$为真。存在性：$2^2 = 4$。唯一性：若$b^2 = 4$和$c^2 = 4$满足$b, c \ge 0$，则$(b - c)(b + c) = b^2 - c^2 = 0$。所以$b = c$或$b + c = 0$；在第二种情况下$b = c = 0$，因为两者均非负。
:::

## 并不正好是1

$\exists! \, x \, P(x)$的否定可由第二种形式及本章规则得出。它表示：不存在满足$P(x)$的$x$，或者存在两个不同的$b \ne c$，分别满足$P(b)$和$P(c)$。它们对应@fig:quant-unique-point中的 (a) 和 (c)。所以要证明一个方程不是恰好有一个解，要么证明它无解，要么找出两个解。

“唯一性而无存在”也是一种常见说法。“至多存在一个$x$满足$P(x)$”是第二种形式的后半部分，省略了前半部分：$\forall b \, \forall c, \; P(b) \wedge P(c) \Rightarrow b = c$。当真值集为空时，该命题成立，如图(a)所示。

::: pitfall pit:quant-uniqueness-one-solution (唯一性不是第二个例子)
要证明唯一性，仅检查另一个猜测不成立是不够的。$x = 4$不是方程$2x + 1 = 7$的解，并不能说明$x = 3.5$或$x = \pi$什么。你必须取两个任意的解$b$和$c$，不假设具体数值，并证明$b = c$。
:::

::: check chk:quant-unique
1. 证明 $\exists! \, x \in \mathbb{R}, \; 5x - 2 = 13$。
2. $\exists! \, x \in \mathbb{Z}, \; x^2 < 1$是否成立？以及$\exists! \, x \in \mathbb{Z}, \; x^2 < 2$呢？
3. 用文字写出$\exists! \, n \in \mathbb{N}, \; P(n)$为假的意思。
:::
