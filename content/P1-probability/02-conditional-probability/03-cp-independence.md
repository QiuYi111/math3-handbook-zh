---
title: 独立性
---

再掷一次红骰子和蓝骰子。设$A$为“红骰子点数为偶数”，$S_7$为“点数和为7”。知道$A$会改变$S_7$发生的可能性吗？事件$S_7$有六个结果，$(1, 6), (2, 5), \dots, (6, 1)$，所以$\mathbb{P}(S_7) = 1/6$。其中三个的红骰子点数为偶数：$(2, 5)$、$(4, 3)$和$(6, 1)$。所以$\mathbb{P}(S_7 \mid A) = (3/36)/(18/36) = 1/6$。知道$A$后，$S_7$的概率保持不变。

点数和为8时情况不同。事件$S_8$有五个结果，$(2, 6), (3, 5), (4, 4), (5, 3), (6, 2)$，所以$\mathbb{P}(S_8) = 5/36$。其中三个的红骰子点数为偶数，所以$\mathbb{P}(S_8 \mid A) = (3/36)/(18/36) = 1/6$，这比$5/36$大。红骰子点数为偶数会使点数和为8更可能。

方程$\mathbb{P}(S_7 \mid A) = \mathbb{P}(S_7)$与$\mathbb{P}(S_7 \cap A) = \mathbb{P}(S_7) \, \mathbb{P}(A)$相同。第二种形式在两个事件之间是对称的，即使其中一个事件的概率为$0$，它也成立。我们把它作为定义。

::: definition def:independent-events-general (独立事件)
一个概率空间中的两个事件$A$和$B$是**独立的**当且仅当
$$\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B).$$
:::

::: lean def:independent-events-general
:::

当$\mathbb{P}(B) > 0$时，除以$\mathbb{P}(B)$：事件$A$和$B$独立，当且仅当$\mathbb{P}(A \mid B) = \mathbb{P}(A)$。所以在骰子例子中，$A$和$S_7$独立，而$A$和$S_8$不独立。

::: example ex:cp-independence-examples (独立还是不独立)
1. 从一副牌中抽一张牌。“这张牌是王”和“这张牌是红心”是独立事件：$\mathbb{P}(\text{king of hearts}) = 1/52 = \frac{4}{52} \cdot \frac{13}{52}$。
2. 一个事件$A$，若$\mathbb{P}(A) = 0$或$\mathbb{P}(A) = 1$，则它与任意事件$B$都独立。若$\mathbb{P}(A) = 0$，则$\mathbb{P}(A \cap B) \le \mathbb{P}(A) = 0$。若$\mathbb{P}(A) = 1$，则$\mathbb{P}(A^c \cap B) = 0$，因此$\mathbb{P}(A \cap B) = \mathbb{P}(B) = \mathbb{P}(A) \, \mathbb{P}(B)$。
3. 两个互斥事件$A$和$B$若概率都为正，就绝不独立。这里$\mathbb{P}(A \cap B) = 0$，但$\mathbb{P}(A) \, \mathbb{P}(B) > 0$。如果你知道$A$发生了，那么你就知道$B$没有发生。
:::

第三个例子值得再看一眼，因为字面上容易误导。互斥事件不能同时发生，所以其中一个事件会告诉我们很多关于另一个事件的信息。独立事件可以同时发生，其中一个事件不会告诉我们关于另一个事件的任何信息。

如果$A$不能告诉我们关于$B$的任何信息，那么“$A$没有发生”也应该不能告诉我们关于$B$的任何信息。下一个命题证明了这一点，而且一次就适用于一整族事件。我们首先需要事件族的定义。

## 事件族 {#sec:cp-families}

对于三个事件$A$、$B$、$C$，我们可以要求每一对都独立。但这对大多数用途来说还不够，我们稍后会看到。我们要求每个有限子族都满足乘法法则。

::: definition def:mutually-independent (相互独立的事件)
一个事件族$(A_i)_{i \in I}$称为**相互独立**，当且仅当对任意有限非空索引集$J \subseteq I$有
$$\mathbb{P}\Big(\bigcap_{j \in J} A_j\Big) = \prod_{j \in J} \mathbb{P}(A_j).$$
如果对所有$I$中的$i \ne j$，$A_i$和$A_j$都独立，就称这个事件族**两两独立**。
:::

::: lean def:mutually-independent
:::

对于三个事件，相互独立要求四个等式：三对各一个，再加上$\mathbb{P}(A \cap B \cap C) = \mathbb{P}(A) \, \mathbb{P}(B) \, \mathbb{P}(C)$。这个事件族可以是无限的，比如下一节中抛硬币的情形；但定义仍然只检验有限子族。当我们只说事件独立、没有别的说明时，指的就是相互独立。

::: proposition prop:pairwise-not-mutual (两两独立还不够)
有三个事件，它们两两独立但不相互独立。
:::

::: proof
抛两枚均匀硬币，四个结果$\mathrm{HH}, \mathrm{HT}, \mathrm{TH}, \mathrm{TT}$的概率都是$1/4$。设$A$表示“第一枚硬币出现正面”，$B$表示“第二枚硬币出现正面”，$C$表示“两枚硬币结果相同”。则$A = \{\mathrm{HH}, \mathrm{HT}\}$、$B = \{\mathrm{HH}, \mathrm{TH}\}$和$C = \{\mathrm{HH}, \mathrm{TT}\}$，每个的概率都是$1/2$。其中任意两个事件都只在唯一结果$\mathrm{HH}$上相交，所以
$$\mathbb{P}(A \cap B) = \mathbb{P}(A \cap C) = \mathbb{P}(B \cap C) = \frac{1}{4} = \frac{1}{2} \cdot \frac{1}{2},$$
所以这三对事件都是独立的。但$A \cap B \cap C = \{\mathrm{HH}\}$也成立，所以$\mathbb{P}(A \cap B \cap C) = 1/4$，而$\mathbb{P}(A) \, \mathbb{P}(B) \, \mathbb{P}(C) = 1/8$。
:::

::: lean prop:pairwise-not-mutual
:::

@fig:cp-pairwise-independent展示了四种结果和三个事件。其中一个事件不能告诉我们关于另一个事件的任何信息，但其中两个合起来能确定第三个：如果两枚硬币都出现正面，它们就相同。所以两个事件能完全确定第三个事件，这个事件族不是相互独立的。

::: figure fig:cp-pairwise-independent {fig=p1-pairwise-independent width=1}
三个事件@prop:pairwise-not-mutual对应两枚硬币的四种结果。（a）$A$：第一枚硬币是正面。（b）$B$：第二枚硬币是正面。（c）$C$：两枚硬币结果相同。任意两个事件都恰好共享一个结果，即$\mathrm{HH}$，所以每一对都独立。三个事件也只共同包含$\mathrm{HH}$，且$1/4 \ne 1/8$。
:::

把某些事件换成它们的补事件后，相互独立性仍然成立。我们在@sec:cp-borel-cantelli中用到这一点。

::: proposition prop:cp-independent-complements (独立事件的补集)
设$(A_i)_{i \in I}$是一个相互独立的事件族。对每个$i$，令$E_i$为$A_i$或$A_i^c$。则$(E_i)_{i \in I}$相互独立。
:::

::: proof
每次只替换一个事件就够了。如果替换一个事件的补事件后，事件族仍保持独立，那么经过任意有限次这样的替换后，它仍然独立。定义只考察有限子族。

所以设$k \in I$，且设$J \subseteq I$为有限集。若$k \notin J$，则$J$的等式不变。若$k \in J$，令$C = \bigcap_{j \in J, j \ne k} A_j$，它是$J$中其余事件的交集（当$J = \{k\}$时，$C = \Omega$）。集合$C$是$C \cap A_k$与$C \cap A_k^c$的不相交并集，所以
$$\mathbb{P}(C \cap A_k^c) = \mathbb{P}(C) - \mathbb{P}(C \cap A_k) = \prod_{j \ne k} \mathbb{P}(A_j) - \mathbb{P}(A_k) \prod_{j \ne k} \mathbb{P}(A_j) = \mathbb{P}(A_k^c) \prod_{j \ne k} \mathbb{P}(A_j),$$
其中乘积遍历$j \in J$，并且我们两次用到了原来的事件族的独立性。这是对$J$的乘法法则，其中用$A_k^c$代替了$A_k$。
:::

::: lean prop:cp-independent-complements
:::

::: example ex:cp-reliability (串联与并联)
一台机器有三个部件，每个部件正常工作的概率为$0.9$，且彼此独立。如果机器需要所有三个部件（三个部件串联），它正常工作的概率为$0.9^3 = 0.729$。如果它只需要其中一个部件（三个部件并联），它只会在所有三个部件都失效时失效。由@prop:cp-independent-complements可知，各个部件的失效相互独立，所以机器失效的概率为$0.1^3 = 0.001$，正常工作的概率为$0.999$。
:::

::: pitfall
独立性是概率测度的性质，而不只是集合的性质，你在集合的图中看不出来。互斥事件与独立事件正好相反，而不是独立事件的例子。用具体的数检验乘法法则。对于三个或更多事件，要对每个子族都检验：三对事件满足等式，并不能保证第四个等式成立。
:::

::: check chk:cp-independence
1. 事件$A$和$B$满足$\mathbb{P}(A) = 0.4$、$\mathbb{P}(B) = 0.5$和$\mathbb{P}(A \cup B) = 0.7$。它们独立吗？
2. 证明一个事件$A$独立于自身，当且仅当$\mathbb{P}(A)$是$0$或$1$。
3. 在@prop:pairwise-not-mutual中，数对$A$、$B \cap C$是否独立？
:::
