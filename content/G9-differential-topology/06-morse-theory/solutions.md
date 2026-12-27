---
title: 答案与解法
---

## 自我检测

::: answer chk:mrse-opening
1. 球的最低点和凹陷的底部都是极小值点，在每一点都有一个点进入。凹陷的边缘通常有一个最低点和一个最高点。在边缘的最低点，湖水与外部的水相遇，有一个线段进入。在最高点有一个圆盘进入。总和为$1 + 1 - 1 + 1 = 2 = \chi(S^2)$。如果边缘是一个水平圆，则其上所有点都是临界点，此列表不适用。
2. 同样的元素，同样的顺序：一个点、两个线段和一个圆盘。原来的最高点现在变成了最低点，两个孔的点互换了位置。
3. $\chi = 1 - k + 1 = 2 - k$.
:::

::: answer chk:mrse-lemma
1. 导数$(3x^2 - 3, 2y)$在$(\pm 1, 0)$处为零，黑塞矩阵为$\operatorname{diag}(6x, 2)$。因此$(1, 0)$的指数是$0$，$(-1, 0)$的指数是$1$。对于$-f$，指数分别为$2$和$1$。
2. 它可以是非退化的：$x^2 - y^2$在过鞍点的直线$x = y$上是$0$。如果曲线上每个点都是临界点，则$p$不是孤立的，由@cor:mrse-isolated可知它是退化的。
3. 证明需要$Q^T H_0 = H_0 Q$，这对$B$中的幂级数成立。$B$的其他平方根不具有这一性质。对于$H = H_0 = I$，矩阵$B$是$I$，而$Q = \begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$满足$Q^2 = I$，但$Q^TQ \neq I$。
:::

::: answer chk:mrse-existence
1. 在坐标$x$中，函数是$ax + bx^2$。当$b \neq 0$时，它有一个临界点，二阶导数为$2b \neq 0$。当$b = 0$和$a \neq 0$时，它没有临界点。因此，对每个$(a, b) \neq (0, 0)$，它都是莫尔斯函数。
2. 当$\mathbf{a} \neq \mathbf{0}$时，函数$l_{\mathbf{a}}$有两个临界点$\pm\mathbf{a}/|\mathbf{a}|$，一个极大值点和一个极小值点，两者都是非退化的。只有$\mathbf{a} = \mathbf{0}$时不成立。对于环，其轴上向量的所有倍数也都不成立。
3. 该函数在$V$上必须取常值$0$，在$V'$上必须取常值$1$，并且在$\partial X$附近没有临界点。一般地，$l_{\mathbf{a}}$在$V$上不是常数，所以$g + l_{\mathbf{a}}$在那里不等于$0$。此外，$l_{\mathbf{a}}$只来自内部的嵌入，在$\partial X$附近它可能无界。
:::

::: answer chk:mrse-regular
1. 带负号的坐标是$y$，因此$\xi = (x, -y)$。梯度是$(2x, -2y)$。它在原点的导数的特征值是$\pm 2$。一个类梯度场在其莫尔斯图中该点的特征值是$\pm 1$，在每个图中也是如此。所以这个梯度在我们意义下不是类梯度场，尽管它具有相同的流线。
2. $M_{-1}$是半平面$x \leq -1$。$M_1$是去掉一个点的半平面$x \leq 1$，其基本群为$\mathbb{Z}$。所以它们不是微分同胚的。两者之间没有临界点，但$f^{-1}([-1, 1])$不是紧的。
3. 取这样的度量的梯度：$u$和$v$为正交坐标，并在临界点附近加以修改；再取略高于下一个较低临界值的水平。对于极小值点，圆盘就是该点本身。在高度$-R + r$的点处，它是圆$v = \pi$在$u = \pi$两侧的一段，两端靠近极小值点。在高度$R - r$的点处，它是内圆$u = \pi$在$v = 0$两侧的一段，两端靠近另一个鞍点。对于极大值点，它是环面在该水平之上的全部部分。
:::

::: answer chk:mrse-cells
1. $M_a$同伦等价于一个点在三处各连一条线段，即三个圆的束。
2. 由$\mu(0) > \varepsilon$，新值$F(p_i) = c - \mu(0)$低于$c - \varepsilon$。所以$F$在$[c - \varepsilon, c + \varepsilon]$中没有临界值。由$\mu' > -1$，导数$-1 - \mu'$为负，所以$F$没有新的临界点。
3. 对于$a < 0$，第一个空间是$X_a \cup D_-(0) = \{ 0 \}$，因为$X_a$为空。第二个又是$\{ 0 \}$，第三个是$[-\sqrt\varepsilon, \sqrt\varepsilon]$，第四个是$[-\sqrt b, \sqrt b]$。
:::

::: answer chk:mrse-inequalities
1. 由@cor:mrse-lacunary，$H_0 \cong \mathbb{Z}$、$H_2 \cong \mathbb{Z}^3$和$H_4 \cong \mathbb{Z}$，其余各项均为$0$。所以$\chi(M) = 5$。
2. 三个不可能，因为$\sum b_k = 4$。五个也不可能：$c_0 - c_1 + c_2 = 0$，所以临界点的个数是$2c_1$，它是偶数。
3. 对于$k = 1$，强不等式是$c_1 - 2 \geq b_1 - 1$，所以$c_1 \geq b_1 + 1 \geq 1$。带有一个@chk:mrse-opening凹陷的球面恰有一个这样的点。
4. 由弱不等式，它指出，对每个域$F$，都有$H_k(M; F) = 0$。
:::

::: answer chk:mrse-examples
1. $p_k$的指数是较小系数个数的两倍。系数是$5, -1, 2$，所以指数是$4, 0, 2$。
2. 对于$D = I$，临界点是$SO(3)$中的对称矩阵。它们是$I$以及带单位向量$u$的半转$2uu^T - I$。半转构成$\mathbb{R}P^2$的一个副本。它们不是孤立的，所以$\operatorname{tr} X$不是莫尔斯函数。
3. 总和是$(-1)^0 + (-1)^4 + (-1)^3 + (-1)^7 = 0$。由@thm:oint-poincare-hopf，类梯度场$\xi$和场$-\xi$的指数和都是$\chi$。在维数$7$中，每个指数变号，所以$\chi = -\chi = 0$。
:::

::: answer chk:mrse-affine
1. 这里$n = 2$，$H_2(S^2) \cong \mathbb{Z}$是自由的，而当$k > 2$时$H_k(S^2) = 0$。对于$z = x + iy$，方程给出$|x|^2 - |y|^2 = 1$和$x \cdot y = 0$。所以$|z|^2 = 1 + 2|y|^2$。其临界点是实球面$y = \mathbf{0}$上的点：当$y \neq \mathbf{0}$时，$V$中的曲线$t \mapsto \bigl( \sqrt{1 + t^2|y|^2} \; x/|x|, \, ty \bigr)$使$|z|^2$发生变化，其导数不是$0$。这些临界点不是孤立的，所以$p = \mathbf{0}$是测度为零的例外之一。
2. 设$V$是紧的，且$n \geq 1$。由@thm:pdual-closed，同调$H_{2n}(V; \mathbb{Z}/2)$不是$0$。但$V$同伦等价于一个维数至多为$n < 2n$的复形。
3. $B(v, v')$是$w \mapsto dg_w(v')$沿方向$v$的导数。要得到$B(v, iv') = iB(v, v')$，我们需要对$\mathbf{0}$附近的所有$w$都有$dg_w(iv') = i\,dg_w(v')$。当$w = \mathbf{0}$时，这只能说明$0 = 0$。
:::

::: answer chk:mrse-computing
1. 那么映射$T$不必是压缩映射。正方形内可能有两个临界点，迭代会找到其中一个，或找到一个在外面的点。另外，检验$|T(m) - m| > \frac32 R$可能排除含有临界点的正方形。
2. 设顶点按循环顺序为$v_1, \dots, v_n$，$e_i$是从$v_i$到下一个顶点的边。当$i < n$时，配对$(v_i, e_i)$构成离散梯度，其临界胞为$v_n$和$e_n$。如果没有临界顶点，由@thm:mrse-discrete可得$H_0$是$0$，但这是错的。
3. 该算法仅使用数值的顺序。给顶点编号，并规定：对于高度相同的两个顶点，编号较大的那个更高。
:::

::: answer chk:mrse-g29-link
1. 导数$4x^3 + 2ax + b$有一个、两个或三个实零点。如果有两个，则其中一个是二重零点，这个临界点是退化的。如果所有零点都是非退化的，那么或者有一个临界点，为极小值点；或者有三个，两个极小值点，中间一个极大值点，因为两侧都有$f \to \infty$。
:::

## 练习题

::: solution exr:mrse-cosines
1. 导数$-\sin x$和$-\sin y$在四个点处为零。黑塞矩阵是$\operatorname{diag}(-\cos x, -\cos y)$。因此$(0, 0)$的值为$2$，指数为$2$；点$(\pi, 0)$和$(0, \pi)$的值为$0$，指数为$1$；$(\pi, \pi)$的值为$-2$，指数为$0$。和$1 - 2 + 1 = 0$是环面的$\chi$。
2. $-2$与$-1$之间没有临界值，所以$M_{-1}$微分同胚于极小值点附近的小子水平集，是一个圆盘。同样，$\{ f \geq 1 \}$是极大值点附近的圆盘。所以$M_1$是去掉一个开圆盘的环面。在水平$0$处，同时附上两个维数为$1$的胞。同伦意义下，$M_1$是两个圆的束。
:::

::: solution exr:mrse-cusp
1. 原点是一个临界点，该处的黑塞矩阵是$\operatorname{diag}(2, 0)$。它不是可逆的。
2. 梯度是$(2x, 3y^2 - \varepsilon)$，黑塞矩阵是$\operatorname{diag}(2, 6y)$。当$\varepsilon > 0$时，在$(0, \sqrt{\varepsilon/3})$处有极小值点，在$(0, -\sqrt{\varepsilon/3})$处有一个指数为$1$的点。当$\varepsilon < 0$时没有临界点。
3. 第一种情况是$1 - 1 = 0$，第二种情况是$0$。因此两个临界点相互靠近并消失，交错和得以保留。
:::

::: solution exr:mrse-genus
1. 由@prop:cell-surfaces，$M_g$的贝蒂数为$1, 2g, 1$。所以至少有$2g + 2$个临界点。
2. 在$\mathbb{Q}$上，$N_h$的贝蒂数为$1, h - 1, 0$，所得下界为$h$。在$\mathbb{Z}/2$上，由$H_1(N_h) \cong \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2$和@thm:coh-uct-homology得到$1, h, 1$，因为项$\mathbb{Z}/2$在次数$1$和$2$中被计入。所以至少有$h + 2$个临界点。用域$\mathbb{Z}/2$得到更好的下界。
:::

::: solution exr:mrse-negative
1. $\operatorname{Hess}_p(-f) = -\operatorname{Hess}_p f$。正方向变为负方向，所以指标为$n - \lambda$。
2. $d(\varphi \circ f) = \varphi'(f) \, df$，因此临界点相同。在临界点处，$\varphi''$项包含$df_p = 0$。所以海森矩阵是$\varphi'(f(p)) \operatorname{Hess}_p f$，即一个正的倍数。函数$\varphi \circ f$是莫尔斯函数，指标相同。
3. $d(f^2) = 2f \, df$，且$f$没有零点，所以临界点相同。$p$处的海森矩阵为$2f(p) \operatorname{Hess}_p f$。因此$f^2$是莫尔斯函数：在$f(p) > 0$时指标为$\lambda$，在$f(p) < 0$时指标为$n - \lambda$。在$f$的零点$q$处还有$d(f^2)_q = 0$，所以所有零点都是$f^2$的临界点，海森矩阵为$2 \, df_q(v) \, df_q(w)$。这个形式的秩至多为$1$。$n \geq 2$时它是退化的。$n = 1$时它非退化当且仅当$df_q \neq 0$。对$n = 0$，任意函数的所有点都是临界且非退化的。
:::

::: solution exr:mrse-one-variable
1. 用@lem:mrse-hadamard中的分部积分，得$f(x) = x^2 g(x)$。函数$g$光滑，且$g(0) = \frac12 f''(0) > 0$。因此$\sqrt g$在$0$附近光滑，且$y = x\sqrt{g(x)}$在$0$处的导数为$\sqrt{g(0)} \neq 0$。
2. 设$z$是$0$附近的一个坐标，满足$z^2 = f = y^2$。则每一点处有$z(0) = 0$和$z = \pm y$。在$0$的两侧，$y$和$z$都没有零点，所以符号在两侧不变。如果两侧符号不同，$z$就会是$|y|$或$-|y|$，而它在$0$处没有导数。因此$z = y$或$z = -y$。
3. $1 - \cos x = 2\sin^2(x/2)$给出$y = \sqrt2 \sin(x/2)$。它的导数$\cos(x/2)/\sqrt2$恰好在$0$周围的$(-\pi, \pi)$上为正，而$\pm\pi$是$f$接下来的一些临界点。同样，$\cosh x - 1 = 2\sinh^2(x/2)$给出$y = \sqrt2 \sinh(x/2)$，它是整个$\mathbb{R}$上的坐标。
:::

::: solution exr:mrse-odd
1. 由@exr:mrse-negative，得$c_k(-f) = c_{n-k}(f)$。对两个函数应用中@eq:mrse-euler，得到：
$$ \chi(M) = \sum_k (-1)^k c_{n-k}(f) = (-1)^n \sum_k (-1)^k c_k(f) = (-1)^n \chi(M) . $$
当$n$为奇数时，由此得$\chi(M) = 0$。
2. 数$\sum c_k$与$\sum (-1)^k c_k = 0$的奇偶性相同。
3. 该数的奇偶性与$\chi(M)$相同。连通曲面的奇偶性为奇当且仅当$M$是某个$N_h$，且$h$为奇数，因为$\chi(M_g) = 2 - 2g$和$\chi(N_h) = 2 - h$。对于有多个分支的曲面，它为奇数当且仅当这些分支的个数为奇数。
:::

::: solution exr:mrse-product
1. $dh = (df, dg)$在$(x, y)$处消失当且仅当$x$和$y$都是临界点。在乘积坐标下，海森矩阵以两个海森矩阵为分块，其余位置为$0$。因此它可逆，且两个指标相加。由此得到该公式。对$\chi$，展开计算：
$$ \sum_k (-1)^k c_k(h) = \Bigl( \sum_i (-1)^i c_i(f) \Bigr) \Bigl( \sum_j (-1)^j c_j(g) \Bigr) . $$
2. 由@thm:mrse-cw，$M$和$N$同伦等价于有限CW复形。因此@thm:cup-kunneth给出$\dim H^k(M \times N; F) = \sum_{i+j=k} \dim H^i(M; F) \dim H^j(N; F)$。在域上，同调与上同调维数相同（@thm:coh-uct）。所以贝蒂数满足与$c_k$相同的公式，且$h$是完美的。
3. 函数$\cos x$在$S^1$上的数值为$1, 1$，因此它是完美的。由第2部分可知，函数$\cos x_1 + \dots + \cos x_n$在$T^n$上是完美的，且$c_k = b_k = \binom{n}{k}$。所以每个莫尔斯函数至少有$\sum_k b_k = 2^n$个临界点，而这个函数恰有这么多。
:::

::: solution exr:mrse-spheres
1. 函数$x_0$在$S^p$上的临界点是$\pm\mathbf{e}_0$。在它们附近，$x_0 = \pm\sqrt{1 - |x'|^2}$在其余坐标$x'$中成立。所以$\mathbf{e}_0$是指数为$p$的非退化极大值点，$-\mathbf{e}_0$是指数为$0$的极小值点。由@exr:mrse-product，$f$有四个临界点。

| $(x_0, y_0)$ | $(-1, -1)$ | $(1, -1)$ | $(-1, 1)$ | $(1, 1)$ |
| --- | --- | --- | --- | --- |
| 数值 | $-3$ | $-1$ | $1$ | $3$ |
| 索引 | $0$ | $p$ | $q$ | $p + q$ |

2. 指数的差值为 $p$、$q$、$|p - q|$ 和 $p + q$。因此我们需要 $p \geq 2$、$q \geq 2$ 和 $|p - q| \neq 1$。
3. 兰兰包含$x \mapsto (x, y_0)$中的$S^p$，接着投影到$S^p$，结果是恒等映射。因此$H_p(S^p \times S^q) \to H_p(S^p) \cong \mathbb{Z}$是满射，同样地，$H_q(S^p \times S^q) \to H_q(S^q)$也是满射。对于$p = q$，两个投影共同构成一个到$\mathbb{Z}^2$的满射映射，因为一个因子的包含映射后投影到另一个因子是常值映射。所以在$\mathbb{Q}$上，有$b_p \geq 1$和$b_q \geq 1$，且$b_p \geq 2$成立于$p = q$。此外，$b_0 = 1$也成立，因为乘积是连通的。这些界限就是数值$c_0$、$c_p$和$c_q$，因此根据弱不等式，它们都是等号。数值$c_k$和$b_k$具有相同的交错和，所以$b_{p+q} = c_{p+q} = 1$也是如此。

所以$f$在$\mathbb{Q}$上是完美的，所有胞腔边界映射的秩都是$0$。它们是整数矩阵，因此是$0$。故$H_k(S^p \times S^q; \mathbb{Z})$的秩为$c_k$：在每个次数$0$、$p$、$q$和$p + q$处各有一个分量$\mathbb{Z}$，在次数$p$处若$p = q$则有$\mathbb{Z}^2$个分量。
:::

::: solution exr:mrse-three
1. 在每个分支上，$f$都有一个极小值点和一个极大值点。它们是不同的点，因为在曲面上常值函数的临界点都是退化的。所以每个分支至少有两个临界点，而这样的分支只有一个。
2. 有一个指标为$0$的点，和一个指标为$2$的点。由@eq:mrse-strong对$k = 1$得$c_1 \geq c_0 - 1 + b_1 \geq c_0 - 1$，对$-f$它说明$c_1 \geq c_2 - 1$。若第三个指标是$0$或$2$，则同时有$c_1 = 0$和$c_0 = 2$或$c_2 = 2$，矛盾。所以第三个指标是$1$。
3. 现在$\chi(M) = 1 - 1 + 1 = 1$。由@thm:cw-rado和@lem:cw-one-polygon，$M$同胚于一个单词的表面，而@thm:cw-classification列出了这些曲面。$S^2$和$M_g$的欧拉示性数为偶数，而$N_h$为$2 - h$。所以$M$同胚于$N_1 = \mathbb{R}P^2$。@ex:mrse-rpn上的函数$x_1^2 + 2x_2^2$（$n = 2$时）有三个临界点。
:::

::: solution exr:mrse-focal
1. $L_p$沿$w \in T_xM$方向的导数是$2\langle x - p, w \rangle$。它对所有$w$都消失当且仅当$p - x \perp T_xM$。
2. 设$x(u)$为$M$在该点附近的参数化，其偏导数为$x_i$和$x_{ij}$，且设$v = p - x$。函数$L_p$的海森矩阵由下式给出：
$$ \tfrac12 \operatorname{Hess}(x_i, x_j) = \langle x_i, x_j \rangle - \langle x_{ij}, v \rangle . $$
取曲线$(x(t), v(t))$在$\nu_M$上经过$(x, v)$，且满足$\dot x = w = \sum_i a_i x_i$。对$\langle x_j(x(t)), v(t) \rangle = 0$求导得$\langle x_j, \dot v \rangle = -\sum_i a_i \langle x_{ij}, v \rangle$。因此
$$ \langle x_j, \dot x + \dot v \rangle = \tfrac12 \operatorname{Hess}(w, x_j) , \qquad dE(\dot x, \dot v) = \dot x + \dot v . $$
假设$dE$在$(\dot x, \dot v) \neq 0$上恒为零。若$w = \mathbf{0}$，则$\dot x + \dot v = \dot v \neq \mathbf{0}$，矛盾。所以$w \neq \mathbf{0}$，且$\operatorname{Hess}(w, \cdot) = 0$，该临界点是退化的。

反之，设$w \neq \mathbf{0}$和$\operatorname{Hess}(w, \cdot) = 0$。则对每条满足$\dot x = w$的曲线，$m = \dot x + \dot v$都垂直于$T_xM$。向量$(\mathbf{0}, m)$在$(x, v)$处与$\nu_M$的纤维相切，因此$(w, \dot v - m)$是$\nu_M$的切向量。它不是$0$，且$dE$把它映到$\mathbf{0}$。$\nu_M$与$\mathbb{R}^N$的维数相等，所以$(x, v)$是$E$的临界点。

所以$L_p$是莫尔斯函数当且仅当$p$是$E$的正则值。由@thm:msrd-morse-sard，几乎每个$p$都是正则值。
3. 对$p = x(s) + \rho n(s)$，第2部分的公式配合$|x'| = 1$和$\langle x'', p - x \rangle = \rho\kappa$给出$\operatorname{Hess}(x', x') = 2(1 - \rho\kappa)$。该点退化当且仅当$\rho = 1/\kappa$，此时$p$是曲率中心。当$\rho\kappa > 1$（即$p$位于曲率中心之外）时指标为$1$。对所有其他$\rho \neq 1/\kappa$，指标为$0$。
4. 在坐标$x$下，有$L_p = x^2 + (x^2 - t)^2$，其一阶导数为$2x(1 + 2x^2 - 2t)$，二阶导数为$2 + 12x^2 - 4t$。对$t < \frac12$，唯一的临界点是$x = 0$，指标为$0$。对$t > \frac12$，点$x = 0$的指标为$1$，还有另外两个点$x = \pm\sqrt{t - \frac12}$，其二阶导数为$8t - 4 > 0$，指标为$0$。对$t = \frac12$，点$x = 0$是退化的，且$(0, \frac12)$是顶点处的曲率中心。
:::

::: solution exr:mrse-strong
设$s_k = \sum_{i \leq k} (-1)^{k-i}(c_i - b_i)$，且$s_{-1} = 0$。则对所有$k \geq 0$有$s_k + s_{k-1} = c_k - b_k$，而强不等式说明$s_k \geq 0$。

1. $s_k \geq 0$与$s_{k-1} \geq 0$之和为$c_k - b_k \geq 0$。对$k = n + 1$有$s_{n+1} = -s_n$，因为$c_{n+1} = b_{n+1} = 0$。两者都至少为$0$，所以$s_n = 0$。这就是交错和的公式。
2. 若强不等式成立，则由第1部分，对所有$k \geq n$有$s_k = 0$。令$r_k = s_k$。$(1 + t)\sum r_kt^k$中$t^k$的系数是$r_k + r_{k-1} = c_k - b_k$，它等于@eq:mrse-polynomial。反之，设@eq:mrse-polynomial成立且$r_k \geq 0$。则$r_k + r_{k-1} = c_k - b_k$，且$r_{-1} = 0$。由归纳法得$r_k = s_k$，因此$s_k \geq 0$。
3. 由$0 = c_{k-1} \geq b_{k-1} \geq 0$得$r_{k-1} + r_{k-2} = 0$，所以$r_{k-1} = 0$。同样，$r_{k+1} + r_k = 0$给出$r_k = 0$。所以$c_k - b_k = r_k + r_{k-1} = 0$。
4. 对$k = 1$，强不等式为$c_1 - c_0 \geq b_1 - b_0$，这里$b_0 = 1$且$b_1 \geq 0$。
:::

::: solution exr:mrse-grassmannian
1. 到$e^{tY}S$上的投影是$e^{tY}P_Se^{-tY}$，因为$e^{tY}$是酉的。令$P = P_S$，则$f$的导数为
$$ \operatorname{tr}\bigl( D(YP - PY) \bigr) = \operatorname{tr}\bigl( Y(PD - DP) \bigr) . $$
矩阵$Z = PD - DP$是反埃尔米特矩阵。在临界点处，$Y = Z$的导数为零。但$\operatorname{tr}(Z^2) = -\operatorname{tr}(ZZ^*)$等于$Z$中各项绝对值平方之和的负数。因此$Z = 0$，且$P$与$D$可交换。$D$的对角元互不相同，所以$P$是对角矩阵，对角元为$0$和$1$。因此$S$是由$\mathbf{e}_i$中两个向量张成的空间，这样的空间共有$\binom42 = 6$个。
2. 把$I$排在最前面，按此顺序排列基。$B = \begin{pmatrix} 1 \\ A \end{pmatrix}$的各列构成$S$的一个基，且$P_S = B(B^*B)^{-1}B^*$。设$D_I$和$D_J$是$D$的分块。则
$$ f(S) = \operatorname{tr}\bigl( (1 + A^*A)^{-1}(D_I + A^*D_JA) \bigr) = \operatorname{tr} D_I + \operatorname{tr}(A^*D_JA) - \operatorname{tr}(A^*A D_I) + O(|A|^4) . $$
二阶迹是$\sum j|a_{ji}|^2$和$\sum i|a_{ji}|^2$。由此得到结论。特别地，六个点都是非退化的临界点。
3. 每一对$(i, j)$与$j < i$给出两个负方向，即$a_{ji}$的实部和虚部。因此，$I$的指标是满足$i \in I$、$j \in J$且$j < i$的数对的数量乘以二。

| $I$ | $1, 2$ | $1, 3$ | $1, 4$ | $2, 3$ | $2, 4$ | $3, 4$ |
| --- | --- | --- | --- | --- | --- | --- |
| 数值 | $3$ | $4$ | $5$ | $5$ | $6$ | $7$ |
| 索引 | $0$ | $2$ | $4$ | $4$ | $6$ | $8$ |

所有指数均为偶数。由@cor:mrse-lacunary可知，$H_k(X; \mathbb{Z})$在$\mathbb{Z}$中为$k = 0, 2, 6, 8$，在$\mathbb{Z}^2$中为$k = 4$，在其他所有次数中为$0$。因此$\chi(X) = 6$。
4. 对于反对称的$Y$和实的$A$，同样的计算成立，每一对给出一个负方向。因此指标依次为$0, 1, 2, 2, 3, 4$，且$\chi(X') = 1 - 1 + 2 - 1 + 1 = 2$。在每个域上，贝蒂数分别至多为$1, 1, 2, 1, 1$。间隙原理不适用，要确定同调，我们必须研究边界映射。
:::

::: solution exr:mrse-orthogonal
1. 我们有$\operatorname{tr}(U\Sigma VX) = \operatorname{tr}(\Sigma \cdot VXU)$，而$X \mapsto VXU$是$O(3)$的微分同胚。它将临界点映射到临界点，并保持海森矩阵。它可以交换两个连通分支。
2. 设$D = \Sigma$。如同@ex:mrse-so3，$X$是临界点，当且仅当$S = \Sigma X$对称；并且在对角临界点$X = \operatorname{diag}(e_1, e_2, e_3)$处，海森矩阵由@eq:mrse-so3给出，其中$d_i = \sigma_i$。

若对某对$i \neq j$有$\sigma_i = \sigma_j$，则取对角矩阵$X$，使$e_i = 1$且$e_j = -1$。它是临界点，且$a_{ij}^2$的系数为$0$。因此$f$不是莫尔斯函数。

设$\sigma_i$互异。若$S = \Sigma X$对称，则$S^2 = SS^T = \Sigma^2$，因此$S$与$\Sigma^2$可交换且为对角阵。$\Sigma X$的第$i$行是$\sigma_i$倍于$X$的第$i$行。所以对于$\sigma_i > 0$，$X$的第$i$行是$\pm\mathbf{e}_i$。至多一个$\sigma_i$是$0$。属于它的行是一个单位向量，且与另外两个正交，因此也是$\pm\mathbf{e}_i$。故$X$是对角阵。对于$i < j$，数值$\sigma_ie_i + \sigma_je_j$与$e_j$同号，因为$\sigma_j > \sigma_i \geq 0$。所以海森矩阵的所有系数均不等于$0$，且$f$是莫尔斯函数。
3. 临界点是八个矩阵 $\operatorname{diag}(e_1, e_2, e_3)$。索引是满足 $e_j = 1$ 的数对 $i < j$ 的个数，因此 $e_2 = 1$ 贡献 $1$，$e_3 = 1$ 贡献 $2$。符号 $e_1$ 对索引没有影响。对于每一对选择 $e_2$ 和 $e_3$，其值由行列式决定。因此，在每个连通分支上，每个索引 $0, 1, 2, 3$ 都恰好有一个临界点。
4. 当奇异值$\sigma_1 < \dots < \sigma_n$互不相同时，在情形$D = \Sigma$中，临界点是矩阵$\operatorname{diag}(e_1, \dots, e_n)$，指标是满足$e_j = 1$的所有$j - 1$之和。证明相同。在每个连通分支上，符号$e_1$由其余符号确定。所以数$c_k$是以下级数的系数：
$$ (1 + t)(1 + t^2) \cdots (1 + t^{n-1}) . $$
对于$n = 4$而言，这是$1 + t + t^2 + 2t^3 + t^4 + t^5 + t^6$。因此$SO(4)$有两个索引为$3$的临界点，以及一个索引分别从$0$到$6$的临界点。
:::

::: solution exr:mrse-fundamental-group
1. 由@thm:mrse-cw可知，$M$同伦等价于一个有限CW复形$K$，它有$c_k$个$k$维胞腔。$K$是连通的，它的$1$骨架也是连通的，因为维数至少为$2$的胞腔的边界像是连通的。设$T$是$1$骨架中的极大树。它包含全部$c_0$个顶点，因此有$c_0 - 1$条边。由@prop:cw-presentation可知，$\pi_1(K)$对其余$c_1 - c_0 + 1$条边各有一个生成元，并对每个$2$维胞腔各有一个关系，这样的胞腔共$c_2$个。
2. 局部极小值是指标为$0$的临界点，所以$c_0 = 1$和$c_1 = 0$都是局部极小值。因此没有生成元。
3. 这里 $c_0 = c_3 = 1$。由 @prop:pdual-odd-euler $0 = \chi(M) = c_0 - c_1 + c_2 - c_3$，所以 $c_1 = c_2$。第一部分的呈现有 $c_1$个生成元和 $c_2$个关系。
:::

::: solution exr:mrse-hypersurface
1. $V$的复维数是$n = 2$。由@thm:mrse-affine-varieties，它的同调在所有满足$k > 2$的次数上为零，且$H_2$是自由的。
2. 设$G = w\,g(z_1, z_2) - 1$。在$V = \{ G = 0 \}$上，有$\partial G/\partial w = g \neq 0$，因此$V$是非奇异仿射超曲面。从$U$到$V$的映射$(z_1, z_2) \mapsto (z_1, z_2, 1/g(z_1, z_2))$是光滑的，且投影是它的光滑逆映射。所以对$k \geq 3$，$H_k(U; \mathbb{Z}) = 0$成立，且$H_2(U; \mathbb{Z})$是自由模，秩有限。
3. 对于$g = z_1z_2$我们得到$U = (\mathbb{C} \setminus \{ 0 \})^2$，它同伦等价于环面$S^1 \times S^1$。所以$H_2(U) \cong \mathbb{Z}$。空间$\mathbb{C}^2 \setminus \{ \mathbf{0} \}$同伦等价于$S^3$，且具有$H_3 \cong \mathbb{Z}$。因此它不是$U$对于一个非常数的多项式。对于常数$g$，集合$U$为空或$\mathbb{C}^2$。
4. 这一步是@eq:mrse-minus。实切空间中没有乘以$i$的运算，二次型$B(v, v)$对所有$v$可以同号。在球面上，对每个$p \neq \mathbf{0}$，$L_p$都有一个指标为$2$的极大值。
:::

::: solution exr:mrse-lefschetz
1. 集合$\{ x \in V : L_p(x) < a \}$在$V$中是开的，$V$在$W$中是开的。因此它的补集$W_a$是闭的。集合$\{ x \in V : L_p(x) \leq a \}$是紧的，因为$L_p$是真映射。因此它在$W$中的补集是开的。它包含$A$，且包含于$W_a$。设$O$是$A$的一个开邻域。那么$W \setminus O$是$V$的紧子集，所以当$a$充分大时，在其上有$L_p < a$成立，进而得到$W_a \subseteq O$。
2. 由@prop:mrse-half-index可知，$L_p$的临界点指标为$\lambda \leq n$。对于$-L_p$，其指标为$2n - \lambda \geq n$。由@prop:mrse-finite可知，临界点只有有限个。设$V^s = \{ x \in V : L_p(x) \geq s \}$，它是$-L_p$的下水平集。两个水平之间的集合是紧的。因此@thm:mrse-regular-interval和@thm:mrse-cell适用于$-L_p$；并且对$s < s'$，若其间至多有一个临界值，则$V^s$同伦等价于在$V^{s'}$上附加维数至少为$n$的胞腔。@thm:mrse-cell中的同伦等价是包含映射，所以当$k < n$时，$H_k(V^s, V^{s'}) = 0$。从$s' = a$出发，经有限步向下到达水平$s < 0$，使$V^s = V$。三元组的正合列给出：当$k < n$时，$H_k(V, V^a) = 0$。

根据第1部分，闭集$A$位于$W_a$的内部。因此，@thm:exc-excision结合$Z = A$可得
$$ H_k(W, W_a) \cong H_k(W \setminus A, W_a \setminus A) = H_k(V, V^a) = 0 \qquad \text{for } k < n . $$
3. 设$a$大于所有临界值。$W_a$的内部是$A$的邻域，所以@thm:tubn-tubular在其中给出$A$的一个管状邻域。由于$A$是紧的，我们可以取$T$为半径很小的闭管状邻域。它沿纤维收缩到$A$，所以$A \to T$是同伦等价。由第1部分可知，存在$a' > a$，满足$W_{a'} \subseteq T$。

由@thm:mrse-regular-interval的第1部分，对$-L_p$存在把$V^a$形变收缩到$V^{a'}$的形变，且在$V^{a'}$上不动。在$A$上把它延拓为恒等映射。$W_a$是闭集$W_{a'}$和$\{ x \in V : a \leq L_p(x) \leq a' \}$的并，且该形变在两者上都连续。因此$W_{a'} \to W_a$是同伦等价。

在序列 $H_k(A) \to H_k(W_{a'}) \to H_k(T) \to H_k(W_a)$中，映射为 $\alpha$、$\beta$和 $\gamma$。我们已知 $\beta\alpha$和 $\gamma\beta$是同构。因此 $\beta$既是满射又是单射，故为同构。那么 $\alpha$和 $\gamma$也是同构，$\gamma\beta\alpha$同样是同构。
4. 由第3部分可知，对所有$k$，$H_k(W_a, A) = 0$。三元组$(W, W_a, A)$的正合列于是给出$H_k(W, A) \cong H_k(W, W_a)$，而当$k < n$时，它为$0$。关于$H_k(A) \to H_k(W)$的陈述是@prop:exc-pair-sequence的对正合列。

对于$W = \mathbb{C}P^n$，集合$A$是其中的超平面$\mathbb{C}P^{n-1}$。包含映射在$k \leq 2n - 2$时诱导同构，这比定理所述更强。对于这个曲面，取平面$z_0 = z_3$。二次曲线$A$由方程$z_0^2 = z_1z_2$给出，且它微分同胚于$\mathbb{C}P^1$。定理说明$H_0(A) \to H_0(W)$是同构，且$H_1(A) = 0 \to H_1(W)$是满射。由@exr:mrse-spheres可知$H_1(W) = 0$，这正是应有的结果，且$H_2(W) \cong \mathbb{Z}^2$。因此$H_2(A) \cong \mathbb{Z} \to H_2(W)$不是满射，$k$的上界不能再大。
:::

::: solution exr:mrse-random
下面的数字来自测试`TestRandomPolynomials`在`examples/G9/morse`中的结果，使用了固定种子。

1. 对每一种$200$函数，搜索到此结束。每种情形都满足$c_0 - c_1 + c_2 = 0$、$c_0 \geq 1$和$c_1 \geq c_0 + 1$。最后一项是$k = 1$的强不等式，因为$b_1 - b_0 = 1$。
2. 临界点的个数如下。

| 极值点 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 函数 | 2 | 1 | 2 | 17 | 31 | 50 | 31 | 32 | 13 | 11 | 3 | 4 | 3 |

由$c_1 = c_0 + c_2$可知，该数为$2c_1$，所以它是偶数。最小可能的数$4$在这里没有出现。
3. 这$200$个函数有$971$个极小值点、$1953$个鞍点和$982$个极大值点，所以每个函数平均约有$4.9$个极大值点、约$9.8$个鞍点和约$4.9$个极大值点。鞍点的个数恰好是另外两个数之和。如果把$a_{jk}$换成$-a_{jk}$，分布不变，而$f$变成$-f$。所以极小值点和极大值点的期望个数相等，实验中的差别来自偶然。
:::

::: solution exr:mrse-lean
第一个定理把一个满足$k(0) = 0$的光滑函数写成$x$乘以一个函数，积分$\int_0^1 k'(xt) \, dt$就是那个商。我们把这个定理用两次，得到$f(x) = x^2q(x)$。在$0$处的二阶导数是$2q(0)$，所以$q(0) > 0$，而$y = x\sqrt{q(x)}$就是我们要找的函数。

```lean
import Mathlib.Analysis.Calculus.ContDiff.Deriv
import Mathlib.Analysis.Calculus.ParametricIntervalIntegral
import Mathlib.Analysis.SpecialFunctions.Sqrt
import Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus

open scoped ContDiff Topology

/-- A smooth function that vanishes at `0` is `x` times a smooth function. -/
theorem exists_eq_mul (k : ℝ → ℝ) (hk : ContDiff ℝ ∞ k) (h0 : k 0 = 0) :
    ∃ g : ℝ → ℝ, ContDiff ℝ ∞ g ∧ ∀ x, k x = x * g x := by
  have hd : ContDiff ℝ ∞ (deriv k) := (contDiff_infty_iff_deriv.1 hk).2
  refine ⟨fun x ↦ ∫ t in (0 : ℝ)..1, deriv k (x * t), ?_, fun x ↦ ?_⟩
  · exact ContDiff.parametric_intervalIntegral (f := fun p : ℝ × ℝ ↦ deriv k (p.1 * p.2))
      (hd.comp (contDiff_fst.mul contDiff_snd))
  · have h (t : ℝ) : HasDerivAt (fun t ↦ k (x * t)) (x * deriv k (x * t)) t := by
      have h1 : HasDerivAt (fun t : ℝ ↦ x * t) x t := by
        simpa using (hasDerivAt_id t).const_mul x
      have h2 := (hk.differentiable (by simp) (x * t)).hasDerivAt
      rw [mul_comm]
      exact h2.comp t h1
    have hc : Continuous fun t ↦ x * deriv k (x * t) := by
      have := hd.continuous
      fun_prop
    have h3 := intervalIntegral.integral_eq_sub_of_hasDerivAt (a := 0) (b := 1)
      (fun t _ ↦ h t) (hc.intervalIntegrable _ _)
    rw [intervalIntegral.integral_const_mul] at h3
    simpa [h0] using h3.symm

/-- The product rule for `x * g x`. -/
theorem hasDerivAt_mul_self {g : ℝ → ℝ} {g' x : ℝ} (h : HasDerivAt g g' x) :
    HasDerivAt (fun t ↦ t * g t) (g x + x * g') x := by
  simpa using (hasDerivAt_id' x).fun_mul h

example (f : ℝ → ℝ) (hf : ContDiff ℝ ∞ f) (h0 : f 0 = 0) (h1 : deriv f 0 = 0)
    (h2 : 0 < deriv (deriv f) 0) :
    ∃ y : ℝ → ℝ, ContDiffAt ℝ ∞ y 0 ∧ y 0 = 0 ∧ 0 < deriv y 0 ∧
      ∀ᶠ x in 𝓝 0, f x = y x ^ 2 := by
  obtain ⟨g, hg, hfg⟩ := exists_eq_mul f hf h0
  have dg (x : ℝ) : HasDerivAt g (deriv g x) x := (hg.differentiable (by simp) x).hasDerivAt
  have df : deriv f = fun x ↦ g x + x * deriv g x := by
    funext x
    rw [show f = fun x ↦ x * g x from funext hfg]
    exact (hasDerivAt_mul_self (dg x)).deriv
  have g0 : g 0 = 0 := by simpa [df] using h1
  obtain ⟨q, hq, hgq⟩ := exists_eq_mul g hg g0
  have dq (x : ℝ) : HasDerivAt q (deriv q x) x := (hq.differentiable (by simp) x).hasDerivAt
  have hg' : ContDiff ℝ ∞ (deriv g) := (contDiff_infty_iff_deriv.1 hg).2
  have g1 : deriv g 0 = q 0 := by
    rw [show g = fun x ↦ x * q x from funext hgq]
    simpa using (hasDerivAt_mul_self (dq 0)).deriv
  have q0 : 0 < q 0 := by
    have h3 := (dg 0).fun_add
      (hasDerivAt_mul_self (hg'.differentiable (by simp) 0).hasDerivAt)
    have h4 : deriv (deriv f) 0 = q 0 + q 0 := by
      rw [df]
      simpa [g1] using h3.deriv
    linarith
  have hs : ContDiffAt ℝ ∞ (fun x ↦ √(q x)) 0 := hq.contDiffAt.sqrt q0.ne'
  refine ⟨fun x ↦ x * √(q x), contDiffAt_id.mul hs, by simp, ?_, ?_⟩
  · rw [(hasDerivAt_mul_self (hs.differentiableAt (by simp)).hasDerivAt).deriv]
    simpa using q0
  · filter_upwards [hq.continuous.continuousAt.eventually (lt_mem_nhds q0)] with x hx
    rw [mul_pow, Real.sq_sqrt hx.le, hfg, hgq]
    ring
```
:::
