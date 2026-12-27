---
title: 单步方法
---

欧拉法（@def:euler-method）沿当前点的斜率走：$y_{n + 1} = y_n + h f(t_n, y_n)$。海恩法（@alg:heun-method）先做一步欧拉法，再用两个斜率的平均值走一步。两种方法都只根据$t_n$、$y_n$和$h$计算$y_{n + 1}$。这是本章所有方法的共同形式。

## 一般形式

::: definition def:osm-one-step (单步方法)
设 $h > 0$ 和 $t_n = t_0 + nh$。@eq:osm-ivp 的**单步方法**由 $y_0$ 计算 $y_1, y_2, \dots$：
$$ y_{n + 1} = y_n + h \, \Phi(t_n, y_n; h) , $$ {#eq:osm-one-step}
有一个增量函数$\Phi : [t_0, T] \times \mathbb{R}^{n} \times (0, h_0] \to \mathbb{R}^{n}$，由$f$构成。值$y_n$是$y(t_n)$的近似值。
:::

::: lean def:osm-one-step
:::

欧拉法 $\Phi(t, y; h) = f(t, y)$。海恩法
$$ \Phi(t, y; h) = \tfrac{1}{2} \big( f(t, y) + f(t + h, y + h f(t, y)) \big) . $$
该程序用任意这样的方法逐步计算。它把$t_n$直接算成$t_0 + nh$，而不是逐项累加，这样$t$中的舍入误差就不会不断累积。

```go file=examples/C1/ode/ode.go region=solve
t := t0 + float64(k)*h // t_k = t_0 + k h, not a running sum
ys = append(ys, step(f, t, ys[k], h))
```

```go file=examples/C1/ode/ode.go region=euler
return axpy(y, h, f(t, y)) // y_{n+1} = y_n + h f(t_n, y_n)
```

## 局部误差与全局误差

一个方法的误差由两部分组成，正如N1对欧拉法所看到的那样。每一步都会产生新的误差，因为该步并不完全遵循真实解。同时，每一步都会携带先前的误差，因为它从$y_n$开始，而不是从$y(t_n)$开始。第一部分误差通过将真实解代入该方法来衡量。

::: definition def:osm-local-error (局部截断误差)
设$y$为@eq:osm-ivp的解。方法@eq:osm-one-step在第$n + 1$步的**局部截断误差**是
$$ \tau_{n + 1} = y(t_{n + 1}) - y(t_n) - h \, \Phi(t_n, y(t_n); h) . $$ {#eq:osm-local-error}
**全局误差**在第$n$步为$e_n = y(t_n) - y_n$。
:::

::: lean def:osm-local-error
:::

在标量情况下，泰勒定理给出$\tau_{n + 1} = \frac{1}{2} h^{2} y''(\xi)$，如@prop:euler-method-error的证明所示。对于系统，每个分量都成立，对应自己的点$\xi$，因此在最大范数下有$\lvert \tau_{n + 1} \rvert \le \frac{1}{2} h^{2} \max \lvert y'' \rvert$。

@fig:osm-local-global展示了欧拉法在$y' = y$上用四步$h = 0.25$时，两部分误差如何合并。经过每个点$(t_n, y_n)$都有一条方程的解，即$y_n e^{t - t_n}$。从$y_n$走出的一步因局部误差$y_n (e^{h} - 1 - h)$偏离了这条解，经过新点的解又把这个偏差带到$t = 1$，途中偏差还会放大$e^{1 - t_{n + 1}}$倍。四个传递的偏差分别是$0.072$、$0.070$、$0.068$和$0.066$，它们相加就是全局误差$e - 1.25^{4} = 0.277$。

::: figure fig:osm-local-global {fig=c1-osm-local-global width=0.8}
用欧拉法求解$y' = y$，$y(0) = 1$，步长$h = 0.25$。从每个欧拉点出发，都画一条从该点出发的方程的解（灰色）。在$t_{n + 1}$处，欧拉点在解的下方，相差局部误差；灰色曲线把这个偏差带到$t = 1$。全局误差$e - y_4 = 0.277$是四个传递偏差的总和。
:::

::: definition def:osm-consistent (相容方法)
若对所有$t$和$y$都有$\Phi(t, y; 0) = f(t, y)$，则方法@eq:osm-one-step是@eq:osm-ivp的**相容方法**。其中$\Phi(t, y; 0)$是$\Phi(t, y; h)$当$h \to 0$时的极限。
:::

::: lean def:osm-consistent
:::

::: definition def:osm-order (方法的阶数)
如果对每个有足够多阶连续导数的$f$，都存在$C$和$h_0 > 0$使得下式成立，那么方法@eq:osm-one-step具有阶$p \ge 1$：
$$ \lvert \tau_{n + 1} \rvert \le C h^{p + 1} \quad \text{for all } 0 < h \le h_0 \text{ and all } n \text{ with } t_{n + 1} \le T . $$ {#eq:osm-order}
:::

::: lean def:osm-order
:::

最大的这样的$p$是**方法的阶数**。局部误差的幂次为$p + 1$，比阶数多一。原因在于大约$(T - t_0)/h$个局部误差相加构成全局误差，全局误差的大小为$h^{p}$。欧拉法的阶数为1，海恩法的阶数为2。

::: proposition prop:osm-consistent-order-one (相容性与一阶) {lean="none: the proof needs Taylor's theorem with a remainder for the solution and limits that are uniform in n, and it is long"}
设@eq:osm-ivp的解$y$在$[t_0, T]$上有有界的二阶导数，且对所有$t$、$z$和$h$都有$\lvert \Phi(t, z; h) - \Phi(t, z; 0) \rvert \le M h$。如果该方法相容，那么它的阶至少为 1。反过来，如果对每个初值的每个解，当$h \to 0$时都有$\tau_{n + 1} / h \to 0$，且关于$n$一致成立，那么该方法相容。
:::

::: proof
对每个分量用泰勒定理，得$y(t + h) = y(t) + h f(t, y(t)) + r$，其中$\lvert r \rvert \le \frac{1}{2} K h^{2}$，$K$是$\lvert y'' \rvert$的上界。所以
$$ \tau_{n + 1} = h \big( f(t_n, y(t_n)) - \Phi(t_n, y(t_n); 0) \big) + h \big( \Phi(t_n, y(t_n); 0) - \Phi(t_n, y(t_n); h) \big) + r . $$
如果该方法相容，第一项为零，于是$\lvert \tau_{n + 1} \rvert \le (M + \frac{1}{2} K) h^{2}$。反过来，后两项除以$h$趋于 0。若$\tau_{n + 1} / h \to 0$成立，第一项除以$h$也趋于 0。任取$(t, z)$，取满足$y(t) = z$的解，从$t$出发。那么$n = 0$处的第一项是$h (f(t, z) - \Phi(t, z; 0))$，所以$f(t, z) = \Phi(t, z; 0)$。
:::

## 收敛

全局误差满足一个递推关系。用@eq:osm-local-error减去@eq:osm-one-step：
$$ e_{n + 1} = e_n + h \big( \Phi(t_n, y(t_n); h) - \Phi(t_n, y_n; h) \big) + \tau_{n + 1} . $$ {#eq:osm-error-recursion}
若$\Phi$关于$y$满足利普希茨条件，常数为$\Lambda$，则$\lvert e_{n + 1} \rvert \le (1 + h \Lambda) \lvert e_n \rvert + \lvert \tau_{n + 1} \rvert$。下面的引理给出这个不等式的解。

::: lemma lem:osm-discrete-gronwall (离散格罗沃尔引理)
设$a_0, a_1, \dots$为数$\ge 0$，且设$h, \Lambda > 0$与$\delta \ge 0$满足$a_{n + 1} \le (1 + h \Lambda) a_n + \delta$，对所有$n$成立。则
$$ a_n \le e^{n h \Lambda} a_0 + \frac{\delta}{h \Lambda} \big( e^{n h \Lambda} - 1 \big) . $$ {#eq:osm-gronwall}
:::

::: proof
由$n$进行归纳，$a_n \le (1 + h \Lambda)^{n} a_0 + \delta \sum_{j = 0}^{n - 1} (1 + h \Lambda)^{j}$。几何级数为$((1 + h \Lambda)^{n} - 1) / (h \Lambda)$，且$1 + h \Lambda \le e^{h \Lambda}$。
:::

::: lean lem:osm-discrete-gronwall
:::

这是**离散格罗滕沃尔引理**，是格罗滕沃尔不等式（@thm:gronwall）对序列的对应形式。因子$e^{n h \Lambda} = e^{\Lambda (t_n - t_0)}$与@eq:osm-growth中的相同。

::: theorem thm:osm-convergence (单步方法的收敛性)
设方法@eq:osm-one-step具有阶$p$，且对$0 < h \le h_0$有$\lvert \tau_{n + 1} \rvert \le C h^{p + 1}$。设$\Phi$关于$y$满足利普希茨条件：对所有$t \in [t_0, T]$、$y, z \in \mathbb{R}^{n}$和$0 < h \le h_0$都有$\lvert \Phi(t, y; h) - \Phi(t, z; h) \rvert \le \Lambda \lvert y - z \rvert$。则对$t_n \le T$
$$ \lvert y(t_n) - y_n \rvert \le e^{\Lambda (t_n - t_0)} \lvert y(t_0) - y_0 \rvert + \frac{C h^{p}}{\Lambda} \big( e^{\Lambda (t_n - t_0)} - 1 \big) . $$ {#eq:osm-convergence}
:::

::: proof
对@eq:osm-error-recursion两边取范数，并用利普希茨条件，得$\lvert e_{n + 1} \rvert \le (1 + h \Lambda) \lvert e_n \rvert + C h^{p + 1}$。由@lem:osm-discrete-gronwall取$\delta = C h^{p + 1}$，结合$\delta / (h \Lambda) = C h^{p} / \Lambda$和$n h = t_n - t_0$得@eq:osm-convergence。
:::

::: lean thm:osm-convergence
:::

如果对每个有足够多阶连续导数的$f$，当$h \to 0$且$y_0 \to y(t_0)$时都有$\max_{t_n \le T} \lvert y(t_n) - y_n \rvert \to 0$，则该方法称为**收敛方法**。由@thm:osm-convergence可知，增量函数满足利普希茨条件的相容方法一定收敛；阶为$p$的方法，其全局误差为$O(h^{p})$。对欧拉法，$\Phi = f$，所以$\Lambda = L$；取$C = \frac{1}{2} K$时，定理就给出N1中的界@eq:ode-euler-bound。海恩法的$\Phi$满足利普希茨条件，常数为$\Lambda = L (1 + \frac{1}{2} h L)$（@exr:osm-heun-tableau）。

这个界往往大得多。对于$y' = y \cos t$、$y(0) = 1$，解为$e^{\sin t}$，@fig:osm-gronwall把界与欧拉法的真实误差作了比较。这里$L = 1$，$\lvert y'' \rvert \le e$。误差始终小于$0.05$，在$t = 10$时为$0.01$；而界按$e^{t}$增长，达到$300$。这个界假设每个差值按$e^{L t}$增长。但在本题中，解之间的差值时增时减，因为$\cos t$会变号。

::: figure fig:osm-gronwall {fig=c1-osm-gronwall width=0.8}
欧拉法取$h = 0.01$，求解$y' = y \cos t$，$y(0) = 1$。真实误差$\lvert y(t_n) - y_n \rvert$（强调色）和由@thm:osm-convergence得到的界$(K h / 2L)(e^{L t_n} - 1)$，其中$K = e$，$L = 1$（黑色）；图为对数坐标。误差始终小于$0.05$，界在$t = 10$时达到$300$。
:::

如果问题的解彼此靠近，例如$y' = -50 y$，那么因子$e^{L t}$就严重高估了误差，第12章给出了更好的界。

## 舍入误差

在浮点运算中，每一步都会加入一个舍入误差，约为$u$乘以$\lvert y_n \rvert$的几倍。这些误差像局部截断误差一样被带下去。因此界@eq:osm-convergence仍成立，只需把$C h^{p + 1}$换成$C h^{p + 1} + c u$；此时$T$处的误差大小约为
$$ \frac{e^{\Lambda (T - t_0)} - 1}{\Lambda} \Big( C h^{p} + \frac{c u}{h} \Big) . $$ {#eq:osm-rounding}
第一项随$h$减小，第二项增大。它们的和在$h = (c u / (p C))^{1/(p + 1)}$附近最小。对于高阶方法，在双精度下这个步长很小：光滑问题上的经典龙格-库塔法，步长约为$10^{-3}$，此时误差已接近$10^{-14}$。因此，在双精度下舍入误差影响很小，除非步长因其他原因而极小。

@fig:osm-rounding证实了这一点。在双精度下，经典龙格-库塔法对$y' = y \cos t$的误差以斜率4下降到$10^{-14}$附近（$h = 10^{-3}$），之后保持在$5 \cdot 10^{-14}$以下，直到$h = 10^{-6}$。一百万个步的舍入误差部分相互抵消，总和远小于$10^{6} u = 10^{-10}$。在单精度下，取$u = 6 \cdot 10^{-8}$时，误差在接近$10^{-7}$处不再下降（$h \approx 10^{-2}$），并在$h = 10^{-6}$处增长到约$10^{-3}$。那里每一步把一个大小约为$10^{-6}$的增量加到大小为1的数上，这个增量只保留了自身一位有效数字左右。

::: figure fig:osm-rounding {fig=c1-osm-rounding width=0.8}
$y' = y \cos t$$y(0) = 1$的经典龙格-库塔法在$t = 1$处的误差，以步长$h$从$10^{-1}$到$10^{-6}$的变化，双精度（警示色）和单精度（黑色）的对比。双精度误差以斜率4下降到约$10^{-14}$并保持不变。单精度误差在$h = 10^{-2}$附近最小，约为$5 \cdot 10^{-8}$，步长更小时则增大。
:::

::: pitfall pit:osm-tiny-steps
较小的步长并不总是带来更小的误差。在@eq:osm-rounding中两个项相交的步长之下，增加步数只会引入更多舍入误差并增加计算成本。在单精度下，或使用低阶方法且时间区间较长时，这个步长并不小。高阶方法能以更少的步数达到相同精度，因而舍入误差也更少。
:::

::: check chk:osm-one-step
1. 证明中点法$y_{n + 1} = y_n + h f(t_n + \frac{1}{2} h, y_n + \frac{1}{2} h f(t_n, y_n))$是一致的。
2. 一个3阶方法在$T$处的误差为$10^{-4}$，取$h = 0.1$。用$h = 0.05$估计该误差。
3. 这些数满足$a_n \ge 0$、$a_{n + 1} \le 1.01 a_n + 10^{-6}$和$a_0 = 0$。给出$a_{100}$的上界。
:::
