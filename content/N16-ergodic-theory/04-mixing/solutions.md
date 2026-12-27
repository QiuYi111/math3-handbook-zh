---
title: 答案与解法
---

## 自我检测

::: answer chk:wmx-opening
1. 由@eq:wmx-translation的论证可知，该测度为$\frac12 - \lVert \frac n3 \rVert_{\mathbb{Z}}$。这是$\frac16$，$\frac16$和$\frac12$对$n = 1, 2, 3$而言。
2. 每个 $n \ge 0$ 对应一个 $\frac14$。函数 $1_B$ 只包含波 $e_{(0, l)}$。根据 $M^n$ 的公式，函数 $1_B \circ T^n$ 包含波 $e_k$ 与 $k = (l F_{2n}, l F_{2n-1})$，其中满足 $F_{-1} = 1$。对于 $l \ne 0$，第二个坐标不是 $0$，而是 $1_A$ 只包含第二个坐标为 $0$ 的波。因此，唯一共同的波是常数波。
:::

::: answer chk:wmx-averages
1. 是的，最后一个状态的方程$\pi_2 = \frac12 \pi_2$得到$\pi_2 = 0$，然后得到$\pi = (\frac25, \frac35, 0)$。部分$P_S$包含行$(\frac12, \frac12)$和$(\frac13, \frac23)$，这两行都是正数，因此它是不可约的。该矩阵本身不是不可约的。
2. 对所有 $a$ 且满足 $\lvert a \rvert \ge 2$ 的情形。$1 \times 1$ 矩阵的特征值为 $a$，且它恰好是单位根的情形为 $a = \pm 1$。
3. 对于$A = [0, \frac12)$，项为$\frac12, 0, \frac12, 0, \dots$，因此极限是$\frac14 = m(A)^2$。对于$A = [0, \frac14)$，项为$\frac14, 0, \frac14, 0, \dots$，因此极限是$\frac18$，而不是$\frac1{16}$。第一个值毫无意义：@prop:wmx-cesaro要求所有集合对，而第二个值表明$R$不是遍历的。
:::

::: answer chk:wmx-mixing
1. 如果$\mu(A) = 0$，则两边都是$0$。如果$\mu(A) = 1$，那么$\mu(A \cap T^{-n}B) = \mu(T^{-n}B) = \mu(B)$。
2. 仅在平凡情况下成立。对于$B = A$，条件为$\mu(A) = \mu(A)^2$，因此每个可测集的测度为$0$或$1$。单点系统是一个例子。
3. 由@ex:wmx-markov可知$\frac56 (P^n)_{01} = \frac56 \cdot \frac16 (1 - 0.4^n)$。极限为$\frac{5}{36} = \mu[0]\mu[1]$。
:::

::: answer chk:wmx-weak
1. $2$的幂具有密度$0$，因为其中至多有$1 + \log_2 N$个不超过$N$。另一组则没有。对于$N = 2 \cdot 10^m$，它包含所有满足$10^m \le n < N$的$n$，这些数在$N$以下的数中占一半。
2. 是的。这两个例外集的测度（密度）都是$0$，它们的并也是。在并集之外，两个序列都收敛。
3. 是的。如果$T^{-1}A = A$，则$A \times Y$在$T \times S$下不变，且具有测度$\mu(A)$。因此这是$0$或$1$。对于$S$也成立。
:::

::: answer chk:wmx-eigenfunctions
1. 设$f = \sum_k c_k e_k$。那么$f \circ T = \sum_k c_k e_{2k}$。与$\lambda f$比较，其中$\lambda \ne 0$：对奇数$k$，得到$c_k = 0$；对每个$k$，得到$c_k = \lambda c_{2k}$。所以对奇数$k$有$c_{2^s k} = \lambda^{-s} c_k = 0$，且$s \ge 0$。除$0$以外的每个整数都具有这种形式，所以$f = c_0$。
2. 该函数有界，因此是特征函数且为常数。其值不是$0$，所以$\lambda = 1$。
3. 单位根的$q$次方。由$f(x + 1) = \lambda f(x)$得$f(x) = f(x + q) = \lambda^q f(x)$，因此$\lambda^q = 1$。对每一个这样的$\lambda$，函数$f(x) = \lambda^x$是特征函数。
:::

::: answer chk:wmx-orders
1. 我们有 $u_{n+h} \overline{u_n} = e^{2 \pi i h^2 \alpha} e^{2 \pi i n \cdot 2h\alpha}$。对于 $h \ge 1$，数 $2h\alpha$不是整数，因此这个几何级数在 $n$上的平均值趋于 $0$，且 $\gamma_h = 0$。只剩下 $\gamma_0 = 1$，所以引理给出 $\frac1N \sum_{n<N} e^{2 \pi i n^2 \alpha} \to 0$。对 $k\alpha$同样成立，每个整数 $k \ne 0$都适用。因此，每个三角多项式在点 $n^2 \alpha \bmod 1$上的平均值趋于其积分，且由一致逼近可知，这对圆上每个连续函数也成立。
2. 对于$k = 2$，方程是$\langle u_{n+h}, u_n \rangle = \int F_1 (F_2 \circ T^n) \, d\mu$，其中包含$F_1 = (f_1 \circ T^h) \overline{f_1}$和$F_2 = (f_2 \circ T^{2h}) \overline{f_2}$。左边是$f_1(T^{n+h}x) f_2(T^{2n+2h}x) \overline{f_1(T^n x)} \, \overline{f_2(T^{2n}x)}$的积分。这是$F_1(T^n x) F_2(T^{2n}x)$，因此它是函数$F_1 (F_2 \circ T^n)$在点$T^n x$的值。映射$T^n$保持$\mu$。
:::

::: answer chk:wmx-chacon
1. $B_2 = 0010\,0010\,1\,0010$，包含$9$个零和$4$个一。
2. 恰好是某些 $n \ge 0$ 的 $\lambda$ 与 $\lambda^{3^n} = 1$。塔的高度为 $3^n$，占据第一个区间，且塔 $n$ 的顶层进入其底层。因此，若 $\lambda^{3^n} = 1$，则函数在塔 $n$ 的第 $i$ 层取值 $\lambda^i$ 是一个特征函数。反之，通过相同的证明可知该映射是遍历的，而弱混合性的证明给出 $\lambda^{3^n} \to 1$，因为 @lem:wmx-full-level 在每个大塔中都有一个层级。设 $\lambda^{3^n} = e^{2 \pi i t_n}$ 与 $\lvert t_n \rvert \le \frac12$ 和 $t_n \to 0$。对于大的 $n$，有 $t_{n+1} = 3 t_n$。这样的序列只有在 $t_n = 0$ 对于大的 $n$ 时才趋于 $0$。
3. 在某处：中间三分之一需要 $h + 1$ 步来返回，左边三分之一需要 $h$。因此 $\lambda^h$ 和 $\lambda^{h+1}$ 都接近 $1$，$\lambda$ 也如此。
:::

::: answer chk:wmx-generic
1. 是的。对于一个区间$A$，集合$R_{\alpha_j}A$和$R_\alpha A$的差异至多是一个测度为$2 \lVert \alpha_j - \alpha \rVert_{\mathbb{Z}}$的集合。因此，收敛性在有限个区间的并集上成立。对于每一个贝尔集$A$和$\varepsilon > 0$，都存在一个有限个区间的并集$D$，使得$m(A \mathbin{\triangle} D) < \varepsilon$（@lem:indep-approximation），且所有映射保持$m$。因此，$m(R_{\alpha_j}A \mathbin{\triangle} R_\alpha A)$的上极限至多为$2 \varepsilon$。
2. 不对。由@thm:baire-category可知，两个集合的交集应在$G$中稠密，但实际为空集。
:::

::: answer chk:wmx-computing
1. $B_1 = 0010$和$h_1 = 4$。位置$0$取$2$，这是一个间隔符。位置$1$取$3$，即零，并加上$2$。位置$3$取$5$，该位置在外部。位置$5 - 4 = 1$和$0$都是零，各加上$1$。因此$p = 4$，测度为$\frac49$。
2. $2.5 \cdot 10^7$个点。由于$\hat p (1 - \hat p) \le \frac14$，误差至多为$\frac{1}{2 \sqrt N}$，当$\sqrt N \ge 5000$时，误差至多为$10^{-4}$。
:::

## 解法

::: solution exr:wmx-doubling
对于$n = 0$，测度为$\frac12$。对于$n \ge 1$，集合$A \cap T^{-n}A$由满足以下条件的$x$组成：其二进制数字中，第$1$位和第$n + 1$位都是$0$。由@prop:mps-digits可知，测度为$\frac14$。
:::

::: solution exr:wmx-rotation-sets
取$A = B = [0, \frac14)$。圆上的点$0, \alpha, \dots, j\alpha$互不相同，其中某两点之间的距离至多为$\frac1j$。因此存在$n_j \ge 1$，满足$\lVert n_j \alpha \rVert_{\mathbb{Z}} \le \frac1j$；这些数取无穷多个值，因为没有$n\alpha$是整数。若$\lVert n\alpha \rVert_{\mathbb{Z}} \le \frac14$，则$m(A \cap R_\alpha^{-n}A) = \frac14 - \lVert n\alpha \rVert_{\mathbb{Z}}$。沿$n_j$趋于$\frac14$，而不趋于$\frac{1}{16}$。
:::

::: solution exr:wmx-order-four
不成立。特征值是$\pm i$和$i^4 = 1$，因此适用@thm:wmx-toral。该映射是$(x, y) \mapsto (-y, x)$。函数$\cos 2 \pi x + \cos 2 \pi y$是不变的，且不是常数。
:::

::: solution exr:wmx-three-states
令状态循环：设置$P_{01} = P_{12} = P_{20} = 1$，其余各项均为$0$，并满足$\pi = (\frac13, \frac13, \frac13)$。该矩阵不可约，因此根据@thm:wmx-markov，此移位是遍历的。$P$的每个幂都是置换矩阵，所以其元素为$0$。因此$P$不是原始矩阵，且根据@thm:wmx-mixing-examples，此移位不是混合的。
:::

::: solution exr:wmx-factor
设$\varphi : X' \to Y$是到$(Y, \mathcal{C}, \nu, S)$的因子映射，且$A, B \in \mathcal{C}$。令$A' = \varphi^{-1}A$和$B' = \varphi^{-1}B$为$X'$的两个子集。对$x \in X'$，有$\varphi(T^n x) = S^n \varphi(x)$，因此$\varphi^{-1}(A \cap S^{-n}B) = A' \cap T^{-n}B'$成立，至多差$X'$外的点。集合$X'$具有满测度，所以
$$ \nu(A \cap S^{-n}B) = \mu(A' \cap T^{-n}B') \to \mu(A')\mu(B') = \nu(A)\nu(B) . $$
同样地，弱混系统的一个因子也是弱混的。
:::

::: solution exr:wmx-power-mixing
$\mu(A \cap T^{-kn}B)$（其中$n = 1, 2, \dots$）是$\mu(A \cap T^{-n}B)$的子列，因此它们具有相同的极限$\mu(A)\mu(B)$。
:::

::: solution exr:wmx-power-weak
设$T$是弱混合的，且$b_m = \lvert \mu(A \cap T^{-m}B) - \mu(A)\mu(B) \rvert$。满足$n < N$的数$kn$都在$m < kN$之中，所以
$$ \frac1N \sum_{n<N} b_{kn} \le k \cdot \frac{1}{kN} \sum_{m<kN} b_m \to 0 , $$
且$T^k$是弱混合的。

设$T^k$是弱混的且$f \circ T = \lambda f$。则$f \circ T^k = \lambda^k f$，所以$f$是$T^k$的特征函数且为常数由@thm:wmx-eigenfunctions。同一定理表明$T$是弱混的。

对于“遍历”，只有单向的蕴涵成立。如果$T^k$是遍历的，那么$T$也是遍历的，因为$T$-不变集是$T^k$-不变的。但是@ex:wmx-swap的系统是遍历的，而它的平方在两个测度为$\frac12$的点上是恒等映射，最多差一个零测集。
:::

::: solution exr:wmx-dense-family
*从1到3。*取指示函数族。它的张成空间是稠密的，且$\langle U^n 1_B, 1_A \rangle = \mu(A \cap T^{-n}B)$。

*从3到2。*设$b_n(f, g) = \langle U^n f, g \rangle - \int f \, d\mu \int \overline{g} \, d\mu$。它对$f$是线性的，对$g$是共轭线性的，且$\lvert b_n(f, g) \rvert \le 2 \lVert f \rVert \lVert g \rVert$。因此对所有$f, g$，$b_n(f, g) \to 0$成立。设$f, g \in L^2$和$0 < \varepsilon < 1$，取张成空间中的$f', g'$，使$\lVert f - f' \rVert < \varepsilon$和$\lVert g - g' \rVert < \varepsilon$。则
$$ \lvert b_n(f, g) \rvert \le \lvert b_n(f', g') \rvert + \lvert b_n(f - f', g) \rvert + \lvert b_n(f', g - g') \rvert \le \lvert b_n(f', g') \rvert + 2 \varepsilon \lVert g \rVert + 2 (\lVert f \rVert + 1) \varepsilon . $$
左边的上极限至多是常数乘以$\varepsilon$，其中对每个$\varepsilon$都如此。

*从2到1。*取$f = 1_B$和$g = 1_A$。
:::

::: solution exr:wmx-simple
设$f \circ T = \lambda f$。由于$\lvert \lambda \rvert = 1$，函数$\lvert f \rvert$是不变的。因此根据@thm:mps-ergodic-forms，它几乎处处为常数，且该常数不是$0$。

也设$g \circ T = \lambda g$，其中$g$几乎处处不等于$0$。则$\lvert g \rvert = r > 0$几乎处处成立。函数$f \overline{g}$满足$(f \overline{g}) \circ T = \lambda \overline{\lambda} f \overline{g} = f \overline{g}$，所以它是一个常数$c$。乘以$g$：$r^2 f = c g$。
:::

::: solution exr:wmx-rotation-test
如果$T$是弱混合的，那么由@thm:wmx-forms的形式4可知，所有这些乘积都是遍历的。

设$T$是遍历的，但不是弱混合的。由@thm:wmx-eigenfunctions可知，存在非常数的特征函数$f$，其特征值为$\lambda$。这里$\lambda \ne 1$，因为遍历系统的不变函数是常数。由@exr:wmx-simple可假设$\lvert f \rvert = 1$。记$\lambda = e^{2 \pi i \alpha}$。

如果$\alpha$是无理数，取$S = R_\alpha$，它是遍历的，并取$F(x, y) = f(x) e^{-2 \pi i y}$。则$F(Tx, Sy) = \lambda f(x) e^{-2 \pi i \alpha} e^{-2 \pi i y} = F(x, y)$。函数$F$的模长为$1$，积分为$0$，因为它在$y$上的积分是$0$。所以它是不变的且非常数，从而$T \times S$不是遍历的。

如果$\alpha = p/q$已化为最简形式，则$q \ge 2$，因为$\lambda \ne 1$。设$S$是含$q$个点、且满足$F(x, y) = f(x) e^{-2 \pi i p y / q}$的循环系统。它在模$q$意义下良定义，并且在$T \times S$下不变。它的模长为$1$，在$y$上的和为$0$。所以$T \times S$不是遍历的。
:::

::: solution exr:wmx-doubling-orders
设$T$为倍增映射。先设每个$A_i$是长度为$2^{-s}$的dyadic区间的并，其中$s$固定。则$x \in T^{-n}A_i$只依赖于$x$的二进制数字$n + 1, \dots, n + s$。令$n_1 = 0$。如果所有间隔$n_{i+1} - n_i$都至少为$s$，则集合$T^{-n_i}A_i$依赖于不同的数字。由@prop:mps-digits可知这些数字相互独立，所以
$$ m(A_1 \cap T^{-n_2}A_2 \cap \dots \cap T^{-n_k}A_k) = m(A_1) m(A_2) \cdots m(A_k) . $$
现在设$A_i$为Borel集，且$\varepsilon > 0$。由@lem:indep-approximation可知，存在$s$，以及由长度为$2^{-s}$的dyadic区间构成的并集$A_i'$，满足$m(A_i \mathbin{\triangle} A_i') < \varepsilon$。依次替换这些集合。左边至多变化$k \varepsilon$，因为$T$保持$m$；右边乘积的变化也至多为$k \varepsilon$。因此，当所有间隔都至少为$s$时，两边之差至多为$2k\varepsilon$。

对单侧伯努利移位，使用同样的证明，把符号$x_n, \dots, x_{n+s-1}$代替数字。对双侧情形，取依赖于$x_{-s}, \dots, x_s$的集合$A_i'$，且间隔至少为$2s + 1$。
:::

::: solution exr:wmx-blum-hanson
减去常数$\int f \, d\mu$，使$\int f \, d\mu = 0$。设$b_m = \lvert \langle U^m f, f \rangle \rvert$。由@prop:wmx-dense-family可知，$b_m \to 0$且$b_m \le \lVert f \rVert^2$。对$i \ge j$，有$\langle U^{n_i} f, U^{n_j} f \rangle = \langle U^{n_i - n_j} f, f \rangle$，因为$U$保持内积。所以
$$ \Big\lVert \frac1N \sum_{i=1}^{N} f \circ T^{n_i} \Big\rVert^2 \le \frac{1}{N^2} \sum_{i, j = 1}^{N} b_{\lvert n_i - n_j \rvert} . $$
设$\varepsilon > 0$，选取$K$，使对$m \ge K$有$b_m < \varepsilon$。各数$n_i$是互不相同的整数，且按递增顺序排列，因此$\lvert n_i - n_j \rvert \ge \lvert i - j \rvert$。满足$\lvert i - j \rvert < K$的数对至多有$2KN$个。右边至多为$\frac{2K}{N} \lVert f \rVert^2 + \varepsilon$，其上极限至多为$\varepsilon$。
:::

::: solution exr:wmx-isometry
设$T$是弱混合的。距离$d : X \times X \to \mathbb{R}$连续，且$d(Tx, Ty) = d(x, y)$。所以它是$T \times T$的不变函数。由@thm:wmx-forms知，这个乘积是遍历的，因此$d$几乎处处等于常数$c$。集合$\{ (x, y) : d(x, y) \ne c \}$是开集。如果它非空，就包含两个非空开集$V \times W$的乘积，其测度为$\mu(V)\mu(W) > 0$。所以它是空集，且$d = c$处处成立。在对角线上，$d = 0$，所以$c = 0$，且$X$只有一个点。
:::

::: solution exr:wmx-chacon-measure
1. 有$h_0 = 1 = \frac12 (3 - 1)$。如果$h_n = \frac12 (3^{n+1} - 1)$，则$3h_n + 1 = \frac12 (3^{n+2} - 3 + 2) = \frac12 (3^{n+2} - 1) = h_{n+1}$。设$a$是第一个区间的长度。从塔$n$到塔$n + 1$，增加了一个长度为$3^{-n-1} a$的间隔符。对$n \ge 0$求和得$a (\frac13 + \frac19 + \cdots) = \frac{a}{2}$。当$a = \frac23$时，全空间的测度为$\frac23 + \frac13 = 1$。
2. 在第$n$步中，间隔符的长度为$3^{-n-1}$。因此全空间的测度为$1 + \sum_{n \ge 0} s_n 3^{-n-1}$，并且它有限当且仅当$\sum_n s_n 3^{-n} < \infty$。如果$s_n = h_n$，则$h_{n+1} = 4 h_n$且$s_n = 4^n$。各项$(\frac43)^n$甚至不趋于$0$，所以测度是无限的。此时该映射是一个具有无限不变测度的映射。
:::

::: solution exr:wmx-halmos
所有命题都在差一个零测集的意义下成立。如果$T_j \to T$在$G$中，则$m(T_j^{-1}A \mathbin{\triangle} T^{-1}A) = m(A \mathbin{\triangle} T_jT^{-1}A) = m(T(T^{-1}A) \mathbin{\triangle} T_j(T^{-1}A)) \to 0$。由归纳法，对每个$n \ge 1$都有$m(T_j^{-n}A \mathbin{\triangle} T^{-n}A) \to 0$，因为$T_j^{-n}A$与$T_j^{-1}(T^{-(n-1)}A)$相差一个测度为$m(T_j^{-(n-1)}A \mathbin{\triangle} T^{-(n-1)}A)$的集合。因此，对所有Borel集$C, D$和每个$n$，$T \mapsto m(C \cap T^{-n}D)$在$G$上连续。拓扑由度量给出，所以考察序列就够了。

*第一部分。*设$C_1, C_2, \dots$是区间$[a, b)$的有限并，其中端点都是有理数。对$r \ge 1$，设$O_r$为这样的$T \in G$组成的集合：存在一个$n \ge 1$使得
$$ \lvert m(C_i \cap T^{-n}C_j) - m(C_i)m(C_j) \rvert < \tfrac1r \qquad \text{for all } i, j \le r . $$
$O_r$是$n$上开集的并，因此是开集。我们证明$\bigcap_r O_r$就是弱混合映射的集合。

设$T$是弱混合的。由@thm:wmx-forms的第2种形式，除一个密度为$0$的集合之外，每个$r^2$不等式对所有$n$成立。所以某个$n$满足所有这些不等式，且$T \in O_r$。

设$T \in O_r$对每个$r$成立，其中取值$n_r$。则$\langle U^{n_r} 1_D, 1_C \rangle \to m(C)m(D)$对列表中的所有集合$C, D$成立。端点为有理数的区间（含$\emptyset$）构成一个 π-系统，所以由@lem:wmx-pi-dense，函数$1_C$张成一个稠密子空间，并且像@exr:wmx-dense-family中一样，$\langle U^{n_r} f, g \rangle \to \int f \, dm \int \overline{g} \, dm$对所有$f, g \in L^2$成立。设$f$是特征值为$\lambda$的特征函数。则$\lvert \langle U^{n_r} f, f \rangle \rvert = \lvert \lambda^{n_r} \rvert \lVert f \rVert^2 = \lVert f \rVert^2$，所以$\lvert \int f \, dm \rvert^2 = \lVert f \rVert^2$。上式是柯西-施瓦茨不等式对$f$和$1$取等的情形，所以$f$是常数。由@thm:wmx-eigenfunctions，$T$是弱混合的。

*第二部分.* 设$T \in G$，设$A_1, \dots, A_l$为博雷尔集，且$\varepsilon > 0$。我们寻找一个弱混杂的$S \in G$，使其对所有$i$满足$m(SA_i \mathbin{\triangle} TA_i) < \varepsilon$。由@lem:indep-approximation可知，可以将$A_i$替换为dyadic区间的并集，代价是损失$\varepsilon$的一部分。因此，只需处理长度为$2^{-s}$的$q = 2^s$个dyadic区间$I_1, \dots, I_q$，其中以$\varepsilon / q$代替$\varepsilon$。我们再次写出$\varepsilon$。

*区间的一个排列.* 设$0 < \delta < 1$。集合$TI_i$把$[0, 1)$分成测度为$\frac1q$的若干部分。当$t$足够大时，存在互不相交的集合$E_1, \dots, E_q$，其并集为$[0, 1)$，每个都是长度为$2^{-t}$的二进区间之并，且满足$m(E_i \mathbin{\triangle} TI_i) < \delta$。为了得到它们，对集合$TI_i$作近似。同时属于几个近似的区间，归给第一个；不属于任何近似的区间，归给$E_1$。集合$E_i$的测度与$\frac1q$相差不到$\delta$。把长度为$2^{-t}$的区间从测度偏大的集合移到测度偏小的集合，直到每个集合的测度都是$\frac1q$。被移动的测度总共不超过$q\delta$，所以现在$m(E_i \mathbin{\triangle} TI_i) < (q + 1)\delta$。设$p = 2^t$。每个$I_i$和每个$E_i$都由$p/q$个小区间组成。所以存在$p$个小区间的一个平移型排列$Q$，使它对每个$i$都满足$QI_i = E_i$。

*一个周期.* 如果两个小区间$J, J'$处在$Q$的不同周期中，我们把它们的像$QJ$和$QJ'$互换，两个周期就并成一个。如果$J$和$J'$在同一个$I_i$中，则$QI_i$不变。只要还能这样做，就继续做。最后每个$I_i$只与一个周期相交，所以周期至多有$q$个。再用至多$q - 1$次交换把它们连起来。每次交换只在一个测度为$2/p$的集合上改变$Q$，所以$m(QI_i \mathbin{\triangle} E_i) \le 4q/p$。当$\delta$小、$t$大时，得到一个只有一个周期的$Q$，且$m(QI_i \mathbin{\triangle} TI_i) < \varepsilon / 2$。给小区间编号，使$QJ_j = J_{j+1}$对$0 \le j < p - 1$和$QJ_{p-1} = J_0$成立。

*一座塔.* 设$S_0$为查孔映射。它属于$G$，是弱混合的，因而是遍历的，且$m$无原子。设$\eta > 0$。由@thm:prc-rokhlin存在集合$D$，使$D, S_0D, \dots, S_0^{p-1}D$两两不交，且其并集的测度大于$1 - \eta$。于是$m(D) = b$，其中$\frac{1 - \eta}{p} < b \le \frac1p$。我们用这个事实：对$E, F$中满足$m(E) = m(F) > 0$的两个博雷尔集，存在从$E$到$F$的双射，在零测集意义下成立，保持$m$，且它与逆映射都可测。证明时只需取$F = [0, m(E))$。设$g(x) = m(E \cap [0, x))$。这个函数连续的、单调不减，并且当$0 \le u \le m(E)$时有$m(E \cap \{g < u\}) = u$，所以$g$把$E$上的$m$映到$F$上的$m$。使$g$取常值的区间至多可数，且它们与$E$的交是零测集。在$E$的其余部分，函数$g$是单射。由@lem:mps-inverse，还可以再去掉一个零测集，这时像是博雷尔集，逆映射可测。

设$J' \subseteq J_0$是长度为$b$的区间，$\varphi : D \to J'$是这样的映射。对$x \in D$和$0 \le j < p$，令$\varphi(S_0^j x) = Q^j \varphi(x)$。这把塔映到集合$Q^jJ' \subseteq J_j$的并集上。$[0, 1)$的其余部分两边测度相同，我们在那里用同类的映射延拓$\varphi$。所以$\varphi \in G$。设$S = \varphi S_0 \varphi^{-1}$。映射$\varphi$是从$S_0$的系统到$S$的系统的因子映射，所以$S$是弱混合的（@exr:wmx-factor）。在$Q^jJ'$上当$j < p - 1$时有$S = Q$。所以$S$与$Q$只在测度至多为$\eta + \frac1p$的集合上不同，于是$m(SI_i \mathbin{\triangle} QI_i) \le 2 (\eta + \frac1p)$。当$\eta$小、$t$大时，它小于$\varepsilon / 2$，并且$m(SI_i \mathbin{\triangle} TI_i) < \varepsilon$。
:::

::: solution exr:wmx-chacon-centralizer
记$b_n = [0, w_n)$为塔$n$的底层。它是不交并$b_n^1, b_n^2, b_n^3$，且$b_n^1 = b_{n+1}$。几乎每个点$x$对所有$t \in \mathbb{Z}$都满足$(T^t x)$，我们只用这样的点。它的名字是这样一个序列：在时刻$t$处取$0$，其中$T^t x \in B = [0, \frac23)$，在其余时刻取$1$。当$x$从底到顶穿过塔$n$时，它读出的词是$B_n$。两次这样的穿越之间，它在塔外停留$0$或$1$步，因为每个$B_{m+1} = B_mB_m1B_m$是一列词$B_n$，它们之间隔着$0$或$1$个符号$1$。所以点$b_n$的两次不同访问至少相隔$h_n$步。

*词的变化.* 对$n \ge 1$，词$B_n$由词$0010$组成，它们之间隔着$0$或$1$个符号$1$。所以任意四个连续符号中含有一个$1$，也含有一个$0$，因为没有两个 1 相邻。因此在$B_n$的$l$个连续符号中，至少有$\frac l4 - 1$对相邻符号互不相同。

*第一步：移动过的词永远对不上.* 我们断言$c = \inf_{j \ge 1} m(B \mathbin{\triangle} T^{-j}B)$是正的。对单个$j$，测度是正的。否则$B$在$T^j$下差一个零测集不变，而由@exr:wmx-power-weak，$T^j$是弱混合的，因而是遍历的，于是$m(B) = \frac23$。还需对大的$j$给出测度的下界。设$k$是满足$h_k \ge j$的最小数。则$j \ge h_{k-1} + 1 > \frac13 h_k$。取$1 \le r \le j - 1$，使$B_k$在位置$r - 1$和$r$处符号不同。由@ex:wmx-chacon，映射$T^j$把塔$k$第$h_k - j + r$层的一半映到第$r$层，另一半映到第$r - 1$层。两者中一个属于$B$，另一个不属于。所以第$h_k - j + r$层有一半落在$B \mathbin{\triangle} T^{-j}B$中，不管它自己的符号是什么。这样的$r$至少有$\frac j4 - 1$个，所以
$$ m(B \mathbin{\triangle} T^{-j}B) \ge \tfrac12 w_k \left( \tfrac j4 - 1 \right) \ge \tfrac{1}{24} h_k w_k - \tfrac12 w_k \ge \tfrac{1}{36} - \tfrac12 w_k . $$
最后一个界限使用了$h_kw_k = 1 - 3^{-k-1} \ge \frac23$。对于$j \to \infty$，我们有$w_k \to 0$。所以下确界是正数。

*第二步：三个窗口.* 设$h = h_n$，其中$n \ge 1$，设$y$为一个点，并设$M \ge 0$。从$y$的名字中截取时刻$[0, h)$、$[h, 2h)$和$[2h + 1, 3h + 1)$处的三个词。假设第一个与第二个至多有$M$处不同，第二个与第三个也如此。我们断言：存在$k$，满足$\lvert k \rvert \le 4M + 5$，使$y \in T^k b_n$。

设$t_1$为首次出现$t \ge 0$且满足$T^t y \in b_n$的时刻。则$t_1 \le h$。设$t_0 < t_1 < t_2$为在$b_n$中的连续访问时刻，满足$t_1 - t_0 = h + s_0$和$t_2 - t_1 = h + s_1$，其中$s_0, s_1 \in \{0, 1\}$。

设$s_1 = 1$。在时刻$t_1 + u$（其中$0 \le u < h - t_1$）时，点位于塔$n$的位置$u$。再经过$h$步，若$u \ge 1$，它位于位置$u - 1$。所以前两个窗口在满足$B_n(u) \ne B_n(u - 1)$的每个位置$u$处都不同，这样的位置至少有$\frac14 (h - t_1) - 1$个。因此$h - t_1 \le 4M + 4$。点$y = T^{-t_0}(T^{t_0}y)$属于$T^kb_n$，其中$k = -t_0 = h + s_0 - t_1 \le 4M + 5$。

设$s_1 = 0$。在时刻$t_1 + u$（其中$h - t_1 \le u \le h - 2$）时，该时刻在第二个窗口内，点位于位置$u$。再经过$h + 1$步，它位于位置$u + 1$。所以后两个窗口在满足$B_n(u) \ne B_n(u + 1)$的每个位置$u$处都不同，这样的位置至少有$\frac14 t_1 - 1$个。因此$t_1 \le 4M + 4$，且$k = -t_1$。

*第3步：$S$沿轨道移动$b_n^1$。* 去掉一个零测集，使$ST^t = T^tS$对所有$t \in \mathbb{Z}$成立。令$D = S^{-1}B$。与@lem:wmx-full-level的证明相同，存在塔$n$的若干层的并集$D_n$，满足$\varepsilon_n = m(D \mathbin{\triangle} D_n) \to 0$。令$C_n$是长度为$h_n$的字：在$D_n$所标出的那些层的位置上写$0$，其余位置写$1$。对$x \in b_n$，令$e(x)$为使$T^t x \in D$与$T^t x \in D_n$恰有一个成立的$t \in [0, h_n)$的个数。由于$T^t x \in D$等价于$T^t Sx \in B$，这个数就是$Sx$在$[0, h_n)$上的名字中与$C_n$不同的位置的个数。$e$在$b_n$上的积分至多为$\varepsilon_n$。因此，$e(x) > \sqrt{\varepsilon_n} \, h_n$成立的集合，其测度至多为$\sqrt{\varepsilon_n} / h_n \le 2 \sqrt{\varepsilon_n} \, w_n$。

点 $x \in b_n^1$ 在时刻 $0$、$h_n$ 和 $2h_n + 1$ 位于 $b_n$ 中。设 $G_n$ 是所有满足下述条件的 $x \in b_n^1$ 组成的集合：三个点 $x' = x, T^{h_n}x, T^{2h_n + 1}x$ 都满足 $e(x') \le \sqrt{\varepsilon_n} \, h_n$。则
$$ m(b_n^1 \setminus G_n) \le 6 \sqrt{\varepsilon_n} \, w_n . $$
对于$x \in G_n$，第2步中的三个窗口$y = Sx$都接近$C_n$，因此其中任意两个最多在$2 \sqrt{\varepsilon_n} \, h_n$处不同。故有$Sx \in T^k b_n$与$\lvert k \rvert \le r_n = 8 \sqrt{\varepsilon_n} \, h_n + 5$。我们有$r_n / h_n \to 0$。当$n$较大时，数值$k = k_n(x)$是唯一的，因为$2r_n < h_n$。

*第4步：这个数值对所有 $x \in G_n$ 都相同。* 让 $x, x' \in G_n$ 拥有数值 $k$ 和 $k + j$ 以及 $j \ge 1$。在某一时刻，$t \in [0, h_n)$ 与 $0 \le t + k < h_n$ 一起，$Sx$ 的名称具有符号 $B_n(t + k)$。因此，$C_n(t) = B_n(t + k)$ 对于所有这些 $t$ 到 $\sqrt{\varepsilon_n} \, h_n$ 都成立。同样的情况也适用于 $k + j$。在 $u = t + k$ 的情况下，我们得到 $B_n(u) = B_n(u + j)$ 对于所有 $u \in [0, h_n - j)$，最多到 $2 \sqrt{\varepsilon_n} \, h_n + r_n$。这些例外的层级，即 $j \le 2r_n$ 的顶层以及其余的 $R_n$，覆盖了 $B \mathbin{\triangle} T^{-j}B$。所以
$$ c \le m(B \mathbin{\triangle} T^{-j}B) \le w_n \left( 2 \sqrt{\varepsilon_n} \, h_n + 3 r_n \right) + 3^{-n-1} . $$
右边趋近于$0$。因此对于大的$n$这是不可能的，且$k_n(x) = k_n$在$G_n$上为常数。

*第5步：这个数不依赖于$n$。* 对大的$n$，集合$G_n$和$G_{n+1}$有公共点$x$。两者都包含于$b_n^1 = b_{n+1}$，集合$G_n$补足它，只差测度$6 \sqrt{\varepsilon_n} \, w_n$，且$m(G_{n+1})$接近$\frac19 w_n$。于是$T^{-k_n}Sx \in b_n$且$T^{-k_{n+1}}Sx \in b_{n+1} \subseteq b_n$。所以$k_n - k_{n+1}$为$0$，或其模长至少为$h_n$。但$\lvert k_n \rvert + \lvert k_{n+1} \rvert \le r_n + r_{n+1}$，对大的$n$这小于$h_n$，因为$h_{n+1} \le 4h_n$。所以$k_n = k_{n+1}$，并且存在数$k$，使对所有大的$n$有$k_n = k$。

*第6步：$S = T^k$。* 设$x \in G_n$，且$\lvert k \rvert \le i < h_n - \lvert k \rvert$，并令$z = T^ix$。则$Sz = T^iSx \in T^{i+k}b_n$，且$T^kz = T^{i+k}x \in T^{i+k}b_n$。这个集合是塔$n$的一层，所以$\lvert Sz - T^kz \rvert < w_n$。这类点$z$组成集合$E_n$，其测度为
$$ (h_n - 2 \lvert k \rvert) \, m(G_n) \ge (h_n - 2 \lvert k \rvert) \left( \tfrac13 - 6 \sqrt{\varepsilon_n} \right) w_n \to \tfrac13 . $$
属于无穷多个$E_n$的点组成的集合，其测度至少为$\frac13$，且$Sz = T^kz$在此集合上成立。集合$\{ z : Sz = T^kz \}$在$T$作用下几乎不变，至多差一个零测集，因为$S$与$T$可交换，且$T$是一一映射。$T$是遍历的，因此该集合的测度为$1$。
:::

::: solution exr:wmx-chacon-compute
使用`Correlation`中的@sec:wmx-computing。在高度$1, 4, 13, 40, 121, 364, 1093$处，程序给出$\frac13, \frac49, \frac{13}{27}, \frac{40}{81}, \frac{121}{243}, \frac{364}{729}, \frac{1093}{2187}$。这些是$\frac12 (1 - 3^{-n-1})$的值@eq:wmx-peaks。

对$1 \le n \le 2000$，到$\frac49$的距离在$41$个$n$取值上大于$\frac{1}{20}$。不超过$123$时，这些取值是$1, 9, 27, 41, 42, 54, 81, 108, 120, 121, 122, 123$。从$124$到$366$，它们是$162, 216, 243, 270, 324, 363, 364, 365, 366$。超过$366$时，它们是$27$的$1092$、$1093$、$1094$、$1095$和$16$倍。最大值是在$n = 729$处的$\frac{1214}{2187} = 0.5551$，所以这些高度上的值远离$\frac49$，但它们不是最大的值。在$n = 1095 = h_6 + 2$处，值是$0.3890$，是$n = 1$之后最小的值。$1 \le n \le 2000$的平均距离为$0.0145$。
:::

::: solution exr:wmx-lean
```lean
import Mathlib.Dynamics.Ergodic.Ergodic
import Mathlib.MeasureTheory.Measure.Prod

open MeasureTheory

theorem ergodic_of_ergodic_prod {X : Type*} [MeasurableSpace X]
    {μ : Measure X} [IsProbabilityMeasure μ] {T : X → X}
    (hT : MeasurePreserving T μ μ)
    (h : Ergodic (Prod.map T T) (μ.prod μ)) : Ergodic T μ := by
  refine Ergodic.of_preimage_eq hT fun A hA hinv => ?_
  have hinv' : Prod.map T T ⁻¹' (A ×ˢ Set.univ) = A ×ˢ Set.univ := by
    rw [Set.preimage_prod_map_prod, hinv, Set.preimage_univ]
  have h01 := h.prob_eq_zero_or_one
    (hA.prod MeasurableSet.univ).nullMeasurableSet (by rw [hinv'])
  rw [Measure.prod_prod, measure_univ, mul_one] at h01
  rw [Filter.eventuallyEmptyOrUniv_iff']
  rcases h01 with h0 | h1
  · exact Or.inl (ae_eq_empty.2 h0)
  · exact Or.inr (ae_eq_univ.2 ((prob_compl_eq_zero_iff hA).2 h1))
```

第一行将命题归结为满足$T^{-1}A = A$的可测集。证明考察集合$A \times X$。若$T^{-1}A = A$，则此集合在$T \times T$下不变（`hinv'`），并且可测。$T \times T$的遍历性表明它的测度为$0$或$1$（`h01`）。这个测度为$\mu(A) \mu(X) = \mu(A)$。最后几行把两种情形翻译出来：测度为$0$的集合几乎处处等于$\emptyset$，测度为$1$的集合几乎处处等于$X$。

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
