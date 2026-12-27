---
title: 本章小结
---

- 集合$X$上的度量是函数$d$，满足$d(x, y) \ge 0$，仅当$x = y$时取等号，满足$d(x, y) = d(y, x)$，并满足三角不等式$d(x, z) \le d(x, y) + d(y, z)$（@def:ms-metric-space）。度量空间是带有度量的集合。由此可得反向三角不等式$|d(x, z) - d(y, z)| \le d(x, y)$（@prop:ms-reverse-triangle）。
- 一个集合可以有许多度量。平面上有$d_1$、$d_2$和$d_\infty$，且$d_\infty \le d_2 \le d_1 \le 2 d_\infty$。每个集合都有离散度量，度量空间的每个子集都是子空间，球面上有大圆距离。
- 序列空间$\ell^1$、$\ell^2$和$\ell^\infty$，以及带有一致距离的有界函数空间$B(X)$，都是度量空间（@thm:ms-cauchy-schwarz-sequences、@thm:ms-uniform-distance）。在$C[a, b]$上，两条曲线之间的面积也是一个度量。
- 汉明距离数的是两个词不同的位置个数，编辑距离是把一个字符串变成另一个字符串所需的编辑次数（@thm:ms-edit-distance）。用一张表可在与$mn$成正比的时间内算出编辑距离（@alg:ms-edit-distance）。最小距离为$2e + 1$的码能纠正$e$个错误，装箱界限制了码的大小（@thm:ms-packing-bound）。
- $\mathbb{Q}$上的$p$进距离$|x - y|_p$是超度量。在超度量空间中，每个三角形都是等腰三角形，球上的每个点都是球的中心，两个球要么不相交，要么一个包含另一个（@thm:ms-ultrametric-balls）。
- 开球和闭球$B(x, r)$和$\overline{B}(x, r)$形状多样。若一个集合包含在某个球内，则它是有界的，这恰好等价于它有有限的直径。一点到一集合的距离$d(x, A)$满足$|d(x, A) - d(y, A)| \le d(x, y)$（@prop:ms-distance-to-set-lipschitz）。
- 等距映射是保持距离的满射。$\mathbb{R}$上的等距映射是$x \mapsto \pm x + c$。$X \times Y$上的乘积度量彼此可比，相差常数倍，而可比的度量有相同的集合有界（@prop:ms-product-metric）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $d(x, y)$ | 度量空间中两点之间的距离，即其度量的值；$d(x, A)$ 是点 $x$ 到集合 $A$ 的距离，即 $d(x, a)$ 在 $a$ 属于 $A$ 上的下确界 | @sec:ms-metric-spaces |
| $\ell^p$ | 实数序列 $x$ 构成的空间，其中 $\sum_k \lvert x_k \rvert^p$ 有限，配备 $p$-范数；$\ell^\infty$ 是有界序列的空间 | @sec:ms-function-spaces |
| $d_H(u, v)$ | 同长度两个词的汉明距离，即它们不同的位置个数 | @sec:ms-hamming |
| $d_E(s, t)$ | 两个字符串的编辑距离，将一个字符串变为另一个字符串所需的最少插入、删除和替换操作数 | @sec:ms-hamming |
| $v_p(x)$ | 非零有理数 $x$ 的 $p$-进赋值，即素数 $p$ 在 $x$ 中的指数 | @sec:ms-p-adic |
| $\lvert x\rvert_p$ | 有理数$x$的$p$进绝对值：当$x \ne 0$时等于$p^{-v_p(x)}$，当$x = 0$时等于0 | @sec:ms-p-adic |
| $B(x, r)$ | 半径为$r$的点$x$周围的开球；$B(X)$是集合$X$上有界实值函数的空间，配备统一距离 | @sec:ms-balls |
| $\overline{B}(x, r)$ | 半径为$r$的点$x$的闭球（在度量空间中） | @sec:ms-balls |
| $\operatorname{diam} A$ | 一个度量空间中集合的直径 $A$ 是其内任意两点间距离的上确界 | @sec:ms-balls |
