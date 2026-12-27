---
title: 小的超出量蕴含光滑
---

一个极小化点的边界在什么时候于某点附近是利普希茨函数的图像？第10章对变分给出了答案：阿拉德定理。它要求倾斜超出量小，且质量接近一个平面的面积。对极小化点，如果我们用法向量来度量倾斜，第二个条件可由第一个条件推出。

::: definition def:mnsr-regular (正规点与奇点) {lean="none: Mathlib has no sets of finite perimeter"}
设$E$是$U$中的极小化点。点$x \in U \cap \partial E$称为*正则点*，如果它有一个邻域，在其中$\partial E$是$C^\infty$类的超曲面，且$E$是它的一侧。正则点构成集合$\operatorname{reg}(E)$。**极小化点$E$的奇点集**是
$$ \operatorname{sing}(E) = (U \cap \partial E) \setminus \operatorname{reg}(E) . $$ {#eq:mnsr-singular-set}
:::

集合$\operatorname{reg}(E)$在$U \cap \partial E$中是开集，因此$\operatorname{sing}(E)$在$U$中是闭集。由@thm:mnsr-lipschitz-smooth可知，只要$\partial E$在$x$附近是$C^1$类的超曲面，或在某个方向上是一个利普希茨函数的图像，就足以成为正则点。

## 边界是驻定变分

::: lemma lem:mnsr-varifold (极小化点的变分) {lean="none: Mathlib has no varifolds"}
设$E$是$U$中的极小化点。则$V_E = \mathbf{v}(\partial^*E)$是$U$中重数为$1$的整变分。其权重为$|D1_E|$，支撑为$U \cap \partial E$，且它是驻定的。
:::

::: proof
由@thm:fper-degiorgi可知，集合$\partial^*E$是$(n-1)$-可求长的，且$|D1_E| = \mathcal{H}^{n-1} \llcorner \partial^*E$在$U$的紧子集上是有限的。这是第一个结论，而@eq:mnsr-boundary给出其支撑。

设$X \in C_c^1(U; \mathbb{R}^n)$的支撑包含在紧集$K$中，且设$\varphi_t(x) = x + t X(x)$如@thm:vrfd-first-variation所述。设$F = \varphi_t(E)$。集合$E$与$F$在$K$之外一致。若函数$u_h$在开集$W$中按@thm:fper-approximation的方式逼近$1_E$，且$K \subset W \Subset U$，则$u_h \circ \varphi_t^{-1} \to 1_F$具有有界总变差。因此$F$在$W$中具有有限周长，且是竞争集。$\varphi_t$及其逆在$K$上是利普希茨的。因此，一点对$E$的密度为$0$当且仅当其像对$F$的密度为$0$，补集也如此。故$\varphi_t(U \cap \partial^eE) = U \cap \partial^eF$。由@thm:fper-federer，除$\mathcal{H}^{n-1}$的一个零测集外有$\partial^*F = \varphi_t(\partial^*E)$，而@prop:vrfd-image给出$(\varphi_t)_\# V_E = V_F$。现在
$$ \lVert (\varphi_t)_\# V_E \rVert(K) = P(F; K) \ge P(E; K) = \lVert V_E \rVert(K) \qquad \text{for all small } |t| . $$ {#eq:mnsr-stationary}
左边在$t = 0$处取得最小值，因此其导数$\delta V_E(X)$为$0$。
:::

我们只用到了形如$\varphi_t(E)$的竞争集。从角上切一刀并不属于这种形式。因此驻定边界不一定是极小化点：对于@ex:mnsr-cross的十字形，其变分由@ex:vrfd-rays可知是驻定的。

## 两种超出量

设$E$是$U$中的极小化点，$B(x, r) \Subset U$，且设$\nu$为单位向量。*有向超出量*是
$$ \mathbf{e}(E; x, r, \nu) = r^{1-n} \int_{B(x, r)} |\nu_E - \nu|^2 \, d|D1_E| . $$ {#eq:mnsr-excess}
它在伸缩下不变：$\mathbf{e}(E_{x,r}; 0, 1, \nu) = \mathbf{e}(E; x, r, \nu)$。把它与@def:vrfd-excess的倾斜超出量作比较。对于平面$S = \nu_E^\perp$和$T = \nu^\perp$以及$c = \nu_E \cdot \nu$，有$P_S - P_T = \nu \nu^T - \nu_E \nu_E^T$，并且
$$ |P_S - P_T|^2 = 2 (1 - c^2) = (1 + c) \, |\nu_E - \nu|^2 \le 2 |\nu_E - \nu|^2 . $$ {#eq:mnsr-tilt}
反方向没有界。当$\nu_E = -\nu$时，左边为$0$，且$|\nu_E - \nu|^2 = 4$。在$\{ 0 < x_n < d \}$中，每块薄板的倾斜超出量为$0$，且当$r \gg d$时，其变分的质量接近两个平面。有向超出量能看出两个法向量方向相反。因此小的有向超出量排除了薄板，也排除了错误的质量。

::: lemma lem:mnsr-mass (小的超出量确定质量) {lean="none: Mathlib has no sets of finite perimeter"}
对于每一个$\delta > 0$，都存在一个$\varepsilon > 0$，它仅依赖于$n$和$\delta$，且具有如下性质：设$E$是$B(x, r)$中的极小值点，满足$x \in \partial E$和$\mathbf{e}(E; x, r, \nu) \le \varepsilon$，其中$\nu$为某个单位向量。则$P(E; B(x, \frac r2)) \le (1 + \delta) \, \omega_{n-1} (\frac r2)^{n-1}$。
:::

::: proof
我们可以取$x = 0$和$r = 1$，经过旋转后，总是可以取同一个$\nu$。假设对于某个$\delta$，该命题不成立。那么在$B = B(0, 1)$中存在极小值点$E_j$，满足$0 \in \partial E_j$和
$$ \int_B |\nu_{E_j} - \nu|^2 \, d|D1_{E_j}| \le \tfrac1j , \qquad P(E_j; B(0, \tfrac12)) > (1 + \delta) \, \omega_{n-1} 2^{1-n} . $$
由@thm:mnsr-compactness可知，子列收敛于$B$中的极小化点$E$，且满足$0 \in \partial E$。设$\varphi \in C_c(B)$和$\varphi \ge 0$。由于$D1_E = -\nu_E |D1_E|$，我们有
$$ \int \varphi \, |\nu_E - \nu|^2 \, d|D1_E| = 2 \int \varphi \, d|D1_E| + 2 \nu \cdot \int \varphi \, dD1_E . $$ {#eq:mnsr-excess-measure}
右边对于@thm:mnsr-compactness中的两个弱*收敛都是连续的。因此$|D1_E|$的极限满足左边为$0$，且$\nu_E = \nu$几乎处处成立。

令$\rho_h$为支撑在$B(0, h)$中的磨光核。在$B(0, 1 - h)$中，函数$v = 1_E * \rho_h$的梯度为$-\nu \, (\rho_h * |D1_E|)$。所以$v$只依赖$y \cdot \nu$，并且关于它不增。对$h \to 0$，$B$中的$1_E$几乎处处也是如此。取值形如$0$和$1$的函数，是关于$y \cdot \nu < a$和$y \cdot \nu > a$的$1$与$0$。因为$0 \in \partial E$，有$a = 0$，而且$E \cap B$是半圆。集合$\nu^\perp \cap \partial B(0, \frac12)$是$\mathcal{H}^{n-1}$-零集。由@thm:mnsr-compactness的第 3 部分，得$P(E_j; B(0, \frac12)) \to \omega_{n-1} 2^{1-n}$，矛盾。
:::

## 定理

::: theorem thm:mnsr-epsilon (ε-正则性定理) {lean="none: Mathlib has no sets of finite perimeter"}
存在一个数$\varepsilon(n) > 0$，具有如下性质：设$E$是$U$中的极小值点，设$x \in \partial E$和$B(x, r) \Subset U$。若
$$ \mathbf{e}(E; x, r, \nu) \le \varepsilon(n) $$ {#eq:mnsr-small-excess}
对于某个单位向量$\nu$成立，则$x$是正则点。更精确地说，在柱面
$$ Z = \{ x + z + t\nu : z \in \nu^\perp, \, |z| < \tfrac r8 , \, |t| < \tfrac r8 \} $$ {#eq:mnsr-cylinder}
集合$E$直到一个零测集为止都是$\{ t < f(z) \}$，即某个$C^\infty$类函数$f$的图像下方的部分。
:::

这是一个**ε-正则性定理**：一个尺度不变的数量在一个球内很小，那么该对象在一个更小的球内是光滑的。

::: proof
取$\alpha = \frac12$和$m = n - 1$于@thm:vrfd-allard中，令$\delta$为其常数。令$\varepsilon(n)$小于对此$\delta$而言的@lem:mnsr-mass的最小值，且小于$2^{-n} \delta$，也小于$8^{1-n} \omega_{n-1}$。我们检验@thm:vrfd-allard对于球$B(x, \frac r2)$中的$V_E$的假设。由@lem:mnsr-varifold可知，该变分核是整的且是驻定的，因此$\Lambda = 0$，且$x$在其权重的支撑中。质量的界为@lem:mnsr-mass。由@eq:mnsr-tilt可知，关于$T = \nu^\perp$的倾斜超额至多为
$$ \big( \tfrac r2 \big)^{1-n} \int_{B(x, r/2)} 2 |\nu_E - \nu|^2 \, d|D1_E| \le 2^n \, \mathbf{e}(E; x, r, \nu) \le \delta . $$
所以$\partial E \cap Z$是定义在$\nu^\perp$中半径为$\frac r8$的圆盘上的$C^{1,1/2}$类函数$f$的图像。界@eq:vrfd-allard-bound表明$f$是利普希茨连续的。由@thm:mnsr-lipschitz-smooth可知，$f$属于$C^\infty$类，而$E$是该图像的一侧。

还需确定是哪一侧。若$E$是$\{ t > f(z) \}$这一侧，则图像上$\nu_E \cdot \nu < 0$且$|\nu_E - \nu|^2 > 2$。该图像的面积为至少$\omega_{n-1} (\frac r8)^{n-1}$，且$Z \subset B(x, r)$。所以$\mathbf{e}(E; x, r, \nu) > 2 \cdot 8^{1-n} \omega_{n-1} > \varepsilon(n)$，矛盾。
:::

::: corollary cor:mnsr-reduced-regular (几乎处处正则) {lean="none: Mathlib has no sets of finite perimeter"}
设$E$是$U$中的极小值点。则$\operatorname{reg}(E) = \partial^*E$。奇点集在$U$中是闭集，且$\mathcal{H}^{n-1}(\operatorname{sing}(E)) = 0$。
:::

::: proof
设$x \in \partial^*E$和$\nu = \nu_E(x)$。由@eq:fper-excess可知，$|\nu_E - \nu|^2$在$\overline{B}(x, r)$上的平均值趋于$0$，且$r^{1-n} P(E; B(x, r))$被@prop:mnsr-density所界定。因此$\mathbf{e}(E; x, r, \nu) \to 0$，且由@thm:mnsr-epsilon可知$x$是正则的。反之，设$x$是正则的。在$x$附近，由@prop:fper-lipschitz可知，法向量是光滑超曲面上的连续函数，所以极限@eq:fper-normal-limit存在且长度为$1$。最后一点是@cor:mnsr-boundary。
:::

所以，在$x$处按测度意义下的法向量使边界在$x$附近变得光滑。@fig:mnsr-blowup展示了超额量如何下降。

::: figure fig:mnsr-blowup {fig=n20-mnsr-blowup width=0.95}
在正则点处，集合的边界按因子$1$、$4$和$16$放大后的图像。该曲线是 Scherk 曲面的一个截面。在半径为$1$的圆盘内，该截面的有向超额从一幅图到下一幅图约下降为原来的$16$。
:::

::: pitfall pit:mnsr-one-ball (该点必须位于边界上)
该定理要求$x \in \partial E$。若$B(x, r)$内不含$\partial E$中的点，则超额量为$0$，且不存在图像。在$B(x, r)$中一点处对超额量的界，只能保证$x$附近存在正则点。对于$B(x, r)$内的另一点$x' \in \partial E$，我们需要以$x'$为中心的球内的超额量。对于$|x' - x| < \frac r2$，它为$\mathbf{e}(E; x', \frac r2, \nu) \le 2^{n-1} \, \mathbf{e}(E; x, r, \nu)$。
:::

::: check chk:mnsr-epsilon
1. 计算半空间$\{ y \cdot \nu' < 0 \}$相对于$\nu$在球$B(0, 1)$中的定向过剩量。它在什么情况下是$0$？
2. @ex:mnsr-cross中十字的边界是一个驻定变分核，几乎处处的重数为$1$。在$0$处，@thm:vrfd-allard的哪一条假设不成立？
3. @lem:mnsr-mass 的证明是否给出了 $\varepsilon$ 的值？
:::
