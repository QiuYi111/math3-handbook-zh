---
title: 答案与解法
---

## 自我检测

::: answer chk:cpsr-opening
1. 维数是$256 - 64 = 192$。
2. 所有以$\{65, \dots, 256\}$为支撑的向量，其数据都是$0$。
3. 公式$w = A^* (AA^*)^{-1} y$表明$w = A^* v$对某个$v$成立。若$Ah = 0$，则$\langle w, h \rangle = \langle v, Ah \rangle = 0$。
:::

::: answer chk:cpsr-null-space
1. 对于矩阵$(a \ \ b) \ne 0$，其零空间包含$(b, -a)$。它的两项中至少有一项不小于 1-范数的一半。对于矩阵$0$，零空间包含$e_1$。
2. 假设$Ah = 0$带有$h \ne 0$且至多有$2k$个非零项。最大的$k$个项至少包含1-范数的一半，这与性质相矛盾。因此任意$2k$列都是线性无关的。
3. 最大的$k$项之和是$k$，1-范数的一半是$\frac52$。因此该性质对$k = 1$和$k = 2$成立。
:::

::: answer chk:cpsr-isometry
1. 平方范数分别为 $1$、$1$ 和 $\frac14$，因此 $\delta_1 = \frac34$。
2. 它们都乘以$c^2$。零空间保持不变，零空间性质也保持不变。
3. 差异是$2k$-稀疏的，因此$\lVert x - z \rVert \le \frac{0.01}{\sqrt{0.9}} = 0.0105$。
:::

::: answer chk:cpsr-exact
1. 在两个位置上。没有其他一组$k$索引的1-范数更大，且$S_1$中的各项至多等于$S_0$中各项的平均值。
2. 这里 $k = 1$。基追踪能恢复每一个只有一个非零分量的向量。
3. 这个上界是$\lVert h_{S_0} \rVert_1 \le \lVert h \rVert_1$。这对每一个向量都成立。
:::

::: answer chk:cpsr-stable
1. 步骤2利用了$z$具有最小的 1-范数。步骤3只用到$z$满足约束条件。由前面步骤的结果，步骤1和步骤4对每一个$z$都成立。
2. 第二项变成原来的十倍大。如果$\varepsilon$太小，那么$x$可能不满足约束，此时定理给不出任何结论。
3. 我们有$\sigma_{25}(x)_1 = 75$，所以该项为$4.1877 \cdot \frac{75}{5} = 62.8$。这大于$\lVert x \rVert = 10$，因此这个界在这里给不出有用的结论。
:::

::: answer chk:cpsr-random
1. $A$的各项相互独立，均值为$0$，方差为$\frac1m$。因此$Ax$的每一项均值为$0$，方差为$\frac1m \lVert x \rVert^2$，共有$m$项。
2. 它增长了$24 \cdot 9 \cdot \log 10^4 = 1989.4$。
3. 数据是$x_1, \dots, x_m$。所有以$\{m + 1, \dots, N\}$为支撑的向量都给出数据$0$，因而丢失了。
:::

::: answer chk:cpsr-lower
1. 该假设用于差异 $x_i - x_j$。它们最多有 $2k$ 个非零项。
2. 数据是$4, 12, 36$。因此$H_1 = (4)$，而$H_2 = \begin{pmatrix} 4 & 12 \\ 12 & 36 \end{pmatrix}$的行列式是$0$。
3. 两个就够。第一个是$x_i$，商$\frac{y_1}{y_0} = t_i$给出位置。
:::

::: answer chk:cpsr-algorithms
1. 第一步对$y = Ax$得到$H_k(A^{\mathsf T} y) = H_k(x) = x$。
2. 每一步至多把误差乘以$0.2$，于是$0.2^9 = 5.1 \cdot 10^{-7}$。因此$9$步就够了。
3. 不加这个频率，就可以给$g$加上一个常数。其他数据和总变差不改变。
:::

::: answer chk:cpsr-link-c5
1. 有$\frac{n(n-1)}{2}$对点，也就有同样多的差。
2. 它是$5 \cdot 1995 = 9975$，约占$10^6$项的$1$%。
3. 一个波$x_n = e^{2\pi i jn/N}$。除一个之外，它的傅里叶系数都是$0$，所以只有测出这个系数，我们才能了解它。这个波不稀疏。
:::

## 解答

::: solution exr:cpsr-line
我们有$|x_1| + |x_2| \ge \frac12 |x_1 + 2x_2| = 1$，等号仅当$x_1 = 0$时成立。因此解是$(0, 1)$。同理，$(0, a)$是其数据$2a$的唯一解。向量$(a, 0)$满足$a \ne 0$，但它没有被恢复，因为$(0, \frac a2)$具有相同的数据，而 1-范数更小。
:::

::: solution exr:cpsr-delta-one
平方范数是$1$和$1.21$，因此$\delta_1 = 0.21$。除以$d$后，它们分别是$\frac{1}{d^2}$和$\frac{1.21}{d^2}$。从$1$出发的最大距离在$1 - \frac{1}{d^2} = \frac{1.21}{d^2} - 1$时最小。由此得到$d^2 = 1.105$和$d = 1.0512$。于是$\delta_1 = \frac{0.21}{2.21} = 0.095$。
:::

::: solution exr:cpsr-supports
这个数是$\binom{256}{8} = 409\,663\,695\,276\,000$。每秒做一百万次测试需要$4.1 \cdot 10^8$秒，即$13$年。
:::

::: solution exr:cpsr-net-count
这个界是$9^2 = 81$。对于$n$个等距点，圆上最差的点位于两个相邻点的正中间。它与这两个点的夹角是$\frac\pi n$，距离是$2 \sin \frac{\pi}{2n}$。当$n = 12$时这个值是$0.261$，当$n = 13$时是$0.241 < \frac14$。因此$13$个点就够了。
:::

::: solution exr:cpsr-coherence
设$x$是$k$-稀疏的。由于$\lVert a_i \rVert = 1$，
$$ \big| \lVert Ax \rVert^2 - \lVert x \rVert^2 \big| = \Big| \sum_{i \ne j} \overline{x_i} x_j \langle a_i, a_j \rangle \Big| \le \mu \sum_{i \ne j} |x_i| |x_j| = \mu \Big( \Big( \sum_i |x_i| \Big)^2 - \sum_i |x_i|^2 \Big) . $$
由柯西-施瓦茨不等式$\big( \sum_i |x_i| \big)^2 \le k \lVert x \rVert^2$，因为非零项至多有$k$项。所以右边至多为$(k - 1) \mu \lVert x \rVert^2$。

对于$S = \{i, j\}$，矩阵$A_S^* A_S$的对角线元素为$1$，其余元素为$\langle a_i, a_j \rangle$及其共轭。它的特征值是$1 \pm |\langle a_i, a_j \rangle|$。所有点对从$1$出发的最大距离是$\mu$，因此$\delta_2 = \mu$。
:::

::: solution exr:cpsr-disjoint
对于$u = 0$或$v = 0$，两边都是$0$。把$u$或$v$乘以一个数时，两边缩放相同，所以设$\lVert u \rVert = \lVert v \rVert = 1$。向量$u + v$和$u - v$的支撑合在一个至多含$t$个元素的集合中。当$\mathbb{K} = \mathbb{R}$时，由@eq:cpsr-isometry得
$$ 4 \langle Au, Av \rangle = \lVert A(u+v) \rVert^2 - \lVert A(u-v) \rVert^2 \le (1 + \delta_t) \lVert u + v \rVert^2 - (1 - \delta_t) \lVert u - v \rVert^2 . $$
右边是$4 \langle u, v \rangle + \delta_t (\lVert u + v \rVert^2 + \lVert u - v \rVert^2) = 4 \langle u, v \rangle + 4 \delta_t$。下界$4 \langle u, v \rangle - 4\delta_t$的推导方式相同。

对于$\mathbb{K} = \mathbb{C}$，同样的计算对乘积的实部成立。取$c \in \mathbb{C}$，满足$|c| = 1$，使$c \big( \langle Au, Av \rangle - \langle u, v \rangle \big)$为实数且不小于$0$。我们可以把$c$乘进两个向量之一，这不改变它的范数，也不改变它的支撑。于是这个数等于它的实部，因而至多为$\delta_t$。

如果支撑互不相交，则$\langle u, v \rangle = 0$。
:::

::: solution exr:cpsr-net
设$q_1, \dots, q_n$是单位球面上距离至少为$\rho$的一些点。以它们为中心、半径为$\frac\rho2$的开球互不相交，并且都在以$0$为中心、半径为$1 + \frac\rho2$的球内。在$\mathbb{R}^s$中，体积随半径的$s$次方增长，因此$n \big( \frac\rho2 \big)^s \le \big( 1 + \frac\rho2 \big)^s$。所以$n \le \big( 1 + \frac2\rho \big)^s$。

因此可能的个数$n$是有界的，我们可以取$Q$，使$n$尽可能大。如果球面上某点到$Q$的所有点距离都至少为$\rho$，就可以把它加入$Q$。这与$n$的选取矛盾，而只有在这里我们才用到这一选取。
:::

::: solution exr:cpsr-injective
设$x$和$z$是$k$-稀疏的，且满足$Ax = Az$。则$x - z$是$2k$-稀疏的，并且$(1 - \delta_{2k}) \lVert x - z \rVert^2 \le \lVert A(x - z) \rVert^2 = 0$。因此$x = z$。

假设有$2k$列线性相关。则存在$h \ne 0$，使$Ah = 0$且至多有$2k$个非零项。记$h = x - z$，其中$x$取其中至多$k$个项，$-z$取其余各项。因此$x \ne z$是$k$-稀疏的，且数据相同。反之，若$x \ne z$是$k$-稀疏的且$Ax = Az$，则由$x - z$可知某$2k$列线性相关。$\mathbb{K}^m$中线性无关的向量至多有$m$个，所以$2k \le m$。
:::

::: solution exr:cpsr-prony-hand
这个方程组是$3c_0 + 5c_1 = -9$和$5c_0 + 9c_1 = -17$，解为$c_0 = 2$，$c_1 = -3$。多项式$z^2 - 3z + 2$的零点是$1$和$2$。由$w_1 + w_2 = 3$和$w_1 + 2w_2 = 5$得$w_1 = 1$和$w_2 = 2$。所以$y_j = 1 + 2 \cdot 2^j$，下一个数是$y_4 = 33$。递推给出同样的结果：$y_4 = 3 \cdot 17 - 2 \cdot 9 = 33$。
:::

::: solution exr:cpsr-large-constant
取矩阵@ex:cpsr-tetrahedron除以$4$。它的零空间由$(1, 1, 1, 1)$张成，因此它具有阶数为$1$的零空间性质。两列的矩阵，其特征值是$\frac{1}{16} \cdot \frac23 = \frac{1}{24}$和$\frac{1}{16} \cdot \frac43 = \frac{1}{12}$。所以$\delta_2 = \frac{23}{24}$。

该定理说明，小的常数足以实现恢复。它并没有说该常数是必需的。零空间性质与$A$的尺度无关，而$\delta_2$与尺度有关。
:::

::: solution exr:cpsr-quotient
集合$\{z : Az = w\}$是非空闭集，我们只需看它在某个球内的部分。因此最小值存在。只有当允许$z = 0$时，最小值才是$0$，这意味着$w = 0$。

对于$c \ne 0$，像为$cw$的向量就是满足$Az = w$的向量$cz$，所以$\lVert cw \rVert_A = |c| \lVert w \rVert_A$。设$z$和$z'$分别是$w$和$w'$的 1-范数最小的向量。则$A(z + z') = w + w'$，所以$\lVert w + w' \rVert_A \le \lVert z + z' \rVert_1 \le \lVert w \rVert_A + \lVert w' \rVert_A$。
:::

::: solution exr:cpsr-concentration
1. 对于$\lambda < \frac12$，我们代入$u = \sqrt{1 - 2\lambda} \, g$：
$$ \mathbb{E} e^{\lambda g^2} = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{-(1 - 2\lambda) g^2/2} \, dg = (1 - 2\lambda)^{-1/2} . $$

2. 我们有$\lVert Ax \rVert^2 = \frac1m \sum_{i=1}^m g_i^2$，其中$g_i$是相互独立的标准正态变量。由@thm:chernoff-bound，取$0 < \lambda < \frac12$，
$$ \mathbb{P}( \lVert Ax \rVert^2 \ge 1 + t ) \le \big( e^{-\lambda (1 + t)} (1 - 2\lambda)^{-1/2} \big)^m . $$
对于$\lambda = \frac{t}{2(1+t)}$，我们有$1 - 2\lambda = \frac{1}{1+t}$，右边是$\exp\big( -\frac m2 (t - \log(1 + t)) \big)$。由于在$0 < t < 1$上有$\log(1 + t) \le t - \frac{t^2}{2} + \frac{t^3}{3}$，因此它至多为$\exp\big( -m \big( \frac{t^2}{4} - \frac{t^3}{6} \big) \big)$。

3. 我们对变量$-g_i^2$应用同样的界。对于$\lambda > 0$，
$$ \mathbb{P}( \lVert Ax \rVert^2 \le 1 - t ) \le \big( e^{\lambda (1 - t)} (1 + 2\lambda)^{-1/2} \big)^m . $$
对于$\lambda = \frac{t}{2(1 - t)}$我们有$1 + 2\lambda = \frac{1}{1 - t}$，右边是$\exp\big( \frac m2 (t + \log(1 - t)) \big)$。由于$\log(1 - t) \le -t - \frac{t^2}{2}$，它最多为$e^{-m t^2/4}$。

两个界之和至多为@eq:cpsr-concentration的右边。
:::

::: solution exr:cpsr-prony
设$s_1, \dots, s_r$为$t_i$的数，并满足$x_i \ne 0$，设$w_1, \dots, w_r$为$x_i$的值。设$V_n$为$n \times r$矩阵，其元素$s_l^{\,i}$对应$0 \le i < n$，并设$D$的对角线为$w_1, \dots, w_r$。$V_n D V_n^{\mathsf T}$在$(i, j)$处的元素是$\sum_l w_l s_l^{\,i+j} = y_{i+j}$，所以$H_n = V_n D V_n^{\mathsf T}$。

1. 矩阵$V_r$是由互不相同的数构成的方阵范德蒙德矩阵，因此可逆（@prop:itp-vandermonde-det）。故$H_r$是三个可逆矩阵的乘积。当$n > r$时，$H_n$的秩至多为$r < n$。

2. 由于$H_r$可逆，该方程组恰有一个解。由@eq:cpsr-recurrence可知，$\prod_l (z - s_l)$的系数构成这个解。所以$p$就是该多项式，它的零点是$s_1, \dots, s_r$。

这$2k$个数确定$r$为使$H_n$可逆的最大$n \le k$。若不存在这样的数，则$x = 0$。它们确定$s_1, \dots, s_r$为$p$的零点，从而确定支撑集。前$r$个数构成方程组$V_r w = (y_0, \dots, y_{r-1})$，它有一个解。
:::

::: solution exr:cpsr-signs
1. 我们展开各幂次。乘积$\varepsilon_1^{a_1} \cdots \varepsilon_N^{a_N}$的均值，若某个$a_j$为奇数则为$0$，否则为$1$。对于独立的正态变量$g_j$，若某个$a_j$为奇数，其均值也为$0$；否则它是若干偶阶矩的乘积，每个至少为$1$，因为$\mathbb{E} g_j^{2a} \ge (\mathbb{E} g_j^2)^a = 1$。两个幂次中的乘积含有相同的因子$\frac{(2q)!}{a_1! \cdots a_N!} x_1^{a_1} \cdots x_N^{a_N}$，当所有$a_j$均为偶数时，这些因子至少为$0$。所以$\mathbb{E} Z^{2q} \le \mathbb{E} g^{2q}$。

   我们乘以$\frac{\lambda^q}{q!}$，并对$q$求和。当$0 \le \lambda < \frac12$时，这得到$\mathbb{E} e^{\lambda Z^2} \le (1 - 2\lambda)^{-1/2}$。现在$\lVert Ax \rVert^2$是$m$个独立的$Z^2$的副本的均值，而@exr:cpsr-concentration的第2部分给出上尾概率$\exp\big( -m \big( \frac{t^2}{4} - \frac{t^3}{6} \big) \big)$。当$t \le \frac12$时，我们有$\frac{t^3}{6} \le \frac{t^2}{12}$，因此指数至多为$-\frac{m t^2}{6}$。

2. 我们有$\mathbb{E} Z^2 = 1$和$\mathbb{E} Z^4 \le \mathbb{E} g^4 = 3$。所以当$\lambda \ge 0$时
$$ \mathbb{E} e^{-\lambda Z^2} \le 1 - \lambda + \tfrac32 \lambda^2 \le e^{-\lambda + 3\lambda^2/2} . $$
   由@thm:chernoff-bound用于$-Z^2$，$\lVert Ax \rVert^2 \le 1 - t$的概率至多为$\exp\big( m (\lambda (1 - t) - \lambda + \frac32 \lambda^2) \big)$。当$\lambda = \frac t3$时，指数为$m \big( -\frac{t^2}{3} + \frac{t^2}{6} \big) = -\frac{m t^2}{6}$。
:::

::: solution exr:cpsr-stable-exact
设$x$是$k$-稀疏的，并设$z$是$y = Ax$的一个基追踪解。它满足@eq:cpsr-noisy，其中$\varepsilon = 0$，且$\sigma_k(x)_1 = 0$。所以由@eq:cpsr-stable可得$\lVert z - x \rVert \le 0$。由@thm:cpsr-null-space可知，该矩阵具有阶为$k$的零空间性质。

现在设$A$具有这个性质。若零空间为$\{0\}$，则$z = x$。否则，当我们缩放$h$时，这个商不变，并且它在零空间的单位向量上连续。因此它有最大值，并且$\gamma < 1$。设$S$包含$x$中最大的$k$个元素，并设$h = z - x$。@thm:cpsr-stable-recovery证明中的第2步在这里成立，并给出
$$ \lVert h_{S^c} \rVert_1 \le \lVert h_S \rVert_1 + 2 \sigma_k(x)_1 \le \gamma \lVert h_{S^c} \rVert_1 + 2 \sigma_k(x)_1 . $$
所以$\lVert h_{S^c} \rVert_1 \le \frac{2}{1 - \gamma} \sigma_k(x)_1$，而$\lVert h \rVert_1 \le (1 + \gamma) \lVert h_{S^c} \rVert_1$就是所要证明的命题。
:::

::: solution exr:cpsr-double
设$x$是$2k$-稀疏的。我们把它分成$x = x_1 + x_2 + x_3 + x_4$，各部分支撑集互不相交，且每部分至多有$\frac k2$个元素。对于所有$i, j$，$x_i$与$x_j$的支撑集合起来至多有$k$个元素。由@lem:cpsr-disjoint，
$$ \big| \lVert Ax \rVert^2 - \lVert x \rVert^2 \big| \le \sum_{i,j=1}^{4} |\langle Ax_i, Ax_j \rangle - \langle x_i, x_j \rangle| \le \delta_k \Big( \sum_{i=1}^{4} \lVert x_i \rVert \Big)^2 \le 4 \delta_k \sum_{i=1}^{4} \lVert x_i \rVert^2 . $$
最后一个和是 $\lVert x \rVert^2$。
:::

::: solution exr:cpsr-fourier
1. $A^* A$在$(n, p)$处的元素为$\frac1m \sum_{l=1}^{m} e^{2\pi i j_l (n - p)/N}$。每一项的均值为$\frac1N \sum_{j=0}^{N-1} e^{2\pi i j(n-p)/N}$，当$n = p$时为$1$，否则为$0$。当$n = p$时，所有项都是$1$，所以每列的平方范数为$1$。

2. 当$n \ne p$时，乘积$\langle a_n, a_p \rangle$是单位圆上$m$个独立数的均值，其期望为$0$。其实部位于$[-1, 1]$内。所以 Hoeffding 不等式把实部绝对值至少为$s$的概率界定为$2 e^{-m s^2/2}$，虚部同理。若$|\langle a_n, a_p \rangle| \ge \tau$，则实部或虚部中有一个的绝对值至少为$\frac{\tau}{\sqrt2}$。这种情况发生的概率至多为$4 e^{-m \tau^2/4}$。

   对数对少于$\frac{N^2}{2}$对。由并集界，$\mu < \tau$不成立的概率至多为$2 N^2 e^{-m\tau^2/4}$。当$\tau = \frac\delta k$且$m \ge 4 k^2 \delta^{-2} \log \frac{2N^2}{\eta}$时，这一概率至多为$\eta$。若$\mu < \frac\delta k$，则由@prop:cpsr-coherence可得$\delta_k \le (k - 1) \mu < \delta$。

3. 一份好的报告会说明三点。第一，$\delta_k$是$m$个独立随机矩阵之和的大小，用最坏的$k$列集合来衡量。第二，作者把这个和与一个带有额外随机符号的矩阵之和作比较，并用多种大小的网来界定它，而不只是一种。第三，这些网的大小用到了傅里叶矩阵的所有元素大小相同这一点。
:::

::: solution exr:cpsr-polytopes
1. 用@exr:cpsr-quotient的记号，$AC$是$A$的像上的范数$\lVert \cdot \rVert_A$的单位球。它上面的点$w$是边界点，当且仅当$\lVert w \rVert_A = 1$。对于满足$\lVert x \rVert_1 = 1$的$w = Ax$，这说明$Az = Ax$的任何解的1-范数都不小于$x$。

2. $C$的一个有$k$个顶点的面由它的顶点$\sigma_i e_i$、$i \in S$给出，其中$|S| = k$，符号为$\sigma_i$。所以这样的面共有$2^k \binom Nk$个，每个面由一个支撑集和一个符号模式这一对确定。

   设$F$是这样的一个面，设$x$是$F$中不位于任何更小面上的点。先假设$x$能恢复。由第 1 部分，$Ax$是$AC$的边界点。设$G$是$AC$中包含它的最小面。$C$中像落在$G$里的点构成$C$的一个面$F'$，并且$F \subseteq F'$。若$F' \ne F$，则$Ax$也是$F'$中一个点的像，这个点不位于$F'$的任何更小面上，而且这个点不是$x$。它的 1-范数为$1$，所以$x$不是唯一的解。因此$F' = F$，$AF = G$。

   反过来，设$AF$是$AC$的一个面，并设$F$包含$C$中像在$AF$里的所有点。那么，对于$Ax$的基追踪问题，它的每个解$z$都在$F$中，所以它的支撑集在$S$内。$AC$的真面位于一个不经过$0$的超平面上。所以，由假设$k \le m$，$A_S$的列线性无关，且$z = x$。

   每个有$k$个顶点的$AC$的真面$G$都以这种方式产生。$C$中像在$G$里的点构成一个面，由假设，它的顶点的像线性无关。所以它也有$k$个顶点。因此，被恢复出的对对应于$AC$中有$k$个顶点的真面，而比例就是这些面的个数除以$2^k \binom Nk$。

3. 一份好的报告会说明如何数出$C$的随机投影的面。丢失的面的期望个数是若干角度乘积的和。当$k$、$m$、$N$按固定比例变化时，每一项都在$N$中呈指数增长或衰减。边界是最大指数等于$0$的那条曲线。
:::

::: solution exr:cpsr-sharp
1. 由于$\lVert h \rVert = 1$，$P$是到与$h$正交的向量上的投影。所以$A$的零空间由$h$张成，也由$h' = (2, 1, 1)$张成。向量$e_1 - \frac12 h' = (0, -\frac12, -\frac12)$与$e_1$具有相同的数据和相同的1-范数。

2. 由$P^2 = P$得到$P_S^{\mathsf T} P_S = I - h_S h_S^{\mathsf T}$，其中$h_S$是$h$中属于$S$的元素组成的向量。特征值为$1$和$1 - \lVert h_S \rVert^2$。若$S$包含第一个下标，则为$\lVert h_S \rVert^2 = \frac56$，否则为$\frac13$。所以最小特征值是$\frac16$，最大的是$1$。对于$A = cP$，它们是$\frac{c^2}{6}$和$c^2$。离$1$较远的距离在$c^2 - 1 = 1 - \frac{c^2}{6}$时最小，所以$c^2 = \frac{12}{7}$，且$\delta_2 = \frac57 = 0.714$。

3. 一份好的报告说明，同样的构造对更高维的向量$h$也成立。它有$k$个相等的较大分量和许多相等的较小分量，两部分的1-范数相同。选取这两种大小的比例，可以使常数$\delta_{2k}$任意接近$\frac{1}{\sqrt2}$。
:::

::: solution exr:cpsr-compute
测验`TestHalf`在`examples/C6/sensing/sensing_test.go`中运行实验。表格给出了返回最小偶数$m$的$200$向量的数量，且该数量至少为$100$，以及前一个偶数的情况。

| $k$ | $m$ | 找到 | $m - 2$ | 找到 | $k \log \frac{eN}{k}$ |
| --- | --- | --- | --- | --- | --- |
| $4$ | $22$ | $101$ | $20$ | $76$ | $20.6$ |
| $8$ | $38$ | $124$ | $36$ | $92$ | $35.7$ |
| $16$ | $60$ | $106$ | $58$ | $72$ | $60.4$ |

公式在所有三种情况下与实验的差距都在$3$以内。当$k$加倍时，$m$的增长倍率小于$2$，因为对数会下降。
:::

::: solution exr:cpsr-lean
Mathlib 知道范德蒙德矩阵的行列式何时不为$0$。

```lean
import Mathlib

example (t : Fin 4 → ℝ) (ht : Function.Injective t) :
    (Matrix.of fun i j : Fin 4 => t i ^ (j : ℕ)).det ≠ 0 :=
  Matrix.det_vandermonde_ne_zero_iff.mpr ht
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。

所以$(1, t_i, t_i^2, t_i^3)$的任意$4$列都线性无关。由@exr:cpsr-injective可知，不同的$2$-稀疏向量有不同的数据；由@prop:cpsr-prony可知，Prony 方法可以从这$4$个数中找出它们。
:::
