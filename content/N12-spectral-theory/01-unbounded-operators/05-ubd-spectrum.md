---
title: 谱与广义逆
---

对于有界算子，其谱是一个非空紧集（@thm:sptr-closed-bounded，@thm:sptr-nonempty）。对于无界算子，定义相同，但这两个性质都不成立。在$[0, 1]$上的导数，当有一个边界条件时谱为空集，没有边界条件时谱为$\mathbb{C}$。

## 定义

::: definition def:ubd-spectrum (闭算子的谱)
设$A$是$\mathcal{H}$中的一个算子。若$z \in \mathbb{C}$属于解析集$\rho(A)$，则$z - A$是$D(A)$到$\mathcal{H}$上的双射，并且具有有界逆。
$$ R(z) = (z - A)^{-1} \colon \mathcal{H} \to D(A) \subset \mathcal{H} . $$ {#eq:ubd-resolvent}
补集$\sigma(A) = \mathbb{C} \setminus \rho(A)$称为$A$的谱。当$A$是闭算子时，只要逆存在，它就在@prop:ubd-closed-inverse应用于闭算子$z - A$后成为有界的。因此，**闭算子的谱**$A$是所有满足$z - A$不是$D(A)$到$\mathcal{H}$上的双射的$z$的集合。
:::

这里$z - A$是作用在$D(A)$上的算子$x \mapsto z x - A x$。特征值是使得$z - A$不是单射的$z$，算子$\sigma(A)$的点谱、连续谱和残差谱的定义见@def:sptr-parts。

::: proposition prop:ubd-not-closed (不闭合的算子)
如果$\rho(A)$非空，则$A$是闭集。因此，一个不闭的算子具有$\sigma(A) = \mathbb{C}$。
:::

::: proof
设$z \in \rho(A)$。作用在$\mathcal{H}$上的有界算子$R(z)$是闭的，所以它的逆$z - A$的图（就是$R(z)$的图交换坐标）也是闭的。如果$x_n \in D(A)$，$x_n \to x$且$A x_n \to y$，则$(z - A) x_n \to z x - y$，所以$x \in D(A)$和$z x - A x = z x - y$，即$A x = y$。
:::

由@ex:ubd-cc-not-closed可知，$C_c^\infty(0, 1)$上的导数$A_c$满足$\sigma(A_c) = \mathbb{C}$，因为它不是闭的。所以，可闭算子通常借助其闭包来研究。

## 预解式

::: theorem thm:ubd-resolvent-analytic (预解式是解析的)
设$A$为闭合且$w \in \rho(A)$。

1. 如果 $|z - w| < 1 / \lVert R(w) \rVert$，那么 $z \in \rho(A)$ 和
$$ R(z) = \sum_{k=0}^{\infty} (w - z)^k R(w)^{k+1} . $$ {#eq:ubd-resolvent-series}
所以$\rho(A)$是开集，$\sigma(A)$是闭集，而$\lVert R(w) \rVert \ge 1 / \operatorname{dist}(w, \sigma(A))$。
2. 对于$z, w \in \rho(A)$有解析式成立：
$$ R(z) - R(w) = (w - z) R(z) R(w) , $$ {#eq:ubd-resolvent-identity}
和 $R(z) R(w) = R(w) R(z)$。
3. 映射$z \mapsto R(z)$在$\rho(A)$上解析，其导数为$R'(z) = -R(z)^2$。
:::

::: proof
1. 在$D(A)$上，
$$ z - A = (z - w) + (w - A) = \big( I - (w - z) R(w) \big) (w - A) . $$
算子$T = (w - z) R(w)$有界且满足$\lVert T \rVert < 1$，所以$I - T$是$\mathcal{H}$上的双射，其逆为$\sum_k T^k$（由@thm:sptr-closed-bounded应用于$z = 1$得到）。而且$w - A$是$D(A)$到$\mathcal{H}$上的双射。因此$z - A$是$D(A)$到$\mathcal{H}$上的双射，其逆有界，为$R(w) (I - T)^{-1} = \sum_k (w - z)^k R(w)^{k+1}$。以$w$为中心、半径为$1 / \lVert R(w) \rVert$的开圆盘包含于$\rho(A)$中，由此得到它是开集以及关于距离的界。

2. 如同@prop:sptr-resolvent-identity：$R(w)$将$\mathcal{H}$映射到$D(A)$，且$R(z) (z - A) x = x$适用于$x \in D(A)$。所以
$$ R(z) - R(w) = R(z) \big( (w - A) - (z - A) \big) R(w) = (w - z) R(z) R(w) . $$
交换$z$和$w$，得到$R(w) - R(z) = (z - w) R(w) R(z)$；当$z \ne w$时，把两个恒等式相加，得到$R(z) R(w) = R(w) R(z)$。

3. 由@eq:ubd-resolvent-series可知，$R$是关于$z - w$的幂级数，其系数是有界算子，并且在每个$w$附近按范数收敛。其中$(z - w)^1$的系数是$-R(w)^2$。
:::

这个证明不需要对$A$有任何界，因为$w - A$是作为整体求逆的。失效的是 N7 中的界$\lVert R(z) \rVert \le 1/(|z| - \lVert A \rVert)$，正是它使谱有界且非空。

## 三个导数

::: proposition prop:ubd-spectrum-examples (空谱、离散谱和满谱)
对于作用在$L^2(0, 1)$上的@eq:ubd-four-domains算子：

1. $\sigma(A_0) = \varnothing$，且对每一个 $z \in \mathbb{C}$
$$ R(z) f(x) = - \int_0^x e^{z (x - s)} f(s) \, ds . $$ {#eq:ubd-volterra-resolvent}
2. $\sigma(A_{max}) = \mathbb{C}$，且每一个$z$都是特征值，对应的特征向量为$e^{z x}$。
3. $\sigma(A_{per}) = 2 \pi i \mathbb{Z}$，且每一个$2 \pi i k$都是特征值，对应的特征向量为$e^{2 \pi i k x}$。
4. $\sigma(A_c) = \mathbb{C}$.
:::

::: proof
1. 设$f \in L^2(0, 1)$，且设$u = R(z) f$由@eq:ubd-volterra-resolvent给出。则$u(x) = -e^{z x} \int_0^x e^{-z s} f(s) \, ds$关于$u(0) = 0$绝对连续，且由@thm:ldiff-ftc
$$ u'(x) = -f(x) + z u(x) $$
几乎处处成立。所以$u' \in L^2$、$u \in D(A_0)$且$(z - A_0) u = f$。若$(z - A_0) u = 0$且$u \in D(A_0)$，则$(e^{-z x} u)' = 0$，所以$e^{-z x} u$为常数且等于$u(0) = 0$。故$z - A_0$是双射，且$z \in \rho(A_0)$因为$A_0$是闭算子（@ex:ubd-derivative-closed）。

2. 函数$e^{z x}$属于$H^1(0, 1)$且具有$(e^{z x})' = z e^{z x}$，因此$(z - A_{max}) e^{z x} = 0$。

3. 函数$e^{z x}$满足$u(0) = u(1)$当且仅当$e^z = 1$，即$z \in 2 \pi i \mathbb{Z}$。每一个$u' = z u$的解都是$e^{z x}$的倍数，因此这些就是特征值。设$e^z \ne 1$和$f \in L^2(0, 1)$。设$R_0$为第一部分的预解式。$(z - A_{max}) u = f$的解彼此相差$z - A_{max}$的核中的元素，因此它们是满足$u = R_0 f + c e^{z x}$且$c \in \mathbb{C}$的函数。这样的$u$属于$D(A_{per})$当且仅当$u(0) = c$等于$u(1) = (R_0 f)(1) + c e^z$，即当
$$ c (1 - e^z) = (R_0 f)(1) , $$
恰好有一个解$c$。所以$z - A_{per}$是双射，且$z \in \rho(A_{per})$因为$A_{per}$是闭算子。

4. $A_c$不是闭算子（@ex:ubd-cc-not-closed），所以这是@prop:ubd-not-closed。
:::

四个算子仅在定义域上有所不同。条件$u(0) = 0$消去了$A_{max}$的所有特征值，而$u(0) = u(1)$恢复出一个离散集合。@exr:ubd-boundary-spectrum用条件$u(0) = \alpha u(1)$移动这一集合。

## 预解式有多大

$A_0$的谱是空集，但其预解式不小。设$z = a + i b$，设$U$为乘以$e^{i b x}$的乘法算子，它在$L^2(0, 1)$上是酉算子。由@eq:ubd-volterra-resolvent得$R(z) = U R(a) U^{-1}$，所以$\lVert R(z) \rVert$仅依赖于$a = \operatorname{Re} z$。在$a = 0$处，$-R(0)$是Volterra算子$f \mapsto \int_0^x f$（@def:bop-volterra），其范数为$2/\pi$（@ex:bop-volterra-norm）。当$a < 0$时，核函数衰减，范数趋于$0$，速度如$1/|a|$。当$a > 0$时，核函数$e^{a (x - s)}$在角点$x = 1$、$s = 0$处达到$e^{a}$，且
$$ \lVert R(z) \rVert \sim \frac{e^{a}}{2 a} \qquad (a = \operatorname{Re} z \to \infty) , $$ {#eq:ubd-resolvent-growth}
如@exr:ubd-resolvent-norm所示（@fig:ubd-resolvent）。因此$\lVert R(z) \rVert$非常大，尽管谱是空的。对于有界正规算子，以及第四章的自伴算子，有$\lVert R(z) \rVert = 1 / \operatorname{dist}(z, \sigma(A))$。

::: figure fig:ubd-resolvent {fig=n12-ubd-resolvent width=0.85}
$A_0$相对于$a = \operatorname{Re} z$的$R(z)$范数，以对数尺度表示。虚线为$e^{a}/(2a)$和$1/|a|$，点表示Volterra算子的范数$2/\pi$。
:::

::: check chk:ubd-spectrum
1. 为何$\sigma(A) = \mathbb{C}$对每个不可闭算子$A$都成立？
2. 设$A$为闭算子，且$\rho(A) \ne \varnothing$。证明$R(z)$是一对一的，值域为$D(A)$。
3. $\sigma(A_0 + 5)$是什么？即$D(A_0)$上的算子$u \mapsto u' + 5 u$。
:::
