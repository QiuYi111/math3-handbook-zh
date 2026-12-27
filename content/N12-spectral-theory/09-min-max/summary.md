---
title: 本章小结
---

- 对于$A$自伴且有下界的情况，极小-极大值$\mu_k(A)$是位于$\Sigma = \inf \sigma_{ess}(A)$以下的特征值，依序排列，然后是$\Sigma$（@thm:mmax-min-max）。一个形式核心给出相同的值（@prop:mmax-core）。
- 形式越大，极小-极大值就越大（@cor:mmax-monotone）。$N(\lambda, A)$是使形式不超过$\lambda$的子空间的最大维数（@lem:mmax-glazman）。
- 狄利克雷切割提升特征值，而诺伊曼切割降低特征值，因此方框围住了计数函数（@thm:mmax-bracketing）。
- 瑞茨值界定了$\mu_k(A)$以上（@prop:mmax-ritz）；泰勒不等式从残差和$\mu_2(A)$的下界方面界定了$\mu_1(A)$以下（@thm:mmax-temple）。
- 氢原子有无穷多个束缚态（@thm:mmax-coulomb-infinite）。在一维情况下，弱阱$\lambda V$带有$\int V < 0$，其能量为$-(\lambda^2/4)(\int V)^2 + O(\lambda^3)$（@prop:mmax-weak-coupling）；在三维情况下，弱阱不产生束缚态。
- 雅可比旋转得到瑞茨值，赫尔米特残差给出泰勒界 $-d^2/dx^2 + x^4$（@alg:mmax-ritz，@alg:mmax-temple）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mu_k(A)$ | 第$k$个min-max值 of $A$ | @sec:mmax-principle |
| $\Sigma$ | $A$ 的本质谱的底部 | @sec:mmax-principle |
| $N(\lambda, A)$ | $A$的特征值计数函数 | @sec:mmax-consequences |
| $N_D(\lambda)$ | 盒子的狄利克雷计数函数之和 | @sec:mmax-bracketing |
| $N_N(\lambda)$ | 兰兰所研究的盒子的诺伊曼计数函数之和 | @sec:mmax-bracketing |
