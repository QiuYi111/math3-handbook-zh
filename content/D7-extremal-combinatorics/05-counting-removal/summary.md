---
title: 本章小结
---

- 一组三元组，若任意6个点中都不含其中3个，则至多删去$\frac{n}{4}$个三元组后，它就是线性的。它的三元组是某个图的三角形，且该图的每条边恰好属于一个三角形（@lem:rmvl-linear和@prop:rmvl-triangles）。
- 模奇数的剩余类集合$A$（模$m$）若不含三项等差数列，则在$3m$个点上给出$m \lvert A \rvert$个这样的三元组（@prop:rmvl-construction）。
- 三个密度至少为$2 \varepsilon$的正则对包含许多三角形；若$\varepsilon$与这些密度相比很小，则其数量几乎与随机图相同（@lem:rmvl-triangle-counting）。对于一般图，$H$的计数与随机图相差至多为$\varepsilon \, e(H)$乘以全部元组数（@thm:rmvl-counting）。
- 若$\varepsilon$与$d^{\Delta(H)}$相比很小，正则对包含$H$的副本；这对大的$H$也成立（@lem:rmvl-embedding）。
- 至多含$\delta n^h$个$H$副本的图，至多删除$\varepsilon n^2$条边就能变成不含$H$的图（三角形用@thm:rmvl-triangle-removal，所有$H$用@thm:rmvl-graph-removal）。数$\delta$不能是$\varepsilon$的幂（@ex:rmvl-power）。
- $f(n; 6, 3) = o(n^2)$（@thm:rmvl-ruzsa-szemeredi），但贝伦德的集合对每个$\gamma > 0$和所有大的$n$给出超过$n^{2 - \gamma}$个三元组（@prop:rmvl-lower）。
- 网格的稠密子集含有角点（@thm:rmvl-corners），由此得到罗特定理$r_3(n) = o(n)$（@cor:rmvl-roth）。
- 不含$H$且边数接近$t_r(n)$的图，其中$\chi(H) = r + 1$，是接近$T_r(n)$的（@thm:rmvl-stability）。
- $\operatorname{ex}(n, H) = t_r(n)$对所有大的$n$成立，当且仅当$H$有一条关键边（@thm:rmvl-critical）。奇圈和带奇外圈的轮图是例子。
- 固定数目的随机顶点能把不含三角形的图和距其$\varepsilon$远的图区分开（@thm:rmvl-tester）。边数也可以检验，但只允许双侧误差（@prop:rmvl-sample和@exr:rmvl-edge-test）。
- 使用较小数值的搜索对$n \le 24$找到$r_3(n)$，例如$r_3(9) = 5$和$r_3(24) = 10$（@alg:rmvl-progression-free）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f(n; v, e)$ | 在$n$个点上，任意至多$v$个点中都不含其中$e$个的这类三元组的最大数目 | @sec:rmvl-opening |
| $G_S$ | $S$的三元组构成的图 | @sec:rmvl-opening |
| $r_3(n)$ | $\{1, \dots, n\}$中不含三项等差数列的最大子集的大小 | @sec:rmvl-ruzsa-szemeredi |
| $[n]^2$ | 点$(x, y)$的网格，其中$1 \le x, y \le n$ | @sec:rmvl-corners |
| $K_r^+(t)$ | 图$K_r(t)$，在一个部分内多一条边 | @sec:rmvl-critical |
