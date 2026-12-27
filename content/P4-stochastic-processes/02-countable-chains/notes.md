---
title: 补充阅读
---

## 历史

安德雷·马尔可夫于1906年提出链的概念，以证明大数定律无需独立性@markov1906。保罗与塔蒂亚娜·埃伦费斯特于1907年提出他们的瓮模型，用以解释一个能返回各状态的系统仍可能表现出不可逆性@ehrenfest1907。乔治·波利亚于1921年证明，简单随机游走在一维和二维中会回到起点，而在三维中不会@polya1921。沃尔夫冈·多布林1938年的论文通常被认为是首次使用耦合论证的论文，该方法通过运行两个副本直到它们相遇，从而证明有限链的收敛性@doeblin1938。静止序列中某状态集合的平均返回时间（等于该状态概率的倒数）公式归功于马克·卡@kac1947。K. R. 加布里埃尔与J. 纽曼于1962年将两状态链拟合到特拉维夫的日降雨数据@gabrielneumann1962。本章采用他们的模型，并结合美国国家海洋和大气管理局（NOAA）洛杉矶每日观测网络的数据@noaaghcnd2026；@menne2012。

## 后续内容

第 3 章用调和函数和漂移条件判定常返与正常返，不用偏移测度。第 4 章讨论@thm:cmc-convergence的收敛有多快，并用混合时间来衡量。第 7 章证明重访定理，它只根据返回时间的分布就给出$P^n(x, x)$的收敛性。N10 把平稳链看作动力系统，本章末尾的“链接”部分比较这两种观点。

## 进一步阅读

詹姆斯·诺里斯（1997）用同样的偏移论证证明本章的结果，并给出许多例子[@norris1997，第 1 章]。里克·德雷特（2016）给出了一门包含大量链的习题的简明课程[@durrett2016]。里克·德雷特（2019）在第 5 章讨论链，第 5.8 节讨论一般状态空间，第 6 章讨论遍历定理[@durrett2019]。

## 兰兰

Mathlib 用`ProbabilityTheory.IsMarkovKernel`表示马尔可夫核，可数集上的链是离散空间上的核。不变性是`ProbabilityTheory.Kernel.Invariant`，细致平衡是`ProbabilityTheory.Kernel.IsReversible`，其中`ProbabilityTheory.Kernel.IsReversible.invariant`适用于@prop:detailed-balance-stationary。@exr:cmc-lean-reversible用到了它们。过程在不早于$n$的时刻首次进入某个集合的时间称为`MeasureTheory.hittingAfter`，过程始终不进入该集合时取值为$\top$，即这里所写的$\tau_A = \infty$。强大数定律是`ProbabilityTheory.strong_law_ae_real`。Mathlib 没有链的常返、偏移、正常返或遍历定理[@mathlib2026]。
