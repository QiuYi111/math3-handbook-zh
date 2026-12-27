---
title: 本章小结
---

- 一条直线截抛物线$y = x^2$，得到$2$维的$k$上的环。切线给出$k[x]/(x^2)$，其中不为$0$的函数只能取$0$值（@ex:lrs-parabola，@pit:lrs-values）。
- 在满足有限交集封闭性的基上定义的层可延拓为一个具有相同茎的层。态射也可延拓（@thm:lrs-basis）。
- 若各重叠部分上的同构满足上循环条件，则覆盖中各集合上的层可粘合（@thm:lrs-glue-sheaves）。在覆盖的每个集合上都同构的两个层，未必整体同构（@ex:lrs-twisted）。
- 截面的支撑是闭的（@prop:lrs-support）。
- $f^{-1}\mathcal{G}$在$x$处的茎是$\mathcal{G}_{f(x)}$，所以$f^{-1}$是精确的。直接像$f_\ast$是左精确的，且对闭子集的包含成立（@prop:lrs-exact）。
- 局部环空间是带有环层的空间，其所有茎都是局部环。态射把在$f(x)$处取值为$0$的函数拉回为在$x$处取值为$0$的函数（@prop:lrs-vanish）。
- 局部环空间及其态射沿开集粘合（@thm:lrs-glue-spaces，@prop:lrs-glue-morphisms）。
- 集合$X_f$是函数$f$有反函数（@prop:lrs-invertible）的最大开集。
- $\Gamma(X, \mathcal{O}_X)$的幂等元对应于$X$的开闭子集（@prop:lrs-idempotents）。
- 在有限空间中，某个开集上的截面是矩阵的核（@alg:lrs-sections）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $k[\varepsilon]$ | 环$k[x]/(x^2)$，其中$\varepsilon$是$x$的类 | @sec:lrs-opening |
| $\Gamma(U, \mathcal{F})$ | $\mathcal{F}$在$U$上的截面 | @sec:lrs-basis |
| $s_x$ | 截面$s$在$x$处的芽 | @sec:lrs-basis |
| $\{s, \eta\}$ | 具有闭点 $s$ 和开点 $\eta$ 的空间 | @sec:lrs-basis |
| $\varphi_{ij}$ | 将片段 $i$ 映射到片段 $j$ 的同构 | @sec:lrs-gluing |
| $\mathcal{T}$ | 圆上$\underline{\mathbb{Z}}$的扭形式 | @sec:lrs-gluing |
| $\operatorname{supp} s$ | $s$的支集 | @sec:lrs-gluing |
| $\mathcal{O}_X$，$\mathcal{O}_{X,x}$ | 结构层，及其在$x$处的茎 | @sec:lrs-ringed |
| $f^\flat$，$f^\flat_x$ | 态射$f$的拉回，及其在茎上的映射 | @sec:lrs-ringed |
| $\mathcal{C}_X$ | 连续实值函数的层 | @sec:lrs-ringed |
| $\mathfrak{m}_x$, $\kappa(x)$ | $\mathcal{O}_{X,x}$的最大理想，及其剩余域，包含值 $h(x)$ | @sec:lrs-local |
| $X_f$ | 满足$f(x) \ne 0$的点$x$构成的开集 | @sec:lrs-values |
| $U_x$ | 有限空间中$x$周围的最小开集 | @sec:lrs-computing |
| $r_{xy}$ | 从$U_x$到$U_y$的限制矩阵 | @sec:lrs-computing |
