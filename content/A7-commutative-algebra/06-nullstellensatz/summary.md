---
title: 本章小结
---

- 关于$k$的仿射代数是$k$（@thm:nlst-zariski）的有限扩张。因此，仿射代数的极大理想拉回后仍是极大理想（@prop:nlst-residue-fields）。
- 在代数闭域上，$k[x_1, \dots, x_n]$的最大理想是$\mathfrak{m}_a$，且无零点的系统具有证书$1 = \sum g_i f_i$（@thm:nlst-weak）。在任意域上，零点位于$\overline{k}^n$，而证书的系数在$k$（@cor:nlst-any-field）。
- $f \in \operatorname{rad}(J)$当且仅当$1 \in (J, 1 - tf)$，这由 Rabinowitsch 技巧得到（@lem:nlst-rabinowitsch）。所以在代数闭域上$I(V(J)) = \operatorname{rad}(J)$（@thm:nlst-strong）。
- 根理想对应于仿射簇，素理想对应于不可约簇，极大理想对应于点（@prop:nlst-varieties）。
- 每个仿射代数$A \neq 0$都是多项式环$k[y_1, \dots, y_d]$上的有限代数（@prop:nlst-finite-field-normalization）。当$k$无限时，$y_j$可以取生成元的线性组合（@thm:nlst-noether-normalization）。
- 仿射整环的维数等于其分式域的超越次数，并且所有极大的素理想链都具有这个长度（@thm:nlst-dimension）。特别地，$\dim k[x_1, \dots, x_n] = n$（@cor:nlst-polynomial-dimension）。
- 在仿射整环中，$\operatorname{ht}\mathfrak{p} + \dim A/\mathfrak{p} = \dim A$（@prop:nlst-catenary）。
- 在雅各布森环中，每一个素理想都是极大理想的交集。一个关于雅各布森环的有限生成代数仍是雅各布森环（@prop:nlst-jacobson），且$\mathbb{Z}[x_1, \dots, x_n]$的剩余域是有限的（@prop:nlst-z-residue）。
- 当$n \geq 2$时，对于$n$个变量中次数至多为$d$、且在$\overline{k}^n$中没有公共零点的多项式组，存在一个满足$\deg(g_i f_i) \leq \max(3, d)^n$的证书（@eq:nlst-kollar）。有时需要达到$d^n$的度数（@ex:nlst-degree，@exr:nlst-degree-three）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V(J)$ | $J$中多项式在$k^n$中的公共零点 | @sec:nlst-opening |
| $k[a_1, \dots, a_n]$ | $k$上由$a_1, \dots, a_n$生成的仿射代数 | @sec:nlst-zariski |
| $\mathfrak{m}_a$ | 点 $a$ 的最大理想 $(x_1 - a_1, \dots, x_n - a_n)$ | @sec:nlst-weak |
| $\overline{k}$ | $k$的一个代数闭包 | @sec:nlst-weak |
| $I(X)$ | 在$X$上取值为零的多项式的理想 | @sec:nlst-strong |
| $k[X]$ | 仿射簇$X$的坐标环 | @sec:nlst-strong |
