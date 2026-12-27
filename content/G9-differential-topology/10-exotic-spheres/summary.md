---
title: 本章小结
---

- 奇异球面是与$S^n$（@def:exot-exotic-sphere）同胚但不微分同胚的光滑流形。当$n \leq 3$时，不存在奇异球面。
- $M_{h,j}$是以$S^4$为底、以$S^3$为纤维的丛。它的两半通过$v \mapsto u^hvu^j$用四元数粘合起来（@def:exot-milnor-bundle）。它恰好是同伦球面当且仅当$h + j = \pm 1$（@prop:exot-homology-sphere）且$M_{1,0} \cong S^7$（@ex:exot-hopf）。
- 当$h + j = 1$时，函数$\operatorname{Re}(v)/\sqrt{1 + |u|^2}$有两个临界点，都是非退化的。所以$M_{h,j}$与$S^7$同胚（@thm:exot-topological-sphere）。
- 我们从外部引入庞特里亚金类，以及闭光滑 8 维流形满足的等式$45\sigma = 7p_2 - p_1^2$（@thm:exot-pontryagin-facts）。它们给出$p_1(E_{h,j}) = 2(h - j)\iota$（@prop:exot-p1-bundle）。
- 如果两个 8 维流形沿着一个同调 7-球面粘合，那么结果的$\sigma$和$p_1^2$都是差值（@lem:exot-signature-gluing）。所以$\ell(M) = 2p_1^2[W] - \sigma(W)$模$7$只依赖于有向流形$M = \partial W$（@thm:exot-milnor-invariant）。
- $\ell(M_{h,j}) = k^2 - 1$，其中$k = h - j$。如果这不是$0$，那么$M_{h,j}$是奇异球面（@thm:exot-seven-spheres）。第一个例子是$M_{2,-1}$，此时$p_2$将是$81/7$（@ex:exot-first-sphere）。
- 管道构造把正方形上的两个圆盘丛粘合起来，并交换底与纤维（@def:exot-plumbing）。八份$TS^4$的圆盘丛沿$E_8$粘合，得到一个流形，它的$p_1 = 0$$\sigma = 8$；这个流形的边界是奇异球面（@prop:exot-e8-plumbing）。
- 维数为$n \geq 3$的有向同伦球面，按 h-配边分类，在连通和下构成交换群$\Theta_n$。当$n \geq 5$时，它的元素就是微分同胚类（@def:exot-theta，@thm:exot-group）。
- 当$n \geq 6$时，每个同伦球面都是扭曲球面$\Sigma_\varphi$。它恰好是标准球面当且仅当$\varphi$可以延拓为圆盘的微分同胚（@prop:exot-twisted）。所以存在$S^6$的微分同胚不能延拓到$D^7$（@cor:exot-diffeomorphism-s6）。
- 当$n \geq 4$时，$\Theta_n$是有限的。伯努利数给出了子群$bP_{4k}$的阶（@thm:exot-kervaire-milnor）。在维数$7$时，该群是阶为$28$的循环群，而$\mu$能把它的元素区分开（@thm:exot-eells-kuiper）。$28$个类中有$16$个是丛$M_{h,1-h}$（@ex:exot-sixteen）。
- 在奇数维中，只有$S^1$、$S^3$、$S^5$和$S^{61}$只有一个光滑结构（@thm:exot-wang-xu）。关于$S^4$的问题仍未解决。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $E_{h,j}$ | $S^4$上的向量丛，粘合映射为$v \mapsto u^hvu^j$ | @sec:exot-bundles |
| $W_{h,j}$ | 它的圆盘丛，是一个紧致的 8 维流形 | @sec:exot-bundles |
| $M_{h,j}$ | $W_{h,j}$的边界，即米尔诺球丛 | @sec:exot-bundles |
| $k$ | 当$h + j = 1$时的奇数$h - j$ | @sec:exot-bundles |
| $p_1$，$p_2$ | 向量丛的前两个庞特里亚金类 | @sec:exot-invariant |
| $J$ | 从$H^4(W, \partial W)$到$H^4(W)$的同构 | @sec:exot-invariant |
| $p_1^2[W]$ | $p_1(TW)$的平方，看作一个整数 | @sec:exot-invariant |
| $\ell(M)$ | 模$7$的米尔诺不变量 | @sec:exot-invariant |
| $\Sigma_E$ | $E_8$管道构造的边界 | @sec:exot-plumbing |
| $\Theta_n$ | $n$维同伦球面组成的群 | @sec:exot-group |
| $\Sigma_\varphi$ | 用微分同胚$\varphi$粘合的两个圆盘 | @sec:exot-group |
| $bP_{n+1}$ | $\Theta_n$中边界为可平行化流形的类 | @sec:exot-table |
| $\mu(\Sigma)$ | 埃尔斯–奎珀数 | @sec:exot-table |
