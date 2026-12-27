---
title: 格与周期
---

函数$f$在$\mathbb{C}$上有周期$\omega$，如果对任意$z$都有$f(z + \omega) = f(z)$。指数函数有周期$2\pi i$，它的所有周期都是$2\pi i n$。

## 格

::: definition def:ell-lattice (格)
设$\omega_1, \omega_2 \in \mathbb{C}$在$\mathbb{R}$上线性无关，即$\omega_1 \ne 0$且$\omega_2 / \omega_1 \notin \mathbb{R}$。由$\omega_1$和$\omega_2$张成的**格**是所有
$$ \Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2 = \{ m \omega_1 + n \omega_2 : m, n \in \mathbb{Z} \} . $$ {#eq:ell-lattice}
$(\omega_1, \omega_2)$ 这一对是 $\Lambda$ 的一组基。
:::

::: lean def:ell-lattice
:::

格是加法群$\mathbb{C}$的一个子群。对$\omega_2 / \omega_1$的限制排除了像$\mathbb{Z} + \mathbb{Z} \sqrt2$这样的集合，其点位于实轴上且可以无限接近$0$。我们记作
$$ A = |\operatorname{Im}(\bar\omega_1 \omega_2)| , \qquad h = \frac{A}{\max(|\omega_1|, |\omega_2|)} . $$ {#eq:ell-height}
数$A$是以$\omega_1$和$\omega_2$为邻边的平行四边形的面积，且由线性无关有$A > 0$。

::: lemma lem:ell-lattice-bound (格点彼此分离)
对所有整数 $m, n$，
$$ |m \omega_1 + n \omega_2| \ge h \max(|m|, |n|) . $$ {#eq:ell-lattice-bound}
特别地，有界集只包含$\Lambda$的有限多个点，且对$\omega \in \Lambda \setminus \{ 0 \}$有$|\omega| \ge h$。
:::

::: proof
点$m \omega_1 + n \omega_2$到直线$\mathbb{R} \omega_1$的距离，是以$|\omega_1|$为底、面积为$|n| A$的平行四边形的高，所以是$|n| A / |\omega_1|$。同样，它到直线$\mathbb{R} \omega_2$的距离是$|m| A / |\omega_2|$。一个点的模至少等于它到任意过$0$的直线的距离，所以$|m \omega_1 + n \omega_2| \ge \max(|n| A / |\omega_1|, |m| A / |\omega_2|) \ge h \max(|m|, |n|)$。半径为$R$的圆盘能包含$m \omega_1 + n \omega_2$，仅当$\max(|m|, |n|) \le R / h$，这允许的整数对只有有限多组。
:::

::: lean lem:ell-lattice-bound
:::

不同的基可以张成同一个格。$(\omega_1 + \omega_2, \omega_2)$ 和 $(\omega_1, \omega_2)$ 张成同一个格，但 $(2\omega_1, \omega_2)$ 张成一个更小的格。@sec:ell-modular 描述了格的所有基。

格是唯一的双方向周期集。设$f$是$\mathbb{C}$上的非常数亚纯函数。它的周期构成$\mathbb{C}$的一个子群，且这个子群是离散的。如果周期$\omega_k \ne 0$趋于$0$，那么$f(z_0 + \omega_k) = f(z_0)$在一点$z_0$处成立，而$f$在该点全纯，由恒等定理（@thm:cif-identity），$f$将是常数。$\mathbb{C}$的离散子群是$\{ 0 \}$、群$\mathbb{Z} \omega$或格。@exr:ell-period-group要求证明。

## 椭圆函数

::: definition def:ell-elliptic-function (椭圆函数)
设$\Lambda$为一个格。对于$\Lambda$的**椭圆函数**是定义在$\mathbb{C}$上的亚纯函数$f$，对所有$z \in \mathbb{C}$和所有$\omega \in \Lambda$满足$f(z + \omega) = f(z)$。
:::

::: lean def:ell-elliptic-function
:::

只需检验一组基的两个周期$\omega_1$和$\omega_2$，因为每一个格点都是这两个周期及其相反数的和。对于$\Lambda$的椭圆函数的和、积与商（分母不是零函数）仍是$\Lambda$的椭圆函数。因此，$\Lambda$的椭圆函数构成一个域，其中包含常数。椭圆函数的导数仍是椭圆函数：对$f(z + \omega) = f(z)$求导。椭圆函数这一名称也用于指具有相同意义的[双周期函数]{.idx}。

尺度变换把椭圆函数从一个格移到另一个格。如果$f$对$\Lambda$是椭圆函数，且$c \ne 0$，那么$g(z) = f(z / c)$对格$c \Lambda$是椭圆函数，因为$g(z + c \omega) = f(z/c + \omega) = g(z)$。

到目前为止，我们还不知道任何一个非常数的椭圆函数。@sec:ell-liouville表明这样的函数必须有极点，而@sec:ell-weierstrass-p构造了一个在每个格点处都有二阶极点的函数。

## 基本平行四边形

::: definition def:ell-fundamental-parallelogram (基本平行四边形)
设$(\omega_1, \omega_2)$为$\Lambda$和$a \in \mathbb{C}$的一组基。以$a$为顶点的**基本平行四边形**是
$$ P_a = \{ a + s \omega_1 + t \omega_2 : 0 \le s < 1 , \ 0 \le t < 1 \} . $$ {#eq:ell-parallelogram}
:::

::: lean def:ell-fundamental-parallelogram
:::

@fig:ell-opening展示了具有斜基的格的$P_0$。平面上每个点$z$都可以写成$z = a + s \omega_1 + t \omega_2$，其中$s, t$是实数，因为$\omega_1$和$\omega_2$是$\mathbb{C}$在$\mathbb{R}$上的一组基。令$m = \lfloor s \rfloor$和$n = \lfloor t \rfloor$，则点$z - m \omega_1 - n \omega_2$位于$P_a$中。它是$P_a$中唯一与$z$相差一个格点的点，因为$P_a$中的两点之差为$s \omega_1 + t \omega_2$，其中$|s|, |t| < 1$。因此平移$P_a + \omega$、$\omega \in \Lambda$无重叠地覆盖了整个平面。

所以，椭圆函数由它在一个基本平行四边形上的取值决定。它在$\bar P_a$上的值等于它在$P_a$上的值，因为$\bar P_a$边界上不在$P_a$中的点与$P_a$中的某个点相差一个周期。

## 环面

两个点$z, w \in \mathbb{C}$模$\Lambda$同余，记作$z \equiv w$，如果$z - w \in \Lambda$。这是一个等价关系，因为$\Lambda$是群。

::: definition def:ell-torus (复环面)
格$\Lambda$的**复环面**是同余类$[z] = z + \Lambda$的集合$\mathbb{C} / \Lambda$。我们给它度量$d([z], [w]) = \min_{\omega \in \Lambda} |z - w - \omega|$。
:::

::: lean def:ell-torus
:::

最小值存在，因为只有有限个$\omega$满足与$z - w$的距离@lem:ell-lattice-bound。每个类与$P_a$恰好交于一点，所以环面就是闭平行四边形$\bar P_a$，其对边等同。底边通过平移$\omega_2$与顶边粘合，左边通过平移$\omega_1$与右边粘合。@fig:ell-torus展示了粘合方式以及由此得到的曲面。

::: figure fig:ell-torus {fig=n5-ell-torus width=1}
左图：一个基本平行四边形，具有相同箭头的边被粘合。右图：粘合所得到的表面。底边变成外圆，左边变成管子上的一个小圆圈，四个角合并为一个点。
:::

投影$z \mapsto [z]$是连续的，它将紧集$\bar P_a$映射到环面，因此环面是紧的。对于$\Lambda$的椭圆函数$f$定义了一个值域在$\mathbb{C} \cup \{ \infty \}$上的函数$[z] \mapsto f(z)$，在每个点附近，投影是从一个小圆盘到环面邻域的一一对应。通过这些圆盘，环面成为一个黎曼面，而对于$\Lambda$的椭圆函数就是该黎曼面上的亚纯函数。

环面上的加法来自$\mathbb{C}$。和$[z] + [w] = [z + w]$与类中点的选取无关，因此$\mathbb{C} / \Lambda$是阿贝尔群。@sec:ell-curves在三次曲线上再次给出这个群律。

::: check chk:ell-lattices
(a) $\mathbb{Z} (1 + i) + \mathbb{Z} (1 - i)$等于格$\mathbb{Z} + \mathbb{Z} i$吗？(b) 对基$\omega_1 = 2$、$\omega_2 = 1 + 3i$，求面积$A$和@eq:ell-height的个数$h$。(c) 对基$1, i$，$P_0$中哪个点与$\frac52 - \frac{7}{3} i$同余？
:::
