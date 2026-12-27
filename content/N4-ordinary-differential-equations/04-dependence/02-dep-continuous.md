---
title: 连续依赖
---

N3 证明了初值问题的解在初值和右端函数发生微小变化时，其变化也仅是微小的（@thm:cmap-dependence）。该证明需要在整个条带区域上满足利普希茨条件。第3章的系统仅在紧集上满足利普希茨条件，且其解可能在有限时间内停止。本节证明了具有更精确界限@cor:dep-gronwall-affine的估计，并进一步证明了第3章的流在某个开集上是连续的。

## 两个方程，两个起点

设$U \subseteq \mathbb{R} \times \mathbb{R}^n$为开集，且$\mathbf{f}$与$\mathbf{g}$在$U$上连续。我们将$\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$的一个解与$\mathbf{y}' = \mathbf{g}(t, \mathbf{y})$的一个解进行比较。第二个方程是第一个方程的误差模型。例如，数值方法求解的是一个略有不同的方程，如@sec:dep-one-step所示。

::: theorem thm:dep-continuous (对数据的连续依赖)
设$J$是区间，且$t_0 \in J$，设$\mathbf{x}, \mathbf{y} \colon J \to \mathbb{R}^n$满足$\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$和$\mathbf{y}' = \mathbf{g}(t, \mathbf{y})$。设$D \subseteq U$包含$\mathbf{x}$和$\mathbf{y}$的图像，并设$L > 0$和$\varepsilon \ge 0$是数，使得
$$ \lVert \mathbf{f}(t, \mathbf{u}) - \mathbf{f}(t, \mathbf{v}) \rVert \le L \lVert \mathbf{u} - \mathbf{v} \rVert \quad \text{and} \quad \lVert \mathbf{f}(t, \mathbf{v}) - \mathbf{g}(t, \mathbf{v}) \rVert \le \varepsilon $$
对所有$(t, \mathbf{u}), (t, \mathbf{v}) \in D$成立。则对所有$t \in J$有
$$ \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \le \lVert \mathbf{x}(t_0) - \mathbf{y}(t_0) \rVert \, e^{L|t - t_0|} + \frac{\varepsilon}{L} \big( e^{L|t - t_0|} - 1 \big) . $$ {#eq:dep-continuous}
:::

::: proof
先设$t \ge t_0$，再令$u(s) = \lVert \mathbf{x}(s) - \mathbf{y}(s) \rVert$。对两个解使用积分方程@eq:exu-integral，得到
$$ \mathbf{x}(s) - \mathbf{y}(s) = \mathbf{x}(t_0) - \mathbf{y}(t_0) + \int_{t_0}^{s} \big( \mathbf{f}(r, \mathbf{x}(r)) - \mathbf{f}(r, \mathbf{y}(r)) \big) \, dr + \int_{t_0}^{s} \big( \mathbf{f}(r, \mathbf{y}(r)) - \mathbf{g}(r, \mathbf{y}(r)) \big) \, dr . $$
点$(r, \mathbf{x}(r))$和$(r, \mathbf{y}(r))$位于$D$中。因此，第一个被积函数的范数至多为$L u(r)$，第二个至多为$\varepsilon$，且
$$ u(s) \le u(t_0) + \int_{t_0}^{s} \big( L u(r) + \varepsilon \big) \, dr \qquad (t_0 \le s \le t) . $$
在$[t_0, t]$上应用@cor:dep-gronwall-affine，在$s = t$处得到@eq:dep-continuous。

当$t < t_0$时，倒转时间。映射$\tilde{\mathbf{x}}(s) = \mathbf{x}(-s)$和$\tilde{\mathbf{y}}(s) = \mathbf{y}(-s)$在$-J$上分别满足$\tilde{\mathbf{x}}' = -\mathbf{f}(-s, \tilde{\mathbf{x}})$和$\tilde{\mathbf{y}}' = -\mathbf{g}(-s, \tilde{\mathbf{y}})$。新的右端函数在反射集合上满足同样的两个不等式，常数仍为$L$和$\varepsilon$。对第一部分在时间$-t > -t_0$应用，得到以$e^{L(t_0 - t)}$表示的界。
:::

::: lean thm:dep-continuous
:::

有两个特殊情形值得起个名字。当$\mathbf{g} = \mathbf{f}$时，可取$\varepsilon = 0$，同一个方程的两个解满足
$$ \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \le \lVert \mathbf{x}(t_0) - \mathbf{y}(t_0) \rVert \, e^{L|t - t_0|} . $$ {#eq:dep-two-starts}
当$\mathbf{x}(t_0) = \mathbf{y}(t_0)$时，只剩第二项：场中的误差$\varepsilon$使解的误差至多为$\varepsilon (e^{L|t - t_0|} - 1)/L$。当$L|t - t_0|$较小时，这大约是$\varepsilon |t - t_0|$，即常数漂移产生的误差。N3给出的界是$\big( \lVert \mathbf{x}(t_0) - \mathbf{y}(t_0) \rVert + \varepsilon (t - t_0) \big) e^{L(t - t_0)}$。由于$e^{Lx} - 1 = \int_0^x L e^{Ls} \, ds \le L x e^{Lx}$，界@eq:dep-continuous绝不会更大。

常数$L$只需在两个解经过的集合$D$上成立，且$D$不必是凸集。但定理要求事先知道两个解的图像，而我们通常只知道其中一个。下一部分的引理会补上这一点。

@fig:dep-tube展示了该定理对方程$y' = \sin y + \cos t$的应用，其中$L = 1$。五个解从长度为$0.2$的区间出发，@eq:dep-two-starts把它们保持在一个以中间解为中心的管状区域内，管的宽度按$0.2 e^t$增长。实际的差距先略有增大，随后缩小。这个界只考虑了最大速率的增长。

::: figure fig:dep-tube {fig=n4-dep-tube width=0.55}
方程$y' = \sin y + \cos t$在$[0, 2]$上满足$y(0) = 0.4, 0.45, \dots, 0.6$的五个解，以及由@eq:dep-two-starts（其中$L = 1$）得到的管状区域$|y - y_{\text{mid}}(t)| \le 0.1 e^t$。五个值的差距从$0.2$增大到$t = 0.6$附近的约$0.27$，然后在$t = 2$处降到约$0.10$，而管的宽度增大到$0.2 e^2 \approx 1.48$。
:::

这里的管太宽了。这个界在每个点都用了最大的增长速率，但解们大部分时间处在$\partial f / \partial y = \cos y < 0$的地方，在那里它们彼此靠近。@sec:dep-variational的变分方程给出了实际的速率。

## 起点相近的解会保持靠近

经过$\boldsymbol{\xi}$的解在某个紧区间$[t_0, t_1]$上存在。问题是，经过附近点的解是否也在同一区间上存在。它们不一定能在更长的区间上存在。对于$x' = x^2$，起始点为$x(0) = 1$的解在$[0, 1)$上存在，而对于每一个$\eta > 1$，起始点为$x(0) = \eta$的解在$1/\eta < 1$处终止（@ex:exu-flow-quadratic）。但在最大区间内的每个紧子区间上，所有起始点相近的解都存在。

::: lemma lem:dep-near (起点相近的解能存在多久)
设$\mathbf{f}$在$U$上连续，且关于$\mathbf{x}$局部利普希茨，设$\mathbf{x}$在$[t_0, t_1]$上满足$\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$，其中$\mathbf{x}(t_0) = \boldsymbol{\xi}$。则存在数$\delta > 0$和$L$，有如下性质：对每个满足$\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \delta$的$\boldsymbol{\eta}$，满足$\mathbf{y}(t_0) = \boldsymbol{\eta}$的最大解$\mathbf{y}$在$[t_0, t_1]$上存在，且
$$ \lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L(t - t_0)} \qquad (t_0 \le t \le t_1) . $$
在$t_0$左侧的区间$[t_1, t_0]$上同样成立，此时$e^{L(t_0 - t)}$。
:::

::: proof
对$r > 0$，令$K_r$为满足$t_0 \le t \le t_1$和$\lVert \mathbf{z} - \mathbf{x}(t) \rVert \le r$的点$(t, \mathbf{z})$的集合。它有界且闭，因此是紧集。当$r = 0$时，它是$\mathbf{x}$的图像，是$U$的紧子集。我们断言，对某个$r > 0$有$K_r \subseteq U$。若不是，则存在满足$s_k \in [t_0, t_1]$和$\lVert \mathbf{z}_k - \mathbf{x}(s_k) \rVert \le 1/k$的点$(s_k, \mathbf{z}_k) \notin U$。$(s_k)$的一个子列收敛到一点$s^* \in [t_0, t_1]$，沿该子列由$\mathbf{x}$的连续性有$\mathbf{z}_k \to \mathbf{x}(s^*)$。由于$U$的补集是闭集，可得$(s^*, \mathbf{x}(s^*)) \notin U$。这与$\mathbf{x}$的图像位于$U$中矛盾。

固定这样的一个$r$。由@lem:exu-compact-lipschitz，存在$L > 0$，在$K_r$上满足$\lVert \mathbf{f}(t, \mathbf{u}) - \mathbf{f}(t, \mathbf{v}) \rVert \le L \lVert \mathbf{u} - \mathbf{v} \rVert$。令$\delta = r e^{-L(t_1 - t_0)}$，令$\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \delta$，并令$\mathbf{y}$是满足$\mathbf{y}(t_0) = \boldsymbol{\eta}$的最大解，其区间右端点为$\omega_+$。令$\tau$为所有满足以下条件的时刻$s < \min(t_1, \omega_+)$的上确界：对一切$t \in [t_0, s]$都有$\lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert < r$。在$[t_0, \tau)$上，$\mathbf{x}$和$\mathbf{y}$的图像位于$K_r$中，对$D = K_r$应用@eq:dep-two-starts得到
$$ \lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L(t - t_0)} < \delta e^{L(t_1 - t_0)} = r . $$ {#eq:dep-near-bound}
若$\omega_+ \le t_1$，则$\tau = \omega_+$，否则严格界$\tau$与$\mathbf{y} - \mathbf{x}$的连续性将导致更大的$s$。于是函数$\mathbf{y}$在区间$[t_0, \omega_+)$上的图像保留在紧集$K_r$中，这与@thm:exu-blowup矛盾。故$\omega_+ > t_1$成立。同样的论证可得$\tau = t_1$，且@eq:dep-near-bound在$[t_0, t_1)$上成立，并由连续性在$t_1$处成立。

对于位于$t_0$左侧的区间，将此方法应用于反向方程$\mathbf{x}' = -\mathbf{f}(-t, \mathbf{x})$。
:::

## 流是连续的

现在设$\mathbf{f} \colon W \to \mathbb{R}^n$在开集$W \subseteq \mathbb{R}^n$上局部利普希茨连续，其流$\varphi$在@def:exu-flow的集合$\Omega$上定义。第三章留下了两个未解答的问题：$\Omega$是否为开集，以及$\varphi$是否在其上连续？该引理给出了两者的答案。

::: proposition prop:dep-flow-continuous (流是连续的)
集合$\Omega$在$\mathbb{R} \times W$中是开集，且流$(t, \boldsymbol{\xi}) \mapsto \varphi_t(\boldsymbol{\xi})$在$\Omega$上连续。
:::

::: proof
设$(t, \boldsymbol{\xi}) \in \Omega$。最大区间$J(\boldsymbol{\xi})$是开区间，包含$0$和$t$，因此它包含一个区间$[t_-, t_+]$，满足$t_- < \min(0, t)$和$t_+ > \max(0, t)$。由@lem:dep-near在$[0, t_+]$上和在$[t_-, 0]$上可得数$\delta > 0$和$L$，使得当$\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \delta$时，区间$J(\boldsymbol{\eta})$包含$[t_-, t_+]$，且
$$ \lVert \varphi_s(\boldsymbol{\eta}) - \varphi_s(\boldsymbol{\xi}) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L|s|} \qquad (t_- \le s \le t_+) . $$
所以开集$(t_-, t_+) \times B(\boldsymbol{\xi}, \delta)$包含$(t, \boldsymbol{\xi})$，并且包含于$\Omega$之中。这就证明了$\Omega$是开集。对于此集合中的$(s, \boldsymbol{\eta})$，
$$ \lVert \varphi_s(\boldsymbol{\eta}) - \varphi_t(\boldsymbol{\xi}) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L \max(|t_-|, t_+)} + \lVert \varphi_s(\boldsymbol{\xi}) - \varphi_t(\boldsymbol{\xi}) \rVert . $$
当$\boldsymbol{\eta}$接近$\boldsymbol{\xi}$时，第一项很小。当$s$接近$t$时，第二项也很小，因为解$s \mapsto \varphi_s(\boldsymbol{\xi})$关于时间是连续的。
:::

特别地，每个时间-$t$映射$\varphi_t$都定义在开集$W_t = \{ \boldsymbol{\xi} : t \in J(\boldsymbol{\xi}) \}$上，并且在该开集上连续。根据@thm:exu-flow，它将$W_t$一一映射到$W_{-t}$，其反函数为$\varphi_{-t}$，该反函数也连续。因此，每个时间-$t$映射都是两个开集之间的同胚。对于$x' = x^2$，$W_t = (-\infty, 1/t)$成立，其中$t > 0$是开集，正如命题所述。

在时间的每个紧致区间上连续性成立，但常数依赖于该区间。对于$x' = x$，流动是$\varphi_t(\xi) = \xi e^t$，两个初始点相距$d$，在时间$t$时相距$d e^t$。数$\delta = \varepsilon e^{-T}$使距离始终保持在$\varepsilon$以下，直到时间$T$，但没有$\delta$对所有$T$都成立。连续性是关于固定时间的陈述，而@sec:dep-sensitive在长时间后会返回。

## 参数

设$P \subseteq \mathbb{R}^m$为开集，考虑
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}, \boldsymbol{\mu}) , \qquad \mathbf{x}(t_0) = \boldsymbol{\xi} , $$ {#eq:dep-parameter-system}
其中$\mathbf{f}$在开集$V \subseteq \mathbb{R} \times \mathbb{R}^n \times P$上连续，并且在$(\mathbf{x}, \boldsymbol{\mu})$上局部利普希茨连续。设$\mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu})$为最大解。其技巧是将参数视为一个额外的未知量，且该量保持不变。

::: proposition prop:dep-parameters (对参数的依赖性)
设$\mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu})$在$[t_0, t_1]$上存在。则存在一个$\delta > 0$，使得对$\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert + \lVert \boldsymbol{\nu} - \boldsymbol{\mu} \rVert < \delta$，解$\mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu})$在$[t_0, t_1]$上存在，且$\mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu}) \to \mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu})$在$t \in [t_0, t_1]$上关于$(\boldsymbol{\eta}, \boldsymbol{\nu}) \to (\boldsymbol{\xi}, \boldsymbol{\mu})$一致成立。
:::

::: proof
这个系统
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}, \mathbf{m}) , \qquad \mathbf{m}' = \mathbf{0} $$
对于未知数$(\mathbf{x}, \mathbf{m})$在$\mathbb{R}^{n + m}$中的问题，其右端函数是连续的，并且在$(\mathbf{x}, \mathbf{m})$上局部利普希茨连续。其满足初值$(\boldsymbol{\eta}, \boldsymbol{\nu})$的解为$(\mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu}), \boldsymbol{\nu})$，因为$\mathbf{m}$恒等于$\boldsymbol{\nu}$。在$\mathbb{R}^{n + m}$上使用范数$\lVert \mathbf{x} \rVert + \lVert \mathbf{m} \rVert$，并对此系统应用@lem:dep-near。由此得到在$[t_0, t_1]$上的存在性以及界$\lVert \mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu}) - \mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu}) \rVert \le \big( \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert + \lVert \boldsymbol{\nu} - \boldsymbol{\mu} \rVert \big) e^{L(t_1 - t_0)}$。
:::

同样的技巧消除了右端中的时间。对于未知量$(\tau, \mathbf{x})$，自治系统$\tau' = 1$、$\mathbf{x}' = \mathbf{f}(\tau, \mathbf{x})$在初值$(t_0, \boldsymbol{\xi})$下的解为$(t_0 + t, \mathbf{x}(t_0 + t))$。它的流一次性包含所有初始时刻的解。要使该系统的流连续，需要向量场关于$(\tau, \mathbf{x})$局部利普希茨，这在$\mathbf{f}$为类$C^1$时成立。于是@prop:dep-flow-continuous说明解连续依赖于$(t, t_0, \boldsymbol{\xi})$，且这三个量一起变化。

::: example ex:dep-parameter-growth (增长速率)
对于$x' = \mu x$、$x(0) = \xi$，解是$x(t; \xi, \mu) = \xi e^{\mu t}$。正如命题所述，它关于$(t, \xi, \mu)$连续。取$\xi = 1$时，$\mu = 1$中$0.01$的误差会使$x(t)$改变约$0.01\, t e^t$：在$t = 1$处约改变$0.03$，在$t = 5$处约改变$7.4$。在较长的区间上，参数的微小误差会导致解的很大误差，而$e^t$前面的因子$t$是@sec:dep-differentiable中久期项的第一个迹象。
:::

::: check chk:dep-continuous
1. 设$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的两个解，其利普希茨常数为$L = 2$，初始距离为$10^{-6}$。求它们到$t = 3$时距离的上界。
2. 向量场$\mathbf{g}$与$\mathbf{f}$之差至多为$10^{-3}$，且$L = 1$。两个解从同一点出发。求它们到$t = 2$时距离的上界。
3. 为什么@lem:dep-near需要最大区间内部的紧区间$[t_0, t_1]$？
:::
