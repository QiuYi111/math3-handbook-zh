---
title: 渐近稳定性与吸引域
---

在@ex:lyap-find-quadratic中，$V(\mathbf{x}(t)) = V(\boldsymbol{\xi}) e^{-2t}$趋向于$0$。又由于$V \ge \lVert \mathbf{x} \rVert^2$，每个解都趋向于$\mathbf{0}$。解会返回，是因为$\dot V = -2V$除在平衡点外处处为负。本节证明负的$\dot V$能推出渐近稳定，并用$V$的等值集找出一个被吸引的区域。

## 严格李雅普诺夫函数

在$\mathbf{p}$处关于$\dot V(\mathbf{x}) < 0$的Lyapunov函数$V \colon U \to \mathbb{R}$，对每一个满足$\mathbf{x} \ne \mathbf{p}$的$\mathbf{x} \in U$都成立，称为**严格Lyapunov函数**。在@ex:lyap-pendulum中的单摆的能量并非严格，无论是否有摩擦，因为$\dot E = 0$在$x_2 = 0$处成立。

::: theorem thm:lyap-asymptotic (李雅普诺夫关于渐近稳定的定理)
设$\mathbf{f}$在开集$W \subseteq \mathbb{R}^n$上属于类$C^1$，且$\mathbf{p} \in W$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的平衡点。若$\mathbf{f}$在$\mathbf{p}$处具有严格李雅普诺夫函数，则$\mathbf{p}$是渐近稳定的平衡点。
:::

::: proof
计划：$V$在每个接近$\mathbf{p}$的解附近递减；如果其极限为正，那么解将停留在$\dot V$远离$0$的地方，且$V$会低于$0$。

由@thm:lyap-stability可知，$\mathbf{p}$是稳定的。选取$\varepsilon > 0$使$\overline{B}_\varepsilon \subseteq U$成立。对这个$\varepsilon$，按@def:lyap-stable取$\delta$。我们证明$\eta = \delta$在@def:lyap-asymptotic中成立（即定义中的条件成立）。设$\boldsymbol{\xi} \in B_\delta$。则$\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$存在，且对所有$t \ge 0$都位于$B_\varepsilon$内。由@eq:lyap-chain，函数$v(t) = V(\mathbf{x}(t))$单调不增，且$v \ge 0$。所以当$t \to \infty$时，$v(t)$趋于极限$L \ge 0$，且对所有$t \ge 0$都有$v(t) \ge L$。

第一步：$L = 0$。假设$L > 0$。由于$V$连续且$V(\mathbf{p}) = 0$，存在$\rho \in (0, \varepsilon)$，使$V < L$在$B_\rho$上成立。由$v(t) \ge L$，解永不进入$B_\rho$。所以它始终留在紧集$K = \{ \mathbf{x} : \rho \le \lVert \mathbf{x} - \mathbf{p} \rVert \le \varepsilon \}$中。连续函数$\dot V$在$K$上为负，因此它在该处有最大值$-\mu < 0$。于是$v(t) = v(0) + \int_0^t \dot V(\mathbf{x}(s)) \, ds \le v(0) - \mu t$，当$t$足够大时它为负。这与$v \ge 0$矛盾。

第二步：$\mathbf{x}(t) \to \mathbf{p}$。假设不成立。则存在$\rho \in (0, \varepsilon)$和时间$t_k \to \infty$，满足$\mathbf{x}(t_k) \in K$，其中$K$如第一步所述。函数$V$在$K$上的最小值$m$为正，所以对所有$k$都有$v(t_k) \ge m$。这与$v(t) \to 0$矛盾。
:::

证明只需要$\dot V < 0$在$B_\varepsilon$去掉$\mathbf{p}$后成立，并且只对留在紧集内的解成立。我们将把这一形式再用于次水平集。

::: example ex:lyap-cubic-pair (线性化是旋转)
取$x_1' = -x_2 - x_1^3$，$x_2' = x_1 - x_2^3$。在$\mathbf{0}$处的线性化是旋转$x_1' = -x_2$，$x_2' = x_1$，是一个中心。取$V = x_1^2 + x_2^2$，则
$$ \dot V = 2 x_1 (-x_2 - x_1^3) + 2 x_2 (x_1 - x_2^3) = -2 (x_1^4 + x_2^4) , $$
它在除$\mathbf{0}$外的各处均为负。所以$V$是$\mathbb{R}^2$上的严格李雅普诺夫函数，$\mathbf{0}$是渐近稳定的。衰减很慢：由$x_1^4 + x_2^4 \ge \frac12 V^2$得$\dot V \le -V^2$，所以$V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) / (1 + V(\boldsymbol{\xi}) t)$。由$x_1^4 + x_2^4 \le V^2$得$\dot V \ge -2V^2$，以及同类下界。所以$V$像$1/t$那样衰减，而不呈指数衰减。第10.7节表明，符号$+x_1^3$和$+x_2^3$使原点不稳定（@ex:lyap-cubic-unstable）。
:::

## 吸引域

所有被渐近稳定平衡点吸引的点的集合，是应用中的研究对象。

::: definition def:lyap-basin (吸引域)
设$\mathbf{p}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的一个渐近稳定的平衡点。$\mathbf{p}$的**吸引域**是点集$\mathcal{A}(\mathbf{p})$，其中点$\boldsymbol{\xi} \in W$的解$\varphi_t(\boldsymbol{\xi})$对所有$t \ge 0$存在，并且当$t \to \infty$趋于无穷时趋近于$\mathbf{p}$。
:::

::: lean def:lyap-basin
:::

由@def:lyap-asymptotic可知，吸引域包含球$B_\eta$。它是不变集（@def:exu-invariant），因为同一轨道上两点在时间平移后的未来相同。由流的连续性，它也是开集（@exr:lyap-basin-open）。当$\mathcal{A}(\mathbf{p}) = W$时，称$\mathbf{p}$是全局渐近稳定的。在@ex:lyap-cubic-pair中，原点是全局渐近稳定的，因为$V$在整个$\mathbb{R}^2$上严格成立，且每个圆盘$V \le c$都是紧集。下面的命题把这个论证推广到一般情形。

::: proposition prop:lyap-sublevel (次水平集位于吸引域内)
设$\mathbf{p}$为$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的平衡点，设$V \colon U \to \mathbb{R}$为$\mathbf{p}$处的李雅普诺夫函数，且设$c > 0$。假设集合
$$ \Omega_c = \{ \mathbf{x} \in U : V(\mathbf{x}) \le c \} $$ {#eq:lyap-sublevel}
是紧致的。于是 $\Omega_c$ 是正向不变的，且每个从 $\Omega_c$ 出发的解都对所有 $t \ge 0$ 存在。如果对每个满足 $\mathbf{x} \ne \mathbf{p}$ 的 $\mathbf{x} \in \Omega_c$ 都有 $\dot V(\mathbf{x}) < 0$，那么 $\mathbf{p}$ 是渐近稳定的，并且 $\Omega_c \subseteq \mathcal{A}(\mathbf{p})$。
:::

::: proof
设$\boldsymbol{\xi} \in \Omega_c$，$\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$。假设解离开$\Omega_c$，令$t_1 \ge 0$为满足$\mathbf{x}([0, s]) \subseteq \Omega_c$的$s$的上确界。由$\Omega_c$是闭集可知$\mathbf{x}(t_1) \in \Omega_c$。由$U$是开集，存在区间$[t_1, t_1 + h)$，使$\mathbf{x}(t) \in U$对$t$成立。在$[0, t_1 + h)$上解位于$U$内，所以$V(\mathbf{x}(t))$在那里不增，且$V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) \le c$。因此$\mathbf{x}(t) \in \Omega_c$在$[0, t_1 + h)$上成立，这与$t_1$的选择矛盾。所以只要解存在就有$\mathbf{x}(t) \in \Omega_c$。由@thm:exu-blowup可知它对所有$t \ge 0$都存在。

现在设$\dot V < 0$在$\Omega_c$去掉$\mathbf{p}$后成立。集合$U' = \{ \mathbf{x} \in U : V(\mathbf{x}) < c \}$是开集且包含$\mathbf{p}$，并且$V$限制在$U'$上时是严格李雅普诺夫函数。所以由@thm:lyap-asymptotic可知$\mathbf{p}$是渐近稳定的。对于$\boldsymbol{\xi} \in \Omega_c$，@thm:lyap-asymptotic证明的两步在把$\overline{B}_\varepsilon$换成$\Omega_c$后仍成立，因为解始终留在紧集$\Omega_c$中。第一步中集合$K$现在是$\Omega_c$去掉$B_\rho$，它是紧集，且不包含$\mathbf{p}$。所以$\mathbf{x}(t) \to \mathbf{p}$。
:::

证明用到了$\Omega_c$的紧致性。对$\mathbb{R}^2$上的$V = x_1^2 / (1 + x_1^2) + x_2^2$，当$c \ge 1$时集合$V \le c$无界，此时命题对它没有结论。

::: example ex:lyap-basin (已知边界的吸引域)
考虑该系统
$$ x_1' = -x_1 + x_1^2 x_2 , \qquad x_2' = -x_2 . $$ {#eq:lyap-basin-system}
由$V = x_1^2 + x_2^2$得$\dot V = -2 x_1^2 + 2 x_1^3 x_2 - 2 x_2^2$。在极坐标下，这表示为$\dot V = 2 r^2 (r^2 \cos^3 s \sin s - 1)$。$\cos^3 s \sin s$的最大值是$3\sqrt3/16$，在$s = \pi/6$处取得。因此，$\dot V < 0$在圆盘$0 < r^2 < c^* = 16 / (3\sqrt3) \approx 3.079$上成立。每个满足$c < c^*$的闭圆盘$V \le c$都是紧集，所以由@prop:lyap-sublevel可知，开圆盘$V < c^*$包含在吸引域内。在其边界上，$\dot V = 0$出现在角度$\pi/6$和$7\pi/6$处。

这里，吸引域是精确已知的。第二个方程给出$x_2 = \xi_2 e^{-t}$。若$\xi_1 = 0$，则对所有$t$有$x_1 = 0$。若$\xi_1 \ne 0$，则$u = 1/x_1$满足线性方程$u' = u - \xi_2 e^{-t}$，解为$u(t) = C e^t + \frac12 \xi_2 e^{-t}$，其中$C = 1/\xi_1 - \frac12 \xi_2$。若$1 - \frac12 \xi_1 \xi_2 > 0$，则$u$在$t \ge 0$和$|u| \to \infty$上没有零点，因此$x_1 \to 0$。若$1 - \frac12 \xi_1 \xi_2 \le 0$，则$x_1$不趋于$0$，并且除非$\xi_1 \xi_2 = 2$（@exr:lyap-basin-exact），它会在有限时间内发散。所以$\mathcal{A}(\mathbf{0}) = \{ x_1 x_2 < 2 \}$，而吸引域的边界是双曲线$x_1 x_2 = 2$，它由两条轨道组成。
:::

@fig:lyap-basin显示盘只是吸引域的一小部分。另一个$V$给出另一个肯定被吸引的区域，这类区域的并集也仍在吸引域中。

::: figure fig:lyap-basin {fig=n4-lyap-basin width=0.8}
原点的吸引域$x_1 x_2 < 2$为方程@eq:lyap-basin-system的解（阴影部分），由双曲线$x_1 x_2 = 2$的两条分支围成，这两条分支是轨道。盘$V < c^*$（醒目色）是来自@prop:lyap-sublevel的估计；$\dot V$在边界上的两个标记点处为零。吸引域内的轨道趋于$\mathbf{0}$，外部的轨道则离开画面。
:::

## 用程序绘制吸引域

当吸引域未知时，可以用程序估计它。

::: algorithm alg:lyap-basin (吸引域的网格估计)
1. 输入：向量场$\mathbf{f}$，平衡点$\mathbf{p}$，矩形内的一组网格点，最终时刻$T$，步长$h$，以及两个半径$r < R$
2. 对于网格上的每一个点$\boldsymbol{\xi}$，设定$\mathbf{x} = \boldsymbol{\xi}$和$t = 0$
3. $\quad$当$t \le T$时：
4. $\quad\quad$若$\lVert \mathbf{x} - \mathbf{p} \rVert < r$，将$\boldsymbol{\xi}$标记为被吸引，并转到下一个点
5. $\quad\quad$若$\lVert \mathbf{x} - \mathbf{p} \rVert \ge R$或$\mathbf{x}$不是数，将$\boldsymbol{\xi}$标记为未被吸引，并转到下一个点
6. $\quad\quad$用@alg:foe-rk4的一步（步长为$h$）更新$\mathbf{x}$，并用$t + h$更新$t$
7. $\quad$将$\boldsymbol{\xi}$标记为未被吸引
:::

半径$r$应足够小，使球$B_r$位于已知会被吸引的区域中，例如@prop:lyap-sublevel中的集合$\Omega_c$。那么，被标记为“被吸引”的点确实会被吸引，误差不超过步长带来的误差。被标记为“未被吸引”的点可能只是收敛较慢，因此吸引域的估计偏小。本卷的 Go 程序包`lyapunov`以`Basin`提供了该方法。第 3 步到第 6 步的循环如下。

```go file=examples/N4/lyapunov/lyapunov.go region=lyap-basin
for t := 0.0; t <= T; t += h {
    d := math.Hypot(x[0]-eq[0], x[1]-eq[1])
    switch {
    case d < r:
        return true
    case !(d < R): // also true for NaN
        return false
    }
    x = rk.RK4(f, t, x, h)
}
return false
```

该程序包的测试在正方形$[-4, 4]^2$上对@eq:lyap-basin-system运行该方法，网格有$41 \times 41$个点，参数为$T = 40$、$h = 0.01$、$r = 10^{-3}$和$R = 100$。每个满足$|x_1 x_2 - 2| \ge 0.1$的网格点都落在双曲线的右侧。被标记为“被吸引”的网格点占比为$0.6847$。正方形中属于吸引域部分的精确面积占比为$1 - (28 - 12 \ln 2)/64 \approx 0.6925$，差异来自靠近双曲线的网格点。

::: check chk:lyap-asymptotic
1. $V = x_1^2 + x_2^2$在$x_1' = -x_1$、$x_2' = -x_2 + x_1 x_2$上，对整个$\mathbb{R}^2$而言，是$\mathbf{0}$处的严格李雅普诺夫函数吗？它在哪个圆盘上是严格的？
2. $x' = -x + x^3$ 的平衡点 $0$ 是渐近稳定的。求其吸引域。
3. 为什么渐近稳定的平衡点的吸引域永远不会包含另一个平衡点？
:::
