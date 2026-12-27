---
title: 本章小结
---

- 若$kn \geq m$，且$f$在集合$A \subseteq \mathbb{R}^m$上、在有界部分上一致地按$o(|x - y|^k)$变化，则$f(A) \subseteq \mathbb{R}^n$的测度为零（@lem:msrd-cubes）。
- 每个集合$A$都是可数集，并可被$C^1$个球中的可数多块覆盖。在这些块上，在$A$上为零的$C^k$类函数为$o(|x - y|^k)$类（@lem:msrd-flat）。
- 若$k \geq \max(m - n + 1, 1)$（@thm:msrd-morse-sard），则$C^k$类映射的临界值的测度为零。
- 少一个导数就不够了：平面上$C^1$类的函数可以有临界值$[0, 2]$（@thm:msrd-whitney-example）。
- 可数多个光滑映射的公共正则值是稠密的。对恰当映射，它们构成开集（@cor:msrd-dense）。
- 若$c$是$f$和$\partial f$的正则值，则$f^{-1}(c)$是带边界的流形，其边界是$f^{-1}(c) \cap \partial X$（@thm:msrd-preimage-boundary）。函数（@prop:msrd-sublevel）的正则值$c$对应的$f \leq c$也是如此。
- 每个$n$维流形都是$\mathbb{R}^{2n+1}$的闭子流形（@thm:msrd-whitney）。
- 网格给出一个包含所有临界值的集合，其长度趋于$0$（@sec:msrd-computing）。

## 符号说明

| 符号 | 含义 | 所在节 |
| --- | --- | --- |
| $K$ | 中间三分康托集 | @sec:msrd-opening |
| $C$，$\ell_n$，$s_n$ | 带缓慢间隙的康托集，及其长度和斜率 | @sec:msrd-sharp |
| $g$ | $C^1$类函数，满足在$C$上$g(C) = K$和$g' = 0$ | @sec:msrd-sharp |
| $\partial f$ | $f$在$\partial X$上的限制 | @sec:msrd-boundary |
| $M_c$ | 子水平集$f \leq c$ | @sec:msrd-boundary |
| $\pi_a$ | $\mathbb{R}^N$沿$a$的投影 | @sec:msrd-whitney |
