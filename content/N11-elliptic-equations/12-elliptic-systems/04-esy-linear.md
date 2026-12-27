---
title: 系数性质良好的线性方程组
---

## 能量赋予了什么

第4章和第6章的正则性理论从 Caccioppoli 不等式开始。其证明以$\zeta^2 (u - m)$作测试函数，这对向量$m \in \mathbb{R}^N$也成立。在 Legendre-Hadamard 条件下有一处不同：我们无法在每一点使用下界。必须对积分使用下界，因此函数在边界上应为$0$。

::: lemma lem:esy-caccioppoli (方程组的 Caccioppoli 不等式)
设$0 < \rho < R \le 1$和$B_\rho$、$B_R$为同中心的球。设$A$被$a_1$在$B_R$上所围成，且满足以下条件之一与$a_0$：

- （a）$A$是可测的，并满足Legendre条件；
- (b) $A$为常数，并满足Legendre-Hadamard条件；
- （c）$A$在$\bar B_R$上连续，并满足Legendre-Hadamard条件。

设$u \in H^1(B_R; \mathbb{R}^N)$是$-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$在$B_R$中的弱解，其中$f$和$F$属于$L^2$。那么，对每个$m \in \mathbb{R}^N$，
$$ \int_{B_\rho} |\nabla u|^2 \, dx \le \frac{C}{(R - \rho)^2} \int_{B_R} |u - m|^2 \, dx + C (R - \rho)^2 \int_{B_R} |f|^2 \, dx + C \int_{B_R} |F|^2 \, dx . $$ {#eq:esy-caccioppoli}
在情形（a）和（b）中，$C$仅依赖于$n$、$N$、$a_0$和$a_1$，无需$R \le 1$。在情形（c）中，它还依赖于$A$的模连续性。
:::

::: proof
设$\zeta \in C_c^\infty(B_R)$，其中$\zeta = 1$在$B_\rho$上，并且$0 \le \zeta \le 1$和$|\nabla \zeta| \le \frac{2}{R - \rho}$成立。记$w = u - m$、$Q = w \otimes \nabla \zeta$和$G = \nabla (\zeta w) = \zeta \nabla u + Q$。测试函数$\varphi = \zeta^2 w \in H_0^1(B_R; \mathbb{R}^N)$的梯度为$\zeta^2 \nabla u + 2\zeta Q = \zeta (G + Q)$。于是$A \nabla u : \nabla \varphi = A (G - Q) : (G + Q)$，而@eq:esy-weak给出
$$ \int A G : G \, dx = \int \big( \zeta^2 f \cdot w + \zeta F : (G + Q) \big) \, dx + \int \big( A Q : G - A G : Q + A Q : Q \big) \, dx . $$ {#eq:esy-caccioppoli-identity}
函数$\zeta w$属于$H_0^1(B_R; \mathbb{R}^N)$。由@eq:esy-legendre，或由@eq:esy-garding-constant，或由@eq:esy-garding可知，左边至少为$\frac{a_0}{2} \int |G|^2 \, dx - C' \int |\zeta w|^2 \, dx$，其中$C' = 0$在情形（a）和（b）中成立。在右边，我们对含有$G$的乘积使用$2st \le \varepsilon s^2 + \frac1\varepsilon t^2$，并将$\frac{a_0}{4} \int |G|^2 \, dx$移到左边。其余部分至多为
$$ C \int |Q|^2 \, dx + C \int_{B_R} |F|^2 \, dx + (R - \rho)^2 \int_{B_R} |f|^2 \, dx + \frac{1}{(R - \rho)^2} \int_{B_R} |w|^2 \, dx . $$
最后，在情形 (c) 中$|Q|^2 \le \frac{4}{(R - \rho)^2} |w|^2$，有$C' \le C' (R - \rho)^{-2}$，且在$B_\rho$上$G = \nabla u$。
:::

对于常值映射而言，这已是光滑性的关键步骤。

::: lemma lem:esy-decay (常系数)
设$A_0$为常数，且由常数$a_1$有界，并满足带常数$a_0$的 Legendre-Hadamard 条件。常数$C$仅依赖于$n$、$N$、$a_0$和$a_1$，所有球同心。

1. 设$v \in H^1(B_R; \mathbb{R}^N)$是$-\operatorname{div}(A_0 \nabla v) = 0$在$B_R$中的弱解。则$v$在$B_R$中光滑，且对$0 < r \le R$
$$ \int_{B_r} |\nabla v|^2 \, dx \le C \Big( \frac rR \Big)^n \int_{B_R} |\nabla v|^2 \, dx , \qquad J(\nabla v, B_r) \le C \Big( \frac rR \Big)^{n+2} J(\nabla v, B_R) . $$ {#eq:esy-decay}
2. 设$w \in H^1(B_R; \mathbb{R}^N)$是$-\operatorname{div}(A_0 \nabla w) = g - \operatorname{div} F$在$B_R$中的弱解，满足$g$和$F$在$L^2$中成立。则对$0 < r \le R$
$$ J(\nabla w, B_r) \le C \Big( \frac rR \Big)^{n+2} J(\nabla w, B_R) + C \, J(F, B_R) + C R^2 \int_{B_R} |g|^2 \, dx , $$ {#eq:esy-comparison}
$$ \int_{B_r} |\nabla w|^2 \, dx \le C \Big( \frac rR \Big)^n \int_{B_R} |\nabla w|^2 \, dx + C \, J(F, B_R) + C R^2 \int_{B_R} |g|^2 \, dx . $$ {#eq:esy-comparison-size}
:::

::: proof
*第一部分。* 不等式在$x \mapsto Rx$下不变，因此设$R = 1$。对于$r \ge \frac12$，取$C = 2^{n+2}$时不等式显然成立。设$\eta_\delta$为光滑化算子。当$\delta$很小时，$v_\delta = \eta_\delta * v$是$B_{7/8}$内的光滑解，因为$A_0$是常数，且$v_\delta$的所有导数也都是解。我们对$v_\delta$及其导数，在介于$B_{1/2}$与$B_{3/4}$之间的有限多个球上，应用@lem:esy-caccioppoli(b)，其中取$f = 0$、$F = 0$和$m = 0$。对每个$k$，由此得到$\lVert v_\delta \rVert_{H^k(B_{1/2})} \le C_k \lVert v_\delta \rVert_{L^2(B_{3/4})}$。结合$k > \frac n2 + 1$和@thm:esm-embedding，
$$ \sup_{B_{1/2}} \big( |v_\delta| + |\nabla v_\delta| \big) \le C \lVert v_\delta \rVert_{L^2(B_{3/4})} . $$ {#eq:esy-smooth-bound}
$v_\delta - v_{\delta'}$也满足同一结论。因此当$\delta \to 0$时，函数$v_\delta$在$H^k(B_{1/2})$中收敛，而$v$在该处是光滑的。同样的证明在$B_1$的每一点附近都适用，因此$v$在$B_1$内是光滑的。

现在，对每个常向量$m$，$\partial_k v - m$是一个解。由@eq:esy-smooth-bound得到关于该函数的$\sup_{B_{1/2}} |\partial_k v| \le C \lVert \partial_k v \rVert_{L^2(B_1)}$；若记$m$为$\partial_k v$在$B_1$上的平均值，还可得$\sup_{B_{1/2}} |\nabla \partial_k v|^2 \le C J(\partial_k v, B_1)$。对于$r \le \frac12$，当$\int_{B_r} |\nabla v|^2 \, dx \le \omega_n r^n \sup_{B_{1/2}} |\nabla v|^2$时有$J(\nabla v, B_r) \le \omega_n r^n \cdot r^2 \sup_{B_{1/2}} |D^2 v|^2$。

*第二部分。* 设$F_B$是$F$在$B_R$上的平均值。我们可以用$F - F_B$替换$F$，因为对$\varphi \in H_0^1(B_R; \mathbb{R}^N)$有$\int F_B : \nabla \varphi \, dx = 0$。由@cor:esy-existence取$d = 2R$，存在$h \in H_0^1(B_R; \mathbb{R}^N)$，使得$-\operatorname{div}(A_0 \nabla h) = g - \operatorname{div} F$且
$$ \int_{B_R} |\nabla h|^2 \, dx \le C \, J(F, B_R) + C R^2 \int_{B_R} |g|^2 \, dx . $$
第一部分适用于$v = w - h$。然后使用$J(\nabla w, B_r) \le 2 J(\nabla v, B_r) + 2 \int_{B_R} |\nabla h|^2 \, dx$，并对半径$R$，由规则@eq:esc-oscillation-rules交换$v$与$w$后作同样处理。第二个不等式也以同样方式得到。
:::

这些是@lem:esc-decay和@lem:esc-comparison的陈述，现在来看向量函数的梯度。

## 同时成立的两个定理

::: theorem thm:esy-linear (线性系统的正则性)
设$A$在$B_1$中满足带常数$a_0$的 Legendre-Hadamard 条件，并设$u \in H^1(B_1; \mathbb{R}^N)$是$-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$在$B_1$中的弱解。

1. 设系数在$\bar B_1$上被$\Lambda$所界定，并且关于$\Lambda$满足利普希茨条件，设$f \in L^2(B_1; \mathbb{R}^N)$和$F = 0$。则$u \in H^2(B_{1/2}; \mathbb{R}^N)$，且
$$ \lVert u \rVert_{H^2(B_{1/2})} \le C \big( \lVert u \rVert_{L^2(B_1)} + \lVert f \rVert_{L^2(B_1)} \big) . $$ {#eq:esy-linear-energy}
2. 设$0 < \gamma < 1$，系数属于$C^{0,\gamma}(\bar B_1)$，范数至多为$\Lambda$，设$f \in L^\infty(B_1; \mathbb{R}^N)$和$F \in C^{0,\gamma}(\bar B_1; \mathbb{R}^{N \times n})$。则$u \in C^{1,\gamma}(\bar B_{1/2}; \mathbb{R}^N)$，且
$$ \lVert u \rVert_{C^{1,\gamma}(\bar B_{1/2})} \le C \big( \lVert u \rVert_{L^2(B_1)} + \sup |f| + \lVert F \rVert_{C^{0,\gamma}(\bar B_1)} \big) . $$ {#eq:esy-linear-schauder}

常数$C$仅依赖于$n$、$N$、$a_0$、$\Lambda$，在第二部分中还依赖于$\gamma$。
:::

*计划。* 第一部分使用第4章的差商方法。差商$u$满足同一类型的方程组，并且@lem:esy-caccioppoli给出了它的梯度估计。第二部分冻结系数，与@thm:esc-divergence的证明相同。该证明的三个步骤只用到比较不等式、迭代引理和卡马诺定理。

::: proof
第一部分：固定一个方向 $k$ 和 $0 < |h| < \frac{1}{16}$，并在 $B_{3/4}$ 上取 $W = D_k^h u$。对于 $\varphi \in H_0^1(B_{3/4}; \mathbb{R}^N)$，将其延长至 $0$，并用 $D_k^{-h} \varphi$ 测试该系统。分部求和将商移到另一个因子上，符号为 $-1$。此外，$D_k^h (A \nabla u) = A^h \nabla W + (D_k^h A) \nabla u$ 与 $A^h(x) = A(x + h e_k)$，且 $D_k^{-h} \varphi(x) = \int_0^1 \partial_k \varphi(x - t h e_k) \, dt$。因此
$$ \int A^h \nabla W : \nabla \varphi \, dx = - \int \Big( (D_k^h A) \nabla u + f_h \otimes e_k \Big) : \nabla \varphi \, dx , \qquad f_h(x) = \int_0^1 f(x + t h e_k) \, dt . $$ {#eq:esy-quotient}
括号中的项在$L^2(B_{3/4})$中的范数至多为$C ( \lVert \nabla u \rVert_{L^2(B_{7/8})} + \lVert f \rVert )$，因为$|D_k^h A| \le C\Lambda$。映射$A^h$在$a_0$下满足勒让德–哈达玛条件，并且其连续模为$C \Lambda t$。由@lem:esy-caccioppoli(c)用于$W$，以及@prop:edq-quotients的第一部分，
$$ \lVert \nabla D_k^h u \rVert_{L^2(B_{1/2})} \le C \big( \lVert D_k^h u \rVert_{L^2(B_{3/4})} + \lVert \nabla u \rVert_{L^2(B_{7/8})} + \lVert f \rVert \big) \le C \big( \lVert \nabla u \rVert_{L^2(B_{7/8})} + \lVert f \rVert \big) . $$
同样的引理用于$u$时，将右边估计为$C ( \lVert u \rVert + \lVert f \rVert )$。这对所有小的$h$都成立。由@prop:edq-quotients的第二部分，导数$\partial_k \partial_i u$在$L^2(B_{1/2})$中存在并满足这一界。

*第二部分，准备。* 设$K$为@eq:esy-linear-schauder右边的括号中的项。由@lem:esy-caccioppoli(c)得$\int_{B_{7/8}} |\nabla u|^2 \, dx \le CK^2$。设$x_0 \in B_{3/4}$且$0 < r \le R \le R_0 \le \frac18$。所有球都以$x_0$为中心。取$A_0 = A(x_0)$时，有
$$ -\operatorname{div}(A_0 \nabla u) = f - \operatorname{div} F_1 , \qquad F_1 = F + (A_0 - A) \nabla u , $$
$$ J(F_1, B_R) + R^2 \int_{B_R} |f|^2 \, dx \le C K^2 R^{n + 2\gamma} + C R^{2\gamma} \int_{B_R} |\nabla u|^2 \, dx . $$ {#eq:esy-frozen-error}
*步骤1。* 设$\varphi(r) = \int_{B_r} |\nabla u|^2 \, dx$。由@eq:esy-comparison-size和@eq:esy-frozen-error，
$$ \varphi(r) \le C \Big( \Big( \frac rR \Big)^n + R_0^{2\gamma} \Big) \varphi(R) + C K^2 R^{n + 2\gamma} . $$
设$\delta = \frac\gamma4$。当$R_0$足够小时，可取$a = n$和$b = n - 2\delta$应用@lem:esc-iteration，并对$r \le R_0$得到$\varphi(r) \le C K^2 r^{n - 2\delta}$。我们固定这个$R_0$。

*步骤2。* 设$\psi(r) = J(\nabla u, B_r)$。由@eq:esy-comparison、@eq:esy-frozen-error和步骤1可得$\psi(r) \le C (\frac rR)^{n+2} \psi(R) + C K^2 R^{n + 2\gamma - 2\delta}$。由@lem:esc-iteration取$a = n + 2$和$b = n + 2\gamma - 2\delta$得$\psi(r) \le C K^2 r^{n + 2(\gamma - \delta)}$，对所有$x_0 \in B_{3/4}$成立。由@thm:esc-campanato应用于$\nabla u$的每个分量可得$\sup_{B_{3/4}} |\nabla u| \le CK$。

*步骤3。* 设$x_0 \in B_{1/2}$。现在对$R \le R_0$有$\varphi(R) \le C K^2 R^n$，且@eq:esy-frozen-error的右边至多为$C K^2 R^{n + 2\gamma}$。以$\delta = 0$重复步骤2，得$\psi(r) \le C K^2 r^{n + 2\gamma}$。由@thm:esc-campanato，对满足$|x - y| \le \frac12 R_0$的$x, y \in B_{1/2}$有$|\nabla u(x) - \nabla u(y)| \le C K |x - y|^\gamma$。对于更大的距离，$|\nabla u|$的估计已足够。$|u|$的估计由$\nabla u$的估计和$\lVert u \rVert_{L^2(B_1)}$的估计得出。
:::

第4、6、7章的其他估计也同样成立。当$A$、$f$和$F$光滑时，解也是光滑的，因为可以对导数使用第一部分。用连续系数时，$L^p$中的估计仍成立，因为它们来自一个以矩阵为核的积分算子。

::: check chk:esy-linear
1. 在情形(a)和(b)中，@lem:esy-caccioppoli的证明在哪里用到了$\zeta w$在边界上取零值？
2. 第六章中哪一个结果不适用于方程组，因为它的证明用到了最大值原理？
3. 为什么在第一部分中可以在@lem:esy-decay的第二部分从$F$中减去一个常数矩阵？
4. 步骤1损失了多少指数？为什么这最终没有影响？
:::
