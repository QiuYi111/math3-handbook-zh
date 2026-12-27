---
title: 本章小结
---

- $\mathbb{R}^n$中的格是$\mathbb{R}^n$的一个基的所有整数线性组合构成的集合。两个基之间相差一个行列式为$\pm1$的整数矩阵，因此余体积是良定义的（@prop:geon-bases）。
- 格是张成$\mathbb{R}^n$的离散子群（@thm:geon-discrete）。指数为$m$的子格的余体积是原来的$m$倍（@prop:geon-index）。
- 体积大于一个基本区域的集合包含两个点，其差在格中（@lem:geon-blichfeldt）。
- 体积大于$2^n\operatorname{covol}(\Lambda)$的有界凸对称集包含一个不同于$0$的格点（@thm:geon-minkowski）。对于紧集，等于该值也足够（@cor:geon-compact）。
- 该定理证明了关于两个平方数和四个平方数的定理（@prop:geon-squares），解决了线性形式的不等式（@prop:geon-linear-forms），并用同一分母的分数近似若干个数（@cor:geon-dirichlet）。
- $K$的所有嵌入合在一起，使每个非零理想$\mathfrak{a}$成为一个格，其余体积为$2^{-r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a}$（@thm:geon-covolume）。
- 如果这些界的乘积足够大（@prop:geon-box），那么$\mathfrak{a}$中存在元素，其每个嵌入都不超过给定的界。
- 每个非零理想都包含一个$\alpha \neq 0$，满足$\lvert\operatorname{N}(\alpha)\rvert \leq M_K\operatorname{N}\mathfrak{a}$（@thm:geon-small-element）。在虚二次域中，约化一个基可找到具有最小这种范数的元素（@alg:geon-short）。
- $\lvert d_K \rvert \geq \pi^n/4$，所以除$\mathbb{Q}$外，每个数域都有分歧素数（@thm:geon-ramified-prime）。
- 对每个$X$，满足$\lvert d_K \rvert \leq X$的数域只有有限多个（@thm:geon-hermite）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Lambda$ | $\mathbb{R}^n$中的一个格 | @sec:geon-lattices |
| $\operatorname{covol}(\Lambda)$ | $\Lambda$的余体积，即一个基本区域的体积 | @sec:geon-lattices |
| $P$ | 格的基所对应的基本区域 | @sec:geon-lattices |
| $j_K$ | $K$在$\mathbb{R}^n$中的标准嵌入 | @sec:geon-embedding |
| $B_{r_1,r_2}(t)$ | 满足所有嵌入的绝对值之和不超过$t$的体 | @sec:geon-bodies |
| $M_K$ | $K$ 的闵可夫斯基界 | @sec:geon-bound |
