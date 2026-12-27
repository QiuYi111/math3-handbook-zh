---
title: 本章小结
---

- 对于$p = 2$，$|D^2 u|^2$和$(\Delta u)^2$的积分相等。对于$p = 1$和$p = \infty$，没有常数界限$\lVert \partial_{12} u \rVert_p$被$\lVert \Delta u \rVert_p$所限制。例子是$\Phi$和$xy \log r$（@prop:ecz-endpoint）。
- $f$在高度$t$处的停止立方体的均值介于$t$与$2^n t$之间，且$|f| \le t$位于外部。因此，$f = g + b$包含一个有界部分$g$以及一个均值为$0$的部分$b$（在每个立方体上为@lem:ecz-stopping-cubes）。
- $T$将$-\Delta u$映射到$\partial_{ij} u$。它在$L^2$上有界（由普朗歇尔定理可知），且具有平均值$0$的函数在远处有小的像（@lem:ecz-cancellation）。这给出了$|\{ |Tf| > t \}| \le C \lVert f \rVert_1 / t$（@thm:ecz-weak-bound）。
- 内插与对偶性给出$\lVert D^2 u \rVert_p \le C \lVert \Delta u \rVert_p$用于$1 < p < \infty$（@thm:ecz-inequality）。对于常系数情形及半空间也成立（@lem:ecz-half-space）。
- 冻结成立的前提是首项系数连续。内部，$\lVert u \rVert_{W^{2,p}(V)} \le C (\lVert u \rVert_p + \lVert f \rVert_p)$（@thm:ecz-interior）。具有边界类$C^2$且迹为$0$时，该结论在整个$U$（@thm:ecz-global）内成立。缺乏连续性时，唯一性可能失效（@pit:ecz-discontinuous）。
- $-\Delta$是$W^{2,p}(U) \cap W_0^{1,p}(U)$到$L^p(U)$的同构，适用于光滑有界$U$（@thm:ecz-solvability）。角度大于$\pi$的角会破坏这一性质。
- $T$将有界函数映射到有界平均振荡函数（@prop:ecz-bounded-oscillation），对于这类函数，一个小倍数具有可积指数（@lem:ecz-exponential）。
- 若每个球上$g^q$的平均值不超过常数乘以双球上$g$的平均值的$q$次幂，则$g$属于$L^{q + \varepsilon}$（@lem:ecz-gehring）。因此，弱解的梯度属于$L^p$，对某些$p > 2$，对所有有界可测系数（@thm:ecz-meyers）成立。在平面上，解是霍尔德连续的（@cor:ecz-plane）。
- 在网格上，停止立方体是一个短递推（@alg:ecz-cubes），快速傅里叶变换可从右侧得到所有二阶导数（@alg:ecz-symbol）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $T$ | 将 $f$ 映射为 $-\Delta u = f$ 的解 $u$ 的二阶导数的算子 | @sec:ecz-weak-bound |
| $K$ | $T$ 的核，基本解的二阶导数 | @sec:ecz-weak-bound |
| $m$ | $T$的乘数，是频率方向的函数 | @sec:ecz-weak-bound |
| $f_Q$ | $f$在立方体$Q$上的平均值 | @sec:ecz-cubes |
| $\mathbb{R}^n_+$ | 兰兰所考虑的点集$\mathbb{R}^n$中最后一个坐标为正的开半空间 | @sec:ecz-inequality |
| $\omega$ | 领项系数的连续模 | @sec:ecz-variable |
| $\Lambda$ | 一个算子低阶项系数的上界 | @sec:ecz-variable |
| $M$ | 一个平均振荡的上界或反Hölder不等式的常数 | @sec:ecz-oscillation |
