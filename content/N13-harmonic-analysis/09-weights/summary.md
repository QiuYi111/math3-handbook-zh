---
title: 本章小结
---

- 权重 $|x|^a$在 $L^p$上给出一个有界的极大函数，当且仅当 $-n < a < n(p-1)$（@prop:hwt-power）。
- 条件 $A_p$ 在所有立方体上支配 $w_Q \, (v_Q)^{p-1}$，其对偶权重为 $v = w^{1-p'}$（@def:hwt-ap）。条件 $A_1$ 几乎处处满足 $Mw \le Cw$（@def:hwt-a1）。
- $A_p$等价于：对$1 \le p < \infty$，$M$在$L^p(w)$上满足弱界（@thm:hwt-weak）；以及对$1 < p < \infty$，满足强界（@thm:hwt-muckenhoupt）。
- 每个$A_p$权重都具有反霍尔德性质（@thm:hwt-reverse-holder）。因此，对某个$q < p$，$w$属于$A_q$。
- 鲁比奥·德·弗朗西亚的算法给出$A_1$中的控制函数（@lem:hwt-algorithm）。每个$A_p$权重都可写成$w_1 w_2^{1-p}$，其中$w_1$和$w_2$是$A_1$权重（@thm:hwt-jones）。
- $A_2$权重的对数属于 BMO。对实值$b \in \mathrm{BMO}$和很小的$c > 0$，函数$e^{cb}$是$A_2$权重（@prop:hwt-log）。
- 对$w \in A_p$和$1 < p < \infty$，Calderón-Zygmund 算子在$L^p(w)$上有界（@thm:hwt-singular）。对希尔伯特变换，这个条件是必要的（@prop:hwt-necessary）。
- 对所有 $W \in A_r$ 和一个 $r$ 的 $L^r(W)$ 给出界限，可得到对所有 $w \in A_p$ 和所有 $p$（@thm:hwt-extrapolation）的 $L^p(w)$ 的界限，以及对序列（@cor:hwt-vector）的界限。
- $M$在$L^p(w)$上的范数至多为$C [w]_{A_p}^{1/(p-1)}$（@thm:hwt-buckley）。作用于$L^2(w)$的稀疏算子的范数至多为$\frac4\eta [w]_{A_2}$（@thm:hwt-sparse）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $w(E)$ | 权重 $w$ 在 $E$ 上的积分 | @sec:hwt-opening |
| $L^p(w)$ | 测度$w \, dx$的$L^p$空间 | @sec:hwt-opening |
| $[w]_{A_p}$ | 兰兰的 $A_p$ 特征是 $w$ | @sec:hwt-condition |
| $v$ | 对偶权重 $w^{1-p'}$ | @sec:hwt-condition |
| $M_\mu$ | 测度的上确界函数 $\mu$ | @sec:hwt-weak |
| $D$, $\theta$ | @eq:hwt-a-infinity的常数 | @sec:hwt-reverse-holder |
| $\mathcal{R} h$ | 鲁比奥-德弗朗西亚算法的和 | @sec:hwt-factors |
| $M^\tau$ | 格点上的最大函数 $\mathcal{D}^\tau$ | @sec:hwt-sharp |
| $\mathcal{A}_{\mathcal{S}}$ | 全族的稀疏算子 $\mathcal{S}$ | @sec:hwt-sharp |
