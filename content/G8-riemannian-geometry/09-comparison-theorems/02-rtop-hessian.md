---
title: 斯图姆比较与黑塞矩阵
---

## 两个二阶方程

::: lemma lem:rtop-sturm (斯图姆比较)
设$K \ge \kappa$在$[0, b)$上连续，其中$0 < b \le \infty$。设$f$和$g$在$[0, b)$上连续，且初始数据相同：当$t \to 0$时，或者$f, g \to 0$和$f', g' \to 1$，或者$f, g \to 1$和$f', g' \to 0$。假设在$(0, b)$上

1. $f$为正，且$C^2$满足$f'' + Kf \le 0$；
2. 在每个$t$附近，$g$属于$C^2$，并且有$g(t) > 0$时$g'' + \kappa g \ge 0$。

那么在$(0, b)$上
$$ g \ge f > 0 , \qquad \frac{f}{g} \text{ is decreasing} , \qquad \frac{f'}{f} \le \frac{g'}{g} . $$ {#eq:rtop-sturm}
如果$K > \kappa$在$(0, t)$的某一点成立，则在上一个不等式中，$t$处的不等式严格成立。
:::

递减函数可以在一个区间上为常数。

::: proof
*思路：函数$f'g - fg'$不能变大。*

由初始数据，在某个区间$(0, b_1)$上$g > 0$。取最大的$b_1 \le b$。在$(0, b_1)$上设$W = f'g - fg'$。则
$$ W' = f''g - fg'' \le -Kfg + \kappa fg \le 0 , $$ {#eq:rtop-wronskian}
并且当$t \to 0$时，$W(t) \to 0$，对两种初始数据都成立。所以$W \le 0$。这是@eq:rtop-sturm中最后一个不等式，它给出$(\frac{f}{g})' = \frac{W}{g^2} \le 0$。当$t \to 0$时，商$\frac{f}{g}$趋于$1$，所以在$(0, b_1)$上$f \le g$。若$b_1 < b$，则由连续性可知$g(b_1) \ge f(b_1) > 0$，这与$b_1$最大矛盾。所以$b_1 = b$。若在一点$K > \kappa$，则在那里$W' < 0$，并且从此以后$W < 0$。
:::

所以曲率$K$较大的解较小，并且最先达到$0$（@fig:rtop-sturm）。若$f'' + Kf = 0$和$g'' + \kappa g = 0$且$f(0) = g(0) = 0$，则在$f$的第一个零点之前，$g$没有零点。这就是经典的斯图姆定理。我们用这个引理来比较测地线上雅可比场及其他函数沿测地线的长度，并称之为**沿测地线的斯图姆比较**。

::: figure fig:rtop-sturm {fig=g8-rtop-sturm width=1.0}
（a）$f'' + Kf = 0$在条件$f(0) = 0$、$f'(0) = 1$下对数$K(t) = \frac34 + \frac14 \sin 3t$（粗线）的解。由于$\frac12 \le K \le 1$，它位于$\sin t$（下方）与$\sqrt2 \sin\frac{t}{\sqrt2}$（上方）之间。它的第一个零点$3.6446$介于$\pi$与$\sqrt2 \, \pi$之间。（b）三个函数的商$\frac{f'}{f}$按相同的顺序排列。
:::

## 距离的海森矩阵

设$M$完备且连通，$n \ge 2$，$p \in M$，$r(x) = d(p, x)$。由@thm:svar-cut-domain可知，$r = |\exp_p^{-1}|$在$M \setminus (\operatorname{Cut}(p) \cup \{p\})$上光滑。由高斯引理，它的梯度是从$p$出发的单位速度测地线的速度$\partial_r$。由于$\nabla_{\partial_r} \partial_r = 0$，我们有$\operatorname{Hess} r(\partial_r, \cdot) = 0$。对$w \perp \partial_r$，在$\gamma(t)$处，@prop:jac-radial之后的文字给出$\nabla_w \partial_r = U(t) w$，因此
$$ \operatorname{Hess} r(w, w) = \langle U(t) w, w \rangle . $$ {#eq:rtop-hess-u}
在$M_k^2$中我们有$U = \frac{\mathrm{cs}_k}{\mathrm{sn}_k}$。下一个定理是**海森矩阵比较定理**。两个对称双线性形式之间的不等式，是指它对每一对$(w, w)$都成立。

::: theorem thm:rtop-hessian (海森矩阵比较)
设$M$完备且连通，$n \ge 2$，$p \in M$，$r = d(p, \cdot)$，$k \in \mathbb{R}$。

1. 如果$K \ge k$，那么在$M \setminus (\operatorname{Cut}(p) \cup \{p\})$上我们有$r < D_k$和
$$ \operatorname{Hess} r \le \frac{\mathrm{cs}_k(r)}{\mathrm{sn}_k(r)} \, (g - dr^2) . $$ {#eq:rtop-hess-upper}
2. 若$K \le k$，则在$M \setminus (\operatorname{Cut}(p) \cup \{p\})$中满足$r < D_k$的点处
$$ \operatorname{Hess} r \ge \frac{\mathrm{cs}_k(r)}{\mathrm{sn}_k(r)} \, (g - dr^2) . $$ {#eq:rtop-hess-lower}

在$\gamma(t)$处，其中$\gamma$是从$p$出发的单位速度测地线，只需$K$的界对所有包含$\gamma'(s)$、$0 \le s \le t$的平面成立。如果对所有这些平面在某一个$s \in (0, t)$处都严格成立，那么对$w \perp \gamma'(t)$、$w \ne 0$，@eq:rtop-hess-upper和@eq:rtop-hess-lower都是严格的。
:::

::: proof
如果有一个参数是$\partial_r$，则两边都是$0$。所以设$\gamma = \gamma_\xi$，$0 < t_0 < c(\xi)$，并设$w \perp \gamma'(t_0)$为单位向量。在$c(\xi)$以内没有共轭点（@thm:svar-cut-characterization），所以$U$在$(0, c(\xi))$上有定义。

*1.* 设$E$是沿$\gamma$的平行场，满足$E(t_0) = w$，并设$u = \langle UE, E \rangle$。由@eq:jac-radial和柯西–施瓦茨不等式
$$ u' = -|UE|^2 - K(E, \gamma') \le -u^2 - K(E, \gamma') . $$ {#eq:rtop-riccati}
由@prop:jac-radial得$u = \frac{1}{t} + O(t)$。所以$f(t) = t \exp \int_0^t (u(s) - \frac{1}{s}) \, ds$在$(0, c(\xi))$上有定义且为正。它满足$f' = uf$，故得$f \to 0$和$f' \to 1$（当$t \to 0$时），以及$f'' = (u' + u^2) f \le -K(E, \gamma') f$。由@lem:rtop-sturm，取$\kappa = k$，将$f$与$\mathrm{sn}_k$比较。得$\mathrm{sn}_k \ge f > 0$在$(0, c(\xi))$上成立，故$c(\xi) \le D_k$。进一步有$u = \frac{f'}{f} \le \frac{\mathrm{cs}_k}{\mathrm{sn}_k}$。在$t_0$处即为所要证明的结论。

*2.* 设$J$为具有$J(0) = 0$和$J(t_0) = w$的正常雅可比场。它在$(0, c(\xi))$内无零点。存在$|J|' = \frac{\langle J, J' \rangle}{|J|}$且
$$ |J|'' = \frac{|J'|^2 |J|^2 - \langle J, J' \rangle^2}{|J|^3} - \frac{\langle R(J, \gamma')\gamma', J \rangle}{|J|} \ge -K(J, \gamma') \, |J| \ge -k|J| . $$ {#eq:rtop-length}
由@lem:rtop-sturm，取$\kappa = K(J, \gamma')$，在$(0, c(\xi))$中位于$D_k$以下的部分上，将$\mathrm{sn}_k$与$\frac{|J|}{|J'(0)|}$比较。由于$J' = UJ$，该引理给出
$$ \frac{\mathrm{cs}_k}{\mathrm{sn}_k} \le \frac{|J|'}{|J|} = \frac{\langle UJ, J \rangle}{|J|^2} . $$
在$t_0$处，这就是所要证明的结论。在两部分中，@lem:rtop-sturm的最后一句话给出严格不等式。
:::

函数$\mathrm{md}_k \circ r$比$r$更好，因为它对所有方向一视同仁。由@eq:rtop-md，它的海森矩阵是$\mathrm{sn}_k(r) \operatorname{Hess} r + \mathrm{cs}_k(r) \, dr^2$。所以当$K \ge k$时，在$M \setminus \operatorname{Cut}(p)$上，
$$ \operatorname{Hess}(\mathrm{md}_k \circ r) \le \mathrm{cs}_k(r) \, g . $$ {#eq:rtop-md-hessian}
在$p$处由连续性成立，因为$r^2$在那里是光滑的，且$\mathrm{md}_k(r)$是$r^2$的光滑函数。对于$K \le k$和$r < D_k$，相反的不等式成立。

::: example ex:rtop-paraboloid-circle (抛物面上的圆)
在$z = \frac12 (x^2 + y^2)$上，设$p$为最低点。曲线$z = \frac12$是绕轴的半径为$1$的圆，其上各点到$p$的距离为$r = \frac12(\sqrt2 + \operatorname{arsinh} 1) = 1.14779$（@ex:svar-paraboloid）。在度量$dr^2 + f(r)^2 d\theta^2$下，从中心出发的雅可比场是平行场的$f(r)$倍，所以在圆的切向量上有$\operatorname{Hess} r = \frac{f'}{f}$。这里$f$是到轴的距离，且$\frac{f'}{f} = \frac{1}{\sqrt2} = 0.70711$。由于$0 < K \le 1$，它必介于$\cot r = 0.45018$与$\frac1r = 0.87124$之间。
:::

::: check chk:rtop-hessian
1. @thm:rtop-hessian的哪一部分在$\mathbb{C}P^n$上成立？已知$1 \le K \le 4$，求$k$的范围，以及$r$的范围。
2. 为什么$r < D_k$在第二部分是假设，而不是在第一部分？
3. 设$K \ge 0$。证明$\frac12 r^2$在割迹之外满足$\operatorname{Hess}(\frac12 r^2) \le g$。何时取等号？
:::
