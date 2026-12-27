---
title: 答案与解法
---

## 自我检测

::: answer chk:stk-orientation
1. $(e_2, e_3, e_1)$是循环置换，其行列式为$1$，所以它与$(e_1, e_2, e_3)$同定向。交换$(e_2, e_1, e_3)$的行列式为$-1$，所以它不具有该定向。
2. 在带状区域$\pi < t < 2\pi$上，两个坐标图一致，过渡映射是恒等映射，其行列式为$1$。满足$0 < t < \pi$的点是$[t, v] = [t + 2\pi, -v]$，所以在该处过渡映射是$(t, v) \mapsto (t + 2\pi, -v)$，其行列式为$-1$。
3. 是的。对径映射$a$满足$da_p = -I$，而$-p$处的外法向量是$-p$。因此$\det(-p, -v_1, -v_2, -v_3) = (-1)^4 \det(p, v_1, v_2, v_3)$，正基被映为正基。
:::

::: answer chk:stk-volume-forms
1. 在$\mathbb{R}^3$上，它在原点处为$0$，所以在那里不是体积形式。在$S^2$上，它对$v, w \in T_pS^2$取值$\det(p, v, w)$，即@eq:dfm-area-form的面积形式，而该面积形式永不为$0$。所以它的拉回是$S^2$上的体积形式。
2. 在直线$t = 1$上，外法向量是$\partial_t$，且$(\partial_t, \partial_v)$为正，所以该直线向上走，方向是$\partial_v$。在$t = 0$上，外法向量是$-\partial_t$，且$(-\partial_t, -\partial_v)$为正，所以该直线向下走。
3. 该映射是线性映射$r$（满足$\det r = -1$）的限制，而$r(p)$处的外法向量是$r(p)$。因此$\det(r(p), r(v), r(w)) = -\det(p, v, w)$，正基被映为负基。
:::

::: answer chk:stk-hypersurfaces
1. 双曲面是$f = x^2 + y^2 - z^2$的等值面$f = 1$，且$\nabla f = 2(x, y, -z) \ne 0$在其上。因此由@prop:stk-level-set-orientable得$N = (x, y, -z) / \sqrt{x^2 + y^2 + z^2}$。
2. 射线$(0.5, s)$（$s > 0$）与圆只相交一次，交点$(0.5, \sqrt{3}/2)$，且在那里不相切。因此$W(x) = 1$，而$x$在圆内。
3. 闭的莫比乌斯带带边界，所以$u_x$模$2$的度没有定义，@lem:stk-crossing的第 1 部分也不成立。一条路径可以绕过边缘，从$p + s\nu$走到$p - s\nu$，而不碰到带。
:::

::: answer chk:stk-integration
1. 取$c(t) = (\cos t, \sin t)$时，拉回是$(\cos^2 t + \sin^2 t) \, dt = dt$，所以积分是$2\pi$。坐标图$c(-t)$把形式拉回为$-dt$，积分为$-2\pi$。这个坐标图是负的，所以@eq:stk-change-sign要取负号，形式的积分又回到$2\pi$。
2. $G^*(dx \wedge dy) = r \, dr \wedge dt$，其中$r > 0$，所以$G$保持定向。它的像不包含半径$t = 0$，而这是一个零测集。因此$\int \omega = \int_0^{2\pi} \int_0^1 r \, dr \, dt = \pi$。
3. 紧支集时，@eq:stk-integral-sum中只有有限项不为$0$，每一项都是有界函数在有界集上的积分。对$\mathbb{R}$上的$\omega = dx$和单位分解$\{\rho_k\}_{k \in \mathbb{Z}}$，且$\operatorname{supp} \rho_k \subseteq (k - 1, k + 1)$，每个$\int \rho_k \, dx$都为正，而和中有无穷多项这样的项。
:::

::: answer chk:stk-stokes
1. 这里$d\omega = \cos t \, dt$，带有$\int_0^{2\pi} \cos t \, dt = 0$。边界是$\{2\pi\}$，带符号$+1$，且$\{0\}$带符号$-1$，因此右边是$\sin 2\pi - \sin 0 = 0$。
2. $d\omega = -dy \wedge dx = dx \wedge dy$，所以左边是面积$\pi$。由@prop:stk-boundary-sphere，圆周按逆时针方向走，且$c^*\omega = \sin^2 t \, dt$，积分为$\pi$。
3. 是的，圆是无边界的紧致流形，且$\int_{S^1} (x \, dy - y \, dx) = 2\pi \ne 0$，因此该形式不是恰当的。
:::

::: answer chk:stk-classical
1. $\operatorname{div} \mathbf{F} = 3$，所以通量是$3 \cdot \frac{4}{3}\pi = 4\pi$。
2. 在$(1, 0, h)$处法向量是$e_1$，该侧面在顶边处的外法向量是$e_3$。正切向量$v$满足$\det(e_1, e_3, v) > 0$，所以$v = -e_2$。从上方看，这是顺时针方向。
3. 该形式满足$d\big(\frac12(x \, dy - y \, dx)\big) = dx \wedge dy$，且$\frac12 \int_{S^1} (x \, dy - y \, dx) = \frac12 \cdot 2\pi = \pi$。
:::

::: answer chk:stk-riemannian
1. $\det g = \cosh^2 u$，所以 $dV_g = \cosh u \, du \wedge dv$。
2. 由$\sqrt{g} = \sin\varphi$和$g^{\varphi\varphi} = 1$得$\Delta f = \frac{1}{\sin\varphi} \partial_\varphi(\sin\varphi \cdot (-\sin\varphi)) = -2\cos\varphi$。这就是$\Delta z = -2z$，如@ex:stk-cap所示。
3. 由@thm:stk-divergence且$\partial M = \varnothing$。另外，按 Cartan 公式，$(\operatorname{div} X) \, dV_g = \mathcal{L}_X dV_g = d(i_X dV_g)$，它是恰当形式，因此@prop:stk-exact-zero适用。
:::

## 练习题

::: solution exr:stk-circle-xdy
坐标图$c$给出$\int_0^{2\pi} \cos^2 t \, dt = \pi$。第二个坐标图是正的，且只缺一个点，因此@lem:stk-null-sets适用，拉回是$2\cos^2 2t \, dt$，且$\int_0^{\pi} 2\cos^2 2t \, dt = \pi$。由@prop:stk-green，取$P = 0$和$Q = x$，积分是圆盘的面积$\pi$。
:::

::: solution exr:stk-annulus
1. 在$(2, 0)$处外法向量是$e_1$，且对$v = e_2$，$(e_1, v)$为正。在$(1, 0)$处外法向量是$-e_1$，且对$v = -e_2$，$(-e_1, v)$为正。所以外圆逆时针走，内圆顺时针走。
2. $d(x \, dy) = dx \wedge dy$，所以左边是$4\pi - \pi = 3\pi$。外圆给出$\int_0^{2\pi} 4\cos^2 t \, dt = 4\pi$，顺时针的内圆给出$-\pi$。二者之和是$3\pi$。
:::

::: solution exr:stk-rp1
当$n = 1$时，它是奇数，由@prop:stk-projective得到可定向性。第二种方法：$t \mapsto t + \pi$把$(\cos t, \sin t)$变为其负值，而保持$(\cos 2t, \sin 2t)$不变，所以映射定义良好。它是一一的，且是满的。在$\mathbb{R}P^1$的坐标图$t \in (\alpha, \alpha + \pi)$和$S^1$的角度坐标图中，它是$t \mapsto 2t$，是局部微分同胚。因此$\mathbb{R}P^1$微分同胚于$S^1$，而后者可定向。
:::

::: solution exr:stk-preserving
$S^1$的对径映射是旋转$\pi$，保持定向。$S^2$的反射反转定向（@sec:stk-volume-forms，检验 3）。$T^2$的对换在两个角度坐标图中的雅可比矩阵是$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，行列式为$-1$，所以它反转定向。最后一个映射的矩阵是$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$，行列式为$1$，所以它保持定向。
:::

::: solution exr:stk-rp2-mobius
1. 点$[p]$不属于$C$，当且仅当对$p = (x, y, z) \in S^2$，$z^2 < 1/2$，也就是当$p$和$-p$都落在带$|z| < 1/\sqrt{2}$中。
2. 设$z(v) = \tanh(v)/\sqrt{2}$，$\Psi(t, v) = \big(\sqrt{1 - z^2} \cos\frac{t}{2}, \sqrt{1 - z^2} \sin\frac{t}{2}, z\big)$。则$\Psi(t + 2\pi, -v) = -\Psi(t, v)$，所以$\pi \circ \Psi$给出映射$E_1 \to \mathbb{R}P^2 \setminus C$。它是满的。$\mathbb{R}^2$中两个点有相同的像，当且仅当它们相差$(t, v) \mapsto (t + 2\pi, -v)$的某个幂，所以映射是一一的。它是局部微分同胚，因为$\Psi$是映入该带的浸入，而$\pi$是局部微分同胚。
3. 可定向流形的开子集可定向，定向取限制。由第 2 部分和@prop:stk-mobius，$\mathbb{R}P^2 \setminus C$不可定向，所以$\mathbb{R}P^2$也不可定向。
:::

::: solution exr:stk-sphere-radius
1. 在$p \in S_r$处，外法向单位向量是$p / r$，且$\Phi_p(v, w) = \det(p, v, w) = r \det(p/r, v, w)$，它是面积形式的$r$倍。
2. $d\Phi = 3 \, dx \wedge dy \wedge dz$，所以由@prop:stk-gauss可知，面积为$\frac{1}{r} \cdot 3 \cdot \frac{4}{3}\pi r^3 = 4\pi r^2$。在球面图中，面积微元为$r^2 \sin\varphi \, d\varphi \wedge d\theta$，积分结果相同。
3. 由第2部分可知，该积分等于$r \cdot 4\pi r^2 / r^3 = 4\pi$。形式$\eta = \Phi / |x|^3$在$\mathbb{R}^3 \setminus \{0\}$上限制为$\Phi / r^3$在$S_r$上。在$f = |x|^{-3}$、$d(f\Phi) = (x \cdot \nabla f + 3f) \, dx \wedge dy \wedge dz = 0$条件下，由于$f$是次数为$-3$的齐次函数。壳的边界是$S_{r_2}$（取向外定向）和$S_{r_1}$（取向内定向）。因此@thm:stk-stokes给出$0 = \int_{S_{r_2}} \eta - \int_{S_{r_1}} \eta$。
:::

::: solution exr:stk-torus-angles
1. 坐标卡$\psi$（定义域为$(0, 2\pi)^2$）漏掉两个圆，它们构成一个零测集。计算得到$\psi_u \times \psi_v = r(R + r\cos v)(\cos u \cos v, \sin u \cos v, \sin v)$，它是$N$的正倍数，所以$\psi$是正的。由@lem:stk-null-sets可知$\int_T du \wedge dv = 4\pi^2$。
2. $\mu(\psi_u, \psi_v) = \det(N, \psi_u, \psi_v) = |\psi_u \times \psi_v|$，所以 $\mu = r(R + r\cos v) \, du \wedge dv$。然后 $\int_T z^2 \mu = \int_0^{2\pi} \int_0^{2\pi} r^3 \sin^2 v \, (R + r\cos v) \, du \, dv = 2\pi^2 R r^3$，因为 $\int_0^{2\pi} \sin^2 v \cos v \, dv = 0$。
3. 如果$du \wedge dv = d\eta$，那么由@prop:stk-exact-zero可得$\int_T du \wedge dv = 0$，这与第1部分矛盾。
:::

::: solution exr:stk-green-area
1. 用$(a\cos t, b\sin t)$，$x \, dy - y \, dx = ab \, dt$，所以面积是$\frac12 \cdot 2\pi ab = \pi ab$。
2. 在极坐标下，$x \, dy - y \, dx = r^2 \, dt$，所以面积是$\frac12 \int_0^{2\pi} (1 + \cos t)^2 \, dt = \frac12 (2\pi + \pi) = \frac{3\pi}{2}$。去掉尖点处半径为$\epsilon$的圆盘。剩余部分$D_\epsilon$的边界有两个角，格林公式在它上面成立，如同@exr:stk-square-corners所示。当$\epsilon \to 0$时，$D_\epsilon$的面积趋于$D$的面积，而小弧上的积分至多为$\frac12 \epsilon^2 \cdot 2\pi$，它趋于$0$。
:::

::: solution exr:stk-s3-volume
1. $\psi_\eta = (-\sin\eta \cos a, -\sin\eta \sin a, \cos\eta \cos b, \cos\eta \sin b)$、$\psi_a = \cos\eta \, (-\sin a, \cos a, 0, 0)$和$\psi_b = \sin\eta \, (0, 0, -\sin b, \cos b)$。它们的点积是$0$，它们的长度分别是$1$、$\cos\eta$和$\sin\eta$。所以$\sqrt{\det g} = \cos\eta \sin\eta$。
2. 由@lem:stk-null-sets，$\operatorname{Vol}(S^3) = (2\pi)^2 \int_0^{\pi/2} \cos\eta \sin\eta \, d\eta = 4\pi^2 \cdot \frac12 = 2\pi^2$。
:::

::: solution exr:stk-green-sphere
1. $\int_{S^2} z^2 \, dA = \int_0^{2\pi} \int_0^{\pi} \cos^2\varphi \sin\varphi \, d\varphi \, d\theta = 2\pi \cdot \frac{2}{3} = \frac{4\pi}{3}$.
2. 在$f = h = z$且无边界的情况下，@eq:stk-green-first得出$\int_{S^2} |\operatorname{grad} z|^2 \, dA = -\int_{S^2} z \, \Delta z \, dA = 2 \int_{S^2} z^2 \, dA = \frac{8\pi}{3}$。另外$|\operatorname{grad} z|^2 = 1 - z^2$，以及$\int_{S^2} (1 - z^2) \, dA = 4\pi - \frac{4\pi}{3} = \frac{8\pi}{3}$。
:::

::: solution exr:stk-square-corners
1. 向外的向量在底部、右侧、顶部和左侧分别是$-e_2$、$e_1$、$e_2$和$-e_1$。因此，底部向右，右侧向上，顶部向左，左侧向下：边界是逆时针方向。
2. $d\omega = (\partial_x R - \partial_y P) \, dx \wedge dy$。由富比尼定理和微积分基本定理，$\int_Q \partial_x R = \int_0^1 (R(1, y) - R(0, y)) \, dy$，即$R \, dy$在右侧边和左侧边上分别积分之和，这两个边都沿向下方向。形式$R \, dy$在水平边上为$0$。同理，$-\int_Q \partial_y P = \int_0^1 P(x, 0) \, dx - \int_0^1 P(x, 1) \, dx$，即$P \, dx$在底边和顶边上分别积分之和，这两个边都沿向左方向。
3. 写出$\omega = \sum_i f_i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n$，所以$d\omega = \sum_i (-1)^{i - 1} \partial_i f_i \, dx^1 \wedge \dots \wedge dx^n$。在面$x^i = 0$和$x^i = 1$上，只有项$f_i$不等于$0$。外法向量$\pm e_i$越过$i - 1$个向量移到最前面，所以这些面在坐标$x^j$、$j \ne i$下的符号分别为$(-1)^i$和$(-1)^{i - 1}$。在$x^i$上用富比尼定理得到$\int (-1)^{i-1} \partial_i f_i = (-1)^{i-1} \int (f_i|_{x^i = 1} - f_i|_{x^i = 0})$，它是两个面上积分之和。
:::

::: solution exr:stk-lie-orientable
1. $L_g$是微分同胚，其逆为$L_{g^{-1}}$，所以$d(L_g)_e$是同构，而$E_i(g) = d(L_g)_e E_i(e)$是一组基。
2. 在坐标卡中，光滑向量场$E_1, \dots, E_n$的分量构成一个光滑矩阵，它在每点都可逆。其逆矩阵的行给出光滑的$1$形式$\theta^i$，满足$\theta^i(E_j) = \delta^i_j$。于是$\mu = \theta^1 \wedge \dots \wedge \theta^n$满足$\mu(E_1, \dots, E_n) = 1$，所以它是体积形式，由@thm:stk-volume-form-orientable可知$G$是可定向的。
3. $SO(3)$是李群，所以可定向；由@thm:smf-so3和@prop:smf-so3-ball可把它等同于$\mathbb{R}P^3$，再由@prop:stk-projective可知其可定向，因为$3$为奇数。
:::

::: solution exr:stk-klein-cover
1. 计算得到$a b a^{-1} = b^{-1}$，所以群的每个元素都形如$(t, v) \mapsto (t + 2\pi k, (-1)^k v + 2\pi l)$，其雅可比行列式为$(-1)^k$。到$(-1)^k$的映射是满同态，像为$\{\pm 1\}$。它的核，即$k$为偶数的元素，指数为$2$，由$a^2(t, v) = (t + 4\pi, v)$和$b$生成。
2. 核是由$4\pi\mathbb{Z} \times 2\pi\mathbb{Z}$给出的平移构成的群，所以商是一个环面。把它的点$[t, v]$映到$([t, v]_K, o)$，其中$o$是$\mathbb{R}^2$的标准定向的像。核保持这个定向，所以映射是良定义的。元素$a$会反转定向，所以两个原像$[t, v]$和$[t + 2\pi, -v]$映到两个不同的定向，于是该映射是一一且满的。在坐标卡中它就是恒等映射，如同@ex:stk-projective-cover所示。
3. 是的。设$\widetilde{M}$有一个连通分支$U$。在连通坐标域$V$上，集合$V^\pm$中的两个集合都连通，因此一个落在$U$中，要么不与之相交。因此$\pi^{-1}(p) \cap U$的点数是局部常值的，且在$M$上为常数。若它为$2$，则$U = \widetilde{M}$。若它为$1$，则$p \mapsto$，$U$在$p$上方的那个点的定向给出$M$的一个连续定向，而这样的定向不存在。
:::

::: solution exr:stk-outward-normal
1. 由分离定理，$p$是两个分支的边界点。在$p$处的柱体$C$中，图象上方和下方的点构成两个连通集，每个分支与其中之一相交。所以这两个集合位于不同的分支中，并且两个单位法向量恰有一个指向无界分支。
2. 在$C$中，设图象上方的点集位于无界分支内。对$q \in M \cap C$，法向量$(-\nabla h, 1) / \sqrt{1 + |\nabla h|^2}$指向图象上方，所以它是$N(q)$。这个法向量在$q$上是连续的。
3. @thm:stk-jordan-brouwer的证明从@thm:stk-compact-hypersurface的正常场出发，因此这个证明是循环的。为了打破这个循环，需在不依赖正常场的情况下证明分离定理。至少有两个组成部分，因为$W(p + s\nu) \ne W(p - s\nu)$由@lem:stk-crossing第3部分得出。至多有两个组成部分，因为点集$q \in M$——其两个局部边分别位于两个局部边在$p$处所属的组成部分内——在$M$中是既开又闭的。这条路径使用了引理的第3部分，与Samelson的证明相同。
:::

::: solution exr:stk-katz1979
1. 第8题要求证明$\iint_S (\operatorname{curl} \mathbf{F}) \cdot \mathbf{N} \, dA = \int_{\partial S} \mathbf{F} \cdot \mathbf{T} \, ds$，其中$\mathbf{F} = (X, Y, Z)$是域，$S$是有界的曲面，其法向量为$\mathbf{N}$，以及它的边界。用@prop:stk-classical-stokes的语言来说，这即是$\int_S d\omega_{\mathbf{F}} = \int_{\partial S} \omega_{\mathbf{F}}$。
2. 经典表述默认曲面是双侧且紧致的，曲面及其边界都是光滑的，并默认边界的走向与法向量如何对应。@thm:stk-stokes要求带边界的定向流形和具有紧支集的形式，@def:stk-boundary-orientation确定了走向：外法向量排在最前。
3. 对于$\mathbf{F} = (P, Q, R)$奥斯特罗格拉茨基公式是$\iiint_D \operatorname{div} \mathbf{F} \, dV = \iint_{\partial D} (P \cos\lambda + Q \cos\mu + R \cos\nu) \, dA$，其中$\cos\lambda$、$\cos\mu$和$\cos\nu$是$\mathbf{N}$的分量。由@lem:stk-dictionary可知，右边是$\int_{\partial D} \Phi_{\mathbf{F}}$，左边是$\int_D d\Phi_{\mathbf{F}}$。
:::

::: solution exr:stk-samelson1969
1. 紧致性通过取收敛子列，给出了@lem:stk-crossing第2部分中一致的$s_0$。如果$M$是闭集，对$M \cap \bar B_k$做同样的论证，可以得到一个常数$s_k > 0$，它对半径为$k$的球$B_k$内属于$M$的点都成立。用单位分解构造出的连续函数$s_0(p) \le s_{k+1}$在$M \cap \bar B_k$上代替$s_0$。计数$W$同样用到紧致性，因为$\deg_2 u_x$需要$M$紧致。对于闭的$M$，改用从固定点出发的路径的交叉次数的奇偶性，它在保持端点不动的同伦下不变。
2. 开带是$|v| < 1/2$在@eq:surf-mobius下的像。满足$v \to 1/2$的点$\mathbf{r}(u, v)$收敛到边界上的点，而这些点不在开带中。所以开带不是闭集。
3. $\mathbb{R}P^2$是紧致的，因此其像也是紧致且闭合的。如果该像是一个嵌入子流形，则它将是一个无边界的紧致超曲面，根据@thm:stk-compact-hypersurface可被定向。微分同胚会将定向带回，这与@prop:stk-projective矛盾。
:::

::: solution exr:stk-compute
1. $\operatorname{div} \mathbf{F} = 3x^2$，并且$\iiint_{|x| \le 1} 3x^2 \, dV = \int_0^1 r^2 \cdot 4\pi r^2 \, dr = \frac{4\pi}{5}$。`SphereIntegral`给出的值有舍入误差，`TestSphereExact`对此作了检验。
2. 对于次数至多为$4$的$20$个随机场（种子为$1$），取$8$块、每块$12$个节点的面板，最大差约为$1.5 \times 10^{-14}$。各坐标卡中的被积函数光滑，所以高斯-勒让德法则的误差随节点数增加而迅速下降。
3. 角度坐标卡是正向的，而曲面位于坐标卡中被去掉的圆盘之外。所以圆周上的外法向量指向圆盘内部，圆周按顺时针方向绕行，与@exr:stk-annulus中的内圆一样。因此代码取逆时针积分的相反数。孔上及其补集上两部分的积分之和为$\int_T d\omega = 0$。
4. 误差为$-7.2$，在$1$个$2$节点面板上，误差为$-1.8 \times 10^{-3}$，在$4$个节点上，误差为$-6.6 \times 10^{-8}$，在$6$个节点上。从$2$个$6$节点面板上来看，其值接近$-7.6 \times 10^{-9}$（相对值为$3.4 \times 10^{-11}$），有限差分法在`SO3Density`中的误差。`TestSO3`仅检查一点的密度，并计算体积至$10^{-8}$。
:::

::: solution exr:stk-lean
```lean
example (f f' : ℝ → ℝ) (a b : ℝ) (hf : ∀ x ∈ Set.uIcc a b, HasDerivAt f (f' x) x)
    (hint : IntervalIntegrable f' MeasureTheory.volume a b) :
    ∫ x in a..b, f' x = f b - f a := by
  exact intervalIntegral.integral_eq_sub_of_hasDerivAt hf hint
```
该文件已对照 Mathlib 检查。
:::
