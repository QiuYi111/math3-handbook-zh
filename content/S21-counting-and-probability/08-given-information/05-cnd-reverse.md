---
title: 反过来考虑条件
---

假设一份报告说：大多数车祸发生在离家近的地方。这是说离家近的路最危险吗？完全不是。大多数驾驶都发生在离家近的地方，所以大多数事故也发生在那儿。新闻报道给出的是$P(\text{close to home} \mid \text{accident})$。司机想知道某条路的危险程度，需要知道$P(\text{accident} \mid \text{close to home})$。这是两个不同的数。本节说明它们能相差多远，以及如何从其中一个求出另一个。

## 两个不同的问题

我们已经遇到过几组这样的配对了：

- 对于两个骰子，$P(\text{double} \mid \text{sum } 8) = \frac{1}{5}$，但$P(\text{sum } 8 \mid \text{double}) = \frac{1}{6}$，因为6个同点对中只有1个的和是8。
- 对于一张牌，$P(\text{king} \mid \text{face card}) = \frac{1}{3}$，但$P(\text{face card} \mid \text{king}) = 1$。
- 在@ex:cnd-revision，$P(\text{passed} \mid \text{course}) = 0.9$，但$P(\text{course} \mid \text{passed}) = \frac{72}{120} = 0.6$。

两个条件概率的分子相同，都是$P(A \cap B)$。分母不同：$P(A \mid B)$的分母是$P(B)$，$P(B \mid A)$的分母是$P(A)$。@fig:cnd-reverse说明了原因。交集可以是一个小事件的大部分，也可以是一个大事件的一小部分。

::: figure fig:cnd-reverse {fig=s21-cnd-reverse width=0.6}
一个小事件$A$和一个大事件$B$。大多数$A$位于$B$中，所以$P(B \mid A)$很大。相同的交集只是$B$的一小部分，所以$P(A \mid B)$很小。
:::

::: theorem thm:cnd-swap (反过来用条件)
设 $P(A) > 0$ 和 $P(B) > 0$。则
$$ P(A \mid B) \cdot P(B) = P(B \mid A) \cdot P(A). $$
所以，当且仅当$P(A \mid B) = P(B \mid A)$时，才有$P(A) = P(B)$或$P(A \cap B) = 0$。
:::

::: proof
由乘法法则可知，两边都等于 $P(A \cap B)$。现在假设 $P(A \mid B) = P(B \mid A) = c$。若 $c > 0$，则方程 $c \cdot P(B) = c \cdot P(A)$给出 $P(B) = P(A)$。若 $c = 0$，则 $P(A \cap B) = c \cdot P(B) = 0$。反之，若 $P(A) = P(B)$，两个商 $\frac{P(A \cap B)}{P(B)}$ 和 $\frac{P(A \cap B)}{P(A)}$ 相等，若 $P(A \cap B) = 0$，两者均为 0。
:::

该定理由第一个条件概率推出第二个条件概率：
$$ P(B \mid A) = \frac{P(A \mid B) \cdot P(B)}{P(A)}. $$
我们还需要两个概率 $P(A)$ 和 $P(B)$。没有它们，这个过程就无法进行。

::: example ex:cnd-which-bag (哪个袋子？)
在@ex:cnd-two-bags中，取出了一个红色筹码。它来自袋子1的概率是多少？

我们知道 $P(\text{red} \mid \text{bag } 1) = \frac{3}{4}$，$P(\text{bag } 1) = \frac{1}{3}$，以及由全概率定律得到 $P(\text{red}) = \frac{17}{36}$。所以
$$ P(\text{bag } 1 \mid \text{red}) = \frac{\frac{3}{4} \cdot \frac{1}{3}}{\frac{17}{36}} = \frac{\frac{1}{4}}{\frac{17}{36}} = \frac{9}{17} \approx 0.53. $$
选中袋子1的概率只有$\frac{1}{3}$，但若出现红色筹码，概率会提高到$\frac{9}{17}$，因为袋子1中有更多的红色筹码。
:::

同样的步骤也能回答关于螺栓的问题：如果一个螺栓是次品，它来自机器3的概率是多少？经过机器3的路径概率为0.010，占最终“次品”结果的0.029，因此答案是$\frac{0.010}{0.029} \approx 0.34$。机器3只生产20%的螺栓，但约有34%的次品来自该机器。

这些问题从结果回溯到其原因：从一个红色筹码回溯到袋子，从一个次品螺栓回溯到机器。第十章将这些步骤写成一个公式，即贝叶斯法则，并用它处理最重要的情况：医学检测。

::: pitfall pit:cnd-prosecutor (稀有血型)
现场发现的血液属于一种只有千分之一的人拥有的血型。一名男子具有这种血型。一位律师说：“无罪男子具有这种血型的概率是$\frac{1}{1000}$，因此这名男子是无辜的概率是$\frac{1}{1000}$。” 第一个数字是$P(\text{this type} \mid \text{innocent})$。第二个说法涉及$P(\text{innocent} \mid \text{this type})$。在一个有20万人的城市中，大约有200人具有这种血型，其中最多只有一个人留下该血液。因此，血型本身并不能作为有力证据。
:::

::: check chk:cnd-reverse
1. 在一个班级里，30名学生中有12人踢足球，其中8人是男孩。这个班级共有15名男孩。求$P(\text{boy} \mid \text{football})$和$P(\text{football} \mid \text{boy})$。
2. $P(A) = 0.2$，$P(B) = 0.5$和 $P(A \mid B) = 0.3$。求 $P(B \mid A)$。
3. 在@ex:cnd-bolts中，求一个次品螺栓来自机器1的概率。
4. 用文字解释为什么 $P(\text{has four legs} \mid \text{is a dog})$ 和 $P(\text{is a dog} \mid \text{has four legs})$ 相差很远。
:::
