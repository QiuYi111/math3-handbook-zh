---
title: 答案与解法
---

## 自我检验

::: answer chk:drc-definition
1. 一个不相交并集上的微分形式是一对形式，每部分一个。所以 $H^0 \cong \mathbb{R}^2$，每个连通分支一个常数。$H^1 \cong H^1(\mathbb{R}) \oplus H^1(S^1) = 0 \oplus \mathbb{R} = \mathbb{R}$由 @ex:drc-line 和 @prop:drc-circle 得出。
2. 是的。$\eta - \omega = d(\cos\theta)$是精确的。乘积$[\omega] \wedge [\eta]$是流形维数为$1$上的一个$2$-形式的类，因此它是$0$。
3. $F^*d\theta = d(3\theta) = 3 \, d\theta$，所以 $F^*[d\theta] = 3[d\theta]$。
:::

::: answer chk:drc-homotopy
1. $\mathbb{R}^n$以及每个开球都是星形的。由@thm:drc-poincare-lemma、$H^0 \cong \mathbb{R}$和$H^k = 0$可知$k \ge 1$。
2. 设$i \colon S^2 \to \mathbb{R}^3 \setminus \{0\}$为包含映射，并令$r(x) = x / |x|$。则$r \circ i = \mathrm{id}$，且$H(x, t) = (1 - h(t))x + h(t) \, x/|x|$（其中$h$是@eq:pou-step的步长）是从$\mathrm{id}$到$i \circ r$且避开$0$的同伦。由@thm:drc-homotopy-invariance知，$i^*$是同构。形式$(x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy) / |x|^3$是闭形式，并限制为面积形式。
3. $i_{\partial_t}(t \, dt \wedge dx) = t \, dx$，所以$K\omega = \int_0^1 t \, dt \; dx = \frac{1}{2} dx$。作为对@eq:drc-homotopy-formula的检验：$d\omega = 0$，$dK\omega = 0$，$i_1^*\omega = i_0^*\omega = 0$，因为$dt$拉回到$0$。
:::

::: answer chk:drc-mayer-vietoris
1. 设$\sigma$为$s_A$在$A$上的值，以及$s_B$在$B$上的值。逆时针方向，$\rho_U$从$0$上升到$1$历时$A$，再从$1$下降到$0$历时$B$。因此$\int_{S^1} \delta[\sigma] = s_A - s_B$。由于积分在$H^1(S^1)$上是同构的，$\delta$的核是常数$s_A = s_B$。这些是$H^0(U) \oplus H^0(V)$的像。
2. 然后 $U \cap V = \emptyset$，它的所有群都是 $0$，该序列对每个 $k$ 给出 $H^k(M) \cong H^k(U) \oplus H^k(V)$。
3. 设 $p \in U \setminus V$。则 $p \notin \operatorname{supp}\rho_V$为闭集，因此 $\rho_V\sigma$在 $p$附近是 $0$的，且通过 $0$的延拓是光滑的。函数 $\rho_U$在 $p$附近是 $1$的，因此 $\rho_U\sigma$在该处不趋于 $0$，且 $\sigma$在 $p$处未定义。
:::

::: answer chk:drc-spheres-tori
1. $\mathbb{R}^3 \setminus \{0\}$具有与$S^2$相同的群（@chk:drc-homotopy）：$\mathbb{R}, 0, \mathbb{R}$。径向映射$x \mapsto x / |x|$把去掉了球心的闭球形变收缩到它的边界球面上，所以它具有相同的群。
2. 由@eq:drc-kunneth可知，乘积的贝蒂数是多项式$\sum_k b_k t^k$乘积的系数。取$t = -1$时，这给出$\chi(M \times N) = \chi(M)\chi(N)$。因此$\chi(T^3) = 0$和$\chi(S^2 \times S^2) = 4$。
3. $d(\cos\theta \, d\theta) = -\sin\theta \, d\theta \wedge d\theta = 0$和$d(3 \, d\varphi) = 0$。由于$\cos\theta \, d\theta = d(\sin\theta)$，$[\omega] = 0 \cdot [d\theta] + 3[d\varphi]$。周期$\int_a \omega = 0$和$\int_b \omega = 6\pi$在@prop:drc-torus中得到相同结果。
:::

::: answer chk:drc-projective
1. 不能。$a^*$改变$x$、$dy$和$dz$的符号，所以$a^*(x \, dy \wedge dz) = -x \, dy \wedge dz$；其他项也是如此。因此$a^*\sigma = -\sigma$，这正是@prop:drc-projective对$n = 2$所要求的。
2. $\mathbb{R}P^4$的贝蒂数为$1, 0, 0, 0, 0$，$\chi = 1$。$\mathbb{R}P^5$的贝蒂数为$1, 0, 0, 0, 0, 1$，$\chi = 0$。
3. $S^1 \times \mathbb{R}P^2$是紧致连通的，维数为$3$。它不可定向：若它有定向，再加上$S^1$的定向，就会使$\mathbb{R}P^2$可定向，且当$(\partial_\theta, v, w)$为正时$(v, w)$为正。因此由@thm:drc-top-cohomology的第2部分得$H^3 = 0$。
:::

::: answer chk:drc-degree
1. 在$S^1$上，$\bar{z} = z^{-1}$，所以该映射是$z \mapsto z^{-1}$，其提升为$\theta \mapsto -\theta$。度数为$-1$。
2. 若$w$不在像中，则$w$是正则值且无原像，且@prop:drc-degree-count给出$\deg F = 0$。在$S^1$上，具有提升$\theta \mapsto 2\pi \sin\theta$的映射的度为$0$，因为该提升是周期性的。它是满射的，因为该提升取遍$[-2\pi, 2\pi]$中的所有值。
3. 对于单位球面，$N$是恒等式，次数为$1$。作为检验，$K = 1$和$\int K \, dA = 4\pi = \operatorname{Vol}(S^2)$。
:::

::: answer chk:drc-de-rham-theorem
1. 在$a$上，$\varphi$是常数，且$\int_0^{2\pi} (2 + \cos\theta) \, d\theta = 4\pi$。在$b$上，$\int_0^{2\pi} -d\varphi = -2\pi$。在$a + b$上，积分是$4\pi - 2\pi = 2\pi$。
2. 交集是$S^2$去掉两个极点，是一个环带。它的$H^1$是$\mathbb{R}$，因此它不与$\mathbb{R}^2$微分同胚。
3. 由@prop:drc-poincare-duality、$b_3 = b_1 = 0$和$b_4 = b_0 = 1$可得，所以$\chi = 1 - 0 + 5 - 0 + 1 = 7$。
:::

::: answer chk:drc-link-g3
1. $\chi = 1 - 1 + 0 = 0$，所以$16 - 48 + F = 0$和$F = 32$。作为检验，每个三角形有$3$条边，每条边属于$2$个三角形，因此$3F = 2E = 96$。
2. $\chi(\Sigma_3) = -4$，所以由@eq:drc-gauss-map-degree可知$\deg N = \frac{1}{2}\chi = -2$。
3. $\int_{T^2} K \, dA = 2\pi\chi(T^2) = 0$。由@prop:drc-torus可知，这就证明了@thm:drc-top-cohomology第1部分中$T^2$的单射性：该类是$0$，所以$K \, dA$是恰当的。外部的正曲率与内部的负曲率相互抵消。
:::

## 练习题

::: solution exr:drc-two-circles
$H^0 \cong \mathbb{R}^2$，其基为这样的函数：在一个圆上$1$，在另一个圆上$0$。一个$1$形式是一对$1$形式，所以由@prop:drc-circle可知$H^1 \cong H^1(S^1) \oplus H^1(S^1) \cong \mathbb{R}^2$。一组基是$(d\theta, 0)$的类和$(0, d\theta)$的类。
:::

::: solution exr:drc-winding-twice
局部地$\theta \circ \gamma(t) = 2t + c$，所以$\gamma^* d\theta = 2 \, dt$和$\int_\gamma d\theta = 4\pi$。这两个半段$[0, \pi]$和$[\pi, 2\pi]$都是单位圆的保向重新参数化。所以$\int_\gamma \omega = 2\int_{S^1} \omega = 2$。
:::

::: solution exr:drc-circle-cube
$F$的提升是$\theta \mapsto 3\theta$，所以$F^*d\theta = 3 \, d\theta$和$\int_{S^1} F^*d\theta = 6\pi = 3 \int_{S^1} d\theta$。因此$\deg F = 3$。$1$的原像是三个单位立方根。在每个点上提升的导数为$3 > 0$，所以每个点计数为$+1$，总和为$3$。
:::

::: solution exr:drc-punctured-plane
1. $P^*\omega$是闭的，因为$d$与拉回可交换（@thm:dfm-pullback-d）。半平面$(0, \infty) \times \mathbb{R}$是凸的，因此关于$(1, 0)$呈星形；由@thm:drc-poincare-lemma可知$P^*\omega = dg$，其中原函数@eq:drc-ray-primitive以$(1, 0)$为中心。
2. 设 $\tau(r, t) = (r, t + 2\pi)$。由于 $P \circ \tau = P$，故 $d(g \circ \tau) = \tau^*P^*\omega = P^*\omega = dg$。因此 $g \circ \tau - g$在连通半平面内为常数。在 $r = 1$处其值为 $\int_0^{2\pi} \frac{\partial g}{\partial t}(1, t) \, dt = \int_{S^1} \omega = 0$。所以 $f(P(r, t)) = g(r, t)$定义了一个函数 $f$。该函数光滑，因为 $P$是局部微分同胚，且 $P^*(df) = dg = P^*\omega$给出 $df = \omega$。
3. 映射$[\omega] \mapsto \int_{S^1} \omega$是良定义的，因为恰当形式在闭曲线上的积分为$0$（@prop:stk-exact-zero）。它是线性的，且是满射，因为$d\theta$的积分是$2\pi$。第1和第2部分表明其核是$0$。
:::

::: solution exr:drc-antipodal-s2
1. 如同@chk:drc-projective，$a^*\sigma = -\sigma$。形式$\sigma$是$S^2$的面积微元，具有$\int_{S^2} \sigma = 4\pi \ne 0$。因此$\int a^*\sigma = -\int \sigma$和$\deg a = -1$。
2. $(0, 0, 1)$的唯一原像是$p = (0, 0, -1)$，且$da_p = -\mathrm{id}$。当$(n(p), u, v)$在$\mathbb{R}^3$中为正时，基$(u, v)$是$T_pS^2$的正基，其中$n$是外法向量。现在$n(-p) = -n(p)$，所以三元组$\big(n(-p), -u, -v\big)$是将$-\mathrm{id}_{\mathbb{R}^3}$作用于$(n(p), u, v)$所得。其行列式的符号为$(-1)^3 = -1$。所以$a$在$p$处反转定向，且$\deg a = -1$。
:::

::: solution exr:drc-torus-mv
四个集合$U$、$V$以及$U \cap V$的两部分都是连通的圆柱面。所以序列是$0 \to \mathbb{R} \to \mathbb{R}^2 \to \mathbb{R}^2 \to H^1(T^2) \to \mathbb{R}^2 \to \mathbb{R}^2$。第一个映射是$c \mapsto (c, c)$，秩为$1$。第二个是$(a, b) \mapsto (b - a, b - a)$，秩为$1$。由正合性，$\delta$的核的维数为$1$，所以$\delta$的秩为$2 - 1 = 1$。映射$H^1(U) \oplus H^1(V) \to H^1(U \cap V)$在基$[d\varphi]$下仍是$(a, b) \mapsto (b - a, b - a)$，其核的维数为$1$。这个核是$H^1(T^2)$的像，而$H^1(T^2) \to \mathbb{R}^2$的核是$\delta$的像。所以$\dim H^1(T^2) = 1 + 1 = 2$。
:::

::: solution exr:drc-poincare-one
1. 积分号下的微分得到 $\partial_j f(x) = \int_0^1 \big( \sum_i t \, x^i \, \partial_j a_i(tx) + a_j(tx) \big) \, dt$。借助 $\partial_j a_i = \partial_i a_j$，被积函数是 $\sum_i t \, x^i \, \partial_i a_j(tx) + a_j(tx) = \frac{d}{dt}\big( t \, a_j(tx) \big)$。因此 $\partial_j f(x) = 1 \cdot a_j(x) - 0 = a_j(x)$。
2. $f(x, y) = \int_0^1 \big( 2t^2 xy \cdot x + t^2 x^2 \cdot y \big) \, dt = \int_0^1 3t^2 x^2 y \, dt = x^2 y$。作为检验，$d(x^2 y) = 2xy \, dx + x^2 \, dy$。
3. 原点位于被去掉的射线上，因此从$0$出发的线段不在定义域内，该公式无意义。从$(1, 0)$到定义域中任意一点的线段都避开这条射线。角度$\theta \in (-\pi, \pi)$、$\theta(x, y) = 2\arctan\big( y / (x + \sqrt{x^2 + y^2}) \big)$是一个光滑的原函数。它就是以$(1, 0)$为中心的公式给出的原函数。
:::

::: solution exr:drc-klein
1. @lem:drc-invariant的证明不作改动即可适用。商映射$\pi \colon T^2 \to K$是局部微分同胚，$\pi^*$将$\Omega^k(K)$一一满射到$g$不变形式集上。若$\pi^*\omega = d\eta$，则$\pi^*\omega = d\big( \frac{1}{2}(\eta + g^*\eta) \big)$，且平均后的形式是不变的，所以它是$K$上某个形式的$\pi^*$。因此$\pi^* \colon H^k(K) \to H^k(T^2)$是单射，其像是这些不变类。
2. $g^*d\theta = d\theta$和$g^*d\varphi = -d\varphi$。所以$g^*$在$H^1(T^2)$上是$\operatorname{diag}(1, -1)$，并且$g^*[d\theta \wedge d\varphi] = -[d\theta \wedge d\varphi]$。
3. 不变类在次数$0$是$\mathbb{R}$，在次数$1$是$\mathbb{R}[d\theta]$，在次数$2$是$0$。所以贝蒂数是$1, 1, 0$。由@thm:drc-top-cohomology，紧致连通定向曲面的$H^2 \cong \mathbb{R}$，所以$K$不可定向。
:::

::: solution exr:drc-points-removed
1. 对于$m = 1$，$\mathbb{R}^n \setminus \{p\}$的上同调群与$S^{n-1}$相同，如@ex:drc-punctured所示。对于$m \ge 2$，可旋转坐标，使第一坐标互不相同，并令$p_m$的第一坐标最大。选取$c$为$p_m$与其他点的第一坐标之间的一个值，且使$\epsilon > 0$较小。设$U = \{x_1 < c + \epsilon\} \setminus \{p_1, \dots, p_{m-1}\}$和$V = \{x_1 > c\} \setminus \{p_m\}$。半空间与$\mathbb{R}^n$微分同胚，因此$U$是$\mathbb{R}^n$去掉$m - 1$个点，而$V$是$\mathbb{R}^n$去掉一个点。$U \cap V$是一个带状区域，其上同调群与一个点的相同。所有集合都是连通的，因为$n \ge 2$。所以$H^0(U) \oplus H^0(V) \to H^0(U \cap V)$是满射，由@eq:drc-mayer-vietoris可得$H^k(M) \cong H^k(U) \oplus H^k(V)$对$k \ge 1$成立。由归纳法，$H^{n-1}(M) \cong \mathbb{R}^{m-1} \oplus \mathbb{R} = \mathbb{R}^m$，其余正次数上同调群是$0$。
2. 设$C_j$是围绕$p_j$的小圆，它位于一个不含其他$p_i$的圆盘内。设$\theta_i$是围绕$p_i$的角。形式$d\theta_i$是闭的，且当$i = j$时$\int_{C_j} d\theta_i = 2\pi$。对于$i \ne j$，$d\theta_i$在关于$p_j$的圆盘上是恰当的，所以积分是$0$。因此线性映射$H^1(M) \to \mathbb{R}^m$，$[\omega] \mapsto \big( \int_{C_j} \omega \big)_j$，是满射。两个空间的维数都是$m$，所以它是单射：闭形式若所有这些积分都是$0$，就是恰当的。反过来也成立（@prop:stk-exact-zero）。
:::

::: solution exr:drc-genus-two
1. 设$W = T^2 \setminus \{p\}$，并设$D$是以$p$为中心的圆盘。则$W \cap D = D \setminus \{p\}$，其上同调群为$\mathbb{R}, \mathbb{R}, 0$。序列从$0 \to \mathbb{R} \to H^0(W) \oplus \mathbb{R} \to \mathbb{R}$开始，且$W$是连通的，所以最后一个映射是满射，下一个$\delta$是$0$。其余部分是$0 \to H^1(T^2) \to H^1(W) \to H^1(D \setminus \{p\}) \xrightarrow{\delta} H^2(T^2) \to H^2(W) \to 0$。在去心圆盘上设$\sigma = d\theta / 2\pi$。由@eq:drc-connecting，$\delta[\sigma]$是$d\rho_W \wedge \sigma$的上同调类。在极坐标下，$\rho_W$从$p$附近的$0$上升到$1$，所以积分是$1$。因此$\delta \ne 0$，$\delta$满射到$\mathbb{R}$，且$H^2(W) = 0$。于是$H^1(W) \to H^1(D \setminus \{p\})$是$0$，所以$H^1(W) \cong H^1(T^2) \cong \mathbb{R}^2$。
2. 设$\bar{D}$是以$p$为圆心、半径为$1$的闭圆盘，位于半径为$2$的圆盘$D_2$内部。选取光滑递增映射$\phi$，把$(0, 2)$映满$(1, 2)$，且在$2$附近满足$\phi(r) = r$。在$D_2 \setminus \{p\}$上由$re^{i\theta} \mapsto \phi(r)e^{i\theta}$定义、在$D_2$外取恒等映射的映射，是$T^2 \setminus \{p\}$到$T^2 \setminus \bar{D}$的微分同胚。
3. $U$和$V$的上同调群为$\mathbb{R}, \mathbb{R}^2, 0$，而$U \cap V$的上同调群为$\mathbb{R}, \mathbb{R}, 0$。它们都连通，所以第一个$\delta$又是$0$。序列继续为$0 \to H^1(\Sigma_2) \to \mathbb{R}^4 \to \mathbb{R} \xrightarrow{\delta} H^2(\Sigma_2) \to 0$。所以$\delta$是满射，由$H^2(\Sigma_2) \ne 0$得$\delta \ne 0$。在$\mathbb{R}$上的非零线性映射是单射，所以$H^2(\Sigma_2) \cong \mathbb{R}$。因此$\mathbb{R}^4 \to \mathbb{R}$是$0$，且$H^1(\Sigma_2) \cong \mathbb{R}^4$。所以$b_1(\Sigma_2) = 4$和$b_2(\Sigma_2) = 1$。
:::

::: solution exr:drc-fixed-points
1. 设 $H(x, t) = \big( (1 - t)F(x) - t x \big) / \big| (1 - t)F(x) - t x \big|$。分母为 $0$ 当且仅当 $(1 - t)F(x) = t x$。两者都是单位向量，所以此时有 $t = \frac{1}{2}$ 和 $F(x) = x$，这是被排除的。所以 $H$ 是从 $F$ 到对径映射的光滑同伦，且由 @thm:drc-homotopy-invariance 和 @prop:drc-antipodal 得 $\deg F = (-1)^{n+1}$。
2. 同样的论证结合$(1 - t)F(x) + t x$可得一个从$F$到恒等映射的同伦，因此得到$\deg F = 1$。
3. 若$F$无点，则$\deg F = (-1)^{n+1} = -1$由第1部分得，$\deg F = 1$由第2部分得。
:::

::: solution exr:drc-derham1931
1. 由@eq:drc-de-rham-map可知，第一个命题说明$I[\omega] = 0$蕴含$[\omega] = 0$：$I$是单射的。线性映射$H_k(M; \mathbb{R}) \to \mathbb{R}$由其在基上的取值决定。因此，第二个命题说明$I$是满射的。
2. $\omega = \frac{c_1}{2\pi} d\theta + \frac{c_2}{2\pi} d\varphi$。若闭$\omega$在$a$和$b$上的周期为$0$，则由@prop:drc-torus的公式得$[\omega] = 0$，所以$\omega$是恰当的。
3. 他们说，$S^2$上的每个闭$1$-形式都是恰当的。设$U$和$V$是$S^2$去掉北极、去掉南极后得到的集合。两者都微分同胚于$\mathbb{R}^2$，而$U \cap V$是一个圆环面。在$H^0(U) \oplus H^0(V) \to H^0(U \cap V) \xrightarrow{\delta} H^1(S^2) \to H^1(U) \oplus H^1(V) = 0$中，第一个映射是满射。因此$\delta = 0$和$H^1(S^2) = 0$。
:::

::: solution exr:drc-bott1982
1. 对$m$归纳，考虑所有具有由$m$个集合组成的良好覆盖的流形。当$m = 1$时，$M \cong \mathbb{R}^n$。归纳步中，设$U = U_1 \cup \dots \cup U_{m-1}$，$V = U_m$。集合$U_i \cap U_m$（$i < m$）覆盖$U \cap V$，且其中任意非空交集都是$U_i$的交集。因此它们构成一个至多含$m - 1$个集合的良好覆盖。由@eq:drc-mayer-vietoris中$H^k(M)$处的正合性，得$\dim H^k(M) \le \dim H^{k-1}(U \cap V) + \dim H^k(U) + \dim H^k(V)$；由归纳假设，该式右端有限。
2. 若$f$具有紧支集，则$\int_{\mathbb{R}} f' \, dx = 0$，所以$\int$在$H^1_c(\mathbb{R})$上有定义。它是满射，因为一个鼓包函数的积分非零。设$\omega = g \, dx$具有紧支集且$\int g = 0$。则在支集左侧$f(x) = \int_{-\infty}^x g$为$0$，在支集右侧$\int g = 0$为【^{1}】。所以$f$具有紧支集且$df = \omega$。
3. 每个$g \, dx$都是$\int_0^x g$的$d$，所以$H^1(\mathbb{R}) = 0$。当$\int g \ne 0$时，第2部分中的原函数没有紧支集。配对$([\omega], [f]) \mapsto \int_{\mathbb{R}} f \omega$在$H^1_c(\mathbb{R})$与$H^0(\mathbb{R})$之间是完美的。在非紧流形上，对偶将$H^k$与$H^{n-k}_c$配对。
:::

::: solution exr:drc-compute-betti
1. 兰兰在$3 \times 4$个格点上的环面，其贝蒂数为$1, 2, 1$，在两个域上均成立。克莱因瓶在$1, 1, 0$上为$\mathbb{Q}$，在$1, 2, 1$上为$\mathbb{Z}/2$。@exr:drc-klein的德拉姆群与$\mathbb{Q}$的列相匹配。在$\mathbb{Z}/2$上，克莱因瓶看起来像一个环面，因为模$2$时方向不起作用。
2. 正八面体在两个域上的贝蒂数都是$1, 0, 1$，正四面体也是如此。两者都是$S^2$的三角剖分，而贝蒂数与三角剖分无关。
3. $4$-单纯形的边界在两个域上的贝蒂数都是$1, 0, 0, 1$，与@thm:drc-spheres对$S^3$给出的结果相同。
:::

::: solution exr:drc-compute-degree
1. 对于$z^2\bar{z} = |z|^2 z$，`Degree`找到一个正号的原像：$3^{1/3} \approx 1.4422$对应$w = 3$，$\approx 0.5848 + 1.1696i$对应$w = 1 + 2i$。该映射拉伸每条射线，所以度为$1$。对于$(z^3 - 1)/(z^2 + 4)$，它找到三个正号的原像，例如$3.8686$和$-0.4343 \pm 1.7809i$对应$w = 3$。对于$w = 1 + 2i$，它们是$2.1975 + 1.6563i$、$-1.0099 + 1.9157i$和$-0.1876 - 1.5719i$。该映射是全纯的，所以$\det dF = |F'|^2 > 0$，度为$3$。
2. $F(z) = z(1 + 0.1/|z|^2)$将每条射线映射到自身，具有$r \mapsto r + 0.1/r$。对于$w = 3$，原像具有$0.0337$符号$-1$，以及$2.9663$符号$+1$。对于$w = 1 + 2i$，它们是$0.0204 + 0.0408i$和$0.9796 + 1.9592i$，再次为$-1$和$+1$。对于$w = 0.5i$，没有原像，因为$r + 0.1/r \ge 2\sqrt{0.1} \approx 0.632$。每次计数都是$0$。$\infty$的原像是$0$和$\infty$。在$0$附近，$F$接近$0.1/\bar{z}$，这会反转方向；在$\infty$附近，它接近$z$。因此$\deg F = 0$。
:::

::: solution exr:drc-lean
```lean
example (f : ℝ → ℝ) (s : Set ℝ) (hs : IsOpen s) (hc : IsPreconnected s)
    (hf : DifferentiableOn ℝ f s) (h0 : ∀ x ∈ s, deriv f x = 0) {x y : ℝ}
    (hx : x ∈ s) (hy : y ∈ s) : f x = f y := by
  exact hs.is_const_of_deriv_eq_zero hc hf (fun z hz => h0 z hz) hx hy
```
该引理要求`s.EqOn (deriv f) 0`，即在$s$的每一点处都有$f' = 0$，而假设`h0`给出了这一点。
:::
