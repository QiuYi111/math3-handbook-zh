---
title: 对所有……，存在……
---

当把字母代入具体数值时，谓词就变成一个命题。还有两种方法可以在不代入具体值的情况下将其变为命题。考虑关于从1到24的所有整数的谓词“$x$是质数”（其中@fig:quant-truth-set为变量）。句子“这些数中的每一个都是质数”是一个命题，但它为假：1不是质数。句子“这些数中至少有一个是质数”也是一个命题，它是真的：2是质数。这两个句子都对整个定义域进行整体描述。

::: definition def:universal-quantifier (全称量词)
设$P(x)$是定义域$D$上的谓词。陈述$\forall x \, P(x)$读作“对所有$x$，$P(x)$”；当$P(a)$对$D$中的每个对象$a$都为真时，它是真的，否则就是假的。符号$\forall$是**全称量词**。
:::

::: lean def:universal-quantifier
:::

::: definition def:existential-quantifier (存在量词)
设$P(x)$是定义域$D$上的谓词。陈述$\exists x \, P(x)$读作“存在$x$使得$P(x)$”；当$P(a)$对$D$中至少一个对象$a$为真时，它是真的，否则就是假的。符号$\exists$是**存在量词**。
:::

符号$\forall$是倒过来的A，表示“所有”。符号$\exists$是反过来写的E，表示“存在”。用真值集来说：$\forall x \, P(x)$表示真值集是整个定义域，$\exists x \, P(x)$表示真值集不是空的。

当上下文没有说明定义域时，我们会在字母后写出它：$\forall x \in \mathbb{R}, \; x^2 \ge 0$和$\exists n \in \mathbb{N}, \; n^2 = 49$。读$x \in \mathbb{R}$为“$x$在$\mathbb{R}$中”。英语中每个量词有许多对应词汇，下表列出了一些。

| 符号 | 说明 |
| --- | --- |
| $\forall x \, P(x)$ | 对所有 $x$，$P(x)$；对每一个 $x$；对每一个 $x$；对任何 $x$；$P(x)$对所有 $x$；每一个 $x$都有 $P$ |
| $\exists x \, P(x)$ | 存在 $x$ 满足 $P(x)$；存在一个 $x$，使得 $P(x)$；对某些 $x$；至少有一个 $x$ 具有 $P$ |

::: example ex:quant-number-statements (关于数的量化陈述)
1. $\forall x \in \mathbb{R}, \; x^2 \ge 0$. 正确：实数的平方永远不为负数。
2. $\exists x \in \mathbb{R}, \; 2x = 1$. 正确：取 $x = \tfrac12$.
3. $\exists x \in \mathbb{Z}, \; 2x = 1$. 错误：对每个整数$x$，$2x$都是偶数。
4. $\forall n \in \mathbb{N}, \; n^2 \ge n$. 正确：当$n = 0$时，两边都是0；当$n \ge 1$时，我们得到$n^2 = n \cdot n \ge n \cdot 1 = n$。
5. $\forall x \in \mathbb{R}, \; x^2 \ge x$. 错误：当$x = \tfrac12$时，我们得到$x^2 = \tfrac14$，且$\tfrac14 < \tfrac12$。
:::

第4项和第5项在两个定义域上是同一个句子，但真值不同。定义域是陈述的一部分。

## 很长的“且”和很长的“或”

在小的定义域上，量词就是第1章中的连接词。设定义域为 1、2、3。那么
$$ \forall x \, P(x) \equiv P(1) \wedge P(2) \wedge P(3), \qquad \exists x \, P(x) \equiv P(1) \vee P(2) \vee P(3) . $$
“对所有$x$”表示：对1成立，且对2成立，且对3成立。“存在一个$x$”表示：1成立，或2成立，或3成立。在像$\mathbb{N}$这样的无限定义域上，我们无法把“且”全部写出来，因为它永远写不完。量词正是让我们仍能这样表达的工具。

## 约束变量

在陈述$\forall x \in \mathbb{R}, \; x^2 \ge 0$中，字母$x$并不代表一个数。你不能问“$x$是多少？”，就像你不能问在$\sum_{i=1}^{3} i = 6$中字母$i$代表哪个数一样。我们说量词约束了这个字母，称$x$为**约束变量**。你可以给它改名：$\forall t \in \mathbb{R}, \; t^2 \ge 0$是同一个陈述。

一个未被任何量词约束的字母，会使句子仍然开放。在“$\exists y \in \mathbb{Z}, \; x = 2y$”中，字母$y$被约束，而字母$x$未被约束。因此，这个句子是关于$x$的谓词，它表示“$x$是偶数”。它在$\mathbb{Z}$上的真值集是偶数集。

## 带条件的量词

一个陈述往往只涉及论域的一部分。“每个大于 2 的质数都是奇数”谈的是整数，但只谈大于 2 的质数。用符号表示时，我们把这一条件放进一个蕴含式中：
$$ \forall n \in \mathbb{Z}, \; \bigl( n \text{ is prime} \wedge n > 2 \bigr) \Rightarrow n \text{ is odd} . $$
对于不满足条件的数$n$，假设为假，所以这个蕴含为真；这些$n$不会造成问题。“存在”要用“且”来代替“蕴含”。“有一个素数是偶数”是
$$ \exists n \in \mathbb{Z}, \; n \text{ is prime} \wedge n \text{ is even} . $$
我们常将这类陈述简化。我们用$\forall x > 0, \; P(x)$表示$\forall x, \; x > 0 \Rightarrow P(x)$，用$\exists x > 0, \; P(x)$表示$\exists x, \; x > 0 \wedge P(x)$。

::: pitfall pit:quant-wrong-connective (条件搭配了错误的连接词)
“某个素数是偶数”不是$\exists n, \; n \text{ is prime} \Rightarrow n \text{ is even}$。这个命题成立是一个愚蠢的原因：取$n = 9$，则“9是素数”为假，因此该蕴含为真。同样地，“每个素数都是奇数”也不是$\forall n, \; n \text{ is prime} \wedge n \text{ is odd}$，它说每个整数既是素数又是奇数。使用“蕴含”搭配$\forall$，使用“和”搭配$\exists$。
:::

## 怎样证明一个量化陈述

这些定义告诉你，证明每种陈述时都需要做些什么。

1. 要证明$\exists x \, P(x)$，就在定义域中找出一个对象$a$，并说明$P(a)$成立。我们称$a$为见证。对于$\exists n \in \mathbb{N}, \; n^2 = 49$，见证是7。
2. 要在一个无限域上证明$\forall x \, P(x)$，无法逐个检验对象。你取该域中的一个任意对象$a$，即假设这个对象仅满足它属于该域这一条件。然后你用对每个这样的$a$都成立的理由来证明$P(a)$。@ex:quant-number-statements的第4项就是这种证明。
3. 要说明$\forall x \, P(x)$是错的，只需给出一个对象$a$，使$P(a)$为假。这样的$a$叫作反例，就像中学代数里那样。@ex:quant-number-statements的第5项用了反例$\tfrac12$。
4. 要说明$\exists x \, P(x)$是错的，你必须说明对每一个$a$，$P(a)$都为假。这是一个包含“对所有”的陈述，@sec:negating-quantifiers解释了其中的原因。

无论举出多少例子，都不能在无限定义域上证明一个“对所有”的陈述。多项式$n^2 + n + 41$在$n = 0, 1, 2, \dots, 39$时给出素数，但在$n = 40$时就不是了，第3章讲述了这个故事。

::: check chk:quant-for-all-exists
1. 判断每个陈述的真假。(a) $\forall n \in \mathbb{N}, \; n + 1 > n$。(b) $\exists x \in \mathbb{Z}, \; x^2 = 2$。(c) $\forall x \in \mathbb{R}, \; x^3 \ge x$。(d) $\exists x \in \mathbb{Q}, \; 3x = 2$。
2. 在定义域 1、2、3、4 上，把$\exists x, \; x^2 = x + 2$写成四个陈述的“或”，并判断它是否为真。
3. 用符号写出“每个奇数的平方都是奇数”，并在条件处使用正确的连接词。
4. 在$\forall y \in \mathbb{R}, \; x + y > y$中，哪些字母被约束，哪些没有被约束？当$x$取哪些值时，这个句子为真？
:::
