---
title: 本章小结
---

- 在度量空间中，函数$d(x, A)/(d(x, A) + d(x, B))$的集合$\{ g < r \}$是嵌套的开集族。若一个开集族对$r < s$满足$\overline{U_r} \subseteq U_s$，并以$[0, 1]$的稠密集为指标集，它就定义了一个连续函数（@lem:ury-family）。
- 乌里松引理：正规空间中两个不相交的闭集对应一个连续函数$X \to [0, 1]$，它在一个集上取$0$，在另一个集上取$1$（@thm:ury-urysohn）。证明利用正规性为二进有理数选取开集。具有这种函数的$T_1$空间是正规的（@prop:ury-converse）。
- 在像素网格上，二进构造可以作为一个程序运行，其深度由两集合之间的间隙决定（@alg:ury-dyadic）。
- 蒂策定理：正规空间中从闭集到$[-1, 1]$的连续函数可以延拓到整个空间，且保持相同的界（@thm:ury-tietze）。证明是把上界每次缩小$\tfrac23$倍的乌里松函数相加。取值于$\mathbb{R}$和$(-1, 1)$的函数也能延拓（@thm:ury-tietze-unbounded）。
- 一个函数的支集是它不为$0$的点的集合的闭包（@def:ury-support）。正规空间的有限开覆盖可以收缩（@lem:ury-shrinking），并且存在受它支配的单位分解（@def:ury-partition-of-unity，@thm:ury-partition）。
- 拓扑流形是一个豪斯多夫且第二可数的空间，具有到$\mathbb{R}^n$的开集上的坐标图（@def:ury-manifold）。紧致流形可嵌入某个$\mathbb{R}^N$中（@thm:ury-manifold-embedding）。
- 完全正则空间用函数把点与闭集分离（@def:ury-completely-regular）。正规空间蕴含完全正则，完全正则蕴含正则，且完全正则性在子空间和乘积空间中保持（@prop:ury-hierarchy）。完全正则空间正是立方体$[0, 1]^J$的子空间（@thm:ury-cube-embedding）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{supp} f$ | 函数的支撑集 $f$ | @sec:ury-partitions |
