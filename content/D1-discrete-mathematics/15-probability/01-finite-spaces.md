---
title: 有限概率空间
---

一个随机实验有一组可能的结果，而概率则说明每个结果发生的可能性。在本章中，结果的集合是有限的。此时，概率是一组权重，这些权重相加等于1，任何关于它的提问都转化为有限的求和。

## 结果与事件

我们掷两个骰子，一个红色，一个蓝色。一次实验的结果是一对$(r, b)$，其中$r, b \in \{1, \dots, 6\}$，因此共有36种可能结果，如@fig:sample-space-dice所示。对于公平骰子，每一对的概率都是$1/36$。

::: definition def:finite-probability-space (有限概率空间)
一个**有限概率空间**是一个有限非空集合$\Omega$以及一个函数$p \colon \Omega \to \mathbb{R}$，使得对每个$\omega \in \Omega$都有$p(\omega) \ge 0$，且

$$ \sum_{\omega \in \Omega} p(\omega) = 1 . $$

$\Omega$的元素是结果，$\Omega$是样本空间，$p(\omega)$是结果$\omega$的权重。
:::

::: lean def:finite-probability-space
:::

::: definition def:event (事件)
一个**事件**是子集 $A \subseteq \Omega$。它的概率是其结果的权重之和：

$$ \mathbb{P}(A) = \sum_{\omega \in A} p(\omega) . $$
:::

::: lean def:event
:::

实验的结果落在$A$中时，事件$A$发生。在@fig:sample-space-dice中，“点数和为7”这一事件是包含六个结果的集合$\{(1, 6), (2, 5), \dots, (6, 1)\}$，因此其概率为$6/36 = 1/6$。单个结果$\omega$对应事件$\{\omega\}$，其概率为$\mathbb{P}(\{\omega\}) = p(\omega)$。

事件的语言就是集合的语言。“$A$或$B$”是并集$A \cup B$，“$A$和$B$”是交集$A \cap B$，“非$A$”是补集$A^c = \Omega \setminus A$。两个事件互不相交（也叫互斥），是指$A \cap B = \emptyset$，即它们不能同时发生。

## 均匀概率空间

当所有结果的权重都相等时，权重为$1/\lvert \Omega \rvert$，一个事件的概率就是两个大小之比：

$$ \mathbb{P}(A) = \frac{\lvert A \rvert}{\lvert \Omega \rvert} . $$ {#eq:dp-uniform}

这称为$\Omega$上的均匀概率空间。这里的概率就是一个计数，可以用第1到第5章的工具来计算。

::: example ex:dp-counting (按计数求概率)
1. 抛掷一枚均匀硬币10次。结果是由$\{H, T\}$组成的长度为10的$2^{10}$个词，它们的权重都相同。由@thm:count-subsets可知，其中恰好有5次正面的结果有$\binom{10}{5} = 252$个，所以概率为$252/1024 \approx 0.246$。
2. 从一副52张的牌中发5张手牌。结果有$\binom{52}{5} = 2\,598\,960$种手牌。同花（五张牌同一花色）有$4 \binom{13}{5} = 5148$种取法，所以它的概率约为$0.00198$。
3. 一个俱乐部的8个人随机坐成一排。指定的两个人相邻而坐的概率是$2 \cdot 7! / 8! = 1/4$：把两人看成一个整体，就得到7个整体的$7!$种排法；这两人内部有2种顺序。
:::

::: pitfall pit:dp-not-uniform (结果不等可能的情形)
两个骰子的点数和取11个值$2, \dots, 12$，但这些值不等可能：和为2只来自1种结果，和为7来自6种结果。在把两个计数相除之前，先检查你数的是均匀空间中的结果。这里的均匀空间是@fig:sample-space-dice中的36对结果，而不是这11个和值。
:::

## 概率的规则

有限概率空间的所有概率规则，都来自这样一个事实：两个互不相交集合的并集上的和，等于两个集合各自的和相加。

::: proposition prop:dp-rules (事件的规则)
设$A$和$B$是有限概率空间中的事件。

1. $\mathbb{P}(\emptyset) = 0$，$\mathbb{P}(\Omega) = 1$和$0 \le \mathbb{P}(A) \le 1$。
2. 如果$A$和$B$互不相交，则$\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$。
3. $\mathbb{P}(A^c) = 1 - \mathbb{P}(A)$.
4. 如果 $A \subseteq B$，那么 $\mathbb{P}(A) \le \mathbb{P}(B)$。
5. $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$.
6. 并集上界：$\mathbb{P}(A_1 \cup \dots \cup A_k) \le \mathbb{P}(A_1) + \dots + \mathbb{P}(A_k)$对所有事件$A_1, \dots, A_k$成立。
:::

::: proof
第一部分：空和为0；$\Omega$上的和为1，这是由@def:finite-probability-space得出的；$A \subseteq \Omega$上非负权重的和介于0与$\Omega$上的和之间。第二部分：当$A \cap B = \emptyset$时，$A \cup B$中的每个结果都恰好属于$A$或$B$之一，所以$A \cup B$上的和可拆成$A$上的和与$B$上的和。第三部分是第二部分在$A$和$A^c$上的情形，它们的并集是$\Omega$。第四部分：$B$是$A$与$B \setminus A$的不相交并集，且$\mathbb{P}(B \setminus A) \ge 0$。

第五部分：$A \cup B$是$A$与$B \setminus A$的不相交并集，$B$是$A \cap B$与$B \setminus A$的不相交并集。由第二部分，$\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B \setminus A)$且$\mathbb{P}(B) = \mathbb{P}(A \cap B) + \mathbb{P}(B \setminus A)$。用第一个等式减去第二个等式。第六部分由第五部分对$k$归纳得出，因为$\mathbb{P}(A \cap B) \ge 0$。
:::

::: lean prop:dp-rules
:::

第五部分是@prop:ie-two-sets的概率形式。@thm:inclusion-exclusion中的完整容斥公式对概率同样成立，证明相同。并集上界看似无力，但第7节会说明，它能证明某个对象存在。

::: example ex:dp-complement (补集)
掷一枚骰子四次，至少出现一个6的概率是多少？它的补集是不出现6，在$6^4$个等可能结果中占$5^4$个。所以答案是$1 - (5/6)^4 \approx 0.518$。若直接数至少出现一个6的结果，就需要容斥原理；而补集回避了这一点。
:::

::: check chk:dp-spaces
1. 掷两个骰子。求两个数不同的概率，以及点数和不超过4的概率。
2. 一个样本空间是$\Omega = \{a, b, c\}$，且$p(a) = 1/2$，$p(b) = 1/3$。$p(c)$是多少？$\mathbb{P}(\{a, c\})$是多少？
3. 事件$A$和事件$B$具有$\mathbb{P}(A) = 0.6$和$\mathbb{P}(B) = 0.7$。证明$\mathbb{P}(A \cap B) \ge 0.3$。
:::
