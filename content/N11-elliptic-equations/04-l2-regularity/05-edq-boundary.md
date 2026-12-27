---
title: 在边界上
---

## 一个平面边界

如果边界是平面$\{ y_n = 0 \}$，沿该平面移动不会改变边界值。因此，在方向$1, \dots, n - 1$上的差商仍然允许使用。此时缺少一个二阶导数，而方程本身会提供它。

对于$R > 0$令$B_R^+ = \{ y \in \mathbb{R}^n : |y| < R, \ y_n > 0 \}$。我们说$w \in H^1(B_R^+)$是「在平坦侧为零」，如果$\zeta w \in H_0^1(B_R^+)$对所有$\zeta \in C_c^\infty(B_R)$成立。

::: lemma lem:edq-half-ball (平边界处的正则性)
设$k \ge 0$为整数且$0 < r < R$。设$\tilde A$在$B_R^+$上满足@eq:ewk-elliptic，当$k = 0$时是利普希茨连续的，当$k \ge 1$时在$B_R^+$的闭包上属于类$C^{k+1}$。设$g \in H^k(B_R^+)$，设$w \in H^1(B_R^+)$在平坦侧为零，并设它是$B_R^+$中$-\operatorname{div}(\tilde A \nabla w) = g$的弱解。则$w \in H^{k+2}(B_r^+)$且
$$ \lVert w \rVert_{H^{k+2}(B_r^+)} \le C \big( \lVert g \rVert_{H^k(B_R^+)} + \lVert w \rVert_{H^1(B_R^+)} \big) , $$
其中$C$与$w$和$g$无关。
:::

::: proof
*$k = 0$的情形，沿边界。*设$l < n$，设$\zeta \in C_c^\infty(B_R)$，且$\zeta = 1$在$B_r$上成立。当$|h|$很小时，函数$v = -D_l^{-h}(\zeta^2 D_l^h w)$是一些$\eta w$型函数及其沿平面平移后的函数之和，其中$\eta \in C_c^\infty(B_R)$。因此$v \in H_0^1(B_R^+)$。@thm:edq-interior的证明可以逐字照搬，只需把$W$换成$B_R^+$：在@eq:edq-easy中，平行于平面的线段仍留在半球内。因此$\partial_l \nabla w \in L^2(B_r^+)$，上界由该引理给出。

*最后一个导数。* 除$\partial_{nn} w$外，所有二阶导数都包含索引$l < n$。由@thm:edq-interior可知，@eq:edq-pointwise在$B_R^+$中几乎处处成立，我们解出$\partial_{nn} w$：
$$ \partial_{nn} w = -\frac{1}{\tilde a_{nn}} \Big( g + \sum_{(i,j) \ne (n,n)} \tilde a_{ij} \, \partial_{ij} w + \sum_{i,j} (\partial_i \tilde a_{ij}) \, \partial_j w \Big) . $$ {#eq:edq-last}
椭圆性结合$\xi = e_n$得到$\tilde a_{nn} \ge a_0$。因此$\partial_{nn} w \in L^2(B_r^+)$具有相同的上界。

*归纳法。*设$k \ge 1$，并设该引理对$k - 1$及所有半径都成立。设$r < s < R$。则$w \in H^{k+1}(B_s^+)$。对于$l < n$，函数$w_l = \partial_l w$在平坦侧为零。这是因为：当$\zeta \in C_c^\infty(B_s)$时，函数$\zeta D_l^h w$属于$H_0^1(B_s^+)$且在该空间中为有界的，并在$L^2$中收敛于$\zeta w_l$。一个子列在$H_0^1(B_s^+)$中弱收敛，其极限为$\zeta w_l$。与@eq:edq-differentiated中的情形一样，$w_l$是方程$-\operatorname{div}(\tilde A \nabla w_l) = g_l$的弱解，其中$g_l \in H^{k-1}(B_s^+)$。因此$w_l \in H^{k+1}(B_r^+)$。

因此，只要至少有一个方向不是$n$，$w$的所有$k + 2$阶导数都在$L^2(B_r^+)$中。把$\partial_n^k$用于@eq:edq-last。右边只含$\partial_n^k g$、这类导数，以及阶数至多为$k + 1$的导数。所以$\partial_n^{k+2} w \in L^2(B_r^+)$。每一步都有界。
:::

## 曲线边界

设 $n \ge 2$；对于 $n = 1$，方程本身给出 $u''$。我们说 $\partial U$是 *类 $C^m$*，$m \ge 1$，如果函数 $\psi$在 @def:esb-lipschitz-domain中可以选取为类 $C^m$。对于这样的坐标图，映射
$$ \Phi(y) = \big( y', \, y_n + \psi(y') \big) , \qquad \Phi^{-1}(x) = \big( x', \, x_n - \psi(x') \big) $$ {#eq:edq-flatten}
属于类 $C^m$ 且其逆也属于该类，它将半空间 $\{ y_n > 0 \}$ 映射到图象上方的集合（@fig:edq-flatten）。我们说 $\Phi$ *使边界变平*。$D\Phi$ 的行列式是 $1$。

::: figure fig:edq-flatten {fig=n11-edq-flatten width=0.95}
展平边界。（a）区域位于曲线$\psi$的上方。这些曲线是直网格的像。（b）坐标$y$下的半球，其平坦侧落在坐标轴上。允许沿坐标轴方向的差商。
:::

方程会发生什么变化？设$u$为方程$-\operatorname{div}(A \nabla u) = g$在边界点附近的弱解，且$w = u \circ \Phi$。由@prop:esb-change$\nabla w = D\Phi^T (\nabla u \circ \Phi)$可知。对测试函数$v$和$\tilde v = v \circ \Phi$也成立。因此
$$ \int A \nabla u \cdot \nabla v \, dx = \int \tilde A \nabla w \cdot \nabla \tilde v \, dy , \qquad \tilde A = D\Phi^{-1} \, (A \circ \Phi) \, D\Phi^{-T} . $$ {#eq:edq-transformed}
因此，$w$满足一个同类方程，其右端为$g \circ \Phi$。新矩阵是椭圆型的：$\tilde A \xi \cdot \xi \ge a_0 |D\Phi^{-T} \xi|^2 \ge c |\xi|^2$具有$c > 0$，因为$D\Phi$有界。它也是有界的，因为$D\Phi^{-1}$也有界。甚至对拉普拉斯算子，$\tilde A$也不是常数。这就是从一开始就处理变系数的一个原因。

::: theorem thm:edq-boundary (一直到边界的正则性)
设$U \subset \mathbb{R}^n$有界，且其边界属于类$C^2$。设$L$为均匀椭圆型，系数有界，设$A$在$U$上为Lipschitz连续，且设$f \in L^2(U)$。若$u \in H_0^1(U)$是$Lu = f$的弱解，则$u \in H^2(U)$且
$$ \lVert u \rVert_{H^2(U)} \le C \big( \lVert f \rVert + \lVert u \rVert \big) , $$ {#eq:edq-global}
其中$C$仅依赖于$U$以及$L$的系数。若$u = 0$是$Lu = 0$在$H_0^1(U)$内的唯一弱解，则$\lVert u \rVert_{H^2(U)} \le C \lVert f \rVert$。
:::

::: proof
取 $g = f - b \cdot \nabla u - cu \in L^2(U)$。令 $x_0 \in \partial U$，并在 $x_0$ 处选取一个坐标图，其坐标映射为 $\Phi$。经过平移 $\Phi(0) = x_0$。选择 $R > 0$，使得 $\Phi$ 将 $B_R^+$ 的闭包映射到该坐标图的球内。$D\Phi$ 的分量属于类 $C^1$，因此 $\tilde A$ 在 $B_R^+$ 上是利普希茨连续的。

函数$w = u \circ \Phi$在平坦部分为零：令$u_j \in C_c^\infty(U)$在$H^1(U)$中收敛于$u$。则$\zeta \, (u_j \circ \Phi)$在$B_R^+$中有紧支集，所以由@prop:esb-local-approximation知它属于$H_0^1(B_R^+)$，且收敛于$\zeta w$。现在@lem:edq-half-ball与$k = 0$结合得到$w \in H^2(B_{R/2}^+)$。由于$\Phi^{-1}$属于$C^2$类，链式法则给出$u = w \circ \Phi^{-1} \in H^2(\Phi(B_{R/2}^+))$。

集合$\Phi(B_{R/2})$是开集，覆盖紧集$\partial U$。其中有限多个，再加上一个集合$V \Subset U$，就覆盖$\bar U$。在$V$上用@thm:edq-interior。于是所有二阶导数都在$L^2(U)$中，并满足$\lVert u \rVert_{H^2(U)} \le C (\lVert g \rVert + \lVert u \rVert_{H^1(U)})$。由@lem:ewk-energy和$\frac{a_0}{2} \lVert \nabla u \rVert^2 \le \int_U f u \, dx + C \lVert u \rVert^2$可推出@eq:edq-global。如果解唯一，对$\lVert u \rVert$用@thm:ewk-fredholm的第4部分。
:::

这是**边界正则性**。对于更光滑的数据，该引理给出更多内容。

::: corollary cor:edq-smooth (直到边界都光滑)
设 $k \ge 0$。设 $\partial U$属于类 $C^{k+2}$，设 $a_{ij}$、$b_i$、$c$在 $\bar U$上属于类 $C^{k+1}$，且设 $f \in H^k(U)$。若 $u \in H_0^1(U)$是方程 $Lu = f$的弱解，则 $u \in H^{k+2}(U)$，且 $\lVert u \rVert_{H^{k+2}(U)} \le C ( \lVert f \rVert_{H^k(U)} + \lVert u \rVert )$。若 $\partial U$，且系数与 $f$一直到边界都属于类 $C^\infty$，则 $u$也一样。
:::

::: proof
对 $k$ 进行归纳。$k = 0$ 的情形即为 @thm:edq-boundary。设 $k \ge 1$，且命题对 $k - 1$ 成立。则 $u \in H^{k+1}(U)$，因此 $g = f - b \cdot \nabla u - cu \in H^k(U)$。映射 $\Phi$ 属于 $C^{k+2}$ 类，所以 $\tilde A$ 属于 $C^{k+1}$ 类，且 $g \circ \Phi \in H^k$。在边界处使用 @lem:edq-half-ball，在内部使用 @thm:edq-interior-smooth。该定理的证明每一步都使用了 @eq:edq-interior，因此也给出了一个界。最后一句话由 @thm:esm-embedding 推出。
:::

::: check chk:edq-boundary
1. 为何不能在半球中沿方向$n$使用差商？
2. 在平面上，以$A = I$为对象，计算$\tilde A$，并考虑$\psi(y_1) = \frac12 y_1^2$。它在$y = 0$处是否为单位矩阵？
3. 该定理要求$\partial U$属于$C^2$类。这一点在哪里用到？如果$\psi$具有利普希茨梯度，够用吗？
4. 设$U$为一个圆盘，$f \in L^2(U)$。对哪些$\gamma$，能保证$u \in C^{0,\gamma}(\bar U)$成立？
:::
