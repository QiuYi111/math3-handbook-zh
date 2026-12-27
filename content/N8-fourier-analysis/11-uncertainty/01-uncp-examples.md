---
title: 窄和宽
---

## 缩放

若$g(x) = f(\delta x)$与$\delta > 0$相乘，则得$\hat g(\xi) = \delta^{-1} \hat f(\xi/\delta)$（@prop:ftr-rules）。因此，缩放会使一边宽度缩小，另一边宽度扩大，缩放因子恰好相反。对于高斯函数，这一比例是@fig:uncp-opening两边宽度的乘积。但其他函数可能在两侧均变窄。为排除这种情况，我们需要对所有函数进行上界约束。

严格意义上的宽度是区间长度，函数在该区间外为$0$。按这一度量，没有函数在两侧都狭窄，原因来自复分析。

::: proposition prop:uncp-compact-support (具有紧支集的函数的变换) {lean="none: Mathlib has no entire extension of the transform of a function with compact support"}
设$f \in L^1(\mathbb{R})$在$[-R, R]$之外几乎处处等于$0$。

1. 函数
$$ F(z) = \int_{-R}^{R} f(x) \, e^{-2\pi i x z} \, dx \qquad (z \in \mathbb{C}) $$ {#eq:uncp-extension}
兰兰是整函数，在$\mathbb{R}$上等于$\hat f$，且满足$|F(\xi + i\eta)| \le e^{2\pi R |\eta|} \lVert f \rVert_1$。
2. 如果 $\hat f$ 在一个具有极限点的实数集上等于 $0$，那么 $f = 0$ 几乎处处成立。因此，对于 $f \ne 0$，函数 $f$ 和 $\hat f$ 不能同时具有紧支集。
:::

::: proof
对于第1部分，展开指数函数。对固定的$z$，$\sum_k \frac{(-2\pi i x z)^k}{k!} f(x)$的部分和由可积函数$e^{2\pi R |z|} |f(x)|$所界，由控制收敛定理（@thm:mct-dominated），
$$ F(z) = \sum_{k=0}^{\infty} \frac{(-2\pi i)^k}{k!} \Big( \int_{-R}^R x^k f(x) \, dx \Big) z^k . $$
这个幂级数对每个$z$都收敛，因此$F$是整函数。$|e^{-2\pi i x (\xi + i\eta)}| = e^{2\pi x \eta}$给出该界。

第2部分：$F$在$0$，且所在集合有极限点，所以$F = 0$（@thm:cif-identity）。于是$\hat f = 0$，且$f = 0$几乎处处成立（@cor:ftr-injective）。
:::

$L^2(\mathbb{R})$中的紧支集函数由柯西-施瓦茨不等式属于$L^1(\mathbb{R})$，因此该命题对它适用。第1部分在更一般的情形下也成立。若$e^{c|x|} f$对每个$c > 0$都可积，则对$\mathbb{R}$上的积分（代替$[-R, R]$上的积分）是整函数；证明相同，界为$e^{2\pi |z| |x|} |f(x)|$。我们在第11.4节用到这一点。

## 短音

一个频率为 $\nu$ 且持续时间为 $T$ 的音调是函数 $f(t) = e^{2\pi i \nu t}$ 在 $[-\frac T2, \frac T2]$ 上，其余地方为 $0$。矩形信号（@ex:ftr-four）的变换和调制规则给出
$$ \hat f(\xi) = \frac{\sin \pi T (\xi - \nu)}{\pi (\xi - \nu)} . $$ {#eq:uncp-tone}
它的主峰在$\nu$，介于零点$\nu - \frac1T$和$\nu + \frac1T$之间。纯音只有一个频率，但有始有终的音调会有一段频率带，宽度约为$\frac2T$。

::: example ex:uncp-tone (440赫兹的音调)
设$\nu = 440$ Hz。若音调持续1秒，峰值从$439$延伸到$441$ Hz。若持续百分之一秒，峰值从$340$到$540$ Hz。这包含了钢琴上两侧几个音的音高，你听到的是咔嗒声，而不是一个音。
:::

第11.2节和第11.3节用方差来衡量宽度，第11.4节用衰减速率来衡量。第11.5节回到紧支集，并证明了第1部分的逆命题。第11.6节讨论有限循环群，第11.7节同时讨论时间和频率。

::: check chk:uncp-examples
1. 设$f$为$[0, 1]$的指示函数。在有界区间内，$\hat f$最多可以有多少个零点？
2. 兰兰的雷达脉冲持续$1$微秒。其变换的主要峰值有多宽？
3. 在$L^1(\mathbb{R})$中是否存在具有紧支集的$f \ne 0$，使得对所有$\xi > 100$都有$\hat f(\xi) = 0$？
:::
