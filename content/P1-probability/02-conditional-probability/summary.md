---
title: 本章小结
---

- 对于满足$\mathbb{P}(B) > 0$的事件$B$，在$B$发生的条件下，$A$的条件概率是$\mathbb{P}(A \mid B) = \mathbb{P}(A \cap B)/\mathbb{P}(B)$（@def:conditional-probability）。作为$A$的函数，它是一个新的概率测度，定义在$B$上（@thm:conditional-is-probability）。
- 乘法法则将交集的概率写成条件概率的乘积（@prop:cp-multiplication-rule）。它是树图的法则。
- 对于有限或可数划分$B_1, B_2, \dots$，全概率定律给出$\mathbb{P}(A) = \sum_i \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$（@thm:total-probability），贝叶斯法则将$\mathbb{P}(A \mid B_j)$转化为$\mathbb{P}(B_j \mid A)$（@thm:bayes）。
- $\mathbb{P}(A \mid B)$和$\mathbb{P}(B \mid A)$回答的是不同问题。当疾病罕见时，即使测试错误很少，仍可能产生大量假阳性结果。举出1000人的计数，就能看出这一点。
- 当$\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B)$时，事件$A$和$B$相互独立（@def:independent-events-general）。如果乘法法则对每个有限子族都成立，则这一族事件相互独立（@def:mutually-independent）。两两独立更弱（@prop:pairwise-not-mutual）。
- 相互独立事件的补集也相互独立（@prop:cp-independent-complements）。
- 无限次独立抛硬币有一个模型（@thm:cp-coin-tossing）。在这个模型中，第一次出现正面是在有限次抛掷后，概率为1。
- 事件的上极限，$\limsup A_n = \bigcap_m \bigcup_{n \ge m} A_n$，是无穷多个$A_n$都发生的事件（@def:limsup-events）。
- 博雷尔-坎泰利第一个引理：若 $\sum \mathbb{P}(A_n) < \infty$，则 $\mathbb{P}(\limsup A_n) = 0$（@thm:borel-cantelli-first）。第二个引理：若 $A_n$ 互相独立且 $\sum \mathbb{P}(A_n) = \infty$，则 $\mathbb{P}(\limsup A_n) = 1$（@thm:borel-cantelli-second）。
- 三门问题、两个孩子问题和检察官问题的答案，只有在我们写出模型之后才能得到。我们如何学习一个事实，也是模型的一部分。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{P}(A \mid B)$ | $A$在$B$条件下的条件概率 | @sec:cp-conditioning |
| $\limsup_{n \to \infty} A_n$ | 事件$A_n$的上极限，即其中无穷多个事件发生 | @sec:cp-borel-cantelli |
