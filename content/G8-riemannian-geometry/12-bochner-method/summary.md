---
title: 本章小结
---

- $\delta\omega = -\sum i_{e_i}\nabla_{e_i}\omega$是$d$的伴随，同样没有定向（@prop:boch-adjoint）。$\Delta_H = d\delta + \delta d$，以及$\Delta_H f = -\Delta f$在函数上的作用。
- 在紧致流形$M$上，一个微分形式是调和的，当且仅当它是闭的且余闭的（@prop:boch-closed-coclosed）。它是其类中唯一的最短形式（@prop:boch-shortest）。每一类都有一个（@thm:boch-hodge），其存在性已说明。
- $\Delta_H\omega = \nabla^*\nabla\omega + \operatorname{Ric}(\omega)$对于$1$型形式（@thm:boch-weitzenbock）。所以$\frac12 \Delta|\omega|^2 = |\nabla\omega|^2 - \langle \Delta_H\omega, \omega \rangle + \operatorname{Ric}(\omega^\sharp, \omega^\sharp)$（@cor:boch-formula）。
- 设$M$是紧致且连通的，满足$\operatorname{Ric} \ge 0$。则调和$1$-形式是平行的，且$b_1 \le n$，等号只在平坦环面上成立。若$\operatorname{Ric} > 0$在一点成立，则$b_1 = 0$（@thm:boch-bochner）。@ex:boch-nil中的幂零流形不存在满足$\operatorname{Ric} \ge 0$的度量。
- 设$M$是紧致且连通的，满足$\operatorname{Ric} \le 0$。则 Killing 场是平行的。若$\operatorname{Ric} < 0$在一点成立，则$\operatorname{Iso}(M)$是有限的（@thm:boch-killing）。
- 若$M$是紧致且连通的$n \ge 2$维流形并带有$\operatorname{Ric} \ge (n-1)k > 0$，则对$-\Delta$（@thm:boch-lichnerowicz）的每个特征值$\lambda > 0$有$\lambda \ge nk$，且仅当为半径为$1/\sqrt{k}$（@thm:boch-obata）的球时取等号。
- 对于$k$-形式，曲率项是$\sum \lambda_\alpha |\Xi_\alpha\omega|^2$（@prop:boch-forms）。若$M$紧致连通，曲率算子非负，且在一点为正，则当$0 < k < n$时$b_k = 0$（@thm:boch-meyer）。带有$n \ge 2$的$\mathbb{C}P^n$有$K > 0$，并有一个平行的$2$-形式。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\delta$ | 余微分算子 | @sec:boch-opening |
| $(\alpha, \beta)$, $\lVert\alpha\rVert$ | $L^2$中的内积与范数 | @sec:boch-opening |
| $\Delta_H$ | Hodge 拉普拉斯算子$d\delta + \delta d$ | @sec:boch-opening |
| $\mathcal{H}^k(M)$ | 调和$k$-形式 | @sec:boch-harmonic |
| $\nabla^2_{X,Y}$ | 第二协变导数 | @sec:boch-weitzenbock |
| $\nabla^*\nabla$ | 粗拉普拉斯算子 | @sec:boch-weitzenbock |
| $\lambda_1$ | $-\Delta$的最小正特征值 | @sec:boch-eigenvalue |
| $\mathcal{R}(\omega)$ | $k$-形式的曲率项 | @sec:boch-forms |
| $\Xi\omega$ | $\Xi \in \Lambda^2 T_pM$在微分形式上的作用 | @sec:boch-forms |
