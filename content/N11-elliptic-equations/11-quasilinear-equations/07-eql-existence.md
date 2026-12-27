---
title: 凸区域上的薄膜
---

## 定理

现在我们整理这四个步骤。

::: theorem thm:eql-minimal-surface (肥皂膜的狄利克雷问题)
设$U$光滑且一致凸，半径为$R$，并设$g \in C^\infty(\bar U)$。则恰有一个$u \in C^2(U) \cap C(\bar U)$满足
$$ \operatorname{div} \frac{\nabla u}{\sqrt{1 + |\nabla u|^2}} = 0 \ \text{ in } U , \qquad u = g \ \text{ on } \partial U . $$
它在$\bar U$上光滑，且$|\nabla u| \le K = \sup_U |\nabla g| + R \sup_U |D^2 g|$。它的图像面积小于任何其他满足$v = g$在$\partial U$上的$v \in C^1(\bar U)$的图像面积。
:::

::: proof
*存在性。* 设$G(p) = \sqrt{1 + |p|^2}$。方程形如@eq:eql-divergence，且$a_{ij} = \partial_{ij} G$满足@def:eql-quasilinear。设$t \in [0, 1]$，令$u \in C^2(\bar U)$是它在$\partial U$上满足$u = tg$的解。对函数$tg$应用@cor:eql-gradient-bound，得到$|\nabla u| \le tK \le K$。由@thm:eql-gradient-holder得$\lVert u \rVert_{C^{1,\gamma}(\bar U)} \le C$，其中$\gamma$和$C$不依赖于$t$。这正是@thm:eql-reduction的假设@eq:eql-gradient-bound。所以对$t = 1$恰有一个解，它在$\bar U$上光滑。

*最小面积。* 函数 $G$是严格凸的，所以
$$ G(\nabla v) \ge G(\nabla u) + \nabla G(\nabla u) \cdot \nabla (v - u) , $$
仅当$\nabla v = \nabla u$时取等号。函数$v - u$属于$C^1(\bar U)$，且在$\partial U$上为$0$。由散度定理得$\int_U \nabla G(\nabla u) \cdot \nabla (v - u) \, dx = - \int_U (v - u) \operatorname{div} \nabla G(\nabla u) \, dx = 0$。所以$\mathcal{A}(v) \ge \mathcal{A}(u)$。若两面积相等，则$\nabla v = \nabla u$在$U$中成立。于是函数$v - u$在$U$的每个连通分支上为常数，且在$\partial U$上为$0$。所以$v = u$。
:::

我们没有用极小化序列就找到了极小值。第 3 章的直接方法在这里有困难：面积只控制$\int |\nabla u| \, dx$，而$W^{1,1}(U)$不是自反的。极小化序列可能趋于一个有跳跃的函数。先验估计弥补了缺失的紧致性。

$G$这一特殊形式在前一部分中从未使用过。

::: corollary cor:eql-divergence-type (其他密度)
设$U$光滑且一致凸，$G$如@eq:eql-divergence所述，并设$g \in C^\infty(\bar U)$。则在$U$中解$\operatorname{div} \nabla G(\nabla u) = 0$、在$\partial U$上满足$u = g$的解恰好有一个$u \in C^2(U) \cap C(\bar U)$。它在$\bar U$上光滑，且$|\nabla u| \le K$；它在所有满足$v = g$在$\partial U$上的$v \in C^1(\bar U)$中使$\int_U G(\nabla v) \, dx$最小。
:::

::: proof
@thm:eql-minimal-surface的证明仅使用了$D^2 G$是正定且光滑这一事实。
:::

推论不要求$D^2 G$在整个$\mathbb{R}^n$上有界。例如允许$G(p) = e^{|p|^2}$，其中$D^2 G = e^{|p|^2} (2I + 4 p \, p^{\mathsf T})$。这个矩阵比$|p|$的任何幂增长得都快，其特征值之比无界。解永远不会遇到大的$p$。在@thm:edg-smooth中，我们必须假设@eq:edg-convex中所示的界；好处来自凸区域和光滑数据。

## 一个可以写出的曲面

::: example ex:eql-scherk (Scherk 曲面)
在正方形$|x| < \frac\pi2$中，即$|y| < \frac\pi2$，令
$$ u(x, y) = \log \frac{\cos y}{\cos x} . $$ {#eq:eql-scherk}
然后 $u_x = \tan x$、$u_y = - \tan y$、$u_{xy} = 0$、$u_{xx} = 1 + \tan^2 x$ 和 $u_{yy} = - (1 + \tan^2 y)$。所以 @eq:eql-lagrange成立：
$$ (1 + \tan^2 y)(1 + \tan^2 x) - (1 + \tan^2 x)(1 + \tan^2 y) = 0 . $$
单位圆盘位于正方形内。所以$u$是@thm:eql-minimal-surface在圆盘上以自身边界值为边界条件的解。最大斜率出现在$(\pm 1, 0)$和$(0, \pm 1)$，为$\tan 1 = 1.557$。那里$|D^2 u|$也最大，值为$1 + \tan^2 1 = 3.426$。在$g = u$下，定理给出的界是$K = 4.983$。真实斜率低于它，约小$3$倍。@fig:eql-scherk显示了该曲面。
:::

::: figure fig:eql-scherk {fig=n11-eql-scherk width=0.95}
Scherk 曲面。（a）正方形内@eq:eql-scherk的等值线。两条对角线上的高度为$0$。在竖直边上$u \to +\infty$，在水平边上$u \to -\infty$。虚线圆是单位圆盘的边界。（b）单位圆上的边界值随角度的变化。虚线曲线是$\frac12 (x^2 - y^2)$，即$u$的$2$次项部分。
:::

图示比例子所需的内容更多。在整个正方形上，$u$是一个具有无穷边界值的解。调和函数不可能在整个边上的边界值都趋于无穷。假设它在某一边趋于$+\infty$。取该边上的半圆盘，设$\omega > 0$是该半圆盘内的调和函数，在直边部分取值为$1$，在弧边部分取值为$0$。由最大值原理可知，我们的函数在每个$N$处至少为$N \omega - M$，其中$M$是一个数。因此它将在半圆盘内趋于无穷。对于极小曲面方程，这样的解是存在的，因为陡峭的薄膜仅以每单位长度$1$的力拉扯。

## 仅有连续数据

@thm:eql-minimal-surface要求数据光滑。设$g$在$\partial U$上连续。则存在$g_j \in C^\infty(\bar U)$，它们在$\partial U$上一致收敛于$g$。由@cor:eql-unique可知，薄膜$u_j$满足$\max |u_i - u_j| = \max_{\partial U} |g_i - g_j|$，因此它们在$\bar U$上一致收敛到一个函数$u$，且在$\partial U$上满足$u = g$。$u$能解该方程吗？边界估计$K_j$可能趋于无穷。但内部估计@eq:eql-interior-bound（对$u_j$加上一个常数）在$U$内部的每个球中都成立，且其中的数不依赖于$j$。于是，@thm:eql-gradient-holder证明的第一步和 Schauder 估计可以控制内部的所有导数，从而$u$是$U$内的光滑解。因此，在一个光滑的一致凸区域上，对所有连续的$g$，Dirichlet 问题都有解。这里尚未证明的唯一一点就是内部估计，而@exr:eql-interior-bound证明了它。

::: check chk:eql-existence
1. 在环$1 < |x| < 2$上，四个步骤中的哪一个失败了？
2. 设$U$为一个圆盘，且$g$仅依赖于$x_1$。薄膜是否仅是$x_1$的函数？
3. 该定理仅将$u$与图形进行比较。请说明为什么不存在具有相同边界曲线而面积更小的其他曲面。使用$U \times \mathbb{R}$上的向量场$\big( - \frac{\nabla u}{W}, \frac1W \big)$。
4. 函数$u$（取自@ex:eql-scherk）是否属于正方形的$H^1$？
:::
