---
title: 余向量场
---

第2章在流形$M$的每一点$p$处附上余切空间$T_p^*M$，即$T_pM$的对偶空间，并把这些空间收集成余切丛$T^*M$（@def:tgt-cotangent-bundle）。由@sec:vbd-constructions可知，$T^*M$是对偶丛$(TM)^*$，是一个秩为$n$的向量丛。向量场是$TM$的一个截面。同样地，余向量场是$T^*M$的一个截面。

::: definition def:tlie-covector-field (余向量场)
设$M$是一个光滑流形。$M$上的**余向量场**是余切丛$T^*M$（@def:vbd-section）的一个截面$\omega$：它对每个点$p$给出一个余向量$\omega_p \in T_p^*M$。当$\omega \colon M \to T^*M$光滑时，它是**光滑余向量场**。$M$上的光滑余向量场构成向量空间$\mathfrak{X}^*(M)$。
:::

::: lean def:tlie-covector-field
:::

余向量场也称为一次形式，正如N2中所述：其中$\mathbb{R}^n$的开集上的一次形式是$\mathbb{R}^n$上的线性函数场（@def:differential-1-form）。在坐标图$(U, (x^i))$中，余向量$dx^1|_p, \dots, dx^n|_p$是$\partial/\partial x^1|_p, \dots, \partial/\partial x^n|_p$的对偶基（@prop:tgt-dual-basis）。因此，每个余向量场在$U$上都有分量：
$$ \omega = \sum_{i=1}^n \omega_i \, dx^i , \qquad \omega_i(p) = \omega_p\Big( \frac{\partial}{\partial x^i}\Big|_p \Big) . $$ {#eq:tlie-covector-components}
在$T^*M$的自然坐标图中，$\omega$的局部表示为$\mathbf{x} \mapsto (\mathbf{x}, \omega_1, \dots, \omega_n)$。因此，$\omega$光滑当且仅当它在图册的每张坐标图中的分量都是光滑函数。一个余向量场和一个向量场给出一个函数$\omega(X)$，其中$\omega(X)(p) = \omega_p(X_p)$。在坐标图中，$\omega(X) = \sum_i \omega_i X^i$，因此当$\omega$和$X$光滑时，$\omega(X)$光滑。

::: example ex:tlie-differential (函数的微分)
设$f \in C^\infty(M)$。@def:tgt-differential的微分$df_p$构成一个余向量场$df$，对每个向量场$X$都有$df(X) = Xf$。由@eq:tgt-df-coordinates，它在坐标图中的分量是偏导数$\partial f/\partial x^i$，它们是光滑的。因此$df$是光滑的余向量场。坐标函数给出$U$上的余向量场$dx^i$，其分量为常数$\delta^i_j$。
:::

并非每个余向量场都是微分。如果$\omega = df$在某一张坐标图上成立，那么$\omega_i = \partial f/\partial x^i$，并且混合偏导数相等给出
$$ \frac{\partial \omega_i}{\partial x^j} = \frac{\partial \omega_j}{\partial x^i} \qquad \text{for all } i, j . $$ {#eq:tlie-closed}
$\mathbb{R}^2$上的场$x \, dy$不满足这个检验，因为$\partial x/\partial x = 1$且$\partial 0/\partial y = 0$。因此，在任何开集上，$x \, dy$都不是任何函数$f$的$df$。检验@eq:tlie-closed就是N2中闭场的检验（@def:closed-field）。下面的角度形式通过这一检验，却仍然不是一个微分。

## 拉回

光滑映射$F \colon M \to N$通过其微分将切向量向前传递。它将余向量向后传递。对于定义在$N$上的余向量场$\omega$，拉回$F^*\omega$是定义在$M$上的余向量场，其满足
$$ (F^*\omega)_p(v) = \omega_{F(p)}\big( dF_p(v) \big) , \qquad v \in T_pM . $$ {#eq:tlie-pullback-covector}
这里$F$可以是任意的光滑映射。向量场只能由微分同胚（@def:vff-pushforward）推前，因为一个映射可能将两个点映射到同一个点，且不一定满射。在$N$上的余向量场在每个点$F(p)$都有定义，因此可以被任意映射拉回。

在$M$的坐标图$(x^i)$和$N$的坐标图$(y^j)$中，令@eq:tlie-pullback-covector中的$v = \partial/\partial x^i$。那么$dF_p(\partial/\partial x^i) = \sum_j (\partial F^j/\partial x^i) \, \partial/\partial y^j$，其中$F^j = y^j \circ F$，因此
$$ F^*\Big( \sum_j \omega_j \, dy^j \Big) = \sum_{i, j} (\omega_j \circ F) \, \frac{\partial F^j}{\partial x^i} \, dx^i . $$ {#eq:tlie-pullback-coordinates}
我们代入$y^j = F^j(\mathbf{x})$和$dy^j = \sum_i (\partial F^j/\partial x^i) \, dx^i$，如同微积分中所示。各分量是光滑的，因此$F^*\omega$是光滑的。链式法则（@thm:tgt-chain-rule）给出了相应的规则。
$$ F^*(df) = d(f \circ F) , \qquad F^*(h \, \omega) = (h \circ F) \, F^*\omega , \qquad (G \circ F)^* = F^* \circ G^* , $$ {#eq:tlie-pullback-rules}
其中$f, h \in C^\infty(N)$，且$F \colon M \to N$、$G \colon N \to P$是光滑映射。对第一种情形，$(F^*df)_p(v) = df_{F(p)}(dF_p v) = d(f \circ F)_p(v)$。当$M$是$N$的子流形且$F = \iota$是包含映射时，$\iota^*\omega$是$\omega$在切于$M$的向量上的限制。

::: example ex:tlie-polar-pullback (极坐标)
设$P(r, t) = (r\cos t, r\sin t)$在$(0, \infty) \times \mathbb{R}$上。由$dx = \cos t \, dr - r\sin t \, dt$和$dy = \sin t \, dr + r\cos t \, dt$，
$$ P^*(-y \, dx + x \, dy) = -r\sin t(\cos t \, dr - r\sin t \, dt) + r\cos t(\sin t \, dr + r\cos t \, dt) = r^2 \, dt . $$
所以余矢场$\omega = (-y \, dx + x \, dy)/(x^2 + y^2)$被拉回为$P^*\omega = dt$。
:::

## 角度形式

@ex:tlie-polar-pullback中的余向量场$\omega$在$\mathbb{R}^2 \setminus \{0\}$上处处有定义，其分量就是N2中角度场的分量（@eq:li-angle-field）。在去掉一条射线的平面上，角度$\theta$是光滑函数，并且由@ex:tgt-polar-covectors可知$d\theta = \omega$。因此，$\omega$被称为角度形式，记作$d\theta$，尽管没有任何一个函数$\theta$在整个$\mathbb{R}^2 \setminus \{0\}$上光滑。@fig:tlie-angle-form说明了原因：$\theta$的等值线是射线，绕原点转一圈时，$\theta$增加$2\pi$。

::: figure fig:tlie-angle-form {fig=g4-tlie-angle-form width=1.0}
角度形式。（a）去掉负$x$轴的平面上，角度$\theta = k\pi/6$的等值线，其中$\theta \in (-\pi, \pi)$。每个余向量$d\theta_p$在过$p$的射线上都为$0$，等值线在原点附近变得密集，那里$\lVert d\theta_p \rVert = 1/r$很大。（b）沿单位圆的$\theta$的图像，其中$\theta \in (-\pi, \pi)$。它在切口处跃变$2\pi$，而$d\theta$在那里是光滑的。
:::

为了检验一个余向量场是否为微分，我们像N2中那样沿曲线对它积分。如果曲线$\gamma \colon [a, b] \to M$连续，并且在划分$a = t_0 < t_1 < \dots < t_k = b$的每个区间上光滑，那么它称为分段光滑的。

::: definition def:tlie-line-integral (余向量场的线积分)
设$\omega$是定义在$M$上的光滑余向量场，设$\gamma \colon [a, b] \to M$是分段光滑的，其划分是$t_0 < \dots < t_k$。$\omega$沿$\gamma$的线积分是
$$ \int_\gamma \omega = \sum_{m=1}^k \int_{t_{m-1}}^{t_m} \omega_{\gamma(t)}\big( \gamma'(t) \big) \, dt . $$ {#eq:tlie-line-integral}
:::

::: lean def:tlie-line-integral
:::

如果$\gamma$位于一张坐标图中，@eq:tlie-covector-components给出$\omega_{\gamma(t)}(\gamma'(t)) = \sum_i \omega_i(\gamma(t)) \, (\gamma^i)'(t)$。因此，线积分就是在坐标中向量场$(\omega_1, \dots, \omega_n)$沿曲线$\gamma$的线积分，其含义如@def:line-integral-vector所述。由定义可得三条规则。

1. 参数的变化若保持方向，则不会改变$\int_\gamma \omega$，若反转方向则改变其符号。这便是代换法则，因为$\gamma \circ \phi$的速度是$\phi'(s) \, \gamma'(\phi(s))$。
2. $\int_\gamma df = f(\gamma(b)) - f(\gamma(a))$。事实上$df(\gamma'(t)) = (f \circ \gamma)'(t)$，并且微积分基本定理在划分的每个区间上适用。
3. 对光滑映射$F$，有$\int_\gamma F^*\omega = \int_{F \circ \gamma} \omega$，因为$(F^*\omega)(\gamma'(t)) = \omega(dF(\gamma'(t))) = \omega((F \circ \gamma)'(t))$。

因此，微分沿闭曲线（即满足$\gamma(a) = \gamma(b)$的曲线）的线积分为$0$。

::: proposition prop:tlie-angle-form (角度形式不是微分) {lean="none: this library has not stated it yet"}
设$\omega = (-y \, dx + x \, dy)/(x^2 + y^2)$在$\mathbb{R}^2 \setminus \{0\}$上，设$\iota \colon S^1 \to \mathbb{R}^2 \setminus \{0\}$为包含映射。

1. $\omega$满足@eq:tlie-closed，并且在每个使角度函数$\theta$光滑的开集上满足$\omega = d\theta$。
2. $\omega$沿单位圆$c(t) = (\cos t, \sin t)$（$t \in [0, 2\pi]$）绕一圈的线积分为$2\pi$。
3. 不存在在$\mathbb{R}^2 \setminus \{0\}$上的光滑函数$f$满足$df = \omega$。
4. $S^1$上的余向量场$\iota^*\omega$处处非零，并且不存在$S^1$上的光滑函数$f$满足$df = \iota^*\omega$。
:::

::: proof
1. $\partial_y(-y/r^2) = (y^2 - x^2)/r^4 = \partial_x(x/r^2)$，伴有$r^2 = x^2 + y^2$。第二个论点是@ex:tgt-polar-covectors。
2. $c = P \circ \sigma$与$\sigma(t) = (1, t)$结合，因此根据规则3和@ex:tlie-polar-pullback，该积分等于$\int_\sigma dt = \int_0^{2\pi} dt = 2\pi$。
3. 若$df = \omega$，则规则2得出$\int_c \omega = f(c(2\pi)) - f(c(0)) = 0$，与第2项相矛盾。
4. 角度图$S^1$是参数化$t \mapsto c(t)$，由第2项的证明可知$c^*\omega = dt$。因此在每一点处$(\iota^*\omega)(\partial_t) = 1$，且$\iota^*\omega$无零点。设$f$是定义在$S^1$上的光滑函数。由于$S^1$是紧集，$f$在某点$p$处取得最大值。在角度图中，$f \circ c$在角度$p$处取得最大值，因此其导数为$0$，且$df_p = 0$。所以$df \ne \iota^*\omega$。
:::

第4项的证明还表明：在紧致流形上，每个函数的微分都有零点。余矢场$\iota^*\omega$是圆上角度的余矢场$d\theta$。每一个$S^1$上的余矢场都是$\iota^*\omega$的常数倍加上一个微分，根据@exr:tlie-angle-closed。第10章将这一点转化为de Rham上同调的第一组，即$H^1(S^1) \cong \mathbb{R}$。

::: check chk:tlie-covectors
1. 求映射 $F(s, t) = (s + t, st)$ 从 $\mathbb{R}^2$ 到 $\mathbb{R}^2$ 的 $F^*(x \, dy)$ 的分量。
2. 计算单位圆$c(t) = (\cos t, \sin t)$、$t \in [0, 2\pi]$的$\int_c x \, dy$。$x \, dy$是$\mathbb{R}^2 \setminus \{0\}$上的微分吗？
3. $\omega = 2xy \, dx + x^2 \, dy$是定义在$\mathbb{R}^2$上的函数的微分吗？如果是，请找出该函数。
:::
