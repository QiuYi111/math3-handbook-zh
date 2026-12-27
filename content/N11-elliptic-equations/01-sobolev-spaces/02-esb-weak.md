---
title: 弱导数
---

## 定义

::: definition def:esb-weak-derivative (弱导数)
设 $u \in L^1_{\mathrm{loc}}(U)$，设 $\alpha$ 为一个多指标。函数 $g \in L^1_{\mathrm{loc}}(U)$ 是 $u$ 关于 $\alpha$ 阶的**弱导数**，记作 $g = \partial^\alpha u$，如果
$$ \int_U u \, \partial^\alpha \varphi \, dx = (-1)^{|\alpha|} \int_U g \, \varphi \, dx \qquad \text{for all } \varphi \in C_c^\infty(U) . $$ {#eq:esb-weak-derivative}
如果弱导数$\partial_i u$存在于$i = 1, \dots, n$，则$\nabla u = (\partial_1 u, \dots, \partial_n u)$。
:::

在N7语言中，函数$u$是一个分布，它始终具有导数$\partial^\alpha u$作为分布（@def:lcvx-derivative）。如果这个分布是函数，则称其具有弱导数。符号与原函数相同。这些事实可立即得出。

- **导数是唯一的。** 两个满足@eq:esb-weak-derivative的函数$g$只在一个零测集（@prop:lcvx-function-determined）上不同。我们不区分它们。
- **经典导数也是弱导数。** 如果$u \in C^k(U)$且$|\alpha| \le k$，那么逐个变量分部积分得到@eq:esb-weak-derivative，因为$\varphi$在$U$的某个紧子集之外为$0$。
- **导数是局部的。** 如果$g = \partial^\alpha u$在$U$上成立，则它在$U$的每个开子集上也成立，因为测试函数更少。
- **求导次序无关紧要。** 如果$\partial^\alpha u$和$\partial^\beta(\partial^\alpha u)$存在，那么后者等于$\partial^{\alpha + \beta} u$。把$\varphi$换成$\partial^\beta \varphi$即得。
- **对光滑程度较低的检验函数也成立。** 如果@eq:esb-weak-derivative对检验函数成立，那么它对$U$中所有$C^{|\alpha|}$类的紧支集函数$\varphi$也成立。事实上，$\varphi * \rho_\varepsilon \to \varphi$，且所有直到该阶的导数都一致收敛，同时支集都包含在同一个紧集内。

::: example ex:esb-abs (函数 $|x|$)
设 $u(x) = |x|$在 $(-1, 1)$上。我们将积分在 $0$处分割，并对每一边分部积分：
$$ \int_{-1}^1 |x| \, \varphi' \, dx = -\int_0^1 \varphi \, dx + \int_{-1}^0 \varphi \, dx = -\int_{-1}^1 \operatorname{sgn}(x) \, \varphi \, dx . $$
在$0$处的边界项为$0$，因为$|x| = 0$那里。所以$u' = \operatorname{sgn}$，具有值$\pm 1$的函数。

没有二阶弱导数。如果$g$是其中一个，那么对所有检验函数都有$\int g \varphi \, dx = -\int \operatorname{sgn}(x) \, \varphi' \, dx = 2 \varphi(0)$。对于在$0$附近为$0$的$\varphi$，这在$(-1, 0)$和$(0, 1)$上几乎处处给出$g = 0$。于是对所有$\varphi$有$2\varphi(0) = 0$，这是错误的。作为分布，$|x|'' = 2\delta$，而$\delta$不是函数。
:::

@fig:esb-weak展示了定义两边作为面积的情况。

::: figure fig:esb-weak {fig=n11-esb-weak width=0.95}
(a) 帽函数 $u(x) = \max(1 - |x|, 0)$ 和一个测试函数 $\varphi$。 (b) 乘积 $u \varphi'$。 (c) 乘积 $u' \varphi$，其弱导数为 $u' = -\operatorname{sgn} x$ 在 $(-1, 1)$ 上。带符号的阴影区域之和为 $0$。
:::

## 光滑函数

设$u \in L^1_{\mathrm{loc}}(U)$和$V \Subset U$，设$\varepsilon$小于从$V$到$\mathbb{R}^n \setminus U$的距离的一半。对于$x \in V$的卷积
$$ u_\varepsilon(x) = (u * \rho_\varepsilon)(x) = \int_{B_\varepsilon(x)} u(y) \, \rho_\varepsilon(x - y) \, dy $$
只需知道$u$在$U$中的值。我们可以将$u = 0$置于$U$的一个紧致子集之外，然后@thm:lcvx-mollifier-density说明$u_\varepsilon$在$V$上是光滑的。

::: lemma lem:esb-mollify (一个光滑化函数的导数)
如果$u$在$U$上具有弱导数$\partial^\alpha u$，则$\partial^\alpha u_\varepsilon = (\partial^\alpha u) * \rho_\varepsilon$在$V$上成立。
:::

::: proof
修正 $x \in V$。函数 $y \mapsto \rho_\varepsilon(x - y)$是定义在 $U$上的检验函数，且 $\partial_y^\alpha [\rho_\varepsilon(x - y)] = (-1)^{|\alpha|} (\partial^\alpha \rho_\varepsilon)(x - y)$。因此 @eq:esb-weak-derivative成立。
$$ \partial^\alpha u_\varepsilon(x) = \int_U u(y) \, (\partial^\alpha \rho_\varepsilon)(x - y) \, dy = \int_U \partial^\alpha u(y) \, \rho_\varepsilon(x - y) \, dy . $$
:::

关于弱导数的大多数事实都来自这个引理：先对光滑函数证明它们，然后令 $\varepsilon \to 0$。

::: proposition prop:esb-constant (梯度为零)
设$U$连通，且$u \in L^1_{\mathrm{loc}}(U)$具有弱梯度$\nabla u = 0$。则存在常数$c$，使得$u = c$几乎处处在$U$上成立。
:::

在流形 $B \Subset U$ 上，光滑函数 $u_\varepsilon$ 的梯度为 $0$，因此它们是常数，并在 $L^1(B)$ 中收敛到 $u$。@exr:esb-constant 完成证明。

## 康托函数

一个几乎处处可导的函数不一定具有弱导数。函数@pit:esb-almost存在跳跃。下一个例子是连续的。

::: example ex:esb-cantor (连续，几乎处处平坦)
Cantor 函数 $c$ 在 $(0, 1)$ 上是连续且递增的，从 $0$ 到 $1$，且在构造 Cantor 集时被移除的每个区间上保持常数。这些区间总长度为 $1$，因此在 @prop:ldiff-cantor 意义下几乎处处成立（$c' = 0$）。

假设$c$存在弱导数$g$。在每个被去掉的区间上，$c$为常数，因此在这些区间上$g = 0$成立。故$g = 0$几乎处处在$(0, 1)$上成立，且由@prop:esb-constant可知$c$为常数。这与事实不符。所以$c$不存在弱导数，其经典导数无法描述其增长。
:::

在维度$1$中，N6理论完全回答了这个问题。定义在有界区间上的函数在$L^1$处具有弱导数，当且仅当它几乎处处与一个绝对连续函数一致（@thm:ldiff-ftc和@exr:esb-interval）。在高维情况下，具有弱导数在$L^p$的函数在几乎所有的与坐标轴平行的线上是绝对连续的（@exr:esb-lines）。但函数不一定连续，下一节将展示这一点。

::: check chk:esb-weak
1. $u(x) = |x|^{1/2}$在$(-1, 1)$上是否有弱导数？以及在$u(x) = |x|^{-1/2}$上呢？
2. 设$u(x, y) = f(x)$在单位正方形上，其中$f$是分段函数，当$x < \frac12$时取值为$f = 0$，当$x > \frac12$时取值为$f = 1$。下列哪些项$\partial_1 u$、$\partial_2 u$和$\partial_1 \partial_2 u$存在作为弱导数？
3. 兰兰在@ex:esb-cantor的证明中，何时使用了被移除的区间总长度为$1$这一条件？
:::
