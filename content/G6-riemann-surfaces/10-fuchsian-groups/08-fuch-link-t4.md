---
title: 链接：模形式
---

本节为T4读者准备。其余部分不会使用它。

## 权重为2的尖点形式作为微分 {#sec:fuch-link-t4-modular-forms link=T4}

T4 定义了权为 $2$ 的模形式和尖点形式，针对 $\Gamma_0(N)$（@def:bsdm-modular-form, @def:bsdm-cusp-form），并指出 $\dim S_2(\Gamma_0(N))$ 是 $X_0(N)$ 的亏格。我们现在可以理解其原因。

对于$\gamma \in \Gamma_0(N)$，其下一行$(c, d)$有$d(\gamma \tau) = (c \tau + d)^{-2} \, d\tau$。因此，$f(\gamma \tau) = (c \tau + d)^2 f(\tau)$对所有$\gamma$成立，当且仅当$H$上的微分$f(\tau) \, d\tau$在$\Gamma_0(N)$下不变。我们检查它在@thm:fuch-quotient的坐标图中的表现。

*椭圆点。* 设$w$是阶为$m$的点处的圆盘坐标，并写成$f(\tau) \, d\tau = \varphi(w) \, dw$。对满足$\zeta^m = 1$的$w \mapsto \zeta w$，不变性说明$\varphi(\zeta w) \zeta = \varphi(w)$。所以$\varphi$中只出现满足$k \geq 1$的幂$w^{mk - 1}$。在坐标卡$u = w^m$中，我们有$w^{mk - 1} \, dw = \frac{1}{m} u^{k - 1} \, du$，并且该微分是全纯的。

*尖点。* 设$\sigma \infty$是宽度为$h$的尖点。函数$f_\sigma(\tau) = (c \tau + d)^{-2} f(\sigma \tau)$（其中$(c, d)$是$\sigma$的下一行）的周期为$h$。所以它是$q = e^{2 \pi i \tau/h}$的一个函数$\tilde{f}(q)$。由$\sigma$对$f(\tau) \, d\tau$的拉回是
$$ f_\sigma(\tau) \, d\tau = \frac{h}{2 \pi i} \, \tilde{f}(q) \, \frac{dq}{q} . $$ {#eq:fuch-cusp-differential}
对于模形式$\tilde{f}$是有界的，因此在$q = 0$处是全纯的。则微分在尖点处是全纯的，或具有一阶极点。它恰好是全纯当且仅当$\tilde{f}(0) = 0$，这是尖点形式的条件。

反之，定义在$X_0(N)$上的全纯微分会回推到定义在$H$上的某个$f(\tau) \, d\tau$上，并具有这些性质。因此，$f \mapsto f(\tau) \, d\tau$是从$S_2(\Gamma_0(N))$到$\Omega(X_0(N))$的同构。
$$ \dim S_2(\Gamma_0(N)) = g(X_0(N)) . $$ {#eq:fuch-cusp-forms-genus}
一个不是尖点形式的模形式会在某些尖点处产生具有单极点的微分，其残数之和为$0$。

由@prop:fuch-x011，$N = 11$的空间维数为$1$；而按程序，对$N \leq 10$它是$0$。这就证明了T4引用的@eq:bsdm-small-levels。@prop:bsdm-level-11的形式$f_{11}$张成这个空间。$f_{11}(\tau) \, d\tau$的除子的次数为$2g - 2 = 0$，所以$f_{11}$在$H$中没有零点。乘积@eq:bsdm-f11也说明了这一点。
