---
title: 本章小结
---

- 向量空间是一个配备加法和标量乘法的集合，其满足第一章的八条规则（@def:vector-space）。零向量和每个负向量都是唯一的，且$0\mathbf{v} = \mathbf{0}$、$c\mathbf{0} = \mathbf{0}$和$(-1)\mathbf{v} = -\mathbf{v}$由这些规则推导得出。
- 空间$\mathbb{R}^n$、$\mathbb{R}^{m \times n}$和$\mathcal{P}_n$作用于数列。任意集合$S$上的函数构成向量空间$\mathcal{F}(S)$，运算按点进行；序列是$S = \{0, 1, 2, \dots\}$的情形。
- 子空间是具有相同运算的向量空间的子集。子空间检验法：它必须包含$\mathbf{0}$，且对向量和与数乘封闭（@thm:subspace-test）。齐次线性方程的解总是构成一个子空间。
- 一组向量的张成是包含这些向量的最小子空间（@thm:span-smallest）。一个属于张成的向量可以加入这组向量，一个能被其余向量线性表示的向量可以从这组中删去，而张成不变。
- 列空间$C(A)$是$A$的列的张成，即所有$A\mathbf{x}$的集合；系统$A\mathbf{x} = \mathbf{b}$有解当且仅当$\mathbf{b}$在$C(A)$中。零空间$N(A)$是方程$A\mathbf{x} = \mathbf{0}$的解的集合。
- 消元法能找出两者：特解张成$N(A)$，消元后的$[A \mid \mathbf{b}]$的零行给出$C(A)$的方程。行变换保持$N(A)$，改变$C(A)$。
- 子空间的和$U + W$与交$U \cap W$都是子空间；但一般来说，并集不是。当每个向量只有一种方式分解时，和是直和，记作$U \oplus W$，而这当且仅当$U \cap W = \{\mathbf{0}\}$时成立（@thm:direct-sum-criterion）。
- 一个域是具有通常加法、乘法和除法规则的数系。向量空间、消元以及本章的结果适用于任何域，例如$\mathbb{Q}$、$\mathbb{C}$或$\mathbb{F}_2$。
- 汉明码是$\mathbb{F}_2$上的一个$3 \times 7$矩阵的零空间。收到码字的校验子是单个错误位置处$H$的列，所以可以纠正一个错误。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{P}_n$ | 次数至多为$n$的多项式构成的向量空间 | @sec:examples |
| $\mathcal{P}$ | 所有多项式的向量空间 | @sec:examples |
| $\mathcal{F}(S)$ | 从集合$S$到$\mathbb{R}$的函数构成的向量空间 | @sec:examples |
| $C(A)$ | $A$的列空间，即它的列的张成 | @sec:column-and-null-space |
| $N(A)$ | $A$的零空间，即$A\mathbf{x} = \mathbf{0}$的解 | @sec:column-and-null-space |
| $U + W$ | 两个子空间的和 | @sec:subspace-sums |
| $U \cap W$ | 两个子空间的交集 | @sec:subspace-sums |
| $U \oplus W$ | 两个子空间的直和 | @sec:subspace-sums |
| $\mathbb{Q}$ | 有理数域 | @sec:other-fields |
| $\mathbb{F}_2$ | 由两个元素 0 和 1 构成的域，其中$1 + 1 = 0$ | @sec:other-fields |
