---
title: 梯子算符
---

**量子谐振子**是$H = -\frac{d^2}{dx^2} + x^2$，先在$\mathcal{S}(\mathbb{R})$上定义。在$\mathcal{S}(\mathbb{R})$上定义
$$ a = \frac{1}{\sqrt 2} \Big( x + \frac{d}{dx} \Big) , \qquad a^* = \frac{1}{\sqrt 2} \Big( x - \frac{d}{dx} \Big) . $$ {#eq:schr-ladder}
两个算子都把$\mathcal{S}(\mathbb{R})$映射到自身，分部积分给出：对任意$f, g \in \mathcal{S}(\mathbb{R})$，有$\langle a f, g \rangle = \langle f, a^* g \rangle$。算子$a$是**湮灭算子**，$a^*$是**产生算子**；它们合称升降算子。N8 用到了@eq:uncp-ladder中的配对$C, D$，这组算子对经过尺度变换后就是同一组。

::: proposition prop:schr-ladder (梯子算符)
在$\mathcal{S}(\mathbb{R})$上，关于$[a, a^*] = a a^* - a^* a$：

1. $[a, a^*] = 1$;
2. $H = 2 a^* a + 1 = 2 a a^* - 1$;
3. $H a^* = a^* (H + 2)$ 和 $H a = a (H - 2)$。
:::

::: proof
对于$f \in \mathcal{S}(\mathbb{R})$，
$$ 2 a a^* f = (x + \tfrac{d}{dx})(x f - f') = x^2 f - x f' + f + x f' - f'' = -f'' + x^2 f + f , $$
$$ 2 a^* a f = (x - \tfrac{d}{dx})(x f + f') = x^2 f + x f' - f - x f' - f'' = -f'' + x^2 f - f . $$
差值得到第一部分，每一条线给出第二部分的一种形式。对于第三部分，第一部分和第二部分给出$H a^* = 2 a^* (a a^*) + a^* = 2 a^* (a^* a + 1) + a^* = a^* (H + 2)$，以及$H a = (2 a a^* - 1) a = a (2 a^* a - 1) = a (H - 2)$。
:::

第三部分是梯子：如果$H f = \lambda f$，那么$H a^* f = (\lambda + 2) a^* f$和$H a f = (\lambda - 2) a f$。向下必须停止，因为$\langle f, H f \rangle = \lVert f' \rVert^2 + \lVert x f \rVert^2 > 0$对$f \ne 0$成立。它停在具有$a \varphi_0 = 0$的函数上，即$\varphi_0' = -x \varphi_0$，所以$\varphi_0(x) = \pi^{-1/4} e^{-x^2/2}$，经$\int e^{-x^2} \, dx = \sqrt\pi$归一化。向上，设
$$ \varphi_n = \frac{1}{\sqrt{n!}} (a^*)^n \varphi_0 , \qquad n \ge 0 . $$ {#eq:schr-phi}
然后 $a^* \varphi_n = \sqrt{n+1} \, \varphi_{n+1}$ 由定义，且 $a \varphi_n = \sqrt n \, \varphi_{n-1}$ 由归纳法：由第1部分，
$$ a \varphi_{n+1} = \frac{(a^* a + 1) \varphi_n}{\sqrt{n+1}} = \frac{\sqrt n \, a^* \varphi_{n-1} + \varphi_n}{\sqrt{n+1}} = \sqrt{n+1} \, \varphi_n . $$
所以 $H \varphi_n = (2 a^* a + 1) \varphi_n = (2n + 1) \varphi_n$，以及 $\lVert \varphi_{n+1} \rVert^2 = \langle \varphi_n, a a^* \varphi_n \rangle / (n + 1) = \lVert \varphi_n \rVert^2$。对称矩阵 $H$的不同特征值对应的特征向量是正交的，因此 $\varphi_n$是标准正交的。由 @eq:plch-hermite-step可知，$(x - \frac{d}{dx})(H_n(x) e^{-x^2/2}) = H_{n+1}(x) e^{-x^2/2}$成立，对于 N8 阶的埃尔米特多项式 $H_n$，所以
$$ \varphi_n(x) = \big( 2^n n! \sqrt\pi \big)^{-1/2} H_n(x) \, e^{-x^2/2} . $$ {#eq:schr-hermite}
这些埃尔米特函数不是$h_n$的@def:plch-hermite，后者属于$e^{-\pi x^2}$。@fig:schr-ladder展示了它们的等值线。

::: figure fig:schr-ladder {fig=n12-schr-ladder width=0.95}
势能 $x^2$，能级 $2n + 1$ 位于 $n = 0, \ldots, 4$，在每一能级上，厄米函数 $\varphi_n$ 如图所示，按比例绘制在其上方。右侧的箭头表示 $a^*$，它将能级提升 $2$；$a$ 则将其降低；$a$ 将 $\varphi_0$ 映射到 $0$。
:::

::: example ex:schr-first-hermite (前三个埃尔米特函数)
由$\varphi_0 = \pi^{-1/4} e^{-x^2/2}$和$\varphi_0' = -x \varphi_0$得$\varphi_1 = a^* \varphi_0 = \frac{1}{\sqrt 2} (x \varphi_0 + x \varphi_0) = \sqrt 2 \, x \varphi_0$。接着$(x - \frac{d}{dx})(x \varphi_0) = x^2 \varphi_0 - \varphi_0 + x^2 \varphi_0 = (2x^2 - 1) \varphi_0$，所以
$$ \varphi_1(x) = \frac{\sqrt 2 \, x}{\pi^{1/4}} e^{-x^2/2} , \qquad \varphi_2(x) = \frac{a^* \varphi_1}{\sqrt 2} = \frac{2x^2 - 1}{\sqrt 2 \, \pi^{1/4}} e^{-x^2/2} . $$
它们与@eq:schr-hermite中关于$H_1 = 2x$和$H_2 = 4x^2 - 2$的内容一致。
:::

N8 表明谱中没有其他元素。设 $(V f)(y) = (2\pi)^{-1/4} f(y / \sqrt{2\pi})$。代换 $y = \sqrt{2\pi} \, x$ 表明 $V$ 在 $L^2(\mathbb{R})$ 上是酉算子，并把 $\mathcal{S}(\mathbb{R})$ 映到自身。对于 $A = -\frac{d^2}{dx^2} + 4\pi^2 x^2$，即由 @prop:uncp-oscillator 和 @prop:spub-oscillator 构成的算子，链式法则给出 $V A V^{-1} = 2\pi H$ 在 $\mathcal{S}(\mathbb{R})$ 上成立。由@def:plch-hermite知，$V e_n$ 是 $H_n(y) e^{-y^2/2}$ 的正倍数，且为单位向量，因此 $V e_n = \varphi_n$。

::: corollary cor:schr-oscillator-spectrum (振子的谱)
$\bar H$是 $H$ 在 $\mathcal{S}(\mathbb{R})$ 上的闭包，它是自伴的。$\varphi_n$构成 $L^2(\mathbb{R})$ 的一组正交归一基，$\bar H \varphi_n = (2n + 1) \varphi_n$，并且
$$ \sigma(\bar H) = \{ 2n + 1 : n \ge 0 \} , $$
每个特征值都是单重的。对于博雷尔函数 $f$，$f(\bar H) u = \sum_{n \ge 0} f(2n + 1) \langle \varphi_n, u \rangle \varphi_n$ 定义在 $D(f(\bar H)) = \{ u : \sum_n |f(2n + 1)|^2 |\langle \varphi_n, u \rangle|^2 < \infty \}$ 上。
:::

::: proof
$V$将$A$在$\mathcal{S}(\mathbb{R})$上的图形映射到$2\pi H$的图形上，因此也将闭包相互映射，且$\bar H = (2\pi)^{-1} V \bar A V^{-1}$。由@prop:spub-oscillator可知，$\bar A$是自伴算子，其特征向量为$e_n$，特征值为$2\pi(2n + 1)$，具有匹配谱和函数演算；$V$将其传递过去，伴随$V e_n = \varphi_n$。$\varphi_n$构成一组基，因为$e_n$构成基（@thm:plch-hermite-basis）。$2n + 1$的特征向量与每一个满足$m \ne n$的$\varphi_m$正交，因此它是$\varphi_n$的倍数。
:::

在量子力学中，$2n + 1$是第$n$态的能量，而$a^*$增加了一个能量量子$2$。

::: check chk:schr-ladder
1. 证明 $x \varphi_n = \frac{1}{\sqrt 2} \big( \sqrt n \, \varphi_{n-1} + \sqrt{n+1} \, \varphi_{n+1} \big)$。
2. 为什么 $L^2(\mathbb{R})$ 中没有非零的 $f \ne 0$ 满足 $a^* f = 0$？
:::
