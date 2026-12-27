---
title: 本章小结
---

- 一个局部可积函数$g$是弱导数$\partial^\alpha u$，如果对所有测试函数（@def:esb-weak-derivative）有$\int_U u \, \partial^\alpha \varphi \, dx = (-1)^{|\alpha|} \int_U g \varphi \, dx$。它唯一存在。在连通区域上，梯度为$0$的函数仅当是常数时成立（@prop:esb-constant）。
- $W^{k,p}(U)$是完备的。当$p < \infty$时它可分，当$1 < p < \infty$时它是自反的（@thm:esb-complete）。
- 函数$|x|^{-a}$（$a \ne 0$）属于$W^{1,p}(B_1)$当且仅当$(a + 1)p < n$（@prop:esb-powers）。在平面上，$\log \log \frac{e}{|x|}$的能量有限且无界（@ex:esb-loglog）。
- 当$p < \infty$时，对于每个开集$U$，光滑函数都在$W^{k,p}(U)$中稠密（@thm:esb-meyers-serrin）。在利普希茨域上，在边界附近仍光滑的函数是稠密的（@thm:esb-density-boundary）。
- 若$u \in W^{1,p}(U)$，则$u_+ \in W^{1,p}(U)$，且$\nabla u_+ = \mathbf{1}_{\{u > 0\}} \nabla u$；在每个水平集上，$\nabla u = 0$几乎处处成立（@lem:esb-truncation）。
- 散度定理在利普希茨域上成立（@thm:esb-divergence）。
- 利普希茨域上存在从$W^{1,p}(U)$到$W^{1,p}(\mathbb{R}^n)$的有界延拓算子（@thm:esb-extension）。带有尖点的区域未必有这种算子（@ex:esb-cusp）。
- 在利普希茨域上，$W^{1,p}(U)$中的函数有边界值，属于$L^p(\partial U)$（@thm:esb-trace）；分部积分对它们成立（@cor:esb-green）；并且$W_0^{1,p}(U)$是迹算子的核（@thm:esb-trace-kernel）。
- $H^1(\mathbb{R}^n_+)$的迹恰好是$H^{1/2}(\mathbb{R}^{n-1})$中的函数（@prop:esb-half-trace）。在圆周上，它们是满足$\sum_k k (a_k^2 + b_k^2) < \infty$的函数（@prop:esb-disc-energy）。
- N9 的能量空间$V(U)$就是$H_0^1(U)$（@prop:esb-energy-space）。若$U$有界，则它包含$H^1(U)$中在$\bar U$上连续、在$\partial U$上取值为$0$的每个函数（@prop:esb-zero-boundary）。

## 符号

| 符号 | 含义 | 所在章节 |
| --- | --- | --- |
| $V \Subset U$ | $V$的闭包是紧致的，并且位于$U$中 | @sec:esb-weak |
| $W^{k,p}(U)$ | 由$L^p(U)$中对所有阶不超过$k$的弱导数仍属于$L^p(U)$的函数构成的索伯列夫空间 | @sec:esb-spaces |
| $H^k(U)$ | 开集$U$的索伯列夫空间$W^{k,2}(U)$ | @sec:esb-spaces |
| $W_0^{k,p}(U)$ | 在索伯列夫空间$W^{k,p}(U)$中，所有支集在$U$内的测试函数构成的闭包 | @sec:esb-spaces |
| $H_0^k(U)$ | 在索伯列夫空间$H^k(U)$中，所有支集在$U$内的测试函数构成的闭包 | @sec:esb-spaces |
| $u_+$ | 函数 $u$ 的正部 $\max(u, 0)$ | @sec:esb-calculus |
| $u_-$ | 函数 $u$ 的负部 $\max(-u, 0)$ | @sec:esb-calculus |
| $T$ | 迹算子，给出索伯列夫函数的边界值 | @sec:esb-traces |
