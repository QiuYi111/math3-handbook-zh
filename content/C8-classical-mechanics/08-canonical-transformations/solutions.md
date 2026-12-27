---
title: 答案与解法
---

## 自我检测

::: answer chk:cano-opening
1. $d(aq + bp) \wedge d(cq + dp) = (ad - bc)\,dq \wedge dp$。所以该映射是正则映射，当且仅当$ad - bc = 1$。
2. 取 $\bar{q} = q/p$。则 $d\bar{q} \wedge d\bar{p} = \bigl( \frac1pdq - \frac{q}{p^2}dp \bigr) \wedge p\,dp = dq \wedge dp$。该映射在 $p > 0$上是单射的，因为 $p = \sqrt{2\bar{p}}$且 $q = p\bar{q}$。这里 $H = \bar{p}$，所以 $\bar{q}' = 1$且 $\bar{p}' = 0$。
3. 倍数$\frac1cH \circ \Phi$。设$X$为其向量场。则$\bar\omega(d\Phi X, d\Phi w) = c\,\omega(X, w) = d(H \circ \Phi)(w) = \bar\omega(X_H, d\Phi w)$。由于$d\Phi_z$是同构，有$d\Phi X = X_H$。对于$z \mapsto 2z$和$H = \frac12(q^2 + p^2)$，有$c = 4$和$\frac14H \circ \Phi = H$，如@pit:cano-one-hamiltonian所示。
:::

::: answer chk:cano-poisson
1. $\{q, H\} = p/m$和$\{p, H\} = -U'(q)$是哈密顿方程的右边部分：$q' = \{q, H\}$和$p' = \{p, H\}$。
2. $\partial_q(qp)\,\partial_p(q^ap^b) - \partial_p(qp)\,\partial_q(q^ap^b) = p \cdot bq^ap^{b - 1} - q \cdot aq^{a - 1}p^b = (b - a)q^ap^b$.
3. $\{f, g\} = 0$，因为$p$中没有出现导数。由规则2，$\{f, p_ig\} = \{f, p_i\}g + p_i\{f, g\} = \frac{\partial f}{\partial q^i}g$。
:::

::: answer chk:cano-integrals
1. $\{p_1 + p_2, H\} = -\frac{\partial H}{\partial q^1} - \frac{\partial H}{\partial q^2} = -U' + U' = 0$.
2. 这些方程是 $(q^i)' = p_i$ 和 $p_i' = -q^i$。因此得到 $f' = -q^1p_2 - p_1q^2 + p_1q^2 + q^1p_2 = 0$ 和 $g' = p_1p_2 - q^1q^2 - p_2p_1 + q^2q^1 = 0$。由 @eq:cano-bracket-coordinates，
$$ \{f, g\} = q^2 \cdot (-q^2) - p_2 \cdot p_2 + q^1 \cdot q^1 - p_1 \cdot (-p_1) = \bigl( p_1^2 + (q^1)^2 \bigr) - \bigl( p_2^2 + (q^2)^2 \bigr) . $$
这是两个振子能量差的两倍，且是一个积分。
3. 对于$\mathbf{M} \ne \mathbf{0}$，$\lvert\mathbf{A}\rvert^2 = k^2e^2 = k^2 + 2H\lvert\mathbf{M}\rvert^2/m$。这同样适用于$\mathbf{M} = \mathbf{0}$，其中$\mathbf{A} = -k\mathbf{q}/\lvert\mathbf{q}\rvert$。乘以$m/(-2H)$：$\lvert\mathbf{D}\rvert^2 = mk^2/(-2H) - \lvert\mathbf{M}\rvert^2$。
:::

::: answer chk:cano-tests
1. $\{q + p^2, p\} = 1$，因此第一个映射是正则的。它是一种漂移。$\{qp, p\} = p$在$p > 0$的全部范围内不等于$1$，所以第二个不是。
2. $h'(q) = 3q^2$，所以$\hat{h}(q, p) = (q^3, p/(3q^2))$。在$\mathbb{R}$上，映射$h$是双射，但$h'(0) = 0$。它的逆在$0$处不可微，所以$h$不是微分同胚。
3. 平移的生成元是常向量场$\mathbf{a}$，所以$M_\xi = \mathbf{a} \cdot \mathbf{p}$。缩放的生成元是$\mathbf{q}$，所以$M_\xi = \mathbf{q} \cdot \mathbf{p}$。
:::

::: answer chk:cano-darboux
1. 用$X = r$取$Y = r\theta$：$dr \wedge d(r\theta) = r\,dr \wedge d\theta$。用$Y = \theta$取$X = \frac12r^2$。这两个映射在给定集合上都是单射的。
2. $X = x$ 和 $Y = y + \frac13y^3$。
3. 这个形式不是闭的：$d\sigma = 2q^2\,dq^2 \wedge dq^1 \wedge dp_1$，并且当$q^2 \ne 0$时这不是$0$。有正则坐标的形式是闭的。
:::

::: answer chk:cano-integrators
1. $p_+ = p - hq$和$q_+ = q + hp - h^2q$。按顺序$(q, p)$，矩阵是$\begin{pmatrix} 1 - h^2 & h \\ -h & 1 \end{pmatrix}$，其行列式为$1 - h^2 + h^2 = 1$。
2. 将函数写成 $p^2 + q(q - hp)$。我们有 $q_+ - hp_+ = q$。因此新值是 $p_+^2 + q_+q = p^2 - 2hpq + h^2q^2 + q^2 + hpq - h^2q^2 = p^2 - hpq + q^2$。
3. 二次型$p^2 - hqp + q^2$在$h < 2$时正定。此时所有点始终在一个椭圆上。对于$h = 2$，矩阵的迹为$-2$，该矩阵不是$-I$，点可以以线性速度增长到无穷。对于$h > 2$，迹$2 - h^2$小于$-2$。存在一个小于$-1$的特征值，大多数点会以指数速度增长到无穷。
:::

::: answer chk:cano-link-c1
1. 商为$1.44 \cdot 10^{-2}/(4.58 \cdot 10^{-4}) \approx 31$，接近$2^5$。所以这里的能量误差约为$th^5$。这比$4$阶方法的一般上界$th^4$更好。
2. 在水平集上$\tilde{H}$为常数，且$p = 0$在初始时刻成立。所以在有界时间内$H(z_k) - H(z_0) = \frac{h}{2}p\sin q + O(h^2)$成立。到一阶，它为$0$，其中$p = 0$在两个转向点成立，$q = 0$在最低点成立。
:::

## 练习题

::: solution exr:cano-quarter-turn
由$Q^i = p_i$和$P_i = -q^i$得$\sum dQ^i \wedge dP_i = -\sum dp_i \wedge dq^i = \sum dq^i \wedge dp_i$。取两倍得$(q, p) \mapsto (-q, -p)$。该映射的矩阵为$J$，且$J^2 = -I$。
:::

::: solution exr:cano-squares
$\frac{\partial q^2}{\partial q}\frac{\partial p^2}{\partial p} - \frac{\partial q^2}{\partial p}\frac{\partial p^2}{\partial q} = 2q \cdot 2p - 0 = 4qp$。规则也给出相同结果：$\{q^2, p^2\} = 2q\{q, p^2\} = 2q \cdot 2p\{q, p\} = 4qp$。
:::

::: solution exr:cano-scaling
$\sum d(aq^i) \wedge d(bp_i) = ab\,\omega$。因此，该映射为典范变换，当且仅当$ab = 1$。取$a = c$和$b = 1/c$时，此条件成立。
:::

::: solution exr:cano-bracket-rules
1. 由@eq:cano-bracket可知，括号为$\omega(X_f, X_g)$。域$X_f$关于$f$呈线性依赖，因为$df$具有线性性质，且$\omega$是非退化的。因此，括号是双线性的。它具有反对称性，因为$\omega$具有反对称性。
2. $\{fg, h\} = d(fg)(X_h) = f\,dg(X_h) + g\,df(X_h) = f\{g, h\} + \{f, h\}g$。对于常数$c$，有$dc = 0$，因此$\{c, f\} = 0$，且$\{f, c\} = -\{c, f\} = 0$。
3. 链式法则给出$d\bigl( F(f_1, \dots, f_k) \bigr) = \sum_j\frac{\partial F}{\partial x_j}(f_1, \dots, f_k)\,df_j$。将两边作用于$X_h$。
:::

::: solution exr:cano-angular
由@prop:triple-product，得$\mathbf{a} \cdot \mathbf{M} = \mathbf{a} \cdot (\mathbf{q} \times \mathbf{p}) = \mathbf{p} \cdot (\mathbf{a} \times \mathbf{q}) = \mathbf{q} \cdot (\mathbf{p} \times \mathbf{a})$。因此，$\mathbf{a} \cdot \mathbf{M}$关于$\mathbf{q}$的梯度为$\mathbf{p} \times \mathbf{a}$，关于$\mathbf{p}$的梯度为$\mathbf{a} \times \mathbf{q}$。故
$$ \{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{q}\} = -(\mathbf{a} \times \mathbf{q}) \cdot \mathbf{b} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{q} , \qquad \{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{p}\} = (\mathbf{p} \times \mathbf{a}) \cdot \mathbf{b} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{p} . $$
取$\mathbf{a} = \mathbf{e}_i$和$\mathbf{b} = \mathbf{e}_j$，得$\mathbf{e}_i \times \mathbf{e}_j = \sum_k\varepsilon_{ijk}\mathbf{e}_k$，它们正是@eq:cano-angular的前两个公式。

设$\delta f = \{\mathbf{a} \cdot \mathbf{M}, f\}$，其中向量对每个分量成立。这些公式表明$\delta\mathbf{q} = \mathbf{q} \times \mathbf{a}$和$\delta\mathbf{p} = \mathbf{p} \times \mathbf{a}$。由乘积法则，$\delta$对乘积的作用与导数相同。因此
$$ \delta\mathbf{M} = (\mathbf{q} \times \mathbf{a}) \times \mathbf{p} + \mathbf{q} \times (\mathbf{p} \times \mathbf{a}) = \mathbf{p} \times (\mathbf{a} \times \mathbf{q}) + \mathbf{q} \times (\mathbf{p} \times \mathbf{a}) = -\mathbf{a} \times (\mathbf{q} \times \mathbf{p}) = \mathbf{M} \times \mathbf{a} , $$
由叉积的雅可比恒等式得。随后得$\{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{M}\} = \mathbf{b} \cdot (\mathbf{M} \times \mathbf{a}) = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{M}$，由此得到第三个公式。

接下来，$\delta\lvert\mathbf{q}\rvert^2 = 2\mathbf{q} \cdot (\mathbf{q} \times \mathbf{a}) = 0$，对$\lvert\mathbf{p}\rvert^2$也有同样的结果。并且有$\delta(\mathbf{q} \cdot \mathbf{p}) = (\mathbf{q} \times \mathbf{a}) \cdot \mathbf{p} + \mathbf{q} \cdot (\mathbf{p} \times \mathbf{a}) = \mathbf{a} \cdot (\mathbf{p} \times \mathbf{q}) + \mathbf{a} \cdot (\mathbf{q} \times \mathbf{p}) = 0$。由@eq:cano-bracket-chain，关于这三个量的函数$f$满足$\delta f = 0$。最后，$\delta\lvert\mathbf{M}\rvert^2 = 2\mathbf{M} \cdot (\mathbf{M} \times \mathbf{a}) = 0$。
:::

::: solution exr:cano-linear
设$\Phi(z) = Pz$。其导数处处为$P$，因此$(\Phi^*\omega)(u, w) = \omega(Pu, Pw) = u^{\mathsf T}P^{\mathsf T}JPw$。对一切$u, w$都有$u^{\mathsf T}Jw$，当且仅当$P^{\mathsf T}JP = J$。因此，1 与 2 等价。

设 2 成立。则 $(J^{-1}P^{\mathsf T}J)P = I$。因此平方矩阵 $P$可逆，其逆为 $P^{-1} = J^{-1}P^{\mathsf T}J = -JP^{\mathsf T}J$。由 $PP^{-1} = I$得 $PJ^{-1}P^{\mathsf T}J = I$，所以 $PJ^{-1}P^{\mathsf T} = J^{-1}$。由于 $J^{-1} = -J$，此值为 3。条件 3 对于 $P$等价于条件 2 对于 $P^{\mathsf T}$。上述步骤应用于 $P^{\mathsf T}$，意味着条件 3 对于 $P^{\mathsf T}$成立，且这即是 $P^{\mathsf T}JP = J$。

若$\Phi$是典范变换，则$\Phi^*(\omega^n) = \omega^n$。形式$\omega^n$是坐标体积形式的非零常数倍。因此，由@prop:dfm-top-pullback得$\det P = 1$。当$n = 1$时，有$\Phi^*(dq \wedge dp) = \det P\,dq \wedge dp$，因此$\det P = 1$是充分条件。
:::

::: solution exr:cano-euler-canonical
用@ex:cano-shears的记号，这一步是$L_h \circ K_h$。踢击$K_h$把$W \times \mathbb{R}^n$映到自身，其光滑逆映射为$K_{-h}$。漂移$L_h$是$\mathbb{R}^{2n}$的微分同胚，逆映射为$L_{-h}$。由@ex:cano-shears，两者都是典范映射。因此，它们的复合是到$L_h(W \times \mathbb{R}^n)$的典范微分同胚，且该集合是开集。
:::

::: solution exr:cano-verlet-composition
$S_h = K_{h/2} \circ L_h \circ K_{h/2}$依次为：先从$p$取$p_{1/2}$，再取$q_+$，最后取$p_+$，其中梯度在$q_+$处计算。这步恰在$L_h(K_{h/2}(q, p))$位于$W \times \mathbb{R}^n$中时有定义，且该集合是开集。这三个映射都是到开集的典范微分同胚，因此$S_h$也是。其逆映射为$K_{h/2}^{-1} \circ L_h^{-1} \circ K_{h/2}^{-1} = K_{-h/2} \circ L_{-h} \circ K_{-h/2} = S_{-h}$。它定义在$S_h$的像上：从$(q_+, p_+)$出发，踢击会回到$p_{1/2}$，漂移会回到$q \in W$。
:::

::: solution exr:cano-log-map
我们有 $Q_q = -1/q$、$Q_p = \cot p$、$P_q = \cot p$ 和 $P_p = -q/\sin^2p$。所以
$$ \{Q, P\} = Q_qP_p - Q_pP_q = \frac1{\sin^2p} - \cot^2p = 1 , $$
由@thm:cano-characterization，该映射是典范的。由于$e^Q = \sin p/q$，得$Pe^Q = \cos p$。在$(0, \pi)$上余弦函数是单射，因此$(Q, P)$唯一确定$p$，进而得$q = e^{-Q}\sin p$。
:::

::: solution exr:cano-polar-lift
由@prop:cano-cotangent-lift，提升满足$p_x\,dx + p_y\,dy = p_r\,dr + p_\theta\,d\theta$。代入$x = r\cos\theta$和$y = r\sin\theta$，左边为$(p_x\cos\theta + p_y\sin\theta)\,dr + (-p_xr\sin\theta + p_yr\cos\theta)\,d\theta$。因此$p_r = (xp_x + yp_y)/r$且$p_\theta = xp_y - yp_x$。分量为$(p_x, p_y)$的向量沿单位向量$(\cos\theta, \sin\theta)$的分量为$p_r$，沿$(-\sin\theta, \cos\theta)$的分量为$p_\theta/r$。所以$\frac12(p_x^2 + p_y^2) = \frac12\bigl( p_r^2 + p_\theta^2/r^2 \bigr)$。
:::

::: solution exr:cano-jacobi
1. 由于$X_fh = \{h, f\}$，有$[X_f, X_g]h = X_f(X_gh) - X_g(X_fh) = \{\{h, g\}, f\} - \{\{h, f\}, g\}$。由@eq:cano-bracket-fields，这是$-X_{\{f, g\}}h = -\{h, \{f, g\}\}$。由反对称性，得$\{\{h, g\}, f\} = \{f, \{g, h\}\}$和$-\{\{h, f\}, g\} = \{g, \{h, f\}\}$。所以
$$ \{f, \{g, h\}\} + \{g, \{h, f\}\} + \{h, \{f, g\}\} = 0 . $$

2. 括号$\{g, h\}$是$g$的一阶导数与$h$的一阶导数乘积之和。再与$f$取括号，会再求一次导。因此，用乘积法则后，每一项都是一个常数乘以某个函数的二阶导数与另两个函数的一阶导数之积。令$S_f$、$S_g$、$S_h$分别为含$f$、$g$、$h$二阶导数的各项之和。@eq:cano-jacobi的左边是$S_f + S_g + S_h$。

$S_f$中的各项来自$\{g, \{h, f\}\} + \{h, \{f, g\}\}$。由于$\{h, f\} = -X_hf$和$\{g, F\} = -X_gF$，第一项为$X_g(X_hf)$。同理$\{h, \{f, g\}\} = -X_h(X_gf)$。和为$[X_g, X_h]f$。由@prop:vff-bracket-coordinates，这只含$f$的一阶导数，因为二阶导数相互抵消。因此$S_f = 0$。对$f, g, h$作循环置换时，@eq:cano-jacobi的左边不变。因此$S_g = S_h = 0$也成立。
:::

::: solution exr:cano-characterization
设$\Phi$为标准形式。由@prop:cano-fields和@eq:cano-bracket-derivative可知，
$$ \{f \circ \Phi, g \circ \Phi\} = df\bigl( d\Phi\,X_{g \circ \Phi} \bigr) = df(X_g) \circ \Phi = \{f, g\} \circ \Phi . $$
现在设$\Phi$保持所有括号不变。那么对一切$f$、$g$和$z$，$df\bigl( d\Phi_z X_{g \circ \Phi}(z) \bigr) = df\bigl( X_g(\Phi(z)) \bigr)$成立。在$\Phi(z)$处的每个余向量都是某个$df$的取值，因此这两个向量相等。对每个$g$，这就是@eq:cano-fields；而@prop:cano-fields表明$\Phi$是典范的。

在典范坐标中，$\omega$和$\bar\omega$的矩阵都是$J$。所以$(\Phi^*\bar\omega)_z(u, w) = \bar\omega(Du, Dw) = u^{\mathsf T}D^{\mathsf T}JDw$，并且在$z$处$\Phi^*\bar\omega = \omega$，当且仅当在$z$处$D^{\mathsf T}JD = J$。覆盖的坐标可达到每个$z$，因此，在一切点检验条件 1 等价于@eq:cano-canonical。由@prop:cano-linear（用于矩阵$D(z)$），在点$z$处检验条件 1 和 2 是等价的。$D$的各行是分量$\Phi^1, \dots, \Phi^{2n}$的转置梯度，即$Q^1, \dots, Q^n, P_1, \dots, P_n$。因此，$DJD^{\mathsf T}$中第$a$行第$b$列的元素为$(\nabla\Phi^a)^{\mathsf T}J\,\nabla\Phi^b = \{\Phi^a, \Phi^b\}$。所有元素都与$J$的相应元素相等，当且仅当条件 3 成立。由反对称性可得$\{P_j, Q^i\} = -\delta^i_j$。
:::

::: solution exr:cano-darboux-planar
对于$(x, y) \in R$，从$(x, y_0)$到$(x, y)$的线段位于$R$内，因此$Y$是有定义的。代入$s = y_0 + \tau(y - y_0)$得
$$ Y(x, y) = (y - y_0)\int_0^1f\bigl( x, y_0 + \tau(y - y_0) \bigr)\,d\tau . $$
被积函数关于$(\tau, x, y)$光滑。由@lem:li-differentiate-under，该积分具有连续偏导数，且这些偏导数仍是同类型的积分。由归纳法，$Y$光滑。微积分基本定理给出$\partial Y/\partial y = f$。所以
$$ dX \wedge dY = dx \wedge \Bigl( \frac{\partial Y}{\partial x}\,dx + f\,dy \Bigr) = f\,dx \wedge dy = \sigma . $$
映射$(X, Y)$是单射：$X$给出$x$；对固定的$x$，函数$f(x, \cdot)$在区间上连续且无零点，因此符号不变，于是$Y(x, \cdot)$严格单调。其导数的行列式为$f \ne 0$。由@thm:inverse-function，该映射是局部微分同胚。单射的局部微分同胚是到某个开集上的微分同胚。

取$f = y$和$y_0 = 0$，得$Y = \frac12y^2$。于是$dX \wedge dY = \sigma$，但点$(x, y)$和$(x, -y)$的像相同。
:::

::: solution exr:cano-kepler-algebra
法则$\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = (\mathbf{a} \cdot \mathbf{c})\mathbf{b} - (\mathbf{a} \cdot \mathbf{b})\mathbf{c}$给出$\mathbf{p} \times \mathbf{M} = \lvert\mathbf{p}\rvert^2\mathbf{q} - (\mathbf{q} \cdot \mathbf{p})\mathbf{p} = \mathbf{W}$。因此$m\mathbf{A} = \mathbf{W} - mk\,\mathbf{u}$。设$s = \lvert\mathbf{p}\rvert^2$，$\sigma = \mathbf{q} \cdot \mathbf{p}$，$r = \lvert\mathbf{q}\rvert$，$N_{ij} = q^ip_j - q^jp_i = \sum_k\varepsilon_{ijk}M_k$。

先计算与$\mathbf{M}$的括号。在@exr:cano-angular的解中，$\delta = \{\mathbf{a} \cdot \mathbf{M}, \cdot\}$满足$\delta\mathbf{q} = \mathbf{q} \times \mathbf{a}$和$\delta\mathbf{p} = \mathbf{p} \times \mathbf{a}$，且在$s$、$\sigma$和$r$上为$0$。向量$\mathbf{A}$是$\mathbf{q}$和$\mathbf{p}$的组合，系数是$s$、$\sigma$和$r$的函数。因此$\delta\mathbf{A} = \mathbf{A} \times \mathbf{a}$，且$\{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{A}\} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{A}$。

接下来计算$\mathbf{W}$的括号。由@eq:cano-bracket-coordinates
$$ \{q^i, s\} = 2p_i , \quad \{q^i, \sigma\} = q^i , \quad \{p_i, \sigma\} = -p_i , \quad \{s, \sigma\} = -2s , \quad \{s, p_i\} = 0 . $$
利用乘积法则我们得到
$$ \{sq^i, sq^j\} = 2s(p_iq^j - q^ip_j) = -2sN_{ij} , \qquad \{\sigma p_i, \sigma p_j\} = -\sigma p_ip_j + \sigma p_ip_j = 0 , $$
$$ \{sq^i, \sigma p_j\} = sq^ip_j + s\sigma\delta_{ij} - 2sq^ip_j = s\sigma\delta_{ij} - sq^ip_j . $$
所以 $\{W_i, W_j\} = -2sN_{ij} - \{sq^i, \sigma p_j\} + \{sq^j, \sigma p_i\} = -2sN_{ij} + s(q^ip_j - q^jp_i) = -sN_{ij}$。

现在来看混合括号。函数 $u_j$仅依赖于 $\mathbf{q}$和 $\partial u_j/\partial q^l = (\delta_{jl} - u_ju_l)/r$，且 $\partial W_i/\partial p_l = 2p_lq^i - q^lp_i - \sigma\delta_{il}$。由于 $\sum_lq^l(\delta_{jl} - u_ju_l) = 0$，
$$ \{W_i, u_j\} = -\sum_l\frac{\partial W_i}{\partial p_l}\frac{\partial u_j}{\partial q^l} = -\frac1r\bigl( 2q^ip_j - \sigma u_iu_j - \sigma\delta_{ij} \bigr) , $$
其中使用了$2q^iu_j(\mathbf{u} \cdot \mathbf{p}) = 2\sigma u_iu_j$。最后两项关于$i$和$j$对称。因此$\{W_i, u_j\} + \{u_i, W_j\} = \{W_i, u_j\} - \{W_j, u_i\} = -\frac2rN_{ij}$。由于$\{u_i, u_j\} = 0$，
$$ m^2\{A_i, A_j\} = -sN_{ij} + mk\,\frac2rN_{ij} = -2m\Bigl( \frac{s}{2m} - \frac kr \Bigr)N_{ij} = -2mH\,N_{ij} . $$
这是@eq:cano-lenz-brackets的第二个公式。

对于缩放向量：函数$M_i$和$A_i$在所有运动中保持不变，因此$\{M_i, H\} = \{A_i, H\} = 0$由@prop:cano-first-integral得出。将$\mathbf{D} = c\mathbf{A}$用$c = \sqrt{m/(-2H)}$表示，得到$H$上的光滑函数$N_-$。由@eq:cano-bracket-chain可知，$c$与$M_i$、$A_i$和$c$的所有括号均为$0$。所以$\{M_i, D_j\} = c\{M_i, A_j\}$和$\{D_i, D_j\} = c^2\{A_i, A_j\} = \frac{m}{-2H} \cdot \frac{-2H}{m}N_{ij} = N_{ij}$。此外$\{D_i, H\} = 0$。

为说明独立性，令$\mathbf{a} \cdot \mathbf{M} + \mathbf{b} \cdot \mathbf{D} = 0$在$N_-$上等于零。圆轨道上的状态满足$\mathbf{A} = \mathbf{0}$，因为$\lvert\mathbf{A}\rvert = ke$（@cor:nwtn-orbit-from-a）。此时$\mathbf{M}$可以取任意方向，因此$\mathbf{a} = \mathbf{0}$。当$\mathbf{p} = \mathbf{0}$时，状态满足$H = -k/r < 0$和$\mathbf{A} = -k\mathbf{u}$。因此$\mathbf{D}$可以取任意方向，从而$\mathbf{b} = \mathbf{0}$。

还需找出同构。由@eq:cano-so4可知，张成的空间在括号运算下封闭，且
$$ \{\mathbf{a} \cdot \mathbf{M} + \mathbf{b} \cdot \mathbf{D}, \; \mathbf{a}' \cdot \mathbf{M} + \mathbf{b}' \cdot \mathbf{D}\} = (\mathbf{a} \times \mathbf{a}' + \mathbf{b} \times \mathbf{b}') \cdot \mathbf{M} + (\mathbf{a} \times \mathbf{b}' + \mathbf{b} \times \mathbf{a}') \cdot \mathbf{D} . $$
矩阵$R(\mathbf{a}, \mathbf{b})$恰好是反对称$4 \times 4$矩阵。在$RR' - R'R$中，左上块是$[\hat{\mathbf{a}}, \hat{\mathbf{a}}'] - (\mathbf{b}\mathbf{b}'^{\mathsf T} - \mathbf{b}'\mathbf{b}^{\mathsf T})$。由于$(\mathbf{b}\mathbf{b}'^{\mathsf T} - \mathbf{b}'\mathbf{b}^{\mathsf T})\mathbf{x} = \mathbf{b}(\mathbf{b}' \cdot \mathbf{x}) - \mathbf{b}'(\mathbf{b} \cdot \mathbf{x}) = -(\mathbf{b} \times \mathbf{b}') \times \mathbf{x}$，且由@prop:lgp-so3-cross可知，该块属于向量$\mathbf{a} \times \mathbf{a}' + \mathbf{b} \times \mathbf{b}'$。右上块是$\mathbf{a} \times \mathbf{b}' - \mathbf{a}' \times \mathbf{b} = \mathbf{a} \times \mathbf{b}' + \mathbf{b} \times \mathbf{a}'$。因此$\mathbf{a} \cdot \mathbf{M} + \mathbf{b} \cdot \mathbf{D} \mapsto R(\mathbf{a}, \mathbf{b})$将括号映射到交换子。由独立性可知，该映射定义良好且是双射。所以它是到$\mathfrak{so}(4)$的同构。特别地，张成的空间满足雅可比恒等式，这是@thm:cano-jacobi-identity所要求的。
:::

::: solution exr:cano-moser
1. $\int_M(\mu_1 - \mu_0) = 0$. 由@thm:drc-top-cohomology可知，$\mu_1 - \mu_0$在$H^n(M)$中的类是$0$，因此存在光滑$(n - 1)$-形式$\alpha$，使得$\mu_1 - \mu_0 = d\alpha$成立。当$0 \le t \le 1$时，形式$\mu_t = (1 - t)\mu_0 + t\mu_1$是正的。由于$M$是紧致的，因此在包含$[0, 1]$的开区间$I$内，它对所有$t$都是正的。在点$p$处，线性映射$Z \mapsto i_Z\mu_t$从$T_pM$到交错$(n - 1)$-形式，且是单射，因为$\mu_t \ne 0$。两个空间的维数都是$n$，所以它是双射。在局部坐标图中，$Z_t$是一个线性方程组的解，该方程组的系数矩阵可逆，并且光滑依赖于$(t, p)$。因此，$Z_t$存在且唯一，并且作为$(t, p)$的函数是光滑的。

2. 在$I \times M$上令$\hat{Z} = \partial_t + Z_t$。它的积分曲线是$(t, \psi_t(p))$，只差时间的平移。只要$t$属于$[0, 1]$，这些曲线就保持在紧集$[0, 1] \times M$内。所以它们对所有这些时间都存在，正向和负向都是如此。由@thm:vff-fundamental-flows可知，对$0 \le t \le 1$，$\psi_t$是$M$的微分同胚。

设$\hat\mu$是定义在$I \times M$上的$n$形式，其在$(t, p)$处的系数为$\mu_t$，且无$dt$。设$j_t(p) = (t, p)$，令$\Theta$为$\hat{Z}$的流。则$\Theta_t \circ j_0 = j_t \circ \psi_t$且$j_t^*\hat\mu = \mu_t$。因此$\psi_t^*\mu_t = j_0^*\Theta_t^*\hat\mu$，并由@lem:tlie-flow-derivative。
$$ \frac{d}{dt}\psi_t^*\mu_t = j_0^*\Theta_t^*\mathcal{L}_{\hat{Z}}\hat\mu = \psi_t^*\bigl( j_t^*\mathcal{L}_{\hat{Z}}\hat\mu \bigr) . $$
这里$i_{\hat{Z}}\hat\mu$是把$i_{Z_t}\mu_t$去掉$dt$项，再加上$d\hat\mu = dt \wedge \partial_t\mu_t + d\mu_t$，其中$d\mu_t$是在$M$上取的。由 Cartan 公式 (@thm:dfm-cartan) 和$j_t^*dt = 0$可得
$$ j_t^*\mathcal{L}_{\hat{Z}}\hat\mu = d(i_{Z_t}\mu_t) + \partial_t\mu_t + i_{Z_t}d\mu_t = -d\alpha + (\mu_1 - \mu_0) + 0 = 0 . $$
所以$\psi_t^*\mu_t$与$t$无关。在$t = 0$处为$\mu_0$，在$t = 1$处为$\psi_1^*\mu_1$。

3. 取一个坐标图，使该点的坐标为$0$。由@thm:form-symplectic-basis可作线性变换，使得在该点$0$处有$\omega = \omega_0 = \sum dq^i \wedge dp_i$。令$\omega_t = \omega_0 + t(\omega - \omega_0)$。在$0$处，对每个$t$都有$\omega_0$，因此其行列式在该点不为$0$。行列式在$(t, z)$上连续，而$[0, 1]$是紧的。于是存在以$0$为中心的球$B$，以及包含$[0, 1]$的开区间$I$，使得对$t \in I$和$B$中的所有点，$\omega_t$都是非退化的。

形式$\omega - \omega_0$是闭的。由@thm:drc-poincare-lemma可知，它在$B$上为$d\alpha$。从$\alpha$中减去以$\alpha$在$0$处的系数为常系数的形式。这个新形式是闭的，因此$d\alpha$不变，且现在在$0$处有$\alpha = 0$。令$i_{Z_t}\omega_t = -\alpha$。由于$\omega_t$非退化，且$Z_t(0) = 0$，该方程有唯一光滑解。

曲线$\psi_t(0) = 0$对$0 \le t \le 1$存在。$\hat{Z}$的流的定义域是开集，并包含$[0, 1] \times \{(0, 0)\}$。因此$\psi_1$在$0$的邻域$V$上有定义，并且是到$0$的某个开邻域的微分同胚。第2部分的计算对用$\omega_t$代替$\mu_t$的情形仍然成立，因为$d\omega_t = 0$。它给出在$V$上的$\psi_1^*\omega = \omega_0$。所以$\psi_1^{-1}$与坐标图复合，就在该点附近给出了$\omega$的标准坐标。
:::

::: solution exr:cano-modified-hamiltonian
1. 由@eq:cano-bracket-derivative可知，$\mathsf{A}$是沿$X_T$的导数。$X_T$在时间$s$上的流是按$L_s$平移，因此有$\frac{d}{ds}(G \circ L_s) = (\mathsf{A}G) \circ L_s$。因此，$G \circ L_s$的泰勒级数是$\sum\frac{s^j}{j!}\mathsf{A}^jG = e^{s\mathsf{A}}G$。同样，$G \circ K_s$的级数是$e^{s\mathsf{B}}G$。现在考虑$G \circ S_h = ((G \circ K_{h/2}) \circ L_h) \circ K_{h/2}$。因此，第一映射$K_{h/2}$的算子最后作用，级数为$E(h)G$，其中$E(h) = e^{\frac h2\mathsf{B}}e^{h\mathsf{A}}e^{\frac h2\mathsf{B}}$。

2. 写$E(h) = \sum h^jE_j$。则有$E_0 = 1$，且由于$E_1 = \mathsf{A} + \mathsf{B}$和$E_2 = \frac12(\mathsf{A} + \mathsf{B})^2$，有
$$ E_3 = \frac{\mathsf{A}^3}{6} + \frac{\mathsf{B}^3}{6} + \frac{\mathsf{A}^2\mathsf{B} + \mathsf{B}\mathsf{A}^2}{4} + \frac{\mathsf{B}^2\mathsf{A} + \mathsf{A}\mathsf{B}^2}{8} + \frac{\mathsf{B}\mathsf{A}\mathsf{B}}{4} . $$
我们有$(\mathsf{A} + \mathsf{B})G = \{G, H\}$，所以$E_1H = E_2H = 0$。令$G = \mathsf{A}H = \{U, T\} = U'p$。则$\mathsf{B}H = -G$，且
$$ E_3H = \Bigl( \frac16 - \frac14 \Bigr)\mathsf{A}^2G + \Bigl( \frac18 - \frac16 \Bigr)\mathsf{B}^2G - \frac18\mathsf{A}\mathsf{B}G + \Bigl( \frac14 - \frac14 \Bigr)\mathsf{B}\mathsf{A}G . $$
对于$T = \frac12p^2$，算子是$\mathsf{A} = p\,\partial_q$和$\mathsf{B} = -U'\,\partial_p$。所以$\mathsf{A}^2G = U'''p^3$，$\mathsf{B}G = -U'^2$，$\mathsf{B}^2G = 0$和$\mathsf{A}\mathsf{B}G = -2U'U''p$。这给出
$$ E_3H = -\frac1{12}U'''p^3 + \frac14U'U''p . $$
$h^3$在$E(h)\tilde{H}_h - \tilde{H}_h$中的系数是$E_3H + (\mathsf{A} + \mathsf{B})H_2$。取
$$ H_2 = \frac1{12}p^2U'' - \frac1{24}U'^2 . $$
则$\mathsf{A}H_2 = \frac1{12}p^3U''' - \frac1{12}pU'U''$和$\mathsf{B}H_2 = -\frac16pU'U''$。两者之和是$\frac1{12}U'''p^3 - \frac14U'U''p = -E_3H$。所以$h^3$的系数是$0$。对于$U = -\cos q$，这是@eq:cano-modified-verlet。

设$R(h) = E(h)\tilde{H}_h - \tilde{H}_h$，设$ch^4$为其次数为$4$的项。次数较低的项是$0$。由于$E(-h)E(h) = 1$和$\tilde{H}_{-h} = \tilde{H}_h$，
$$ E(-h)R(h) = \tilde{H}_h - E(-h)\tilde{H}_h = -R(-h) . $$
$4$次项给出$c = -c$，所以$c = 0$。函数$(h, z) \mapsto \tilde{H}_h(S_h(z)) - \tilde{H}_h(z)$是光滑的，它关于$h$的$4$阶及以下的导数在$h = 0$处为$0$。泰勒公式给出对紧集中的$z$以及$0 \le h \le 1$的估计$Ch^5$。

3. 设$C_1h^5$为第2部分在紧集上的界，并设在该紧集上$\lvert H_2 \rvert \le C_2$。经过$k$步，其中$kh \le t$，$\tilde{H}_h$的改变至多为$kC_1h^5 \le C_1th^4$。又$H = \tilde{H}_h - h^2H_2$，所以$\lvert H(S_h^kz_0) - H(z_0) \rvert \le C_1th^4 + 2C_2h^2$。

所以，在时间达到$h^{-2}$之前，误差是$O(h^2)$，在这一阶上不增长。展开级数的更多项可给出更长的时间，而@eq:cano-long-time就是关于指数长时间的一个此类结果。

4. 在$h^2$阶，点$(q, p)$处的能量误差为$-h^2\bigl( H_2(q, p) - H_2(1, 0) \bigr)$，这些点位于$\frac12p^2 = \cos q - \cos 1$上，误差为$O(h^2)$。当$c = \cos q$在$[\cos 1, 1]$中时，
$$ H_2(q, p) - H_2(1, 0) = \frac{c(c - \cos 1)}{6} - \frac{1 - c^2}{24} + \frac{\sin^21}{24} . $$
它在$c = \cos 1$处为$0$，并随$c > 0$增大而增大。所以最大值在$c = 1$处取得，位于最低点：
$$ \frac{1 - \cos 1}{6} + \frac{\sin^21}{24} \approx 0.1061 . $$
预测$0.1061h^2$在$h = 0.1$时为$0.00106$，在$h = 0.2$时为$0.00424$。@ex:cano-pendulum-energy中的表格在$t = 10$之前有相同的值。
:::

::: solution exr:cano-compute
用方法`ExplicitEuler`、`SymplecticEuler`、`StormerVerlet`和`RK4`调用`EnergyError`。

| 方法 | $h$ | $t = 10$ | $t = 10^3$ | $t = 10^4$ |
| --- | --- | --- | --- | --- |
| 显式欧拉法 | $0.1$ | $0.540$ | 大于 $40$ | 大于 $100$ |
| 显式欧拉法 | $0.2$ | $1.32$ | 大于 $40$ | 大于 $100$ |
| 辛欧拉法 | $0.1$ | $0.0226$ | $0.0226$ | $0.0226$ |
| 辛欧拉法 | $0.2$ | $0.0473$ | $0.0473$ | $0.0473$ |
| 斯托默-维莱 | $0.1$ | $0.00106$ | $0.00106$ | $0.00106$ |
| 斯托默-维莱 | $0.2$ | $0.00424$ | $0.00425$ | $0.00425$ |
| RK4 | $0.1$ | $5.27 \cdot 10^{-7}$ | $4.59 \cdot 10^{-5}$ | $4.58 \cdot 10^{-4}$ |
| RK4 | $0.2$ | $1.54 \cdot 10^{-5}$ | $1.46 \cdot 10^{-3}$ | $1.44 \cdot 10^{-2}$ |

显式欧拉法与 RK4 的误差都随$t$增大。当时间从$10^3$变到$10^4$时，RK4 的误差大约增长到原来的$10$倍。两种辛方法的误差不会增长。将$h$减半后，在$t = 10^4$处，辛欧拉法的误差大约除以$2.1$，Störmer-Verlet 法除以$4.0$，RK4 大约除以$31$。该软件包的测试验证了这些数值。
:::

::: solution exr:cano-lean
Mathlib 包含适用于任意有限索引类型和任意交换环的这些事实。

```lean
open Matrix in
example : Matrix.J (Fin 2) ℝ * Matrix.J (Fin 2) ℝ = -1 :=
  Matrix.J_squared (Fin 2) ℝ

open Matrix in
example : (Matrix.J (Fin 2) ℝ)ᵀ = -Matrix.J (Fin 2) ℝ :=
  Matrix.J_transpose (Fin 2) ℝ
```

若将$J$替换为$-J$，等式两边要么保持不变，要么同时改变符号。
:::
