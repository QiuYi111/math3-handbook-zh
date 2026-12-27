---
title: 周期轨道
---

流的双曲周期轨道也有稳定流形和不稳定流形，庞加莱映射把它们化为不动点的流形。稳定流形上的每个解都越来越靠近这条轨道，而且还不止如此：它与轨道上某个特定的解步调一致。在$\mathbb{R}^3$中，这些流形是曲面，乘子的符号决定它们是圆柱面还是莫比乌斯带。

## 周期轨道的流形

设$\Gamma$是$x' = f(x)$的一个周期为$T$的周期轨道，其中$f$在$\mathbb{R}^n$的开集上属于$C^k$类。设$p \in \Gamma$，设$\Sigma$是过$p$且横截于$f(p)$的超平面，并设$P$是@thm:orb-poincare-map的庞加莱映射。假设$\Gamma$是双曲的（@def:hgr-hyperbolic-cycle），其非平凡乘子中有$n_s$个位于单位圆内，$n_u$个位于单位圆外，所以$n_s + n_u = n - 1$。$\Gamma$的*稳定集*是满足以下条件的点$x$的集合$W^s(\Gamma)$：$\operatorname{dist}(\varphi_t(x), \Gamma)$到$\Gamma$的距离当$t \to \infty$时趋于$0$；*不稳定集*$W^u(\Gamma)$则用$t \to -\infty$定义。

::: theorem thm:stm-periodic-orbit (周期轨道的流形)
在此设定中，令$W^s_{\mathrm{loc}}(p)$为$p$关于$P$的局部稳定流形，它是$\Sigma$中一个$C^k$维的$n_s$圆盘。

1. 映射$(t, x) \mapsto \varphi_t(x)$从$\mathbb{R} \times W^s_{\mathrm{loc}}(p)$到$\mathbb{R}^n$是$C^k$类的，且其导数单射，因此它的像在每一点附近都是$n_s + 1$维的$C^k$曲面。它包含$\Gamma$。
2. 靠近$\Gamma$的点属于$W^s(\Gamma)$，当且仅当它的解与$W^s_{\mathrm{loc}}(p)$相交。
3. 每个$x \in W^s(\Gamma)$都有*渐近相位*：存在一个$y \in \Gamma$，使得当$t \to \infty$时$\lVert \varphi_t(x) - \varphi_t(y) \rVert \to 0$以指数速度成立。

对$W^u(\Gamma)$，同样的结论也成立，只是$t \to -\infty$，维数为$n_u + 1$。
:::

::: proof
由@prop:hgr-cycle-multipliers可知，$DP(p)$的特征值就是非平凡乘子，因此$p$是$P$的双曲不动点，而@thm:stm-smooth给出圆盘$W^s_{\mathrm{loc}}(p) = W^s_{B_r}(p)$。

1. 由@thm:dep-differentiable可知，该映射是$C^k$类的。它在$(t, x)$处的导数把$(s, v)$（其中$v$与圆盘相切）映到$s f(\varphi_t(x)) + D\varphi_t(x) v = D\varphi_t(x) \big( s f(x) + v \big)$，因为$D\varphi_t(x) f(x) = f(\varphi_t(x))$。矩阵$D\varphi_t(x)$可逆，且当$x$接近$p$时，$f(x)$不与$\Sigma$相切，因此导数单射。像包含$p$的轨道，该轨道就是$\Gamma$。

2. 设$x_0 \in W^s_{\mathrm{loc}}(p)$。则$P^m(x_0) \to p$。在两次穿过$\Sigma$之间，由初值的连续依赖性（@thm:dep-continuous）可知，解一直贴近$\Gamma$上从$p$回到$p$的弧段。因此$\operatorname{dist}(\varphi_t(x_0), \Gamma) \to 0$。反之，若距离趋于$0$，则从某时起，解位于$\Gamma$附近的一个细管中。解在那里每绕一圈穿过$\Sigma$一次，穿过点在$p$附近，设这些点为$x_m = P^m(x_0)$；而$\Gamma$与$\Sigma$在$p$附近的唯一交点是$p$，所以$x_m \to p$。当$m$足够大时，所有$x_m$都在$B_r$内，所以$x_m \in W^s_{\mathrm{loc}}(p)$。

3. 设$x_0 \in W^s_{\mathrm{loc}}(p)$，它位于$x$的解上，于是$\lVert P^m(x_0) - p \rVert \le \mu^{-m} r$，其中$\mu > 1$。返回时间$\tau$是$C^1$类的，且$\tau(p) = T$，因此$|\tau(P^m(x_0)) - T| \le C \mu^{-m}$；这些和$s_m = \sum_{i < m} \big( \tau(P^i(x_0)) - T \big)$以几何速度收敛到某个$s$。在时刻$t_m = mT + s_m$，有$\varphi_{t_m}(x_0) = P^m(x_0)$。设$y = \varphi_{-s}(p) \in \Gamma$，则$\varphi_{t_m}(y) = \varphi_{s_m - s}(p)$。这两个点都以几何速度趋于$p$，而在$t_m$与$t_{m+1}$之间，格朗沃尔不等式使距离保持在某个固定倍数之内。这就对$x_0$证明了第3点，从而对$x$也成立。
:::

## 空间中的鞍点周期轨道

在$\mathbb{R}^3$中，若双曲轨道的$n_s = n_u = 1$，则称它为*鞍点环*。它的非平凡乘子$\mu_s$和$\mu_u$是实数，因为一对复乘子的模相等。它们的符号相同：由刘维尔公式（@thm:dep-liouville）可知，单值矩阵的行列式为$\mu_s \mu_u = \exp \int_0^T \operatorname{tr} Df(\varphi_t(p)) \, dt > 0$。

$P$的局部稳定流形是经过$p$的一条弧段，且$P$把它映入自身。若$\mu_s > 0$，则$P$使弧段的每一半留在$p$的同一侧；若$\mu_s < 0$，则交换这两半。在$\Gamma$的$\Gamma$附近，稳定流形是这条弧段随流绕$\Gamma$一周扫出的，回来时由$P$与自身粘合。因此，若$\mu_s > 0$，它是无扭转地粘合的带子，即圆环带；若$\mu_s < 0$，则是带半圈扭转粘合的带子，即莫比乌斯带。不稳定流形同样是一个圆环带或莫比乌斯带，且类型相同，因为$\mu_u$与$\mu_s$同号。

对于@ex:hgr-saddle-cycle中的鞍点环，两个乘子都是正的。它的稳定流形是圆周附近的平面$z = 0$，是一个圆环带；不稳定流形是柱面$r = 1$。下一个例子会把它们扭起来。

::: example ex:stm-twisted-cycle (一个扭曲的鞍点循环)
在柱坐标$(r, \theta, z)$下，令$u = r - 1$，设
$$ \theta' = 1 , \qquad \begin{pmatrix} u \\ z \end{pmatrix}' = \left( \frac12 \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} - 0.05 \, I - 0.15 \begin{pmatrix} \cos\theta & \sin\theta \\ \sin\theta & -\cos\theta \end{pmatrix} \right) \begin{pmatrix} u \\ z \end{pmatrix} . $$ {#eq:stm-twisted}
右边只通过$\theta$的$\cos\theta$和$\sin\theta$依赖它，所以这是$\mathbb{R}^3$去掉$z$轴上的一个光滑系统，圆周$u = z = 0$是周期为$2\pi$的周期轨道。设$R(\phi)$为$(u, z)$平面内旋转角度$\phi$的旋转。在坐标$(\tilde u, \tilde z) = R(-\theta/2)(u, z)$下，这组坐标以解的角度的一半旋转，系统变为$\tilde u' = -0.2 \tilde u$，$\tilde z' = 0.1 \tilde z$（@exr:stm-twisted）。转一圈后$R(\pi) = -I$，因此$\theta = 0$上的庞加莱映射是$(u, z) \mapsto (-e^{-0.4\pi} u, \, -e^{0.2\pi} z)$，其乘子为$-0.2846$和$-1.8745$。稳定流形是集合$\tilde z = 0$：在角度为$\theta$的半平面里，过该圆、沿方向$(\cos\frac\theta2, \sin\frac\theta2)$的直线。当$\theta$绕行一周时，这条直线转过$\pi$，所以稳定流形是莫比乌斯带，不稳定流形$\tilde u = 0$也是（@fig:stm-saddle-cycle）。
:::

::: figure fig:stm-saddle-cycle {fig=n10-stm-saddle-cycle panels=2 width=1.0}
空间中两个鞍点环在环附近（黑色）的稳定（灰色）与不稳定（强调色）流形。（a）@ex:hgr-saddle-cycle的环，乘子为正：稳定流形是平面$z = 0$内的圆环带，不稳定流形是柱面$r = 1$的一段。（b）@ex:stm-twisted-cycle的环，乘子为负：两个流形都是莫比乌斯带，且各自绕环转半圈。
:::

::: check chk:stm-periodic-orbits
1. 对@ex:hgr-saddle-cycle中的环，完整描述$W^s(\Gamma)$和$W^u(\Gamma)$，并给出满足$r > 0$的点$(r, \theta, 0)$的渐近相位。
2. 在$\mathbb{R}^3$中，一个鞍点环的稳定流形可以是圆环带、同时不稳定流形是莫比乌斯带吗？
3. 在@ex:stm-twisted-cycle中，过$(u, \theta, z) = (0.1, 0, 0.1)$的解转一圈后，在截面$\theta = 0$上从哪里穿过？
:::
