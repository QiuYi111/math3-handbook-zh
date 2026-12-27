---
title: 答案与解法
---

## 自测

::: answer chk:rsym-opening
1. $\langle s_p x, s_p y \rangle = 4\langle x, p \rangle \langle y, p \rangle - 2\langle x, p \rangle \langle p, y \rangle - 2\langle x, p \rangle \langle p, y \rangle + \langle x, y \rangle = \langle x, y \rangle$. 不动点满足$x = \langle x, p \rangle p$，所以它是$p$或$-p$。
2. 是：绕经过该点且与轴垂直的直线旋转$180°$。
3. $A \mapsto 16A^{-1}$在等距变换$A \mapsto \frac{1}{4}A$之后、变换$A \mapsto 4A$之前为$S$。
:::

::: answer chk:rsym-definition
1. 最后：新的测地线延伸到$2t_0$，而只有当$t_0 > \frac{b}{2}$时，这才晚于$b$。
2. 不对，它不完整，与@thm:rsym-homogeneous相矛盾。
3. 绕赤道这条轴旋转角度$t$。当$t \in 2\pi\mathbb{Z}$时，它是恒等变换。
:::

::: answer chk:rsym-local
1. $R$将三个向量映射为一个，因此四个符号相互抵消，无需任何条件。
2. $M$不是单连通的，因为$\pi_1(L(5, 1)) \cong \mathbb{Z}/5$。映射$L$保持曲率。
3. 不对，它局部对称，但它的基本群不是阿贝尔群，与@exr:rsym-abelian相矛盾。
:::

::: answer chk:rsym-pairs
1. 第二、三条可能不成立。第一条对每个子群都成立。
2. $K$被嵌入，因此$h_i \to e$在$G$中推出$h_i \to e$在$K$中。它具有闭合性，所以$G/K$是一个豪斯多夫空间。紧致性仅用于@thm:rsym-pair中的内积。
3. 元素$(a, a)$作用于$x \mapsto axa^{-1}$，因此它作用于$T_1U$的方式为$\mathrm{Ad}(a)$。对于$\mathrm{SU}(2)$而言，这些是$\mathbb{R}^3$的旋转。
:::

::: answer chk:rsym-curvature
1. $R(X, Y)Z$保持不变，而$K$除以$c$。
2. 当且仅当$[\mathfrak{p}, \mathfrak{p}] = 0$，因为$[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k}$，$\mathfrak{k} \cap \mathfrak{p} = 0$。同样，李三重系是子代数当且仅当它是阿贝尔的。
3. 由@eq:rcur-cpn，对正交归一向量$u, v$$R(u, v)v = u + 3\langle u, iv \rangle iv$。取$u = e_1$和$v = \frac{1}{\sqrt{2}}(ie_1 + e_2)$。则$\langle u, iv \rangle \ne 0$，且$iv = \frac{1}{\sqrt{2}}(-e_1 + ie_2)$不属于$u$与$v$所张成的平面。
:::

::: answer chk:rsym-duality
1. 三者皆非。因数是$M_+ = S^2$和$M_- = \mathbb{H}^2$，而$M_0$是一个点。
2. 它是平坦的，因为由@prop:rsym-dual得$R^* = 0$。
3. 矩阵$i \cdot 1$属于$\mathfrak{k}$，且与$\mathfrak{p}$中所有元素可交换。
:::

::: answer chk:rsym-spd
1. $\sqrt{2}\log 4 \approx 1.961$和$\sqrt{3}\log 4 \approx 2.401$。
2. 当且仅当$VW = WV$，对于线性无关的$V, W$，因为$\operatorname{tr}([V, W]^2) = -|[V, W]|^2$。
3. 两种情况都是。测地线分别是$4^t \cdot 1$和$\operatorname{diag}(1, 4^t)$，它们都沿线段行进。
:::

::: answer chk:rsym-rank
1. 两者秩都是$2$。每个因子中的一条测地线给出一个平坦子空间$S^2 \times \mathbb{H}^2$。
2. 两个元素相等的矩阵。它们与某些非对角矩阵可交换。
3. 因子$\mathbb{R}$。它使秩$n - 1$增加$1$。
:::

::: answer chk:rsym-uses
1. 是。设$C \supseteq \mathrm{O}(n)$是紧集。它在哈达玛流形$\mathcal{P}_n$中有不动点$P$。与@cor:rsym-maximal-compact中一样，$P = c \cdot 1$，所以对$g \in C$有$gg^{\mathsf{T}} = 1$。
2. 不对。对于相等的权重，$f$有两个最小点，即两点之间的两个中点。
3. 它们可交换，所以是$\operatorname{diag}(\sqrt[3]{8}, \sqrt[3]{27}) = \operatorname{diag}(2, 3)$。
:::

## 练习题

::: solution exr:rsym-cylinder
$s(e^{i\theta}, y) = (e^{i(2a - \theta)}, 2b - y)$是乘积空间上的等距变换，它固定该点，且在该点的导数为$-1$。不动点满足$y = b$和$e^{i\theta} = \pm e^{ia}$。所以共有两个。
:::

::: solution exr:rsym-diagonal
$A^{-1}B = \operatorname{diag}(2, 1, \frac{1}{4})$。对数的值为$\log 2$、$0$和$-2\log 2$，所以$d = \sqrt{5}\log 2 \approx 1.550$。这些矩阵可交换，所以中间项是$A^{1/2}B^{1/2} = \operatorname{diag}(\sqrt{2}, 2, 2)$。
:::

::: solution exr:rsym-rank-products
对于$S^2 \times S^2$，有$\mathfrak{p} = \mathfrak{p}_1 \oplus \mathfrak{p}_2$，且各部分是阿贝尔的。阿贝尔子空间在$\mathfrak{p}_1$和$\mathfrak{p}_2$中的像也是阿贝尔的。这些像的维数至多为$1$，因为$S^2$中$K = 1$。所以秩为$2$，两个大圆的乘积是极大平坦子流形。环面是平坦的，所以它的秩为$2$，极大平坦子流形是$T^2$。
:::

::: solution exr:rsym-h2-brackets
$[E_1, E_2] = 2U$、$[U, E_1] = -2E_2$和$[U, E_2] = 2E_1$。这里$\mathfrak{p} = \mathbb{R}E_1 + \mathbb{R}E_2$和$\mathfrak{k} = \mathbb{R}U$。所以$[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k}$、$[\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p}$和$[\mathfrak{k}, \mathfrak{k}] = 0$。
:::

::: solution exr:rsym-product
如果$M$和$N$是对称的，那么$(x, y) \mapsto (s_p(x), s_q(y))$是$(p, q)$处的对称变换。

反过来，设$s$是$M \times N$在$(p, q)$处的对称变换。由@thm:rsym-homogeneous，乘积是完备的，所以$M$是完备的。每个$x \in M$都是某个$v$的$\exp_p v$。由@eq:rsym-exp，$s(\exp_p v, q) = (\exp_p(-v), q)$。所以$s$把$M \times \{q\}$映射到自身，又由于$s \circ s = \mathrm{id}$，所以是映到自身。其限制是$M$的等距变换，固定点为$p$，导数为$-1$。$N$也同样成立。
:::

::: solution exr:rsym-transport
设$c$由从$p_{i-1}$到$p_i$的测地线组成，其中$i = 1, \dots, m$。由@prop:rsym-transvection，沿第$i$条测地线的平行移动是传递变换$\varphi_i$在$p_{i-1}$处的导数，其中$\varphi_i(p_{i-1}) = p_i$。所以沿$c$的平行移动是$\varphi_m \circ \dots \circ \varphi_1$在$p$处的导数。若$q = p$，则该等距变换固定$p$。

在$S^2$上取顶点为$e_1, e_2, e_3$的三角形。三条传递变换分别是绕$e_3$、$e_1$、$e_2$旋转$90°$。第一条把$e_2$映到$-e_1$，第二条固定$-e_1$，第三条把它映到$e_3$。所以乘积固定$e_1$，并把$e_2$映到$e_3$。它是绕$p = e_1$旋转$90°$。
:::

::: solution exr:rsym-invariance
地图$A \mapsto A^{-1}$和$A \mapsto CAC^{\mathsf{T}}$是根据@thm:rsym-spd的等距变换，因此保持$d$。设$P$为从$A$到$B$的测地线的中点。由@eq:rsym-exp可知，其对称性$X \mapsto PX^{-1}P$交换$A$和$B$。
:::

::: solution exr:rsym-closed-geodesics
将$M = G/K$写成@prop:rsym-converse的形式。由@prop:hori-isometry-compact，群$G$是紧致的。设$X \in \mathfrak{p}$是单位向量，令$T$为$\{\exp(tX)\}$在$G$中的闭包。它是紧致连通阿贝尔群，由@thm:lgp-closed-subgroup的证明可知它也是李群。由于$\sigma(\exp tX) = \exp(-tX)$，对所有$a \in T$有$\sigma(a) = a^{-1}$。所以$T$的李代数包含于$\mathfrak{p}$中。它阿贝尔且包含$X$，秩为$1$，所以它是$\mathbb{R}X$。所以$T$是维数为$1$的紧致连通群，是一个圆，且对某个$t > 0$有$\exp(tX) = e$。因此$\exp(tX)o$是闭合测地线。

设$Y$是$\mathfrak{p}$中另一个单位向量。直线$\mathbb{R}X$和$\mathbb{R}Y$是极大阿贝尔的。由@thm:rsym-maximal-flats，存在$k \in K$满足$\mathrm{Ad}(k)X = \pm Y$。所以$k$把一条测地线映到另一条，方向可能相反，周期相等。对于从其他点出发的测地线，利用$G$的可迁性。
:::

::: solution exr:rsym-determinant
设$S = A^{-1/2}BA^{-1/2}$，其特征值为$\lambda_i > 0$。则$\det\gamma(t) = \det A \, (\det S)^t = \det A \, (\frac{\det B}{\det A})^t$。这就是该公式。

在线段$(1 - t)A + tB = A^{1/2}((1 - t) + tS)A^{1/2}$上，行列式为$\det A\prod_i(1 - t + t\lambda_i)$。对数函数是凹函数，所以$\log(1 - t + t\lambda_i) \ge t\log\lambda_i$。对$i$求和得到结论。对$0 < t < 1$，对数取等号当且仅当所有$\lambda_i = 1$相等。所以两者相等当且仅当$A = B$或$t \in \{0, 1\}$。
:::

::: solution exr:rsym-abelian
*每一类都含有一条测地环。* 设$\tilde{p}$位于$p$的上方，落在万有覆叠中，由@cor:hori-covering-complete知万有覆叠是完备的。$p$处的环$c$提升为从$\tilde{p}$到某个位于$p$上方的$\tilde{p}'$的路径。从$\tilde{p}$到$\tilde{p}'$的最短测地线两端相同，所以它的像是$c$所在类中的一条测地环。

*对称变换把它反向。* 设$\gamma \colon \mathbb{R} \to M$是测地线，$\gamma(0) = \gamma(1) = p$且非常值。对它的传递变换有$\gamma(t + 1) = \tau_t\tau_1(p) = \tau_t(p) = \gamma(t)$。所以$s_p(\gamma(t)) = \gamma(-t) = \gamma(1 - t)$，即把环反向走。

所以$\pi_1(M, p)$的同态$(s_p)_*$是$\alpha \mapsto \alpha^{-1}$。因此对所有$\alpha, \beta$有$\beta^{-1}\alpha^{-1} = (\alpha\beta)^{-1} = \alpha^{-1}\beta^{-1}$，故该群是阿贝尔的。
:::

::: solution exr:rsym-cpn-dual
*第一部分.* 因为$\operatorname{Re} v^*w = 0$，所以有$v^*w = i\tau$，其中包含$\tau \in \mathbb{R}$。矩阵的乘积得到
$$ [X_v, X_w] = \begin{pmatrix} -2i\tau & 0 \\ 0 & wv^* - vw^* \end{pmatrix} , \qquad [[X_v, X_w], X_w] = X_u \ \text{ with } \ u = (wv^* - vw^*)w + 2i\tau w = 3i\tau w - v . $$
由@eq:rsym-curvature$K = \langle -u, v \rangle = 1 - 3\operatorname{Re}((i\tau w)^*v) = 1 + 3\tau^2$。这里$\tau^2 = \langle iw, v \rangle^2$，因此这是@eq:rcur-cpn。所有$\tau \in [-1, 1]$都出现，且$1 \le K \le 4$。

*第二部分.* 由@prop:rsym-dual可知，对偶空间的曲率来自$-4$到$-1$。对于$\tau = \pm 1$，平面是复线$v$。对于$\tau = 0$，它是具有$v^*w = 0$的平面。在这两种情况下，$u$位于该平面内，且与$X_v$的括号也位于该平面内。因此这些平面是李三重系统。它们与具有$K = -4$和$K = -1$（@prop:rsym-triple）的完全测地面相切。
:::

::: solution exr:rsym-conjugate
由@eq:rsym-curvature$R(Y, X)X = -[[Y, X], X] = -(\operatorname{ad} X)^2 Y$。左边在$Y$上关于$R$的对称性是对称的。将沿$\gamma$的雅可比场写为$J(t) = d(\exp tX)j(t)$，其中包含$j(t) \in \mathfrak{p}$。映射$d(\exp tX)$是平行移动，并保持$R$。因此$j'' = (\operatorname{ad} X)^2 j$。

在$\mathfrak{p}$的特征基$e_1, \dots, e_N$下，满足$j(0) = 0$的解是如下项的和：对应特征值$-\lambda^2$的$\sin(\lambda t)e_j$，对应$0$的$te_j$，以及对应$\mu^2 > 0$的$\sinh(\mu t)e_j$。只有第一类在$t > 0$时取到零，零点为$t = \frac{\pi m}{\lambda}$。$\gamma(t)$的重数是满足特征值$-\lambda^2 < 0$且$\lambda t \in \pi\mathbb{Z}$的$e_j$的个数。

对于$S^n$，特征值$-1$的重数为$n - 1$，共轭点位于$\pi m$。对于$\mathbb{C}P^n$和$X = X_w$，最后一个解给出特征值$-4$在$iw$，以及在$-1$方向上的$2n - 2$，具有$v^*w = 0$。因此，重数为$1$于$\frac{\pi}{2}, \frac{3\pi}{2}, \dots$，重数为$2n - 1$于$\pi, 2\pi, \dots$。对于非紧类型，曲率是$\le 0$，由此没有负特征值，也没有共轭点。
:::

::: solution exr:rsym-polar
设 $A = gg^{\mathsf{T}}$。从 $1$ 到 $A$ 的测地线是 $A^t$。设 $p = A^{1/2}$ 为其中点，且 $k = p^{-1}g$。则 $kk^{\mathsf{T}} = p^{-1}Ap^{-1} = 1$，因此 $k \in \mathrm{O}(n)$ 且 $g = pk$。若此外 $g = p'k'$，则 $p'^2 = gg^{\mathsf{T}} = A$。所以 $p'$ 是从 $1$ 到 $A$ 的唯一测地线的中点，且 $p' = p$，$k' = k$。

映射$(p, k) \mapsto pk$是光滑的，且是双射。由@thm:rsym-spd、$\exp_1$可知，$A^{1/2} = \exp_1(\frac{1}{2}\exp_1^{-1}(A))$关于$A$是光滑依赖的。因此，$p$和$k = p^{-1}g$关于$g$是光滑依赖的。
:::

::: solution exr:rsym-sl3
取$V$的一个正交归一特征基，其特征值为$\mu_1, \mu_2, \mu_3$。矩阵$[V, W]$的元素为$(\mu_a - \mu_b)W_{ab}$。所以
$$ K(V, W) = -\tfrac{1}{4}|[V, W]|^2 = -\tfrac{1}{4}\sum_{a \ne b}(\mu_a - \mu_b)^2 W_{ab}^2 . $$
这里 $(\mu_a - \mu_b)^2 \le 2(\mu_a^2 + \mu_b^2) \le 2$ 和 $\sum W_{ab}^2 \le 1$，所以 $K \ge -\frac{1}{2}$。平面 @ex:rsym-spd2，前两个坐标放入后，有 $K = -\frac{1}{2}$。

$K = 0$精确成立当且仅当$V$和$W$可交换，即它们在某个正交基底下对角化。这些是经过$1$的最大平坦面的切平面。

包含$e^{tV}$的最大平坦面属于一个最大阿贝尔子空间，且具有$V \in \mathfrak{a}$，因此属于$V$的三个正交特征线。如果$\mu_a$互不相同，则存在一个。如果其中两个相等，那么它们所在平面内的每一对正交直线都给出一个平坦面，且有无穷多个。
:::

::: solution exr:rsym-tori
度量在$\mathfrak{u}$上定义了一个内积，而$\mathrm{Ad}(U)$保持了这个内积。因此每个$\operatorname{ad} A$都是反对称的，且$\langle [Z, Y], H \rangle = \langle Z, [Y, H] \rangle$。

*第一部分.* 映射 $(\operatorname{ad} A)^2$ 对于 $A \in \mathfrak{t}$ 是对称且可交换的。因此 $\mathfrak{u}$ 有一个基 $e_j$，满足 $(\operatorname{ad} A)^2 e_j = q_j(A)e_j$ 和 $q_j(A)|e_j|^2 = -|[A, e_j]|^2$。若 $q_j = 0$，则 $e_j$ 与 $\mathfrak{t}$ 可交换，所以 $e_j \in \mathfrak{t}$ 由极大性得出。其他二次型 $q_j$ 的零点不覆盖 $\mathfrak{t}$。选取 $H$ 落在这些零点之外。若 $[H, X] = 0$ 对于 $X = \sum x_j e_j$，则 $q_j(H)x_j = 0$ 对所有 $j$ 成立。因此 $X \in \mathfrak{t}$。

*第二部分.* 函数$\varphi(u) = \langle \mathrm{Ad}(u)X, H \rangle$在紧致群$U$上于$u$和$Y = \mathrm{Ad}(u)X$处取得最大值。对每个$Z \in \mathfrak{u}$，函数$\varphi(\exp(tZ)u)$在$t = 0$处的导数为$0 = \langle [Z, Y], H \rangle = \langle Z, [Y, H] \rangle$。因此$[Y, H] = 0$且$Y \in \mathfrak{t}$。

*第三部分.* 设$T$和$T'$为最大环面，其李代数分别为$\mathfrak{t}$和$\mathfrak{t}'$。它们是最大的阿贝尔子代数：对于一个阿贝尔子代数$\mathfrak{s} \supseteq \mathfrak{t}$，其闭包$\exp\mathfrak{s}$是一个环面，包含$T$，如第11.8节所述。设$H' \in \mathfrak{t}'$如第一部分所述。由第二部分可知，存在一个$u$，使得$\mathrm{Ad}(u)H' \in \mathfrak{t}$成立。所有$\mathfrak{t}$都与$\mathrm{Ad}(u)H'$可交换，因此$\mathfrak{t} \subseteq \mathrm{Ad}(u)\mathfrak{t}'$。二者均为最大子代数，故相等，且$T = uT'u^{-1}$。

设 $g \in U$。由 @cor:hori-group-exp $g = \exp X$ 对某个 $X \in \mathfrak{u}$ 成立。由第2部分的 $u$ 得到 $ugu^{-1} = \exp(\mathrm{Ad}(u)X) \in T$。因此 $g$ 位于最大圆圈子群 $u^{-1}Tu$ 中。
:::

::: solution exr:rsym-negative
流形$M$是完备的，所以$\tilde{M}$是完备的、单连通且局部对称的。由@thm:rsym-global可知，它是对称空间。根据$K < 0$和$\dim \ge 2$，得$\operatorname{Ric} < 0$。因此它是非紧型的。如果它包含一个维数为$2$的平坦子流形，则该平坦子流形的切平面将由@lem:rsym-flats和@eq:rsym-curvature具有$K = 0$。所以其秩为$1$。

设$X, Y$为$\mathfrak{p}$中的单位向量。直线$\mathbb{R}X$和$\mathbb{R}Y$是最大阿贝尔的，因此由@thm:rsym-maximal-flats可知，存在某个$k \in K$满足$\mathrm{Ad}(k)X = \pm Y$。若符号为$-1$，则根据对称性$s_o$遵循$k$。所以，保持$o$不变的等距变换在$o$处的单位向量上是传递的。该空间是齐次的，因此等距变换在所有单位切向量上也是传递的。

我们不证明，直接陈述这个列表。除缩放外，$\tilde{M}$是$\mathbb{H}^n$；当$n \ge 2$时，它是对偶空间，即复射影空间$\mathbb{C}P^n$的对偶空间或四元数射影空间的对偶空间；或者是 Cayley 平面的对偶空间，其维数为$16$[@helgason2001]。
:::

::: solution exr:rsym-newton
在$X$处设$L_i = \log(X^{-1/2}A_iX^{-1/2}) = U_i\operatorname{diag}(\mu)U_i^{\mathsf{T}}$。负梯度为$S = \sum w_iL_i$。沿测地线至$A_i$，方向为入口的曲率$(a, b)$，乘以长度的平方，得$-\kappa^2$，由@exr:rsym-sl3可知。因此雅可比场是$\sinh$的倍数，从而得到因子$\kappa\coth\kappa$。用一步牛顿法求解对称矩阵$D$的线性方程$\sum w_iU_i(m_i \circ (U_i^{\mathsf{T}}DU_i))U_i^{\mathsf{T}} = S$。其中$m_i$是因子的矩阵，$\circ$是逐项相乘的结果。然后它将$X$替换为$X^{1/2}e^DX^{1/2}$。

函数`Newton`在`examples/G8/symmetric`中实现了这一点。对于十组随机矩阵以及初始值$A_1$，梯度的长度如下所示。

| 步骤 | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| 牛顿 | $3.43$ | $0.399$ | $1.5 \cdot 10^{-3}$ | $2.8 \cdot 10^{-8}$ | $< 10^{-14}$ |
| @alg:rsym-mean | $3.43$ | $0.951$ | $0.549$ | $0.332$ | $0.210$ |

牛顿需要$4$步来处理误差$10^{-12}$，而@alg:rsym-mean需要$68$。矩阵$CA_iC^{\mathsf{T}}$和$CXC^{\mathsf{T}}$的均值在$10^{-9}$位上一致，正如第3部分@prop:rsym-mean所述。
:::

::: solution exr:rsym-lean
两个符号相互抵消，由`neg_lie`和`lie_neg`可知。

```lean
example {L : Type*} [LieRing L] [LieAlgebra ℝ L] (θ : L →ₗ⁅ℝ⁆ L) {X Y : L}
    (hX : θ X = -X) (hY : θ Y = -Y) : θ ⁅X, Y⁆ = ⁅X, Y⁆ := by
  rw [LieHom.map_lie, hX, hY, neg_lie, lie_neg, neg_neg]
```
:::
