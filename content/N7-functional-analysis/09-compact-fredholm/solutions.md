---
title: 答案与解法
---

## 自我检测

::: answer chk:fred-examples
1. 这里 $\int_0^1 y \cdot y \, dy = \frac13$，所以 $(1 - \frac{\lambda}{3}) c = \frac13$ 和 $c = \frac{1}{3 - \lambda}$。解是 $f = x + \frac{\lambda x}{3 - \lambda} = \frac{3 x}{3 - \lambda}$。
2. 是的，因为$\int_0^1 y (y^2 - \frac12) \, dy = \frac14 - \frac14 = 0$。解是$f = x^2 - \frac12 + t x$对于$t \in \mathbb{K}$。
3. $B_{11} = \int_0^1 1 = 1$，$B_{12} = B_{21} = \int_0^1 x \, dx = \frac12$和$B_{22} = \int_0^1 x^2 \, dx = \frac13$。
:::

::: answer chk:fred-compact
1. 是的，秩为$1$：该算子是$x \mapsto f_1(x) \, y_1$，具有$f_1(x) = x_1$和$y_1 = e_1 + e_2$。
2. 是的，$Q^{-1}$和$Q$是有界的，所以$Q^{-1} T Q$由@prop:fred-ideal可知是紧集。
3. $S^* S = I$不是紧算子，因为$\ell^2$的闭单位球不紧（@cor:nsp-compact-ball）。$S S^* x = (0, x_2, x_3, \ldots)$，所以$(I - S S^*) x = x_1 e_1$。该算子的秩为$1$，且是紧算子。
:::

::: answer chk:fred-schauder
1. 对于$y \in \ell^1$和$x \in c_0$，$(D' y)(x) = y(D x) = \sum_n y_n x_n / n$。因此$D'$是$\ell^1$上的对角算子，其元素为$1/n$。由@thm:fred-schauder或@exr:fred-diagonal可知，它是紧算子。
2. $c = \int_0^1 x \, d\delta_{1/2}(x) = \frac12$，所以$A' \delta_{1/2}$是密度为$\frac{y}{2}$的测度。
3. $S'$不是紧致的，由@thm:fred-schauder的逆命题可知。根据证明后的注记，$S^*$，左移算子也不是紧致的。直接可得，$S^* e_{n+1} = e_n$，且$(e_n)$没有收敛的子列。
:::

::: answer chk:fred-riesz
1. $z - T = 0$，因此其核是整个空间，维数无限。不存在矛盾，因为$\frac12 I$在无穷维空间上不是紧算子（@cor:nsp-compact-ball）。
2. $e_2$: $(I - T) e_2 = -e_1 \ne 0$和$(I - T)^2 e_2 = -(I - T) e_1 = 0$。
3. $(z - T)^2 = z^2 - 2 z T + T^2 = z^2 (I - \frac{2}{z} T)$。所以$T_2 = \frac{2}{z} T$，且当$z = 1$时$T_2 = 2 T$成立。
:::

::: answer chk:fred-alternative
1. 是的。$T'$在巴拿赫空间$X^*$上是紧的，由@thm:fred-schauder可得。根据@thm:fred-alternative的第2部分，$\dim \ker(z - T') = \dim \ker(z - T) = 0$。因此$z - T'$是单射；再对$T'$应用第1部分可知，它是满射。
2. 条件是$\int_0^1 y (a + y) \, dy = \frac{a}{2} + \frac13 = 0$，所以$a = -\frac23$。
3. 该方程组为$(I - \lambda u v^{\mathsf{T}}) f = g$，其中$u_i = x_i$、$v_j = w_j x_j$，其行列式为$1 - \lambda \sum_j w_j x_j^2 = 1 - 2 (\frac13 + \frac{h^2}{6}) = \frac{1 - h^2}{3}$。它仅在$h = 1$时才是$0$，即$n = 2$个节点时。
:::

::: answer chk:fred-spectrum
1. 是的。$\ell^2$上以$1/n$为对角元的对角算子是紧的。其特征值为数$1/n$，而由@thm:fred-spectrum的第 3 部分，$0$属于谱。由第 1 部分，没有其他点。区间$[0, 1]$不可数，所以由第 2 部分它不是紧算子的谱。
2. 若$T x = z x$且$x \ne 0$，则$z x = T^2 x = z^2 x$，所以$z = 0$或$z = 1$。由@thm:fred-spectrum的第1部分，$\sigma(T) \subseteq \{0, 1\}$。在无限维空间中，$\sigma(T)$是$\{0\}$或$\{0, 1\}$；在非零有限维空间中，它也可以是$\{1\}$，此时$T = I$。向量$y$属于$T$的值域，当且仅当$T y = y$，所以值域是$\ker(I - T)$，由@thm:fred-riesz知其维数有限。
3. 仅适用于$\lambda = \pi^2$。对于$\lambda \ne n^2 \pi^2$，解是唯一的，且为$\frac{\sin(\pi x)}{1 - \lambda / \pi^2}$。$K$的核是对称且实的，因此$K^* = K$。对于$\lambda = n^2 \pi^2$，方程可解当且仅当$\sin(\pi x)$与$\sin(n \pi x)$正交，依据@prop:fred-solvability。这仅在$n = 1$时失效。
:::

::: answer chk:fred-index
1. $P$不是Fredholm算子，因为它的核，即所有满足$x_1 = 0$的$x$，具有无限维。$I - P$的核由$e_1$张成，其像的空间余维为$1$，因此它是索引为$0$的Fredholm算子。
2. 是的。指数为$0$，核为$\{0\}$，所以余核为$\{0\}$，$F$是满射。由@thm:omap-bounded-inverse知其逆有界。
3. 是的，限制条件是 $F \iota$，其中 $\iota$ 是 $X_1$ 的包含，索引为 $-c$。由 @prop:fred-index-product 知，索引为 $\operatorname{ind} F - c$。
:::

::: answer chk:fred-fixed-point
1. 范数、平方根和移位都连续，所以$f$连续。同时$\lVert f(x) \rVert^2 = 1 - \lVert x \rVert^2 + \lVert x \rVert^2 = 1$。如果$f(x) = x$，则$\lVert x \rVert = 1$，所以$x_1 = 0$，接着$x_2 = x_1 = 0$、$x_3 = x_2 = 0$，依此类推。所以$x = 0$，与$\lVert x \rVert = 1$矛盾。该球闭、有界且凸，但不紧致，而$f(D)$也不是相对紧致的：$f(e_n) = e_{n+1}$。
2. 对于$a > 0$，在$[0, a]$上$u = 0$，而$u = (t - a)^2$对于$t \ge a$成立。它连续可微，且$u' = 2 (t - a) = 2 \sqrt{u}$对于$t \ge a$成立。
3. 右边是常数$c$，所以$u = c$，其中$c = \sin c$。由于$|\sin c| < |c|$对于$c \ne 0$成立，唯一的解是$u = 0$。
:::

## 练习题

::: solution exr:fred-degenerate-rank
1. $T f = \sum_i \big( \int_0^1 b_i f \big) a_i$位于$a_i$的张成空间中。设$b_i$线性无关。映射$f \mapsto (\int_0^1 b_1 f, \dots, \int_0^1 b_m f)$到$\mathbb{K}^m$上是满射。否则，存在非零的$c \in \mathbb{K}^m$，使得对每个$f$都有$\int_0^1 \big( \sum_i c_i b_i \big) f = 0$，而$f = \overline{\sum_i c_i b_i}$给出$\sum_i c_i b_i = 0$。因此每个$\sum_i \gamma_i a_i$都在值域中。
2. $(x + y)^2 = x^2 \cdot 1 + x \cdot 2 y + 1 \cdot y^2$，其中$a = (x^2, x, 1)$、$b = (1, 2 y, y^2)$。这两个三元组线性无关，所以值域是$1, x, x^2$的张成空间，秩为$3$。
3. 由第9.6节，有$K \sin(n \pi x) = \frac{\sin(n \pi x)}{n^2 \pi^2}$。因此值域包含函数$\sin(n \pi x)$，其中$n \ge 1$；这些函数线性无关。
:::

::: solution exr:fred-diagonal
设$d_n \to 0$，并设$d^{(N)}$保留$d$的前$N$项，将其余项替换为$0$。则$T_{d^{(N)}}$的秩有限，且$\lVert T_d - T_{d^{(N)}} \rVert = \sup_{n > N} |d_n| \to 0$。所以由@prop:asc-compact-limit知$T_d$是紧的。反之，设$d_n \not\to 0$。存在$\varepsilon > 0$和$n_1 < n_2 < \cdots$，使$|d_{n_k}| \ge \varepsilon$。则$T_d e_{n_k} = d_{n_k} e_{n_k}$，并且在各个空间中，当$k \ne j$时$\lVert d_{n_k} e_{n_k} - d_{n_j} e_{n_j} \rVert \ge \varepsilon$。因此有界序列$(e_{n_k})$的像没有收敛子列，所以$T_d$不是紧的。
:::

::: solution exr:fred-distance-compact
1. 由@prop:wtop-orthonormal得$e_n \rightharpoonup 0$，所以由@prop:fred-weak-to-norm得$T e_n \to 0$。于是$\lVert S - T \rVert \ge \lVert S e_n - T e_n \rVert \ge 1 - \lVert T e_n \rVert \to 1$。
2. $\lVert u_n \rVert^2 = n \cdot \frac1n = 1$。对于$g \in L^2[0, 1]$，柯西-施瓦茨不等式给出$|\langle g, u_n \rangle| \le \sqrt{n} \cdot \frac{1}{\sqrt n} \big( \int_{1 - 1/n}^1 |g|^2 \big)^{1/2}$，由控制收敛定理可知它趋于$0$。由@thm:hilb-riesz-frechet可知这些都是全部泛函，所以$u_n \rightharpoonup 0$。接着$(1 - \frac1n)^2 \le \lVert M u_n \rVert^2 = n \int_{1 - 1/n}^1 x^2 \, dx \le 1$，所以$\lVert M u_n \rVert \to 1$。与第一部分一样，$\lVert M - T \rVert \ge \lVert M u_n \rVert - \lVert T u_n \rVert \to 1$。
:::

::: solution exr:fred-sum-kernel
1. 写$x + y = x \cdot 1 + 1 \cdot y$，其中$a_1 = x$、$b_1 = 1$、$a_2 = 1$、$b_2 = y$。则
$$ B = \begin{pmatrix} \frac12 & 1 \\ \frac13 & \frac12 \end{pmatrix} , \qquad \det(I - \lambda B) = 1 - \lambda - \frac{\lambda^2}{12} , \qquad r = \Big( 1, \frac12 \Big) . $$
如果行列式$\Delta$不等于$0$，则克莱姆法则给出$c_1 = \frac{1}{\Delta}$和$c_2 = \frac{1}{\Delta} \big( \frac12 + \frac{\lambda}{12} \big)$，所以
$$ f = 1 + \lambda \, \frac{x + \frac12 + \frac{\lambda}{12}}{1 - \lambda - \frac{\lambda^2}{12}} . $$
当$\lambda = -6 \pm 4 \sqrt3$时$\Delta = 0$。则该矩阵的秩为$1$，其第二列$(-\lambda, 1 - \frac{\lambda}{2})$不等于$0$。矩阵$r$与该列的行列式为$1 - \frac{\lambda}{2} + \frac{\lambda}{2} = 1 \ne 0$，所以$r$不在值域中，无解。解始终至多一个。
2. $(I - \lambda_0 B) c = 0$的一个解满足$c_1 = \frac{3 (1 - \lambda_0 / 2)}{\lambda_0} c_2 = \sqrt3 \, c_2$，因为$1 - \frac{\lambda_0}{2} = 4 - 2 \sqrt3$且$\lambda_0 = 2 \sqrt3 (2 - \sqrt3)$。所以核由$h = x + \frac{1}{\sqrt3}$张成。核是对称的，因此由第9.5节，该方程可解当且仅当$\int_0^1 (a + b x) \, h(x) \, dx = 0$，即$a \big( \frac12 + \frac{1}{\sqrt3} \big) + b \big( \frac13 + \frac{1}{2 \sqrt3} \big) = 0$。第二个括号是第一个括号的$\frac{1}{\sqrt3}$倍，所以条件是$a + \frac{b}{\sqrt3} = 0$。
:::

::: solution exr:fred-shift-powers
1. 由@prop:fred-shift-index和@prop:fred-index-product，得$\operatorname{ind} S^k = k \operatorname{ind} S = -k$和$\operatorname{ind} (S^*)^k = k$。
2. 由@prop:fred-index-product可知，$S^j (S^*)^k$是Fredholm算子，指标为$k - j$。对于$j = k$，$S^k$是单射，所以核为$\ker (S^*)^k = \operatorname{span}(e_1, \dots, e_k)$。
3. 由@thm:fred-index-stable可知，$S^k + T$是Fredholm算子，指标为$-k \ne 0$。可逆算子的指标为$0$。
:::

::: solution exr:fred-ideal-hilbert
1. 若$T$是紧的，则由@prop:fred-ideal知$T^* T$也是紧的。反之，设$T^* T$是紧的，并设$\lVert x_n \rVert \le 1$。存在子列使$T^* T x_{n_k}$收敛。则
$$ \lVert T (x_{n_k} - x_{n_j}) \rVert^2 = \langle x_{n_k} - x_{n_j}, T^* T (x_{n_k} - x_{n_j}) \rangle \le 2 \lVert T^* T x_{n_k} - T^* T x_{n_j} \rVert \to 0 , $$
所以$(T x_{n_k})$是柯西序列，并收敛。
2. 取$A \in \mathcal{J}$和$x_0$，且$y_0 = A x_0 \ne 0$。置$P x = \langle u, x \rangle x_0$和$Q y = \langle y_0, y \rangle v / \lVert y_0 \rVert^2$，两者都有界。则$Q A P x = \langle u, x \rangle Q y_0 = \langle u, x \rangle v$且$Q A P \in \mathcal{J}$。由@thm:hilb-riesz-frechet可知，有限秩算子可写成$x \mapsto \sum_i f_i(x) y_i$，其中$f_i = \langle u_i, \cdot \rangle$，即为这类算子的有限和。
3. 由@prop:fred-finite-rank-limit可知，$\ell^2$上的每个紧算子都是有限秩算子在范数意义下的极限。由第2部分可知，它们属于$\mathcal{J}$，而$\mathcal{J}$是闭的。
:::

::: solution exr:fred-rank-two-spectrum
1. $T f = \sum_i c_i(f) \, a_i$与$c_i(f) = \int_0^1 b_i f$。设$T f = z f$与$f \ne 0$。则$f = z^{-1} \sum_j c_j(f) a_j$，且$c_i(f) = z^{-1} \sum_j B_{ij} c_j(f)$。所以$B c(f) = z \, c(f)$，且$c(f) \ne 0$因为$f \ne 0$。反之，设$B c = z c$。则$f = \sum_j c_j a_j$有$c(f) = B c$，且$T f = \sum_i (B c)_i a_i = z f$。由于$a_i$线性无关，$c \mapsto \sum_j c_j a_j$是$\ker(z - B)$到$\ker(z - T)$的单射线性映射，且$f \mapsto c(f)$是另一个方向的单射线性映射。所以维度相同。
2. $\cos(x - y) = \cos x \cos y + \sin x \sin y$，以及对$[0, 2\pi]$、$B = \pi I$的积分。因此$\pi$是唯一的非零特征值，其特征空间由$\cos x$和$\sin x$张成。另外$0 \in \sigma(T)$由@thm:fred-spectrum的第3部分可知，其特征空间与$f$垂直，且与$\cos x$和$\sin x$垂直。所以$\sigma(T) = \{0, \pi\}$。
:::

::: solution exr:fred-power-compact
1. $Q = \sum_{j=0}^{m-1} z^{m-1-j} T^j$。和式$(z - T) Q$伸缩为$z^m - T^m$，且$Q$与$T$可交换。
2. 对于$0 \le t \le 1$，令$Q_t = \sum_{j=0}^{m-1} z^{m-1-j} t^j T^j$。则$(z - t T) Q_t = Q_t (z - t T) = z^m - t^m T^m$。对于$t = 0$，这就是$z^m$。对于$t > 0$，它是$t^m \big( (z/t)^m - T^m \big)$，由第9.7节第2项知是Fredholm算子。所以$\ker(z - t T)$位于有限维空间中，而$\operatorname{ran}(z - t T)$包含一个有限余维的空间。因此每个$z - t T$都是Fredholm算子。与@thm:fred-index-stable的证明相同，@prop:fred-open使指标在$[0, 1]$上局部常值，因而为常数。在$t = 0$处，它为$0$。
3. 指标为$0$，故$\dim \ker(z - T) = \dim \operatorname{coker}(z - T)$，所以$z - T$是单射当且仅当是满射。因此$\sigma(T)$中每个$z \ne 0$都是特征值。若$T x = z x$，则$T^m x = z^m x$。由@thm:fred-spectrum可知，$T^m$只有有限多个满足$|w| \ge \varepsilon^m$的特征值$w$，且每个特征值对应$m$个$m$重根。所以$T$只有有限多个满足$|z| \ge \varepsilon$的特征值。
4. $T(0, e_n) = (e_n, 0)$，没有收敛子列，所以$T$不紧。$T^2(x, y) = T(y, 0) = (0, 0)$。对于$z \ne 0$，$(z - T)(z^{-1} + z^{-2} T) = I - z^{-2} T^2 = I$，且各因子可交换。$T$不是单射，所以$\sigma(T) = \{0\}$。
:::

::: solution exr:fred-alternative-index
1. 由@thm:fred-riesz知，$I - T$的值域$R$是闭的。@prop:fred-solvability第2部分证明的前半部分表明，$R$的余维数至多为$\dim R^0 = \dim \ker(I - T')$。由@thm:fred-schauder知$T'$是紧的，所以由@thm:fred-riesz知该维数有限。
2. 结合第1部分与@thm:fred-riesz，对每个$t$，$I - t T$都是Fredholm算子。由@prop:fred-open知，其指标在$t$上局部常值，所以在$[0, 1]$上为常数。在$t = 0$处，它为$\operatorname{ind} I = 0$。
3. 由于$\dim \ker(I - T) = \dim \operatorname{coker}(I - T)$，$I - T$是单射当且仅当是满射，且@thm:omap-bounded-inverse界定了逆运算。对于$z \ne 0$，将其应用于$T / z$。
4. 设$k$是$R$的余维数，且$X = R \oplus \operatorname{span}(x_1, \dots, x_k)$。每个$f \in R^0$被$f(x_1), \dots, f(x_k)$固定，所以$\dim R^0 \le k$。结合第1部分，$k = \dim R^0 = \dim \ker(I - T')$，因为$R^0 = \ker(I - T')$。由第2部分，$\dim \ker(I - T) = k$。对于$z \ne 0$，对此应用于$T / z$，因为$\ker(z - T') = \ker(I - (T/z)')$。@prop:fred-open和@prop:fred-index-product的证明只用到线性代数、有界逆定理、Neumann级数和@prop:hahn-finite-complemented，所以没有一步用到@thm:fred-alternative。
:::

::: solution exr:fred-schauder-weak-star
1. $T(X)$是各集合$T(n \overline{B}_X)$的并。每个集合都相对紧，因此完全有界，并且有由有限$\frac1k$-网组成的可数稠密子集。所以$T(X)$可分，其闭包也可分。
2. $g_n$限制到$Y_0$上，构成$Y_0^*$中的有界序列。由@prop:wtop-sequential知，存在子列在$Y_0^*$中弱*收敛，即在$Y_0$的每一点处收敛。
3. 设$L$是$T(\overline{B}_X)$的闭包，是紧致的且包含于$Y_0$，并设$\lVert g_n \rVert \le c$具有$c > 0$。给定$\varepsilon > 0$，取一个有限的$\frac{\varepsilon}{3 c}$-网$y_1, \dots, y_r$覆盖$L$，并取$k_0$满足$|g_{n_k}(y_i) - g_{n_j}(y_i)| < \frac{\varepsilon}{3}$对$k, j \ge k_0$及每个$i$成立。对于$y \in L$，取$y_i$满足$\lVert y - y_i \rVert < \frac{\varepsilon}{3 c}$。则$|g_{n_k}(y) - g_{n_j}(y)| < \varepsilon$。因此$\lVert T' g_{n_k} - T' g_{n_j} \rVert = \sup_{\lVert x \rVert \le 1} |(g_{n_k} - g_{n_j})(T x)| \le \varepsilon$，且$(T' g_{n_k})$在Banach空间$X^*$中收敛。
4. 由$S' \in B(Y^*, X^*)$的第1至3部分可知$S''$是紧致的。如同@thm:fred-schauder的证明，对于典范嵌入有$J_Y S = S'' J_X$，所以$J_Y(S(B_X))$位于$X^{**}$单位球的$S''$中，从而它是完全有界的。由于$J_Y$是等距映射（@prop:hahn-bidual-isometry），$S(B_X)$是完全有界的，且它在完备空间$Y$中的闭包是紧致的（@cor:cpt-closed-totally-bounded）。
:::

::: solution exr:fred-coordinate-projections
1. $\lVert y - P_n y \rVert$是$y$的余项的范数，它趋于$0$，并且$\lVert I - P_n \rVert \le 2$。给定$\varepsilon > 0$，在$L$中取有限的$\varepsilon$-网$y_1, \dots, y_r$，并取$N$，使得对$n \ge N$及每个$i$都有$\lVert y_i - P_n y_i \rVert < \varepsilon$。对于$y \in L$和$\lVert y - y_i \rVert < \varepsilon$，有$\lVert y - P_n y \rVert \le \lVert (I - P_n)(y - y_i) \rVert + \lVert y_i - P_n y_i \rVert < 3 \varepsilon$。
2. 设$L$是$T(\overline{B}_Z)$的闭包，由于$X$完备，它是紧致的。则$\lVert T - P_n T \rVert = \sup_{\lVert z \rVert \le 1} \lVert (I - P_n) T z \rVert \le \sup_{y \in L} \lVert y - P_n y \rVert \to 0$，且$P_n T$的秩至多为$n$。
3. $(T - T P_n) x = \big( \sum_{k > n} x_k \big) e_1$，其范数至多为$\lVert x \rVert_1$，且当$x = e_{n+1}$时范数为$1$。所以$\lVert T - T P_n \rVert = 1$，尽管$T$的秩为$1$。
:::

::: solution exr:fred-fredholm1903
1. $k(x_i, x_j) = \sum_l a_l(x_i) b_l(x_j)$，因此矩阵$(k(x_i, x_j))$是$n \times m$矩阵$(a_l(x_i))$与$m \times n$矩阵$(b_l(x_j))$的乘积。由 Cauchy-Binet 公式，其行列式为$\sum_S \det(a_s(x_i))_{i, s \in S} \det(b_s(x_j))_{s \in S, j}$，对具有$n$个元素的$S \subseteq \{1, \dots, m\}$求和。将两个行列式分别按从$\{1, \dots, n\}$到$S$的双射$\sigma, \tau$展开，并进行积分。$\sigma$与$\tau$的项给出$\operatorname{sgn} \sigma \operatorname{sgn} \tau \prod_i B_{\tau(i) \sigma(i)}$。对于固定的$\sigma$，对$\tau$求和得到主子式$\det(B_{s t})_{s, t \in S}$。共有$n!$个双射$\sigma$。因此$c_n = n! \, e_n(B)$，其中$e_n(B)$是大小为$n$的主子式之和，且当$n > m$时有$e_n(B) = 0$。由于$\det(I + t B) = \sum_n t^n e_n(B)$，故$d(\lambda) = \det(I - \lambda B)$。
2. $B = \begin{pmatrix} 1 & \frac12 \\ \frac12 & \frac13 \end{pmatrix}$可由@chk:fred-examples得到，所以$d(\lambda) = (1 - \lambda)(1 - \frac{\lambda}{3}) - \frac{\lambda^2}{4} = 1 - \frac{4 \lambda}{3} + \frac{\lambda^2}{12}$。直接计算，$c_1 = \int_0^1 (1 + x^2) \, dx = \frac43$，并且
$$ c_2 = \int_0^1 \!\! \int_0^1 \big( (1 + x^2)(1 + y^2) - (1 + x y)^2 \big) \, dx \, dy = \int_0^1 \!\! \int_0^1 (x - y)^2 \, dx \, dy = \frac16 . $$
矩阵$(k(x_i, x_j))$的秩至多为$2$，因此$c_n = 0$成立于$n \ge 3$，且$d(\lambda) = 1 - \frac43 \lambda + \frac{1}{12} \lambda^2$再次成立。
3. 矩阵$(k(x_i, x_j))$的列长度至多为$\sqrt{n} \, \beta$，所以$|\det| \le n^{n/2} \beta^n$，且$|c_n| \le n^{n/2} \beta^n$。由于$e^n \ge n^n / n!$，故$n! \ge (n/e)^n$。因此$d(\lambda)$中$n$阶项的绝对值至多为$(e \, \beta \, |\lambda| / \sqrt{n})^n$。它的$n$次根趋于$0$，所以级数对每个$\lambda$都收敛，且$d$是整函数。
:::

::: solution exr:fred-riesz1918
填入$U = I - T$。

1. 设$q$如题所述。$U$将$R_q$映射到$R_{q+1} = R_q$。假设$y \ne 0$在$R_q \cap N_1$中。如同@thm:fred-alternative第一部分的证明，存在$y_k \in R_q$满足$U^{k-1} y_k = y$，进而有$y_k \in N_k$、$y_k \notin N_{k-1}$，与@prop:fred-chains矛盾。因此$R_q \cap N_1 = \{0\}$。若$x \in N_{q+1}$，则$U^q x \in R_q \cap N_1$，所以$x \in N_q$。于是$N_{q+1} = N_q$，且$p \le q$。接下来，对$x \in X$，取$U^q x \in R_q = R_{2 q}$，例如$U^q x = U^{2 q} y$。则$x - U^q y \in N_q$，故$X = N_q + R_q$。由于$N_q = N_p$，每一个$x = n + r$满足$n \in N_p$和$r \in R_q$都有$U^p x = U^p r \in R_{p + q} \subseteq R_{p+1}$。所以$R_p = R_{p+1}$，且$q \le p$。
2. 由第1部分可知，$X = N_p + R_p$。若$x \in N_p \cap R_p$，则对$k$进行归纳（$R_p \cap N_1 = \{0\}$）可得$N_k \cap R_p = \{0\}$，因此$x = 0$。$U$与$U^p$可交换，所以它把$N_p$映入$N_p$，把$R_p$映入$R_{p+1} = R_p$。$T = I - U$也满足同样的结论。
3. $U$把$R_p$映满$R_{p+1} = R_p$，且在其上是单射，因为$R_p \cap N_1 = \{0\}$。由@thm:fred-riesz知$R_p$是闭的，所以其逆有界，由@thm:omap-bounded-inverse可知。$U^p = 0$在$N_p$上按定义成立。
4. $p = 3$，$N_3 = \operatorname{span}(e_1, e_2, e_3)$，而$R_3$是具有$x_1 = x_2 = x_3 = 0$的$x$构成的集合。
:::

::: solution exr:fred-nystrom-compute
1. 令`Nystrom(func(x, y float64) float64 { return x * y }, func(float64) float64 { return 1 }, lambda, Trapezoid(n))`，并将$1$处的值与$1 + \frac{3 \lambda}{2 (3 - \lambda)}$比较。程序给出这些误差。

| $\lambda$ | $n = 10$ | $n = 100$ | $n = 1000$ |
| --- | --- | --- | --- |
| $1$ | $2.322 \cdot 10^{-3}$ | $1.913 \cdot 10^{-5}$ | $1.879 \cdot 10^{-7}$ |
| $2$ | $3.750 \cdot 10^{-2}$ | $3.061 \cdot 10^{-4}$ | $3.006 \cdot 10^{-6}$ |
| $2.9$ | $9.485$ | $6.445 \cdot 10^{-2}$ | $6.320 \cdot 10^{-4}$ |

每一步把$h$约缩小为原来的1/$10$，并使误差约缩小为原来的1/$100$。根据第9.5节，Nyström法在$1$处的值为$1 + \frac{\lambda}{2} / (\Delta - \frac{\lambda h^2}{6})$，其中$\Delta = 1 - \frac{\lambda}{3}$。因此误差是
$$ \frac{\lambda}{2} \cdot \frac{\lambda h^2 / 6}{\Delta \, (\Delta - \lambda h^2 / 6)} \approx \frac{\lambda^2 h^2}{12 \Delta^2} = C h^2 , \qquad C = \frac{3 \lambda^2}{4 (3 - \lambda)^2} . $$
$C$为$0.1875$，而对$\lambda$的三个取值分别是$3$和$630.75$。对于$\lambda = 1$和$n = 10$，$C h^2 = 2.315 \cdot 10^{-3}$。
2. $\lambda = 2.9$接近特殊值$3$，此时$I - \lambda A$不可逆，且$\Delta = \frac{1}{30}$很小。在$1$处的值依赖于数值积分中的$1 / (\Delta - \frac{\lambda h^2}{6})$，而数值积分中$1 / \Delta$对$\Delta$的导数大小为$1 / \Delta^2 = 900$。所以数值积分误差$\frac{\lambda h^2}{6}$被约乘以$900 \cdot \frac{\lambda}{2}$，而$\lambda = 1$时约为$\frac94 \cdot \frac{\lambda}{2}$。对于$n = 10$，变化量$\frac{\lambda h^2}{6} \approx 0.006$与$\Delta$相比并不小，所以$C h^2 \approx 7.8$低估了误差。
:::

::: solution exr:fred-lean
```lean
import Mathlib.Analysis.Normed.Operator.Compact.FredholmAlternative
import Mathlib.Analysis.Complex.Basic

open Module End

example {X : Type*} [NormedAddCommGroup X] [NormedSpace ℂ X] [CompleteSpace X]
    {T : X →L[ℂ] X} (hT : IsCompactOperator T) {c : ℂ} (hc : c ≠ 0) :
    HasEigenvalue (T : End ℂ X) c ∨ c ∈ resolventSet ℂ T :=
  hT.hasEigenvalue_or_mem_resolventSet hc
```

`HasEigenvalue`是针对`T`背后的线性映射而言的，该映射由强制转换`(T : End ℂ X)`产生。解析集中的点就是不在谱中的点，所以这就是@thm:fred-spectrum的第1部分。
:::

::: solution exr:fred-completely-continuous
1. 设$(x_n)$有界。由@thm:wtop-reflexive-ball可知，存在子列弱收敛于某个$x$，进而$T x_{n_k} \to T x$依范数成立。因此$T$是紧的。
2. 由 Schur 定理，$x_n \rightharpoonup x$在$\ell^1$中推出$x_n \to x$依范数成立，所以恒等算子是全连续的。它不是紧算子，因为$\ell^1$的闭单位球不是紧的（@cor:nsp-compact-ball）。所以第1部分需要自反性。
:::

::: solution exr:fred-diagonal-fredholm
1. 设$Z$是由$n$中满足$d_n = 0$的元素构成的集合。设$Z$有限且$\liminf |d_n| > 0$。则对任意$n \notin Z$有$|d_n| \ge \delta > 0$。算子$T_d$的核由满足$n \in Z$的$e_n$张成。像空间由满足$x_n = 0$的$x$组成（对每个$n \in Z$而言），因为$T_d$把这个子空间映到自身，其逆的分量为$1/d_n$。所以$T_d$是 Fredholm 算子，指数为$|Z| - |Z| = 0$。若$Z$是无限的，则核是无限维的。若$Z$有限且$\liminf |d_n| = 0$，取$Z$之外的$n_1 < n_2 < \cdots$并满足$|d_{n_k}| \le 1/k^2$，且$y = \sum_k \frac1k e_{n_k}$。$y$的部分和位于值域中，因为$\frac1k e_{n_k} = T_d \big( \frac{1}{k d_{n_k}} e_{n_k} \big)$。但$y = T_d x$将需要$|x_{n_k}| = \frac{1}{k |d_{n_k}|} \ge k$。所以值域不是闭的，由@lem:fred-closed-range可知$T_d$不是 Fredholm 算子。
2. 令$f_n = \mathbf{1}_{[1/n, 1]} / x$。则在$L^2[0, 1]$中$M f_n = \mathbf{1}_{[1/n, 1]} \to 1$。但$M f = 1$需要几乎处处成立的$f = 1/x$，而这不在$L^2[0, 1]$中。所以$M$的值域不是闭的，由@lem:fred-closed-range可知$M$不是 Fredholm 算子。
:::

::: solution exr:fred-bifurcation
1. 右边是$\lambda c x$加上$c = \int_0^1 y \sin u(y) \, dy$。所以$u = a x$加上$a = \lambda c$，然后$c = \varphi(a)$。反过来，每一个$a$加上$a = \lambda \varphi(a)$都给出解$a x$。
2. 由于$|\sin s| \le |s|$，且等号仅在$s = 0$时成立，所以对$a \ne 0$有$|\varphi(a)| < \int_0^1 y^2 |a| \, dy = \frac{|a|}{3}$。于是对$|\lambda| \le 3$有$|a| = |\lambda| |\varphi(a)| < \frac{|\lambda| |a|}{3} \le |a|$，这是不可能的。因此$a = 0$。
3. 分部积分给出$\varphi(a) = \psi(a) / a^2$，其中$\psi(a) = \sin a - a \cos a$，对$a \ne 0$成立。由于$\psi(0) = 0$且$\psi'(a) = a \sin a$，所以$\psi > 0$在$(0, \pi]$上成立。又因$\psi(\frac{3 \pi}{2}) = -1$，所以$\psi$有第一个零点$a^* \in (\pi, \frac{3 \pi}{2})$。在$(0, a^*)$上，函数$g(a) = a / \varphi(a) = a^3 / \psi(a)$连续。当$a \to 0$时它趋于$3$，因为$\varphi(a) = \frac{a}{3} - \frac{a^3}{30} + \cdots$；当$a \to a^*$时它趋于$\infty$。由介值定理，对每个$\lambda > 3$，存在某个$a \in (0, a^*)$，使得$g(a) = \lambda$。因此$u = a x \ne 0$是一个解。
:::
