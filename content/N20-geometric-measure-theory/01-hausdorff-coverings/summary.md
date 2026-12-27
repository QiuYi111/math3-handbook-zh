---
title: 本章小结
---

- 本书所用的测度 $\mathcal{H}^s$ 是 N6 的测度乘以 $\omega_s 2^{-s}$（@def:hcov-hausdorff）。用球覆盖，至多多出因子 $2^s$（@prop:hcov-spherical）。
- 斯坦纳对称化保持体积，且不增大直径（@lem:hcov-steiner）。因此，在直径相同的所有集合中，球的体积最大（@thm:hcov-isodiametric）。所以，在 $\mathbb{R}^n$ 上有 $\mathcal{H}^n(A) = \mathcal{S}^n(A) = |A|$（@thm:hcov-lebesgue）。
- 设有一族闭球，半径有界，球心位于有界集合 $A$ 中，且 $A$ 的每一点处至少有一个这样的球。从这族闭球中可以取出 $9^n$ 族互不相交的球，它们一起覆盖 $A$（@thm:hcov-besicovitch）。所以，任意集合除 Radon 测度的一个零测集外，都可以被小的互不相交的球填满（@thm:hcov-fill-radon）。
- 导数 $D_\mu \nu$ 在 $\mu$ 意义下几乎处处存在，且它是 $\nu$（@thm:hcov-differentiation）绝对连续部分的密度。几乎每一个点都是勒贝格点（@cor:hcov-lebesgue-points）。
- 在 $A$ 上，上密度 $\ge t$ 可推出 $\mu(A) \ge t \, \mathcal{H}^s(A)$；上密度 $\le t$ 可推出 $\mu(A) \le 2^s t \, \mathcal{H}^s(A)$（@thm:hcov-density-comparison）。
- 若集合的测度局部有限，则上密度在其几乎所有点处介于 $2^{-s}$ 与 $1$ 之间（@cor:hcov-density-bounds）。对于容度，下界对每个集合都成立（@prop:hcov-content-density）。
- 向量雷东测度是单位向量场乘以其总变分（@prop:hcov-polar）。它等同于在$C_c(\Omega; \mathbb{R}^N)$上的局部有界泛函（@thm:hcov-vector-riesz）。
- 局部界给出一个弱*收敛的子序列（@thm:hcov-weak-compactness）。取极限时，变分可能丢失，但不会增加（@prop:hcov-weak-limits）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\omega_n$ | 单位球在$\mathbb{R}^n$中的体积 | @eq:hcov-omega |
| $\mathcal{H}^s$ | 豪斯多夫测度：对 $(\operatorname{diam} U_j)^s$ 之和乘以常数 $\omega_s 2^{-s}$，使得 $\mathcal{H}^n$ 成为 $\mathbb{R}^n$ 上的勒贝格测度 | @eq:hcov-hausdorff |
| $\mathcal{H}^s_\delta$ | 豪斯多夫和，带有常数 $\omega_s 2^{-s}$ | @eq:hcov-hausdorff |
| $\mathcal{S}^s$ | $s$ 维的球面豪斯多夫测度，只用球覆盖来定义 | @def:hcov-spherical |
| $A^s$ | 集合 $A$ 沿固定方向的斯坦纳对称化 | @eq:hcov-steiner |
| $N(n)$ | 在 $\mathbb{R}^n$ 中的贝西科维奇覆盖定理里，互不相交球族所需的数目 $9^n$ | @thm:hcov-besicovitch |
| $D_\mu \nu$ | Radon 测度 $\nu$ 关于 Radon 测度 $\mu$ 的导数，即当 $r \to 0$ 时 $\nu(B(x, r))/\mu(B(x, r))$ 的极限 | @def:hcov-derivative |
| $\mu \llcorner A$ | 测度、微分形式或流在集合上的限制，满足 $(\mu \llcorner A)(B) = \mu(A \cap B)$ | @sec:hcov-densities |
| $\Theta^s(\mu, x)$ | 测度在某点处的 $s$ 维密度，即当 $r \to 0$ 时 $\mu(B(x, r))/(\omega_s r^s)$ 的极限 | @def:hcov-density |
| $\Theta^{*s}(\mu, x)$ | 点处测度的$s$维上密度 | @eq:hcov-density |
| $\Theta_*^s(\mu, x)$ | 一点处测度的$s$维下密度 | @eq:hcov-density |
| $\lvert \nu \rvert$ | 向量 Radon 测度的总变差；对集合是勒贝格测度，对向量是长度 | @eq:hcov-variation |
| $C_c(\Omega; \mathbb{R}^N)$ | 从开集 $\Omega$ 到 $\mathbb{R}^N$ 的紧支连续映射 | @thm:hcov-vector-riesz |
