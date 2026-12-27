---
title: 全概率公式与贝叶斯法则
---

在@ex:cp-urn中，我们通过数配对求出了$\mathbb{P}(R_2 \mid R_1) = 1/2$。但在计数之前我们就已经知道：取出一个红球后，一半的球是红球。很多时候，实验描述会直接给出条件概率，而我们想求的是普通概率。为此，把定义倒过来用：
$$\mathbb{P}(A \cap B) = \mathbb{P}(B) \, \mathbb{P}(A \mid B) \quad \text{when } \mathbb{P}(B) > 0.$$
所以$\mathbb{P}(R_1 \cap R_2) = \frac{3}{5} \cdot \frac{1}{2} = \frac{3}{10}$，这正是计数的$6/20$。这就是乘法法则。事件多于两个时，反复应用它。

::: proposition prop:cp-multiplication-rule (乘法法则)
设$A_1, \dots, A_n$为事件，且$\mathbb{P}(A_1 \cap \dots \cap A_{n-1}) > 0$成立。则
$$\mathbb{P}(A_1 \cap \dots \cap A_n) = \mathbb{P}(A_1) \, \mathbb{P}(A_2 \mid A_1) \, \mathbb{P}(A_3 \mid A_1 \cap A_2) \cdots \mathbb{P}(A_n \mid A_1 \cap \dots \cap A_{n-1}).$$
:::

::: proof
每个交集$A_1 \cap \dots \cap A_k$（其中$k \le n - 1$）都包含$A_1 \cap \dots \cap A_{n-1}$，因此由单调性可知它的概率为正，公式中每个条件概率都有定义。我们对$n$作归纳。当$n = 1$时，公式说的是$\mathbb{P}(A_1) = \mathbb{P}(A_1)$。假设公式对$n - 1$个事件成立，令$C = A_1 \cap \dots \cap A_{n-1}$。由$\mathbb{P}(A_n \mid C)$的定义，有$\mathbb{P}(C \cap A_n) = \mathbb{P}(C) \, \mathbb{P}(A_n \mid C)$。再把$\mathbb{P}(C)$换成公式对$n - 1$个事件给出的乘积。
:::

::: lean prop:cp-multiplication-rule
:::

::: example ex:cp-three-hearts (三张红心)
从洗好的牌中发出三张牌。设$H_k$表示“第$k$张牌是红心”。在第一张牌之前，52张牌中有13张红心。已知$H_1$时，51张牌中有12张红心；已知$H_1 \cap H_2$时，50张牌中有11张红心。所以
$$\mathbb{P}(H_1 \cap H_2 \cap H_3) = \frac{13}{52} \cdot \frac{12}{51} \cdot \frac{11}{50} = \frac{1716}{132600} \approx 0.0129.$$
:::

## 全概率公式 {#sec:cp-total-probability}

我们常常无法一下子算出$\mathbb{P}(A)$，但可以在几种情形下分别算出它。$\Omega$的一个划分，是指一族有限或可数的事件$B_1, B_2, \dots$，它们两两互斥，且并集为$\Omega$。这些情形$B_i$中恰有一个发生。@fig:cp-total-probability展示了一个事件$A$被划分切成若干块$A \cap B_i$。

::: figure fig:cp-total-probability {fig=p1-total-probability width=0.8}
样本空间的一个划分$B_1, \dots, B_4$和一个事件$A$（用强调色标出）。各部分$A \cap B_i$互不相交，所以$\mathbb{P}(A)$是它们概率之和，而每一部分的概率为$\mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$。
:::

::: theorem thm:total-probability (全概率公式)
设$B_1, B_2, \dots$是$\Omega$的一个有限或可数划分，其中每个事件$i$都满足$\mathbb{P}(B_i) > 0$。那么对每个事件$A$，
$$\mathbb{P}(A) = \sum_{i} \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i).$$
:::

::: proof
集合$A \cap B_i$两两互不相交，因为$B_i$两两互不相交。它们的并集是$A \cap \bigcup_i B_i = A \cap \Omega = A$。由可数可加性（有限划分则用有限可加性）得到$\mathbb{P}(A) = \sum_i \mathbb{P}(A \cap B_i)$，而$\mathbb{P}(A \cap B_i) = \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$由乘法法则得到。
:::

::: lean thm:total-probability
:::

定理中的级数各项非负，所以其和与各项的顺序无关（N1，第4章）。划分中也可能包含概率为$0$的事件；我们求和时不把它们算进去，因为对这些事件有$\mathbb{P}(A \cap B_i) \le \mathbb{P}(B_i) = 0$。

::: example ex:cp-random-number-of-rolls (随机次数的掷骰子)
抛一枚公平硬币，直到第一次出现正面为止，设$N$为抛掷次数。然后掷一枚公平骰子$N$次。求没有出现六点的概率。

设$B_n = \{N = n\}$，其中$n = 1, 2, \dots$。第一次正面出现在第$n$次抛掷，当且仅当前$n - 1$次都是反面且第$n$次是正面，因此$\mathbb{P}(B_n) = 2^{-n}$（@sec:cp-trials使这一点精确）。这些事件互不相交，它们的概率之和为$\sum_{n \ge 1} 2^{-n} = 1$，所以永远不会出现正面的事件概率为$0$，可以忽略它。已知$B_n$时，骰子掷$n$次，不出现六点的概率为$(5/6)^n$。由全概率公式和等比级数得
$$\mathbb{P}(\text{no six}) = \sum_{n=1}^{\infty} \Big(\frac{5}{6}\Big)^n \Big(\frac{1}{2}\Big)^n = \sum_{n=1}^{\infty} \Big(\frac{5}{12}\Big)^n = \frac{5/12}{1 - 5/12} = \frac{5}{7}.$$
这里的划分是无限的，可数可加性使得这一计算成立。
:::

## 贝叶斯公式 {#sec:cp-bayes-rule}

全概率公式从原因$B_i$推得结果$A$。贝叶斯公式则从观察到的结果倒推每个原因的概率。

::: theorem thm:bayes (贝叶斯公式)
设$B_1, B_2, \dots$是$\Omega$的一个有限或可数划分，各事件概率为正，并设$A$是一个满足$\mathbb{P}(A) > 0$的事件。那么对每个$j$，
$$\mathbb{P}(B_j \mid A) = \frac{\mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j)}{\sum_i \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)}.$$
:::

::: proof
由定义及乘法法则，$\mathbb{P}(B_j \mid A) = \mathbb{P}(A \cap B_j)/\mathbb{P}(A) = \mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j)/\mathbb{P}(A)$。全概率定律将分母$\mathbb{P}(A)$表示为和。
:::

::: lean thm:bayes
:::

有两种情形$B$和$B^c$时，公式为
$$\mathbb{P}(B \mid A) = \frac{\mathbb{P}(A \mid B) \, \mathbb{P}(B)}{\mathbb{P}(A \mid B) \, \mathbb{P}(B) + \mathbb{P}(A \mid B^c) \, \mathbb{P}(B^c)}.$$
数字$\mathbb{P}(B)$是看见$A$之前原因的概率，而$\mathbb{P}(B \mid A)$是看见之后的原因概率。统计学家称它们为先验概率和后验概率。

::: example ex:cp-screening (筛查测试)
现在我们用公式重做开篇的例子。设$D$为“此人患病”，$T$为“检测结果为阳性”。已知$\mathbb{P}(D) = 0.02$、$\mathbb{P}(T \mid D) = 0.95$和$\mathbb{P}(T \mid D^c) = 0.05$。@fig:cp-bayes-tree把它们画成一棵树：第一层按$D$分叉，第二层按$T$分叉，每片叶子标着沿路各概率的乘积。于是
$$\mathbb{P}(D \mid T) = \frac{0.95 \cdot 0.02}{0.95 \cdot 0.02 + 0.05 \cdot 0.98} = \frac{0.019}{0.019 + 0.049} = \frac{19}{68} \approx 0.279.$$
@fig:cp-natural-frequencies中的计数就是这些数字乘以1000。先验概率$0.02$很小，人数众多的健康人群造成的误报，比人数很少的患病者的正确报警还多。
:::

::: figure fig:cp-bayes-tree {fig=p1-bayes-tree width=0.85}
筛查测试画成树。每条边标一个条件概率，每片叶子按乘法法则标出其路径的概率。结果为阳性的两片叶子（用强调色标出）概率分别为$0.019$和$0.049$；贝叶斯公式用第一个除以它们的和。
:::

::: example ex:cp-three-coins (是哪枚硬币？)
一个袋子中有三枚硬币：一枚公平硬币、一枚两面都是正面的硬币，以及一枚正面出现概率为$3/4$的硬币。你随机取出一枚硬币抛掷一次，结果是正面。求你手中持有两面都是正面的硬币的概率。

设$C_1, C_2, C_3$为三种选取，每种的概率为$1/3$，设$H$为“抛掷结果为正面”。那么$\mathbb{P}(H \mid C_1) = 1/2$，$\mathbb{P}(H \mid C_2) = 1$且$\mathbb{P}(H \mid C_3) = 3/4$。贝叶斯公式给出
$$\mathbb{P}(C_2 \mid H) = \frac{1 \cdot \frac{1}{3}}{\frac{1}{2} \cdot \frac{1}{3} + 1 \cdot \frac{1}{3} + \frac{3}{4} \cdot \frac{1}{3}} = \frac{1}{\frac{1}{2} + 1 + \frac{3}{4}} = \frac{4}{9}.$$
出现正面使两面币的概率从$1/3$升到$4/9$，使公平币的概率从$1/3$降到$2/9$。
:::

::: pitfall
不要忘记先验概率。满足$\mathbb{P}(T \mid D) = 0.95$的检测很善于发现疾病，但$\mathbb{P}(D \mid T)$还取决于$\mathbb{P}(D)$。如果忽略了$\mathbb{P}(D)$，就根本算不出$\mathbb{P}(D \mid T)$。快速检验：画出树，或写出1000人或100000人中的计数，把答案看作群体中的一份。
:::

::: check chk:cp-total-bayes
1. 1号罐中有2个红球和3个蓝球，2号罐中有4个红球和1个蓝球。抛一枚公平硬币选择一个罐，然后抽出一个球。求抽到红球的概率。
2. 第1题中，抽出的球是红色的。求它来自2号罐的概率。
3. 在出现症状的患者群体中，某病的患病率为$\mathbb{P}(D) = 0.5$，并使用@ex:cp-screening中的检测。求$\mathbb{P}(D \mid T)$，并与$0.279$比较。
:::
