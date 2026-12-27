---
title: 答案与解法
---

## 自我检测

::: answer chk:pewe-opening
1. 在赤道上。水平轴的$n_3 = 0$，所以高度$n_3^2$由@eq:pewe-first-height得为$0$。
2. 它是$n_3^2$的均值。$\mathbf{n}$的三个坐标分布相同，且$n_1^2 + n_2^2 + n_3^2 = 1$。所以均值是$\frac13$。
3. 由@eq:pewe-two-turns可知，概率为$\int_0^{\pi/2} \frac12\sin\frac\theta2 \, d\theta = 1 - \frac{\sqrt2}2 \approx 0.2929$。对于哈尔测度而言，它是$\frac1\pi(\frac\pi2 - 1) = \frac12 - \frac1\pi \approx 0.1817$。
:::

::: answer chk:pewe-orthogonality
1. 由舒尔引理，每个不可约表示的维数为$1$。因此它是一个同态$G \to U(1)$，定理说明不同的同态$G \to U(1)$在$L^2(G)$中标准正交。
2. 常数$1$是平凡表示的系数，而$\varphi$与之正交。
3. $3$写成整数平方和的方式只有$1 + 1 + 1$。所以$U$有三个不可约分量，且任意两个互不同构。
:::

::: answer chk:pewe-convolution
1. 它是取值$\int_G h \, dg$的常值函数。
2. 每个点的测度为$\frac1N$，所以$(T_kh)(g) = \frac1N \cdot N \cdot h(g) = h(g)$。因此$T_k$是恒等映射。空间$L^2(G)$的维数$N$是有限的，而在有限维空间里每个线性映射都是紧的。
3. 我们有 $(\chi_V * h)(g) = \int \chi_V(gy^{-1})\,h(y) \, dy$ 和 $(h * \chi_V)(g) = \int h(y)\,\chi_V(y^{-1}g) \, dy$。元素 $gy^{-1}$ 和 $y^{-1}g$ 是共轭的，因为 $y(y^{-1}g)y^{-1} = gy^{-1}$。所以 $\chi_V$ 在两者处的值相同。
:::

::: answer chk:pewe-theorem
1. 由公式$f_j = \lambda_j^{-1}\,k * f_j$可见$f_j$是连续的；又因为$E_j$的维数有限。算子$T_k$的核维数可以是无限的。
2. 若$\widehat G$有限，则$\mathcal{R}(G)$是有限多个空间$\mathcal{M}(V)$的和，因此具有有限维数。但它根据定理第3部分分离了$G$的点。包含常数函数且能分离$n$点的函数代数，在这些点上可取任意值。因此，其维数至少为$n$，对每个$n$而言。
3. $f$与$\mathcal{R}(G)$正交，而它在$L^2(G)$中稠密。所以$\lVert f \rVert = 0$。由于$f$连续，且非空开集具有正测度，$f = 0$.
:::

::: answer chk:pewe-faithful
1. $m$为奇数的情形。元素$-I$以$(-1)^m$作用，所以当$m$为偶数时，核不是$\{I\}$。当$m$为奇数时，取对角元为$e^{\pm it}$的对角矩阵，它的特征值为$e^{ijt}$，其中$j = m, m - 2, \dots, -m$。如果这些特征值全为$1$，那么$e^{it} = 1$，因为出现了$j = 1$。$SU(2)$中的每个元素都共轭于某个对角矩阵，所以核是$\{I\}$。
2. 让$(z, w)$通过以$z$和$w$为对角元的对角矩阵作用在$\mathbb{C}^2$上。维数为$1$的表示是一个特征$z^aw^b$。对于$(a, b) \ne (0, 0)$，它的核包含所有$(e^{ibt}, e^{-iat})$；对于$(0, 0)$，它就是整个群。所以最小维数是$2$。
3. 由舒尔引理，中心的每个元素都以一个绝对值为$1$的标量作用。因此中心同构于$U(1)$的一个闭子群。它要么是$U(1)$，要么是有限循环群。
:::

::: answer chk:pewe-plancherel
1. $f$是类函数，所以$\hat f(V)$是迹为$\langle \chi_V, \chi_U \rangle$的标量。因此$\hat f(U) = \frac1{d_U}I$，且当$V \ne U$时$\hat f(V) = 0$。
2. 不可约表示为 $e^{imt}$，而 $\hat f(V)$是数 $c_m$。因此它说明了 $\frac1{2\pi}\int_0^{2\pi} |f|^2 \, dt = \sum_m |c_m|^2$，即帕塞瓦尔公式。
3. $f$是常数。函数$\varphi$的共轭就是所有非平凡不可约表示的系数。所以$f$与这些系数都正交，其级数中只剩下平凡表示对应的项。于是$f = \int_G f \, dg$在$L^2(G)$中成立，并且由连续性，处处成立。
:::

::: answer chk:pewe-unitary
1. 由@ex:pewe-regular取$d_V = 1$即可。这个子空间由常数函数组成。
2. 在极坐标中，$f(r, \varphi - t) = e^{imt}f(r, \varphi)$。所以这些函数就是$f = h(r)\,e^{-im\varphi}$形式的函数，其中$\int_0^\infty |h(r)|^2 \, r \, dr < \infty$。
3. 在@eq:pewe-integrated式中对$G$积分时，需要$\mu_G$的总质量有限；在把$k$近似为函数的代表时，也需要这一点。
:::

::: answer chk:pewe-frobenius
1. 这个数是 $\dim V_m^T$。群 $T$作用于 $V_m$，其权重为 $m, m - 2, \dots, -m$，且每个权重出现一次。权重 $0$恰好出现在偶数的 $m$上。因此，每个 $V_m$在偶数的 $m$上恰好出现一次，其余情况均不出现。这是正确的，因为 $SU(2)/T = S^2$。
2. 所有向量都被$H$不动，所以$V$出现$d_V$次。由@ex:pewe-regular可知，这就是左平移的情形。
3. 固定向量空间的维数等于$\chi_{2l}$在$D$上的平均值（见@cor:pewe-characters）。半周旋转的特征为$\chi_{2l}(180^\circ) = (-1)^l$。所以这个数是$\frac14(2l + 1 + 3(-1)^l)$。当$l = 0, 1, 2, 3, 4$时，依次得到$1, 0, 2, 1, 3$。
:::

::: answer chk:pewe-random-walk
1. 由$\chi_{2l}(180^\circ) = (-1)^l$得$r_l = \frac{(-1)^l}{2l + 1}$。它们的绝对值与转角为$90^\circ$时相同。所以这条随机游走过同样多的步后，概率$B_n$和衰减的界都相同。
2. 七。我们有$\frac12\sqrt{B_6} \approx 0.00206$和$\frac12\sqrt{B_7} \approx 0.00069$。
3. $0$或$1$。$g$在$N$上的平均是到$V^N$的正交投影。这个空间在$G$下不变，因为$N$是正规的。所以它是$\{0\}$或$V$。
:::

## 练习题

::: solution exr:pewe-circle
由@ex:pewe-circle-coefficients可知，不可约表示是$e^{imt}$与$m \in \mathbb{Z}$的直积，且$\mathcal{M}(V) = \mathbb{C}e^{imt}$成立。$U(1)$上的连续函数就是周期为$2\pi$的连续函数，并且$\int_G f \, dg = \frac1{2\pi}\int_0^{2\pi} f \, dt$。

*彼得与韦伊*。第一部分：每个周期为$2\pi$的连续函数都是三角多项式的一致收敛极限。第二部分：这些三角多项式在$L^2$中稠密。第三部分：若$0 < t < 2\pi$，则对某个$m$有$e^{imt} \ne 1$，而$m = 1$就是一个例子。

*傅里叶级数。* 函数$e^{imt}$构成完备的正交归一系。取$c_m = \frac1{2\pi}\int_0^{2\pi} f(t)\,e^{-imt} \, dt$，则在$L^2$中有$f = \sum_m c_me^{imt}$，且有$\lVert f \rVert^2 = \sum_m |c_m|^2$。卷积$f * h$的系数等于$f$的系数与$h$的系数的乘积。

*类函数。* 这个群是阿贝尔群，所以每个函数都是类函数。推论说的和定理一样。
:::

::: solution exr:pewe-su2-entries
我们需要$\overline{\varphi}\,\psi$对矩阵中两个元素$\varphi$、$\psi$的平均值。当两个元素不同时，它们的乘积（至多差一个符号）等于$\cos^2\eta$、$\sin^2\eta$或$\cos\eta\sin\eta$乘以函数$e^{\pm 2i\xi}$、$e^{\pm 2i\zeta}$、$e^{\pm i\xi \pm i\zeta}$之一。例如，对元素$a$和$\bar a$，有$\bar a \cdot \bar a = \cos^2\eta \, e^{-2i\xi}$；并且$\bar a b = \cos\eta\sin\eta \, e^{i(\zeta - \xi)}$。在$\xi$上或在$\zeta$上的积分是$0$。这与@eq:pewe-orthogonality一致，因为当两个元素不同时，$\langle v', v \rangle\langle w, w' \rangle = 0$。

元素相等时，平均值为
$$ \int_0^{\pi/2} \cos^2\eta\,\sin 2\eta \, d\eta = \int_0^{\pi/2} 2\cos^3\eta\,\sin\eta \, d\eta = \tfrac12 , \qquad \int_0^{\pi/2} \sin^2\eta\,\sin 2\eta \, d\eta = \tfrac12 . $$
由$d_V = 2$可知，这是$1/d_V$。
:::

::: solution exr:pewe-tensor
张量$v \otimes w$张成$V \otimes W$。所以系数$\langle v \otimes w, g(v' \otimes w') \rangle = \langle v, gv' \rangle\langle w, gw' \rangle$张成$\mathcal{M}(V \otimes W)$。它们是$V$的系数与$W$的系数的乘积$\varphi\psi$。函数$\varphi \in \mathcal{M}(V)$和$\psi \in \mathcal{M}(W)$是这类系数的和，所以每个乘积$\varphi\psi$都在这个张成空间中。

当$V = W = \mathbb{C}^2$时，该空间是元素$a$、$b$、$-\bar b$、$\bar a$中两个元素乘积的张成空间。这些乘积（至多差一个符号）就是下面十个函数
$$ a^2, \; b^2, \; \bar a^2, \; \bar b^2, \; ab, \; a\bar b, \; \bar ab, \; \bar a\bar b, \; a\bar a, \; b\bar b . $$
由@eq:pewe-chi可知，$V_1 \otimes V_1$的特征是$(2\cos\frac\theta2)^2 = 2 + 2\cos\theta = \chi_2 + \chi_0$。所以$V_1 \otimes V_1 \cong V_2 \oplus V_0$，而$\mathcal{M}(V_1 \otimes V_1)$的维数为$9 + 1 = 10$。因此这十个函数构成一组基。常数$1 = a\bar a + b\bar b$在这个张成空间中，这也是必然的。
:::

::: solution exr:pewe-character-convolution
把$\varphi = \chi_{V'}$代入@eq:pewe-character-convolution得$\chi_V * \chi_V = \frac1{d_V}\chi_V$；当$V \ne V'$属于$\widehat G$时，$\chi_V * \chi_{V'} = 0$。

设$f = \sum_V a_V\chi_V$是有限和。则$f * f = \sum_V \frac{a_V^2}{d_V}\chi_V$。由于各特征相互独立，$f * f = f$意味着对每个$V$都有$a_V^2 = d_Va_V$。所以$a_V$是$0$或$d_V$。所有解是有限集$F \subseteq \widehat G$上的和$\sum_{V \in F} d_V\chi_V$。
:::

::: solution exr:pewe-abelian
设$x, y \in G$，且$c = xyx^{-1}y^{-1}$。在维数为$1$的空间上，元素$x$和$y$都按数作用，所以$c$按$1$作用。于是$c$在每个不可约表示上都按恒等变换作用。由@thm:pewe-peter-weyl的第3部分得$c = e$，所以$xy = yx$。
:::

::: solution exr:pewe-finite
每个点的测度是$\frac1N$，$L^2(G)$是$G$上全体函数构成的空间。它的维数是$N$。由@thm:pewe-plancherel可知，它有一组基，对每个$V \in \widehat G$有$d_V^2$个元素。所以$\sum_V d_V^2 = N$。

类函数就是在每个共轭类上都取常值的函数。所以类函数空间的维数是$c$。由@cor:pewe-class-functions可知，特征$\chi_V$（其中$V \in \widehat G$）构成它的一组基。因此$\widehat G$有$c$个元素。

三个事物的置换群有$N = 6$个元素，分成三类：恒等、三个对换，以及两个长为$3$的循环。把$6$写成三个正整数平方和的唯一方式是$1 + 1 + 4$。所以维数分别是$1$、$1$和$2$。
:::

::: solution exr:pewe-cp2
群$SU(3)$按$(gp)(z) = p(g^{-1}z)$作用在多项式上。记$D = \sum_i \frac{\partial^2}{\partial z_i\partial\bar z_i}$。它是$\mathbb{R}^6 = \mathbb{C}^3$上的拉普拉斯算子的四分之一，所以与酉变换可交换。因此$\mathcal{H}_k$是不变的。

1\. 对$p = \sum c_{\alpha\beta}z^\alpha\bar z^\beta$和$q = \sum d_{\alpha\beta}z^\alpha\bar z^\beta$，令$[p, q] = \sum \alpha!\,\beta!\;\overline{c_{\alpha\beta}}\,d_{\alpha\beta}$。这是多项式上的一个内积。关于这个内积，乘以$z_i$与$\frac{\partial}{\partial z_i}$互为伴随，因为$(\alpha_i + 1)\,\alpha! = (\alpha + \varepsilon_i)!$，其中$\varepsilon_i$是在第$i$个位置上为$1$的重指标。对$\bar z_i$同样成立。所以从$\mathcal{P}_{k-1}$到$\mathcal{P}_k$乘以$|z|^2 = \sum_i z_i\bar z_i$与$D \colon \mathcal{P}_k \to \mathcal{P}_{k-1}$互为伴随。因此$D$的核$\mathcal{H}_k$是$|z|^2\mathcal{P}_{k-1}$在$\mathcal{P}_k$中的正交补。

三个变量的$k$次单项式有$\binom{k+2}2$个，所以$\dim\mathcal{P}_k = \binom{k+2}2^2$。乘以$|z|^2$是单射，所以
$$ \dim\mathcal{H}_k = \tbinom{k+2}2^2 - \tbinom{k+1}2^2 = \tfrac{(k+1)^2}4\big( (k + 2)^2 - k^2 \big) = (k + 1)^3 . $$

2\. $H$的元素是分块矩阵，其中块为$A \in U(2)$，第$(3, 3)$个位置上的元素为$(\det A)^{-1}$。设$p \in \mathcal{P}_k$被$H$固定。写$p = \sum_{j,l} p_{jl}\,z_3^j\bar z_3^l$，其中$p_{jl}$是$z_1, z_2, \bar z_1, \bar z_2$中的多项式，在$z$中的次数为$k - j$，在$\bar z$中的次数为$k - l$。满足$A = e^{it}I$的元素把项$(j, l)$乘以$e^{-it((k-j) - (k-l))}e^{2it(j-l)} = e^{3it(j-l)}$。所以只有满足$j = l$的项出现。满足$A \in SU(2)$的元素说明$p_{jj}$在$SU(2)$下不变。这个群在每个球面$|z_1|^2 + |z_2|^2 = r^2$上可迁。所以$p_{jj}$只依赖于$r$，并且它是$2(k - j)$次齐次的。因此$p_{jj} = c_j\,(|z_1|^2 + |z_2|^2)^{k-j}$。反过来，满足$0 \le j \le k$的$k + 1$个多项式$|z_3|^{2j}(|z_1|^2 + |z_2|^2)^{k-j}$都被$H$固定，而且它们线性无关。

3\. 多项式$p \in \mathcal{P}_k$满足$p(e^{it}z) = p(z)$。所以它在单位球面$S^5$上的取值是$\mathbb{CP}^2$上的函数，也就是$L^2(G/H)$中的函数$g \mapsto p(g\mathbf{e}_3)$。从$\mathcal{P}_k$到函数的映射是单射的$G$-映射，因为$p$是齐次的，并且在$\mathbb{C}^3$上为零的多项式是$0$。在$S^5$上有$|z|^2 = 1$。由第1步可知，$\mathcal{P}_k$中的函数是$\mathcal{H}_0, \dots, \mathcal{H}_k$中函数之和。

各空间$\mathcal{P}_k$在$S^5$上的并构成一个代数，其中含常数，并对共轭封闭。它分离$\mathbb{CP}^2$中的点，因为对单位向量$z$，数$z_i\bar z_j$是投影到直线$\mathbb{C}z$上的投影矩阵的元素。由@thm:sw-complex可知，它在$C(\mathbb{CP}^2)$中稠密，从而在$L^2(\mathbb{CP}^2)$中稠密。

第1步的分解在$G$下不变，且$|z|^2$不变。所以$\dim\mathcal{H}_k^H = \dim\mathcal{P}_k^H - \dim\mathcal{P}_{k-1}^H = (k + 1) - k = 1$。$\mathcal{H}_k$的每个不可约分支$W$都出现在$L^2(G/H)$中，所以由@thm:pewe-frobenius得$W^H \ne \{0\}$。由于$\dim\mathcal{H}_k^H = 1$，只有一个分支，且$\mathcal{H}_k$不可约。当$k \ne k'$时，维数不同，所以$\mathcal{H}_k \not\cong \mathcal{H}_{k'}$。由舒尔引理，到$\mathcal{H}_{k'}$上的正交投影在$\mathcal{H}_k$上为$0$。所以这些空间两两正交。
:::

::: solution exr:pewe-random-angle
随机游走的一步法则在共轭下不变。$\chi_{2l}$的平均就是对角度求平均，所以
$$ r_l = \frac1{2l + 1}\int_0^\pi \chi_{2l}(\theta)\,w(\theta) \, d\theta . $$
当$w = \frac1\pi$时，$\chi_{2l}$的所有项$2\cos j\theta$的积分都是$0$。所以$r_l = \frac1{2l + 1}$。这些就是转角为$90^\circ$时各因子的绝对值。所以$B_n$，界也相同。

设 $r_l = 0$ 对所有 $l \ge 1$ 成立。函数 $w_0 = (1 - \cos\theta)/\pi$ 也具有这一性质，因为它是 Haar 测度。所以 $\int \chi_{2l}w \, d\theta = \int \chi_{2l}w_0 \, d\theta$ 对所有 $l \ge 0$ 成立。函数 $\chi_0$ 和 $\chi_{2l} - \chi_{2l-2} = 2\cos l\theta$ 张成 $\cos\theta$ 上的所有多项式，并且根据@cor:sw-trigonometric，这些多项式在 $[0, \pi]$ 上的连续函数中是稠密的。因此 $w$ 和 $w_0$ 使每个连续函数具有相同的积分，且 $w = w_0$ 几乎处处成立。只有在密度为 $(1 - \cos\theta)/\pi$ 时，所有满足 $l \ge 1$ 的因子才都等于 $0$。于是单步就得到规律 $\mu_G$。
:::

::: solution exr:pewe-countable
根据@cor:pewe-faithful，我们可以把 $G$ 看作 $U(n)$ 的闭子群。设 $Q$ 为所有以 $g_{ij}$ 和 $\overline{g_{ij}}$ 为变量的多项式的集合，这些多项式的系数实部和虚部都是有理数。这个集合是可数的。系数为任意复数的多项式构成一个有单位元、对共轭封闭的代数，并且能区分 $G$ 中的点。所以根据@thm:sw-complex，它们在 $C(G)$ 中稠密。这些元素的绝对值至多为 $1$。所以系数的微小变化只会使多项式在最大范数下变化很小，并且 $Q$ 在 $C(G)$ 中也稠密。

根据@thm:rmk-cc-dense，$C(G)$ 在 $L^2(G)$ 中稠密，所以 $Q$ 在 $L^2(G)$ 中稠密。将 $Q$ 排成一个序列，并删去每个可以写成前面元素线性组合的元素。然后应用 Gram-Schmidt 方法。结果得到一个可数的标准正交系，其线性张成是稠密的，因此它是完备的。
:::

::: solution exr:pewe-infinite-torus
$G$ 的元素是 $S^1$ 中的序列 $z = (z_1, z_2, \dots)$。对于 $m = (m_1, \dots, m_r) \in \mathbb{Z}^r$，函数 $\chi_m(z) = z_1^{m_1} \cdots z_r^{m_r}$ 是连续同态 $G \to U(1)$。这类函数的乘积和共轭仍属于这一类，并且它们能区分 $G$ 中的点。所以根据@thm:sw-complex，它们的线性张成在 $C(G)$ 中稠密，并且在 $L^2(G)$ 中也稠密。

$G$ 是阿贝尔群，所以每个不可约表示都是一维的，即维数为 $1$。如果其中一个表示与某个 $\chi_m$ 不同构，那么它的特征标将与所有 $\chi_m$ 正交，并且它将等于 $0$。这是矛盾。所以 $\widehat G$ 是所有 $\chi_m$ 的集合，其中 $r$ 取遍所有值。

有限维表示 $V$ 是有限多个 $\chi_m$ 的和。所以存在 $r$，使得只有坐标 $z_1, \dots, z_r$ 作用在 $V$ 上。满足 $z_{r+1} = -1$ 且所有其他坐标都等于 $1$ 的元素作用为恒等映射。所以 $V$ 不是忠实的。
:::

::: solution exr:pewe-even
如果 $\varphi$ 是 $SO(3)$ 的表示 $V$ 的系数，那么 $\varphi \circ \rho$ 是 $SU(2)$ 通过 $\rho$ 作用在 $V$ 上的表示的系数。它是偶函数，因为 $\rho(-g) = \rho(g)$。这个映射是单射，因为 $\rho$ 是满射。

设 $\psi \in \mathcal{R}(SU(2))$ 是偶函数，并写成 $\psi = \sum_m \psi_m$，其中 $\psi_m \in \mathcal{M}(V_m)$。由于 $-I$ 在 $V_m$ 上的作用是 $(-1)^m$，我们有 $\psi_m(-g) = (-1)^m\psi_m(g)$。所以 $0 = \psi(g) - \psi(-g) = 2\sum_{m \text{ odd}} \psi_m(g)$。$\psi_m$ 两两正交，所以当 $m$ 为奇数时，有 $\psi_m = 0$。当 $m$ 为偶数时，表示 $V_m$ 来自 $SO(3)$ 的一个表示，所以 $\psi_m = \varphi_m \circ \rho$，其中 $\varphi_m \in \mathcal{R}(SO(3))$。因此 $\psi = \big( \sum_m \varphi_m \big) \circ \rho$。

同样地，$\mathcal{R}(SU(2))$ 中的奇函数是奇 $m$ 的 $V_m$ 的系数的和，并且所有这样的系数都是奇函数。所以恰好是奇 $m$ 的 $V_m$ 出现，而且它们的维数是偶数。
:::

::: solution exr:pewe-limit
根据@lem:pewe-small-kernel，对每个 $j \ge 1$，存在一个表示 $U_j$，其核包含在圆心为 $e$、半径为 $\frac1j$ 的球内。设 $N_j$ 是 $U_1 \oplus \dots \oplus U_j$ 的核。这些是闭正规子群，满足 $N_j \supseteq N_{j+1}$ 和 $\bigcap_j N_j = \{e\}$。借助一个不变的内积，我们得到一个从 $G/N_j$ 到某个酉群的单射连续同态。$G/N_j$ 是紧致的，所以它到其像上的映射是同胚；其像是一个闭子群，也是一个紧致李群（@thm:gsub-closed-subgroup）。

设$L$为习题中序列的群，作为$G/N_j$的积群的子空间。映射$\Phi(g) = (gN_1, gN_2, \dots)$是到$L$的连续同态。其核为$\bigcap_j N_j = \{e\}$，因此$\Phi$是单射。

$\Phi$ 是满射：设 $(x_j) \in L$。每个 $x_j$ 都是 $N_j$ 的一个陪集，所以它是 $G$ 的一个非空紧致子集。$x_{j+1}$ 映到 $x_j$ 意味着 $x_{j+1} \subseteq x_j$。所以 $x_1 \supseteq x_2 \supseteq \cdots$ 是非空紧致集，并且它们的交包含某个 $g$。于是 $gN_j = x_j$ 对所有 $j$ 成立。

所以$\Phi$是从一个紧致空间到一个豪斯多夫空间的连续双射。它的逆是连续的。
:::

::: solution exr:pewe-uniform
设数列是均匀分布的，且$\varphi$是某个非平凡不可约表示的系数。则$\int_G \varphi \, dg = 0$，因为$\varphi$与常数函数正交。所以$\varphi(x_n)$的均值趋于$0$。

反之，设所有这些 $\varphi$ 的均值趋于 $0$。对于常数 $1$，所有均值都是 $1$。每个 $\psi \in \mathcal{R}(G)$ 都是 $1$ 和这类函数 $\varphi$ 的线性组合，所以 $\frac1N\sum_{n \le N} \psi(x_n) \to \int_G \psi \, dg$。对于 $f \in C(G)$ 和 $\varepsilon > 0$，选取 $\psi \in \mathcal{R}(G)$，使得 $\lVert f - \psi \rVert_\infty \le \varepsilon$（@thm:pewe-peter-weyl）。则
$$ \Big| \frac1N\sum_{n \le N} f(x_n) - \int_G f \, dg \Big| \le 2\varepsilon + \Big| \frac1N\sum_{n \le N} \psi(x_n) - \int_G \psi \, dg \Big| , $$
（译法不变，只调整语序）当 $N$ 足够大时，右边小于 $3\varepsilon$。

对于 $x = e^{i\alpha} \in U(1)$ 和 $m \ne 0$，我们需要 $x^{mn}$ 的均值。如果 $x^m \ne 1$，那么 $\big| \sum_{n \le N} x^{mn} \big| \le 2/|x^m - 1|$，并且均值趋于 $0$。如果 $x^m = 1$，那么所有均值都是 $1$。所以 $x, x^2, x^3, \dots$ 是均匀分布的，当且仅当 $x$ 不是单位根，也就是说，当且仅当 $\frac\alpha{2\pi}$ 是无理数。
:::

::: solution exr:pewe-dense
1\\. $x$ 的幂彼此可交换。如果它们是稠密的，那么由连续性，$SU(2)$ 的所有元素都可交换。但是 $ij = k$，而 $ji = -k$。

2\. 我们有$(3 + 4i)^2 = -7 + 24i = (3 + 4i) + 5(-2 + 4i)$。设$(3 + 4i)^n = (3 + 4i) + 5u$，其中$u$具有整数坐标。则
$$ (3 + 4i)^{n+1} = (3 + 4i)^2 + 5u(3 + 4i) = (3 + 4i) + 5\big( -2 + 4i + u(3 + 4i) \big) . $$
所以由归纳法，所有满足$n \ge 1$的$(3 + 4i)^n - (3 + 4i)$的坐标都能被$5$整除。如果$a^n = 1$且$n \ge 1$，那么$(3 + 4i)^n = 5^n$的坐标都能被$5$整除，$3 + 4i$的坐标也会如此。这是不对的。

所以 $a = e^{i\alpha}$ 不是单位根。根据@exr:pewe-uniform，它的幂在圆 $C_i = \{\cos t + i\sin t\}$ 上均匀分布，因此在其中稠密。用 $j$ 代替 $i$ 做同样的计算，可以说明 $b$ 的幂在 $C_j = \{\cos t + j\sin t\}$ 中稠密。

设 $H$ 是所有满足 $n \in \mathbb{Z}$ 的幂 $a^n$ 与 $b^n$ 的乘积所成集合的闭包。这个集合是子群，所以 $H$ 是闭子群，并且它是一个李群（@thm:gsub-closed-subgroup）。它包含 $C_i$ 和 $C_j$。所以它的李代数包含 $i$ 和 $j$，也包含 $[i, j] = ij - ji = 2k$。这就是 $SU(2)$ 的整个李代数，所以 $H$ 包含 $1$ 的一个邻域。因此 $H$ 是开的。它也是闭的，并且 $SU(2) = S^3$ 是连通的。所以 $H = SU(2)$。不需要负幂，因为 $a^{-1}$ 和 $b^{-1}$ 是正幂的极限。
:::

::: solution exr:pewe-tannaka
*第1步：和与固定向量。* $V$ 和 $V'$ 到 $V \oplus V'$ 的嵌入是 $G$-映射。所以 $u_{V \oplus V'} = u_V \oplus u_{V'}$。如果每个 $g \in G$ 在 $W$ 上作用为恒等映射，那么每个 $w \in W$ 给出一个 $G$-映射 $\mathbb{C} \to W$，$c \mapsto cw$。所以 $u_Ww = w$，并且 $u_W = I$。

*步骤2：$u_V$是幺正的。* 在$V$上选取一个不变的标量积。映射$s \colon \overline V \otimes V \to \mathbb{C}$$s(\bar v \otimes w) = \langle v, w \rangle$是线性的，并且是一个$G$-映射。所以
$$ \langle u_Vv, u_Vw \rangle = s\big( u_{\overline V}\bar v \otimes u_Vw \big) = s\big( u_{\overline V \otimes V}(\bar v \otimes w) \big) = u_{\mathbb{C}}\,s(\bar v \otimes w) = \langle v, w \rangle . $$

*第3步：对某些 $g$ 有 $u_V = \rho(g)$。* 这里 $\rho \colon G \to U(V)$ 是表示。设 $K = \rho(G)$ 和 $u = u_V$，并假设 $u \notin K$。则 $K$ 和 $Ku$ 是 $U(V)$ 中两个不相交的紧致子集。函数在 $K$ 上取 $0$，在 $Ku$ 上取 $1$，它在 $K \cup Ku$ 上连续。根据@thm:sw-complex，存在由矩阵元素及其共轭组成的多项式 $F$，使得在 $K$ 上有 $|F| \le \frac14$，并且在 $Ku$ 上有 $|F - 1| \le \frac14$。

如同@prop:pewe-algebra的证明中那样，存在张量积的和 $W$，这些张量积由若干份 $V$ 和 $\overline V$ 以及平凡表示 $\mathbb{C}$ 组成；并且存在 $p, q \in W$，使得
$$ F(x) = \langle p, x_Wq \rangle \qquad \text{for all } x \in U(V) . $$
这里，$x_W$是$W$上的映射：它由$V$上的$x$、$\overline V$上的$\bar x$和$\mathbb{C}$上的$1$得到。当$x = \rho(g)$时，它是$g|_W$。当$x = u$时，根据假设和第一步，它是$u_W$。所以当$x = \rho(g)u$时，它是$g|_Wu_W$。

均值 $P = \int_G g|_W \, dg$ 是在不动向量空间 $W^G$ 上的投影，并且它是一个 $G$-映射。所以 $Pu_W = u_WP$，并且由第1步，$u_WP = P$。因此
$$ \int_G F(\rho(g)u) \, dg = \langle p, Pu_Wq \rangle = \langle p, Pq \rangle = \int_G F(\rho(g)) \, dg . $$
左边到 $1$ 的距离至多为 $\frac14$，右边到 $0$ 的距离至多为 $\frac14$。这是矛盾。所以 $u_V \in \rho(G)$。

*第4步：对所有 $V$ 有一个公共的 $g$。* 对每个 $V$，令 $K_V$ 为所有满足 $g|_V = u_V$ 的 $g \in G$ 的集合。它是闭的，并且根据第3步，它不是空的。由第1步，$K_{V_1} \cap \dots \cap K_{V_r} = K_{V_1 \oplus \dots \oplus V_r}$，所以这些集合中有有限多个有公共点。由于 $G$ 是紧致的，所有这些集合都有一个公共点 $g$。于是 $u_V = g|_V$ 对所有 $V$ 成立。

*唯一性。* 如果 $g$ 和 $g'$ 都具有这一性质，那么 $g^{-1}g'$ 在每个 $V$ 上作用为恒等映射。所以根据@thm:pewe-peter-weyl的第3部分，$g = g'$。
:::

::: solution exr:pewe-planes
设$h$为一步，且$T = \operatorname{tr} h = n - 2a$。$h$的定律在将$h$由$O(n)$中的一个元素共轭时不变。我们取$n \ge 10$。

1\. $h$在$\mathbb{C}^n$上的均值与$O(n)$交换。与所有对角元为$\pm 1$的对角矩阵都交换的矩阵是对角矩阵。若它也与置换矩阵交换，则它是标量。故均值为$r_1I$，其中$r_1 = 1 - \frac{2a}n$。各步相互独立，故乘积的均值为$r_1^mI$，其迹$nr_1^m$是$T_m$的均值。

2\. 将$\mathbb{C}^n \otimes \mathbb{C}^n$与$n \times n$矩阵$X$等同，其中$h$按$hXh^{\top}$作用。此作用的迹为$T^2$。三个不变部分为$\mathbb{C}I$、反对称矩阵$\Lambda$以及迹为$0$的对称矩阵$S$。设$Q$是$h$作用的均值。

*$Q$在$\Lambda$上是标量。* 对角元为$\varepsilon_i = \pm 1$的对角矩阵把$E_{ij} - E_{ji}$乘以$\varepsilon_i\varepsilon_j$。这些关于$\varepsilon$的函数对于不同的下标$i < j$各不相同。所以$Q$在这个基下是对角的。置换矩阵对基作置换，至多差一个符号，所以所有对角元都相等。

*$Q$在$S$上是标量。* 同样，在$i < j$的$E_{ij} + E_{ji}$张成的空间上，$Q$是标量$s$。$45^\circ$在头两坐标平面内的旋转把$E_{11} - E_{22}$变为$E_{12} + E_{21}$。所以$Q = s$在$E_{11} - E_{22}$上也成立，经置换后对每个$E_{ii} - E_{jj}$也成立。这些矩阵张成迹为$0$的对角矩阵。

*标量。* $h$的特征值是$e^{i\theta}$、$e^{-i\theta}$以及$n - 2$倍的$1$。在$\Lambda$和$S$上的迹是两个特征值乘积之和。于是，取$d_\Lambda = \frac{n(n-1)}2$和$d_S = \frac{(n-1)(n+2)}2$时，它们分别是$d_\Lambda - 2(n - 2)a$和
$$ d_S - 2(1 - \cos 2\theta) - 2(n - 2)a = d_S - 2a(n + 2 - 2a) , $$
因为$1 - \cos 2\theta = 2\sin^2\theta = 2a(2 - a)$。所以标量是
$$ r_\Lambda = 1 - \frac{4a(n - 2)}{n(n - 1)} , \qquad r_S = 1 - \frac{4a(n + 2 - 2a)}{(n - 1)(n + 2)} , $$
而$T_m^2$的平均是$1 + d_\Lambda r_\Lambda^m + d_Sr_S^m$。

3\. *方差的一个界。* 我们有$r_1^2 = 1 - \frac{4a}n + \frac{4a^2}{n^2}$和$0 < a \le 2$。计算给出
$$ r_\Lambda - r_1^2 = \frac{4a}{n(n - 1)} - \frac{4a^2}{n^2} \le \frac{16}{n^2} , \qquad r_S - r_1^2 = -\frac{4a}{n(n - 1)} + \frac{8a^2}{(n - 1)(n + 2)} - \frac{4a^2}{n^2} \le \frac{16}{n^2} . $$
当$n \ge 10$时，数$r_1$、$r_\Lambda$和$r_S$都是正的。所以$r_\Lambda^m$和$r_S^m$都不超过
$$ r_1^{2m}\Big( 1 + \frac{16}{n^2r_1^2} \Big)^m \le r_1^{2m}\exp\Big( \frac{16m}{n^2r_1^2} \Big) . $$
当$m \le \frac{n\log n}{2a}$时，指数在$n \to \infty$时趋于$0$。令$M_n = nr_1^m$为$T_m$的平均。当$d_\Lambda + d_S = n^2 - 1$时，$T_m$的方差不超过$1 + \delta_nM_n^2$，其中$\delta_n \to 0$。

*平均。* 我们有$\log M_n = \log n + m\log(1 - \frac{2a}n) = \log n - \frac{2am}n + O(\frac m{n^2})$。由$m$的选取，它趋于$c$。所以$M_n \to e^c$。

*haar测度*。对于具有该分布的随机变量$g \in SO(n)$，从左侧乘以一个对角矩阵，该矩阵在两个位置上取值为$-1$。这表明$g_{ii}$的均值为$0$，而$g_{ii}g_{jj}$在$i \ne j$下也具有相同的均值。$g_{ii}^2$的均值为$\frac1n$。因此，迹的均值为$0$，方差为$1$。

*检验。* 设$A$为迹大于$\frac12M_n$的旋转构成的集合。由切比雪夫不等式$\mu_{SO(n)}(A) \le 4/M_n^2$。$T_m \le \frac12M_n$的概率至多为$4(1 + \delta_nM_n^2)/M_n^2$。因此距离至少为$1 - \frac8{M_n^2} - 4\delta_n$，并且它趋于$1 - 8e^{-2c}$。
:::

::: solution exr:pewe-sixty
由@eq:pewe-chi得$(2l + 1)r_l = \sin((2l + 1)30^\circ)/\sin 30^\circ$。这些数按周期$6$重复：$1, 2, 1, -1, -2, -1$。所以$l = 0, \dots, 11$的因子为
$$ 1, \; \tfrac23, \; \tfrac15, \; -\tfrac17, \; -\tfrac29, \; -\tfrac1{11}, \; \tfrac1{13}, \; \tfrac2{15}, \; \tfrac1{17}, \; -\tfrac1{19}, \; -\tfrac2{21}, \; -\tfrac1{23} . $$
当$n = 1$时，和$B_1 = \sum_{l \ge 1} ((2l + 1)r_l)^2$是无穷的，没有界。函数`Bound`给出其他值：

| $n$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\frac12\sqrt{B_n}$ | $0.7566$ | $0.4483$ | $0.2965$ | $0.1975$ | $0.1317$ | $0.0878$ | $0.0585$ | $0.0390$ | $0.0260$ |

所以由上界知，经过$9$次旋转后距离至多为$0.05$。旋转$90^\circ$之后，三次旋转后距离为$0.0606$，四次旋转后为$0.0190$，所以四次旋转就够了。原因是因子$r_1$，它在$60^\circ$时为$\frac23$，在$90^\circ$时为$\frac13$。
:::

::: solution exr:pewe-lean
和$s = \sum_g \rho(g)v$被每个$h \in G$固定，因为$hg$遍历$G$中所有满足$g$的元。所以$s = 0$，且$\sum_g f(\rho(g)v) = f(s) = 0$。当$V$不可约且非平凡，并且$f(w) = \langle u, w \rangle$时，这说明矩阵元$\langle u, gv \rangle$的平均为$0$。

```lean
import Mathlib.Basic.Complex.Basic
import Mathlib.RepresentationTheory.Basic

example {G V : Type*} [Group G] [Fintype G] [AddCommGroup V] [Module ℂ V]
    (ρ : Representation ℂ G V) (h0 : ∀ w, (∀ g, ρ g w = w) → w = 0)
    (f : V →ₗ[ℂ] ℂ) (v : V) : ∑ g, f (ρ g v) = 0 := by
  have h : ∑ g, ρ g v = 0 := by
    apply h0
    intro k
    rw [map_sum, ← Equiv.sum_comp (Equiv.mulLeft k) (fun g => ρ g v)]
    simp [map_mul]
  rw [← map_sum, h, map_zero]
```
:::
