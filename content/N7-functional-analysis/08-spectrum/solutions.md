---
title: 答案与解法
---

## 自我检测

::: answer chk:sptr-examples
1. $(z - A)^{-1}$是对角矩阵，对角线元素为$1/(z - 1)$和$1/(z + 1)$，因此其范数是$1/|z - 1|$与$1/|z + 1|$中的较大值。在$z = 0$处，范数为$1$。在$z = 2i$处，两个距离均为$\sqrt5$，范数为$1/\sqrt5$。
2. 若 $(z - M) f = 0$ 成立，则对几乎处处 $x$ 都有 $(z - x) f(x) = 0$，而 $z - x = 0$ 至多在一个点成立，因此 $f = 0$ 几乎处处成立。$2 - M$ 的逆是乘以 $1/(2 - x)$，该乘法映射在 $[0, 1]$ 上取值于 $[\frac12, 1]$。其范数不超过 $1$，而函数 $\sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$ 表明它就等于 $1$。
3. $S$的值域是$\{ y : y_1 = 0 \}$。对于这样的$y$，有$\lVert e_1 - y \rVert^2 = 1 + \sum_{k \ge 2} |y_k|^2 \ge 1$，且等号在$y = 0$时成立。所以$e_1$到该值域的距离为$1$。
:::

::: answer chk:sptr-adjoint
1. 由@thm:sptr-adjoint的第3部分得$(i S)^* = - i S^*$，又$(S^2)^* = (S^*)^2$，故映射为$(y_1, y_2, \ldots) \mapsto (y_3, y_4, \ldots)$。
2. $V^* 1 (y) = \int_y^1 1 \, dx = 1 - y$。因为$V 1 (x) = x$，所以$V^* V 1 (y) = \int_y^1 x \, dx = (1 - y^2)/2$。
3. 是的，由@prop:sptr-kernel-range可知，$T^*$的值域的闭包是$(\ker T)^\perp = \{0\}^\perp = H_1$。
:::

::: answer chk:sptr-spectrum
1. 设$E$为$P$的值域。$E$中除$0$外的向量是$1$的特征向量，$E^\perp$中除$0$外的向量是$0$的特征向量。对$z \ne 0, 1$，令$Q = \frac1z (I - P) + \frac{1}{z - 1} P$。由$P^2 = P$可得$(z - P)(I - P) = z (I - P)$和$(z - P) P = (z - 1) P$。因此$(z - P) Q = (I - P) + P = I$，同理$Q (z - P) = I$。从而$\sigma(P) = \{0, 1\}$且$R(z) = Q$。
2. $z - 2 S = 2 (\frac{z}{2} - S)$，所以$z \in \sigma(2 S)$当且仅当$\frac{z}{2} \in \sigma(S)$；其余各部分同理。由@prop:sptr-shift可知，$\sigma(2 S)$是半径为$2$的闭圆盘，剩余谱是半径为$2$的开圆盘，连续谱是半径为$2$的圆周，点谱为空。
3. 设$|z| > \lVert T \rVert$。则$\lVert (z - T) x \rVert \ge |z| \lVert x \rVert - \lVert T x \rVert \ge (|z| - \lVert T \rVert) \lVert x \rVert$，所以对单位向量$x_n$而言，$\lVert (z - T) x_n \rVert$不可能趋于$0$。
:::

::: answer chk:sptr-nonempty
1. 对于$T = 0$，当$z \ne 0$时有$R(z) = \frac1z I$。于是$R(z) - R(w) = \big( \frac1z - \frac1w \big) I = \frac{w - z}{z w} I = (w - z) R(z) R(w)$。
2. 这里 $g(z) = \frac{1}{z - 1}$。由@ex:sptr-means-diagonal的级数展开，取$a = 1$，得$m(r) = -1$对$0 < r < 1$，以及$m(r) = 0$对$r > 1$。
3. 这个结果用于最后一步：找$x$，使得$T^{-1} x \ne 0$。在$X = \{0\}$空间中，唯一的算子是$0$，而$z - 0$对每个$z$都是$\{0\}$上的双射，其逆为$0$，且有界。因此$\sigma(0) = \emptyset$。
:::

::: answer chk:sptr-radius
1. 取$p(z) = z^2 + z$，由@prop:sptr-polynomial-mapping得$\sigma(S^2 + S) = \{ z^2 + z : |z| \le 1 \}$。因为$p$在$[0, 1]$上从$0$增到$2$，所以$\sigma(M^2 + M) = p([0, 1]) = [0, 2]$。
2. 由$\{ z^m : z \in \sigma(T) \} = \sigma(T^m) = \sigma(0) = \{0\}$得$\sigma(T) \subseteq \{0\}$。由@thm:sptr-nonempty知谱非空，故$\sigma(T) = \{0\}$。
3. $\lVert (S^*)^n \rVert = 1$，因为$(S^*)^n e_{n+1} = e_1$且$\lVert S^* \rVert = 1$。所以$\lVert (2 S^*)^n \rVert^{1/n} = 2$，从而$r(2 S^*) = 2$，这是$2 \overline{\mathbb{D}}$中模最大的点。$M^n$是乘以$x^n$，其范数为$1$，所以$r(M) = 1$，它是$[0, 1]$中的最大点。
:::

::: answer chk:sptr-self-adjoint
1. $\langle x, T x \rangle = |x_1|^2 + i |x_2|^2$，且$|x_1|^2 + |x_2|^2 = 1$。所以$W(T)$是从$1$到$i$的线段。
2. $(S + S^*)^* = S^* + S^{**} = S^* + S$。由@thm:sptr-self-adjoint，$\sigma(T)$是实数，且它在半径为$\lVert T \rVert \le 2$的圆盘内。所以$\sigma(T) \subseteq [-2, 2]$。
3. 当$\lVert f \rVert = 1$时，$\langle f, M^2 f \rangle = \int_0^1 x^2 |f(x)|^2 \, dx$在$[0, 1]$中。函数$\sqrt{n} \, \mathbb{1}_{[0, 1/n]}$与$\sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$给出的值分别趋于$0$和$1$。所以$a = 0$且$b = 1$。
:::

::: answer chk:sptr-link-n5
1. $F_x(z) = \sum_{k \ge 2} 2^{2-k} z^{k-1} = z/(1 - \frac{z}{2})$。首先，$S^* x = (1, \frac12, \frac14, \ldots)$，其中函数为$1/(1 - \frac{z}{2})$。其次，$(F_x(z) - F_x(0))/z = 1/(1 - \frac{z}{2})$。
2. $E = \{ F_x : x_1 = x_2 = 0 \}$，是两个有界泛函的核，因此是闭集。移位保持$x_1 = x_2 = 0$不变。函数$u = z^2$是内函数，且$z^2 H^2 = \{ F_x : x_1 = x_2 = 0 \} = E$。
3. 零点为$0$（$1$阶）和$\frac12$。因此$B(z) = z \, \frac{\frac12 - z}{1 - \frac{z}{2}}$，且$u = h/B = -(1 - \frac{z}{2}) = \frac{z}{2} - 1$，它在$\mathbb{D}$内没有零点。在圆$|h| = |z - \frac12|$上取最大值$\frac32$，在$z = -1$处达到，所以由@cor:cif-maximum-boundary得$c = \frac32$。另外$\sup_{\mathbb{D}} |u| = \frac32$。
:::

## 练习题

::: solution exr:sptr-integral-adjoint
1. 函数$\overline{g(x)} k(x, y) f(y)$在$[0, 1]^2$上可积，因为$|k|$有界且$\lVert g \rVert_1 \lVert f \rVert_1 \le \lVert g \rVert \lVert f \rVert$。由富比尼定理，
$$ \langle g, T_k f \rangle = \int_0^1 \overline{ \Big( \int_0^1 \overline{k(x, y)} \, g(x) \, dx \Big) } f(y) \, dy . $$
所以$(T_k^* g)(y) = \int_0^1 \overline{k(x, y)} \, g(x) \, dx$，这是核为$(y, x) \mapsto \overline{k(x, y)}$的积分算子。重命名变量后，$T_k^*$在$(x, y)$处的核是$\overline{k(y, x)}$。
2. 由@ex:sptr-volterra-adjoint，$(V f)(x) + (V^* f)(x) = \int_0^x f + \int_x^1 f = \int_0^1 f = \langle 1, f \rangle$。
3. $\langle f, (V + V^*) f \rangle = \langle f, \langle 1, f \rangle 1 \rangle = \langle 1, f \rangle \langle f, 1 \rangle = |\langle 1, f \rangle|^2$。又有$\langle f, V^* f \rangle = \langle V f, f \rangle$，它是$\langle f, V f \rangle$的共轭。所以左边为$2 \operatorname{Re} \langle f, V f \rangle$，且对每个$w \in W(V)$都有$\operatorname{Re} w \ge 0$。
:::

::: solution exr:sptr-diagonal
1. $D e_k = d_k e_k$，因此每个$d_k$都是特征值。若$(z - D) x = 0$与$x \ne 0$，则对所有$k$有$(z - d_k) x_k = 0$，且存在$k$使得$x_k \ne 0$，所以$z = d_k$。
2. $\sigma(D)$是闭集且包含每一个$d_k$，因此它包含$\{ d_k \}$的闭包$C$。若$z \notin C$，则$\delta = \inf_k |z - d_k| > 0$，且$(z - D)^{-1} x = \big( x_k/(z - d_k) \big)_k$是有界的，其范数至多为$1/\delta$。所以$\sigma(D) = C$。
3. $C = \{ 1/k : k \ge 1 \} \cup \{0\}$，且$\sigma_p(D) = \{ 1/k \}$。由于$d_k \ne 0$，$D$是单射。$D$是自伴的，因为$d_k$是实数，所以由@prop:sptr-kernel-range知其值域稠密。因此$\sigma_c(D) = \{0\}$且$\sigma_r(D) = \emptyset$。
:::

::: solution exr:sptr-isometry
1. 由A2的极化恒等式，$\langle T x, T y \rangle$是$\lVert T (x + i^k y) \rVert^2 = \lVert x + i^k y \rVert^2$（$k = 0, 1, 2, 3$）的线性组合。所以$\langle T x, T y \rangle = \langle x, y \rangle$，即对所有$x$都有$\langle x, T^* T y \rangle = \langle x, y \rangle$，且$T^* T = I$。
2. 设$P = T T^*$。则$P^* = P$且$P^2 = T (T^* T) T^* = P$。所以$\langle P u, y - P y \rangle = \langle u, P y - P^2 y \rangle = 0$，且$P$是到其值域上的正交投影。值域包含于$T(H)$，又$P T x = T (T^* T) x = T x$，所以它就是$T(H)$。该集合是闭的，因为$T$保持距离，且$H$是完备的。
3. 酉算子$T$是满射。反之，若$T(H) = H$，则由第2部分得$T T^* = I$，由第1部分得$T^* T = I$。
4. $S^* S = I$，所以$\sigma(S^* S) = \{1\}$。$S S^*$是到$\{ x : x_1 = 0 \}$上的投影，它既不是$\{0\}$也不是$\ell^2$。由8.3节的第一个检验，$\sigma(S S^*) = \{0, 1\}$。
:::

::: solution exr:sptr-shift-other-spaces
1. $L x = z x$表明$x_{k+1} = z x_k$，所以$x = x_1 (1, z, z^2, \ldots)$。它属于$\ell^1$且$x \ne 0$当且仅当$|z| < 1$且$x_1 \ne 0$。所以$\sigma_p(L) = \mathbb{D}$。由于$\lVert L \rVert \le 1$且谱是闭的，故$\sigma(L) = \overline{\mathbb{D}}$。
2. 同一个序列有界，当且仅当$|z| \le 1$。对$|z| > 1$没有特征值，因为$\lVert L \rVert \le 1$。所以$\sigma_p(L) = \overline{\mathbb{D}}$。
3. $S x = z x$给出$0 = z x_1$和$x_k = z x_{k+1}$，与@ex:sptr-shift-no-eigenvalue中一样$x = 0$。设$|z| \le 1$和$b = (1, z, z^2, \ldots) \in \ell^\infty$，在$\ell^1$上取泛函$g(x) = \sum_k b_k x_k$。则$g((z - S) x) = ((z - S)' g)(x)$，且$(z - S)' g$属于$z b - L b = 0$。所以$g \ne 0$在$z - S$的值域上为零。它的核是包含该值域的闭子空间，且不是$\ell^1$，所以该值域不稠密。
:::

::: solution exr:sptr-dual-spectrum
设 $A = z - T$，因此 $A' = z - T'$。若 $A$具有有界逆 $B$，则 $B' A' = (A B)' = I$与 $A' B' = (B A)' = I$，所以 $z \notin \sigma(T')$。

反之，设$A'$有有界逆。对$x \in X$且$x \ne 0$，@thm:hahn-norming的第2部分以其复形式（@exr:hahn-complex-real）给出$h \in X^*$，其中$\lVert h \rVert = 1$且$h(x) = \lVert x \rVert$。令$g = (A')^{-1} h$。则$\lVert x \rVert = g(A x) \le \lVert (A')^{-1} \rVert \lVert A x \rVert$。因此$A$有下界，由@thm:bop-closed-range知其值域是闭的。若值域$N$不是整个$X$，取$x_0 \notin N$。由于$N$是闭的，故$\operatorname{dist}(x_0, N) > 0$，而@prop:hahn-distance的复形式（@exr:hahn-complex-real）给出$g \in N^0$且$g(x_0) \ne 0$。于是$A' g = g \circ A = 0$，与$A'$的单射性矛盾。所以$A$是满射，其逆由@thm:bop-closed-range有界。因此$z \notin \sigma(T)$。
:::

::: solution exr:sptr-multiplication-continuous
1. $\langle h, g f \rangle = \int_0^1 \overline{h} g f = \langle \overline{g} h, f \rangle$，所以 $M_g^* = M_{\overline{g}}$。集合 $g([0, 1])$ 是紧集。如果 $z$ 不在其中，则 $1/(z - g)$ 连续，其乘积是 $z - M_g$ 的有界逆。若 $z = g(x_0)$，取包含 $x_0$ 的长度为 $1/n$ 的区间 $I_n \subseteq [0, 1]$，且 $\varepsilon_n = \max_{I_n} |z - g|$ 趋于 $0$，由连续性可知。则 $f_n = \sqrt{n} \, \mathbb{1}_{I_n}$ 具有 $\lVert (z - M_g) f_n \rVert \le \varepsilon_n$。因此 $z$ 是一个近似特征值，且 $\sigma(M_g) = g([0, 1])$。
2. $(z - g) f = 0$表明，在闭集$\{ g = z \}$外几乎处处有$f = 0$。若该集合有正长度，其示性函数就是特征向量。若其长度为$0$，则几乎处处有$f = 0$。
3. $g([0, 1]) = [0, 1]$。集合$\{ g = 1 \} = [\frac12, 1]$有正长度，且对$0 \le z < 1$有$\{ g = z \} = \{ z/2 \}$。所以$\sigma_p(M_g) = \{1\}$。由于$g$是实值函数，$M_g$是自伴的；对实数$z$，当$z - M_g$是单射时，$z - M_g$的值域稠密。所以$\sigma_c(M_g) = [0, 1)$且$\sigma_r(M_g) = \emptyset$。
:::

::: solution exr:sptr-weighted-shift
对于$n \ge 1$，$Z^n e_j = c_j e_{j+n}$带有$c_j = a_j a_{j+1} \cdots a_{j+n-1}$。不同的$j$对应不同的单位向量，所以$\lVert Z^n x \rVert^2 = \sum_j c_j^2 |x_j|^2$，且$\lVert Z^n \rVert = \sup_j c_j$。

1. 这里 $c_j = 1/(j (j+1) \cdots (j + n - 1)) \le 1/n!$，在 $j = 1$ 处取等号。所以 $\lVert Z^n \rVert = 1/n!$，且 $r(Z) = \lim (1/n!)^{1/n} = 0$ 由 @thm:sptr-gelfand 得出。在 @thm:sptr-nonempty 的条件下，有 $\sigma(Z) = \{0\}$。若 $Z x = 0$，则对所有 $k$ 都有 $x_k / k = 0$，因此 $0$ 不是特征值。由于 $\sigma(Z) = \{0\}$，$Z$ 没有特征值。其像量位于 $\{ y : y_1 = 0 \}$，而该集合不稠密，故 $0 \in \sigma_r(Z)$。
2. 在$n$个连续的权重$2, 1, 2, 1, \ldots$中，若第一个是$2$，则有$\lceil n/2 \rceil$个2；否则有$\lfloor n/2 \rfloor$个2。所以$\lVert Z^n \rVert = 2^{\lceil n/2 \rceil}$，且$r(Z) = \lim 2^{\lceil n/2 \rceil / n} = \sqrt2$。
:::

::: solution exr:sptr-bilateral-shift
1. $\lVert U x \rVert^2 = \sum_k |x_{k-1}|^2 = \lVert x \rVert^2$，且移位$(L x)_k = x_{k+1}$满足$U L = L U = I$。所以$U$是保持范数的双射。对所有$x$和$y$，有$\langle y, U x \rangle = \sum_k \overline{y_k} \, x_{k-1} = \sum_k \overline{y_{k+1}} \, x_k = \langle L y, x \rangle$。所以$U^* = L = U^{-1}$，且$U$是酉算子。
2. 由于 $\lVert U \rVert = 1$，@thm:sptr-closed-bounded将 $\sigma(U)$置于闭单位圆盘内。令 $|z| < 1$。则 $- U (I - z U^*) = z U U^* - U = z - U$。由于 $\lVert z U^* \rVert = |z| < 1$，因子 $I - z U^*$由 @prop:cmap-neumann可逆，且 $U$可逆。因此 $z \notin \sigma(U)$。
3. 设$U x = z x$。则对所有$k$有$x_{k-1} = z x_k$。若$z = 0$，则$x = 0$。否则$x_k = z^{-k} x_0$，所以$|x_k| = |z|^{-k} |x_0|$。当$k \to \infty$或$k \to -\infty$时，这些模不趋于$0$，除非$x_0 = 0$。所以$x = 0$。
4. $((z - U) x)_k = z x_k - x_{k-1}$。对$2 \le k \le n$，这是$(z^{1-k} - z^{1-k})/\sqrt{n} = 0$。在$k = 1$处为$1/\sqrt{n}$，在$k = n + 1$处为$- z^{-n}/\sqrt{n}$，其他位置为$0$。所以$\lVert (z - U) x \rVert = \sqrt{2/n}$，而$\lVert x \rVert = 1$。因此圆上的每个$z$都是近似特征值，由第2部分知$\sigma(U)$就是这个圆。酉算子是正规的，所以由@thm:sptr-normal-radius，$U$没有剩余谱。结合第3部分，$\sigma(U) = \sigma_c(U)$。右移$S$在$\ell^2$上的谱是整个闭圆盘，开圆盘是它的剩余谱。在$\ell^2(\mathbb{Z})$上，右移是满射，开圆盘不再属于谱。
:::

::: solution exr:sptr-jordan-three
1. 设 $D = \operatorname{diag}(1, e^{it}, e^{2it})$。$D^* J D$中除 $0$ 之外的项只有 $e^{-i(j-1)t} \, e^{ijt} = e^{it}$，位于位置 $(j, j+1)$ 处，因此 $D^* J D = e^{it} J$。由于 $\langle x, D^* J D x \rangle = \langle D x, J D x \rangle$，且 $D$ 把单位球面映到自身，故 $W(e^{it} J) = W(J)$，即 $e^{it} W(J) = W(J)$。集合 $W(J)$ 是紧集，因为它是单位球面的连续像；由 @exr:cip-numerical-range 知它是凸集，并且它包含 $0 = \langle e_1, J e_1 \rangle$。设 $s$ 为其最大模。于是它包含半径为 $s$ 的圆，而半径为 $s$ 的圆盘中每一点都位于该圆的一条弦上。因此 $W(J)$ 是半径为 $s$ 的闭圆盘。
2. 通过旋转，$s$是单位向量上$\operatorname{Re} \langle x, J x \rangle = \langle x, \frac12 (J + J^*) x \rangle$的最大值，由瑞利商可知，这是$G = \frac12 (J + J^*)$的最大特征值。矩阵$G$在对角线附近有$\frac12$，其余位置为$0$，且$\det(\lambda - G) = \lambda^3 - \frac12 \lambda$。因此$s = 1/\sqrt2 = \frac{\sqrt2}{2}$。
:::

::: solution exr:sptr-products
1. 由于$(I - A C) E = I$，$E - A C E = I$，以及
$$ (I - C A)(I + C E A) = I - C A + C (E - A C E) A = I - C A + C A = I . $$
同样地，$E (I - A C) = I$得到$(I + C E A)(I - C A) = I - C A + C (E - E A C) A = I$。
2. 对于$z \ne 0$，有$z - A C = z \big( I - (A/z) C \big)$和$z - C A = z \big( I - C (A/z) \big)$。把第1部分应用于$A/z$和$C$，也应用于$C$和$A/z$，可知一个有有界逆当且仅当另一个有有界逆。因此，两者的谱在$0$之外一致。
3. 假设 $A C - C A = I$。则 $z - A C = (z - 1) - C A$，所以 $\sigma(A C) = \Lambda + 1$，其中 $\Lambda = \sigma(C A)$。由第2部分，$\Lambda \cup \{0\} = (\Lambda + 1) \cup \{0\}$；且由 @thm:sptr-nonempty 可知 $\Lambda$ 是紧的且非空。设 $z \in \Lambda$ 的实部最大，为 $s$。则 $z + 1 \in \Lambda \cup \{0\}$，且 $z + 1 \notin \Lambda$，所以 $z + 1 = 0$ 和 $s = -1$。现在设 $w \in \Lambda$ 的实部最小，为 $q \le -1$。则 $w \ne 0$，所以 $w = v + 1$，其中 $v \in \Lambda$；并且 $\operatorname{Re} v = q - 1 < q$。这与 $w$ 的选择矛盾。
:::

::: solution exr:sptr-radius-rules
1. $(A C)^n = A (C A)^{n-1} C$，所以$\lVert (A C)^n \rVert^{1/n} \le (\lVert A \rVert \lVert C \rVert)^{1/n} \big( \lVert (C A)^{n-1} \rVert^{1/(n-1)} \big)^{(n-1)/n}$。如果$A = 0$或$C = 0$，则两个半径都是$0$。否则右边趋近于$r(C A)$，所以$r(A C) \le r(C A)$，而另一个不等式由对称性得出。
2. 由于$A C = C A$，有$(A C)^n = A^n C^n$和$\lVert (A C)^n \rVert^{1/n} \le \lVert A^n \rVert^{1/n} \lVert C^n \rVert^{1/n} \to r(A) r(C)$。对于和，设$a > r(A)$和$c > r(C)$。由@thm:sptr-gelfand可知，存在$m$，使得$\lVert A^k \rVert \le m a^k$和$\lVert C^k \rVert \le m c^k$对所有$k \ge 0$成立。二项式定理适用于可交换算子，因此
$$ \lVert (A + C)^n \rVert \le \sum_{k=0}^{n} \binom{n}{k} \lVert A^k \rVert \lVert C^{n-k} \rVert \le m^2 (a + c)^n . $$
所以 $r(A + C) \le a + c$，且 $r(A + C) \le r(A) + r(C)$。
3. $A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$和$C = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$有$A^2 = C^2 = 0$，所以$r(A) = r(C) = 0$。和的特征值是$\pm 1$和$A C = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$，所以$r(A + C) = r(A C) = 1$。
:::

::: solution exr:sptr-self-adjoint
1. $\langle x, (z - T) x \rangle = z \lVert x \rVert^2 - \langle x, T x \rangle$，且$\langle x, T x \rangle$是实数。因此虚部为$t \lVert x \rVert^2$，由柯西-施瓦茨不等式得$|t| \lVert x \rVert^2 \le \lVert x \rVert \lVert (z - T) x \rVert$。
2. 对于单位向量 $x$，有 $c = \langle x, T x \rangle \in [a, b]$，以及 $\lVert (z - T) x \rVert \ge |\langle x, (z - T) x \rangle| = |z - c| \ge \operatorname{dist}(z, [a, b])$。再按比例推广到所有 $x$。
3. 设 $d = \operatorname{dist}(z, [a, b]) > 0$。由第2部分，$z - T$ 是一一的，且由 @thm:bop-closed-range 知其值域是闭的。它的伴随算子是 $\overline{z} - T$，且 $\operatorname{dist}(\overline{z}, [a, b]) = d$，因此伴随算子是一一的；由 @prop:sptr-kernel-range 知 $z - T$ 的值域是稠密的。所以 $z - T$ 是满射，且其逆的范数至多为 $1/d$。
4. 形式$[x, y] = \langle x, P y \rangle$在$x$上是共轭线性的，在$y$上是线性的，具有$[y, x] = \overline{[x, y]}$因为$P^* = P$，且$[x, x] \ge 0$。选择$\gamma$满足$|\gamma| = 1$和$\gamma [x, y] = |[x, y]|$。对于实数$\tau$，
$$ 0 \le [x + \tau \gamma y, x + \tau \gamma y] = [x, x] + 2 \tau \, |[x, y]| + \tau^2 [y, y] . $$
若$[y, y] > 0$，此二次方程的判别式至多为$0$。若$[y, y] = 0$，函数$\tau$的线性部分不变号，因此$[x, y] = 0$。在两种情况下均成立$|[y, x]|^2 \le [x, x] [y, y]$。取单位向量$x_n$，满足$\langle x_n, T x_n \rangle \to b$，于是有$[x_n, x_n] \to 0$和$y = P x_n$：
$$ \lVert P x_n \rVert^4 = |[P x_n, x_n]|^2 \le [x_n, x_n] \, \langle P x_n, P^2 x_n \rangle \le [x_n, x_n] \, \lVert P \rVert^3 \to 0 . $$
所以 $(b - T) x_n \to 0$，$b$是近似特征值，且 $b \in \sigma(T)$。对于 $a$，将其应用于 $-T$，其最大值为 $-a$。
:::

::: solution exr:sptr-boundary
1. 由于$\sigma(T)$是闭集，有$z \in \sigma(T)$和$\operatorname{dist}(z_n, \sigma(T)) \le |z_n - z|$。由@eq:sptr-distance得$\lVert R(z_n) \rVert \ge 1/|z_n - z| \to \infty$。
2. 由范数的定义，这样的$y_n$存在。写出$(z - T) x_n = (z - z_n) x_n + (z_n - T) x_n$，其中$(z_n - T) x_n = y_n / \lVert R(z_n) y_n \rVert$。因此$\lVert (z - T) x_n \rVert \le |z - z_n| + 2/\lVert R(z_n) \rVert \to 0$。
3. $\lVert (z - S) x \rVert \ge \big| \lVert S x \rVert - |z| \lVert x \rVert \big| = |1 - |z|| \, \lVert x \rVert$。所以 $S$ 的一个近似特征值位于该圆上，由 @prop:sptr-boundary 可知，$\sigma(S)$ 的每个边界点也位于该圆上。因此 $\sigma(S) \cap \mathbb{D}$ 是开集，且它在 $\mathbb{D}$ 中是闭集。它包含 $0$，因为 $S$ 不是满射。圆盘 $\mathbb{D}$ 是连通的，所以 $\mathbb{D} \subseteq \sigma(S)$。由于 $\sigma(S)$ 是闭集且 $\lVert S \rVert = 1$，故 $\sigma(S) = \overline{\mathbb{D}}$。
:::

::: solution exr:sptr-numerical-range-operators
1. 设 $\lVert f \rVert = 1$。则 $\langle f, M f \rangle = \int_0^1 x |f(x)|^2 \, dx$ 和 $1 - \langle f, M f \rangle = \int_0^1 (1 - x) |f(x)|^2 \, dx$。由于 $x > 0$ 且 $1 - x > 0$ 对于 $0 < x < 1$ 成立，每个积分是 $0$ 的充要条件是 $f = 0$ 几乎处处成立。因此两个积分均为正，且 $W(M) \subseteq (0, 1)$。设 $0 < t < 1$，取 $n$ 与 $I = [t - \frac{1}{2n}, t + \frac{1}{2n}] \subseteq [0, 1]$。对于 $f = \sqrt{n} \, \mathbb{1}_I$，有 $\lVert f \rVert = 1$ 和 $\langle f, M f \rangle = n \int_I x \, dx = t$。所以 $W(M) = (0, 1)$，这不是一个闭集。它的闭包是 $[0, 1] = \sigma(M)$，函数 @thm:sptr-self-adjoint 在 $a = 0$ 和 $b = 1$ 处的值未被达到。
2. 由于$(S x)_k = x_{k-1}$与$x_0 = 0$及$(S^* x)_k = x_{k+1}$，
$$ \langle x, T x \rangle = \sum_{k \ge 2} \overline{x_k} \, x_{k-1} + \sum_{k \ge 1} \overline{x_k} \, x_{k+1} = \sum_{k \ge 1} \overline{x_{k+1}} \, x_k + \overline{\sum_{k \ge 1} \overline{x_{k+1}} \, x_k} , $$
这就是$2 \operatorname{Re} \sum_{k \ge 1} \overline{x_{k+1}} \, x_k$。由$2 p q \le p^2 + q^2$可知，
$$ |\langle x, T x \rangle| \le \sum_{k \ge 1} 2 |x_k| |x_{k+1}| \le \sum_{k \ge 1} \big( |x_k|^2 + |x_{k+1}|^2 \big) \le 2 \lVert x \rVert^2 . $$
若$|\langle x, T x \rangle| = 2 \lVert x \rVert^2$，则中间不等式取等号，因此$|x_k| = |x_{k+1}|$对所有$k$成立。于是$|x_k|$为常数，又因为$x \in \ell^2$，故它等于$0$。所以$|\langle x, T x \rangle| < 2$对单位向量$x$成立。
3. 由第2部分，$\langle u, T u \rangle = 2 \sum_{k=1}^{n-1} \frac1n = \frac{2 (n - 1)}{n}$。对于$v$，每一项都改变符号，因为$(-1)^{k+1} (-1)^k = -1$，所以$\langle v, T v \rangle = - \frac{2 (n - 1)}{n}$。设$n \ge 2$。则$u$与$v$线性无关，因此 $x_s = ((1 - s) u + s v)/\lVert (1 - s) u + s v \rVert$ 是单位向量，其中 $0 \le s \le 1$；并且它连续依赖于 $s$。函数 $s \mapsto \langle x_s, T x_s \rangle$ 是连续的实值函数，因为 $T$ 是自伴的。由介值定理，它取遍 $- \frac{2(n - 1)}{n}$ 与 $\frac{2(n - 1)}{n}$ 之间的每一个值。令 $n \to \infty$。由第2部分，$W(T) = (-2, 2)$。
4. 由第3部分可知，@thm:sptr-self-adjoint中的$a$和$b$分别为$-2$和$2$，因此两者均属于$\sigma(T)$。若 $x$ 是相应于 $\pm 2$ 的单位特征向量，则会有 $\langle x, T x \rangle = \pm 2$，这与第2部分矛盾。所以 $\pm 2$ 不是特征值。由 @thm:sptr-normal-radius 知，$T$ 没有剩余谱，因此 $\pm 2$ 位于 $\sigma_c(T)$ 内。
:::

::: solution exr:sptr-toeplitz-hausdorff
1. 设$\alpha = \langle u, T u \rangle$，并设$\beta = \langle v, T v \rangle$。若$v = c u$，则$|c| = 1$和$\beta = \alpha$。否则$E$的维数为$2$。对于$x \in E$，有$\langle x, P T x \rangle = \langle P x, T x \rangle = \langle x, T x \rangle$。因此 $P T$ 在 $E$ 上的数值域包含于 $W(T)$，并包含 $\alpha$ 和 $\beta$。由 @exr:cip-numerical-range 知它是凸集，因此它包含从 $\alpha$ 到 $\beta$ 的线段。
2. 对于单位向量$x$，$|\langle x, (z - T) x \rangle| = |z - \langle x, T x \rangle| \ge d$，由柯西-施瓦茨不等式得$\lVert (z - T) x \rVert \ge d$。由于$\langle x, T^* x \rangle = \langle T x, x \rangle$是$\langle x, T x \rangle$的共轭，$W(T^*)$是$W(T)$的共轭，且$\overline{z}$到其闭包的距离为$d$。同样的论证也适用。
3. 由第2部分及@thm:bop-closed-range，$z - T$ 是一一的，且其值域是闭的。它的伴随算子 $\overline{z} - T^*$ 是一一的，因此由 @prop:sptr-kernel-range 知其值域是稠密的。所以 $z - T$ 是可逆的，且 $z \notin \sigma(T)$。
4. 对于单位向量$x$，$|\langle x, S x \rangle| \le \lVert x \rVert \lVert S x \rVert = 1$，等号成立仅当$S x$是$x$的倍数，而@ex:sptr-shift-no-eigenvalue排除了这种情况。因此$W(S) \subseteq \mathbb{D}$，且由第3部分得$\overline{\mathbb{D}} = \sigma(S) \subseteq \overline{W(S)} \subseteq \overline{\mathbb{D}}$。酉算子 $U = \operatorname{diag}(e^{ikt})$ 给出 $U^* S U = e^{-it} S$，所以 $W(S)$ 在旋转下不变，如 @exr:sptr-jordan-three 所示。设 $w \in \mathbb{D}$。存在某个 $p \in W(S)$ 满足 $|p| > |w|$，因为 $\overline{W(S)} = \overline{\mathbb{D}}$。半径为 $|p|$ 的圆位于 $W(S)$ 内，而 $w$ 位于该圆的一条弦上。由第1部分得 $w \in W(S)$。所以 $W(S) = \mathbb{D}$。
:::

::: solution exr:sptr-gelfand-ring
1. 若$\lVert 1 - b \rVert < 1$，则诺伊曼（Neumann）级数$\sum_n (1 - b)^n$在$A$中收敛，因为$\lVert (1 - b)^n \rVert \le \lVert 1 - b \rVert^n$，且其和是$b$的逆。@thm:sptr-closed-bounded的证明逐字适用，只需把$z - T$换成$z 1 - a$。
2. 解析恒等式与@lem:sptr-cauchy-riemann对$g(z) = f(R(z))$成立，适用于$f \in A^*$，证明方法相同。若$\sigma(a)$为空集，则平均值给出$f(a^{-1}) = 0$对所有$f$成立，因此由范数泛函得$a^{-1} = 0$，与$a^{-1} a = 1 \ne 0$矛盾。对于该公式，@prop:sptr-polynomial-mapping中的分解给出$z^n \in \sigma(a^n)$对$z \in \sigma(a)$成立，故得$|z|^n \le \lVert a^n \rVert$。@thm:sptr-gelfand在$h(z) = z^{n+1} f(R(z))$下的证明给出$|f(a^n)| \le C_\rho \rho^{n+1} \lVert f \rVert$对$\rho > r(a)$成立，因而得$\lVert a^n \rVert \le C_\rho \rho^{n+1}$。
3. 记函数$z$为$\zeta$。在$A$中，$w - \zeta$有逆当且仅当它在圆上无零点，即$|w| \ne 1$。所以$A$中的谱就是这个圆。在$B$中，当$|w| > 1$时，级数$\sum_n \zeta^n w^{-n-1}$在圆上一致收敛到$1/(w - \zeta)$，所以这些$w$不在谱中。$B$中的逆也是$A$中的逆，所以这个圆包含在$B$的谱中。设$|w| < 1$，并设$c \in B$是$w - \zeta$的逆。取多项式$p_n \to c$，使其在圆上一致收敛。多项式$q_n(z) = (w - z) p_n(z) - 1$在圆上一致趋于$0$。由最大模原理（@cor:cif-maximum-boundary），它们在$\overline{\mathbb{D}}$上一致趋于$0$。但对每个$n$，都有$q_n(w) = -1$。所以$B$的谱是$\overline{\mathbb{D}}$。
:::

::: solution exr:sptr-volterra-compute
表中给出了$N = 800$的近似值。

| $n$ | $\lVert V_N^n \rVert$ | $1/n!$ | $\lVert V_N^n \rVert^{1/n}$ | $(1/n!)^{1/n}$ | $n! \, \lVert V_N^n \rVert$ |
| --- | --- | --- | --- | --- | --- |
| $1$ | $0.63662$ | $1$ | $0.6366$ | $1$ | $0.6366$ |
| $2$ | $0.28441$ | $0.5$ | $0.5333$ | $0.7071$ | $0.5688$ |
| $3$ | $0.090812$ | $0.16667$ | $0.4495$ | $0.5503$ | $0.5449$ |
| $5$ | $4.3852 \cdot 10^{-3}$ | $8.3333 \cdot 10^{-3}$ | $0.3376$ | $0.3839$ | $0.5262$ |
| $10$ | $1.4133 \cdot 10^{-7}$ | $2.7557 \cdot 10^{-7}$ | $0.2065$ | $0.2208$ | $0.5129$ |
| $15$ | $3.8897 \cdot 10^{-13}$ | $7.6472 \cdot 10^{-13}$ | $0.1488$ | $0.1557$ | $0.5087$ |
| $20$ | $2.0830 \cdot 10^{-19}$ | $4.1103 \cdot 10^{-19}$ | $0.1164$ | $0.1204$ | $0.5068$ |

1. 对五位数字而言，第一个值为$\lVert V \rVert = 2/\pi$，与@ex:bop-volterra-norm一致。每个值都低于上界$1/n!$；当$n$较大时，大约小一个因子$2$。
2. 估计值递减到$0$，正如@prop:sptr-volterra所述，但很慢。由斯特林公式，$(1/n!)^{1/n}$的性态像$e/n$，估计值贴近这个上界。
3. 乘积递减，似乎稳定在$\frac12$附近。这是从表中观察到的，本章没有证明。
:::

::: solution exr:sptr-lean
第1问的一个解是

```lean
example {A : Type*} [NormedRing A] [NormedAlgebra ℂ A] [CompleteSpace A] [Nontrivial A]
    (a : A) : ∃ z : ℂ, ¬ IsUnit (algebraMap ℂ A z - a) := by
  obtain ⟨z, hz⟩ := spectrum.nonempty a
  exact ⟨z, hz⟩
```
属于关系`z ∈ spectrum ℂ a`按定义就是命题`¬ IsUnit (algebraMap ℂ A z - a)`，所以`hz`具有所需的类型。

第2问中，`[Nontrivial A]`说明$A$有两个不同元素，所以$1 \ne 0$；对$A = B(X)$，这成立当且仅当$X \ne \{0\}$。`[CompleteSpace A]`与$X$的完备性相对应，因为$X$蕴含$B(X)$完备。在$A = B(X)$和$a = T$下，$z \in$`spectrum ℂ T`说明$z - T$在$B(X)$中无逆，这正是$z \in \sigma(T)$。
:::
