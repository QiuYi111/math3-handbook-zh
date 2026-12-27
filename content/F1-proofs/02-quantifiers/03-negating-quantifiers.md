---
title: 量化陈述的否定
---

老师说：“每个学生都通过了考试。”你知道这句话不成立。你知道了什么？并不是每个学生都没通过。你只知道至少有一个学生没有通过。“每个学生都通过了”的否定是“有一个学生没有通过”。同样地，“有一个学生得了满分”的否定不是“有一个学生没得满分”，而是“没有学生得满分”，也就是“每个学生都得了低于满分的分数”。

所以，量词前面的“非”会把“对所有”变成“存在”，把“存在”变成“对所有”，并且会向内移到谓词上。用符号表示，规则如下。

::: proposition prop:negate-forall (“对所有”的否定)
设$P(x)$是定义域$D$上的谓词。那么$\neg \, \forall x \, P(x)$和$\exists x \, \neg P(x)$具有相同的真值。
:::

::: proof
陈述$\forall x \, P(x)$为假，当且仅当对$D$中至少一个对象$a$，$P(a)$为假。也就是说，当且仅当至少有一个$a$使$\neg P(a)$为真，这正是$\exists x \, \neg P(x)$的含义。
:::

::: lean prop:negate-forall
:::

::: proposition prop:negate-exists (“存在”的否定)
设$P(x)$是定义域$D$上的谓词。那么$\neg \, \exists x \, P(x)$和$\forall x \, \neg P(x)$具有相同的真值。
:::

::: proof
陈述$\exists x \, P(x)$为假，当且仅当$D$中没有对象$a$使$P(a)$为真。也就是说，当且仅当对每个$a$，$P(a)$为假，即对每个$a$，$\neg P(a)$为真。这正是$\forall x \, \neg P(x)$的含义。
:::

在定义域 1、2、3 上，这两个命题就是@prop:de-morgan-logic的德摩根律：
$$ \neg \bigl( P(1) \wedge P(2) \wedge P(3) \bigr) \equiv \neg P(1) \vee \neg P(2) \vee \neg P(3) , $$
把“且”和“或”互换后，也有同样的说法。所以，交换规则就是德摩根律在很长的“且”和很长的“或”上的形式。@fig:quant-negation-swap把它画成符号$\neg$从左向右移动、越过每个量词。每越过一步，量词都会改变。

::: figure fig:quant-negation-swap {fig=f1-negation-swap width=0.9}
交换规则。符号$\neg$一次向右越过一个量词，它越过的每个量词都会改变：$\forall$变成$\exists$，$\exists$变成$\forall$。最后，符号停在谓词前面。
:::

## 用文字表示否定

否定只有在你能读懂时才有用。把“非”尽量向内推，然后用简单的文字说出结果。

::: example ex:quant-negate-words (关于数的陈述的否定)
1. “每个素数都是奇数。”用符号表示：$\forall n, \; n \text{ prime} \Rightarrow n \text{ odd}$。它的否定是$\exists n, \; \neg(n \text{ prime} \Rightarrow n \text{ odd})$。由@ex:stmt-negate-implication可知，蕴含的否定是“假设成立且结论不成立”。所以，这个否定是$\exists n, \; n \text{ prime} \wedge n \text{ even}$：“有一个素数是偶数”。这个否定为真，2就是它的见证。所以，第一个陈述是假的。
2. “存在一个最大的自然数。” 用符号表示为：$\exists m \in \mathbb{N}, \; \forall n \in \mathbb{N}, \; n \le m$。其否定是：$\forall m \in \mathbb{N}, \; \exists n \in \mathbb{N}, \; n > m$“对每个自然数，都存在一个更大的数”。这个否定是正确的：对每个$m$，数$m + 1$都更大。
3. 每一个实数$x > 0$在$\mathbb{Q}$中都有平方根。其否定是“某些实数$x > 0$在$\mathbb{Q}$中没有平方根”。第三章证明了$x = 2$就是一个这样的数。
:::

在第2项中，符号$\neg$越过了两个量词，两个量词都改变了。这就是一般规则：每个量词对应一次交换。末尾的谓词也被否定，其中的每个不等式也随之否定：$n \le m$的否定是$n > m$。

## 条件保持不变

有附加条件时，比如$\forall x > 0, \; P(x)$，交换规则作用于量词和谓词，但不作用于条件。陈述$\forall x > 0, \; P(x)$表示$\forall x, \; x > 0 \Rightarrow P(x)$。它的否定是$\exists x, \; x > 0 \wedge \neg P(x)$，即$\exists x > 0, \; \neg P(x)$。同样地，$\exists x > 0, \; P(x)$的否定是$\forall x > 0, \; \neg P(x)$。

::: pitfall pit:quant-negate-condition (不要否定条件)
“对每个$\varepsilon > 0$，$P(\varepsilon)$”的否定是“对某个$\varepsilon > 0$，不是$P(\varepsilon)$”。它不是“对某个$\varepsilon \le 0$，不是$P(\varepsilon)$”。条件$\varepsilon > 0$告诉你字母的取值范围，否定不会把字母移到新的范围。
:::

::: pitfall pit:quant-not-all (并非全非，也并非全无)
“并非所有答案都正确”是“所有答案都正确”的否定。它表示至少有一个答案是错误的。它并不表示所有答案都是错误的。日常英语会模糊这一点：“闪光的未必是黄金”意思是“并非所有闪光的都是黄金”。在数学中，应在量词前或后正确地写出“不是”。
:::

::: check chk:quant-negation
1. 否定每个陈述，并把“非”尽可能往里推。(a) $\forall x \in \mathbb{R}, \; x^2 > 0$。(b) $\exists n \in \mathbb{N}, \; n^2 = 2n$。(c) $\forall x > 0, \; \exists y > 0, \; y < x$。
2. 哪一条关于第1题的陈述是正确的：原陈述本身，还是它的否定？给出一个例证或反例。
3. 用平常的话否定“班上每个学生都读过至少一本托尔斯泰的书”。
:::
