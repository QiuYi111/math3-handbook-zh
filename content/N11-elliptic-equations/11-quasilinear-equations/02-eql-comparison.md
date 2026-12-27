---
title: 比较
---

## 拟线性方程

::: definition def:eql-quasilinear (拟线性椭圆方程)
一个**拟线性椭圆方程**在二阶导数上是线性的，其系数可能依赖于解及其梯度。我们研究
$$ Qu = - \sum_{i,j=1}^n a_{ij}(\nabla u) \, \partial_{ij} u = 0 , $$ {#eq:eql-quasilinear}
其中$a_{ij} = a_{ji} \in C^\infty(\mathbb{R}^n)$，且矩阵$(a_{ij}(p))$对每个$p \in \mathbb{R}^n$为正定矩阵。
:::

一般形式是$-\sum a_{ij}(x, u, \nabla u) \, \partial_{ij} u + b(x, u, \nabla u) = 0$。形式@eq:eql-quasilinear有两个我们需要用到的例子。

- 最小曲面方程，带有$a_{ij}(p) = \delta_{ij} - \frac{p_i p_j}{1 + |p|^2}$。
- 密度$G \in C^\infty(\mathbb{R}^n)$的方程$\operatorname{div} \nabla G(\nabla u) = 0$，其矩阵$D^2 G(p)$在每个$p$处为正定。这里$a_{ij} = \partial_{ij} G$（@eq:edg-nondivergence）。

我们并不寻求一个适用于所有$a_0 > 0$的常数$p$。定义仅对有界$p$给出：若$|p| \le K$，则$(a_{ij}(p))$的特征值介于两个依赖于$K$的正数之间，因为它们是$p$在紧集上的连续函数。这就是为何斜率的有界性如此宝贵。

每个仿射函数$l(x) = \alpha + \beta \cdot x$都满足$Ql = 0$；若$u$是解，则$u + \alpha$以及平移$u(\cdot + \tau)$也是解。这三个事实支撑着（@sec:eql-boundary-gradient）和（@sec:eql-interior-gradient）。

## 两个解

这个方程不是线性的，因此两个解的差不满足同一个方程。但它满足一个线性方程。

::: theorem thm:eql-comparison (拟线性方程的比较)
设$Q$如@def:eql-quasilinear中所定义，且设$u, v \in C^2(U)$在$U$中满足$Qu \le Qv$。
1. 若$u$和$v$在$\bar U$上连续，且$u \le v$在$\partial U$上成立，则$u \le v$在$U$中成立。
2. 若$U$连通，在$U$中$u \le v$，且对某个$x_1 \in U$有$u(x_1) = v(x_1)$，则在$U$中$u = v$。
:::

::: proof
*线性方程。* 设$w = u - v$。由微积分基本定理
$$ a_{ij}(\nabla u) - a_{ij}(\nabla v) = \sum_{k=1}^n \partial_k w \int_0^1 \partial_{p_k} a_{ij} \big( \nabla v + s \nabla w \big) \, ds . $$
所以$Qu - Qv = - \sum a_{ij}(\nabla u) \, \partial_{ij} w - \sum \big( a_{ij}(\nabla u) - a_{ij}(\nabla v) \big) \, \partial_{ij} v$等于
$$ Lw = - \sum_{i,j} a_{ij}(\nabla u) \, \partial_{ij} w + \sum_k b_k \, \partial_k w , \qquad b_k = - \sum_{i,j} \partial_{ij} v \int_0^1 \partial_{p_k} a_{ij} \big( \nabla v + s \nabla w \big) \, ds . $$ {#eq:eql-linearized}
由假设，$Lw \le 0$在$U$中成立。设$V \Subset U$。在紧集$\bar V$上，$u$和$v$的梯度与二阶导数都有界。因此$L$在$V$上是一致椭圆的，系数有界，且没有零阶项。

*第1部分。* 假设$m = \max_{\bar U} w > 0$。集合$E = \{ x \in \bar U : w(x) = m \}$是紧的，且位于$U$内，因为在$\partial U$上$w \le 0$。选一个开集$V$，使$E \subset V \Subset U$。在$\partial V$上有$w < m$。但@thm:emx-weak表明$\max_{\bar V} w = \max_{\partial V} w < m$。这是矛盾。

*第2部分。* 这里$w \le 0$，且$E = \{ x \in U : w(x) = 0 \}$在$U$中是闭的且非空。设$x \in E$，设$V \Subset U$是以$x$为中心的球。由@thm:emx-strong，在$V$中有$w = 0$。因此$E$是开集，且$E = U$。
:::

@fig:eql-comparison展示了两个部分。算子$L$依赖于$u$和$v$，在$\partial U$附近其系数可能无界。证明通过在最大值点附近引入集合$V$来避免这一问题。

::: figure fig:eql-comparison {fig=n11-eql-comparison width=0.95}
两个具有相同外环的薄膜，从侧面观察。（a）边界上保持有序的两个解，在内部也保持有序。（b）不可能的情况：$u$在内点从下方接触$v$。在该点$\nabla u = \nabla v$，且$w = u - v$满足一个线性方程并在该点取得最大值。
:::

::: corollary cor:eql-unique (解的唯一性与解的大小)
对每个$g \in C(\partial U)$，至多存在一个$u \in C^2(U) \cap C(\bar U)$，使得$Qu = 0$在$U$中成立且$u = g$在$\partial U$上成立。它满足$\min g \le u \le \max g$。若$u$和$v$满足$Q u = Q v = 0$，且在$\bar U$上连续，则$\max_{\bar U} |u - v| = \max_{\partial U} |u - v|$。
:::

::: proof
设$m = \max_{\partial U} |u - v|$。函数$v + m$是一个解，且在$\partial U$上有$u \le v + m$。由@thm:eql-comparison，在$U$中有$u \le v + m$；同理有$v \le u + m$。当边界值相等时，$m = 0$。对$u$的界来自与常数$\min g$和$\max g$的比较。
:::

计划的第一步已完成，且对$U$无任何条件。

::: example ex:eql-two-films (一根导线移动一毫米)
同一条曲线$\partial U$上的两根导线，高度差至多为$1$毫米。那么每一层的薄膜在所有点上、对任意导线形状，高度差都至多为$1$毫米。但梯度可以相差更大。在边界点附近，@cor:eql-unique不能对梯度给出任何限制。
:::

方程的形式对证明至关重要。如果方程中包含$u$且符号错误，则可能有具有相同边界值的两个解，如同线性方程中出现$c < 0$的情况一样。@exr:eql-no-comparison有一个可以具体写出的例子。

::: check chk:eql-comparison
1. 设$u$是$U$中最小曲面方程的解。它的哪些倍数$tu$也满足该方程？
2. 若$Q = -\Delta$，则$L$在@eq:eql-linearized中是什么样？
3. 为何在第1部分的证明中需要$V$？在$U$中哪些系数可能无界？
4. 设$u$和$v$是连通的$U$中的两个解，且满足$u \le v$和$u \ne v$。它们能在$U$的一个点上相等吗？
:::
