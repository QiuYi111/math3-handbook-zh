---
title: 内部梯度
---

## 一个解及其平移

将$u$的图形沿向量$\tau$平移，并在两个定义域的公共点上与原图形比较。这个想法替代了方程（@fig:eql-translate）的导数。

::: figure fig:eql-translate {fig=n11-eql-translate width=0.95}
A solution and its translate. (a) 圆盘$U$、平移后的圆盘$U - \tau$及其公共部分$V$。$\partial V$的每个点要么在$\partial U$上，要么满足$z + \tau \in \partial U$。(b) $u(z)$和$u(z + \tau)$在公共部分上的图形。差值在$V$的边界处最大。
:::

::: proposition prop:eql-gradient-maximum (最大斜率在边界处)
设$u \in C^2(U) \cap C(\bar U)$，其中$Qu = 0$在$U$中成立，并令
$$ |u(x) - u(x_0)| \le K \, |x - x_0| \qquad \text{for all } x \in \bar U , \ x_0 \in \partial U . $$
则$|u(x) - u(y)| \le K |x - y|$对所有$x, y \in \bar U$成立。特别地，$|\nabla u| \le K$在$U$中成立。
:::

::: proof
设 $x, y \in U$ 和 $\tau = y - x \ne 0$。集合 $V = \{ z \in U : z + \tau \in U \}$ 是开集，且 $x \in V$。函数 $u_\tau(z) = u(z + \tau)$ 在 $V$ 中解 $Q u_\tau = 0$，$u + K |\tau|$ 也如此。两者在 $\bar V$ 上连续。设 $z \in \partial V$。则 $z$ 和 $z + \tau$ 属于 $\bar U$。它们并非同时属于 $U$，否则 $z$ 将位于开集 $V$ 中。因此其中一个位于 $\partial U$，由假设可知。
$$ u_\tau(z) = u(z + \tau) \le u(z) + K |\tau| \qquad \text{for } z \in \partial V . $$
由@thm:eql-comparison可知，不等式在$V$中成立。对于$z = x$，这即是$u(y) \le u(x) + K |x - y|$。我们交换$x$与$y$，得到$U$中的结论。由连续性可知，它在$\bar U$中也成立。
:::

证明仅利用了$Q$的系数中不含$x$，因此解的平移仍是解，且可以加上常数。这里$U$的凸性并不起作用。

::: corollary cor:eql-gradient-bound (梯度界)
设$U$是以$R$为半径的一致凸集，设$g \in C^2(\bar U)$，并且设$K$是数@eq:eql-slope-constant。若$u \in C^2(U) \cap C(\bar U)$在$U$中解$Qu = 0$，并且在$\partial U$上满足$u = g$，则$|\nabla u| \le K$在$U$中成立。
:::

::: proof
合并 @lem:eql-bounded-slope、@prop:eql-boundary-gradient 和 @prop:eql-gradient-maximum。
:::

所以计划的第 2 步和第 3 步完成了。数$K$只依赖于$U$和$g$，方程不起作用。最小曲面方程和$\Delta u = 0$都一样。

::: example ex:eql-films-bound (圆盘上的斜率)
设$U$为单位圆盘，$g = x_1^2$。由@ex:eql-disc-slope，每个具有这些边界值的方程$Qu = 0$的解都满足$|\nabla u| \le 2$。对于$Q = -\Delta$，解是$u = \frac12 (1 + x_1^2 - x_2^2)$，其中$|\nabla u| = |x|$。最大斜率是$1$，所以用平面得到的界是安全的，但不是最优的。对于薄膜，我们不知道公式。但我们知道，@eq:eql-minimal-surface-open中的矩阵在这张薄膜上的特征值介于$\frac15$和$1$之间。
:::

## 看得更少的界

界$K$需要$\partial U$的全部信息和光滑数据。对最小曲面方程，还有更多：一点处的斜率有一个只用到$u$的界。若$u > 0$在球$B_R \subset \mathbb{R}^n$中解该方程，则
$$ |\nabla u(0)| \le C_1 \, e^{C_2 u(0)^2 / R^2} $$ {#eq:eql-interior-bound}
其中常数只依赖于$n$。在两个变量的情形，这种界可追溯到 Finn [@finn1954]。Bombieri、De Giorgi 和 Miranda 证明了对所有$n$都成立的内部界 [@bombieridegiorgimiranda1969]，Korevaar 找到仅需最大值原理的证明 [@korevaar1986]。通过它可得到@exr:eql-interior-bound。有了这样的界，就可以对仅连续的边界值解狄利克雷问题。对调和函数$u > 0$，这个界是$|\nabla u(0)| \le \frac nR \, u(0)$，不含指数函数。

::: check chk:eql-interior-gradient
1. 在证明@prop:eql-gradient-maximum时，为什么$V$不为空？
2. 证明在$- \sum a_{ij}(x, \nabla u) \, \partial_{ij} u = 0$处会失败在哪里？
3. 设$U$为单位球，$g = \frac12 |x|^2 + x_1$。由@eq:eql-slope-constant求$K$。$Q = -\Delta$的真解是什么？其斜率是多少？
4. @prop:eql-gradient-maximum对于方程$Qu + u = 0$是否成立？
:::
