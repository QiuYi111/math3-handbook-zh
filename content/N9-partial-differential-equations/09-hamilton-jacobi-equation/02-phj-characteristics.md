---
title: 携带斜率的特征线
---

现在考虑最一般形式的一阶方程，
$$ F(\nabla u, u, x) = 0 , $$ {#eq:phj-general}
其中$F(p, z, x)$是定义在开集$W \subseteq \mathbb{R}^n \times \mathbb{R} \times \mathbb{R}^n$上的实值$C^2$类函数。解$u$被理解为满足$(\nabla u(x), u(x), x) \in W$。对于速度为$c$且属于$C^2$类的eikonal方程，我们可以取$F = \frac12 \big( |p|^2 - c(x)^{-2} \big)$。

对于拟线性方程，系数给出一个方向。这里的方向一开始看不出来，所以我们对方程求导。设$u$属于$C^2$类。@eq:phj-general关于$x_i$的导数是
$$ \sum_{j=1}^n F_{p_j} u_{x_j x_i} + F_z u_{x_i} + F_{x_i} = 0 . $$ {#eq:phj-differentiated}
这个方程关于二阶导数是线性的，并且是关于$u_{x_i}$的输运方程，方向为$D_pF$。因此我们沿这个方向走。

::: proposition prop:phj-characteristics (特征方程组), a long computation not done here"}
设$u$是@eq:phj-general在开集$N \subseteq \mathbb{R}^n$上的$C^2$解，并设$x(s)$是$x' = D_pF(\nabla u(x), u(x), x)$在$N$中的解。则$z(s) = u(x(s))$和$p(s) = \nabla u(x(s))$与$x(s)$一起满足
$$ x' = D_pF , \qquad z' = p \cdot D_pF , \qquad p' = -D_xF - pF_z , $$ {#eq:phj-system}
其中$F$的导数在$(p(s), z(s), x(s))$处取值。
:::

::: proof
第一个方程由假设成立。链式法则给出$z' = \nabla u \cdot x' = p \cdot D_pF$和$p_i' = \sum_j u_{x_i x_j} x_j' = \sum_j u_{x_i x_j} F_{p_j}$。由二阶导数的对称性和@eq:phj-differentiated，这个式子等于$-F_{x_i} - F_z p_i$。
:::

方程组@eq:phj-system有$2n + 1$个方程、$2n + 1$个函数，且其中不出现$u$。因此可以在知道$u$之前先解出它。函数$F$在每条解上为常数，因为
$$ \frac{d}{ds} F(p, z, x) = D_pF \cdot (-D_xF - pF_z) + F_z \, p \cdot D_pF + D_xF \cdot D_pF = 0 . $$ {#eq:phj-constant}

::: definition def:phj-strip (特征带)
@eq:phj-system的一个解$(x(s), z(s), p(s))$，若满足$F(p(s), z(s), x(s)) = 0$，则称为方程@eq:phj-general的**特征带**。
:::

::: lean def:phj-strip
:::

点$(x(s), z(s))$沿$\mathbb{R}^{n+1}$中的一条曲线移动，$p(s)$是过该点的一个小平面的斜率。方程$z' = p \cdot x'$说明该曲线与这些小平面相切。因此这些小块拼成曲面上的一条窄带，如@fig:phj-strip所示。

::: figure fig:phj-strip {fig=n9-phj-strip width=0.8}
$u_x u_y = u$在$u(0, y) = y^2$情况下的特征带。粗曲线是在$\frac12 \le y \le \frac32$的条件下，位于$y$轴上的初始曲线$z = y^2$。从它的四个点各引出一条特征线，分别是$x = 2\eta(e^s - 1)$、$y = \frac{\eta}{2}(e^s + 1)$、$z = \eta^2 e^{2s}$，其中$\eta = 0.6, 0.9, 1.2, 1.5$且$0 \le s \le 0.45$。每个小平面块的斜率是$p(s)$。$z$轴按因子$0.4$绘制。
:::

## 表面的数据

与@sec:pfo-quasilinear中一样，数据在曲面$x = \gamma(y)$、$y \in V \subseteq \mathbb{R}^{n-1}$上由$u(\gamma(y)) = g(y)$给出。为了启动方程组，我们还需要斜率$q(y) = \nabla u(\gamma(y))$。数据对它有限制：对$u(\gamma(y)) = g(y)$关于$y_j$求导，再结合方程，得到
$$ q(y) \cdot \frac{\partial \gamma}{\partial y_j}(y) = \frac{\partial g}{\partial y_j}(y) \quad (1 \le j \le n - 1) , \qquad F(q(y), g(y), \gamma(y)) = 0 . $$ {#eq:phj-admissible}
这$n$个方程关于$q(y)$的$n$个分量可能无解，也可能有多个解。对于一条直线上的$|\nabla u| = 1$和$u = 0$，有两个解，即两个单位法向量：前沿可以向任一侧移动。因此，一个点$y_0$处的斜率属于数据的一部分。

::: theorem thm:phj-local (局部存在性与唯一性) {lean="none: Mathlib has no method of characteristics for a fully nonlinear first-order equation"}
设$n \ge 2$，设$F$在$W$上属于$C^2$类，并设$\gamma \colon V \to \mathbb{R}^n$和$g \colon V \to \mathbb{R}$在开集$V \subseteq \mathbb{R}^{n-1}$上属于$C^2$类。设$y_0 \in V$，并设$p_0 \in \mathbb{R}^n$在$y_0$处代替$q(y_0)$满足@eq:phj-admissible，且$(p_0, g(y_0), \gamma(y_0)) \in W$。假设以$n \times n$的列为列的矩阵
$$ \frac{\partial \gamma}{\partial y_1}(y_0) , \; \dots , \; \frac{\partial \gamma}{\partial y_{n-1}}(y_0) , \; D_pF\big( p_0, g(y_0), \gamma(y_0) \big) $$ {#eq:phj-noncharacteristic}
可逆。则存在开集$V_0 \subseteq V$，其中$y_0 \in V_0$，以及开集$N \subseteq \mathbb{R}^n$，其中$\gamma(V_0) \subseteq N$，使得恰好有一个$C^2$函数$u \colon N \to \mathbb{R}$，它在$N$中满足@eq:phj-general，对所有$y \in V_0$满足$u(\gamma(y)) = g(y)$，且$\nabla u(\gamma(y_0)) = p_0$。
:::

::: proof
与@thm:pfo-local相比，新的步骤是第3步。

第1步：求$y_0$附近的斜率。设在$j < n$和$F(q, g(y), \gamma(y))$处，$G(q, y) \in \mathbb{R}^n$的分量为$q \cdot \gamma_{y_j}(y) - g_{y_j}(y)$。它属于$C^1$类，因为$\gamma$和$g$属于$C^2$类，且$G(p_0, y_0) = 0$。函数$G$在$(p_0, y_0)$处关于$q$的导数是矩阵@eq:phj-noncharacteristic的转置，因此可逆。由@thm:implicit-function，存在定义在开球$V_1 \ni y_0$上的$C^1$函数$q$，满足$G(q(y), y) = 0$和$q(y_0) = p_0$。取$V_1$足够小，使得对一切$y \in V_1$，在$y$处以$q(y)$构成的矩阵@eq:phj-noncharacteristic都可逆。

第2步：函数$u$和场$p$。对于$y \in V_1$，设$(X, Z, P)(y, s)$是@eq:phj-system的满足$(\gamma(y), g(y), q(y))$在$s = 0$处取值的解。系统的右端属于$C^1$类，因为$F$属于$C^2$类。由@cor:dep-ck可知，$X, Z, P$在$V_1 \times \{0\}$附近是关于$(y, s)$的$C^1$类函数。函数$X$在$(y_0, 0)$处的导数是矩阵@eq:phj-noncharacteristic。由@thm:inverse-function可知，存在一个以$y_0$为中心的开球$V_0 \subseteq V_1$和一个$\varepsilon > 0$，使得$X$将$B = V_0 \times (-\varepsilon, \varepsilon)$一一映射到开集$N$上。在$B$的每一点处，导数都可逆，且其逆是$C^1$类的。设$u = Z \circ X^{-1}$和$p = P \circ X^{-1}$在$N$上成立。两者都是$C^1$类，且由@eq:phj-constant可知，$F(P, Z, X) = 0$在$B$上成立。

第3步：$p = \nabla u$。方程组包含$Z_s = P \cdot X_s$。我们断言：对于$j < n$，$r_j = Z_{y_j} - P \cdot X_{y_j}$在$B$上也为$0$。在$s = 0$处，这是@eq:phj-admissible的第一部分。由方程组，导数$X_s$和$Z_s$是$(y, s)$的$C^1$类函数。因此$X_{y_j}(y, s) = \gamma_{y_j}(y) + \int_0^s (X_s)_{y_j} \, d\sigma$（@lem:li-differentiate-under），且$X_{y_j}$在$s$中有导数$(X_s)_{y_j}$。对$Z$也一样。因此$\partial_s r_j = (P \cdot X_s)_{y_j} - P_s \cdot X_{y_j} - P \cdot (X_s)_{y_j} = P_{y_j} \cdot X_s - P_s \cdot X_{y_j}$。代入$X_s = D_pF$和$P_s = -D_xF - PF_z$，再对$F(P, Z, X) = 0$关于$y_j$求导：
$$ \partial_s r_j = P_{y_j} \cdot D_pF + D_xF \cdot X_{y_j} + F_z P \cdot X_{y_j} = -F_z Z_{y_j} + F_z P \cdot X_{y_j} = -F_z r_j . $$
这是一个关于$s$的线性微分方程，初值为$0$，因此$r_j = 0$。

现在对$u(X(y, s)) = Z(y, s)$求导。对于每个$n$个参数，我们得到$\nabla u(X) \cdot \partial X = \partial Z = P \cdot \partial X$。$n$个向量$\partial X$是$\mathbb{R}^n$的一个基，因此$\nabla u(X) = P$，即$\nabla u = p$在$N$上成立。

第4步：$u$是一个解。由于$p$属于$C^1$类，$u$属于$C^2$类。在$x = X(y, s)$处有$F(\nabla u, u, x) = F(P, Z, X) = 0$。另外还有$u(\gamma(y)) = Z(y, 0) = g(y)$和$\nabla u(\gamma(y_0)) = q(y_0) = p_0$。

步骤5：唯一性。设$v$是另一个满足这些性质的$C^2$解，定义在$N$上。它的斜率$\tilde q(y) = \nabla v(\gamma(y))$满足$G(\tilde q(y), y) = 0$和$\tilde q(y_0) = p_0$。满足$\tilde q(y) = q(y)$的$y \in V_0$集合在$V_0$中是闭合的且非空。它也是开集：在其中一点$y_1$附近，隐函数定理在$(q(y_1), y_1)$处说明，$G(\cdot, y) = 0$在$q(y_1)$附近仅有唯一解。由于球体$V_0$是连通的，故$\tilde q = q$。现在设$x(s)$是满足$x' = D_pF(\nabla v(x), v(x), x)$且具有$x(0) = \gamma(y)$的解。由@prop:phj-characteristics可知，$(x, v(x), \nabla v(x))$满足@eq:phj-system，且初始值为$(\gamma(y), g(y), q(y))$。由唯一性（@lem:exu-uniqueness）可知，只要它存在，就有$(X, Z, P)(y, s)$。它在$|s| < \varepsilon$上存在，因为$x(s)$在每个更小的区间上都保持在$N$的一个紧子集中，如@thm:pfo-local证明的第4步所示。因此$v(X(y, s)) = Z(y, s) = u(X(y, s))$在$B$上成立，且$v = u$。
:::

::: example ex:phj-product (两个导数的乘积)
考虑平面中的$u_x u_y = u$，具有$u(0, y) = y^2$。这里$F = p_1p_2 - z$，该系统为
$$ x' = p_2 , \quad y' = p_1 , \quad z' = 2p_1p_2 , \quad p_1' = p_1 , \quad p_2' = p_2 . $$
在点$(0, \eta)$处，数据给出$p_2 = 2\eta$，方程给出$p_1p_2 = \eta^2$，因此当$\eta \ne 0$时$p_1 = \frac{\eta}{2}$。矩阵@eq:phj-noncharacteristic的列是$(0, 1)$和$(p_2, p_1)$，行列式为$-2\eta \ne 0$。该方程组的解为
$$ x = 2\eta (e^s - 1) , \qquad y = \tfrac{\eta}{2} (e^s + 1) , \qquad z = \eta^2 e^{2s} . $$
由于 $\frac x2 + 2y = 2\eta e^s$，我们得到 $u = z = \frac{1}{16} (x + 4y)^2$。验证：$u_x u_y = \frac{x + 4y}{8} \cdot \frac{x + 4y}{2} = u$。
:::

对于拟线性方程，$F = a(x, z) \cdot p - c(x, z)$。于是@eq:phj-system的前两个方程是$x' = a$和$z' = c$，不含$p$，我们又回到@def:pfo-characteristic-system。在那里，$C^1$类数据就够了。这里斜率是初值的一部分，必须是$y$的$C^1$类函数，因此数据必须是$C^2$类。

::: check chk:phj-characteristics
1. 为$u_{x_1} + (u_{x_2})^2 = 0$写出系统@eq:phj-system。
2. 方程@eq:phj-admissible对满足$u(x, 0) = x$的$u_x^2 + u_y^2 = 4$允许哪些斜率$q$？对$u(x, 0) = 3x$呢？
:::
