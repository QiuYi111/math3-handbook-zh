---
title: 交叉积
---

## 交叉积 {#sec:csa-link-a5 link=A5}

本节为选学内容，与伽罗瓦理论相关。A5 借助伽罗瓦群$G$研究有限伽罗瓦扩张$L/k$。这样的扩张可以构造出以$L$为极大子域的中心单代数。根据布劳尔、哈塞、诺特以及阿尔伯特的定理，$\mathbb{Q}$的每个有限扩张上的中心除代数都是循环代数，特别是交叉积[@brauerhassenoether1932]。本节只陈述这些事实；A10 用伽罗瓦上同调证明它们。

**交叉积。** 设$L/k$是次数为$n$、伽罗瓦群为$G$的伽罗瓦扩张。设$c : G \times G \to L^\times$满足
$$ c(\sigma, \tau)\, c(\sigma\tau, \rho) = \sigma\bigl(c(\tau, \rho)\bigr)\, c(\sigma, \tau\rho) \quad \text{for all } \sigma, \tau, \rho \in G . $$ {#eq:csa-cocycle}
交叉积$(L, G, c)$是$L$上的向量空间，其基为$u_\sigma$，对应每一个$\sigma \in G$，乘法由下述规则定义。
$$ u_\sigma\, x = \sigma(x)\, u_\sigma \quad (x \in L), \qquad u_\sigma u_\tau = c(\sigma, \tau)\, u_{\sigma\tau} . $$
条件@eq:csa-cocycle说明$(u_\sigma u_\tau) u_\rho = u_\sigma (u_\tau u_\rho)$成立。代数$(L, G, c)$是$k$上的次数为$n$的中心单代数，且$L$是一个极大子域。满足$b_\sigma \in L^\times$的新基$b_\sigma u_\sigma$给出同一个代数，但改变了$c$。在这一变化下，函数$c$构成上同调群$H^2(G, L^\times)$。使$L$分裂的类在$\operatorname{Br}(k)$中构成一个子群$\operatorname{Br}(L/k)$，并且$[(L, G, c)] \leftrightarrow [c]$给出同构$\operatorname{Br}(L/k) \cong H^2(G, L^\times)$。

**循环代数。** 设$G$是阶为$n$的循环群，生成元为$\sigma$，并设$b \in k^\times$。循环代数$(L/k, \sigma, b)$以$1, u, \dots, u^{n-1}$为$L$上的基，其中对$x \in L$有$ux = \sigma(x)u$，且$u^n = b$。它的类为$1$，当且仅当$b$是某个$\gamma \in L^\times$的域范数$N_{L/k}(\gamma)$，并且
$$ \operatorname{Br}(L/k) \cong k^\times / N_{L/k}(L^\times) . $$

**四元数代数是循环代数。** 设$a \in k$非零且不是平方数，令$(a, b)_k$中的$L = k + ki \cong k(\sqrt a)$满足$\sigma(\sqrt a) = -\sqrt a$。则$ji = \sigma(i)j$且$j^2 = b$，所以$(a, b)_k = (L/k, \sigma, b)$，其中$u = j$。把$L$中的$x = \alpha + \beta j$写成$\alpha = x_0 + x_1 i$，其中$\beta = x_2 + x_3 i$。由于$N_{L/k}(x_0 + x_1\sqrt a) = x_0^2 - ax_1^2$，@eq:csa-norm给出
$$ N(x) = N_{L/k}(\alpha) - b\, N_{L/k}(\beta) . $$
若$N(x) = 0$且$x \neq 0$，则$\beta \neq 0$且$b = N_{L/k}(\alpha/\beta)$。反之，若$b = N_{L/k}(\gamma)$，则$\gamma + j$的范数为$0$。因此由@prop:csa-quaternion-simple，$(a, b)_k \cong M_2(k)$当且仅当$b$是$k(\sqrt a)$的范数。对$\mathbb{Q}(\sqrt{-1})/\mathbb{Q}$，数$-1$不是范数，因为$x^2 + y^2 = -1$没有有理解。所以$(-1, -1)_{\mathbb{Q}}$是除环，这正是@ex:csa-hamilton所证明的。
