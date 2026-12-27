---
title: 答案与解法
---

## 自我检测

::: answer chk:mtor-opening
1. 是的，绕垂直于$u$的轴转动$180^\circ$，会将$u$转到$-u$。绕$-u$转动$\theta$，等同于绕$u$转动$-\theta$。
2. 两个角都是 $180^\circ$。
3. 两个角可以互换，且两者符号可以同时改变。利用它们的乘积和恒等式，这些属于$4$类变换。@pit:mtor-even表明对于一对角而言，单个符号无法改变。
:::

::: answer chk:mtor-tori
1. 对于$(e^i, e^{2i})$我们有$x_1 = \frac{1}{2\pi}$和$x_2 = \frac{2}{2\pi}$。所以$2x_1 - x_2 = 0$，这不是一个生成元。对于$e^i$，数$x_1 = \frac{1}{2\pi}$是无理数，所以这是一个生成元。
2. $i\mathfrak{t}$由实$a$的$\operatorname{diag}(a, -a)$组成。$X_*(T)$由满足$a \in \mathbb{Z}$的那些组成。$X^*(T)$由满足$m \in \mathbb{Z}$的$m\theta_1$组成，其中$\theta_1$是函数$a$。
3. 在有限群中，唯一的环面是$\{e\}$。在环面$T$中，唯一的极大 torus 是$T$。
:::

::: answer chk:mtor-weyl-group
1. 于是$T = G = N(T)$，所以$W$是平凡的。
2. 极大 torus 是$T = SO(2)$。它是正规的，所以$N(T) = O(2)$，且$W$有两个元素。一个反射在$T$上通过$t \mapsto t^{-1}$作用。
3. 例如 $\begin{pmatrix} 0 & 1 & 0 \\ -1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}$，行列式为 $1$。
:::

::: answer chk:mtor-conjugacy
1. $2 + 2 = 4$.
2. 设$s$为本次操作。若$q(gT, t) = s$成立，则$t = g^{-1}sg \in T$的阶为$2$。因此$t = s$，且$g$与$s$可交换。由@ex:mtor-weyl-su2和@ex:mtor-centralizer-so3得$g \in N(T)$。所以存在两个前像，即$(T, s)$和$(nT, s)$。映射$\operatorname{Ad}(s^{-1})$在$\mathfrak{m}$上是$-1$的，其维数为$2$。因此行列式为$(-2)^2 = 4$。
3. 标量矩阵是中心的。反过来，中心矩阵位于对角环面中，所以它是$\operatorname{diag}(a, b)$。它也位于特征向量为$(1, 1)$和$(1, -1)$的酉矩阵环面中。于是$(a, b)$是$(1, 1)$的倍数，所以$a = b$。
:::

::: answer chk:mtor-centralizers
1. 一个与$S$交换的矩阵保持前两个坐标的平面以及第三个坐标轴。因此$Z_G(S) = U(2) \times U(1)$可表示为分块矩阵。
2. 三个绝对值为$1$的数，其和为$0$，是$z, z\omega, z\omega^2$。它们的积为$z^3 = 1$，因此它们是$1, \omega, \omega^2$。角度为$\frac{2\pi}3, 0, -\frac{2\pi}3$。这是三角形的中心点。
3. 是的，交换两个基向量的置换矩阵可以将一个变换共轭到另一个。在环面上，共轭不起作用，因此两个元素仅在相等时才共轭。
:::

::: answer chk:mtor-roots
1. $\Phi$张成$i\mathfrak{t}^*$当且仅当$H \ne 0$中不存在满足$\alpha(H) = 0$的$i\mathfrak{t}$对所有$\alpha$。由@eq:mtor-root-spaces可知，这些$H$构成$i\mathfrak{z}$。由@cor:gliea-center可知，$\mathfrak{z}$是$Z(G)$的李代数。它为$0$当且仅当紧群$Z(G)$是离散的，这意味着有限。
2. 对于$SU(2)$，函数$\theta_1$是$X^*(T)$的一组基，且$\alpha = 2\theta_1$。对于$SO(3)$，$X_*(T)$的基$H_1$满足$\alpha(H_1) = 1$，由@ex:mtor-coroots可得。所以$\alpha$是$X^*(T)$的一组基。
3. $n_\alpha^2 = \varphi_\alpha(J^2) = \varphi_\alpha(-I)$。对于$U(2)$，它等于$-I$；对于$SO(3)$，它等于$I$。
:::

::: answer chk:mtor-weyl-roots
1. 镜子是$\theta_1 = \theta_2$和$\theta_1 = -\theta_2$。它们把平面分成$4$个区域。$W$由$e$、交换角度、交换并同时改变两个符号，以及同时改变两个符号组成。
2. 三个点。稳定子由$e$和交换前两个分量组成。
3. 根是$\pm2\theta_1$和$\pm2\theta_2$，对应两个圆$SU(2) \times SU(2)$。因此，$W$由$\theta_1$和$\theta_2$的$4$次符号变化组成。空间$i\mathfrak{t}$就是$\mathbb{R}^3$，而一个chamber是开象限与一条直线的乘积。
:::

::: answer chk:mtor-classical
1. 根取$e^{i\theta_1}$、$e^{i\theta_2}$、$e^{i(\theta_1 \pm \theta_2)}$及其倒数作为值。对于$R(\pi, 0)$，第二个值是$1$，所以这个元素是奇异的。对于$R(\pi, \frac\pi2)$，根的值是$-1$、$i$、$-i$、$i$，所以这个元素是正则的。
2. 这里，$e^\alpha$在$T$上是单射，理由见第8.6节的检查2。因此，$U_\alpha = S_\alpha = \{I\}$且$K_\alpha = G$。奇异集是$\{I\}$。
3. 两者的维数都是$10$和$|W| = 8$。对于$SO(5)$，中心是$\{I\}$；对于$Sp(2)$，中心是$\{\pm I\}$。
:::

::: answer chk:mtor-computing
1. $Q(v_1, v_2, v_3) = (v_3, v_1, v_2)$，所以$Qx = x$，且$x$张成一条直线。与此直线垂直的特征向量是$x' = \frac{1}{\sqrt2}(1, -1, 0)$。然后$Qx' = \frac{1}{\sqrt2}(0, 1, -1)$，且$c = -\frac12$。所以$Qx' + \frac12x' = \frac{1}{2\sqrt2}(1, 1, -2)$。其长度是$\frac{\sqrt3}2$，且$y = \frac{1}{\sqrt6}(1, 1, -2)$。夹角是$120^\circ$。矩阵$P$的列向量$x', y, x$的行列式是$1$。
2. $[0, 2\pi)$中的角是$\pi, \pi, 0$，其和为$2\pi$。所以$k = 1$，这个点是$(\pi, 0, -\pi)$。它是棱的中点，在该点$\theta_3 = \theta_1 - 2\pi$。
3. $\operatorname{ad} X$的零空间由$\mathfrak{su}(3)$中带一个大小为$2$的块和一个大小为$1$的块的矩阵组成。它的维数为$4$，且不是交换的。第 6 步的检验发现了这一点。根$\theta_1 - \theta_2$在$X$处为$0$。
:::

## 练习题

::: solution exr:mtor-so4
$T$由$R(\theta_1, \theta_2)$组成。由@prop:mtor-classical可知，$W$有$4$个元素。它们对应的矩阵是：单位矩阵$I$；交换$\mathbf{e}_1$与$\mathbf{e}_3$、以及交换$\mathbf{e}_2$与$\mathbf{e}_4$的置换矩阵；同时改变两个符号的矩阵$\operatorname{diag}(1, -1, 1, -1)$；以及后两个矩阵的乘积。它们的行列式都是$1$。
:::

::: solution exr:mtor-seven-cycle
沿循环给坐标编号。如同@ex:mtor-shift，坐标为$\cos(2\pi jk/7)$和$\sin(2\pi jk/7)$的两个向量张成一个平面，这个平面旋转了$\frac{2\pi k}7$，其中$k = 1, 2, 3$。向量$(1, \dots, 1)$是固定的。所以角度是$\frac{360^\circ}7k$，对应$k = 1, 2, 3$，大约是$51.4^\circ$、$102.9^\circ$和$154.3^\circ$。
:::

::: solution exr:mtor-diag-i
$A = d(\frac\pi2)$和$A^{-1} = d(-\frac\pi2)$。由@eq:mtor-j可知$g = J$成立。所有解都是$JT$的元素，因为$T$是$A$在$SU(2)$中的中心化子。
:::

::: solution exr:mtor-product-rank
秩为$3$、$2$和$3$，因此秩是$8$。$T_1 \times T_2 \times T_3$的正规化子是各个正规化子的乘积。所以$|W| = 3! \cdot 2^2 2! \cdot 2^3 3! = 6 \cdot 8 \cdot 48 = 2304$。
:::

::: solution exr:mtor-independent
设$\lambda \in X^*(T)$和$c = e^\lambda(t)$，所以$e^\lambda(t^n) = c^n$。对于$\lambda = 0$，所有手段都是$1$，且$\int_T 1 = 1$。对于$\lambda \ne 0$，我们有$c \ne 1$，因为这些数是独立的。然后
$$ \Big| \frac1N\sum_{n=1}^N c^n \Big| = \frac1N\Big| \frac{c(c^N - 1)}{c - 1} \Big| \le \frac{2}{N|c - 1|} \to 0 . $$
$e^\lambda$的积分也是$0$：选择$s \in T$与$e^\lambda(s) \ne 1$。由于测度不变，故有$\int e^\lambda = e^\lambda(s)\int e^\lambda$。因此该结论对$e^\lambda$的有限和及其实部与虚部成立。

$e^\lambda$的有限和中的实值函数构成一个代数，因为$e^\lambda e^\mu = e^{\lambda + \mu}$。它包含常数，并且能区分点：$U(1)^r$中两个不同的点在某个坐标上不同，而这个坐标的实部或虚部不同。由@thm:sw-stone-weierstrass，这个代数在实连续函数中稠密。设$|f - g| \le \varepsilon$，其中$g$属于这个代数。则$f$与$g$的平均值最多相差$\varepsilon$，积分也最多相差这么多。所以对大的$N$，$f$的平均值与$\int_T f$相差不超过$3\varepsilon$。对于复值$f$，取实部和虚部分别处理。

如果$t$的幂不覆盖任何非空开集$U$，取一个连续函数$f \ge 0$，使它在$U$之外等于$0$，而不是$0$。它的所有平均值都是$0$，但$\int_T f > 0$。所以这些幂是稠密的。
:::

::: solution exr:mtor-powers
由@cor:mtor-exp-onto$x = \exp X$与$X \in \mathfrak{g}$。代入$y = \exp(\frac1kX)$。则$y^k = \exp X = x$。

设$y \in SL(2, \mathbb{R})$满足$y^2 = \operatorname{diag}(-2, -\frac12)$。那么$y$与$y^2$可交换，而后者有两个不同的特征值。因此$y$是对角矩阵，其对角元为实数，且$y^2$的各元素均非负。这与题设矛盾。
:::

::: solution exr:mtor-abelian-so3
答案是：绕同一轴$u$旋转的所有旋转所成的群$T_u$，以及由$I$和绕三条互相垂直的轴旋转$180^\circ$所组成的群。

设$A$是极大阿贝尔子群。*情形 1：某个$a \in A$的旋转角既不是$0$也不是$180^\circ$。* 设$u$是它的轴，$\theta$是它的角，并设$g \in A$。由于$g$与$a$交换，它保持$a$的不动向量所成的直线，所以$gu = \pm u$。如果$gu = -u$，那么$a = gag^{-1}$就是绕$-u$旋转$\theta$。这是$a^{-1}$，并且$a \ne a^{-1}$。所以$gu = u$且$g \in T_u$。因此$A \subseteq T_u$，并且由于$A$是极大的，所以$A = T_u$。

*情形2：除了$I$之外，$A$的所有元素都是关于$180^\circ$的旋转。* 群$\{I\}$不是极大的。设$a \in A$是关于轴$u$、旋转角为$180^\circ$的旋转。群$\{I, a\}$包含在$T_u$中，因此它不是极大的。所以$A$包含一个关于轴$v$、旋转角为$180^\circ$的旋转$b \ne a$。由于$b$保持直线$\mathbb{R}u$和$v \ne \pm u$，我们有$bu = -u$，因此$v$垂直于$u$。在基$u, v, u \times v$下，有$a = \operatorname{diag}(1, -1, -1)$和$b = \operatorname{diag}(-1, 1, -1)$。与$a$和$b$都可交换的旋转保持所有公共特征子空间，即三条轴。所以它在这个基下是对角矩阵，对角线元素为$\pm1$，并且$A$包含在由四个这样的、行列式为$1$的矩阵组成的群中。这个群是阿贝尔的，所以$A$等于它。

两种群都是极大的：对于$T_u$依据情况1的论证，以及对于四元群依据情况2的最后论证。
:::

::: solution exr:mtor-weyl-even
设$G = SO(2n + 1)$，并设$H = SO(2n)$，再设$T$为公共的极大圆。集合$T$在$G$中的正规化子中的元素，保持$T$所固定的向量的直线，即最后一条轴。所以它是分块矩阵，包含$h \in O(2n)$，以及一个项$\varepsilon = \det h = \pm1$。它恰好属于$H$当且仅当$\varepsilon = 1$。对于$T$中的元素，这一点成立，所以$\varepsilon$是从$G$的韦伊群到$\{\pm1\}$的同态。其核是$H$的韦伊群。

交换两个坐标平面等于两次交换基向量，因此$\varepsilon = 1$。改变一个角的符号由相应平面的反射实现，因此$\varepsilon = -1$。所以核由改变符号次数为偶数的置换组成，其阶为$2^{n-1}n!$。
:::

::: solution exr:mtor-trivial-weyl
设$G_0$为$G$的单位分量。它是紧致连通李群，且$T \subseteq G_0$是它的极大圆群。它的韦伊群包含在$N(T)/T$中，因此是平凡的。由@thm:mtor-weyl-roots的第3部分可知$G_0 = T$。单位分量是$G$的正规子群。所以$G = N(G_0) = N(T) = T$。
:::

::: solution exr:mtor-fixed-points
点$gT$恰好固定，当且仅当对所有$s \in T$都有$sgT = gT$。这意味着对所有$s$都有$g^{-1}sg \in T$，所以$g^{-1}Tg \subseteq T$。两者都是同维数的环面，所以相等，并且$g \in N(T)$。所以固定点是$|W|$个点$nT$。对于$SU(2)$和$S^2$，如同@ex:mtor-degree-two，$T$使球面绕轴$\mathbf{i}$旋转。固定点是$\mathbf{i}$和$-\mathbf{i}$。
:::

::: solution exr:mtor-order-two
由@cor:mtor-classes，我们寻找$T$中阶为$2$的元素，只计到$W$。在$SU(4)$中，它们是主对角线上各项为$\pm1$且不等于$I$的对角矩阵。行列式是$1$，所以取值$-1$的项数是$2$或$4$。$W$置换这些项。所以有两个共轭类，分别是$\operatorname{diag}(-1, -1, 1, 1)$的类和$-I$的类。

在$SO(5)$中，它们是满足$\theta_j \in \{0, \pi\}$、且不是两个角都为$0$的$R(\theta_1, \theta_2)$。角度的交换在$W$中。所以有两个共轭类，分别是$R(\pi, 0)$的类和$R(\pi, \pi)$的类。它们分别有两个和四个特征值，都等于$-1$。
:::

::: solution exr:mtor-full-rank
设$T'$是$H$的一个极大圆圈。它是$G$中的一个圆圈，维数为$\operatorname{rank} G$。它包含在维数相同的极大圆圈$G$中，因此也是$G$的一个极大圆圈。由@cor:mtor-center得$Z(G) \subseteq T' \subseteq H$。对于$G = SU(2)$和$H = \{I\}$，中心$\{\pm I\}$不在$H$中。
:::

::: solution exr:mtor-hunt
*第1部分。* 设$T = \exp\mathfrak{t}$（@prop:mtor-maximal），并设$H_0 \in \mathfrak{t}$使得$\exp H_0$是$T$的拓扑生成元。如果$[H_0, Y] = 0$，那么$\operatorname{Ad}(\exp H_0)Y = Y$。所以对所有$s \in T$都有$\operatorname{Ad}(s)Y = Y$，且$Y$与$\mathfrak{t}$可交换。由于$\mathfrak{t}$是极大的，$Y \in \mathfrak{t}$。

*第2部分。* 使用一个在$\operatorname{Ad}(G)$下不变的标量积。轨道是紧致的，因此存在一个最近点$X'$。轨道上所有点的长度相同，所以$\langle X', H_0 \rangle$是$\langle \cdot, H_0 \rangle$在轨道上的最大值。对于$Y \in \mathfrak{g}$，函数$s \mapsto \langle \operatorname{Ad}(\exp sY)X', H_0 \rangle$在$s = 0$处取得最大值。所以它在该点的导数是$0$：
$$ 0 = \langle [Y, X'], H_0 \rangle = -\langle [X', Y], H_0 \rangle = \langle Y, [X', H_0] \rangle . $$
这对所有 $Y$都成立，因此 $[X', H_0] = 0$。由第1部分得 $X' \in \mathfrak{t}$。

*第三部分.* 设$H'_0 \in \mathfrak{t}'$为第一部分中针对$\mathfrak{t}'$的量。由第二部分可知，存在某个$g \in G$满足$\operatorname{Ad}(g)H'_0 \in \mathfrak{t}$。因此，$\mathfrak{t}$中的每个元素都与$\operatorname{Ad}(g)H'_0$可交换。与之可交换的元素构成$\operatorname{Ad}(g)\mathfrak{t}'$。故有$\mathfrak{t} \subseteq \operatorname{Ad}(g)\mathfrak{t}'$。右边的空间是阿贝尔群，而$\mathfrak{t}$是最大的，因此二者相等。结合$\exp$，我们也可得到最大环面的情形。

这个证明不使用度数。它没有说明$G$中的每一个元素都位于一个环面内。要证明这一点，还需补充$\exp$是满射的条件。
:::

::: solution exr:mtor-generator-fixed
*第一部分.* 点$gT$被固定，当且仅当$g^{-1}tg \in T$成立。于是$t$的所有幂次，从而群$T$，都落在$gTg^{-1}$中。所以$g \in N(T)$，而固定点就是$|W|$中的$nT$个点。满足$X \in \mathfrak{m}$的曲线$n\exp(sX)T$趋于
$$ tn\exp(sX)T = nt'\exp(sX)T = n\exp\big( s\operatorname{Ad}(t')X \big)T , \qquad t' = n^{-1}tn . $$
所以在这个等同下，$df_t = \operatorname{Ad}(t')|_{\mathfrak{m}}$。由于$t'$是$T$的一个拓扑生成元，特征值是非实数，并且成对出现$\mu, \bar\mu$，这与@thm:mtor-conjugacy的证明相同。所以$\det(1 - df_t) = \prod|1 - \mu|^2 > 0$。

*第二部分.* 如果$x = hyh^{-1}$，那么$gT \mapsto hgT$将$f_y$的不动点映射到$f_x$的不动点。因此我们可以假设$x \in T$。点$gT$恰好是不动点当且仅当$x \in gTg^{-1}$。如果$x$是正则的，这意味着$gTg^{-1} = T$，并且有$|W|$个不动点。如果$x$是奇点，则$Z_G(x)$的恒等分量$K$大于$T$（@lem:mtor-regular）。对于$k \in K$，我们有$xkT = kxT = kT$。所以$K/T$的所有点都是不动点。这是一个正维度的流形，因此有无穷多个。
:::

::: solution exr:mtor-commutator
*没有固定向量。* 中心是有限的，所以$\mathfrak{z} = 0$，且根张成$i\mathfrak{t}^*$。因此$\alpha_1, \dots, \alpha_\ell$是$i\mathfrak{t}^*$的一组基，余根$\alpha_1^\vee, \dots, \alpha_\ell^\vee$是$i\mathfrak{t}$的一组基，因为$\alpha_j^\vee$是$H_{\alpha_j}$的倍数。设$wH = H$。由于$s_{\alpha_1}$是自身的逆元，$s_{\alpha_2} \cdots s_{\alpha_\ell}H = s_{\alpha_1}H$。从两边减去$H$。由@eq:mtor-coroot，左边变为$\alpha_2^\vee, \dots, \alpha_\ell^\vee$的线性组合，右边变为$-\alpha_1(H)\alpha_1^\vee$。余根线性无关，所以$\alpha_1(H) = 0$且$s_{\alpha_2} \cdots s_{\alpha_\ell}H = H$。重复这一过程，得到对所有$j$都有$\alpha_j(H) = 0$。因此$H = 0$。

*交换子.* 所以线性映射$w - 1$在$i\mathfrak{t}$上可逆，在$\mathfrak{t}$上也可逆。设$t = \exp Z$，其中$Z \in \mathfrak{t}$。存在$Y \in \mathfrak{t}$满足$wY - Y = Z$。令$w = nT$。则
$$ t = \exp(wY)\exp(-Y) = n\exp(Y)n^{-1}\exp(Y)^{-1} . $$
所以$T$中的每一个元素都是一个交换子。一个交换子的共轭仍然是一个交换子，且由@thm:mtor-conjugacy可知，$T$的共轭填满$G$。
:::

::: solution exr:mtor-maximal-rank
设$H$为这样的子群。$H$的一个极大环面是$G$的一个极大环面，如@exr:mtor-full-rank所述。经过共轭后，它是@ex:mtor-classical-tori中的环面$T$。$H$的复化李代数包含$\mathfrak{t}_{\mathbb{C}}$，且$\operatorname{Ad}(T)$保持它。因此，它等于$\mathfrak{t}_{\mathbb{C}}$与一组$\Psi \subseteq \Phi$中元素$\alpha$对应的$\mathfrak{g}_\alpha$之和。它在$\sigma$下不变，故$\Psi = -\Psi$。若$\alpha, \beta \in \Psi$且$\alpha + \beta \in \Phi$，则$\alpha + \beta \in \Psi$，因为$[\mathfrak{g}_\alpha, \mathfrak{g}_\beta] = \mathfrak{g}_{\alpha + \beta}$（@prop:rtsp-string，@prop:mtor-roots-a9）。连通群$H$由其李代数决定，因而也由$\Psi$决定。

*$SU(n)$.* 记作$j \sim k$，当$j = k$或$\theta_j - \theta_k \in \Psi$时。根据$\Psi$的两个性质，这是一个等价关系。经过坐标置换后，这些等价类是长度分别为$n_1, \dots, n_m$的区间。因此，$H$的李代数由$\mathfrak{su}(n)$中块大小分别为这些尺寸的矩阵组成。行列式为$1$的块矩阵群$S(U(n_1) \times \dots \times U(n_m))$具有这个李代数。它连通，因为它的每个元素都可在该群内经共轭化为$T$中的一个元素。因此$H$就是这个群。当$m = 1$时，它是$SU(n)$；当$m = n$时，它是$T$。

*$Sp(2)$.* 根是短根$\pm\theta_1 \pm \theta_2$和长根$\pm2\theta_1$，即$\pm2\theta_2$。先设$\Psi$不含短根。那么$\Psi$是空的，或含一对长根，或两对都有。我们可以交换这些角，所以第二种情形下它是$\pm2\theta_1$。现在设$\Psi$含一个短根。必要时改变$\theta_2$的符号后，它是$\pm(\theta_1 - \theta_2)$。如果$\Psi$还包含$\theta_1 + \theta_2$，那么和与差$2\theta_1$和$2\theta_2$都在$\Psi$中，所以$\Psi = \Phi$。如果它包含$2\theta_2$或$2\theta_1$，那么它包含$(\theta_1 - \theta_2) + 2\theta_2 = 2\theta_1 - (\theta_1 - \theta_2) = \theta_1 + \theta_2$，于是又有$\Psi = \Phi$。因此，在共轭意义下至多有五个群，而且它们全都存在：

| $\Psi$ | $H$ | $\dim H$ |
| --- | --- | --- |
| 空白 | $T = U(1) \times U(1)$ | $2$ |
| $\pm2\theta_1$ | $Sp(1) \times U(1)$ | $4$ |
| $\pm2\theta_1, \pm2\theta_2$ | $Sp(1) \times Sp(1)$ | $6$ |
| $\pm(\theta_1 - \theta_2)$ | $U(2)$，具有复数项的矩阵 | $4$ |
| $\Phi$ | $Sp(2)$ | $10$ |

这两个维数为$4$的群不同构。$Sp(1) \times U(1)$的中心是$\{\pm1\} \times U(1)$，它不连通，而$U(2)$的中心是一个圆。
:::

::: solution exr:mtor-random-angles
兰兰用`TestRandomAngles`对`examples/G12/tori`进行检验，其中使用了`haar.RandomOrthogonal`和`TorusForm`。对一个固定的随机种子，角度的平均值是$151.76^\circ$和$68.89^\circ$。为检验程序，我们使用迹$1 + 2\cos\theta_1 + 2\cos\theta_2$。它的平均值是$-0.0013$，其平方的平均值是$0.9982$。由第七章的理论，精确值是$0$和$1$，因为$\mathbb{C}^5$是不可约表示。

靠近边$\theta_2 = 0$和边$\theta_1 = \theta_2$的点很少。只有$10{,}000$个点中的$33$个满足$\theta_2 < 10^\circ$或$\theta_1 - \theta_2 < 10^\circ$。这条带状区域的面积占三角形面积的$1 - (\frac89)^2 \approx 21.0\,\%$。在这两条边上，$e^{\theta_2}$或$e^{\theta_1 - \theta_2}$等于$1$，所以这些点属于奇异类。由@prop:mtor-singular-codimension，奇异集在$G$中的余维是$3$。因此，距它小于$\varepsilon$的点的测度预计约为$\varepsilon^3$，而不是$\varepsilon$。

第三条边$\theta_1 = \pi$不属于这种类型。那里$e^{\theta_1} = -1$，该边的内部点是规则的。点趋近于它。第九章求出了精确的密度。它是某个常数乘以$(\cos\theta_1 - \cos\theta_2)^2(1 - \cos\theta_1)(1 - \cos\theta_2)$。
:::

::: solution exr:mtor-lean
设$t = gsg^{-1}$，并设$C$是$s$在$G$中的中心化子。由于$P$是阿贝尔的，且包含$s$和$t$，所以$P$和$g^{-1}Pg$都在$C$中。它们是$G$的 Sylow 子群，因而也是$C$的 Sylow 子群。由$C$中的 Sylow 定理，存在$h \in C$使得$h(g^{-1}Pg)h^{-1} = P$。令$n = gh^{-1}$。则$nPn^{-1} = P$且$nsn^{-1} = gsg^{-1} = t$。在@prop:mtor-conjugate-in-t中，极大环面起 Sylow 子群的作用，而@thm:mtor-conjugacy起 Sylow 定理的作用。

Mathlib 将此结果作为引理给出，其中$g^{-1}sg$代替了$gsg^{-1}$。

```lean
import Mathlib.GroupTheory.Transfer

example {G : Type*} [Group G] [Finite G] {p : ℕ} [Fact p.Prime] (P : Sylow p G)
    (hP : ∀ a ∈ P, ∀ b ∈ P, a * b = b * a) (s t g : G) (hs : s ∈ P) (ht : t ∈ P)
    (h : t = g * s * g⁻¹) :
    ∃ n ∈ Subgroup.normalizer (P : Set G), t = n * s * n⁻¹ := by
  have hC : IsMulCommutative (P : Subgroup G) :=
    ⟨⟨fun a b => Subtype.ext (hP a a.2 b b.2)⟩⟩
  obtain ⟨n, hn, e⟩ := P.conj_eq_normalizer_conj_of_mem s g⁻¹ hs (by simpa [← h] using ht)
  exact ⟨n⁻¹, inv_mem hn, by simpa [h] using e⟩
```
:::
