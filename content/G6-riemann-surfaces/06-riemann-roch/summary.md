---
title: 本章小结
---

- 对有效除子$D$，残数为零、极点阶至多为$D(p) + 1$的微分构成维数为$\deg D + g$的空间。$2g$个周期条件给出黎曼不等式$l(D) \geq \deg D + 1 - g$（@lem:rroc-second-kind，@thm:rroc-riemann-inequality）。
- $H^1(D)$是洛朗尾的族对亚纯函数尾的族取商所得的空间。向$D$添加一个点时，要么$l$增加$1$，要么$h^1$减少$1$（@def:rroc-laurent-tail，@def:rroc-h1，@lem:rroc-add-point）。
- $h^1(0) = g$。以给定主部为奇点的函数存在，当且仅当对每个全纯微分$\omega$，$r_p \, \omega$的留数之和为$0$（@prop:rroc-h1-zero，@cor:rroc-mittag-leffler）。
- 黎曼-罗赫定理，第一形式：$h^1(D)$有限，且$l(D) - h^1(D) = \deg D + 1 - g$（@thm:rroc-first-form）。
- 塞尔对偶：由留数配对，满足$\operatorname{div} \omega \geq D$的微分空间$\Omega(D)$是$H^1(D)$的对偶空间。所以$h^1(D) = l(K - D)$（@def:rroc-residue-pairing，@thm:rroc-serre-duality）。
- 黎曼-罗赫定理：对每个除子$D$，有$l(D) - l(K - D) = \deg D + 1 - g$（@thm:rroc-riemann-roch）。
- $l(K) = g$。若$\deg D > 2g - 2$，则$l(D) = \deg D + 1 - g$（@prop:rroc-canonical，@prop:rroc-large-degree）。
- 每个亏格为$0$的紧致曲面都双全纯同构于$\mathbb{P}^1$。每个亏格为$1$的紧致曲面都双全纯同构于光滑平面三次曲线$y^2 = x^3 + Ax + B$（@thm:rroc-genus-zero，@prop:rroc-genus-one-cubic）。
- 在光滑平面曲线的次数为$d \geq 3$时，所有全纯微分都是$P \, dx/f_y$，其中$\deg P \leq d - 3$。没有这样的曲线是$\mathbb{P}^1$（@prop:rroc-plane-differentials，@prop:rroc-cubic-genus）。
- 克利福德定理：若$l(D) > 0$和$l(K - D) > 0$，则$2(l(D) - 1) \leq \deg D$（@prop:rroc-clifford）。
- 每点有$g$个缺项；$n$是缺项，当且仅当存在在该点阶为$n - 1$的全纯微分。魏尔斯特拉斯点的权重之和为$g^3 - g$（@def:rroc-gap，@prop:rroc-gaps，@def:rroc-weierstrass-point，@thm:rroc-weierstrass-weight，@alg:rroc-semigroup）。
- 在超椭圆曲线上，魏尔斯特拉斯点是到$\mathbb{P}^1$的映射$2g + 2$个分支点，每个权重为$g(g - 1)/2$。费马四次曲线有$12$个权重为$2$的魏尔斯特拉斯点；克莱因四次曲线有$24$个，权重为$1$（@prop:rroc-hyperelliptic-weierstrass，@ex:rroc-fermat，@ex:rroc-klein）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $W(D)$ | 对$D \geq 0$，在$D$的点处留数为零、极点阶至多为$D(p) + 1$的微分 | @sec:rroc-inequality |
| $r(D)$ | $W(D)$中微分的周期矩阵的秩 | @sec:rroc-inequality |
| $\mathcal{M}(X)$ | $X$上的亚纯函数域 | @sec:rroc-laurent-tails |
| $\mathcal{R}$，$\mathcal{R}(D)$ | 亚纯函数芽的族，以及满足$\operatorname{ord}_p r_p \geq -D(p)$的那些 | @sec:rroc-laurent-tails |
| $\mathcal{T}(D)$ | $D$的洛朗尾除子空间 | @sec:rroc-laurent-tails |
| $H^1(D)$，$h^1(D)$ | $D$的第一上同调及其维数 | @sec:rroc-laurent-tails |
| $\Omega(D)$ | 满足$\operatorname{div} \omega \geq D$的微分，以及$0$ | @sec:rroc-serre-duality |
| $\langle r, \omega \rangle$ | $r_p \, \omega$的留数之和 | @sec:rroc-serre-duality |
| $w(p)$ | 点$p$的权重 | @sec:rroc-weierstrass |
| $W_z$ | 在坐标图$z$下$\Omega(X)$的一个基的朗斯基行列式 | @sec:rroc-weierstrass |
