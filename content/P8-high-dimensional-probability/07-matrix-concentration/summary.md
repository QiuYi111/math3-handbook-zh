---
title: 本章小结
---

- $A \preceq B$ 表示 $B - A$ 是半正定的。对数和 $-A^{-1}$ 保持这个顺序（@thm:mci-log-monotone），但平方和指数函数不保持这个顺序。对每个递增的 $f$，$f(A)$ 的迹都保持这个顺序（@prop:mci-trace-monotone）。
- $\operatorname{tr} e^{A+B} \le \operatorname{tr}(e^A e^B)$ 对对称矩阵成立（@thm:mci-golden-thompson），但不适用于三个因素。
- $\operatorname{tr} e^{H + \log A}$ 关于 $A$ 是凹的（@thm:mci-lieb）。因此，$e^{X_i}$ 的均值可以整体放入迹中（@thm:mci-master）。
- 伯恩斯坦（@thm:mci-bernstein）、辛钦（@thm:mci-khinchin）和切尔诺夫（@thm:mci-chernoff）不等式对矩阵成立，且需考虑维度因素。方差是$\sum_i \mathbb{E} X_i^2$的范数。
- 范数的均值至多为 $\sigma \sqrt{2 \log(2n)} + \frac M3 \log(2n)$（@cor:mci-expectation）。对角矩阵可能需要对数因子，而完整的高斯矩阵不需要。在尾部估计中，有效秩可以替代 $n$（@thm:mci-intrinsic）。
- 用途：随机图的邻接矩阵（@prop:mci-graph）、由其若干项构成的乘积（@prop:mci-product），以及由其部分元素构成的低秩矩阵（@prop:mci-completion）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f(A)$ | 特征向量为 $A$ 的特征向量、特征值为 $f(\lambda_i)$ 的矩阵 | @sec:mci-opening |
| $A \preceq B$ | $B - A$ 是半正定的 | @sec:mci-order |
| $D(A \Vert B)$ | 矩阵的相对熵 | @sec:mci-lieb |
| $\sigma$ | $\sum_i \mathbb{E} X_i^2$ 的范数的平方根；对符号变量，为 $\sum_i A_i^2$ 的范数的平方根 | @sec:mci-bernstein |
| $M$ | 对所有范数 $\lVert X_i \rVert$ 的一个界 | @sec:mci-bernstein |
| $\mu_+$, $\mu_-$ | $\mathbb{E} S$的最大和最小特征值 | @sec:mci-bernstein |
| $r(V)$ | 有效秩 $\operatorname{tr} V/\lVert V \rVert$ | @sec:mci-logarithm |
