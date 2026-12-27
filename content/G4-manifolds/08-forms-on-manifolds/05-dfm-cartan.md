---
title: 嘉当公式
---

球面的旋转会将一个小单元移动到一个面积相同的单元。沿着经线向北极推移每个点的流动会压缩这些单元。@fig:dfm-cartan展示了这两种情况。第七章通过李导数来测量这类变化：当一个张量场在流的作用下保持不变时，其李导数为$0$（@thm:tlie-invariance）。对于微分形式，李导数在$d$和$i_X$中有公式表达，且其中不含流。

::: figure fig:dfm-cartan {fig=g4-dfm-cartan width=1.0}
$S^2$上的两种流与面积形式$\omega$。(a) 旋转场$X = -y \, \partial_x + x \, \partial_y$把经度区间为$[-0.3, 0.2]$、纬度区间为$[0.1, 0.6]$的网格单元，变成旋转了角度$1.2$的网格单元。两个单元面积相同，且$\mathcal{L}_X \omega = 0$。(b) 高度$z$的梯度场$Y$使每一点沿其经线向上移动。它的流把赤道上经度区间为$[0.4, 0.9]$、纬度区间为$[-0.25, 0.25]$的网格单元，在时刻$t = 1.2$变成朝向北极的网格单元。面积缩小：在赤道上的一点，因子为$\operatorname{sech}^2 t$，在$t = 1.2$时为$0.305$，且$\mathcal{L}_Y \omega = -2z \, \omega$。
:::

## 微分形式的李导数

设$X$是定义在$M$上的向量场，其流为$\theta$。第七章定义了协变张量场$A$的李导数为$(\mathcal{L}_X A)_p = \frac{d}{dt}\big|_{t=0} (\theta_t^* A)_p$（@def:tlie-lie-derivative）。对于一个$k$-形式$\omega$，每个$\theta_t^*\omega$都是一个$k$-形式，由@def:dfm-pullback得出。在$p$处的交错张量构成一个子空间，曲线在该子空间中的导数仍留在其中。因此，$\mathcal{L}_X \omega$仍然是一个$k$-形式。它有三条规则，适用于形式$\alpha \in \Omega^k(M)$和$\beta$。

1. 函数$f$的$\mathcal{L}_X f = Xf$。
2. $\mathcal{L}_X(\alpha \wedge \beta) = \mathcal{L}_X \alpha \wedge \beta + \alpha \wedge \mathcal{L}_X \beta$.
3. $\mathcal{L}_X(d\alpha) = d(\mathcal{L}_X \alpha)$.

规则1是@eq:tlie-lie-function。对于规则2，由@sec:dfm-pullback中的规则2得$\theta_t^*(\alpha \wedge \beta) = \theta_t^*\alpha \wedge \theta_t^*\beta$，且楔积是双线性的，因此$t$中的导数遵循乘积法则。对于规则3，由@thm:dfm-pullback-d得$\theta_t^*(d\alpha) = d(\theta_t^*\alpha)$。在局部坐标系中，$\theta_t^*\alpha$的分量在$(t, x)$中是光滑的，因此$t$在$0$处的导数与构成$d$的$x$中的偏导数可交换。

这些规则在图表中计算$\mathcal{L}_X$。根据规则3，$\mathcal{L}_X(dx^i) = d(Xx^i) = dX^i$。根据规则1和规则2，
$$ \mathcal{L}_X\big( f \, dx^{i_1} \wedge \dots \wedge dx^{i_k} \big) = (Xf) \, dx^{i_1} \wedge \dots \wedge dx^{i_k} + \sum_{r=1}^k f \, dx^{i_1} \wedge \dots \wedge dX^{i_r} \wedge \dots \wedge dx^{i_k} . $$ {#eq:dfm-lie-coordinates}
这是@alg:dfm-d的第三步。

## 嘉当公式

另一个具有相同三条规则的算子是由$d$和内积构成的。

::: theorem thm:dfm-cartan (嘉当公式) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
对于向量场$X$和在$M$上的形式$\omega$，
$$ \mathcal{L}_X \omega = d(i_X \omega) + i_X(d\omega) . $$ {#eq:dfm-cartan}
:::

这个恒等式是**Cartan公式**。在函数$f$上，它表示为$\mathcal{L}_X f = i_X(df) = df(X) = Xf$，因为$i_X f = 0$。在$1$形式$\omega$上，它表示为$(\mathcal{L}_X \omega)(Y) = Y(\omega(X)) + d\omega(X, Y)$。利用@eq:dfm-invariant-formula，可得$X(\omega(Y)) - \omega([X, Y])$，即第7章的@eq:tlie-lie-formula公式，用于$k = 1$。

::: proof
设 $P = d \, i_X + i_X \, d$。我们证明 $P$具有 $\mathcal{L}_X$的三条规则。规则1由上述计算得出。对于规则3，$d^2 = 0$给出 $P d\alpha = d \, i_X \, d\alpha = d P\alpha$。对于规则2，设 $\alpha$的次数为 $k$。由 @eq:dfm-interior-antiderivation及 @thm:dfm-exterior-derivative的性质2，
$$ d \, i_X(\alpha \wedge \beta) = d(i_X\alpha) \wedge \beta + (-1)^{k-1} i_X\alpha \wedge d\beta + (-1)^k d\alpha \wedge i_X\beta + \alpha \wedge d(i_X\beta) , $$
$$ i_X \, d(\alpha \wedge \beta) = i_X(d\alpha) \wedge \beta + (-1)^{k+1} d\alpha \wedge i_X\beta + (-1)^k i_X\alpha \wedge d\beta + \alpha \wedge i_X(d\beta) . $$
在求和中，中间项成对抵消，且$P(\alpha \wedge \beta) = P\alpha \wedge \beta + \alpha \wedge P\beta$。

$P$和$\mathcal{L}_X$都是局部的，因为$d$、$i_X$以及$p$附近的流只取决于$p$附近的形式。在坐标图$(U, (x^i))$中固定$p$，其中$\omega = \sum_I \omega_I \, dx^I$，并取一个隆起函数$\psi$，它在$p$附近等于$1$，支撑集包含在$U$中，如同@thm:dfm-exterior-derivative的证明中那样。在$p$附近，$\omega$等于整体形式$\tilde{\omega} = \sum_I (\psi \omega_I) \, d(\psi x^{i_1}) \wedge \dots \wedge d(\psi x^{i_k})$，它是形如下式的各项之和。对于由全局函数$f$和$g^j$构成的形式$f \, dg^1 \wedge \dots \wedge dg^k$，规则 1 到 3 给出$P$和$\mathcal{L}_X$的相同值，
$$ (Xf) \, dg^1 \wedge \dots \wedge dg^k + \sum_{r=1}^{k} f \, dg^1 \wedge \dots \wedge d(Xg^r) \wedge \dots \wedge dg^k . $$
所以$P\tilde{\omega} = \mathcal{L}_X \tilde{\omega}$，且由局部性$(P\omega)_p = (\mathcal{L}_X \omega)_p$。所以$P = \mathcal{L}_X$。
:::

该程序包在$\mathbb{R}^4$上次数从$0$到$4$的$100$个随机形式上检验@eq:dfm-cartan，所用的是随机多项式场。其中的$\mathcal{L}_X$来自@eq:dfm-lie-coordinates，所以测试比较的是两次独立的计算。同一测试还确认了规则 3。

## 旋转保持面积微元

设$X = (-y, x, 0)$为$S^2$（@ex:vff-sphere-rotation）的旋转场，$\omega$为面积形式。在$\mathbb{R}^3$上，@eq:dfm-interior-covectors给出
$$ i_X \Phi = -xz \, dx - yz \, dy + (x^2 + y^2) \, dz . $$
在$S^2$的切空间上，$x \, dx + y \, dy + z \, dz = \frac12 d(x^2 + y^2 + z^2) = 0$有定义。所以$-z(x \, dx + y \, dy) = z^2 \, dz$那里也有。
$$ i_X \omega = (x^2 + y^2 + z^2) \, dz = dz . $$ {#eq:dfm-rotation-interior}
则卡塔兰公式给出$\mathcal{L}_X \omega = d(dz) + i_X(d\omega) = 0$，因为在曲面上$d\omega = 0$成立。由@thm:tlie-invariance可知，旋转保持$\omega$，如图@fig:dfm-cartan(a)所示。在$\mathbb{R}^3$中，对$\Phi$同样成立，但公式中的两项均有所贡献。第一项是$d(i_X \Phi) = 3x \, dx \wedge dz + 3y \, dy \wedge dz$。第二项是$i_X(d\Phi) = 3 \, i_X \mathrm{vol} = -3x \, dx \wedge dz - 3y \, dy \wedge dz$，由@eq:dfm-d-phi得来。二者相互抵消，从而得到$\mathcal{L}_X \Phi = 0$，这与包装结果一致。

高度$z$（@prop:tlie-gradient-height）的梯度场$Y = e_3 - z \, p$表现不同。其值$\omega(Y, w) = \det(p, e_3 - zp, w) = \det(p, e_3, w) = (p \times e_3) \cdot w$，所以
$$ i_Y \omega = y \, dx - x \, dy , \qquad \mathcal{L}_Y \omega = d(y \, dx - x \, dy) = -2 \, dx \wedge dy = -2z \, \omega . $$ {#eq:dfm-gradient-lie}
最后一步是$dx \wedge dy(v, w) = e_3 \cdot (v \times w)$，以及对切向量的$v \times w = \omega(v, w) \, p$，因此得到$dx \wedge dy = z \, \omega$在$S^2$上成立。速率$-2z$在北半部为负，流动使细胞被挤压。起始于赤道的一点沿流动方向有$z(t) = \tanh t$。其附近区域面积缩小了$\exp\big( -\int_0^t 2\tanh s \, ds \big) = \operatorname{sech}^2 t$，如图(b)所示。

## 保持体积的流动

在$\mathbb{R}^n$上定义$\mathrm{vol} = dx^1 \wedge \dots \wedge dx^n$。对于一个向量场$X$，@eq:dfm-interior-covectors给出
$$ i_X \mathrm{vol} = \sum_{i=1}^n (-1)^{i-1} X^i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n . $$

::: proposition prop:dfm-divergence-free (散度与体积) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
对于定义在$\mathbb{R}^n$上的向量场$X$，有$\mathcal{L}_X \mathrm{vol} = (\operatorname{div} X) \, \mathrm{vol}$。因此，向量场$X$的流保持体积形式当且仅当$\operatorname{div} X = 0$。
:::

::: proof
由Cartan公式及$d \, \mathrm{vol} = 0$，得$\mathcal{L}_X \mathrm{vol} = d(i_X \mathrm{vol})$。在$d\big( X^i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n \big)$中，仅$dX^i$的项$\partial_i X^i \, dx^i$存活。将$dx^i$移至其位置需耗费$i - 1$次交换，抵消符号$(-1)^{i-1}$。因此得$d(i_X \mathrm{vol}) = \sum_i \partial_i X^i \, \mathrm{vol}$。第二个结论是@thm:tlie-invariance。
:::

在$\mathbb{R}^3$上，$i_X \mathrm{vol}$是$\Phi_X$的通量形式，该命题是@prop:dfm-grad-curl-div的第三个公式。场$G = (yz, x^2 z, xy)$具有$\operatorname{div} G = 0$，包络确认了$\mathcal{L}_G \mathrm{vol} = 0$来自@eq:dfm-lie-coordinates。N2将$\operatorname{div} X$解读为流动扩散的速率，该命题使这一解读精确。

::: check chk:dfm-cartan
1. 用Cartan公式计算$\mathcal{L}_X(dx \wedge dy)$在$\mathbb{R}^2$上的值，针对$X = x \, \partial_x$。对照流$\theta_t(x, y) = (e^t x, y)$进行验证。
2. 流量$X = (x, -y, 0)$是否保持体积$\mathbb{R}^3$？以及流量$(x, y, z)$呢？
3. 证明当$\omega$是闭形式时，$\mathcal{L}_X \omega$是恰当形式。
:::
