---
title: 精确形式
---

由@lem:anls-duality可知，我们需要对$\big|\sum_r b_r e(n\alpha_r)\big|^2$关于$M < n \le M + N$的求和进行估计。我们先展开，再对$n$求和。含$r = s$的项得到$N \sum |b_r|^2$。其余项为
$$ \sum_{r \ne s} b_r \overline{b_s} \sum_{n = M + 1}^{M + N} e(n(\alpha_r - \alpha_s)) , \qquad \sum_{n = M + 1}^{M + N} e(n\theta) = \frac{e((M + N + \frac12)\theta) - e((M + \frac12)\theta)}{2i \sin \pi\theta} . $$ {#eq:anls-geometric}
右边的公式对$\theta \notin \mathbb Z$成立：乘以$e(\frac\theta2) - e(-\frac\theta2) = 2i \sin \pi\theta$即可验证。当$\theta$很小时，分母约为$2\pi i \theta$，因此我们遇到的是$b_r \overline{b_s}$除以（两个数之差）的和。

## 带差的形式

希尔伯特研究了形式 $\sum_{r \ne s} \frac{u_r \overline{u_s}}{r - s}$。对于$u_r = 1$，各项的绝对值之和约为$2R \log R$。但符号会变化，整个和的绝对值最多为$\pi \sum |u_r|^2$（@exr:anls-hilbert-classical）。@fig:anls-hilbert展示了其他点的矩阵。蒙哥马利与沃恩将这一界推广到所有间距良好的点 [@montgomeryvaughan1974]。

::: figure fig:anls-hilbert {fig=t3-anls-hilbert width=0.72}
十二个点$\lambda_1 < \dots < \lambda_{12}$的矩阵$\frac1{\lambda_r - \lambda_s}$，点间距离至少为 1。正方形的大小表示该处数值的大小。实心正方形表示正值，空心正方形表示负值。
:::

::: theorem thm:anls-hilbert (广义希尔伯特不等式)
设$\lambda_1, \dots, \lambda_R$为实数，$u_1, \dots, u_R$为复数。

1. 如果$\delta > 0$且对$r \ne s$有$|\lambda_r - \lambda_s| \ge \delta$，那么
$$ \Big| \sum_{r \ne s} \frac{u_r \overline{u_s}}{\lambda_r - \lambda_s} \Big| \le \frac\pi\delta \sum_r |u_r|^2 . $$ {#eq:anls-hilbert}
2. 如果$\delta_r > 0$且对$r \ne s$有$|\lambda_r - \lambda_s| \ge \max(\delta_r, \delta_s)$，那么
$$ \Big| \sum_{r \ne s} \frac{u_r \overline{u_s}}{\lambda_r - \lambda_s} \Big| \le 2\pi \sum_r \frac{|u_r|^2}{\delta_r} . $$ {#eq:anls-hilbert-weighted}
:::

两部分都是**广义希尔伯特不等式**。在第二部分中我们证明了常数$2\pi$。蒙哥马利与沃恩在那里证明了$\frac{3\pi}2$ [@montgomeryvaughan1974]，我们并不需要它。

::: proof
在第一部分中，令所有$r$都有$\delta_r = \delta$。我们把两部分一起处理，并写出$u_r = \sqrt{\delta_r} \, v_r$。该命题是
$$ F(v) = \sum_{r \ne s} h_{rs} v_r \overline{v_s} , \qquad h_{rs} = \frac{i \sqrt{\delta_r \delta_s}}{\lambda_r - \lambda_s} , $$
满足第一部分中的$|F(v)| \le \pi \sum |v_r|^2$，以及第二部分中的$2\pi$。

*一个特征向量。* 我们有$h_{sr} = \overline{h_{rs}}$。所以$F(v)$是实数，它是$v_r$的$2R$个实部与虚部构成的二次型。设$\nu$为$F$在球面$\sum |v_r|^2 = 1$上取到的绝对值最大的值。由@prop:rayleigh-quotient-extremum，这个值在某个特征向量$v$处取到，而这意味着对每个$s$都有$\sum_{r \ne s} h_{rs} v_r = \nu v_s$。用$u$表示，就是
$$ \sum_{r \ne s} \frac{u_r}{\lambda_r - \lambda_s} = -i\nu \, \frac{u_s}{\delta_s} \quad\text{for each } s . $$ {#eq:anls-eigenvector}

*$\nu$的平方。* 由$\nu^2 = \sum_s |\nu v_s|^2$和@eq:anls-eigenvector可得
$$ \nu^2 = \sum_s \delta_s \Big| \sum_{r \ne s} \frac{u_r}{\lambda_r - \lambda_s} \Big|^2 = \sum_s \delta_s \sum_{r, t \ne s} \frac{u_r \overline{u_t}}{(\lambda_r - \lambda_s)(\lambda_t - \lambda_s)} . $$
对于$r \ne t$，最后一个分数是$\frac1{\lambda_r - \lambda_t} \big( \frac1{\lambda_t - \lambda_s} - \frac1{\lambda_r - \lambda_s} \big)$。令$B_r = \sum_{s \ne r} \frac{\delta_s}{\lambda_r - \lambda_s}$。对除$r$和$t$之外的所有$s$求和，得到
$$ \sum_{s \ne r, t} \delta_s \Big( \frac1{\lambda_t - \lambda_s} - \frac1{\lambda_r - \lambda_s} \Big) = B_t - B_r + \frac{\delta_r + \delta_t}{\lambda_r - \lambda_t} . $$
在含$B_t$的部分，我们先对$r$求和。由@eq:anls-eigenvector，它等于$-i\nu \sum_t B_t |u_t|^2/\delta_t$。在含$B_r$的部分，我们先对$t$求和，而@eq:anls-eigenvector的共轭给出符号相反、数值相同的项。因此这两部分相互抵消。剩下
$$ \nu^2 = \sum_r |u_r|^2 \sum_{s \ne r} \frac{\delta_s}{(\lambda_r - \lambda_s)^2} + \sum_{r \ne t} u_r \overline{u_t} \, \frac{\delta_r + \delta_t}{(\lambda_r - \lambda_t)^2} . $$ {#eq:anls-nu}

*第一部分。* 这里所有$\delta_r$都等于$\delta$。当$|u_r u_t| \le \frac12(|u_r|^2 + |u_t|^2)$时，@eq:anls-nu中的第二个和式最多是第一个和式的两倍。在$\lambda_r$的每一边，第$k$个邻点的距离至少为$k\delta$，所以
$$ \nu^2 \le 3\delta \sum_r |u_r|^2 \sum_{s \ne r} \frac1{(\lambda_r - \lambda_s)^2} \le 3\delta \sum_r |u_r|^2 \cdot 2 \sum_{k \ge 1} \frac1{k^2 \delta^2} = \frac{\pi^2}\delta \sum_r |u_r|^2 = \pi^2 \sum_r |v_r|^2 = \pi^2 . $$

*第二部分，两个和。* 以$\lambda_s$为中心、长度为$\delta_s$的开区间$J_s$两两不相交，因为$|\lambda_r - \lambda_s| \ge \frac12(\delta_r + \delta_s)$。函数$x \mapsto (x - \lambda_r)^{-2}$在$J_s$上对$s \ne r$是凸的，所以$\delta_s (\lambda_s - \lambda_r)^{-2}$不超过它在$J_s$上的积分。对指数$-4$也成立同样的结论。区间$J_s$都在$J_r$之外，因此
$$ \sum_{s \ne r} \frac{\delta_s}{(\lambda_s - \lambda_r)^2} \le 2 \int_{\delta_r/2}^\infty \frac{dx}{x^2} = \frac4{\delta_r} , \qquad \sum_{s \ne r} \frac{\delta_s}{(\lambda_s - \lambda_r)^4} \le 2 \int_{\delta_r/2}^\infty \frac{dx}{x^4} = \frac{16}{3\delta_r^3} . $$ {#eq:anls-two-sums}
所以@eq:anls-nu中的第一个和式最多为$4 \sum_r |u_r|^2/\delta_r = 4$。

*第二部分，第二个和。* 由对称性，它的绝对值最多为$2W$，其中
$$ W = \sum_{r \ne t} |v_r v_t| \, \frac{\delta_r^{3/2} \delta_t^{1/2}}{(\lambda_r - \lambda_t)^2} . $$
我们先对$t$求和，并在$\sum_t |v_t|^2 = 1$下使用柯西-施瓦茨不等式：
$$ W^2 \le \sum_t \delta_t \Big( \sum_{r \ne t} \frac{|v_r| \, \delta_r^{3/2}}{(\lambda_r - \lambda_t)^2} \Big)^2 = \sum_{r, s} |v_r v_s| (\delta_r \delta_s)^{3/2} \sum_{t \ne r, s} \frac{\delta_t}{(\lambda_r - \lambda_t)^2 (\lambda_s - \lambda_t)^2} . $$
含$r = s$的项由@eq:anls-two-sums可知最多为$\frac{16}3$。对于$r \ne s$，令$D = |\lambda_r - \lambda_s|$、$x = |\lambda_r - \lambda_t|$和$y = |\lambda_s - \lambda_t|$。则$x + y \ge D$，所以$\frac1{xy} \le \frac1D (\frac1x + \frac1y)$和$\frac1{x^2 y^2} \le \frac2{D^2} (\frac1{x^2} + \frac1{y^2})$。由@eq:anls-two-sums，对$t$的求和最多为$\frac8{D^2} (\frac1{\delta_r} + \frac1{\delta_s})$。所以含$r \ne s$的项最多为
$$ 8 \sum_{r \ne s} |v_r v_s| (\delta_r \delta_s)^{1/2} \, \frac{\delta_r + \delta_s}{(\lambda_r - \lambda_s)^2} = 16 W . $$
由$W^2 \le \frac{16}3 + 16W$得$W \le 8 + \sqrt{64 + \frac{16}3} < 17$。因此$\nu^2 < 4 + 34 = 38 < (2\pi)^2$。
:::

## 常数 $N + \frac1\delta$

::: theorem thm:anls-additive (大筛不等式)
设$\alpha_1, \dots, \alpha_R$为间距良好的点，间距为$\delta$，其中$0 < \delta \le 1$，除非$R = 1$。则对所有复数$a_n$
$$ \sum_{r = 1}^R |S(\alpha_r)|^2 \le \Big(N + \frac1\delta\Big) \sum_{n = M + 1}^{M + N} |a_n|^2 . $$ {#eq:anls-additive}
:::

::: proof
对于$R = 1$，这由@eq:anls-trivial得出。设$R \ge 2$，则$\delta \le \frac12$。

*用正弦代替差值。* 我们断言，对所有复数$b_r$
$$ \Big| \sum_{r \ne s} \frac{b_r \overline{b_s}}{\sin \pi(\alpha_r - \alpha_s)} \Big| \le \frac1\delta \sum_r |b_r|^2 . $$ {#eq:anls-sine}
令$K \ge 1$。对$RK$个数$\alpha_r + m$应用@thm:anls-hilbert的第一部分，其中$1 \le m \le K$，它们的间距至少为$\delta$，并取系数$(-1)^m b_r$。具有相同$r$且$m \ne k$的两个数所对应的项，交换$m$与$k$后变号，因此这些项相互抵消。除以$K$后得
$$ \Big| \sum_{r \ne s} b_r \overline{b_s} \sum_{|j| < K} \Big(1 - \frac{|j|}K\Big) \frac{(-1)^j}{\alpha_r - \alpha_s + j} \Big| \le \frac\pi\delta \sum_r |b_r|^2 . $$
内层求和式是$|j| \le J$在$0 \le J < K$上的求和结果的平均值。对于$x \notin \mathbb Z$，这些和式的极限为$\frac\pi{\sin \pi x}$：使用$\pi \cot \pi x = \lim_J \sum_{|j| \le J} \frac1{x + j}$（@prop:ent-cotangent）和$\frac1{\sin \pi x} = \cot \frac{\pi x}2 - \cot \pi x$。平均值也有相同的极限。令$K \to \infty$，再除以$\pi$。

*对偶形式。* 由@eq:anls-geometric，含$r \ne s$的项是@eq:anls-sine中那样的两个和式之差，再除以$2i$。一个和式里用$b_r e((M + N + \frac12)\alpha_r)$代替$b_r$，另一个用$b_r e((M + \frac12)\alpha_r)$。每个和式最多为$\frac1\delta \sum |b_r|^2$。所以
$$ \sum_{n = M + 1}^{M + N} \Big| \sum_r b_r e(n\alpha_r) \Big|^2 \le N \sum_r |b_r|^2 + \frac12 \cdot \frac2\delta \sum_r |b_r|^2 . $$
现在@lem:anls-duality给出了该结论。
:::

常数$N + \frac1\delta - 1$也成立。它可以由定理通过一个简单的技巧得到（@exr:anls-minus-one）。对于点$\frac rR$和$N = kR + 1$，它是最优的（@exr:anls-random-points）。对于$N$个点$\frac rN$，最好的常数只有$N$（@chk:anls-opening），而且永远不会更小（@exr:anls-lower）。

## 分母有界的分数

::: corollary cor:anls-farey (关于分数的大筛不等式)
对每个整数$Q \ge 1$，有
$$ \sum_{q \le Q} {\sum_{a \bmod q}}^{\!\!*} \, \Big| S\Big(\frac aq\Big) \Big|^2 \le (N + Q^2) \sum_{n = M + 1}^{M + N} |a_n|^2 . $$ {#eq:anls-farey}
:::

::: proof
对于$Q = 1$，只有一个点，@eq:anls-trivial就足够了。设$Q \ge 2$，并设$\frac aq$和$\frac{a'}{q'}$是两个不同的点。对整数$k$，数$\frac aq - \frac{a'}{q'} - k$不为 0，且是$\frac1{qq'}$的倍数。若$q \ne q'$，则$qq' \le Q(Q - 1)$。若$q = q'$，则它是$\frac1q$的倍数，且$q \le Q(Q - 1)$。因此这些点的间距为$\delta = \frac1{Q(Q - 1)}$，由@thm:anls-additive得到常数$N + Q(Q - 1)$。
:::

对于$Q = 10$，有 32 个点，最小距离是$\frac1{90}$。因此对于$N = 100$，推论给出 200，而把@thm:anls-additive的结果改进 1 后得到$100 + 90 - 1 = 189$。

::: check chk:anls-sharp
1. 写出@thm:anls-hilbert的第一部分在$R = 2$时的情形。当$u_1, u_2$取何值时，左边的表达式最大？此时最好的常数是多少？
2. @cor:anls-farey对$N = 200$和$Q = 20$分别给出什么结果？
:::
