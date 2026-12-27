---
title: 多边形区域和面积公理
---

本书中，三角形指三条线段。它的面积属于这三条线段围出的平面部分，所以我们先给这个部分命名。当下面三个条件都成立时，点位于三角形$ABC$内部：它与$A$在直线$BC$的同一侧，与$B$在直线$CA$的同一侧，与$C$在直线$AB$的同一侧（公理3，@def:prf-axiom-plane）。三角形连同它内部的点称为*三角形区域*$ABC$。

::: definition def:ara-polygonal-region (多边形区域)
**多边形区域**是可以分成有限多个三角形区域的图形，其中任意两个三角形区域至多共有一个顶点或一条公共边的一段。两个区域*不重叠*，是指没有点同时位于两个区域内部。两个区域可以共享边上的点。
:::

凸多边形的区域是一个多边形区域：从一个顶点引出的对角线将其分割成三角形，如@thm:pll-polygon-sum的证明所示。@fig:ara-regions展示了一个有凹陷的区域，以两种方式被分割成三角形。@fig:ara-opening中的L是一个多边形区域，由两个仅在角上相接触的正方形组成的图形也是一个多边形区域。圆形盘不是，因为不存在有限个三角形能精确地填满它。

::: figure fig:ara-regions {fig=s16-ara-regions width=0.7}
一个多边形区域以两种方式分成三角形：(a) 五个三角形。(b) 四个三角形。无论用哪种分法，面积公理都给这个区域一个数。
:::

## 公理

我们用$\operatorname{area}(R)$表示区域$R$的面积，用$\operatorname{area}(ABC)$或$\operatorname{area}(ABCD)$表示三角形或多边形的面积。

::: definition def:ara-axiom-area (公理7：面积)
每一个多边形区域$R$都对应一个数$\operatorname{area}(R)$，即它的面积，且具有如下性质。

(a) $\operatorname{area}(R) \ge 0$.

(b) 若$\triangle ABC \cong \triangle DEF$，则$\operatorname{area}(ABC) = \operatorname{area}(DEF)$。

(c) 若$R$由两个不重叠的多边形区域$R_1$和$R_2$组成，则$\operatorname{area}(R) = \operatorname{area}(R_1) + \operatorname{area}(R_2)$。

（d）一个长方形区域，其边长为$a$和$b$，面积为$ab$。
:::

第(d)部分取$a = b = 1$时，说明单位正方形的面积是 1。当公理2的尺子以厘米为单位时，单位正方形就是一个平方厘米，面积以 cm² 为单位。第(c)部分可立即推广到任意多块：每次去掉一块。第(b)部分只讲三角形。两个全等的多边形面积也相等：两者都用同样的方法分成三角形，对应三角形全等。

仔细阅读这个公理。它没有说明如何求一个区域的面积。它说的是：每一个区域都有一个面积，即一个数值，并且满足四条规则。因此，@fig:ara-regions(a) 和 (b) 必须给出相同的和。这是否构成危险？一个区域的两次分割是否可能得到不同的和，从而导致这样的数值不存在？@rem:ara-safe在@sec:ara-polygons中回到了这个问题。

::: example ex:ara-l-shape (开头中的 L 形)
@fig:ara-opening(a) 中的 L 形由一个边长为 2 和 1 的长方形和一个单位正方形组成，两者不重叠。由 (d) 和 (c)，它的面积是$2 \cdot 1 + 1 = 3$。(b) 中的正方形由 (d) 知其面积为$\sqrt3 \cdot \sqrt3 = 3$。这个公理回答了开头的第一个问题：边长为$\sqrt3$的正方形面积是 3，因为公理7(d)这样规定。
:::

::: proposition prop:ara-parts (部分不超过整体)
如果多边形区域$S$由不重叠的多边形区域$R$和$T$组成，那么$\operatorname{area}(R) \le \operatorname{area}(S)$，且$\operatorname{area}(T) = \operatorname{area}(S) - \operatorname{area}(R)$。
:::

::: proof
由(c)得$\operatorname{area}(S) = \operatorname{area}(R) + \operatorname{area}(T)$，由(a)得$\operatorname{area}(T) \ge 0$。
:::

## 为什么把长方形的面积作为公理

::: remark rem:ara-rectangle-axiom (我们能否证明第（d）部分？)
假设我们保留（a）、（b）和（c），而将（d）替换为较弱的规则：单位正方形的面积是1。我们能推到哪里？边长为1的正方形彼此全等，因此面积相等（可将其切成两个全等的三角形）。一个边长为3和2的矩形由6个单位正方形组成，如@fig:ara-rectangle（a）所示，因此它的面积是6。对于所有整数，这一结论都成立。接下来，单位正方形由$q^2$个边长为$\tfrac1q$的小正方形组成，因此每个小正方形的面积是$\tfrac1{q^2}$。一个边长为$\tfrac pq$和$\tfrac rq$的矩形由$pr$个小正方形组成，因此它的面积是$\tfrac{pr}{q^2} = \tfrac pq \cdot \tfrac rq$（如@fig:ara-rectangle（b）所示）。任意两个分数都可以通分，因此当两边都是分数时，（d）成立。

对于像$\sqrt2$这样的边，计数会失败。考虑具有边$\sqrt2$和$1$的矩形$R$。它包含一个边长为$1.41$和$1$的矩形，同时也是边长为$1.42$和$1$的矩形的一部分。由@prop:ara-parts可知，$1.41 \le \operatorname{area}(R) \le 1.42$成立。随着$\sqrt2$的小数位数增加，这些界限越来越接近，它们之间的唯一数是$\sqrt2$。因此（d）在这里也成立，但证明需要这种挤压、极限以及实数的支持。欧几里得在处理比例时也遇到了同样的问题，正如@rem:smr-not-fractions所述。我们把（d）当作公理，并将精力投入到几何学中。@exr:ara-fractions要求你写出分数的推导步骤。
:::

::: figure fig:ara-rectangle {fig=s16-ara-rectangle width=0.62}
(a) 长和宽分别为 3 和 2 的长方形由 6 个单位正方形组成。(b) 这个单位正方形由 9 个边长为$\tfrac13$的正方形组成。边长分别为$\tfrac23$和$\tfrac13$的阴影长方形由其中 2 个组成，所以它的面积是$\tfrac29$。
:::

::: pitfall pit:ara-perimeter (相等的周长，不同的面积)
常见错误是认为周长相等的图形面积也相等。边长 9 厘米和 1 厘米的长方形，与边长 5 厘米的正方形，周长都是 20 厘米，但面积分别是 9 平方厘米和 25 平方厘米。切割并移动图形可以保持面积不变，但周长可以改变任意多少。
:::

::: check chk:ara-axioms
1. 一个图形由一个边长为 4 cm 的正方形和一个边长为 4 cm 与 3 cm 的长方形组成，两者共用一条边。公理 7 的哪些部分给出了它的面积，面积是多少？
2. 由两个共用一个顶点的三角形组成的图形是一个多边形区域吗？
3. 为什么公理7(b)只讲三角形，不讲所有多边形？
:::
