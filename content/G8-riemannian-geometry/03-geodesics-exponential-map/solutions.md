---
title: 答案与解法
---

## 自我检测

::: answer chk:rgeo-opening
1. 路径速度恒定，且是一条直线，所以$\gamma'' = 0$。
2. $c'' = 4\gamma''$是法向的，所以$c$满足它。曲线$\gamma(t^2)$不满足，因为它的二阶导数有切向部分$2\gamma'(t^2)$。
3. 一个速度恒定的圆周运动中，加速度指向其圆心。在赤道上，该圆心是球体的中心，因此加速度垂直于球体表面。对于其他圆周，加速度具有切向分量。
:::

::: answer chk:rgeo-geodesics
1. 映射$x \mapsto e^x$是从$at + b > 0$上定义的$x(t) = \log(at + b)$，到赋有$\mathbb{R}$的度量的$(0, \infty)$的等距映射。
2. 不对。两个速度可以不同。在@exr:rgeo-cone的锥面上，一条测地线以$\beta < \pi$相交于一个夹角。
3. 在$(-\frac13, 2)$上，由$\gamma_{3v}(t) = \gamma_v(3t)$。
:::

::: answer chk:rgeo-exp
1. 对于$|v| = \pi$。整个圆都映到$-p$。对于$|v| < \pi$，导数含有因子$1$和$\sin|v|/|v| > 0$。
2. $\varphi \circ \varphi$和恒等映射都固定$p$，且在该处的导数都是$1$。因此，由@thm:rgeo-isometry-rigidity可知它们相等。
3. 不是。维数为$1$的连通分支是完全测地的，所以它是测地线。而圆不是。
:::

::: answer chk:rgeo-gauss
1. 这里 $\exp_p v = p + v$，所以 $A$是恒等式。
2. 由@eq:rgeo-exp-sphere可得$|Aw|^2 = \sin^2(1) \, |w|^2 = 0.708 \, |w|^2$。所以$A$不是等距映射，尽管它保持与$v$的内积。
3. $\frac12$。对于$|v|, |w| < \frac12$，差值$v - w$比$1$短，所以它不是格中的非零元素。向量$(\pm\frac12, 0)$给出同一个点。
:::

::: answer chk:rgeo-first-variation
1. 函数$|\partial_t f|$在$0$处，一般对$s$没有导数。该公式还会除以$\ell$。
2. 两端给出$\langle V(b), c'(b) \rangle - \langle V(a), c'(a) \rangle$，其中$V(a) = V(b)$。所以临界曲线是满足$c'(b) = c'(a)$的测地线：闭测地线和常值曲线。
3. $L = 1$和$E = \frac12 \int_0^1 4t^2 \, dt = \frac23$。所以$L^2 = 1 \le 2E = \frac43$。两边不等，因为速度不是常数。
:::

::: answer chk:rgeo-convex
1. 长度不超过$\pi$的那些。更长的测地线包含一对对径点，而这两个点之间有两条最短测地线。
2. 是的。这个球是$\mathbb{R}^2$中半径为$\frac14$的球的像。其中两个点的提升在该处的距离小于$\frac12 = \operatorname{inj}$，且连接这两个提升的线段位于该球内。它的像就是唯一的最短测地线。
3. $h(x) = \int_0^x \frac{d\tau}{1 - \tau^2} = \operatorname{artanh} x$.
:::

::: answer chk:rgeo-symmetry
1. 平移给出$\gamma'$的分量。旋转$x \mapsto e^{tA} x$以$A$为斜对称部分，给出$\langle A\gamma, \gamma' \rangle$，即角动量。
2. $c = 3 \sin 30^\circ = 1.5$，且$2 + \cos r = 1.5$对$r = \pm\frac{2\pi}{3}$成立。
3. 直线$x + tv$的像。一参数子群是过$0$的直线的像。
:::

::: answer chk:rgeo-submersions
1. 在$F$中有常数分量的那些。
2. 从$t = 0$到$t = 2\pi$的提升将闭合测地线覆盖两次。位于$t$和$t + \pi$的点是$\zeta$和$-\zeta$，它们位于同一纤维上。
3. $\frac{\pi}{2}$. 由@eq:rgeo-cpn可知，从$[z]$出发、长度为$s \in (\frac{\pi}{2}, \pi]$的测地线在终点处，恰好是另一方向经过长度$\pi - s$后到达的点。因此，任意距离都不超过$\frac{\pi}{2}$。由@ex:rgeo-cpn可知，点$[\cos t \, z + \sin t \, w]$与点$t < \frac{\pi}{2}$之间的距离为$t$，所以$[w]$到$[z]$的距离为$\frac{\pi}{2}$。
:::

::: answer chk:rgeo-computing
1. $|\gamma'|$在测地线上为常数。$(\dot{x}^1, \dot{x}^2)$的欧几里得长度依赖于坐标，并非常数。
2. $2n + 1$次运算：$2n$次用于导数，再加1次用于新的端点。第一步还需为第一个向量多加1次。
3. $\exp_p v = p + v$，且第一步恰好给出$v = q - p$。
:::

## 练习题

::: solution exr:rgeo-cone
1. 扇形的测地线是一条直线，它会越过粘合的边继续延伸。把圆锥展开到平面上时，这条测地线变成一条直线。如果它不经过顶点，则它与顶点的距离为$\delta > 0$。从顶点看，这条直线覆盖了两个相反方向之间的方向，即一个长度为$\pi$的开区间。
2. 从垂足处量角度。角度为$\alpha_1 < \alpha_2$的直线上的点，只有到顶点的距离相等，且$\alpha_2 - \alpha_1 = k\beta$，其中$k \ge 1$，才恰好是锥面上的同一点。所以$\alpha_2 = -\alpha_1 = k\beta/2$，且它必须小于$\frac{\pi}{2}$。重合点的个数等于满足$k\beta < 180^\circ$的$k \ge 1$的个数。$\beta = 200^\circ$时是$0$，$90^\circ$时是$1$，$50^\circ$时是$3$。
:::

::: solution exr:rgeo-half-circle
是一段以$(m, 0)$为圆心的半圆弧。由$m^2 + 1 = (1 - m)^2 + 1$得$m = \frac12$，半径为$R = \frac{\sqrt5}{2}$。以单位速度运动时，该半圆弧是
$$ x = \tfrac12 + R \tanh t , \qquad y = \frac{R}{\cosh t} , $$
因为此时$x'^2 + y'^2 = R^2/\cosh^2 t = y^2$。两端满足$\tanh t = \pm\frac{1}{\sqrt5}$。所以长度是
$$ 2 \operatorname{artanh} \tfrac{1}{\sqrt5} = \log \frac{\sqrt5 + 1}{\sqrt5 - 1} = \log \frac{3 + \sqrt5}{2} = 0.9624 . $$
:::

::: solution exr:rgeo-parallels
当$r$为常数且$\theta' = 1/f$时，@eq:rgeo-geodesic的第一个方程是$0 = f f' \theta'^2$，第二个方程成立。所以圆是测地线当且仅当$f'(r) = 0$。在环面上，这些是外侧赤道$r = 0$和内侧赤道$r = \pi$。在悬链面上，$f' = r/\sqrt{1 + r^2}$，所以只有喉部$r = 0$。
:::

::: solution exr:rgeo-product
在乘积坐标中，度量是块矩阵，每个块只依赖于它所对应因子的坐标。由@eq:lcc-christoffel可知，混合克里斯托费尔符号为$0$。所以@eq:rgeo-geodesic对每个因子各给出一个方程组。

$S^2 \times \mathbb{R}$的测地线是$(\sigma(t), \alpha t + \beta)$，其中$\sigma$是以常速运行的大圆，或一个点。闭测地线满足$\alpha = 0$。所以闭测地线是球面$S^2 \times \{\beta\}$中的大圆。
:::

::: solution exr:rgeo-cylinder
1. 从$\mathbb{R}^2$到圆柱面的映射$(s, z) \mapsto (\rho \cos\frac{s}{\rho}, \rho \sin\frac{s}{\rho}, z)$是局部等距映射。两点有相同的像，当且仅当它们相差$(2\pi\rho, 0)$的整数倍。所以$\exp_p$是$T_pM$上的局部微分同胚。它在$B_{\pi\rho}(0)$上是单射，因为那里的两个向量相差小于$2\pi\rho$。向量$(\pm\pi\rho, 0)$给出同一个点。
2. 设$\gamma$的速度为$\ell$。则$|r'| \le \ell$，因此在有限时间内$r$保持在紧区间$J$内。在$J \times S^1$上，长度不超过$\ell$的向量构成紧集。由@prop:vff-escape可知，测地线对所有时间都存在。

通过旋转可设$\theta = 0$，并记$p = (r, 0)$，$q = (r, \pi)$。这个半圆给出$d(p, q) \le \pi e^{-r}$。假设$d(p, q) < \operatorname{inj}(p)$。则从$p$到$q$恰有一条最短测地线。等距变换$\theta \mapsto -\theta$固定$p$和$q$，因此把这条测地线映到自身，且参数不变。所以这条测地线上的点都是不动点。但不动点集是两条直线$\theta = 0$和$\theta = \pi$的并，二者不相交。这矛盾，所以$\operatorname{inj}(p) \le d(p, q) \le \pi e^{-r}$。
:::

::: solution exr:rgeo-reparametrize
1. 若$c = \gamma \circ \tau$且$\tau' > 0$，则$c' = \tau' \gamma'(\tau)$且$D_t c' = \tau'' \gamma'(\tau) = (\tau''/\tau') \, c'$。反过来，设$D_t c' = \lambda c'$。$\lambda = \langle D_t c', c' \rangle/|c'|^2$是光滑的。设$\tau$是$\tau'' = \lambda \tau'$的满足$\tau' = e^{\int \lambda} > 0$的解。对$\gamma = c \circ \tau^{-1}$，有$c' = \tau' \gamma'(\tau)$，所以
$$ \lambda c' = D_t c' = \tau'' \gamma'(\tau) + \tau'^2 (D_t \gamma')(\tau) = \lambda c' + \tau'^2 (D_t \gamma')(\tau) . $$
所以 $D_t \gamma' = 0$。
2. 由@eq:lcc-half-plane-gamma可知，$D_t c'$的两个分量是
$$ \ddot{x} - \frac{2 \dot{x} \dot{y}}{y} = -\cos t + 2 \cos t = \cos t , \qquad \ddot{y} + \frac{\dot{x}^2 - \dot{y}^2}{y} = -\sin t + \frac{\sin^2 t - \cos^2 t}{\sin t} = -\frac{\cos^2 t}{\sin t} . $$
取$c' = (-\sin t, \cos t)$时，对$\lambda = -\cot t$可得$\lambda c'$。
:::

::: solution exr:rgeo-parallel-gradient
1. $(f \circ \gamma)' = \langle \operatorname{grad} f, \gamma' \rangle$沿$\gamma$为常数，因为两个场都是平行的。
2. 长度$|\operatorname{grad} f|$是常数，因为联络是度量联络且$M$是连通的。它不为$0$，所以处处$df \ne 0$，并且每个水平集都是嵌入子流形，其切空间为$\ker df$。若$\gamma$从某个水平集出发且$df(\gamma'(0)) = 0$，则由第1部分可知$f \circ \gamma$是常数。
3. 紧$M$上的函数有最大值，且在最大值处$\operatorname{grad} f = 0$。梯度的长度是常数，所以它处处为$0$。
:::

::: solution exr:rgeo-nearest
1. 由@thm:rgeo-locally-shortest可知，从$p$到$q$存在长度为$d(p, q)$的测地线。从$p$到$S$上任一点$q'$的每条曲线，长度至少为$d(p, q') \ge d(p, q)$。所以这条测地线是从子流形$\{p\}$到$S$的最短曲线。由@cor:rgeo-perpendicular可知，它与$S$正交。
2. 从$(0, 1)$到$(x, x^2)$的距离平方是$x^2 + (x^2 - 1)^2 = x^4 - x^2 + 1$。其导数$4x^3 - 2x$在$x = 0$和$x = \pm\frac{1}{\sqrt2}$处为$0$。函数值为$1$和$\frac34$。所以最近点是$(\pm\frac{1}{\sqrt2}, \frac12)$，距离为$\frac{\sqrt3}{2}$。这三个零点对应的直线都与抛物线成直角相交。到$(0, 0)$的直线也成直角相交，但不是最短的。
:::

::: solution exr:rgeo-one-parameter
1. 由@prop:lcc-killing可知，$v \mapsto \nabla_v X$是斜对称的。对每个向量场$Y$，
$$ \langle \nabla_X X, Y \rangle = -\langle \nabla_Y X, X \rangle = -\tfrac12 \, Y |X|^2 = 0 . $$
所以$\nabla_X X = 0$，且沿积分曲线$\gamma$有$D_t \gamma' = \nabla_X X = 0$。
2. 从$x$出发，$X^L$的积分曲线是$x \exp(tX)$。所以流由右平移$x \mapsto x \exp(tX)$构成，它们是等距变换。所以$X^L$是Killing场。它的长度是常数，因为左平移是等距变换。由第1部分可知，曲线$g \exp(tX)$是测地线。它在$t = 0$处的速度为$dL_g X$。
:::

::: solution exr:rgeo-affine
由于$\varphi$保持联络，它也保持$D_t$和平行移动：$d\varphi_{c(b)} \circ P_c = P_{\varphi \circ c} \circ d\varphi_{c(a)}$。设$q \in M$，设$c$是从$p$到$q$的曲线。则$d\varphi_q = P_{\varphi \circ c} \circ d\varphi_p \circ P_c^{-1}$。这三个因子都保持内积，所以$d\varphi_q$也保持内积。因此$\varphi$是等距映射。

$\mathbb{R}^n$上的映射$x \mapsto 2x$保持联络，因为所有$\Gamma^k_{ij}$都为$0$。它不是等距映射。
:::

::: solution exr:rgeo-isometry-groups
设$\varphi$是一个等距变换。在每种情形下，我们要找一个形如$\psi$的映射，使它在某个点$p$处满足$\psi(p) = \varphi(p)$和$d\psi_p = d\varphi_p$。于是由@thm:rgeo-isometry-rigidity得$\varphi = \psi$。

1. 取$p = 0$、$A = d\varphi_0 \in \mathrm{O}(n)$和$b = \varphi(0)$。
2. 设$e_1, \dots, e_n$是$T_pS^n$的一个标准正交基。则$p, e_1, \dots, e_n$和$\varphi(p), d\varphi(e_1), \dots, d\varphi(e_n)$是$\mathbb{R}^{n+1}$的标准正交基。设$\psi$是将第一个基映射到第二个基的线性映射。
3. 这些基对洛伦兹型满足$\langle p, p \rangle_* = -1$、$\langle e_i, e_j \rangle_* = \delta_{ij}$和$\langle p, e_i \rangle_* = 0$，它们的像也满足。因此线性映射$\psi$保持该形式。它把集合$\langle x, x \rangle_* = -1$映到自身，并把叶片$\mathbb{H}^n$上的一点映到该叶片上。叶片是连通的，所以$\psi$把它映到自身。
:::

::: solution exr:rgeo-point-symmetry
1. 在$S^n$上取$s_p(x) = 2 \langle p, x \rangle p - x$。在$\mathbb{CP}^n$上，设$p = [z]$且$|z| = 1$，取$s_p([\zeta]) = [2 \langle z, \zeta \rangle_{\mathbb{C}} \, z - \zeta]$，其中埃尔米特积对$\zeta$线性。此映射在直线$z$上是$1$，在其补集上是$-1$，因此它是酉映射，也是等距变换。两种情形下$p$都不动。$p$处的切向量垂直于$p$或$z$，且映到其相反向量。由@thm:rgeo-isometry-rigidity可知这样的映射只有一个。
2. 在$S^n$上，不动点是$\pm p$，维数均为$0$。在$\mathbb{CP}^n$上，不动点是两个特征子空间中的直线：点$p$，以及$\{[\zeta] : \zeta \perp z\} \cong \mathbb{CP}^{n-1}$维数为$2n - 2$。当$n = 1$时，这是一个点，即球面上与$p$相对的点。
3. 假设$I_v = (a, b)$，且$b < \infty$。取$t_0 \in (0, b)$，使$2t_0 > b$，并取$s = s_{\gamma(t_0)}$。曲线$t \mapsto s(\gamma_v(2t_0 - t))$是测地线。在$t_0$处，它与$\gamma_v$有相同的点和相同的速度，所以两者合起来仍是一条测地线。新曲线对$2t_0 - t \in (a, b)$有定义，即对从$t_0$到$2t_0 - a$的所有$t$有定义。由于$a < 0$，这大于$b$，产生矛盾。端点$a$的情形相同。
:::

::: solution exr:rgeo-euler
1. 在@eq:lcc-koszul中，左不变向量场的内积都是常数，所以
$$ 2 \langle \nabla_X X, Y \rangle = \langle [X, X], Y \rangle - \langle [X, Y], X \rangle - \langle [X, Y], X \rangle = 2 \langle [Y, X], X \rangle . $$
2. $D_t \gamma' = \sum_i \omega_i' E_i + \sum_{i,j} \omega_i \omega_j \nabla_{E_i} E_j$。在固定时刻，对系数为这些的$X = \sum \omega_i E_i$，第二项和是$\nabla_X X$。我们有$[E_1, X] = \omega_2 E_3 - \omega_3 E_2$。因此$D_t \gamma'$与$E_1$的乘积为
$$ I_1 \omega_1' + \langle [E_1, X], X \rangle = I_1 \omega_1' + (I_3 - I_2) \, \omega_2 \omega_3 . $$
这正是$0$当且仅当第一个方程成立。后两个方程是通过下标移动得到的。
3. $\sum I_i \omega_i \omega_i' = \omega_1 \omega_2 \omega_3 \big( (I_2 - I_3) + (I_3 - I_1) + (I_1 - I_2) \big) = 0$。因此速率恒定。又有$\sum I_i^2 \omega_i \omega_i' = \omega_1 \omega_2 \omega_3 \big( I_1 (I_2 - I_3) + I_2 (I_3 - I_1) + I_3 (I_1 - I_2) \big) = 0$。曲线$\exp(tX)$的$\omega_i$为常数。它是测地线，当且仅当$\omega_2 \omega_3 = \omega_3 \omega_1 = \omega_1 \omega_2 = 0$，即$X$是某个$E_i$的倍数。当$I_i$都相等时，度规是双不变的，所有$\exp(tX)$都是测地线，如@prop:rgeo-lie-group中那样。
:::

::: solution exr:rgeo-distance
1. 设$x(t)$为$c(t)$的正常坐标。由@thm:rgeo-locally-shortest知，对小的$|t|$有$d(p, c(t)) = |x(t)|$。由于$x(0) = 0$，得$|x(t)|/|t| \to |x'(0)|$。这些坐标在$p$处具有$\partial_i = e_i$，因此这是$|v|$。所以$d$给出了所有长度，而结合$\langle u, v \rangle = \frac14 (|u + v|^2 - |u - v|^2)$可得所有内积。
2. 在正常坐标系中$f = \frac12 |x|^2$，该坐标系是光滑的，并且$df = 0$在$p$处成立。所有$\Gamma^k_{ij}$都在$p$处$0$，因此$\operatorname{Hess} f(\partial_i, \partial_j) = \partial_i \partial_j f = \delta_{ij} = g_{ij}(0)$。
:::

::: solution exr:rgeo-ellipsoid-jacobi
1. 首先，这些点位于椭球面上：作为$\mu$的函数，
$$ \frac{(\mu - u)(\mu - v)}{(\mu - a)(\mu - b)(\mu - c)} = \frac{x^2/a}{\mu - a} + \frac{y^2/b}{\mu - b} + \frac{z^2/c}{\mu - c} , $$
用部分分式法。将$\mu$两边同乘，并令$\mu \to \infty$：三个分子之和为$1$。由$\partial_u \log x^2 = -1/(a - u)$得$\partial_u x = -\frac{x}{2(a - u)}$、$\partial_u y = \frac{y}{2(u - b)}$、$\partial_u z = \frac{z}{2(u - c)}$，且将$v$代入$u$同样成立。所以
$$ g_{uv} = \frac14 \Big( \frac{x^2}{(u - a)(v - a)} + \frac{y^2}{(u - b)(v - b)} + \frac{z^2}{(u - c)(v - c)} \Big) = \frac14 \sum_{a, b, c} \frac{a}{(a - b)(a - c)} = 0 . $$
这个和式依次包含$a$、$b$和$c$项。它是$0$，因为它的公分子是$a(b - c) - b(a - c) + c(a - b) = 0$。对于$g_{uu}$，将部分分式乘以$\mu$。经过$\frac{\mu}{\mu - a} = 1 + \frac{a}{\mu - a}$后，右边变为$1 + \sum \frac{x^2}{\mu - a}$。在$\mu = u$处的导数是$-\sum \frac{x^2}{(u - a)^2} = -4g_{uu}$。在左边，只有因子$\mu - u$需要求导，且它为
$$ \frac{u (u - v)}{(u - a)(u - b)(u - c)} . $$
所以 $g_{uu} = (u - v) A(u)$。同样地 $g_{vv} = \frac{v(u - v)}{4(v - a)(v - b)(v - c)} = (u - v) B(v)$。
2. 设 $P = (u - v) A u'$。该曲线对能量是临界点，因此$u$的欧拉-拉格朗日方程为
$$ P' = \tfrac12 \, \partial_u g(\gamma', \gamma') = \tfrac12 \big( A u'^2 + B v'^2 \big) + \tfrac12 (u - v) A'(u) \, u'^2 . $$
现在$(u - v)^2 A u'^2 = P^2/A$，且
$$ \Big( \frac{P^2}{A} \Big)' = 2(u - v) u' P' - (u - v)^2 A' u'^3 = u' \, (u - v)(A u'^2 + B v'^2) = u' . $$
在最后一步中，速度是$1$。所以$u - P^2/A = \kappa$是常数。速度也给出$(u - v)^2 A u'^2 + (u - v)^2 B v'^2 = u - v$。减去$u - \kappa$得到$(u - v)^2 B v'^2 = \kappa - v$。
3. 由第2部分，$\sqrt{A} \, |u'| = \sqrt{u - \kappa}/(u - v)$和$\sqrt{B} \, |v'| = \sqrt{\kappa - v}/(u - v)$。在$\gamma$上，其中$u' \ne 0$和$v' \ne 0$，将第一个式子除以$\sqrt{u - \kappa}$，第二个式子除以$\sqrt{\kappa - v}$。则两边右端均为$1/(u - v)$。所以$\int \sqrt{A/(u - \kappa)} \, du \mp \int \sqrt{B/(\kappa - v)} \, dv$在$\gamma$的每一部分上为常数，其中$u'$和$v'$保持符号不变。这是曲线的二重一元积分方程。
:::

::: solution exr:rgeo-all-closed
1. 在远离两极处，$g$光滑且为正，因为$1 + h > 0$。在$r = 0$附近用平面极坐标。我们有$g = dr^2 + \sin^2 r \, d\theta^2 + (2h + h^2) \, dr^2$。前两项是圆球度量。数$h(\cos r)$是$r^2$的光滑函数，在$r = 0$处为零。所以$2h + h^2 = r^2 k(r^2)$，其中$k$光滑，且$r^2 k \, dr^2 = k(r^2)(x \, dx + y \, dy)^2$光滑。在$r = \pi$处同样成立，因为$h(-1) = -h(1) = 0$。
2. 场$\partial_\theta$是基灵场，所以由@prop:rgeo-killing-clairaut，$c$为常数。速率给出$(1 + h)^2 r'^2 = 1 - c^2/\sin^2 r$。用新坐标$s$，$ds = (1 + h) \, dr$，这成为@ex:rgeo-revolution，其中$f = \sin r$。因此$r$在$r_0$和$\pi - r_0$之间上下往返，且$\sin r_0 = |c|$。
3. 在$r$增大的那一段上，$dt = \frac{(1 + h) \sin r}{\sqrt{\sin^2 r - c^2}} \, dr$。所以长度和$\theta$的变化量分别为
$$ \int_{r_0}^{\pi - r_0} \frac{(1 + h(\cos r)) \sin r}{\sqrt{\sin^2 r - c^2}} \, dr , \qquad \int_{r_0}^{\pi - r_0} \frac{c \, (1 + h(\cos r))}{\sin r \sqrt{\sin^2 r - c^2}} \, dr . $$
含$h$的项为$0$，因为$h(\cos r)$在$r \mapsto \pi - r$下变号。所以两个积分与$h = 0$时相同。在圆球上，它们分别是$\pi$和$\pm\pi$，即半个大圆。经过下一个极小值后，长度为$2\pi$，$\theta$变化了$\pm 2\pi$，所以测地线闭合。当$c = 0$时，测地线是一对经线，长度为$2 \int_0^\pi (1 + h) \, dr = 2\pi$。当$|c| = 1$时，它是赤道。
4. 在坐标$s$中，曲率为$K = -f_{ss}/f$，其中$f_s = \cos r/(1 + h)$。由此得
$$ K = \frac{1 + h(x) - x h'(x)}{(1 + h(x))^3} , \qquad x = \cos r . $$
在赤道上$x = 0$，$K = 1$。在极点$x = 1$处有$h = 0$和$h' = -1$，所以$K = 2$。在$x = -1$处得$K = 0$。曲率不是常数，因此该球面不是圆球面。
:::

::: solution exr:rgeo-twenty-pairs
1. 程序求出这些长度。正常运行时，`TestTwentyPairs`检查配对$1$和$6$，加上`GEODESICS_ALL=1`后检查全部二十组。

| 组合 | 第1组 | 第2组 | 第3组 | 第4组 | 第5组 |
| --- | --- | --- | --- | --- | --- |
| $1$到$5$ | $0.5638$ | $3.2154$ | $1.9075$ | $0.6881$ | $2.7925$ |
| $6$到$10$ | $1.5209$ | $0.5097$ | $2.9307$ | $1.4095$ | $3.6594$ |
| $11$到$15$ | $1.9337$ | $0.9761$ | $3.3523$ | $2.3852$ | $1.5979$ |
| $16$到$20$ | $3.1721$ | $2.0668$ | $0.5803$ | $3.1843$ | $1.8386$ |

坐标$\theta$和$\theta - 2\pi$表示同一个点。牛顿法在这些坐标中只会找到其中一个，因此程序需要两者，以便沿椭球两侧绕行。二十种情形中，它找到的最短路径都趋向$\theta$。
2. 它找到的曲线在步长误差内是测地线，所以其长度是$d(p, q)$的上界。二十种情形中，它都比坐标中直线段的像更短。程序不能证明不存在更短的测地线。对配对$1$、$6$、$11$和$16$，从$24$个方向出发得到相同的长度。这只是证据，不是证明。
:::

::: solution exr:rgeo-lean
$|v|^2$的导数是$2 \langle v, a \rangle = 0$，所以$|v|^2$是常数。然后比较根。

```lean
example {n : ℕ} (v a : ℝ → EuclideanSpace ℝ (Fin n)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (t : ℝ) : ‖v t‖ = ‖v 0‖ := by
  have hd : ∀ s, HasDerivAt (fun s => ‖v s‖ ^ 2) 0 s := fun s => by
    simpa [h s] using (hv s).norm_sq
  have e : ‖v t‖ ^ 2 = ‖v 0‖ ^ 2 :=
    is_const_of_deriv_eq_zero (fun s => (hd s).differentiableAt) (fun s => (hd s).deriv) t 0
  exact (sq_eq_sq₀ (norm_nonneg _) (norm_nonneg _)).mp e
```
:::
