---
title: 答案与解法
---

## 自我检测

::: answer chk:sutw-opening
1. 迹是$3$，所以该形式为$(x^2 + y^2 + z^2) + (2x^2 - y^2 - z^2 + 2xy)$。
2. 矩阵是$\operatorname{diag}(1, 1, -2)$。一个旋转恰好保持这个形式不变，当且仅当它保持$-2$的特征子空间，即$z$轴。它们是绕$z$轴的转动，以及绕平面$z = 0$中各个轴转过$180^\circ$的转动。
3. 是的。直线$x^2 + y^2 - 2z^2$、由$xz$和$yz$张成的空间，以及由$x^2 - y^2$和$xy$张成的空间，在绕$z$轴的转动下都不变。
:::

::: answer chk:sutw-representations
1. 转动的特征值是$1$、$e^{i\theta}$和$e^{-i\theta}$。所以$\chi_V = 1 + 2\cos\theta$和$\chi_{V \otimes V} = (1 + 2\cos\theta)^2$。
2. $\varphi \otimes w$对应线性映射$A(v) = \varphi(v)w$。由于$V$是有限维的，这给出了$V^* \otimes W$与线性映射空间之间的同构。张量$g\varphi \otimes gw$映到$v \mapsto \varphi(g^{-1}v)gw = (gAg^{-1})(v)$。
3. 一个$G$-映射是$2 \times 2$个$G$-映射$V \to V$构成的矩阵。由@prop:sutw-schur，每一个都是一个数。所以维数是$4$。
:::

::: answer chk:sutw-irreducible
1. $V_m$，其中$m = 2l$为偶数。维数是$2l + 1 = 1, 3, 5, \dots$。
2. 权重是$3, 1, -1, -3$。由@eq:sutw-ladder，$Fp_0 = \sqrt3\,p_1$且$Ep_1 = \sqrt3\,p_0$，所以$EFp_0 = 3p_0$。
3. 对于$m = 0$，是。对于$m \ge 1$，否：$d(t)$把$z_2^m$映到$e^{imt}z_2^m$，而当$t > 0$较小时，这不是实多项式。
:::

::: answer chk:sutw-characters
1. 由@eq:sutw-character-so3，$\chi_4 = 1 + 2\cos\theta + 2\cos 2\theta$。这些值是$1 + 0 - 2 = -1$、$1 - 1 - 1 = -1$和$1 - 2 + 2 = 1$。
2. $4\cos^2 t = e^{2it} + 2 + e^{-2it}$，所以$n_2 = 1$和$n_0 = 2$。由@eq:sutw-count可知$V_2 \oplus V_0$，这也等于$V_1 \otimes V_1$。
3. 否。$F(d(t)) = e^{3it} + e^{-3it}$。这是$\chi_3 - \chi_1$，而$\chi_m$线性无关。特征标不可能有负的重数。
:::

::: answer chk:sutw-clebsch-gordan
1. $V_6 \oplus V_4 \oplus V_2$，维数为$7 + 5 + 3 = 15 = 5 \cdot 3$。
2. $\Omega P = 2z_1 \cdot 2w_2 = 4z_1w_2$，所以$T_1P = 4z_1z_2$。又因$\Omega(4z_1w_2) = 4$，所以$T_2P = 4$。
3. 最后一部分是$V_{|m-n|}$，所以当且仅当$m = n$时它会出现。
:::

::: answer chk:sutw-harmonics
1. $\frac12 \cdot 5 \cdot 6 = 15 = 9 + 5 + 1$，分别对应$\mathcal{H}_4$、$|v|^2\mathcal{H}_2$和$|v|^4\mathcal{H}_0$。
2. $L(x^2) = 2$ 和 $L|v|^2 = 6$。所以 $x^2 = \big( x^2 - \frac13|v|^2 \big) + \frac13|v|^2$。
3. 是的，相差一个因子，因为权重$0$在$V_8$中出现一次。它是$35z^4 - 30z^2|v|^2 + 3|v|^4$。在球面上，这是函数$f_4$的@ex:sutw-sum，相差一个因子。
:::

::: answer chk:sutw-wigner
1. 对于$m = 2$和$j = k = 1$，根是$1$。各项为$s = 0$乘以$\cos^2\frac\beta2$，以及$s = 1$乘以$-\sin^2\frac\beta2$。和为$\cos\beta = P_1(\cos\beta)$。
2. 在$\beta = 0$处，矩阵是单位矩阵。在$\beta = \pi$处，有$\cos\frac\beta2 = 0$，所以只剩下满足$m - k + j = 2s$的项。由$s \le j$和$s \le m - k$，这需要$s = j = m - k$。所以满足$j + k = m$的元素不是$0$，而是$(-1)^k$。
3. 它是迹$\sum_j D^m_{jj}(g)$。对于$m = 4$，@eq:sutw-ninety中矩阵的迹是$\frac14 - \frac12 - \frac12 - \frac12 + \frac14 = -1$，且$1 + 2\cos 90^\circ + 2\cos 180^\circ = -1$。
:::

::: answer chk:sutw-types
1. 维度$4$是$V_3$，属于四元数型。维度$5$是$V_4$，属于实型。
2. 是的。令$K(v, w) = (-Jw, Jv)$作用于$V \oplus V$。则$K$是反线性的，与$G$交换，且$K^2(v, w) = (-J^2v, -J^2w) = (v, w)$。如@prop:sutw-structure的证明中一样，满足$K(v, w) = (v, w)$的向量构成一个实空间，$G$保持这个空间不变，它的一组基也是$V \oplus V$的一组基。
3. $\mathbb{C}$上的双线性型是$b(v, w) = cvw$，而$g$把它乘以$e^{2ikt}$。所以当$k = 0$时类型是实的，当$k \ne 0$时类型是复的。
:::

::: answer chk:sutw-computing
1. 对于$n = 1$我们有$x = D_{00} = 1$，且四个根都是$1$。所以$D^1(g) = \begin{pmatrix} a & b \\ -\bar b & \bar a \end{pmatrix} = g$。
2. 由@eq:sutw-highest、$\sqrt{1 \cdot 2}\,c_1 = -\sqrt{2 \cdot 1}\,c_0$和$\sqrt{2 \cdot 1}\,c_2 = -\sqrt{1 \cdot 2}\,c_1$可知。所以$q_0 = \frac{1}{\sqrt3}(p_0 \otimes p_2 - p_1 \otimes p_1 + p_2 \otimes p_0)$。
3. 将所有$r$的系数填入一个具有$(a + 1)(b + 1)$行的方阵中。检验其各行是否正交归一。行数即为维度，因此这些向量构成一组基。
:::

::: answer chk:sutw-link-a8
1. $V_4$的权重给出因子$e^{ik\theta}$，其中$k = 2, 1, 0, -1, -2$。在$90^\circ$的倍数处，$k = 2$和$k = -2$的对应特征值相等。因此共有五个维数为$1$的部分：平凡部分，对应$k = 1$和$k = -1$的部分，以及对应$k = 2$的部分（出现两次）。
2. 这一行是$11, 1, -1, -1$，$\chi^2$的平均值为$\frac{1}{24}(121 + 6 + 8 + 9) = 6$。作为平方和，$6$等于$4 + 1 + 1$或六倍的$1$。该群只有$5$个共轭类，因此有$5$个不可约表示。所以$V_{10}$有$2 + 1 + 1 = 4$个部分，其中两部分同构。
3. 数值在$13$处为$0^\circ$，在$1 + 2\cos 72^\circ$处为$72^\circ$，在$1 + 2\cos 144^\circ$处为$144^\circ$，在$1$处为$120^\circ$和$180^\circ$。由于$\cos 72^\circ + \cos 144^\circ = -\frac12$，平均值是$\frac{1}{60}(13 + 12 \cdot 1 + 20 + 15) = 1$。
:::

## 练习题

::: solution exr:sutw-small-products
$V_2 \otimes V_2 = V_4 \oplus V_2 \oplus V_0$，以及$9 = 5 + 3 + 1$。而第二个乘积为$V_1 \otimes V_1 = V_2 \oplus V_0$，并且
$$ (V_2 \oplus V_0) \otimes V_1 = V_3 \oplus V_1 \oplus V_1 , \qquad 8 = 4 + 2 + 2 . $$
:::

::: solution exr:sutw-character-value
$\chi_3 = \sin\pi/\sin\frac\pi4 = 0$。由权重$3, 1, -1, -3$得$2\cos\frac{3\pi}4 + 2\cos\frac\pi4 = -\sqrt2 + \sqrt2 = 0$。元素$d(\pi/4)$映为旋转$90^\circ$。
:::

::: solution exr:sutw-descend
正是具有偶数$m$（@thm:sutw-irreducible）的$V_m$：元素$-1$必须表现为$1$，且它对$V_m$的作用是$(-1)^m$。在$V_m \otimes V_n$上，它的作用是$(-1)^{m+n}$。因此$V_1 \otimes V_1 = V_2 \oplus V_0$是$SO(3)$的一个表示，而$V_1 \otimes V_2 = V_3 \oplus V_1$不是。
:::

::: solution exr:sutw-trace
迹是 $6$，所以矩阵是 $2I + \begin{pmatrix} 0 & 1 & 0 \\ 1 & -2 & 3 \\ 0 & 3 & 2 \end{pmatrix}$。第二部分的形式是 $-2y^2 + 2z^2 + 2xy + 6yz$。它的拉普拉斯算子是 $-4 + 4 = 0$，因此属于 $\mathcal{H}_2$。第一部分的形式是 $2|v|^2$，属于 $|v|^2\mathcal{H}_0$。它不是调和函数，但在球面上它是常数 $2 \in \mathcal{H}_0$。
:::

::: solution exr:sutw-squares
设$(sP)(z, w) = P(w, z)$。交换$z$和$w$会改变$\Omega$的符号，因此$\Omega^r(sP) = (-1)^rs(\Omega^rP)$。对于$w = z$，这给出$T_r(sP) = (-1)^rT_rP$。所以对于交错$P$和偶数$r$，以及对于对称$P$和奇数$r$，有$T_rP = 0$。

因此，@thm:sutw-clebsch-gordan给出的同构把$\operatorname{Sym}^2 V_m$映为偶数$r$的$V_{2m-2r}$之和，把$\Lambda^2 V_m$映为奇数$r$的相应项之和。它是满射，所以这两个限制也满射。
:::

::: solution exr:sutw-cubic
如同@ex:sutw-cubic中那样，$|v|^2\mathcal{H}_1$中的部分是$\frac{1}{10}|v|^2Lp$。对于$p = x^2y$，我们有$Lp = 2y$，因此$x^2y = \big( x^2y - \frac15y|v|^2 \big) + \frac15y|v|^2$。多项式$xyz$是调和的。

$\mathcal{H}_3$的一个基是
$$ xyz , \quad x(y^2 - z^2) , \; y(z^2 - x^2) , \; z(x^2 - y^2) , \quad x^3 - \tfrac35x|v|^2 , \; y^3 - \tfrac35y|v|^2 , \; z^3 - \tfrac35z|v|^2 . $$
七个都是调和函数。$x(y^2 - z^2)$与$x^3 - \frac35x|v|^2$的单项式为$x^3$、$xy^2$和$xz^2$，列表中没有其他多项式包含它们。这两个单项式线性无关，$y$与$z$也同样线性无关。所以这七个多项式线性无关，因此$\dim\mathcal{H}_3 = 7$成立。绕某轴旋转$90^\circ$会把$x, y, z$变为$\pm x, \pm y, \pm z$的一个排列。因此，这个旋转在相差符号的意义下置换了这个列表。
:::

::: solution exr:sutw-elastic-law
对称矩阵的空间是$V_4 \oplus V_0$（复系数），且它是自对偶的。其中的系数构成
$$ \operatorname{Sym}^2(V_4 \oplus V_0) = \operatorname{Sym}^2 V_4 \oplus (V_4 \otimes V_0) \oplus \operatorname{Sym}^2 V_0 = (V_8 \oplus V_4 \oplus V_0) \oplus V_4 \oplus V_0 $$
由@exr:sutw-squares。维数为$9 + 5 + 1 + 5 + 1 = 21$。有两个$V_0$的副本，因此不变二次型的空间维数为$2$。形式$(\operatorname{tr} S)^2$和$\operatorname{tr}(S^2)$都是不变的，它们线性无关：只有第一个形式在所有迹为$0$的矩阵上取$0$。
:::

::: solution exr:sutw-y-turn
设$g = r(\beta)$，$c = \cos\beta$，$s = \sin\beta$。则$g$把$\mathbf{e}_1$映到$(c, 0, -s)$，保持$\mathbf{e}_2$，把$\mathbf{e}_3$映到$(s, 0, c)$。函数$gz$在$v$处取值为$\langle \mathbf{e}_3, g^{-1}v \rangle = \langle g\mathbf{e}_3, v \rangle = sx + cz$。同样地，有$gx = cx - sz$和$gy = y$。取$x = \frac{1}{\sqrt2}(p_2 - p_0)$，列$k = 1$为
$$ gp_1 = -\tfrac{s}{\sqrt2}\,p_0 + c\,p_1 + \tfrac{s}{\sqrt2}\,p_2 . $$
由$gp_0 = -\frac{1}{\sqrt2}(cx - sz - iy)$和$iy = \frac{1}{\sqrt2}(p_0 + p_2)$得$gp_0 = \frac{1+c}2p_0 + \frac{s}{\sqrt2}p_1 + \frac{1-c}2p_2$。列$k = 2$同样由$p_2 = \frac{1}{\sqrt2}(x + iy)$得到。所以
$$ D^2(r(\beta)) = \begin{pmatrix} \frac{1+c}2 & -\frac{s}{\sqrt2} & \frac{1-c}2 \\ \frac{s}{\sqrt2} & c & -\frac{s}{\sqrt2} \\ \frac{1-c}2 & \frac{s}{\sqrt2} & \frac{1+c}2 \end{pmatrix} . $$
:::

::: solution exr:sutw-casimir-polynomials
记坐标为$x_1, x_2, x_3$，导数为$\partial_i$。向量场$\pm Y_k$为$x_i\partial_j - x_j\partial_i$，其中$i < j$。乘积法则给出
$$ (x_i\partial_j - x_j\partial_i)^2 = x_i^2\partial_j^2 + x_j^2\partial_i^2 - 2x_ix_j\partial_i\partial_j - x_i\partial_i - x_j\partial_j . $$
我们相加三个平方项。前两项得到$|v|^2L - \sum_i x_i^2\partial_i^2$，后两项得到$-2\mathcal{E}$。因此，总和为$|v|^2L - \sum_{i,j} x_ix_j\partial_i\partial_j - 2\mathcal{E}$。由$\mathcal{E}^2 = \sum_{i,j} x_ix_j\partial_i\partial_j + \mathcal{E}$可得
$$ C = \sum_k Y_k^2 = |v|^2L - \mathcal{E}^2 - \mathcal{E} . $$
对于$p \in \mathcal{H}_l$我们有$Lp = 0$和$\mathcal{E}p = lp$。所以$Cp = -(l^2 + l)p$。
:::

::: solution exr:sutw-u2
设 $V$ 在 $U(2)$ 下不可约。标量矩阵 $\lambda \in U(1)$ 与 $U(2)$ 交换，因此它们以数（@prop:sutw-schur）的形式作用；由 @ex:sutw-circle 可知，这个数是 $\lambda^n$，其中 $n \in \mathbb{Z}$。每个 $g \in U(2)$ 都可写成 $\lambda h$，其中 $\lambda^2 = \det g$ 且 $h \in SU(2)$。因此，$SU(2)$ 与 $U(2)$ 具有相同的不变子空间，而 $V \cong V_m$ 作为 $SU(2)$ 的表示也是如此。元素 $-1$ 属于这两个群，因此 $(-1)^n = (-1)^m$。

反过来，对于$m \ge 0$和$k \in \mathbb{Z}$，设$U(2)$按$(gp)(z) = (\det g)^k\,p(g^{-1}z)$作用于次数为$m$的多项式。它在$SU(2)$上是$V_m$，$\lambda$通过乘以$\lambda^{2k-m}$作用。每个$n$在满足$n \equiv m \pmod 2$时恰好出现于一个$k$中。有序对$(m, n)$决定$V$，因为$g = \lambda h$。因此列表是完整的，不同的有序对$(m, k)$给出不同构的表示。
:::

::: solution exr:sutw-catalan
积分是$V_0$在$V_1^{\otimes 2n}$中的重数，因此等于不变向量空间的维数。由@thm:sutw-integration可知它为
$$ \frac2\pi\int_0^\pi (2\cos t)^{2n}\sin^2 t \, dt = \frac1\pi\int_0^\pi \big( e^{it} + e^{-it} \big)^{2n}(1 - \cos 2t) \, dt . $$
在$(e^{it} + e^{-it})^{2n}$中，常数项是$\binom{2n}n$，$e^{2it}$和$e^{-2it}$的系数是$\binom{2n}{n-1}$。所以积分是$\binom{2n}n - \binom{2n}{n-1} = \binom{2n}n\big( 1 - \frac{n}{n+1} \big) = \frac{1}{n+1}\binom{2n}n$。前几个值是$1, 2, 5, 14, 42$，对应$n = 1, \dots, 5$。

对于均匀$t$而言，均值是$\binom{2n}n$。这是一个不同的数值：它是权重$0$所对应空间的维数。
:::

::: solution exr:sutw-so4
*第一部分.* 向量$p_i \otimes p_j$是$(d(t), d(t'))$的特征向量，特征值为$e^{i(m-2i)t + i(n-2j)t'}$，其中指数中每一项里第一个$i$都是虚数单位。不同的指标对给出不同的函数。所以不变子空间$U \ne 0$包含某个$p_i \otimes p_j$，并且由两个因子的阶梯映射，它包含所有这些向量。

设$V$为有限维不可约表示。令第一个因子为$SU(2) \times 1$，它在$V$中有一个不可约子空间，记为$V_m$。设$W$为所有满足$A \colon V_m \to V$且与第一个因子可交换的映射组成的空间。第二个因子通过$A \mapsto hA$作用于$W$，因为它与第一个因子可交换。$W \ne 0$包含某个不可约表示$V_n$。则$v \otimes A \mapsto Av$是一个$V_m \otimes V_n \to V$，它与这两个因子都可交换。它不是$0$，所以是双射（@prop:sutw-schur）。有序对$(m, n)$是唯一的：第一个因子在$V_m \otimes V_n$上作用为$n + 1$个$V_m$的直和，第二个因子作用为$m + 1$个$V_n$的直和。

*第二部分.* 到$SO(4)$的映射的核是$\{\pm(1, 1)\}$，且$(-1, -1)$在$V_m \otimes V_n$上按$(-1)^{m+n}$作用。所以条件是$m + n$为偶数。在$\mathbb{R}^4$上，四元数空间中，$(p, q)$通过$x \mapsto px\bar q$作用。这里$(-1, 1)$和$(1, -1)$都按$-1$作用。所以在$\mathbb{C}^4$的每个不可约部分中，$m$和$n$都是奇数，且其维数至少是$4$。因此$\mathbb{C}^4 \cong V_1 \otimes V_1$。

*第三部分.* 交换$(V_1 \otimes V_1) \otimes (V_1 \otimes V_1)$的两个因子就是乘以$ss'$。这里，$s$交换第一个群的两个空间$V_1$，$s'$交换第二个群的两个空间。当$s$、$s'$中一个是$1$，另一个是$-1$时，乘积正好是$-1$。所以
$$ \Lambda^2(V_1 \otimes V_1) = (\operatorname{Sym}^2 V_1 \otimes \Lambda^2 V_1) \oplus (\Lambda^2 V_1 \otimes \operatorname{Sym}^2 V_1) = (V_2 \otimes V_0) \oplus (V_0 \otimes V_2) . $$
两部分都是$3$维的，并且不同构。
:::

::: solution exr:sutw-curvature
前两条规则说明，$R$ 是 $\Lambda^2\mathbb{R}^3$ 上的对称双线性型，其维数为 $3$。这些型的维数为 $6$。

第三条规则由前两条推出。设$B(x, y, z, w)$为它的左边。把$x, y, z$循环置换，它不变。取$y = x$时，它等于$0 + R(x, z, x, w) + R(z, x, x, w) = 0$。所以$B$关于$x, y, z$是交错的，只需让$x, y, z = \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$和$w$中有一个相等即可。由循环对称性，可设$w = \mathbf{e}_1$。取$R_{ijkl} = R(\mathbf{e}_i, \mathbf{e}_j, \mathbf{e}_k, \mathbf{e}_l)$，这个和是
$$ R_{1231} + R_{2311} + R_{3121} = R_{1231} + 0 + R_{2131} = 0 , $$
其中$R_{3121} = R_{2131}$是交换两对变量的结果，且$R_{2131} = -R_{1231}$。

叉积给出同构$\Lambda^2\mathbb{R}^3 \to \mathbb{R}^3$，它与$SO(3)$可交换。所以$R$对应于$\mathbb{R}^3$上的二次型，而这些二次型分解为$1 + 5$（@prop:sutw-five）。
:::

::: solution exr:sutw-triple
不变向量空间的维数是$V_0$的重数。由@thm:sutw-clebsch-gordan可知，$V_a \otimes V_b$是$V_n$与$n = a + b, a + b - 2, \dots, |a - b|$的和，且$V_n \otimes V_c$包含$V_0$当且仅当$n = c$，且此时恰好一次。因此存在一个不变向量$v \ne 0$当且仅当$a + b + c$为偶数且$|a - b| \le c \le a + b$成立，且该向量在乘以常数下是唯一的。

设 $[z, w] = z_1w_2 - z_2w_1$。它在行列式为 $1$的常见代换下不变。在上述情况下，指数项为
$$ [z, w]^{(a+b-c)/2} \, [w, u]^{(b+c-a)/2} \, [u, z]^{(c+a-b)/2} $$
都是整数 $\ge 0$。该多项式在 $z$中的次数为 $a$，在 $w$中的次数为 $b$，在 $u$中的次数为 $c$。它具有不变性，且它不是 $0$作为两个非 $0$多项式的乘积。
:::

::: solution exr:sutw-hermite
由@cor:sutw-multiplicity可知，只需比较$d(t)$上的字符，因此我们计算权重。$\operatorname{Sym}^n V_m$具有以$p_{i_1}p_{i_2}\cdots p_{i_n}$与$m \ge i_1 \ge \dots \ge i_n \ge 0$的乘积构成的基。该乘积的权重为$\sum_k (m - 2i_k) = mn - 2(i_1 + \dots + i_n)$。数字$i_1 \ge \dots \ge i_n$构成其和$s$的一个划分，最多有$n$个部分，每个部分至多为$m$。因此，权重$mn - 2s$出现的次数等于这样的划分的个数。

对于$\operatorname{Sym}^m V_n$，我们计算最多有$m$个部分、每个部分至多为$n$的$s$的划分。将一个划分表示为行格子，并交换行与列。这种对应是两个集合之间的双射，且$s$保持不变。因此每个权重出现的次数相等。（相同的划分也出现在@exr:sltw-partitions-in-a-box中。）
:::

::: solution exr:sutw-coefficients
*地图。* 对于$p \in V_M$设
$$ \Phi(p) = (z_1w_2 - z_2w_1)^r \, \frac{(a-r)!}{M!}\Big( w_1\frac{\partial}{\partial z_1} + w_2\frac{\partial}{\partial z_2} \Big)^{b-r}p . $$
它在$z$中次数为$a$，在$w$中次数为$b$，因为$M - (b - r) + r = a$。如同@prop:sutw-recursion的证明一样，它是一个$G$-映射，且第一个因子是不变的。$\ell(z)^n$在方向$w$上的导数是$n\,\ell(w)\ell(z)^{n-1}$。所以$\Phi(\ell^M) = (z_1w_2 - z_2w_1)^r\,\ell(z)^{a-r}\ell(w)^{b-r}$。

*系数。* 取$\ell(z) = \sigma z_2 - \tau z_1$，参数为$\sigma, \tau$。由@eq:sutw-basis
$$ \ell^M = \sum_j \binom Mj \sigma^{M-j}\tau^jz_2^{M-j}(-z_1)^j = \sum_j \sigma^{M-j}\tau^j \, \frac{M!}{\sqrt{(M-j)!\,j!}} \, p_j . $$
我们也展开 $\Phi(\ell^M)$。我们从 $x$ 个 $\ell(z)^{a-r}$ 的因子和 $j - x$ 个 $\ell(w)^{b-r}$ 的因子中取出 $\tau$，并写出
$$ (z_1w_2 - z_2w_1)^r = \sum_s \binom rs (-1)^s(-z_1)^sw_2^s \, z_2^{r-s}(-w_1)^{r-s} . $$
$-z_1$的幂是$i = x + s$，$-w_1$的幂是$j - x + r - s = j + r - i = k$。单项式$z_2^{a-i}(-z_1)^i$是$\sqrt{(a-i)!\,i!}\,p_i$，$w$也是如此。我们比较$\sigma^{M-j}\tau^j$的系数。$p_i \otimes p_k$在$\Phi(p_j)$中的系数是
$$ \frac{\sqrt{(M-j)!\,j!\,(a-i)!\,i!\,(b-k)!\,k!}}{M!} \sum_s (-1)^s \binom rs \binom{a-r}{i-s} \binom{b-r}{j-i+s} . $$

*范数。* $\Phi^*\Phi$ 是 $V_M$ 的 $G$-映射，所以它是一个数 $\nu^2$，并且对所有 $j$ 都有 $|\Phi(p_j)| = \nu$。当 $j = 0$ 时，只有 $s = i$ 和 $k = r - i$ 给出项。因此
$$ \nu^2 = \frac{1}{M!}\sum_{i=0}^r \binom ri^2 (a-i)!\,i!\,(b-r+i)!\,(r-i)! = \frac{(r!)^2(a-r)!\,(b-r)!}{M!} \sum_{i=0}^r \binom{a-i}{r-i}\binom{b-r+i}{i} . $$
最后一个和是$x^r$在$(1 - x)^{-(a-r+1)}(1 - x)^{-(b-r+1)} = (1 - x)^{-(M+2)}$中的系数。这是$\binom{M+1+r}{r} = \binom{a+b-r+1}{r}$。

*相同的基底。* 向量$\Phi(p_j)/\nu$是正交归一的，且$F$将它们如@eq:sutw-ladder所示移动。$p_0 \otimes p_r$在$\Phi(p_0)$中的系数仅包含项$s = 0$，因此为正。由$q_0$的唯一性可知，它们是$q_j$的@alg:sutw-cg-coefficient向量。
:::

::: solution exr:sutw-forms-table
线性形式具有权重$2, 0, -2$。一个包含$i$个权重为$2$的因子和$j$个权重为$-2$的因子的单项式具有权重$2(i - j)$。`examples/G12/su2`包中的函数`FormParts`对$i + j \le d$进行计数，并计算@eq:sutw-count的差值。结果是

| $d$ | 部分 $V_m$，由 $m$ |
| --- | --- |
| $1$ | $2$ |
| $2$ | $0, 4$ |
| $3$ | $2, 6$ |
| $4$ | $0, 4, 8$ |
| $5$ | $2, 6, 10$ |
| $6$ | $0, 4, 8, 12$ |
| $7$ | $2, 6, 10, 14$ |
| $8$ | $0, 4, 8, 12, 16$ |
| $9$ | $2, 6, 10, 14, 18$ |
| $10$ | $0, 4, 8, 12, 16, 20$ |

这些是带有$\mathcal{H}_d, |v|^2\mathcal{H}_{d-2}, \dots$和$\mathcal{H}_l \cong V_{2l}$的部分，每部分各出现一次。
:::

::: solution exr:sutw-lean
我们写出 $(m + 2)t = (m + 1)t + t$ 和 $mt = (m + 1)t - t$。两个加法公式具有和 $2\sin((m + 1)t)\cos t$，以及 $\sin 2t = 2\sin t\cos t$。

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic

open Real

example (m : ℕ) (t : ℝ) (ht : sin t ≠ 0) :
    sin (2 * t) / sin t * (sin ((m + 1) * t) / sin t) =
      sin ((m + 2) * t) / sin t + sin (m * t) / sin t := by
  have h1 : sin ((m + 2) * t) = sin ((m + 1) * t) * cos t + cos ((m + 1) * t) * sin t := by
    rw [← sin_add]
    ring_nf
  have h2 : sin (m * t) = sin ((m + 1) * t) * cos t - cos ((m + 1) * t) * sin t := by
    rw [← sin_sub]
    ring_nf
  rw [h1, h2, sin_two_mul]
  field_simp
  ring
```
:::
