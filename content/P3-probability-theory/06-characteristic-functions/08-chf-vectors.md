---
title: 随机向量，Cramér-Wold 和 Bochner 定理
---

设$X$和$Y$是相互独立的公平符号，各自取$\pm 1$的概率为$\frac12$，考察数对$(X, XY)$。它的四个取值$(\pm 1, \pm 1)$各自的概率都是$\frac14$。$e^{i(sX + tXY)}$在这四个取值上的平均值为
$$ \frac14 \big( e^{i(s + t)} + e^{i(s - t)} + e^{i(-s - t)} + e^{i(-s + t)} \big) = \cos s \cos t , $$
两个公平符号的特征函数的乘积。本节说明，像这样的二元函数可以确定联合分布，而乘积意味着独立性。因此$X$和$XY$是相互独立的，尽管$XY$是由$X$计算得出的。

## 向量的特征函数

::: definition def:chf-vector (随机向量的特征函数)
设$X = (X_1, \ldots, X_d)$为一个随机向量。其特征函数是函数$\varphi_X : \mathbb{R}^d \to \mathbb{C}$，
$$ \varphi_X(t) = \mathbb{E}\big[e^{i \langle t, X \rangle}\big] , \qquad \langle t, X \rangle = t_1 X_1 + \cdots + t_d X_d . $$
:::

与$d = 1$的情形一样，$\varphi_X(0) = 1$、$\lvert \varphi_X \rvert \le 1$，且$\varphi_X$是一致连续的。有两个事实把它和$d = 1$的情形联系起来。第一，对实数$s$，$\varphi_X(st) = \varphi_{\langle t, X \rangle}(s)$：$\varphi_X$在过$t$的直线上的取值，构成投影$\langle t, X \rangle$的特征函数。第二，$\varphi_X(0, \ldots, 0, t_j, 0, \ldots, 0) = \varphi_{X_j}(t_j)$。

::: proposition prop:chf-vector-uniqueness (向量的唯一性)
1. 如果$\mathbb{R}^d$中的两个随机向量有相同的特征函数，那么它们有相同的分布。
2. 坐标$X_1, \ldots, X_d$相互独立当且仅当$\varphi_X(t) = \varphi_{X_1}(t_1) \cdots \varphi_{X_d}(t_d)$对所有$t \in \mathbb{R}^d$成立。
:::

::: proof
1. 设$X$和$Y$有相同的特征函数$\varphi$。对$j = 1, \ldots, d$，设$a_j < b_j$；设$k_j(s) = \int_{a_j}^{b_j} e^{-isu} \, du$如@thm:chf-inversion的证明中那样；并设
$$ I_T = \frac{1}{(2\pi)^d} \int_{[-T, T]^d} k_1(t_1) \cdots k_d(t_d) \, \varphi(t) \, dt . $$
把被积函数写成关于$X$的分布对$x$的积分，它被$\prod_j (b_j - a_j)$控制。和该证明中一样，富比尼定理（@thm:fub-fubini）给出$I_T = \mathbb{E}\big[ \prod_j \frac{1}{2\pi} J_{j,T}(X_j) \big]$，其中$J_{j,T}$是该证明中对应于区间$(a_j, b_j)$的函数$J_T$。每个因子的大小不超过$8/\pi$，并且趋于$h_j(x) = \frac12 \big( \operatorname{sgn}(x - a_j) - \operatorname{sgn}(x - b_j) \big)$。由有界收敛定理，$I_T \to \mathbb{E}\big[ \prod_j h_j(X_j) \big]$，对$Y$也一样。

如同@thm:chf-uniqueness中那样，满足$c$、且对某个$j$有$\mathbb{P}(X_j = c) > 0$或$\mathbb{P}(Y_j = c) > 0$的点组成的集合是可数的。它的补集含有一个可数稠密子集$D$：对每一对有理数$r < r'$，在$(r, r')$中从补集里选取一个点。如果所有$a_j$和$b_j$都属于$D$，那么几乎必然有$\prod_j h_j(X_j) = \mathbf{1}\{X \in B\}$，其中$B = (a_1, b_1] \times \cdots \times (a_d, b_d]$。因此对所有这样的盒子有$\mathbb{P}(X \in B) = \mathbb{P}(Y \in B)$。这些盒子构成一个 π-系，因为其中任意两个的交要么为空，要么仍是其中之一。这样的盒子有可数多个，且$\mathbb{R}^d$中每个开集都是它们的并，因为$D$稠密，所以它们生成 Borel 集。由@thm:pspace-law-unique，$X$和$Y$有相同的分布。

2. 设各坐标相互独立。变量$e^{it_j X_j}$是独立坐标的有界复值函数。像@prop:chf-sum的证明中那样，对$d$作归纳，可以证明它们乘积的均值等于各自均值的乘积。反之，设各坐标的分布为$\mu_1, \ldots, \mu_d$，且$Y$服从乘积分布$\mu_1 \otimes \cdots \otimes \mu_d$。由富比尼定理，$\varphi_Y(t) = \prod_j \varphi_{X_j}(t_j) = \varphi_X(t)$。由第 1 部分，$X$服从乘积分布；再由@prop:indep-product-law，它的各坐标相互独立。
:::

## 克拉美-沃尔德定理

@pit:wconv-marginals中的一对说明，即使每个坐标都依分布收敛，向量也未必收敛：当$X_n = Z$且$Y_n = (-1)^n Z$时，和$X_n + Y_n$在$2Z$和$0$之间跳动。这个和是$\langle t, (X_n, Y_n) \rangle$形式的投影，这里取$t = (1, 1)$。如果所有投影都收敛，那么向量也收敛。

::: theorem thm:chf-cramer-wold (克拉美-沃尔德定理)
设$X, X_1, X_2, \ldots$为$\mathbb{R}^d$中的随机向量。下列条件等价：

1. $X_n \Rightarrow X$;
2. 对每个$t \in \mathbb{R}^d$，$\langle t, X_n \rangle \Rightarrow \langle t, X \rangle$；
3. 对每个$t \in \mathbb{R}^d$，$\varphi_{X_n}(t) \to \varphi_X(t)$。
:::

从 2 到 1 的这一步称为 **Cramér-Wold 方法**。它把向量的依分布收敛归结为实随机变量的依分布收敛。

::: proof
从1到2：映射$x \mapsto \langle t, x \rangle$是连续的，因此这是连续映射定理（@thm:wconv-mapping）。

从 2 到 3：$\varphi_{X_n}(t) = \varphi_{\langle t, X_n \rangle}(1) \to \varphi_{\langle t, X \rangle}(1) = \varphi_X(t)$，由 @thm:chf-levy-continuity的第一部分得出。

从3到1。第一步：紧性。对每个$j$，有$\varphi_{X_{n,j}}(s) = \varphi_{X_n}(s e_j) \to \varphi_{X_j}(s)$，其中$e_j$是第$j$个单位向量。由@thm:chf-levy-continuity，得$X_{n,j} \Rightarrow X_j$。在$\mathbb{R}$上的弱收敛序列，其分布构成相对紧族，因此由@thm:wconv-prokhorov的第 2 部分，它们是紧的。给定$\varepsilon > 0$，选取$a$，使得对所有$n$和$j$都有$\mathbb{P}(\lvert X_{n,j} \rvert > a) \le \varepsilon / d$。于是$\mathbb{P}(X_n \notin [-a, a]^d) \le \varepsilon$，而立方体是紧的。

步骤2：极限。假设1不成立。则存在$f \in C_b(\mathbb{R}^d)$、$\delta > 0$以及一个子列，使得对一切$k$都有$\lvert \mathbb{E} f(X_{n_k}) - \mathbb{E} f(X) \rvert \ge \delta$。由步骤1和@thm:wconv-prokhorov的第 1 部分，再取一个子列，它依分布收敛于某个随机向量$W$。对这个子列应用从1到3的方向，得$\varphi_W = \lim \varphi_{X_{n_k}} = \varphi_X$。由@prop:chf-vector-uniqueness，$W$与$X$同分布，于是沿更细的子列有$\mathbb{E} f(X_{n_k}) \to \mathbb{E} f(X)$。这与$\delta$的选取矛盾。
:::

例如，设$(U_n, V_n)$为具有独立坐标$U_n$和$V_n$的数对，其满足$U_n \Rightarrow U$和$V_n \Rightarrow V$，且设$U$和$V$相互独立。由@prop:chf-vector-uniqueness的第2部分及@thm:chf-levy-continuity的第1部分可知，$\varphi_{(U_n, V_n)}(s, t) = \varphi_{U_n}(s) \varphi_{V_n}(t) \to \varphi_U(s) \varphi_V(t) = \varphi_{(U, V)}(s, t)$，因此$(U_n, V_n) \Rightarrow (U, V)$。对于独立坐标，每个坐标的收敛性已足够。

## 哪些函数是特征函数？

特征函数是连续的，且满足$\varphi(0) = 1$和$\lvert \varphi \rvert \le 1$。这些条件并不充分：由@exr:chf-not-cf，$e^{-t^4}$满足全部三个条件，却不是特征函数。Bochner 找到了确切的条件。

::: proposition prop:chf-bochner (Bochner 定理)
一个函数$g : \mathbb{R} \to \mathbb{C}$是某分布的特征函数当且仅当$g$连续，$g(0) = 1$且$g$是正定的：对所有$n$，所有实数$t_1, \ldots, t_n$和所有复数$z_1, \ldots, z_n$，
$$ \sum_{j=1}^{n} \sum_{k=1}^{n} g(t_j - t_k) \, z_j \overline{z_k} \ge 0 . $$
:::

我们称这个结果为**Bochner 定理**，此处只证明第一个方向。另一个方向需要更多傅里叶分析；Feller 的书第二卷中有证明 [@feller1971]。

::: proof
设 $g = \varphi_X$。由 @lem:chf-complex-exp得 $e^{i(t_j - t_k)X} z_j \overline{z_k} = \big(z_j e^{it_j X}\big) \overline{\big(z_k e^{it_k X}\big)}$。对 $j$ 和 $k$ 求和并取平均值，
$$ \sum_{j, k} \varphi_X(t_j - t_k) \, z_j \overline{z_k} = \mathbb{E}\Big[ \Big\lvert \sum_{j} z_j e^{it_j X} \Big\rvert^2 \Big] \ge 0 . $$
连续性和$g(0) = 1$是@prop:chf-basic的第 3 部分和第 1 部分。
:::

正定性不易手工验证。Pólya 给出了一个能涵盖许多偶函数的简单条件，它的主要一步是下面的命题。

::: proposition prop:chf-polya (三角形的混合物)
1. 三角形函数$(1 - \lvert t \rvert)_+ = \max(1 - \lvert t \rvert, 0)$是密度为$\frac{1 - \cos x}{\pi x^2}$的分布的特征函数。
2. 对于每一个$s > 0$，$(1 - \lvert t \rvert / s)_+$是一个特征函数。
3. 若$\nu$是$(0, \infty)$上的概率，则$g(t) = \int (1 - \lvert t \rvert / s)_+ \, d\nu(s)$是特征函数。
:::

::: proof
1. 设$U_1$和$U_2$相互独立，且在$[-\frac12, \frac12]$上均匀分布。它们的和具有三角密度$(1 - \lvert x \rvert)_+$，且由@prop:chf-table、@prop:chf-basic和@prop:chf-sum可知，其特征函数是
$$ \Big( \frac{\sin(t/2)}{t/2} \Big)^2 = \frac{2(1 - \cos t)}{t^2} . $$
它至多等于$\min(1, 4/t^2)$，所以可积。由@prop:chf-density，$(1 - \lvert x \rvert)_+ = \frac{1}{2\pi} \int e^{-itx} \frac{2(1 - \cos t)}{t^2} \, dt$。把$t$换成$-t$（被积函数是偶函数，换后不变），再交换$x$和$t$的名称：
$$ (1 - \lvert t \rvert)_+ = \int_{\mathbb{R}} e^{itx} \, \frac{1 - \cos x}{\pi x^2} \, dx . $$
在$t = 0$处这表明$\frac{1 - \cos x}{\pi x^2}$（它至少为$0$）的积分是$1$。所以它是密度，而上面的等式就是它的特征函数。
2. 如果$X$服从第 1 部分的分布，那么由@prop:chf-basic，$X/s$的特征函数是$(1 - \lvert t \rvert / s)_+$。
3. 设$S$服从分布$\nu$，且与$X$独立。$(X, S)$的分布是乘积分布（@prop:indep-product-law），因此由富比尼定理，得$\mathbb{E}\big[e^{itX/S}\big] = \int \varphi_X(t/s) \, d\nu(s) = g(t)$。
:::

::: example ex:chf-cauchy-mixture (柯西分布作为混合)
取$\nu$为伽马分布，其概率密度为$s e^{-s}$，定义在$(0, \infty)$上。对于$t \ne 0$，
$$ \int_{\lvert t \rvert}^{\infty} \Big(1 - \frac{\lvert t \rvert}{s}\Big) s e^{-s} \, ds = \int_{\lvert t \rvert}^{\infty} (s - \lvert t \rvert) e^{-s} \, ds = e^{-\lvert t \rvert} . $$
所以$e^{-\lvert t \rvert}$是由三角形混合而成的，标准柯西分布是$X/S$的分布，其中$X$如@prop:chf-polya所示，且$S$是伽马变量，二者相互独立。程序图在$t = 0.5$、$1$和$2$处用中点法检验这个混合。
:::

@fig:chf-polya画出了其中四个三角形和混合后的分布。

::: figure fig:chf-polya {fig=p3-chf-polya width=0.8}
三角形函数$(1 - \lvert t \rvert / s)_+$分别对应$s = 0.5$、$1$、$2$和$4$，以及它们的混合$e^{-\lvert t \rvert}$（粗线），权重为$s e^{-s}$。每个三角形都是特征函数，所以混合后的分布也是特征函数。
:::

每个满足$g(0) = 1$的偶连续函数$g$，若在$[0, \infty)$上凸且非增，且极限为$0$，都是这样的混合。这就是波利亚准则，即@exr:chf-polya-general的主题。例如，它表明$e^{-\lvert t \rvert^a}$是$0 < a \le 1$的特征函数。

::: check chk:chf-vectors
1. 设$X$是标准正态变量，$Y = X$。$\varphi_{(X, Y)}(s, t)$等于乘积$\varphi_X(s) \varphi_Y(t)$吗？
2. 利用@thm:chf-cramer-wold证明：对标准正态变量$Z$，$(Z, (-1)^n Z)$不依分布收敛。
3. 证明$\frac12 (1 - \lvert t \rvert)_+ + \frac12 (1 - \lvert t \rvert / 3)_+$是特征函数，并求它在$t = 2$处的值。为什么$\cos t$是正定的？
:::
