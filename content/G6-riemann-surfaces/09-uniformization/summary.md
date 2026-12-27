---
title: 本章小结
---

- 模型$\mathbb{P}^1$、$\mathbb{C}$和$\mathbb{D}$都是单连通的，且彼此不双全纯同构。$\mathbb{P}^1$的每个自同构都有不动点，而$\mathbb{C}$中无不动点的自同构都是平移（@prop:unfm-models）。
- 亚调和函数不超过与它具有相同边界值的调和函数。只需在小圆上检验平均值不等式。亚调和函数满足最大值原理，对其作最大值运算和泊松修正后仍得到亚调和函数（@def:unfm-subharmonic，@prop:unfm-maximum，@prop:unfm-max-subharmonic，@prop:unfm-poisson-modification）。
- 佩隆族的包络处处调和或是$\infty$（@def:unfm-perron-family，@thm:unfm-perron）。这给出了具有良好边界的区域中圆盘的势函数（@lem:unfm-domains，@lem:unfm-potential）。在网格上，该方法是收敛的迭代（@alg:unfm-discrete-perron）。
- $X$具有格林函数当且仅当它没有小截断。在存在小截断的曲面上，有界全纯函数是常数。紧致曲面，即使去掉有限个点，也具有小截断（@def:unfm-green，@prop:unfm-green-disc，@prop:unfm-compact-no-green，@lem:unfm-liouville，@thm:unfm-green）。
- 每个单连通黎曼面都恰好与$\mathbb{P}^1$、$\mathbb{C}$和$\mathbb{D}$中的一个双全纯同构。如果存在格林函数，该映射来自格林函数；否则来自偶极函数（@thm:unfm-uniformization，@prop:unfm-dipole）。
- 每个黎曼面都同构于一个模型，即$M/\Gamma$，其中$M$和$\Gamma \cong \pi_1(X)$。$\mathbb{D}$是该模型，但$\mathbb{P}^1$、$\mathbb{C}$、$\mathbb{C} \setminus \{ 0 \}$和环面除外（@lem:unfm-cover，@thm:unfm-quotients，@def:unfm-hyperbolic-surface，@prop:unfm-list）。
- $\lambda \, |dz|$的曲率为$- \Delta \log \lambda / \lambda^2$。圆盘和半平面有一种曲率恒为$K = -1$的度量，所有自同构都保持它，且没有全纯映射$\mathbb{D} \to \mathbb{D}$使曲率增大（@def:unfm-conformal-metric，@def:unfm-curvature，@prop:unfm-hyperbolic-metric，@prop:unfm-area，@alg:unfm-hyperbolic-distance）。每个黎曼面都有曲率恒为$1$、$0$或$-1$的共形度量（@thm:unfm-curvature-metric）。
- 一个整函数若遗漏两个值，则为常数（@thm:unfm-picard）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $H$ | 上半平面 | @sec:unfm-models |
| $u_B$ | $u$在闭坐标圆盘$B$中的泊松修正 | @sec:unfm-subharmonic |
| $\omega_\Omega$ | $\Omega$中圆盘$D$的势函数，在$\partial D$上取值为$1$，在$\partial \Omega$上取值为$0$ | @sec:unfm-perron |
| $G_p$ | 极点在$p$的格林函数 | @sec:unfm-green |
| $\mathcal{F}_p$ | 包络为$G_p$的佩隆族 | @sec:unfm-green |
| $f_p$ | 满足$f_p(p) = 0$或在$p$处有单极点的单连通曲面的映射 | @sec:unfm-theorem |
| $m_{\mathbb{D}}$ | 单位圆盘的双曲度量 | @sec:unfm-metrics |
