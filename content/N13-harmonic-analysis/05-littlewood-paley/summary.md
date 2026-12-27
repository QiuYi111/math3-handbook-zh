---
title: 本章小结
---

- 和式$\sum_{j \le N} e_{2^j}$与$\sum_{j \le N} e_j$在$L^2$中范数相同。在$L^4$中，第二个的范数较大，倍数为$N^{1/4}$的量级（@ex:hlp-opening）。
- 带随机符号的和式$\sum a_j r_j$对所有满足$0 < p < \infty$的$L^p$都具有等价范数（@thm:hlp-khinchin）。所以有界线性算子在函数列表上有界（@prop:hlp-marcinkiewicz-zygmund）。
- 各片$\Delta_j f$相加起来等于$f$（@prop:hlp-decomposition），且对$1 < p < \infty$，$Sf$与$f$在$L^p$中的范数等价（@thm:hlp-littlewood-paley）。
- 在直线上，在$2$的幂次处做锐截断得到相同结果（@thm:hlp-sharp）。对任意区间，只有$p \ge 2$可能成立（@rem:hlp-rubio）。
- 对于$1 < p, r < \infty$，一个列表的极大函数满足值在$\ell^r$中的界$L^p$（@thm:hlp-fefferman-stein）。在$r = 1$处它失效（@ex:hlp-many-intervals）。
- 对$1 < p < \infty$，$g(f)$、$Af$与$f$在$L^p$中的范数等价，且$\lVert g(f) \rVert_2 = \frac12 \lVert f \rVert_2$成立（@thm:hlp-g-function）。
- 如果$f$的频率位于$|\xi| \le R$内，那么每次求导要付出因子$R$，从$L^p$到$L^q$要付出因子$R^{n(1/p - 1/q)}$（@prop:hlp-bernstein）。
- 当$\sum_j 2^{2js} \lVert \Delta_j f \rVert_2^2$有限时，$f$属于$H^s$。对$0 < \gamma < 1$，有界$f$属于$C^{0,\gamma}$，当且仅当$\lVert \Delta_j f \rVert_\infty \le C 2^{-j\gamma}$（@thm:hlp-holder）。
- 对$f \in L^p(\mathbb{T})$和$1 < p < \infty$，几乎处处有$S_{2^j} f \to f$（@thm:hlp-lacunary）。空隙级数对所有满足$p < \infty$的$L^p$都有等价范数（@prop:hlp-lacunary-series）。
- 快速傅里叶变换计算各个部分（@alg:hlp-pieces），其大小的对数的斜率给出霍尔德指数（@alg:hlp-exponent）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $r_j$ | 雷德马赫函数 | @sec:hlp-khinchin |
| $\Delta_j f$ | $f$中频率大小为$2^j$的部分 | @sec:hlp-decomposition |
| $\Delta_{<j} f$ | 低于$j$的各部分之和 | @sec:hlp-decomposition |
| $Sf$ | $f$的平方函数 | @sec:hlp-decomposition |
| $S_I f$ | $f$中频率落在$I$内的部分 | @sec:hlp-sharp |
| $D_j f$ | $f$在频率从$2^j$到$2^{j+1}$处的锐部分 | @sec:hlp-sharp |
| $g(f)$ | 由泊松延拓得到的利特尔伍德-帕利函数 | @sec:hlp-g-function |
| $Af$ | 面积积分 | @sec:hlp-g-function |
| $[f]_\gamma$ | 霍尔德半范数 | @sec:hlp-norms |
| $V_j f$ | 圆上的光滑部分和 | @sec:hlp-lacunary |
