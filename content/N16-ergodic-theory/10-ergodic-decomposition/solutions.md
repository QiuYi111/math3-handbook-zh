---
title: 答案与解法
---

## 自我检测

::: answer chk:edc-opening
1. 对于无理数$x$，极限是圆上的平均值，$0$。对于$x = 0$，该映射不会移动点，因此每个平均值都是$\cos 2\pi y$。
2. 它是$g$，因为$g$是不变量。
3. 不对。轨道一直停留在第一个点所在的圆上。
:::

::: answer chk:edc-factors
1. 单点因子，以及系统本身，同构意义下。
2. 不对。每个集合$T^{-1}A$中若有$x$，就也有$x + \frac12$。集合$[0, \frac12)$不可能与这样的集合只差一个零测集。
3. 两边都是 $\frac12$。$\cos^2 2\pi y$在圆上的平均值是 $\frac12$，且 $f(F(x, y)) = \cos^2 2\pi(y + x)$在 $y$中的平均值相同。
:::

::: answer chk:edc-disintegration
1. 第一种情形下，对所有$x$都有$\mu_x = \mu$；第二种情形下$\mu_x = \delta_x$。
2. 方程@eq:edc-functional对每种选择$f, g, p, q$都在一个零测集外成立。对于不可数多种选择，这些零测集的并集不一定是零测集。
3. 直线$x > 0$上得到密度$\int_0^1 4xt \, dt = 2x$。所以$\mu_x$在这条直线上有密度$\frac{4xt}{2x} = 2t$。这与$x$无关，因此$x$与$y$相互独立。
:::

::: answer chk:edc-ergodic
1. $\frac25$的倍数对$1$取模得到$0, \frac15, \dots, \frac45$。因此$\mu_x$是在五个点$x + \frac k5$上的均匀测度。
2. $\mu_x = \delta_x$，因为所有集合都是不变的。
3. 在第一部分中，极限是$\frac56 \cdot 0.9 + \frac16 \cdot 0.5 = \frac56$。在第二部分中，极限是$0$。
:::

::: answer chk:edc-unique
1. $P = \frac12 (\delta_{\nu_{0.3}} + \delta_{\nu_{0.6}})$。熵是$0.8813$和$0.9710$的平均值，即$0.9261$比特。
2. 由@prop:edc-unique的第3部分得$\{\rho, \rho'\} = \{\nu, \nu'\}$。
3. 不对。对伯努利测度，出现两个正面的概率是出现一个正面概率的平方，而$0.225 \ne 0.45^2$。
:::

::: answer chk:edc-relative
1. 每个块有四个点，所以共有八个点。一个点的重量是$\frac12 \cdot \frac12 \cdot \frac12 = \frac18$。
2. 这个积分是$\int \lvert \mathbb{E}[f \mid \mathcal{Y}] \rvert^2 \, d\mu$。所以它等于$0$当且仅当$\mathbb{E}[f \mid \mathcal{Y}] = 0$几乎处处成立。
3. $F^n(x, y)$的第二个坐标是$y + nx + \frac{n(n-1)}2 \alpha$。所以$g \cdot U^n f$是$x$的函数，其绝对值为$1$，左边是$1$。右边的被积函数是$e^{-2\pi i(y - y')} e^{2\pi i(y - y')} = 1$。
:::

::: answer chk:edc-joinings
1. 是的，旋转具有离散谱，而倍增映射是混合的，因此也是弱混合的。
2. 当长度是$2$和$3$时，乘积映射有一个长度为$6$的循环。它唯一的不变概率测度是乘积测度，因此这两个循环不相交。当长度是$2$和$4$时，乘积映射有两个长度为$4$的循环。其中一个循环上的均匀测度也是联结，因此它们不相交。
3. 函数$Pf$可以是非恒定的特征函数。对对角线上的联结，$Pf = f$。
:::

::: answer chk:edc-module
1. 第一个是$L^2(\mu)$中的柯西–施瓦茨不等式。第二个是积分算子$\int H(x, x') f(x') \, d\mu(x')$。
2. 这里 $\mu_x = \delta_x$，所以 $(H * f)(x) = H(x, x) f(x)$。
3. 两个第二坐标都增加同样的$x$，所以$y - y'$不变。对$g = e^{2\pi i y}$，我们得到$\int_0^1 e^{2\pi i (y - t)} e^{2\pi i t} \, dt = e^{2\pi i y}$。
:::

::: answer chk:edc-computing
1. 各部分$0, 0, -1$，以及尺寸$2$。
2. $\sqrt{0.1 \cdot 0.9 / 10^4} = 0.003$.
3. 我们不知道哪些点位于同一区域，因此也不知道这些条带。点的长轨道可以显示这一点。
:::

## 解法

::: solution exr:edc-permutation
一个不变测度在每个循环上具有相等的权重。因此它是 $a \rho + (1 - a) \rho'$ 与 $0 \le a \le 1$ 的组合，其中 $\rho$ 在 $\{1, 2\}$ 上是均匀分布的，$\rho'$ 在 $\{3, 4, 5\}$ 上是均匀分布的。均匀测度是 $\frac25 \rho + \frac35 \rho'$。它的遍历部分是 $\rho$ 和 $\rho'$。
:::

::: solution exr:edc-first-coordinate
$\mathbb{E}[f \mid \mathcal{Y}](x, y) = \int_0^1 (x + t)^2 \, dt = x^2 + x + \frac13$。这个函数是$\mathcal{Y}$-可测的，并且由 Fubini 定理，它在每个集合$C \times [0, 1]$上的积分与$f$相同。
:::

::: solution exr:edc-partition
对$x \in A_i$，令$\mu_x(B) = \frac{\mu(B \cap A_i)}{\mu(A_i)}$。对有界可测函数$f$，函数$x \mapsto \int f \, d\mu_x$在每个$A_i$上为常数，因此是$\mathcal{Y}$可测的。它在$A_i$上的积分是$\mu(A_i) \cdot \frac{1}{\mu(A_i)} \int_{A_i} f \, d\mu = \int_{A_i} f \, d\mu$。$\mathcal{Y}$的每个集合是若干$A_i$之并，因此该函数是$\mathbb{E}[f \mid \mathcal{Y}]$。
:::

::: solution exr:edc-rational-rotation
由于$p$与$q$互素，$\frac pq$的倍数模$1$恰好取遍所有$\frac kq$，其中$0 \le k < q$。所以$x$的轨道由$q$个点$x + \frac kq$组成，而$T$在这些点上构成一个循环。一个集合不变，当且仅当它与$x$同在时包含所有这些点。所以$\mathbb{E}[f \mid \mathcal{I}](x)$是$f$在这些点上的平均值：这个平均值是不变函数，而且它在每个不变集合上的积分与$f$相同，因为按$\frac kq$旋转保持$m$。因此$\mu_x$是这$q$个点上的均匀测度。它依赖于$q$，与$p$无关。
:::

::: solution exr:edc-point-mass
设$\mathcal{Y} = \mathcal{B}$（模零测集）。对证明@thm:edc-disintegration中的可数稠密集$D$中的每个$f$，$\int f \, d\mu_x = \mathbb{E}[f \mid \mathcal{Y}](x) = f(x)$对几乎每个$x$成立。一个零测集就足以涵盖所有$f \in D$，所以$\mu_x = \delta_x$对几乎每个$x$成立。

反过来，设几乎每个$\mu_x$都是点质量，并设$A \in \mathcal{B}$。那么对几乎每个$x$，$\mu_x(A)$是$0$或$1$。令$C = \{ x : \mu_x(A) = 1 \}$。这个集合属于$\mathcal{Y}$，且$\mathbb{E}[1_A \mid \mathcal{Y}] = 1_C$。在$C$及其补集上积分，得$\mu(A \cap C) = \mu(C)$和$\mu(A \setminus C) = 0$。所以$A = C$（模零测集）。
:::

::: solution exr:edc-double-skew
在圆周$x$上，映射是旋转$2x$，它无理当且仅当$x$无理。所以当$x$无理时，每个连续函数$f$的平均值趋于它在圆周上的平均值，如@sec:edc-opening所述。这给出几乎处处成立的$\mathbb{E}[f \mid \mathcal{I}](x, y) = \int_0^1 f(x, t) \, dt$，而$\mu_x$是圆周$x$上的勒贝格测度。这是遍历测度，因为无理旋转是遍历的。在圆周$x = \frac12$上，旋转$1$是恒等映射，那里的部分会是单点。但这个圆周的测度为$0$，而条件测度只在模零测集意义下确定。
:::

::: solution exr:edc-commute
设$A \in \mathcal{Y}$。对$f = 1_A$，假设给出$1_{T^{-1}A} = \mathbb{E}[1_A \mid \mathcal{Y}] \circ T = \mathbb{E}[1_{T^{-1}A} \mid \mathcal{Y}]$。所以$T^{-1}A$与$\mathcal{Y}$中的某个集合（模零测集）一致。

现在设$A' = TA$（模零测集）为可测集，且$T^{-1}A' = A$。对$f = 1_{A'}$，我们得到$\mathbb{E}[1_{A'} \mid \mathcal{Y}] \circ T = \mathbb{E}[1_A \mid \mathcal{Y}] = 1_A = 1_{A'} \circ T$。由于$T$可逆且保持$\mu$，这给出几乎处处成立的$\mathbb{E}[1_{A'} \mid \mathcal{Y}] = 1_{A'}$。所以$A'$与集合$A'' \in \mathcal{Y}$（模零测集）一致，且$A = T^{-1}A'$与$T^{-1}A''$一致。两个包含关系都成立，所以$T^{-1}\mathcal{Y} = \mathcal{Y}$（模零测集）。
:::

::: solution exr:edc-mixture
存在集合$A$满足$\nu(A) \ne \nu'(A)$。令$G$为所有使$A_N 1_A(x)$收敛到$\nu(A)$的$x$组成的集合。它是不变的：在$x$与$Tx$处的平均值之差至多为$\frac2N$。由@thm:bkh-birkhoff，$\nu(G) = 1$。对$\nu'$-几乎每个$x$，平均值收敛到$\nu'(A)$，所以$\nu'(G) = 0$。所以$G$在$a \nu + (1 - a) \nu'$时的测度为$a$，且$0 < a < 1$。
:::

::: solution exr:edc-common-factor
设$\pi : X \to Z$和$\pi' : X' \to Z$为因子映射，设$\lambda$为在$Z$上的相对独立耦合。它是一个耦合：对$A \in \mathcal{B}$，有$\lambda(A \times X') = \int \mu_z(A) \, d\zeta(z) = \mu(A)$，对$X'$同样成立。由@thm:edc-disintegration的第4部分，$T \times T'$对几乎每个$z$都把$\mu_z \times \mu'_z$映到$\mu_{Rz} \times \mu'_{Rz}$，且$R$保持$\zeta$。因此$T \times T'$保持$\lambda$。

设$C$是$Z$的可测子集。对几乎每个$z$，测度$\mu_z$和$\mu'_z$都落在$z$的纤维上。所以
$$ \lambda(\pi^{-1}C \times \pi'^{-1}C) = \int 1_C(z) \, 1_C(z) \, d\zeta(z) = \zeta(C) . $$
这些系统互不相交，所以$\lambda$是乘积，且$\mu(\pi^{-1}C) \, \mu'(\pi'^{-1}C) = \zeta(C)^2$是同一个值。所以$\zeta(C)$是$0$或$1$。
:::

::: solution exr:edc-everywhere
*测度。* 对固定的$x$，映射$f \mapsto f^*(x)$在$C(K)$上是线性的、正的，且$1^* = 1$。由@thm:rmk-riesz知，存在概率测度$\mu_x$，满足$f^*(x) = \int f \, d\mu_x$。按假设，它关于$x$连续。函数$f \circ T$和$f$在$x$处的平均值相差至多$\frac2N \max \lvert f \rvert$，所以$(f \circ T)^* = f^*$，且$\mu_x$不变。同样地，$f^*(Tx) = f^*(x)$。

它们是遍历的。设$F$为$x$轨道的闭包。由于$f^*$在轨道上连续且为常数，故$f^* = f^*(x)$在$F$上成立。此外$\mu_x(F) = 1$：函数$f(z) = \min(1, d(z, F))$在轨道上是$0$的，因此$\int f \, d\mu_x = f^*(x) = 0$。所以对$\mu_x$-几乎每一个$z$，平均值$A_N f(z)$收敛于$f^*(z) = f^*(x) = \int f \, d\mu_x$，对每个$f \in C(K)$。证明@thm:edc-ergodic-decomposition的最后一步表明$\mu_x$是遍历的。

*没有其他情况。* 设$\nu$是遍历的。由@thm:bkh-birkhoff，有某个$z$，使得对可数稠密集中的所有$f$都有$A_N f(z) \to \int f \, d\nu$。对这些$f$，有$\int f \, d\mu_z = \int f \, d\nu$，所以$\nu = \mu_z$。

*开篇。* 对$f(x, y) = \cos 2\pi y$，平均值在每一点都收敛，因为每个轨道在其圆周上要么稠密，要么有限。但$f^*(x, y) = 0$对无理$x$成立，而$f^*(0, y) = \cos 2\pi y$。所以$f^*$不连续，假设不成立。
:::

::: solution exr:edc-self
$(x, x)$的分布$\lambda$是该系统与自身的耦合，且$\lambda(A \times B) = \mu(A \cap B)$。若系统与自身不相交，则$\lambda = \mu \times \mu$，由$B = A$得$\mu(A) = \mu(A)^2$。所以$\mu(A)$是$0$或$1$。

反过来，设所有测度都是$0$或$1$，设$\lambda$是一个耦合。若$\mu(A) = 0$或$\mu(B) = 0$，则$\lambda(A \times B) = 0 = \mu(A) \mu(B)$。若两者都是$1$，则$A \times B$的补集包含在$(A^c \times X) \cup (X \times B^c)$中，后者的测度为$0$。所以$\lambda(A \times B) = 1$。因此$\lambda = \mu \times \mu$。
:::

::: solution exr:edc-extremes
由@eq:edc-relative-integral，$\lambda(A \times B) = \int \mathbb{E}[1_A \mid \mathcal{Y}] \, \mathbb{E}[1_B \mid \mathcal{Y}] \, d\mu$。对$\mathcal{Y} = \{\emptyset, X\}$，这是$\mu(A) \mu(B)$，所以$\lambda = \mu \times \mu$。对$\mathcal{Y} = \mathcal{B}$，它是$\mu(A \cap B)$，所以$\lambda$是$(x, x)$的分布。它位于对角线上，对角线对恒等因子映射而言就是$X \times_Y X$。由@exr:edc-self，两者相等当且仅当每个可测集的测度为$0$或$1$。在标准空间上，由@exr:edc-point-mass知，$\mu$此时是一个点质量，因为$\mathcal{B} = \{\emptyset, X\}$与$\mu_x = \mu$模零集相等。
:::

::: solution exr:edc-exchangeable
由@prop:mconv-de-finetti知，存在$[0, 1]$上的分布$\rho$，使得对每个含$k$个1的词$w = w_0 \dots w_{n-1}$
$$ \mu(x_0 \dots x_{n-1} = w) = \int \theta^k (1 - \theta)^{n - k} \, d\rho(\theta) = \int \nu_\theta(x_0 \dots x_{n-1} = w) \, d\rho(\theta) . $$
圆柱集构成一个π系，并生成σ代数，所以对一切可测$A$有$\mu(A) = \int \nu_\theta(A) \, d\rho(\theta)$。平移保持每个$\nu_\theta$，所以保持$\mu$。由@prop:mps-bernoulli-ergodic，每个$\nu_\theta$都是遍历的；这对$\theta = 0$和$\theta = 1$也成立，此时它是不动点处的点质量。由@prop:edc-unique可知，$\rho$在$\theta \mapsto \nu_\theta$下的像$P$是遍历测度上的测度，其平均值为$\mu$。它是遍历分解。所以遍历部分是$\nu_\theta$，而$\theta$是序列中1所占比例的极限。

若对$\mu$而言该平移是遍历的，则由唯一性可知$P$是位于$\mu$的点质量，因此$\mu = \nu_\theta$对某个$\theta$成立。并非每一个遍历测度都属于此类。在两个序列$0101\dots$和$1010\dots$上的均匀测度是遍历的。单词$01$在位置$0, 1$处的概率为$\frac12$。交换位置$1$与$2$会使得$x_0 x_2 = 01$具有相同的概率，但它却是$0$。
:::

::: solution exr:edc-adjoint
设 $H^*(x, x') = \overline{H(x', x)}$。伴随算子为 $g \mapsto H^* * g$。设 $f, g \in L^2(\mu)$。函数 $\lvert f(x') \, g(x) \rvert$在 $\lambda$上可积，由柯西-施瓦茨不等式，并且由于 $\lambda$的两个投影均为 $\mu$。@prop:edc-relative的第二部分对可积函数也成立，通过截断法。所以
$$ \langle H * f, g \rangle = \int \int H(x, x') \, f(x') \, \overline{g(x)} \, d\mu_x(x') \, d\mu(x) = \int H(x, x') \, f(x') \, \overline{g(x)} \, d\lambda(x, x') . $$
由@eq:edc-relative-integral$\lambda$可知，当交换$x$和$x'$时，其值不变。因此这是
$$ \int H(x', x) \, f(x) \, \overline{g(x')} \, d\lambda(x, x') = \int f(x) \, \overline{\int \overline{H(x', x)} \, g(x') \, d\mu_x(x')} \, d\mu(x) = \langle f, H^* * g \rangle . $$
:::

::: solution exr:edc-entropy
设$\xi$为一个有限划分，包含$k$个单元。如同@sec:kse-entropy所述，$\xi_m^n$是$T^{-j}\xi$与$m \le j \le n$的连接。熵$H(\xi_0^{n-1} \mid \mathcal{I})$是函数$-t \log t$在取值$t = \mathbb{E}[1_A \mid \mathcal{I}](x) = \mu_x(A)$上，以$A \in \xi_0^{n-1}$为条件的积分之和。因此$H(\xi_0^{n-1} \mid \mathcal{I}) = \int H_{\mu_x}(\xi_0^{n-1}) \, d\mu(x)$。

*两个界限。* 由@thm:kse-entropy-rules的第4部分、$H(\xi_0^{n-1} \mid \mathcal{I}) \le H(\xi_0^{n-1})$得证。对于另一个界限，令$\mathcal{J}$为函数$\mathbb{E}[1_A \mid \mathcal{I}]$在$A \in \xi_0^{n-1}$下生成的σ-代数。塔法则给出$\mathbb{E}[1_A \mid \mathcal{J}] = \mathbb{E}[1_A \mid \mathcal{I}]$，因此$H(\xi_0^{n-1} \mid \mathcal{I}) = H(\xi_0^{n-1} \mid \mathcal{J})$。由@thm:bkh-birkhoff可知，这些函数几乎处处是$\frac1N \sum_{j=n}^{n+N-1} 1_A(T^j x)$在$N \to \infty$下的极限。集合$T^{-j}A$满足$j \ge n$属于$\xi_n^\infty$，因此$\mathcal{J} \subseteq \xi_n^\infty$几乎处处成立。现在使用规则的第4部分，链式法则@eq:kse-chain应用$n$次，规则的第6部分，以及@prop:kse-rate的第2部分：
$$ H(\xi_0^{n-1} \mid \mathcal{J}) \ge H(\xi_0^{n-1} \mid \xi_n^\infty) = \sum_{j = 0}^{n-1} H(T^{-j}\xi \mid \xi_{j+1}^\infty) = n \, H(\xi \mid \xi_1^\infty) = n \, h_\mu(T, \xi) . $$

*一个划分。* 除以 $n$，并令 $n \to \infty$。右端点趋于 $h_\mu(T, \xi)$，所以 $\frac1n \int H_{\mu_x}(\xi_0^{n-1}) \, d\mu(x)$也趋于该值。对于几乎每一个 $x$，测度 $\mu_x$是不变的，因此被积函数 $\frac1n H_{\mu_x}(\xi_0^{n-1})$收敛到 $h_{\mu_x}(T, \xi)$。它介于 $0$与 $\log k$之间。由控制收敛定理得 $h_\mu(T, \xi) = \int h_{\mu_x}(T, \xi) \, d\mu(x)$。

*上确界。* σ-代数 $\mathcal{B}$由可数多个集合 $B_1, B_2, \dots$生成，因为 $X$是紧度量空间的一个子集。令 $\xi_i$为划分 $\{B_l, B_l^c\}$与 $l \le i$的连接。每个划分都细化前一个，它们共同生成 $\mathcal{B}$。根据 @thm:kse-kolmogorov-sinai的第3部分，$\xi_i$的熵增加到 $h_\mu(T)$（当趋于 $\mu$时），并几乎处处趋于 $h_{\mu_x}(T)$（当趋于 $\mu_x$时）。因此 $h_{\mu_x}(T)$在 $x$中是可测的，单调收敛定理给出该公式。
:::

::: solution exr:edc-choquet
设$T$是紧度量空间$K$上的连续映射，且设$M = M(K, T)$。它是$C(K)$的对偶空间的一个子集，配备弱*拓扑，该拓扑是局部凸的。由@prop:uqe-set知其为凸且紧致。由于$C(K)$是可分的，故该集合是可度量的。由@thm:uqe-extreme可知其极值点是遍历测度。设$\mu \in M$。根据取自原始文献的布歇定理，存在一个概率测度$P$作用在极值点集合上，满足对每个连续线性泛函$\varphi$都有$\varphi(\mu) = \int \varphi \, dP$。

对$f \in C(K)$，泛函$\varphi(\nu) = \int f \, d\nu$是线性且连续的。故$\int f \, d\mu = \int \big( \int f \, d\nu \big) dP(\nu)$。对满足$f = 1_A$且$A$为 Borel 集的情形，我们需要这一点。对闭集$A$，函数$f_n = \max(0, 1 - n \, d(\cdot, A))$连续且递减到$1_A$。用两次控制收敛定理可得$\mu(A) = \int \nu(A) \, dP(\nu)$，且$\nu \mapsto \nu(A)$是可测的。具有这两条性质的集合$A$构成一个 Dynkin 系，而闭集构成一个 π-系。故由@thm:salg-pi-lambda，该公式对所有 Borel 集成立。因此$\mu$是$P$的平均值，是遍历测度空间上的一个测度。
:::

::: solution exr:edc-zero-entropy
设$(X, \mu, T)$的熵为$0$，设$(Y, \nu, S)$为伯努利移位，设$\lambda$为一个连接。设$\xi$为$X$的一个有限划分，设$\eta$为$Y$由符号$y_0$所构成的划分。我们将两者都视为$X \times Y$的划分。所有熵均针对$\lambda$和映射$T \times S$。对于单个因子的划分，其熵即为此因子的熵。

*一个下界。* 符号相互独立，所以 $H(\eta_0^{n-1}) = n H(\eta)$。链式法则给出
$$ H(\eta_0^{n-1} \mid \xi_0^{n-1}) = H(\xi_0^{n-1} \vee \eta_0^{n-1}) - H(\xi_0^{n-1}) \ge n H(\eta) - H(\xi_0^{n-1}) , $$
和 $\frac1n H(\xi_0^{n-1}) \to h_\mu(T, \xi) = 0$。

*上界。* 固定$k \ge 1$，令$n = kr$。划分$\eta_0^{n-1}$是平移后的划分$\eta_{ik}^{ik + k - 1}$的并，其中$0 \le i < r$。由链式法则和@thm:kse-entropy-rules的第4部分，并的熵至多等于各熵之和，且$\xi_0^{n-1}$细化$T^{-ik}\xi$。因此由规则的第6部分可得
$$ H(\eta_0^{n-1} \mid \xi_0^{n-1}) \le \sum_{i=0}^{r-1} H(\eta_{ik}^{ik+k-1} \mid T^{-ik}\xi) = r \, H(\eta_0^{k-1} \mid \xi) . $$
除以$r$，令$r \to \infty$。两个界给出$H(\eta_0^{k-1} \mid \xi) \ge k H(\eta) = H(\eta_0^{k-1})$。因此等号成立。由规则第4条中等号成立的情形，取平凡σ-代数，$\eta_0^{k-1}$与$\xi$关于$\lambda$独立。

*所有集合。* 设$A \in \mathcal{B}$，设$C$是$Y$的一个柱集，只依赖于从$-l$到$l$的位置。则$S^{-l}C$只依赖于从$0$到$2l$的位置，因此它是$\eta_0^{2l}$的若干单元之并。利用划分$\{T^{-l}A, (T^{-l}A)^c\}$的独立性：
$$ \lambda(A \times C) = \lambda(T^{-l}A \times S^{-l}C) = \mu(T^{-l}A) \, \nu(S^{-l}C) = \mu(A) \, \nu(C) . $$
集合$A \times C$构成一个π系统，它生成$X \times Y$的σ-代数。因此$\lambda = \mu \times \nu$。
:::

::: solution exr:edc-cat-grid
`examples/N16/decomposition/`中的函数`CatGrid`、`Components`和`Order`完成计数。部分取值如下：

| $N$ | 矩阵的阶 | 循环 | 满长循环上的点数 | 占比 |
| --- | --- | --- | --- | --- |
| $2$ | $3$ | $2$ | $3$ | $0.7500$ |
| $5$ | $10$ | $5$ | $20$ | $0.8000$ |
| $10$ | $30$ | $10$ | $60$ | $0.6000$ |
| $11$ | $5$ | $25$ | $120$ | $0.9917$ |
| $30$ | $60$ | $46$ | $480$ | $0.5333$ |
| $59$ | $29$ | $121$ | $3480$ | $0.9997$ |
| $60$ | $60$ | $138$ | $2400$ | $0.6667$ |

$2 \le N \le 60$中的最小占比是$\frac{480}{900}$，在$N = 30$处取得。在$N = 4$时，以及在范围内的每个素数$N \ne 5$时，除一个点外，所有点都在满长循环上；除此之外，没有其他$N \ge 2$满足这一点。

对于素数$N \ne 5$，有一个原因。多项式$t^2 - 3t + 1$的判别式为$5$，因此在包含模$N$整数的域中，该矩阵有两个不同的特征值$a$和$a^{-1}$。若矩阵的$k$次幂固定一个不同于$0$的点，则$a^k = 1$或$a^{-k} = 1$，故二者都等于$1$。矩阵可对角化，所以其$k$次幂是恒等映射。因此，除不动点$0$外，每个循环的长度都等于该阶。
:::

::: solution exr:edc-lean
```lean
import Mathlib.Dynamics.Ergodic.MeasurePreserving

open MeasureTheory

theorem preimage_ae_eq_of_inter {X : Type*} [MeasurableSpace X]
    {μ : Measure X} [IsFiniteMeasure μ] {T : X → X}
    (hT : MeasurePreserving T μ μ) {B : Set X} (hB : MeasurableSet B)
    (h : μ (B ∩ T ⁻¹' B) = μ B) : T ⁻¹' B =ᵐ[μ] B := by
  have hC : MeasurableSet (B ∩ T ⁻¹' B) := hB.inter (hT.measurable hB)
  have hTB : μ (T ⁻¹' B) = μ B := hT.measure_preimage hB.nullMeasurableSet
  have h1 : (B ∩ T ⁻¹' B : Set X) =ᵐ[μ] B :=
    ae_eq_of_subset_of_measure_ge Set.inter_subset_left h.ge
      hC.nullMeasurableSet (measure_ne_top μ B)
  have h2 : (B ∩ T ⁻¹' B : Set X) =ᵐ[μ] T ⁻¹' B :=
    ae_eq_of_subset_of_measure_ge Set.inter_subset_right (hTB.trans h.symm).le
      hC.nullMeasurableSet (measure_ne_top μ _)
  exact h2.symm.trans h1
```

集合$B \cap T^{-1}B$包含于$B$和$T^{-1}B$中，且三个集合的有限测度相同。因此在相差一个零测集的意义下，它们相等。代码已用 Lean 4.36.0 和 Mathlib 检查。
:::
