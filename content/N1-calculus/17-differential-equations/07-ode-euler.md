---
title: 欧拉法
---

对于没有解公式方程，我们仍可计算其解。方向场展示了方法：从起点出发，沿场线段走一小步，然后在新点处继续沿场线段前进，如此反复。

::: definition def:euler-method (欧拉法)
设$f : D \to \mathbb{R}$，$(x_0, y_0) \in D$且$h > 0$。取步长$h$，**欧拉法**计算点$x_k = x_0 + kh$，以及值
$$ y_{k+1} = y_k + h\, f(x_k, y_k), \qquad k = 0, 1, 2, \dots , $$ {#eq:ode-euler-step}
只要$(x_k, y_k) \in D$成立。值$y_k$是$y(x_k)$的近似，过点$(x_k, y_k)$的折线就是欧拉折线。
:::

::: algorithm alg:euler-method (欧拉法)
1. 输入：函数$f$，起点$(x_0, y_0)$，步长$h > 0$以及步数$n$
2. 对$k = 0, 1, \dots, n - 1$：令$x_k = x_0 + kh$，$y_{k+1} = y_k + h f(x_k, y_k)$
3. 返回$y_0, y_1, \dots, y_n$
:::

本章的Go程序正是如此。

```go file=examples/N1/euler/euler.go region=euler
for k := 0; k < n; k++ {
    x := x0 + float64(k)*h
    ys[k+1] = ys[k] + h*f(x, ys[k])
}
```

对$y' = y$、$y(0) = 1$，一步得到$y_{k+1} = (1 + h) y_k$，所以$y_k = (1 + h)^k$。取$h = 1/n$时，在$x = 1$处的值为$y_n = (1 + 1/n)^n$，由@def:euler-number可知它趋于$e$。这是@ex:ode-interest的利息，每年计算$n$次复利。@fig:ode-euler-method给出三组步长的欧拉折线。

::: figure fig:ode-euler-method {fig=n1-euler-method width=0.8}
欧拉多边形用于$y' = y$、$y(0) = 1$在$[0, 2]$上的步骤$h = 0.5$、$0.25$和$0.1$，以及解$e^x$（彩色显示）。在$x = 2$处，它们给出$1.5^4 = 5.06$、$1.25^8 = 5.96$和$1.1^{20} = 6.73$，与$e^2 = 7.39$相对。每个多边形始终位于$e^x$之下，因为$1 + h < e^h$，所以$(1 + h)^k < e^{kh}$。
:::

## 欧拉法的误差

$x_k$处的误差有两个来源。每一步中，方法沿直线前进，而解是弯曲的，这是局部误差。从第二步起，方法使用$(x_k, y_k)$处的斜率，而不是$(x_k, y(x_k))$处的斜率，于是先前步骤的误差被带入后续步骤。利普希茨条件控制第二个来源。

::: proposition prop:euler-method-error (欧拉法的误差)
设$f$在$[x_0, x_0 + T] \times \mathbb{R}$上关于$y$满足利普希茨条件，常数为$L > 0$。设$y$是@eq:ode-ivp在$[x_0, x_0 + T]$上的解，且在这里二次可微，有$|y''| \le K$。设$h > 0$且$nh \le T$。则欧拉值满足：对$k = 0, 1, \dots, n$，
$$ |y(x_k) - y_k| \le \frac{Kh}{2L} \left( e^{L(x_k - x_0)} - 1 \right) . $$ {#eq:ode-euler-bound}
:::

::: proof
根据泰勒定理带拉格朗日余项（@thm:taylor-lagrange），对每个$k < n$，存在$\xi_k$介于$x_k$与$x_{k+1}$之间，使得
$$ y(x_{k+1}) = y(x_k) + h\, y'(x_k) + \tfrac12 h^2 y''(\xi_k) = y(x_k) + h f(x_k, y(x_k)) + \tau_k, \qquad |\tau_k| \le \tfrac12 K h^2 . $$
减去@eq:ode-euler-step，令$e_k = y(x_k) - y_k$。则$e_{k+1} = e_k + h\big( f(x_k, y(x_k)) - f(x_k, y_k) \big) + \tau_k$，由利普希茨条件得
$$ |e_{k+1}| \le (1 + hL)\, |e_k| + \tfrac12 K h^2 . $$
因为$e_0 = 0$，对$k$归纳可得
$$ |e_k| \le \tfrac12 K h^2 \sum_{j=0}^{k-1} (1 + hL)^j = \tfrac12 K h^2\, \frac{(1 + hL)^k - 1}{hL} = \frac{Kh}{2L} \big( (1 + hL)^k - 1 \big) . $$
最后$1 + hL \le e^{hL}$，所以$(1 + hL)^k \le e^{Lkh} = e^{L(x_k - x_0)}$。
:::

::: lean prop:euler-method-error
:::

所以在固定点$x$处，误差至多是常数乘以$h$：步长减半，误差界也减半。具有这一性质的方法称为 1 阶。对$y' = y$在$[0, 1]$上，有$L = 1$和$|y''| = e^x \le e$，所以$x = 1$处的误差界为$\tfrac12 e (e - 1)\, h = 2.34\, h$。真实误差约为$\tfrac12 e\, h = 1.36\, h$。

## 兰兰方法

欧拉法只使用每一步左端的斜率。海恩法先做一步欧拉法来估计右端，再用两端斜率的平均值来走这一步。这就是第 13 章中用于@eq:ode-integral-equation里积分的梯形法则。

::: algorithm alg:heun-method (兰兰方法)
1. 输入：函数$f$，起点$(x_0, y_0)$，步长$h > 0$以及步数$n$
2. 对$k = 0, 1, \dots, n - 1$：
3. $\quad$令$s_1 = f(x_k, y_k)$，$s_2 = f(x_k + h, y_k + h s_1)$
4. $\quad$令$y_{k+1} = y_k + \tfrac12 h (s_1 + s_2)$
5. 返回$y_0, y_1, \dots, y_n$
:::

```go file=examples/N1/euler/euler.go region=heun
for k := 0; k < n; k++ {
    x := x0 + float64(k)*h
    s1 := f(x, ys[k])             // the slope at the left end
    s2 := f(x+h, ys[k]+h*s1)      // the slope at the Euler guess for the right end
    ys[k+1] = ys[k] + h*(s1+s2)/2 // step with the mean slope
}
```

如果$f$足够光滑，海恩法在固定$x$处的误差至多是常数乘以$h^2$。该证明仿照@prop:euler-method-error的证明，局部误差大小为$h^3$。示例中的测试对$y' = y$、$y(0) = 1$比较两种方法，并打印$h = 1/n$时$x = 1$处的误差。这次运行是在装有 Go 1.26 的 Linux 服务器上进行的：

| $n$ | $h$ | 欧拉法误差 | 比值 | 海恩法误差 | 比值 |
| --- | --- | --- | --- | --- | --- |
| 10 | 0.1 | $1.2454 \times 10^{-1}$ | | $4.2010 \times 10^{-3}$ | |
| 20 | 0.05 | $6.4984 \times 10^{-2}$ | 1.916 | $1.0908 \times 10^{-3}$ | 3.851 |
| 40 | 0.025 | $3.3218 \times 10^{-2}$ | 1.956 | $2.7788 \times 10^{-4}$ | 3.925 |
| 640 | 0.0015625 | $2.1206 \times 10^{-3}$ | 1.997 | $1.1048 \times 10^{-6}$ | 3.995 |
| 1280 | 0.00078125 | $1.0611 \times 10^{-3}$ | 1.999 | $2.7636 \times 10^{-7}$ | 3.998 |

表中略去了$n = 80, 160, 320$的行。比值是步长$2h$的误差除以步长$h$的误差。它趋于 2（欧拉法）和 4（海恩法）。在$n = 1280$处，程序打印欧拉法的$n \cdot \text{error} = 1.3582$，对照$e/2 = 1.3591$；海恩法的$n^2 \cdot \text{error} = 0.4528$，对照$e/6 = 0.4530$。@fig:ode-euler-error用对数坐标画出同样的误差，它们位于斜率为 1 和 2 的直线上。

::: figure fig:ode-euler-error {fig=n1-euler-error width=0.8}
$x = 1$处$y' = y$、$y(0) = 1$的误差随步长$h$的变化（对数坐标）：欧拉法（实心点）和海恩法（空心点，彩色），$h = 0.1 \cdot 2^{-j}$，$j = 0, \dots, 7$。虚线斜率为 1 和 2。多获得一位正确数字，欧拉法需要 10 倍的步数，海恩法约需 3.2 倍。
:::

逻辑斯谛方程$y' = y(1 - y)$、$y(0) = 0.1$给出同样的图形。真值为$y(4) = 0.858486$。取$h = 0.1$时，同一程序打印欧拉法的误差$1.96 \times 10^{-3}$和海恩法的误差$3.46 \times 10^{-4}$；取$h = 0.01$时，误差为$1.84 \times 10^{-4}$和$3.49 \times 10^{-6}$。

每一步还把约$10^{-16}$的舍入误差加入`float64`。对$y' = y$，即使$n = 10^9$步，$x = 1$处的误差为$1.359 \times 10^{-9}$，等于$\tfrac12 e h$（四位数字），所以这里舍入还不重要。

::: pitfall pit:ode-euler-unstable (一小步并不足够小。)
对$y' = -20y$、$y(0) = 1$，解$e^{-20x}$衰减很快。欧拉法给出$y_k = (1 - 20h)^k$。取$h = 0.125$，得$(-1.5)^k$，它振荡并增长：当$x = 1$时$y_{8} = 25.6$，而解为$2 \times 10^{-9}$。只有$h < 0.1$时数值才衰减。误差界@eq:ode-euler-bound仍然成立，但$L = 20$时其因子$e^{20}$使它失去作用。这类方程称为刚性方程，需要其他方法（@exr:ode-euler-stability）。
:::

::: check chk:ode-euler
1. 取$h = 0.5$，对$y' = x + y$、$y(0) = 1$做两步欧拉法，并与$x = 1$处的解$y = 2e^x - x - 1$比较。
2. 证明：对$y' = y$做一步海恩法得到$y_1 = 1 + h + h^2/2$，并与$e^h$比较。
3. 要让欧拉法多获得一位正确数字，$h$必须缩小多少倍？海恩法呢？
:::
