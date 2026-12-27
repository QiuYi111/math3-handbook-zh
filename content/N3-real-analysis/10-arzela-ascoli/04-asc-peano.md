---
title: 皮亚诺存在定理
---

皮卡-林德洛夫定理（@thm:cmap-picard-local）在 $f$ 满足关于 $y$ 的利普希茨条件时，解决了 $y' = f(t, y)$。在没有该条件的情况下，当 $f$ 连续时，解仍然存在。但解的唯一性可能失效，因此无法通过压缩映射找到解。

我们研究一个实数方程。设$\alpha, r > 0$，且设$f$在矩形区域内连续。
$$ R = [a, a + \alpha] \times [y_0 - r, y_0 + r] . $$ {#eq:asc-rectangle}
设$M > 0$是一个带有$|f| \le M$在$R$上的数，设$h = \min(\alpha, r/M)$和$J = [a, a + h]$，如@thm:cmap-picard-local所示。

## 欧拉多边形

对 $m \ge 1$，设 $\tau = h/m$ 和 $t_i = a + i\tau$，其中 $i = 0, \dots, m$。由 @def:euler-method 定义的欧拉多边形 $\varphi_m$ 具有下列函数值
$$ y_{i+1} = y_i + \tau f(t_i, y_i) \qquad (i = 0, \dots, m - 1) $$ {#eq:asc-euler-step}
在节点$t_i$处，且在节点之间为线性。

::: lemma lem:asc-euler-polygons (欧拉多边形保持在矩形内)
每个多边形$\varphi_m$定义在$J$上，满足$|\varphi_m(t) - y_0| \le M(t - a) \le r$，且斜率至多为$M$：
$$ |\varphi_m(t) - \varphi_m(t')| \le M |t - t'| \qquad (t, t' \in J) . $$ {#eq:asc-euler-lipschitz}
设 $g_m(s) = f(t_i, y_i)$，其中 $t_i \le s < t_{i+1}$，并设 $g_m(t_m) = f(t_{m-1}, y_{m-1})$。则
$$ \varphi_m(t) = y_0 + \int_a^t g_m(s) \, ds \qquad (t \in J) . $$ {#eq:asc-euler-integral}
:::

::: proof
我们对$i$用归纳法证明$|y_i - y_0| \le M(t_i - a)$。当$i = 0$时成立。若它对$i < m$成立，则 $|y_i - y_0| \le Mh \le r$ 成立，因此 $(t_i, y_i) \in R$，且 $|f(t_i, y_i)| \le M$。再由@eq:asc-euler-step得$|y_{i+1} - y_0| \le M(t_i - a) + M\tau = M(t_{i+1} - a)$。所以每一段的斜率$f(t_i, y_i)$的绝对值至多为$M$，由此得到@eq:asc-euler-lipschitz以及界$|\varphi_m(t) - y_0| \le M(t - a)$。函数$g_m$在每一段上都是$\varphi_m$的斜率，由此得到@eq:asc-euler-integral。
:::

@fig:asc-euler-polygons展示了一个方程的四个欧拉多边形。

::: figure fig:asc-euler-polygons {fig=n3-asc-euler-polygons width=0.62}
兰兰和本在$[0, 3]$上构造了$y' = t - y^2$、$y(0) = 1$的欧拉多边形，分别有$m = 2, 4, 8$步和$16$步，解以黑色表示。这些多边形终止于$1.375$、$1.559$、$1.639$和$1.636$，而解终止于$1.633$。它们的斜率均不超过$\tfrac54$，因此构成一个等连续族。
:::

## 定理

::: theorem thm:asc-peano (皮亚诺存在定理)
设 $f$ 在矩形 $R$（@eq:asc-rectangle）上连续，且 $|f| \le M$ 在 $R$ 上成立。则问题 $y' = f(t, y)$、$y(a) = y_0$ 在 $J = [a, a + h]$ 上有解 $y \colon J \to [y_0 - r, y_0 + r]$，其中 $h = \min(\alpha, r/M)$。欧拉多边形 $\varphi_m$ 的某个子列一致收敛到这样一个解，收敛在 $J$ 上成立。
:::

::: proof
由@lem:asc-euler-polygons，这些多边形满足$|\varphi_m| \le |y_0| + r$，且斜率不超过$M$。所以它们构成 $C(J)$ 中的一个有界等连续集（@prop:asc-lipschitz-family）。由@thm:asc-arzela-ascoli，某个子列 $\varphi_{m_k}$ 在 $J$ 上一致收敛到函数 $\varphi \in C(J)$。其取值落在 $[y_0 - r, y_0 + r]$ 中，因为每个 $\varphi_m$ 的取值都在其中。

下面证明$g_{m_k}(s) \to f(s, \varphi(s))$在$J$上一致成立。函数$f$在紧集$R$上一致连续（@thm:mcont-heine-cantor）。任取$\varepsilon > 0$，取$\eta > 0$，使得当$|s - s'| < \eta$且$|y - y'| < \eta$时，有$|f(s, y) - f(s', y')| < \varepsilon$。设$s \in J$，令$t_i$为$\varphi_m$满足$g_m(s) = f(t_i, y_i)$的节点。则$|s - t_i| \le h/m$，再由@eq:asc-euler-lipschitz
$$ |y_i - \varphi(s)| \le |\varphi_m(t_i) - \varphi_m(s)| + |\varphi_m(s) - \varphi(s)| \le \frac{Mh}{m} + \lVert \varphi_m - \varphi \rVert_\infty . $$
取 $m = m_k$，当$k$充分大时，两个界都小于$\eta$，且对所有$s$同时成立。于是对所有$s \in J$，有$|g_{m_k}(s) - f(s, \varphi(s))| < \varepsilon$。

固定 $t \in J$，令 $k \to \infty$ ∈ @eq:asc-euler-integral，且 $m = m_k$。左端趋于 $\varphi(t)$。在右端，这些积分与 $\int_a^t f(s, \varphi(s)) \, ds$ 的差至多为 $h \sup_{s \in J} |g_{m_k}(s) - f(s, \varphi(s))|$，而它趋于 $0$。因此
$$ \varphi(t) = y_0 + \int_a^t f(s, \varphi(s)) \, ds \qquad (t \in J) . $$
被积函数连续，所以由@lem:ode-integral-equation，$\varphi$是该问题的解。
:::

当解唯一时，不需要取子列。

::: corollary cor:asc-euler-convergence (欧拉法收敛)
若@thm:asc-peano中的问题在$J$上恰有一个解$y$，且其取值在$[y_0 - r, y_0 + r]$中，则整个序列$\varphi_m$在$J$上一致收敛到$y$。
:::

::: proof
若不然，则存在$\varepsilon > 0$和指标$m_1 < m_2 < \cdots$，使得对所有$k$都有$\lVert \varphi_{m_k} - y \rVert_\infty \ge \varepsilon$。将@thm:asc-peano的证明用于多边形$\varphi_{m_k}$，可得到再取一个子列，它一致收敛到一个取值在$[y_0 - r, y_0 + r]$中的解。这个解就是$y$，与$m_k$的取法矛盾。
:::

与@prop:euler-method-error不同，这个推论不需要利普希茨条件。它也没有给出收敛速率。

## 多个解

::: example ex:asc-sqrt-solutions (方程 y′ = √|y|)
函数$f(t, y) = \sqrt{|y|}$在$\mathbb{R}^2$上连续，所以对每个初值都可以用@thm:asc-peano。它在$y = 0$附近不满足利普希茨条件，因为$\sqrt{y}/y = 1/\sqrt{y}$无界。对$c_1 \le 0 \le c_2$，下述函数
$$ y(t) = \begin{cases} -\tfrac14 (t - c_1)^2 , & t \le c_1 , \\ 0 , & c_1 \le t \le c_2 , \\ \tfrac14 (t - c_2)^2 , & t \ge c_2 \end{cases} $$ {#eq:asc-sqrt-solutions}
求解 $y' = \sqrt{|y|}$ 时使用 $y(0) = 0$。在 $t \ge c_2$ 上有 $y' = \tfrac12 (t - c_2) = \sqrt{y}$。在 $t \le c_1$ 上有 $y' = -\tfrac12 (t - c_1) = \sqrt{-y}$。在连接点处，两段的函数值均为 $0$，导数值也为 $0$。因此该问题有无穷多解，如 @ex:ode-non-unique 所示。@exr:asc-sqrt-solutions 表明没有其他解。
:::

@fig:asc-peano-solutions展示了这些解，以及从接近$0$的初值出发的欧拉多边形。由$y(0) = 0$，每个欧拉多边形都是$0$，所以多边形收敛到解$y = 0$。由$y(0) = 10^{-k}$，解是唯一的，而多边形在延迟之后才上升。

::: figure fig:asc-peano-solutions {fig=n3-asc-peano-solutions width=1}
问题$y' = \sqrt{|y|}$、$y(0) = 0$。（a）@eq:asc-sqrt-solutions的解，其中$c_1 \in \{ 0, -1, -2 \}$、$c_2 \in \{ 0, 1, 2 \}$，并且$c_1 = -1$、$c_2 = 2$对应的解用彩色表示。（b）步长为$\tfrac1{16}$的欧拉多边形：从$y(0) = 10^{-k}$出发、取$k = 2, 4, 8, 16$的那些，以及从$y(0) = 0$出发、把$t^2/4$画成虚线的那条。由$0$出发，多边形一直留在轴上。由$10^{-k}$出发，它经过几步后上升。
:::

## 一个程序

证明提示了一个算法。

::: algorithm alg:asc-euler-polygon (步长不断减半的欧拉多边形)
1. 给定$f$，区间$[a, b]$（其中$b - a \le r/M$），值$y_0$，界$r$和$M$，初始步数$m_0$，以及层数
2. 对$l = 0, 1, 2, \dots$，重复到层数为止
3. | 令 $m = 2^l m_0$，用 @eq:asc-euler-step 计算欧拉多边形 $\varphi_m$，其中 $\tau = (b - a)/m$
4. | 若某个值$y_i$满足$|y_i - y_0| > r$，或某个斜率超过$M$，则报错停止
5. | 若$l > 0$，把$\lVert \varphi_m - \varphi_{m/2} \rVert_\infty$作为两个多边形在节点处的最大差来计算
6. 返回终值、最大斜率和距离
:::

两个多边形之差在两者的节点之间都是线性的，所以第5步只需要节点。欧拉步是@eq:asc-euler-step中的循环，程序中把步骤$\tau$称为`h`。

```go file=examples/N3/peano/peano.go region=step
for i := 0; i < m; i++ {
    p.T[i+1] = a + float64(i+1)*h
    p.Y[i+1] = p.Y[i] + h*f(p.T[i], p.Y[i])
}
```

每一层检查矩形和斜率，并测量它与上一层多边形之间的差距。

```go file=examples/N3/peano/peano.go region=refine
p := Euler(f, a, b, y0, m)
for _, y := range p.Y {
    if math.Abs(y-y0) > r {
        return rep, ErrBox
    }
}
slope := p.MaxSlope()
if slope > bound {
    return rep, ErrSlope
}
gap := 0.0
if l > 0 {
    gap = Dist(p, prev)
}
```

对于$y' = \sqrt{|y|}$在$[0, 2]$上从$y(0) = 10^{-4}$出发：步数取$10$时多边形终止于$0.649$，取$160$时终止于$0.991$，取$20480$时终止于$1.0199$。解$(\tfrac{t}{2} + 10^{-2})^2$终止于$1.0201$。收敛很慢，因为斜率$\sqrt{|y|}$在$y = 0$附近变化很快。@exr:asc-euler-compute要求进行更多这样的计算。

::: pitfall
@thm:asc-peano对某些无限维巴拿赫空间中的方程不成立。在$c_0$中，令$f(x)_n = \sqrt{|x_n|} + \frac{1}{n + 1}$。由于$|\sqrt{|u|} - \sqrt{|v|}| \le \sqrt{|u - v|}$，映射$c_0 \to c_0$是连续的。假设$x \colon [0, h] \to c_0$是$x' = f(x)$满足$x(0) = 0$的解。每个坐标都满足$x_n' = \sqrt{|x_n|} + \frac{1}{n + 1} > 0$，因此$x_n(t) > 0$对所有$t > 0$成立。于是$(2\sqrt{x_n})' = x_n'/\sqrt{x_n} \ge 1$，从而对每个$n$有$x_n(t) \ge t^2/4$。这与$x(t) \in c_0$矛盾。@thm:asc-peano的证明失效，是因为$c_0$中的有界集不一定相对紧。
:::

::: check chk:asc-peano
1. 对于$y' = 1 + y^2$、$y(0) = 0$所示的矩形，已知$\alpha = r = 1$，求$M$和$h$。
2. 计算$y' = \sqrt{|y|}$、$y(0) = 1$在$[0, 2]$上的欧拉多边形，共$m = 2$步。
3. 为什么$y(0) = 0$中的欧拉多边形无法找到$t^2/4$这个$y' = \sqrt{|y|}$的解？
:::
