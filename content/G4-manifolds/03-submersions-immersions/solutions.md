---
title: 答案与解法
---

## 自测

::: answer chk:sie-rank
1. 雅可比矩阵是$\operatorname{diag}(2x, 1)$。其中$x \ne 0$，$1$，在直线$x = 0$上秩为$2$。所以$F$恰好是在开集$\{ x \ne 0 \}$上的淹没。
2. 速度$(-\sin t, \cos t, 1)$永不为零，因此螺旋线是浸入。映射$x^2 + y^2$的微分矩阵是$(2x, 2y, 0)$，它在$z$轴上为零。所以这个映射不是淹没，但在$z$轴之外是淹没。
3. 浸入需要一个一对一线性映射$T_pS^3 \to \mathbb{R}^2$，从$3$维空间到$2$维空间。这样的映射不存在。
:::

::: answer chk:sie-rank-theorem
1. $\varphi^{-1}(u, v) = (u - v^2, v)$，并且有$F \circ \varphi^{-1}(u, v) = u - v^2 + v^2 = u$。
2. 这里$Q(x, y) = x + y$且$\varphi(x, y) = (x + y, y)$。于是$F \circ \varphi^{-1}(u, y) = (u, u^2)$，所以$\tilde{R}(u, y) = u^2$且$S(u) = u^2$。
3. $x^3$的秩在$0$处为$0$，在其他处为$1$，因此它在$0$附近不是常数。取$r = 0$的形式会使$F$在$0$附近成为常数。取$r = 1$的形式会使$F = \psi^{-1} \circ \varphi$成为局部微分同胚，满足$F'(0) \ne 0$。两者都是错误的。
:::

::: answer chk:sie-embeddings
1. 不对。这个映射在$t = 0$处不光滑，因为$|t|$在那里不可导。
2. 它是单射浸入，它在像上的逆是取$(0, 2\pi)$中的角度，这个角度在圆去掉$(1, 0)$后连续。所以它是光滑嵌入。它不是真映射：紧致圆的原像是$(0, 2\pi)$，它不紧致。
3. 于是$\gamma(t + 2) = \gamma(t)$，所以$\gamma$不是单射。它的像是闭合曲线，是圆周$\mathbb{R}/2\mathbb{Z}$的嵌入$[t] \mapsto \gamma(t)$的像，不稠密。
:::

::: answer chk:sie-submanifolds
1. $\mathbb{R}^2$的恒等坐标图在每一点处都是$1$维切片坐标图，因为它把轴映到$\mathbb{R} \times 0$上。它的坐标图$\hat\varphi$是$(x, 0) \mapsto x$。
2. 不对。【它在$\mathbb{R}^2$中不是开集，也不离散，所以它的维数应为$1$。由@prop:sie-tangent-subspace，半直线上会有一条光滑曲线$\gamma(t) = (\gamma_1(t), 0)$，满足$\gamma(0) = (0, 0)$和$\gamma'(0) \ne 0$。但$\gamma_1 \ge 0$且$\gamma_1(0) = 0$，所以$\gamma_1$在$0$处取得最小值，并且$\gamma_1'(0) = 0$。
3. 曲线$t \mapsto (t, t^2)$位于$S$上，在$t = 1$处的速度是$(1, 2)$。所以$T_{(1,1)}S$是由向量$(a, 2a)$张成的直线。
:::

::: answer chk:sie-level-sets
1. 微分的矩阵是$(2x, -2y)$，它只在原点处为零。由于$f(\mathbf{0}) = 0$，值$0$是临界值，不是正则值。水平集$f^{-1}(1)$不包含原点，所以$1$是正则值。
2. $\dim O(4) = 4 \cdot 3/2 = 6$，并且$\dim SL(3, \mathbb{R}) = 9 - 1 = 8$。
3. 取$f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$，则$df_{\mathbf{p}}(\mathbf{v}) = 2\,\mathbf{p} \cdot \mathbf{v}$。它的核是$\mathbf{p}^\perp$。
:::

::: answer chk:sie-submersions
1. $H(1/\sqrt{2}, i/\sqrt{2}) = \big( 2 \cdot \tfrac{1}{\sqrt{2}} \cdot \tfrac{-i}{\sqrt{2}}, \ \tfrac12 - \tfrac12 \big) = (-i, 0)$，即$S^2$上的点$(0, -1, 0)$。
2. 不是。在$(x, y) \in S^1$处，切线的方向由$(-y, x)$张成，微分把它映到$-y$。这在$(\pm 1, 0)$处为零，这些都是临界点。
3. 由@prop:sie-open-map，像集会是既开又紧的，所以也是闭的。由于$S^1 \times \mathbb{R}$连通，像集会是它的全部。但$S^1 \times \mathbb{R}$不紧致。
:::

::: answer chk:sie-immersed
1. 仅在原点处。集合$E \setminus \{(0, 0)\}$在两种结构下都是开集，并且是嵌入子流形（@exr:sie-eight-not-submanifold）。由@thm:sie-slice-chart中的唯一性，两种结构在它上面限制为同一结构，并且有相同的切线。
2. 是。在限制的拓扑和结构下，这个包含映射是开子集的包含、局部微分同胚和$S$的包含的复合。两者都是浸入。
3. 是。作为映入$E_\beta$的映射，它是$\beta$与$t \mapsto t/2$的复合，而$\beta$是$(-\pi, \pi)$到$E_\beta$的微分同胚。
:::

::: answer chk:sie-link-g3
1. 它是对$f = x^2 + y^2 + z^2$的$f^{-1}(4)$。在$(0, 0, 2)$处梯度是$(0, 0, 4)$，所以切平面是由向量$(a, b, 0)$构成的集合。
2. 映射$(x, y, z) \mapsto (x, y, z - x^2 + y^2)$是$\mathbb{R}^3$上的微分同胚，它把曲面映到平面$z = 0$上。
:::

## 练习题

::: solution exr:sie-rank-square
在实坐标$F(x, y) = (x^2 - y^2, 2xy)$中，其雅可比矩阵为
$$ \begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix} , \qquad \det = 4(x^2 + y^2) . $$
秩在$z \ne 0$时为$2$，在$z = 0$时为$0$。由反函数定理，$F$在$\mathbb{C} \setminus \{0\}$上是局部微分同胚。唯一的临界点是$0$，所以唯一的临界值是$F(0) = 0$。每个$w \ne 0$都有两个平方根$\pm\sqrt{w}$，所以$F^{-1}(w)$有两个点，而$F^{-1}(0) = \{0\}$有一个点。
:::

::: solution exr:sie-torus-critical
对于$c = 0$，方程$(2 + \cos v)\sin u = 0$意味着$\sin u = 0$，因为$2 + \cos v \ge 1$。所以$u = 0$或$u = \pi$，而$h^{-1}(0)$是两个圆$v \mapsto X(0, v)$和$v \mapsto X(\pi, v)$的并集。

对于$c = 2$，需要$\sin u = 2/(2 + \cos v)$，它仅在$\cos v \ge 0$时不超过$1$。对于$|v| < \pi/2$，有两个解$u$和$\pi - u$，其中$u \in (0, \pi/2)$；当$v = \pm\pi/2$时它们在$u = \pi/2$处相交。所以解集是绕最大值的点$(\pi/2, 0)$的一条闭曲线，而$h^{-1}(2)$是一个圆。

$c \ne \pm 1, \pm 3$的值是正则的，所以它们的水平集是嵌入子流形。对于$c = \pm 3$，水平集是一个点，是$0$维嵌入子流形。对于$c = 1$，写出$u = \pi/2 + a$和$v = \pi + b$，则$\hat{h} = (2 - \cos b)\cos a = 1 + b^2/2 - a^2/2 + O(4)$。所以临界点附近的水平集是两条相交的曲线，斜率是$\pm 1$；如在@exr:sie-eight-not-submanifold中那样，它在那里不是嵌入子流形。值$-1$由对称$u \mapsto -u$也是同样的情形。所以答案是$c = \pm 1$。
:::

::: solution exr:sie-sl2
$ad - bc$的梯度是$(d, -c, -b, a)$。它只在零矩阵处为零，而零矩阵不在$SL(2, \mathbb{R})$中。所以$1$是正则值，$SL(2, \mathbb{R})$是$3$维闭嵌入子流形。在$I$处梯度是$(1, 0, 0, 1)$，切空间是$\{ a + d = 0 \}$，即迹为$0$的矩阵。在$A = \operatorname{diag}(2, 1/2)$处梯度是$(1/2, 0, 0, 2)$，切空间是满足$\alpha/2 + 2\delta = 0$的矩阵$\begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix}$的集合，即集合$\{ AB : \operatorname{tr} B = 0 \}$。矩阵$\operatorname{diag}(t, 1/t)$对所有$t > 0$都属于$SL(2, \mathbb{R})$，因此它无界，也不紧。
:::

::: solution exr:sie-curve-immersion
速度$c'(t) = (3t^2 - 1, 2t)$仅在$t = 0$和$3t^2 = 1$同时成立时为零，而这不可能。所以$c$在每个区间上都是浸入。若$c(s) = c(t)$且$s \ne t$，由$s^2 = t^2$得$s = -t$，由$t^3 - t = -(t^3 - t)$得$t^3 = t$，所以$\{s, t\} = \{1, -1\}$。唯一的自交点是$c(1) = c(-1) = (0, 1)$。

- 在$\mathbb{R}$上，$c$是浸入，但不是单射。
- 在$(-1, \infty)$上，$c$是单射浸入。当$t \to -1$趋于【-1】时，点$c(t)$趋于$c(1)$，所以如@prop:sie-figure-eight中那样，$(1/2, 3/2)$的像在像空间中不是开集，$c$不是嵌入。
- 在$(-1, 1)$上，$c$是光滑嵌入。它延拓为圆周$[-1, 1]/(-1 \sim 1)$上的连续单射，是到其紧致像上的同胚，而$c$是它在圆周去掉一点后的限制。

映射$(t^3, t^2)$是单射，并且是到其像上的同胚，逆映射是$(x, y) \mapsto x^{1/3}$。它的速度$(3t^2, 2t)$在$0$处为零，所以它不是浸入，也不是光滑嵌入。
:::

::: solution exr:sie-eight-not-submanifold
设$E$是$k$维嵌入子流形。它不是离散的，所以$k \ge 1$。曲线$\beta$和$\tilde\beta$是映入$\mathbb{R}^2$的光滑曲线，取值在$E$中，它们在$t = 0$处经过原点，速度分别是$(2, 1)$和$(2, -1)$。由@prop:sie-tangent-subspace，两条曲线都位于$T_{(0,0)}E$中，所以$k = 2$。于是$E$在$\mathbb{R}^2$中是开集。但$E$的每个点都满足$x^2 = 4y^2(1 - y^2)$，因为$\sin^2 2t = 4\sin^2 t \cos^2 t$，而非零多项式不会在开圆盘上恒为零。所以$E$不是嵌入子流形。

集合$E \setminus \{(0, 0)\}$是$(-\pi, 0) \cup (0, \pi)$的像，且这两部分是它中的两个开集$\{ y < 0 \}$和$\{ y > 0 \}$。在$(0, \pi)$上，映射$\beta$可延拓为圆周$[0, \pi]/(0 \sim \pi)$上的连续单射映射，是其紧致像的一个同胚。因此$\beta$是$(0, \pi)$到去掉原点的环路的同胚。在$(-\pi, 0)$上同样成立。因此$\beta$在$(-\pi, 0) \cup (0, \pi)$上的限制是一个光滑嵌入，其像$E \setminus \{(0, 0)\}$是维度为$1$的嵌入子流形。
:::

::: solution exr:sie-tangent-on
$dF_A(B) = B^{\mathsf{T}} A + A^{\mathsf{T}} B$的核：写出$B = AC$用$C = A^{\mathsf{T}} B$。然后$B^{\mathsf{T}} A = C^{\mathsf{T}} A^{\mathsf{T}} A = C^{\mathsf{T}}$和$A^{\mathsf{T}} B = C$，所以$dF_A(B) = C^{\mathsf{T}} + C$，这恰好当$C$是反对称时成立。

曲线情形下：左乘$L_A(X) = AX$是$M(n, \mathbb{R})$的一个线性同构，将$O(n)$映射到自身。一条通过$I$且具有$\gamma'(0) = C$的曲线$\gamma$在$O(n)$中，给出一条通过$A$且速度为$AC$的曲线$A\gamma$，且每条通过$A$的曲线都源自通过$I$的曲线$A^{-1}\gamma$。由@prop:sie-tangent-subspace可知，速度给出$T_A O(n) = A \, T_I O(n)$。

对于$A = \operatorname{diag}(1, -1)$和$C = \begin{pmatrix} 0 & -s \\ s & 0 \end{pmatrix}$，$AC = \begin{pmatrix} 0 & -s \\ -s & 0 \end{pmatrix}$。因此$T_A O(2)$是对角元为零的对称矩阵的集合。
:::

::: solution exr:sie-graph-saddle
映射$\varphi(x, y, z) = (x, y, z - xy)$是$\mathbb{R}^3$的一个微分同胚，其反函数为$\varphi^{-1}(u_1, u_2, u_3) = (u_1, u_2, u_3 + u_1 u_2)$，它将$S$映射到平面$u_3 = 0$上。函数$F = z - xy$的梯度为$(-y, -x, 1)$，该梯度永不为零，因此$0$是一个正则值，且$S = F^{-1}(0)$成立。

在$p = (1, 2, 2)$处，当$(u_1, u_2) = (1, 2)$成立时，$\varphi$的坐标向量是$D\varphi^{-1}$的列：$\partial/\partial u_1 = (1, 0, u_2) = (1, 0, 2)$和$\partial/\partial u_2 = (0, 1, u_1) = (0, 1, 1)$。由@eq:sie-kernel可知，切平面是$\nabla F(p) = (-2, -1, 1)$的核，即平面$-2a - b + c = 0$。两个向量都满足这个方程，因此两种描述一致。
:::

::: solution exr:sie-cone
1. 在开集$\mathbb{R}^3 \setminus \{\mathbf{0}\}$上，函数$g = x^2 + y^2 - z^2$没有临界点，因此$C \setminus \{\mathbf{0}\} = g^{-1}(0) \cap (\mathbb{R}^3 \setminus \{\mathbf{0}\})$是开集的一个嵌入子流形，且开集的切片坐标图就是$\mathbb{R}^3$的切片坐标图。
2. 投影是连续的，并且具有连续的反函数 $(x, y) \mapsto (x, y, \sqrt{x^2 + y^2})$。
3. 设 $C_+$ 是嵌入子流形。它的维数是 $2$，因为 $C_+ \setminus \{\mathbf{0}\}$ 是第1部分中曲面的开子集。取 $P = T_{\mathbf{0}} C_+$，并选择一个坐标平面，使得 $P$ 在 $p$ 上的投影是单射。那么 $d(p \circ \iota)_{\mathbf{0}}$ 是同构。因此由反函数定理， $p$ 把 $C_+$ 中 $\mathbf{0}$ 的邻域微分同胚地映到该平面的一个开集上，并且在 $\mathbf{0}$ 附近， $C_+$ 是该开集上某个光滑函数的图像。在 $(x, y)$ 平面上，该函数是 $\sqrt{x^2 + y^2}$，它在 $\mathbf{0}$ 处不可微。在 $(x, z)$ 平面上不可能，因为 $C_+$ 中的点 $(0, t, t)$ 和 $(0, -t, t)$ 位于同一点 $(0, t)$ 的上方。 $(y, z)$ 平面也一样。所以 $C_+$ 不是嵌入子流形。
:::

::: solution exr:sie-hopf-fibre
$H(1/\sqrt{2}, 1/\sqrt{2}) = (2 \cdot \tfrac12, \tfrac12 - \tfrac12) = (1, 0)$，点$(1, 0, 0)$。由@prop:sie-hopf-map可知纤维是$e^{it}(1, 1)/\sqrt{2}$，点$(\cos t, \sin t, \cos t, \sin t)/\sqrt{2}$属于$\mathbb{R}^4$。其立体投影为
$$ t \mapsto \frac{(\cos t, \sin t, \cos t)}{\sqrt{2} - \sin t} , $$
它有$x_1 = x_3$。它仅在$\cos t = \sin t = 0$时与$x_3$轴相交，这不可能。
:::

::: solution exr:sie-rank-normal-form
雅可比矩阵是 $\begin{pmatrix} 1 & 1 \\ 2(x + y) & 2(x + y) \end{pmatrix}$。其行向量成比例且第一行非零，因此秩为 $1$处处成立。证明的第二步使用了 $Q(x, y) = x + y$ 和 $\varphi(x, y) = (x + y, y)$，这是一个与 $\varphi^{-1}(u, v) = (u - v, v)$ 相同的线性同构。然后得到 $F \circ \varphi^{-1}(u, v) = (u, u^2)$，所以 $S(u) = u^2$。第四步使用了 $\psi(a, b) = (a, b - a^2)$，它是 $\mathbb{R}^2$ 的微分同胚，其逆为 $(a, b) \mapsto (a, b + a^2)$。然后得到 $\psi \circ F \circ \varphi^{-1}(u, v) = (u, 0)$。$F$ 的像为抛物线 $b = a^2$，在 $(a, a^2)$ 上的水平集是直线 $x + y = a$。
:::

::: solution exr:sie-level-set-chart
在$\{ z > 0 \}$上，方程$u = x$、$v = y$、$s = x^2 + y^2 + z^2 - 1$在条件$1 + s - u^2 - v^2 > 0$下具有唯一解$z = \sqrt{1 + s - u^2 - v^2}$。因此，$\varphi$是半空间到开集$\{ 1 + s > u^2 + v^2 \}$的双射，且具有光滑逆。
$$ \varphi^{-1}(u, v, s) = \big( u, v, \sqrt{1 + s - u^2 - v^2} \big) . $$
一个点位于$S^2$当且仅当$s = 0$，因此$\varphi$是一个切片图，其切片坐标在最后。它的图表$\hat\varphi(x, y, z) = (x, y)$是上半球投影到圆盘上的结果。函数@prop:sie-graph在$z = \sqrt{1 - x^2 - y^2}$上的图形图是不同的切片图$(x, y, z - \sqrt{1 - x^2 - y^2})$，定义在圆柱面上的开圆盘之上，但它给出相同的图表$\hat\varphi$。
:::

::: solution exr:sie-dense-not-embedded
如果$(U, \varphi)$是切片图，那么$U \cap S = \varphi^{-1}\big( \varphi(U) \cap (\mathbb{R}^k \times 0) \big)$在$U$中是闭合的。因此，嵌入子流形是局部闭合的。

设 $S$ 是局部闭且稠密的，并设 $p \in S$ 满足 $U$，如上面所示。因为 $U$ 是开集而 $S$ 是稠密的，所以 $U \cap S$ 在 $U$ 中稠密。它也在 $U$ 中是闭的，所以 $U \cap S = U$，从而 $U \subseteq S$。因此 $S$ 是开集。

对于$c \in \mathbb{R}$设$\gamma_c(t) = (e^{2\pi i t}, e^{2\pi i (\alpha t + c)})$。若$\gamma_c(t) = \gamma(s)$，则$t - s \in \mathbb{Z}$且$\alpha(t - s) + c \in \mathbb{Z}$，所以$c \in \mathbb{Z} + \alpha\mathbb{Z}$。这个集合是可数的，因此可以选取$c$在它之外。那么$\gamma_c(\mathbb{R})$位于$T^2 \setminus L$中，且它是稠密的，因为它是$L$在第二个因子上旋转$e^{2\pi i c}$下的像。若$L$被嵌入，则它将是非空的开集，并与稠密集$\gamma_c(\mathbb{R})$相交，这是不可能的。
:::

::: solution exr:sie-hopf-cpn
在 $\{ z_j \ne 0 \}$ 上的坐标卡中， $\pi$ 的分量为 $z_k/z_j$，其中 $k \ne j$，这些分量在 $\mathbb{C}^{n+1}$ 的开集 $z_j \ne 0$ 上光滑。每条直线都包含单位向量，所以 $\pi$ 是满射。两个单位向量张成同一条直线，当且仅当 $w = \lambda z$ 且 $|\lambda| = 1$，由此给出纤维。

设 $z \in S^{2n+1}$ 与 $z_j \ne 0$，并设 $(c_k)_{k \ne j}$ 为 $\mathbb{C}^n$ 中任意目标向量。设 $v$ 具有 $v_j = 0$ 和 $v_k = c_k z_j$。$z_k/z_j$ 沿 $v$ 的导数为 $(v_k z_j - z_k v_j)/z_j^2 = c_k$。函数 $z_k/z_j$ 沿径向方向 $z$ 为常数，因此对 $v' = v - \operatorname{Re}\langle v, z \rangle z$ 同样成立，它与 $z$ 正交，因而与 $S^{2n+1}$ 相切。因此 $d\pi_z$ 是满射，且 $\pi$ 是淹没。

对于$n = 1$，在坐标$(z_1, z_2)$下，$\{ z_2 \ne 0 \}$上的图表是$[z] \mapsto z_1/z_2$。由@eq:sie-hopf-chart，$H = \Phi \circ \pi$通过微同胚$\Phi \colon \mathbb{C}P^1 \to S^2$，$\Phi([z]) = \varphi_N^{-1}(z_1/z_2)$和$\Phi([1 : 0]) = N$。
:::

::: solution exr:sie-compact-no-submersion
每一个$dF_p$都是从同维空间到空间的一一线性映射，因此是同构；$F$是满射且是局部微分同胚。由@prop:sie-open-map可知，$F$是满射，且$N$是紧致的。每个点都有一个邻域，在该邻域上$F$是一一映射，因此每个纤维都是离散的。它也是紧致空间$M$中的闭集，所以是紧致且有限的。平面$\mathbb{R}^2$和圆柱面$S^1 \times \mathbb{R}$是连通但非紧致的，因此无法从$S^2$或$T^2$中浸入。
:::

::: solution exr:sie-hopf
写出立体投影图像的第三个坐标$X_3 = x_3/(1 - x_4)$。

1. 南极点的纤维是 $(0, e^{it})$，点为 $(0, 0, \cos t, \sin t)$，其像为 $(0, 0, \cos t/(1 - \sin t))$。像仅在平面 $X_3 = 0$ 上与点 $t = -\pi/2$ 相交，该点为原点，位于 $D$ 内。点 $t = \pi/2$ 是投影的极点。
2. 设$r = \sqrt{1 + |a|^2}$和$a \ne 0$。在纤维上，$x_3 = \cos t/r$和$x_4 = \sin t/r$，因此$X_3 = 0$当且仅当$\cos t = 0$。在$t = \pi/2$处，点$z_1 = ia/r$投影到轴的距离为$(|a|/r)/(1 - 1/r) = |a|/(r - 1)$。由于$r < 1 + |a|$，此距离大于$1$。在$t = -\pi/2$处，距离为$|a|/(r + 1) < 1$。因此，两个点中恰好有一个位于$D$。
3. 在$t = -\pi/2$、$dx_3/dt = -\sin t/r = 1/r$和$x_3 = 0$处，因此$dX_3/dt = (1/r)/(1 + 1/r) \ne 0$。纤维穿过平面，所以盘$D$，在一点处横截相交，其另一处与平面的交点位于闭盘之外。因此，与$D$的有符号交点数为$\pm 1$，链接数为$\pm 1$。由第1部分可知，对南极处的纤维也成立。
:::

::: solution exr:sie-whitney
1. 雅可比矩阵的列是$(2x, y, 0)$和$(0, x, 1)$。第二列非零。若第一列是它的一个倍数$\lambda$，则第三项给出$\lambda = 0$，因此$x = y = 0$。所以$W$在原点以外是浸入映射。
2. $X = x^2 \ge 0$和$Y^2 = x^2 y^2 = XZ^2$。反之，设$Y^2 = XZ^2$和$X \ge 0$。若$Z \ne 0$，则$W(Y/Z, Z) = (Y^2/Z^2, Y, Z) = (X, Y, Z)$。若$Z = 0$，则$Y = 0$和$W(\sqrt{X}, 0) = (X, 0, 0)$。
3. $W(x, y) = W(x', y')$给出$y = y'$、$x^2 = x'^2$和$xy = x'y$。若$x' = -x \ne 0$，则$xy = 0$，因此$y = 0$。所以双点位于$W(x, 0) = W(-x, 0) = (x^2, 0, 0)$，在半轴$X > 0$上。
4. 示意图。$W$的双点构成一条曲线。这条曲线在原点的像处终止。在两个片横截相交的双点附近，映射的双点构成一条没有端点的曲线；这是把@thm:sie-regular-level-set应用于两个局部参数化之差得到的。惠特尼证明，稍作改变后，双点曲线在原点附近仍有一个端点。在这样的端点处，映射不可能是具有横截交叉的浸入，所以这个奇点无法消除。
:::

::: solution exr:sie-compute
1. `RankAt`在每一个$1000$点处返回$2$。手动计算$X_u = (2 + \cos v)(-\sin u, 0, \cos u)$和$X_v = (-\sin v \cos u, \cos v, -\sin v \sin u)$。它们互相垂直，长度分别为$2 + \cos v$和$1$。因此$dX^{\mathsf{T}} dX = \operatorname{diag}\big( (2 + \cos v)^2, 1 \big)$，奇异值为$2 + \cos v$和$1$。`SingularValues`在$10^{-10}$范围内一致，最小奇异值始终不低于$1$。
2. 用$n = 20$和$n = 200$时，程序找出四个点$(\pm\pi/2, 0)$和$(\pm\pi/2, -\pi)$。用$n = 50$时，程序把两个点$(\pm\pi/2, 0)$各列出两次。在该网格中，$\pi/2$正好位于$u$的两个网格值中间。梯度在这两个点的长度相同，两个点都通过了局部极小值检验。牛顿法把两者都带到同一个点。通用程序会合并距离小于容差的点。
3. 梯度是$\big( (2 + \cos v)\cos u - 0.3\sin u, \ -\sin v \sin u \big)$。若$\sin u = 0$，则第一个分量是$\pm(2 + \cos v) \ne 0$。因此$\sin v = 0$。当$v = 0$时，$\tan u = 10$；当$v = \pi$时，$\tan u = 10/3$。共有四个临界点，大约位于$(1.4711, 0)$、$(-1.6705, 0)$、$(1.2793, \pi)$和$(-1.8623, \pi)$，对应的临界值为$\pm\sqrt{9.09} \approx \pm 3.01496$和$\pm\sqrt{1.09} \approx \pm 1.04403$。`Critical`得到相同的四个点，只是用$-\pi$代替了$\pi$。
:::

::: solution exr:sie-lean
Mathlib 中的引理`contMDiff_coe_sphere`说明：单位球面的包含映射是光滑的。

```lean
open Metric Module in
open scoped Manifold ContDiff in
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] {n : ℕ}
    [Fact (finrank ℝ E = n + 1)] :
    ContMDiff (𝓡 n) 𝓘(ℝ, E) ∞ ((↑) : sphere (0 : E) 1 → E) := by
  exact contMDiff_coe_sphere
```

Mathlib 用立体投影坐标卡赋予球面光滑结构，如第1章所述。包含映射是浸入，因此球面是嵌入子流形。这正是@thm:sie-regular-level-set应用于$\lVert \mathbf{x} \rVert^2$的表述的内容。
:::
