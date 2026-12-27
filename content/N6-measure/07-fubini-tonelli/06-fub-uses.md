---
title: 用途
---

把数写成积分再交换顺序，许多计算就会变得简单。本节给出三个这样的例子。

## 分层公式

@fig:fub-layer-cake画出了$f(x) = |\sin \pi x|$在$[0, 2]$下方的区域。用竖直线切割，$x$处的切口长度为$f(x)$。用水平线切割，高度$t$处的切口是集合$\{f > t\}$，当$0 \le t \le 1$时是两个区间，总长为$\lambda(t) = 2 - \frac{4}{\pi} \arcsin t$。两种方法给出相同的面积$\frac{4}{\pi}$：$\int_0^2 |\sin \pi x| \, dx = \frac{4}{\pi}$，以及$\int_0^1 \lambda(t) \, dt = 2 - \frac{4}{\pi}\big(\frac{\pi}{2} - 1\big) = \frac{4}{\pi}$。

::: figure fig:fub-layer-cake {fig=n6-fub-layer-cake width=0.95}
左：函数$f(x) = |\sin \pi x|$在$[0, 2]$下方的区域，$x = 0.3$处的竖直切口长度为$f(0.3)$；高度$t = 0.6$处的水平切口是$x$轴上两个区间的集合$\{f > 0.6\}$。右：函数$\lambda(t) = m\{f > t\} = 2 - \frac{4}{\pi} \arcsin t$。它下方的面积同样是$\frac{4}{\pi}$。
:::

::: proposition prop:fub-layer-cake (分层公式)
设$\mu$为σ-有限的，且$f : X \to [0, \infty]$可测。则
$$ \int_X f \, d\mu = \int_0^\infty \mu\{f > t\} \, dt . $$ {#eq:fub-layer-cake}
:::

::: proof
对每个$x$，$f(x) = \int_0^\infty \mathbf{1}_{\{t < f(x)\}} \, dt$。集合$\{(x, t) : f(x) > t\}$属于$\mathcal{A} \otimes \mathcal{B}([0, \infty))$，因为$(x, t) \mapsto f(x) - t$在$f < \infty$处可测，且$\{f = \infty\} \times [0, \infty)$是矩形。对$\mu \otimes m$应用 Tonelli 定理交换顺序：
$$ \int_X f \, d\mu = \int_X \int_0^\infty \mathbf{1}_{\{f(x) > t\}} \, dt \, d\mu(x) = \int_0^\infty \mu\{f > t\} \, dt . $$
:::

我们称@eq:fub-layer-cake为**分层公式**：位于$f$下方的区域是由一系列层堆叠而成，高度为$t$的层其面积为$\mu\{f > t\} \, dt$。

将$|f|$代入$f$，右边变为$\int_0^\infty \lambda_f(t) \, dt$，是$\lambda_f$关于@prop:mfn-distribution-function的函数。因此，$|f|$的积分仅取决于空间中位于每一水平线之上的部分的大小。

## 卷积

::: definition def:fub-convolution (卷积)
设$f$和$g$在$\mathbb{R}^n$上可积。函数$f$与$g$的**卷积**是
$$ (f * g)(x) = \int_{\mathbb{R}^n} f(x - y) \, g(y) \, dy $$
在每个$x$处，若积分绝对收敛。
:::

例如，设$f = g = \mathbf{1}_{[0, 1]}$在$\mathbb{R}$上。则$(f * g)(x) = m([0, 1] \cap [x - 1, x])$是帐篷函数，从$0$处的$x = 0$上升到$1$处的$x = 1$，再下降至$0$处的$x = 2$。其积分值为$1 = \int f \int g$。在P1中，同一公式给出了两个独立变量之和的密度（@thm:convolution-density）。

::: proposition prop:fub-convolution-l1
设$f$和$g$在$\mathbb{R}^n$上可积。则对几乎每个$x$，$(f * g)(x)$绝对收敛，$f * g$可积，且
$$ \int |f * g| \le \int |f| \int |g|, \qquad \int f * g = \int f \int g . $$ {#eq:fub-convolution}
:::

::: proof
设$f = 0$（当$|f| = \infty$时），对$g$也同样处理。然后修改零测集上的$f$和$g$，使它们为 Borel 可测函数；@prop:mfn-borel-version的证明在$\mathbb{R}^n$上与在$\mathbb{R}$上同样成立。这不改变任何点处的$f * g$。映射$(x, y) \mapsto x - y$连续，因此$(x, y) \mapsto f(x - y) g(y)$在$\mathbb{R}^{2n}$上 Borel 可测，从而关于乘积测度@prop:fub-borel-plane可测。由 Tonelli 定理和平移不变性（@prop:lint-translation），
$$ \int \int |f(x - y)| \, |g(y)| \, dx \, dy = \int |g(y)| \Big( \int |f(x - y)| \, dx \Big) dy = \int |f| \int |g| < \infty . $$
所以该函数在$\mathbb{R}^{2n}$上可积。Fubini 定理给出其余部分：$y$中的内积分对几乎每个$x$绝对收敛，换序积分得到$\int f * g = \int f \int g$。不等式由$|f * g(x)| \le \int |f(x - y)| \, |g(y)| \, dy$得出。
:::

## $e^{-x^2}$的积分

::: example ex:fub-gaussian
设 $I = \int_0^\infty e^{-x^2} \, dx$。则
$$ I^2 = \int_0^\infty \int_0^\infty e^{-x^2 - y^2} \, dy \, dx . $$
固定$x > 0$，在内层积分中令$y = xs$，其中$dy = x \, ds$：
$$ I^2 = \int_0^\infty \int_0^\infty x e^{-x^2 (1 + s^2)} \, ds \, dx . $$
被积函数为正，因此可以使用托内利定理改变积分顺序。$x$中的内层积分现在是初等的：
$$ I^2 = \int_0^\infty \Big[ -\frac{e^{-x^2 (1 + s^2)}}{2(1 + s^2)} \Big]_{x=0}^{\infty} ds = \int_0^\infty \frac{ds}{2(1 + s^2)} = \frac{\pi}{4} . $$
所以$I = \frac{\sqrt{\pi}}{2}$和$\int_{-\infty}^\infty e^{-x^2} \, dx = \sqrt{\pi}$。仅使用了直线上的代换。第11章给出了使用极坐标的标准证明。
:::

::: check chk:fub-uses
1. 使用@eq:fub-layer-cake由$m\{x \in [0, 1] : x^2 > t\}$求出$\int_0^1 x^2 \, dx$。
2. 求 $\mathbf{1}_{[0, 1]} * \mathbf{1}_{[0, 2]}$ 并验证 @eq:fub-convolution。
3. 在@ex:fub-gaussian中，哪里用到了被积函数为正这一条件？
:::
