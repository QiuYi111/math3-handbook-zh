---
title: 拉回
---

光滑映射把点向前送，因此把形式向后拉：要在$p$处用向量计算新形式，先把这些向量向前推，再在$F(p)$处计算旧形式。

## 一个简单例子

设$\eta$是$x \, dy$在单位圆$S^1$上的限制，并设$c(t) = (\cos t, \sin t)$把$\mathbb{R}$映到$S^1$上。在时刻$t$，向量$\partial_t$变为$c'(t) = (-\sin t, \cos t)$，$\eta$在它上面取值为$x \, dy(c'(t)) = \cos t \cdot \cos t$。所以$\eta$拉回到$\mathbb{R}$上得到的微分形式是
$$ c^* \eta = \cos^2 t \, dt . $$
@fig:dfm-pullback把$\eta$画成围绕圆的一条宽度可变的带状区域，并把$c^*\eta$画成其系数的图像。$\cos^2 t$在一个周期上的积分是$\pi$。第九章把这个数称为$\eta$在圆上的积分。

::: figure fig:dfm-pullback {fig=g4-dfm-pullback width=1.0}
$S^1$上的一个$1$-形式及其到$\mathbb{R}$的拉回。(a) $x \, dy$在单位圆上的限制$\eta$，画成圆外的一条带：角度为$\theta$处的宽度是$\eta$在单位切向量上的值的$0.5$倍，即$\cos^2\theta$。该带在$(\pm 1, 0)$处最宽，在$(0, \pm 1)$处宽度为$0$。(b) $c(t) = (\cos t, \sin t)$的拉回$c^* \eta = \cos^2 t \, dt$，画成其系数在$[-\pi/2, 5\pi/2]$上的图像。一个周期$[0, 2\pi]$上的阴影部分面积为$\pi$。
:::

## 拉回及其规则

::: definition def:dfm-pullback (形式的拉回)
设$F \colon M \to N$是光滑映射，$\omega \in \Omega^k(N)$。**形式$\omega$由$F$的拉回**是$M$上的$k$-形式$F^*\omega$，满足
$$ (F^*\omega)_p(v_1, \dots, v_k) = \omega_{F(p)}\big( dF_p(v_1), \dots, dF_p(v_k) \big) , \qquad v_1, \dots, v_k \in T_pM . $$ {#eq:dfm-pullback}
对函数，$F^* f = f \circ F$。
:::

::: lean def:dfm-pullback
:::

这是张量场的拉回@eq:tlie-pullback-tensor，作用于交错张量场。交换$v_i$和$v_j$会交换$dF_p(v_i)$和$dF_p(v_j)$，所以$F^*\omega$是交错的。第七章已证明它是光滑的。映射$F$不必是微分同胚，也无需是同维流形之间的映射：任意光滑映射都可以拉回形式，但向量场不行。

拉回满足以下规则，其中$\alpha$、$\beta$是形式，$f$是$N$上的函数，且$G \colon N \to P$光滑。

1. $F^*$是线性的，且$F^*(f \alpha) = (f \circ F) \, F^*\alpha$。
2. $F^*(\alpha \wedge \beta) = F^*\alpha \wedge F^*\beta$.
3. $(G \circ F)^* = F^* \circ G^*$，且$\mathrm{id}^* = \mathrm{id}$。
4. $F^*(df) = d(f \circ F)$.

规则2成立，因为@eq:dfm-wedge构造时用的是$\alpha$和$\beta$在相同向量上的值，而$F^*$只改变向量。规则3是链式法则$d(G \circ F)_p = dG_{F(p)} \circ dF_p$。规则4是@eq:tlie-pullback-rules。这些规则一起用来计算坐标下的拉回。如果$F$在坐标卡中的分量为$y^i = F^i(x)$，那么规则1、2和4给出
$$ F^*\Big( \sum_I \omega_I \, dy^{i_1} \wedge \dots \wedge dy^{i_k} \Big) = \sum_I (\omega_I \circ F) \, dF^{i_1} \wedge \dots \wedge dF^{i_k} , \qquad dF^i = \sum_j \frac{\partial F^i}{\partial x^j} \, dx^j . $$ {#eq:dfm-pullback-coordinates}
拉回时，代入$y = F(x)$并展开。这就是 N2 中的拉回（@def:pullback-form）。对上方的曲线$c$，有$c^*(x \, dy) = \cos t \, d(\sin t) = \cos^2 t \, dt$，与前面所得一致。对极坐标$F(r, t) = (r \cos t, r \sin t)$，
$$ F^*(dx \wedge dy) = (\cos t \, dr - r \sin t \, dt) \wedge (\sin t \, dr + r \cos t \, dt) = r \, dr \wedge dt , $$
因为$dr \wedge dr = dt \wedge dt = 0$，且$dt \wedge dr = -dr \wedge dt$。

形式在子流形上的限制就是拉回。设$\iota \colon S \to M$是嵌入子流形的包含映射，则$\iota^*\omega$就是$\omega$在$S$的切向量上的取值。$S^2$的面积形式是@eq:dfm-area-form-r3中形式$\Phi$的$\iota^*\Phi$，而上面的$\eta$就是$\iota^*(x \, dy)$。

## 顶形式与行列式

在极坐标例子中，因子$r$是$F$的雅可比行列式。对每个顶形式都成立。

::: proposition prop:dfm-top-pullback (顶形式的拉回) {lean="none: this library has not stated it yet"}
设$F \colon M \to N$是$n$维流形间的光滑映射，$(x^j)$为$M$上的坐标图，$(y^i)$为$N$上的坐标图。则
$$ F^*\big( g \, dy^1 \wedge \dots \wedge dy^n \big) = (g \circ F) \, \det\Big( \frac{\partial F^i}{\partial x^j} \Big) \, dx^1 \wedge \dots \wedge dx^n . $$ {#eq:dfm-top-pullback}
:::

::: proof
由规则1，只需考虑$g = 1$。由@prop:dfm-wedge-basis，顶形式$F^*(dy^1 \wedge \dots \wedge dy^n)$等于$h \, dx^1 \wedge \dots \wedge dx^n$，其中$h$是它在$(\partial_1, \dots, \partial_n)$上的值。由@eq:dfm-pullback和@eq:dfm-wedge-det，这个值是$\det\big( dy^i(dF(\partial_j)) \big) = \det\big( \partial F^i / \partial x^j \big)$。
:::

这就是 N2 中的@eq:df-pullback-det，现在用于流形坐标卡之间。取$F$为$M$上的恒等映射，并取两个坐标卡，就得到顶基形式的变化：
$$ d\tilde{x}^1 \wedge \dots \wedge d\tilde{x}^n = \det\Big( \frac{\partial \tilde{x}^i}{\partial x^j} \Big) \, dx^1 \wedge \dots \wedge dx^n , $$ {#eq:dfm-top-change}
即@eq:dfm-basis-change在$k = n$时的情形。积分中作变量替换时，被积函数要乘上这个行列式的绝对值。这就是第九章要用定向来对形式积分的原因。

::: example ex:dfm-stereo-pullback (球极投影坐标卡中的面积形式)
设$\sigma = \varphi_N^{-1} \colon \mathbb{R}^2 \to S^2$是球极投影坐标卡的逆映射，@eq:smf-stereo-inverse。我们要证明@eq:dfm-area-stereo，即$\sigma^*\omega = -4 (1 + u^2 + v^2)^{-2} \, du \wedge dv$。由@prop:dfm-wedge-basis，$\sigma^*\omega = h \, du \wedge dv$，其中
$$ h = \omega(\sigma_u, \sigma_v) = \det(\sigma, \sigma_u, \sigma_v) , $$
这里$\sigma_u$和$\sigma_v$是$\sigma$的偏导数。第七章已求出这个坐标卡中的圆度量$4(du^2 + dv^2)/D^2$，其中$D = 1 + u^2 + v^2$（@prop:tlie-round-metric）。所以$\sigma_u$和$\sigma_v$正交，长度都是$2/D$。它们的叉积在$\sigma$处垂直于球面，长度为$4/D^2$，所以$h = \pm 4/D^2$。函数$h$在连通平面上连续，且从不为$0$，所以它的符号不变。在原点处，$\sigma = (0, 0, -1)$，$\sigma_u = (2, 0, 0)$，$\sigma_v = (0, 2, 0)$，所以$h = \det(-e_3, 2e_1, 2e_2) = -4$。因此$h = -4/D^2$处处成立。

现在与@ex:dfm-area-spherical中的球坐标比较。坐标为$(\varphi, \theta)$的点的球极坐标为$u = \rho \cos\theta$、$v = \rho \sin\theta$，其中$\rho = \sin\varphi / (1 - \cos\varphi) = \cot(\varphi/2)$。所以$\rho$从$\varphi = \pi/2$处的$1$变到$\varphi = \pi/3$处的$\sqrt{3}$，而@fig:dfm-area-form中的小格就是图 (c) 中的扇形。由极坐标例子，$du \wedge dv = \rho \, d\rho \wedge d\theta = \rho \rho'(\varphi) \, d\varphi \wedge d\theta$，其中$\rho' = -1/(2\sin^2(\varphi/2))$。由$1 + \rho^2 = 1/\sin^2(\varphi/2)$，
$$ -\frac{4}{(1 + \rho^2)^2} \, \rho \rho' = 4 \sin^4\frac{\varphi}{2} \cdot \frac{\cot(\varphi/2)}{2\sin^2(\varphi/2)} = 2 \sin\frac{\varphi}{2} \cos\frac{\varphi}{2} = \sin\varphi . $$
所以@eq:dfm-area-stereo化为@eq:dfm-area-spherical，正如@eq:dfm-top-change所说。
:::

## 霍普夫映射

拉回可以把形式移到维数更高的流形上。设$h \colon S^3 \to S^2$是@eq:sie-hopf中的霍普夫映射。这里记作$h$，因为@sec:dfm-symplectic中$H$将表示哈密顿量。取$z_1 = x_1 + i y_1$和$z_2 = x_2 + i y_2$，它是如下多项式映射的限制：
$$ h(x_1, y_1, x_2, y_2) = \big( 2(x_1 x_2 + y_1 y_2), \ 2(y_1 x_2 - x_1 y_2), \ x_1^2 + y_1^2 - x_2^2 - y_2^2 \big) . $$
它的纤维是@prop:sie-hopf-map中的圆$\{ (\lambda z_1, \lambda z_2) : \lvert \lambda \rvert = 1 \}$，画在@fig:sie-hopf中。

::: example ex:dfm-hopf-pullback (面积形式的霍普夫拉回)
我们断言，在$S^3$的切空间上，
$$ h^*\omega = -4 \, (dx_1 \wedge dy_1 + dx_2 \wedge dy_2) . $$ {#eq:dfm-hopf-pullback}
先取点$q = (1, 0, 0, 0)$。然后取点$h(q) = (0, 0, 1)$，其中$\omega = dx \wedge dy$是$T_{h(q)}S^2$上$(x, y)$平面中的点。切空间$T_qS^3$由$\partial_{y_1}$、$\partial_{x_2}$和$\partial_{y_2}$张成。在这个切空间上，$h$的前两个分量的微分分别为$2 \, dx_2$和$-2 \, dy_2$。根据规则2，$h^*\omega = (2 \, dx_2) \wedge (-2 \, dy_2) = -4 \, dx_2 \wedge dy_2$在$q$处成立。等式@eq:dfm-hopf-pullback的右边与之相同，因为$dx_1 = 0$在$T_qS^3$上成立。

对于其他点，利用对称性。存在作用于$S^3 \subseteq \mathbb{C}^2$的酉$2 \times 2$矩阵$A$，其行列式为$1$，它保持$dx_1 \wedge dy_1 + dx_2 \wedge dy_2$不变。存在$\mathbb{R}^3$的旋转$R_A$，满足$h(Az) = R_A \, h(z)$，而旋转保持$\omega$不变，因为$\det(Rp, Rv, Rw) = \det(p, v, w)$。这些矩阵把$q$映到$S^3$的每一点，因此由规则3，@eq:dfm-hopf-pullback处处成立。程序包在$S^3$的$20$个随机点处，用随机切向量检验该结论，误差为$10^{-9}$。
:::

纤维场$V = (-y_1, x_1, -y_2, x_2)$是圆周$\lambda = e^{it}$在纤维中的速度。它满足$i_V(h^*\omega) = 0$，因为$dh(V) = 0$。所以$h^*\omega$是$3$维流形上的$2$形式，沿纤维方向为$0$，并且在$S^3$的每一点处，它的核是由$V$张成的直线。@sec:dfm-closed-exact把它与$\omega$作比较：形式$h^*\omega$是$S^3$上的$1$形式的导数，而$\omega$不是$S^2$上的这种形式。

::: check chk:dfm-pullback
1. 用规则4解释结果：计算$c^*(x \, dx + y \, dy)$在$c(t) = (\cos t, \sin t)$下的值。
2. 设$F(u, v) = (u + v, uv)$。用@eq:dfm-top-pullback计算$F^*(dx \wedge dy)$。它在哪里为$0$？
3. 设$a(p) = -p$在$S^2$上。用@eq:dfm-pullback证明$a^*\omega = -\omega$。
:::
