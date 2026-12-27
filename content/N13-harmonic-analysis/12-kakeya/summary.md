---
title: 本章小结
---

- 贝西科维奇集的测度为$0$，并且包含每个方向上的单位线段（@def:hkk-besicovitch-set）。在$\mathbb{R}^2$中存在紧的这样的集合（@thm:hkk-besicovitch），它们在$\mathbb{R}^n$中与立方体的乘积也同样存在。
- 佩龙的树把三角形的细小部分$2^k$拼合起来。它的面积至多为三角形的$\alpha^{2k} + 2(1 - \alpha)$倍（@thm:hkk-perron），并且各部分在其顶点处的反射互不相交（@lem:hkk-reach）。
- 对每个$\varepsilon > 0$（@thm:hkk-needle），针都可以在面积小于$\varepsilon$的集合中转动，但不能在测度为$0$的集合中转动。
- 在所有方向的矩形上取的最大函数在$L^p$上无界，当$p < \infty$时（@thm:hkk-rectangles）。
- 平面中的凯凯亚最大函数在$L^2$上的范数至多为$C (\log \frac1\delta)^{1/2}$，当$\delta \le \frac12$时（@thm:hkk-cordoba）。因此，包含每个方向上单位线段的平面集合维数为$2$（@thm:hkk-davies）。
- 球在$\mathbb{R}^n$、$n \ge 2$中的指示函数是$L^p$乘子，当且仅当$p = 2$（@thm:hkk-fefferman）时成立。证明先从球出发，推广到所有方向的半平面（@lem:hkk-meyer），再推广到树结构。
- 在$\mathbb{R}^n$中，灌木给出维数$\frac{n+1}{2}$（@thm:hkk-bush）。该猜想是维数$n$（@def:hkk-conjecture）。由限制猜想（@prop:hkk-restriction-kakeya）可得其盒计数维数。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\alpha$, $\alpha_k$ | 树的步长之比，以及最佳相等比 | @sec:hkk-perron |
| $V_j$, $R_j$ | $T_j$的顶点以及$T_j$关于它的反射 | @sec:hkk-perron |
| $E_\delta$ | $E$ 的闭合 $\frac\delta2$ 邻域 | @sec:hkk-maximal |
| $T_\delta^e(a)$ | 长度为$1$、宽度为$\delta$的管子围绕$a$在$e$方向上 | @sec:hkk-maximal |
| $K_\delta f$ | Kakeya 最大函数 | @sec:hkk-maximal |
| $P_v$ | 符号为$1_{\{\xi \cdot v > 0\}}$的算子 | @sec:hkk-ball |
