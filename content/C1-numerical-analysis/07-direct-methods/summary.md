---
title: 本章小结
---

- 消去法计算$PA = LU$需$\frac{2}{3} n^{3}$次浮点运算，用因子求解每个方程组需$2n^{2}$次（@prop:dls-flops）。前向代入和后向代入（@def:dls-forward-substitution）逐元素后向稳定，满足$\lvert \Delta L \rvert \le \gamma_n \lvert L \rvert$（@thm:dls-triangular-backward）。切勿为求解方程组而形成$A^{-1}$。
- 部分主元化使每个乘数的大小至多为1。主元增长因子$\rho_n$（@def:dls-growth-factor）仍可能达到$2^{n - 1}$（@prop:dls-growth-bound），但对于随机矩阵，它大约增长为$\sqrt{n}$。完全主元化具有更小的最坏情况，且很少需要使用。
- 威尔金森定理：计算得到的解满足 $(A + \Delta A)\hat{x} = b$ 与 $\lvert \Delta A \rvert \le \gamma_{3n} P^{\mathsf T} \lvert \hat{L} \rvert \lvert \hat{U} \rvert$（@thm:dls-wilkinson），且在各种范数下满足 $\lVert \Delta A \rVert_\infty \le \gamma_{3n} n^{2} \rho_n \lVert A \rVert_\infty$（@cor:dls-normwise）。前向误差大约是后向误差的 $\kappa(A)$ 倍。残差小并不能说明误差小。
- 当$\kappa(A)$倍的后向误差低于$\frac{1}{2}$时，迭代精炼（@def:dls-refinement）收敛，收敛极限由残差的精度（@thm:dls-refinement）决定。当残差用双倍精度算出时，它给出工作精度下的解。
- 乔列斯基分解无需选主元，其后向误差以$\gamma_{n + 1} \sqrt{a_{ii} a_{jj}}$为界（至多相差接近 1 的因子）（@thm:dls-cholesky-stable）。LU 分解保持带状矩阵的带宽（@def:dls-band，@prop:dls-band-lu）；严格对角占优矩阵无需选主元，并满足$\rho_n \le 2$（@def:dls-diagonally-dominant，@thm:dls-diagonal-dominance）。托马斯算法求解三对角方程组需$8n - 7$次浮点运算（@prop:dls-thomas）。
- 稀疏矩阵通过其非零元素进行存储，例如采用压缩行格式。消元会产生填充（@def:dls-fill-in）：在矩阵的图中，消除一个顶点会将它的所有邻居连接起来（@prop:dls-graph-elimination）。未知数的排列顺序决定了填充情况，而最小度顺序可以减少填充。
- 正则方程使条件数平方（@prop:dls-normal-equations-condition），即使矩阵满秩也可能失效。Householder QR 方法是向后稳定的，当残差较小时，其误差约为 $\kappa_2(A) u$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\rho_{n}$ | 消元过程中矩阵阶数为$n$时的主元增长因子 | @sec:dls-pivoting |
| $\gamma_{n}$ | 一个界定了$n$个舍入因子乘积的常数$nu/(1 - nu)$ | @sec:dls-lu |
| $\kappa(A)$ | 可逆矩阵的条件数 | @sec:dls-backward |
