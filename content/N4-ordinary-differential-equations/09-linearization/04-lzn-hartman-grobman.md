---
title: 哈特曼-格罗布曼定理
---

@thm:lzn-attracting涵盖所有特征值实部均为负的平衡点。哈特曼-格罗布曼定理涵盖所有特征值不在虚轴上的平衡点。在这样的平衡点附近，非线性流是线性流的连续变形。该变形将轨道映射到轨道，并保持时间方向，但不一定光滑。

## 双曲平衡点

::: definition def:lzn-hyperbolic (双曲平衡点)
$\mathbf{p}$ 是 @eq:lzn-system 的一个平衡点，当且仅当 $D\mathbf{f}(\mathbf{p})$ 的所有特征值的实部都不为 $0$ 时，该平衡点是**双曲平衡点**。
:::

::: lean def:lzn-hyperbolic
:::

所以在平面上，鞍点、节点和焦点是双曲的，而中心点和具有零特征值的平衡点则不是。设 $A = D\mathbf{f}(\mathbf{p})$ 为双曲的。稳定子空间 $E^s$ 是所有具有负实部特征值的广义特征子空间（@def:jor-generalized-eigenspace）的和，而不稳定子空间 $E^u$ 是具有正实部特征值的广义特征子空间的和。对于一对复特征值，取广义特征向量的实部和虚部，因此这两个子空间都是实子空间。由 @thm:jor-decomposition 知，它们在 $A$ 下不变。
$$ \mathbb{R}^n = E^s \oplus E^u . $$
在$E^s$中，$A$的所有特征值实部为负，因此$e^{tA}\mathbf{y} \to \mathbf{0}$与$t \to \infty$对$\mathbf{y} \in E^s$成立。在$E^u$中，所有特征值实部为正，且$e^{tA}\mathbf{y} \to \mathbf{0}$与$t \to -\infty$成立。$\mathbf{y}' = A\mathbf{y}$的每一个其他解在时间的两个方向上均无界。在平面内的鞍点处，$E^s$和$E^u$是两条特征向量线。

## 拓扑共轭

“看起来像”的正确概念是，将两个平衡点附近的流动，在连续坐标变换下进行比较。

::: definition def:lzn-conjugate (拓扑共轭)
设$\varphi_t$为$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的流动，$\psi_t$为$\mathbf{y}' = \mathbf{g}(\mathbf{y})$的流动，平衡点为$\mathbf{p}$和$\mathbf{q}$。在$\mathbf{p}$和$\mathbf{q}$附近的一个**拓扑共轭**是定义在$\mathbf{p}$和$\mathbf{q}$的开邻域$U$与$V$之间的同胚映射$\mathbf{h} \colon U \to V$，满足$\mathbf{h}(\mathbf{p}) = \mathbf{q}$。
$$ \mathbf{h}(\varphi_t(\mathbf{x})) = \psi_t(\mathbf{h}(\mathbf{x})) $$ {#eq:lzn-conjugacy}
对所有$\mathbf{x} \in U$和所有$t$，如果在$0$与$t$之间的所有$s$都满足$\varphi_s(\mathbf{x}) \in U$，那么该条件成立。此时这两个平衡点**拓扑共轭**。
:::

::: lean def:lzn-conjugate
:::

该条件说明 $\mathbf{h}$ 将 $U$ 内每个轨道的片段映射到 $V$ 内一个轨道的片段，且对应时间相同。因此，$\mathbf{h}$ 将平衡点映射到平衡点，将周期轨道映射到周期轨道，且 $U$ 中趋于 $\mathbf{p}$ 的解映射到趋于 $\mathbf{q}$ 的解。在一维情况下，这种共轭关系可以明确写出。

::: proposition prop:lzn-one-dimension (直线上的平衡点)
设$f$在开区间上属于类$C^1$，且满足$f(p) = 0$与$a = f'(p) \ne 0$。则$p$作为$x' = f(x)$的平衡点，与$0$作为$y' = a y$的平衡点在拓扑上共轭。
:::

::: proof
设 $a < 0$；情形 $a > 0$可通过将两个方程中的时间反向得到。选择 $\delta > 0$使得 $f < 0$在 $(p, p + \delta]$上成立，且 $f > 0$在 $[p - \delta, p)$上成立，以及 $|f(s)| \le 2|a| \, |s - p|$在 $[p - \delta, p + \delta]$上成立。这在 $f(s) = a(s - p) + o(s - p)$的情况下是可能的。对于 $x \in (p, p + \delta]$，设
$$ T(x) = \int_{p + \delta}^{x} \frac{ds}{f(s)} . $$
被积函数为负，且$x < p + \delta$，所以$T(x) \ge 0$。$T$连续且严格递减，$T(p + \delta) = 0$，且当$x \to p$时$T(x) \ge \frac{1}{2|a|} \ln \frac{\delta}{x - p} \to \infty$。由@thm:foe-phase-line可知，从$(p, p + \delta]$出发的解始终留在该区间内，并且递减。沿该解$\frac{d}{dt} T(x(t)) = x'(t)/f(x(t)) = 1$，所以
$$ T(\varphi_t(x)) = T(x) + t $$
只要解保持在$(p, p + \delta]$：$T$是從$p + \delta$到$x$所需的时间。设$h(x) = \delta e^{a T(x)}$在$(p, p + \delta]$上。它将这个区间连续且单调地映射到$(0, \delta]$，并且
$$ h(\varphi_t(x)) = \delta e^{a T(x) + a t} = e^{a t} h(x) . $$
在$[p - \delta, p)$上定义$h(x) = -\delta e^{a T_-(x)}$，以$T_-(x) = \int_{p - \delta}^x ds / f(s)$的方式，且令$h(p) = 0$。则$h$是从$[p - \delta, p + \delta]$到$[-\delta, \delta]$的递增双射，且在$p$处连续，因为$T(x) \to \infty$，所以是同胚。在其限制于开区间$U = (p - \delta, p + \delta)$时，满足@eq:lzn-conjugacy与$\psi_t(y) = e^{at} y$。
:::

## 定理

::: theorem thm:lzn-hartman-grobman (Hartman-Grobman 定理)
设$\mathbf{f}$在开集$W \subseteq \mathbb{R}^n$上是$C^1$类的，且$\mathbf{p}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的一个双曲平衡点，满足$A = D\mathbf{f}(\mathbf{p})$。那么，作为$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的平衡点，$\mathbf{p}$与作为线性化$\mathbf{y}' = A\mathbf{y}$的平衡点的$\mathbf{0}$拓扑共轭。
:::

我们不给出证明，证明见@teschl2012第9.3节，它沿用了@hartman1960和@grobman1959。其思路如下。写出$\mathbf{f}(\mathbf{p} + \mathbf{y}) = A\mathbf{y} + \mathbf{r}(\mathbf{y})$，在小球外把$\mathbf{r}$替换为一个全局利普希茨常数很小的函数。新系统在$\mathbf{p}$附近与原系统一致，并有全局流。它的时间$1$映射是$e^{A} + \mathbf{F}$，其中$\mathbf{F}$有界且利普希茨常数很小，而$e^A$没有模为$1$的特征值。我们要找$\mathbf{h} = I + \mathbf{u}$，其中$\mathbf{u}$是有界连续函数，且$\mathbf{h} \circ (e^A + \mathbf{F}) = e^A \circ \mathbf{h}$成立。把$\mathbf{u}$分解为它在$E^s$和$E^u$中的部分，就把它变成不动点方程。由收缩原理@thm:cmap-banach，可在有界连续函数空间中求解，如同@prop:lzn-planar-saddle的证明。再做一次平均，就能使$\mathbf{h}$共轭整个流，而不只是时间$1$映射。@exr:lzn-hartman-paper给出了整个论证。

## 共轭保持的内容

共轭把趋向于$\mathbf{p}$的解映射为趋向于$\mathbf{0}$的解，把离开邻域的解映射为离开邻域的解。因此，在双曲平衡点附近，线性化决定了：

1. 附近的所有解是否趋近于$\mathbf{p}$（所有实部为负），或全部远离（所有实部为正），或部分趋近于$\mathbf{p}$而部分远离（实部符号不同），以及
2. 点集的维度，其解趋向于$\mathbf{p}$当$t \to \infty$或当$t \to -\infty$时。这些是$E^s$和$E^u$在同胚映射下的像，因此是维度为$\dim E^s$和$\dim E^u$的拓扑流形。

共轭会遗忘同胚可以弯曲的一切。稳定结点与稳定焦点拓扑共轭：映射$\mathbf{y} \mapsto R(\theta(|\mathbf{y}|))\mathbf{y}$把每个圆周旋转一个依赖于半径的角度，从而把螺线拉直，@exr:lzn-sinks-conjugate实现了这一点。趋近的速率也丢失了。在一维情况下，$x' = -x$与$x' = -2x$由$h(x) = x |x|$共轭，因为$h(e^{-t} x) = e^{-2t} h(x)$。$h$的逆在$0$处不可微，也不存在可微且其逆也可微的共轭，因为它在$0$处的导数会把速率$-1$变成速率$-2$。两个光滑系统可能只能通过非微分同胚的同胚共轭，所以该定理一般不能改进为光滑共轭。

## 一个例子

这个系统
$$ x' = -x , \qquad y' = y + x^2 $$ {#eq:lzn-quadratic-saddle}
具有单一平衡点$\mathbf{0}$，其特征值为$A = \operatorname{diag}(-1, 1)$，这是一个鞍点。可以求解：$x = x_0 e^{-t}$，线性方程$y' = y + x_0^2 e^{-2t}$给出
$$ y(t) = \Big( y_0 + \frac{x_0^2}{3} \Big) e^{t} - \frac{x_0^2}{3} e^{-2t} . $$
其解在$t \to \infty$时趋于$\mathbf{0}$，当且仅当$y_0 = -x_0^2/3$，即在抛物线$y = -x^2/3$上。其解在$t \to -\infty$时趋于$\mathbf{0}$，当且仅当$x_0 = 0$，即在$y$轴上。映射
$$ \mathbf{h}(x, y) = \Big( x , \; y + \frac{x^2}{3} \Big) $$
是平面的一个同胚，实际上是光滑的，且逆映射也光滑，并满足$u = x$、$v = y + x^2/3$，
$$ u' = -x = -u , \qquad v' = y + x^2 - \frac{2x^2}{3} = v . $$
因此，$\mathbf{h}$将@eq:lzn-quadratic-saddle的流动变为线性化的流动，遍及整个平面。它把抛物线拉直为$u$轴。@fig:lzn-conjugacy展示了线性相图及其在$\mathbf{h}^{-1}$下的像。

::: figure fig:lzn-conjugacy {fig=n4-lzn-conjugacy width=0.8}
左图：线性鞍点$u' = -u$、$v' = v$，带有网格和一些轨道。右图：同一网格和轨道在$\mathbf{h}^{-1}(u, v) = (u, v - u^2/3)$下的像，即@eq:lzn-quadratic-saddle的轨道。$u$轴变为抛物线$y = -x^2/3$（突出显示），即解趋于鞍点的所有点的集合。
:::

::: check chk:lzn-hartman-grobman
1. 对于@eq:lzn-pendulum且$c = 0$的阻尼摆，哪些平衡点是双曲的？
2. $x' = -x$的原点是否与$x' = -x^3$的原点共轭？$x' = -x$的原点是否与$x' = x$的原点共轭？
3. 求$A = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$的$E^s$和$E^u$。
:::
