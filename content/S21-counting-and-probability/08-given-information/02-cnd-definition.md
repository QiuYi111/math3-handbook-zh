---
title: 条件概率的定义
---

规则$\frac{|A \cap B|}{|B|}$需要等可能的结果。将分子和分母同时除以$|\Omega|$：
$$ \frac{|A \cap B|}{|B|} = \frac{|A \cap B| / |\Omega|}{|B| / |\Omega|} = \frac{P(A \cap B)}{P(B)}. $$
右边仅使用概率。因此，在任何模型中都成立，即使结果不等可能。我们将其作为定义。

## 定义

::: definition def:cnd-conditional (条件概率）{lean="none: the school form of ProbabilityTheory.cond, the measure restricted to B and scaled by the inverse of P(B")"}
设$A$和$B$为事件，且$P(B) > 0$成立。事件$A$在$B$发生的条件下的**条件概率**是
$$ P(A \mid B) = \frac{P(A \cap B)}{P(B)}. $$
我们把$P(A \mid B)$读作“在$B$的条件下$A$的概率”。事件$B$是条件。
:::

竖线并非除法。它将我们所关心的事件放在左边，已知的事件放在右边。该定义需要$P(B) > 0$。我们无法得知一个不可能事件已经发生。

当结果等可能时，该定义就回到@sec:cnd-restrict中的计数：$P(A \mid B) = \frac{|A \cap B|}{|B|}$。在频率表中，它是该格子的频数除以条件所在行或列的频数。

::: example ex:cnd-numbers (从三个概率)
对于两个事件，已知$P(A) = 0.5$、$P(B) = 0.4$和$P(A \cap B) = 0.1$。求
$$ P(A \mid B) = \frac{0.1}{0.4} = 0.25, \qquad P(B \mid A) = \frac{0.1}{0.5} = 0.2. $$
消息“$B$发生”使$A$的概率从0.5降到0.25。
:::

::: example ex:cnd-loaded (一个有偏的骰子)
在@ex:eql-loaded中，一颗有偏的骰子出现六点的概率是0.25，出现其他每个点数的概率是0.15。已知点数是偶数。事件“偶数”的概率是$0.15 + 0.15 + 0.25 = 0.55$，所以
$$ P(\text{six} \mid \text{even}) = \frac{P(\text{six})}{P(\text{even})} = \frac{0.25}{0.55} = \frac{5}{11} \approx 0.45. $$
这里不能数结果，因为结果不是等可能的。该定义仍然成立。对于公平的骰子，答案会是$\frac{1}{3}$。
:::

## 条件概率遵循规则

固定一个事件$B$，满足$P(B) > 0$。对于每个事件$A$，我们现在都有一个数$P(A \mid B)$。这些数遵循第7章的规则，只需把$\Omega$换成$B$。

::: theorem thm:cnd-rules (在给定条件下的规则)
设$P(B) > 0$。那么：

1. 对每个事件$A$，都有$0 \le P(A \mid B) \le 1$，并且$P(B \mid B) = 1$；
2. 如果$A_1$和$A_2$互斥，那么$P(A_1 \cup A_2 \mid B) = P(A_1 \mid B) + P(A_2 \mid B)$；
3. $P(A^{c} \mid B) = 1 - P(A \mid B)$.
:::

::: proof
(1) 事件$A \cap B$是$B$的子集，因此$0 \le P(A \cap B) \le P(B)$。除以$P(B)$。另外$P(B \mid B) = \frac{P(B)}{P(B)} = 1$。

(2) 事件$A_1 \cap B$和事件$A_2 \cap B$互斥，且它们的并集是$(A_1 \cup A_2) \cap B$。根据加法法则，
$$ P((A_1 \cup A_2) \cap B) = P(A_1 \cap B) + P(A_2 \cap B). $$
除以$P(B)$。

(3) 事件$A$和事件$A^{c}$互斥，且它们的并集是$\Omega$。由(2)得，$P(A \mid B) + P(A^{c} \mid B) = P(\Omega \mid B) = \frac{P(B)}{P(B)} = 1$。
:::

因此，只要每个概率都有相同的条件，获取消息之后概率的所有规则仍然成立。例如，在@ex:cnd-revision中，参加课程的学生不及格的概率是$1 - 0.9 = 0.1$，而确实有$\frac{8}{80} = 0.1$。

::: example ex:cnd-two-sixes (至少出现一个六，已知点数不同)
掷两颗骰子，已知点数不同。求至少出现一个六点的概率。

条件$B$有$36 - 6 = 30$种结果。事件“没有六点”有$5 \cdot 5 = 25$种结果，其中5种是对子，因此$|\text{no six} \cap B| = 20$。根据在给定$B$条件下的补事件规则，
$$ P(\text{at least one six} \mid B) = 1 - \frac{20}{30} = \frac{1}{3}. $$
在没有消息时，概率是$\frac{11}{36} \approx 0.31$，略小于$\frac{1}{3}$。
:::

## 用文字表述

条件概率的错误大多源于语言上的误解。下列每个说法都指明了一个条件，即竖线后面的事件：

- “在$B$条件下$A$的概率”，“在$B$情况下$A$的概率”；
- “在$B$中同时也属于$A$的比例”；
- “参加了$B$的人中，有多少人参加了$A$？”

在@ex:cnd-revision中，“参加课程的学生中及格的比例”是$P(\text{passed} \mid \text{course}) = 0.9$。“所有学生中既参加课程又及格的比例”是$P(\text{passed} \cap \text{course}) = \frac{72}{200} = 0.36$。前者的整体是参加课程的80名学生。后者的整体是全部200名学生。

::: pitfall pit:cnd-and-given (“给定”不是“且”)
$P(A \mid B)$和$P(A \cap B)$是不同的数。前者除以$P(B)$，因此不小于后者：$P(A \cap B) = P(B) \cdot P(A \mid B) \le P(A \mid B)$。在计算之前，先问：整体是什么？如果整体是$B$这一组，概率就是条件概率。如果整体是所有人，那就是交集的概率。
:::

::: check chk:cnd-definition
1. 对于两个事件，$P(A) = 0.6$，$P(B) = 0.5$和$P(A \cap B) = 0.2$。求$P(A \mid B)$和$P(B \mid A)$。
2. 使用@ex:cnd-revision求$P(\text{failed} \mid \text{no course})$和$P(\text{no course} \mid \text{failed})$。
3. 一个转盘显示1的概率为0.5，显示2的概率为0.2，显示3的概率为0.2，显示4的概率为0.1。求$P(1 \mid \text{odd})$。
4. 当$P(B) = 0$时，为什么$P(A \mid B)$没有意义？
:::
