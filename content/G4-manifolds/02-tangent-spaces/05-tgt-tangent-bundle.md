---
title: 切丛
---

每一个点$M$都有自己的切空间。第五章讨论的向量场，会在每个点选取一个切向量，我们希望说明这种选取是平滑的。为此，我们将所有的切空间汇集到一个流形中，这个流形称为切丛。

## 集合及其坐标图

::: definition def:tgt-tangent-bundle (切丛)
光滑流形$M$的**切丛**是它各切空间的不交并，
$$ TM = \bigsqcup_{p \in M} T_pM = \{ (p, v) : p \in M , \ v \in T_pM \} , $$
带投影$\pi \colon TM \to M$，$\pi(p, v) = p$。纤维$\pi^{-1}(p)$就是切空间$T_pM$。
:::

::: lean def:tgt-tangent-bundle
:::

当$p$明确时，我们常把$(p, v)$写作$v$。坐标图给出$TM$在其上方部分的坐标。设$(U, \varphi) = (x^i)$是$M$的光滑坐标图。每个满足$p \in U$的$v \in T_pM$都有@eq:tgt-components的分量$v^i = v(x^i)$。定义
$$ \tilde{\varphi} \colon \pi^{-1}(U) \to \varphi(U) \times \mathbb{R}^n , \qquad \tilde{\varphi}\Big( p, \sum_{i=1}^n v^i \frac{\partial}{\partial x^i}\Big|_p \Big) = \big( x^1(p), \dots, x^n(p), v^1, \dots, v^n \big) . $$ {#eq:tgt-natural-chart}
这是$TM$相对于$(U, \varphi)$的自然图。它是一个双射，因为坐标切向量构成了每个$T_pM$的一组基。

::: theorem thm:tgt-tangent-bundle (切丛是一个流形)
设$M$是光滑的$n$维流形。则$TM$上恰好存在一个拓扑和光滑结构，使自然坐标图@eq:tgt-natural-chart成为光滑坐标图。在这些坐标图下，$TM$是$2n$维光滑流形，且$\pi \colon TM \to M$是光滑的。
:::

::: proof
我们对$M$的所有光滑坐标图的自然坐标图，检验图表引理（@thm:smf-chart-lemma）的条件。

1. 每一个$\tilde{\varphi}$都是单射，其开像为$\varphi(U) \times \mathbb{R}^n$，位于$\mathbb{R}^{2n}$中。
2. 对两个坐标图，$\tilde{\varphi}\big( \pi^{-1}(U) \cap \pi^{-1}(V) \big) = \varphi(U \cap V) \times \mathbb{R}^n$是开集。
3. 设$\tau = \psi \circ \varphi^{-1}$是两个坐标图$(x^i)$和$(\tilde{x}^j)$之间的过渡映射。由@eq:tgt-change-components，各分量按$\tau$的雅可比矩阵变换，所以
$$ \tilde{\psi} \circ \tilde{\varphi}^{-1}(\mathbf{x}, \mathbf{v}) = \big( \tau(\mathbf{x}), \, D\tau(\mathbf{x}) \mathbf{v} \big) . $$ {#eq:tgt-bundle-transition}
$D\tau(\mathbf{x})$的各个项在$\mathbf{x}$中是光滑的，因此这个映射是光滑的。
4. 因为$M$是第二可数的，它被可数多个坐标图定义域覆盖，而这些定义域的原像覆盖了$TM$。
5. 设$\xi \ne \eta$，其中两点在$TM$中。若$\pi(\xi) = \pi(\eta)$，则同一个坐标图定义域包含两者。否则，$M$是豪斯多夫的，所以$\pi(\xi)$和$\pi(\eta)$分别位于不相交的坐标图定义域$U$和$V$中，于是$\pi^{-1}(U)$和$\pi^{-1}(V)$不相交。

所以$TM$是$2n$维拓扑流形，自然坐标图构成一个光滑图册。在自然坐标图与$\varphi$中，$\pi$的局部表示是$(\mathbf{x}, \mathbf{v}) \mapsto \mathbf{x}$，它是光滑的。
:::

::: lean thm:tgt-tangent-bundle
:::

过渡映射@eq:tgt-bundle-transition在每条纤维上是线性的。它通过$\tau$移动基点，并通过矩阵$D\tau(\mathbf{x})$移动向量。这正是向量丛的结构，第六章将一般地定义它。

对于一个开集$U \subseteq \mathbb{R}^n$，恒等坐标图给出一个自然坐标图，且$TU = U \times \mathbb{R}^n$。$TU$中的一个点是一个带有箭头的基点。

## 圆与球面

::: example ex:tgt-circle-bundle (圆周的切丛)
$TS^1$与圆柱面$S^1 \times \mathbb{R}$是微分同胚的。对于$p = (\cos\theta, \sin\theta)$，设$\partial_\theta|_p$为曲线$t \mapsto (\cos(\theta + t), \sin(\theta + t))$在$0$处的速度。它不依赖于$\theta$的选择。在角度图中，在长度小于$2\pi$的开区间上，$\theta \mapsto (\cos\theta, \sin\theta)$的逆映射下，该向量就是坐标切向量$\partial/\partial\theta$。定义
$$ F \colon S^1 \times \mathbb{R} \to TS^1 , \qquad F(p, t) = \big( p, \, t \, \partial_\theta|_p \big) . $$
在$S^1$的角度图和$TS^1$的自然图中，$F$的局部表达式是$(\theta, t) \mapsto (\theta, t)$。因此$F$与其逆映射都是光滑的，且$F$是微分同胚。
:::

@fig:tgt-tangent-bundle展示了这个图形。平面内圆的切线相互相交。在$TS^1$中，它们彼此分离，将每一条切线在其切点处竖立起来，就得到一个圆柱的母线。

::: figure fig:tgt-tangent-bundle {fig=g4-tgt-tangent-bundle width=1.0}
圆的切丛。（a）平面中的圆，在十二个点处画出切线，每个点标有向量$\partial_\theta$；这些直线在平面上相交。（b）相同的线条竖直放置，作为$TS^1 = S^1 \times \mathbb{R}$的纤维。每个纤维上的点带有向量$t \, \partial_\theta$，位于高度$t$处，其中一个向量场以曲线形式画在圆柱上。
:::

对于$S^2$没有这样的乘积图示。由@prop:tgt-level-set可知，$TS^2$是满足$(\mathbf{p}, \mathbf{v}) \in \mathbb{R}^3 \times \mathbb{R}^3$的点对集合，其中$\lVert \mathbf{p} \rVert = 1$且$\mathbf{p} \cdot \mathbf{v} = 0$，构成一个$4$维流形，嵌入于$\mathbb{R}^6$中。一个在纤维上为线性的微分同胚$S^2 \times \mathbb{R}^2 \to TS^2$将给出$S^2$上的两个在每一点都线性无关的向量场。第10章证明，$S^2$上的每一个向量场均在某处消失，因此不存在这样的映射。$S^2$的切丛以某种方式发生扭曲，导致$S^1$的切丛并非如此。

## 整体微分

一个光滑映射在各点处的微分彼此吻合。

::: proposition prop:tgt-global-differential (整体微分)
设$F \colon M \to N$为光滑的。映射$dF \colon TM \to TN$、$dF(p, v) = \big( F(p), dF_p(v) \big)$是光滑的，且对光滑的$G \colon N \to P$有$d(G \circ F) = dG \circ dF$。
:::

::: proof
在自然图中，由@eq:tgt-differential-coordinates可知，$dF$的局部表达式是
$$ (\mathbf{x}, \mathbf{v}) \mapsto \big( \hat{F}(\mathbf{x}), \, D\hat{F}(\mathbf{x}) \mathbf{v} \big) , $$
这是光滑的，因为$D\hat{F}(\mathbf{x})$的各元素都是光滑的。在每个点上，复合法则即为@thm:tgt-chain-rule。
:::

::: lean prop:tgt-global-differential
:::

例如，包含映射$\iota \colon S^2 \to \mathbb{R}^3$的微分是将$(\mathbf{p}, v)$映到$(\mathbf{p}, d\iota_{\mathbf{p}}(v))$的映射$TS^2 \to T\mathbb{R}^3 = \mathbb{R}^3 \times \mathbb{R}^3$。它的像是上述数对的集合，这正是$TS^2$作为$\mathbb{R}^6$中集合的意义。$S^2$的旋转$A$的微分是$(\mathbf{p}, \mathbf{v}) \mapsto (A\mathbf{p}, A\mathbf{v})$。

$n$维流形的切丛是$2n$维的，我们只能画出$n = 1$的情形。对于$n = 2$，我们在每一点画一个平面，如@fig:tgt-opening所示，并记住这些平面在$TM$中不相交。

::: check chk:tgt-tangent-bundle
1. 写出直角坐标图与极坐标图之间的过渡映射@eq:tgt-bundle-transition，它属于$T\mathbb{R}^2$，在满足$r = 2$、$\theta = 0$的点处取值。
2. 零截面$p \mapsto (p, 0)$是光滑映射$M \to TM$吗？用一个自然坐标图。
3. $T(TM)$的维数是多少？
:::
