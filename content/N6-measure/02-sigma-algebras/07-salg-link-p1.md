---
title: 链接：直线与平面上的概率
---

本节证明三个结论，这些结论在 P1 中已陈述，并留待本卷证明。后面的章节不依赖本节。

## 直线与平面上的概率 {#sec:salg-probability link=P1}

P1 的概率空间$(\Omega, \mathcal{F}, \mathbb{P})$（@def:probability-space）是满足$\mathbb{P}(\Omega) = 1$的测度空间，其事件σ代数（@def:sigma-algebra）是@def:salg-sigma-algebra意义下的σ代数。因此本章的一切内容也适用于概率情形。特别地，唯一性定理给出了 P1 留待证明的三个结论的证明。

第一个是@thm:uniform-interval-exists的唯一性部分：满足$\mathbb{P}([c, d]) = d - c$、对所有$0 \le c \le d \le 1$成立的$\mathcal{B}([0, 1])$上的概率$\mathbb{P}$至多有一个。$[0, 1]$中的闭区间，连同$\emptyset$，构成一个π系统，它包含$[0, 1]$。它们生成$\mathcal{B}([0, 1])$：$[0, 1]$中的开集是可数个在$[0, 1]$中开的区间的并，而每个这样的区间又是可数个闭区间的并。两个这样的概率在这个π系统上一致，因此由@thm:salg-uniqueness得它们相等。第三章证明这样的概率存在。

第二个是@thm:rv-uniqueness：$\mathcal{B}(\mathbb{R})$上的两个概率$\mu$和$\nu$，如果对所有$x$有$\mu((-\infty, x]) = \nu((-\infty, x])$，则它们相等。这是@cor:salg-line的第二个结论。用 P1 的话说，分布函数决定分布（@def:distribution），正如@fig:salg-uniqueness的右图所示。

第三个是@thm:jd-joint-cdf-determines，针对具有联合分布函数$F_{X,Y}$（@def:joint-cdf）的随机向量$(X, Y)$。象限$Q(x, y) = (-\infty, x] \times (-\infty, y]$构成一个π系统，因为$Q(x, y) \cap Q(x', y') = Q(\min(x, x'), \min(y, y'))$。它们生成$\mathcal{B}(\mathbb{R}^2)$。每个象限都是闭的，所以是博雷尔集。反过来，对$a < b$和$c < d$，
$$ (a, b] \times (c, d] = \big(Q(b, d) \setminus Q(a, d)\big) \setminus \big(Q(b, c) \setminus Q(a, c)\big) , $$
所以盒子属于由象限生成的σ-代数，因而$\mathcal{B}(\mathbb{R}^2)$也属于该σ-代数，依据@prop:salg-dyadic。联合分布$B \mapsto \mathbb{P}((X, Y) \in B)$是定义在$\mathcal{B}(\mathbb{R}^2)$上的概率。它在$Q(x, y)$上的取值为$F_{X,Y}(x, y)$。因此，具有相同联合分布函数的两个随机向量具有相同的联合分布，依据@thm:salg-uniqueness。

最后一个结论涉及分组独立的变量。P1 只对离散变量证明了下一条结论，并在@prop:jd-functions-independent之后指出，一般情形由唯一性定理可得。以下是证明。

设$X_1, \dots, X_n$是独立随机变量（@def:independent-random-variables），令$1 \le k < n$，并令$V = (X_1, \dots, X_k)$和$W = (X_{k+1}, \dots, X_n)$。首先，对每个博雷尔集$B \subseteq \mathbb{R}^k$，$\{V \in B\}$是一个事件。事实上，满足$\{V \in B\} \in \mathcal{F}$的集合$B$构成σ代数，因为$\{V \in B^c\} = \{V \in B\}^c$和$\{V \in \bigcup_j B_j\} = \bigcup_j \{V \in B_j\}$。它包含每个盒子，因为$\{V \in (a_1, b_1] \times \dots \times (a_k, b_k]\} = \bigcap_i \{a_i < X_i \le b_i\}$，于是由@prop:salg-dyadic它包含$\mathcal{B}(\mathbb{R}^k)$。

现在我们证明
$$ \mathbb{P}(V \in B, \ W \in C) = \mathbb{P}(V \in B) \, \mathbb{P}(W \in C) $$
对所有博雷尔集$B \subseteq \mathbb{R}^k$和$C \subseteq \mathbb{R}^{n-k}$成立。对于$\mathbb{R}$的博雷尔集的乘积$B = B_1 \times \dots \times B_k$和$C = B_{k+1} \times \dots \times B_n$，这就是独立性的乘积公式。我们三次使用它：对所有$n$成立；取$B_i = \mathbb{R}$为$W$中各分量的指标，再取为$V$中各分量的指标。博雷尔集的乘积在$\mathbb{R}^k$中构成一个π系统，因为$(B_1 \times \dots \times B_k) \cap (B_1' \times \dots \times B_k') = (B_1 \cap B_1') \times \dots \times (B_k \cap B_k')$。它包含$\mathbb{R}^k$和盒子，从而生成$\mathcal{B}(\mathbb{R}^k)$。

第一步：固定一个乘积$C$。两个函数$B \mapsto \mathbb{P}(V \in B, W \in C)$和$B \mapsto \mathbb{P}(V \in B) \, \mathbb{P}(W \in C)$是$\mathcal{B}(\mathbb{R}^k)$上的有限测度。它们在乘积上一致，也在$\mathbb{R}^k$上一致。由@thm:salg-uniqueness，它们对所有博雷尔集$B$一致。

第二步：固定一个博雷尔集$B \subseteq \mathbb{R}^k$。由第一步，两个测度$C \mapsto \mathbb{P}(V \in B, W \in C)$和$C \mapsto \mathbb{P}(V \in B) \, \mathbb{P}(W \in C)$在$\mathbb{R}^{n-k}$的博雷尔集的乘积上一致，因此对所有博雷尔集$C$一致。

最后，设$G : \mathbb{R}^k \to \mathbb{R}$和$H : \mathbb{R}^{n-k} \to \mathbb{R}$是函数，使得对每个博雷尔集$D \subseteq \mathbb{R}$，$G^{-1}(D)$和$H^{-1}(D)$都是博雷尔集，例如连续函数。那么$\{G(V) \in D\} = \{V \in G^{-1}(D)\}$，对$H$同样成立，所以$G(V)$和$H(W)$独立。这就是@prop:jd-functions-independent的分组结论，只是不带“离散”二字。第四章把这样的$G$和$H$称为博雷尔可测函数，P3 用同样的两步处理独立的σ代数。
