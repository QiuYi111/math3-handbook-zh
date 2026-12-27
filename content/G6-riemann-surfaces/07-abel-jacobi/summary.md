---
title: 本章小结
---

- 标准同调基满足交数$a_i \cdot b_j = \delta_{ij}$和$a_i \cdot a_j = b_i \cdot b_j = 0$。每个紧致曲面都有一个标准同调基。在$y^2 = h(x)$上，它来自$h$的根之间的线段上的回路（@prop:ajac-intersection，@def:ajac-canonical-basis，@lem:ajac-crossing，@prop:ajac-hyperelliptic-basis）。
- 对闭形式，有$\int_X \theta \wedge \eta = \sum_i (A_i(\theta) B_i(\eta) - B_i(\theta) A_i(\eta))$。对全纯的$\omega \neq 0$，数$\operatorname{Im} \sum_i \overline{A_i(\omega)} B_i(\omega)$为正（@thm:ajac-bilinear）。
- 全纯微分有一个标准正交基，满足$\int_{a_k} \omega_j = \delta_{kj}$。周期矩阵$Z_{kj} = \int_{b_k} \omega_j$是对称的，且虚部正定（@prop:ajac-normalized，@def:ajac-period-matrix，@prop:ajac-symmetric，@prop:ajac-positive，@alg:ajac-periods）。
- 周期向量在$\mathbb{C}^g$中构成格$\Lambda$。雅可比簇是复环面$\mathbb{C}^g/\Lambda$。阿贝尔-雅可比映射从基点出发对微分进行积分（@thm:ajac-lattice，@def:ajac-jacobian，@def:ajac-abel-jacobi，@prop:ajac-torus-period）。
- 阿贝尔定理：次数为$0$的除子$D$是某个函数的除子，当且仅当$A(D) = 0$。对于$g \geq 1$，阿贝尔-雅可比映射将$X$嵌入它的雅可比簇（@prop:ajac-trace，@lem:ajac-weak-solution，@thm:ajac-abel，@thm:ajac-embedding）。
- 雅可比反演：对于$g \geq 1$，雅可比簇中的每个点都可写成$A(p_1) + \dots + A(p_g)$。因此，次数为$0$的除子类构成雅可比簇（@def:ajac-symmetric-power，@prop:ajac-symmetric-power，@thm:ajac-inversion，@prop:ajac-classes）。
- 每个亏格为$1$的紧黎曼面都双全纯于环面$\mathbb{C}/\Lambda$（@thm:ajac-genus-one）。
- 黎曼 θ 函数收敛，因为$\operatorname{Im} Z$正定。它在$\mathbb{Z}^g$下是周期的，在$Z\mathbb{Z}^g$下是准周期的。在亏格为$1$时，它模格@def:ajac-theta@prop:ajac-theta-converges@prop:ajac-theta-periodicity@prop:ajac-theta-zero@alg:ajac-theta有一个单零点。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $a \cdot b$ | $H_1(X, \mathbb{Z})$中两个类的交数 | @sec:ajac-homology-basis |
| $A_i(\theta)$ | 闭形式$\theta$在循环$a_i$上的积分 | @sec:ajac-bilinear |
| $B_i(\theta)$ | 闭形式$\theta$在循环$b_i$上的积分 | @sec:ajac-bilinear |
| $Z$ | 周期矩阵，满足$Z_{kj} = \int_{b_k} \omega_j$ | @sec:ajac-bilinear |
| $\Pi(c)$ | $\omega_1, \dots, \omega_g$在$c$上的积分构成的向量 | @sec:ajac-jacobian |
| $\Lambda$ | $\mathbb{C}^g$中向量$\Pi(c)$构成的格 | @sec:ajac-jacobian |
| $\operatorname{Jac} X$ | $X$的雅可比簇$\mathbb{C}^g/\Lambda$ | @sec:ajac-jacobian |
| $A(p)$，$A(D)$ | 阿贝尔-雅可比映射及其对除子的延拓 | @sec:ajac-jacobian |
| $\operatorname{Sym}^d X$ | 阶为$d$的对称幂，即次数为$d$的有效除子 | @sec:ajac-inversion |
| $\theta(z, Z)$ | 利曼θ函数 | @sec:ajac-theta |
