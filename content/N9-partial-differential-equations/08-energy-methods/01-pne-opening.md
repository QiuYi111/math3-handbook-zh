---
title: 一个恒等式
---

## 相乘并分部积分

设 $w$ 在 $\bar U \times [0, T]$ 上属于 $C^2$ 类。乘积法则给出 $\operatorname{div}(w \nabla w) = w \, \Delta w + |\nabla w|^2$ 和 $\operatorname{div}(w_t \nabla w) = w_t \, \Delta w + \partial_t \, \tfrac12 |\nabla w|^2$。我们在 $U$ 上积分。$t$ 中的导数可以移到积分号前，因为被积函数及其导数在紧集 @thm:mct-parameter-derivative 上连续。散度定理给出
$$ \int_U |\nabla w|^2 \, dx = -\int_U w \, \Delta w \, dx + \int_{\partial U} w \, \partial_\nu w \, dS , $$ {#eq:pne-by-u}
$$ \frac{d}{dt} \, \frac12 \int_U |\nabla w|^2 \, dx = -\int_U w_t \, \Delta w \, dx + \int_{\partial U} w_t \, \partial_\nu w \, dS . $$ {#eq:pne-by-ut}
第一行对每个时刻都是一个恒等式，对只依赖于 $x$ 的函数也成立。现在代入各方程。对于拉普拉斯方程、热方程 $w_t = \Delta w$ 和波动方程 $w_{tt} = \Delta w$ 的解，我们依次得到：
$$ \int_U |\nabla w|^2 \, dx = \int_{\partial U} w \, \partial_\nu w \, dS , $$ {#eq:pne-laplace-energy}
$$ \frac{d}{dt} \, \frac12 \int_U w^2 \, dx = -\int_U |\nabla w|^2 \, dx + \int_{\partial U} w \, \partial_\nu w \, dS , $$ {#eq:pne-heat-energy}
$$ \frac{d}{dt} \, \frac12 \int_U \big( w_t^2 + |\nabla w|^2 \big) \, dx = \int_{\partial U} w_t \, \partial_\nu w \, dS . $$ {#eq:pne-wave-energy}
对于热方程，左边是 $\int_U w \, w_t \, dx = \int_U w \, \Delta w \, dx$。对于波动方程，左边是 $\int_U w_t w_{tt} \, dx$ 加上 @eq:pne-by-ut 的左边，而 $w_t \, \Delta w$ 的积分相互抵消。

$\partial U$的积分是$0$，如果$w = 0$在$\partial U$上对所有$t$成立，且也在$\partial_\nu w = 0$处成立。剩下的部分有符号。

::: definition def:pne-energy-method (能量法) {lean="none: an informal description of a method, not a definition to state"}
**能量法**把微分方程乘以未知函数，或乘以它关于 $t$ 的导数，或乘以方程中的其他表达式。然后分部积分，并根据剩余积分的正负号得出结论。
:::

对于唯一性，取两个具有相同数据的解之差 $w$。方程是线性的，所以 $w$ 满足数据为 $0$ 的方程。如果 $w = 0$ 在 $\partial U$ 上成立，那么对拉普拉斯方程，$\int |\nabla w|^2$ 等于 $0$。对于热方程，$\frac12 \int w^2$ 不会增大；对于波动方程，$\frac12 \int (w_t^2 + |\nabla w|^2)$ 保持不变。在三种情形下都可推出 $w = 0$。

能量法能看到的信息比最大值原理少：它只能给出 $w$ 的积分的界，而不能给出函数值的界。但它不需要比较函数，对法向导数的处理和函数值一样容易，而且适用于没有最大值原理的波动方程。

::: example ex:pne-first (一种形状，两种能量)
设 $U = (0, 1)$。函数 $e^{-\pi^2 t} \sin \pi x$ 满足热方程，并且 $\frac12 \int_0^1 u^2 \, dx = \frac14 e^{-2\pi^2 t}$。这个导数是 $-\frac{\pi^2}{2} e^{-2\pi^2 t}$，这正是 $-\int_0^1 u_x^2 \, dx$，如 @eq:pne-heat-energy 所述。函数 $\cos \pi t \, \sin \pi x$ 满足波动方程。它在每个时刻的能量都是 $\frac{\pi^2}{4} ( \sin^2 \pi t + \cos^2 \pi t ) = \frac{\pi^2}{4}$。
:::

::: pitfall pit:pne-boundary (边界可以供给能量)
函数 $u = x^2 + 2t$ 在 $(0, 1)$ 上满足热方程，并且 $\int_0^1 u^2 \, dx$ 会增大。$x = 1$ 处的边界积分是 $u \, u_x = 2(1 + 2t)$，热量从这里进入。在说能量会减少之前，先看看边界项。
:::

::: check chk:pne-opening
1. 除了$w = 0$和$\partial_\nu w = 0$之外，哪些边界条件能使@eq:pne-heat-energy中的边界积分至多为$0$？
2. 设 $w_t = \Delta w - w$ 在 $U$ 上成立，且在 $\partial U$ 上满足 $w = 0$。那么 $\frac12 \int_U w^2 \, dx$ 的导数是多少？
3. 对单位圆盘上的 $w = xy$，计算 @eq:pne-laplace-energy 的两边。
:::
