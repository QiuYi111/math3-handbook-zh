---
title: 渐近等分性质
---

一枚硬币以概率$0.1$显示$1$。我们掷它$1000$次，并写下由$1000$位组成的词。这样的词共有$2^{1000}$个。其中有多少个是我们必须认真考虑的？

@fig:aepr-histogram展示了“1”的个数所服从的分布。它几乎全部的概率质量都集中在$100$附近。以概率$0.898$，词中“1”的个数在$85$到$115$之间，而这样的词只有约$2^{510}$个。其余所有词合起来的概率为$0.102$，尽管在$2^{1000}$个词中，几乎全部都将在这些词之中。

::: figure fig:aepr-histogram {fig=p5-aepr-histogram width=1.0}
在$1000$次抛掷中，一枚硬币以概率$0.1$显示“1”。阴影区域中含有$85$到$115$个“1”的词，它们的总概率为$0.898$。
:::

这并非硬币所特有。来自独立字母信源的长词，若字母服从分布$p$，其概率几乎总是接近$2^{-nH(p)}$。因此，约有$2^{nH(p)}$个词分享了几乎全部的概率，而且它们在指数尺度上几乎均匀地分享这些概率。这就是渐近等分性质，也就是概率对数的强大数定律。

本章证明这一性质，并得出第一个推论：一个由$n$个字母组成的词，可以用约$nH(p)$个比特写出，但不能用更少的比特。然后本章问这个现象发生得有多快，以及在分布$p$未知时该怎么办。本章后半部分不再限于独立字母。一段文本或一台机器有记忆，此时单个字母的熵被信源的熵率取代。

## 目标

学完本章后，你可以：

- 阐述并证明渐近等分性质，并为每个有限 $n$ 给出界限；
- 描述典型集，统计其中的词数，并解释为什么它不是最可能词的集合；
- 证明$nH$位对块来说既充分又必要，并计算阶为$\sqrt n$的修正；
- 按类型统计词数，并构造一个词集，对熵不超过给定值的所有信源都适用；
- 定义平稳信源的熵率，并对马尔可夫链计算熵率；
- 将链上函数的熵率夹在两个界限序列之间；
- 说明什么是遍历信源，并用两枚硬币的混合例子说明缺少这一条件时会出现什么问题。

## 先决条件

第一章：@def:entr-entropy、@lem:entr-gibbs、@thm:entr-bounds、@def:entr-conditional、@thm:entr-chain-rule、@thm:entr-conditioning、@cor:entr-subadditivity、@prop:entr-functions。第二章：@def:mutu-divergence和@thm:mutu-nonnegative。P1：@thm:chebyshev-inequality、@thm:weak-law、@thm:strong-law-fourth-moment、@thm:clt-mgf用于速度部分，@def:markov-chain、@def:irreducible-chain、@thm:stationary-exists-unique、@thm:markov-ergodic用于有记忆的信源。N3：@thm:cpt-heine-borel和@thm:mcont-extreme-value，各一次。

如前所述，$\mathcal{X}$是一个有限非空集合，称为字母表；$\log$是以$2$为底的对数。词$x_1 x_2 \ldots x_n$记作$x^n$，$x_i^j$是词$x_i \ldots x_j$。如果$X_1, \ldots, X_n$相互独立且服从分布$p$，则$p(x^n) = p(x_1) \cdots p(x_n)$是词$x^n$的概率，$p^n(A)$是词集$A \subseteq \mathcal{X}^n$的概率。“以概率一”和“依概率”的含义分别见@def:almost-sure-convergence和@def:convergence-in-probability。

程序位于`examples/P5/typical/`。
