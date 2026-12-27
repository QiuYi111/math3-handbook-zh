---
title: 增益、相位和延迟
---

## 以分贝表示的增益

用$g(\omega) = \lvert \hat h(\omega) \rvert$写出$\hat h(\omega) = g(\omega)\, e^{i\theta(\omega)}$。函数$g$是滤波器的[增益]{.idx}，而$\theta$是它的[相位]{.idx}，在$2\pi$的倍数范围内定义，其中$g \ne 0$。一个纯音的功率（样本平方的平均值）乘以$g^2$。因此，以分贝（@def:lsc-decibel）表示的增益为$10 \log_{10} g^2 = 20 \log_{10} g$。增益为$\frac{1}{10}$时是$-20$ dB，功率减半时是$-3.01$ dB。在滤波器链中，分贝值相加。@fig:ltis-responses给出了三个平滑器的增益。

::: figure fig:ltis-responses {fig=c6-ltis-responses width=1}
三个滤波器的增益。（a）以普通数值表示。（b）以分贝表示。前两个滤波器在$\frac{2\pi}{3}$和$\pi$处有零点。递归过程中的最低增益为$-25.575$分贝，出现在$\pi$处。
:::

在$\omega = 0.105$处，功率已经减半，对应周期约为 60 个样本。

## 两个延迟

频率分量$e^{i\omega n}$变成$g\, e^{i(\omega n + \theta)} = g\, e^{i\omega(n + \theta/\omega)}$。因此当$\omega \ne 0$时，它延迟$-\theta(\omega)/\omega$个样本，即[相位延迟]{.idx}。我们取从$\theta(0) = 0$起连续的$\theta$。在@ex:ltis-smoothers中，这是$0.507/\omega = 8.07$个样本。但频率分量没有起点，也没有终点。要发送信息，我们必须改变某些东西，例如它的大小。这个改变什么时候到达？

取两个频率相近的$\omega_0 \pm \varepsilon$。它们的和为$2 \cos(\varepsilon n)\, e^{i\omega_0 n}$：一个快速分量，即[载波]{.idx}，位于缓慢的[包络]{.idx}$2 \cos \varepsilon n$内。如果在$\omega_0$附近增益为$1$，滤波器就会加上相位$\theta(\omega_0 \pm \varepsilon) \approx \theta(\omega_0) \pm \varepsilon\, \theta'(\omega_0)$。因此包络变为约$2 \cos\big( \varepsilon (n + \theta'(\omega_0)) \big)$。它延迟$-\theta'(\omega_0)$个样本。

::: definition def:ltis-group-delay (群延迟)
设$\sum_n \lvert n\, h[n] \rvert < \infty$，且$\hat h(\omega) \ne 0$。滤波器$h$在频率$\omega$处的**群延迟**为
$$ \tau(\omega) = \operatorname{Re} \frac{i\, \hat h'(\omega)}{\hat h(\omega)} = \operatorname{Re} \frac{\sum_n n\, h[n]\, e^{-in\omega}}{\hat h(\omega)} . $$ {#eq:ltis-group-delay}
:::

::: lean def:ltis-group-delay
:::

$h$的条件允许我们对级数逐项求导，从而得到第二种形式。在$\omega$附近，有$\hat h = g\, e^{i\theta}$，其中$g > 0$和$\theta$可导。则$\frac{i\hat h'}{\hat h} = \frac{i g'}{g} - \theta'$。因此$\tau = -\theta'$，其虚部恰好为$0$，即$g'(\omega) = 0$。

::: proposition prop:ltis-group-delay (滤波器延迟了包络) {lean="none: the envelope bound needs a Taylor expansion of the frequency response and of a twice differentiable envelope inside the convolution sum, which has no short proof from Mathlib"}
设$\sum_n n^2 \lvert h[n] \rvert < \infty$、$\hat h(\omega_0) \ne 0$和$\lvert \hat h \rvert'(\omega_0) = 0$。设$a \colon \mathbb{R} \to \mathbb{C}$二阶连续可微，满足$\lvert a'' \rvert \le M$，并设$\varepsilon > 0$。输入$x[n] = a(\varepsilon n)\, e^{i\omega_0 n}$得到输出$y$，其中
$$ \Big\lvert y[n] - \hat h(\omega_0)\, e^{i\omega_0 n}\, a\big( \varepsilon (n - \tau(\omega_0)) \big) \Big\rvert \le \frac{\varepsilon^2 M}{2} \Big( \sum_k k^2 \lvert h[k] \rvert + \lvert \hat h(\omega_0) \rvert\, \tau(\omega_0)^2 \Big) $$ {#eq:ltis-envelope-error}
对所有 $n \in \mathbb{Z}$。
:::

::: proof
令$t = \varepsilon n$，$\tau = \tau(\omega_0)$。输出为$y[n] = e^{i\omega_0 n} \sum_k h[k]\, e^{-ik\omega_0}\, a(t - \varepsilon k)$。由带积分余项的泰勒公式，$a(t - s) = a(t) - s\, a'(t) + R(s)$，其中$\lvert R(s) \rvert \le \frac{M s^2}{2}$。取$s = \varepsilon k$后，和式变为
$$ \hat h(\omega_0)\, a(t) - \varepsilon\, a'(t) \sum_k k\, h[k]\, e^{-ik\omega_0} + \sum_k h[k]\, e^{-ik\omega_0} R(\varepsilon k) . $$
最后一个和至多为$\frac{\varepsilon^2 M}{2} \sum_k k^2 \lvert h[k] \rvert$。中间的和为$i \hat h'(\omega_0)$。由于增益在$\omega_0$处平稳，商$i\hat h'(\omega_0)/\hat h(\omega_0)$为实数，因此它等于$\tau$。所以前两项为$\hat h(\omega_0) \big( a(t) - \varepsilon \tau a'(t) \big)$。由余项取$s = \varepsilon \tau$的泰勒公式，它与$\hat h(\omega_0)\, a(t - \varepsilon\tau)$的差至多为$\lvert \hat h(\omega_0) \rvert \frac{M \varepsilon^2 \tau^2}{2}$。
:::

::: example ex:ltis-recursion-delay (递推的延迟)
设 $\hat h(\omega) = \frac{0.1}{1 - 0.9\, e^{-i\omega}}$。则 $i\hat h'(\omega) = \frac{0.1 \cdot 0.9\, e^{-i\omega}}{(1 - 0.9\, e^{-i\omega})^2}$，且
$$ \tau(\omega) = \operatorname{Re} \frac{0.9\, e^{-i\omega}}{1 - 0.9\, e^{-i\omega}} = \frac{0.9 \cos \omega - 0.81}{1.81 - 1.8 \cos \omega} . $$
在$\omega = 0$处增益平稳，且$\tau(0) = \frac{0.09}{0.01} = 9$。在@ex:ltis-smoothers的频率$\frac{2\pi}{100}$处，群延迟已降到$6.51$，而相位延迟为$8.07$。在$\omega = \pi$处，群延迟为$-\frac{0.9}{1.9} \approx -0.47$。
:::

要观察载波上的延迟，把$h[n]$乘以$e^{i\omega_0 n}$。这使频率响应移动$\omega_0$，因此在$\omega_0$处，新滤波器的增益为$1$，相位为$0$，群延迟为$9$（@fig:ltis-delay）。平移后包络的最大误差为$0.026$。@prop:ltis-group-delay的界，取$\varepsilon = \frac{1}{40}$、$M = 1$和$\sum_k k^2 \lvert h[k] \rvert = 171$，为$\frac{171 + 81}{3200} \approx 0.079$。

::: figure fig:ltis-delay {fig=c6-ltis-delay width=1}
慢包络调制载波，经过一个群延迟为 9 的滤波器前后的对比。输入是$x[n] = e^{-(n/40)^2/2}\, e^{i\omega_0 n}$，其中$\omega_0 = \frac{2\pi}{10}$，滤波器是递推$y[n] = 0.9\, e^{i\omega_0} y[n-1] + 0.1\, x[n]$。各面板显示实部。包络移动 9 个样本，而其中的载波不动。
:::

## 所有音调均被等量延迟的滤波器

设$h$是实 FIR 滤波器，抽头为$h[0], \dots, h[M]$，且$h[n] = h[M - n]$。合并抽头$n$和$M - n$：
$$ \hat h(\omega) = e^{-i\omega M/2} A(\omega), \qquad A(\omega) = \sum_{n=0}^M h[n] \cos\big( \omega (n - \tfrac{M}{2}) \big) . $$ {#eq:ltis-linear-phase}
函数$A$是实函数。当$A(\omega) \ne 0$时，相位为$-\frac{\omega M}{2}$，或此值加上$\pi$。因此群延迟恰好为$\frac{M}{2}$个样本。这样的滤波器具有[线性相位]{.idx}。

::: check chk:ltis-delay
1. 一个滤波器在某个频率处的增益为$0.5$。这合多少分贝？$-40$ dB 的增益是多少？
2. $y[n] = x[n-3]$的相位延迟和群延迟各是多少？
:::
