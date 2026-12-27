---
title: 本章小结
---

- 若一个函数在所有立方体上的平均振荡都有同一个上界（@def:hbm-bmo），则称它有有界平均振荡。一个例子是$\log |x|$。
- 均值可以换成任意常数，最多相差因子$2$（@prop:hbm-equivalent）。对$2^j Q$的均值与对$Q$的均值之差至多为$2^n j \lVert f \rVert_{\mathrm{BMO}}$。
- 立方体中，$|f - f_Q| > \alpha$在$\alpha$状态下衰减的部分呈指数衰减（@thm:hbm-john-nirenberg）。所以所有指数$p < \infty$给出等价的半范数（@cor:hbm-lp-norms）。
- 当把$Tf$定义到相差一个常数时（@thm:hbm-singular），卡尔德隆-齐格蒙德算子把$L^\infty$映到BMO。
- 若$1 < p < \infty$，且$f$属于某个$L^{p_0}$，其中$1 \le p_0 \le p$，则$\lVert f \rVert_p \le C \lVert f^\# \rVert_p$（@thm:hbm-fefferman-stein）。所以对$L^2$的界以及从$L^\infty$到BMO的界，给出对$L^p$在$2 < p < \infty$时的界（@thm:hbm-interpolation）。
- 设$1 < p < \infty$。半空间上的测度对所有泊松扩张满足$\int |u|^p \, d\mu \le C \lVert f \rVert_p^p$，当且仅当它是卡尔森测度（@thm:hbm-carleson）。对$b \in \mathrm{BMO}$，测度$|\nabla u|^2 \, t \, dx \, dt$是卡尔森测度（@thm:hbm-bmo-carleson）。
- 当$b \in \mathrm{BMO}$时，副乘积$\Pi_b$在$L^2$上有界（@thm:hbm-paraproduct）。乘积$bf$是$\Pi_b f + \Pi_f b + R(b, f)$（@prop:hbm-product）。
- 当$1 < p < \infty$和$b \in \mathrm{BMO}$时，对易子$[b, T]$在$L^p$上有界（@thm:hbm-commutator）。对$L^2$，当$T = H$时它才有界，即仅在@prop:hbm-commutator-converse时。当$b \in \mathrm{VMO}$时它是紧的（@cor:hbm-compact）。
- @alg:hbm-seminorm计算表格的二进制半范数，和@alg:hbm-paraproduct计算乘积的三部分。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathrm{BMO}$ | 有界平均振荡函数构成的空间 | @sec:hbm-space |
| $\lVert f \rVert_{\mathrm{BMO}}$ | $f$在所有立方体上的最大平均振荡 | @sec:hbm-space |
| $\lVert f \rVert_{\mathrm{BMO}_d}$ | 在所有二进制立方体上相同的量 | @sec:hbm-space |
| $\mathcal{D}(Q)$ | 立方体$Q$的二进制立方体族 | @sec:hbm-john-nirenberg |
| $Q^*$ | 立方体$2 \sqrt n \, Q$ | @sec:hbm-singular |
| $f^\#$ | 最大尖锐函数 | @sec:hbm-sharp |
| $\mathcal{T}(B)$ | $B$上方的帐篷 | @sec:hbm-carleson |
| $NF$ | 函数$F$的非切向极大函数 | @sec:hbm-carleson |
| $\Pi_b f$ | 副乘积 | @sec:hbm-paraproduct |
| $R(b, f)$ | 乘积的对角部分 | @sec:hbm-paraproduct |
| $[b, T]$ | 函数与算子的对易子 | @sec:hbm-commutator |
| $\mathrm{VMO}$ | $C_c^\infty$在BMO中的闭包 | @sec:hbm-commutator |
