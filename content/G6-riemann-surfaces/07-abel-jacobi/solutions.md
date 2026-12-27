---
title: 答案与解法
---

## 自我检测

::: answer chk:ajac-torus
1. 条件是$\frac{1}{2} + \frac{i}{2} - 2a \in \Lambda$。因此$a \in \frac{1}{4}(1 + i) + \frac{1}{2}\Lambda$，这给出环面的四个点。
2. 新的基点$p_1$会给每个积分加上$\int_{p_1}^{p_0} dz$。这个和会改变$\deg D$乘以这个数。因此对于次数$0$，什么都不变；对于次数$1$，这个和改变常数$\int_{p_1}^{p_0} dz$。
3. 没有。由于$2q - 2p$是主除子，$5q - 5p$与$q - p$线性等价，而$q - p$不是主除子。
:::

::: answer chk:ajac-homology-basis
1. $2 \, a \cdot a + 2 \, a \cdot b + b \cdot a + b \cdot b = 2 - 1 = 1$。由@prop:ajac-intersection的第2部分，它们构成一组基。
2. $0$。论证中的两个交点给出$1$和$-1$。
3. $a_1 = c_1$，$b_1 = c_2$，$a_2 = c_1 + c_3$，$b_2 = c_4$，$a_3 = c_1 + c_3 + c_5$，$b_3 = c_6$。于是$a_3 \cdot b_2 = c_3 \cdot c_4 + c_5 \cdot c_4 = 1 - 1 = 0$。
:::

::: answer chk:ajac-bilinear
1. 左边是$\int dz \wedge d\bar z = -2i \operatorname{Im} \tau$，因为$dz \wedge d\bar z = -2i \, dx \wedge dy$。右边是$1 \cdot \bar\tau - \tau \cdot 1 = -2i \operatorname{Im} \tau$。
2. 它不可能只有实周期，否则@eq:ajac-positivity的左边就是$0$。A-周期可以全为实数：归一化基中的$\omega_1$的A-周期是$1, 0, \dots, 0$。
3. $\operatorname{Im} Z$的对角线元素为$-1$，因此它不是正定矩阵。
:::

::: answer chk:ajac-jacobian
1. 将关系$\sum_i r_i \int_{c_i} \omega = 0$取共轭，得到关于$\bar\omega$的同样关系。这需要$\bar r_i = r_i$。
2. 作为一个群，$\operatorname{Jac} X \cong (\mathbb{R}/\mathbb{Z})^{2g}$，因此这样的点有$2^{2g}$个。
3. 由$-2 A(p_1)$，其中$A$以$p_0$为基点。
:::

::: answer chk:ajac-abel
1. $\wp$是偶映射，次数为$2$。所以对某个$z$有$\wp^*[t] = [z] + [-z]$；对所有的$t$，这些点的和为$0$。
2. 积分$\int_X \eta \wedge \omega$等于$2 \pi i$乘以$\sum_{k \geq 1} \int_{\gamma_k} \omega$。这些积分是周期，但它们不一定为$0$。于是不存在满足$\bar\partial G = \eta$的$G$。
3. $f$只有一个极点，阶数为$2$，所以它的次数为$2$。当$g \geq 2$时，曲面$X$是超椭圆曲线，且$p$和$q$是$f$的分歧点。
:::

::: answer chk:ajac-inversion
1. $T^3 - 3T^2 + 3T - 1 = (T - 1)^3$，所以它是$3 \cdot 1$，即点$1$取三次。该映射在$(1, 1, 1)$附近不是单射，因为$(1 + \varepsilon, 1, 1)$和$(1, 1 + \varepsilon, 1)$的像相同。
2. $E$不必是有效除子。黎曼-罗赫定理把它换成同一类中的有效除子。
3. $A_2(D) = 0$等于$D \sim 2 \infty$，由@thm:ajac-abel可知。$2 \infty$是一个典范除子。因此解是除子$p + \sigma(p)$，其中$2 \infty$和$2 w_k$对应分支点$w_k$。
:::

::: answer chk:ajac-theta
1. 由@prop:ajac-theta-periodicity与$m = 2$，得$\theta(z + 1 + 2\tau, \tau) = e^{-4 \pi i \tau - 4 \pi i z} \, \theta(z, \tau)$。
2. 所有项$e^{\pi i n^2 \tau}$的绝对值都为$1$，因此它们不趋于$0$。
3. $e = \frac{1}{2}(1 + i)$，或这个数加上$\Lambda$中的一个元素。对于函数取$a_1 = \frac{1}{2}$、$a_2 = \frac{1}{2} - 1$和$b_1 = b_2 = 0$，使得和相等。由周期$1$可知，@eq:ajac-theta-quotient中分子的两个因子相等，且$f(z) = \big( \theta(z - \frac{i}{2}, i) / \theta(z - \frac{1}{2}(1 + i), i) \big)^2$。
:::

## 练习题

::: solution exr:ajac-torus-matrix
1. 映射$z \mapsto z/\omega_1$是到$\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$上的双全纯映射，其中$\tau = \omega_2/\omega_1$。由@prop:ajac-torus-period可知，路径$t \mapsto [t\omega_1]$和$t \mapsto [t\omega_2]$构成一组标准基，$dz/\omega_1$已归一化，且$Z = (\omega_2/\omega_1)$。
2. $dz$沿$a'$和$b'$的周期分别为$1 + i$和$i$，因此$\tau' = i/(1 + i) = \frac{1}{2}(1 + i)$。这与@eq:ajac-change对$p = q = s = 1$和$r = 0$的结果一致。
:::

::: solution exr:ajac-torus-intersection
1. $a \cdot a = b \cdot b = 0$和$a \cdot b = 1 = - b \cdot a$，因此双线性得到$ps - qr$。
2. $3s - 5r = 1$的解为$s = 2$、$r = 1$，因此$d = a + 2b$。
3. 若$\gcd(p, q) = 1$，则存在$r, s$满足$ps - qr = 1$，且由@prop:ajac-intersection可知，类$pa + qb$与$ra + sb$构成一组基。若一个素数同时整除$p$和$q$，则它也整除$pa + qb$的行列式以及基$a, b$中的每一个类，因此行列式不等于$\pm 1$。情形$p = q = 0$显然成立。
:::

::: solution exr:ajac-sphere
1. $\Omega(\mathbb{P}^1) = 0$，所以$\operatorname{Jac} \mathbb{P}^1 = \mathbb{C}^0$是一个点，且$A$是常数。
2. $f(z) = z^2 (z - 1)/(z - i)^3$。它在无穷远处的取值为$1$，所以它在无穷远处既没有零点也没有极点。所有其他解都是$cf$，其中$c \neq 0$。
3. 存在除子为$p - q$的函数，因为对有限的$p$和$q$，有$(z - p)/(z - q)$。该函数的次数为$1$，而对于$\mathbb{P}^1$，这并不矛盾。$A$也不是浸入，因为在$p$处没有非零的全纯微分。
:::

::: solution exr:ajac-bilinear-check
$\theta \wedge \eta = (ps - qr) \, dz \wedge d\bar z$，所以左边等于$-2i (ps - qr) \operatorname{Im} \tau$。各周期为$A(\theta) = p + q$、$B(\theta) = p\tau + q\bar\tau$、$A(\eta) = r + s$和$B(\eta) = r\tau + s\bar\tau$。所以
$$ (p + q)(r\tau + s\bar\tau) - (p\tau + q\bar\tau)(r + s) = ps \, (\bar\tau - \tau) + qr \, (\tau - \bar\tau) = -2i \, (ps - qr) \operatorname{Im} \tau . $$
:::

::: solution exr:ajac-symmetric
1. @thm:ajac-bilinear的第2部分对$\omega'_i$和$\omega'_j$给出$\sum_k (\mathcal{A}_{ki} \mathcal{B}_{kj} - \mathcal{B}_{ki} \mathcal{A}_{kj}) = 0$，也就是$\mathcal{A}^{\mathsf T} \mathcal{B} = \mathcal{B}^{\mathsf T} \mathcal{A} = (\mathcal{A}^{\mathsf T} \mathcal{B})^{\mathsf T}$。由@prop:ajac-normalized可知，矩阵$\mathcal{A}$可逆。对于$M = \mathcal{A}^{-1}$，矩阵$M^{\mathsf T} (\mathcal{A}^{\mathsf T} \mathcal{B}) M = \mathcal{B} \mathcal{A}^{-1}$是对称的。
2. $a'_k \cdot b'_l = - b_k \cdot a_l = \delta_{kl}$，其余乘积为$0$。这些类构成一组基。对于旧的归一化微分，新的矩阵是$\mathcal{A}' = Z$和$\mathcal{B}' = -I$。因此，新的周期矩阵是$\mathcal{B}' \mathcal{A}'^{-1} = -Z^{-1}$。
:::

::: solution exr:ajac-torus-inverse
1. $X$上的闭合路径对应于$\mathbb{C}/\Lambda$上的闭合路径，且$\omega$的积分等于$dz$的积分。因此，$\omega$的周期是$\Lambda$中的元素。对于$p = \psi([z])$，取从$[0]$到$[z]$的路径的像。则$A(p) = [z]$，所以$A = \psi^{-1}$。
2. 函数$f = y - mx - c$只有一个极点，位于$\infty$，其阶数为$3$。它的零点按重数计为$p, q, r$，因此$\operatorname{div} f = p + q + r - 3 \infty$。由@thm:ajac-abel可知，$A(p) + A(q) + A(r) = 3 A(\infty) = 0$。
:::

::: solution exr:ajac-sym-sphere
1. 三个数是$(aS + bT)(cS + dT)$的系数。每个在$\mathbb{C}$上的非零形式$\alpha S^2 + \beta ST + \gamma T^2$都是两个一次形式的乘积，该分解在顺序和标量倍意义下唯一。因此该映射是良定义的双射。在有限点对$(z_1 : 1), (z_2 : 1)$上，它等于$(z_1 z_2 : z_1 + z_2 : 1)$。数$s_1 = z_1 + z_2$和$s_2 = z_1 z_2$既是图@eq:ajac-symmetric-chart中的坐标，又是$\mathbb{P}^2$的仿射坐标，因此该映射在此处是双全纯的。对于另一对点，选取$\mathbb{C}^2$的一个可逆线性映射，使两个点都变为有限点。它通过一个可逆线性映射作用于二次形式的系数，从而以双全纯映射的方式作用于$\mathbb{P}^2$，因此第一种情形适用。
2. 对角线映射到平方形式。这就是二次曲线$\beta^2 = 4 \alpha\gamma$。对固定点$(a : b)$，其像是关于$(c, d)$的线性函数，所以是一条直线。它只在$2 (a : b)$的像处与二次曲线相交，因此是一条切线。
:::

::: solution exr:ajac-theta-heat
1. 对于$\operatorname{Im} \tau \geq \lambda > 0$，索引为$n$的项的绝对值至多为$e^{- \pi \lambda n^2 + 2 \pi |n| |\operatorname{Im} z|}$。这些数的和是有限的。因此，该级数在每个半平面$\operatorname{Im} \tau \geq \lambda$上一致收敛，且极限是全纯的。
2. 全纯函数项的局部一致极限可以逐项求导。对于项$e^{\pi i n^2 \tau + 2 \pi i n z}$，算子$\partial/\partial\tau$是乘以$\pi i n^2$，而$\partial^2/\partial z^2$是乘以$-4 \pi^2 n^2 = 4 \pi i \cdot \pi i n^2$。
:::

::: solution exr:ajac-involution
1. 对于$c \in \mathbb{C}$，函数$x - c$的除子是$p + \sigma(p) - \infty_1 - \infty_2$，其中$p$是位于$c$上的一个点。由@thm:ajac-abel可知，对所有$p$且$x$有限的情形，有$A(p) + A(\sigma(p)) = A(\infty_1) + A(\infty_2)$。对于$p = \infty_1$，它成立，因为$\sigma(\infty_1) = \infty_2$。
2. 设$w$为基点。则$A(w) + A(\sigma(w)) = 0$，所以常数为$0$。分岔点$w_k$在$\sigma$下不动，所以$2A(w_k) = 0$。这些像点互不相同，由@thm:ajac-embedding可知。函数$y$的除子是$\sum_k w_k - (g + 1)(\infty_1 + \infty_2)$，且$A(\infty_1) + A(\infty_2) = 0$，所以$\sum_k A(w_k) = 0$。
:::

::: solution exr:ajac-fibres
1. 函数$x - c$的除子是$p + \sigma(p) - 2\infty$，所以$A(p) + A(\sigma(p)) = 0$。反之，$A(p) + A(q) = 0$给出$A(q) = A(\sigma(p))$，且$A$是单射。
2. 由@thm:ajac-inversion可知，存在这样的$D$。设$D \neq D'$具有相同的像。由@prop:ajac-classes可知，某个非零的$\omega \in \Omega(X)$在$D$上为零。由于$\deg D = 2 = \deg K$，$D = \operatorname{div} \omega$是典范的。$2\infty = \operatorname{div}(dx/y)$也是典范的，且$A_2(D) = A_2(2\infty) = 0$。这对$x \neq 0$不成立。$-x$的除子是$\sigma(p) + \sigma(q)$。
:::

::: solution exr:ajac-cut-open
1. $P$是凸集，$\kappa^* \theta$在$P$的某个邻域内是闭的；该邻域可以取为凸集，因此那里有$\kappa^* \theta = dF$。这些曲线在$X$中的面积为$0$，所以$\int_X \theta \wedge \eta$是$dF \wedge \kappa^* \eta = d(F \kappa^* \eta)$在$P$上的积分。在多边形上应用斯托克斯定理，得到$\partial P$上的积分，方向为逆时针。
2. 设$x$在$a_i$上、 $x'$在$a_i^{-1}$上有相同的像。则$F(x') - F(x)$是$\kappa^* \theta$沿从$x$到$x'$的边界的积分。$a_i$中在$x$之后的部分与$a_i^{-1}$中在$x'$之前的部分相互抵消，所以$F(x') - F(x) = B_i(\theta)$。两边给出
$$ \int_{a_i} F \eta - \int_{a_i} (F + B_i(\theta)) \, \eta = - B_i(\theta) A_i(\eta) . $$
对于$y$在$b_i$和$y'$在$b_i^{-1}$的情形，从$y$到$y'$的路径包含全部的$a_i^{-1}$，所以$F(y') - F(y) = - A_i(\theta)$。两边得到$A_i(\theta) B_i(\eta)$。对$i$求和。
:::

::: solution exr:ajac-reciprocity
1. 由@thm:hodg-singularities可知，存在具有这些极点和留数的微分。减去$\sum_i r_i \omega_i$，其中$r_i$是它沿$a_i$的积分。两个解的差是全纯的，且所有 A-周期均为$0$，因此由@prop:ajac-normalized可知它是$0$。
2. 设$\kappa^* \omega_i = dF_i$在$P$上，并记$\theta = \theta_{pq}$。在边界上$\theta$是光滑的，而@exr:ajac-cut-open第2部分中的计算只用到边界。对于配对$\omega_i, \theta$，它给出
$$ \int_{\partial P} F_i \, \kappa^* \theta = \sum_j \Big( \delta_{ij} \int_{b_j} \theta - Z_{ji} \int_{a_j} \theta \Big) = \int_{b_i} \theta . $$
在内部$F_i \theta$是一个亚纯微分，具有极点$p$和$q$，以及留数$F_i(p)$和$-F_i(q)$。由斯托克斯定理，边界积分是$2 \pi i (F_i(p) - F_i(q)) = 2 \pi i \int_q^p \omega_i$。
3. 设$\Theta = \sum_k \theta_{p_k q_k}$。由于$A(D) = 0$，存在整数$m_i, n_i$，使得对所有$i$都有$\sum_k \int_{q_k}^{p_k} \omega_i = m_i + \sum_j Z_{ij} n_j$。令$\Theta' = \Theta - 2 \pi i \sum_j n_j \omega_j$。则
$$ \int_{a_i} \Theta' = - 2 \pi i \, n_i , \qquad \int_{b_i} \Theta' = 2 \pi i \Big( m_i + \sum_j Z_{ij} n_j \Big) - 2 \pi i \sum_j n_j Z_{ij} = 2 \pi i \, m_i . $$
去掉极点后的多边形$P$可以形变为它的边界，连同极点周围的小圆；这些小圆通过线段与边界相连。因此，每条避开极点的闭路径都同调于曲线$a_i, b_i$与若干小圆之和。$\Theta'$的留数是整数，所以它沿每条闭路径的积分属于$2 \pi i \mathbb{Z}$。于是，在极点之外可良定义$f = \exp \int \Theta'$，且$df/f = \Theta'$。在留数为$n$的极点附近，取局部坐标$z$，则$f = z^n u$，其中$u$全纯且不为$0$。在所有其他点处，$f$全纯且不为$0$。所以$\operatorname{div} f = D$。
:::

::: solution exr:ajac-necessity
1. 在点$p$附近，$f$与$\psi$都是$z^{D(p)}$乘以一个无零点的光滑函数，其中$D = \operatorname{div} f$。所以$u$可以延拓。局部地，$du/u = d \log u$是闭的。对于闭路径$c$，积分$\int_c du/u = \int_{u \circ c} dw/w$等于$2 \pi i$乘以关于$0$的绕数。
2. $\omega$具有类型$(1, 0)$，因此仅考虑$du/u$中类型为$(0, 1)$的部分。由于$\bar\partial f = 0$，该部分是$-\bar\partial\psi/\psi$。现在使用@eq:ajac-weak-integral。
3. 形式$\theta = \frac{1}{2 \pi i} du/u$具有整数周期。代入$c = \sum_j (A_j(\theta) \, b_j - B_j(\theta) \, a_j)$。由@thm:ajac-bilinear得$\int_X \theta \wedge \omega = \int_c \omega$。对所有$\omega$，由第2部分得$\sum_k \int_{\gamma_k} \omega = - \int_c \omega$，因此由@eq:ajac-chain得$A(D) = 0$。
:::

::: solution exr:ajac-inversion-two
1. 设$p = (x_1, y_1)$和$q = (x_2, y_2)$，其中满足$x_1 \neq x_2$和$y_1 y_2 \neq 0$。以$x$为两点处的坐标图，函数$A_2$在$\omega_1 = dx/y$、$\omega_2 = x \, dx/y$处的导数的行为$(1/y_1, x_1/y_1)$和$(1/y_2, x_2/y_2)$。其行列式为$(x_2 - x_1)/(y_1 y_2) \neq 0$。由@thm:inverse-function可知，$H$包含一个开集。由于$\sigma^* \omega_j = - \omega_j$和$\sigma(\infty) = \infty$，得$-A(p) = A(\sigma(p))$，因此$-H = H$。
2. 设$u$为次数不超过$3$的多项式，且在$u(x(p_i)) = y(p_i)$处满足$i = 1, \dots, 4$。函数$y - u(x)$不是$0$。它的唯一极点是$\infty$，阶数至多为$6$，因为$y$在此处的阶数为$5$，而$x$的阶数为$2$。因此其除子为$p_1 + \dots + p_4 + r_1 + r_2 - 6\infty$，其中$r_1, r_2$可能为$\infty$。由@thm:ajac-abel中的必要性可知，$A(p_1) + \dots + A(p_4) = - A(r_1) - A(r_2) = A_2(\sigma(r_1) + \sigma(r_2)) \in H$。
3. 第2部分的列表$(p_1, \dots, p_4)$在$X^4$中是稠密的，和为连续函数，且$H$是紧致的，因此是闭集。所以对所有列表都有$A(p_1) + \dots + A(p_4) \in H$，即$H + H \subseteq H$。另外$0 = A_2(2\infty) \in H$和$-H = H$。因此$H$是一个子群。它包含一个开集，所以它是开集，其陪集也是开集。$\operatorname{Jac} X$是连通的，所以$H = \operatorname{Jac} X$。
:::

::: solution exr:ajac-jacobi
1. $(N + 1)^3$的和$\sum_i n_i v_i$与$0 \leq n_i \leq N$不同，且位于半径为$CN$的圆盘内，其中$C = \sum_i |v_i|$成立。用$4N^2$个边长为$C$的正方形覆盖该圆盘，并将每个正方形分成$M^2$个相等的小正方形，其中$M^2 \leq N/5 < (M + 1)^2$成立。这些小正方形总数少于$(N + 1)^3$个，因此有两个和落在同一个正方形内。它们的差是一个非零周期，长度至多为$2C/M$，且趋于$0$。因此存在非零周期$w_n \to 0$。若$f$在$z_0$处解析，则对所有充分大的$n$有$f(z_0 + w_n) = f(z_0)$，由恒等定理可知$f$为常数。
2. 由 @ex:ajac-fifth-periods，周期为 $P_1 \mathbb{Z}[\zeta]$，并具有 $P_1 \neq 0$。环 $\mathbb{Z}[\zeta]$ 包含 $\zeta + \zeta^{-1} = \frac{1}{2}(\sqrt{5} - 1)$，它是无理数。因此它包含 $\mathbb{R}$ 的一个稠密子集 $S$，且 $S + \zeta S$ 在 $\mathbb{R} + \zeta\mathbb{R} = \mathbb{C}$ 中稠密。
3. $U$是开集，因为$A(X)$是紧致的，所以是闭集。设$(u, v) \in U$和$D = p_1 + p_2$。这个除子由@exr:ajac-fibres唯一确定，因为$0 = A(\infty)$被排除了。这两个点都不是$\infty$，且$p_2 \neq \sigma(p_1)$。我们证明$A_2$在$D$处有可逆的导数。若$p_1 \neq p_2$，则一个位于核中的向量，如同步骤2中的@thm:ajac-inversion，是一个形式$\omega = t_1 \omega_1 + t_2 \omega_2$，其零点位于$p_1$和$p_2$。若$p_1 = p_2$，令$\omega_j = (h_{j0} + h_{j1} z + \cdots) \, dz$在局部坐标$z$中表示。在坐标$s_1, s_2$下，$A_2$的分量$j$为$h_{j0} s_1 + \frac{1}{2} h_{j1} (s_1^2 - 2s_2) + \cdots$，省略项在$s = 0$处的导数为$0$。因此导数的行是$(h_{j0}, -h_{j1})$，这些行之间存在关系，对应一个形式$\omega$，它在$p_1$处至少有$2$阶零。在两种情况下，$\omega \neq 0$都会导致$D = \operatorname{div} \omega$，这是一个典范除子，具有$A_2(D) = 0$。这与事实矛盾。因此$A_2$在$(u, v) \bmod \Lambda$附近有全纯逆（@thm:inverse-function），从而得到靠近$D$的除子。由@eq:ajac-power-sum结合$F = x$和$F = x^2$可知，和$x(p_1) + x(p_2)$与$x(p_1)^2 + x(p_2)^2$是除子的全纯函数，其乘积$x(p_1) \, x(p_2)$也是全纯函数。这些函数仅依赖于$(u, v)$的类，因此在$\Lambda$下不变。
:::

::: solution exr:ajac-riemann-zeros
设$\varepsilon_i$为$\mathbb{C}^g$的单位向量，并记$d\Theta/\Theta = \beta$。

1. 由@exr:ajac-cut-open对$\theta = \omega_j$可得：若$x$在$a_i$上且$x'$在$a_i^{-1}$上且像相同，则$F(x') = F(x) + Z\varepsilon_i$。若$y$在$b_i$上且$y'$在$b_i^{-1}$上且像相同，则$F(y') = F(y) - \varepsilon_i$。由@prop:ajac-theta-periodicity，
$$ \Theta(x') = e^{- \pi i Z_{ii} - 2 \pi i (F_i(x) - e_i)} \, \Theta(x) , \qquad \Theta(y') = \Theta(y) . $$
所以$\beta(x') = \beta(x) - 2 \pi i \, dF_i(x)$和$\beta(y') = \beta(y)$。
2. $\Theta$在$X$的复结构下是全纯的，且$\beta$在每个零点处有单极点，其留数等于该零点的阶数。因此$\int_{\partial P} \beta$等于$2 \pi i$乘以零点的个数。边$b_i$与$b_i^{-1}$相互抵消。边$a_i$与$a_i^{-1}$给出$2 \pi i \int_{a_i} dF_i = 2 \pi i$。对$i$求和得到$2 \pi i g$。
3. 对$F_j \beta$取留数，得$2 \pi i \sum_k F_j(w_k) = \int_{\partial P} F_j \beta$。令$n_i = \frac{1}{2 \pi i} \int_{a_i} \beta$。这是整数，因为$F$沿$a_i$改变$\varepsilon_i$，所以$\Theta$在两端取相同的值。边$a_i$与$a_i^{-1}$给出
$$ \int_{a_i} \big( F_j \beta - (F_j + Z_{ij})(\beta - 2 \pi i \, dF_i) \big) = 2 \pi i \Big( \int_{a_i} F_j \, dF_i - Z_{ij} n_i + Z_{ij} \Big) . $$
边$b_i$和$b_i^{-1}$给出$\delta_{ij} \int_{b_i} \beta$。设$y_j$为边$b_j$的第一个点。沿$b_j$，向量$F$改变$Z\varepsilon_j$，因此$\int_{b_j} \beta = - \pi i Z_{jj} - 2 \pi i (F_j(y_j) - e_j) + 2 \pi i \, n'_j$，其中$n'_j$是整数。因此
$$ \sum_k F_j(w_k) = e_j + \kappa_{0, j} + n'_j + \sum_i Z_{ji} (1 - n_i) , \qquad \kappa_{0, j} = \sum_i \int_{a_i} F_j \, dF_i - \tfrac{1}{2} Z_{jj} - F_j(y_j) . $$
第一个公式的最后两项构成$\Lambda$中的一个向量，且$\kappa_0$不依赖于$e$。
:::

::: solution exr:ajac-compute
1. 保留六位小数
$$ Z = \begin{pmatrix} -0.333333 + 0.942809 \, i & -0.333333 - 0.471405 \, i \\ -0.333333 - 0.471405 \, i & 0.666667 + 0.942809 \, i \end{pmatrix} , $$
这表明$\frac{1}{3} \left( \begin{smallmatrix} -1 + 2\sqrt{2} \, i & -1 - \sqrt{2} \, i \\ -1 - \sqrt{2} \, i & 2 + 2\sqrt{2} \, i \end{smallmatrix} \right)$。该矩阵是对称的，且$\operatorname{Im} Z$的特征值为$\frac{1}{3}\sqrt{2}$和$\sqrt{2}$。
2. 各个项的最大误差约为$7 \cdot 10^{-4}$、$4 \cdot 10^{-7}$、$3 \cdot 10^{-10}$和$2 \cdot 10^{-13}$。再增加八个节点，会使最大误差缩小到原来的$1000$分之一以下，因此误差按几何级数减小。
3. 六个值是$0$（四舍五入后）。它们是使$p^{\mathsf T} q$为奇数的点。$n$与$-q - n$的配对表明，如@prop:ajac-theta-zero所示，这六个值恰好是$0$。
:::

::: solution exr:ajac-lean
第一个引理用数学库 Mathlib 中称为`derivWeierstrassP`的函数替换$\wp$的导数。第二个引理是微分方程。

```lean
import Mathlib.Analysis.SpecialFunctions.Elliptic.Weierstrass

example (L : PeriodPair) (z : ℂ) (hz : z ∉ L.lattice) :
    deriv L.weierstrassP z ^ 2 =
      4 * L.weierstrassP z ^ 3 - L.g₂ * L.weierstrassP z - L.g₃ := by
  rw [L.deriv_weierstrassP, L.derivWeierstrassP_sq z hz]
```
:::
