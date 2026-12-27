---
title: 本章小结
---

- 形式特征$\operatorname{ch} V$记录$V$的权重及其重数。它把直和变成和，把张量积变成积（@prop:wchf-character-ring），并且决定$V$在同构意义下是唯一的（@prop:wchf-character-determines）。
- 韦伊向量$\rho$是正根之和的一半，也是基本权之和（@prop:wchf-rho）。
- 分母恒等式为$\prod_{\alpha \in \Phi^+} (e^{\alpha/2} - e^{-\alpha/2}) = \sum_{w \in W} \varepsilon(w)e^{w\rho}$（@prop:wchf-denominator）。
- $U(\mathfrak{g})$的中心在最高权模上表现为标量（@prop:wchf-center-scalar）。由哈里什-钱德拉定理，$\chi_\lambda = \chi_\mu$当且仅当$\lambda + \rho$和$\mu + \rho$在$W$的同一轨道中（@thm:wchf-harish-chandra）。我们陈述了该定理，但没有证明。
- 基灵形式的卡西米尔元作用为$\lvert\lambda + \rho\rvert^2 - \lvert\rho\rvert^2$（@prop:wchf-casimir-value）。
- 弗雷德塔尔公式给出从上到下的重数（@thm:wchf-freudenthal，@alg:wchf-freudenthal）。
- 韦伊特征公式为$\operatorname{ch} L(\lambda) = A_{\lambda + \rho}/A_\rho$（@thm:wchf-character-formula）。取极限得到维数公式$\dim L(\lambda) = \prod_{\alpha \in \Phi^+} (\lambda + \rho, \alpha)/(\rho, \alpha)$（@thm:wchf-dimension，@alg:wchf-dimension）。
- 科斯坦特公式将一个重数写成$p$的值的交错和（@prop:wchf-kostant）。
- 对于张量积，将一个因子的权重加到$\mu + \rho$上，再把各点带符号反射到基本室中（@lem:wchf-tensor，@prop:wchf-tensor-sl3）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{Z}[\Lambda]$，$e^\mu$ | 权格的群环，以及权$\mu$对应的基元素 | @sec:wchf-characters |
| $\operatorname{ch} V$ | 模$V$的形式特征 | @sec:wchf-characters |
| $m_\lambda(\mu)$ | 权重$\mu$在$L(\lambda)$中的重数 | @sec:wchf-characters |
| $\rho$ | 韦伊向量，正根之和的一半 | @sec:wchf-denominator |
| $\varepsilon(w)$ | $w$的符号，即它在$E$上的行列式 | @sec:wchf-denominator |
| $A_\nu$ | 在韦伊群上对各项$\varepsilon(w) e^{w \nu}$求交错和 | @sec:wchf-denominator |
| $D$ | 韦伊分母 | @sec:wchf-denominator |
| $Z(\mathfrak{g})$ | $\mathfrak{g}$的包络代数的中心 | @sec:wchf-infinitesimal |
| $\chi_\lambda$ | 最高权为$\lambda$的最高权模的无穷小特征 | @sec:wchf-infinitesimal |
| $\mathcal{E}$ | 权重有上界的$e^\mu$形式和的环 | @sec:wchf-character-formula |
