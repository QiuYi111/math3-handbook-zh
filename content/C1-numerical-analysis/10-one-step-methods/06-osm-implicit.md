---
title: 隐式单步法
---

欧拉法取步长左端点的斜率。如果取右端点的斜率，得到的欧拉法中$y_{n + 1}$会同时出现在等号两边。于是每一步都要解一个方程。这会增加计算量，但对某些问题，它允许使用比任何显式方法都大得多的步长。

## 两种隐式方法

::: definition def:osm-implicit-euler (隐式欧拉法和梯形法)
**隐式欧拉法**的步长为
$$ y_{n + 1} = y_n + h f(t_{n + 1}, y_{n + 1}) , $$ {#eq:osm-implicit-euler}
而**梯形法**的步长为
$$ y_{n + 1} = y_n + \tfrac{1}{2} h \big( f(t_n, y_n) + f(t_{n + 1}, y_{n + 1}) \big) . $$ {#eq:osm-trapezoid}
两种方法中，$y_{n + 1}$都定义为该方程的解。
:::

::: lean def:osm-implicit-euler
:::

隐式欧拉法也叫后向欧拉法。梯形法把梯形公式用于$\int_{t_n}^{t_{n + 1}} f(t, y(t)) \, dt$；海恩法是显式方法，它用欧拉步代替右端的$y_{n + 1}$。两种方法都是龙格-库塔方法。隐式欧拉法有$s = 1$、$a_{11} = 1$、$b_1 = c_1 = 1$。梯形法有$c = (0, 1)$、$a_{21} = a_{22} = \frac{1}{2}$、$a_{11} = a_{12} = 0$和$b = (\frac{1}{2}, \frac{1}{2})$。

::: proposition prop:osm-implicit-solvable (隐式方程有一个解)
设$f$满足利普希茨条件@eq:osm-lipschitz，常数为$L$，并设$\theta \in \{ \frac{1}{2}, 1 \}$和$g \in \mathbb{R}^{n}$。若$\theta h L < 1$，则该方程
$$ z = y_n + h \theta f(t_{n + 1}, z) + g $$ {#eq:osm-stage-equation}
有唯一解$z \in \mathbb{R}^{n}$，且从任意初值出发，不动点迭代$z^{(k + 1)} = y_n + h \theta f(t_{n + 1}, z^{(k)}) + g$都收敛到它，并有$\lvert z^{(k)} - z \rvert \le (\theta h L)^{k} \lvert z^{(0)} - z \rvert$。
:::

::: proof
映射$G(z) = y_n + h \theta f(t_{n + 1}, z) + g$满足$\lvert G(z) - G(w) \rvert \le \theta h L \lvert z - w \rvert$。它是完备空间$\mathbb{R}^{n}$上的压缩映射，因此@prop:nle-contraction-rn给出唯一不动点及收敛速率。
:::

::: lean prop:osm-implicit-solvable
:::

当$\theta = 1$且$g = 0$时，这是隐式欧拉步；当$\theta = \frac{1}{2}$且$g = \frac{1}{2} h f(t_n, y_n)$时，这是梯形步。

::: theorem thm:osm-trapezoid-order (隐式方法的阶数) {lean="none: the proof needs Taylor's theorem with a remainder for the solution and the implicit equation of each step, and it is long"}
设$f$满足@eq:osm-lipschitz，且$hL \le \frac{1}{2}$。如果解的二阶导数有界，隐式欧拉法是1阶方法；如果解的三阶导数有界，梯形法是2阶方法。
:::

::: proof
设$w$是从$y(t_n)$出发走一步梯形法得到的结果，所以$\tau_{n + 1} = y(t_{n + 1}) - w$。梯形公式用于$\int_{t_n}^{t_{n + 1}} y'$时，对每个分量应用所得的误差给出
$$ y(t_{n + 1}) = y(t_n) + \tfrac{1}{2} h \big( f(t_n, y(t_n)) + f(t_{n + 1}, y(t_{n + 1})) \big) + \delta , \qquad \lvert \delta \rvert \le \tfrac{1}{12} h^{3} \max \lvert y''' \rvert . $$
减去关于$w$的方程，得$\tau_{n + 1} = \frac{1}{2} h \big( f(t_{n + 1}, y(t_{n + 1})) - f(t_{n + 1}, w) \big) + \delta$。所以$\lvert \tau_{n + 1} \rvert \le \frac{1}{2} h L \lvert \tau_{n + 1} \rvert + \lvert \delta \rvert$，再由$\frac{1}{2} h L \le \frac{1}{4}$可得$\lvert \tau_{n + 1} \rvert \le \frac{4}{3} \lvert \delta \rvert = O(h^{3})$。对隐式欧拉法，同样的论证改用右端矩形公式，其误差至多为$\frac{1}{2} h^{2} \max \lvert y'' \rvert$，可得$\lvert \tau_{n + 1} \rvert \le 2 \cdot \frac{1}{2} h^{2} \max \lvert y'' \rvert$。
:::

增量函数也满足利普希茨条件：对隐式欧拉法，$\Lambda = L / (1 - hL)$（@exr:osm-implicit-newton）。所以@thm:osm-convergence适用，全局误差为$O(h)$和$O(h^{2})$。在振荡器上，梯形法能精确保持能量，如@sec:osm-long-time所示。

## 固定点迭代或牛顿法

@prop:osm-implicit-solvable表明可以用不动点迭代求解方程。每次迭代只需计算一次$f$，误差缩小为原来的$\theta h L$倍。当$hL$较小时，这种方法有效，但这时显式方法也同样适用。当$hL$较大时，隐式方法才有优势，而此时不动点迭代会发散。

牛顿法（@def:nle-newton-system）不需要$hL < 1$。对$G(z) = z - y_n - h \theta f(t_{n + 1}, z) - g$，雅可比矩阵为$I - h \theta J$，在$(t_{n + 1}, z)$处为$J = \partial f / \partial y$，每次迭代求解
$$ (I - h \theta J) \, d = -G(z^{(k)}) , \qquad z^{(k + 1)} = z^{(k)} + d . $$ {#eq:osm-newton}
从$z^{(0)} = y_n$开始。由@thm:nle-newton-system可知，当迭代接近解时，其收敛为二次收敛，且一个足够小的步长可使$y_n$接近。若$f$关于$y$是仿射的，则一次迭代即可得到精确解。程序在修正量达到舍入水平时停止：

```go file=examples/C1/ode/ode.go region=newton
fz := f(t+h, z)
r := make([]float64, n) // the residual r = z - y - h theta f(t + h, z) - g
for i := range r {
    r[i] = -(z[i] - y[i] - h*theta*fz[i] - g[i])
}
J := jac(t+h, z)
M := make([][]float64, n) // M = I - h theta J
for i := range M {
    M[i] = make([]float64, n)
    for j := range M[i] {
        M[i][j] = -h * theta * J[i][j]
    }
    M[i][i]++
}
d := solve(M, r)
for i := range z {
    z[i] += d[i]
}
```

```go file=examples/C1/ode/ode.go region=implicit-euler
zero := make([]float64, len(y))
z, _ := newton(f, jac, t, y, zero, h, 1) // z = y + h f(t + h, z)
return z
```

```go file=examples/C1/ode/ode.go region=trapezoid
g := f(t, y)
for i := range g {
    g[i] *= h / 2 // the known half of the step
}
z, _ := newton(f, jac, t, y, g, h, 0.5) // z = y + h/2 f(t, y) + h/2 f(t + h, z)
return z
```

每次迭代需要求雅可比矩阵并解一个线性方程组；对满矩阵，按第7章，需要$O(n^{3})$次浮点运算。因此，程序会在多次迭代和多个步骤中沿用$J$及其LU分解；第12章将讨论这一点。

## 第一个刚性问题

考虑
$$ y' = -50 \, (y - \cos t) , \qquad y(0) = 0 . $$ {#eq:osm-stiff-example}
解会迅速靠近一条接近$\cos t$的曲线，这个过程大约需要时间$1/50$。之后解变化缓慢，所以在区间的大部分地方，步长取$0.1$或更大就足够准确。这里$L = 50$。对显式欧拉法，若两个解在$t_n$处相差$d_n$，走一步后相差$(1 - 50h) \, d_n$。若$h > 0.04$，则$\lvert 1 - 50h \rvert > 1$，于是每一步中每个小误差都会被放大这个倍数。

@fig:osm-implicit（a）展示了这一点。当$h = 0.03$时，放大倍数为$-0.5$：显式解先冲过头，再振荡，随后跟随$\cos t$。当$h = 0.042$时，放大倍数为$-1.1$：数值$0, 2.1, -0.21, 2.33, \dots$围绕$\cos t$振荡，振幅越来越大，$\lvert y_n \rvert$在$t = 1.47$附近超过10。对隐式欧拉法，放大倍数为$1/(1 + 50h)$，对所有$h > 0$都小于1。图（b）展示取$h = 0.1$和$h = 0.3$时的隐式解。第一步分别得到$y_1 = 5 \cos(0.1)/6 = 0.829$和$y_1 = 15 \cos(0.3)/16 = 0.896$，之后两条曲线都跟随$\cos t$。

::: figure fig:osm-implicit {fig=c1-osm-implicit width=0.95}
方程$y' = -50 (y - \cos t)$、$y(0) = 0$的解画在$\cos t$（灰色）上。（a）欧拉法取$h = 0.03$（强调色）时，解振荡后稳定下来；取$h = 0.042$（黑色）时，解振荡且振幅不断增大。（b）隐式欧拉法取$h = 0.1$和$h = 0.3$：两者都跟随解，且$h$越小，误差越小。
:::

固定点迭代在同一个问题上会失败。对于$h = 0.1$，我们有$hL = 5$。对于$h = 0.01$、$hL = 0.5$，它收敛，但显式欧拉法使用此步长也是稳定的。

像这样的问题，其中显式方法的稳定性要求步长远小于精度，被称为刚性问题。大的利普希茨常数来自解的快速衰减，而不是解的快速变化。第12章对此作出精确说明，并展示哪些方法对所有步长都保持稳定。

::: check chk:osm-implicit
1. 用$h = 0.5$对$y' = -y$、$y(0) = 1$各做一步隐式欧拉法，再做一步梯形法。与$e^{-0.5}$比较。
2. 对于$y' = -1000 y$的隐式欧拉步，哪些$h$能使不动点迭代收敛？
3. 为何牛顿法对$y' = A y$式的隐式欧拉步在一次迭代中收敛？
:::
