---
title: 曲率与生长
---

## 短测地线

::: proposition prop:jac-taylor (第一次修正)
设$v, w \in T_pM$是正交基，并设$K = K(v, w)$。沿$\gamma_v$、满足$J(0) = 0$和$J'(0) = w$的雅可比场满足
$$ |J(t)|^2 = t^2 - \tfrac{1}{3} K t^4 + O(t^5) , \qquad |J(t)| = t - \tfrac{1}{6} K t^3 + O(t^4) . $$ {#eq:jac-taylor}
:::

::: proof
把$J$写在平行标架中，这样$J$的导数就是其分量的导数。由@eq:jac-equation得$J''(0) = -R_\gamma J(0) = 0$。再求一次导得$J''' = -R_\gamma' J - R_\gamma J'$，其中$R_\gamma'$是矩阵的导数。因此$J'''(0) = -R_\gamma w$，且在$t = 0$处$R_\gamma$。Taylor 公式为$J(t) = tw - \frac{t^3}{6} R_\gamma w + O(t^4)$，并且
$$ |J(t)|^2 = t^2 - \tfrac{2}{6} \, t^4 \langle R_\gamma w, w \rangle + O(t^5) . $$
这里$\langle R_\gamma w, w \rangle = \langle R(w, v)v, w \rangle = K$。第二个公式是平方根。
:::

所以$K(v, w)$是两条位于$v, w$所张平面内的测地线与直线彼此散开程度的第一个项。@fig:jac-growth将其与精确函数作了比较。对一个圆积分，这又是@eq:rcur-circle。

::: figure fig:jac-growth {fig=g8-jac-growth width=1.0}
(a) 对于曲率$k = -1, -\frac{1}{2}, 0, \frac{1}{2}, 1$，长度$|J| = \mathrm{sn}_k(t)$从最大的曲线排到最小的曲线。(b) 对于同样的曲线，是数$6(t - |J|)/t^3$。当$t \to 0$时，它有极限$k$，正如@eq:jac-taylor所说。
:::

## 曲率至多为零

::: proposition prop:jac-nonpositive (若$K \le 0$则无共轭点)
设$\gamma \colon [0, b] \to M$是一条非常数的测地线，并假设对每个包含某点$\gamma'(t)$的平面$\sigma$，都有$K(\sigma) \le 0$。则$\gamma(0)$沿$\gamma$没有共轭点。若$J$是满足$J(0) = 0$和$J'(0) = w$的雅可比场，则$|J|$是凸函数，且
$$ |J(t)| \ge t \, |w| \qquad \text{for } 0 \le t \le b . $$ {#eq:jac-growth}
:::

::: proof
设$w \ne 0$。对每个$t$，数$\langle R_\gamma J, J \rangle$等于$K(J, \gamma')$乘以由$J, \gamma'$张成的平行四边形的面积的平方；若二者线性相关，则为$0$。所以$\langle R_\gamma J, J \rangle \le 0$，且
$$ \tfrac{1}{2} \big( |J|^2 \big)'' = |J'|^2 + \langle J, J'' \rangle = |J'|^2 - \langle R_\gamma J, J \rangle \ge 0 . $$
因此$(|J|^2)'$永不减少。对小的$t > 0$，它是正的，因为在平行标架中$J = tw + O(t^2)$。所以$|J|^2$严格递增，并且在$(0, b]$上$J \ne 0$。没有共轭点。

在$(0, b]$上，函数$|J|$光滑，且$|J|' = \langle J, J' \rangle / |J|$，并且
$$ |J|'' = \frac{|J'|^2 - \langle R_\gamma J, J \rangle}{|J|} - \frac{\langle J, J' \rangle^2}{|J|^3} \ge -\frac{\langle R_\gamma J, J \rangle}{|J|} \ge 0 $$ {#eq:jac-convex}
由 Cauchy–Schwarz 不等式可知。所以$|J|$是凸函数。凸函数位于它在$0$处的切线之上。由于对$t \to 0$有$|J|(0) = 0$和$|J|/t \to |w|$，这就是@eq:jac-growth。
:::

所以若$K \le 0$，则$\exp_p$从不把向量变短。取$v \in \mathcal{E}_p$和$J(1) = d(\exp_p)_v(w)$时，不等式为
$$ | d(\exp_p)_v(w) | \ge |w| . $$ {#eq:jac-expanding}
第八章由此推出：若$M$是完备的且满足$K \le 0$，则$\exp_p$是覆叠映射。

*这个假设是精确的。* 在$\mathbb{R}^n$中，对所有$t$都取等号。在半径为任意大$a$的球面上，曲率$\frac{1}{a^2}$可以任意小，但$|J| = a \sin\frac{t}{a} < t$，且在$a\pi$处存在共轭点。若在@eq:jac-growth中于$t = b$处取等号，则凸函数$|J|$在$[0, b]$上等于$t|w|$。由@eq:jac-convex可知在该处$\langle R_\gamma J, J \rangle = 0$。但曲率可以在距$\gamma$任意近处为负（@exr:jac-linear-growth）。

以另一个常数$k$代替$0$时，由$\mathrm{sn}_k$可得类似的上下界（第九章）。

::: check chk:jac-growth
1. 估计两条单位速度测地线在$t = \frac{1}{2}$处的距离，若它们起点处的夹角为$0.01$、距离为$K = 4$。
2. 设$K \le 0$，设$J$为一个雅可比场，满足$J(0) = 0$和$|J(1)| = 3$。凸性对$|J(2)|$有何说明？
3. @prop:jac-nonpositive的证明在何处用到了$J(0) = 0$？
:::
