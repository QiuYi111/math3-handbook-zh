---
title: 本章小结
---

- 黎曼度量是流形上的一个附加结构。环面具有平度量，而任何紧致曲面在$\mathbb{R}^3$中都不是平的（@sec:rmet-opening）。
- 每个点都有一个邻域，其上存在正交归一框架场（@prop:rmet-frames）。
- 度量$dr^2 + f(r)^2 ds^2$在去心球上恰好能光滑延拓到中心，当且仅当$f$延拓为满足$f'(0) = 1$的光滑奇函数（@prop:rmet-rotational）。
- 如果$M$的一个等距变换群保持满淹没$\pi \colon M \to N$的每条纤维，并且在每条纤维上传递作用，那么$N$上恰好有一个度量使$\pi$成为黎曼淹没（@thm:rmet-quotient-metric）。$\mathbb{C}P^n$上的 Fubini-Study 度量正是这样由$S^{2n+1}$得到的。
- 度量在覆盖映射下升高，在由等距变换构成的覆盖空间作用下降低（@prop:rmet-covering-metric）。
- 两个平坦环面等距，当且仅当一个正交映射把一个格映到另一个格（@prop:rmet-flat-tori）。
- 双曲面、球和半空间是双曲空间的等距模型（@prop:rmet-hyperbolic-models）。
- $\mathbb{R}^n$、$S^n$和$\mathbb{H}^n$是各向同性且均匀的（@prop:rmet-models-symmetric）。
- 每一个紧致李群都具有一个左不变和右不变的度量，该度量可通过在群上取平均得到（@prop:rmet-biinvariant）。
- 黎曼密度用于在没有定向的情况下积分（@prop:rmet-density）。如果紧致流形的黎曼淹没的所有纤维体积相同，则底流形和纤维的体积相乘（@prop:rmet-submersion-volume）。
- 使用精确权重时，网格图中的最短路径给出距离的上界。决定余量的是方向的数量，而不是网格宽度（@alg:rmet-length-grid）。

## 记号

| 记号 | 含义 | 节 |
| --- | --- | --- |
| $B \times_f F$ | 度量为 $g_B + f^2 g_F$ 的扭曲积 | @sec:rmet-warped |
| $\mathrm{sn}_k$ | 满足$f(0) = 0$和$f'(0) = 1$的$f'' + kf = 0$方程的解 | @sec:rmet-warped |
| $S^n(r)$ | $\mathbb{R}^{n+1}$ 中半径为$r$的球面 | @sec:rmet-submersions |
| $\Lambda$ | $\mathbb{R}^n$ 中的一个格 | @sec:rmet-quotients |
| $\mathbb{H}^n$ | $n$维双曲空间 | @sec:rmet-hyperbolic |
| $\langle x, y \rangle_{\mathrm{L}}$ | $\mathbb{R}^{n+1}$ 上的洛伦兹形式 | @sec:rmet-hyperbolic |
| $\operatorname{Ad}(h)$ | 在$e$处$x \mapsto hxh^{-1}$的导数 | @sec:rmet-symmetry |
| $dV_g$ | 黎曼密度；若$M$有定向，则称体积形式 | @sec:rmet-volume |
| $\mathrm{vol}$ | 体积 | @sec:rmet-volume |
