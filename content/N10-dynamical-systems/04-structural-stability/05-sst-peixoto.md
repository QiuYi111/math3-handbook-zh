---
title: 平面上的流动
---

对流动而言，问题与映射相同，但“动力学相同”的含义变了。本节给出正确的概念，说明平面流动不稳定的两种方式，并陈述安德罗诺夫、庞特里亚金和佩索托的定理。

## 流的等价性

流的共轭，如 @def:lzn-conjugate 中那样，保持时间不变。它把经过 $x$、在时间 $t$ 的解映为经过 $h(x)$、在时间 $t$ 的解。因此它保持周期轨道的周期。向量场的小改变会改变这些周期，所以只要流有周期轨道，就不可能在共轭意义下稳定。正确的概念忽略时间，只保留轨道及其方向。若同胚 $h$ 把第一个流的每条轨道映为第二个流的某条轨道，并保持时间方向，则称这两个流*拓扑等价*。

等价映射把平衡点映为平衡点，因为平衡点是单点轨道；也把周期轨道映为周期轨道，因为周期轨道是闭曲线轨道。它保持@def:pbt-omega-limit的极限集：$h(\omega(x)) = \omega(h(x))$和$h(\alpha(x)) = \alpha(h(x))$，因为$h$把轨道的前半段映到像轨道的前半段。对于向量场$X$和$Y$，$d_1(X, Y)$是它们函数值之间以及导数之间的最大距离，如@def:sst-c1-distance中所定义；在闭曲面上，它由覆盖该曲面的有限个坐标卡来度量。设$X$是平面紧区域或闭曲面上的向量场。如果存在一个$\varepsilon > 0$，使得每个满足$d_1(X, Y) < \varepsilon$的$C^1$场$Y$的流都与$X$的流拓扑等价，则称它是结构稳定的。

## 鞍点连接

::: definition def:sst-saddle-connection (鞍点连接)
平面流中一条位于鞍点$p$的不稳定流形内、同时又位于鞍点$q$的稳定流形内的轨道称为**鞍点连接**。当$p = q$时，它是同宿轨道。
:::

鞍结的$\alpha$-极限和$\omega$-极限都是鞍点，因此一个等价映射将其映为一条鞍结。

::: proposition prop:sst-saddle-connection (鞍连接断裂)
对每个$\varepsilon \in \mathbb{R}$，系统
$$ x' = 1 - x^2 , \qquad y' = xy + \varepsilon $$ {#eq:sst-connection-system}
恰有两个平衡点，即鞍点$(-1, \varepsilon)$和$(1, -\varepsilon)$。当$\varepsilon = 0$时，线段$\{ (x, 0) : -1 < x < 1 \}$是一条鞍连接。当$\varepsilon \ne 0$时，该系统没有鞍连接，其流与$\varepsilon = 0$时的流不拓扑等价。
:::

::: proof
平衡点具有 $x = \pm 1$，然后是 $y = \mp \varepsilon$。在 $(-1, \varepsilon)$处，雅可比矩阵为 $\left(\begin{smallmatrix} 2 & 0 \\ \varepsilon & -1 \end{smallmatrix}\right)$，在 $(1, -\varepsilon)$处为 $\left(\begin{smallmatrix} -2 & 0 \\ -\varepsilon & 1 \end{smallmatrix}\right)$，因此两者均为鞍点。直线 $x = \pm 1$是不变的，其上的轨道（除鞍点外）会离开每一个有界区域。在带状区域 $|x| < 1$中，$x$沿每条轨道从 $-1$增加到 $1$，而在区域 $|x| > 1$中，轨道在时间的一个方向上趋于无穷。因此，鞍点连接必须位于该带状区域内，并且从 $(-1, \varepsilon)$延伸至 $(1, -\varepsilon)$。

沿带状区域内的轨道上，我们可取 $x = \tanh t$。则 $y' = y \tanh t + \varepsilon$为线性方程，结合 $\gamma(t) = 2\arctan e^t$，即双曲正切函数加上 $\frac\pi2$，其导数为 $\operatorname{sech} t$，其解为
$$ y(t) = \cosh t \, \big( C + \varepsilon \gamma(t) \big) . $$
如同$t \to -\infty$、$\cosh t \to \infty$和$\gamma(t) \to 0$，所以$y$仅在$C = 0$时保持有界，然后$y \to \varepsilon$。如同$t \to \infty$、$\gamma(t) \to \pi$，所以$y$仅在$C = -\pi\varepsilon$时保持有界，然后$y \to -\varepsilon$。因此，$W^u(-1, \varepsilon)$在带状区域内的分支与$W^s(1, -\varepsilon)$在带状区域内的分支是
$$ y = \varepsilon \cosh t \gamma(t) , \qquad y = -\varepsilon \cosh t \, \big( \pi - \gamma(t) \big) , $$ {#eq:sst-connection-branches}
它们穿过直线$x = 0$，交点分别为$y = \frac{\pi}{2}\varepsilon$和$y = -\frac{\pi}{2}\varepsilon$。只有当$\varepsilon = 0$时两者才是同一条轨道，此时二者均为$y = 0$。从$\varepsilon = 0$时的流到$\varepsilon \ne 0$时的流的等价映射会把鞍连接映为鞍连接，但这样的鞍连接不存在。
:::

两支曲线在$x = 0$处的间距为$\pi\varepsilon$，向量场在$C^1$距离范围内任何有界区域内的变化为$\varepsilon$。对于$\varepsilon > 0$，不稳定分支位于稳定分支之上；对于$\varepsilon < 0$，位于其之下，如@fig:sst-opening所示。

## 中心破裂

::: proposition prop:sst-center (中心是不稳定的)
对于$\varepsilon \in \mathbb{R}$设
$$ x' = -y + \varepsilon x , \qquad y' = x + \varepsilon y . $$ {#eq:sst-center-family}
当$\varepsilon = 0$时，除$0$外，每条轨道都是一个圆。当$\varepsilon \ne 0$时，除平衡点$0$外，没有别的闭轨道。在半径为$R$的圆盘上，$\varepsilon$和$0$对应的向量场之间的$C^1$距离为$|\varepsilon|(R + 1)$，两个流不拓扑等价。
:::

::: proof
在极坐标下，该系统为$r' = \varepsilon r$，$\theta' = 1$，因此$r(t) = r_0 e^{\varepsilon t}$。当$\varepsilon = 0$时，半径不变，每条轨道都是圆。当$\varepsilon \ne 0$时，除$0$外，半径沿每条轨道严格单调，所以这样的轨道不会回到起点。两向量场之差为$\varepsilon(x, y)$，在圆盘上其范数至多为$|\varepsilon| R$，其导数为$\varepsilon I$，范数为$|\varepsilon|$。等价映射把闭轨道映为闭轨道，所以这两个流不等价。
:::

@fig:sst-center展示了三幅相图。

::: figure fig:sst-center {fig=n10-sst-center panels=3 width=1.0}
这个家庭@eq:sst-center-family。（a）当$\varepsilon = -0.1$为稳定焦点时：两条轨道从半径$1$出发，经过四圈后螺旋收敛。（b）当$\varepsilon = 0$为中心点时：出现半径为$0.3$、$0.6$和$0.9$的圆周轨道。（c）当$\varepsilon = 0.1$为不稳定焦点时：两条轨道经过四圈后从半径$1$向外螺旋发散。
:::

非线性中心也有同样的情形：在物种间引入竞争后，N4 中的所有洛特卡-沃尔泰拉周期都被破坏（@pit:phpl-lv-fragile）；而在@prop:lzn-center-fails中，大小为$\varepsilon$的非线性项会把中心变成焦点。

## 安德罗诺夫、庞特里亚金和佩索托定理

平面流的一条周期轨道$\Gamma$是双曲的，如果它的乘子（横截线上庞加莱映射在点$\Gamma$处的导数）不等于$1$（@prop:hgr-cycle-multipliers）。点$x$称为*非游荡的*，如果对$x$的每个邻域$U$和每个$T > 0$，都存在$t > T$，使得$\varphi_t(U) \cap U \ne \emptyset$。

::: theorem thm:sst-peixoto (曲面上的结构稳定流)
设 $X$ 是一个闭定向曲面上的 $C^1$ 向量场，或是在平面上的一个闭盘上，且 $X$ 在边界圆周上指向内的向量场。则 $X$ 在结构上是稳定的当且仅当

1. 其平衡点是双曲的，其周期轨道也是双曲的；
2. 没有鞍点连接；
3. 非游荡点是平衡点，以及有限多个周期轨道上的点。

在$C^1$距离下，结构稳定的向量场构成一个开且稠密的集合。
:::

该定理由安德罗诺夫与庞特里亚金[@andronov1937]对圆盘情形、佩索托[@peixoto1962]对曲面情形提出，此处不作证明。在圆盘上，对于具有有限多个平衡点的向量场，每个极限集或者是平衡点，或者是周期轨道，或者是由轨道连接的若干平衡点（@cor:pbt-general），并且条件3可由条件1和2推出。在环面上则不然：斜率为无理数的流没有平衡点，没有周期轨道，也没有鞍点连接，但每个点都是非游荡点，且每条轨道都是稠密的。

“若”方向的证明是逐段构造等价的：在平衡点附近用哈特曼-格罗布曼定理，在周期轨道附近用其庞加莱映射，在两者之间沿轨道进行。稠密性部分的证明通过对向量场作微小的转动来消除鞍点连接，如@prop:sst-saddle-connection所示。

对于N4第11章的相图，该定理给出了一个判据。单摆$x'' = -\sin x$的中心位于$(2k\pi, 0)$，分界线在$(\pm\pi, 0)$处连接鞍点，因此它两次不满足条件。阻尼摆（@ex:lyap-damped-pendulum）在$0$处有一个汇，在$(\pm\pi, 0)$处有鞍点，其分界线趋向汇，因此这部分相图在微小变化下保持不变。梯度系统没有周期轨道（@prop:phpl-gradient-no-cycle），而@sec:sst-morse-smale说明了它在何时稳定。

::: check chk:sst-peixoto
1. 计算$\gamma(0)$，并利用@eq:sst-connection-branches找出两条分支在$\varepsilon = 0.15$时与$x = 0$相交的位置。
2. $x' = -y$与$y' = x$、$x' = -2y$与$y' = 2x$的流是共轭的吗？它们拓扑等价吗？
3. 正方形$|x|, |y| \le 2$上的向量场$x' = x - x^3$、$y' = -y$是否满足@thm:sst-peixoto中的条件1和条件2？找出它的鞍点以及离开这些鞍点的轨道。
:::
