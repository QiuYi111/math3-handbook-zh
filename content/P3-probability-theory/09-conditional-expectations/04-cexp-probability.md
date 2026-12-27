---
title: 给定一个σ-代数的条件概率
---

一个事件是取值为$0$和$1$的变量，因此对事件的条件化是变量条件化的特例。新问题涉及所有事件的整体：$A \mapsto \mathbb{P}(A \mid \mathcal{G})(\omega)$是否是固定$\omega$的概率？

::: definition def:cexp-conditional-probability (给定一个σ-代数的条件概率)
对$A \in \mathcal{F}$，**给定 σ-代数的条件概率**$\mathcal{G}$为$\mathbb{P}(A \mid \mathcal{G}) = \mathbb{E}[\mathbf{1}_A \mid \mathcal{G}]$。对随机元$Z$，我们记$\mathbb{P}(A \mid Z) = \mathbb{P}(A \mid \sigma(Z))$。
:::

所以 $\mathbb{P}(A \mid \mathcal{G})$是 $\mathcal{G}$-可测变量，且对所有 $G \in \mathcal{G}$有 $\mathbb{P}(A \cap G) = \mathbb{E}[\mathbb{P}(A \mid \mathcal{G}) \mathbf{1}_G]$。对于一个细胞为 $B_i$且概率为正的划分，@prop:cexp-partition给出基本公式：在 $B_i$上，有 $\mathbb{P}(A \mid \mathcal{G}) = \mathbb{P}(A \cap B_i)/\mathbb{P}(B_i)$。对于骰子以及按奇偶结果划分的情况，$\mathbb{P}(X \le 2 \mid \mathcal{G})$在每个细胞上是 $\frac13$。

@thm:cexp-properties和@prop:cexp-convergence的规则给出了概率的公理，每条几乎必然成立：

1. $0 \le \mathbb{P}(A \mid \mathcal{G}) \le 1$，且$\mathbb{P}(\Omega \mid \mathcal{G}) = 1$，$\mathbb{P}(\emptyset \mid \mathcal{G}) = 0$；
2. 如果$A_1, A_2, \ldots$互不相交，则$\mathbb{P}\big(\bigcup_n A_n \bigm| \mathcal{G}\big) = \sum_n \mathbb{P}(A_n \mid \mathcal{G})$。

对于第2部分，$A_1 \cup \cdots \cup A_n$的指示函数递增并趋近于并集的指示函数，且条件单调收敛定理适用。

## 零测集不能拼合在一起

上述每一项陈述在某个零测集外成立，而第2部分中的零测集依赖于序列 $(A_n)$。通常存在不可数多个序列，因此例外集合可能覆盖整个 $\Omega$。这种情况在 $\mathcal{G} = \mathcal{F}$中已经出现，其中 $\mathbf{1}_A$是显而易见的答案。

::: example ex:cexp-bad-versions (永远不是概率的版本)
设$\Omega = [0, 1)$带有博雷尔集与均匀概率，且$\mathcal{G} = \mathcal{F}$。则对每个$A$，$\mathbf{1}_A$是$\mathbb{P}(A \mid \mathcal{G})$的一个版本。每一个几乎必然等于$\mathbf{1}_A$的变量都是另一个版本。对每个单点集$A = \{x\}$选择版本$0$，对其他$A$选择版本$\mathbf{1}_A$。固定$\omega$，考察不相交的集合$\{\omega\}$和$(\omega, 1)$。它们的并集$[\omega, 1)$在$\omega$处取版本$1$，而这两部分在$\omega$处分别取版本$0$和$0$。因此，对任意$\omega$，$A \mapsto \mathbb{P}(A \mid \mathcal{G})(\omega)$都不具有可加性。
:::

例中的每个版本都是正确的，只有共同选择是有问题的。一个好的共同选择是：对所有$A$都有$\mathbb{P}(A \mid \mathcal{G})(\omega) = \mathbf{1}_A(\omega)$，也就是在$\omega$处的点质量。@sec:cexp-regular表明，对于实随机变量，好的共同选择总是存在。在大空间上存在某些σ-代数，使得这样的共同选择不存在，但本书不会遇到这些情况。

## 在概率为零的事件上进行条件化

给定$\mathcal{G}$的条件概率不除以$\mathbb{P}(G)$，所以它不管$\mathcal{G}$中的事件概率是否为$0$。这是它的优点。P1解决了博雷尔与柯尔莫哥洛夫悖论（@rem:ce-borel-kolmogorov）中的价格问题。一个在球面上均匀分布的点，在条件限制为落在某个大圆上时，根据对大圆描述方式不同，它在圆上服从不同的分布。用现在的语言来说，$\mathbb{P}(\cdot \mid \Phi)$和$\mathbb{P}(\cdot \mid \Lambda)$是两种不同的条件概率。它们在大圆这个零测事件上的取值可以任意改变。@sec:cexp-regular表明哪些取值是自然的。

::: check chk:cexp-probability
1. 对于骰子，求分区 $\{1, 2\}, \{3, 4, 5, 6\}$ 的 $\mathbb{P}(X \ge 4 \mid \mathcal{G})$。
2. 证明 $\mathbb{E}\big[\mathbb{P}(A \mid \mathcal{G})\big] = \mathbb{P}(A)$。
3. 让$A$与$\mathcal{G}$相互独立。求$\mathbb{P}(A \mid \mathcal{G})$。
:::
