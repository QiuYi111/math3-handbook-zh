---
title: Alexandrov的最大原理
---

## 从上方看平面

::: definition def:eks-contact (上接触集)
设$U \subset \mathbb{R}^n$为开集且$u \colon U \to \mathbb{R}$。函数$u$的**上接触集**是
$$ \Gamma^+ = \big\{ y \in U : \text{there is } p \in \mathbb{R}^n \text{ with } u(x) \le u(y) + p \cdot (x - y) \text{ for all } x \in U \big\} . $$ {#eq:eks-contact-set}
:::

在点$\Gamma^+$处，一个平面从上方接触图像，并始终位于整个图像之上（支撑平面）。如果$U$是凸的，这些点就是$u$与位于其上方的极小凹函数相等的点（@fig:eks-contact）。如果$u$在$y \in \Gamma^+$处可微，则在$y$处$u(x) - p \cdot x$取得最大值，因此$p = \nabla u(y)$。如果$u$在$y$附近属于$C^2$类，那么还成立$D^2 u(y) \le 0$，这意味着没有正特征值。

::: figure fig:eks-contact {fig=n11-eks-contact width=0.9}
函数$u = 0.8 \sin \pi x + 0.33 \sin 5 \pi x - 0.25 \sin 2 \pi x$在$(0, 1)$上。虚线是位于$u$上方的最小凹函数。图中曲线的粗线部分和坐标轴的粗线部分是上接触集。细线是在接触点处的一条切线。
:::

亚历山德罗夫的想法是：函数的最大值越高，接触点就越多，因为会有许多平面能停靠在其上。

::: lemma lem:eks-contact (平面的斜率)
设有界开集$U$的直径为$d$，设$u \in C(\bar U) \cap C^1(U)$。设$m \ge 0$，其中在$\partial U$上$u \le m$，且假设$M = \max_{\bar U} u - m > 0$。则
$$ B_{M/d}(0) \subset \nabla u \big( \{ y \in \Gamma^+ : u(y) > m \} \big) . $$ {#eq:eks-slopes}
:::

::: proof
设$u(x_0) = m + M$满足$x_0 \in U$，并设$|p| < \frac Md$。函数$v(x) = u(x) - p \cdot (x - x_0)$在$\bar U$上于某点$y$处取得最大值。我们有
$$ u(y) = v(y) + p \cdot (y - x_0) \ge v(x_0) - |p| \, d > m + M - M = m . $$
所以 $y \notin \partial U$。在 $U$中，不等式 $v(x) \le v(y)$表示 $u(x) \le u(y) + p \cdot (x - y)$。所以 $y \in \Gamma^+$，且 $\nabla u(y) = p$。
:::

用图形解释：取一个斜率较小的平面 $p$，从图像上方开始，逐渐降低它。它首先在$U$中的某一点接触图像，而不是在边界处，因为斜率太小，到不了边缘。

## 斜率的体积

@eq:eks-slopes左侧的体积为$\omega_n (M/d)^n$。右侧是某个集合在映射$\nabla u$下的像。这个像能有多大？

对于$\varphi \in C^1(U; \mathbb{R}^n)$，一个可测集$E \subseteq U$和一个连续函数$g \colon \mathbb{R}^n \to [0, \infty)$
$$ \int_{\varphi(E)} g(p) \, dp \le \int_E g(\varphi(x)) \, |\det D\varphi(x)| \, dx . $$ {#eq:eks-area}
为说明这一点，令 $U_0 = \{ \det D\varphi \ne 0 \}$。按@thm:cvar-sard，位于$U_0$外的点的像的测度为 $0$。按@thm:inverse-function，$U_0$中的每一点都有一个球，使$\varphi$在此球上是到其像的微分同胚；可数多个这样的球 $V_1, V_2, \dots$覆盖$U_0$。将$E \cap U_0$分成互不相交的可测部分 $E_k \subset V_k$。在每一部分上，@thm:cvar-change-of-variables给出等号，且$\varphi(E)$是这些像的并，至多差一个零测集。由@cor:cvar-c1-measurable知这些像可测。它们可能重叠，所以求和只能得到不等式。

我们对$\varphi = \nabla u$和$D \varphi = D^2 u$应用@eq:eks-area。方程来自行列式与迹之间的不等式。对于满足$A > 0$和$M \ge 0$的对称矩阵$A$和$M$
$$ \det A \, \det M \le \Big( \frac{\operatorname{tr}(AM)}{n} \Big)^n . $$ {#eq:eks-det-trace}
事实上，$A^{1/2} M A^{1/2} \ge 0$的行列式为$\det A \det M$，迹为$\operatorname{tr}(AM)$。行列式是特征值的乘积，迹是特征值的和，而几何平均不超过算术平均。

::: theorem thm:eks-abp (亚历山德罗夫最大值原理)
设有界开集$U$的直径为$d$。设$A$可测，且满足上界$a_0$和下界$a_1$，并设$c \ge 0$可测。设$u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$和$f_+ \in L^n(U)$满足
$$ -A : D^2 u + cu \le f \qquad \text{almost everywhere in } U . $$ {#eq:eks-subsolution}
设 $m = \max_{\partial U} u_+$。则
$$ \max_{\bar U} u \le m + C_n \, \frac{d}{a_0} \, \Big( \int_{\{ u > m \}} f_+^n \, dx \Big)^{1/n} , \qquad C_n = \frac{1}{n \, \omega_n^{1/n}} . $$ {#eq:eks-abp}
如果$u$在$U$中属于类$C^2$，则只需在$\{ y \in \Gamma^+ : u(y) > m \}$上积分。
:::

这就是**亚历山德罗夫最大值原理**，也称巴克勒曼—普奇原理。这个界里不出现$a_1$，也不出现$A$的连续性模，因为证明从不比较两个点处的$A$。

::: proof
设$M = \max u - m > 0$，因为其他情形无需证明。在$u > m \ge 0$处，有$cu \ge 0$，因此在$-A : D^2 u \le f_+$处成立。

*函数类$C^2$.* 设$E = \{ y \in \Gamma^+ : u(y) > m \}$。该集合是可测的，因为$\Gamma^+$在$U$中是闭集：若$y_k \to y$属于$U$且斜率为$p_k = \nabla u(y_k)$，则$p_k \to \nabla u(y)$，且不等式在极限下成立。在$E$上，矩阵$-D^2 u$是$\ge 0$。由@lem:eks-contact知，@eq:eks-area与$g = 1$，且@eq:eks-det-trace与$\det A \ge a_0^n$。
$$ \omega_n \Big( \frac Md \Big)^n \le \int_E |\det D^2 u| \, dx \le \int_E \frac{1}{\det A} \Big( \frac{-A : D^2 u}{n} \Big)^n dx \le \frac{1}{(n a_0)^n} \int_E f_+^n \, dx . $$ {#eq:eks-abp-chain}
取$n$次方根。

*在$U$内的$W^{2,n}$函数。* 设$0 < \delta < \frac M4$。集合$K = \{ u \ge m + \delta \}$是$U$的紧子集，因为在$\partial U$上$u \le m$。选取开集$V$，使$K \subset V \Subset U$。光滑化函数$u_\varepsilon = u * \rho_\varepsilon$在$\bar V$上一致收敛于$u$，并在$W^{2,n}(V)$中收敛（@prop:esb-local-approximation）。取$\varepsilon$足够小，使$|u_\varepsilon - u| \le \delta$在$\bar V$上成立。在$\partial V$上，有$u < m + \delta$，所以$u_\varepsilon \le m + 2\delta$。函数$u$的最大值点在$K$内，所以$\max_{\bar V} u_\varepsilon - (m + 2\delta) \ge M - 3\delta > 0$。我们对$V$中的$u_\varepsilon$应用第一部分，其直径至多为$d$，并以$m + 2\delta$代替$m$。在新集合$E_\varepsilon$的点上，有$u_\varepsilon > m + 2\delta$，所以$u > m + \delta$。因此在$E_\varepsilon$上几乎处处
$$ 0 \le -A : D^2 u_\varepsilon \le f_+ + |A : D^2 (u - u_\varepsilon)| \le f_+ + C \, |D^2 u - D^2 u_\varepsilon| $$
使得$C = \sqrt n \, a_1$。现在@eq:eks-abp-chain和闵可夫斯基不等式给出
$$ \omega_n^{1/n} \, \frac{M - 3\delta}{d} \le \frac{1}{n a_0} \Big( \lVert f_+ \rVert_{L^n(\{ u > m \})} + C \, \lVert D^2 u - D^2 u_\varepsilon \rVert_{L^n(V)} \Big) . $$
先让$\varepsilon \to 0$，再让$\delta \to 0$。
:::

最后一部分说明了为什么空间是$W^{2,n}$：光滑化的误差在$L^n$中必须趋于$0$。它还说明了哪些条件并不需要。我们不假设$D^2 u$在边界附近仍属于$L^n$，而且$U$的边界是任意的。

::: example ex:eks-ball (球)
令$u = 1 - |x|^2$在$U = B_1$上。它是凹的，所以每一点都是接触点。斜率$\nabla u = -2x$填满球$B_2$，其体积为$2^n \omega_n$。另一方面，$|\det D^2 u| = 2^n$，且在$B_1$上的积分是同一个数。@eq:eks-slopes只保证给出半径为$\frac Md = \frac12$的球。所以@eq:eks-abp对这个函数并不精确：取$A = I$和$f = 2n$时，其右边为$C_n \cdot 2 \cdot 2n \, \omega_n^{1/n} = 4$，而最大值为$1$。在$1$维时，常数可以减半（@exr:eks-one-dimension）。
:::

具有两个最大值的函数表明，接触集可能有空洞（@fig:eks-slopes）。

::: figure fig:eks-slopes {fig=n11-eks-slopes width=0.9}
单位圆盘内的函数$u = (1 - |x|^2)(1 + 2.2 \, x_1^2)$有两个最大值。(a) 它的上接触集是去掉白色椭圆后的圆盘，白色椭圆内没有从上方接触的平面。两种阴影分别标出接触集的左半和右半。(b) 两半上的斜率$\nabla u$，用相同的阴影标出。小圆的半径是$\frac Md$，来自@lem:eks-contact。
:::

::: example ex:eks-bumps (不能有更小指数的界)
能否用$f$的另一个范数替代$L^n$范数？设$\varphi \in C_c^\infty(B_1)$满足$0 \le \varphi \le 1$和$\varphi(0) = 1$，并设$u_\varepsilon(x) = \varphi(x / \varepsilon)$。则$\max u_\varepsilon = 1$，但
$$ \lVert \Delta u_\varepsilon \rVert_{L^p(B_1)} = \varepsilon^{\frac np - 2} \, \lVert \Delta \varphi \rVert_{L^p(B_1)} \to 0 \qquad \text{for } p < \tfrac n2 . $$
所以即使对于拉普拉斯算子，也没有关于$p < \frac n2$的界。对于$-\Delta$，每个$p > \frac n2$都足够，因为此时$W^{2,p}$属于$C(\bar U)$（@thm:esm-embedding和@thm:ecz-solvability）。对于仅依赖于$A$的$a_0$和$a_1$的常数，指数不能比$n$小一个固定量：当$\frac{a_1}{a_0}$很大时，@prop:eks-nonuniqueness排除了每一个$p < n$。
:::

## 带漂移项

::: proposition prop:eks-abp-drift (有界漂移)
设$U$、$A$、$c$、$u$和$m$如@thm:eks-abp中所设，设$b \colon U \to \mathbb{R}^n$可测且有界，并假设在$U$中几乎处处有$-A : D^2 u + b \cdot \nabla u + cu \le f$，且$f_+ \in L^n(U)$。则
$$ \max_{\bar U} u \le m + C d \, \lVert f_+ \rVert_{L^n(U)} , $$ {#eq:eks-abp-drift}
其中$C$仅依赖于$n$、$a_0$和$\lVert b \rVert_{L^n(U)}$。
:::

证明见@exr:eks-drift。它用@eq:eks-area，取$g(p) = (|p|^n + \mu^n)^{-1}$。这个权使大斜率变得便宜，而@eq:eks-area的一般形式正是在这里发挥作用。

::: check chk:eks-abp
1. 求 $\Gamma^+$ 在 $u(x) = |x|^2$ 中于 $B_1$，以及在 $u(x) = x_1$ 中。
2. @thm:eks-abp的证明在哪里用到了$c \ge 0$？
3. 对$-u$应用@thm:eks-abp，在$-A : D^2 u + cu \ge f$时可得$u$的下界。
4. 设$-A : D^2 u \le f$，在$\partial U$上$u = 0$；又设$f > 0$只在集合$E$上成立，且$f \le 1$。用$|E|$给出$u$的界。
:::
