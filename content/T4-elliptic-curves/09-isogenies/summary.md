---
title: 本章小结
---

- 同源是非恒定的有理映射$E \to E'$，且$O \mapsto O'$。它是同态，形式为$(r(x), \ y\,s(x))$（@thm:isog-homomorphism，@lem:isog-form）。
- 次数是$r$ 的次数，且具有乘性。同源是满射，并且$\#\ker \phi \leq \deg \phi$，等号成立当且仅当$\phi$ 可分（@thm:isog-kernel-degree）。映射$[n]$ 可分当且仅当$p \nmid n$（@lem:isog-differential）。
- 韦吕公式对任意有限子群$G$，给出曲线$E/G$ 和以$G$ 为核的可分同源$E \to E/G$。$\mathbb{F}_p$ 上的 2-同源构成图（@thm:isog-velu）。
- 每个次数为$m$ 的同源都有一个对偶，满足$\hat{\phi}\phi = [m]$。所以$\deg[n] = n^2$；对$p \nmid n$，有$E[n] \cong (\mathbb{Z}/n)^2$。次数是一个二次型。根据所引用的事实，这就完成了哈塞界的证明（@thm:isog-dual，@prop:isog-deg-n）。
- 每个自同态都满足$\alpha^2 - (\alpha + \hat{\alpha})\alpha + \deg \alpha = 0$。环$\operatorname{End}(E)$ 是$\mathbb{Z}$，即虚二次序或四元数序；后者只出现在超奇异曲线中（@thm:isog-endomorphism-classification）。
- 当$p \nmid n$ 时，韦伊配对是双线性的、交错的、非退化的，且与伽罗瓦作用相容，其中双线性和非退化性是引用的结论。当$E[n] \subseteq E(K)$ 时，它推出$\mu_n \subseteq K$（@thm:isog-weil-properties）。
- 泰特模$T_\ell(E) \cong \mathbb{Z}_\ell^2$ 带有$G_{\mathbb{Q}}$ 的连续作用$\rho_\ell$，且$\det \rho_\ell = \chi_\ell$（@prop:isog-galois-gl2）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[n]$ | $n$倍映射 | @sec:isog-isogenies |
| $\operatorname{Hom}(E, E')$ | 从$E$到$E'$的同构映射以及零映射 | @sec:isog-isogenies |
| $\deg(\phi)$ | 同源$\phi$ 的次数 | @sec:isog-degree |
| $c_\phi$ | 同源$\phi$ 的常数$r'/s$ | @sec:isog-degree |
| $E/G$ | 核为$G$ 的韦吕同源的像曲线 | @sec:isog-velu |
| $\hat{\phi}$ | 同源$\phi$ 的对偶 | @sec:isog-dual |
| $\operatorname{End}(E)$ | 椭圆曲线$E$ 的自同态环 | @sec:isog-endomorphisms |
| $e_n$ | $E[n]$ 上的韦伊配对 | @sec:isog-weil |
| $\mu_n$ | 代数闭包中 1 的$n$ 次单位根群 | @sec:isog-weil |
| $T_\ell(E)$ | $E$在素数$\ell$处的塔特模 | @sec:isog-weil |
| $\rho_\ell$ | 对塔特模的伽罗瓦作用 | @sec:isog-weil |
