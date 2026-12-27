---
title: 球面上的函数
---

$SO(3)$作用于$\mathbb{R}^3$上的函数以及单位球面$S^2$上的函数，方式为$(gf)(v) = f(g^{-1}v)$。我们从具有复系数的多项式开始。设$\mathcal{P}_l$为在$\mathbb{R}^3$上次数为$l$的齐次多项式空间，加上$0$。其维数为$\frac12(l + 1)(l + 2)$。设$L = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} + \frac{\partial^2}{\partial z^2}$为拉普拉斯算子，且$|v|^2 = x^2 + y^2 + z^2$对$v = (x, y, z)$成立。链式法则给出：对一个旋转$g$，有$L(gf) = g(Lf)$成立。

::: definition def:sutw-harmonic-polynomial (调和多项式)
次数为$l$的**调和多项式**是指满足$Lp = 0$的齐次多项式$p \in \mathcal{P}_l$。这类多项式的空间记作$\mathcal{H}_l$。
:::

::: lean def:sutw-harmonic-polynomial
:::

空间$\mathcal{H}_l$是不变的。所有常数和所有线性函数都是调和的。二次型是调和的，当且仅当它的矩阵的迹为$0$。$\mathcal{H}_2$的基是$xy$、$yz$、$xz$、$x^2 - y^2$、$2z^2 - x^2 - y^2$（@fig:sutw-harmonics）。

::: figure fig:sutw-harmonics {fig=g12-sutw-harmonics width=1.0}
球面上的调和多项式，每个次数$l = 0, 1, 2, 3$占一行。它们在阴影处为正。第$l$行是$\mathcal{H}_l$的基。$z$轴朝上。
:::

## 分解

::: theorem thm:sutw-harmonics (调和多项式) {lean="none: this library has harmonic polynomials, but not this decomposition"}
1. $\mathcal{P}_l = \mathcal{H}_l \oplus |v|^2\mathcal{H}_{l-2} \oplus |v|^4\mathcal{H}_{l-4} \oplus \cdots$，其中最后一项是$|v|^l\mathcal{H}_0$或$|v|^{l-1}\mathcal{H}_1$。
2. $\dim\mathcal{H}_l = 2l + 1$，且$\mathcal{H}_l$在$SO(3)$下不可约，并同构于$V_{2l}$。
3. $\mathcal{H}_l$到$S^2$的限制是单射。当$k \ne l$时，$\mathcal{H}_k$和$\mathcal{H}_l$的限制在$L^2(S^2)$中正交。它们对所有$l$的求和是稠密的，所以每个$f \in L^2(S^2)$都有唯一的展开$f = \sum_l f_l$，其中$f_l \in \mathcal{H}_l$，且该展开在$L^2$中收敛。
:::

::: proof
*第一部分。* 对$p, q \in \mathcal{P}_l$，令$\langle p, q \rangle = \bar p(\partial)q$：把$x, y, z$换成偏导数并代入$\bar p$，再把该算子作用于$q$。不同的单项式给出$0$，并且$\langle x^ay^bz^c, x^ay^bz^c \rangle = a!\,b!\,c!$。所以这是一个内积。因子$|v|^2$变为算子$L$。因此，对$p \in \mathcal{P}_{l-2}$和$q \in \mathcal{P}_l$有$\langle |v|^2p, q \rangle = \langle p, Lq \rangle$。所以$\mathcal{H}_l$是$|v|^2\mathcal{P}_{l-2}$的正交补，且$\mathcal{P}_l = \mathcal{H}_l \oplus |v|^2\mathcal{P}_{l-2}$。对$\mathcal{P}_{l-2}$重复此论证。

*第二部分。* 乘以$|v|^2$是单射，所以$\dim\mathcal{H}_l = \frac12(l + 1)(l + 2) - \frac12(l - 1)l = 2l + 1$。多项式$(x - iy)^l$是调和的，因为它对$x$和对$y$的二阶导数之和为$l(l - 1)(1 + i^2)(x - iy)^{l-2} = 0$。绕$z$轴旋转角$\theta = 2t$把$x - iy$变为$e^{i\theta}(x - iy)$（@ex:sutw-small）。所以$\mathcal{H}_l$的某个不可约直和项$V_m$的权为$2l$。于是$m \ge 2l$，而这个直和项的维数至少为$2l + 1 = \dim\mathcal{H}_l$。所以$\mathcal{H}_l \cong V_{2l}$。

*第三部分。* 若$p \in \mathcal{H}_l$在$S^2$上为$0$，则对所有$v \ne 0$有$p(v) = |v|^lp(v/|v|) = 0$。$S^2$的面积测度在旋转下不变（@thm:cvar-polar），所以$L^2(S^2)$的内积不变。当$k \ne l$时，$\mathcal{H}_k$和$\mathcal{H}_l$的限制不可约且维数不同。所以由@lem:sutw-orthogonal，它们正交。

在$S^2$上有$|v|^2 = 1$。由第一部分，每个多项式的限制都是调和多项式的和。复系数多项式构成$S^2$上的一个函数代数，它包含$1$和每个元素的共轭，并能分离点。所以对最大范数，它在$C(S^2)$中稠密（@thm:sw-complex）。由于$S^2$的面积有限，这个范数乘一个常数可控制$L^2$的范数，且$C(S^2)$在$L^2(S^2)$中稠密（@thm:rmk-cc-dense）。所以各$\mathcal{H}_l$的和是稠密的。设$f_l$为$f$在$\mathcal{H}_l$上的正交投影。则$f_0 + \dots + f_n$是$f$在$\mathcal{H}_0 \oplus \dots \oplus \mathcal{H}_n$中的最佳逼近，所以它收敛到$f$。
:::

空间$L^2(S^2)$按@def:sutw-representation中的意义是一个表示。对连续函数$f$，当$g \to e$时，函数$gf$一致收敛到$f$。对$f \in L^2(S^2)$，取满足$\|f - f'\| < \varepsilon$的连续函数$f'$。这些映射是酉的，所以当$g$靠近$e$时，有$\|gf - f\| \le 2\varepsilon + \|gf' - f'\| < 3\varepsilon$。

::: example ex:sutw-cubic (三次型)
对于$3$次项，第一部分是$\mathcal{P}_3 = \mathcal{H}_3 \oplus |v|^2\mathcal{H}_1$，所以$10 = 7 + 3$。为了求$p$的各部分，将$p = h + |v|^2q$写成$q \in \mathcal{H}_1$的形式。由于$L(|v|^2q) = 6q + 4q = 10q$，我们得到$q = \frac{1}{10}Lp$。对于$p = x^3$，这是$q = \frac35x$，且$x^3 = \big( x^3 - \frac35x|v|^2 \big) + \frac35x|v|^2$。
:::

::: example ex:sutw-sum ($|z|$的部分和)
设$f = |z|$在$S^2$上。仅出现偶数$l$，且$f_0 = \frac12$、$f_2 = \frac{5}{16}(3z^2 - 1)$、$f_4 = -\frac{3}{128}(35z^4 - 30z^2 + 3)$。$|f|^2$在球面上的平均值为$\frac13$。$f_0^2$、$f_2^2$和$f_4^2$的平均值分别为$\frac14$、$\frac{5}{64}$和$\frac{1}{256}$。因此$f_0 + f_2 + f_4$的均方误差为$\frac{1}{768}$，其平方根约为$0.036$（@fig:sutw-sum）。
:::

::: figure fig:sutw-sum {fig=g12-sutw-sum width=1.0}
球面上的函数$|z|$及其到$0$、$2$和$4$阶的部分和。色调越深，值越大。下方是高度$z$的相同函数：虚线为$|z|$。
:::

## 卡西米尔元

设$X_1, X_2, X_3 \in \mathfrak{su}(2)$中的元素使指数$\exp(\theta X_k)$分别成为绕$x$轴、$y$轴和$z$轴旋转角$\theta$的旋转。由@eq:sutw-rotation
$$ X_1 = \tfrac{i}{2}(E + F) , \qquad X_2 = \tfrac12(F - E) , \qquad X_3 = \tfrac{i}{2}H . $$ {#eq:sutw-generators}
在表示中我们形成 $C = X_1^2 + X_2^2 + X_3^2$。这是针对不变形式 $\beta(X, Y) = -2\operatorname{tr}(XY)$的 @def:ssla-casimir 的卡西米尔元，因为 $X_1, X_2, X_3$ 关于 $\beta$ 是正交归一的。所以 $C$ 与代数（@prop:ssla-casimir-commutes）可交换，并在 $V_m$ 上作用为一个数。

::: proposition prop:sutw-casimir (卡西米尔元与球面) {lean="none: the statement uses the Casimir element and the Laplace operator of the sphere, which Mathlib does not have"}
1. $C$在$V_m$上的作用为$-\frac14m(m + 2)$，所以在$V_{2l}$上的作用为$-l(l + 1)$。
2. 对$S^2$上的每个光滑函数$f$，有$Cf = L_Sf$，其中$L_S$是$S^2$上关于$\mathbb{R}^3$的度量的拉普拉斯–贝尔特拉米算子。特别地，当$f \in \mathcal{H}_l$时，$L_Sf = -l(l + 1)f$。
:::

::: proof
*第一部分.* 由@eq:sutw-generators$C = -\frac14\big( H^2 + 2EF + 2FE \big)$可知。我们将此应用于$p_0$。由@eq:sutw-ladder$Hp_0 = mp_0$，得$Ep_0 = 0$和$EFp_0 = mp_0$。因此，这个数是$-\frac14(m^2 + 2m)$。

*第二部分.* 设$Y_k$是$S^2$上的向量场$Y_k(v) = \mathbf{e}_k \times v$。它的流是绕第$k$轴的旋转。由于在旋转$-\theta$后的点处，$(\exp(\theta X_k)f)(v)$是$f$，我们有$X_kf = -Y_kf$和$Cf = \sum_k Y_k(Y_kf)$。对于$v \in S^2$处的切向量$u$，
$$ \sum_k \langle Y_k(v), u \rangle Y_k(v) = \sum_k \langle \mathbf{e}_k, v \times u \rangle \, \mathbf{e}_k \times v = (v \times u) \times v = u . $$
取$u = \operatorname{grad} f$，得到$\operatorname{grad} f = \sum_k (Y_kf)Y_k$。$Y_k$的流保持面积形式，所以$\operatorname{div} Y_k = 0$（@eq:stk-divergence）。乘积法则$\operatorname{div}(hY) = Yh + h\operatorname{div} Y$由@eq:stk-divergence-chart得。因此$L_Sf = \operatorname{div}\operatorname{grad} f = \sum_k Y_k(Y_kf) = Cf$。
:::

另一种不变形式会使数值改变一个倍数。迹形式$\operatorname{tr}(XY)$给出@eq:sltw-c的元素$c = -2C$，其值为$\frac12m(m + 2)$。

::: check chk:sutw-harmonics
1. 求$\mathbb{R}^3$上次数为$4$的齐次多项式空间的维数，以及它的各个不可约部分的维数。
2. 将$x^2$表示为一个调和多项式加上$|v|^2$的倍数。
3. 是否存在次数为$4$的调和多项式，使它绕$z$轴的旋转都不变？相差一个常数因子时有多少个？
:::
