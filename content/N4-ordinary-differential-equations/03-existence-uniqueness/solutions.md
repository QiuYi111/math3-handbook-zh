---
title: 答案与解法
---

## 自我检测

::: answer chk:exu-ivp
1. 令$x_1 = y$和$x_2 = y'$，则$x_1' = x_2$和$x_2' = tx_1 - x_2^3$。因此$\mathbf{f}(t, \mathbf{x}) = (x_2, \, tx_1 - x_2^3)$，且$D_{\mathbf{x}}\mathbf{f} = \begin{bmatrix} 0 & 1 \\ t & -3x_2^2 \end{bmatrix}$。
2. 不在$\mathbb{R}^2$上：对于$t \ne 0$，当$x \to 0$时，$|f(t, x) - f(t, 0)|/|x| = |t|/\sqrt{|x|} \to \infty$，并且点$(t, 0)$的每个邻域都包含这样的$t$。在开集$x > 0$上该函数属于$C^1$类，因此由@prop:exu-c1-lipschitz，它在该处局部满足利普希茨条件。
3. $\partial f/\partial x = t\cos(tx)$在带状区域上满足$|t\cos(tx)| \le 2$，所以由中值定理得$L = 2$。
:::

::: answer chk:exu-local
1. 在矩形$|t| \le 2$上，由$|y| \le r$得界的绝对值是$M = 1 + r^2$，所以$h = \min(2, r/(1 + r^2))$。当$r = 1$时，这是$h = 1/2$。函数$r/(1 + r^2)$的最大值$1/2$在$r = 1$处取得，所以$r = 1$给出了最大的$h$。真正的解$\tan t$存在的区间$(-\pi/2, \pi/2)$。
2. @lem:exu-uniqueness只需要两个函数在$U$上满足@eq:exu-system，并且在某一时刻相等。球只用于构造解，不用于与其他解比较。
3. 函数$3y^{2/3}$在$y$中于$y = 0$附近不是局部利普希茨的：$|f(y) - f(0)|/|y| = 3|y|^{-1/3} \to \infty$，当$y \to 0$。
:::

::: answer chk:exu-maximal
1. $y = 1/(1 + t)$定义在$(-1, \infty)$上。当$t \to -1$从右侧趋近时，$y \to \infty$。
2. 设$\mathbf{z}$是经过$(t_1, \mathbf{x}(t_1))$的最大解。由于$\mathbf{x}$是经过该点的解，由@thm:exu-maximal知$\mathbf{x}$是$\mathbf{z}$的限制。特别地，$t_0$位于$\mathbf{z}$的区间内，且$\mathbf{z}(t_0) = \mathbf{x}_0$，所以$\mathbf{z}$是$t_0$处初值问题的解，并且是$\mathbf{x}$的限制。因此二者相等。
3. 如果$\omega_+$在区间内，那么$(\omega_+, \mathbf{x}(\omega_+)) \in U$，再由@thm:exu-picard-lindelof得到在该点附近关于$\omega_+$的一个区间上的解。由@lem:exu-gluing，它把$\mathbf{x}$延拓到$\omega_+$之外，这与最大性矛盾。
:::

::: answer chk:exu-blowup
1. 是的。右端项属于$C^1$类，且$|x\cos x + \sin t| \le 1 + |x|$，所以@prop:exu-linear-growth在$a = b = 1$时适用。
2. 分离变量得$-1/(2y^2) = t - 1/2$，所以$y = 1/\sqrt{1 - 2t}$定义在$(-\infty, 1/2)$上，且当$t \to 1/2$时$y \to \infty$。
3. $\omega_+ = \infty$。如果$\omega_+$有限，那么由@cor:exu-blowup-strip将推出：当$t \to \omega_+$时$\lVert \mathbf{x}(t) \rVert \to \infty$。
:::

::: answer chk:exu-peano
1. $y = 0$和$y = t|t|/4$。对于第二个，$y' = |t|/2 = \sqrt{|y|}$。函数在$t \le 0$时取$0$，在$t > 0$时取$t^2/4$，这是第三个解。
2. 是的，$\int_0^1 dr/r^2 = \infty$。但$\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le \lVert \mathbf{x} - \mathbf{y} \rVert^2$使$\mathbf{f}(t, \cdot)$在每一点的导数都为零，所以在带状区域上$\mathbf{f}$只依赖于$t$。对$r^2$估计不会给出新信息。
3. 经过$(0, 1)$的解是$(t + 1)^3$，它在$t > -1$时为正。在半平面$y > 0$上，右端项是局部利普希茨的，所以沿时间正向解是唯一的，数值方法会跟踪它。解只在与$y = 0$接触的地方分叉；这个解在过去的$t = -1$处与它接触。
:::

::: answer chk:exu-flow
1. $\varphi_t(\xi) = \tan(t + \arctan \xi)$定义在$J(\xi) = (-\pi/2 - \arctan \xi, \, \pi/2 - \arctan \xi)$上。对于$s \in J(\xi)$，数$s + \arctan \xi$位于$(-\pi/2, \pi/2)$中，所以$\arctan \varphi_s(\xi) = s + \arctan \xi$且$\varphi_t(\varphi_s(\xi)) = \tan(t + s + \arctan \xi) = \varphi_{t + s}(\xi)$。
2. 若$\mathbf{x}(0) = \mathbf{y}(5)$，则$t \mapsto \mathbf{y}(t + 5)$是自治系统的解，且在$0$处的值与$\mathbf{x}$相同。由唯一性$\mathbf{y}(t) = \mathbf{x}(t - 5)$：第二个解是第一个解延迟$5$后的结果，二者轨迹相同。
3. 平衡点是$0$和$1$。轨道是$\{0\}$、$\{1\}$、$(-\infty, 0)$、$(0, 1)$和$(1, \infty)$。区间不变，当且仅当它是若干轨道的并集，也就是它的每个有限端点都是$0$或$1$：例如$(0, 1)$、$[0, 1]$、$(0, \infty)$和$\mathbb{R}$。
:::

::: answer chk:exu-time-change
1. $\nabla H \cdot \mathbf{f} = 2x \cdot (-y(1 + x^2)) + 2y \cdot x(1 + x^2) = 0$。该向量场是旋转$(-y, x)$的$g = 1 + x^2 > 0$倍，因此由@prop:exu-time-change可知，其轨道与旋转的轨道相同：原点和以原点为圆心的圆，按逆时针方向绕行。
2. $x' = 1$在$\mathbb{R}$上有解$\xi + t$。$x' = e^x$的解是$x = -\log(e^{-\xi} - t)$，它们在$t = e^{-\xi}$处爆破。两个系统都只有一条轨道：$\mathbb{R}$。
3. $u - \log u \ge 1$对$u > 0$成立，且仅在$u = 1$时取等号。因此$H(x, y) \ge 2$，且仅在$x = y = 1$时取等号。
:::

## 练习题

::: solution exr:exu-quadratic-t
对于$c = 0$，解为$y = 0$，定义在$\mathbb{R}$上。对于$c \ne 0$，分离变量得$-1/y = t^2 - 1/c$，因此$y = c/(1 - ct^2)$。对于$c < 0$，分母$1 + |c|t^2$为正，解定义在$\mathbb{R}$上。对于$c > 0$，最大区间是$(-1/\sqrt{c}, 1/\sqrt{c})$，且在两端都有$y \to \infty$。因此，解在$\mathbb{R}$上存在，当且仅当$c \le 0$。
:::

::: solution exr:exu-abs-lipschitz
由三角不等式，$||y| - |z|| \le |y - z|$，即满足利普希茨条件，常数为$L = 1$。对于$c > 0$，函数$ce^t$为正，且满足$y' = y = |y|$。对于$c < 0$，函数$ce^{-t}$为负，且满足$y' = -y = |y|$。对于$c = 0$，解为$0$。由@thm:exu-maximal可知，这些是仅有的解，它们定义在$\mathbb{R}$上。
:::

::: solution exr:exu-flow-scalar
对于$x' = x$：$\varphi_t(\xi) = e^t\xi$，且$\varphi_t(\varphi_s(\xi)) = e^te^s\xi = \varphi_{t + s}(\xi)$。平衡点是$0$，轨道是$\{0\}$、$(0, \infty)$和$(-\infty, 0)$。

对于$x' = -x + 1$：$\varphi_t(\xi) = 1 + (\xi - 1)e^{-t}$，且$\varphi_t(\varphi_s(\xi)) = 1 + (\xi - 1)e^{-s}e^{-t} = \varphi_{t + s}(\xi)$。平衡点是$1$，轨道是$\{1\}$、$(1, \infty)$和$(-\infty, 1)$。
:::

::: solution exr:exu-tan-interval
$y = \tan(t - t_0 + \arctan y_0)$在$(t_0 - \pi/2 - \arctan y_0, \, t_0 + \pi/2 - \arctan y_0)$上，区间长度为$\pi$。对于以$(t_0, 0)$为中心、满足$|y| \le r$的盒子，有$M = 1 + r^2$和$h \le r/(1 + r^2) \le 1/2$，当$r = 1$且$a \ge 1/2$时取等号。因此，该定理给出的区间长度为$1$，而真实长度为$\pi$。
:::

::: solution exr:exu-t2-y2
设$y$是$(\omega_-, \omega_+)$上的最大解，并设$\omega_+ > 1$。对$t \ge 1$，有$y' = t^2 + y^2 \ge 1 + y^2$，因此$(\arctan y)' = y'/(1 + y^2) \ge 1$在$[1, \omega_+)$上成立。于是$\arctan y(t) \ge \arctan y(1) + t - 1 > -\pi/2 + t - 1$，又因为$\arctan y(t) < \pi/2$，所以对每个$t \in [1, \omega_+)$都有$t < 1 + \pi$。因此$\omega_+ \le 1 + \pi$。对$t \le -1$，同样的估计给出$\arctan y(t) \le \arctan y(-1) + t + 1 < \pi/2 + t + 1$，而$\arctan y(t) > -\pi/2$给出$t > -1 - \pi$。所以$\omega_- \ge -1 - \pi$，且最大区间包含于$(-1 - \pi, 1 + \pi)$。特别地，没有解定义在$\mathbb{R}$上。
:::

::: solution exr:exu-sin-global
右端属于$C^1$类，因此局部利普希茨，且$|\sin x + t| \le 1 + |t|$。由@prop:exu-linear-growth，取$a(t) = 1 + |t|$和$b = 0$，每个最大解都定义在$\mathbb{R}$上。若两个解在时刻$\tau$取值相同，则@lem:exu-uniqueness会使它们在$\mathbb{R}$上相等，从而它们在$0$处的值相同。对$\sin(x^2) + t^3$也有同样的结论，其中取$a(t) = 1 + |t|^3$。
:::

::: solution exr:exu-flow-matrix
由@thm:lsys-exp-solution，$t \mapsto e^{tA}\boldsymbol{\xi}$是在$0$处取值为$\boldsymbol{\xi}$的解，且定义在$\mathbb{R}$上。因此$J(\boldsymbol{\xi}) = \mathbb{R}$和$\varphi_t(\boldsymbol{\xi}) = e^{tA}\boldsymbol{\xi}$。现在@eq:exu-group表明，对所有$\boldsymbol{\xi}$都有$e^{tA}e^{sA}\boldsymbol{\xi} = e^{(t + s)A}\boldsymbol{\xi}$，所以$e^{tA}e^{sA} = e^{(t + s)A}$。

@thm:exu-flow的证明只用到$t \mapsto e^{tA}\boldsymbol{\xi}$是$\mathbf{x}' = A\mathbf{x}$的解，在$0$处取值为$\boldsymbol{\xi}$，以及@lem:exu-uniqueness的唯一性。因此它只需要导数$\frac{d}{dt}e^{tA} = Ae^{tA}$，不需要指数函数的其他性质。第2章中@prop:lsys-exp-derivative的证明用到了@eq:lsys-group，所以若采用那个证明，论证就形成了循环。改用逐项对级数求导，如A1（@thm:linear-ode）所证，就得到第二种证明。
:::

::: solution exr:exu-log-lipschitz
1. 设$d = |y - z|$。函数$f$是奇函数，因此只需考虑$0 \le z < y \le e^{-2}$。若$z = 0$，则$|f(y) - f(z)| = d\log(1/d)$。若$z > 0$，则对$0 < s \le e^{-2}$，$f'(s) = \log(1/s) - 1$位于$(0, \log(1/s)]$内，所以
$$ |f(y) - f(z)| \le \int_z^y \log(1/s) \, ds \le \int_0^d \log(1/s) \, ds = d\log(1/d) + d , $$
因为$\log(1/s)$递减，区间$[z, y]$的长度为$d$。由于$d \le e^{-2}$，$\log(1/d) \ge 2$，且上界至多为$2d\log(1/d)$。若$y > 0 > z$，则$|y|, |z| \le d \le 2e^{-2} < e^{-1}$。函数$u\log(1/u)$在$(0, e^{-1})$上单调递增，所以$|f(y) - f(z)| \le |f(y)| + |f(z)| \le 2d\log(1/d)$。所有情况下，上界$3d\log(1/d)$成立。
2. 令$\omega(r) = 3r\log(1/r)$对$0 < r \le e^{-1}$成立，$\omega(0) = 0$；并令$\omega(r) = 3e^{-1}$对$r > e^{-1}$成立。它连续且递增，且由@def:exu-osgood-condition之后的计算得$\int_0^1 dr/\omega(r) = \infty$。由第1部分，$f$满足Osgood条件，其中$\omega$在$U = \mathbb{R} \times (-e^{-2}, e^{-2})$上成立。设$y$是满足$y(t_1) = 0$的解。使$y = 0$成立的时间集合是闭集。在该集合的每一点附近，$y$保持在$(-e^{-2}, e^{-2})$内，且由@thm:exu-osgood得$y = 0$，所以该集合也是开集。因此它就是整个区间。
3. 对于$y > 0$，$u = \log y$满足$u' = y'/y = -\log y = -u$，因此$u = e^{-t}\log y_0$和$y = y_0^{e^{-t}}$。该函数为正，且对所有$t$有定义；当$t \to \infty$时，它趋于$y_0^0 = 1$。由半平面$y > 0$上的唯一性，它是最大解。
:::

::: solution exr:exu-sqrt-nonunique
在$y > 0$上，解为$(t - b)^2/4$，其中$t > b$；在$y < 0$上，解为$-(a - t)^2/4$，其中$t < a$。对于$y(0) = 0$，解为：对每个$a \le 0 \le b$，
$$ y(t) = -\tfrac14 (a - t)^2 \ (t < a) , \qquad 0 \ (a \le t \le b) , \qquad \tfrac14 (t - b)^2 \ (t > b) , $$
其中$a = -\infty$或$b = \infty$的情形缺了一段。各段在值$0$和导数$0$处相接。

对于$y(0) = -1$，公式$-(a - t)^2/4 = -1$在$t = 0$处给出$a = 2$。在半平面$y < 0$上，右端局部利普希茨。满足$z(0) = -1$的解$z$递增，因此对$t < 0$，它始终低于$-1$。向前看，令$T$为满足$z < 0$且在$[0, t]$上成立的时间$t \le 2$的上确界。在$[0, T)$上，由唯一性得$z = -(2 - t)^2/4$；若$T < 2$，则$z(T) = -(2 - T)^2/4 < 0$，这与$T$的选取矛盾。因此$(-\infty, 2)$上的解是唯一的。在$t = 2$处，它到达$0$，并且可以停留在$0$直到任意时刻$b \ge 2$，然后沿$(t - b)^2/4$前进。由此在$\mathbb{R}$上得到无穷多个解。
:::

::: solution exr:exu-hard-spring
该系统是$x' = y$，$y' = -x - x^3$。于是$\nabla H \cdot \mathbf{f} = (x + x^3)y + y(-x - x^3) = 0$。由于$H \ge \frac12 (x^2 + y^2)$，每个水平集有界；又因它是某一点的原像，所以是闭集。因此每个解都停留在紧集内，由@cor:exu-blowup-strip可知它对所有$t$都存在。增长条件不成立：$\lVert \mathbf{f}(x, 0) \rVert = |x + x^3|$不能被$a + b|x|$控制。@prop:exu-linear-growth做不到的事，第一积分做到了。
:::

::: solution exr:exu-blowup-compute
令$w = 1/y$，则$w' = -y'/y^2 = -(y^2 - t)/y^2 = -1 + tw^2$。程序以固定步长求$y$，直到$|y|$超过$1$，再从$1/y$求$w$。爆破时间是$w$的零点，程序在$w$变号的两个相邻步之间作线性插值来找到它。步长取$10^{-4}$时的结果如下：

| $y(0)$ | 爆破时间 |
|---|---|
| $1$ | $1.1073$ |
| $0.8$ | $1.6461$ |
| $0.75$ | $2.0917$ |
| $0.73$ | $3.0527$ |

当$y(0)$减小到$0.7290$时，爆破时间无限增大。从$0.7290$出发的解是@fig:foe-opening的上包络曲线accent，它始终沿着$y = \sqrt{t}$走，位于其下方的解不爆破。步长$10^{-4}$和步长$5 \cdot 10^{-5}$得到相同的四位数字。
:::

::: solution exr:exu-lean
```lean
open Set

theorem exu_unique (f g : ℝ → ℝ) (b : ℝ)
    (hf : ∀ t, HasDerivAt f (f t) t) (hg : ∀ t, HasDerivAt g (g t) t)
    (h0 : f 0 = g 0) : EqOn f g (Icc 0 b) :=
  ODE_solution_unique (v := fun _ y => y) (K := 1)
    (fun _ => LipschitzWith.id)
    (fun t _ => (hf t).continuousAt.continuousWithinAt)
    (fun t _ => (hf t).hasDerivWithinAt)
    (fun t _ => (hg t).continuousAt.continuousWithinAt)
    (fun t _ => (hg t).hasDerivWithinAt)
    h0

example (f : ℝ → ℝ) (b : ℝ) (hf : ∀ t, HasDerivAt f (f t) t) (h1 : f 0 = 1) :
    EqOn f Real.exp (Icc 0 b) :=
  exu_unique f Real.exp b hf (fun t => Real.hasDerivAt_exp t) (by simp [h1])
```
该向量场是$v(t, y) = y$，对每个$t$，它以常数$1$满足利普希茨条件。定理要求在$[0, b]$上连续，且在$[0, b)$的每一点有右导数，这两点都由$\mathbb{R}$上的导数推出。对于$\exp$，导数是`Real.hasDerivAt_exp`，由$f(0) = 1$和`simp`可证$f(0) = \exp 0$。
:::

::: solution exr:exu-comparison
1. 当$y \ge 1$时，$y' \ge y^2 > 0$，因此$y$递增，并且在$[t_0, \omega_+)$上始终不小于$b \ge 1$。在那里$(-1/y)' = y'/y^2 \ge 1$，所以$0 < 1/y(t) \le 1/b - (t - t_0)$。因此对所有$t \in [t_0, \omega_+)$有$t - t_0 < 1/b$，并且$\omega_+ \le t_0 + 1/b$。
2. 这里$|(\arctan y)'| = |y'|/(1 + y^2) \le 1$，所以对$t \ge t_0$有$|\arctan y(t)| \le \arctan|b| + (t - t_0)$。若$\omega_+ < t_0 + \pi/2 - \arctan|b|$，则存在$\varepsilon > 0$，使$|\arctan y| \le \pi/2 - \varepsilon$在$[t_0, \omega_+)$上成立，且$y$在该区间上有界。这与@cor:exu-blowup-strip矛盾。
3. 这里$y^2 \le f \le 1 + y^2$，且$b = 1$，所以$\pi/4 \le \omega_+ \le 1$。数值解给出$\omega_+ \approx 0.7937$。
:::

::: solution exr:exu-bounded-global
1. 若$\omega_+ < \infty$，@cor:exu-blowup-strip得$\lVert \mathbf{x}(t) \rVert \to \infty$为$t \to \omega_+$，所以$\mathbf{x}$在$[0, \omega_+)$上无界。
2. $\mathbf{x}'(t) = \mathbf{f}(\mathbf{x}(t)) \to \mathbf{f}(\mathbf{p})$。如果某个分量$c = f_i(\mathbf{p})$不是$0$，那么$|x_i'(t)| \ge |c|/2$，其中符号取$c$的符号，适用于$t \ge T$。所以$|x_i(t) - x_i(T)| \ge |c|(t - T)/2 \to \infty$，而$\mathbf{x}$不收敛。
3. $x' = -y$，$y' = x$的解为$(\cos t, \sin t)$。
:::

::: solution exr:exu-periodic
函数$\mathbf{y}(t) = \mathbf{x}(t + T)$是$(\omega_- - T, \omega_+ - T)$上的最大解，且$\mathbf{y}(t_1) = \mathbf{x}(t_2) = \mathbf{x}(t_1)$。由@thm:exu-maximal，这两个最大解相等，区间也相同。所以$\omega_+ - T = \omega_+$，从而$\omega_+ = \infty$，同样地$\omega_- = -\infty$。所以$\mathbf{x}$在$\mathbb{R}$和$\mathbf{x}(t + T) = \mathbf{x}(t)$上都有定义。每个$t$都等于$s + kT$，其中$s \in [t_1, t_2)$和$k \in \mathbb{Z}$，所以轨道是$\mathbf{x}([t_1, t_2])$。由于$\mathbf{x}(t_1) = \mathbf{x}(t_2)$，它是一条闭曲线。

周期$p$满足：对所有$t$有$\mathbf{x}(t + p) = \mathbf{x}(t)$，它们构成$\mathbb{R}$的子群$P$。它封闭，因为$\mathbf{x}$是连续的，并且包含$T$。设$p_0$为其正元素的下确界。若$p_0 = 0$，则$P$包含任意小的正元素，因此是稠密的；又因它是封闭的，故为$\mathbb{R}$。于是对所有$t$有$\mathbf{x}(t) = \mathbf{x}(0)$。若$\mathbf{x}$不是常数，则$p_0 > 0$，且由于$P$是封闭的，$p_0 \in P$。这是最小周期。
:::

::: solution exr:exu-sublevel
1. 设$H(\boldsymbol{\xi}) \le c$，并设$\mathbf{x}$为满足$\mathbf{x}(0) = \boldsymbol{\xi}$的解。则$\frac{d}{dt}H(\mathbf{x}(t)) = \nabla H \cdot \mathbf{f} \le 0$，所以对$t \in [0, \omega_+)$有$H(\mathbf{x}(t)) \le c$。因此$\{ H \le c \}$是正不变的。它有界，所以$\mathbf{x}$在$[0, \omega_+)$上有界，由@cor:exu-blowup-strip得$\omega_+ = \infty$。
2. 设$\lVert \boldsymbol{\xi} \rVert \le R$，并设$\lVert \mathbf{x}(t_1) \rVert > R$对某个$t_1 > 0$成立。设$s$为$[0, t_1]$中满足$\lVert \mathbf{x}(s) \rVert \le R$的最后时刻。则$\lVert \mathbf{x}(s) \rVert = R$，且$\lVert \mathbf{x}(t) \rVert > R$在$(s, t_1]$上成立。但$r(t) = \lVert \mathbf{x}(t) \rVert^2$有$r'(s) = 2\mathbf{x}(s) \cdot \mathbf{f}(\mathbf{x}(s)) < 0$，所以对于比$s$稍大的$t$有$r(t) < R^2$，矛盾。
3. $\mathbf{x} \cdot \mathbf{f} = x(-x + y^2) + y(-y - xy) = -x^2 - y^2 < 0$对于$(x, y) \ne \mathbf{0}$。第二部分给出了每个球的正不变性。第一部分结合$H = x^2 + y^2$可得$t \ge 0$的全局存在性。
:::

::: solution exr:exu-osgood-paper
1. 对于$a, b > 0$，由凹性和$\omega(0) = 0$得$\omega(a) \ge \frac{a}{a + b}\omega(a + b)$和$\omega(b) \ge \frac{b}{a + b}\omega(a + b)$，所以$\omega(a + b) \le \omega(a) + \omega(b)$。对于$a \ge b$，这给出$0 \le \omega(a) - \omega(b) \le \omega(a - b)$。于是$|f(y) - f(z)| \le \omega(||y| - |z||) \le \omega(|y - z|)$，因为$\omega$递增。
2. 设$F(y) = \int_0^y dr/\omega(r)$，其中$y \ge 0$。它有限、连续且严格递增，在$(0, \infty)$上满足$F(0) = 0$和$F' = 1/\omega$。设$y$为其在$[0, F(\infty))$上的反函数，并设对$t < 0$有$y = 0$。则$F(y(t)) = t$对$t > 0$给出$y' = \omega(y)$。在$t = 0$处，由中值定理有$y(t)/t = \omega(y(c))$，其中某个$c \in (0, t)$趋于$0 = \omega(0)$。所以$y$满足$y' = \omega(|y|)$、$y(0) = 0$，且对$t > 0$为正。
3. 有$\int_0^1 r^{-\alpha} \, dr = \infty$当且仅当$\alpha \ge 1$。对于$\alpha > 1$，该条件迫使$\mathbf{f}$在$\mathbf{x}$中为常数，正如"自我检测"所示。所以在幂函数中，只有$\alpha = 1$，即利普希茨条件，有用；对于$\alpha < 1$，第2部分给出两个解。
:::

::: solution exr:exu-lindelof-paper
设$\varphi_0 = y_0$，且$\varphi_{k+1}(t) = y_0 + \int_{t_0}^t f(s, \varphi_k(s)) \, ds$在$|t - t_0| \le h$上成立。若$\varphi_k$保持在矩形内，则$|\varphi_{k+1}(t) - y_0| \le M|t - t_0| \le Mh \le b$，所以$\varphi_{k+1}$也保持在矩形内。对于$k = 0$，有$|\varphi_1(t) - \varphi_0(t)| \le M|t - t_0|$。若该界对$k$成立，则
$$ |\varphi_{k+2}(t) - \varphi_{k+1}(t)| \le L \left| \int_{t_0}^t \frac{M L^k |s - t_0|^{k+1}}{(k + 1)!} \, ds \right| = \frac{M L^{k+1} |t - t_0|^{k+2}}{(k + 2)!} . $$
级数$\sum_k M L^k h^{k+1}/(k + 1)! = (M/L)(e^{Lh} - 1)$收敛。由M判别法可知，迭代序列在$[t_0 - h, t_0 + h]$上一致收敛到一个连续的$\varphi$。由于$|f(s, \varphi_k(s)) - f(s, \varphi(s))| \le L|\varphi_k(s) - \varphi(s)|$，积分也收敛，且$\varphi$在整个区间上满足积分方程。

在 N3 中，带权范数 $\lVert \cdot \rVert_K$与 $K > L$使得皮卡映射在整个区间上以常数 $L/K$成为压缩映射。阶乘则通过另一种方式实现相同功能：该映射的第 $k$次迭代具有利普希茨常数 $(Lh)^k/k!$，当 $k$足够大时，该常数小于 $1$。
:::
