---
title: 改变参数
---

兰兰的圆$(\cos t, \sin t)$对于$0 \le t \le 2\pi$，本的圆$(\cos 2u, \sin 2u)$对于$0 \le u \le \pi$沿着相同方向以不同速度描绘相同的路径。线积分不察觉速度，仅通过正负来判断方向。

## 重参数化

回顾@def:reparametrization可知，$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$的重参数化是一条曲线$\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi$，其中$\varphi \colon [c, d] \to [a, b]$是类$C^1$的双射，且对所有$u$有$\varphi'(u) \ne 0$。由于$\varphi'$是连续且永不为零的，它在整个$[c, d]$上保持单一符号。

- 若$\varphi' > 0$，则$\varphi$是递增的，$\varphi(c) = a$和$\varphi(d) = b$。我们说$\varphi$保持方向。
- 若$\varphi' < 0$，则$\varphi$是递减的，$\varphi(c) = b$和$\varphi(d) = a$。我们说$\varphi$改变了方向。

$-\boldsymbol{\gamma}$ 是 @sec:li-integrals 的反向曲线，是通过 $\varphi(t) = a + b - t$ 重新参数化并反转方向得到的。对于分段光滑曲线，$\varphi$ 将 $\boldsymbol{\delta}$ 的分段点映射到 $\boldsymbol{\gamma}$ 的分段点，$\boldsymbol{\delta}$ 仍然是分段光滑的。

::: theorem thm:line-integral-reparametrization (线积分与重参数化) {lean="none: this library has parts 1 and 2 only for a smooth curve and a field on the whole space, and not part 3"}
设$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$为分段光滑的，设$\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi$为一个重参数化，设$\mathbf{F}$和$f$在包含轨迹的某个开集上连续。

1. 如果$\varphi$保持方向，则$\int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$。
2. 如果$\varphi$反向，则$\int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = -\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$。特别地，$\int_{-\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = -\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$。
3. 在两种情况下 $\int_{\boldsymbol{\delta}} f \, ds = \int_{\boldsymbol{\gamma}} f \, ds$。
:::

::: proof
只需证明定理对一个光滑部分成立，然后将各部分相加。因此设$\boldsymbol{\gamma}$在$[a, b]$上属于类$C^1$。由链式法则$\boldsymbol{\delta}'(u) = \boldsymbol{\gamma}'(\varphi(u)) \, \varphi'(u)$，所以
$$ \int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = \int_c^d \mathbf{F}(\boldsymbol{\gamma}(\varphi(u))) \cdot \boldsymbol{\gamma}'(\varphi(u)) \, \varphi'(u) \, du . $$
设$g(t) = \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$，在$[a, b]$上连续的函数。积分等于$\int_c^d g(\varphi(u)) \, \varphi'(u) \, du$，由代换法则（@thm:substitution）可知，它等于$\int_{\varphi(c)}^{\varphi(d)} g(t) \, dt$。

如果$\varphi$保持方向，极限是$a$和$b$，得到$\int_a^b g(t) \, dt = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$。如果$\varphi$反向，极限是$b$和$a$，得到$\int_b^a g(t) \, dt = -\int_a^b g(t) \, dt$。这证明了第1和第2部分。

第3部分的被积函数是$f(\boldsymbol{\gamma}(\varphi(u))) \, \lVert \boldsymbol{\gamma}'(\varphi(u)) \rVert \, |\varphi'(u)|$，其绝对值为$\varphi'$。若$\varphi' > 0$，代入得$\int_a^b f(\boldsymbol{\gamma}(t)) \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$。若$\varphi' < 0$，则$|\varphi'| = -\varphi'$，代入后得到$-\int_b^a$，该表达式仍为$\int_a^b$。
:::

向量场的线积分依赖于曲线的轨迹和方向，我们称这种方向为曲线的定向。而函数的线积分仅依赖于轨迹。@fig:li-reversal说明了这一点：当方向改变时，每个速度向量会反向，每个点积$\mathbf{F} \cdot \boldsymbol{\gamma}'$会变号，但速率$\lVert \boldsymbol{\gamma}' \rVert$保持不变。

::: figure fig:li-reversal {fig=n2-reversal width=0.85}
旋转场$\mathbf{F}(x, y) = (-y, x)$沿着单位圆的上半部分，沿两个方向运行。在三个点上，速度（短，黑色）和场（长，彩色）从曲线上开始。左侧曲线从$(1, 0)$到$(-1, 0)$逆时针运行，每个速度指向$\mathbf{F}$，线积分是$\pi$。右侧同样的上半圆顺时针运行，每个速度指向与$\mathbf{F}$相反的方向，线积分是$-\pi$。
:::

::: example ex:li-speed-free (速度无关紧要。)
设$\mathbf{F}(x, y) = (-y, x)$，且$\boldsymbol{\delta}(u) = (\cos u^2, \sin u^2)$对于$0 \le u \le \sqrt{\pi}$。它沿着上半圆周以速度$2u$运动，开始时缓慢，结束时加快。然后$\boldsymbol{\delta}'(u) = 2u(-\sin u^2, \cos u^2)$和$\mathbf{F}(\boldsymbol{\delta}(u)) \cdot \boldsymbol{\delta}'(u) = 2u$，所以
$$ \int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = \int_0^{\sqrt{\pi}} 2u \, du = \pi , $$
与$(\cos t, \sin t)$相同的值，其中$0 \le t \le \pi$出现在@fig:li-reversal中。
:::

## 有向路径与求和

由于@thm:line-integral-reparametrization，我们可以用轨迹和方向来定义一条曲线。“从$\mathbf{p}$到$\mathbf{q}$的线段”表示该方向上的任意参数化，例如$\boldsymbol{\gamma}(t) = \mathbf{p} + t(\mathbf{q} - \mathbf{p})$对应$0 \le t \le 1$。“单位圆，逆时针方向”表示$(\cos t, \sin t)$对应$0 \le t \le 2\pi$，或任何沿相同方向绕行一圈的参数化。对于闭合曲线，我们有时写作$\oint_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$。

依照@prop:li-rules，沿由若干段组成的路径的积分等于各段积分之和，每段积分均保持其方向。一条沿某段路径前进后再沿同一段路径返回的路径，根据定理的第2条，其积分总和为零。

::: example ex:li-square (在正方形周围)
让$\boldsymbol{\gamma}$沿正方形$[0, 1]^2$的边界逆时针运行，且让$\mathbf{F}(x, y) = (-y, x)$。四条边及其积分如下。

- 底部，$(t, 0)$对于$0 \le t \le 1$：$\mathbf{F} = (0, t)$和$\boldsymbol{\gamma}' = (1, 0)$，所以积分值为0。
- 右侧，$(1, t)$，$0 \le t \le 1$：$\mathbf{F} = (-t, 1)$且$\boldsymbol{\gamma}' = (0, 1)$，所以这个积分是 1。
- 顶部，从$(1, 1)$到$(0, 1)$，是$(t, 1)$在$0 \le t \le 1$下的反向曲线。在$(t, 1)$上，$\mathbf{F} = (-1, t)$，速度为$(1, 0)$，因此积分是$-1$；在顶部边上是$+1$。
- 左侧，从$(0, 1)$到$(0, 0)$，是$(0, t)$的反向曲线。在$(0, t)$上，$\mathbf{F} = (-t, 0)$，速度为$(0, 1)$，所以积分是 0。

和是2，等于平方的面积的两倍。@sec:li-winding以及下一章会解释这一点。
:::

::: pitfall pit:li-not-reparametrization
两条轨迹相同的曲线不一定互为重参数化。曲线$(\cos t, \sin t)$（$0 \le t \le 4\pi$）绕圆两圈，沿它的$(-y, x)$线积分是$4\pi$，不是$2\pi$。从$[0, 2\pi]$到$[0, 4\pi]$的映射$t \mapsto 2t$不能使两条曲线相等。“积分只取决于轨迹和方向”这一规则，适用于沿其轨迹只绕一圈的曲线。
:::

::: check chk:li-reparametrization
1. 设$\boldsymbol{\gamma}$为从$(0, 0)$到$(1, 1)$的线段，且$\mathbf{F}(x, y) = (y^2, x)$。用@ex:li-two-paths求沿从$(1, 1)$到$(0, 0)$的线段的线积分。
2. 沿从$(1, 0)$到$(0, 1)$的线段，对$f(x, y) = x^2$关于弧长的线积分，是否与沿从$(0, 1)$到$(1, 0)$的线段的相同？
3. 设$\boldsymbol{\gamma}$是一条闭合曲线。在同一条闭合曲线上另取一个起点，方向相同，所得的线积分相同。为什么？
:::
