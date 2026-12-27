---
title: 截断与heart
---

## 三角范畴的两半

范畴$\mathcal{A}$作为上同调集中在次数$0$的复形，位于$\mathsf{D}(\mathcal{A})$之中。如果只知道三角范畴，能找出它吗？需要知道哪些对象在$0$的左边，哪些在右边。

::: definition def:dcat-t-structure (t-结构)
三角范畴$\mathcal{T}$上的一个**t-结构**是一对满子范畴$\mathcal{T}^{\le 0}$和$\mathcal{T}^{\ge 1}$，它们对同构封闭，并具有以下性质。

1. 对$\mathcal{T}^{\le 0}$中的$X$和$\mathcal{T}^{\ge 1}$中的$Y$，总有$\operatorname{Hom}(X, Y) = 0$。
2. $\mathcal{T}^{\le 0}[1] \subseteq \mathcal{T}^{\le 0}$，并且$\mathcal{T}^{\ge 1}[-1] \subseteq \mathcal{T}^{\ge 1}$。
3. 每个对象$X$都位于一个特殊三角形$A \to X \to B \to A[1]$中，其中$A$在$\mathcal{T}^{\le 0}$中，$B$在$\mathcal{T}^{\ge 1}$中。

我们记$\mathcal{T}^{\ge 0} = \mathcal{T}^{\ge 1}[1]$。**t-结构的heart**是$\mathcal{T}^{\le 0} \cap \mathcal{T}^{\ge 0}$。
:::

::: lean def:dcat-t-structure
:::

在$\mathsf{D}(\mathcal{A})$中，取满足$H^i = 0$（$i > 0$时）的复形，以及满足$H^i = 0$（$i < 1$时）的复形。这就是*标准t-结构*（@exr:dcat-standard）。性质3中的三角形是截断三角形@eq:dcat-truncation，由@thm:dcat-embedding可知heart是$\mathcal{A}$。

::: theorem thm:dcat-heart (heart是阿贝尔范畴) {lean="none: Mathlib has no the heart of a t-structure as an abelian category"}
设$\mathcal{H}$是$\mathcal{T}$上某个t-结构的heart。则$\mathcal{H}$是阿贝尔范畴。序列$0 \to A \to B \to C \to 0$在$\mathcal{H}$中正合，当且仅当$A \to B \to C$是$\mathcal{T}$中某个特殊三角形的前两个态射。
:::

这是Beilinson、Bernstein和Deligne的一个定理[@beilinsonbernsteindeligne1982]，我们不证明它。$f\colon A \to B$的核与余核可以通过截断，在$f$的锥中找到。

## 同一范畴中的另一个heart

一个三角范畴可以有多个t-结构。我们在一个次数上改变$\mathsf{D}(\mathsf{Ab})$上的标准t-结构。每个阿贝尔群$G$都有挠子群$tG$，并且$G/tG$无挠。从挠群到无挠群没有非零同态。

::: proposition prop:dcat-tilt (倾斜的t-结构) {lean="none: the statement uses the heart of a t-structure as an abelian category, which Mathlib does not have"}
下面这对子范畴是$\mathsf{D}(\mathsf{Ab})$上的一个t-结构：

- $\mathcal{T}^{\le 0}$由这样的$X$组成：当$i > 0$时$H^i(X) = 0$，并且$H^0(X)$是挠群；
- $\mathcal{T}^{\ge 1}$由这样的$X$组成：当$i < 0$时$H^i(X) = 0$，并且$H^0(X)$是无挠群。

它的heart由这样的$X$组成：$H^{-1}(X)$是无挠群，$H^0(X)$是挠群，且没有其他上同调。
:::

证明是@exr:dcat-tilt。由@thm:dcat-hereditary，新heart的每个对象都是一个和$F[1] \oplus T$，其中$F$是无挠群，$T$是挠群。@fig:dcat-t-structure显示切割移动了：无挠群移动了一个次数，挠群留在原处。

::: figure fig:dcat-t-structure {fig=a10-dcat-t-structure width=0.95}
$\mathsf{D}(\mathsf{Ab})$上的两个t-结构。在每个次数上，上同调都有挠部分$t$和无挠部分$f$。标准切割位于两个次数之间。倾斜的切割穿过渡数$0$的中间。框架显示两个heart。
:::

::: example ex:dcat-tilt (新heart中的精确序列)
将三角形$\mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to \mathbb{Z}[1]$（$n \geq 1$）旋转。对象$\mathbb{Z}/n$和$\mathbb{Z}[1]$属于heart。所以
$$ 0 \to \mathbb{Z}/n \to \mathbb{Z}[1] \xrightarrow{\ n\ } \mathbb{Z}[1] \to 0 $$ {#eq:dcat-tilt}
在那里正合，至多相差箭头$n$的符号。在$\mathsf{Ab}$中，乘以$n$在$\mathbb{Z}$上是单射，余核是$\mathbb{Z}/n$。在新heart中，它在$\mathbb{Z}[1]$上是满射，核是$\mathbb{Z}/n$。同样，$\mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$给出精确序列$0 \to \mathbb{Q}/\mathbb{Z} \to \mathbb{Z}[1] \to \mathbb{Q}[1] \to 0$。
:::

对每个带有这样一对类的阿贝尔范畴，同样的方法都适用；这样的一对类称为*挠对* [@happelreitensmalo1996]。在几何中，反常层是层的导出范畴上某个t-结构的heart [@beilinsonbernsteindeligne1982]。

::: check chk:dcat-t-structures
1. 在标准t-结构中，设$X$在heart中且$X \neq 0$。哪个$n$使得$X[n]$在heart中？
2. 倾斜heart中的哪些对象也在$\mathsf{Ab}$中？
3. 证明性质3中的三角形在同构意义下是唯一的。（提示：对两个这样的三角形，找出$\operatorname{Hom}(A, B')$和$\operatorname{Hom}(A, B'[-1])$。）
:::
