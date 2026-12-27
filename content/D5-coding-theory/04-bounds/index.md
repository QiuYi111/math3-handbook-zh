---
title: 界：Singleton 界、汉明界、Plotkin 界和 Gilbert–Varshamov 界
---

长度为 8 的二元词中，能选多少个，使任意两个至少在 3 个位置上不同？答案是 20，长度为 9 时是 40（@fig:cbd-opening）。对于更长的词，精确值大多未知。本章从两方面证明界。计数论证表明码不能太大，而贪心或随机选择表明存在大码。

::: figure fig:cbd-opening {fig=d5-cbd-opening width=1}
长度为$n$的二进制词中，所有词之间的距离至少为$d$的最大数量。本章的界限及简短搜索已证明除三个加框值外的所有情况。对于这三个值，我们参考文献中的$A_2(8, 3) \le 20$。
:::

对于长码，这些界在相对距离$\delta$和速率$R$的平面上变成曲线。这些曲线之间留有空隙，对于二元码，还没有人填补它。

## 目标

学完本章后，你可以：

- 证明 Singleton 界、汉明界和 Plotkin 界，并说明对于给定的$n$和$d$，哪个界最好；
- 从其生成矩阵或校验矩阵的列中识别出MDS码；
- 用贪心选择、校验矩阵的列和随机线性码证明 Gilbert–Varshamov 界；
- 把每个界变成关于长码的曲线，并给出$\delta$的精确范围；
- 判断一个码族是否渐近好。

## 预备知识

你需要第一章中的最小距离（@def:chan-min-distance）、速率（@def:chan-rate）、球及其体积（@thm:chan-ball-volume）和@thm:chan-correct-detect。对于长码，还需要熵函数$h_q$（@prop:chan-entropy-increasing）以及用熵估计球（@thm:chan-ball-entropy）。你需要第二章中的生成矩阵和校验矩阵、信息集（@def:lcod-information-set）、用列表示最小距离的法则（@thm:lcod-columns）、对偶码（@def:lcod-dual）和随机码（@prop:lcod-random-contains）。

有些例子用到了汉明码、它们的对偶码单形码，以及第三章的 Golay 码。这些例子可以跳过。你需要 D1 中的马尔可夫不等式（@prop:dp-markov）和双重计数法。
