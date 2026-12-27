---
title: 本章小结
---

- 一个随机实验有一个结果集合$\Omega$。事件是结果的集合，“或”、“和”、“非”分别变为并集、交集和补集（@sec:ps-outcomes-events）。
- 无穷实验需要的不仅是计数。一枚硬币掷到第一次出现正面为止，需要可数多个事件的可加性。在无穷多次抛掷或投掷飞镖时，每个结果的概率都是0，因此必须在集合上给出概率（@sec:ps-beyond-finite）。
- 一个σ-代数包含$\Omega$，且对补集和可数并集封闭（@def:sigma-algebra）。其成员是事件（@def:event-general）。σ-代数$\sigma(\mathcal{C})$是包含$\mathcal{C}$的最小一个。
- 一个概率测度具有$\mathbb{P}(\Omega) = 1$，且是可数可加的（@def:probability-space）。有限模型是概率空间（@prop:finite-space-is-probability-space）。
- 由公理：$\mathbb{P}(A^c) = 1 - \mathbb{P}(A)$、单调性及$\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$（@thm:probability-properties）。并集界限$\mathbb{P}(\bigcup_n A_n) \le \sum_n \mathbb{P}(A_n)$对所有事件成立（@thm:union-bound）。
- 概率在递增事件列和递减事件列上连续（@thm:continuity-of-probability）。由此得到诸如$\mathbb{P}(\text{no head ever}) = 0$这样的极限。
- 在可数集合上，概率等同于一个权重函数 $p$，满足 $\sum p(\omega) = 1$（@def:discrete-probability-space）。不存在自然数的公平选择。
- $[0, 1]$上的均匀概率给每个区间赋予它的长度（@def:uniform-interval）。它存在于博雷尔集上（@thm:uniform-interval-exists，在 N6 中证明）。点和可数集合的概率为0。布丰针与一条线相交的概率为$\frac{2\ell}{\pi d}$。
- 没有公平的概率测度能定义$[0, 1)$的所有子集：维塔利集没有概率（@thm:no-uniform-all-subsets）。这就是概率空间要指明其σ-代数的原因。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Omega$ | 样本空间，所有可能结果的集合 | @sec:ps-outcomes-events |
| $\mathcal{F}$ | 样本空间上的σ-代数，即事件族 | @sec:ps-axioms |
| $\mathbb{P}(A)$ | 事件 $A$ 的概率 | @sec:ps-axioms |
| $\sigma(\mathcal{C})$ | 由一组集合生成的σ-代数 | @sec:ps-axioms |
| $\mathcal{B}(\mathbb{R})$ | 波莱尔集合的σ-代数，由区间生成 | @sec:ps-axioms |
