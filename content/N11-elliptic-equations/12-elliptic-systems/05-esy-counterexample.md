---
title: 德·吉奥尔吉反例
---

## 无界解

在第九章中，系数只是有界可测的，而解是连续的。德·吉奥吉自己的证明发表于1957年。十一年后，他证明了在维数$n \ge 3$时，对组方程这一结论不成立。

思路是让各分量尽可能强地耦合。对于场$u \colon B_1 \to \mathbb{R}^n$，在能量$|\nabla u|^2$上加上 *一个* 数的平方：它是$\nabla u$各分量之和，权重依赖于$x$的方向。

::: theorem thm:esy-de-giorgi (德·吉奥尔吉反例)
设 $n = N \ge 3$，对于 $x \ne 0$，设 $\omega = \frac{x}{|x|}$ 和
$$ B(x) = (n - 2) I + n \, \omega \otimes \omega , \qquad A(x) \xi = \xi + (B(x) : \xi) \, B(x) , \qquad A_{ij}^{\alpha\beta} = \delta_{ij} \delta_{\alpha\beta} + B_{i\alpha} B_{j\beta} . $$ {#eq:esy-dg-system}
则$A$是对称的，在$0$外是光滑且有界的，并且满足常数为下面的常数的勒让德条件：
$$ |\xi|^2 \le A(x) \xi : \xi \le \big( 1 + n^2 (n - 1) \big) |\xi|^2 . $$ {#eq:esy-dg-bounds}
设
$$ u(x) = \frac{x}{|x|^\gamma} , \qquad \gamma = \frac n2 \Big( 1 - \frac{1}{\sqrt{(2n - 2)^2 + 1}} \Big) . $$ {#eq:esy-dg-exponent}
则$1 < \gamma < \frac n2$，且$u \in H^1(B_1; \mathbb{R}^n)$是$\operatorname{div}(A \nabla u) = 0$在$B_1$中的弱解。它无界。
:::

*计划。* 远离$0$的地方，一切都是光滑的。通量的散度是$|x|^{-\gamma-1} \omega$的倍数，其中的系数是$\gamma$的二次多项式。@eq:esy-dg-exponent中的数是它的根。点$0$很小，有限能量足以越过它。

::: proof
*系数。* 我们有$A \xi : \eta = \xi : \eta + (B : \xi)(B : \eta)$。它对$\xi$和$\eta$是对称的，且$|\xi|^2 \le A\xi : \xi \le (1 + |B|^2) |\xi|^2$。由于$I : I = n$和$I : (\omega \otimes \omega) = |\omega \otimes \omega|^2 = 1$，
$$ |B|^2 = (n-2)^2 n + 2 (n - 2) n + n^2 = n^3 - n^2 = n^2 (n - 1) . $$
*通量。* 设 $r = |x| > 0$。由 $\partial_i r = \omega_i$得
$$ \nabla u = r^{-\gamma} \big( I - \gamma \, \omega \otimes \omega \big) , \qquad B : \nabla u = r^{-\gamma} \big( (n - 2)(n - \gamma) + n (1 - \gamma) \big) = (n - 1)(n - 2\gamma) \, r^{-\gamma} . $$ {#eq:esy-dg-gradient}
写$c = (n - 1)(n - 2\gamma)$。然后
$$ A \nabla u = r^{-\gamma} \big( a I + b \, \omega \otimes \omega \big) , \qquad a = 1 + (n - 2) c , \quad b = nc - \gamma . $$
*散度。* 我们有$\sum_i \partial_i (r^{-\gamma} \delta_{i\alpha}) = -\gamma r^{-\gamma - 1} \omega_\alpha$和$\operatorname{div} \omega = \frac{n-1}{r}$。$\omega_\alpha$和$r$在方向$\omega$上的导数分别为$0$和$1$。所以
$$ \operatorname{div} \big( r^{-\gamma} ( a I + b \, \omega \otimes \omega ) \big) = r^{-\gamma - 1} \big( -\gamma a + (n - 1 - \gamma) b \big) \, \omega . $$ {#eq:esy-dg-divergence}
代入$a$和$b$。不含$c$的项为$-\gamma - \gamma (n - 1 - \gamma) = -\gamma (n - \gamma)$。$c$的系数为$n (n - 1 - \gamma) - \gamma (n - 2) = (n - 1)(n - 2\gamma)$，它又是$c$。所以括号中的式子是
$$ c^2 - \gamma (n - \gamma) = (n - 1)^2 (n - 2\gamma)^2 - \gamma (n - \gamma) . $$ {#eq:esy-dg-polynomial}
*指数。* 设$s = \gamma (n - \gamma)$。则$(n - 2\gamma)^2 = n^2 - 4s$，且@eq:esy-dg-polynomial等于$0$当且仅当
$$ \gamma (n - \gamma) \, \big( (2n - 2)^2 + 1 \big) = n^2 (n - 1)^2 . $$ {#eq:esy-dg-identity}
该方程的较小根是@eq:esy-dg-exponent中的数。它小于$\frac n2$。如果$s$大于$1 \cdot (n - 1)$，它就大于$1$，因为$\gamma \mapsto \gamma (n - \gamma)$在$[0, \frac n2]$上递增。这意味着$n^2 (n - 1) > (2n - 2)^2 + 1$，即$(n - 1)(n - 2)^2 > 1$，而这在$n \ge 3$时成立。

*点$0$。* 由@eq:esy-dg-gradient得$|\nabla u|^2 = r^{-2\gamma} \big( n - 1 + (1 - \gamma)^2 \big)$，且$2\gamma < n$。所以$\nabla u$是平方可积的，并且如@prop:esb-powers的证明中那样有$u \in H^1(B_1; \mathbb{R}^n)$：在$\partial B_\varepsilon$上的积分至多为$C \varepsilon^{n - \gamma}$。若$\varphi \in C_c^\infty(B_1; \mathbb{R}^n)$在点$0$附近取值为$0$，分部积分便得到$\int A \nabla u : \nabla \varphi \, dx = 0$。这些$\varphi$在$H_0^1(B_1; \mathbb{R}^n)$（@exr:esb-point-capacity）中稠密，而该积分对$\varphi$是连续的。

最后 $|u(x)| = |x|^{1 - \gamma} \to \infty$ 等于 $x \to 0$。
:::

::: example ex:esy-dg-numbers (低维中的指数)
表中给出了$\gamma$、能量中剩余的余地$n - 2\gamma$，以及二次型在单位矩阵上的最大值$a_1$。

| $n$ | $\gamma$ | $n - 2\gamma$ | $a_1$ |
| --- | --- | --- | --- |
| $3$ | $1.1362$ | $0.7276$ | $19$ |
| $4$ | $1.6712$ | $0.6576$ | $49$ |
| $5$ | $2.1899$ | $0.6202$ | $101$ |

当$n = 3$时，长度$|u| = |x|^{-0.1362}$增长得很慢（@fig:esy-de-giorgi）。它对于$|x| = 10^{-3}$是$2.56$，对于$|x| = 10^{-6}$是$6.56$。当$n$很大时，它的增长速度与有限能量所允许的一样快，只差一个幂$r^{1/4}$：数$n - 2\gamma = n / \sqrt{(2n-2)^2 + 1}$趋于$\frac12$（@fig:esy-exponent）。
:::

::: figure fig:esy-de-giorgi {fig=n11-esy-de-giorgi width=0.95}
德·吉奥吉的解$u = x \, |x|^{-\gamma}$，其中$n = 3$。(a) 过$0$的平面上的场。箭头背离$0$，并在其附近变长。(b) 长度$|u| = r^{1 - \gamma}$关于$r = |x|$的图像，其中$\gamma = 1.1362$。虚线为$|x|$，它是对$r = 1$取相同值的光滑场。
:::

::: figure fig:esy-exponent {fig=n11-esy-exponent width=0.75}
当$n = 2, \dots, 8$时，@eq:esy-dg-exponent的指数$\gamma$。上面一条线是$\frac n2$，即有限能量的极限。下面一条线是$1$，即有界解的极限。
:::

## 这个例子说明了什么

在球面$\partial B_1$上有$u(x) = x$。$A$的二次型是对称且正的，并且@prop:ewk-minimum的证明对此类方程组同样成立。所以$u$是下面泛函的唯一极小元：
$$ \int_{B_1} \Big( |\nabla v|^2 + (B(x) : \nabla v)^2 \Big) dx \qquad \text{over all } v \in H^1(B_1; \mathbb{R}^n) \text{ with } v - x \in H_0^1(B_1; \mathbb{R}^n) . $$ {#eq:esy-dg-energy}
被积函数是$\nabla v$的凸二次型，边界值尽可能光滑。极小元在一个点处发散。

::: remark rem:esy-where (第九章的证明在哪里失效)
两个证明都用形如$\zeta^2 (u - k)_+$的函数来检验方程。对于方程组，我们可以用$\varphi = \zeta^2 (u^1 - k)_+ e_1$来检验，它只含第一个分量。这时$A \nabla u : \nabla \varphi$为
$$ \sum_i (A \nabla u)_i^1 \, \partial_i \varphi^1 = \sum_i \Big( \sum_j A_{ij}^{11} \, \partial_j u^1 + \sum_{\beta \ge 2} \sum_j A_{ij}^{1\beta} \, \partial_j u^\beta \Big) \, \partial_i \varphi^1 . $$
第一项和一个方程时的相同。第二项包含其他分量在集合$\{ u^1 > k \}$上的梯度，而没有任何条件说明这些梯度很小。用$\zeta^2 (u - m)$检验会同时用到所有分量。它给出球上的卡乔波利不等式，但对水平集不成立。
:::

::: remark rem:esy-close (系数接近常数)
弱耦合无害。设$a > 0$，$0 < \gamma_0 < 1$，且对所有$\xi$和几乎所有的$x$有$|A(x) \xi - a \xi| \le \varepsilon a |\xi|$。若$\varepsilon$很小，且仅依赖于$n$、$N$和$\gamma_0$，则$\operatorname{div}(A \nabla u) = 0$的每一个弱解在紧集上关于指数$\gamma_0$具有霍尔德连续性。证明时可将$u$与$\operatorname{div}(a \nabla v) = 0$的解$v$比较，如同@thm:esy-linear证明中的第一步，只是将$\varepsilon^2$代入$R_0^{2\gamma}$和$b = n - 2 + 2\gamma_0$的位置。然后使用泊松不等式和@thm:esc-campanato。因此，在类似德吉奥吉的例子中，比值$\frac{a_1}{a_0}$远离$1$。
:::

对于$n = 2$，公式给出$\gamma < 1$，解是霍尔德连续的。这并非偶然，正如我们在@sec:esy-plane中将看到的那样。

::: check chk:esy-counterexample
1. 验证 @eq:esy-dg-identity 对于 $n = 3$ 和 $\gamma = 1.1362$ 成立。
2. @eq:esy-dg-identity的较大根是$n - \gamma$。为什么$x \, |x|^{-(n - \gamma)}$不违背极小化问题解的唯一性？
3. $A$在@eq:esy-dg-system中于$0$是否连续？
4. 对于哪些指数 $p$，有 $\nabla u \in L^p(B_1)$，若 $n = 3$？与 @thm:ecz-meyers比较。
:::
