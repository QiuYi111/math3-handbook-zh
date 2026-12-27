---
title: 二阶条件
---

KKT点不一定是极小点，正如临界点不一定是极小点一样。没有约束时，由Hessian矩阵决定。有约束时，需要两处改动：把$f$的Hessian矩阵换成拉格朗日函数的Hessian矩阵，它包含约束的曲率；并且只检验一阶条件无法判断的方向。本节中，$f$、$g_i$和$h_j$都是$C^2$类函数。

## 临界锥

设$x^*$是KKT点，乘子为$(\lambda^*, \nu^*)$。对线性化锥$\mathcal{F}(x^*)$中的$d$，由@eq:kkt-conditions的第一行可得
$$ \langle \nabla f(x^*), d \rangle = - \sum_{i \in \mathcal{A}(x^*)} \lambda^*_i \langle \nabla g_i(x^*), d \rangle - \sum_j \nu^*_j \langle \nabla h_j(x^*), d \rangle \ge 0 , $$
因为每个$\lambda^*_i \ge 0$，每个$\langle \nabla g_i(x^*), d \rangle \le 0$，且最后一个和式为零。若不等式严格成立，则$f$沿$d$一阶增加。取等号的方向，需要由二阶条件来判定。

::: definition def:kkt-critical-cone (临界锥)
KKT点$x^*$在乘子$(\lambda^*, \nu^*)$下的**临界锥**是
$$ \mathcal{C}(x^*, \lambda^*) = \{ d \in \mathcal{F}(x^*) : \langle \nabla g_i(x^*), d \rangle = 0 \text{ for all } i \in \mathcal{A}(x^*) \text{ with } \lambda^*_i > 0 \} . $$
:::

::: lean def:kkt-critical-cone
:::

由上面的计算，$\mathcal{C}(x^*, \lambda^*)$是满足$\langle \nabla f(x^*), d \rangle = 0$的$d \in \mathcal{F}(x^*)$的集合。乘子$\lambda^*_i > 0$的活跃约束，必须沿临界方向保持活跃。乘子$\lambda^*_i = 0$的活跃约束，只需保持满足。

::: theorem thm:kkt-second-order (二阶条件) {lean="none: Mathlib has no second order conditions for constrained problems"}
设$x^*$是KKT点，乘子为$(\lambda^*, \nu^*)$，并设$H = \nabla^2_{xx} \mathcal{L}(x^*, \lambda^*, \nu^*)$是拉格朗日函数在$x$处的Hessian矩阵。

1. 若$x^*$是局部极小点，且$x^*$处满足LICQ，则对所有的$d \in \mathcal{C}(x^*, \lambda^*)$都有$d^{\mathsf T} H d \ge 0$。
2. 若对$\mathcal{C}(x^*, \lambda^*)$中所有$d \ne 0$都有$d^{\mathsf T} H d > 0$，则$x^*$是严格局部极小点。
:::

::: proof
第一部分是@exr:kkt-second-order-proof。对于第二部分，假设$x^*$不是严格局部极小点。则存在$x_k \in S$，满足$x_k \ne x^*$、$x_k \to x^*$和$f(x_k) \le f(x^*)$。写成$x_k = x^* + t_k d_k$，其中$t_k = \lVert x_k - x^* \rVert$，$\lVert d_k \rVert = 1$。取子列使$d_k \to d$，于是由@prop:kkt-tangent-linearized得$\lVert d \rVert = 1$和$d \in T_S(x^*) \subseteq \mathcal{F}(x^*)$。

由$f(x_k) \le f(x^*)$和泰勒公式，得$\langle \nabla f(x^*), d \rangle \le 0$。在@def:kkt-critical-cone之前的计算给出相反的不等式，所以$\langle \nabla f(x^*), d \rangle = 0$和$d \in \mathcal{C}(x^*, \lambda^*)$。

记$\mathcal{L}(x)$为$\mathcal{L}(x, \lambda^*, \nu^*)$。对可行的$x$，有$\mathcal{L}(x) \le f(x)$，因为$\lambda^*_i g_i(x) \le 0$且$h_j(x) = 0$。又由互补松弛性，有$\mathcal{L}(x^*) = f(x^*)$，且$\nabla \mathcal{L}(x^*) = 0$。二阶泰勒公式给出
$$ \mathcal{L}(x^*) + \tfrac12 t_k^2 \, d_k^{\mathsf T} H d_k + o(t_k^2) = \mathcal{L}(x_k) \le f(x_k) \le f(x^*) = \mathcal{L}(x^*) . $$
除以$t_k^2$，并令$k \to \infty$：$d^{\mathsf T} H d \le 0$。这与假设矛盾，因为$d \ne 0$位于临界锥内。
:::

拉格朗日函数的Hessian矩阵是$H = \nabla^2 f(x^*) + \sum_i \lambda^*_i \nabla^2 g_i(x^*) + \sum_j \nu^*_j \nabla^2 h_j(x^*)$。对线性约束，它就是$f$的Hessian矩阵。对弯曲约束，附加项很重要；忽略这些项，只用$f$的Hessian矩阵可能得出错误答案。

::: example ex:kkt-saddle-minimizer (由鞍点变为极小点)
最小化$f(x, y) = y^2 + 2y - x^2$，满足$h(x, y) = x^2 - y = 0$。$f$的Hessian矩阵的特征值为$-2$和$2$，而$f$在$(0, -1)$处有鞍点。在$(0, 0)$处，$\nabla f = (0, 2)$且$\nabla h = (0, -1)$，所以$(0, 0)$是KKT点，乘子为$\nu^* = 2$。LICQ成立，且$\mathcal{C} = \{ d : d_2 = 0 \}$，即$x$轴。在该点，$f$的Hessian矩阵给出$d^{\mathsf T} \nabla^2 f \, d = -2 d_1^2 < 0$。但是
$$ H = \nabla^2 f + 2 \nabla^2 h = \begin{pmatrix} -2 & 0 \\ 0 & 2 \end{pmatrix} + 2 \begin{pmatrix} 2 & 0 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix} , $$
它在$\mathcal{C} \setminus \{ 0 \}$上为正。因此$(0, 0)$是严格局部极小点。直接验证：在抛物线$y = x^2$上，$f = x^2 + x^4$。图@fig:kkt-second-order展示了这一情形。
:::

::: figure fig:kkt-second-order {fig=c4-kkt-second-order width=0.7}
$f(x, y) = y^2 + 2y - x^2$的等高线，即围绕鞍点$(0, -1)$的双曲线，以及抛物线$y = x^2$。抛物线在原点与等高线$f = 0$相切，其余部分位于区域$f > 0$内。因此原点在抛物线上是严格极小点。
:::

## 等式约束与约化Hessian矩阵

若所有约束都是等式，或对每个活跃的$i$都有$\lambda^*_i > 0$，则临界锥是子空间
$$ \mathcal{C} = \{ d : \langle \nabla g_i(x^*), d \rangle = 0 \text{ for } i \in \mathcal{A}(x^*) , \ \langle \nabla h_j(x^*), d \rangle = 0 \text{ for all } j \} . $$
设 $n \times k$ 矩阵 $Z$ 的列构成 $\mathcal{C}$ 的一组基。每个 $d \in \mathcal{C}$ 都对应于某个 $u \in \mathbb{R}^k$ 的 $Z u$，且 $d^{\mathsf T} H d = u^{\mathsf T} (Z^{\mathsf T} H Z) u$。因此，对 @thm:kkt-second-order 的检验就是对*简化 Hessian 矩阵* $Z^{\mathsf T} H Z$ 的检验。第 2 部分要求它是正定的，第 1 部分要求它是半正定的。换一组基得到 $Z' = Z B$，其中 $B$ 可逆，矩阵为 $B^{\mathsf T} (Z^{\mathsf T} H Z) B$。由 Sylvester 惯性定律（@thm:form-sylvester），它具有相同个数的正、负和零特征值。因此，该检验与基的选择无关。许多书用加边 Hessian 矩阵的各阶子式符号来检验同样的事情。

如果某些活跃的$\lambda^*_i$为零，临界锥是一个多面体锥，而非子空间。在锥上检验二次型更困难：一般需要检查每个面，而对于大的$n$，这是一个难题。

::: check chk:kkt-second-order
在@ex:kkt-saddle-minimizer中，将约束改为$x^2 - c y = 0$，其中$c > 0$。求$\nu^*$以及$(0, 0)$处的简化 Hessian。对哪些$c$，原点是严格局部极小点？
:::
