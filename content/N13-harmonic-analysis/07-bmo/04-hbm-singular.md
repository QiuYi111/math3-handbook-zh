---
title: 有界函数的奇异积分
---

设$T$是某个 Calderón-Zygmund 算子，其核为$K$，常数为$A$和$\delta$（@def:hcz-operator）。当 $f \in L^\infty(\mathbb{R}^n)$时，积分$\int K(x, y) f(y) \, dy$在无穷远处可能发散，正如我们在$\operatorname{sgn}$中在@eq:hbm-sgn处所见。但是，差值$K(x, y) - K(z, y)$按$|y|^{-n-\delta}$衰减，它在无穷远处可积。因此，我们可以把$Tf$定义到一个常数为止。

对于中心为$z$的立方体$Q$，设$Q^* = 2 \sqrt n \, Q$，即中心为$z$、边长为$2 \sqrt n \, \ell(Q)$的闭立方体。对于$f \in L^\infty(\mathbb{R}^n)$和$x \in Q$，设
$$ F_Q(x) = T(f 1_{Q^*})(x) + \int_{\mathbb{R}^n \setminus Q^*} \big( K(x, y) - K(z, y) \big) f(y) \, dy . $$ {#eq:hbm-local}
第一项几乎处处有定义，因为$f 1_{Q^*} \in L^2$。如果$x \in Q$且$y \notin Q^*$，那么$|x - z| \le \frac12 \sqrt n \, \ell(Q) = \rho$且$|y - z| > 2 \rho$。因此，@def:hcz-kernel的条件 3 适用，并且如同@eq:hcz-kernel-hormander中那样，
$$ \int_{\mathbb{R}^n \setminus Q^*} |K(x, y) - K(z, y)| \, dy \le A \rho^\delta \int_{|y - z| > 2 \rho} \frac{dy}{|y - z|^{n + \delta}} = \frac{n \omega_n}{2^\delta \delta} \, A . $$ {#eq:hbm-far-part}
因此，@eq:hbm-local中的积分绝对收敛。

::: theorem thm:hbm-singular (有界函数属于 BMO) {lean="none: new; Mathlib has no singular integrals and no BMO"}
设$T$为具有常数$A$和$\delta$的Calderón-Zygmund算子，且设$f \in L^\infty(\mathbb{R}^n)$。

1. 存在函数$Tf \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$，使得对每个立方体$Q$，差值$Tf - F_Q$在$Q$上几乎处处为常数。这样的两个函数之差为常数。
2. 如果$f$也属于$L^p(\mathbb{R}^n)$，其中某个$p < \infty$，那么第四章的函数$Tf$具有第 1 部分的性质。
3. 存在仅依赖于$n$和$\delta$的$C$，使得
$$ \lVert Tf \rVert_{\mathrm{BMO}} \le C A \, \lVert f \rVert_\infty . $$ {#eq:hbm-singular}
:::

::: proof
*第 1 部分.* 设$Q \subseteq R$是中心分别为$z$和$w$的立方体。我们证明$F_R - F_Q$在$Q$上几乎处处为常数。在每个坐标上，$z$和$w$之差至多为$\frac12 (\ell(R) - \ell(Q))$，因此$Q^* \subseteq R^*$。由@prop:hcz-kernel-formula可知，对几乎每个$x \in Q$，$T(f 1_{R^*}) - T(f 1_{Q^*})$是$K(x, y) f(y)$在$R^* \setminus Q^*$上的积分。我们把@eq:hbm-local中的积分相减，所有含$K(x, y)$的项都消去。因此，对几乎每个$x \in Q$，
$$ F_R(x) - F_Q(x) = \int_{R^* \setminus Q^*} K(z, y) f(y) \, dy + \int_{\mathbb{R}^n \setminus R^*} \big( K(z, y) - K(w, y) \big) f(y) \, dy . $$ {#eq:hbm-constant}
第一个积分由@def:hcz-kernel的条件 1 有限，第二个积分由@eq:hbm-far-part对$R$和$z \in R$有限。右边与$x$无关。

现在设 $Q_N = [-N, N]^n$，设 $c_N$为 $F_{Q_N} - F_{Q_1}$在 $Q_1$上的常数值。对于 $N < N'$，函数 $F_{Q_N} - c_N$与 $F_{Q_{N'}} - c_{N'}$在 $Q_N$上相差一个常数。在 $Q_1$上两者都等于 $F_{Q_1}$，因此它们几乎处处在 $Q_N$上相等。所以它们共同定义了 $Tf$在 $\mathbb{R}^n$上的值。每个立方体 $Q$都包含于某个 $Q_N$中。在 $Tf - F_{Q_N}$上是常数，且 $F_{Q_N} - F_Q$在 $Q$上是常数。若 $g$是另一个具有此性质的函数，则 $Tf - g$在每个 $Q_N$上是常数，因此它是常数。由 @eq:hbm-far-part知 $F_Q$在 $Q$上可积，故 $Tf \in L^1_{\mathrm{loc}}$。

*第 2 部分.* $f$的两个部分$f 1_{Q^*}$和$f - f 1_{Q^*}$都属于$L^p$。由@prop:hcz-kernel-formula可知，对几乎每个$x \in Q$，
$$ Tf(x) = T(f 1_{Q^*})(x) + \int_{\mathbb{R}^n \setminus Q^*} K(x, y) f(y) \, dy = F_Q(x) + \int_{\mathbb{R}^n \setminus Q^*} K(z, y) f(y) \, dy . $$
由 Hölder 不等式，最后一个积分收敛，因为$|K(z, y)| \le A |y - z|^{-n}$属于$Q^*$补集上的$L^{p'}$。它与$x$无关。

*第三部分.* 根据柯西-施瓦茨不等式以及对$T$在$L^2$上的界，$|T(f 1_{Q^*})|$在$Q$上的平均值至多为$|Q|^{-1/2} A \, \lVert f \rVert_\infty |Q^*|^{1/2} = (2 \sqrt n)^{n/2} A \, \lVert f \rVert_\infty$。由@eq:hbm-far-part可知，$F_Q$的第二部分至多为$\frac{n \omega_n}{2^\delta \delta} A \lVert f \rVert_\infty$。因此，$|F_Q|$在$Q$上的平均值至多为$C A \lVert f \rVert_\infty$。由于$Tf$与$F_Q$在$Q$上仅相差一个常数，@eq:hbm-any-constant给出@eq:hbm-singular。
:::

关于BMO的许多证明都包含两个部分。在立方体附近，我们使用$L^2$的界。远离立方体时，核是光滑的，我们减去一个常数。

该构造关于$f$是线性的，因此$T$是从$L^\infty$到 BMO 类的线性映射。对于$T = H$，取$f = \operatorname{sgn}$和$Q = [-r, r]$，可以计算积分，并得到$F_Q(x) = \frac2\pi \log |x| - \frac2\pi \log 2r$。因此，$H \operatorname{sgn}$是$\frac2\pi \log |x|$所在的类，与@eq:hbm-sgn一致。

对于$|f| \le 1$，@thm:hbm-john-nirenberg给出立方体$Q$中含$|Tf - (Tf)_Q| > \alpha$的部分所占的比例不超过$C e^{-c \alpha / A}$，其中$c$和$C > 0$仅依赖于$n$和$\delta$。当$T = H$时，这个估计接近@cor:hht-exponential，而后者有另一种证明。每个$f \in \mathrm{BMO}$都是一个有界函数与若干有界函数的 Riesz 变换之和 [@feffermanstein1972]。

::: check chk:hbm-singular
1. 为什么定义了$T(f 1_{Q^*})$，而没有通过积分给出$Tf$？
2. 证明中在哪一部分使用了@def:hcz-kernel的条件3？在哪一部分使用了条件1？
3. 求$H1$，即常数$1$的希尔伯特变换所在的类。
:::
