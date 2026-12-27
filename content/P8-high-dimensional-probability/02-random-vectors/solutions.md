---
title: 答案与解法
---

## 自我检测

::: answer chk:rvd-opening
1. 半径为$1 - t$的球所占的份额为$(1 - t)^{1000}$，当$t = 1 - 2^{-1/1000} = 0.00069$时，它等于$\frac12$。
2. $\lvert g \rvert$的密度 $r e^{-r^2/2}$ 在$r = 1$处取最大值。对于一块固定的小面积，$g$最可能出现的位置在原点附近，因为那里$g$的密度最大。半径为$1$的圆环概率更大，只是因为它面积更大。
:::

::: answer chk:rvd-norm
1. 长度恰好是$\sqrt n$，所以差为$0$。该定理成立，但较弱：取$K = 1/\sqrt{\log 2}$时，它给出的界与$n$无关。
2. 伯恩斯坦不等式对$Y_i$的和成立。在@ex:rvd-mixture中坐标不独立，结论不成立。
3. 对$X/\sigma$应用该定理，其坐标范数至多为$K/\sigma$。结果是$\big\lVert \lvert X \rvert - \sigma \sqrt n \big\rVert_{\psi_2} \le C \sigma (K/\sigma)^2 = C K^2 / \sigma$。
:::

::: answer chk:rvd-isotropic
1. 不对。两个坐标的乘积是 $\varepsilon^2 = 1$，因此条目 $\Sigma_{12}$ 是 $1$。在 $(1, -1)$ 上的投影始终是 $0$。
2. $\mathbb{E} \lvert AX \rvert^2 = \mathbb{E} \operatorname{tr}(A X X^{\mathsf T} A^{\mathsf T}) = \operatorname{tr}(A A^{\mathsf T}) = \sum_{i,j} a_{ij}^2$.
3. 均值$(1, 0, \ldots, 0)$是可能的：取$X_1 = 1$，其余坐标是独立的随机符号。均值$(2, 0, \ldots, 0)$不可能，因为那样$\mathbb{E}[X_1^2] \ge (\mathbb{E} X_1)^2 = 4$。
:::

::: answer chk:rvd-gallery
1. 符号立方体与高斯向量。
2. 是的。和为$2 e_1 e_1^{\mathsf T} + 2 e_2 e_2^{\mathsf T} = 2 I_2$，所以$A = 2$，$N = 4$，且$\sqrt2 \, u_J$是各向同性的。
3. 球面 $S^0$ 就是 $\{-1, 1\}$，$\theta$ 是随机符号，即 $g_1$ 的符号。
:::

::: answer chk:rvd-sub-gaussian
1. $\langle X, x \rangle = X_1 \sum x_i$，且$\lvert \sum x_i \rvert$对单位向量至多为$\sqrt n$，在$x = (1, \ldots, 1)/\sqrt n$时取等。所以范数为$\sqrt n \, \lVert X_1 \rVert_{\psi_2} = \sqrt{n / \log 2}$。式@eq:rvd-crude中的因子$\sqrt n$确实会出现。
2. $t \ge \sqrt{\log(2 \cdot 10^6) / 375} = 0.197$时$2 e^{-375 t^2} \le 10^{-6}$成立。
3. 是的。$\langle \xi g, x \rangle^2 \le 2 \langle g, x \rangle^2$，因此范数至多为$\sqrt2 \cdot \sqrt{8/3} < 2.31$。所以范数有界的各向同性向量其长度不必接近$\sqrt n$。
:::

::: answer chk:rvd-maxwell
1. 不对。向量$\theta$在球面上，该球面在 $\mathbb{R}^n$ 中的测度为 $0$。当$k = n - 1$时，式@eq:rvd-coordinates中的指数为$-\frac12$，所以密度在$\lvert y \rvert = 1$附近很大。
2. 密度在$[-1, 1]$上为$\frac34 (1 - x^2)$，且$\mathbb{P}(\lvert \theta_1 \rvert \le \frac12) = 2 \cdot \frac34 \big( \frac12 - \frac1{24} \big) = \frac{11}{16} = 0.6875$。
3. $0.0316 = 1/\sqrt{1{,}000}$，所以份额为 $\mathbb{P}(\lvert \sqrt n \, \theta_1 \rvert \le 1)$。对标准正态变量 $Z$，它接近$\mathbb{P}(\lvert Z \rvert \le 1) = 0.683$。
:::

::: answer chk:rvd-almost-orthogonal
1. 条件$10^6 \le e^{n/400}$得出$n \ge 400 \log(10^6)$，即$n \ge 5{,}527$。
2. 并集界不需要独立性。它把坏事件的概率相加。
3. 向量$\pm e_1, \ldots, \pm e_n$两两之间的内积为$0$或$-1$。条件$\langle x_i, x_j \rangle \le 0$允许向量反向，而反向向量不垂直。
:::

::: answer chk:rvd-grothendieck
1. 当$u = v$时，夹角为$0$。符号总是相同，均值为$\frac2\pi \cdot \frac\pi2 = 1$。当$u = -v$时，夹角为$\pi$。符号几乎必然相反，均值为$-1$。
2. 两者都是 $n$。每一项 $\langle u_i, v_i \rangle$ 至多为 $1$，当$s_i = t_i$时，符号能达到这个值。
3. 在第2步中，方程$\arcsin \sin y = y$仅对$\lvert y \rvert \le \frac\pi2$成立。
:::

::: answer chk:rvd-computing
1. 一个小方向锥的概率，正比于沿该方向从原点到立方体边界的距离的$n$次方。对$e_1$，此距离为$1$；对顶点，此距离为$\sqrt n$。所以顶点的方向出现得过于频繁。
2. 取$\theta$在球面上均匀分布，取$u$在$[0, 1]$上均匀分布，二者独立。返回$(1 + (2^n - 1) u)^{1/n} \, \theta$，因为半径$r$内的体积与$r^n - 1$成正比。
:::

## 练习题

::: solution exr:rvd-cube
1. $\mathbb{E}[U_i^2] = \int_0^1 x^2 \, dx = \frac13$，所以$\mathbb{E} \lvert U \rvert^2 = \frac n3$。各坐标独立，均值为$0$，所以$\mathbb{E}[U U^{\mathsf T}] = \frac13 I_n$，$s = \sqrt3$。
2. $sU$的坐标以$\sqrt3$为界，所以可用@thm:rvd-norm，并且$\lvert sU \rvert - \sqrt n$的亚高斯范数界与$n$无关。顶点的长度为$\sqrt{3n}$。所以$[-\sqrt3, \sqrt3]^n$几乎全部的体积都在半径$\sqrt n$的球面附近的薄壳中，远离顶点，也远离中心。
:::

::: solution exr:rvd-diagonal
1. $\cos \alpha = \langle d, e_1 \rangle / \lvert d \rvert = 1/\sqrt n = 0.01$，所以 $\alpha = 89.43$度。
2. 对于单位向量$x$，余弦值为$x_1, \ldots, x_n$，其中$\sum x_i^2 = 1$。如果所有$\lvert x_i \rvert < 1/\sqrt n$，则其和小于$1$。因此，对角线就是那些使最大余弦绝对值尽可能小的向量所对应的向量。
:::

::: solution exr:rvd-three-points
1. 设$W$为$3 \times 3$矩阵，其列向量为$\frac{1}{\sqrt3} (a_i, 1)$，其中$a_i$填充两行。则
$$ W W^{\mathsf T} = \frac13 \sum_i \begin{pmatrix} a_i a_i^{\mathsf T} & a_i \\ a_i^{\mathsf T} & 1 \end{pmatrix} = \begin{pmatrix} \Sigma & 0 \\ 0 & 1 \end{pmatrix} . $$
所以$X$是各向同性的，当且仅当$W$是正交的，即当且仅当$W^{\mathsf T} W = I$。$W^{\mathsf T} W$的元素是$\frac13 (\langle a_i, a_j \rangle + 1)$。条件是$\lvert a_i \rvert^2 = 2$且$\langle a_i, a_j \rangle = -1$，其中$i \ne j$：圆上有三个点，半径是$\sqrt2$，相关的角的余弦为$-\frac12$，也就是$120$度。
2. 如果均值是$0$，则这两个点和原点在同一直线上。到正交方向上的投影是$0$，所以该分布不是各向同性的。点$\sqrt2 e_1$和$\sqrt2 e_2$的概率都是$\frac12$，它们给出@prop:rvd-gallery的第四种分布，其均值是$\frac{1}{\sqrt2}(1, 1)$。
:::

::: solution exr:rvd-sum-isotropic
1. 由独立性，$\mathbb{E}[X Y^{\mathsf T}] = \mu \nu^{\mathsf T}$。矩阵是$2 I_n + \mu \nu^{\mathsf T} + \nu \mu^{\mathsf T}$。
2. 当$\mu = 0$时，矩阵是$2 I_n$，所以$s = 1/\sqrt2$。
3. 在维度$1$中，我们需要$2 + 2 \mu \nu = 1$。设$X$以概率$\frac12$分别取值$0$和$\sqrt2$，并设$-Y$是$X$的一个独立副本。那么$\mathbb{E}[X^2] = 1$，$\mu = \frac{1}{\sqrt2} = -\nu$，$\mu \nu = -\frac12$。事实上，$X + Y$以概率$\frac14$等于$\sqrt2$或$-\sqrt2$，否则等于$0$。
:::

::: solution exr:rvd-isotropic-proof
*第一部分。* 由@eq:rvd-sigma，条件是对所有$x$都有$x^{\mathsf T} \Sigma x = \lvert x \rvert^2$。它对$\Sigma = I_n$成立。反过来，满足此条件的习题公式对所有$x$和$y$给出$4 x^{\mathsf T} \Sigma y = \lvert x + y \rvert^2 - \lvert x - y \rvert^2 = 4 \langle x, y \rangle$。当$x = e_i$且$y = e_j$时，这就是$\Sigma_{ij} = \langle e_i, e_j \rangle$。

*第二部分。* $\lvert X \rvert^2 = \operatorname{tr}(X X^{\mathsf T})$，而迹是各分量的有限和。所以$\mathbb{E} \lvert X \rvert^2 = \operatorname{tr} \Sigma = \operatorname{tr} I_n = n$。

*第三部分。* 变量$\langle X, Y \rangle^2$非负，且联合分布是乘积形式。所以可以用托内利定理（@thm:fub-tonelli），先对$Y$取平均。固定$x$时，由第一部分，$\mathbb{E} \langle x, Y \rangle^2 = \lvert x \rvert^2$。所以由第二部分，$\mathbb{E} \langle X, Y \rangle^2 = \mathbb{E} \lvert X \rvert^2 = n$。
:::

::: solution exr:rvd-whitening
1. $\mathbb{E}[A X (AX)^{\mathsf T}] = A \Sigma A^{\mathsf T} = (A \Sigma^{1/2}) (A \Sigma^{1/2})^{\mathsf T}$。当且仅当$Q = A \Sigma^{1/2}$正交时，它等于$I_n$，此时$A = Q \Sigma^{-1/2}$。
2. 设$B = \Sigma^{1/2}$。它正定，且$\det B = \delta$。它的特征值记为$b_1, b_2$。因为$(b_1 + b_2)^2 = b_1^2 + b_2^2 + 2 b_1 b_2 = \operatorname{tr} \Sigma + 2 \delta$，所以$\operatorname{tr} B = \tau$。凯利-哈密顿定理给出$B^2 - \tau B + \delta I = 0$，并且$B^2 = \Sigma$。所以$B = (\Sigma + \delta I)/\tau$。
3. $\det \Sigma = 4 - 2.25 = 1.75$，所以$\delta = 1.3229$，$\tau = \sqrt{5 + 2.6458} = 2.7651$。对称$2 \times 2$矩阵的行是$(p, q)$和$(q, r)$，其逆矩阵的行是$(r, -q)$和$(-q, p)$，再除以行列式。结果是
$$ \Sigma^{1/2} = \begin{pmatrix} 1.925 & 0.542 \\ 0.542 & 0.840 \end{pmatrix} , \qquad \Sigma^{-1/2} = \begin{pmatrix} 0.635 & -0.410 \\ -0.410 & 1.455 \end{pmatrix} . $$
:::

::: solution exr:rvd-variance-half
1. 由凸性，$\Gamma(\frac n2)^2 \le \Gamma(\frac{n-1}2) \, \Gamma(\frac{n+1}2) = \frac{2}{n-1} \, \Gamma(\frac{n+1}{2})^2$。由@eq:rvd-mean-length，$(\mathbb{E} \lvert g \rvert)^2 = 2 \, \Gamma(\frac{n+1}{2})^2 / \Gamma(\frac n2)^2 \ge n - 1$。所以$\operatorname{Var} \lvert g \rvert \le 1$。当$n = 1$时，方差是$1 - \frac2\pi$。
2. 令$z = \sqrt a$，$a - 1 = (z-1)(z+1)$。此时左边是下列式子的绝对值：
$$ (z - 1) \Big( 1 - \frac{z+1}{2} + \frac{(z-1)(z+1)^2}{8} \Big) = (z-1)^2 \, \frac{(z+1)^2 - 4}{8} = \frac{(z-1)^3 (z+3)}{8} . $$
右边是$\frac12 \lvert z - 1 \rvert^3 (z+1)^3$，且$z + 3 \le 3(z+1) \le 4 (z+1)^3$。
3. 变量$Y_i = g_i^2 - 1$具有$\mathbb{E}[Y_i^2] = 2$和$\mathbb{E}[Y_i^4] = 105 - 4 \cdot 15 + 6 \cdot 3 - 4 + 1 = 60$。在$\mathbb{E}[(\sum Y_i)^4]$中，仅保留配对相等的项，因此它是$60 n + 3 n(n-1) \cdot 4 = 12 n^2 + 48 n$。除以$n^2$和$n^4$得到两个公式。由柯西-施瓦茨不等式
$$ \mathbb{E} \lvert a - 1 \rvert^3 \le \Big( \frac2n \cdot \frac{12 n^2 + 48 n}{n^4} \Big)^{1/2} \le \frac{C}{n^{3/2}} . $$
第二部分和$\mathbb{E}[a] = 1$给出$\mathbb{E} \sqrt a = 1 - \frac{1}{4n} + \rho_n$，其中$\lvert \rho_n \rvert \le C n^{-3/2}$。所以$(\mathbb{E} \lvert g \rvert)^2 = n (\mathbb{E} \sqrt a)^2 = n - \frac12 + \rho_n'$，其中$\lvert \rho_n' \rvert \le C n^{-1/2}$，并且$\operatorname{Var} \lvert g \rvert = n - (\mathbb{E} \lvert g \rvert)^2 \to \frac12$。
:::

::: solution exr:rvd-archimedes
1. 当$n = 3$且$k = 1$时，@eq:rvd-coordinates中的指数是$0$，所以在这个区间上密度是常数：该区间为$[-1, 1]$。高度是$h$的带，其概率是$\frac h2$，面积是$\frac h2 \cdot 4\pi = 2 \pi h$。
2. 平面位于高度$\pm \sin 30^\circ = \pm \frac12$，所以$h = 1$，所占份额是$\frac12$。这个带的表面有一半在带内。
3. 指数$\frac{n-3}{2}$仅在$n = 2$时为负。此时$\theta_1$的密度是$\frac{1}{\pi \sqrt{1 - x^2}}$。当$n = 1$时，全部质量都集中在两端。
:::

::: solution exr:rvd-two-random
1. $\sqrt n \, \theta$和$\sqrt n \, \theta'$是独立且各向同性的。@prop:rvd-isotropic的第3部分得出$n^2 \, \mathbb{E} \langle \theta, \theta' \rangle^2 = n$。
2. 对平方用马尔可夫不等式，得到$\mathbb{P}(\lvert \langle \theta, \theta' \rangle \rvert \ge 2/\sqrt n) \le \frac14$。对于固定的$\theta'$，@eq:rvd-density-bound之后的界给出$\mathbb{P}(\lvert \langle \theta, \theta' \rangle \rvert \le \frac{1}{2 \sqrt n}) \le 0.4$。托内利定理对随机的$\theta'$给出同样的结论。其余部分的概率至少是$1 - 0.25 - 0.4 = 0.35$。
3. 当$n = 2$时，密度中的指数是$-\frac12$，且它在$0$处不是最大值，所以不能用$c_2$作为它的上界。$\theta$和$\theta'$的夹角在$[0, \pi]$上均匀分布。所以概率是$\frac2\pi \arcsin \frac{1}{2 \sqrt2} = 0.230$。
:::

::: solution exr:rvd-basis-norm
1. 设$s > 0$。对单位向量$x$，若$y_i = x_i^2$，则其均值为$F(y) = \frac1n \sum_i e^{n y_i / s^2}$。它在单纯形$\{ y_i \ge 0, \sum y_i = 1 \}$上是凸函数。单纯形上的点是顶点以权重$y_i$得到的平均，所以$F$至多是它在顶点处的最大值。所有顶点都给出$\frac1n (e^{n/s^2} + n - 1)$。它至多等于$2$，当且仅当$e^{n/s^2} \le n + 1$，也就是$s \ge \sqrt{n/\log(n+1)}$。
2. 由$n \ge \frac12 e^{n/K^2}$得$K \ge \sqrt{n / \log(2n)}$。这两个数的比值趋于$1$。所以，与$n$个点上的各向同性分布所能有的最小范数相比，这个基的范数几乎是最小的。
3. 点$\pm \sqrt n \, e_i$以相等的概率出现。符号不改变$\langle X, x \rangle^2$，因此二阶矩矩阵和范数相同。
:::

::: solution exr:rvd-small-ball
1. $\mathbb{E} e^{-\lambda X_i^2} \le M \int_{\mathbb{R}} e^{-\lambda x^2} \, dx = M \sqrt{\pi/\lambda}$.
2. 该事件是$\sum X_i^2 \le t^2 n$。对$\exp(-\lambda \sum X_i^2)$用马尔可夫不等式，并结合独立性，得到
$$ \mathbb{P}(\lvert X \rvert \le t \sqrt n) \le e^{\lambda t^2 n} \prod_{i=1}^n \mathbb{E} e^{-\lambda X_i^2} \le \big( e^{\lambda t^2} M \sqrt{\pi/\lambda} \big)^n . $$
取$\lambda = \frac{1}{2 t^2}$时，括号中的式子是$\sqrt e \, M \sqrt{2 \pi} \, t$。对于高斯向量，$M = 1/\sqrt{2\pi}$；而$t = 0.1$给出$(0.1 \sqrt e)^n = 0.165^n$。在@eq:rvd-norm-tail中，偏差是$0.9 \sqrt n$，并且$K^4 = \frac{64}{9}$，所以这个界只有$2 e^{-0.0046 n}$。当$t$很小时，新界趋于$0$，旧界则不然。
3. 在@ex:rvd-sparse中，$\mathbb{P}(\lvert X \rvert = 0) = (1 - p)^n > 0$。所以对每个$M$，只要$t$足够小，概率就大于$(C M t)^n$。
:::

::: solution exr:rvd-ball
1. 由@alg:rvd-sphere，并取$\mathbb{P}(\lvert U \rvert \le \rho) = \rho^n$，有$U = u^{1/n} \theta$，所以$\mathbb{E} \lvert U \rvert^2 = \int_0^1 \rho^2 \, n \rho^{n-1} \, d\rho = \frac{n}{n+2}$。因子$u^{1/n}$和$\theta$独立，所以$\mathbb{E}[U U^{\mathsf T}] = \frac{n}{n+2} \cdot \frac1n I_n$，且$X$是各向同性的。
2. 对单位向量$x$，$\lvert \langle X, x \rangle \rvert \le \sqrt{n+2} \; \lvert \langle \theta, x \rangle \rvert = \sqrt{\frac{n+2}{n}} \; \lvert \langle \sqrt n \, \theta, x \rangle \rvert$。范数随绝对值增大而增大，所以由@thm:rvd-sphere，它至多为$\sqrt{\frac{n+2}{n}} \sqrt{\frac83} \le \sqrt3 \sqrt{\frac83} = \sqrt8$。
:::

::: solution exr:rvd-five-cycle
1. 相邻点的夹角是$\frac{4\pi}{5}$，即$144$度。和是$5 \cdot \frac{1 - \cos 144^\circ}{2} = 4.5225$。
2. 设$G$为邻接矩阵。边上的和是$\sum \langle u_i, u_j \rangle = \frac12 \sum_{i,j} G_{ij} \langle u_i, u_j \rangle$。对向量的每个坐标，$G$的二次型至少是最小特征值乘以平方和。所以总和至少是$\frac12 \cdot 2 \cos \frac{4\pi}{5} \cdot 5 = 5 \cos \frac{4\pi}{5}$，且$M_v \le \frac52 (1 - \cos \frac{4\pi}{5})$，即第一部分中的值。$G$的特征值是$2 \cos \frac{2 \pi k}{5}$，特征向量是$(e^{2 \pi i k j / 5})_j$，最小特征值对应于$k = 2$。
3. 由@lem:rvd-sign-identity，每条边被切开的概率是$\frac{144}{180}$，所以均值是$5 \cdot \frac45 = 4$。一个环上的割包含偶数条边，因为走一整圈后会回到第一部分。所以$M \le 4$，并且存在刚好切$4$条边的割。两个比值都是$4/4.5225 = 0.8845$。取整后，割的值从不超过$4$，均值是$4$，所以它几乎必然等于$4$。
:::

::: solution exr:rvd-psd-grothendieck
1. 由于$B$是半正定的，$b_{ij} = \sum_k w_{ki} w_{kj}$，其中矩阵$W = B^{1/2}$满足这一等式。所以$\sum a_{ij} b_{ij} = \sum_k \big( \sum_{i,j} a_{ij} w_{ki} w_{kj} \big)$，而每个括号都是$A$的二次型的一个取值。
2. 取$g$属于由$u_i$和$s_i = \operatorname{sgn} \langle g, u_i \rangle$张成的空间。由@lem:rvd-sign-identity
$$ 1 \ge \mathbb{E} \sum_{i,j} a_{ij} s_i s_j = \frac2\pi \sum_{i,j} a_{ij} \arcsin \langle u_i, u_j \rangle . $$
反三角函数 arcsine 由$\arcsin s = s + \sum_{q \ge 3, \text{ odd}} \gamma_q s^q$给出，其中$\gamma_q > 0$，级数在$\lvert s \rvert \le 1$时收敛。由@eq:rvd-tensor-power可知，矩阵$(\langle u_i, u_j \rangle^q)_{i,j}$是内积矩阵，所以它是半正定的。第一部分表明，每一项含$q \ge 3$的部分都加上一个非负数。所以$\sum a_{ij} \arcsin \langle u_i, u_j \rangle \ge \sum a_{ij} \langle u_i, u_j \rangle$。
3. 在$N$向量族上，$(u, v) \mapsto \sum a_{ij} \langle u_i, v_j \rangle$是一个对称双线性型，且是半正定的：将$A$的二次型作用于每个坐标。柯西-施瓦茨不等式将其绝对值限制在$(u, u)$与$(v, v)$处取值乘积的平方根之内，而每个值最多为$\frac\pi2$（由第2部分可知）。
:::

::: solution exr:rvd-frame
1. 由@eq:rvd-frame$x = \frac1A \sum \langle x, u_i \rangle u_i$可知。因此$u_i$张成$\mathbb{R}^n$，且$N \ge n$。
2. 误差是$\frac1A \sum z_i u_i$。$z_i$彼此不相关，因此其平方的均值是$\frac{\sigma^2}{A^2} \sum \lvert u_i \rvert^2 = \frac{\sigma^2}{A^2} \, nA = \frac{n \sigma^2}{A}$。对于单位向量$A = \frac Nn$，其均值为$\frac{n^2 \sigma^2}{N}$。正交基具有$n \sigma^2$，因此多余向量将误差除以$\frac Nn$。
3. @eq:rvd-frame对于$x = u_j$得到$A \lvert u_j \rvert^2 = \sum_i \langle u_j, u_i \rangle^2 \ge \lvert u_j \rvert^4$，因此$\lvert u_j \rvert^2 \le A$。其他数字给出
$$ \sum_{i \ne j} \langle x, u_i \rangle u_i = (A I_n - u_j u_j^{\mathsf T}) \, x . $$
矩阵在$u_j$方向上有特征值$A - \lvert u_j \rvert^2$，在正交方向上有特征值$A$。对于$\lvert u_j \rvert^2 < A$，矩阵是可逆的，且$x$是已知的。对于$\lvert u_j \rvert^2 = A$，上述不等式取等号，因此$\langle u_j, u_i \rangle = 0$对所有$i \ne j$成立。那么其他数值在$x$和$x + u_j$中是相同的。
:::

::: solution exr:rvd-total-variation
*第一部分。* $\lvert f_n - \varphi_k \rvert$的积分至多为$2$，因此该界对$n < 20k$成立。两个密度的积分均为$1$，所以
$$ \int \lvert f_n - \varphi_k \rvert = 2 \int (f_n - \varphi_k)_+ = 2 \int \varphi_k \Big( \frac{f_n}{\varphi_k} - 1 \Big)_+ \le 2 \Big( \sup \frac{f_n}{\varphi_k} - 1 \Big) . $$

*第二部分。* 设$n \ge 20k$，$m = \frac{n-k-2}{2} > 0$。则对$n - s = 2m$（也就是对$s = k + 2$），$h'(s) = \frac12 - \frac{m}{n-s}$为$0$。二阶导数为$h''(s) = - \frac{m}{(n-s)^2} < 0$，所以$s_0$是最大值。对于$s \le \frac n2$，有$\lvert h''(s) \rvert \le \frac n2 \cdot \frac{4}{n^2} = \frac2n$。此外，$s_0 \le 3k \le \frac{3n}{20}$在$[0, \frac n2]$中。在$s_0$处用泰勒公式即可得证。

*第三部分。* 由@prop:rvd-coordinates可得$f_n(x) / \varphi_k(x) = b \, e^{h(\lvert x \rvert^2)}$，其中$b$为常数。$f_n$的积分是$1$，因此$b \, \mathbb{E} e^{h(S)} = 1$，上确界为$b \, e^{h(s_0)} = 1 / \mathbb{E} e^{h(S) - h(s_0)}$。结合$e^y \ge 1 + y$与第二部分
$$ \mathbb{E} e^{h(S) - h(s_0)} \ge \mathbb{E} \Big[ \Big( 1 - \frac{(S - s_0)^2}{n} \Big) \mathbf{1}\{ S \le \tfrac n2 \} \Big] \ge 1 - \mathbb{P}\big( S > \tfrac n2 \big) - \frac{2k+4}{n} . $$
这里$S$是$k$个正态变量的平方和，均值为$k$，方差为$2k$，因此$\mathbb{E}[(S - k - 2)^2] = 2k + 4 \le 6k$。使用切比雪夫不等式，取$\frac n2 - k \ge \frac{9n}{20}$和$n \ge 20$，得
$$ \mathbb{P}\big( S > \tfrac n2 \big) \le \frac{2k \cdot 400}{81 n^2} \le \frac{k}{2n} . $$
所以均值至少为$1 - w$，其中$w = 6.5 \, \frac kn \le 0.325$。积分至多为$2 \big( \frac{1}{1-w} - 1 \big) = \frac{2w}{1-w} \le \frac{13}{0.675} \cdot \frac kn \le 20 \, \frac kn$。

*第四部分.* 设$X_1, X_2, \ldots$是一个序列，其$X^{(n)} = (X_1, \ldots, X_n)$的分布对每个$n$的旋转不变。我们证明整个序列是混合型的：先从某个分布$\mu$中抽取$r \ge 0$，然后独立地抽取具有分布$N(0, r^2)$的随机变量。

*长度与方向。* 设$\theta$在$S^{n-1}$上均匀分布，且与$X = X^{(n)}$独立。由不变性可知$\mathbb{E} \, e^{i \langle \xi, X \rangle}$只依赖于$\lvert \xi \rvert$，因此$\xi$可替换为$\lvert \xi \rvert \theta$。固定$X$时，随机变量$\langle \theta, X \rangle$服从$\lvert X \rvert \, \theta_1$的分布；固定$\xi$时，随机变量$\langle \xi, \theta \rangle$服从$\lvert \xi \rvert \, \theta_1$的分布。所以
$$ \mathbb{E} \, e^{i \langle \xi, X \rangle} = \mathbb{E} \, e^{i \lvert \xi \rvert \langle \theta, X \rangle} = \mathbb{E} \, e^{i \lvert \xi \rvert \lvert X \rvert \theta_1} = \mathbb{E} \, e^{i \langle \xi , \lvert X \rvert \theta \rangle} . $$
由@prop:chf-vector-uniqueness可知，$X$服从$\lvert X \rvert \, \theta$的分布，其中$\theta$与$\lvert X \rvert$独立。$0$这一长度也是允许的。

*有限情形下的混合分布 $n$。* 设 $\mu_n$ 为 $r_n = \lvert X^{(n)} \rvert / \sqrt n$ 的分布，设 $Z$ 为 $\mathbb{R}^k$ 中的标准高斯向量。设 $n > k$。对于 $r_n$ 的固定取值 $r$，向量 $(X_1, \ldots, X_k)$ 的分布等于 $r \sqrt n \, \theta$ 的前 $k$ 个坐标。由第3部分及 Tonelli 定理可知，对于定义在 $\mathbb{R}^k$ 上的任意 Borel 函数 $f$，且满足 $\lvert f \rvert \le 1$
$$ \Big\lvert \mathbb{E} f(X_1, \ldots, X_k) - \int \mathbb{E} f(rZ) \, d\mu_n(r) \Big\rvert \le \frac{40 k}{n} . $$

*质量不会丢失。* 取 $k = 1$ 和 $a > 0$。若 $r_n > a$ 且 $\lvert Z \rvert > 1$，则 $r_n \lvert Z \rvert > a$，且 $\mathbb{P}(\lvert Z \rvert > 1) = 0.317 > \frac14$。因此，指示量 $f$ 对于 $\lvert x \rvert > a$ 的最后界限给出
$$ \mathbb{P}(\lvert X_1 \rvert > a) \ge \tfrac14 \, \mathbb{P}(r_n > a) - \frac{40}{n} . $$
这里$\mathbb{P}(\lvert X_1 \rvert > a) \to 0$等于$a \to \infty$，且与$n$无关。因此，分布族$\mu_n$是紧的。由Prokhorov定理（@thm:wconv-prokhorov），存在一个子列弱收敛到$[0, \infty)$上的分布$\mu$。

*极限。* 设$f$连续，且满足 $\lvert f \rvert \le 1$。由控制收敛定理可知，$r \mapsto \mathbb{E} f(rZ)$连续且有界。因此沿该子列，上述界给出$\mathbb{E} f(X_1, \ldots, X_k) = \int \mathbb{E} f(rZ) \, d\mu(r)$。分布$\mu$不依赖于$k$，所以这对每个$k$都成立，这就是要证的结论。

*论文。* 其定理讨论有限序列：如果$n$个变量的联合分布在旋转下不变，那么前$k$个变量的分布是混合分布，误差的阶为$k/n$。上面的第二步用常数$40$证明了这一点。我们不证明，只引用更优的界@eq:rvd-diaconis-freedman，以及阶$k/n$是最优的结论。
:::

::: solution exr:rvd-greedy
1. 以种子$1$为起点，该函数保持$108$、$161$和$214$个向量。每增加一个因子$10$的尝试次数，大约会新增$53$个向量，因此增长是对数级的：保留的向量越多，新向量能够成功加入的概率就越小。
2. 该命题给出$e^{50 \cdot 0.09 / 4} = 3.08$，因此$N = 3$。原因之一是尾部界：对一对向量，它给出$2 e^{-2.25} = 0.21$，而真实概率是$0.032$。即使使用真实数值，联合界也只能给出$N = 8$。主要损失来自要求前$N$个随机向量中没有任何坏对。贪心搜索会丢弃坏向量。
3. 在维度$1$中，所有乘积都是$\pm 1$。当$\varepsilon = 0.1$、$n = 50$时，一个典型的乘积是$1/\sqrt{50} = 0.14$，这已经过大，所以几乎每个新向量都会被拒绝。尝试$10{,}000$次只能保留$12$个向量，而正交基有$50$个。由@ex:rvd-rank可知，任何方法都找不到超过$\frac{50}{1 - 50 \cdot 0.01} = 100$个。
:::

::: solution exr:rvd-lean-trace
范数的平方是 $\sum_i X_i^2$。和的积分等于积分的和，因为每个 $X_i^2$都是可积的。结果是矩阵在 `hiso`中的迹：

```lean
open MeasureTheory

example {Ω : Type*} {mΩ : MeasurableSpace Ω} {P : Measure Ω} {n : ℕ}
    {X : Ω → EuclideanSpace ℝ (Fin n)}
    (hint : ∀ i, Integrable (fun ω ↦ X ω i * X ω i) P)
    (hiso : (Matrix.of fun i j ↦ ∫ ω, X ω i * X ω j ∂P) = (1 : Matrix (Fin n) (Fin n) ℝ)) :
    ∫ ω, ‖X ω‖ ^ 2 ∂P = n := by
  have h : ∫ ω, ‖X ω‖ ^ 2 ∂P
      = Matrix.trace (Matrix.of fun i j ↦ ∫ ω, X ω i * X ω j ∂P) := by
    simp only [EuclideanSpace.real_norm_sq_eq, Matrix.trace, Matrix.diag, Matrix.of_apply]
    simp only [pow_two]
    exact integral_finsetSum _ fun i _ ↦ hint i
  rw [h, hiso, Matrix.trace_one, Fintype.card_fin]
```

假设`hint`使证明更简短，但它由`hiso`推出。在Lean中，不可积函数的积分值为$0$，对角线上的元素是$1$。
:::
