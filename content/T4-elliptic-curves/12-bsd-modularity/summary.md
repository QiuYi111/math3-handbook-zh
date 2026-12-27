---
title: 本章小结
---

- 乘积$\prod_{p \le X} N_p/p$按$(\log X)^r$增长，其中$r$是秩（@eq:bsdm-heuristic，@alg:bsdm-ap，@alg:bsdm-partial-product）。
- 在坏素数处，约化是分裂、非分裂或加法的，其中$a_p = 1, -1, 0$。导子记录了这一点（@def:bsdm-conductor）。
- 局部因子给出欧拉乘积$L(E, s)$，它在$\operatorname{Re} s > 3/2$收敛（@prop:bsdm-local-factor，@def:bsdm-l-function，@prop:bsdm-convergence）。它延拓为符号为$w(E)$的函数方程（@thm:bsdm-continuation）。
- 解析秩是函数在$s = 1$处零点的阶数，且$w(E) = (-1)^{r_{\mathrm{an}}}$（@def:bsdm-analytic-rank）。猜想认为秩等于$r_{\mathrm{an}}$，并用$L^{(r)}(E, 1)/r!$、Ш、$\Omega_E$、$R_E$、$c_p$和挠群（@eq:bsdm-strong）来预测。
- 快速级数计算$L^{(r)}(E, 1)/r!$（@alg:bsdm-l-value）。对 37a，$L'(E, 1) = \Omega_E\hat{h}(P)$精确到十位数字（@prop:bsdm-37-check）。
- 关于$\Gamma_0(N)$的权 2 模形式和尖点形式有$q$-展开（@def:bsdm-modular-form，@def:bsdm-cusp-form）。水平为 11 的尖点形式具有$y^2 + y = x^3 - x^2$的系数，已对$n < 100$验证（@prop:bsdm-level-11）。
- $\mathbb{Q}$上的每条椭圆曲线都是模的（@thm:bsdm-modularity）。$a^p + b^p = c^p$的一个解对应的弗雷曲线是半稳定的，判别式为$16(abc)^{2p}$（@prop:bsdm-frey-discriminant）。结合里贝特定理，这正是费马大定理的证明（@thm:bsdm-ribet，@thm:bsdm-flt）。
- 对$r_{\mathrm{an}} \le 1$，弱形式成立，且 Ш 有限（@thm:bsdm-gross-zagier-kolyvagin）。对$r_{\mathrm{an}} \ge 2$，尚未解决。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $N$ | 椭圆曲线在$\mathbb{Q}$上的导子 | @sec:bsdm-l-function |
| $L(E, s)$ | 椭圆曲线$E$在$\mathbb{Q}$上的 L 函数 | @sec:bsdm-l-function |
| $\Lambda(E, s)$ | 完备化后的 L 函数$(\sqrt{N}/(2\pi))^s \Gamma(s) L(E, s)$ | @sec:bsdm-l-function |
| $w(E)$ | $E$的根数，即其函数方程的符号 | @sec:bsdm-l-function |
| $r_{\mathrm{an}}$ | 解析秩，即$L(E, s)$在$s = 1$处零点的阶数 | @sec:bsdm-conjecture |
| $R_E$ | $E$的正则子，即$E(\mathbb{Q})$的一组基上高度配对的行列式（模挠群） | @sec:bsdm-conjecture |
| $\Gamma_0(N)$ | $\mathrm{SL}_2(\mathbb{Z})$中左下角元素能被$N$整除的矩阵组成的同余子群 | @sec:bsdm-modular |
| $M_2(\Gamma_0(N))$ | 关于$\Gamma_0(N)$的权 2 模形式空间 | @sec:bsdm-modular |
| $S_2(\Gamma_0(N))$ | 权重为2的$\Gamma_0(N)$的尖点形式空间 | @sec:bsdm-modular |
| $\mathbb{H}$ | 上半平面，虚部为正的复数 | @sec:bsdm-modular |
| $q$ | 数 $e^{2 \pi i \tau}$ | @sec:bsdm-modular |
