---
title: 本章小结
---

- 对于独立的字母，$\frac1n \log \frac1{p(X^n)} \to H(p)$以概率 1 成立，切比雪夫不等式给出每个$n$的误差的界（@thm:aepr-iid）。
- 典型集包含了几乎全部的概率，约有$2^{nH}$个词（@thm:aepr-typical-set）。它不是由最可能的词组成的集合（@pit:aepr-most-likely）。
- 对$(0, 1)$中每个固定的误差$\delta$，$n$个字母的块需要$nH + o(n)$比特（@thm:aepr-source-coding）。下一项是$\sqrt{nV} \, Q^{-1}(\delta)$（@thm:aepr-second-order）。
- 一个类型类有$2^{nH(P)}$个词，概率为$2^{-nD(P \,\Vert\, q)}$，最多相差$n$的一个幂（@lem:aepr-type-class）。一个只含$2^{nR}$个词的列表，在这个因子误差范围内，可适用于所有满足$H < R$的信源（@thm:aepr-universal）。
- 平稳信源有熵率，即$\frac1n H(X^n)$和$H(X_n \mid X^{n-1})$的极限（@thm:aepr-rate-exists）。
- 对于马尔可夫链，速率是一行的熵（@thm:aepr-markov-rate），且从任一初始状态起都满足等分性质（@thm:aepr-markov-aep）。链的函数有上下界（@prop:aepr-hidden）。
- 若无遍历性，极限可能是随机的（@ex:aepr-mixture）。对于遍历信源，该极限就是熵率（@thm:aepr-smb，已陈述）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V(p)$、$V$ | 分布律$p$的变熵 | @sec:aepr-theorem |
| $T_\varepsilon^n$ | 长为$n$的词的典型集 | @sec:aepr-typical |
| $N_n(\delta)$ | 合起来概率至少为$1 - \delta$的最少词数 | @sec:aepr-typical |
| $Q(t)$、$Q^{-1}(\delta)$ | 标准正态变量超过$t$的概率及其反函数 | @sec:aepr-speed |
| $T(P)$ | $P$的类型类，即长为$n$、类型为$P$的词 | @sec:aepr-types |
| $\overline H$ | 平稳信源的熵率 | @sec:aepr-rate |
