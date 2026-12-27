---
title: 条件概率
---

掷两个公平的骰子，一个红色，一个蓝色。样本空间是36个有序对$(r, b)$的集合，其中$r, b \in \{1, \dots, 6\}$，每个对的概率为$1/36$。设$A$为事件“红色骰子显示6”。则$\mathbb{P}(A) = 6/36 = 1/6$。

现在一位朋友看了骰子，告诉你一个事实：点数之和至少为10。称这个事件为$B$。它有六个结果：$(4, 6)$、$(5, 5)$、$(6, 4)$、$(5, 6)$、$(6, 5)$和$(6, 6)$。位于$B$之外的结果不再可能，而$B$中的六个结果仍然等可能。其中三个包含红色6。因此，在获得新信息后，出现红色6的概率是$3/6 = 1/2$，是原先的三倍。

@fig:cp-conditioning-zoom显示了发生了什么。我们丢掉了$B$之外的结果，并把$B$内部的概率放大，使它们加总为1。在新图中，$A$的概率是$B$中由$A$覆盖的部分：$\mathbb{P}(A \cap B)/\mathbb{P}(B) = (3/36)/(6/36) = 1/2$。

::: figure fig:cp-conditioning-zoom {fig=p1-conditioning-zoom width=1}
条件化就像放大。(a) 两个骰子的36种结果，事件$B$（点数之和至少为10）涂有阴影，事件$A$（红色骰子为6）用轮廓标出。(b) 只剩下$B$，它的六个结果的概率都是$1/6$。事件$A \cap B$的三个结果的概率是$1/2$。
:::

::: definition def:conditional-probability (条件概率)
设$(\Omega, \mathcal{F}, \mathbb{P})$为一个概率空间，设$B$为一个事件，且$\mathbb{P}(B) > 0$成立。对每个事件$A$，$A$在$B$下的**条件概率**为
$$\mathbb{P}(A \mid B) = \frac{\mathbb{P}(A \cap B)}{\mathbb{P}(B)}.$$
:::

::: lean def:conditional-probability
:::

读$\mathbb{P}(A \mid B)$为「在$B$条件下$A$的概率」。事件$B$是我们已知的信息。该定义并未说明$B$发生在$A$之前；它只说明我们在$B$内部进行计算。

::: example ex:cp-cards (一副牌中的一张牌)
从一副充分洗匀的52张牌中抽一张。设$K$为“这张牌是 K”，设$F$为“这张牌是人头牌”（J、Q 或 K）。人头牌有12张，K 有4张，每个 K 都是人头牌。因此$\mathbb{P}(K \cap F) = 4/52$、$\mathbb{P}(F) = 12/52$和
$$\mathbb{P}(K \mid F) = \frac{4/52}{12/52} = \frac{1}{3}.$$
换个顺序，$\mathbb{P}(F \mid K) = (4/52)/(4/52) = 1$：每个 K 都是人头牌。
:::

定义需要$\mathbb{P}(B) > 0$。当$\mathbb{P}(B) = 0$时，分数是$0/0$，定义什么也没有给出。

::: example ex:cp-zero-condition (概率为零的条件)
选取一个在$[0, 1]$中均匀分布的点$U$，如同第一章所述。事件$B = \{U = 1/2\}$的概率为$0$，因此$\mathbb{P}(U \le 1/4 \mid U = 1/2)$无法由@def:conditional-probability定义。这个问题依然有意义：如果我们知道$U = 1/2$，那么$U \le 1/4$是假的。第八章通过条件分布为这类情形赋予了意义。在本章中，每个条件的概率均为正。
:::

条件概率最重要的事实是，它本身也是一个概率测度。因此，第一章关于$\mathbb{P}$所证明的一切，对$\mathbb{P}(\,\cdot \mid B)$也同样成立。

::: theorem thm:conditional-is-probability (条件化得到一个概率测度)
设事件$B$的概率为$\mathbb{P}(B) > 0$。函数$Q$在$\mathcal{F}$上由$Q(A) = \mathbb{P}(A \mid B)$定义，是$(\Omega, \mathcal{F})$上的一个概率测度，且满足$Q(B) = 1$。
:::

::: proof
我们检验第一章的公理。对每个事件$A$，我们有$\mathbb{P}(A \cap B) \ge 0$，所以$Q(A) \ge 0$。接下来，$Q(\Omega) = \mathbb{P}(\Omega \cap B)/\mathbb{P}(B) = \mathbb{P}(B)/\mathbb{P}(B) = 1$。

对于可数可加性，设$A_1, A_2, \dots$为两两互斥的事件。则事件$A_1 \cap B, A_2 \cap B, \dots$也是两两互斥的，且它们的并集是$\left(\bigcup_i A_i\right) \cap B$。由$\mathbb{P}$的可数可加性，
$$Q\Big(\bigcup_{i=1}^{\infty} A_i\Big) = \frac{\mathbb{P}\big(\bigcup_i (A_i \cap B)\big)}{\mathbb{P}(B)} = \sum_{i=1}^{\infty} \frac{\mathbb{P}(A_i \cap B)}{\mathbb{P}(B)} = \sum_{i=1}^{\infty} Q(A_i).$$
所以$Q$是一个概率测度。最后$Q(B) = \mathbb{P}(B)/\mathbb{P}(B) = 1$。
:::

::: lean thm:conditional-is-probability
:::

第一章的规则在给定$B$时成立。例如$\mathbb{P}(A^c \mid B) = 1 - \mathbb{P}(A \mid B)$，以及$\mathbb{P}(A_1 \cup A_2 \mid B) \le \mathbb{P}(A_1 \mid B) + \mathbb{P}(A_2 \mid B)$。我们也可以进行第二次条件化。如果$C$是一个满足$\mathbb{P}(B \cap C) > 0$的事件，那么对$Q$以$C$为条件得到
$$Q(A \mid C) = \frac{Q(A \cap C)}{Q(C)} = \frac{\mathbb{P}(A \cap C \cap B)/\mathbb{P}(B)}{\mathbb{P}(C \cap B)/\mathbb{P}(B)} = \mathbb{P}(A \mid B \cap C).$$
先学$B$，再学$C$，与一次学完$B \cap C$是一回事。

::: example ex:cp-urn (从罐中抽取两次)
罐中有3个红球和2个蓝球。依次抽取两个球，第一个球不放回。已知第一个球是红球，求第二个球是红球的概率？

将球编号为1到5，其中1、2、3号球是红色的。一个结果是两个不同球组成的有序对，因此共有$5 \cdot 4 = 20$个结果，且每个结果等可能。设$R_1$表示“第一个球是红色”，$R_2$表示“第二个球是红色”。事件$R_1$有$3 \cdot 4 = 12$个结果，事件$R_1 \cap R_2$有$3 \cdot 2 = 6$个结果。所以
$$\mathbb{P}(R_2 \mid R_1) = \frac{6/20}{12/20} = \frac{1}{2}.$$
这与直接观察一致：取出一个红球后，罐中剩下2个红球和2个蓝球，其中一半是红球。在实际应用中，我们常常能从实验描述中得知这类条件概率，并用它来计算其他概率。下一节将这样做。
:::

::: pitfall
$\mathbb{P}(A \mid B)$和$\mathbb{P}(B \mid A)$是不同的数值。在@ex:cp-cards中，$\mathbb{P}(K \mid F) = 1/3$，而$\mathbb{P}(F \mid K) = 1$。在开篇的筛查测试中，已知患病时检测呈阳性的概率为$0.95$，检测呈阳性时患病的概率约为$0.28$。混淆这两者是条件概率中最常见的错误，@sec:cp-puzzles展示了这种混淆在法庭上造成的后果。
:::

::: check chk:cp-conditioning
1. 掷两枚公平的骰子。已知点数之和为8，求两枚骰子点数相同的概率。
2. 一个家庭有两个孩子。用B表示男孩，G表示女孩，年长的孩子写在前面。四种顺序$\mathrm{BB}, \mathrm{BG}, \mathrm{GB}, \mathrm{GG}$的概率都是$1/4$。已知第一个孩子是女孩，求两个孩子都是女孩的概率。
3. 用@thm:conditional-is-probability说明，为什么对每一个事件$A$，都有$\mathbb{P}(A \mid B) \le 1$。
:::
