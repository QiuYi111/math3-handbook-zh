---
title: 答案与解法
---

## 检查题的答案

::: answer chk:eks-opening
1. 对每个$b > 0$。当$b = 1$时，我们得到$\gamma = 1 - \frac12 = \frac12$和$p < \frac{2}{3/2} = \frac43$。
2. 比较原理涉及$U$中属于$C^2$类的函数，且方程必须在每一点成立。在$0$处，函数$|x|^\gamma$不可导。在$B_1 \setminus \{ 0 \}$中，该原理适用，但边界上多了一个点$0$，在该点$u = -1$。
3. 仅当$b = 0$时成立。当$b \ne 0$时，$A(x)$沿两条坐标轴的极限不同。
:::

::: answer chk:eks-abp
1. 对于$|x|^2$，该集合为空集：在接触点处，Hessian 应为$\le 0$，但实际是$2I$。对于$x_1$，它是$B_1$，因为图形本身就是平面。
2. 开始时：在$u > m \ge 0$处，项$cu$为$\ge 0$，因此可以略去。
3. 函数$-u$满足$-A : D^2 (-u) + c(-u) \le -f \le f_-$。因此
$$ \min_{\bar U} u \ge - \max_{\partial U} u_- - C_n \, \frac{d}{a_0} \, \lVert f_- \rVert_{L^n(U)} . $$
4. $\max u \le C_n \, \frac{d}{a_0} \, |E|^{1/n}$.
:::

::: answer chk:eks-strong
1. 对所有$p \ge 2$。当$p = 1.5$时，界@eq:eks-uniform-sup不成立，因为最大值原理需要$u \in W^{2,2}$在$U$内部成立。估计式@eq:eks-uniform-global仍然成立。
2. 对$u$和$-u$分别取$f = 0$应用@prop:eks-abp-drift。这得到$\max u \le \max_{\partial U} g_+$和$\max (-u) \le \max_{\partial U} g_-$。
3. 当$u \in W^{2,p}(U)$且$A$只是连续时，$\operatorname{div}(A \nabla u)$不一定是一个函数。因此这个算子不把$X$映射到$L^p(U)$。
:::

::: answer chk:eks-measure
1. 设$x_0 \le y$；另一种情形对称。在$[-2, y]$上，图形位于从$(-2, 0)$到$(y, u(y))$的线段上方。因此$1 \ge u(x_0) \ge \frac{x_0 + 2}{y + 2} \, u(y)$且$u(y) \le \frac{y + 2}{x_0 + 2} \le \frac{3.5}{0.5} = 7$。
2. $\varphi$无界，且在$0$处不属于$C^2$类。不存在$M$，且在$0$处有$-A : D^2 \varphi \to -\infty$，尽管$w = \varphi - u$在那里取得最大值$\infty$。因此最大值原理不适用于$w$。
3. 是的。证明给出了$\frac12 \le C_* C_\varphi \, |\{ u < M \} \cap Q_1|^{1/p}$，其中新的常数为$C_*$。因此$\varepsilon_0$和$\mu$可以是其他正数，$f_-$的范数是$L^p$范数。重要的是，界中的积分是在满足$w > 0$的集合上进行的。
:::

::: answer chk:eks-covering
1. 满足$|E \cap Q| > \frac12 |Q|$的二进区间是$[0, \frac14]$以及它内部的所有区间。区间$[0, \frac12]$恰好有一半。$[0, \frac12]$和更小的区间都是它的前驱，因此$G = [0, \frac12]$。这里$|E| = \frac12 |G|$。
2. 缩放后的函数$v$满足一个方程，其矩阵为$A(y_0 + 2^{-i} y)$。每个立方体对应一个不同的矩阵。
3. $N = 0$，因此对所有$t > 0$有$|\{ u > t \} \cap Q_1| = 0$。由于$u$连续，$u = 0$在$Q_1$中成立。
:::

::: answer chk:eks-harnack
1. 衰减用于$v$，它在尺度变换后是$\nu h - u$的倍数。只有在已知$-A : D^2 u \le f$时，这个函数才满足@thm:eks-weak-harnack的假设。
2. $\theta = \max(\frac{8}{10}, \frac34) = 0.8$和$\gamma = \log_2 1.25 = 0.322$。
3. 对每个$R$都有$\sup_{B_R} u \le C \inf_{B_R} u \le C u(0) = 0$。
:::

::: answer chk:eks-nonlinear
1. 第一个取$a_0 = a_1 = 1$。第二个取$a_0 = \frac12$和$a_1 = \frac32$，因为$F_{ij}(N) = (1 + \frac12 \cos(\operatorname{tr} N)) \, \delta_{ij}$。第三个则不是：在$N = 0$处，当$n \ge 2$时，所有$F_{ij}$都是$0$。
2. $5 \cdot 3 + 1 \cdot (-1) = 14$.
3. 由@eq:eks-difference，$w = u - v$在$U$中满足$A : D^2 w = 0$，其中可测的$A$满足界$a_0$和$a_1$，并且在$\partial U$上有$w = 0$。由@cor:eks-uniqueness，$w = 0$。
:::

::: answer chk:eks-computing
1. $a_{12} = -1$，所以权重是$1$、$2$、$0$和$1$。
2. 对所有$\kappa \ge 1$：$a_{11} = a_{22} = \frac{\kappa + 1}{2}$大于$a_{12} = \frac{\kappa - 1}{2}$。
3. 它是$0$，因为所有四阶导数都是$0$。
4. $E$是常数$\beta(0) = \max u$，其中最大值取遍所有给定的点。如果内点上的最大值大于边界点上的最大值，计数为$1$；否则为$0$。
:::

## 练习题的解答

::: solution exr:eks-four-dimensions
$\gamma = 1 - \frac36 = \frac12$和$p < \frac{4}{3/2} = \frac83$。一般情况下极限是$\frac{4(1 + b)}{4 + b}$。它大于$3$当且仅当$4 + 4b > 12 + 3b$，即$b > 8$。
:::

::: solution exr:eks-cosine
$u$是偶函数，因此只需考察$y \ge 0$。当$y > \frac\pi2$时，我们有$u'' > 0$，而$y$不是接触点。当$0 \le y \le \frac\pi2$时，设$l$为$y$处的切线。在$[-\frac\pi2, \frac\pi2]$上函数是凹的，因此$u \le l$。在$[\frac\pi2, 3]$上它是凸的，因此$u - l$在端点处最大。所以在右侧，一切都取决于端点$3$。条件是
$$ q(y) = \cos y - (3 - y) \sin y - \cos 3 \ge 0 . $$
在左侧，$l \ge u(y) \ge 0 \ge u$对所有$x \le -\frac\pi2$成立，因为$l$递减。对所有$y < \frac\pi2$，有$q'(y) = -(3 - y) \cos y < 0$，另有$q(0) > 0$和$q(\frac\pi2) < 0$。因此有一个零点$y_*$，计算器给出$q(0.87) = 0.007$和$q(0.875) = -0.00004$。接触集是$[-y_*, y_*]$，其中$y_* = 0.87$。

接触点处的斜率$-\sin y$填满$[-0.77, 0.77]$。这里$m = 0$，$M = 1$且$d = 6$，因此@eq:eks-slopes只能给出$(-\frac16, \frac16)$。
:::

::: solution exr:eks-means
1. 矩阵$M$的特征值$\lambda_i \ge 0$的乘积为$\det M$，和为$\operatorname{tr} M$。因此这就是均值不等式。两边相等当且仅当所有$\lambda_i$相等，即$M = \lambda I$。
2. $A = (\det M)^{1/n} M^{-1}$满足$\det A = 1$和$\operatorname{tr}(AM) = n (\det M)^{1/n}$。对每个$M > 0$，都存在一个$A$，使得@eq:eks-det-trace取等号。因此对$M > 0$，有$n (\det M)^{1/n} = \min \{ \operatorname{tr}(AM) : A > 0, \ \det A = 1 \}$。
:::

::: solution exr:eks-classify
方程1和4对二阶导数是线性的。它们并非完全非线性。

方程2是完全非线性的。它是带矩阵$I$和$\operatorname{diag}(2, 1)$的贝尔曼算子。它不属于$C^1$类，但差分的不等式以$a_0 = 1$和$a_1 = 2$成立。

方程3是$\det D^2 u = 1$。它是一个完全非线性的方程，对于凸的$u$而言是椭圆型的。不存在统一的界：在$N = \operatorname{diag}(s, \frac1s)$处$F_{ij}$的矩阵是$\operatorname{diag}(\frac1s, s)$。
:::

::: solution exr:eks-nonuniqueness
1. 我们有 $\gamma < 1$ 因为 $1 + b > 0$，且 $\gamma > 0$ 当且仅当 $1 + b > n - 1$。由 $e = \frac{x}{|x|}$ 得到 $A e = (1 + b) e$，且 $A \xi = \xi$ 对于 $\xi \perp e$ 成立。
2. $\nabla |x|^\gamma = \gamma |x|^{\gamma - 2} x$，二阶导数构成矩阵$\gamma |x|^{\gamma - 2} \big( I + (\gamma - 2) \, e \otimes e \big)$。它对应于$e$的特征值是$\gamma (\gamma - 1) |x|^{\gamma - 2}$，对应于$\xi \perp e$的特征值是$\gamma |x|^{\gamma - 2}$。与$A$的内积是第一个特征值的$(1 + b)$倍加上第二个特征值的$n - 1$倍。
3. 设 $(2 - \gamma) p < n$。则也设 $(1 - \gamma) p < n$，且 @prop:esb-powers与 $a = -\gamma$相乘得 $|x|^\gamma \in W^{1,p}(B_1)$，其梯度如上所述。设 $v = \gamma |x|^{\gamma - 2} x_i$。在远离 $0$的区域，函数光滑，满足 $|v| \le |x|^{\gamma - 1}$和 $|\nabla v| \le C |x|^{\gamma - 2}$，且最后一个函数属于 $L^p(B_1)$。对于 $\chi \in C_c^\infty(B_1)$，在 $B_1 \setminus B_r$中分部积分。边界项至多为 $C r^{n-1} r^{\gamma - 1}$，它趋近于 $0$，因为 $n - 2 + \gamma > 0$。因此，在远离 $0$的区域，导数即为 $v$在 $B_1$中的弱导数。反之，一个弱二阶导数在远离 $0$的区域与经典导数一致。该矩阵的范数为 $\ge c \, |x|^{\gamma - 2}$，满足 $c = \gamma (1 - \gamma) > 0$，且当 $(2 - \gamma) p \ge n$时，此范数不在 $L^p(B_1)$中。
:::

::: solution exr:eks-one-dimension
1. 设$M = \max u - m > 0$和$u(x_0) = m + M$。设$(\alpha, \beta)$是包含$x_0$的最大区间，在此区间内$u > m$成立。则$u(\alpha) = u(\beta) = m$。由中值定理可知，存在$\xi_1 \in (\alpha, x_0)$和$\xi_2 \in (x_0, \beta)$，使得$u'(\xi_1) = \frac{M}{x_0 - \alpha}$且$u'(\xi_2) = -\frac{M}{\beta - x_0}$。所以
$$ \frac{4M}{d} \le \frac{M}{x_0 - \alpha} + \frac{M}{\beta - x_0} = \int_{\xi_1}^{\xi_2} (-u'') \, dx \le \frac{1}{a_0} \int_{\{ u > m \}} f_+ \, dx . $$
第一个不等式成立是因为$\frac1s + \frac1t \ge \frac{4}{s + t}$和$\beta - \alpha \le d$。在最后一个不等式中使用了$-u'' \le \frac{f}{a} \le \frac{f_+}{a_0}$。
2. 设$a = a_0$。取一个帽子函数，其高度比$\frac d2$高$1$，斜率为$\pm \frac2d$，并在长度为$\varepsilon$的区间内将顶部圆滑处理，使$u'$连续且分段线性。则$\int (-a_0 u'') \, dx = \frac{4 a_0}{d}$和$\max u \ge 1 - \frac{\varepsilon}{d}$。当$\varepsilon \to 0$时，更小的常数是不可能的。
3. $C_1 \frac{d}{a_0} = \frac{d}{2 a_0}$，是原来的两倍。
:::

::: solution exr:eks-small-volume
该方程几乎处处成立。
$$ -A : D^2 u + b \cdot \nabla u + c_+ u = Lu + c_- u \le c_- u_+ . $$
左边算子的零次项系数$\ge 0$。对@prop:eks-abp-drift取$m = 0$，得到
$$ \max_{\bar U} u_+ \le C d \, \lVert c_- u_+ \rVert_{L^n(U)} \le \Big( C d \, |U|^{1/n} \sup_U c_- \Big) \max_{\bar U} u_+ . $$
括号内的数小于 $1$。所以 $\max u_+ = 0$。
:::

::: solution exr:eks-approximation
1. $D^2 v = -2 \kappa I$ 和 $\operatorname{tr} A = n + b$。所以 $\kappa = \frac{1}{2(n + b)}$。
2. $A_k$是光滑的，其特征值介于$1$与$1 + b$之间。因此由@thm:eks-solvability可知，$u_k$存在，例如在$W^{2,2n}(B_1)$中。差值$w = u_k - v$满足
$$ -A_k : D^2 w = 1 - \frac{\operatorname{tr} A_k}{n + b} = \frac{b \, (1 - \psi(k |x|))}{n + b} . $$
它在$0$和$1$之间，并且当$|x| \ge \frac1k$时等于$0$。由@thm:eks-abp，对$w$和$-w$，在$d = 2$和$a_0 = 1$下
$$ \max |u_k - v| \le 2 \, C_n \, |B_{1/k}|^{1/n} = 2 \, C_n \, \omega_n^{1/n} \, \frac1k = \frac{2}{nk} . $$
3. 它选取$t = 0$，也就是$W^{2,n}(B_1)$中唯一的一个。方程在测度很小的集合上的误差大小为$1$。误差在$L^n$中很小，而这个范数用对所有$k$都相同的常数控制解。对$|x|^\gamma$，方程的误差在$L^n$中不小，如@ex:eks-power-holder所示。
:::

::: solution exr:eks-line
1. $|E| = \frac38 \le \frac12$。$E$填满了区间$[0, \frac12]$的$\frac12$部分、区间$[\frac12, 1]$的$\frac14$部分，以及区间$[\frac12, \frac34]$的$\frac12$部分。这些部分都不超过一半满。最大的满区间是$[0, \frac14]$和$[\frac12, \frac58]$，它们的前驱分别是$[0, \frac12]$和$[\frac12, \frac34]$。$E$中更小的二进区间，其前驱属于这些集合。所以有$G = [0, \frac34]$和$|E| = \frac38 = \frac12 |G|$，且等号成立。
2. 设$E = G = [0, 1]$。前驱的条件成立，因为$G$是整个区间，但是$|E| = 1 > \frac12 |G|$。
:::

::: solution exr:eks-liouville
1. 固定 $x$ 和 $y$，并令 $R > |x| + |y|$。由 @thm:eks-holder 结合 $x_0 = 0$ 和 $f = 0$
$$ |u(x) - u(y)| \le C \, \Big( \frac{|x - y|}{R} \Big)^\gamma K \, (1 + 2R)^\beta \to 0 \qquad (R \to \infty) . $$
2. 设 $m = \inf u$。函数 $u - m$ 是一个解 $\ge 0$。由 @thm:eks-harnack
$$ \sup_{B_R} (u - m) \le C \inf_{B_R} (u - m) . $$
右边在$R \to \infty$时趋于$0$，而左边随$R$增大而增大。所以$u = m$。
:::

::: solution exr:eks-flat-boundary
1. 设$v \in W^{1,n}(B_2^+)$。对每个$\chi \in C_c^\infty(B_2)$，令$\chi_\pm = \chi \pm \chi \circ S$，其中所涉及的定义在$B_2^+$上。我们需要两个事实。

   *偶延拓。* 对于$\tilde v = v \circ S$在平面$\int_{B_2} \tilde v \, \partial_n \chi \, dx = \int_{B_2^+} v \, \partial_n \chi_- \, dx$下方。由于$\chi_- = 0$在平直侧，我们可以无需边界项地分部积分。对于$i < n$有$\int_{B_2} \tilde v \, \partial_i \chi \, dx = \int_{B_2^+} v \, \partial_i \chi_+ \, dx$，且$\partial_i$为切向量，因此没有边界项。所以$\tilde v \in W^{1,n}(B_2)$。

   *奇延拓。* 如果$v$在平直一侧的迹是$0$，同样的做法适用于平面下方的$\tilde v = -v \circ S$，因为边界项中含有$v$。

   现在$u$的迹是$0$。所以$\tilde u \in W^{1,n}(B_2)$，其中对$i < n$有$\partial_i \tilde u$，它是$\partial_i u$的奇延拓，而$\partial_n \tilde u$是$\partial_n u$的偶延拓。对$i < n$，$\partial_i u$的迹也是$0$。事实上，对$\chi \in C_c^\infty(B_2)$
$$ \int_{B_2^+} \partial_i u \, \partial_n \chi \, dx = -\int_{B_2^+} u \, \partial_{in} \chi \, dx = \int_{B_2^+} \partial_n u \, \partial_i \chi \, dx = -\int_{B_2^+} \partial_{in} u \, \chi \, dx , $$
并且由@cor:esb-green可知，第一个积分与最后一个积分之差等于$\partial_i u \, \chi$在平直边上的积分。因此，$\tilde u$的所有一阶导数均属于$W^{1,n}(B_2)$。
2. 在平面下方$D^2 \tilde u(x) = -S \, D^2 u(Sx) \, S$。所以对$x_n < 0$，有$-\tilde A : D^2 \tilde u = \tilde f$，其中$\tilde A(x) = S A(Sx) S$和$\tilde f(x) = -f(Sx)$。$S$是正交的，所以$\tilde A(x)$的特征值就是$A(Sx)$的特征值。
3. @thm:eks-holder对$\tilde u$在$B_2$中成立。我们有$\sup_{B_2} |\tilde u| = \sup_{B_2^+} |u|$和$\lVert \tilde f \rVert_{L^n(B_2)} \le 2 \lVert f \rVert_{L^n(B_2^+)}$。
4. 一般不是。系数$a_{in}$（$i < n$）在平面处变号。它们只是在平面上等于$0$时才连续。Schauder估计需要Hölder连续的系数，所以反射法只对像$I$这样的特殊矩阵有效。本章中系数跳跃没有影响。
:::

::: solution exr:eks-drift
1. 在接触点处$-D^2 u \ge 0$，所以$-A : D^2 u \ge 0$。由于在$u > m$处有$cu \ge 0$，得到$-A : D^2 u \le f_+ + |b| \, |\nabla u|$。再由$(s + t)^n \le 2^{n-1} (s^n + t^n)$，
$$ (-A : D^2 u)^n \le 2^{n-1} \Big( \frac{f_+^n}{\mu^n} \, \mu^n + |b|^n \, |\nabla u|^n \Big) , $$
我们用$\mu^n$和$|\nabla u|^n$的和来代替它们。
2. 设$E$为这些点组成的集合。由@eq:eks-slopes、@eq:eks-area、@eq:eks-det-trace以及第1部分
$$ \int_{B_{M/d}} g(p) \, dp \le \int_E g(\nabla u) \, \Big( \frac{-A : D^2 u}{n a_0} \Big)^n dx \le \frac{2^{n-1}}{(n a_0)^n} \int_U \Big( \frac{f_+^n}{\mu^n} + |b|^n \Big) dx \le K . $$
在以$R = \frac Md$表示的极坐标中，左边为
$$ n \omega_n \int_0^R \frac{r^{n-1}}{r^n + \mu^n} \, dr = \omega_n \log \Big( 1 + \frac{R^n}{\mu^n} \Big) . $$
解出$M$。若$f_+ \ne 0$，取$\mu = \lVert f_+ \rVert_{L^n(U)}$。若$f_+ = 0$，令$\mu \to 0$。
3. 从@thm:eks-abp的证明中取$\delta$、$V$和$u_\varepsilon$。在集合$E_\varepsilon$上
$$ -A : D^2 u_\varepsilon + b \cdot \nabla u_\varepsilon \le f_+ + h_\varepsilon , \qquad h_\varepsilon = \sqrt n \, a_1 \, |D^2 u - D^2 u_\varepsilon| + |b| \, |\nabla u - \nabla u_\varepsilon| . $$
第1和第2部分对$u_\varepsilon$在$V$中成立，其中$f_+ + h_\varepsilon$代替了$f_+$。所以
$$ M - 3 \delta \le C d \, \big( \lVert f_+ \rVert_{L^n(U)} + \lVert h_\varepsilon \rVert_{L^n(V)} \big) , $$
其中$C$只依赖于$n$、$a_0$和$\lVert b \rVert_{L^n(U)}$。由于$b$有界，且在$W^{2,n}(V)$中$u_\varepsilon \to u$，最后的范数趋于$0$。这一步需要$b$的界。这个常数不依赖于它。
:::

::: solution exr:eks-c1-proof
1. 设$\rho_0 = \frac{t - s}{4}$，使得对$z \in B_s$有$B_{2 \rho_0}(z) \subset B_{t'}$。当$|h|$很小时，函数$w_h$在$\bar B_{t'}$上属于$C^2$类。由@eq:eks-difference，它解$A_h : D^2 w_h = 0$，并有界$a_0$和$a_1$。在$B_{2 \rho_0}(z)$上应用@thm:eks-holder，得到
$$ |w_h(z) - w_h(y)| \le C \, \Big( \frac{|z - y|}{\rho_0} \Big)^\gamma \sup_{B_{t'}} |w_h| \qquad \text{for } y \in B_{\rho_0}(z) . $$
对$y, z \in B_s$，当$|y - z| \ge \rho_0$时，同样的结论对$C = 2$成立。令$h \to 0$。则$\bar B_{t'}$上一致有$w_h \to \nabla u \cdot e$，因为$u \in C^2(B_1)$。给定$y$和$z$，把$e$取为$\nabla u(z) - \nabla u(y)$的方向。
2. 设$e$为$\nabla u(y)$的方向。由中值定理，存在一点$\xi$，位于从$y$到$y + \rho e$的线段上，使得$\nabla u(\xi) \cdot e = \frac1\rho (u(y + \rho e) - u(y)) \le \frac2\rho S$成立。两点均在$B_t$内。因此$|\nabla u(y)| = \nabla u(y) \cdot e \le \nabla u(\xi) \cdot e + \rho^\gamma [\nabla u]_t$成立。
3. 综合起来，取$\rho = \eta (t - s)$和$\eta \le \frac14$，
$$ [\nabla u]_s \le C \eta^\gamma \, [\nabla u]_t + \frac{2C}{\eta} \, (t - s)^{-1-\gamma} \, S . $$
选择$\eta$，使$C \eta^\gamma \le \frac12$。函数$s \mapsto [\nabla u]_s$在$[\frac12, \frac34]$上有界，因为$\nabla u$在$\bar B_{3/4}$上是利普希茨连续的。对指数$1 + \gamma$应用@lem:esc-absorb，得到$[\nabla u]_{1/2} \le C S$。
4. 设$y \in B_{1/2}$，并令$e$如第2部分那样。在线段从$0$到$\frac14 e$上存在一点$\xi$，使$\nabla u(\xi) \cdot e = 4 \, (u(\frac14 e) - u(0)) \le 8S$。由于$|y - \xi| < 1$，有$|\nabla u(y)| \le 8S + [\nabla u]_{1/2}$。
:::

::: solution exr:eks-plane
1. $\Delta w - \theta A : D^2 w = (I - \theta A) : D^2 w$，且由柯西-施瓦茨不等式可知它至多为 $|I - \theta A| \, |D^2 w|$。$A$的特征值为 $\lambda$ 和 $\kappa$。
$$ |I - \theta A|^2 = 2 - 2 \theta \operatorname{tr} A + \theta^2 |A|^2 = 2 - \frac{(\operatorname{tr} A)^2}{|A|^2} = \frac{(\lambda - \kappa)^2}{\lambda^2 + \kappa^2} = 1 - \frac{2}{\frac\lambda\kappa + \frac\kappa\lambda} . $$
当商$\frac{a_1}{a_0}$最大时它最大，此时它等于$q^2$。
2. 由@eq:edq-convex，对满足$f = -\Delta w$的函数$w$计
$$ \lVert D^2 w \rVert \le \lVert \Delta w \rVert \le \lVert \theta A : D^2 w \rVert + q \, \lVert D^2 w \rVert . $$
3. 设 $X = H^2(U) \cap H_0^1(U)$。由同一定理及庞加莱不等式，$\lVert D^2 w \rVert$是$X$上的范数，且与$H^2(U)$的范数等价，因此$X$以该范数为完备空间。对于$w \in X$，设$Tw = u \in X$为$-\Delta u = \theta f + \theta A : D^2 w - \Delta w$的解。右边属于$L^2(U)$，因为$\theta$有界。对于$w_1, w_2 \in X$
$$ \lVert D^2 (Tw_1 - Tw_2) \rVert \le \lVert (\theta A - I) : D^2 (w_1 - w_2) \rVert \le q \, \lVert D^2 (w_1 - w_2) \rVert . $$
所以$T$是一个压缩映射，且恰好有一个不动点。方程$Tu = u$表示$\theta f + \theta A : D^2 u = 0$，以及$\theta > 0$。
4. 这里$\operatorname{tr} A = 3 + b$，且$|A|^2 = 2 + (1 + b)^2$。条件是$(3 + b)^2 > 2 \, \big( 2 + (1 + b)^2 \big)$，即$b^2 - 2b - 3 < 0$，或$b < 3$。若$2 < \frac{3(1 + b)}{3 + b}$，即$b > 3$，则该函数属于$W^{2,2}(B_1)$。所以在这个族中，Cordes的条件是精确的：低于$b = 3$时，在$H^2 \cap H_0^1$中有唯一性；高于它时，没有唯一性。
:::

::: solution exr:eks-hitting
1. 假设 $w(x_0) < \frac1M$ 对于某个 $x_0 \in Q_3$ 成立。则 $x_0 \notin F$。令 $W = \varphi - M w$ 在开集 $B \setminus F$ 中，且 $\varphi$ 来自 @lem:eks-barrier。在 $\partial B$ 上有 $W = \varphi \le 0$，在 $F$ 上有 $W = \varphi - M \le 0$。但 $W(x_0) > 2 - 1 = 1$。如同证明 @lem:eks-measure 一样，@thm:eks-abp 给出
$$ 1 \le C_* C_\varphi \, |Q_1 \setminus F|^{1/n} . $$
所以 $|Q_1 \setminus F| \ge (C_* C_\varphi)^{-n} \ge \mu$，和 $|F| \le 1 - \mu$。
2. 第一部分有更一般的形式。设$v \ge 0$在$Q_{4 \sqrt n}$上连续，$F'$为闭集，$v \ge M$在$F'$上成立，且$v$在$F'$外满足方程$A' : D^2 v = 0$，并满足界$a_0$和$a_1$。若$\min_{Q_3} v \le 1$，则$|\{ v < M \} \cap Q_1| \ge \mu$。证明与引理$W = \varphi - v$在$B \setminus F'$下的证明相同：在$W > 0$处有$v < \varphi \le M$。

   立方体$Q_{4 \sqrt n}$位于$\bar B_{2n}$内。设$\lambda \ge 1$，且$\lambda \min_{Q_3} w \le 1$。我们对所有满足$M^k \le \lambda$的$k \ge 1$，证明$|\{ \lambda w > M^k \} \cap Q_1| \le (1 - \mu)^k$成立。命题@eq:eks-induction的证明可原样适用：函数$v(y) = M^{-(k-1)} \lambda w(y_0 + 2^{-i} y)$在属于$F$的点上等于$M^{-(k-1)} \lambda \ge M$。若$M^k < \lambda$，则$F$是$\{ \lambda w > M^k \}$的一部分，因此$\eta \le (1 - \mu)^k$。

   这给出了$k$的界，从而也给出了$\lambda$的界。特别地，$\min_{Q_3} w > 0$成立，因为对$w(x) = 0$而言每个$\lambda$都是允许的。若$\min_{Q_3} w = 1$，则无需证明。否则，取$\lambda = (\min_{Q_3} w)^{-1}$和满足$M^k < \lambda$的最大$k \ge 0$。于是$\lambda \le M^{k+1}$且$k \le \frac{\log \eta}{\log(1 - \mu)}$。由@thm:eks-weak-harnack的证明中的$\varepsilon$，
$$ \min_{Q_3} w \ge \frac{1}{M^{k+1}} \ge \frac{1}{M} \, \eta^{1/\varepsilon} = c . $$
3. 集合$\{ u \ge \frac12 \}$和$\{ u \le \frac12 \}$中至少有一个在$Q_1$中的测度不小于$\frac12$。在第一种情形，对$R = 1$，$f = 0$以及每个$t < \frac12$，@eq:eks-decay给出$\frac12 \le C \, (N / t)^\varepsilon$，其中$N = \min_{Q_3} u$。对$t \to \frac12$，这就是$Q_3$上的$u \ge c = \frac12 (2C)^{-1/\varepsilon}$。在第二种情形，使用$1 - u$，得到$Q_3$上的$u \le 1 - c$。因此两种情形下，$Q_3$上的振幅至多为$1 - c$。这就是不借助哈纳克不等式的@eq:eks-osc，它只需正测度集合的下界。用路径的话说：从$Q_3$的每一点出发，以不小的概率会击中占据$Q_1$一半的集合。
:::

::: solution exr:eks-two-limits
1. 由@thm:eks-abp，对所有$k$有$|u_k| \le \max_{\partial U} |g| + C_n \frac{d}{a_0} \lVert f \rVert_{L^n(U)}$。由@thm:eks-holder，$u_k$在每个紧子集上有共同的赫尔德界。阿泽拉-阿斯科利定理与对角序列给出该结论。
2. 我们几乎处处有$-A_k : D^2 (u - u_k) = (A - A_k) : D^2 u$。右边几乎处处趋于$0$，且其绝对值不超过$2 \sqrt n \, a_1 |D^2 u| \in L^n(U)$。由控制收敛定理，它在$L^n(U)$中趋于$0$。函数$u - u_k$在$\bar U$上连续，且在$\partial U$上有$0$。因此@thm:eks-abp给出
$$ \max_{\bar U} |u - u_k| \le C_n \, \frac{d}{a_0} \, \lVert (A - A_k) : D^2 u \rVert_{L^n(U)} \to 0 . $$
3. 对这个$A$和这些数据，$W^{2,n}(U)$中无解。若有解，两个极限都会等于它。因此唯一性定理不受影响，但在$W^{2,n}(U)$中不存在性不成立。对平面上的凸$U$，@exr:eks-plane的第3部分对每个$A$给出$-A : D^2 v = f + A : D^2 g$的一个解$v \in W^{2,2}(U) \cap H_0^1(U)$，并且$u = v + g$。由第2部分，所有极限一致。
:::

::: solution exr:eks-compute
矩阵来自函数`Field`，而`Oscillation`在圆盘内取最大值和最小值：

```go file=examples/N11/nondivergence/nondivergence.go region=field
// Field returns a matrix for each point: the eigenvalues are lo and hi, and the
// direction of hi is random.
func Field(n int, lo, hi float64, seed int64) func(i, j int) Matrix {
    r := rand.New(rand.NewSource(seed))
    m := make([]Matrix, (n+1)*(n+1))
    for k := range m {
        s, c := math.Sincos(math.Pi * r.Float64())
        m[k] = Matrix{hi*c*c + lo*s*s, (hi - lo) * s * c, hi*s*s + lo*c*c}
    }
    return func(i, j int) Matrix { return m[i*(n+1)+j] }
}

// Oscillation returns the largest minus the smallest value of u at the points
// at distance at most r from the point (i0, j0), in units of the grid.
func Oscillation(u [][]float64, i0, j0, r int) float64 {
    low, high := math.Inf(1), math.Inf(-1)
    for i := i0 - r; i <= i0+r; i++ {
        for j := j0 - r; j <= j0+r; j++ {
            if (i-i0)*(i-i0)+(j-j0)*(j-j0) <= r*r {
                low, high = math.Min(low, u[i][j]), math.Max(high, u[i][j])
            }
        }
    }
    return high - low
}
```

取容差$10^{-8}$和四个随机场，四个圆盘中的振幅为

| 场 | $2h$ | $4h$ | $8h$ | $16h$ |
| --- | --- | --- | --- | --- |
| 1 | $0.0741$ | $0.1477$ | $0.2914$ | $0.5585$ |
| 2 | $0.0738$ | $0.1471$ | $0.2903$ | $0.5544$ |
| 3 | $0.0736$ | $0.1468$ | $0.2896$ | $0.5538$ |
| 4 | $0.0733$ | $0.1462$ | $0.2888$ | $0.5545$ |

以$2$为底的对数之比约为$1.00$、$0.98$和$0.94$，平均为$0.97$。因此读出的指数接近$1$，远好于@thm:eks-holder的小指数$\gamma$。原因有二。在平面内，解对一切$A$都有赫尔德连续的一阶导数@nirenberg1953b。而且，在每一点随机且独立的场会相互平均掉：在大尺度上，这些权重下的随机游走看起来就像具有常矩阵的随机游走。该定理针对最坏的场，而随机场远不是最坏的场。
:::

::: solution exr:eks-lean-means
将$(1, 0)$和$(0, 1)$代入二次型，得$a, c \ge 0$。用$(-b, a)$和$(c, -b)$得$a (ac - b^2) \ge 0$和$c (ac - b^2) \ge 0$。若$a + c > 0$，这给出$ac - b^2 \ge 0$。若$a = c = 0$，向量$(1, -b)$给出$-2b^2 \ge 0$。第二个结论由$(a + c)^2 - 4 (ac - b^2) = (a - c)^2 + 4b^2$推出。

```lean
import Mathlib

/-- A symmetric 2 x 2 matrix with a quadratic form that is nowhere negative has a determinant
`≥ 0`, and twice the square root of the determinant is at most the trace. -/
theorem det_trace_two (a b c : ℝ) (h : ∀ x y : ℝ, 0 ≤ a * x ^ 2 + 2 * b * x * y + c * y ^ 2) :
    0 ≤ a * c - b ^ 2 ∧ 2 * Real.sqrt (a * c - b ^ 2) ≤ a + c := by
  have ha : 0 ≤ a := by linarith [h 1 0]
  have hc : 0 ≤ c := by linarith [h 0 1]
  have h1 : 0 ≤ (a + c) * (a * c - b ^ 2) := by linarith [h (-b) a, h c (-b)]
  have hd : 0 ≤ a * c - b ^ 2 := by
    rcases (add_nonneg ha hc).eq_or_lt with h0 | h0
    · have ha0 : a = 0 := by linarith
      have hc0 : c = 0 := by linarith
      subst ha0
      subst hc0
      linarith [h 1 (-b)]
    · exact nonneg_of_mul_nonneg_right h1 h0
  refine ⟨hd, ?_⟩
  have h2 : Real.sqrt (a * c - b ^ 2) ≤ (a + c) / 2 :=
    Real.sqrt_le_iff.mpr ⟨by linarith, by linarith [sq_nonneg (a - c), sq_nonneg b]⟩
  linarith
```
:::
