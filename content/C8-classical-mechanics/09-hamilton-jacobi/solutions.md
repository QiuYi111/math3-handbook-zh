---
title: 答案与解法
---

## 自我检测

::: answer chk:hjac-opening
1. $p = 2P$和$Q = 2q$，所以这个映射是$(q, p) \mapsto (2q, \frac12p)$。
2. $p = Pq$和$Q = \frac12q^2$。因此，这个映射是$(q, p) \mapsto (\frac12q^2, p/q)$，且$dQ \wedge dP = q\,dq \wedge \bigl( \frac1qdp - \frac p{q^2}dq \bigr) = dq \wedge dp$。它是$h(q) = \frac12q^2$的余切提升。
3. $Q^i - q^i = \varepsilon\,\partial G/\partial P_i$和$p_i - P_i = \varepsilon\,\partial G/\partial q^i$。在一阶近似下，可取$G$在$(q, p)$处的值。因此有$Q - q = \varepsilon\,\partial G/\partial p$和$P - p = -\varepsilon\,\partial G/\partial q$。这是沿场$X_G$方向长度为$\varepsilon$的一步，即$G$的哈密顿方程。
:::

::: answer chk:hjac-equation
1. $\frac12\bigl( (\partial_xS)^2 + (\partial_yS)^2 \bigr) - 1/\sqrt{x^2 + y^2} = E$.
2. 不对。它对单位质量使用$K = P_1^2$求解方程，但并不依赖于$P_2$。混合导数矩阵有一列零。
3. 对于$K = P$我们需要$\frac12(S')^2 = P$，所以$S = \pm\sqrt{2P}\,q$与$P > 0$。然后$Q = \pm q/\sqrt{2P}$。它的速率是$K'(P) = 1$，因此$Q$是该点从$0$处开始经过的时间。对于$K = \frac12P^2$取$S = qP$。那么$Q = q$是位置，其速率是速度$P$。我们可以给$P$加上一个函数到$S$。这只会使$Q$在每段运动中平移一个常数。
:::

::: answer chk:hjac-principal
1. 速度为$(q - q_0)/(t - t_0)$，所以$\mathcal{S} = m\lvert q - q_0 \rvert^2/(2(t - t_0))$。于是$\frac1{2m}\lvert \partial\mathcal{S}/\partial q \rvert^2 = m\lvert q - q_0 \rvert^2/(2(t - t_0)^2) = -\partial\mathcal{S}/\partial t$。
2. $\partial\mathcal{S}/\partial q = \nu(q\cos\nu t - q_0)/\sin\nu t$。运动为$q(s) = q_0\cos\nu s + \frac{p_0}\nu\sin\nu s$，其中$p_0 = \nu(q - q_0\cos\nu t)/\sin\nu t$。终点处的动量为$-\nu q_0\sin\nu t + p_0\cos\nu t = \nu\bigl( q\cos\nu t - q_0(\cos^2\nu t + \sin^2\nu t) \bigr)/\sin\nu t$，与起点相同。
3. 对每个$q$都恰好有一个，因为$\sin\frac{3\pi}2 = -1$，所以$p_0 = -q$。这些运动在$t = \pi$处相交，但随后又分开。在$\pi < t < 2\pi$中，初始动量也是$(q, t)$的光滑函数，此时$\mathcal{S}$仍由同一公式定义。但这些运动并非作用量的极小点。
:::

::: answer chk:hjac-separation
1. 取$P_j$作为振子$j$的能量。则$w_j = \pm\sqrt{2P_j - \nu_j^2(q^j)^2}$，且$K = P_1 + P_2$。
2. $w_x = P_1$，$w_y = \pm\sqrt{2(E - by) - P_1^2}$。当$b \ne 0$且取正号时，$S = P_1x - \frac1{3b}\bigl( 2(E - by) - P_1^2 \bigr)^{3/2}$，其中参数为$(P_1, E)$和$K = E$。
3. 隐函数定理需要用它来解出$w_j$。在转向点有$\partial H/\partial p_r = p_r/m = 0$。在那里，两个解$\pm\sqrt{\dots}$相遇，且二者都不是$r$和参数的光滑函数。
:::

::: answer chk:hjac-kepler
1. 对于圆轨道，$a = r_0$。所以$\Lambda = \sqrt{r_0}$，$\ell' = r_0^{-3/2}$。动量$\Lambda = M$和$M_3$存在；当$\lvert M_3 \rvert < M$时，$h$存在。角变量$\ell$和$g$不存在。
2. $M^2 = mka(1 - e^2) = \Lambda^2(1 - e^2)$，所以$e = \sqrt{1 - M^2/\Lambda^2}$。
3. $M_3 = 0$意味着$\mathbf{M}$垂直于$x_3$轴，因此轨道平面包含这条轴。轨道形状是焦点在$\mathbf{0}$的任意圆锥曲线。满足$0 < e < 1$的椭圆位于$\mathcal{D}$中，因为$0 < M$。坐标$\vartheta$、$\varphi$在轨道穿过这条轴时失效，但德洛奈变量不会失效。
:::

::: answer chk:hjac-two-centers
1. 在$(0, y)$处静止时，@eq:hjac-two-centers-f中的两项都是$0$，所以$F = 0$。在$x$轴上，$xp_y - yp_x = 0$，所以$F = \frac12c^2p_x^2 + cx\bigl( \frac{k_1}{x + c} - \frac{k_2}{x - c} \bigr)$。
2. $H = (p_\xi^2 + p_\eta^2)/(2c^2(\cosh^2\xi - \cos^2\eta))$是椭圆坐标下的自由质点，且$F = \frac12\bigl( (xp_y - yp_x)^2 + c^2p_x^2 \bigr)$。这里角动量和$p_x$都是常量。
3. 在线段$\xi = 0$上，所以$\cosh\xi = 1$。但沿运动始终有$\cosh\xi \ge 1.926074$。
:::

::: answer chk:hjac-fronts
1. 波前是以$0$为圆心的圆。射线满足$q' = \sqrt{2E}\,q/\lvert q \rvert$，所以它们是半径，以速度$\sqrt{2E}$向外运动。
2. 通常半径为$0.1/\sqrt{2(1 - y)}$。在$y = 0$处为$0.070711$，在$y = \frac12$处为$0.1$。
3. $S$在去掉两极的球面上光滑。当$U = 0$、$E = \frac12$时，雅可比度量就是通常的度量。第3部分说明：在$V$中，两点之间的一段子午线弧比连接它们的其他任何曲线都短。当两点位于不同子午线上时，它只给出长度的下界$S(q_1) - S(q_0)$。
:::

## 练习题

::: solution exr:hjac-identity
$p_i = \partial S/\partial q^i = P_i$和$Q^i = \partial S/\partial P_i = q^i$。对于第二个函数$p = P$和$Q = q + a$，是位置的平移。
:::

::: solution exr:hjac-swap
由@prop:hjac-types、$p = \partial S_1/\partial q = Q$和$P = -\partial S_1/\partial Q = -q$可知。对于这个映射，$\partial Q/\partial p = 1$、$\partial P/\partial p = 0$、$\partial Q/\partial q = 0$和$\partial P/\partial q = -1$。因此它具有类型$S_1$和$S_4$。它没有函数$S_2(q, P)$或$S_3(p, Q)$，因为$P = -q$和$Q = p$：这（两）对不是坐标。函数$S_4(p, P) = pP$给出$q = -P$和$Q = p$。
:::

::: solution exr:hjac-free
方程是$\frac{\partial S}{\partial t} + \frac1{2m}\bigl\lvert \frac{\partial S}{\partial q} \bigr\rvert^2 = 0$。这里$\frac{\partial S}{\partial t} = -m\lvert q - P \rvert^2/(2t^2)$和$\frac{\partial S}{\partial q} = m(q - P)/t$，所以成立。混合导数的矩阵是$-\frac mtI$，可逆。现在$Q = \partial S/\partial P = -m(q - P)/t$。因此$q(t) = P - \frac1mQt$：参数$P$是$t = 0$时的位置，而$-Q$是动量。这个$S$是以$q_0 = P$为起点的主函数。
:::

::: solution exr:hjac-generating
1. 设$A = (\partial^2S/\partial q^i\,\partial P_j)$。函数$\alpha(q, P) = (q, \partial S/\partial q)$的导数的行列式为$\det A$，函数$\beta(q, P) = (\partial S/\partial P, P)$的导数的行列式为$\det A^{\mathsf T}$。两者均不为$0$。由@thm:inverse-function可知，这两个映射都是从$(q_0, P_0)$的邻域到开集上的微分同胚。因此，$\Phi = \beta \circ \alpha^{-1}$是从$(q_0, p_0)$的邻域到$(Q_0, P_0)$的一个邻域的微分同胚，而@eq:hjac-generating恰好说明了$\Phi(\alpha(q, P)) = \beta(q, P)$。方程@eq:hjac-ds是$dS$的定义。对它求导给出$\alpha^*\bigl( \sum dq^i \wedge dp_i \bigr) = \beta^*\bigl( \sum dQ^i \wedge dP_i \bigr)$。由于$\alpha$是微分同胚，故$\Phi$是正则的。
2. 现在$\alpha$在$D$上是单射。它是局部微分同胚，因此$\alpha(D)$是开集，且$\alpha^{-1}$在其上光滑。于是$\Phi = \beta \circ \alpha^{-1}$在整个$\alpha(D)$上有定义，并且由同样的计算可知它是正则的。（只有$\beta$是单射时，它才是单射。）
3. $(q, p) \mapsto (q, P(q, p))$的导数有行列式$\det(\partial P/\partial p) \ne 0$。因此$(q, P)$是该点附近的坐标。在这些坐标中，形式$\theta = p\,dq + Q\,dP$满足$d\theta = -\sum dq^i \wedge dp_i + \sum dQ^i \wedge dP_i = 0$。在以$(q_0, P_0)$为中心的球上，由@thm:drc-poincare-lemma存在$S$，满足$dS = \theta$，这就是@eq:hjac-generating。对固定的$q$，其矩阵为$\partial p/\partial P$，即$\partial P/\partial p$的逆，因此可逆。两个这样的函数有相同的微分，因此在一个球上只相差一个常数。
:::

::: solution exr:hjac-oscillator
令$E = \nu I$。那么对于$\lvert q \rvert < \sqrt{2I/\nu}$
$$ S(q, I) = \int_0^q\sqrt{2\nu I - \nu^2s^2}\,ds , \qquad Q = \frac{\partial S}{\partial I} = \int_0^q\frac{\nu\,ds}{\sqrt{2\nu I - \nu^2s^2}} = \arcsin\Bigl( q\sqrt{\frac{\nu}{2I}} \Bigr) , \qquad K(I) = \nu I . $$
由$\varphi = Q$得$q = \sqrt{2I/\nu}\sin\varphi$和$p = \sqrt{2\nu I - \nu^2q^2} = \sqrt{2\nu I}\cos\varphi$。新方程是$I' = 0$和$\varphi' = \nu$。当$\nu = 1$时，这就是@ex:cano-polar中的公式。生成函数只给出$\lvert\varphi\rvert < \frac\pi2$的部分，其中$p > 0$成立。$q$和$p$的公式对所有$\varphi$都是正则的。
:::

::: solution exr:hjac-falling
方程是$\frac12\bigl( (\partial_xS)^2 + (\partial_yS)^2 \bigr) + by = E$。在集合$2(E - by) > P_1^2$上，对于运动的上升部分，
$$ S = P_1x - \frac1{3b}\bigl( 2(E - by) - P_1^2 \bigr)^{3/2} . $$
设$w = \sqrt{2(E - by) - P_1^2}$。则$\partial S/\partial y = w$，且$(P_1, w)$对$(P_1, E)$的导数矩阵的行列式为$1/w \ne 0$。这里$K = E$。由@thm:hjac-jacobi
$$ \frac{\partial S}{\partial E} = -\frac wb = t - t_0 , \qquad \frac{\partial S}{\partial P_1} = x + \frac{P_1w}b = Q^1 . $$
所以$x = Q^1 + P_1(t - t_0)$。由$w^2 = b^2(t - t_0)^2$得$y = \frac1b\bigl( E - \frac12P_1^2 \bigr) - \frac b2(t - t_0)^2$。对于$P_1 \ne 0$，令$t - t_0 = (x - Q^1)/P_1$。轨道是抛物线$y = \frac1b\bigl( E - \frac12P_1^2 \bigr) - \frac b{2P_1^2}(x - Q^1)^2$。下落部分，其中$-w$，构成它的另一半。
:::

::: solution exr:hjac-central
1. 当$w_r > 0$时，$r$随$t$增加，因此可把$r$用作运动的变量。那么$\dfrac{d\theta}{dr} = \dfrac{\theta'}{r'} = \dfrac{M}{mr^2}\cdot\dfrac m{w_r} = \dfrac M{r^2w_r}$。对$r$积分。
2. 我们有$M_3 = M\cos\iota$和$\sin^2\vartheta = 1 - \sin^2\iota\sin^2\psi$。所以$\sin^2\vartheta - \cos^2\iota = \sin^2\iota\cos^2\psi$，根是
$$ \sqrt{M^2 - \frac{M_3^2}{\sin^2\vartheta}} = \frac{M\sin\iota\cos\psi}{\sin\vartheta} . $$
由$-\sin\vartheta\,d\vartheta = \sin\iota\cos\psi\,d\psi$得$-d\vartheta/\text{root} = d\psi/M$。极限$s = \vartheta$和$s = \frac\pi2$分别属于$\psi$和$0$。所以对$M$的导数是
$$ \int_\vartheta^{\pi/2}\frac{M\,ds}{\sqrt{M^2 - M_3^2/\sin^2s}} = \int_0^\psi d\psi' = \psi , $$
而对$M_3$的导数是$-\int_0^\psi\dfrac{\cos\iota}{\sin^2\vartheta}\,d\psi'$。在运动过程中$mr^2\sin^2\vartheta\,\varphi' = M_3$和$mr^2\psi' = M$成立。所以$d\varphi/d\psi = \cos\iota/\sin^2\vartheta$。这是关于大圆的事实，与物体沿它如何运动无关。在节点处$\varphi = h$和$\psi = 0$。所以积分是$-(\varphi - h)$。
:::

::: solution exr:hjac-running
$E = \frac12 \cdot 1.44 - 1 = -0.28$和$a = 1/0.56 = 25/14 = 1.785714$。所以$\Lambda = \sqrt a = 1.336306$和$\ell' = \Lambda^{-3} = 0.419066$。物体从最近的点开始，因为$\mathbf{x} \cdot \mathbf{p} = 0$和$1 < a$。所以$\ell = \pi/2$在$t = T/4 = 3.748330$处成立。此时$u - 0.44\sin u = \pi/2$，所以$u > \pi/2$。物体更靠近最远的点：它沿轴的坐标$a(\cos u - e)$为负（@sec:nwtn-kepler-equation），所以$f > \pi/2$。它已经绕中心走了超过四分之一圈。
:::

::: solution exr:hjac-compute
| $N$ | $2t - T$ | $2\theta - 2\pi$ |
| --- | --- | --- |
| 1 | $0$ | $2.62 \cdot 10^{-3}$ |
| 2 | $0$ | $-7.60 \cdot 10^{-4}$ |
| 4 | $0$ | $-2.35 \cdot 10^{-6}$ |
| 8 | $0$ | $-2 \cdot 10^{-11}$ |

这里$0$表示小于$10^{-12}$。对于$U = -1/r$，变量$s$是偏近点角，且$dt/ds = \sqrt a\,r = \sqrt a\,a(1 - e\cos s)$。所有部分的高斯点关于$s = \pi/2$对称，其中$\cos s$是奇函数。因此余弦给出$0$，常数被精确积分。这仅对$s_1 = \pi$发生。对于角度，$d\theta/ds$是$1/(1 - e\cos s)$的常数倍，误差随$N$迅速减小，但不为$0$。该程序包中的函数是`examples/C8/hamjac`上的`Quadrature`。
:::

::: solution exr:hjac-lean
这个引理需要三个事实：$f$在区间上可积，$f$在$x$附近可测，且$f$在$x$处连续。这些都来自$f$的连续性。

```lean
example (f : ℝ → ℝ) (hf : Continuous f) (x : ℝ) :
    HasDerivAt (fun u => ∫ s in (0 : ℝ)..u, f s) (f x) x :=
  intervalIntegral.integral_hasDerivAt_right (hf.intervalIntegrable 0 x)
    (hf.stronglyMeasurableAtFilter _ _) hf.continuousAt
```
:::

::: solution exr:hjac-time
以$(q, P, t)$作为状态空间和时间的坐标。由@eq:hjac-mixed可知，在定义域内每一点附近都可以这样做。那么$dS = p\,dq + Q\,dP + \frac{\partial S}{\partial t}dt$。对两边取$d$，并使用$d\frac{\partial S}{\partial t} = dK - dH$。结果是
$$ \sum_i dq^i \wedge dp_i + dH \wedge dt = \sum_i dQ^i \wedge dP_i + dK \wedge dt . $$
把这个形式称为$\Omega_H$。若且唯若$i_V\Omega_H = 0$，曲线$(q(t), p(t), t)$连同切向量$V$才满足关于$H$的哈密顿方程。事实上，$V$的分量是$q'$、$p'$和$1$，所以
$$ i_V\Omega_H = \sum_i \Bigl( q'^i - \frac{\partial H}{\partial p_i} \Bigr) dp_i - \sum_i \Bigl( p_i' + \frac{\partial H}{\partial q^i} \Bigr) dq^i + c\,dt $$
其中某个数$c$。如果$i_V\Omega_H = 0$，则所有括号都是$0$。如果这些括号是$0$，则$c = i_V\Omega_H(V) = \Omega_H(V, V) = 0$，所以$i_V\Omega_H = 0$。第一个方程的右边在$(Q, P)$和$K$中有相同的形式。因此，同一曲线上的同一条件说明$(Q(t), P(t))$满足关于$K$的哈密顿方程。
:::

::: solution exr:hjac-jacobi
$S$的所有导数都在$(q(t), P, t)$处求值，而$H$的导数都在$(q(t), p(t), t)$处求值。

1. 对@eq:hjac-jacobi关于$t$求导，对@eq:hjac-time关于$P_i$求导：
$$ \sum_j\frac{\partial^2S}{\partial P_i\,\partial q^j}q'^j + \frac{\partial^2S}{\partial P_i\,\partial t} = 0 , \qquad \frac{\partial^2S}{\partial P_i\,\partial t} + \sum_j\frac{\partial H}{\partial p_j}\frac{\partial^2S}{\partial P_i\,\partial q^j} = 0 . $$
相减。则对所有$i$有$\sum_j\frac{\partial^2S}{\partial P_i\,\partial q^j}\bigl( q'^j - \frac{\partial H}{\partial p_j} \bigr) = 0$。矩阵可逆，所以$q'^j = \partial H/\partial p_j$。接着对$p_i(t) = \partial S/\partial q^i$关于$t$求导，对@eq:hjac-time关于$q^i$求导：
$$ p_i' = \sum_j\frac{\partial^2S}{\partial q^i\,\partial q^j}q'^j + \frac{\partial^2S}{\partial q^i\,\partial t} , \qquad \frac{\partial^2S}{\partial q^i\,\partial t} + \frac{\partial H}{\partial q^i} + \sum_j\frac{\partial H}{\partial p_j}\frac{\partial^2S}{\partial q^i\,\partial q^j} = 0 . $$
利用$q'^j = \partial H/\partial p_j$，这两式给出$p_i' = -\partial H/\partial q^i$。
2. 令$Q^i = \frac{\partial S}{\partial P_i}(q_0, P, t_0)$。由@eq:hjac-complete和@thm:implicit-function可知，方程@eq:hjac-jacobi在$t_0$附近有光滑解$\tilde{q}(t)$，且$\tilde{q}(t_0) = q_0$。由第1部分可知，$\tilde{q}(t)$和$\tilde{p}(t) = \frac{\partial S}{\partial q}(\tilde{q}(t), P, t)$满足哈密顿方程。它们的初值为$q_0$和$p_0$。解由初值唯一确定，所以这就是运动。
3. 在新坐标中，由@eq:hjac-kp可知$H$为$K(P)$。该映射不依赖于$t$，因此由@prop:hjac-time可知，运动满足$K$的哈密顿方程。这些方程是$P_i' = -\partial K/\partial Q^i = 0$和$Q'^i = \partial K/\partial P_i$。右边是常数，因为$P$是常数。所以$Q^i(t) = Q^i(0) + \frac{\partial K}{\partial P_i}t$，且$Q^i = \frac{\partial S}{\partial P_i}(q(t), P)$。
:::

::: solution exr:hjac-principal-function
哈密顿方程的解光滑地依赖于$s$和初始动量，并且这是$(q, t)$的光滑函数。所以$\gamma_{q, t}(s)$关于$(q, t, s)$光滑，且$\mathcal{S}$光滑。

*$q$中的导数。* 固定$t$，让$q^i$变化$\varepsilon$。曲线$\gamma_{q + \varepsilon e_i, t}$是$\gamma = \gamma_{q, t}$在$[t_0, t]$上的变分。它的场$h = \partial_\varepsilon\gamma$满足$h(t_0) = 0$和$h(t) = e_i$，因为端点是$q_0$和$q + \varepsilon e_i$。由@thm:varp-first-variation可知，作用量的导数是$t$处的端点项$L_v \cdot h$减去$t_0$处的端点项，再加上一个对运动而言为$0$的积分。所以$\partial\mathcal{S}/\partial q^i = p_i$。

*$t$中的导数。* 固定$q$，令$h(s) = \partial_t\gamma_{q, t}(s)$。同样有$h(t_0) = 0$。对$\gamma_{q, t}(t) = q$关于$t$求导。这给出$\gamma_{q, t}'(t) + h(t) = 0$，所以$h(t) = -v$，其中$v$是最后一个速度。在@eq:hjac-principal中，上限和曲线都依赖于$t$。所以
$$ \frac{\partial\mathcal{S}}{\partial t} = L(q, v, t) + p \cdot h(t) = L - p \cdot v = -H(q, p, t) . $$
合起来就是@eq:hjac-dprincipal。将$p = \partial\mathcal{S}/\partial q$代入最后一个公式。结果是@eq:hjac-time。
:::

::: solution exr:hjac-turning
由@lem:li-differentiate-under，$g(s, P) = (s - \rho)\,h(s, P)$为光滑函数$h = \int_0^1\frac{\partial g}{\partial r}(\rho + \tau(s - \rho), P)\,d\tau$。在$s = \rho$处有$h > 0$，其中$h = \partial g/\partial r$；当$\rho < s < R$时$g > 0$。令$s = \rho + y^2$，则$F = G(\sqrt{r - \rho(P)}, P)$为
$$ G(x, P) = \int_0^x2y^2\sqrt{h(\rho + y^2, P)}\,dy . $$
$G$是光滑的，所以$F$在$r > \rho$时也是光滑的。设$r_1$位于$\rho(P)$与$r$之间。在$[r_1, r]$上可以对积分求导，所以$\partial_{P_j}F(r, P) - \partial_{P_j}F(r_1, P)$是$\frac{\partial g/\partial P_j}{2\sqrt g}$从$r_1$到$r$的积分。令$r_1 \to \rho(P)$，并令$x = \sqrt{r_1 - \rho}$。则
$$ \partial_{P_j}F(r_1, P) = \partial_{P_j}G - \frac{\partial_{P_j}\rho}{2x}\,\partial_xG \to 0 , $$
因为$\partial_{P_j}G = O(x^3)$且$\partial_xG = O(x^2)$。该积分在$\rho$处收敛，因为其被积函数不超过$1/\sqrt{s - \rho}$的常数倍。
:::

::: solution exr:hjac-two-centers
1. 公式$\cosh(\xi + i\eta) = \cosh\xi\cos\eta + i\sinh\xi\sin\eta$给出$x + iy = c\cosh(\xi + i\eta)$。其导数为$c\sinh(\xi + i\eta)$，绝对值的平方为$D = c^2(\cosh^2\xi - \cos^2\eta)$。因此$dx^2 + dy^2 = D(d\xi^2 + d\eta^2)$，动能为$(p_\xi^2 + p_\eta^2)/(2D)$。由@eq:hjac-elliptic-distances得$D = r_1r_2$。所以
$$ -\frac{k_1}{r_1} - \frac{k_2}{r_2} = -\frac{k_1r_2 + k_2r_1}D = \frac{-c(k_1 + k_2)\cosh\xi + c(k_1 - k_2)\cos\eta}D . $$
2. 这是@prop:hjac-separation的第2种情况，其中
$$ \begin{gathered} A_1 = \tfrac12p_\xi^2 - c(k_1 + k_2)\cosh\xi , \quad A_2 = \tfrac12p_\eta^2 + c(k_1 - k_2)\cos\eta , \\ B_1 = c^2\cosh^2\xi , \quad B_2 = -c^2\cos^2\eta . \end{gathered} $$
设$\beta = -F$，则方程@eq:hjac-quotient为@eq:hjac-two-centers-momenta。
3. 在线段外有 $F = -(A_1 - HB_1) = A_2 - HB_2$。函数 $A_1$ 和 $B_1$ 仅依赖于 $(\xi, p_\xi)$，而 $A_2$、$B_2$ 仅依赖于 $(\eta, p_\eta)$。因此 $\{A_1, HD\} = \{A_1, A_1 + A_2\} = 0$ 和 $\{B_1, HD\} = \{B_1, A_1\}$，其中 $HD = A_1 + A_2$ 和 $D = B_1 + B_2$。由乘积法则
$$ D\{A_1, H\} = -H\{A_1, B_1\} , \qquad D\{B_1, H\} = \{B_1, A_1\} . $$
所以 $D\{A_1 - HB_1, H\} = -H\{A_1, B_1\} - H\{B_1, A_1\} = 0$，而 $F$在每段运动过程中保持不变。

   现在在$x$、$y$中计算$F = \frac12p_\eta^2 + c(k_1 - k_2)\cos\eta + Hc^2\cos^2\eta$。由$p_\eta = -c\cosh\xi\sin\eta\,p_x + c\sinh\xi\cos\eta\,p_y$和@eq:hjac-elliptic展开相乘，得
$$ p_\eta^2 + c^2\cos^2\eta\,(p_x^2 + p_y^2) - (xp_y - yp_x)^2 = c^2p_x^2\bigl( \cos^2\eta + \cosh^2\xi\sin^2\eta - \sinh^2\xi\sin^2\eta \bigr) = c^2p_x^2 . $$
其余部分是$c\cos\eta\bigl( k_1(1 - \frac{c\cos\eta}{r_1}) - k_2(1 + \frac{c\cos\eta}{r_2}) \bigr)$。由$r_1 - c\cos\eta = r_2 + c\cos\eta = c\cosh\xi$，它等于$c\cos\eta \cdot c\cosh\xi\,(k_1/r_1 - k_2/r_2) = cx(k_1/r_1 - k_2/r_2)$。这就是@eq:hjac-two-centers-f。该公式在两个中心之外是光滑的，$\{F, H\}$也是。在双中心连线之外的所有状态下，这个括号都等于$0$。这些状态是稠密的，所以在该连线上它也等于$0$。
:::

::: solution exr:hjac-parabolic
这里 $x + iy = \frac12(\sigma + i\tau)^2$，所以 $dx^2 + dy^2 = (\sigma^2 + \tau^2)(d\sigma^2 + d\tau^2)$。借助 $x = \frac12(\sigma^4 - \tau^4)/(\sigma^2 + \tau^2)$ 和 $1/r = 2/(\sigma^2 + \tau^2)$，
$$ H = \frac{\frac12p_\sigma^2 + \frac12p_\tau^2 - 2k + \frac b2(\sigma^4 - \tau^4)}{\sigma^2 + \tau^2} . $$
这是@prop:hjac-separation的第2种情况。我们将$-2k$的一半放入每一部分。动量为
$$ \tfrac12p_\sigma^2 = E\sigma^2 + k - \tfrac b2\sigma^4 + \beta , \qquad \tfrac12p_\tau^2 = E\tau^2 + k + \tfrac b2\tau^4 - \beta . $$
如同@exr:hjac-two-centers，$\beta$在运动过程中保持不变。将第一个方程乘以$\tau^2$，第二个方程乘以$\sigma^2$，然后相减，以消去$E$：
$$ (\sigma^2 + \tau^2)\beta = \tfrac12(\tau^2p_\sigma^2 - \sigma^2p_\tau^2) + k(\sigma^2 - \tau^2) + \tfrac b2\sigma^2\tau^2(\sigma^2 + \tau^2) . $$
由$p_\sigma = \sigma p_x + \tau p_y$和$p_\tau = -\tau p_x + \sigma p_y$得$\tau p_\sigma + \sigma p_\tau = (\sigma^2 + \tau^2)p_y$和$\tau p_\sigma - \sigma p_\tau = 2\sigma\tau p_x - (\sigma^2 - \tau^2)p_y = -2M$。所以$\beta = -p_yM + kx/r + \frac12by^2$。因此$p_yM - kx/r - \frac12by^2 = -\beta$为常数。当$b = 0$时，它是单位质量下的龙格-楞次矢量的第一个分量。在中心$\sigma = \tau = 0$处，坐标失效。
:::

::: solution exr:hjac-optics
1. 在第一变分中，起点也会移动，给出端点项$-p_0 \cdot h(t_0)$。所以两端的主函数有$d\mathcal{S} = p\,dq - p_0\,dq_0 - E\,dt$。取$W = \mathcal{S} + Et$，得到$dW = p\,dq - p_0\,dq_0 + t\,dE$。两端的能量都是$E$，所以
$$ \frac1{2m}\Bigl\lvert \frac{\partial W}{\partial q} \Bigr\rvert^2 + U(q) = E , \qquad \frac1{2m}\Bigl\lvert \frac{\partial W}{\partial q_0} \Bigr\rvert^2 + U(q_0) = E . $$
2. 在雅可比度量中，弧长为$\int\sqrt{2m(E - U)}\,d\lvert q \rvert$。由@thm:varp-jacobi-metric，能量为$E$（其中$U < E$）的运动，除参数化外，正是它的驻定曲线。因此$\mathsf{n} = \sqrt{2m(E - U)}$。$\mathsf{n}$的常数倍具有相同的射线。
3. 设$A = \sqrt{s + b\rho}$，$B = \sqrt{s - b\rho}$，令$e$为$y$轴方向的单位向量，并令$n = (q - q_0)/\rho$。则$\partial s/\partial q = -be$和$\partial\rho/\partial q = n$，所以
$$ \frac{\partial W}{\partial q} = \tfrac12A(n - e) + \tfrac12B(n + e) . $$
现在$(n - e) \cdot (n + e) = 0$，$\lvert n - e \rvert^2 = 2 - 2n \cdot e$和$\lvert n + e \rvert^2 = 2 + 2n \cdot e$。所以
$$ \Bigl\lvert \frac{\partial W}{\partial q} \Bigr\rvert^2 = \tfrac12(A^2 + B^2) - \tfrac12(A^2 - B^2)\,n \cdot e = s - b\rho\,n \cdot e = s - b(y - y_0) = 2(E - by) . $$
$W$的公式在交换$q$和$q_0$时不变。因此第二个方程也成立。
:::

::: solution exr:hjac-ellipsoid
1. 设$\phi(\mu) = \sum x_i^2/(a_i - \mu) - 1$。它在相邻极点之间的每个区间上递增，在$(a_3, a_2)$和$(a_2, a_1)$上都从$-\infty$增至$+\infty$。因此这两个区间各有且仅有一个根。在$(-\infty, a_3)$上它从$-1$增至$+\infty$，其根在$0$，因为该点在椭球面上。分子的次数为$3$，所以没有其他根，
$$ 1 - \sum_i\frac{x_i^2}{a_i - \mu} = \frac{\mu(\mu - \mu_1)(\mu - \mu_2)}{\prod_i(\mu - a_i)} , \qquad x_i^2 = \frac{a_i(a_i - \mu_1)(a_i - \mu_2)}{\prod_{j \ne i}(a_i - a_j)} . $$
第二个公式比较的是$\mu = a_i$处的留数。
2. 对$x_i^2$的公式取对数得到$\partial x_i/\partial\mu_k = -\frac12x_i/(a_i - \mu_k)$。所以
$$ \begin{gathered} \frac{\partial x}{\partial\mu_1} \cdot \frac{\partial x}{\partial\mu_2} = \frac14\sum_i\frac{x_i^2}{(a_i - \mu_1)(a_i - \mu_2)} = \frac{\phi(\mu_1) - \phi(\mu_2)}{4(\mu_1 - \mu_2)} = 0 , \\ \Bigl\lvert \frac{\partial x}{\partial\mu_k} \Bigr\rvert^2 = \tfrac14\sum_i\frac{x_i^2}{(a_i - \mu_k)^2} = \tfrac14\phi'(\mu_k) . \end{gathered} $$
对第1部分的第一个公式在其零点处求导：$\phi'(\mu_1) = -\mu_1(\mu_1 - \mu_2)/\prod_i(\mu_1 - a_i) = -\mu_1(\mu_2 - \mu_1)/\prod_i(a_i - \mu_1)$。所以$\lvert\partial x/\partial\mu_1\rvert^2 = (\mu_2 - \mu_1)/A(\mu_1)$。同理$\lvert\partial x/\partial\mu_2\rvert^2 = -(\mu_2 - \mu_1)/A(\mu_2)$。两者均为正，因为$A(\mu_1) > 0 > A(\mu_2)$。坐标是正交的，所以$H$等于$p_k^2$之和的一半除以这些平方，这正是所给公式。
3. 这是@prop:hjac-separation的第2种情况，其中$B_1 = -\mu_1$和$B_2 = \mu_2$。两部分都给出同一个方程$\frac12A(\mu)p^2 + E\mu = \beta$，对$(\mu_1, p_1)$和对$(\mu_2, p_2)$都是如此。所以
$$ S = \sum_{k = 1}^2\int\sqrt{\frac{2(\beta - E\mu_k)}{A(\mu_k)}}\,d\mu_k = \sum_{k = 1}^2\int\sqrt{\frac{\mu_k(E\mu_k - \beta)}{2\prod_i(a_i - \mu_k)}}\,d\mu_k , $$
对每个根带一个符号。测地线由$\partial S/\partial\beta = \text{const}$给出，$\partial S/\partial E = t + \text{const}$给出时间。积分中含有关于$\mu$的$5$次多项式的平方根。
:::
