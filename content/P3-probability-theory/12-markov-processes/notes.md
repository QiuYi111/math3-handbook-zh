---
title: 补充阅读
---

## 历史

Andrei Markov 于1906年引入链，以表明大数定律不需要独立性[@markov1906]。Agner Krarup Erlang 于1909年发现电话交换机的呼叫以泊松流到达，他后来关于等待时间的工作开创了排队论[@erlang1909]。Andrey Kolmogorov 于1931年用转移函数建立了连续时间的马尔可夫过程，并导出了前向方程和后向方程[@kolmogorov1931b]。Cassius Ionescu Tulcea 于1949年证明，相容的核在乘积空间上定义了一个分布，且对空间没有任何条件[@ionescutulcea1949]。Daniel Gillespie 于1977年使跳跃链构造成为化学反应模拟的标准方法[@gillespie1977]。

## 它去了哪里

第13章构建布朗运动，这是一种路径连续的连续时间马尔可夫过程，并证明其在固定时刻的马尔可夫性质。P4证明其强马尔可夫性质。P4还研究无限集上的连续时间链、爆炸、更新过程和排队网络，P6研究扩散过程。N16证明遍历定理，该定理给出平稳链的时间平均。

## 进一步阅读

James Norris（1997）用本章的跳跃链构造讨论离散时间和连续时间中的链，并给出许多应用[@norris1997，第1至第3章]。John Kingman（1993）是一本关于一般空间上泊松过程的简明读物，其中包含染色定理[@kingman1993]。David Levin、Yuval Peres 和 Elizabeth Wilmer（2017）研究有限链的收敛速度[@levin2017]。Rick Durrett（2019）介绍了广义马尔可夫链及其强马尔可夫性质[@durrett2019，第5章]。

## Lean 实现

Mathlib 中的核是`ProbabilityTheory.Kernel`，其类型类为`ProbabilityTheory.IsMarkovKernel`，用于@def:mkv-kernel。核的复合为`ProbabilityTheory.Kernel.comp`，实例`IsMarkovKernel.comp`给出@prop:mkv-kernel-compose。Ionescu-Tulcea 定理是`ProbabilityTheory.Kernel.traj`，它从一列核构建整条路径的分布。泊松分布是`ProbabilityTheory.poissonMeasure`，其求和性质为`poissonMeasure_conv_poissonMeasure`和`IndepFun.hasLaw_add_poissonMeasure`，@exr:mkv-lean-poisson-sum用到了这些性质。Mathlib 中没有马尔可夫链的结构，也没有泊松过程、Q矩阵或强马尔可夫性质。
