---
title: D7 中的并闭族
---

## 并集的熵 {#sec:shea-link-union-entropy link=D7}

并闭族是一个有限的集合族$\mathcal{F}$，由有限集合组成，并且对所有$A, B \in \mathcal{F}$，都包含$A \cup B$。Frankl 猜想说，如果$\mathcal{F}$含有一个非空集合，那么某个元素至少出现在一半的集合中。2022 年，Justin Gilmer 找到了第一个与族无关的界：某个元素至少出现在百分之一的集合中@gilmer2022。D7 用更好的常数$\psi = \frac{3 - \sqrt5}2 = 0.382$（@thm:sunf-gilmer）证明了这一点。

该证明是对一个熵的不等式。设 $A$ 和 $B$ 在 $\mathcal{F}$ 中相互独立且均匀分布。并集 $A \cup B$ 仍属于 $\mathcal{F}$，因此 $H(A \cup B) \le \log |\mathcal{F}| = H(A)$。假设每个元素落在少于 $\psi$ 的集合中。D7 用链式法则展开 $H(A \cup B)$，逐次处理集合中的一个元素。$A \cup B$ 中的元素缺失，当且仅当它同时不在两个集合中。概率小时，这一比特的熵大于 $A$ 的熵，D7 在 @lem:sunf-two-variables 中比较二者。各项之和给出 $H(A \cup B) > H(A)$，导致矛盾。

链式法则在这里的作用与@sec:shea-shearer中相同。对计数的上界，在条件成立下转化为对单个比特的上界，而对单个比特，该不等式可通过微积分证明。
