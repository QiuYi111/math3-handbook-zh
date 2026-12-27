---
title: 拟线性方程
---

让系数也依赖于未知函数。关于$u(x)$（$x \in \mathbb{R}^n$）的一阶拟线性方程（@def:pcl-order-linear）为
$$ \sum_{i=1}^{n} a_i(x, u) \, u_{x_i} = c(x, u) . $$ {#eq:pfo-quasilinear}
时间在这里并不特殊；它可能是一个变量$x_i$。我们写作$a = (a_1, \dots, a_n)$。设$a$和$c$在开集$W \subseteq \mathbb{R}^n \times \mathbb{R}$上属于类$C^1$。

方向$a(x, u)$要等$u$确定后才能确定。所以我们要同时追踪点和值。

::: definition def:pfo-characteristic-system (特征系统)
@eq:pfo-quasilinear的特征系统是自治系统
$$ x' = a(x, z) , \qquad z' = c(x, z) $$ {#eq:pfo-system}
其中$(x(s), z(s)) \in W$。
:::

::: lean def:pfo-characteristic-system
:::

::: lemma lem:pfo-graph (解由特征线构成)
设$u$是@eq:pfo-quasilinear在开集$N \subseteq \mathbb{R}^n$上的$C^1$解，设$x(s)$是$x' = a(x, u(x))$在$N$中的解。那么$(x(s), u(x(s)))$满足特征系统。
:::

::: proof
设 $z(s) = u(x(s))$。则 $x' = a(x, z)$，且 $z' = \sum_i u_{x_i}(x) \, a_i(x, u(x)) = c(x, u(x)) = c(x, z)$。
:::

::: lean lem:pfo-graph
:::

几何上，向量$(a, c)$在$\mathbb{R}^{n+1}$中与$u$的图像在每一点处相切。该图像是由系统的解编织成的曲面。要构建它，可以取一条由已知点组成的曲线，让方程组推动它，如@fig:pfo-characteristics-3d所示。

::: figure fig:pfo-characteristics-3d {fig=n9-pfo-characteristics-3d width=0.8}
方程$u_t + uu_x = 0$在$u(x, 0) = \frac{1}{1 + x^2}$、$0 \le t \le 1.2$条件下的解的图像。粗曲线是初始曲线。细线是特征线：每条特征线保持自己的高度，高度较高的特征线在$x$方向上移动得更快。
:::

## 曲面上的数据

设$u$的值在$n - 1$维曲面上给定。我们用一个$C^1$映射$\gamma \colon V \to \mathbb{R}^n$在开集$V \subseteq \mathbb{R}^{n-1}$上描述这个曲面，用一个$C^1$函数$g \colon V \to \mathbb{R}$描述这些值，其中$(\gamma(y), g(y)) \in W$。我们寻找$u$，使其满足
$$ u(\gamma(y)) = g(y) . $$ {#eq:pfo-data}
当$n = 2$时，这是一条带一个参数$y$的曲线。

::: definition def:pfo-noncharacteristic (非特征数据)
如果满足下面条件的$n \times n$矩阵可逆，则称数据$(\gamma, g)$在$y_0 \in V$处对@eq:pfo-quasilinear是**非特征的**。该矩阵的列为
$$ \frac{\partial \gamma}{\partial y_1}(y_0) , \; \dots , \; \frac{\partial \gamma}{\partial y_{n-1}}(y_0) , \; a\big( \gamma(y_0), g(y_0) \big) $$
可逆。
:::

::: lean def:pfo-noncharacteristic
:::

所以前$n - 1$列张成曲面的切空间，方向$a$指向其外部。值$g(y_0)$是条件的一部分，因为$a$依赖于它。对于一阶线性方程，在@def:pcl-characteristic-surface的意义下为特征的曲面，是指所有切空间都包含$a$的曲面。

@fig:pfo-noncharacteristic展示了$u_x + \frac12 u_y = 0$可能出现的问题，其解在斜率为$\frac12$的直线上是常数。与这些直线各相交一次的曲线，给每条直线赋一个值。沿其中一条直线走的曲线，则给同一条直线赋多个值，其余的直线则没有值。

::: figure fig:pfo-noncharacteristic {fig=n9-pfo-noncharacteristic width=0.95}
$u_x + \frac12 u_y = 0$的特征线。(a) 粗曲线与它相交的每条直线只相交一次，且方向与直线不同。所以它的值决定了这些直线上的$u$。(b) 粗曲线本身就是其中一条直线。它的值必须是常数，因此不能说明其他直线上的$u$。
:::

::: theorem thm:pfo-local (局部存在性与唯一性) {lean="none: Mathlib has no method of characteristics for a quasilinear first-order equation"}
设$n \ge 2$，设$a$和$c$在开集$W \subseteq \mathbb{R}^n \times \mathbb{R}$上属于$C^1$类，设$\gamma \colon V \to \mathbb{R}^n$和$g \colon V \to \mathbb{R}$在开集$V \subseteq \mathbb{R}^{n-1}$上属于$C^1$类，且对$y \in V$有$(\gamma(y), g(y)) \in W$。设数据在$y_0 \in V$处是非特征的。那么存在开集$V_0 \subseteq V$（满足$y_0 \in V_0$）和开集$N \subseteq \mathbb{R}^n$（满足$\gamma(V_0) \subseteq N$），使得恰有一个$C^1$函数$u \colon N \to \mathbb{R}$满足：在$N$中满足@eq:pfo-quasilinear，满足$(x, u(x)) \in W$，且对所有$y \in V_0$有$u(\gamma(y)) = g(y)$。
:::

::: proof
证明分为四个步骤。

1. 从每个数据点出发，求解特征方程组。
2. 证明：由反函数定理，这样得到的点$x$填满一个邻域。
3. 定义$u$并在此处验证该方程。
4. 证明：追踪第二个解的特征线，从而证明唯一性。

第一步。对$y \in V$，设$s \mapsto (X(y, s), Z(y, s))$是@eq:pfo-system满足$X(y, 0) = \gamma(y)$和$Z(y, 0) = g(y)$的最大解。$C^1$场的流在其开定义域（@cor:dep-ck）上属于$C^1$类。初始点$(\gamma(y), g(y))$是$y$的$C^1$函数。所以$X$和$Z$在包含$V \times \{0\}$的某个开集上属于$C^1$类。

第二步。因为$X(y, 0) = \gamma(y)$和$X_s = a(X, Z)$，$X$在$(y_0, 0)$处的导数是@def:pfo-noncharacteristic所给的矩阵，它可逆。由@thm:inverse-function，$X$把$(y_0, 0)$附近的某个开集一一映射到一个开集上，并有一个$C^1$逆映射。这个开集包含一个乘积集$B = V_0 \times (-\varepsilon, \varepsilon)$，其中$V_0$是$y_0$附近的开球。令$N = X(B)$。因为它包含$\gamma(V_0) = X(V_0 \times \{0\})$，且逆映射连续，所以它是开集。

第3步。对于$x \in N$，设$(y, s) \in B$为具有$X(y, s) = x$的点，且设$u(x) = Z(y, s)$。则$u$属于类别$C^1$、$(x, u(x)) \in W$和$u(\gamma(y)) = Z(y, 0) = g(y)$，适用于$y \in V_0$。对$u(X(y, s)) = Z(y, s)$在$s$中求导：
$$ \sum_i u_{x_i}(X) \, a_i(X, Z) = c(X, Z) , \qquad Z = u(X) . $$
这是@eq:pfo-quasilinear在点$X(y, s)$处的形式，$N$上的每一个点都有这种形式。

第四步。设$v$是满足定理条件的第二个解。固定$y \in V_0$。向量场$x \mapsto a(x, v(x))$在$N$上属于$C^1$类。设$x(s)$是$x' = a(x, v(x))$在$N$中满足$x(0) = \gamma(y)$的最大解，定义在区间$J$上。由@lem:pfo-graph，$(x(s), v(x(s)))$满足特征系统，且在$s = 0$处等于$(\gamma(y), g(y))$。由唯一性（@lem:exu-uniqueness），
$$ x(s) = X(y, s) , \quad v(x(s)) = Z(y, s) \qquad \text{for } s \in J \cap (-\varepsilon, \varepsilon) . $$ {#eq:pfo-second}
假设$J$在某点$s_1$处终止，且$0 < s_1 < \varepsilon$。由@eq:pfo-second，$x(s)$在$0 \le s < s_1$时仍位于集合$X(\{y\} \times [0, s_1])$中，而它是$N$的紧子集。这与@thm:exu-blowup矛盾。另一端同理，所以$J \supseteq (-\varepsilon, \varepsilon)$。因此对所有$(y, s) \in B$有$v(X(y, s)) = Z(y, s) = u(X(y, s))$，即在$N$上$v = u$。
:::

证明本身也是方法：解特征系统，由$x = X(y, s)$解出$(y, s)$，把结果代入$Z$。

定理是局部的，原因有两个。曲线可能离开$W$或爆破，映射$X$也可能不再是一一对应的。@sec:pfo-breaking研究第二个原因。

::: example ex:pfo-euler (齐次函数)
设$k$为一个实数，考虑
$$ xu_x + yu_y = ku , \qquad u(\cos \theta, \sin \theta) = g(\theta) , $$
在不含原点的平面上，设$g$属于$C^1$类，周期为$2\pi$。特征系统为$x' = x$、$y' = y$、$z' = kz$，其解为
$$ (x, y) = e^s (\cos \theta, \sin \theta) , \qquad z = e^{ks} g(\theta) . $$
数据在每个$\theta$处都是非特征的，因为方向$(x, y)$垂直于圆。这里$r = e^s$，所以在极坐标中$u = r^k g(\theta)$。这些就是$k$次齐次函数。所以该方程是欧拉恒等式（@prop:euler-homogeneous），而特征线是从原点出发的射线。该方法同时给出了这个恒等式及其逆命题。
:::

::: example ex:pfo-implicit (一个隐式解)
设$n = 1$，考虑满足$u(x, 0) = g(x)$的$u_t + a(u)u_x = 0$，其中$a$和$g$在$\mathbb{R}$上属于$C^1$类。在变量$(x, t)$中，方向为$(a(u), 1)$，数据曲线为$\gamma(\xi) = (\xi, 0)$。行列式$\det \begin{pmatrix} 1 & a \\ 0 & 1 \end{pmatrix} = 1$永不为$0$，所以数据在每一点都是非特征的。特征系统$x' = a(z)$、$t' = 1$、$z' = 0$给出
$$ x = \xi + a(g(\xi)) t , \qquad u = g(\xi) . $$ {#eq:pfo-lines}
因为$\xi = x - a(u)t$，解满足隐式方程$u = g(x - a(u)t)$。当$a(u) = u$且$g(x) = x$时，可以解出：$u = x - ut$，所以$u = \frac{x}{1 + t}$。当$g(x) = -x$时，得到$u = -\frac{x}{1 - t}$，它只在$t < 1$时是解。
:::

现在假设数据在$y_0$处是特征的，列$\partial\gamma/\partial y_j(y_0)$线性无关，并且在$\gamma(y_0)$附近存在一个$C^1$解。那么在$y_0$处有$a = \sum_j \lambda_j \, \partial\gamma/\partial y_j$，其中$\lambda_j$是某些数，于是
$$ c = \nabla u \cdot a = \sum_j \lambda_j \, \nabla u \cdot \frac{\partial \gamma}{\partial y_j} = \sum_j \lambda_j \frac{\partial g}{\partial y_j}(y_0) . $$
这是对数据的一个条件。若该条件不成立，则不存在$C^1$解。若数据在每一点都是特征的，且该条件成立，则可能存在无穷多个解（@exr:pfo-characteristic-data）。

::: check chk:pfo-quasilinear
1. 写出$u_x + uu_y = -u$的特征系统，并求解。
2. 对$yu_x + xu_y = 0$，直线$y = 1$上的哪些点处数据是非特征的？直线$y = x$上的哪些点处数据是非特征的？
3. 在$u(x, 0) = 1$条件下解$u_x + u_y = u^2$。解在哪里存在？
:::
