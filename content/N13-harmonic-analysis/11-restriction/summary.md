---
title: 本章小结
---

- 界$\lVert \hat f \rVert_{L^q(\mu)} \le C \lVert f \rVert_p$给出曲面上$\hat f$的值（@def:hrs-restriction）。对超平面，它只对$p = 1$成立（@prop:hrs-hyperplane）。
- 当$q = 2$时，$R$、$E$和$f \mapsto f * \check\mu$的界等价（@lem:hrs-tt-star）。
- 球面上的常数$1$给出条件$p < \frac{2n}{n+1}$。小球冠及其对偶管给出$\frac{n+1}{p'} \le \frac{n-1}{q}$（@prop:hrs-knapp）。
- 对高斯曲率非零的曲面，当$q = 2$时，该界恰在$1 \le p \le \frac{2(n+1)}{n+3}$时成立（@thm:hrs-stein-tomas）。证明将核沿一个变量切开，在各切片上插值，再用 Hardy-Littlewood-Sobolev 不等式把各切片加起来。
- 对$\partial_t u = i\Delta u$，$u$在$q = \frac{2(n+2)}{n}$时的$L^q(\mathbb{R}^{n+1})$范数至多为$C \lVert f \rVert_2$（@thm:hrs-strichartz）。最佳常数对$n = 1$为$12^{-1/12}$，对$n = 2$为$2^{-1/2}$。
- 对平面内具有曲率的曲线，该界对$p < \frac43$和$q \le \frac{p'}{3}$成立（@thm:hrs-plane）。
- 对$p \le \frac{2(n+1)}{n+3}$及对偶指数，阶为$a > a(p)$的 Bochner-Riesz 平均在$L^p$上有界（@thm:hrs-bochner-riesz）。
- 若$P$的频率是一个圆上的整点，则$\lVert P \rVert_4 \le 3^{1/4} \lVert P \rVert_2$（@thm:hrs-zygmund）。
- @alg:hrs-extension用求和计算圆上的$Eg$，@alg:hrs-energy通过计数计算$L^4$范数的四次方。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $Rf$ | $\hat f$ 在一个曲面上的限制 | @sec:hrs-tt-star |
| $Eg$ | 曲面上的函数$g$的延拓 | @sec:hrs-tt-star |
| $\check\mu$ | 测度$\mu$的逆变换 | @sec:hrs-tt-star |
| $S_\delta$ | 单位球面上半径为$\delta$的球冠 | @sec:hrs-necessary |
| $B_R^a f$ | 阶为$a$、半径为$R$的 Bochner-Riesz 平均 | @sec:hrs-bochner-riesz |
| $m_a$, $K_a$ | 单位球上的乘子 $(1 - \lvert \xi \rvert^2)^a$ 及其核 | @sec:hrs-bochner-riesz |
