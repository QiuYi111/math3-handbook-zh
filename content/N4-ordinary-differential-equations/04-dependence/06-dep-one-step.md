---
title: 单步法的误差
---

数值方法用一个规则替代方程，该规则从网格的一个点移动到下一个点。每一步都会产生一个小误差，称为局部误差。方程会将这个误差传递到区间末端，误差可能在此过程中增长或减小。格罗滕瓦尔德不等式的离散形式对末端的全局误差给出了上界。本节证明该上界，并用程序验证它。

## 单步法

设 $\mathbf{f}$ 在 $[t_0, T] \times \mathbb{R}^n$ 上连续，设 $N$ 为步数，并设 $h = (T - t_0)/N$，$t_k = t_0 + kh$。欧拉法、休恩法和经典的 @alg:foe-rk4 阶龙格-库塔法都具有下面的形式，
$$ \mathbf{y}_{k+1} = \mathbf{y}_k + h \, \boldsymbol{\Phi}(t_k, \mathbf{y}_k, h) , \qquad k = 0, 1, \dots, N - 1 , $$ {#eq:dep-one-step}
有一个函数$\boldsymbol{\Phi}$，该方法从$\mathbf{f}$的值计算得出。对于欧拉法$\boldsymbol{\Phi}(t, \mathbf{y}, h) = \mathbf{f}(t, \mathbf{y})$。对于海恩法
$$ \boldsymbol{\Phi}(t, \mathbf{y}, h) = \tfrac12 \big( \mathbf{f}(t, \mathbf{y}) + \mathbf{f}\big(t + h, \mathbf{y} + h \mathbf{f}(t, \mathbf{y})\big) \big) . $$
对于具有四个斜率的古典龙格-库塔方法$\boldsymbol{\Phi} = \tfrac16(\mathbf{s}_1 + 2\mathbf{s}_2 + 2\mathbf{s}_3 + \mathbf{s}_4)$，@alg:foe-rk4。新值仅依赖于前一个值，这就是为什么这类方法被称为单步法。

::: definition def:dep-increment (增量函数)
一个函数$\boldsymbol{\Phi}$如@eq:dep-one-step所示，是该方法的增量函数。它若满足常数为$\Lambda$的利普希茨条件，则
$$ \lVert \boldsymbol{\Phi}(t, \mathbf{u}, h) - \boldsymbol{\Phi}(t, \mathbf{v}, h) \rVert \le \Lambda \lVert \mathbf{u} - \mathbf{v} \rVert $$
对所有$t \in [t_0, T]$，所有$\mathbf{u}, \mathbf{v} \in \mathbb{R}^n$和所有$h \in (0, h_0]$。
:::

::: lean def:dep-increment
:::

当$\mathbf{f}$满足常数为$L$的利普希茨条件时，三种方法的增量函数也满足该条件。对于欧拉法$\Lambda = L$。对于海恩法，三角不等式给出
$$ \lVert \boldsymbol{\Phi}(t, \mathbf{u}, h) - \boldsymbol{\Phi}(t, \mathbf{v}, h) \rVert \le \tfrac12 L \lVert \mathbf{u} - \mathbf{v} \rVert + \tfrac12 L \big( \lVert \mathbf{u} - \mathbf{v} \rVert + hL \lVert \mathbf{u} - \mathbf{v} \rVert \big) , $$
于是 $\Lambda = L(1 + \tfrac12 hL)$。对龙格-库塔法的四个斜率作同样的计数，得到 $\Lambda = L\big(1 + \tfrac12 hL + \tfrac16 h^2L^2 + \tfrac1{24} h^3L^3\big)$（@exr:dep-rk4-lipschitz）。当 $hL \le 1$ 时，两者都小于 $2L$。

## 局部误差与阶数

设 $\mathbf{x}$ 是区间 $[t_0, T]$ 上的精确解。局部误差衡量的是：从精确解上出发，该方法的单步计算有多接近精确解。

::: definition def:dep-order (局部误差与阶数) {lean="none: this library has only the bound of the local error along one solution, not the condition for all fields of class `C^p`"}
在时间$t$处，步长为$h$的方法的局部误差是
$$ \boldsymbol{\tau}(t, h) = \mathbf{x}(t + h) - \mathbf{x}(t) - h \, \boldsymbol{\Phi}\big(t, \mathbf{x}(t), h\big) . $$ {#eq:dep-local-error}
该方法的阶数为$p$，若对每一类$\mathbf{f}$中的$C^p$，存在常数$C$和$h_0 > 0$，使得$\lVert \boldsymbol{\tau}(t, h) \rVert \le C h^{p+1}$对所有$t \in [t_0, T - h]$和$h \in (0, h_0]$成立。
:::

指数是 $p + 1$ 而不是 $p$。方法走 $N = (T - t_0)/h$ 步，$N$ 个大小为 $h^{p+1}$ 的局部误差累加起来，大小为 $h^p$。下面的定理把这一计数精确化。

阶数来自泰勒定理。对于欧拉法，
$$ \boldsymbol{\tau}(t, h) = \mathbf{x}(t + h) - \mathbf{x}(t) - h \mathbf{x}'(t) , $$
每个坐标的 $1$ 次泰勒多项式给出 $\lVert \boldsymbol{\tau}(t, h) \rVert_\infty \le \tfrac12 h^2 \max \lVert \mathbf{x}'' \rVert_\infty$。因此欧拉法具有 $1$ 阶。对于休恩法，我们需要解的二阶导数。当 $\mathbf{f}$ 属于 $C^2$ 类时，链式法则给出
$$ \mathbf{x}'' = \partial_t \mathbf{f}(t, \mathbf{x}) + D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}) \, \mathbf{f}(t, \mathbf{x}) , $$
于是 $\mathbf{x}(t + h) = \mathbf{x} + h \mathbf{f} + \tfrac12 h^2 (\partial_t \mathbf{f} + D_{\mathbf{x}} \mathbf{f} \, \mathbf{f}) + O(h^3)$，其中各项都在 $(t, \mathbf{x}(t))$ 处取值。休恩法的第二个斜率是
$$ \mathbf{f}\big(t + h, \mathbf{x} + h\mathbf{f}\big) = \mathbf{f} + h \, \partial_t \mathbf{f} + h \, D_{\mathbf{x}} \mathbf{f} \, \mathbf{f} + O(h^2) , $$
于是 $h \boldsymbol{\Phi} = h \mathbf{f} + \tfrac12 h^2 (\partial_t \mathbf{f} + D_{\mathbf{x}} \mathbf{f} \, \mathbf{f}) + O(h^3)$。@eq:dep-local-error 中直到 $h^2$ 的各阶项相互抵消，所以休恩法具有 $2$ 阶。

对于 $4$ 阶，展开式包含更多的项。具有 $s$ 个斜率的方法
$$ \mathbf{s}_i = \mathbf{f}\Big( t + c_i h, \; \mathbf{y} + h \sum_{j < i} a_{ij} \mathbf{s}_j \Big) , \qquad \boldsymbol{\Phi} = \sum_{i = 1}^{s} b_i \mathbf{s}_i $$
由数 $a_{ij}$、$b_i$ 和 $c_i$ 描述，其中 $c_i = \sum_j a_{ij}$。巴彻找到了列出这些数在每个阶数下的条件的方法，每棵有根树对应一个条件。对于 $4$ 阶，共有八棵树和八个条件【@hairer1993，第II.2节】。

::: proposition prop:dep-rk4-order (经典方法的阶数为 4)
具有 $c_i = \sum_j a_{ij}$ 的方法，在满足以下条件时具有 $4$ 阶：
$$ \begin{aligned} & \textstyle\sum_i b_i = 1 , && \textstyle\sum_i b_i c_i = \frac12 , && \textstyle\sum_i b_i c_i^2 = \frac13 , && \textstyle\sum_{i,j} b_i a_{ij} c_j = \frac16 , \\ & \textstyle\sum_i b_i c_i^3 = \frac14 , && \textstyle\sum_{i,j} b_i c_i a_{ij} c_j = \frac18 , && \textstyle\sum_{i,j} b_i a_{ij} c_j^2 = \frac1{12} , && \textstyle\sum_{i,j,k} b_i a_{ij} a_{jk} c_k = \frac1{24} . \end{aligned} $$
经典龙格-库塔方法满足这些条件，因此它的阶数为 $4$。
:::

::: proof
八个条件给出 $4$ 阶，这是巴彻在【@hairer1993，第II.2节】中的定理，这里不给出证明。对于经典方法，$b = (\tfrac16, \tfrac13, \tfrac13, \tfrac16)$，$c = (0, \tfrac12, \tfrac12, 1)$，唯一的非零 $a_{ij}$ 是 $a_{21} = a_{32} = \tfrac12$ 和 $a_{43} = 1$。于是 $\sum b_i c_i = \tfrac16 + \tfrac16 + \tfrac16 = \tfrac12$，$\sum b_i a_{ij} c_j = b_3 a_{32} c_2 + b_4 a_{43} c_3 = \tfrac16$，最后一个和只剩一项 $b_4 a_{43} a_{32} c_2 = \tfrac1{24}$。其余五个和的验证方式相同。
:::

前四个条件是 $3$ 阶的条件，前两个是 $2$ 阶的条件。对于标量方程 $y' = \lambda y$，该方法给出 $y_{k+1} = R(h\lambda) y_k$，其中 $R(z) = 1 + z + \tfrac12 z^2 + \tfrac16 z^3 + \tfrac1{24} z^4$ 是 $e^z$ 的 $4$ 次泰勒多项式。这与阶数相符，但并不能证明它，因为线性方程看不出所有条件。

## 离散的格朗沃尔不等式

方法每一步的误差满足一个不等式。它是 @cor:dep-gronwall-affine 中假设的离散形式。

::: proposition prop:dep-discrete-gronwall (数列的格朗沃尔不等式)
设 $e_0, e_1, \dots$ 是数，对所有 $k$ 满足 $e_{k+1} \le (1 + a) e_k + b$，其中 $a > 0$，$b \ge 0$。则
$$ e_k \le e^{ka} e_0 + \frac{b}{a} \big( e^{ka} - 1 \big) \qquad \text{when } e_0 \ge 0 . $$ {#eq:dep-discrete-gronwall}
:::

::: proof
由$k$进行归纳法，
$$ e_k \le (1 + a)^k e_0 + b \big( 1 + (1 + a) + \dots + (1 + a)^{k-1} \big) = (1 + a)^k e_0 + \frac{b}{a} \big( (1 + a)^k - 1 \big) . $$
事实上，从$k$到$k + 1$的步骤将这个界乘以$1 + a$并加上$b$，从而得到$k + 1$的界。由于$1 + a \le e^a$、$(1 + a)^k \le e^{ka}$以及右边随$(1 + a)^k$的增长而增长。
:::

::: lean prop:dep-discrete-gronwall
:::

## 全局误差

::: theorem thm:dep-global-error (单步法的全局误差)
设方法@eq:dep-one-step的增量函数具有利普希茨常数$\Lambda$，沿解$\mathbf{x}$的局部误差为$\lVert \boldsymbol{\tau}(t, h) \rVert \le C h^{p+1}$。则对$h \le h_0$及所有$k \le N$
$$ \lVert \mathbf{y}_k - \mathbf{x}(t_k) \rVert \le e^{\Lambda(t_k - t_0)} \lVert \mathbf{y}_0 - \mathbf{x}(t_0) \rVert + \frac{C h^p}{\Lambda} \big( e^{\Lambda (t_k - t_0)} - 1 \big) . $$ {#eq:dep-global-error}
:::

::: proof
设 $e_k = \lVert \mathbf{y}_k - \mathbf{x}(t_k) \rVert$。由 @eq:dep-local-error得 $\mathbf{x}(t_{k+1}) = \mathbf{x}(t_k) + h \boldsymbol{\Phi}(t_k, \mathbf{x}(t_k), h) + \boldsymbol{\tau}(t_k, h)$。将此式从 @eq:dep-one-step中减去：
$$ \mathbf{y}_{k+1} - \mathbf{x}(t_{k+1}) = \mathbf{y}_k - \mathbf{x}(t_k) + h \big( \boldsymbol{\Phi}(t_k, \mathbf{y}_k, h) - \boldsymbol{\Phi}(t_k, \mathbf{x}(t_k), h) \big) - \boldsymbol{\tau}(t_k, h) . $$
所以 $e_{k+1} \le (1 + h\Lambda) e_k + C h^{p+1}$。在 @prop:dep-discrete-gronwall 中取 $a = h\Lambda$ 和 $b = Ch^{p+1}$，得到 @eq:dep-global-error，因为 $b/a = Ch^p/\Lambda$，且 $ka = \Lambda(t_k - t_0)$。
:::

::: lean thm:dep-global-error
:::

若起始精确，阶数为$p$的数值方法在固定区间上的全局误差至多为常数乘以$h^p$。将步长减半，误差约除以$2^p$。该常数包含因子$e^{\Lambda (T - t_0)}$，如@thm:dep-continuous所示，在较长区间上该常数可能非常大。

全局利普希茨条件对大多数方程来说太强，但 @lem:dep-near 的证明可以去掉它。取围绕 $\mathbf{x}$ 的图像、半径为 $r$ 的一个紧致管状邻域，并在 $\boldsymbol{\Phi}$ 于其上取常数 $\Lambda$。只要点 $\mathbf{y}_k$ 留在管状邻域内，证明就给出 @eq:dep-global-error；而当 $h$ 足够小时，这个上界小于 $r$，所以由归纳法，所有点都留在管状邻域内。

@fig:dep-local-global 展示了欧拉法用于 $y' = y$ 时的证明，步长取大到足以看清误差。经过每个点 $(t_k, y_k)$ 都有一条精确解。下一步的局部误差就是这条精确解与 $y_{k+1}$ 之间的差距。方程的流把每个差距沿精确解传递到终点，并将它乘以 $e^{T - t_{k+1}}$。在终点，这些传递过来的差距并排排列，加起来就是全局误差。Hairer、Nørsett 和 Wanner 把这张图称为“温德米尔夫人的扇子”[@hairer1993]。

::: figure fig:dep-local-global {fig=n4-dep-local-global width=0.55}
对$y' = y$、$y(0) = 1$在$[0, 2]$上用$h = 0.5$和欧拉法，得到$y_k = 1.5^k$（点状）。虚线曲线是经过点$(t_k, y_k)$的精确解。每一段短的彩色线段是一步的局部误差。微分方程把这个误差带到$t = 2$，在那里它成为两条相邻虚线曲线之间的差距。四个差距相加，得到全局误差$e^2 - 1.5^4 \approx 2.33$。
:::

## 测量阶数

程序可以在没有精确解的情况下测量阶数。设$\mathbf{y}^{(n)}$为在$T$处经过$n$步后的值。若误差由$\mathbf{C} h^p$给出，其中常向量为$\mathbf{C}$，则$\mathbf{y}^{(n)} - \mathbf{y}^{(2n)} \approx \mathbf{C} h^p (1 - 2^{-p})$且$\mathbf{y}^{(2n)} - \mathbf{y}^{(4n)} \approx \mathbf{C} (h/2)^p (1 - 2^{-p})$。两个差值的比值约为$2^p$。

::: algorithm alg:dep-order (测量阶数)
1. 输入：单步法，向量场$\mathbf{f}$，区间$[t_0, T]$，初值$\mathbf{y}_0$和一个数$n$
2. 对$m = n, 2n, 4n$：用$m$步运行该方法，保留终点值$\mathbf{y}^{(m)}$
3. 设$d_1 = \lVert \mathbf{y}^{(n)} - \mathbf{y}^{(2n)} \rVert_\infty$和$d_2 = \lVert \mathbf{y}^{(2n)} - \mathbf{y}^{(4n)} \rVert_\infty$
4. 返回$\log_2 (d_1 / d_2)$
:::

包`rk`中的函数`Order`实现这个算法。第2步使用了第1章的`Solve`。

```go file=examples/N4/rk/adaptive.go region=order
end := func(k int) []float64 {
    _, ys := Solve(m, f, t0, t1, y0, k)
    return ys[k]
}
y1, y2, y4 := end(n), end(2*n), end(4*n)
d1, d2 := 0.0, 0.0
for i := range y1 {
    d1 = math.Max(d1, math.Abs(y1[i]-y2[i]))
    d2 = math.Max(d2, math.Abs(y2[i]-y4[i]))
}
return math.Log2(d1 / d2)
```

对于弹簧$x' = v$、$v' = -x$，在$[0, 2]$上，初值$(x, v)(0) = (1, 0)$，程序给出这些数值。第四种方法是求解器（见@sec:dep-step-control）中阶数为$5$的方法。

| $n$ | 欧拉 | 霍恩 | 龙格-库塔 | 5阶 |
| --- | --- | --- | --- | --- |
| 10 | 1.134 | 2.039 | 4.038 | 5.058 |
| 20 | 1.078 | 2.024 | 4.024 | 5.043 |
| 40 | 1.041 | 2.013 | 4.013 | 5.025 |
| 80 | 1.021 | 2.007 | 4.007 | 5.019 |

随着$n$增大，测得的阶数趋向于$1$、$2$、$4$和$5$。当$n$较小时，误差的下一项（量级为$h^{p+1}$）仍然有影响。

@fig:dep-order按计算成本比较第1章的三种方法。一种方法的工作量是计算$\mathbf{f}$的次数：欧拉法每步一次，海恩法每步两次，龙格-库塔法每步四次。在对数坐标下，误差对工作量的图是一条斜率为$-p$的直线。对于$[0, 10]$上的单摆问题，用$1600$次求值的龙格-库塔法比用$6400$次求值的欧拉法更精确，精度高出$10^5$倍以上。只要解是光滑的，高阶方法每步成本更高，但达到给定精度所需的总成本更低。

::: figure fig:dep-order {fig=n4-dep-order width=0.8}
单摆$x' = v$、$v' = -\sin x$、$(x, v)(0) = (1, 0)$在时刻$t = 10$的误差，对向量场的求值次数作图，两个坐标轴都取对数。各次运行使用$n = 100, 200, \dots, 6400$步。欧拉法、海恩法和龙格-库塔法对应的直线斜率分别为$-1$、$-2$和$-4$。
:::

::: check chk:dep-one-step
1. 某方法的局部误差为$Ch^3$。它的阶数是多少？当$h$除以$10$时，全局误差如何变化？
2. 对于欧拉法应用于$y' = -2y$、$y(0) = 1$的情况，在区间$[0, 1]$上，可取$\Lambda = 2$，而$|y''| \le 4$给出$C = 2$。估计$t = 1$处全局误差的上界。
3. 为什么程序可以在不知道精确解的情况下测量方法的阶数？
:::
