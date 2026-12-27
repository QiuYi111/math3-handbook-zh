---
title: 前向误差与后向误差
---

积分
$$ I_n = \int_0^1 x^{n} e^{x - 1} \, dx , \qquad n = 0, 1, 2, \ldots $$ {#eq:flp-integrals}
满足$I_0 = 1 - 1/e$和$I_n = 1 - n I_{n - 1}$。在双精度下运行这个精确的递推式，得到$I_{20} = -30.19$，尽管每个$I_n$都是正的，且$I_{20} < 1/21$。每一步的相对误差接近$u$。要找出原因，我们需要两种衡量误差的方式。

## 误差的两种度量

让一个算法计算$\hat{y}$作为$y = f(x)$的近似值，具有$x \ne 0$和$y \ne 0$。

::: definition def:flp-forward-backward (前向误差与后向误差)
$\hat{y}$的相对**前向误差**是$\lvert \hat{y} - y \rvert / \lvert y \rvert$。**后向误差**是（由$\hat{y}$量度）
$$ \eta(\hat{y}) = \inf \Bigl\{ \frac{\lvert \Delta x \rvert}{\lvert x \rvert} : f(x + \Delta x) = \hat{y} \Bigr\} , $$ {#eq:flp-backward-error}
使得$\hat{y}$恰好成立的数据的最小相对变化。若不存在这样的变化，则为$+\infty$。对于$\mathbb{R}^n$和$\mathbb{R}^m$中的数据与结果，其绝对值变为范数。
:::

::: lean def:flp-forward-backward
:::

前向误差询问答案错在哪里；后向误差则询问它对哪个问题是正确的。对于所有数据，若一个算法的后向误差至多是$u$的一个适度倍数，则该算法具有A2（@def:nla-backward-stable）的后向稳定性。

::: example ex:flp-backward-sum (求和的逆向误差)
由@thm:flp-recursive-sum可知，计算出的和等于数据$x_i (1 + \theta_i)$的精确和$\lvert \theta_i \rvert \le \gamma_{n - 1}$。在范数$\max_i \lvert \Delta x_i \rvert / \lvert x_i \rvert$下，逆向误差至多为$\gamma_{n - 1}$，因此递归求和是逆向稳定的。每次运算的逆向误差至多为$u$（@exr:flp-backward-subtraction）。
:::

反例：在@sec:flp-cancellation中，$(1 - \cos x)/x^2$在$0.77$处的逆向误差为无穷大，因为对每个实数$t$都有$1 - \cos t \le t^2/2$。该公式不是逆向稳定的。@fig:flp-error-model将两个误差画在同一张图中。

::: figure fig:flp-error-model {fig=c1-flp-error-model width=0.9}
数据$x$在数据空间（左）中，结果$f(x)$在结果空间（右）中。算法返回$\hat{y}$代替$f(x)$（虚线箭头$\hat{f}$）。前向误差是$f(x)$到$\hat{y}$的距离。逆向误差是$x$到满足$f(\hat{x}) = \hat{y}$的数据$\hat{x}$的距离。$f$的条件数限制了左侧数据的变化引起右侧结果变化的大小。
:::

## 经验法则

图示表明，前向误差不大于条件数乘以逆向误差。这在一阶近似下成立。

::: theorem thm:flp-forward-backward (由逆向误差得到前向误差)
设函数$f$在包含$x \ne 0$的区间上二阶连续可导，且满足$f(x) \ne 0$，又设$\hat{y} = f(x + \Delta x)$满足$\lvert \Delta x \rvert \le \eta \lvert x \rvert$。则存在一个依赖于$f$和$x$的常数$C$，使得对所有足够小的$\eta$都成立。
$$ \frac{\lvert \hat{y} - y \rvert}{\lvert y \rvert} \le \kappa_f(x) \, \eta + C \eta^2 . $$ {#eq:flp-rule}
:::

::: proof
设$\lvert f'' \rvert \le M$在$[x - \eta_0 \lvert x \rvert, x + \eta_0 \lvert x \rvert]$内，且设$\eta \le \eta_0$。由带有拉格朗日余项的泰勒定理，
$$ f(x + \Delta x) - f(x) = f'(x) \Delta x + \tfrac{1}{2} f''(\xi) \Delta x^2 $$
对某个位于$x$与$x + \Delta x$之间的$\xi$，除以$\lvert f(x) \rvert$，并使用$\lvert \Delta x \rvert \le \eta \lvert x \rvert$：
$$ \frac{\lvert \hat{y} - y \rvert}{\lvert y \rvert} \le \Bigl\lvert \frac{x f'(x)}{f(x)} \Bigr\rvert \eta + \frac{M x^2}{2 \lvert f(x) \rvert} \eta^2 . $$
第一个因子是$\kappa_f(x)$乘以@prop:flp-kappa-derivative，另一个因子是$C = M x^2 / (2 \lvert f(x) \rvert)$。
:::

::: lean thm:flp-forward-backward
:::

因此，一个逆向稳定的算法所产生的前向误差约为$\kappa_f(x) \, u$，没有任何算法能更小，因为原始数据本身已经经过了舍入。较大的前向误差来自问题本身条件不好，或来自较大的逆向误差，该定理将两者区分开来。对于求和，它给出@eq:flp-sum-forward（@exr:flp-condition-examples）。这正是A2的规则@eq:nla-rule在单变量情况下的形式。

## 一个不稳定的递推关系

回到积分@eq:flp-integrals。Go函数按前向运行这个递推关系。

```go file=examples/C1/floating/cancel.go region=recurrence
in := make([]float64, n+1)
in[0] = 1 - math.Exp(-1)
for k := 1; k <= n; k++ {
    in[k] = 1 - float64(float64(k)*in[k-1]) // multiplies the error by k
}
return in
```

::: proposition prop:flp-recurrence-unstable (递推关系的前向与后向)
积分@eq:flp-integrals满足$I_n = 1 - n I_{n - 1}$和$1/(n + 2) < I_n < 1/(n + 1)$，其中$n \ge 1$。如果在精确算术中从$I_0 + \varepsilon$开始向前运行递推关系，会得到$I_n + (-1)^{n} n! \, \varepsilon$。如果从$I_m + \varepsilon$开始沿$n < m$向后运行递推关系$I_{k - 1} = (1 - I_k)/k$，会得到$I_n + (-1)^{m - n} \varepsilon \, n!/m!$。
:::

::: proof
分部积分法得到
$$ I_n = \Bigl[ x^{n} e^{x - 1} \Bigr]_0^1 - n \int_0^1 x^{n - 1} e^{x - 1} \, dx = 1 - n I_{n - 1} , $$
且$I_0 = 1 - e^{-1}$。对于$0 < x < 1$，有$x < e^{x - 1} < 1$；乘以$x^{n}$再积分得到该界。前向递推的误差$\varepsilon_n$满足$\varepsilon_n = -n \varepsilon_{n - 1}$，因此$\varepsilon_n = (-1)^{n} n! \, \varepsilon_0$。后向递推的误差满足$\varepsilon_{k - 1} = -\varepsilon_k / k$，因此$\varepsilon_n = (-1)^{m - n} \varepsilon_m \, n!/m!$。
:::

::: lean prop:flp-recurrence-unstable
:::

存储的$I_0$比真实值小$1.24 \cdot 10^{-17}$，乘以$20!$得到误差$30.24$，也就是计算出的$I_{20}$的误差，共四位数字。前向递推是不稳定的：映射$I_0 \mapsto I_{20}$的条件数超过$10^{19}$。倒过来时因子是$n!/m!$，因此即使初始值取$I_m = 0$也成立：

```go file=examples/C1/floating/cancel.go region=backward
in := make([]float64, m+1)
in[m] = 0 // wrong by less than 1/(m+1)
for k := m; k >= 1; k-- {
    in[k-1] = (1 - in[k]) / float64(k)
}
return in[:n+1]
```

取$m = 60$时，$n = 25$处的误差至多为$25!/(61 \cdot 60!) \approx 2 \cdot 10^{-59}$。Go示例会打印前向和后向的值，并用@fig:flp-recurrence把它们画出来：

```text
 0    6.321206e-01  0.6321205588285577
 5    1.455329e-01  0.1455329405730786
10    8.387707e-02  0.0838770701033942
15    5.903379e-02  0.0590175408792978
17    5.719187e-02  0.0527711191689948
18   -2.945367e-02  0.0501198549580943
19    1.559620e+00  0.0477227557962091
20   -3.019239e+01  0.0455448840758181
25    1.927850e+08  0.0370862144237392
```

::: figure fig:flp-recurrence {fig=c1-flp-recurrence width=0.9}
$\lvert I_n \rvert$在$n = 0, \dots, 25$处的值，从$I_0$向前计算（圆点），从猜测值$I_{60} = 0$向后计算（用强调色标出），均为双精度。后向计算的值精确到$2u$位。前向计算的值在约$n = 10$之前一直跟随后向值，之后出现虚线$1.24 \cdot 10^{-17} \, n!$，即存储的$I_0$的误差乘以$n!$。
:::

这一规律贯穿整卷：当递推、迭代或微分方程的方法能抑制早期的误差时，它就是稳定的。第11章将把这一点对多步方法证明为定理。

::: pitfall pit:flp-small-residual
不要把小的逆向误差当作小的前向误差。对于病态问题，一个对附近数据来说正确的答案，可能离真实答案很远（@thm:flp-forward-backward）。
:::

::: check chk:flp-stability
1. 证明：计算出的乘积$\operatorname{fl}(xy)$的逆向误差至多为$u$，并且只修改了$x$。
2. 在双精度下，$1$与$-1 + 2^{-52}$的和是精确的。它的前向误差和逆向误差各是多少？
3. 取$m = 30$时，在$n = 10$处用后向递推得到的误差有多小？
:::
