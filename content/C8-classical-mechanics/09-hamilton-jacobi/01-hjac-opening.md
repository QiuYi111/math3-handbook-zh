---
title: 生成函数
---

$\mathbb{R}^{2n}$上的标准映射有$2n$个分量函数，并且要满足许多条件。本节用一个函数[@arnold1989, §48]构造这类映射。

## 先有一个函数，再得到一个映射

在本章中，$q = (q^1, \dots, q^n)$和$p = (p_1, \dots, p_n)$是旧的标准坐标，$Q = (Q^1, \dots, Q^n)$和$P = (P_1, \dots, P_n)$是新的坐标。所以这里的$Q$不是位形流形。我们记作$p\,dq = \sum_i p_i\,dq^i$和$Q\,dP = \sum_i Q^i\,dP_i$。所有函数都是光滑的。

以旧的位置 $q$ 和新的动量 $P$ 作为独立变量。

::: definition def:hjac-generating-function (生成函数)
设$D \subseteq \mathbb{R}^n \times \mathbb{R}^n$为开集，设$S(q, P)$为定义在$D$上的光滑函数，且
$$ \det\Bigl( \frac{\partial^2S}{\partial q^i\,\partial P_j} \Bigr) \ne 0 \quad \text{on } D . $$ {#eq:hjac-mixed}
于是$S$是**一个标准映射的生成函数**。$(q, p)$与$(Q, P)$之间的关系就是由它生成的。
$$ p_i = \frac{\partial S}{\partial q^i}(q, P) , \qquad Q^i = \frac{\partial S}{\partial P_i}(q, P) . $$ {#eq:hjac-generating}
:::

::: lean def:hjac-generating-function
:::

第一个公式用$q$和$P$给出$p$。为了求出映射，我们把它对$P$求解，再把结果代入第二个公式。一般来说，这只能在一点附近做到。

::: proposition prop:hjac-generating (生成函数与标准映射)
1. 设$S$如@def:hjac-generating-function所述，设$(q_0, P_0) \in D$，且设$p_0$和$Q_0$由@eq:hjac-generating给出。于是@eq:hjac-generating定义了一个标准微分同胚$\Phi(q, p) = (Q, P)$，它把$(q_0, p_0)$的一个邻域映到$(Q_0, P_0)$的一个邻域。在变量$(q, P)$中，
$$ p\,dq + Q\,dP = dS . $$ {#eq:hjac-ds}
2. 若对$D$中的每一点，$q$和值$p = \partial S/\partial q$都能确定$P$，则$\Phi$是整个开集$\{(q, \partial S/\partial q)\}$上的标准映射。
3. 反过来，设$\Phi(q, p) = (Q, P)$在$(q_0, p_0)$附近是标准映射，且矩阵$\partial P/\partial p$在该处可逆。那么$\Phi$在$(q_0, P_0)$附近有一个生成函数$S(q, P)$。在球上，它除了差一个常数外是唯一的。
:::

::: lean prop:hjac-generating
:::

你将在@exr:hjac-generating中证明这一点。主要步骤很短。方程@eq:hjac-ds只是重复了@eq:hjac-generating，而其左边取微分$d$后为$0$，因为$d(dS) = 0$。所以$\sum_i dp_i \wedge dq^i + \sum_i dQ^i \wedge dP_i = 0$，即$\sum_i dq^i \wedge dp_i = \sum_i dQ^i \wedge dP_i$。

::: example ex:hjac-first-maps (三个函数)
- $S = \sum_i q^iP_i$给出$p = P$和$Q = q$，即恒等映射。
- $S = \sum_i h^i(q)P_i$，经由一个微分同胚 $h$，得到 $Q = h(q)$ 和 $p_i = \sum_j P_j\,\partial h^j/\partial q^i$。这是 $h$（@def:cano-cotangent-lift）的余切提升。因此，每一种位置的变化都有一个生成函数。
- 对于$n = 1$，$S = qP + \frac13P^3$给出$p = P$和$Q = q + P^2$。该映射是$(q, p) \mapsto (q + p^2, p)$，如同@ex:cano-shears中的漂移。它在整个平面上定义。@fig:hjac-generating展示了它的作用。
:::

::: figure fig:hjac-generating {fig=c8-hjac-generating width=0.95}
由$S = qP + \frac13P^3$生成的典范映射。（a）在$q$与$p$平面中的方格。（b）其像。每个点向右移动$p^2$。阴影单元格及其像具有相同的面积$\frac14$。
:::

## 引入时间

设$S(q, P, t)$也依赖于时间，在每个$t$处有@eq:hjac-mixed。则@eq:hjac-generating为每个$t$给出一个典范映射$\Phi_t$。

::: proposition prop:hjac-time (新的哈密顿函数)
设$S(q, P, t)$生成$\Phi_t$，并设$H(q, p, t)$是哈密顿函数。于是$\Phi_t$把关于$H$的哈密顿方程的解映到新哈密顿函数的解。
$$ K = H + \frac{\partial S}{\partial t} , $$ {#eq:hjac-k}
其中右边在$(q, P, t)$处取值，然后改写成$(Q, P, t)$。
:::

::: lean prop:hjac-time
:::

你将在@exr:hjac-time中证明这一点。

如果$S$与$t$无关，则$K$在新坐标系中为$H$，如@prop:cano-fields所示。

## 四种类型

变量$(q, P)$是一种选择。另外三种方式是：$q$、$p$中取一个，$Q$、$P$中取一个。

::: proposition prop:hjac-types (四种类型)
设$\Phi(q, p) = (Q, P)$在$(q_0, p_0)$附近是标准映射。若第二列的矩阵在该点可逆，则在该点附近存在一个给定变量的函数，其公式见最后一列。

| 函数 | 条件 | 公式 |
| --- | --- | --- |
| $S_1(q, Q)$ | $\partial Q/\partial p$ | $p = \partial S_1/\partial q$, $\;P = -\partial S_1/\partial Q$ |
| $S_2(q, P)$ | $\partial P/\partial p$ | $p = \partial S_2/\partial q$, $\;Q = \partial S_2/\partial P$ |
| $S_3(p, Q)$ | $\partial Q/\partial q$ | $q = -\partial S_3/\partial p$, $\;P = -\partial S_3/\partial Q$ |
| $S_4(p, P)$ | $\partial P/\partial q$ | $q = -\partial S_4/\partial p$, $\;Q = \partial S_4/\partial P$ |
:::

::: proof
取第一行。由$(q, p) \mapsto (q, Q)$可知，导数的行列式是$\det(\partial Q/\partial p) \ne 0$。所以$(q, Q)$是该点（@thm:inverse-function）附近的坐标。由于$\Phi$是标准映射，形式$p\,dq - P\,dQ$的导数是$-\sum dq^i \wedge dp_i + \sum dQ^i \wedge dP_i = 0$。在坐标$(q, Q)$下的一个球上，对某个函数$S_1$，它等号$dS_1$；这由@thm:drc-poincare-lemma可得。其余各行同理，分别由闭形式$p\,dq + Q\,dP$、$-q\,dp - P\,dQ$和$-q\,dp + Q\,dP$得到。它们与$p\,dq - P\,dQ$分别相差$d(QP)$、$-d(qp)$和$d(QP - qp)$。
:::

::: lean prop:hjac-types
:::

- 这个恒等式具有类型$S_2 = qP$和$S_3 = -pQ$。它没有函数$S_1(q, Q)$，因为$Q = q$以及有序对$(q, Q)$不能提供坐标。
- 若$\Phi$的导数接近单位矩阵，则$\partial P/\partial p$接近$I$且可逆。所以每一点附近，这种映射都具有类型$S(q, P)$。因此$S(q, P)$是我们采用的标准类型。
- 旋转$(q, p) \mapsto (p, -q)$具有类型$S_1$和$S_4$，但不具有$S_2$或$S_3$（@exr:hjac-swap）。

::: pitfall pit:hjac-types (有些映射不属于这四种类型中的任何一种)
在$\mathbb{R}^4$中保持第一对$(q^1, p_1)$不变，旋转第二对：$Q^2 = p_2$，$P_2 = -q^2$。这四个矩阵各有一行零，所以都不可逆。混合函数仍然存在，这里是$q^1P_1 + q^2Q^2$，变量是$(q^1, q^2, P_1, Q^2)$。
:::

我们寻找$S(q, P)$，使得$H$在映射之后仅依赖于$P$。则$P$为常数，$Q$以恒定速率增长。

::: check chk:hjac-opening
1. $S = 2qP$为$n = 1$生成哪个映射？
2. 对$n = 1$，在$q > 0$上取$S = \frac12P\,q^2$。求出这个映射，并验证它是标准映射。
3. 设$S = \sum_i q^iP_i + \varepsilon G(q, P)$，其中$\varepsilon$是小量。求$Q - q$和$P - p$对$\varepsilon$的一阶近似。你在哪里见过这些公式？
:::
