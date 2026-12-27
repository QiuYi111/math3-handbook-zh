---
title: 圆上的热方程
---

N2对物体的温度$T$推导了热方程$\kappa T_t = k \Delta T$（@eq:sg-heat）。在半径为$1$的细环中，温度只依赖于角$\theta$和时间$t$，拉普拉斯算子变为对$\theta$的二阶导数。适当选取时间单位可使$k/\kappa = 1$。所以温度$u(\theta, t)$满足@eq:fser-heat，即$u_t = u_{\theta\theta}$，并且在$\theta$中以$2\pi$为周期。傅里叶正是从这个问题开始研究的［@fourier1822］。

## 分离变量法

傅里叶寻找形如$u = a(t) b(\theta)$的解。于是$a' b = a b''$，所以在两边都不为零处有$a'/a = b''/b$。左边只依赖于$t$，右边只依赖于$\theta$，因此两边都等于同一个常数$-\lambda$。方程$b'' = -\lambda b$的周期为$2\pi$的解，仅在$\lambda = n^2$且$n$为整数时存在，此时$b = e^{in\theta}$和$e^{-in\theta}$张成全部解。于是$a = e^{-n^2 t}$。这些数是第4.2节中$-\frac{d^2}{d\theta^2}$的特征值$n^2$。解的和仍是解，初值$u(\theta, 0) = f(\theta)$决定系数$\hat f(n)$。由此得到级数@eq:fwrk-heat-series。

下一个定理证明了这个猜测是一个解，而且是唯一的解。

::: theorem thm:fwrk-heat (圆上的热方程) {lean="none: Mathlib has no heat equation on the circle"}
设$f$在$\mathbb{T}$上连续，且$\sum_n |\hat f(n)| < \infty$。定义$u$为@eq:fwrk-heat-series（当$t > 0$时），并令$u(\theta, 0) = f(\theta)$。

1. 函数$u$在$\mathbb{T} \times (0, \infty)$上逐项求导可得任意阶偏导数，且$u_t = u_{\theta\theta}$在该区域成立。
2. 当$t \to 0$时，$u(\cdot, t) \to f$一致，且$u$在$\mathbb{T} \times [0, \infty)$上连续。
3. 若$f$为实值，则$\min f \le u \le \max f$。
4. 设$v$在$\mathbb{T} \times [0, \infty)$上连续，满足$v(\cdot, 0) = f$；设$v_t$、$v_\theta$、$v_{\theta\theta}$在$\mathbb{T} \times (0, \infty)$上连续，满足$v_t = v_{\theta\theta}$。则$v = u$。
:::

::: proof
第一部分：固定$t_0 > 0$和整数$j, l \ge 0$。在$t$中对项$\hat f(n) e^{-n^2 t} e^{in\theta}$求导$j$次，在$\theta$中求导$l$次，得到$\hat f(n) (-n^2)^j (in)^l e^{-n^2 t} e^{in\theta}$。由@eq:fser-coefficient-bound可知，其绝对值在$t \ge t_0$范围内不超过$\lVert f \rVert_1 |n|^{2j + l} e^{-n^2 t_0}$，这些上界之和为有限值。由M判别法（@thm:weierstrass-m-test）知，每一阶导数级数在$\mathbb{T} \times [t_0, \infty)$上一致收敛。逐个应用@thm:uniform-limit-derivative，可得$u$具有这些偏导数，其值由导数级数给出，且这些偏导数连续。每一项满足该方程，因为左右两边均给出因子$-n^2$，所以$u$也满足该方程。

第二部分：由@thm:fser-absolute-convergence，对每一个$\theta$都有$f(\theta) = \sum_n \hat f(n) e^{in\theta}$。所以
$$ |u(\theta, t) - f(\theta)| \le \sum_n |\hat f(n)| \big( 1 - e^{-n^2 t} \big) . $$
设 $\varepsilon > 0$，选取 $K$ 使 $\sum_{|n| > K} |\hat f(n)| < \varepsilon$ 成立。含 $|n| \le K$ 的项之和至多为 $(1 - e^{-K^2 t}) \sum_n |\hat f(n)|$，当 $t$ 很小时，它小于 $\varepsilon$。所以当 $t$ 很小时，$|u(\cdot, t) - f| < 2\varepsilon$ 成立。点 $(\theta_0, 0)$ 处的连续性由 $|u(\theta, t) - f(\theta_0)| \le \sup |u(\cdot, t) - f| + |f(\theta) - f(\theta_0)|$ 得出，而第 1 部分给出 $t > 0$ 上的连续性。

第 3 部分：由于 $f$ 是实值的，$\hat f(-n) = \overline{\hat f(n)}$，因此 $u$ 是实值的。设 $M = \max f$，再设 $\varepsilon, T > 0$。函数 $v = u - \varepsilon t$ 在紧集 $\mathbb{T} \times [0, T]$ 上连续，所以它在某点 $(\theta_1, t_1)$ 取得最大值。假设 $t_1 > 0$。作为 $\theta$ 的函数，$v(\cdot, t_1)$ 在 $\theta_1$ 处取得最大值，所以 $v_{\theta\theta}(\theta_1, t_1) \le 0$。作为 $t$ 在 $(0, T]$ 上的函数，$v(\theta_1, \cdot)$ 在 $t_1$ 处取得最大值，所以它从左边的差商至少为 $0$，从而 $v_t(\theta_1, t_1) \ge 0$。于是在该点有 $0 \le v_t - v_{\theta\theta} = u_t - u_{\theta\theta} - \varepsilon = -\varepsilon$，这是矛盾。所以 $t_1 = 0$，且 $u - \varepsilon t \le M$ 在 $\mathbb{T} \times [0, T]$ 上成立。令 $\varepsilon \to 0$，得 $u \le M$；对 $-f$ 作同样的论证，得 $u \ge \min f$。

第 4 部分：固定 $n$，令 $a(t) = \frac{1}{2\pi} \int_{-\pi}^{\pi} v(\theta, t) e^{-in\theta} \, d\theta$。对位于有界开区间 $J$ 内、其闭包落在 $(0, \infty)$ 中的 $t$，由连续性，$v_t$ 在 $\mathbb{T} \times J$ 上有界。因此由 @thm:mct-parameter-derivative 可以在积分号下求导。再对 $C^2$ 类函数 $v(\cdot, t)$ 使用两次 @prop:fser-derivative，得到
$$ a'(t) = \frac{1}{2\pi} \int_{-\pi}^{\pi} v_{\theta\theta}(\theta, t) e^{-in\theta} \, d\theta = -n^2 a(t) . $$
所以 $e^{n^2 t} a(t)$ 在 $(0, \infty)$ 上是常数，且对 $0 < \tau \le t$ 有 $a(t) = e^{-n^2 (t - \tau)} a(\tau)$。函数 $v$ 在 $\mathbb{T} \times [0, 1]$ 上一致连续，所以当 $\tau \to 0$ 时 $a(\tau) \to \hat f(n)$。因此 $a(t) = e^{-n^2 t} \hat f(n)$，由第 1 部分，这就是 $u(\cdot, t)$ 的系数。由 @thm:fser-uniqueness 得 $v(\cdot, t) = u(\cdot, t)$。
:::

第 3 部分是最大值原理：温度永远不会升到比最热的初始点更高。4.6 节把该定理推广到每个连续函数 $f$，而 @exr:fwrk-energy 衡量的是 $L^2$ 中的衰减。

## 方波

第 2 章中的方波 $w$ 的系数为：奇数 $n$ 时为 $\frac{2}{\pi i n}$，偶数 $n$ 时为 $0$。这些系数的绝对值之和为无穷大，因此按原表述 @thm:fwrk-heat 不适用。但第 1 部分适用，因为它的证明只用到了系数的某个界。所以初始为 $w$ 的温度对每个 $t > 0$ 都是光滑的：
$$ u(\theta, t) = \frac{4}{\pi} \sum_{k \text{ odd}, \, k > 0} \frac{e^{-k^2 t}}{k} \sin k\theta . $$ {#eq:fwrk-heat-square}
@fig:fwrk-heat 画出了它。跳跃立刻消失，轮廓变平，当 $t$ 很大时只剩下第一个波 $\frac{4}{\pi} e^{-t} \sin\theta$。

::: figure fig:fwrk-heat {fig=n8-fwrk-heat panels=1 width=0.8}
温度 @eq:fwrk-heat-square 的初始形状是方波 $w$（细线），图中画出了 $t = 0.01$、$0.1$ 和 $1$ 时的情形。在 $\theta = \frac{\pi}{2}$ 处，这些值分别为 $1.00000$、$0.99911$ 和 $0.46835$。每条曲线都保持在 $-1$ 和 $1$ 之间。
:::

## 这个程序

该程序把级数换成对采样值求的有限和。设 $M$ 为偶数且 $\theta_j = 2\pi j/M$。采样值 $f(\theta_j)$ 的离散傅里叶变换对 $|n| < M/2$ 中的 $\hat f(n)$ 给出近似，因子 $e^{-n^2 t}$ 使被忽略的项变得极小。

::: algorithm alg:fwrk-heat (用离散傅里叶变换求解热方程)
1. 输入：样本 $f_j = f(\theta_j)$（$j = 0, \dots, M - 1$），其中 $M$ 为偶数，以及时刻 $t > 0$
2. 对 $-M/2 < n \le M/2$：$c_n \leftarrow \frac1M \sum_{j} f_j e^{-in\theta_j}$
3. 对 $j = 0, \dots, M - 1$：$u_j \leftarrow \sum_{-M/2 < n \le M/2} e^{-n^2 t} c_n e^{in\theta_j}$
4. 返回 $u_0, \dots, u_{M-1}$
:::

```go file=examples/N8/heat/heat.go region=heat
c := dft(f)
for k := range c {
    n := k
    if k > m/2 {
        n = k - m
    }
    c[k] *= complex(math.Exp(-float64(n*n)*t), 0)
}
u := idft(c)
```

对方波采样时，在跳跃点取值 $0$。当 $M = 1024$ 时，该软件包的测试算出的 @fig:fwrk-heat 在 $\theta = \frac{\pi}{2}$ 处的值与标准的误差不超过 $10^{-5}$。

::: check chk:fwrk-heat
1. 用 $f(\theta) = 2 + \sin\theta$ 在圆上解热方程。当 $t \to \infty$ 时的极限是什么？
2. 在证明的第三部分，为何使用函数$u - \varepsilon t$而不是$u$？
:::
