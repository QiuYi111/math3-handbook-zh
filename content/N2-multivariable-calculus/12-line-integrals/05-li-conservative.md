---
title: 保守场
---

本节讨论哪些场是梯度场。每个梯度场都满足一个偏导数检验；在没有孔的开集上，满足检验的场都是梯度场。下一节给出一个有孔的集合上的例子：这个场满足检验，却不是梯度场。

## 势函数与路径无关

::: definition def:conservative-field (保守场)
设$U \subseteq \mathbb{R}^n$为开集，$\mathbf{F} \colon U \to \mathbb{R}^n$连续。若存在$C^1$类函数$f \colon U \to \mathbb{R}$，使$\nabla f = \mathbf{F}$在$U$上成立，则称$\mathbf{F}$为**保守场**。这样的函数$f$称为$\mathbf{F}$的**势函数**，简称势。也称$\mathbf{F}$为梯度场。
:::

::: lean def:conservative-field
:::

若$f$是势函数，则对每个常数$c$，$f + c$也是势函数。在路径连通的开集上，没有别的势函数。若$f$与$g$都是势函数，则$\nabla(f - g) = \mathbf{0}$；由@thm:gradient-theorem可知，$f - g$在$U$内每条分段光滑曲线的两端取相同的值。下面的引理给出连接任意两点的这样的曲线。

::: lemma lem:li-polygonal (折线路径)
设$U \subseteq \mathbb{R}^n$是开集且路径连通。则$U$中任意两点可由$U$内的有限条线段组成的折线连接。
:::

::: proof
设$\mathbf{p}, \mathbf{q} \in U$，$\boldsymbol{\gamma} \colon [0, 1] \to U$是从$\mathbf{p}$到$\mathbf{q}$的路径（@def:path-connected）。设$S$是所有满足下列条件的$s \in [0, 1]$的集合：$\boldsymbol{\gamma}(s)$与$\mathbf{p}$可由$U$内的折线路径相连。则$0 \in S$。设$s^* = \sup S$。

点$\boldsymbol{\gamma}(s^*)$位于开集$U$内，因此存在一个球$B = B(\boldsymbol{\gamma}(s^*), r)$包含于$U$中。由于$\boldsymbol{\gamma}$是连续的，存在$\delta > 0$，使得对所有$s \in [0, 1]$满足$|s - s^*| < \delta$时都有$\boldsymbol{\gamma}(s) \in B$。由上确界定义可知，存在$s_1 \in S$使得$s_1 > s^* - \delta$成立，因此$\boldsymbol{\gamma}(s_1) \in B$成立。现在设$s \in [0, 1]$满足$|s - s^*| < \delta$。沿从$\mathbf{p}$到$\boldsymbol{\gamma}(s_1)$的折线路径前进，再沿从$\boldsymbol{\gamma}(s_1)$到$\boldsymbol{\gamma}(s)$的线段前进。该线段位于球$B$内，因为球是凸集，故也位于$U$内。所以$s \in S$成立。

若$s^* < 1$，则$S$中存在大于$s^*$的点，这是不可能的。因此$s^* = 1$，再用$s = 1$作同样的论证可得$1 \in S$。所以$\mathbf{q} = \boldsymbol{\gamma}(1)$与$\mathbf{p}$可由$U$内的折线路径相连。
:::

::: lean lem:li-polygonal
:::

一个在$\mathbf{F}$上的场在$U$上具有路径无关的线积分，当且仅当对于$U$内的任意两条分段光滑曲线$\boldsymbol{\gamma}_1$和$\boldsymbol{\gamma}_2$，其起点和终点相同，有$\int_{\boldsymbol{\gamma}_1} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r}$。

::: theorem thm:conservative-iff-path-independent (保守场与路径无关性) {lean="none: this library has only that statement 1 gives the statements 2 and 3, for curves of class C^1, not the converse"}
设$U \subseteq \mathbb{R}^n$是开集且路径连通，$\mathbf{F} \colon U \to \mathbb{R}^n$是连续函数。下列三个命题等价。

1. $\mathbf{F}$是保守场。
2. $\mathbf{F}$在$U$上的线积分与路径无关。
3. 对$U$中每条闭的分段光滑曲线$\boldsymbol{\gamma}$，$\oint_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = 0$。
:::

::: proof
1 推出 2。由@thm:gradient-theorem即得：两个积分都等于$f(\text{end}) - f(\text{start})$。

2 推出 3。一条闭合曲线 $\boldsymbol{\gamma}$ 从 $\mathbf{p}$ 到 $\mathbf{p}$ 的端点与在 $\mathbf{p}$ 处的常值曲线相同，后者的速度为 $\mathbf{0}$。因此其线积分等于 0。

3 推出 2。设$\boldsymbol{\gamma}_1$和$\boldsymbol{\gamma}_2$都从$\mathbf{p}$到$\mathbf{q}$。首尾相接得到的曲线$\boldsymbol{\gamma}_1 + (-\boldsymbol{\gamma}_2)$是闭曲线。由@prop:li-rules和@thm:line-integral-reparametrization，它的线积分为$\int_{\boldsymbol{\gamma}_1} \mathbf{F} \cdot d\mathbf{r} - \int_{\boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r}$，而由 3 知它等于 0。

2 推出 1。固定一点$\mathbf{x}_0 \in U$。对$\mathbf{x} \in U$，令
$$ f(\mathbf{x}) = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} , $$ {#eq:li-potential-path}
其中$\boldsymbol{\gamma}$是$U$内从$\mathbf{x}_0$到$\mathbf{x}$的任意一条分段光滑曲线。由@lem:li-polygonal，这样的曲线存在；由 2，此值不依赖于曲线的选取。下面证明$\partial f / \partial x_i = F_i$。

设$\mathbf{x} \in U$，选$r > 0$使$B(\mathbf{x}, r) \subseteq U$。对$0 < |h| < r$，线段$\boldsymbol{\sigma}(t) = \mathbf{x} + t h \mathbf{e}_i$（$0 \le t \le 1$）位于球内。从$\mathbf{x}_0$到$\mathbf{x}$的曲线再接上$\boldsymbol{\sigma}$，是从$\mathbf{x}_0$到$\mathbf{x} + h\mathbf{e}_i$的曲线。所以
$$ f(\mathbf{x} + h \mathbf{e}_i) - f(\mathbf{x}) = \int_{\boldsymbol{\sigma}} \mathbf{F} \cdot d\mathbf{r} = \int_0^1 \mathbf{F}(\mathbf{x} + t h \mathbf{e}_i) \cdot h \mathbf{e}_i \, dt = h \int_0^1 F_i(\mathbf{x} + t h \mathbf{e}_i) \, dt . $$
设 $\varepsilon > 0$。由于 $F_i$在 $\mathbf{x}$处连续，存在 $\delta \in (0, r)$，使得对 $\lVert \mathbf{y} - \mathbf{x} \rVert < \delta$有 $|F_i(\mathbf{y}) - F_i(\mathbf{x})| < \varepsilon$。对于 $0 < |h| < \delta$我们得到
$$ \Big| \frac{f(\mathbf{x} + h\mathbf{e}_i) - f(\mathbf{x})}{h} - F_i(\mathbf{x}) \Big| = \Big| \int_0^1 \big( F_i(\mathbf{x} + t h \mathbf{e}_i) - F_i(\mathbf{x}) \big) \, dt \Big| \le \varepsilon . $$
所以$\partial f / \partial x_i (\mathbf{x}) = F_i(\mathbf{x})$。$f$的偏导数连续，因此$f$属于$C^1$类（@def:class-c1-rn），且$\nabla f = \mathbf{F}$。
:::

「2 推出 1」的证明就是多元情形的第一基本定理（@thm:ftc-first）的证明。@fig:li-path-independence对比了线积分与路径无关的场和与路径有关的场。

::: figure fig:li-path-independence {fig=n2-path-independence width=0.9}
从$O = (0, 0)$到$P = (1, 2)$的两条曲线：线段$\boldsymbol{\gamma}_1$，以及先沿$x$轴走到$(1, 0)$、再向上的路径$\boldsymbol{\gamma}_2$。左图$\mathbf{F} = (y, x)$，$xy$的梯度，两条线积分都是$2$。右图$\mathbf{F} = (-y, x)$，沿$\boldsymbol{\gamma}_1$的线积分是$0$，沿$\boldsymbol{\gamma}_2$的线积分是$2$。
:::

## 偏导数检验

若$\mathbf{F} = \nabla f$属于$C^1$类，则$f$属于$C^2$类，由施瓦茨定理（@thm:schwarz）得
$$ \frac{\partial F_j}{\partial x_i} = \frac{\partial^2 f}{\partial x_i \, \partial x_j} = \frac{\partial^2 f}{\partial x_j \, \partial x_i} = \frac{\partial F_i}{\partial x_j} . $$
这个检验不需要知道$f$就能用。

::: definition def:closed-field (闭场)
设$U \subseteq \mathbb{R}^n$为开集。若如下条件成立，则称$C^1$类的向量场$\mathbf{F} \colon U \to \mathbb{R}^n$为**闭场**：
$$ \frac{\partial F_i}{\partial x_j} = \frac{\partial F_j}{\partial x_i} \quad \text{on } U \text{ for all } i, j . $$ {#eq:li-closed}
在平面中，取$\mathbf{F} = (P, Q)$时，条件是$\partial P / \partial y = \partial Q / \partial x$。
:::

::: lean def:closed-field
:::

::: proposition prop:li-conservative-closed (保守场是闭场。)
$C^1$类的保守场是闭场。
:::

::: proof
这是得到@def:closed-field之前的计算。
:::

::: lean prop:li-conservative-closed
:::

“闭”这一名称来自微分形式的语言。微分形式在N3中引入，它与闭集毫无关系。在$\mathbb{R}^3$中，取$\mathbf{F} = (P, Q, R)$时，有三个条件：$\partial P / \partial y = \partial Q / \partial x$、$\partial P / \partial z = \partial R / \partial x$和$\partial Q / \partial z = \partial R / \partial y$。

::: example ex:li-test (运用检验法)
旋转场$(-y, x)$满足$\partial P / \partial y = -1$和$\partial Q / \partial x = 1$。它不是闭场，因此不是保守场。这与@fig:li-path-independence以及在@ex:li-circle中圆周上$2\pi$的值一致。

$\mathbf{F}(x, y, z) = (yz, \, xz + 2y, \, xy)$在$\mathbb{R}^3$上的场是闭场：$\partial P / \partial y = z = \partial Q / \partial x$，$\partial P / \partial z = y = \partial R / \partial x$和$\partial Q / \partial z = x = \partial R / \partial y$。为求势函数，对$P$关于$x$积分：$f = xyz + g(y, z)$。然后$\partial f / \partial y = xz + \partial g / \partial y$必须是$xz + 2y$，所以$g = y^2 + k(z)$。然后$\partial f / \partial z = xy + k'(z)$必须是$xy$，所以$k$是常数。因此$f(x, y, z) = xyz + y^2$是一个势函数。
:::

## 星形集

@prop:li-conservative-closed的逆命题在无洞的集合上成立。这类集合中最简单的是下面这一类。

::: definition def:star-shaped (星形集)
若对每个$\mathbf{x} \in U$，从$\mathbf{c}$到$\mathbf{x}$的线段都在$U$中，则称集合$U \subseteq \mathbb{R}^n$关于点$\mathbf{c} \in U$是**星形的**。
:::

::: lean def:star-shaped
:::

凸集关于其中每一点都是星形的。因此，球、长方体和$\mathbb{R}^n$都是星形的。去掉一条射线的平面，例如$\mathbb{R}^2 \setminus \{(x, 0) : x \le 0\}$，关于$(1, 0)$是星形的，但不是凸集。圆环不是星形的（@fig:li-star-shaped）。

::: figure fig:li-star-shaped {fig=n2-star-shaped width=0.85}
(a) 五角星内部关于其中心$\mathbf{c}$是星形的：从$\mathbf{c}$到五角星上每一点的线段都留在五角星内。但它不是凸集。(b) 圆环不是星形的。对圆环上的每一点$\mathbf{c}$，孔的另一侧都有一点$\mathbf{x}$，从$\mathbf{c}$到$\mathbf{x}$的线段会穿过孔。
:::

逆命题的证明对从$\mathbf{c}$出发的线段积分关于终点求导。终点是变量，但不是积分变量。

::: lemma lem:li-differentiate-under (积分号下求导) {lean="none: the proof needs a bound of the partial derivative near each point from its continuity, and it is long"}
设$V \subseteq \mathbb{R}^n$是开集，$\varphi \colon [0, 1] \times V \to \mathbb{R}$连续。假设$\mathbf{x} \in V$关于第$i$个坐标的偏导数$\partial \varphi / \partial x_i$在$[0, 1] \times V$上存在且连续。则$h(\mathbf{x}) = \int_0^1 \varphi(t, \mathbf{x}) \, dt$有偏导数
$$ \frac{\partial h}{\partial x_i}(\mathbf{x}) = \int_0^1 \frac{\partial \varphi}{\partial x_i}(t, \mathbf{x}) \, dt , $$ {#eq:li-differentiate-under}
并且它是$\mathbf{x}$在$V$上的连续函数。
:::

::: proof
固定$\mathbf{x} \in V$，取$r > 0$，使以$\mathbf{x}$为球心、半径为$r$的闭球$\bar B$包含于$V$中。集合$K = [0, 1] \times \bar B$在$\mathbb{R}^{n+1}$中是闭且有界的，因此由@thm:uniform-continuity-rn，$\psi = \partial \varphi / \partial x_i$在$K$上一致连续。令$\varepsilon > 0$。存在$\delta \in (0, r)$，使得对所有$t \in [0, 1]$和满足$\lVert \mathbf{y} - \mathbf{x} \rVert < \delta$的所有$\mathbf{y}$，都有$|\psi(t, \mathbf{y}) - \psi(t, \mathbf{x})| < \varepsilon$。这个$\delta$与$t$无关。

设$0 < |s| < \delta$，并固定$t$。函数$u \mapsto \varphi(t, \mathbf{x} + u \mathbf{e}_i)$在包含$0$和$s$的区间上可导，导数为$\psi(t, \mathbf{x} + u \mathbf{e}_i)$。由中值定理（@thm:mean-value），在0与$s$之间存在数$u$，使得
$$ \frac{\varphi(t, \mathbf{x} + s\mathbf{e}_i) - \varphi(t, \mathbf{x})}{s} = \psi(t, \mathbf{x} + u \mathbf{e}_i) . $$
由于$|u| < \delta$，右边与$\psi(t, \mathbf{x})$的差小于$\varepsilon$。这对每个$t$都成立。左边与$\psi(t, \mathbf{x})$关于$t$连续，因此可对$[0, 1]$积分，得到
$$ \Big| \frac{h(\mathbf{x} + s\mathbf{e}_i) - h(\mathbf{x})}{s} - \int_0^1 \psi(t, \mathbf{x}) \, dt \Big| \le \varepsilon . $$
这就证明了@eq:li-differentiate-under。关于连续性，由$\delta$的同一取法，当$\lVert \mathbf{y} - \mathbf{x} \rVert < \delta$时，$\big| \int_0^1 \psi(t, \mathbf{y}) \, dt - \int_0^1 \psi(t, \mathbf{x}) \, dt \big| \le \varepsilon$。
:::

::: theorem thm:poincare-lemma (星形集上的闭场) {lean="none: the proof needs differentiation under the integral, which this library has not stated yet"}
设$U \subseteq \mathbb{R}^n$是开集且关于$\mathbf{c}$星形，$\mathbf{F} \colon U \to \mathbb{R}^n$是闭场。则$\mathbf{F}$是保守场，且
$$ f(\mathbf{x}) = \int_0^1 \mathbf{F}\big( \mathbf{c} + t(\mathbf{x} - \mathbf{c}) \big) \cdot (\mathbf{x} - \mathbf{c}) \, dt $$ {#eq:li-poincare}
是一个势函数。它是$\mathbf{F}$沿从$\mathbf{c}$到$\mathbf{x}$的线段的线积分。
:::

::: proof
经过平移，可取$\mathbf{c} = \mathbf{0}$。则对$\mathbf{x} \in U$和$0 \le t \le 1$，有$t\mathbf{x} \in U$，且
$$ f(\mathbf{x}) = \int_0^1 \varphi(t, \mathbf{x}) \, dt , \qquad \varphi(t, \mathbf{x}) = \sum_{j=1}^n F_j(t\mathbf{x}) \, x_j . $$
函数$\varphi$在$[0, 1] \times U$上连续。由链式法则和乘积法则，它关于$x_i$的偏导数为
$$ \frac{\partial \varphi}{\partial x_i}(t, \mathbf{x}) = \sum_{j=1}^n t \, \frac{\partial F_j}{\partial x_i}(t\mathbf{x}) \, x_j + F_i(t\mathbf{x}) , $$
它在$[0, 1] \times U$上连续。现在利用$\mathbf{F}$是闭场：$\partial F_j / \partial x_i = \partial F_i / \partial x_j$。所以
$$ \frac{\partial \varphi}{\partial x_i}(t, \mathbf{x}) = F_i(t\mathbf{x}) + t \sum_{j=1}^n \frac{\partial F_i}{\partial x_j}(t\mathbf{x}) \, x_j = \frac{d}{dt} \big( t \, F_i(t\mathbf{x}) \big) , $$
其中最后一步是对$t$使用乘积法则和链式法则。由@lem:li-differentiate-under及第二基本定理（@thm:ftc-second），
$$ \frac{\partial f}{\partial x_i}(\mathbf{x}) = \int_0^1 \frac{d}{dt} \big( t \, F_i(t\mathbf{x}) \big) \, dt = 1 \cdot F_i(\mathbf{x}) - 0 \cdot F_i(\mathbf{0}) = F_i(\mathbf{x}) . $$
引理还说明这些偏导数连续。因此$f$是$C^1$类函数，且$\nabla f = \mathbf{F}$。
:::

这个定理是庞加莱引理的一个特例。对于@ex:li-test中的场，取$\mathbf{c} = \mathbf{0}$代入@eq:li-poincare可得
$$ f(x, y, z) = \int_0^1 \big( t^2 yz \cdot x + (t^2 xz + 2ty) \cdot y + t^2 xy \cdot z \big) \, dt = xyz + y^2 , $$
同一个势函数。

::: pitfall pit:li-closed-not-enough
如果集合不是星形的，闭场不一定是保守场。下一节的角度场在$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上是闭场，但它沿单位圆的线积分是$2\pi$，不是0。所以在得出“闭，所以保守”之前，要检查集合。
:::

::: check chk:li-conservative
1. $(e^y, \, x e^y + 1)$在$\mathbb{R}^2$上是否保守？若是，请找出其势函数。
2. $(x^2 y, \, x y^2)$在$\mathbb{R}^2$上是否保守？
3. 集合$\{(x, y) : y > x^2\}$是否是星形的？是否是凸集？
:::
