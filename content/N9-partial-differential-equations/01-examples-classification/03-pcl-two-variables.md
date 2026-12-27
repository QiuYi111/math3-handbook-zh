---
title: 二元二阶方程
---

本节研究方程
$$ a\, u_{xx} + 2b\, u_{xy} + c\, u_{yy} + H(x, y, u, u_x, u_y) = 0 $$ {#eq:pcl-second-order}
其中开集$U \subseteq \mathbb{R}^2$。系数$a$、$b$、$c$是$(x, y)$的连续实函数，且每一点都满足$(a, b, c) \ne (0, 0, 0)$。解$u$属于$C^2$类，因此由@thm:schwarz有$u_{xy} = u_{yx}$。

::: definition def:pcl-types (三种类型)
在$U$点处，方程@eq:pcl-second-order是

1. 如果$b^2 - ac > 0$，则称为**双曲方程**；
2. 如果$b^2 - ac = 0$，则称为**抛物方程**；
3. 如果$b^2 - ac < 0$，则称为**椭圆方程**。

如果方程在$U$的每一点都具有这种类型，就称它在$U$上是这种类型的。
:::

::: lean def:pcl-types
:::

当$y = t$时，波动方程$c^2 u_{xx} - u_{tt} = 0$有$b^2 - ac = c^2 > 0$：它是双曲的。热传导方程$k u_{xx} - u_t = 0$有$b = c = 0$：它是抛物线的。拉普拉斯方程有$b^2 - ac = -1$：它是椭圆的。

这些名称来源于圆锥曲线。将数字$p$和$q$代入$\partial_x$和$\partial_y$的位置，顺序为$2$的项构成二次型。
$$ Q(p, q) = a p^2 + 2b\, pq + c q^2 = \begin{bmatrix} p & q \end{bmatrix} \begin{bmatrix} a & b \\ b & c \end{bmatrix} \begin{bmatrix} p \\ q \end{bmatrix} . $$ {#eq:pcl-form}
@fig:pcl-conics展示了三个模型方程的曲线$Q = 1$。

::: figure fig:pcl-conics {fig=n9-pcl-conics width=0.95}
等值线$Q(p, q) = 1$。（a）$Q = p^2 + q^2$，椭圆型：闭合曲线。（b）$Q = p^2$，抛物线型：两条平行直线。（c）$Q = p^2 - q^2$，双曲型：两支。在（c）中的虚线上有$Q = 0$。
:::

## 新坐标

一个点附近的变量替换，是点附近一对$C^2$类的$\xi = \xi(x, y)$、$\eta = \eta(x, y)$，其雅可比矩阵$J = \begin{bmatrix} \xi_x & \xi_y \\ \eta_x & \eta_y \end{bmatrix}$可逆。由@thm:inverse-function知，它在该点附近有一个$C^1$类的逆映射；又由导数公式可知，这个逆映射属于$C^2$类。记作$u(x, y) = v(\xi(x, y), \eta(x, y))$。由链式法则得$u_x = v_\xi \xi_x + v_\eta \eta_x$，于是
$$ u_{xx} = v_{\xi\xi} \xi_x^2 + 2 v_{\xi\eta} \xi_x \eta_x + v_{\eta\eta} \eta_x^2 + v_\xi \xi_{xx} + v_\eta \eta_{xx} . $$ {#eq:pcl-uxx}
导数$u_{xy}$和$u_{yy}$具有相同的形式。最后两项关于$v$都是$1$阶的。因此，新方程为$A v_{\xi\xi} + 2B v_{\xi\eta} + C v_{\eta\eta} + \dots = 0$，其中省略号部分只含$\xi$、$\eta$、$v$、$v_\xi$和$v_\eta$。
$$ \begin{aligned} A &= a \xi_x^2 + 2b\, \xi_x \xi_y + c \xi_y^2 , \\ B &= a \xi_x \eta_x + b (\xi_x \eta_y + \xi_y \eta_x) + c \xi_y \eta_y , \\ C &= a \eta_x^2 + 2b\, \eta_x \eta_y + c \eta_y^2 . \end{aligned} $$ {#eq:pcl-new-coefficients}
所以$A = Q(\nabla \xi)$和$C = Q(\nabla \eta)$。

::: proposition prop:pcl-invariant (类型不依赖于坐标。)
由@eq:pcl-new-coefficients得$B^2 - AC = (\det J)^2 (b^2 - ac)$。因此，变量替换在每一点都保持类型不变。
:::

::: proof
设$M$为$Q$在@eq:pcl-form中的矩阵。$J$的行是$\nabla \xi$和$\nabla \eta$，因此@eq:pcl-new-coefficients说明新矩阵是$J M J^{\mathsf T}$。其行列式为$AC - B^2 = (\det J)^2 (ac - b^2)$，且$(\det J)^2 > 0$。
:::

::: lean prop:pcl-invariant
:::

@exr:pcl-invariant要求给出第二种证明，且不使用矩阵。

::: example ex:pcl-wave-variables (变量$x + ct$和$x - ct$下的波动方程)
在平面上取$c^2 u_{xx} - u_{tt} = 0$，设$c > 0$，并令$\xi = x + ct$、$\eta = x - ct$。系数为$c^2$$0$和$-1$，且$\xi_x = \eta_x = 1$、$\xi_t = c$、$\eta_t = -c$。因此$A = c^2 - c^2 = 0$、$C = 0$和$B = c^2 + c^2 = 2c^2$。$\xi$和$\eta$的二阶导数为$0$，方程变为$4c^2 v_{\xi\eta} = 0$。

所以$(v_\xi)_\eta = 0$，且对某个连续的$\varphi$有$v_\xi = \varphi(\xi)$。设$F$是$\varphi$的一个原函数。则$(v - F(\xi))_\xi = 0$，所以$v = F(\xi) + G(\eta)$，于是
$$ u(x, t) = F(x + ct) + G(x - ct) . $$ {#eq:pcl-two-waves}
每个$C^2$类的解，都是一个向左传播的波与一个向右传播的波之和。反之，任取$C^2$类的$F$和$G$，就得到一个解。达朗贝尔在1747年发现了这种形式[@dalembert1747]。图@fig:pcl-characteristics展示了这两族直线。
:::

::: figure fig:pcl-characteristics {fig=n9-pcl-characteristics width=0.7}
$c = 1$时波动方程的特征线。在@eq:pcl-two-waves中，$F$在每条虚线上为常数，$G$在每条实线上为常数。
:::

## 满足$Q = 0$的曲线

波动方程变得简单，因为 $Q(\nabla \xi) = Q(\nabla \eta) = 0$。我们一般寻找这样的函数。设 $a \ne 0$，且设 $\varphi$满足 $Q(\nabla \varphi) = 0$ 和 $\varphi_y \ne 0$。在 $\varphi$ 为常数的曲线 $y = y(x)$ 上有 $\varphi_x + \varphi_y y' = 0$。将 $\varphi_x = -y' \varphi_y$ 代入 $Q(\nabla \varphi) = 0$，并除以 $\varphi_y^2$：
$$ a\, y'^2 - 2b\, y' + c = 0 , \qquad y' = \frac{b \pm \sqrt{b^2 - ac}}{a} . $$ {#eq:pcl-characteristic-ode}
这个常微分方程的解称为@eq:pcl-second-order的特征线。双曲情形有两族，抛物情形有一族，椭圆情形没有。

::: pitfall pit:pcl-sign (中间项的符号)
关于$y'$的方程是$-2b$。对于$u_{xx} + 2 u_{xy} - 3 u_{yy} = 0$，斜率满足$y'^2 - 2y' - 3 = 0$，所以斜率是$3$和$-1$，不是$-3$和$1$。验证一下：$\varphi = y - 3x$有$\nabla \varphi = (-3, 1)$和$Q(-3, 1) = 9 - 6 - 3 = 0$。
:::

::: lemma lem:pcl-first-integral (在解曲线上为常数的函数) {lean="none: Mathlib has no solution curves of a first-order linear equation in two variables and no first integrals"}
设$\lambda$是$(x_0, y_0)$附近的一个实值$C^\infty$函数。那么在$(x_0, y_0)$附近存在一个$C^\infty$函数$\varphi$，满足$\varphi_x + \lambda \varphi_y = 0$和$\varphi_y \ne 0$。
:::

::: proof
设$Y(x; s)$是$y' = \lambda(x, y)$满足$y(x_0) = s$的解。由@thm:exu-picard-lindelof和@cor:dep-ck，当$(x, s)$在$(x_0, y_0)$附近时，它存在且属于$C^\infty$类。映射$(x, s) \mapsto (x, Y(x; s))$在$(x_0, y_0)$处的雅可比行列式为$\partial_s Y(x_0; y_0) = 1$。由@thm:inverse-function，它在该点附近有逆映射$(x, y) \mapsto (x, \varphi(x, y))$；又由逆函数的导数公式，$\varphi$属于$C^\infty$类。对$\varphi(x, Y(x; s)) = s$关于$x$求导，得$\varphi_x + \lambda \varphi_y = 0$；关于$s$求导，得$\varphi_y \, \partial_s Y = 1$。因此$\varphi_y \ne 0$。
:::

## 标准形式

如果点附近的一个实函数，可写成关于$x - x_0$和$y - y_0$、在该点附近收敛的幂级数之和，就称它在该点附近实解析。下一定理中，“低阶项”是指$\xi$、$\eta$、$v$、$v_\xi$和$v_\eta$的函数。

::: theorem thm:pcl-canonical (标准形式) {lean="none: needs local characteristic coordinates from the inverse function theorem and the change of variables in a second-order operator, which Mathlib does not have"}
设$a$、$b$、$c$在点$P$附近属于$C^\infty$类，且在$P$处满足$(a, b, c) \ne (0, 0, 0)$。假设@eq:pcl-second-order在$P$附近所有点处类型相同。那么在$P$附近存在一个$C^\infty$类的变量替换，使得方程除以一个无零点的函数后变为以下形式：

1. 双曲情形：$v_{\xi\eta} + \text{lower terms} = 0$；
2. 抛物情形：$v_{\eta\eta} + \text{lower terms} = 0$；
3. 椭圆情形：$v_{\xi\xi} + v_{\eta\eta} + \text{lower terms} = 0$，其中$a$、$b$、$c$为常数或在$P$附近实解析。
:::

::: proof
计划：第一步得到$a \ne 0$，第二步到第四步在三种情形中选择$\xi$和$\eta$。设$d = b^2 - ac$和$P = (x_0, y_0)$。

第1步：可以取$a(P) \ne 0$。如果$a(P) = 0$而$c(P) \ne 0$，就交换$x$和$y$。如果$a(P) = c(P) = 0$，那么$b(P) \ne 0$。在变量$x' = x + y$、$y' = y$下，新的第一个系数是$Q(1, 1) = 2b(P) \ne 0$。这两种变换都是线性的，所以系数仍保持光滑、常数或实解析，并且类型不变。我们在$P$附近讨论，那里$a \ne 0$。

第2步：双曲情形。这里$d > 0$，所以$\lambda_\pm = (b \pm \sqrt d)/a$属于$C^\infty$类，且$\lambda_+ \ne \lambda_-$、$a \lambda_\pm^2 - 2b \lambda_\pm + c = 0$。设$\xi$和$\eta$分别是$\lambda_+$和$\lambda_-$对应的@lem:pcl-first-integral函数。则$\xi_x = -\lambda_+ \xi_y$，所以
$$ A = \xi_y^2 (a \lambda_+^2 - 2b \lambda_+ + c) = 0 , $$
同样，$C = 0$。雅可比行列式为$\xi_x \eta_y - \xi_y \eta_x = (\lambda_- - \lambda_+) \xi_y \eta_y \ne 0$。由@prop:pcl-invariant，$B^2 = (\det J)^2 d > 0$，所以可以除以$2B$。

第3步：抛物情形。这里$d = 0$，且$\lambda = b/a$是斜率方程的二重根。设$\xi$是$\lambda$对应的@lem:pcl-first-integral函数，并令$\eta = x$。那么与第2步相同，有$A = 0$，并且$\det J = \xi_x \cdot 0 - \xi_y \cdot 1 \ne 0$。由@prop:pcl-invariant，$B^2 - AC = 0$，所以$B = 0$。最后，$C = Q(1, 0) = a \ne 0$，再除以$a$。

第4步：椭圆情形。这里$d < 0$。令$\lambda = (b + i\sqrt{-d})/a$，于是同样有$a\lambda^2 - 2b\lambda + c = 0$。假设复函数$\varphi$在$P$附近属于$C^\infty$类，并满足
$$ \varphi_x + \lambda \varphi_y = 0 , \qquad \varphi_y(P) = 1 , $$ {#eq:pcl-complex-first-integral}
并令$\xi = \operatorname{Re} \varphi$、$\eta = \operatorname{Im} \varphi$。第2步的计算给出$a \varphi_x^2 + 2b \varphi_x \varphi_y + c \varphi_y^2 = 0$。在这式中代入$\varphi = \xi + i\eta$。由@eq:pcl-new-coefficients，左边为$A - C + 2iB$，所以$A = C$和$B = 0$。在$P$处，$\xi_y = 1$和$\eta_y = 0$，并且$\eta_x = -\operatorname{Im} \lambda$。所以$\det J = \operatorname{Im} \lambda \ne 0$在$P$处成立，由连续性，在$P$附近也成立。由@prop:pcl-invariant得$A^2 = AC - B^2 > 0$，于是除以$A$。

下面求出$\varphi$。如果$a$、$b$、$c$是常数，就取$\varphi = y - \lambda x$。现在设它们在$P$附近实解析。当复$x$和$y$分别在$x_0$和$y_0$附近时，它们的幂级数也收敛。因为在$P$处有$a \ne 0$和$-d > 0$，所以由$\lambda$的公式得到的一个函数，在$P$附近的$\mathbb{C}^2$中连续，且对每个变量分别全纯。令$|\lambda| \le K$和$|\lambda_y| \le K$分别对应$|x - x_0| \le r$、$|y - y_0| \le r$。选取$h > 0$，使$h \le r$、$hK \le r/2$且$hK \le \frac12$。当$|z - x_0| \le h$、且$|s - y_0| \le r/2$时，令$Y_0 = s$，并令
$$ Y_{k+1}(z; s) = s + \int_{x_0}^z \lambda(\zeta, Y_k(\zeta; s)) \, d\zeta , $$
积分沿该线段取。归纳得$|Y_k - y_0| \le r$。每个$Y_k$都连续，并且对$z$和对$s$分别全纯（@prop:cif-integral-holomorphic）。两个$\lambda$值在同一个$\zeta$处相差至多是$K$乘以距离，所以$\sup |Y_{k+1} - Y_k| \le \frac12 \sup |Y_k - Y_{k-1}|$。因此$Y_k$一致收敛于函数$Y$，由@thm:cif-weierstrass知它对$z$和$s$分别全纯。极限满足$Y_z = \lambda(z, Y)$和$Y(x_0; s) = s$。

设$x$为实数，考虑映射$(x, s) \mapsto (x, Y(x; s))$，它是$\mathbb{R} \times \mathbb{C} = \mathbb{R}^3$上的映射。它属于$C^\infty$类：由柯西导数公式（@thm:cif-derivative-formula）可知，$Y$关于$z$和$s$的所有导数都是连续的，正如@lem:pcl-loss的证明所示。在$(x_0, y_0)$处有$\partial_s Y = 1$，因此它的导数可逆。由@thm:inverse-function可知，在$P$附近，$(x, y)$有一个光滑的逆映射$(x, y) \mapsto (x, \varphi(x, y))$，它定义在$\mathbb{R} \times \mathbb{C}$上。固定$x$时，函数$y \mapsto \varphi(x, y)$是一个导数不为零的全纯函数的逆，所以它是全纯的（@prop:conf-inverse）。如同@lem:pcl-first-integral的证明，$\varphi(x, Y(x; s)) = s$关于$x$的导数给出$\varphi_x + \lambda \varphi_y = 0$。由于$\varphi(x_0, y) = y$，也有$\varphi_y(P) = 1$。现在把$\varphi$限制在实数$y$上。
:::

若$H$关于$u$、$u_x$和$u_y$是线性的，则由@eq:pcl-uxx可知低阶项也是线性的。在双曲情形下，变量$\xi + \eta$和$\xi - \eta$给出另一种形式$v_{\xi\xi} - v_{\eta\eta} + \text{lower terms} = 0$。

::: remark rem:pcl-smooth-elliptic (椭圆情形下的光滑系数（已陈述）)
第三部分对所有属于$C^\infty$类的系数都成立。上面的证明没有给出这一点，因为光滑的$\lambda$在复点处没有值。方程$A = C$、$B = 0$的解称为等温坐标。陈证明了这样的解存在[@chern1955]。
:::

## 会改变类型的方程

::: example ex:pcl-tricomi (特里科米方程)
特里科米方程是$y u_{xx} + u_{yy} = 0$。这里$a = y$，$b = 0$，$c = 1$，$b^2 - ac = -y$。所以当$y < 0$时它是双曲型的；在直线$y = 0$上它是抛物型的；当$y > 0$时它是椭圆型的。

当$y < 0$时，方程@eq:pcl-characteristic-ode是$y\, y'^2 + 1 = 0$，即$\frac{dx}{dy} = \pm \sqrt{-y}$。它的解是
$$ x \pm \tfrac23 (-y)^{3/2} = \text{const} . $$ {#eq:pcl-tricomi-curves}
在点$(x_0, 0)$处，两条曲线相交，并且有共同的竖直切线。对$\xi = x + \frac23 (-y)^{3/2}$、$\eta = x - \frac23 (-y)^{3/2}$和$s = \sqrt{-y}$，我们有$\xi_y = -s$，$\eta_y = s$，$\xi_{yy} = \frac{1}{2s}$，$\eta_{yy} = -\frac{1}{2s}$。所以$A = C = 0$，$B = -2s^2$。方程变为$-4s^2 v_{\xi\eta} + \frac{1}{2s} (v_\xi - v_\eta) = 0$。由于$\xi - \eta = \frac43 s^3$，它变成
$$ v_{\xi\eta} = \frac{v_\xi - v_\eta}{6 (\xi - \eta)} . $$
在直线$y = 0$上，系数没有极限。在这条直线上，$\xi = \eta$，类型发生改变。@fig:pcl-tricomi画出了这些曲线。
:::

::: figure fig:pcl-tricomi {fig=n9-pcl-tricomi width=0.85}
特里科米方程。在直线$y = 0$上方，它没有实特征线。在直线下方，两族曲线@eq:pcl-tricomi-curves从该直线竖直出发。
:::

::: check chk:pcl-two-variables
1. 求$u_{xx} + 2x u_{xy} + y u_{yy} = 0$在点$(2, 1)$、$(1, 1)$和$(0, 1)$处的类型。
2. 求$u_{xx} - 4 u_{yy} = 0$的特征线，并求出它在整个平面上所有属于$C^2$类的解。
3. 为何变量替换无法将热方程化为形式$v_{\xi\xi} + v_{\eta\eta} + \dots = 0$？
:::
