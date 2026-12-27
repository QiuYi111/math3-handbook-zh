---
title: 本章小结
---

- 浮点中的每一次实数运算都是精确的，相对误差至多为$u = \varepsilon_{\mathrm{mach}} / 2$（@def:nla-machine-epsilon，@eq:nla-model）。$n$个这样的因子相乘给出常数$\gamma_n = nu / (1 - nu)$（@lem:nla-gamma），而内积的误差为$\gamma_n \sum \lvert x_i y_i \rvert$（@prop:nla-dot）。
- 若一个算法的结果是距真实数据相对距离很小的某个数据的精确结果，则该算法是向后稳定的（@def:nla-backward-stable）。此时前向误差至多约为后向误差的$\kappa$倍（@eq:nla-rule）。
- Householder QR 分解是向后稳定的（@prop:nla-householder-stable）。带部分主元的消去法在增长因子$\rho_n \le 2^{n - 1}$以内是向后稳定的，而实践中该增长因子很小（@prop:nla-growth）。
- 每一个方阵都正交相似于一个上赫申伯格矩阵（@thm:nla-hessenberg），且带位移的QR步骤能保持这种形式和特征值（@thm:nla-qr-step）。
- QR 算法同时是幂法和反迭代法。使用威尔金森位移后，最后一个次对角线元素会很快趋近于 0，大约每个特征值只需两步（@alg:nla-qr）。
- Arnoldi 方法构建 Krylov 子空间的正交基$\mathcal{K}_k(A, b)$和 Hessenberg 矩阵$H_k = Q_k^{\mathsf T} A Q_k$（@def:nla-krylov-subspace，@prop:nla-arnoldi）。对于对称$A$，它变为三项 Lanczos 递推关系（@eq:nla-lanczos），其 Ritz 值最先求出极值特征值。
- 共轭梯度法在$\mathcal{K}_k(A, b)$上最小化误差的$A$-范数（@thm:nla-cg-optimal），且误差至少以$\bigl((\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)\bigr)^k$的速度下降（@eq:nla-cg-bound）。
- 一个$\ell \ge \operatorname{rank} A$维的随机样本以概率1张成$A$的范围（@prop:nla-range-exact）。再增加几个样本后，误差接近$\sigma_{k + 1}$（@eq:nla-halko），而功率步进使其更接近。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\varepsilon_{\mathrm{mach}}$ | 机器精度，1 到下一个浮点数的距离 | @sec:nla-floating-point |
| $\mathcal{K}_{k}(A, b)$ | 由$b, Ab, \dots, A^{k - 1} b$张成的Krylov子空间 | @sec:nla-krylov |
