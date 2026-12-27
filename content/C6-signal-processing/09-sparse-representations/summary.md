---
title: 本章小结
---

- 含$k$项的最佳逼近保留绝对值最大的$k$个分量（@def:sprs-sparse）。其误差至多为$\frac{\lVert x \rVert_1}{2\sqrt k}$（@thm:sprs-stechkin）。
- 对于带有跳跃和利普希茨片段的函数，哈尔误差至多为$\frac1k$量级，傅里叶误差为$k^{-1/2}$量级（@prop:sprs-piecewise）。
- 在$N$个标准正态变量中，最大值很少超过$\sqrt{2 \log N}$（@prop:sprs-largest-noise）。在这一水平上做阈值处理，其平均误差至多是$2 \log N + 1$倍的$\sigma^2$与最优误差之和（@thm:sprs-oracle，@alg:sprs-denoise）。
- 冗余字典为每个向量提供多种表示（@def:sprs-dictionary）。非零项少于 spark 一半的表示是唯一最稀疏的表示，且 spark 至少为$1 + \frac1\mu$（@def:sprs-spark，@def:sprs-coherence，@thm:sprs-uniqueness）。韦尔奇界从下方限制了相干性（@prop:sprs-welch）。
- 在两个正交归一基底下，一个非零向量具有$pq \ge \frac1{\mu^2}$和$p + q \ge \frac2\mu$（@thm:sprs-uncertainty）。
- 一个能为每种矩阵找出最稀疏解的程序，也能解决精确覆盖问题（@prop:sprs-exact-cover）。
- 当$k < \frac12(1 + \frac1\mu)$时，正交匹配追踪在$k$步内找到$x$（@def:sprs-pursuit，@alg:sprs-pursuit，@thm:sprs-pursuit），且基追踪的唯一解是$x$（@def:sprs-basis-pursuit，@thm:sprs-basis-pursuit）。对偶证书证明这对一个$x$成立（@prop:sprs-dual-certificate）。
- 字典学习交替进行稀疏编码和最小二乘。其误差永远不会增加，极限值取决于初始值（@alg:sprs-dictionary-learning，@prop:sprs-dictionary-learning）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{supp} x$ | 向量的支撑，即非零分量的索引集合 | @sec:sprs-opening |
| $\lVert x \rVert_0$ | $x$的非零项个数 | @sec:sprs-opening |
| $\sigma_k(x)$ | 用$k$个非零项逼近$x$的最佳逼近误差；下标1在外面时，表示1-范数下的误差 | @sec:sprs-opening |
| $S_\lambda$ | 在水平 $\lambda$ 上的软阈值化 | @sec:sprs-denoising |
| $\operatorname{spark}(A)$ | $A$ 的最小依赖列数 | @sec:sprs-dictionary |
| $\mu(A)$ | $A$的互相干性 | @sec:sprs-dictionary |
| $A_S$, $x_S$ | $A$ 的列以及 $x$ 的元素，其索引由 $S$ 给出 | @sec:sprs-hardness |
| $\lVert M \rVert_F$ | 矩阵的弗罗贝尼乌斯范数 | @sec:sprs-learning |
