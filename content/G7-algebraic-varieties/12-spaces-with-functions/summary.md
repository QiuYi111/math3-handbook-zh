---
title: 本章小结
---

- 带有函数的空间在每个开集上都有取值于$k$的正则函数环（@def:vspc-space）。在拟射影簇上，态射与原来相同（@prop:vspc-same-morphisms）。
- 到仿射簇$Y$的态射是环同态$k[Y] \to \mathcal{O}_X(X)$（@prop:vspc-to-affine）。每个除$0$外不含幂零元的仿射代数都是某个仿射簇的函数环，该仿射簇在同构意义下唯一，其点是极大理想（@thm:vspc-affine）。
- 把有限多个仿射片粘合起来，得到预簇（@thm:vspc-gluing）。若其对角线是闭集，则它是一个簇（@def:vspc-variety）。
- 完备簇的像是闭的且完备（@prop:vspc-complete）。完备不可约光滑曲线是射影的（@prop:vspc-curves）。
- 每一个不可约变种$X$都有一个正规化$\nu : \tilde{X} \to X$，它是从一个正规变种出发的有限映射，所有来自正规变种的主导映射都经过这个映射（@thm:vspc-normalization）。正规变种的奇点集的余维数至少为$2$，因此正规曲线是光滑的（@prop:vspc-codimension-two）。
- 有限群在仿射簇上的不变量构成一个仿射代数，它的簇就是轨道空间（@thm:vspc-quotient）。
- 线丛由过渡函数给出，满足$g_{ij}g_{jl} = g_{il}$（@prop:vspc-transition）。$\mathcal{O}(d)$在$\mathbb{P}^n$上满足$n \ge 1$的截面是次数为$d$的形式（@prop:vspc-sections）。在光滑射影曲线上，线丛的类就是除子类（@thm:vspc-picard）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Delta_X$ | 预簇$X$与自身乘积中的对角线$X$ | @sec:vspc-gluing |
| $\nu : \tilde{X} \to X$ | $X$的正规化 | @sec:vspc-normal |
| $\overline{A}$ | 整环$A$在其分式域中的整闭包 | @sec:vspc-normal |
| $A^G$ | 群$G$在环$A$中的不变量环 | @sec:vspc-quotients |
| $X/G$ | 簇$X$关于有限群$G$的商，即轨道空间 | @sec:vspc-quotients |
| $\mathcal{L}$ | 簇上的线丛 | @sec:vspc-line-bundles |
| $\mathcal{O}(d)$ | $\mathbb{P}^n$上的线丛，其截面是次数为$d$的形式 | @sec:vspc-line-bundles |
| $\mathcal{O}(D)$ | 曲线上除子$D$对应的线丛 | @sec:vspc-line-bundles |
| $\operatorname{Pic}(X)$ | $X$的皮卡群 | @sec:vspc-line-bundles |
