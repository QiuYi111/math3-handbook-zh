---
title: 答案与解法
---

## 自我检测

::: answer chk:idp-definition
1. “偶数”是$\{2, 4, 6\}$，“至少为5”是$\{5, 6\}$。交集$\{6\}$的概率是$\frac{1}{6} = \frac{1}{2} \cdot \frac{1}{3}$。它们是独立的。
2. “国王”与“黑牌”：$\frac{2}{52} = \frac{1}{26} = \frac{1}{13} \cdot \frac{1}{2}$，相互独立。“国王”与“面牌”：每个国王都是面牌，因此交集的概率为$\frac{4}{52} = \frac{1}{13}$，但$\frac{1}{13} \cdot \frac{12}{52} = \frac{3}{169}$。它们是相互依赖的。
3. $P(A \cap B) = 0.18$，$P(A \cup B) = 0.3 + 0.6 - 0.18 = 0.72$，和$P(A \cap B^{c}) = 0.3 \cdot 0.4 = 0.12$。
4. $P(\text{both}) = \frac{2}{25} = 0.08$，但$\frac{10}{25} \cdot \frac{10}{25} = 0.16$。它们是相关的。
:::

::: answer chk:idp-disjoint
1. 互斥：$0.3 + 0.4 = 0.7$。独立：$0.3 + 0.4 - 0.12 = 0.58$。
2. 不。它们互斥，各自的概率为$\frac{1}{4}$，所以$P(\text{heart} \cap \text{spade}) = 0$，但乘积是$\frac{1}{16}$。
3. 不。如果它们是独立的，$P(A \cap B) = 0.42 > 0$，因此可以同时发生。另外，如果它们是互斥的，$P(A \cup B)$将等于$0.6 + 0.7 = 1.3 > 1$。
:::

::: answer chk:idp-repeat
1. $1 - \left(\frac{1}{2}\right)^6 = \frac{63}{64}$.
2. 全部为偶数：$\left(\frac{1}{2}\right)^3 = \frac{1}{8}$。恰好一个六点：三条路径，每条的概率为$\frac{1}{6} \cdot \left(\frac{5}{6}\right)^2$，所以$3 \cdot \frac{25}{216} = \frac{75}{216} = \frac{25}{72}$。
3. @ex:idp-pairwise展示了三个事件，它们两两独立，但不相互独立。
:::

::: answer chk:idp-systems
1. $0.95^4 \approx 0.815$.
2. $1 - 0.3 \cdot 0.4 = 0.88$.
3. 我们需要$0.5^n \le 0.01$。由于$0.5^6 = \frac{1}{64} \approx 0.016$和$0.5^7 = \frac{1}{128} \approx 0.0078$，我们需要7份。
:::

## 练习

::: solution exr:idp-test-die
(a) “偶数”$\cap$“质数”$= \{2\}$，概率为$\frac{1}{6}$，但$\frac{1}{2} \cdot \frac{1}{2} = \frac{1}{4}$：不独立。(b) $\{1, 3, 5\} \cap \{3, 4, 5, 6\} = \{3, 5\}$，概率为$\frac{1}{3} = \frac{1}{2} \cdot \frac{2}{3}$：独立。(c) $\{3, 6\} \cap \{1, 2, 3, 4\} = \{3\}$，概率为$\frac{1}{6}$，但$\frac{1}{3} \cdot \frac{2}{3} = \frac{2}{9}$：不独立。
:::

::: solution exr:idp-cards
(a) $\frac{1}{52} = \frac{1}{13} \cdot \frac{1}{4}$：独立。(b) 红桃中有3张人头牌：$\frac{3}{52} = \frac{12}{52} \cdot \frac{1}{4}$，独立。(c) 黑桃都是黑色的，所以$P(\text{spade} \cap \text{black}) = \frac{1}{4}$，但$\frac{1}{4} \cdot \frac{1}{2} = \frac{1}{8}$：不独立。
:::

::: solution exr:idp-numbers
$P(A \cap B) = 0.2$，$P(A \cup B) = 0.4 + 0.5 - 0.2 = 0.7$，由@thm:idp-complement得$P(A^{c} \cap B) = 0.6 \cdot 0.5 = 0.3$，由@thm:idp-news得$P(A \mid B) = P(A) = 0.4$。
:::

::: solution exr:idp-check-table
各组人数为：都参加 12 人，只参加乐器 28 人，只参加体育 18 人，都不参加 42 人。于是$P(\text{both}) = 0.12 = 0.4 \cdot 0.3$，所以这两个事件独立。另外$P(\text{sport} \mid \text{instrument}) = \frac{12}{40} = 0.3$和$P(\text{sport} \mid \text{no instrument}) = \frac{18}{60} = 0.3$。它们都等于$P(\text{sport})$，正如@thm:idp-news所述。
:::

::: solution exr:idp-three-coins
(a) $\left(\frac{1}{2}\right)^3 = \frac{1}{8}$。(b) $1 - \frac{1}{8} = \frac{7}{8}$。(c) HHT、HTH 和 THH 这三个结果，每个的概率都是$\frac{1}{8}$，所以答案是$\frac{3}{8}$。
:::

::: solution exr:idp-exclusive-or
(a) $0.4 + 0.3 = 0.7$。(b) $0.4 + 0.3 - 0.12 = 0.58$。前者更大。概率为正的独立事件会重叠，重叠部分只算一次，不算两次。
:::

::: solution exr:idp-series
$0.98^{20} \approx 0.668$，因此这条弦大约每三次就会断裂。使用更好的灯泡时，$0.999^{20} \approx 0.980$。
:::

::: solution exr:idp-de-mere
(a) 我们需要$\left(\frac{5}{6}\right)^n < \frac{1}{2}$。由于$\left(\frac{5}{6}\right)^3 \approx 0.579$和$\left(\frac{5}{6}\right)^4 \approx 0.482$，答案是4。(b) 我们需要$\left(\frac{35}{36}\right)^n < \frac{1}{2}$。由于$\left(\frac{35}{36}\right)^{24} \approx 0.509$和$\left(\frac{35}{36}\right)^{25} \approx 0.494$，答案是25。
:::

::: solution exr:idp-complement-proof
$P(A^{c} \cap B^{c}) = 1 - P(A \cup B) = 1 - P(A) - P(B) + P(A) P(B) = (1 - P(A))(1 - P(B)) = P(A^{c}) \cdot P(B^{c})$.
:::

::: solution exr:idp-pairwise
每个事件的概率都是$\frac{2}{4} = \frac{1}{2}$。每两个事件只交于$\{1\}$，所以每对的概率为$P = \frac{1}{4} = \frac{1}{2} \cdot \frac{1}{2}$。但$A \cap B \cap C = \{1\}$的概率是$\frac{1}{4}$，不是$\frac{1}{8}$。所以这三个事件不是相互独立的。
:::

::: solution exr:idp-trivial
因为$A \cap A = A$，该测试显示为$P(A) = P(A)^2$，即$P(A)(1 - P(A)) = 0$。这恰好在$P(A) = 0$或$P(A) = 1$时成立。
:::

::: solution exr:idp-exam
每个答案出错的概率是$\frac{3}{4}$。(a) $\left(\frac{3}{4}\right)^{10} \approx 0.056$。(b) $\left(\frac{1}{4}\right)^{10} = \frac{1}{1\,048\,576} \approx 0.000\,000\,95$。(c) $1 - 0.056 = 0.944$，依据@thm:idp-at-least-one。
:::

::: solution exr:idp-parallel
使用$n$个传感器，全部失效的概率为$0.2^n$。我们需要$0.2^n \le 0.001$。由于$0.2^4 = 0.0016$和$0.2^5 = 0.00032$，我们需要5个传感器。
:::

::: solution exr:idp-dice-sum
设$N_s$为和为$s$的结果数，$A$表示红骰子掷出6，$P(A) = \frac{1}{6}$是它的概率。若$s \le 6$，则$A$与“和为$s$”不能同时发生，且$P(\text{sum } s) > 0$，所以按@thm:idp-disjoint，它们不独立。若$7 \le s \le 12$，交集只有一个结果$(6, s - 6)$，所以独立意味着$\frac{1}{36} = \frac{1}{6} \cdot \frac{N_s}{36}$，即$N_s = 6$。只有$s = 7$有6个结果。所以唯一的和是7。
:::

::: hint exr:idp-system
求每个模块的初始概率：两部分串联，或两部分并联。
:::

::: solution exr:idp-system
系统1：每条链正常工作的概率为$0.9^2 = 0.81$，所以系统正常工作的概率为$1 - 0.19^2 = 1 - 0.0361 = 0.9639$。系统2：每对部件正常工作的概率为$1 - 0.1^2 = 0.99$，所以系统正常工作的概率为$0.99^2 = 0.9801$。系统2更可靠：它在单个部件层面有备用件。
:::

::: hint exr:idp-first-six
设$a$为答案。如果两位玩家在第一轮都没有掷出六点，游戏将重新开始，且由安娜先掷。
:::

::: solution exr:idp-first-six
兰兰第一次掷就获胜的概率是$\frac{1}{6}$。第一轮两人都没掷出六点的概率是$\frac{5}{6} \cdot \frac{5}{6} = \frac{25}{36}$，之后由独立性，局面和开始时一样。所以
$$ a = \frac{1}{6} + \frac{25}{36} a, \quad \text{so} \quad \frac{11}{36} a = \frac{6}{36}, \quad a = \frac{6}{11} \approx 0.545. $$
兰兰有优势，因为她先掷。
:::

::: hint exr:idp-best-of-five
按比赛场数来整理A队的获胜情况。比赛的最后一场总是A队获胜。
:::

::: solution exr:idp-best-of-five
设$p = 0.6$，$q = 0.4$。3场结束：A连胜3场，$p^3 = 0.216$。4场结束：A在前三场中赢两场，再赢第四场，有3条路径，所以$3 p^3 q = 0.2592$。5场结束：A在前四场中赢两场，再赢第五场。在四场中选两场获胜有6种方式，所以$6 p^3 q^2 = 0.20736$。总计$0.216 + 0.2592 + 0.20736 = 0.68256$。这场对决比一场定胜负更有利于实力更强的队。
:::

::: hint exr:idp-mutual-n
对(a)，取事件组中包含$A_1^{c}$的一组，用$B$表示组中其余事件的交集。然后用$P(A_1^{c} \cap B) = P(B) - P(A_1 \cap B)$。对(b)，每次替换一个事件，重复(a)。
:::

::: solution exr:idp-mutual-n
(a) 不含$A_1^{c}$的事件组已经满足乘积法则。取含$A_1^{c}, A_{i_1}, \ldots, A_{i_k}$的事件组，其中$k \ge 1$，令$B = A_{i_1} \cap \cdots \cap A_{i_k}$。由相互独立性，$P(B) = P(A_{i_1}) \cdots P(A_{i_k})$且$P(A_1 \cap B) = P(A_1) P(B)$。所以
$$ P(A_1^{c} \cap B) = P(B) - P(A_1) P(B) = P(A_1^{c}) \cdot P(A_{i_1}) \cdots P(A_{i_k}). $$
(b) 事件的顺序无关紧要，所以由(a)，可以把任何一个事件换成它的对立事件。每次换一个。(c) 没有事件发生，恰好就是所有对立事件都发生。由(b)，其概率为$(1 - P(A_1)) \cdots (1 - P(A_n))$。再取对立事件。
:::
