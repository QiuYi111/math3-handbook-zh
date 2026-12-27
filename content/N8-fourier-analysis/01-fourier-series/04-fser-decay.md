---
title: 光滑性与衰减
---

$f$每求一阶导数，$\hat f(n)$的衰减中就多出一个$n$的幂。

## 导数

我们称在$\mathbb{T}$上连续的函数$f$为分段$C^1$函数，当存在点$-\pi = t_0 < t_1 < \dots < t_m = \pi$，使得在每个区间$[t_{j-1}, t_j]$上，函数$f$与一个$C^1$函数一致。则$f'$除在点$t_j$外存在，且有界且可积。

::: proposition prop:fser-derivative (导数的系数) {lean="none: this library has it only for a function with a derivative at every point, not for a piecewise smooth one"}
设$f$在$\mathbb{T}$上连续且分段$C^1$，则$\widehat{f'}(n) = i n \hat f(n)$对所有$n \in \mathbb{Z}$成立。
:::

::: proof
在每一段上，分部积分（@thm:integration-by-parts）：
$$ \int_{t_{j-1}}^{t_j} f'(\theta) e^{-i n \theta} \, d\theta = \Big[ f(\theta) e^{-i n \theta} \Big]_{t_{j-1}}^{t_j} + i n \int_{t_{j-1}}^{t_j} f(\theta) e^{-i n \theta} \, d\theta . $$
对$j$求和。由于$f$连续，边界项逐项相消，剩下$f(\pi) e^{-i n \pi} - f(-\pi) e^{i n \pi}$。这等于$0$，因为$e^{-i n \pi} = e^{i n \pi}$，且$f(\pi) = f(-\pi)$。再除以$2\pi$。
:::

::: pitfall
该规则要求函数在$\mathbb{T}$上连续，而不仅仅在$(-\pi, \pi)$上连续。锯齿波在$f' = 1$上满足$(-\pi, \pi)$，所以对$n \ne 0$，有$\widehat{f'}(n) = 0$。但$i n \hat f(n) = i n (-1)^n i / n = (-1)^{n+1}$。该规则失效，因为锯齿波在$\pi$处跳跃，证明中的边界项不抵消。
:::

::: proposition prop:fser-decay (光滑性带来衰减) {lean="none: the coefficients of a piecewise C1 derivative; Mathlib has the derivative rule only for smooth periodic functions and no piecewise C1 functions"}
设$k \ge 1$，并设$f \in C^{k-1}(\mathbb{T})$，其中$f^{(k-1)}$是分段$C^1$的。则$\widehat{f^{(k)}}(n) = (i n)^k \hat f(n)$，且对$n \ne 0$，
$$ |\hat f(n)| \le \frac{\lVert f^{(k)} \rVert_1}{|n|^k} . $$ {#eq:fser-decay}
此外$\sum_n |n|^{2k} |\hat f(n)|^2 \le \lVert f^{(k)} \rVert_2^2$，所以当$|n| \to \infty$时，$|n|^k \hat f(n) \to 0$。
:::

::: proof
对$j < k - 1$，函数$f^{(j)}$在$\mathbb{T}$上是$C^1$的，所以由@prop:fser-derivative得到$\widehat{f^{(j+1)}}(n) = i n \widehat{f^{(j)}}(n)$。对$j = k - 1$也适用，因为$f^{(k-1)}$在$\mathbb{T}$上连续且分段$C^1$。所以$\widehat{f^{(k)}}(n) = (i n)^k \hat f(n)$，而@eq:fser-coefficient-bound给出@eq:fser-decay。函数$f^{(k)}$有界，因此属于$L^2(\mathbb{T})$。对标准正交系$(e_n)$应用贝塞尔不等式（@prop:hilb-bessel），得到$\sum |n|^{2k} |\hat f(n)|^2 = \sum |\widehat{f^{(k)}}(n)|^2 \le \lVert f^{(k)} \rVert_2^2$。收敛级数的各项趋于$0$。
:::

三角波连续且分段$C^1$，其导数在$(-\pi, 0)$和$(0, \pi)$上等于方波。该规则对奇数$n$给出$i n \cdot (-2)/(\pi n^2) = 2/(\pi i n)$，这正是@ex:fser-three-waves中方波（的）系数。

## 跳跃

::: example ex:fser-jumps (有跳跃的函数的系数)
设$-\pi < t_1 < \dots < t_m = \pi$，并设$f$在$\mathbb{T}$上于每个开弧$(t_{j-1}, t_j)$上都与某个在闭弧上$C^1$的函数一致，其中$t_0 = -\pi$。对$t_j$设$J_j = f(t_j^+) - f(t_j^-)$为其跳跃，其中在$t_m = \pi$处，值$f(\pi^+)$表示$f(-\pi^+)$。在每个弧上分部积分，如同@prop:fser-derivative的证明中那样，此时会剩下边界项。在$t_j$处它们合并为$J_j e^{-i n t_j} / (i n)$，而对$n \ne 0$，
$$ 2\pi \hat f(n) = \frac{1}{i n} \Big( \sum_{j = 1}^{m} J_j e^{-i n t_j} + \int_{-\pi}^{\pi} f'(\theta) e^{-i n \theta} \, d\theta \Big) . $$ {#eq:fser-jumps}
对于方波，在$0$处$J = 2$，在$\pi$处$J = -2$，且$f' = 0$。所以$2\pi \hat f(n) = (2 - 2 (-1)^n)/(i n)$，与之前相同。对于锯齿波，在$\pi$处$J = -2\pi$，且$f' = 1$，其与$e^{-i n \theta}$的积分为$0$。所以$2\pi \hat f(n) = -2\pi (-1)^n / (i n)$，且$\hat f(n) = (-1)^n i / n$。
:::

由下一节的黎曼-勒贝格引理，@eq:fser-jumps中的积分趋于$0$。因此一个跳跃$J \ne 0$给出$|n \hat f(n)| \to |J| / 2\pi$，系数恰好为$1/n$阶。@fig:fser-coefficients比较了三种衰减速度：跳跃、折点，以及各阶导数都存在的函数。

::: figure fig:fser-coefficients {fig=n8-fser-coefficients width=0.6}
对数尺度上的尺寸$|\hat f(n)|$。方波在奇数$n$处取$2/(\pi n)$（实心点，斜率$-1$）。三角波在奇数$n$处取$2/(\pi n^2)$（空心点，斜率$-2$）。光滑函数$e^{\cos \theta}$的系数$0.565$、$0.136$、$0.0222$、$0.00274$、$0.000271$和$0.0000225$分别对应$n = 1, \dots, 6$，其衰减速度比$n$的任何幂都快。
:::

由于$e^{\cos \theta}$对每个$k$都是$C^k$，@eq:fser-decay把它的系数限制在常数乘以$|n|^{-k}$以内，对每个$k$都成立。

## 有界变差

带$k = 1$的界@eq:fser-decay需要连续函数。有界变差函数（@def:bv-bounded-variation）可以跳跃，但它们的系数仍是$1/n$阶。

::: proposition prop:fser-bounded-variation (有界变差函数的系数) {lean="none: Mathlib has no bound on Fourier coefficients by the variation of a function"}
设$f$在$[-\pi, \pi]$上具有有界变差$V$。则对于$n \ne 0$
$$ |\hat f(n)| \le \frac{V}{\pi |n|} . $$ {#eq:fser-bv}
:::

::: proof
由@thm:bv-jordan，$f$是两个增函数之差，所以有界且可积。设$K \ge 1$，$\theta_k = -\pi + 2\pi k / K$，$E(\theta) = e^{-i n \theta} / (-i n)$，则$E' = e^{-i n \theta}$，$|E| = 1/|n|$，$E(\pi) = E(-\pi)$。记$f_k = f(\theta_k)$，$E_k = E(\theta_k)$。由分部求和，黎曼和$R = \sum_{k = 1}^{K} f_k (E_k - E_{k-1})$满足
$$ R = (f_K - f_1) E_K - \sum_{k = 1}^{K - 1} (f_{k+1} - f_k) E_k , $$
由$E_0 = E_K$。所以$|R| \le V/|n| + V/|n|$。在$[\theta_{k-1}, \theta_k]$上，差$|f(\theta) - f_k|$至多等于$f$在该区间上的变差$V_k$，因此
$$ \Big| \int_{-\pi}^{\pi} f(\theta) e^{-i n \theta} \, d\theta - R \Big| \le \sum_{k = 1}^{K} \frac{2\pi}{K} V_k \le \frac{2\pi V}{K} . $$
设 $K \to \infty$: $2\pi |\hat f(n)| \le 2V/|n|$。
:::

这个界是精确的。在$[-\pi, \pi]$上取：在$[-\pi, 0)$上$f = -1$，$f(0) = 0$，在$(0, \pi]$上$f = 1$。它的变差是$V = 2$，而它的系数与方波相同，所以对奇数$n$有$|\hat f(n)| = 2/(\pi n) = V/(\pi n)$。@exr:fser-bv-proof改进了圆上函数的界，计入了$\pi$处的跳跃。

::: check chk:fser-decay
1. 设$f(\theta) = \theta (\pi^2 - \theta^2)$在$[-\pi, \pi]$上。证明$f$在$\mathbb{T}$上$C^1$，并用$f'' = -6\theta$求$\hat f(n)$，其中$n \ne 0$。
2. $1/(1 + n^2)$能否作为在$\mathbb{T}$上的$C^2$函数的系数？
3. 把三角波的界@eq:fser-bv与它的真实系数作比较。
:::
