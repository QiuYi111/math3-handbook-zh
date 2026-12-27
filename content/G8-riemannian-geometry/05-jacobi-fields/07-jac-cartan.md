---
title: 当曲率决定度量时
---

明丁定理指出，两个具有相同常曲率的曲面在局部等距（@thm:ccs-minding）。当曲率不是常数、且维度为$n$时，正确的陈述是什么？由@eq:jac-polar，从$p$出发的射线上的雅可比场给出了$p$附近的度量。这些雅可比场的方程只含$R$。因此，沿这些射线的平行标架中的$R$应当决定度量。**卡坦局部等距定理**对此作了精确表述。

设$M$和$\bar{M}$为同维数的黎曼流形，曲率张量分别为$R$和$\bar{R}$。设$p \in M$和$\bar{p} \in \bar{M}$，并设$L \colon T_pM \to T_{\bar{p}}\bar{M}$为线性等距映射。选取足够小的$\rho > 0$，使得$\exp_p$和$\exp_{\bar{p}}$将点$0$周围半径为$\rho$的球微分同胚地映到正规球$B_\rho(p)$和$B_\rho(\bar{p})$上。则
$$ \varphi = \exp_{\bar{p}} \circ \, L \circ (\exp_p)^{-1} \colon B_\rho(p) \to B_\rho(\bar{p}) $$ {#eq:jac-cartan-map}
是一个微分同胚。由@eq:rgeo-exp-isometry可知，它是满足$\varphi(p) = \bar{p}$和$d\varphi_p = L$的等距映射的唯一候选者。

对于满足$|v| < \rho$的$q = \exp_p(v)$，设$P_q \colon T_pM \to T_qM$为沿射线$t \mapsto \exp_p(tv)$（$0 \le t \le 1$）的平行移动。设$\bar{P}_q \colon T_{\bar{p}}\bar{M} \to T_{\varphi(q)}\bar{M}$为沿对应射线$t \mapsto \exp_{\bar{p}}(tLv)$的平行移动。则
$$ I_q = \bar{P}_q \circ L \circ P_q^{-1} \colon T_qM \to T_{\varphi(q)}\bar{M} $$ {#eq:jac-transport-isometry}
是线性等距映射，且$I_p = L$。

::: theorem thm:jac-cartan (卡坦)
假设对所有$q \in B_\rho(p)$和所有$X, Y, Z \in T_qM$
$$ I_q \big( R(X, Y) Z \big) = \bar{R}(I_q X, I_q Y) \, I_q Z . $$ {#eq:jac-cartan}
则$\varphi$是从$B_\rho(p)$到$B_\rho(\bar{p})$的等距映射，且对所有$q \in B_\rho(p)$都有$d\varphi_q = I_q$。
:::

::: proof
先设$q = \exp_p(v)$，其中$0 < |v| < \rho$。令$\gamma(t) = \exp_p(tv)$和$\bar{\gamma}(t) = \exp_{\bar{p}}(tLv)$（$0 \le t \le 1$），并令$I_t = I_{\gamma(t)}$。按定义，$I_t$把$\gamma$上的平行场映为$\bar{\gamma}$上的平行场。特别地，$I_t \gamma'(t) = \bar{\gamma}'(t)$成立，因为两个速度都是平行的，且$L \gamma'(0) = Lv = \bar{\gamma}'(0)$。

设$w \in T_pM$，并设$J$为沿$\gamma$的雅可比场，满足$J(0) = 0$和$J'(0) = w$。设$V(t) = I_t J(t)$。在沿$\gamma$的平行标架$(E_i)$中写$J = J^i E_i$。则$V = J^i \, I_t E_i$，其中$I_t E_i$是平行场，因此$V'' = I_t J''$。再由@eq:jac-cartan，
$$ V'' = -I_t \big( R(J, \gamma')\gamma' \big) = -\bar{R}(V, \bar{\gamma}')\bar{\gamma}' . $$
所以$V$是沿$\bar{\gamma}$的雅可比场，具有$V(0) = 0$和$V'(0) = Lw$。由@prop:jac-dexp
$$ J(1) = d(\exp_p)_v(w) , \qquad V(1) = d(\exp_{\bar{p}})_{Lv}(Lw) . $$
由@eq:jac-cartan-map中的链式法则得$d\varphi_q(J(1)) = V(1) = I_q(J(1))$。因为$d(\exp_p)_v$可逆，所以$T_qM$中的每个向量都是某个$w$的$J(1)$。因此$d\varphi_q = I_q$，并且这是线性等距映射。

在$p$处，函数$\exp_p$和$\exp_{\bar{p}}$在$0$处的导数满足恒等式（@prop:rgeo-exp-local），因此$d\varphi_p = L = I_p$。所以微分同胚$\varphi$在每一点都是等距变换。
:::

反之，等距映射把射线映为射线，把平行场映为平行场，把$R$映为$\bar{R}$。因此@eq:jac-cartan也是必要的。证明中只对$Y = Z = \gamma'$用到它，也就是对沿射线的$R_\gamma$。

::: theorem thm:jac-local-isometry (常曲率)
设$M$和$\bar{M}$维数相同，常曲率均为$k$。设$p \in M$，$\bar{p} \in \bar{M}$，并设$L \colon T_pM \to T_{\bar{p}}\bar{M}$为线性等距映射。对每个如上选取的$\rho$，恰有一个等距映射$\varphi \colon B_\rho(p) \to B_\rho(\bar{p})$满足$\varphi(p) = \bar{p}$和$d\varphi_p = L$。
:::

::: proof
由@eq:rcur-constant，$R(X, Y)Z = k(\langle Y, Z \rangle X - \langle X, Z \rangle Y)$，且对$\bar{R}$有同样的公式。线性等距映射$I_q$保持内积，所以@eq:jac-cartan成立。由@thm:jac-cartan，映射@eq:jac-cartan-map是满足$d\varphi_p = L$的等距映射。由于球是连通的，由@thm:rgeo-isometry-rigidity可知它是唯一的。
:::

所以，曲率为$1$、$0$或$-1$的流形在局部等距于$S^n$、$\mathbb{R}^n$或$\mathbb{H}^n$。对于$k = 0$，这就是@thm:rcur-flat；对于$n = 2$，这就是@thm:ccs-minding。第10章将找出所有这类完备流形。

::: example ex:jac-cartan-product (哪些$L$是允许的？)
设$M = \bar{M} = S^2 \times \mathbb{R}$和$p = \bar{p}$。$R$的协变导数为$0$，因为该张量是两个因子张量之和，而两个因子都具有常曲率。所以，平行移动把$p$处的$R$送到$q$处的$R$；于是只要@eq:jac-cartan在$p$处成立，它对所有$q$都成立。满足$R(X, \cdot) = 0$的向量$X \in T_pM$是$\partial_z$的倍数。所以，在$p$处满足@eq:jac-cartan的线性等距映射$L$满足$L\partial_z = \pm\partial_z$，并且每个这样的$L$都是允许的。其他任何$L$，例如改变$\partial_z$所在直线的旋转，所给出的映射$\varphi$都不是等距映射。
:::

::: pitfall pit:jac-cartan (相等的数字并不足够。)
曲面的微分同胚$\varphi$，若对所有$q$都有$\bar{K}(\varphi(q)) = K(q)$，也不一定是等距映射。在平面上，每个微分同胚都具有这一性质。该定理说的是一个特殊的映射，即@eq:jac-cartan-map中的映射。
:::

::: check chk:jac-cartan
1. 把@thm:jac-cartan写成关于函数$K$和$\bar{K}$的条件$n = 2$。
2. 在@thm:jac-local-isometry中，对于固定的$p$，当$\bar{p}$在某点附近时，关于$\varphi$的等距变换族有多少个参数？
3. 为何$\exp_p$必须在球内是微分同胚？
:::
