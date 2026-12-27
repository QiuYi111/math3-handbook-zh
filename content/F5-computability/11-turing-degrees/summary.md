---
title: 本章小结
---

- 彼此归约的集合构成一个度。m-度是部分有序的，合取$A \oplus B$给出最小上界，而$\deg_m(K)$是最大的可枚举 m-度（@def:tdeg-m-degree，@prop:tdeg-m-order）。
- 一个创造性集合是一个可枚举集合，其补集是生成的。$K$ 以及包含 $\mathsf{Q}$ 的任何一致的可枚举理论的定理都是创造性的（@def:tdeg-creative、@prop:tdeg-k-creative、@prop:tdeg-theory-creative）。
- 兰兰：创造性集合是$1$-完全的，而$1$-等价集合在可计算意义下是相互同构的，通过来回构造法实现。因此，每一个创造性集合都是$K$（@thm:tdeg-myhill-creative，@thm:tdeg-myhill-isomorphism，@prop:tdeg-creative-iso）的一个副本。
- 兰兰的简单集是可枚举的、不可判定的，且不是创造性的（@alg:tdeg-simple，@thm:tdeg-post-simple，@prop:tdeg-simple-not-creative）。
- 图灵度有一个最小元素$\mathbf{0}$，具有并运算和跃迁。每个度都是可数的，且存在不可数多个（@def:tdeg-turing-degree，@prop:tdeg-uncountable）。
- 兰兰和波斯特：具有预言$\emptyset'$的有限扩张在$\mathbf{0}'$（@thm:tdeg-kleene-post，@alg:tdeg-kleene-post）之下构建了不可比较的度。
- 兰兰与小金：一种具有有限损伤的优先构造建立了不可比较的递归可枚举度，这解决了波斯特问题（@thm:tdeg-friedberg-muchnik，@alg:tdeg-friedberg-muchnik，@prop:tdeg-finite-injury）。
- 递归可枚举度是密集的，每个高于$\mathbf{0}$的递归可枚举度都会分裂，且存在极小对（@thm:tdeg-sacks，@thm:tdeg-minimal-pair）。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A \equiv_m B$ | $A \le_m B$ 和 $B \le_m A$，m-等价 | @sec:tdeg-m-degrees |
| $A \equiv_1 B$ | $A \le_1 B$和$B \le_1 A$ | @sec:tdeg-m-degrees |
| $\deg_m(A)$ | $A$的m次度 | @sec:tdeg-m-degrees |
| $A \oplus B$ | 合并，$\{ 2x : x \in A \} \cup \{ 2x + 1 : x \in B \}$ | @sec:tdeg-m-degrees |
| $\mathrm{Thm}_T$ | $T$定理的编号 | @sec:tdeg-creative |
| $W_{e, s}$ | $x < s$ 上 $P_e$ 在 $s$ 步内停止 | @sec:tdeg-simple |
| $\deg(A)$ | $A$ 的图灵度 | @sec:tdeg-degrees |
| $\mathbf{0}$, $\mathbf{0}'$ | $\emptyset$的度数与$\emptyset'$的度数 | @sec:tdeg-degrees |
| $\mathbf{a} \vee \mathbf{b}$ | 两个次数的并 | @sec:tdeg-degrees |
| $\varphi^\tau_e$ | 带预言程序的偏函数$e$，对应字符串$\tau$的答案 | @sec:tdeg-degrees |
| $\varphi^Y_e(x)[s]$ | 带预言$Y$的预言程序$e$在$x$上运行至多$s$步 | @sec:tdeg-friedberg-muchnik |
