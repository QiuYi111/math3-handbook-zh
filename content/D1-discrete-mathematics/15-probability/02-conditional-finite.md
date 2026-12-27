---
title: 条件概率与贝叶斯法则
---

一条信息会改变概率。如果你知道两个骰子的点数和至少为10，红骰出现6的可能性就更大。条件概率把这一点说清楚了：我们只保留符合这条信息的结果，再缩放它们的权重，使它们重新加起来等于1。

## 以事件为条件

::: definition def:conditional-probability-finite (条件概率)
设事件$B$满足$\mathbb{P}(B) > 0$。在已知$B$的条件下，事件$A$的**条件概率**是
$$ \mathbb{P}(A \mid B) = \frac{\mathbb{P}(A \cap B)}{\mathbb{P}(B)} . $$
:::

::: lean def:conditional-probability-finite
:::

在均匀概率空间中，条件概率是计数之比，$\mathbb{P}(A \mid B) = \lvert A \cap B \rvert / \lvert B \rvert$：$B$中的结果组成一个新的均匀概率空间，我们在这个空间中数出$A$中的结果。对两个骰子来说，事件$B$“点数和至少为10”包含6个结果$(4, 6), (5, 5), (6, 4), (5, 6), (6, 5), (6, 6)$。其中三个在红骰上出现6，所以已知这一信息后，红骰出现6的条件概率是$3/6 = 1/2$，而不知道这一信息时是$1/6$。

函数$A \mapsto \mathbb{P}(A \mid B)$在$\Omega$上仍然是一个概率：它给每个结果$\omega \in B$赋予权重$p(\omega) / \mathbb{P}(B)$，其他结果的权重为0。因此，@prop:dp-rules的规则对其成立。

把定义乘以$\mathbb{P}(B)$，就得到乘法法则$\mathbb{P}(A \cap B) = \mathbb{P}(B) \, \mathbb{P}(A \mid B)$。它计算两个事件相继发生的概率：先发生第一个事件，再在已知第一个事件的条件下发生第二个事件。概率树（如@fig:conditional-tree）画出了这条法则。

::: figure fig:conditional-tree {fig=d1-conditional-tree width=0.85}
从有3个红球和2个蓝球的罐中不放回地抽两次球的概率树。每条边上的数是已知其上方路径的条件概率。叶节点的概率是其路径上各数的乘积，四个叶节点的概率之和为1。第二个球为红球的情况出现在两个标记的叶节点上，总概率为$6/20 + 6/20 = 3/5$。
:::

## 全概率公式

把$\Omega$划分成事件$B_1, \dots, B_k$，就会把每个事件$A$分拆成互不相交的部分$A \cap B_i$。结合乘法法则，就得到第二条主要规则。

::: theorem thm:total-probability-finite (全概率公式)
设$B_1, \dots, B_k$为两两互斥的事件，其并集为$\Omega$，且对每个$i$有$\mathbb{P}(B_i) > 0$。则对每个事件$A$，
$$ \mathbb{P}(A) = \sum_{i=1}^{k} \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i) . $$ {#eq:dp-total}
:::

::: proof
集合$A \cap B_1, \dots, A \cap B_k$两两不相交，它们的并集是$A \cap \Omega = A$。由@prop:dp-rules的第二部分以及对$k$的归纳，$\mathbb{P}(A) = \sum_i \mathbb{P}(A \cap B_i)$。由乘法法则，每一项都是$\mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$。
:::

::: lean thm:total-probability-finite
:::

在@fig:conditional-tree中，划分依据是第一个球的颜色。第二个球是红球的概率为$\mathbb{P}(\text{red}_2) = \frac{2}{4} \cdot \frac{3}{5} + \frac{3}{4} \cdot \frac{2}{5} = \frac{3}{5}$，与第一个球相同。由对称性可知这并非巧合：这五个球的每种顺序都等可能，第二个位置和第一个位置一样好。

## 贝叶斯法则

我们常常知道$\mathbb{P}(A \mid B)$，并希望知道$\mathbb{P}(B \mid A)$。对疾病的检测是在患病人群中进行的，但检测结果为阳性的患者想知道自己是否真的患病。这两个条件概率通过贝叶斯法则相互关联。

::: theorem thm:bayes-finite (贝叶斯法则)
设$B_1, \dots, B_k$如@thm:total-probability-finite所述，设$A$为一个满足$\mathbb{P}(A) > 0$的事件。则对每个$j$，
$$ \mathbb{P}(B_j \mid A) = \frac{\mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j)}{\sum_{i=1}^{k} \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)} . $$
:::

::: proof
由定义和乘法法则，$\mathbb{P}(B_j \mid A) = \mathbb{P}(A \cap B_j) / \mathbb{P}(A) = \mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j) / \mathbb{P}(A)$。把$\mathbb{P}(A)$换成和@eq:dp-total。
:::

::: lean thm:bayes-finite
:::

::: example ex:dp-test (医学检测)
某种疾病影响人口的1%。检测在患病者中有95%呈阳性，在健康者中有5%呈阳性。某人检测呈阳性。设$I$为“患病”事件，$T$为“检测呈阳性”事件。则
$$ \mathbb{P}(I \mid T) = \frac{0.95 \cdot 0.01}{0.95 \cdot 0.01 + 0.05 \cdot 0.99} = \frac{0.0095}{0.059} \approx 0.161 . $$
所以检测呈阳性时，患病的概率只有约16%。@fig:bayes-test用人数说明了原因：10000人中有100人患病，其中95人检测呈阳性；但9900名健康者中也有495人检测呈阳性。
:::

::: figure fig:bayes-test {fig=d1-bayes-test width=0.8}
@ex:dp-test中10000人的检测结果，以人数表的形式给出。“阳性”一列有$95 + 495 = 590$人，其中只有95人患病，所以$\mathbb{P}(I \mid T) = 95/590 \approx 0.161$。
:::

::: pitfall pit:dp-inverse (两个条件概率)
$\mathbb{P}(T \mid I) = 0.95$和$\mathbb{P}(I \mid T) \approx 0.16$是不同的数值。当疾病罕见时，即使检测很准确，大多数阳性结果也来自数量众多的健康人。不要把事件和条件弄反。
:::

## 蒙提·哈尔问题

一个游戏节目有三扇门。其中一扇门后是汽车，另外两扇门后都是山羊。你选择一扇门。主持人知道汽车在哪儿，会打开另一扇有山羊的门，并邀请你改选剩下的那扇门。你应该换吗？@fig:monty-hall画出了这个游戏的树状图。

::: figure fig:monty-hall {fig=d1-monty-hall width=0.9}
你第一次选择门1时的蒙提·霍尔游戏。树按汽车所在的门划分，再按主持人打开的门划分。汽车在门2或门3后时，换门会赢，总概率为$2/3$。只有汽车在门1后时，不换门才赢。
:::

假设你选择门1，并像@fig:monty-hall中那样给游戏建模。汽车在每扇门后的概率都是$1/3$。如果汽车在门1后，主持人打开门2或门3的概率各为$1/2$。如果汽车在门2或门3后，主持人必须打开另一扇有山羊的门。换门会赢，恰好是在你最初选的门后有山羊时，这种情况的概率是$2/3$。贝叶斯法则也给出同样的结果：已知主持人打开了门3，汽车在门2后的概率是
$$ \frac{1 \cdot \frac{1}{3}}{\frac{1}{2} \cdot \frac{1}{3} + 1 \cdot \frac{1}{3} + 0 \cdot \frac{1}{3}} = \frac{2}{3} . $$
答案取决于主持人的规则。如果主持人随机打开一扇门，恰好露出一只山羊，那么更换选择获胜的概率仅为$1/2$（@exr:dp-monty-random）。

::: check chk:dp-conditional
1. 抛掷两枚骰子，点数和是8。两枚骰子都显示4的概率是多少？
2. 在@fig:conditional-tree中，已知第二个球是红球，求第一个球是红球的概率。
3. 在@ex:dp-test中，将患病者的比例改为10%。现在$\mathbb{P}(I \mid T)$是多少？
:::
