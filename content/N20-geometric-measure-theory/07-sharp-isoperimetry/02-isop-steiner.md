---
title: 对称化
---

在第一章中，斯坦纳对称化将一个集合变为体积相同的对称集合。当时我们需要直径。现在我们研究周长。

把$\mathbb{R}^n$中的点写成$x = (z, t)$，其中$z \in \mathbb{R}^{n-1}$，$t \in \mathbb{R}$。设$E$可测且$|E| < \infty$。它在$z$上的*截面*为$E_z = \{ t : (z, t) \in E \}$，$v(z) = |E_z|$是该截面的长度。由Tonelli定理，$v$可测且$\int v = |E|$。沿方向$e_n$的对称化定义为
$$ E^s = \{ (z, t) : |t| < \tfrac12 v(z) \} . $$ {#eq:isop-symmetrization}
除去一个零测集后，它就是集合@def:hcov-steiner。换一个方向时，先把空间转动一下。@fig:isop-steiner展示了一个多边形沿若干方向对称化后的样子。

::: figure fig:isop-steiner {fig=n20-isop-steiner width=0.95}
一个多边形，以及沿随机方向分别对称化一次、两次和六次后的集合。虚线是最后一次对称化的轴。每次面积都不变，周长逐渐减小。
:::

## 各截面提供了什么信息

对光滑集合，周长是边界上单位法向量$\nu = (\nu', \nu_n)$的长度积分。把边界投影到$\mathbb{R}^{n-1}$上，$|\nu_n|$就变成$z$处边界点的个数。分量$\nu'$是$v$的变化。于是把这两个数合成一个向量测度。对$h \in L^1(\mathbb{R}^{n-1})$和$v \in BV(\mathbb{R}^{n-1})$，设$(h \, dz, Dv)$是$\mathbb{R}^{n-1}$上的测度，取值于$\mathbb{R} \times \mathbb{R}^{n-1}$，第一分量的密度为$h$，其余分量就是$Dv$。

::: lemma lem:isop-sections (周长与截面)
设$|E| < \infty$和$P(E) < \infty$，并设$N(z) \in [0, \infty]$为直线上面$E_z$的周长。那么$N$可测，$\int N \le P(E)$，且$v \in BV(\mathbb{R}^{n-1})$。此外：

1. 对于每一个开集 $W \subset \mathbb{R}^{n-1}$，我们有 $|(N \, dz, Dv)|(W) \le P(E; W \times \mathbb{R})$。
2. 集合$\{v > 0\}$有有限测度，且$P(E^s) \le |(2 \cdot 1_{\{v > 0\}} \, dz, Dv)|(\mathbb{R}^{n-1})$。
:::

::: proof
把$E$取成博雷尔集也可以，让$v < \infty$处处成立，因为可以去掉一个零测集。

*第1部分.* 满足$|\varphi| \le 1$的函数$\varphi \in C_c^1(\mathbb{R})$在范数$\sup |\varphi| + \sup |\varphi'|$下构成可分空间。设$\varphi_1 = 0, \varphi_2, \varphi_3, \dots$在其中稠密，并设$a_j(z) = \int_{E_z} \varphi_j' \, dt$。这些函数可测，且不超过$C_j v$，所以可积。因为$|E_z| < \infty$，导数的一致收敛就足以保证这些积分收敛。因此$N(z) = \sup_j a_j(z)$，且$N$可测。设$N_k = \max_{j \le k} a_j \ge 0$。存在互不相交的可测集$A_1, \dots, A_k$，其并为$\mathbb{R}^{n-1}$，使得在$A_j$上$N_k = a_j$。

取$\eta \in C_c^1(W)$与$Y \in C_c^1(W; \mathbb{R}^{n-1})$，结合$\eta \ge 0$和$\eta^2 + |Y|^2 \le 1$。令$g_j = 1_{A_j} * \rho_\varepsilon$。因此$g_j \ge 0$和$\sum_j g_j = 1$。令$\chi \in C_c^1(\mathbb{R})$，在$0 \le \chi \le 1$和$\chi = 1$上关于$[-1, 1]$。该域
$$ X(z, t) = \Big( \chi \big( \tfrac tR \big) Y(z) , \ \eta(z) \sum_{j \le k} g_j(z) \varphi_j(t) \Big) $$ {#eq:isop-test-field}
在$C_c^1(W \times \mathbb{R}; \mathbb{R}^n)$中，满足$|X| \le 1$。所以
$$ P(E; W \times \mathbb{R}) \ge \int_E \operatorname{div} X = \int_W \int_{E_z} \chi \big( \tfrac tR \big) \operatorname{div} Y \, dt \, dz + \int_W \eta \sum_{j \le k} g_j a_j \, dz . $$
设$R \to \infty$。然后令$\varepsilon \to 0$沿一个序列，使得$g_j \to 1_{A_j}$几乎处处成立，最后令$k \to \infty$。收敛定理给出
$$ P(E; W \times \mathbb{R}) \ge \int_W v \operatorname{div} Y \, dz + \int_W \eta N \, dz . $$ {#eq:isop-sections}
由$\eta = 0$可知$v \in BV(\mathbb{R}^{n-1})$，由$Y = 0$可知$\int N \le P(E)$。因此，@eq:isop-sections的右边是$(\eta, Y)$关于向量测度$\lambda = (N \, dz, -Dv)$的积分。由@eq:hcov-variation-sup知，数$|\lambda|(W)$是$\int \psi \cdot d\lambda$对所有满足$|\psi| \le 1$的$\psi \in C_c(W; \mathbb{R}^n)$取的上确界。若将$\psi$的第一个分量替换为其绝对值，则积分不会减少。光滑化使$\psi$变得光滑。因此，证明中的$(\eta, Y)$对给出整个上确界。故$|\lambda|(W) \le P(E; W \times \mathbb{R})$，且$|\lambda| = |(N \, dz, Dv)|$。

*第二部分.* 如果$0 < v(z) < \infty$，那么$E_z$与其补集都不是零测集。因此由@prop:fper-line得$N(z) \ge 2$，且$|\{v > 0\}| \le \frac12 P(E)$。写出$g = 1_{\{v > 0\}}$和$\lambda_2 = (2g \, dz, Dv)$。

首先，设$w \ge 0$是$\mathbb{R}^{n-1}$上有紧支集的利普希茨函数，并设$E_w = \{ |t| < \frac12 w(z) \}$。我们证明
$$ P(E_w) \le \int_{\{w > 0\}} \sqrt{4 + |\nabla w|^2} \, dz . $$ {#eq:isop-two-graphs}
设$X = (X', X_n) \in C_c^\infty(\mathbb{R}^n; \mathbb{R}^n)$，且$|X| \le 1$。场$I(z) = \int_{-w/2}^{w/2} X'(z, t) \, dt$是利普希茨的，且具有紧支集，因此$\int \operatorname{div} I = 0$。我们记$X^\pm$为$X$在$(z, \pm \frac12 w(z))$处的值。由移动端点积分的求导法则得
$$ \int_{E_w} \operatorname{div} X = \int_{\{w > 0\}} \Big( X_n^+ - X_n^- - \tfrac12 \nabla w \cdot (X'^+ + X'^-) \Big) \, dz . $$
两个符号各自的贡献至多为$\sqrt{1 + \frac14 |\nabla w|^2}$。这就证明了@eq:isop-two-graphs。

现在设$v_\varepsilon = v * \rho_\varepsilon$和$g_\varepsilon = g * \rho_\varepsilon$，并固定$\delta > 0$。光滑函数$v_\varepsilon$在无穷远处趋于$0$，因为$v$可积。所以$w = (v_\varepsilon - \delta)^+$是紧支集的利普希茨函数，且在$\{v_\varepsilon > \delta\}$上$\nabla w = \nabla v_\varepsilon$。函数$(2 g_\varepsilon, \nabla v_\varepsilon)$是$\lambda_2$的光滑化，因此其长度的积分至多为$|\lambda_2|(\mathbb{R}^{n-1})$。在$\{v_\varepsilon > \delta\}$上，从$g_\varepsilon$变为$1$至多增加$2(1 - g_\varepsilon) = 2(1 - g) + 2(g - g_\varepsilon)$。故
$$ P(E_w) \le |\lambda_2|(\mathbb{R}^{n-1}) + 2 \, |\{v_\varepsilon > \delta, \, v = 0\}| + 2 \int |g - g_\varepsilon| \, dz . $$
中间项至多为 $\frac2\delta \int |v_\varepsilon - v|$。因此对于 $\varepsilon \to 0$，最后两项趋于 $0$。$E_w \Delta E_{w'}$的体积为 $\int |w - w'|$。所以由 @prop:fper-semicontinuous可知，集合 $E_{(v - \delta)^+}$的周长至多为 $|\lambda_2|(\mathbb{R}^{n-1})$。设 $\delta \to 0$，再利用半连续性。
:::

## 该定理

::: theorem thm:isop-steiner (对称化与周长)
设$E \subset \mathbb{R}^n$可测，且$|E| < \infty$成立。则$|E^s| = |E|$和$P(E^s) \le P(E)$。若$P(E^s) = P(E) < \infty$成立，则对几乎每一个$z$，满足$v(z) > 0$的截面$E_z$是区间，至多相差一个零测集。
:::

::: proof
由托内利定理，体积相等。设$P(E) < \infty$。我们对每个分量的正部和负部使用勒贝格分解（@thm:radn-lebesgue-decomposition）。所以$Dv = p \, dz + \mu$，其中$p \in L^1(\mathbb{R}^{n-1}; \mathbb{R}^{n-1})$，且$\mu$是支集在零测集上的测度。对$h \in L^1$，这给出
$$ |(h \, dz, Dv)|(\mathbb{R}^{n-1}) = \int \sqrt{h^2 + |p|^2} \, dz + |\mu|(\mathbb{R}^{n-1}) . $$ {#eq:isop-variation-pair}
设$h_0 = 2 \cdot 1_{\{v > 0\}}$。我们有$N \ge h_0$，因为对$v(z) > 0$有$N(z) \ge 2$。所以由@lem:isop-sections和@eq:isop-variation-pair得
$$ P(E) - P(E^s) \ge \int \Big( \sqrt{N^2 + |p|^2} - \sqrt{h_0^2 + |p|^2} \Big) \, dz \ge 0 . $$ {#eq:isop-steiner-gap}
若$P(E) = P(E^s)$，则$N = 2$在$\{v > 0\}$上几乎处处成立。由@prop:fper-line可知，直线上周长为$2$且长度为有限正数的集合是一个区间，至多相差一个零测集。
:::

::: example ex:isop-kept-perimeter (周长可以保持不变)
设平面上的$E = ([0, 1] \times [0, 1]) \cup ([1, 2] \times [y, y + 2])$，其中$-1 \le y \le 0$，并作竖直方向的对称化。每条竖直线与$E$交于一段线段。水平边的总长度为$4$。竖直边的长度分别为$1$和$2$，两个矩形之间的落差为$|y| + |y + 2 - 1| = 1$。因此$P(E) = 8$。除边界外，集合$E^s$是$[0, 1] \times [-\frac12, \frac12]$与$[1, 2] \times [-1, 1]$的并，平移后正是情形$y = -\frac12$。所以$P(E^s) = 8$也成立。对于$y = 0$，集合$E$呈字母 L 的形状，且没有水平对称轴。

对于$y = \frac12$，落差给出$\frac12 + \frac32 = 2$，所以$P(E) = 9$。所有截面都是线段，周长仍降到$8$。所以@thm:isop-steiner的条件是等号成立的必要条件，但不充分。
:::

顶点为$(0, 0)$、$(1, 0)$和$(0, 1)$的直角三角形周长为$2 + \sqrt2 = 3.414$。其竖直对称化是顶点为$(0, \pm\frac12)$和$(1, 0)$的三角形，周长为$1 + \sqrt5 = 3.236$。面积相同的圆盘周长为$\sqrt{2\pi} = 2.507$。所以一次对称化得到了更好的集合，但并不会一下子得到最好的集合。

::: check chk:isop-steiner
1. 两个半径为$1$的不相交圆盘一个在另一个上方。哪个数是$N(z)$？$E^s$的周长是多少？
2. 相同的两个圆盘相邻放置，且投影不相交。$E^s$是什么？
3. @lem:isop-sections第 2 部分的证明在哪里用到了$\{v > 0\}$具有有限测度？
:::
