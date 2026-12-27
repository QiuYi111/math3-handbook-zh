---
title: 答案与解法
---

## 自我检测

::: answer chk:hpri-opening
1. 在$x = (0, 0, 1)$处，基$u = (1, 0, 0)$、$v = (0, 1, 0)$具有正定向。映射$f$是线性的，并且固定$u$和$v$。所以$\nu_f(x) = u \times v = (0, 0, 1)$。这个向量位于$f(x) = (0, 0, -1)$，它指向球心。
2. 我们有$c_t'(s) = 2\pi i e^{2\pi i s} (1 + 2t e^{2\pi i s})$。它恰好等于$0$，当且仅当$2t = 1$且$e^{2\pi i s} = -1$。所以只有$t = 1/2$不好，此时$s = 1/2$。
3. 一个嵌入的球体在空间中具有内侧和外侧。在通过嵌入的运动过程中，红色一侧始终是外侧，因为$\nu_{f_t}$无法从一侧跳到另一侧。映射$x \mapsto -x$中红色一侧在内部。因此，一个翻转必须包含非单射的映射。
:::

::: answer chk:hpri-regular
1. 我们有$c'(s) = 2\pi i \, e^{2\pi i s} \bigl( 1 + \frac{3}{4} e^{4\pi i s} \bigr)$。该曲线始终在以$1$为圆心、$\frac{3}{4}$为半径的圆盘内，而这个圆盘不包含$0$。所以$c$是正则的，曲线的度数为$0$。转向数是$1$。
2. 在标准形式下，曲线从$0$出发，角度为$0$，速度为$1$。以另一点为基点的圆与$c_0$的标准形式相同。因此$u_0 = u_1$，且对所有$r$都有$c_r = c_0$。
3. 切线环位于$S^1$中。度数不为$0$的闭路会经过$S^1$中的每一个点，因此它的像中没有点$q$。萨德定理也给不出这样的点，因为映射$S^1 \to S^1$可以有非临界点。
:::

::: answer chk:hpri-relations
1. 这个关系由所有满足$L(e_1) > 0$的$(x, y, L)$组成。它是开的。h-原理成立。设$(f, A)$为形式解，满足$a = A(e_1) > 0$和$b = A(e_2)$，并令$g(x_1, x_2) = \int_0^{x_1} a(s, x_2) \, ds$。以$(1 - t)f + tg$为基映射、以$a$和$(1 - t)b + t \partial_2 g$为导数，这些对把$(f, A)$连接到$(g, dg)$。
2. 没有。一个形式解在每个$T_xS^2$上有一个线性映射$L_x \neq 0$。关于球面的度量，它来自一个没有零点的向量场$X$的$L_x(v) = \langle X(x), v \rangle$。于是对每个$x$，$X(x)$和$x \times X(x)$是$T_xS^2$的一组基，因此$TS^2$是平凡的。这与@thm:vbd-ts2-nontrivial矛盾。
3. 这个关系不是开的。所以不存在$\eta > 0$，使得$\Psi$在距离$\eta$以内的所有对都满足这个关系。逼近会离开这个关系。
:::

::: answer chk:hpri-loops
1. 闭路$\gamma(s) = 10 - 9 \cos 2\pi s$从$1$出发，取值在$1$和$19$之间，平均值为$10$。
2. 平面上的所有点。集合$\Omega$是开的且连通的，它的凸包是$\mathbb{R}^2$。
3. 闭路$\Gamma_{i,x}^1$只在$x \in U_i$时才存在。有了它们，$\gamma_x$就会在$x$离开$U_i$的地方发生跳跃。函数$\chi_i(x)$在$x$离开$U_i$之前就降到$0$，因此闭路$\Gamma_{i,x}^{\chi_i(x)}$缩成一个常值闭路。
:::

::: answer chk:hpri-corrugation
1. $\gamma$的平均值是$0 = f'$。因此$\Gamma(u) = \int_0^u \cos 2\pi s \, ds = \frac{1}{2\pi} \sin 2\pi u$、$f_N(x) = \frac{1}{2\pi N} \sin 2\pi N x$和$c_0 = \frac{1}{2\pi}$。
2. 它说明对每个$q$都有$\partial_jf(q) > 0$。所以这个公式只有在$f$已经沿方向$x_j$增加时才能用。
3. 在$0 \leq s < \frac{1}{2}(1 + f'(q))$时闭路为$\gamma_q(s) = 1$，在周期其余部分为$-1$。它的平均值为$f'(q)$。所以当$u = \frac{1}{2}(1 + f'(q))$时$\Gamma(q, u) = (1 - f'(q)) u$，之后$\Gamma(q, u) = (1 + f'(q))(1 - u)$。图像是一个帐篷形。这个例子用区间的平均斜率$\sigma$代替$f'(q)$，使各段都是直线。
:::

::: answer chk:hpri-ample
1. 是的。如果$e_1 \in H$，那么$L'(e_1) = L(e_1)$与$w$无关，切片是$\mathbb{R}^2$或空集。如果$e_1 \notin H$，我们取$v = e_1$。切片是$\mathbb{R}^2 \setminus \{\mathbf{0}\}$，它连通，凸包是$\mathbb{R}^2$。
2. 不对。该切片是圆盘$|w| < 1$，且它就是自身的凸包。
3. 同伦不能改变$K_{j-1}$之外的部分。那里$\chi_1 = 0$，所以$\gamma_q(t\chi_1 N x_j) = \gamma_q(0) = A_j$。取$\gamma_q(tNx_j)$时，列会沿整个环路延伸；到$t = 1$时，它会停在$\gamma_q(Nx_j)$，而不是$A_j$。
:::

::: answer chk:hpri-immersions
1. 一个等价类。形式浸入是一对映射：映射$S^1 \to \mathbb{R}^3$和映射$S^1 \to \mathbb{R}^3 \setminus \{\mathbf{0}\}$。这两个空间都是单连通且连通的，所以所有映射对都同伦。
2. 该定理要求一个族在$C$的邻域内是完整的。该族在$t < 1/3$和$t > 2/3$处是完整的。含$t = 1/3$的点，其邻域内还有更晚的时间，而在那些时间里它不完整。
3. 取$x = (0, 0, 1)$和$t = \frac{1}{2}$，得$A(v) = x \times v$。这把$(1, 0, 0)$映到$(0, 1, 0)$，把$(0, 1, 0)$映到$(-1, 0, 0)$。该矩阵是$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$。
:::

::: answer chk:hpri-flexible
1. 淹没是开映射，所以$f(M)$是开集。它是有界的，所以是闭集。由于$N$连通且$M$非空，有$f(M) = N$，且$N$是紧致的。所以紧致流形到$\mathbb{R}^k$不存在满足$k \geq 1$的淹没。但若$M$是平行化的，且维数至少为$k$，则平凡化的前$k$个坐标给出形式淹没$M \to \mathbb{R}^k$。
2. 对$f(x) = \varepsilon x$，有$|df_x(v)| = \varepsilon|v| < |v|$。对$f(x) = -x$，两条长度相等，所以$f$是等距的。
3. 在公式$(1 - y\kappa_1(x)) c_1'(x)$中，对$|y| < \frac{1}{4}$和$|\kappa_1| < 4$，该因子为正。若允许$\kappa_1(x) = 4$在更宽的带上成立，则在这样的点处，平行曲线在$y = \frac{1}{4}$处的导数为$\mathbf{0}$。
:::

::: answer chk:hpri-computing
1. 当$u$接近$1$时，波$I_1 - u \, \partial_jf(q)$接近$I_2 - \partial_jf(q)$，其绝对值为$10^{-3}$。当$u = 0$时，它为$0$。所以曲线在每个$1/N$的倍数处跳跃$10^{-3}/N$。
2. 在$\zeta = 1$处，有$A = i$、$Z = 0$、$S = 2$和$D = 1 + \sqrt{2}/16 \approx 1.0884$。所以$F_{0,1} = (2^{1/4} i / D, \ \sqrt{2}/4D) \approx (1.0926 \, i, \ 0.3248)$。在$\zeta = i$处，有$A = -i$和$A\zeta = 1$，其中$Z$、$S$、$D$相同。所以$F_{0,1} \approx (1.0926, \ 0.3248)$。四分之一转$R$把第二个点送到第一个点，这与对称性一致。
3. 该引理对每个$d$成立。但对与$n(c)$正交的向量$d$，式@eq:hpri-clear的左边为$0$，检验永远不会成功。在所有长度固定的$d$中，当$d$与$n(c)$同向时，$d \cdot n(c)$最大。
:::

## 习题

::: solution exr:hpri-limacon
作为复数，$c(t) = e^{it} + 2e^{2it}$且$c'(t) = ie^{it}(1 + 4e^{it})$。由于$|1 + 4e^{it}| \geq 3$，曲线是正则的。环路$1 + 4e^{it}$可以经由$\mu + 4e^{it}$移到$4e^{it}$，其中$0 \leq \mu \leq 1$，所以它在$0$处的度数为$1$。乘积的度数是各度数之和。所以$\operatorname{tn}(c) = 1 + 1 = 2$。

若$c(t) = c(t')$，则由$|c(t)|^2 = 5 + 4\cos t$得$\cos t = \cos t'$。所以对二重点有$t' = -t$，而$c(-t) = \overline{c(t)}$表明$c(t)$是实数：$\sin t + 2 \sin 2t = \sin t \, (1 + 4\cos t) = 0$。对$\sin t = 0$，参数$t$和$-t$相同。所以$\cos t = -\frac{1}{4}$，于是$c(t) = \cos t + 2(2\cos^2 t - 1) = -\frac{1}{4} - \frac{7}{4} = -2$。二重点为$(-2, 0)$。
:::

::: solution exr:hpri-one-double-point
设$a$和$b$是双点处的两个速度向量。曲线以速度$a$离开该点，以速度$b$返回，再以速度$b$前进，又以速度$a$返回。所以它由两条简单闭曲线组成，每条在双点处有一个角。在第一条曲线的角处，方向从$b$变为$a$，转过外角$\alpha \in (-\pi, \pi)$。这个角不是$\pi$或$0$，因为切线不同。在第二条曲线的角处，方向从$a$变为$b$，转过角$-\alpha$。

由简单闭曲线定理，第一条曲线光滑部分的切线转角为$\pm 2\pi - \alpha$，第二条为$\pm 2\pi + \alpha$。两者之和为$4\pi$、$0$或$-4\pi$。所以转向数为$2$、$0$或$-2$。

@ex:hpri-turning的八字形转向数为$0$。@exr:hpri-limacon的曲线转向数为$2$，反向时为$-2$。两者都只有一个二重点。
:::

::: solution exr:hpri-det-ample
1. 设$H$由$h$张成，且$L(h) = z$。若$z = \mathbf{0}$，则切片为空。否则，它是满足$\det(z, w) \neq 0$的$w$的集合。它们是直线$\mathbb{R}z$两侧的两个开半平面。每个都是连通分量，也是自身的凸包。所以该关系不是充分的。
2. 是的。若$L(h) \neq \mathbf{0}$，切片是$\mathbb{R}^2$。若$L(h) = \mathbf{0}$，切片是$\mathbb{R}^2 \setminus \{\mathbf{0}\}$，它连通，凸包为$\mathbb{R}^2$。
3. 若映射$f$上存在形式解，则$f$附近存在一个映射，其微分处处不为$0$。对球面，投影$(x, y, z) \mapsto (x, y)$是一个解：投影的核是竖直方向，所以其微分在每个切平面上的秩至少为$1$。
:::

::: solution exr:hpri-half-circle
1. 这个环路在相等的角度上花费相等的时间。所以它的平均值为$\frac{1}{\pi} \int_{-\pi/2}^{\pi/2} e^{i\theta} \, d\theta = \frac{2}{\pi}$。
2. 它们是开半圆盘$\{|g| < 1, \operatorname{Re} g > 0\}$中的点，以及$B$中的点。

*没有其他点。* 平均值位于闭集$B$的凸包内。这个凸包是闭半圆盘。设平均值为$g$，其中$|g| = 1$。则$\int_0^1 (1 - \operatorname{Re}(\overline{g}\gamma)) \, ds = 0$，其被积函数不小于$0$。所以处处$\gamma = g$，且$g \in B$。若$\operatorname{Re} g = 0$，则处处$\operatorname{Re} \gamma = 0$。所以$\gamma$只取$i$和$-i$，由连续性知它是常数。

*所有这些点。* $B$中的一点是常数环路的平均值。开半圆盘中的点$g$位于$B$凸包的内部。所以第1部分的环路包围$g$。@lem:hpri-loop的证明第3步改变速度，使平均值成为$g$。它只用到环路包围$g$，而没有用到集合是开的。
:::

::: solution exr:hpri-eight-disc
1. 由于$c'(s) = df_{e^{2\pi i s}}(2\pi i e^{2\pi i s})$且$df$是单射，所以$c$是正则的。对$0 \leq r \leq 1$，考虑环路$s \mapsto df_{re^{2\pi i s}}(i e^{2\pi i s})$。它们没有零点，且连续依赖于$r$。所以$c'/|c'|$的度数等于$s \mapsto df_{\mathbf{0}}(i e^{2\pi i s})$的度数。行列式为正的矩阵构成的群是连通的。所以当$\det df_{\mathbf{0}} > 0$时，该环路可以移到$ie^{2\pi i s}$；当$\det df_{\mathbf{0}} < 0$时，可以移到它的镜像。度数为$1$或$-1$。八字形的度数为$0$。

2. 集合$f^{-1}(p)$是紧致圆盘的闭子集，其点是孤立的，因为$f$是局部微分同胚。所以它是有限的，且不与边界相交。设$\overline{D_1}, \dots, \overline{D_r}$为围绕这些点的互不相交的小闭圆盘。设$\eta$为围绕$p$的角形式，使环路的绕数为$\frac{1}{2\pi}$乘以$\eta$的积分。它是闭的。由斯托克斯定理（@thm:stk-stokes）对$f^*\eta$在$\overline{D} \setminus \bigcup D_i$上的应用，$c$的绕数是各环路$f(x_i + \varrho e^{2\pi i s})$的绕数之和，其中$x_i$是$D_i$的圆心，$\varrho$是半径。当$\varrho$很小时，向量$\bigl( f(x_i + \varrho e^{2\pi i s}) - p \bigr)/\varrho$接近$df_{x_i}(e^{2\pi i s})$。所以该绕数是$\det df_{x_i}$的符号。圆盘连通，所以$\overline{D}$中各点的符号相同。

3. 有$c'(\theta) = (-\sin\theta, 3\cos 3\theta)$。若$\sin\theta = 0$，则$\cos 3\theta = \pm 1$，所以$c$是正则的。切点在方向$(0, 1)$上只在$\theta = 0$处出现，且在该处$-\sin\theta$由正变负。所以方向每周期按正向从右到左经过$(0, 1)$一次。所以次数为$1$。

对于围绕$p = (p_1, 0)$的绕数，我们数$c$穿过$p$右侧的射线：向上穿过为$+1$，向下穿过为$-1$。曲线在$\theta = 0$处向上穿过第一轴，交点为$x = 1$；在$\theta = \pm\pi/3$处向下穿过，交点为$x = \frac{1}{2}$。其他穿越的贡献为$x < 0$。所以当$p_1 = \frac{3}{4}$时绕数为$1$，当$p_1 = 0$时绕数为$1 - 2 = -1$。两者符号不同。由第2部分，不存在以此为边界的浸入圆盘。
:::

::: solution exr:hpri-rank-ample
1. 设$S = W_1 \cup \dots \cup W_l$，且设$w_0, w_1 \notin S$。若从$w_0$到$z$的线段与$W_i$相交，则$z$位于由$w_0$和$W_i$张成的仿射子空间中。其余维数至少为$1$。对$w_1$也是如此。有限多个真仿射子空间不能填满$\mathbb{R}^n$。所以存在$z$，使两条线段都避开$S$，且$\mathbb{R}^n \setminus S$连通。

设$w \in S$，选取一个单位向量$e$，它不平行于任何一个包含$w$的$W_i$。当$\mu > 0$很小时，点$w \pm \mu e$不在这些$W_i$中。它们也不在其他的$W_i$中，因为这些集合是闭的，且不包含$w$。所以$w$是$S$外两个点的中点。

2. 我们有$\operatorname{rank} L \geq r$当且仅当某个$r \times r$的余子式不为$0$。所以该关系是恰当的。设$\varrho$为$L|_H$的秩。$L'$的秩为$\varrho$当$w \in L(H)$成立时，否则为$\varrho + 1$。因此当$\varrho \geq r$时，切片是整个$T_yN$；当$\varrho < r - 1$时，切片为空；当$\varrho = r - 1$时，切片为$T_yN \setminus L(H)$。最后一种情形发生，因为$r - 1 \leq m - 1$。此处$L(H)$的余维数为$n - r + 1$。当$r < n$时，它至少为$2$，且第 1 部分表明该关系是恰当的。当$r = n$时，它为$1$，切片由两个开半空间组成，且该关系不是恰当的。

当$r = m < n$时，这又是@prop:hpri-immersions-ample。当$r = n$时，这是淹没映射的关系。
:::

::: solution exr:hpri-genus-two
1. 曲面$\Sigma$是两个环面$T_1$和$T_2$的连通和（@def:cw-connected-sum）。所以它由$T_1 \setminus D_1$、$T_2 \setminus D_2$以及连接两个边界圆的管状部分$S^1 \times [-1, 1]$组成。对于$D_i$，我们取点$(\frac{1}{2}, \frac{1}{2})$周围半径为$0.45$的开圆盘。

*把洞变大一些。* 如@ex:hpri-torus-point所示，$\Sigma \setminus \{q\}$与$\Sigma \setminus \overline{E}$微分同胚，其中$\overline{E}$是围绕$q$的闭圆盘。我们可以将$q$移入管状部分。设$J \subset S^1$是一条短的开弧，设$\overline{E}$是一个包含$(S^1 \setminus J) \times [-1, 1]$并略微伸入两个环面的圆盘。那么$\Sigma \setminus \overline{E}$位于$T_1 \setminus D_1$、$T_2 \setminus D_2$与带状区域$J \times [-1, 1]$的并集中。

*浸入。*例子中的紧集$T \setminus D_i$位于开集$W$内。因此，$g$在它附近的一个邻域内是浸入。第一个环面使用$g$；第二个环面先用$g$，再向右做一次长平移。如果$J$很短，那么$g$在圆周$J$的弧$\partial D_i$附近是单射。在平面上选一条路径：它从$D_1$的一侧垂直离开第一段弧的像，又从$D_2$的一侧垂直到达第二段弧的像。这条路径周围的一条细带是带面的一个浸入。它可能穿过图中的其他部分。曲面有定向，并且各部分都保持这个定向，因此这条细带在两端都能接上，不会发生扭转。在两条弧附近做平滑处理后，我们得到$\Sigma \setminus \overline{E}$的一个浸入。

2. 设$f$是曲面$B$在平面中的浸入。若基$(u, v)$满足$\det(df_x(u), df_x(v)) > 0$，则称它为$T_xB$的正基。这是$B$的一个定向。莫比乌斯带没有定向（@prop:stk-mobius）。所以它不能浸入平面。

同样的论证适用于形式浸入$(f, A)$，其中用$A_x$代替$df_x$。所以这与@thm:hpri-open-manifolds并不冲突：莫比乌斯带是开的，但不存在形式浸入。
:::

::: solution exr:hpri-loop-plane
1. 集合$\operatorname{conv} \Omega$是开的，因为$\Omega$是开的。所以它包含以$g$为中心的一个小正方形。每个角都是$\Omega$中有限多个点的凸组合。设$q_1, \dots, q_r$为所有这些点。那么$g$位于它们凸包的内部。因为$\Omega$是开的且连通的，所以存在从$b$经过$q_1, \dots, q_r$再回到$b$的闭多边形$\kappa \colon [0, 1] \to \Omega$。设$z = \int_0^1 \kappa$为这个多边形的平均。这条闭路沿$\kappa$走过，并且时间乘以$\varepsilon$，在时间$\tau_i$内停在$q_i$。总时间为$\varepsilon + \sum \tau_i = 1$，平均值为
$$ \varepsilon z + \sum_{i=1}^r \tau_i q_i . $$

2. 设$g_\varepsilon = (g - \varepsilon z)/(1 - \varepsilon)$。当$\varepsilon \to 0$时，它趋于$g$。所以对于小的$\varepsilon > 0$，它位于$q_i$、$g_\varepsilon = \sum \lambda_i q_i$的凸包中，其中$\lambda_i \geq 0$且$\sum \lambda_i = 1$。取$\tau_i = (1 - \varepsilon)\lambda_i$。那么$\varepsilon + \sum \tau_i = 1$，且平均值为$\varepsilon z + (1 - \varepsilon) g_\varepsilon = g$。

3. 在选择时间之前把$\kappa$磨光：沿每条边以步长$h$走@eq:pou-step。那么$\kappa$在每个角附近、在$q_i$附近以及在其端点附近都保持不变。在$q_i$处停止，并作周期延拓，可使闭路保持光滑。各点保持不变。平均点$z$可以是另一个点，第 1 部分和第 2 部分也适用于它。

4. 多边形需要$\Omega$是连通且开的：连通的开集可以通过多边形连通。$g$位于有限多个点的凸包的*内部*，这需要$\Omega$是开的。在@exr:hpri-half-circle中，该集合不是开的，点$si$的数$|s| < 1$不是平均值。
:::

::: solution exr:hpri-torus-curves
1. 形式浸入是一对映射$(f, \alpha)$，即$f \colon S^1 \to T$和$\alpha \colon S^1 \to \mathbb{R}^2 \setminus \{\mathbf{0}\}$，两者可以独立移动。将$f$提升为$\tilde{f} \colon \mathbb{R} \to \mathbb{R}^2$，其中$\tilde{f}(s + 1) = \tilde{f}(s) + (a, b)$，并满足$(a, b) \in \mathbb{Z}^2$。这个向量与提升无关，并且它在同伦过程中保持不变，因为它是一个连续依赖于时间的整数向量。如果两个映射有相同的向量，那么它们提升之间的线段给出一个同伦。对于$\alpha$，$\alpha/|\alpha|$的度数$k$是唯一的不变量（@prop:fgrp-circle-classes）。所以这些类对应于三元组$(a, b, k)$。

2. 因为$1 < 2$，所以@thm:hpri-smale-hirsch适用。浸入的类也对应于三元组$(a, b, k)$，并且每个三元组都会出现。

3. 对于$k \neq 0$和$R > |(a, b)|$，曲线
$$ c(s) = s \, (a, b) + \frac{R}{2\pi i k} \, e^{2\pi i k s} \quad \text{has the derivative} \quad c'(s) = (a, b) + R e^{2\pi i k s} . $$
导数没有零点，且其度数为$k$。所以$c$属于$(a, b, k)$，当$(a, b) = (0, 0)$时也一样。当$k = 0$且$(a, b) \neq (0, 0)$时，取具有常导数的$c(s) = s(a, b)$。三元组$(0, 0, 0)$属于一个小八字。

直线$c(s) = (s, 0)$与类$(1, 0, 1)$的曲线作为闭路是同伦的，但不是正则同伦的。后者看起来像直线带有一个小环。
:::

::: solution exr:hpri-diffeo-turning
我们有$\psi(tx) - \psi(\mathbf{0}) = \int_0^1 \frac{d}{d\tau} \psi(\tau t x) \, d\tau = t \int_0^1 d\psi_{\tau t x}(x) \, d\tau$。所以当$t \neq 0$时，$\psi_t(x) = \int_0^1 d\psi_{\tau t x}(x) \, d\tau$。右边对$(t, x)$关于所有$t$都是光滑的，且$\psi_0 = d\psi_{\mathbf{0}}$。当$t \neq 0$时，映射$\psi_t$是微分同胚，且$\psi_0$是可逆线性映射。所以$\psi_t \circ c$（$0 \leq t \leq 1$）是从$d\psi_{\mathbf{0}} \circ c$到$\psi \circ c - \psi(\mathbf{0})$的正则同伦。平移不改变导数。因此$\operatorname{tn}(\psi \circ c) = \operatorname{tn}(d\psi_{\mathbf{0}} \circ c)$由@prop:hpri-turning得到。

如果$\det d\psi_{\mathbf{0}} > 0$，则存在从$d\psi_{\mathbf{0}}$到$I$的可逆矩阵光滑道路，它给出从$d\psi_{\mathbf{0}} \circ c$到$c$的正则同伦。如果行列式为负，则存在到反射$(x, y) \mapsto (x, -y)$的这样的路径。$c$的镜像具有转向数$-\operatorname{tn}(c)$。$\det d\psi$的符号在所有点上都相同，因为平面是连通的。
:::

::: solution exr:hpri-frames
1. 在证明@prop:hpri-explicit时，映射$C$在$p = 1$上是单射，且$E$在包含$C \circ G_{t,1}$的值的集合上是单射。所以对于非两极的点，$F_{t,1}$在某个点取相同值当且仅当$G_{t,1}$也如此。两个极点都映到$\mathbf{0}$。没有其他点映到那里：$E(w, z) = \mathbf{0}$需要$w = 0$和$z = -1/a$，但这违反$1 + 2az > 0$。所以$\mathbf{0}$只是两个点的像。映射$F_{-t,1}$和$F_{t,1}$相差一个球面的微分同胚和空间的一个旋转，所以它们有同样多的三重点。

2. 当$t = 0$时，我们有$w = i(hu + \overline{u})$，且它等于$0$当且仅当$h = -\overline{u}^2$。右边必须是实数，所以$\overline{u}^2 = 1$且$h = -1$，或$\overline{u}^2 = -1$且$h = 1$。这给出四个点$(h, \varphi) = (-1, 0), (-1, \pi), (1, \frac{\pi}{2}), (1, -\frac{\pi}{2})$。在每种情形下$\sin 2\varphi = 0$，所以$z = 0$。四张片在原点相交。

3. 程序`TriplePoints`在`examples/G9/immersions/triple.go`中。未知数是柱面上的三个点，即六个数，而方程$G(h_1, \varphi_1) = G(h_2, \varphi_2) = G(h_3, \varphi_3)$也是六个。该方法从三元组网格出发，并去掉其中两个点相等的解。它找到

- 当$t = 0$时有一个点，即第 2 部分的四重点；
- 对于每个满足$i \leq 37$的$t = 0.015 \, i$有四个三重点，所以当$t \leq 0.555$时也一样；
- 当$i \geq 38$时没有三重点，所以当$t \geq 0.570$时也一样。

Bednorz 和 Bednorz 计算了三重点成对相遇并消失的时刻：$t = (\sqrt{17} - 3)/2 \approx 0.5616$[@bednorz2019]。它介于$0.555$和$0.570$之间。

当$t$很小时，四重点分裂成四个三重点：每个三重点属于四张片中的三张。

该程序不证明这些计数。如果没有起点导向某个解，这个解就可能被漏掉。另外，浮点运算中的小残差也不能证明附近有精确解。牛顿法的区间版本可以证明所找到的解。要断言没有其他解，需要对所有盒进行检验，如@alg:hpri-crease-test中所述。

四重点的出现并非偶然。Banchoff 和 Max 的定理指出，球面的每次翻转都有一个四重点。Hughes 给出了另一个证明@hughes1985。
:::

::: solution exr:hpri-lean-loop
取以点$(g_1, g_2)$为圆心、半径为$R = 1 + |g_1| + |g_2|$的圆，其高度恒为$g_3$。它的平均值为$g$，因为余弦和正弦在一个周期上的平均值都是$0$。中心是圆内的一点，因为$g_1^2 + g_2^2 < R^2$。

```lean
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv

open Real

example (g : ℝ × ℝ × ℝ) : ∃ γ : ℝ → ℝ × ℝ × ℝ,
    ContDiff ℝ ⊤ γ ∧ (∀ s, γ (s + 1) = γ s) ∧
    (∀ s, (γ s).1 ≠ 0 ∨ (γ s).2.1 ≠ 0) ∧
    ∫ s in (0 : ℝ)..1, (γ s).1 = g.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.1 = g.2.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.2 = g.2.2 := by
  obtain ⟨a, b, c⟩ := g
  set R := 1 + |a| + |b| with hR
  have hcos : ∫ s in (0 : ℝ)..1, cos (2 * π * s) = 0 := by
    rw [intervalIntegral.integral_comp_mul_left cos (by positivity : 2 * π ≠ 0)]
    simp [sin_two_pi]
  have hsin : ∫ s in (0 : ℝ)..1, sin (2 * π * s) = 0 := by
    rw [intervalIntegral.integral_comp_mul_left sin (by positivity : 2 * π ≠ 0)]
    simp [cos_two_pi]
  refine ⟨fun s => (a + R * cos (2 * π * s), b + R * sin (2 * π * s), c),
    by fun_prop, fun s => ?_, fun s => ?_, ?_, ?_, by simp⟩
  · have h : 2 * π * (s + 1) = 2 * π * s + 2 * π := by ring
    simp only [h, cos_add_two_pi, sin_add_two_pi]
  · by_contra! h
    have h1 : R * cos (2 * π * s) = -a := by linarith [h.1]
    have h2 : R * sin (2 * π * s) = -b := by linarith [h.2]
    have h3 : R ^ 2 = a ^ 2 + b ^ 2 := by
      calc R ^ 2 = (R * cos (2 * π * s)) ^ 2 + (R * sin (2 * π * s)) ^ 2 := by
            linear_combination -R ^ 2 * sin_sq_add_cos_sq (2 * π * s)
        _ = a ^ 2 + b ^ 2 := by rw [h1, h2]; ring
    nlinarith [abs_nonneg a, abs_nonneg b, sq_abs a, sq_abs b,
      mul_nonneg (abs_nonneg a) (abs_nonneg b)]
  · rw [intervalIntegral.integral_add (by simp) (by
      apply Continuous.intervalIntegrable; fun_prop)]
    simp [hcos]
  · rw [intervalIntegral.integral_add (by simp) (by
      apply Continuous.intervalIntegrable; fun_prop)]
    simp [hsin]
```
:::

::: solution exr:hpri-space-classes
1. 这是第 2 部分的$N = \mathbb{R}^n$情形：任意两个$\mathbb{R}^n$中的闭路都是同伦的。

2. 经平凡化后，$TN$中$S^1$到$N$的正式浸入是一对映射$f \colon S^1 \to N$和$\alpha \colon S^1 \to \mathbb{R}^n \setminus \{\mathbf{0}\}$。第二个空间同伦等价于$S^{n-1}$，且$n - 1 \geq 2$。因此它是连通的且单连通的（@prop:fgrp-sphere），所有映射$\alpha$是同伦的。因此，两个正式浸入在基点可移动的情况下同伦，当且仅当它们的映射$f$同伦。由@thm:hpri-smale-hirsch可知，在$1 < n$成立的情况下，浸入的正则同伦也具有相同的性质。

$N$中的闭合曲线同伦于一条光滑曲线$f$（@cor:trnv-smooth-homotopy）。当$\alpha \neq \mathbf{0}$取常值时，它是一个形式浸入。定理的第1部分将它连接到一条浸入上，其基础映射构成闭合曲线间的同伦。

3. 群$S^3$和$SO(3)$是可平行化的（@prop:lgp-orientable），$S^1 \times \mathbb{R}^2$也是。

- 在$S^3$中所有环路都同伦，因此只有一个类。
- 这个群$\pi_1(SO(3))$有两个元素。它是阿贝尔群，因此移动基点无关紧要，共有两个类。
- 在$S^1 \times \mathbb{R}^2$中，环路按照其第一个成分的度数进行分类。因此，每个整数对应一个类别。
:::

::: solution exr:hpri-sphere-two-classes
由@ex:hpri-sphere-curves可知，正则同伦的曲线具有相同的符号。下面证明反之亦然。

1. 因为$1/z = \overline{z}/|z|^2$，所以得到
$$ \psi(1/z) = \frac{\bigl( 2\overline{z}/|z|^2, \ 1/|z|^2 - 1 \bigr)}{1/|z|^2 + 1} = \frac{\bigl( 2\overline{z}, \ 1 - |z|^2 \bigr)}{1 + |z|^2} . $$
所以$\psi(1/z)$由$\psi(z) = (x, y, z')$经映射$(x, y, z') \mapsto (x, -y, -z')$得到。这是绕第一根轴的旋转，角度为$\pi$。绕$\pi t$旋转（$0 \leq t \leq 1$）时，$\psi \circ c$会沿着球面上的正则曲线变成$\psi \circ (1/c)$。

2. $1/c$的导数是$-c'/c^2$。所以它没有零点，其方向的度数是$c'$的度数减去两倍的$c$的度数。因子$-1$的度数是$0$。

3. 选择 $\mu$ 与 $1/|k| < \mu < 1$，并放置 $c(s) = e^{2\pi i s} + \mu e^{2\pi i k s}$。第一项的绝对值较大，因此围绕 $0$ 的环绕数是 $1$。在导数 $2\pi i (e^{2\pi i s} + \mu k e^{2\pi i k s})$ 中，第二项的绝对值较大，因此转向数是 $k$。对于环绕数 $-1$，同样取 $e^{-2\pi i s} + \mu e^{2\pi i k s}$。

4. 设$c$是$S^2$上的一条正则闭曲线。$S^1$上的点全都是临界点，因此由@thm:pou-sard可知，存在图像之外的一点。将球面旋转，把这一点转到北极；旋转过程给出一个正则同伦。所以，先让经过北极的曲线离开北极。于是每条曲线都正则同伦于$\psi \circ c$，其中$c$是平面上的一条曲线。由@thm:hpri-whitney-graustein可知，它在球面上的类只取决于$k = \operatorname{tn}(c)$。记这个类为$[k]$。

第1到第3部分对$|k| \geq 2$给出了$[k] = [k - 2]$和$[k] = [k + 2]$。圆$e^{2\pi i s}$有$k = 1$和$w = 1$，所以$[1] = [-1]$。因此，对于偶数$k$，每次走$2$直到$[0]$；对于奇数$k$，到达$[1]$。符号是$\varepsilon = (-1)^k$。所以符号相同的两条曲线属于同一个类，并且恰有两个类。
:::

::: solution exr:hpri-twice-dimension
1. @cor:trnv-generic，因为$2m \geq 2m$。这些浸入对每个距离$f$都接近$d_q$，所以一直到$q$阶的所有导数也接近。那里的证明利用了对小秩喷流集合的横截性。

2. 由@thm:msrd-whitney可知，可以取$M \subseteq \mathbb{R}^K$。设$UM$是$M$的单位切向量组成的集合。它是一个$2m - 1$维流形，是函数$|v|^2$在$TM$上的水平集。设$\mathcal{L}$是线性映射$B \colon \mathbb{R}^K \to \mathbb{R}^{2m}$组成的空间，并设$\Phi(v, B) = Bv$定义在$UM \times \mathcal{L}$上。因为$v \neq \mathbf{0}$，$\mathbb{R}^{2m}$中的每个向量都具有$B'v$的形式。所以$\Phi$是淹没。”由@thm:trnv-parametric可知，对几乎所有的$B$，映射$v \mapsto Bv$与$\{\mathbf{0}\}$横截。因为$\dim UM < 2m$，该映射没有零点。所以$B$在$M$上的限制$g_0$是浸入。

3. 目标是$\mathbb{R}^{2m}$，所以它的所有切空间都相同。因此$(f, dg_0)$是形式浸入，基础映射为$f$。因为$m < 2m$，浸入关系是开的，而且是充足的。@thm:hpri-ample中$P$取点、$C = \varnothing$取空集，得到从$(f, dg_0)$到全纯对$(g, dg)$的同伦，且$|g - f| < \delta$。

4. 这个对$(f, e^{2\pi i k s})$是$S^1$到$\mathbb{C}$的形式浸入。和第3部分一样，存在一条正则闭曲线$c$，满足$|c - f| < \varepsilon$，并且$(c, c')$同伦于$(f, e^{2\pi i k s})$。所以$c'/|c'|$的度数是$k$。

在第1部分中，导数也接近。如果$f$是正则的，且$d_1(f, g)$很小，那么$g$具有相同的转向数。在本部分中，只有函数值接近。曲线$c$跟随$f$，带有很多小波浪或小圈，而$c'$远离$f'$。
:::

::: solution exr:hpri-corrugation-constant
1. 设$\beta(s) = \gamma_q(s) - \partial_jf(q)$。它在$[0, 1]$上的积分是$\mathbf{0}$。所以对$0 \leq u \leq 1$，有$\Gamma(q, u) = \int_0^u \beta = -\int_u^1 \beta$，并且
$$ 2 |\Gamma(q, u)| \leq \int_0^u |\beta| + \int_u^1 |\beta| = \int_0^1 |\beta| . $$
由于$\Gamma$在$u$中具有周期$1$，因此对所有$u$成立。

2. 由柯西—施瓦茨不等式，并且因为$\partial_jf$是$\gamma_q$的平均值，
$$ \Bigl( \int_0^1 |\beta| \Bigr)^2 \leq \int_0^1 |\beta|^2 = \int_0^1 |\gamma_q|^2 - |\partial_jf(q)|^2 \leq \ell^2 - |\partial_jf(q)|^2 . $$
现在$|f_N - f| = |\Gamma(q, Nx_j)|/N$连同第1部分给出结论。

3. 设$f = 0$定义在$\mathbb{R}$上。对较小的$\mu > 0$，设$\gamma$是一条光滑环路，取值于$[-1, 1]$，是奇函数，在$[0, \frac{1}{2}]$上至少为$0$，并且在$[\mu, \frac{1}{2} - \mu]$上等于$1$。它的平均值是$0$，且$\ell = 1$。所以上界是$1/2N$。在$x = 1/2N$处有$f_N(x) = \frac{1}{N} \int_0^{1/2} \gamma \geq \frac{1}{N}(\frac{1}{2} - 2\mu)$。当$\mu \to 0$时，它任意接近这个上界。

4. 这里$|c'| = 2\pi$且$\ell = 6\pi$。所以$\frac{1}{2}\sqrt{36\pi^2 - 4\pi^2} = 2\sqrt{2}\,\pi \approx 8.886$，并且$|c_N - c| \leq 8.886/N$。表中大约有$3.7/N$。该界对所有取这些值的环路都成立。例子中的特殊环路更好：它们在每个周期中两次经过平均方向。当$N \geq 889$时，距离一定至多为$0.01$。
:::

::: solution exr:hpri-stable-range
设$\mathcal{L}$是线性映射$B \colon \mathbb{R}^K \to \mathbb{R}^n$组成的空间，设$UM$是单位切向量组成的流形，维数为$2m - 1$。在$UM \times (0, 1) \times \mathcal{L}$上，令
$$ \Phi(v, t, B) = d(f_t)(v) = (1 - t) \, df_0(v) + t \, df_1(v) + t(1 - t) \, Bv . $$
沿方向$B' \in \mathcal{L}$的导数是$t(1 - t)B'v$。因为$v \neq \mathbf{0}$且$t(1 - t) \neq 0$，这些向量张成$\mathbb{R}^n$。所以$\Phi$是淹没。由@thm:trnv-parametric可知，对几乎所有的$B$，映射$\Phi(\cdot, \cdot, B)$与$\{\mathbf{0}\}$横截。它的定义域的维数是$2m < n$。所以它没有零点。对于这样的$B$，满足$0 < t < 1$的所有$f_t$都是浸入；由假设，$f_0$、$f_1$也是浸入。该族关于$(x, t)$光滑。所以它是正则同伦。

对于$m = 1$和$2m = 2$，该命题不成立：平面上转向数不同的两条闭曲线不是正则同伦的。证明不再奏效，因为从$2$维流形到$\mathbb{R}^2$的映射可以有零点，而且在小的改变之下零点仍然保留。
:::

::: solution exr:hpri-boy
1. $\mathbb{RP}^2$在点$\{x, -x\}$处的切向量是$\{(x, v), (-x, -v)\}$。理由是：映射$x \mapsto -x$的微分是$v \mapsto -v$。有$A_{-x}(-v) = (-x) \times (-v) = A_x(v)$。所以$A$在$\mathbb{RP}^2$的切丛上良定义。它光滑，而且是单射，因为对垂直于$x$的$v$，有$|x \times v| = |v|$。连同常值映射$\mathbf{0}$，它是$\mathbb{RP}^2$到$\mathbb{R}^3$的形式浸入。因为$2 < 3$，@thm:hpri-smale-hirsch的第1部分给出浸入$b$。Boy早在这个定理之前就手动找到了一个例子，这个曲面以他的名字命名。

2. 设$\alpha(x) = -x$。这是$S^2$的微分同胚，所以对每个$t$，$H_t \circ \alpha$都是浸入。有$g \circ \alpha = g$。沿$H_t$从$\iota$到$g$，再沿$H_{1-t} \circ \alpha$从$g = g \circ \alpha$到$\iota \circ \alpha = -\iota$。通过$h$，两部分光滑地接在一起。所以后半部分显示的是前半部分的反向，球面上相对的两点互换。由@cor:hpri-smale-sphere可知，同伦$H$存在。Francis和Morin描述了一个可以画出来的例子，它由Shapiro找到[@francismorin1980]。

3. 设$(u, v)$是$T_xS^2$的正基。则$\det(-x, -v, -u) = \det(x, u, v) > 0$，所以$(-v, -u)$是$T_{-x}S^2$的正基。由$g \circ \alpha = g$得$dg_{-x}(-v) = dg_x(v)$和$dg_{-x}(-u) = dg_x(u)$。所以$\nu(-x)$与$dg_x(v) \times dg_x(u)$同向，并且$\nu(-x) = -\nu(x)$。因此$g_\varepsilon(-x) = g(x) - \varepsilon\nu(x) = g_{-\varepsilon}(x)$。当$\varepsilon = 0$时，映射$g_\varepsilon$是浸入，$S^2$是紧的，并且秩条件是开条件。所以当$|\varepsilon|$很小时，$g_\varepsilon$是浸入。

当$\varepsilon > 0$很小时，曲面$g_\varepsilon(S^2)$以两层覆盖Boy曲面，每层分别在距离$\varepsilon$的两侧。当$\varepsilon$经过$0$时，两层合拢、互相穿过，然后交换位置。集合$g_{-\varepsilon}(S^2)$等于$g_\varepsilon(S^2)$，但红色一侧和蓝色一侧的角色互换了。

4. @prop:hpri-explicit的中点满足$F_{0,1}(\zeta, s) = R \bigl( F_{0,1}(i\zeta, -s) \bigr)$。两种情形下，把球面定向反转的微分同胚都是空间的一个运动：前者为$(\zeta, s) \mapsto (i\zeta, -s)$与四分之一转$R$，后者为$\alpha$与恒等映射。两种情形下，翻转的后半程都是把前半程倒着走一遍，再复合这两个映射。在第2部分中，中间曲面上的每一点都被覆盖两次。在@prop:hpri-explicit中并非如此：映射$F_{0,1}$在若干曲线之外是单射。
:::
