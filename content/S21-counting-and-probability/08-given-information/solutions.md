---
title: 答案与解法
---

## 自我检测

::: answer chk:cnd-restrict
1. 新的样本空间是 $\{3, 4, 5, 6\}$，4 和 6 是偶数：$\frac{2}{4} = \frac{1}{2}$。
2. 这条消息留下 HH、HT 和 TH，因此概率是$\frac{1}{3}$。
3. 在120名及格的学生中，有72人完成了该课程：$\frac{72}{120} = 0.6$。
4. 蓝色骰子必须显示 4、5 或 6：$\frac{3}{6} = \frac{1}{2}$。
:::

::: answer chk:cnd-definition
1. $P(A \mid B) = \frac{0.2}{0.5} = 0.4$ 和 $P(B \mid A) = \frac{0.2}{0.6} = \frac{1}{3}$。
2. $P(\text{failed} \mid \text{no course}) = \frac{72}{120} = 0.6$ 和 $P(\text{no course} \mid \text{failed}) = \frac{72}{80} = 0.9$。
3. $P(\text{odd}) = 0.5 + 0.2 = 0.7$，所以 $P(1 \mid \text{odd}) = \frac{0.5}{0.7} = \frac{5}{7}$。
4. 定义中要除以$P(B)$，而我们不能除以 0。此外，我们也无法得知概率为 0 的事件已经发生。
:::

::: answer chk:cnd-product
1. $\frac{26}{52} \cdot \frac{25}{51} = \frac{25}{102} \approx 0.25$.
2. $P(\mathrm{RR}) + P(\mathrm{BB}) = \frac{20}{56} + \frac{6}{56} = \frac{13}{28}$.
3. $\frac{8}{10} \cdot \frac{7}{9} \cdot \frac{6}{8} = \frac{7}{15}$.
4. $0.4 \cdot 0.25 = 0.1$.
:::

::: answer chk:cnd-total
1. $0.6 \cdot 0.1 + 0.4 \cdot 0.3 = 0.06 + 0.12 = 0.18$.
2. $\frac{1}{2} \cdot \frac{1}{6} + \frac{1}{2} \cdot \frac{11}{36} = \frac{6 + 11}{72} = \frac{17}{72}$.
3. 袋子 1 现在的概率是$\frac{1}{2}$：$\frac{1}{2} \cdot \frac{3}{4} + \frac{1}{2} \cdot \frac{1}{3} = \frac{13}{24}$。
4. $0.4 \cdot 0.75 + 0.6 \cdot 0.5 = 0.6$，因此是全班人数的 60%。
:::

::: answer chk:cnd-reverse
1. $P(\text{boy} \mid \text{football}) = \frac{8}{12} = \frac{2}{3}$ 和 $P(\text{football} \mid \text{boy}) = \frac{8}{15}$。
2. $P(B \mid A) = \frac{0.3 \cdot 0.5}{0.2} = 0.75$.
3. $\frac{0.010}{0.029} \approx 0.34$.
4. 几乎每只狗都有四条腿，因此第一个数接近 1。许多有四条腿的动物不是狗，因此第二个数较小。这两个数用的是同一个交集，只是分别除以狗的数量和四条腿动物的数量。
:::

## 练习题

::: solution exr:cnd-die
新的样本空间是 $\{4, 5, 6\}$。(a) $\frac{2}{3}$。(b) $\frac{1}{3}$。偶数是 2、4 和 6，其中有两个大于 3，所以最后一个答案也是 $\frac{2}{3}$。
:::

::: solution exr:cnd-cards
(a) $\frac{13}{26} = \frac{1}{2}$。(b) 1。(c) 有40张牌不是花牌，其中4张是A：$\frac{1}{10}$。(d) 有48张牌不是A，其中12张是花牌：$\frac{1}{4}$。
:::

::: solution exr:cnd-numbers
$P(A \mid B) = \frac{0.3}{0.5} = 0.6$、$P(B \mid A) = \frac{0.3}{0.6} = 0.5$和$P(A^{c} \mid B) = 1 - 0.6 = 0.4$。又有$P(A \cap B^{c}) = 0.6 - 0.3 = 0.3$和$P(B^{c}) = 0.5$，所以$P(A \mid B^{c}) = 0.6$。关于$B$的消息不会改变$A$的概率。第九章把这样的事件称为独立事件。
:::

::: solution exr:cnd-pets
| | 女生 | 男生 | 总计 |
|---|---:|---:|---:|
| 宠物 | 8 | 4 | 12 |
| 无宠物 | 7 | 11 | 18 |
| 总计 | 15 | 15 | 30 |

$P(\text{pet} \mid \text{girl}) = \frac{8}{15}$，$P(\text{girl} \mid \text{pet}) = \frac{8}{12} = \frac{2}{3}$和$P(\text{pet} \mid \text{boy}) = \frac{4}{15}$。
:::

::: solution exr:cnd-two-cards
(a) $\frac{26}{52} \cdot \frac{25}{51} = \frac{25}{102}$. (b) $\frac{13}{52} \cdot \frac{12}{51} = \frac{1}{17}$. (c) $\frac{26}{52} \cdot \frac{26}{51} = \frac{13}{51}$.
:::

::: solution exr:cnd-sum-ten
给定一个红6，蓝骰子必须显示4：$\frac{1}{6}$。和为10的可能结果是$(4, 6)$、$(5, 5)$和$(6, 4)$，其中有一个结果包含红6：$\frac{1}{3}$。
:::

::: solution exr:cnd-firms
这棵树有分支 0.7 和 0.3，然后是“故障”分支，分别为 0.01 和 0.04。所以 $P(\text{faulty}) = 0.7 \cdot 0.01 + 0.3 \cdot 0.04 = 0.007 + 0.012 = 0.019$。
:::

::: solution exr:cnd-boys
(a) 这个信息排除了BB，剩下BG和GB：$\frac{1}{3}$。(b) 按年长的孩子在前排列，这个信息排除了BG，剩下BB和GB：$\frac{1}{2}$。(c) 这个信息排除了BB，剩下BG、GB和GG，其中两个是一个男孩和一个女孩：$\frac{2}{3}$。
:::

::: solution exr:cnd-hearts-again
有放回地，$\left(\frac{1}{4}\right)^3 = \frac{1}{64}$。无放回地，没有黑桃的概率是$\frac{39}{52} \cdot \frac{38}{51} \cdot \frac{37}{50} = \frac{703}{1700}$，因此至少有一张黑桃的概率是$\frac{997}{1700} \approx 0.59$。
:::

::: solution exr:cnd-blue
全是蓝色：$\frac{6}{10} \cdot \frac{5}{9} \cdot \frac{4}{8} = \frac{1}{6}$。用计数法：$\frac{\binom{6}{3}}{\binom{10}{3}} = \frac{20}{120} = \frac{1}{6}$。恰好一张红色的是 RBB、BRB 或 BBR。每条路径的概率都是$\frac{4 \cdot 6 \cdot 5}{10 \cdot 9 \cdot 8} = \frac{1}{6}$，因此答案是$\frac{1}{2}$。用计数法：$\frac{4 \cdot \binom{6}{2}}{120} = \frac{60}{120}$。
:::

::: solution exr:cnd-firm-back
$P(\text{firm } 2 \mid \text{faulty}) = \frac{0.012}{0.019} = \frac{12}{19} \approx 0.63$。公司 2 售出 30% 的灯泡，但它生产了约 63% 的次品，因为它的灯泡出故障的可能性是另一家公司的 4 倍。
:::

::: solution exr:cnd-raise
$P(A \mid B) > P(A)$表示$\frac{P(A \cap B)}{P(B)} > P(A)$，也就是$P(A \cap B) > P(A) \cdot P(B)$。两边同时除以$P(A)$：$\frac{P(A \cap B)}{P(A)} > P(B)$，也就是$P(B \mid A) > P(B)$。用文字来说：如果$B$的消息使$A$更有可能发生，那么$A$的消息也使$B$更有可能发生。
:::

::: solution exr:cnd-subset
若$A \subseteq B$，则$A \cap B = A$，所以$P(A \mid B) = \frac{P(A)}{P(B)}$和$P(B \mid A) = \frac{P(A)}{P(A)} = 1$。对于骰子，$P(6 \mid \text{at least } 5) = \frac{1/6}{2/6} = \frac{1}{2}$。
:::

::: solution exr:cnd-product-even
乘积为奇数仅当两个数都是奇数，共有9种情况，因此乘积为偶数的情况有27种。两个数都为偶数的情况有$3 \cdot 3 = 9$种，这些情况的乘积均为偶数。答案是$\frac{9}{27} = \frac{1}{3}$。
:::

::: hint exr:cnd-simpson
将每所学校的总体及格率视为其两门课程及格率的加权平均值。观察这些权重。
:::

::: solution exr:cnd-simpson
学校 A 的通过率是 80% 和 50%，学校 B 是 85% 和 60%，因此每门课程都是 B 更好。总体上，A 的通过率是$\frac{90}{120} = 75\%$，B 的通过率是$\frac{77}{120} \approx 64\%$。从一所学校随机抽取一名学生，按全概率公式，通过率是
$$ P(\text{basic}) \cdot P(\text{pass} \mid \text{basic}) + P(\text{advanced}) \cdot P(\text{pass} \mid \text{advanced}). $$
在学校 A 中，权重是$\frac{100}{120}$和$\frac{20}{120}$，因此大多数学生都在容易的课程中。在学校 B 中，权重是$\frac{20}{120}$和$\frac{100}{120}$，因此大多数学生都在难的课程中。B 的总体通过率接近其高级课程的通过率 60%，A 的总体通过率接近其基础课程的通过率 80%。只比较总体通过率，会掩盖两所学校课程构成的差别。
:::

::: hint exr:cnd-three-cards
不要数卡片。数六个面：每个面朝上的可能性相等。
:::

::: solution exr:cnd-three-cards
三张卡片一共有六个面，每个面朝上的可能性相等。其中三个面是红色：红卡片的两个面，以及混合卡片的一个红色面。已知朝上的是红面，这三个面朝上的可能性相等。其中两个面的背面也是红色。因此概率是$\frac{2}{3}$，而不是$\frac{1}{2}$。红卡片朝上的面是红色的概率是 1，混合卡片只有$\frac{1}{2}$，所以看到红面时，红卡片更有可能。
:::

::: hint exr:cnd-urn
按第一次抽出的计数器的颜色分类，并使用全概率公式。第一次抽到红色后，袋中有$r + c$个红计数器，共$r + b + c$个。
:::

::: solution exr:cnd-urn
根据全概率定律，
$$ P(\text{second red}) = \frac{r}{r + b} \cdot \frac{r + c}{r + b + c} + \frac{b}{r + b} \cdot \frac{r}{r + b + c} = \frac{r(r + c + b)}{(r + b)(r + b + c)} = \frac{r}{r + b}. $$
当$c = 0$时，计数器只被放回；当$c = -1$时，计数器不放回，即无放回抽取。因此这个结果也涵盖@ex:cnd-bag。
:::

::: hint exr:cnd-chain
从$n$到$n + 1$的步骤中，对两个事件$A_1 \cap \dots \cap A_n$和$A_{n + 1}$应用乘法法则。
:::

::: solution exr:cnd-chain
对于$n = 1$，该规则说明$P(A_1) = P(A_1)$。假设它对$n$个事件成立，设$C = A_1 \cap \dots \cap A_n$且$P(C) > 0$。每个较短的交集$A_1 \cap \dots \cap A_k$都包含$C$，因此其概率也为正，所有条件概率均有定义。根据乘法法则，$P(C \cap A_{n+1}) = P(C) \cdot P(A_{n+1} \mid C)$。根据$n$事件的规则，$P(C)$是前$n$个因子的乘积。因此，该规则对$n + 1$个事件成立。

设$A_i$为“第$i$张牌不是 A”。则
$$ P(\text{no ace in five}) = \frac{48}{52} \cdot \frac{47}{51} \cdot \frac{46}{50} \cdot \frac{45}{49} \cdot \frac{44}{48} = \frac{35\,673}{54\,145} \approx 0.659. $$
用计数法得$\frac{\binom{48}{5}}{\binom{52}{5}} = \frac{1\,712\,304}{2\,598\,960}$，数值相同。第七章求出了其对立事件的概率——至少一张 A——约为 0.341。
:::
