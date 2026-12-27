---
title: 作用于 Q 的群
---

一个正方形的对称性是将正方形映射到自身的变换。一个机械系统的对称性是将其配置空间上的映射，且不改变拉格朗日函数。但 $L$ 是定义在 $TQ$ 上的函数。因此，我们首先让 $Q$ 的映射作用于速度 [@arnold1989, §20; @marsdenratiu1999, Chapter 9]。

## 切向提升

::: definition def:symn-tangent-lift (切向提升)
设$h \colon Q \to Q$为一个光滑映射。其**切提升**是映射
$$ Th \colon TQ \to TQ , \qquad Th(p, v) = \bigl( h(p), dh_p(v) \bigr) . $$ {#eq:symn-tangent-lift}
:::

::: lean def:symn-tangent-lift
:::

在图表中，$Th(q, v) = (h(q), Dh(q)v)$的雅可比矩阵为$Dh$。该定义对运动具有意义。若$\gamma$是$Q$中的曲线，则由链式法则（@thm:tgt-chain-rule），曲线$h \circ \gamma$的速度为$dh_{\gamma(t)}(\gamma'(t))$。因此，$h \circ \gamma$的提升为$Th$作用于$\gamma$的提升。链式法则也给出$T(h \circ k) = Th \circ Tk$。在@fig:symn-tangent-lift中，映射使网格发生弯曲，并将速度随曲线一起携带。

::: figure fig:symn-tangent-lift {fig=c8-symn-tangent-lift width=0.95}
平面的一个映射 $h$ 及其切提升。 (a) 一条曲线及其在点 $p$ 处的速度 $v$，位于方形网格上。 (b) 在映射 $h$ 作用下，曲线和网格的像。新曲线在点 $h(p)$ 处的速度为 $dh_p(v)$。
:::

对于平移$h(\mathbf{x}) = \mathbf{x} + \mathbf{b}$，切提升是$(\mathbf{x} + \mathbf{b}, \mathbf{v})$。对于旋转$h(\mathbf{x}) = R\mathbf{x}$，切提升是$(R\mathbf{x}, R\mathbf{v})$。

## 对称性

::: definition def:symn-symmetry (拉格朗日系统的对称性)
一个拉格朗日系统的**对称性**$(Q, L)$是微分同胚$h \colon Q \to Q$，其切提升保持$L$：
$$ L\bigl( h(p), dh_p(v) \bigr) = L(p, v) \qquad \text{for all } (p, v) \in TQ . $$ {#eq:symn-symmetry}
如果$L$依赖于$t$，则在每个时刻$t$都必须成立，且具有相同的映射$h$。
:::

::: lean def:symn-symmetry
:::

两个对称性的复合仍是对称性，对称性的逆也是对称性。因此，所有对称性构成一个群。

::: proposition prop:symn-maps-motions (对称将运动映射为运动)
设$h$是$(Q, L)$的对称，$\gamma$是运动。则$h \circ \gamma$是运动。
:::

::: proof
设$(V, q)$是$\gamma$经过的坐标图。则$q \circ h^{-1}$是$h(V)$上的坐标图。在这两个坐标图中，$h$的坐标形式为$q \mapsto q$，而其切提升在自然坐标图中的形式为$(q, v) \mapsto (q, v)$。由@eq:symn-symmetry，$L$在两者中都是同一个函数$L(q, v, t)$。因此，$\gamma$在第一个坐标图中的坐标与$h \circ \gamma$在第二个坐标图中的坐标是同一条曲线，且满足同样的方程。由@thm:lagm-coordinate-free，这些方程对$h \circ \gamma$在每个坐标图中都成立。
:::

::: lean prop:symn-maps-motions
:::

对力学系统来说，该条件分成两部分，你可以直接用眼睛检查。

::: proposition prop:symn-natural (一个自然系统的对称性)
设$L(p, v) = \frac12\lvert v\rvert_g^2 - U(p)$是一个自然力学系统（@def:lagm-natural-system）。$h$是$Q$的微分同胚，它是该系统的对称变换，当且仅当它是度量$g$的等距变换且满足$U \circ h = U$。
:::

::: proof
如果$h$是等距变换且保持$U$，则它也保持$L$的两项。反之，将$v = 0$代入@eq:symn-symmetry。得到$U(h(p)) = U(p)$。因此，对所有$v$都有$\lvert dh_p(v)\rvert_g = \lvert v\rvert_g$。由恒等式$4\langle v, w\rangle = \lvert v + w\rvert^2 - \lvert v - w\rvert^2$可知，映射$dh_p$也保持所有内积。
:::

::: lean prop:symn-natural
:::

质量是度量$g$的一部分。对于空间中具有$T = \frac12\sum_i m_i\lvert\mathbf{x}_i'\rvert^2$的点，把每个点都移动相同位移$\mathbf{b}$的映射是等距变换。把每个点都旋转相同的$R \in SO(3)$的映射也是等距变换。如果$U$只依赖于点之间的距离，那么两者都是对称变换。

## 单参数群

一个单一的对称，例如反射，能从原有的运动得到一个新的运动。它不会产生一个积分。要得到一个积分，我们需要一组从单位变换开始的对称。

一个参数映射群$Q$是群$(\mathbb{R}, +)$在$Q$上的光滑作用（@def:lgp-smooth-action）。我们将其表示为映射$h_s$，满足$h_0 = \mathrm{id}$和$h_{s + r} = h_s \circ h_r$。其无穷小生成元是向量场
$$ X(p) = \frac{d}{ds}\Big|_{s=0} h_s(p) , $$ {#eq:symn-generator}
$h_s$是$X$的流动。如果李群$G$作用于$Q$，且$\gamma$是$G$（@def:lgp-one-parameter-subgroup）的一个一参数子群，则$h_s(p) = \gamma(s) \cdot p$就是这样的映射群。它的生成元是@eq:lgp-generator的场。这些是我们所使用的例子。

| 映射 $h_s$ | 生成元 $X$ |
| --- | --- |
| 移位，$\mathbf{x} \mapsto \mathbf{x} + s\mathbf{b}$ | $\mathbf{b}$ |
| 绕单位向量 $\mathbf{n}$ 旋转角度 $s$ | $\mathbf{n} \times \mathbf{x}$ |
| 螺旋：围绕$\mathbf{e}_3$旋转$s$并平移$\beta s\mathbf{e}_3$ | $\mathbf{e}_3 \times \mathbf{x} + \beta\mathbf{e}_3$ |
| 坐标平移，$q^1 \mapsto q^1 + s$ | $\partial/\partial q^1$ |

有些场只在很短的时间内、或只在$Q$的一部分上有流。对它们，我们需要条件的无穷小形式。在一个坐标图中，设$X = \sum_i X^i\,\partial/\partial q^i$。

::: lemma lem:symn-infinitesimal (无穷小条件)
设$h_s$是$X$的流，定义域为它存在的点和时间。则$L \circ Th_s = L$在$h_s$有定义处成立，当且仅当在每个自然坐标图中成立。
$$ \sum_i X^i\frac{\partial L}{\partial q^i} + \sum_{i,j}\frac{\partial X^i}{\partial q^j}v^j\frac{\partial L}{\partial v^i} = 0 . $$ {#eq:symn-infinitesimal}
:::

::: proof
在坐标图中，$Th_s(q, v) = (h_s(q), Dh_s(q)v)$。在$s = 0$处的导数分量为$X^i(q)$和$\sum_j (\partial X^i/\partial q^j)v^j$，因为$s$和$q$中的导数可以交换次序。所以@eq:symn-infinitesimal的左边是$s \mapsto L(Th_s(q, v))$在$s = 0$处的导数。若$L \circ Th_s = L$成立，它就是$0$。反之，设它在每一点都是$0$。由于$Th_{s + r} = Th_r \circ Th_s$，$s \mapsto L(Th_s(q, v))$在任意$s$处的导数就是@eq:symn-infinitesimal在点$Th_s(q, v)$处的左边。它等于$0$，因此$L(Th_s(q, v))$与$s$无关。
:::

我们说场$X$保持$L$，当且仅当@eq:symn-infinitesimal成立。对于$X = \partial/\partial q^1$，该条件是$\partial L/\partial q^1 = 0$。因此，一个坐标是循环坐标，当且仅当该坐标的平移保持$L$。对于在黎曼流形上的自由运动，$L = \frac12\lvert v\rvert_g^2$，保持$L$的场是G4（@def:tlie-killing）的凯利场，因为它们的流是等距变换。

::: pitfall pit:symn-equations (方程的对称性并不足够。)
对于作用在直线上的振子$L = \frac12x'^2 - \frac12x^2$，映射$h_s(x) = e^sx$将运动映射为运动，因为方程$x'' = -x$是线性的。但$L \circ Th_s = e^{2s}L$。这些映射不是系统的对称性，也不能给出一个积分。我们将在@sec:symn-similarity中再次讨论这类映射。
:::

::: check chk:symn-actions
1. 求$h(x, y) = (x + y^2, y)$在点$(0, 1)$处的切提升，以及速度$(1, 1)$。
2. 对于哪些数 $a$，$h(x) = ax$是$L = \frac12x'^2 - \frac12x^2$在直线上的对称？
3. 用@eq:symn-infinitesimal证明$X = -y\,\partial/\partial x + x\,\partial/\partial y$保持$L = \frac12(x'^2 + y'^2) - U(x^2 + y^2)$。
:::
