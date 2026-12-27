---
title: 答案与解法
---

## 自我检测

::: answer chk:mps-opening
1. $\frac17$ 的轨道是 $\frac17, \frac27, \frac47, \frac17, \dots$，周期为 $3$。$\frac{1}{12}$ 的轨道是 $\frac{1}{12}, \frac16, \frac13, \frac23, \frac13, \dots$，因此从第三个点开始，其周期为 $2$。
2. 经过恰好 $k$ 步。经过 $n < k$ 步，点的位置是 $(2^n a \bmod 2^k)/2^k$，且 $2^n a$ 不能被 $2^k$ 整除。
3. $T^{-1}J = [\frac18, \frac14) \cup [\frac58, \frac34)$的长度是$\frac14$，与$J$的长度相同。像集$TJ = [\frac12, 1)$的长度是$\frac12$。
:::

::: answer chk:mps-systems
1. 置换的情形。若$T$保持测度，则每个点$j$都有$\mu(T^{-1}\{j\}) = \frac1n$，所以它恰有一个原像。
2. 族$\{\emptyset\}$是一个π系，并生成$\{\emptyset, Y\}$。设$\mu(X) = 1$，$\nu(Y) = 2$。对每个映射$T$，条件在该族上成立，因为$\mu(\emptyset) = \nu(\emptyset)$，但$\mu(T^{-1}Y) \ne \nu(Y)$。
3. 访问$A$的所有点构成$\bigcup_{n \ge 0} T^{-n}A$。每个$T^{-n}A$的测度为$\mu(A) = 0$，因此并集是一个零测集。
:::

::: answer chk:mps-torus
1. 环面上的点是向量$x + k$的等价类，其中$k \in \mathbb{Z}^d$。当且仅当对每个整数向量$k$，$Ak$都是整数向量时，$A(x + k) = Ax + Ak$的等价类不依赖于$k$。$A$的各列就是这样的向量$Ak$。
2. 若对一切$x$，$Ax - x$都是整数向量，则该映射是恒等映射。这个关于$x$的函数是连续的，因此是常数，并等于它在$x = 0$处的值$0$。所以$A$是单位矩阵。同理，仅当$A = 0$时，该映射才是常数。
3. 猫映射保持$m$，因此积分是$\int \cos(2 \pi (3x + 5y)) \, dm = 0$。
:::

::: answer chk:mps-shifts
1. 这是$x_1 = 0$的概率，因此是$(pP)_0 = 0.9$。但$\mu_{p,P}[0] = 1$，而平移不保持该测度。
2. 单位矩阵：每一个概率向量都是平稳的。
3. 几乎必然有$x = 000\dots$，因此$h_*\mu$是在$0$处的点质量。倍增映射保持它，因为$T0 = 0$。这一点也可由$h \circ \sigma = T \circ h$推出。
:::

::: answer chk:mps-density
1. 对倍增映射，$\mathcal{L}1(y) = \frac12 + \frac12 = 1$。对$x \mapsto x^2$，唯一的前像是$\sqrt y$，所以$\mathcal{L}1(y) = \frac{1}{2 \sqrt y}$。
2. 在$\mathcal{L}((f \circ T) g)(y)$的求和中，每个$y$的前像$x$都满足$f(Tx) = f(y)$，而这个因子可以移到求和号外。
3. 它说的是，每个映射都保持零测度。一个解只有在它的积分是正数时才有用。如果积分还是有限的，就除以它，便得到一个系统。
:::

::: answer chk:mps-constructions
1. 设$\varphi : X' \to Y$和$\psi : Y' \to Z$是因子映射，并设$X'' = \{ x \in X' : \varphi(x) \in Y' \}$。则$\mu(X'') = \nu(Y') = 1$。若$x \in X''$，则$Tx \in X'$且$\varphi(Tx) = S\varphi(x) \in SY' \subseteq Y'$，所以$Tx \in X''$。在$X''$上，映射$\psi \circ \varphi$与两个系统的映射可交换，并把$\mu$映到$Z$的测度。
2. 它就是这个系统本身，至多相差零测集。设$T$是$X'$到$\mu(X') = 1$的双射。几乎每个历史的所有坐标都在$X'$中，于是$x_i = T^{-i}x_0$。因此$\varphi$在一个满测度集上是一一的，它的逆是$x \mapsto (x, T^{-1}x, T^{-2}x, \dots)$。
3. $p$的双侧伯努利移位。一个历史是$\Sigma_k$中点组成的序列$x^{(0)}, x^{(1)}, \dots$，满足$\sigma x^{(i+1)} = x^{(i)}$。每一步在左边添加一个符号。因此历史就是双侧序列，而$x^{(i)}$是从位置$-i$开始的那一段。在双侧测度下，$x^{(i)}$服从分布$\mu_p$，所以@thm:mps-natural-extension的第一部分表明这两个测度相同。
:::

::: answer chk:mps-koopman
1. $\mathcal{L}e_n(y) = \frac12 \left( e^{\pi i n y} + e^{\pi i n (y + 1)} \right) = \frac{1 + (-1)^n}{2} e^{\pi i n y}$。当$n$为偶数时，它是$e_{n/2}$；当$n$为奇数时，它是$0$。
2. $(fg)(Tx) = f(Tx) g(Tx)$。算子$-U_T$把常数$1$映到$-1$，但每个库普曼算子都保持常数$1$。所以它不是库普曼算子。
3. 双边移位可逆，所以$U_\sigma$是酉算子。单边移位作用在标准空间上，若$p_j$中有两个数为正，它便不可逆。那么由@prop:mps-koopman可知，$U_\sigma$不是酉算子。
:::

::: answer chk:mps-ergodic
1. 由单个循环构成的置换。置换的每个循环都是一个不变集。
2. 是的。设$f \in L^2(0, 1)$是不变的。它到$[-1, 1]$的偶延拓有傅里叶级数，所以$f(x) = \sum_{n \ge 0} a_n \cos(\pi n x)$在$L^2$中成立。对帐篷映射$T$，在两半上都有$\cos(\pi n T x) = \cos(2 \pi n x)$，因为$\cos(\pi n (2 - 2x)) = \cos(2 \pi n x)$。所以$f \circ T = \sum_n a_n \cos(2 \pi n x)$，且$a_{2n} = a_n$。和@prop:mps-doubling中一样，对$n \ge 1$有$a_n = 0$，所以$f$是常数。
3. 由从某处起为$0$的序列所组成的集合$A$是不变的。几乎每个序列都是$000\dots$或$111\dots$，两者各自的概率都是$\frac12$。所以$A$的测度是$\frac12$。
:::

::: answer chk:mps-computing
1. 分子依次是$1, 2, 4, 8, 16, 9, 18, 13, 3, 6, 12$，然后又出现$1$。周期是$11$。
2. 区间$I_1$和$I_3$映到$[0, \frac12)$，$I_2$和$I_4$映到$[\frac12, 1)$。所以第一行和第三行是$(\frac12, \frac12, 0, 0)$，第二行和第四行是$(0, 0, \frac12, \frac12)$。每一列的和都是$1$，所以$(\frac14, \frac14, \frac14, \frac14)$是平稳的。
3. 该程序以$a < q$在$64$位中计算$2a$。这个数必须小于$2^{64}$。
:::

## 解答

::: solution exr:mps-square
不是：$T^{-1}[0, \frac14] = [0, \frac12]$的测度是$\frac12$，但$m[0, \frac14] = \frac14$。点$0$和$1$是不动点。所以$T$保持点质量$\delta_0$和$\delta_1$，因为$\delta_0(T^{-1}A) = 1$当且仅当$T0 = 0 \in A$，对$1$也同理。
:::

::: solution exr:mps-tent
设$0 \le a < b \le 1$。在$[0, \frac12]$上，映射是$2x$；在$[\frac12, 1]$上，映射是$2 - 2x$。所以$T^{-1}[a, b)$是$[\frac a2, \frac b2)$和$(1 - \frac b2, 1 - \frac a2]$的并，这两个区间没有公共点。并集的测度是$2 \cdot \frac{b - a}{2} = b - a$。区间$[a, b)$和$\emptyset$构成一个π-系，它生成$[0, 1]$的博雷尔集，于是@prop:mps-pi-system适用。
:::

::: solution exr:mps-words
$\mu[00] = \frac56 \cdot \frac{9}{10} = \frac34$、$\mu[01] = \frac56 \cdot \frac1{10} = \frac1{12}$、$\mu[10] = \frac16 \cdot \frac12 = \frac1{12}$和$\mu[11] = \frac1{12}$。总和是$1$。我们有$\mu[00] + \mu[01] = \mu[0]$和$\mu[00] + \mu[10] = \mu(\sigma^{-1}[0]) = \mu[0]$，所以$\mu[01] = \mu[10]$。这对每个有两个状态的马尔可夫移位都成立。
:::

::: solution exr:mps-kernel
我们需要整数$3x + y$和$x + y$，且满足$x, y \in [0, 1)$。差$2x$是整数，所以$x = 0$或$x = \frac12$。由于$x + y$是整数，在这两种情形下分别有$y = 0$或$y = \frac12$。这两个点是$(0, 0)$和$(\frac12, \frac12)$，它们都映到$0$。数$2$是行列式$3 \cdot 1 - 1 \cdot 1$。
:::

::: solution exr:mps-increase
函数$g = \arctan f$有界，且由于$\arctan$是递增的，几乎处处有$g \circ T \ge g$。由@prop:mps-integral得$\int (g \circ T - g) \, d\mu = 0$。一个满足$\ge 0$且积分为$0$的函数几乎处处为$0$。所以对几乎每个$x$都有$\arctan f(Tx) = \arctan f(x)$，因此$\arctan$是一一的。
:::

::: solution exr:mps-factor-ergodic
设$\varphi : X' \to Y$是因子映射，且$S^{-1}A = A$在$Y$中。令$C = \varphi^{-1}(A) \subseteq X'$，则$\mu(C) = \nu(A)$。对$x \in X'$，有$Tx \in X'$，而$Tx \in C$成立当且仅当$S\varphi(x) = \varphi(Tx) \in A$，即$\varphi(x) \in A$，即$x \in C$。所以$C \mathbin{\triangle} T^{-1}C$包含在零测集$X \setminus X'$中。由@thm:mps-ergodic-forms的第2种形式，$\nu(A) = \mu(C)$是$0$或$1$。

遍历系统的扩张未必遍历。单点系统是遍历的，而且它是每个系统的因子。
:::

::: solution exr:mps-square-not-ergodic
设$X = \{0, 1\}$，每个点的测度都是$\frac12$，并设$T$交换这两个点。$T$的唯一不变集是$\emptyset$和$X$，所以$T$是遍历的。但$T^2$是恒等映射，而$\{0\}$在它之下不变，其测度为$\frac12$。
:::

::: solution exr:mps-boole
对$x \ne 0$，方程$x - \frac1x = y$说$x^2 - yx - 1 = 0$。判别式$y^2 + 4$为正，所以有两个实根$x, x'$，满足$x + x' = y$和$xx' = -1$。一个为正，一个为负，且$T$在$(-\infty, 0)$上和$(0, \infty)$上递增，其中$T'(x) = 1 + x^{-2} > 0$。所以这两个根是$C^1$函数$x(y)$和$x'(y)$，它们的导数分别是$\frac{1}{T'(x)}$和$\frac{1}{T'(x')}$。$x(y) + x'(y) = y$的导数是
$$ \frac{1}{T'(x)} + \frac{1}{T'(x')} = 1 . $$
这说的是$\mathcal{L}1 = 1$。由@prop:mps-transfer取$\rho = 1$，可知$T$保持$m$。
:::

::: solution exr:mps-translation
设$T$是平移，$k = (k_1, k_2) \in \mathbb{Z}^2$。则$e_k \circ T = e^{2 \pi i (k_1 \alpha_1 + k_2 \alpha_2)} e_k$。

假设$1, \alpha_1, \alpha_2$在$\mathbb{Q}$上线性无关。对$k \ne 0$，数$k_1 \alpha_1 + k_2 \alpha_2$不是整数，所以$e_k$的系数不是$1$。设$f = \sum_k c_k e_k \in L^2$满足$f \circ T = f$。由@lem:mps-fourier，这些波构成正交归一基，所以可以比较系数，得到对$k \ne 0$有$c_k = 0$。所以$f$是常数。对不变集的指示函数$f$，这说明$T$是遍历的。

假设它们线性相关。乘以公分母后，存在不全为$0$的整数$k_0, k_1, k_2$，满足$k_0 + k_1 \alpha_1 + k_2 \alpha_2 = 0$。若$k_1 = k_2 = 0$，则$k_0 = 0$也成立，因此$k \ne 0$。函数$e_k$不变且不是常数，而由@thm:mps-ergodic-forms的第4种形式，$T$不是遍历的。
:::

::: solution exr:mps-det-preimages
设$N(y)$是满足$Tx = y$的$x \in \mathbb{T}^d$的个数。映射$T$是群同态。它是满射，因为$A$将$\mathbb{R}^d$映满$\mathbb{R}^d$。所以$y$的原像集合是核的一个平移，且$N(y) = N$与$y$无关。

取环面在立方体$Q = [0, 1)^d$中的点。对$y \in Q$，$Tx = y$的解$x \in Q$是满足对某个$k \in \mathbb{Z}^d$有$Ax = y + k$的点。由于$A$是一一的，$N(y)$就是满足$y + k \in AQ$的$k$的个数。因此
$$ N = \int_Q N(y) \, dy = \sum_{k \in \mathbb{Z}^d} m \big( (AQ - k) \cap Q \big) = \sum_{k \in \mathbb{Z}^d} m \big( AQ \cap (Q + k) \big) = m(AQ) = \lvert \det A \rvert . $$
最后一步用的是@thm:cvar-change-of-variables，用于$Q$的内部。
:::

::: solution exr:mps-interval-exchange
设$J_1, J_2, J_3$是这些区间，并设$T$在每一段上都是平移。像$TJ_i$互不相交，并填满$[0, 1)$。对博雷尔集$E$，
$$ m(T^{-1}E) = \sum_i m(J_i \cap T^{-1}E) = \sum_i m(TJ_i \cap E) = m(E) , $$
因为平移把$J_i \cap T^{-1}E$映到$TJ_i \cap E$上。

把各部分按顺序$J_2, J_1, J_3$重新排列。前两部分交换位置，而$J_3$留在原处。所以$J_3$是不变的，测度为$c$，且$0 < c < 1$。无论长度如何，这个映射都不是遍历的。对顺序$J_1, J_3, J_2$也是如此。
:::

::: solution exr:mps-extension-ergodic
这个系统是它的自然扩张的因子。所以由@exr:mps-factor-ergodic，若扩张是遍历的，该系统也是遍历的。

反之，设该系统是遍历的，且满足$E \subseteq \widehat{X}$与$\widehat{T}^{-1}E = E$。集合$\{ x_n \in B \}$生成的σ-代数$\mathcal{F}_n$随$n$增大而增大，因为$x_n = T x_{n+1}$，且它们共同生成$\widehat{X}$的博雷尔集。设$j \ge 1$。由@lem:indep-approximation可知存在$n$和$B_j \in \mathcal{B}$，使得$E$与$\{ x_n \in B_j \} = \widehat{T}^n \varphi^{-1}(B_j)$相差一个测度小于$2^{-j}$的集合。应用$\widehat{T}^{-n}$，它保持$\widehat{\mu}$和$E$不变。所以
$$ \widehat{\mu} \big( E \mathbin{\triangle} \varphi^{-1}(B_j) \big) < 2^{-j} . $$
由@prop:mct-borel-cantelli可知，几乎每个点只属于这些差集中的有限多个。因此对$B = \bigcap_i \bigcup_{j \ge i} B_j$，集合$E$与$\varphi^{-1}(B)$相差一个零测集。由$\varphi \circ \widehat{T} = T \circ \varphi$得
$$ \mu(B \mathbin{\triangle} T^{-1}B) = \widehat{\mu} \big( \varphi^{-1}(B) \mathbin{\triangle} \widehat{T}^{-1} \varphi^{-1}(B) \big) = \widehat{\mu}(E \mathbin{\triangle} \widehat{T}^{-1}E) = 0 . $$
由@thm:mps-ergodic-forms的第2种形式可知，$\widehat{\mu}(E) = \mu(B)$是$0$或$1$。
:::

::: solution exr:mps-baker
设$T$为二倍映射。

一个保持$m$的双射。它的逆映射为$(u, v) \mapsto \left( \frac{u + \lfloor 2v \rfloor}{2}, 2v \bmod 1 \right)$。事实上，设$(u, v) = B(x, y)$和$e = \lfloor 2x \rfloor \in \{0, 1\}$。则$2v = y + e$，所以$\lfloor 2v \rfloor = e$和$2v \bmod 1 = y$；由$u = 2x - e$得$x = \frac{u + e}{2}$。另一个复合映射同样计算。在两半$x < \frac12$和$x \ge \frac12$上，映射$B$都是仿射的，行列式为$2 \cdot \frac12 = 1$。因此对每个博雷尔集$E$都有$m(BE) = m(E)$，取$E = B^{-1}C$便得$m(B^{-1}C) = m(C)$。

一个因子映射。$Bw$的第一个坐标是$w$的第一个坐标经过$T$得到的。取$w = B^{-n-1}z$时，这给出$T \Phi(z)_{n+1} = \Phi(z)_n$。所以$\Phi(z)$是一个历史，且$\Phi(Bz) = \widehat{T}\Phi(z)$。映射$\Phi$是可测的。正方形上服从分布$m$的点的第一个坐标，服从$[0, 1)$上的分布$m$，且$B^{-n}$保持$m$。所以$\Phi_* m$给集合$\{ x_n \in C \}$配上测度$m(C)$，由@thm:mps-natural-extension的第1部分，它是$\widehat{\mu}$。

一一对应。设$z = (x, y)$，并设$\varepsilon_1, \varepsilon_2, \dots$是$y$的二进制数字，其中$\varepsilon_1 = \lfloor 2y \rfloor$，依此类推。$B^{-1}$的公式删去第二个坐标的第一位数字，把它放到第一个坐标前面。所以坐标$x_n = \Phi(z)_n$满足$x_0 = x$和$x_n = \frac{x_{n-1} + \varepsilon_n}{2}$，并且$\varepsilon_n = \lfloor 2 x_n \rfloor$。因此$\Phi(z)$决定了$x$和$y$的全部数字。

像。数$y \in [0, 1)$的数字$\lfloor 2y \rfloor, \dots$不会从某一位起全是$1$，而其他任何数字序列都恰好属于一个$y$。所以$\Phi$的像是这样一个博雷尔集：其中的历史，其数字$\lfloor 2 x_n \rfloor$不会从某一位起全是$1$。它的测度为$\widehat{\mu}(\Phi[0,1)^2) = m([0, 1)^2) = 1$。其逆映射把历史映到$(x_0, y)$，满足$y = \sum_{n \ge 1} \lfloor 2 x_n \rfloor 2^{-n}$，且是可测的。
:::

::: solution exr:mps-piecewise-linear
设$P_{ij} = \frac{m(I_i \cap T^{-1}I_j)}{m(I_i)}$。若在有限多个点之外$I_j \subseteq T(I_i)$，则$P_{ij} = \frac{\lvert I_j \rvert}{\lvert s_i \rvert \, \lvert I_i \rvert}$，否则$P_{ij} = 0$。矩阵$P$是随机矩阵。

它有平稳分布。设$q$为任意概率向量，且$q_N = \frac1N \sum_{n=0}^{N-1} q P^n$。则$q_N P - q_N = \frac1N (q P^N - q)$的每一项的绝对值至多为$\frac1N$。概率向量构成紧集，所以$(q_N)$存在子列趋于一个概率向量$p$，且$pP = p$。

设 $\rho = \frac{p_j}{\lvert I_j \rvert}$ 在 $I_j$ 上。这是一个密度。一个点 $y \in I_j$，位于有限集合之外，在每个 $I_i$ 中有且仅有一个原像，而在其他 $I_j \subseteq T(I_i)$ 中没有原像。所以
$$ \mathcal{L}\rho(y) = \sum_{i \, : \, I_j \subseteq T(I_i)} \frac{p_i}{\lvert I_i \rvert \, \lvert s_i \rvert} = \sum_i \frac{p_i P_{ij}}{\lvert I_j \rvert} = \frac{p_j}{\lvert I_j \rvert} = \rho(y) , $$
并且由@prop:mps-transfer，$T$保持$\rho \, dm$。对黄金映射，这正是@ex:mps-golden中的计算。
:::

::: solution exr:mps-boole-ergodic
分布$\omega_z$。设$H$为满足$y > 0$的$z = x + iy$构成的集合。$\omega_z$的密度为$P_z(t) = - \frac1\pi \operatorname{Im} \frac{1}{z - t}$，它在$\mathbb{R}$上的积分为$1$。当$z \in H$时，数$Tz = z - \frac1z$的虚部为$y + \frac{y}{\lvert z \rvert^2} > 0$，所以$T$把$H$映到$H$中。

$T$在$\omega_z$下的分布是$\omega_{Tz}$。固定$s \in \mathbb{R}$，设$t_1, t_2$是$t - \frac1t = s$的两个实根，因此$t_1 t_2 = -1$。对$w \in H$，
$$ \frac{1}{Tw - s} = \frac{w}{w^2 - sw - 1} = \frac{w}{(w - t_1)(w - t_2)} = \frac{r_1}{w - t_1} + \frac{r_2}{w - t_2} , \qquad r_1 = \frac{t_1}{t_1 - t_2} = \frac{t_1}{t_1 + t_1^{-1}} = \frac{1}{1 + t_1^{-2}} . $$
所以$r_1 = \frac{1}{T'(t_1)}$，同理$r_2 = \frac{1}{T'(t_2)}$。取$w = z$处虚部的$- \frac1\pi$倍，得到$P_{Tz}(s) = \sum_{Tt = s} \frac{P_z(t)}{T'(t)}$。由@prop:mps-transfer，右边是$T_*\omega_z$的密度。

函数$u$。设$T^{-1}A = A$，且设对$z \in H$有$u(z) = \omega_z(A)$。则$u(Tz) = \omega_z(T^{-1}A) = u(z)$。我们证明$u$是常数。

设 $z_n = T^n z = x_n + i y_n$。则
$$ x_{n+1} = x_n \Big( 1 - \frac{1}{\lvert z_n \rvert^2} \Big) , \qquad y_{n+1} = y_n \Big( 1 + \frac{1}{\lvert z_n \rvert^2} \Big) . $$
数列$y_n$递增。假设它有界。那么$\sum_n \frac{y_n}{\lvert z_n \rvert^2}$有限，所以$\lvert z_n \rvert \to \infty$和$\lvert x_n \rvert \to \infty$。但只要$\lvert z_n \rvert \ge 1$就有$\lvert x_{n+1} \rvert \le \lvert x_n \rvert$，矛盾。所以$y_n \to \infty$，于是$\lvert x_n \rvert$在$n$充分大时递减，因而有界。故
$$ y_{n+1}^2 - y_n^2 = \frac{2 y_n^2}{\lvert z_n \rvert^2} + \frac{y_n^2}{\lvert z_n \rvert^4} \to 2 , \qquad \text{so} \qquad \frac{y_n^2}{2n} \to 1 . $$

设$z'_n = x'_n + i y'_n$是另一个点$z' \in H$的轨道。作代换$t = x'_n + y'_n s$，它把$\omega_{z'_n}$变为$\omega_i$，把$\omega_{z_n}$变为$\omega_{\zeta_n}$，其中$\zeta_n = \frac{x_n - x'_n}{y'_n} + i \frac{y_n}{y'_n}$。由这两个极限，$\zeta_n \to i$。所以对每个$s$，密度$P_{\zeta_n}(s)$趋于$P_i(s)$；且当$n$充分大时，它们至多为$\frac{C}{1 + s^2}$，其中$C$是常数。由@thm:mct-dominated，
$$ \lvert u(z) - u(z') \rvert = \lvert u(z_n) - u(z'_n) \rvert \le \lVert P_{z_n} - P_{z'_n} \rVert_1 = \lVert P_{\zeta_n} - P_i \rVert_1 \to 0 . $$
所以$u$是常数$c$。

回到$A$。设$R > 0$和$f = 1_{A \cap [-R, R]}$。对于$y > 0$，令$f_y(x) = \int f(t) P_{x + iy}(t) \, dt = \int f(x + ys) P_i(s) \, ds$。则
$$ \lVert f_y - f \rVert_1 \le \int \lVert f(\cdot + ys) - f \rVert_1 \, P_i(s) \, ds . $$
由@prop:lsp-translation，当$y \to 0$时，积分中的范数趋于$0$，并且至多为$2 \lVert f \rVert_1$。因此由控制收敛定理，在$L^1$中$f_y \to f$。对$\lvert x \rvert \le \frac R2$，
$$ \lvert f_y(x) - u(x + iy) \rvert \le \omega_{x + iy} \{ \lvert t \rvert > R \} \le \omega_i \{ \lvert s \rvert > \tfrac{R}{2y} \} \to 0 \qquad (y \to 0) . $$
但$u(x + iy) = c$。所以对每个$R$，在$[-\frac R2, \frac R2]$上几乎处处有$1_A = c$。因此：（$c = 0$且$m(A) = 0$），或者（$c = 1$且$m(\mathbb{R} \setminus A) = 0$）。
:::

::: solution exr:mps-ulam-converges
设$I_i = (t_{i-1}, t_i)$和$g = \frac{1}{\lvert T' \rvert}$，则$g \le \frac1\lambda < \frac12$。在每个$\overline{I_i}$上，函数$g$是$C^1$的。设$K$是$\lvert g' \rvert$在所有小区间上的最大值。设函数$f$在$(0, 1)$上定义，且除有限多个点外都有定义。令$V(f)$为和$\sum_k \lvert f(u_k) - f(u_{k-1}) \rvert$的上确界，上确界取遍$f$有定义的点构成的所有有限序列$u_0 < u_1 < \dots$。令$V_i(f)$为$I_i$上的同一数。

*第一步：有一个$\beta$，具有$V(\mathcal{L}f) \le \alpha V(f) + \beta \lVert f \rVert_1$，适用于$\alpha = \frac2\lambda < 1$，每个$f$具有$V(f) < \infty$。* 我们有$\mathcal{L}f = \sum_i h_i$，其中$h_i$是函数$fg$，由$I_i$映射到区间$T(I_i)$，并在$T$处定义，且在$T(I_i)$之外定义为$0$。映射$T$在$I_i$上是单调的，所以
$$ V(h_i) \le V_i(fg) + \frac1\lambda \big( \lvert f(t_{i-1}+) \rvert + \lvert f(t_i-) \rvert \big) , $$
其中后两项是$T(I_i)$两端处的跳跃。单侧极限存在，因为$f$有有界变差。由$f(u)g(u) - f(v)g(v) = g(u)(f(u) - f(v)) + f(v)(g(u) - g(v))$得
$$ V_i(fg) \le \frac1\lambda V_i(f) + K \int_{I_i} \lvert f \rvert \, dm , $$
因为划分越来越细时，和$\sum_k \lvert f(u_{k-1}) \rvert (u_k - u_{k-1})$趋于积分。对每个$w \in I_i$，有$\lvert f(t_{i-1}+) \rvert + \lvert f(t_i-) \rvert \le V_i(f) + 2 \lvert f(w) \rvert$。对$w$取平均，得
$$ \lvert f(t_{i-1}+) \rvert + \lvert f(t_i-) \rvert \le V_i(f) + \frac{2}{\lvert I_i \rvert} \int_{I_i} \lvert f \rvert \, dm . $$
对$i$求和。取$\beta = K + \frac{2}{\lambda \min_i \lvert I_i \rvert}$时，结论成立。

第2步。在每个小区间上取平均。设$E_n f$是这样一个函数：在每个小区间上，它等于$f$在该小区间上的平均值。则$\lVert E_n f \rVert_1 \le \lVert f \rVert_1$。在一个小区间上，$\lvert f - E_n f \rvert$不超过$f$在这个小区间上的变差，所以
$$ \lVert E_n f - f \rVert_1 \le \frac1n V(f) . $$
还有$V(E_n f) \le V(f)$。设$a_1, \dots, a_n$是这些平均值。在和$\sum_j \lvert a_j - a_{j-1} \rvert$中，我们只需保留这样的$j_1 < j_2 < \dots$：序列在那里由增变减或由减变增；还要保留两端。在局部最大处，在小区间中取一点$u$，使$f(u) \ge a_j$；在局部最小处，取一点使$f(u) \le a_j$。则$E_n f$的和不超过$\lvert f(u_{j_k}) - f(u_{j_{k-1}}) \rvert$之和，而它不超过$V(f)$。

第3步。密度$\rho_n$。奥拉姆方法的一步，是对在小区间上为常数的函数作$f \mapsto E_n \mathcal{L} f$。它由随机矩阵@eq:mps-ulam给出。由@exr:mps-piecewise-linear的解答中的平均，这个矩阵有平稳分布。所以$\rho_n$存在。它有有限变差，且由前两步，
$$ V(\rho_n) = V(E_n \mathcal{L} \rho_n) \le V(\mathcal{L}\rho_n) \le \alpha V(\rho_n) + \beta , \qquad \text{so} \qquad V(\rho_n) \le M = \frac{\beta}{1 - \alpha} . $$
那么也有 $V(\mathcal{L}\rho_n) \le \alpha M + \beta = M$。由于 $\int \rho_n \, dm = 1$，我们得到 $0 \le \rho_n \le 1 + M$。

第4步。极限。取小区间为半开区间，最后一个为闭区间。则$\rho_n$在$[0, 1]$的每个点都有值，且变差不变。由 Helly 选择定理（@exr:bv-helly），$(\rho_n)$的每个子列都有子列，逐点收敛到一个函数$h$。由@thm:mct-dominated，它在$L^1$中收敛，所以$h \ge 0$且$\int h \, dm = 1$。沿着这个子列，利用由@prop:mps-transfer得到的$\lVert \mathcal{L} f \rVert_1 \le \lVert f \rVert_1$，
$$ \lVert \mathcal{L}h - h \rVert_1 \le \lVert \mathcal{L}(h - \rho_n) \rVert_1 + \lVert \mathcal{L}\rho_n - E_n \mathcal{L}\rho_n \rVert_1 + \lVert \rho_n - h \rVert_1 \le 2 \lVert h - \rho_n \rVert_1 + \frac Mn \to 0 . $$
所以$h$是一个不变密度；因为这样的密度只有一个，所以$h = \rho$几乎处处成立。每个$(\rho_n)$的子列都有一个进一步子列在$L^1$中收敛到$\rho$。因此整个序列收敛到$\rho$。
:::

::: solution exr:mps-beta
`systems`包中的函数`Ulam`和`Share`给出了这个表格。轨道从$0.1234$开始，用浮点数计算。乘$\beta$在这里会产生舍入误差，轨道不会终止于$0$。

| $\beta$ | 近$0$处的密度 | 近$1$处的密度 | $[0, \frac12)$的测度 | $[0, \frac12)$中轨道的份额 |
| --- | --- | --- | --- | --- |
| $1.5$ | 1.5510 | 0.5170 | 0.6657 | 0.6659 |
| $1.8$ | 1.2317 | 0.5474 | 0.5979 | 0.5982 |
| $\pi$ | 1.3231 | 0.9019 | 0.5482 | 0.5486 |

密度从 $0$ 到 $1$ 逐步下降。帕里公式解释了这些步骤：$\rho(x)$ 与 $\beta^{-n}$ 在 $n \ge 0$ 上以 $x < T^n 1$ 为权重的和成正比，其中包含 $T^0 1 = 1$、$T1 = \beta - \lfloor \beta \rfloor$ 以及后续项 [@parry1960]。因此，它在 $1$ 的轨道点上发生跳跃。该公式与使用 $1024$ 个单元格的乌拉姆方法之间的 $L^1$ 距离，对三个数而言均小于 $0.002$。此处计算了一个轨道的密度变化，但没有证明。
:::

::: solution exr:mps-lean
```lean
import Mathlib.Dynamics.Ergodic.MeasurePreserving

open MeasureTheory

theorem measure_iterate_preimage {X : Type*} [MeasurableSpace X]
    {μ : Measure X} {T : X → X} (hT : MeasurePreserving T μ μ)
    {A : Set X} (hA : MeasurableSet A) (n : ℕ) :
    μ (T^[n] ⁻¹' A) = μ A := by
  induction n with
  | zero => rfl
  | succ n ih =>
    rw [Function.iterate_succ, Set.preimage_comp,
      hT.measure_preimage (hT.measurable.iterate n hA).nullMeasurableSet, ih]
```

证明采用数学归纳法。集合$T^{-(n+1)}A$是映射$T$下可测集$T^{-n}A$的原像，且$T$保持其测度。测度$\mu$不必为有限值。该代码已使用 Lean 4.36.0 和 Mathlib 验证。
:::
