---
title: 第一个特征值
---

该方法也适用于函数：我们积分@eq:boch-functions式。数$\lambda$称为紧致连通$M$上$-\Delta$的*特征值*，如果存在光滑的$f \ne 0$满足$-\Delta f = \lambda f$。由@prop:boch-adjoint可得
$$ \lambda \int_M f^2 \, dV_g = (\delta \, df, f) = \int_M |\nabla f|^2 \, dV_g . $$ {#eq:boch-rayleigh}
所以 $\lambda \ge 0$，而 $\lambda = 0$仅对常数成立。最小正特征值是 $\lambda_1$。它在每个紧致的 $M$上存在，但我们不证明这一点。在下面的每个例子中，我们都会找到它。

## 估计

::: theorem thm:boch-lichnerowicz (利钦诺维奇)
设$M$是一个维数为$n \ge 2$的紧致连通黎曼流形，并且$\operatorname{Ric} \ge (n-1)k \, g$，其中$k > 0$是某个数。那么$-\Delta$的每个特征值$\lambda > 0$都满足$\lambda \ge nk$。如果$\lambda = nk$，那么$\lambda$的每个特征函数$f$都满足$\operatorname{Hess} f = -k f \, g$。
:::

这就是 **Lichnerowicz 估计**。

::: proof
设$h_1, \dots, h_n$为对称型$\operatorname{Hess} f$在某点的特征值。则$(\Delta f)^2 = (h_1 + \dots + h_n)^2 \le n(h_1^2 + \dots + h_n^2)$，即
$$ |\operatorname{Hess} f|^2 \ge \tfrac1n (\Delta f)^2 = \tfrac{\lambda^2}{n} f^2 , $$ {#eq:boch-trace}
仅当$\operatorname{Hess} f = \frac1n \Delta f \, g$成立时取等。将@eq:boch-functions与$\Delta f = -\lambda f$相乘并积分，利用@eq:boch-trace、@eq:boch-rayleigh以及$\operatorname{Ric}$的界：
$$ 0 \ge \Big( \frac{\lambda}{n} - \lambda + (n-1)k \Big) \int_M |\nabla f|^2 \, dV_g = (n-1) \Big( k - \frac{\lambda}{n} \Big) \int_M |\nabla f|^2 \, dV_g . $$ {#eq:boch-lichnerowicz}
由于$\lambda > 0$，$f$不是常数，且最后一个积分是正数。因此$\lambda \ge nk$。若$\lambda = nk$，则在每个点处@eq:boch-trace中的等号成立，且$\frac1n \Delta f = -kf$。
:::

在单位球面$S^n$上，高度函数$z$满足$\operatorname{Hess} z = -z g$。所以$-\Delta z = nz$，并且当$k = 1$时达到该下界。是否存在另一类等号成立的流形？

## 等号情形

::: theorem thm:boch-obata (奥巴塔)
设$M$是维数为$n \ge 2$的完备连通黎曼流形，并且$k > 0$。假设$M$上的非常值函数$f$满足
$$ \operatorname{Hess} f = -k f \, g . $$ {#eq:boch-obata}
那么$M$与球面$S^n(1/\sqrt{k})$等距。所以@thm:boch-lichnerowicz中的等号只对这个球面成立。
:::

这就是 **Obata 定理**。证明思路：沿测地线，$f$是余弦函数。所以从$f$的最大值点$p$出发的测地线像在球面上一样分开，并且都在距离$\rho = \pi/\sqrt{k}$处再次相交（@fig:boch-obata）。这就给出了等距，先在该最后一点之外成立，然后处处成立。

::: proof
*1. 最大值。* 设$\gamma$是单位速度测地线，$u = f \circ \gamma$。由@eq:boch-obata得$u'' = -ku$。所以$u$是$\cos \sqrt{k} t$和$\sin \sqrt{k} t$的线性组合。从点$x$出发，沿$\nabla f$方向且$\nabla f(x) \ne 0$。于是$u(t) = a \cos \sqrt{k}(t - t_0)$，其中$a^2 = f(x)^2 + \frac1k |\nabla f(x)|^2$，并且$a > 0$、$0 < t_0 < \rho$。令$p = \gamma(t_0)$，则$f(p) = a$。函数$|\nabla f|^2 + kf^2$在每个方向$Y$上的导数为$2 \operatorname{Hess} f(\nabla f, Y) + 2kf \, Yf = 0$。所以它是常数$ka^2$，且$\nabla f(p) = 0$。用$a$除$f$。于是$f(p) = 1$，且
$$ |\nabla f|^2 = k(1 - f^2) , \qquad f(\exp_p(t\xi)) = \cos \sqrt{k} t \qquad (|\xi| = 1) . $$ {#eq:boch-cosine}
设 $\gamma(t) = \exp_p(t\xi)$ 和 $0 < t < \rho$。则 $\langle \nabla f, \gamma' \rangle = -\sqrt{k} \sin \sqrt{k} t$，而 $|\nabla f|$ 是这个数的绝对值。所以
$$ \nabla f = -\sqrt{k} \, \sin(\sqrt{k} t) \, \gamma'(t) . $$ {#eq:boch-gradient}

*2. 半径为 $\rho$ 的球面。* 映射 $\exp_p$ 在 $B_\rho(0) \subset T_pM$ 上是单射的。对于 $q = \exp_p(t\xi)$ 且满足 $0 \le t < \rho$ 的情形，值 $f(q)$ 给出 $t$；而对于 $t > 0$，向量 $\nabla f(q)$ 给出 $\gamma'(t)$，因此有 $\xi$。现在设 $\xi_s$ 是一组单位向量构成的曲线，满足 $\xi_0 = \xi$，在 $s = 0$ 处导数为 $w \perp \xi$。族 $\exp_p(t\xi_s)$ 的雅可比场具有 $J(0) = 0$ 和 $J'(0) = w$。对 @eq:boch-gradient 在 $s$ 处求导。左边得到 $\nabla_J \nabla f = -kfJ$，右边由对称性 @eq:lcc-symmetry，$\gamma'$ 变为 $J'$。因此对于 $0 < t < \rho$
$$ J' = \sqrt{k} \cot(\sqrt{k} t) \, J , \qquad J(t) = \mathrm{sn}_k(t) \, E(t) , $$ {#eq:boch-jacobi}
其中$\mathrm{sn}_k(t) = \frac{1}{\sqrt{k}} \sin \sqrt{k} t$和$E$是与$E(0) = w$平行的场。由@prop:jac-dexp和@thm:rgeo-gauss-lemma可知，$d\exp_p$在$t\xi$处是双射的，并且在坐标$(r, \xi)$下，度量为$dr^2 + \mathrm{sn}_k(r)^2 \, ds^2$。因此，$\exp_p$是从$B_\rho(0)$到一个开集$U$的微分同胚。

*3. 再一个点。* 由@eq:boch-jacobi可知$J(\rho) = 0$。因此映射$\xi \mapsto \exp_p(\rho\xi)$的导数为$0$。$T_pM$的单位球是连通的，因为$n \ge 2$，所以该映射是常值的。设其值为$q$。则$f(q) = -1$，且$q \notin U$。我们证明$M = U \cup \{q\}$。对于$x \in M$，设$\gamma(t) = \exp_p(t\xi)$，$0 \le t \le \ell$，为从$p$到$x$的一条最短测地线（@thm:hori-hopf-rinow）。若$\ell > \rho$，则它经过$q$。用$\exp_p(t\xi')$把$\xi' \ne \xi$的对应部分替换为从起点到$q$的部分。新曲线长度不变，但在$q$处有拐角。由@cor:rgeo-shortest-is-geodesic知，它不是最短曲线，矛盾。所以$\ell \le \rho$，且$x \in U$或$x = q$。

*4. 球面。* 设$\bar{p} \in S = S^n(1/\sqrt{k})$，并设$I \colon T_pM \to T_{\bar{p}}S$为线性等距。在$S$上，对函数$\sqrt{k} \, z$而言第2步成立，其中以$\bar{p}$为北极。因此，$\Phi = \exp_{\bar{p}} \circ \, I \circ \exp_p^{-1}$是从$U$到不含$-\bar{p}$的$S$的等距。令$\Phi(q) = -\bar{p}$。点$\exp_p(r\xi)$和$\exp_{\bar{p}}(rI\xi)$到$q$和$-\bar{p}$的距离分别至多为$\rho - r$。由@eq:boch-cosine可知，当$f \to -1$时，若一点映到$q$，则$r \to \rho$。因此$\Phi$和$\Phi^{-1}$连续。$M$的从$x$到$y$的一条最短测地线$c$与$q$至多相交一次。$\Phi \circ c$的一或两段长度等于$c$相应各段的长度。所以$d_S(\Phi(x), \Phi(y)) \le d(x, y)$，$\Phi^{-1}$同理。因此$\Phi$保持距离，由@thm:hori-myers-steenrod知它是等距。

若@thm:boch-lichnerowicz式成立，则一个特征函数满足@eq:boch-obata，且一个紧$M$是完备的。
:::

::: figure fig:boch-obata {fig=g8-boch-obata width=0.95}
(a) 单位球面上的函数$f = z$满足$\operatorname{Hess} f = -f g$。等值线画在距$p$为$\frac{\pi}{8}, \frac{2\pi}{8}, \dots, \frac{7\pi}{8}$的距离处。从$p$出发的测地线与这些线正交，并在$q$处再次相交。(b) 沿每条这样的测地线$f = \cos t$，且场$J$的长度为$\sin t$。
:::

为何排除$\mathbb{R}P^n$且$K = k$的情形？存在一条从$p$出发的测地线，经长度$\rho$后返回$p$。那么$f(p)$是$1$且$-1$成立。

## 五个空间

要了解$\lambda_1$，我们必须确信已找出所有特征值。

::: lemma lem:boch-spectrum (完整列表)
设$M$为紧集，设$V_1, V_2, \dots$为光滑函数的线性空间，且满足$-\Delta f = \mu_j f$对$f \in V_j$成立。假设$V_j$的有限和在最大范数下稠密于$C(M)$。则$-\Delta$的每一个特征值都是$\mu_j$之一。
:::

::: proof
设$-\Delta f = \lambda f$，对所有$j$都有$\lambda \ne \mu_j$。对$h \in V_j$，有$\lambda(f, h) = (\delta \, df, h) = (f, \delta \, dh) = \mu_j(f, h)$，所以$(f, h) = 0$。因此对所有$h \in C(M)$，都有$(f, h) = 0$。对$h = f$，这给出$f = 0$。
:::

::: example ex:boch-sphere-spectrum ($S^n$的特征值)
设$P$为$\mathbb{R}^{n+1}$上的$l$次齐次多项式，满足$\sum \partial_i^2 P = 0$。对单位向量$v \perp x$，函数$P(\cos t \, x + \sin t \, v)$在$t = 0$处的二阶导数为$\operatorname{Hess} P(v, v) - lP(x)$。函数$P$沿方向$x$的二阶导数为$l(l-1)P(x)$。对$T_xS^n$的一组正交归一基求和：
$$ \Delta P = -l(l-1)P - nlP = -l(l+n-1)P \qquad \text{on } S^n . $$ {#eq:boch-sphere-spectrum}
这些函数就够了。在$d$次齐次多项式上，令$\langle P, Q \rangle$表示算子$P(\partial_0, \dots, \partial_n)$作用在$Q$上所得的数。不同单项式互相正交，且当$P \ne 0$时$\langle P, P \rangle > 0$。有$\langle |x|^2 P, Q \rangle = \langle P, \sum \partial_i^2 Q \rangle$。因此每个$Q$都是一个调和多项式与$|x|^2 P$之和，其中$P$的次数为$d - 2$。在$S^n$上$|x|^2 = 1$，由归纳法，每个多项式都可表示为调和多项式之和。由@thm:sw-stone-weierstrass，这些多项式在$C(S^n)$中稠密。对每个$l$，$(x_0 + ix_1)^l$的实部调和且不为$0$。因此由@lem:boch-spectrum，特征值为$l(l+n-1)$、$l = 0, 1, 2, \dots$和$\lambda_1 = n$。
:::

::: example ex:boch-five (五个空间)
每种情况中，$nk$是@thm:boch-lichnerowicz的最佳$k$（@fig:boch-ratio）。

- $S^2$有$\lambda_1 = 2$，且$nk = 2$。
- $\mathbb{R}P^n$上的函数即$S^n$上的偶函数。函数$P(x)$与$P(-x)$的平均值在$l$为奇数时为$0$，所以留下的恰好是偶函数$l$，且$\lambda_1 = 2(n+1)$。对$\mathbb{R}P^2$，这是$6$对$2$；对$\mathbb{R}P^3$，是$8$对$3$。
- 在$S^2 \times S^2$上，形如$P(x)Q(y)$的乘积之和稠密。特征值为$l(l+1) + m(m+1)$，所以$\lambda_1 = 2$。这里$\operatorname{Ric} = g$，$k = \frac13$和$nk = \frac43$。
- $\mathbb{C}P^2$与$1 \le K \le 4$有$\operatorname{Ric} = 6g$（@cor:rcur-cpn），$k = 2$和$nk = 8$。设$\pi \colon S^{2n+1} \to \mathbb{C}P^n$为@def:rmet-fubini-study的子浸入。由@lem:rcur-lifts的第2部分可知$\operatorname{Hess}(f \circ \pi)(\bar{X}, \bar{X}) = \operatorname{Hess} f(X, X) \circ \pi$。纤维是大圆，因此$f \circ \pi$的二阶导数为$0$。故$\Delta(f \circ \pi) = (\Delta f) \circ \pi$。对圆作用取平均，将一个次数为$l$的调和多项式变为不变量，且当$l$为奇数时，其结果为$0$，因为$-1$作用。在维度为$2n + 1$的$l = 2j$中，特征值为$2j(2j + 2n) = 4j(j + n)$。对于$j = 1$，函数$|z_0|^2 - |z_1|^2$存在。所以$\lambda_1 = 4(n+1)$，它在$n = 2$时为$12$。
:::

::: figure fig:boch-ratio {fig=g8-boch-ratio width=0.85}
五个空间的第一个特征值$\lambda_1$（实心圆）与上界$nk$（空心圆）。二者只在正球面上相等。
:::

::: check chk:boch-eigenvalue
1. @thm:boch-lichnerowicz的证明在哪里用到$n \ge 2$？在圆周上会怎样？
2. 设$M = S^1(R) \times S^2$，其中圆的半径为$R$。求$\lambda_1$。为什么$R$没有统一的正下界？
3. 在$S^n$上满足$\operatorname{Hess} f = -f g$的函数有哪些？
:::
