---
title: 略大于 L²
---

## 不费力就有收获

现在设系数只是有界的、可测的，并设$u \in H^1(U)$是$-\operatorname{div}(A \nabla u) = f$的一个弱解。冻结系数的方法不管用：$A$在任何球上都不必接近常数。由定义只能得到$\nabla u \in L^2$，仅此而已。这就到头了吗？

没有。第2章和第4章的两个不等式结合起来用。Caccioppoli 不等式用较大球上$|u - m|^2$的平均值来估计一个球上$|\nabla u|^2$的平均值。Sobolev-Poincaré 不等式再把后者控制为一个指数小于$s < 2$的幂$|\nabla u|^s$的平均值。因此，指数较大的平均值由指数较小的平均值控制。而对任意函数，Hölder 不等式给出的却是相反方向的控制。所以这是一种**反向 Hölder 不等式**。在所有球上都满足它的函数很少，但它们比看上去要好。

::: example ex:ecz-reverse-power (幂)
设$g(x) = |x|^{-a}$是$\mathbb{R}^n$上的函数，满足$a > 0$，并设$q > 1$。若$aq < n$，则对所有以$0$为中心的球$B_r$，有
$$ \Big( \frac{1}{|B_r|} \int_{B_r} g^q \, dx \Big)^{1/q} = \Big( \frac{n}{n - aq} \Big)^{1/q} r^{-a} = \Big( \frac{n}{n - aq} \Big)^{1/q} \, \frac{n - a}{n} \cdot \frac{1}{|B_r|} \int_{B_r} g \, dx . $$ {#eq:ecz-reverse-power}
对其他球也有同样的估计（@exr:ecz-reverse-power）。该函数不属于$L^{n/a}(B_1)$，但对所有满足$\sigma < \frac na$的指数，它属于$L^\sigma(B_1)$，且$q$小于$\frac na$。总有提升的余地。当指数$q$增大到$\frac na$时，常数趋于无穷大。
:::

**Gehring 引理**说明：一般函数也总有提升的余地。

::: lemma lem:ecz-gehring (Gehring 引理)
设$q > 1$且$M \ge 1$。存在$\varepsilon_0 > 0$和$C$，只依赖于$n$、$q$和$M$，满足如下性质：设$g, h \in L^q(B_1)$非负，并对每个球$B_{2r}(x) \subset B_1$，设
$$ \frac{1}{|B_r|} \int_{B_r(x)} g^q \, dy \le M \Big( \frac{1}{|B_{2r}|} \int_{B_{2r}(x)} g \, dy \Big)^q + \frac{1}{|B_{2r}|} \int_{B_{2r}(x)} h^q \, dy . $$ {#eq:ecz-reverse}
则对$0 < \varepsilon \le \varepsilon_0$，有
$$ \lVert g \rVert_{L^{q+\varepsilon}(B_{1/2})} \le C \big( \lVert g \rVert_{L^q(B_1)} + \lVert h \rVert_{L^{q+\varepsilon}(B_1)} \big) . $$ {#eq:ecz-gehring}
:::

::: proof
设$\frac12 \le \rho < \sigma \le \frac34$且$R = \sigma - \rho$。令$\lambda_0 = \big( \frac{20}{R} \big)^{n/q} \big( \frac{1}{|B_1|} \int_{B_1} g^q \, dx \big)^{1/q}$。当$x \in B_\rho$且$\frac{R}{20} \le r \le \frac R2$时，$g^q$在$B_r(x)$上的平均值至多为$\lambda_0^q$。用$\{ g > \lambda \}$表示$B_1$中具有上述性质的点组成的集合。

*第1步：水平集的比较。* 我们证明：对$\lambda > \lambda_0$，
$$ \int_{B_\rho \cap \{ g > \lambda \}} g^q \, dx \le C \lambda^{q-1} \int_{B_\sigma \cap \{ g > \eta\lambda \}} g \, dx + C \int_{B_\sigma \cap \{ h > \lambda/8 \}} h^q \, dx , \qquad \eta = \frac{1}{4 M^{1/q}} . $$ {#eq:ecz-levels}
设$x \in B_\rho$是$g^q$的勒贝格点，且$g(x) > \lambda$。$g^q$在$B_r(x)$上的平均值是$r$的连续函数：当$r$很小时，它大于$\lambda^q$；当$r = \frac{R}{20}$时，它小于$\lambda^q$。令$r_x$为满足该平均值等于$\lambda^q$的最大的$r \le \frac{R}{20}$。当$r_x \le r \le \frac R2$时，该平均值至多为$\lambda^q$。由维塔利引理（@thm:ldiff-vitali-lemma），存在可数个两两不相交的这类球$B_{2 r_k}(x_k)$，满足$r_k = r_{x_k}$，使得球$B_{10 r_k}(x_k)$覆盖$B_\rho \cap \{ g > \lambda \}$的几乎全部。由$10 r_k \le \frac R2$，
$$ \int_{B_\rho \cap \{ g > \lambda \}} g^q \, dx \le \sum_k \int_{B_{10 r_k}(x_k)} g^q \, dx \le \sum_k |B_{10 r_k}| \, \lambda^q = 5^n \sum_k |B_{2 r_k}| \, \lambda^q . $$ {#eq:ecz-vitali-sum}
设$D_k = B_{2 r_k}(x_k)$。它包含在$B_\sigma$中。$g^q$在$B_{r_k}(x_k)$上的平均值为$\lambda^q$。所以由@eq:ecz-reverse得
$$ \lambda \le M^{1/q} \, \frac{1}{|D_k|} \int_{D_k} g \, dx + \Big( \frac{1}{|D_k|} \int_{D_k} h^q \, dx \Big)^{1/q} . $$
若最后一项至多为$\frac\lambda4$，就把$g$的积分在高度$\eta\lambda$处分开。满足$g \le \eta\lambda$的部分至多为$M^{1/q} \eta \lambda = \frac\lambda4$。所以$\frac\lambda2 |D_k| \le M^{1/q} \int_{D_k \cap \{ g > \eta\lambda \}} g \, dx$。若最后一项大于$\frac\lambda4$，则$\big( \frac\lambda4 \big)^q |D_k| \le \int_{D_k} h^q \, dx$，而满足$h \le \frac\lambda8$的部分至多为左边的一半。两种情形下都有
$$ |D_k| \, \lambda^q \le C \lambda^{q-1} \int_{D_k \cap \{ g > \eta\lambda \}} g \, dx + C \int_{D_k \cap \{ h > \lambda/8 \}} h^q \, dx . $$
各$D_k$是$B_\sigma$中互不相交的子集。对$k$求和，并利用@eq:ecz-vitali-sum。

*第2步：对高度积分。* 设$N > \lambda_0$、$g_N = \min(g, N)$和$0 < \varepsilon \le 1$。由于$g_N^\varepsilon \le \lambda_0^\varepsilon + \int_{\lambda_0}^{N} \varepsilon \lambda^{\varepsilon-1} \, 1_{\{ g > \lambda \}} \, d\lambda$，有
$$ \int_{B_\rho} g^q g_N^\varepsilon \, dx \le \lambda_0^\varepsilon \int_{B_1} g^q \, dx + \varepsilon \int_{\lambda_0}^N \lambda^{\varepsilon-1} \int_{B_\rho \cap \{ g > \lambda \}} g^q \, dx \, d\lambda . $$
代入@eq:ecz-levels并交换积分次序。含$g$的部分至多为
$$ C \varepsilon \int_{B_\sigma} g \int_0^{\min(g/\eta, N)} \lambda^{q + \varepsilon - 2} \, d\lambda \, dx \le \frac{C \varepsilon}{q - 1} \int_{B_\sigma} g \, \Big( \frac{g_N}{\eta} \Big)^{q + \varepsilon - 1} dx \le C_1 \varepsilon \int_{B_\sigma} g^q g_N^\varepsilon \, dx . $$
这里$C_1$只依赖于$n$、$q$和$M$。含$h$的部分至多为$C \int_{B_1} h^{q+\varepsilon} \, dx$。

*第3步：吸收。* 设$\varepsilon_0 = \min \big( 1, \frac{1}{2 C_1} \big)$和$\varepsilon \le \varepsilon_0$。函数$H(\rho) = \int_{B_\rho} g^q g_N^\varepsilon \, dx$是有限的，并且满足
$$ H(\rho) \le \frac12 H(\sigma) + C (\sigma - \rho)^{-n/q} \Big( \int_{B_1} g^q \, dx \Big)^{1 + \varepsilon/q} + C \int_{B_1} h^{q+\varepsilon} \, dx $$
当$N$足够大时成立。这里用到了$\sigma - \rho < 1$和$\varepsilon \le 1$，所以指数与$\varepsilon$无关。若对某对$\rho$、$\sigma$，$N$不够大，即$N \le \lambda_0$，则$g_N \le \lambda_0$，此时不等式去掉第一项也成立。由@lem:esc-absorb，$H(\frac12)$被后两项控制，其中$\sigma - \rho$换成$1$。这个界与$N$无关。令$N \to \infty$，并取$q + \varepsilon$次方根。
:::

## Meyers 定理

::: theorem thm:ecz-meyers (Meyers 定理)
存在$p_0 > 2$和$C$，只依赖于$n$、$a_0$和$a_1$，满足如下性质：设$A$在球$B_R = B_R(x_0)$上满足@eq:ewk-elliptic，设$2 \le p \le p_0$和$f \in L^p(B_R)$，并设$u \in H^1(B_R)$是$-\operatorname{div}(A \nabla u) = f$在$B_R$中的弱解。则$\nabla u \in L^p(B_{R/2})$，且
$$ \Big( \frac{1}{|B_{R/2}|} \int_{B_{R/2}} |\nabla u|^p \, dx \Big)^{1/p} \le C \Big( \frac{1}{|B_R|} \int_{B_R} |\nabla u|^2 \, dx \Big)^{1/2} + C R \, \Big( \frac{1}{|B_R|} \int_{B_R} |f|^p \, dx \Big)^{1/p} . $$ {#eq:ecz-meyers}
:::

**Meyers 定理**中的增益$p_0 - 2$可能很小，但它既不依赖于$u$，也不依赖于$A$的结构。

::: proof
设$\tilde u(x) = \frac1R u(x_0 + Rx)$且$\tilde f(x) = R f(x_0 + Rx)$。则$\nabla \tilde u(x) = \nabla u(x_0 + Rx)$，因此可以假设$B_R = B_1$。

设$B_{2r}(x) \subset B_1$，并设$m$是$u$在$B_{2r}(x)$上的平均值。对半径$r$和$2r$，由@prop:edq-caccioppoli得
$$ \int_{B_r(x)} |\nabla u|^2 \, dy \le \frac{C}{r^2} \int_{B_{2r}(x)} |u - m|^2 \, dy + r^2 \int_{B_{2r}(x)} f^2 \, dy . $$
设$s = \frac{2n}{n+2}$。则$1 \le s < 2$、$s < n$且$s^* = 2$。由@cor:esm-sobolev-poincare得
$$ \frac{C}{r^2} \int_{B_{2r}(x)} |u - m|^2 \, dy \le \frac{C}{r^2} \Big( \int_{B_{2r}(x)} |\nabla u|^s \, dy \Big)^{2/s} . $$
除以$|B_r|$。因为$\frac{2n}{s} = n + 2$，$r$的幂相互抵消。又因$r \le 1$，可以舍去因子$r^2$，并可取$M \ge 1$。所以
$$ \frac{1}{|B_r|} \int_{B_r(x)} |\nabla u|^2 \, dy \le M \Big( \frac{1}{|B_{2r}|} \int_{B_{2r}(x)} |\nabla u|^s \, dy \Big)^{2/s} + \frac{2^n}{|B_{2r}|} \int_{B_{2r}(x)} f^2 \, dy . $$ {#eq:ecz-meyers-reverse}
这是@eq:ecz-reverse关于$g = |\nabla u|^s$、$q = \frac2s > 1$和$h = (2^n f^2)^{1/q}$的等式。由@lem:ecz-gehring可知，若$h \in L^{q + \varepsilon}(B_1)$，则对$\varepsilon \le \varepsilon_0$有$g \in L^{q+\varepsilon}(B_{1/2})$。在$p = s(q + \varepsilon) = 2 + s\varepsilon$下，这些是条件$\nabla u \in L^p$和$f \in L^p$。估计@eq:ecz-gehring的$\frac1s$次幂为@eq:ecz-meyers，且$p_0 = 2 + s\varepsilon_0$。对于$p = 2$，该估计是显然的。
:::

在平面上，一个空间只要稍微大一点，就算大得多。空间$W^{1,2}$包含无界函数，而$W^{1,p}$在$p > 2$时只包含连续函数。

::: corollary cor:ecz-plane (平面上的连续性)
设$n = 2$，设$u$为@thm:ecz-meyers中所述的弱解，满足$f \in L^{p_0}(B_R)$。在一个零测集上做修改后，$u$在$\bar B_{R/2}$上是赫尔德连续的，指数为$\gamma = 1 - \frac{2}{p_0}$，该指数只依赖$a_0$和$a_1$。
:::

::: proof
由@thm:ecz-meyers得$u \in W^{1,p_0}(B_{R/2})$。现在对$k = 1$用@thm:esm-embedding。
:::

$n \ge 3$时，这个增益不够，因为$p_0$不一定大于$n$。这是第九章的内容。

## 增益有多大？

::: example ex:ecz-radial (奇解的指数)
在平面中，$A$在方向$x$上具有特征值$a_1$，在与$x$垂直的方向上具有特征值$a_0$。在极坐标下，$-\operatorname{div}(A \nabla u) = 0$是
$$ \frac{a_1}{r} \, \partial_r (r \, \partial_r u) + \frac{a_0}{r^2} \, \partial_{\theta\theta} u = 0 . $$
函数$u = r^\alpha \cos\theta$满足$a_1 \alpha^2 = a_0$，因此$\alpha = \sqrt{a_0 / a_1}$时也满足。它是$B_1$中的弱解（在类似情形下，@exr:ecz-corner-coefficients处理点$0$）。其梯度的大小为$r^{\alpha - 1}$。所以
$$ \nabla u \in L^p(B_1) \iff (1 - \alpha) \, p < 2 \iff p < \frac{2}{1 - \sqrt{a_0/a_1}} . $$ {#eq:ecz-meyers-limit}
对于$a_0 = 1$和$a_1 = 4$我们得到$u = r^{1/2} \cos\theta$，极限是$p = 4$。当$\frac{a_1}{a_0} \to \infty$时，极限趋近于$2$。当$\frac{a_1}{a_0} \to 1$时，它趋于无穷大。
:::

@fig:ecz-gehring显示了极限。在平面上，没有其他系数更差：对于对称矩阵，方程$\operatorname{div}(A \nabla u) = 0$的解在较小的球上，对小于@eq:ecz-meyers-limit中数值的所有$p$，其梯度都属于$L^p$。这由 Astala 关于拟共形映射的定理@astala1994得出，我们不加证明地陈述。对于$n \ge 3$，最佳指数尚不清楚。

::: figure fig:ecz-gehring {fig=n11-ecz-gehring width=0.95}
(a) 平面中$g = |x|^{-1/2}$的反赫尔德不等式两边：常数@eq:ecz-reverse-power随$q$的变化。对$q < 4$它是有限的，且每个这样的$q$之上都有余量。(b) @ex:ecz-radial的指数$2 / (1 - \sqrt{a_0/a_1})$随比值$a_1/a_0$的变化，及点$(4, 4)$。
:::

::: check chk:ecz-meyers
1. 赫尔德不等式对每个$g$给出了@eq:ecz-reverse的哪个方向？
2. 在@thm:ecz-meyers的证明中，对$n = 2$和$n = 3$分别计算$s$和$q$。
3. 设$g = |x|^{-a}$，取$n = 2$和$a = \frac12$。对$q = 2$和$q = 3$计算@eq:ecz-reverse-power中的常数。
4. 比值$\frac{a_1}{a_0}$取何值时，@eq:ecz-meyers-limit中的极限等于$3$？
:::
