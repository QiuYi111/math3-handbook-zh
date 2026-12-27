---
title: 两种椭圆性
---

## 所有矩阵，或秩为1的矩阵

对一个方程来说，$A \xi \cdot \xi \ge a_0 |\xi|^2$有两个作用。它使能量强制，并说明二阶部分在任何方向$\xi$上都不消失。对系统来说，这两个作用分开了。

::: definition def:esy-legendre (Legendre条件与Legendre–Hadamard条件)
设 $a_0 > 0$，且设 $A$ 如 @eq:esy-coefficients 所述。
1. 带有常数$a_0$的**Legendre条件**是
$$ A(x) \xi : \xi \ge a_0 |\xi|^2 \qquad \text{for all matrices } \xi \in \mathbb{R}^{N \times n} \text{ and almost all } x \in U . $$ {#eq:esy-legendre}
2. 带有常数$a_0$的**Legendre–Hadamard条件**是
$$ A(x) (p \otimes q) : (p \otimes q) \ge a_0 |p|^2 |q|^2 \qquad \text{for all } p \in \mathbb{R}^N , \ q \in \mathbb{R}^n \text{ and almost all } x \in U . $$ {#eq:esy-hadamard}
:::

第二个条件只检验秩为$1$的矩阵。因此第一个条件蕴含第二个条件，而当$N = 1$或$n = 1$时两者相同。为什么秩为$1$的矩阵特殊？它们沿单一方向传播的波$u(x) = p \, g(q \cdot x)$的梯度。正如我们后面将看到的，这类波是傅里叶积分中每个函数的组成部分。

::: proposition prop:esy-separate (一个能将它们区分开的例子)
设$n = N = 2$和$t \in \mathbb{R}$，设$A_t$为常数对称映射，其形式为$A_t \xi : \xi = |\xi|^2 + t \det \xi$。
1. $A_t$满足Legendre条件当且仅当$|t| < 2$。最佳常数为$1 - \frac{|t|}{2}$。
2. $A_t$满足Legendre-Hadamard条件，且对所有$t$，有$a_0 = 1$。
3. 对于所有 $u \in H_0^1(U; \mathbb{R}^2)$，我们有 $\int_U \det \nabla u \, dx = 0$，因此 $\int_U A_t \nabla u : \nabla u \, dx = \int_U |\nabla u|^2 \, dx$。
:::

@exr:esy-separate-proof要求证明。第二部分成立是因为秩为$1$的矩阵的行列式是$0$。@fig:esy-ellipticity展示了对角矩阵的形式。

::: figure fig:esy-ellipticity {fig=n11-esy-ellipticity width=0.9}
在对角线元素为$x$和$y$、其余元素为零的矩阵上，形式为$|\xi|^2 + t \det \xi = x^2 + y^2 + t \, xy$。两条粗线表示秩为$1$的矩阵。（a）当$t = 1$时，所有水平集都是椭圆。（b）当$t = 3$时，该形式在阴影区域内为负值，秩为$1$的线条位于其外部。
:::

第三部分指出，如果边界值为零，能量不会看到行列式。当$t = 3$时，被积函数在某些矩阵上为负，但积分仍至少为$\int |\nabla u|^2$。

::: example ex:esy-determinant (三个系统合为一个)
写出$A_t$。$A_t \xi$的元素是
$$ (A_t \xi)_1^1 = \xi_1^1 + \tfrac t2 \xi_2^2 , \quad (A_t \xi)_2^1 = \xi_2^1 - \tfrac t2 \xi_1^2 , \quad (A_t \xi)_1^2 = \xi_1^2 - \tfrac t2 \xi_2^1 , \quad (A_t \xi)_2^2 = \xi_2^2 + \tfrac t2 \xi_1^1 . $$
对光滑的$u$，第一个方程是$-\Delta u^1 - \frac t2 (\partial_1 \partial_2 u^2 - \partial_2 \partial_1 u^2) = -\Delta u^1$。因此，对所有$t$，该方程组是$-\Delta u = f$。方程组的系数不由微分方程决定。

对于$t = 1$，在单位矩阵上的该形式的最小值为$\frac12$。对于$t = 3$，其值为$-\frac12$，在$\xi = \frac{1}{\sqrt2} \operatorname{diag}(1, -1)$处取得。根据Legendre条件，我们无法看出$t = 3$与$t = 0$一样优秀。
:::

## 嘉丁不等式

如果该形式在$H_0^1(U; \mathbb{R}^N)$上强制，则 Lax-Milgram 定理给出解。在 Legendre 条件下无需证明。在 Legendre-Hadamard 条件下，这是一个定理，并且系数必须连续。

::: theorem thm:esy-garding (嘉丁不等式)
设$U \subset \mathbb{R}^n$有界且开。$A$的系数在$\bar U$上连续，且满足$|A \xi| \le a_1 |\xi|$，并设 Legendre-Hadamard 条件以$a_0$成立。则存在常数$C$，使得
$$ \int_U A \nabla u : \nabla u \, dx \ge \frac{a_0}{2} \int_U |\nabla u|^2 \, dx - C \int_U |u|^2 \, dx \qquad \text{for all } u \in H_0^1(U; \mathbb{R}^N) . $$ {#eq:esy-garding}
仅取决于$n$、$N$、$a_0$、$a_1$以及$A$的连续模。若$A$为常数，则在每个开集$U$上
$$ \int_U A \nabla u : \nabla u \, dx \ge a_0 \int_U |\nabla u|^2 \, dx \qquad \text{for all } u \in H_0^1(U; \mathbb{R}^N) . $$ {#eq:esy-garding-constant}
:::

这是 **Gårding 不等式**。$A$的连续模是由$\delta \mapsto \sup \{ |A(x) - A(y)| : x, y \in \bar U, \ |x - y| \le \delta \}$给出的函数，其中$|A(x) - A(y)|$是线性映射的范数。

*计划。* 常系数时，傅里叶变换将$\nabla u$变为$2\pi i \, \hat u(\xi) \otimes \xi$。该矩阵的秩为$1$，因此@eq:esy-hadamard就足够了。在小球上，连续$A$近似为常数。我们把$u$在小球上分割成若干块，每块的代价只是$\int |u|^2$的倍数。

::: proof
两边关于$u \in H_0^1(U; \mathbb{R}^N)$是连续的。因此设$u \in C_c^\infty(U; \mathbb{R}^N)$，并将$u$按$0$延拓到$\mathbb{R}^n$。

*第1步：常系数。* 我们有$\widehat{\partial_j u^\beta}(\xi) = 2\pi i \, \xi_j \hat u^\beta(\xi)$。对$\xi \in \mathbb{R}^n$，设$M(\xi)$为实$N \times N$矩阵，其元素为$\sum_{i,j} A_{ij}^{\alpha\beta} \xi_i \xi_j$。则对$p \in \mathbb{R}^N$有$M(\xi) p \cdot p = A(p \otimes \xi) : (p \otimes \xi) \ge a_0 |\xi|^2 |p|^2$。由@thm:plch-plancherel
$$ \int A \nabla u : \nabla u \, dx = 4\pi^2 \int \sum_{\alpha, \beta} M(\xi)^{\alpha\beta} \, \hat u^\beta(\xi) \, \overline{\hat u^\alpha(\xi)} \, d\xi . $$
左边是实数，因此可以在积分号下取实部。由$\hat u(\xi) = p + iq$、$p, q \in \mathbb{R}^N$可知，该实部为$M p \cdot p + M q \cdot q \ge a_0 |\xi|^2 |\hat u|^2$。再次由 Plancherel 定理得$4\pi^2 \int |\xi|^2 |\hat u|^2 \, d\xi = \int |\nabla u|^2 \, dx$。这等于@eq:esy-garding-constant。

*第2步：支集很小。* 因为$A$一致连续，所以存在$\delta > 0$，使得对满足$|x - y| \le 2\delta$的$x, y \in \bar U$有$|A(x) - A(y)| \le \frac{a_0}{4}$。令$v \in H_0^1(U; \mathbb{R}^N)$在一个半径为$\delta$的球$B$外恒为零，该球包含$U$中的一点$x_0$。对常值映射$A(x_0)$应用第1步，
$$ \int A \nabla v : \nabla v \, dx \ge \int A(x_0) \nabla v : \nabla v \, dx - \frac{a_0}{4} \int |\nabla v|^2 \, dx \ge \frac{3a_0}{4} \int |\nabla v|^2 \, dx . $$

*第3步：分割。* 取网格$\frac{\delta}{\sqrt n} \mathbb{Z}^n$中的点$x_k$。$\mathbb{R}^n$中的每一点到其中某点的距离至多为$\frac\delta2$。设非负的$\eta \in C_c^\infty(B_\delta(0))$满足在$\bar B_{\delta/2}(0)$上$\eta > 0$，并令
$$ \zeta_k(x) = \eta(x - x_k) \Big( \sum_l \eta(x - x_l)^2 \Big)^{-1/2} , \qquad \text{so} \quad \sum_k \zeta_k^2 = 1 , \quad \sum_k |\nabla \zeta_k|^2 \le C . $$
在每一点上，仅有有限项不是$0$，且$C$仅依赖于$n$和$\delta$。$\sum_k \zeta_k^2 = 1$的导数是$2 \sum_k \zeta_k \nabla \zeta_k = 0$。因此在$\nabla(\zeta_k u) = \zeta_k \nabla u + u \otimes \nabla \zeta_k$中，混合项在求和时相互抵消：
$$ \sum_k |\nabla (\zeta_k u)|^2 = |\nabla u|^2 + |u|^2 \sum_k |\nabla \zeta_k|^2 \ge |\nabla u|^2 . $$ {#eq:esy-partition}
*第4步：求和。* 写出$G_k = \nabla (\zeta_k u)$和$Q_k = u \otimes \nabla \zeta_k$。则$\zeta_k \nabla u = G_k - Q_k$，并且
$$ \int A \nabla u : \nabla u \, dx = \sum_k \int A (G_k - Q_k) : (G_k - Q_k) \, dx \ge \sum_k \int \Big( A G_k : G_k - 2 a_1 |G_k| |Q_k| - a_1 |Q_k|^2 \Big) dx . $$
由$v = \zeta_k u$应用第2步，并由于$2 a_1 |G_k| |Q_k| \le \frac{a_0}{4} |G_k|^2 + \frac{4 a_1^2}{a_0} |Q_k|^2$，右边至少为$\frac{a_0}{2} \sum_k \int |G_k|^2 \, dx - C \sum_k \int |Q_k|^2 \, dx$。由@eq:esy-partition和$\sum_k |Q_k|^2 \le C |u|^2$可知，它至少等于@eq:esy-garding的右边。
:::

对变系数，最后一项不能省略。在平面内，取$A_{t(x)}$来自@prop:esy-separate，且$t(x) = k \, \tau(x)$。若$\tau$在$U$内的某个球上连续且不是常数，则对某个$u \in C_c^\infty(U; \mathbb{R}^2)$有$\int \tau \det \nabla u \, dx \ne 0$；并且当$k$的符号正确且足够大时，这个$u$的能量为负。条件@eq:esy-hadamard也是必要的：@exr:esy-plancherel从@eq:esy-garding-constant推出它。

::: corollary cor:esy-existence (零边界值情形下的存在性)
设$U$有界，直径为$d$，设$f \in L^2(U; \mathbb{R}^N)$和$F \in L^2(U; \mathbb{R}^{N \times n})$。设$A$满足Legendre条件，或为常数且满足Legendre-Hadamard条件，具有$a_0$。则$-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$恰有一个弱解$u \in H_0^1(U; \mathbb{R}^N)$，且
$$ \lVert \nabla u \rVert \le \frac{1}{a_0} \Big( \lVert F \rVert + \frac d\pi \lVert f \rVert \Big) . $$ {#eq:esy-existence}
:::

::: proof
两种情形下，由@eq:esy-legendre或由@eq:esy-garding-constant可知，形式$a(u, v) = \int A \nabla u : \nabla v \, dx$满足$a(u, u) \ge a_0 \lVert \nabla u \rVert^2$。由@prop:psv-poincare得$\lVert u \rVert \le \frac d\pi \lVert \nabla u \rVert$，因此该形式在$H_0^1(U; \mathbb{R}^N)$上是强制的，且@thm:hilb-lax-milgram适用。用$u$检验：$a_0 \lVert \nabla u \rVert^2 \le \lVert F \rVert \lVert \nabla u \rVert + \lVert f \rVert \frac d\pi \lVert \nabla u \rVert$。
:::

对连续的$A$，在 Legendre-Hadamard 条件下，当$m > C$时，Gårding 不等式对$-\operatorname{div}(A \nabla u) + mu$也给出同样结论。当$m = 0$时，@thm:ewk-fredholm的替代结论成立，证明相同。

::: check chk:esy-ellipticity
1. 在平面中，对于哪些$t$，$|\xi|^2 + t \, \xi_1^1 \xi_2^2$满足 Legendre-Hadamard 条件？与$|\xi|^2 + t \det \xi$比较。
2. 在第3步中，为什么$\sum_k \zeta_k^2 = 1$比$\sum_k \zeta_k = 1$是更好的选择？
3. @eq:esy-garding-constant对所有$u \in H^1(U; \mathbb{R}^N)$都成立吗？用线性函数检验$A_3$的@prop:esy-separate。
:::
