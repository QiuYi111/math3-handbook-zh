---
title: 独立性
---

两个事件相互独立，是指知道其中一个发生并不会改变另一个发生的概率。独立性是使长期实验可计算的关键特性：对于相互独立的事件，“全部都发生”的概率是各个概率的乘积。

## 独立事件

如果$\mathbb{P}(B) > 0$，条件$\mathbb{P}(A \mid B) = \mathbb{P}(A)$说明$B$对$A$没有任何影响。两边同乘$\mathbb{P}(B)$，可得到$A$与$B$对称的形式，且不需要对$\mathbb{P}(B)$加条件。

::: definition def:independent-events (独立事件)
两个事件$A$和$B$是**独立的**，当$\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B)$。事件$A_1, \dots, A_k$是独立的当
$$ \mathbb{P}(A_{i_1} \cap \dots \cap A_{i_m}) = \mathbb{P}(A_{i_1}) \cdots \mathbb{P}(A_{i_m}) $$
对每个满足$m \ge 2$的指标选择$i_1 < \dots < i_m$，都有上式成立。当$m = 2$时，就说这些事件两两独立。
:::

::: lean def:independent-events
:::

独立性是概率数值的性质，看起来有关联的事件也可能独立。对于两个骰子，设$A$为“红骰子是6”，$S$为“点数和是7”。那么$A \cap S = \{(6, 1)\}$，所以$\mathbb{P}(A \cap S) = 1/36 = \frac{1}{6} \cdot \frac{1}{6}$，且$A$与$S$独立。如果把7换成点数和12，它们就不独立：$\mathbb{P}(A \cap \{\text{sum } 12\}) = 1/36$，但乘积是$\frac{1}{6} \cdot \frac{1}{36}$。

::: proposition prop:dp-independent-complement (补集保持独立性)
如果$A$和$B$是独立的，那么$A$和$B^c$、$A^c$和$B$，以及$A^c$和$B^c$也是独立的。
:::

::: proof
$A$是$A \cap B$与$A \cap B^c$的不相交并集，因此$\mathbb{P}(A \cap B^c) = \mathbb{P}(A) - \mathbb{P}(A) \, \mathbb{P}(B) = \mathbb{P}(A) \, \mathbb{P}(B^c)$由@prop:dp-rules得出。这是第一个结论。第二个结论是第一个结论中$A$与$B$互换得到的。将第一个结论应用于$A^c$和$B$，可得第三个结论。
:::

::: lean prop:dp-independent-complement
:::

::: example ex:dp-pairwise (两两独立但并不相互独立)
抛掷两枚均匀硬币。设$A$为“第一枚硬币是正面”，$B$为“第二枚硬币是正面”，$C$为“两枚硬币结果相同”。每个事件的概率都是$1/2$，任意两个事件的交集都是单一结果$HH$，概率为$1/4$。所以这三个事件两两独立。但$A \cap B \cap C = \{HH\}$的概率是$1/4$，而不是$1/8$。这三个事件中任意两个都能决定第三个，所以三个事件合在一起并不独立。
:::

## 独立试验

在相同条件下重复进行的实验，如果每次试验都不影响其他次，就构成一个乘积空间。它的结果是各次试验结果的序列，一个序列的权重是其中各结果权重的乘积。

::: definition def:dp-product-space (有限空间的乘积)
设$(\Omega_1, p_1), \dots, (\Omega_n, p_n)$为有限概率空间。它们的乘积是空间$\Omega = \Omega_1 \times \dots \times \Omega_n$，其权重为
$$ p(\omega_1, \dots, \omega_n) = p_1(\omega_1) \, p_2(\omega_2) \cdots p_n(\omega_n) . $$
:::

::: lean def:dp-product-space
:::

产品的权重之和为1，因为乘积之和等于和的乘积 $\sum_{\omega_i} p_i(\omega_i) = 1$。$n$个带有权重 $p(1) = q$ 和 $p(0) = 1 - q$ 的空间 $\{0, 1\}$ 的乘积，是具有成功概率 $q$ 的$n$次独立试验的模型。第六节统计其中的成功次数。

::: proposition prop:dp-product-independent (不同坐标相互独立)
在乘积空间中，设$A_i$是只取决于坐标$i$的事件：$A_i = \{\omega : \omega_i \in E_i\}$，其中$E_i \subseteq \Omega_i$。那么事件$A_1, \dots, A_n$相互独立，且$\mathbb{P}(A_i) = \mathbb{P}_i(E_i)$。
:::

::: proof
取指标$i_1 < \dots < i_m$，并对其他每个指标$i$令$E_i = \Omega_i$。交集$A_{i_1} \cap \dots \cap A_{i_m}$就是盒子$E_1 \times \dots \times E_n$。盒子上所有乘积权重的和，等于各个和相乘：
$$ \sum_{\omega_1 \in E_1} \cdots \sum_{\omega_n \in E_n} p_1(\omega_1) \cdots p_n(\omega_n) = \prod_{i=1}^{n} \mathbb{P}_i(E_i) . $$
满足$E_i = \Omega_i$的那些因子都等于1。取$m = 1$时得到$\mathbb{P}(A_i) = \mathbb{P}_i(E_i)$，一般情形就得到@def:independent-events中的乘积公式。
:::

::: lean prop:dp-product-independent
:::

@fig:sample-space-dice中的两枚骰子，是$\{1, \dots, 6\}$上两个均匀空间的乘积。所以关于红骰子的每个事件都独立于关于蓝骰子的每个事件。

::: example ex:dp-series (零件的链条)
一台机器有4个部件，所有部件都正常时机器才工作。每个部件正常工作的概率都是$0.95$，且彼此独立。那么机器正常工作的概率是$0.95^4 \approx 0.815$。每个部件再配一个备用件，两者并联：只有两个都坏时这个部件才失效，概率为$0.05^2 = 0.0025$。带备用件的机器正常工作的概率为$0.9975^4 \approx 0.990$。
:::

::: check chk:dp-independence
1. 从一副52张的牌中抽出一张。“是红心”和“是A”这两个事件独立吗？
2. 证明：如果事件$A$满足$\mathbb{P}(A) = 0$，那么它与任何事件都独立。
3. 两个互斥事件$A$和$B$具有正概率。它们可以相互独立吗？
:::
