---
title: 答案与解法
---

## 自我检测

::: answer chk:pcrv-opening
1. $x^3 + y^3 - 3xy$的最低次部分是$-3xy$。对第二条曲线，我们计算$(1 + x)^2 + (1 + y)^2 - 2 = 2x + 2y + x^2 + y^2$，所以最低次部分是$2x + 2y$。
2. 我们得到$ty = t^2x^2 + t^3x^3$，即$y = tx^2 + t^2x^3$。当$t$很小时，可以看到直线$y = 0$。
3. 在$\mathbb{C}$上有$x^2 + y^2 = (y - ix)(y + ix)$。这是两条在原点相交的直线，原点是它们唯一的实点。
:::

::: answer chk:pcrv-curves
1. 该多项式是$x^2z(y - z)(y + z)$。因子$x$的重数为$2$，而$z$、$y - z$和$y + z$的重数为$1$。在特征$2$下，该多项式为$x^2z(y + z)^2$。这时它有三个因子，其中$x$和$y + z$的重数为$2$。
2. 由@eq:pcrv-dimension可知$5 \cdot 8/2 = 20$。
3. 对$z = 0$，我们得到$x^3 + y^3 = 0$。所以这些点是满足$\varepsilon^3 = 1$的$[1 : -\varepsilon : 0]$，共三个点。
:::

::: answer chk:pcrv-multiplicity
1. 最低部分是 $x^3 - xy^2 = x(x - y)(x + y)$。重数是 $3$，切线是 $x = 0$、$y = x$ 和 $y = -x$。它们不同是因为 $\operatorname{char} k \ne 2$。所以原点是一个普通的三重点。
2. $L^3$的最低次部分是$L$的方程的三次方。所以重数为$3$，且$L$是唯一的切线，其重数为$3$。
3. 令$p = [0 : 0 : 1]$。多项式$F(x, y, 1)$不是$0$，且次数至多为$d$，所以它的最低次部分的次数至多为$d$。我们有$m_p(F) = d$，当且仅当$F(x, y, 1)$的每一项次数都是$d$。这意味着$F$只是$x$和$y$的齐次多项式，所以它是$d$条过$p$的直线的乘积。
:::

::: answer chk:pcrv-order
1. 切线是$y = 0$，$x$是一个一致化参数。在抛物线$y = x^2$上，因此$y$的阶为$2$。函数$y - x = x(x - 1)$的阶为$1$，$y^3 - x^5 = x^5(x - 1)$的阶为$5$。
2. 设$L$为经过两个三重点的直线。由于$3 + 3 > 4$，由@prop:pcrv-lines的第三部分可知，$L$是一个分支。
3. 这里$f = y^2 - x^3$属于$\mathfrak{n}^2$，所以它在$\mathfrak{n}/\mathfrak{n}^2$中的类是$0$。$R/(f)$的极大理想仍需要两个生成元，所以$R/(f)$不是正则的。
:::

::: answer chk:pcrv-double
1. 对于$f = y^2 - x^2y - x^3$，$f_y = 2y - x^2$的零点为$a = \frac{1}{2}x^2$，且$g = -x^3 - \frac{1}{4}x^4$的阶为$3$。所以类型是$A_2$。对于$f = y^2 - 2x^3y$，我们得到$a = x^3$和$g = -x^6$，所以类型是$A_5$。
2. 在@eq:pcrv-normal中，单位$w$保留在$s^2y^2 - x^{n + 1}$前面。如果定义中不包含单位，我们还需要把$x$乘以$w$的一个$n + 1$次根。若$\operatorname{char} k$整除$n + 1$，这样的根可能不存在。
3. 形式等价的点，切线条数相同。曲线$xy = 0$有两条切线。在特征$2$下，$y^2 - x^2$的最低次部分是$(y - x)^2$，而对于$n \ge 2$，$y^2 - x^{n + 1}$的最低次部分是$y^2$，所以这些曲线都只有一条切线。@lem:pcrv-square的证明失效，因为$f_y$的导数取值为$2c = 0$，Hensel引理不适用。
:::

::: answer chk:pcrv-hessian
1. 对于$d = 2$，矩阵$H = H(F)$是常数，且@eq:pcrv-euler-second说明$\nabla F = a^{\mathsf{T}}H$在点$[a]$处成立。若$\det H = 0$，则存在一个$a \ne 0$，满足$a^{\mathsf{T}}H = 0$。于是$2F(a) = \nabla F \cdot a = 0$，且$[a]$是奇点。所以对光滑二次曲线$h_F$是不等于$0$的常数。由@thm:pcrv-hessian可知不存在拐点。
2. 对于$F = yz^2 - x^3$，黑塞矩阵是$h_F = 24xz^2$。在曲线上，$x = 0$给出$yz^2 = 0$，而$z = 0$给出$x = 0$。因此$h_F = 0$仅在$[0 : 0 : 1]$和$[0 : 1 : 0]$处成立。在$z = 1$部分，曲线是$y = x^3$，所以$[0 : 0 : 1]$是光滑点，也是拐点。在$y = 1$部分，曲线是$z^2 = x^3$，所以$[0 : 1 : 0]$是奇点。有一个拐点，曲线不光滑。
3. $F$在$L$上的光滑点由@prop:pcrv-lines得切线$L$，所以它是拐点，且$h_F = 0$在此成立。在$F$于$L$上的奇点处，黑塞矩阵也是$0$。因此$h_F$在直线$L$上恒为零，且$L$的方程整除$h_F$。
:::

::: answer chk:pcrv-cubics
1. 我们需要$4 \cdot (-27) + 27b^2 \ne 0$，即$b \ne 2$和$b \ne -2$。
2. 是的。如同定理的证明，奇点将由$c(x) = x^3 + x^2 + 1$的重根产生。$c' = x(3x + 2)$的零点是$0$和$-\frac{2}{3}$，并且$c(0) = 1$，$c(-\frac{2}{3}) = \frac{31}{27}$。所以没有重根，唯一的无穷远点是光滑的。
3. 可约三次曲线包含一条直线。若它包含重复的直线，则另一条直线与此直线的交点是三重点，或者该三次曲线是$L^3$。所以这些例子没有重复的分量。它们是带割线或带切线的光滑二次曲线，以及三条不共点的直线。前者有两个奇点，后者有三个奇点，所以它们在射影意义下不等价。
:::

::: answer chk:pcrv-systems
1. 空间$S_5$的维数是$21$。一个三重点消耗$6$个条件。所以$\dim W = 15$，线性系的维数是$14$。
2. 是的，每一个形式$sx^2 + ty^2$都是$x$和$y$两个一次形式的乘积。因此，这个线束中的每一条曲线在$[0 : 0 : 1]$处都有一个二重点。
3. 这里$A = y^2$，$B = -x^3$。所以$\varphi([s : t]) = [st^2 : t^3 : s^3]$。作为验证，$t^6 \cdot s^3 = (st^2)^3$。
:::

## 练习题

::: solution exr:pcrv-folium
若$\operatorname{char} k \ne 3$，最低部分是$-3xy$。原点是二重点，两条切线为$x = 0$和$y = 0$，所以是节点。在特征$3$下，方程是$x^3 + y^3 = (x + y)^3 = 0$。这是一条重数为$3$的直线。所以原点和直线上所有其他点都是三重点，唯一的切线是$x + y = 0$。
:::

::: solution exr:pcrv-singular-points
形式为$F = y^2z - x^3 + x^2z$。对于$z = 0$，得到$x = 0$。在$[0 : 1 : 0]$处，导数$\partial F/\partial z = y^2 + x^2$是$1$，所以这个点是光滑点。

现在令$z = 1$。关于$x$、$y$和$z$的偏导分别是$2x - 3x^2$、$2y$和$y^2 + x^2$。若$\operatorname{char} k \ne 2$，则$y = 0$，且$y^2 + x^2 = 0$得到$x = 0$。若$\operatorname{char} k = 2$，则$x^2 = 0$，同样得到$y = 0$。所以原点是唯一的奇点。它的最低部分是$y^2 + x^2$。当$\operatorname{char} k \ne 2$时，它是$(y - ix)(y + ix)$，有两条切线。当$\operatorname{char} k = 2$时，它是$(y + x)^2$，有一条切线。
:::

::: solution exr:pcrv-quartics
由@eq:pcrv-dimension可知，维数为$4 \cdot 7/2 = 14$。包含$L$的四次式是$LG$与三次式$G$的乘积。这些形式的线性空间同构于$S_3$，维数为$10$。所以线性系的维数为$9$。
:::

::: solution exr:pcrv-infinity
形式为$y^2z^3 - x^5$。对于$z = 0$，得到$x = 0$，所以$[0 : 1 : 0]$是唯一的无穷远点。在$y = 1$部分，方程是$z^3 - x^5 = 0$，最低部分是$z^3$。所以该点的重数是$3$，唯一的切线是无穷远线$z = 0$，重数为$3$。
:::

::: solution exr:pcrv-one-tangent
1. 选取仿射坐标，使$p$为原点，$L$为$y = 0$。于是$f = cy^2 + (\text{terms of degree at least } 3)$，且$c \ne 0$。设$a$和$g$如@lem:pcrv-square所述。写出$f(x, y) = f(x, 0) + yb(x) + y^2(\cdots)$。$yb(x)$的所有项次数至少为$3$，所以$b \in (x^2)$。我们有$f_y(x, 0) = b(x)$和$f_y(x, y) = b(x) + y\,(2c + \cdots)$，所以$a \in (x^2)$也成立。因此
$$ g = f(x, a) = f(x, 0) + a\,b + a^2(\cdots) \in f(x, 0) + (x^4) . $$
$g$和$f(x, 0)$都属于$(x^3)$。因此$g$的阶恰为$3$，当且仅当$f(x, 0)$的阶为$3$。第一个条件的意思是：由@thm:pcrv-double-points的证明，类型为$A_2$；若$g = 0$，则该点不是尖点，否则类型为$A_n$，且$n + 1 = \operatorname{ord}(g)$。第二个条件是$F|_L$的条件。
2. 取 $F = y^2z(z - y) - x^4$。作为关于 $x$在 $k[y, z]$上的多项式，它是 $-(x^4 - y^2z(z - y))$。素元 $z$整除常数项而 $z^2$不整除。因此，由艾森斯坦准则可知 $F$是不可约的。在部分 $z = 1$中，方程为 $y^2 - y^3 - x^4 = 0$。原点是一个二重点，其唯一切线为 $y = 0$，且 $f(x, 0) = -x^4$的阶为 $4$。所以它不是尖点。
:::

::: solution exr:pcrv-product
1. 将$p$移到仿射部分的原点。设$f = f_m + \cdots$和$g = g_n + \cdots$为它们的最低次部分。则$fg = f_mg_n + (\text{terms of degree more than } m + n)$。乘积$f_mg_n$不等于$0$，因为$k[x, y]$是整环。所以$m_p(FG) = m + n$。$f_mg_n$的线性因子是$f_m$的因子和$g_n$的因子。所以$FG$的切线是$F$的切线和$G$的切线，重数相加。
2. 设$F = GH$，其中$G$和$H$是正次齐次形式。它们是$\mathbb{P}^2$上的两个形式，且$2 \le \dim \mathbb{P}^2$。所以它们有公共零点$p$（@cor:vdim-many-equations）。于是$m_p(F) = m_p(G) + m_p(H) \ge 2$，且$F$在$p$处奇异。
:::

::: solution exr:pcrv-invariant
写出$f = f_m + f_{m + 1} + \cdots$和$X = X_1 + X'$，$Y = Y_1 + Y'$与$X', Y' \in M^2$，其中$M = (x, y)$。对于次数为$j$的单项式，我们有
$$ X^iY^{j - i} - X_1^iY_1^{j - i} \in M^{j + 1} , $$
因为展开式中每一项都包含来自$M$的$j$个因子，其中至少一个是$X'$或$Y'$（在$M^2$中）。所以$f_j(X, Y)$等于$f_j(X_1, Y_1)$加上$M^{j + 1}$中的元素。对于$j > m$，所有$f_j(X, Y)$都属于$M^{m + 1}$。合起来得到$f(X, Y) - f_m(X_1, Y_1) \in M^{m + 1}$。

形式$f_m(X_1, Y_1)$的次数为$m$，或为$0$。它由$f_m$经可逆线性代换得到，因为$X_1$和$Y_1$线性无关。逆代换把它变回$f_m \ne 0$，所以$f_m(X_1, Y_1) \ne 0$。因此它是$f(X, Y)$的最低次部分，阶为$m$。
:::

::: solution exr:pcrv-hyperflex
这个形式是$F = yz^3 - x^4$。不同于$0$的二阶导数是$F_{xx} = -12x^2$、$F_{yz} = 3z^2$和$F_{zz} = 6yz$。所以
$$ h_F = \det \begin{pmatrix} -12x^2 & 0 & 0 \\ 0 & 0 & 3z^2 \\ 0 & 3z^2 & 6yz \end{pmatrix} = 108\,x^2z^4 . $$
对于$z = 0$，$F$中唯一的点是$[0 : 1 : 0]$。在该点，方程是$z^3 = x^4$，所以该点是奇点。对于$z \ne 0$，条件是$x = 0$。所以原点是唯一的拐点。在那里，$x$是局部参数。黑塞矩阵的阶为$2$，切线$y = 0$的阶为$4$，因为曲线上$y = x^4$。
:::

::: solution exr:pcrv-node-parameter
这里 $F = z(y^2 - x^2) - x^3$，所以 $A = y^2 - x^2$ 和 $B = -x^3$ 在 @eq:pcrv-monoid 中。这给出
$$ \varphi([s : t]) = [\,s(t^2 - s^2) : t(t^2 - s^2) : s^3\,] . $$
若$t = \pm s$，像是节点$[0 : 0 : 1]$，且没有其他$[s : t]$给出该节点。现在设$[a : b : c]$为曲线上的另一点。则$(a, b) \ne (0, 0)$，而$b^2 = a^2$会给出$a^3 = 0$和$a = b = 0$。所以$A(a, b) \ne 0$。该点在过节点、方向为$(a, b)$的直线上，而这条直线除节点外只包含曲线上的一个点。所以该点是$\varphi([a : b])$，且只被$[a : b]$映到。因此$\varphi$是满射，只有节点被映到两次。

映射及其逆映射$[a : b : c] \mapsto [a : b]$定义在$\mathbb{F}_q$上。所以节点外的$\mathbb{F}_q$点对应于$\mathbb{P}^1(\mathbb{F}_q)$中除去$[1 : 1]$和$[1 : -1]$后的$q + 1$个点。加上节点，共得$q - 1 + 1 = q$个点。
:::

::: solution exr:pcrv-parabola
1. 设 $f = (y - x^2)^2 - x^m$ 与 $m = 5$ 或 $6$。则 $f_y = 2(y - x^2)$，所以 $a = x^2$ 和 $g = -x^m$。类型为 $A_{m - 1}$，即 $A_4$ 和 $A_5$。
2. 取$f = (y - x^2)^2 - xy^3$。它有度$4$，在原点处的最低部分是$y^2$。方程$f_y = 2(y - x^2) - 3xy^2 = 0$结合$y = a \in (x)$先得到$a \in (x^2)$，再得到$a - x^2 = \frac{3}{2}xa^2 \in (x^5)$。所以
$$ g = (a - x^2)^2 - xa^3 = -x^7 + (\text{terms of degree at least } 8) . $$
阶为$7$，类型为$A_6$。没有重复因子在原点消失，否则$g$会是$0$。
:::

::: solution exr:pcrv-several
我们对$r$作归纳。当$r = 1$时，命题是@prop:pcrv-conditions的第二部分。设$r \ge 2$，并设$W' \subseteq S_d$为$p_2, \dots, p_r$处条件构成的空间。由归纳法，它的余维数是$\sum_{i \ge 2} \frac{1}{2}m_i(m_i + 1)$。我们证明$W$在$W'$中的余维数是$\frac{1}{2}m_1(m_1 + 1)$。

选取以$p_1$为原点的仿射部分，且令$M = (x, y) \subset k[x, y]$。则$W$是线性映射的核。
$$ \rho : W' \to k[x, y]/M^{m_1} , \qquad F \mapsto F(x, y, 1) \bmod M^{m_1} . $$
目标的维数是$\frac{1}{2}m_1(m_1 + 1)$。因此，只需$\rho$是满射即可。对$j \ge 2$，取过$p_j$且不包含$p_1$的直线$L_j$。取$G = \prod_{j \ge 2} L_j^{m_j}$，这是一个次数为$s = m_2 + \cdots + m_r$的型，且满足$G(p_1) \ne 0$。对每个次数为$d - s$的型$H$，乘积$GH$属于$W'$。由假设$d - s \ge m_1 - 1$。因此，多项式$H(x, y, 1)$都是次数至多为$d - s$的多项式，并且给出模$M^{m_1}$的所有类。$G(x, y, 1)$的类在$k[x, y]/M^{m_1}$中是单位，因为它的常数项不是$0$。所以，乘积$GH$的类也给出所有类，故$\rho$是满射。

对于上界，取两个满足$m_1 = m_2 = 2$的点。该上界为$d \ge 3$；当$d = 2$时，由@pit:pcrv-dependent，余维数为$5$，而不是$6$。
:::

::: solution exr:pcrv-hesse
设 $F = x^3 + y^3 + z^3 + 3\lambda xyz$。由于 $3 \ne 0$，一个点是奇点当且仅当
$$ x^2 = -\lambda yz , \qquad y^2 = -\lambda zx , \qquad z^2 = -\lambda xy . $$
若一个坐标为$0$，设为$x = 0$，则$y^2 = z^2 = 0$，这不可能。因此$xyz \ne 0$。三个方程的乘积为$(xyz)^2 = -\lambda^3(xyz)^2$，所以$\lambda^3 = -1$。

反过来，设$\lambda^3 = -1$。则$[1 : 1 : \lambda^2]$是奇点：$-\lambda \cdot \lambda^2 = 1$，且$\lambda^4 = -\lambda$。这证明了该断言。

该线束中的曲线是满足$\lambda \in k$的全部曲线$F$，以及曲线$xyz$；后者有三个奇点。对$\lambda^3 = -1$，令$z' = -\lambda z$。则$z'^3 = z^3$，且$F = x^3 + y^3 + z'^3 - 3xyz'$。取$\omega^3 = 1$的一个根$\omega \neq 1$，这成为
$$ (x + y + z')(x + \omega y + \omega^2z')(x + \omega^2y + \omega z') . $$
因此，该线束有四条奇异曲线，每条都由三条不经过同一点的直线组成。对于最后一点，注意三个因子的系数矩阵是一个范德蒙德矩阵，其行列式不等于$0$。
:::

::: solution exr:pcrv-hermitian
一阶导数是 $(p + 1)x^p = x^p$、$y^p$ 和 $z^p$。它们在 $\mathbb{P}^2$ 内没有公共零点，所以 $F$ 是光滑的。$x^p$、$y^p$、$z^p$ 的导数都是 $0$。因此 $H(F) = 0$ 和 $h_F = 0$。

设$[a]$为$F$上的一点，$[v]$是其切线上的另一点。因此$\sum a_i^pv_i = 0$。由于$(a_i + tv_i)^p = a_i^p + t^pv_i^p$，得
$$ F(a + tv) = \sum_i (a_i^p + t^pv_i^p)(a_i + tv_i) = F(a) + t\sum_i a_i^pv_i + t^p\sum_i v_i^pa_i + t^{p + 1}F(v) . $$
前两项是$0$。因此切线在$[a]$处的阶数至少为$p \ge 3$，或者该直线包含在曲线中。故$[a]$是拐点。@thm:pcrv-hessian的证明在这里不适用，因为$d - 1 = p$在$k$中等于$0$。对于$p = 2$，一个点是拐点当且仅当$\sum v_i^2a_i = 0$，或者该直线包含在曲线中。
:::

::: solution exr:pcrv-fourfold
设$f_\lambda$与$f_\mu$的原点形式等价，因此$\varphi(f_\lambda) = uf_\mu$。由@prop:pcrv-invariant的第三部分（它对幂级数也成立），左边的最低阶部分是$f_\lambda(X_1, Y_1)$，其中线性形式$X_1, Y_1$线性无关。右边的最低阶部分是$u(0)f_\mu$。因此，一个可逆线性映射把四条直线$f_\mu = 0$映到四条直线$f_\lambda = 0$。

过原点的直线是$\mathbb{P}^1$中的一个点。在坐标$x/y$下，$f_\lambda$的四条直线是$0, \infty, 1, \lambda$。因此，存在$\mathbb{P}^1$的坐标变换$T$，把$\{0, \infty, 1, \mu\}$映到$\{0, \infty, 1, \lambda\}$。$0, \infty, 1, \mu$的像有$24$种可能的顺序。$0, \infty, 1$的像确定$T$（@prop:pvar-frames），然后$\mu$是第四个点的原像。所以$\mu$至多取$24$个值。由于$k$是无限的，所以有无穷多个等价类。

对于普通三重点，三条切线是$\mathbb{P}^1$中的三个点。由@prop:pvar-frames，任意三个不同的点都等价。因此最低阶部分不能给出区分它们的数。
:::

::: solution exr:pcrv-bitangents
我们完全证明了对$F = x^4 + y^4 + z^4$的断言。特征为$0$时光滑四次曲线的（个数/数目）$28$归功于普吕克[@plucker1839]，此处不予证明。

由于$4 \ne 0$，$F$是光滑的。一条直线由$ux + vy + wz = 0$给出。首先注意$x^4 + ey^4$与$e \ne 0$不是某个形式的平方，因为它有四个不同的线性因子。

*满足$uvw = 0$的直线。* 由对称性，设$w = 0$。若还有$u = 0$或$v = 0$，则直线为$y = 0$或$x = 0$，且$F$限制为$x^4 + z^4$或$y^4 + z^4$，这不是平方。否则，直线为满足$a \ne 0$的$y = ax$，且$F|_L = (1 + a^4)x^4 + z^4$。这恰好在$a^4 = -1$时是平方。此时$F|_L = z^4$，所以该直线在与$z = 0$相交的那一点处有$4$阶接触。我们得到$4$条直线，加上情形$u = 0$和$v = 0$，共$12$条直线。

*满足$uvw \ne 0$的直线。* 该直线为满足$ab \ne 0$的$z = ax + by$，且
$$ F|_L = (1 + a^4)x^4 + 4a^3b\,x^3y + 6a^2b^2\,x^2y^2 + 4ab^3\,xy^3 + (1 + b^4)y^4 . $$
设这是$(\alpha x^2 + \beta xy + \gamma y^2)^2$。比较系数得
$$ \alpha^2 = 1 + a^4 , \quad \alpha\beta = 2a^3b , \quad \beta^2 + 2\alpha\gamma = 6a^2b^2 , \quad \beta\gamma = 2ab^3 , \quad \gamma^2 = 1 + b^4 . $$
所以$\alpha, \beta, \gamma$不为$0$，且$\alpha/\gamma = a^2/b^2$。用$\delta \ne 0$写出$\alpha = \delta a^2$和$\gamma = \delta b^2$。于是$\beta = 2ab/\delta$，第三个方程变为$4/\delta^2 + 2\delta^2 = 6$，即
$$ (\delta^2 - 1)(\delta^2 - 2) = 0 . $$
若$\delta^2 = 1$，则$\alpha^2 = a^4$，这与$\alpha^2 = 1 + a^4$矛盾。所以$\delta^2 = 2$，而$2a^4 = 1 + a^4$给出$a^4 = 1$。同样$b^4 = 1$。反之，当$a^4 = b^4 = 1$且$\delta^2 = 2$时，五个方程都成立。这些是$16$条直线。

对它们 $\beta = 2ab/\delta = \delta ab$，且二次型是 $\delta(a^2x^2 + abxy + b^2y^2)$。其判别式是 $\delta^2(a^2b^2 - 4a^2b^2) = -6a^2b^2$。它不是 $0$，因为 $\operatorname{char} k \ne 2, 3$。所以这些直线有两个接触点。

共有 $12 + 16 = 28$ 条切线，其中 $12$ 条仅有一个接触点。
:::

::: solution exr:pcrv-harnack
以下证明在练习中提到的两个拓扑学事实之前是完整的。这个界来自哈纳克@harnack1876。

*第1步：阶数的上界。* 在$\mathbb{C}$上，设$F$为光滑曲线，$G$是次数为$e$的型，且$F$不整除它。由@exr:pcrv-product，$F$不可约。因此$F$与$G$只有有限多个公共点，且经过坐标变换后，其中没有一个满足$z = 0$。设$f$和$g$为去齐次化，并设$B = \mathbb{C}[x, y]/(f, g)$。对$n < 0$，令$S_n = 0$。对于$n \ge d + e$，以下映射的核
$$ S_{n - d} \oplus S_{n - e} \to S_n , \qquad (P, Q) \mapsto PF + QG $$
由满足$R \in S_{n - d - e}$的数对$(RG, -RF)$组成，因为$F$和$G$没有公因子。所以它的余核维数为$\dim S_n - \dim S_{n - d} - \dim S_{n - e} + \dim S_{n - d - e} = de$。次数至多为$n$的多项式是$S_n$中型的去齐次化。因此它们到$B$中的像的维数至多为$de$。这对所有充分大的$n$都成立，故$\dim B \le de$。

环$B$是有限维的，所以它是它在公共零点$p$处局部化的乘积。由@prop:pcrv-local-ring，在$p$处的局部化是$\mathcal{O}_{C, p}/(g)$。它的维数是$\operatorname{ord}_p(G)$，因为$\mathcal{O}_{C, p}$是离散赋值环，剩余域为$\mathbb{C}$。所以
$$ \sum_p \operatorname{ord}_p(G) = \dim B \le de . $$

*第二步：奇偶性。* 设$O$是实曲线的一个连通分支。若它提升为$S^2$上的闭合曲线$\widetilde{O}$，则称$O$为一个卵形。设$G$是实形式，且$F$不能整除。我们断言，当$O$为卵形时，$\operatorname{ord}_p(G)$在点$p \in O$上的和为偶数。

在点$p \in O$附近，选取经过$p$的一条实直线$\ell$，它不是切线。由隐函数定理，实曲线在$p$附近的一个仿射部分上有实解析参数化$\gamma(t)$，满足$\gamma(0) = p$和$\gamma'(0) \ne 0$。$f$在$p$处的线性部分在$\gamma'(0)$上为零，因为$f(\gamma(t)) = 0$。所以$\gamma'(0)$是切线的方向，且$\ell(\gamma(t))$在$t = 0$处有单零点。函数$\ell$是一致化元，所以$g = u\ell^r$，其中$r = \operatorname{ord}_p(G)$且$u(p) \ne 0$。因此，$g(\gamma(t))$在$t = 0$处的零点阶数恰好为$r$。所以，$G$在$\widetilde{O}$上于$p$处变号当且仅当$r$是奇数。在闭曲线上，一个只有有限多个零点的连续函数变号的次数是偶数。提升映射把$\widetilde{O}$双射到$O$。所以阶数为奇数的点$p \in O$的个数是偶数，结论得证。

*第3步：上界。* 设$c = \frac{1}{2}(d - 1)(d - 2)$，并假设至少有$c + 2$个连通分支。不同分支不相交。因此由第二条事实，其中至多有一个不是卵形。选取卵形$O_1, \dots, O_{c + 1}$和另一个分支$O'$。在每个$O_i$上取一个点，并在$O'$上取$d - 3$个点。这些点的个数是
$$ c + 1 + d - 3 = \tfrac{1}{2}d(d - 1) - 1 = \dim S_{d - 2} - 1 . $$
每个实点都给出一个实系数的线性条件。因此存在一个次数为$d - 2$的实型$G \ne 0$，在所有点处为零。由于$d - 2 < d$，型$F$不整除$G$。在每个卵形$O_i$上，阶数之和是偶数且不为$0$，所以至少为$2$。连同$O'$上的点，我们得到
$$ \sum_p \operatorname{ord}_p(G) \ge 2(c + 1) + (d - 3) = d(d - 2) + 1 . $$
这与第1步中取$e = d - 2$时得到的界$de$矛盾。所以至多有$c + 1$个连通分支。
:::

::: solution exr:pcrv-compute
$y^2 = f(x)$的奇点是满足$(r, 0)$的点，其中$r$是$f$的重根，因为在$\mathbb{F}_7$中$2 \neq 0$。把$r$移到$0$。则$a = 0$，且$g = -f$在@lem:pcrv-square中。所以类型是$A_{m - 1}$，其中$m \ge 2$是该根的重数。该程序找到相同的类型，且数对的个数如下。

| 类型 | $A_1$ | $A_2$ | $A_3$ | $A_4$ | $A_5$ |
| --- | --- | --- | --- | --- | --- |
| 配对数量 | $14406$ | $2058$ | $294$ | $42$ | $7$ |

对于这个公式，写成$f = (x - r)^mh$，其中$h$是次数为$6 - m$的首一多项式，且满足$h(r) \ne 0$。对$r$有$7$种选择。当$m < 6$时，$7^{6 - m}$个首一多项式$h$的函数值$h(r)$等可能地分布，因为常数项可以任意取值。所以其中有$6 \cdot 7^{5 - m}$个满足$h(r) \ne 0$。这就给出类型$A_{m - 1}$的$7 \cdot 6 \cdot 7^{5 - m} = 6 \cdot 7^{6 - m}$对。当$m = 6$时，有$h = 1$，以及$7$对。
:::

::: solution exr:pcrv-lean
系数取自一个域的次数为$2$或$3$的首一多项式不可约，当且仅当它没有根。若存在根$g \in k[x]$，则它满足$g^2 = x^3$，从而$2\deg g = 3$。

```lean
import Mathlib.Algebra.Polynomial.SpecificDegree

open Polynomial

example {k : Type*} [Field k] :
    Irreducible (X ^ 2 - C (X ^ 3) : k[X][X]) := by
  have hm : (X ^ 2 - C (X ^ 3) : k[X][X]).Monic :=
    monic_X_pow_sub_C _ two_ne_zero
  have hd : (X ^ 2 - C (X ^ 3) : k[X][X]).natDegree = 2 :=
    natDegree_X_pow_sub_C _
  rw [hm.irreducible_iff_roots_eq_zero_of_degree_le_three hd.ge (by omega)]
  refine Multiset.eq_zero_of_forall_notMem fun g hg => ?_
  have h : g ^ 2 = X ^ 3 := by
    simpa [IsRoot, sub_eq_zero] using isRoot_of_mem_roots hg
  have h2 := congrArg natDegree h
  rw [natDegree_pow, natDegree_X_pow] at h2
  omega
```
:::
