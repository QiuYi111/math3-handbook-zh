---
title: 答案与解法
---

## 自我检测

::: answer chk:spec-schur
唯一的特征值是 0，对应的单位特征向量是 $(0, 1)$。取 $Q = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$。则 $Q^*AQ = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$，这是一个上三角矩阵。
:::

::: answer chk:spec-normal
是的，它是正规矩阵：$A^*A = AA^* = 2I$。它不是自伴矩阵，因为对角线外的两个元素是$i$和$i$，它们不是共轭复数。
:::

::: answer chk:spec-complex
特征值是 $i$ 和 $-i$，对应的单位特征向量是 $(1, i)/\sqrt2$ 和 $(1, -i)/\sqrt2$。因此 $U = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ i & -i \end{pmatrix}$ 和 $D = \operatorname{diag}(i, -i)$。
:::

::: answer chk:spec-real-normal
实正规形为 $\begin{pmatrix} 2 & 0 & 0 \\ 0 & 1 & -1 \\ 0 & 1 & 1 \end{pmatrix}$。该矩阵不属于三种类型之一。它不是对称矩阵，因为 $1 \pm i$不是实数。它不是反对称矩阵，因为 2 不在虚轴上。它不是正交矩阵，因为 $|1 + i| = \sqrt2 \neq 1$。
:::

::: answer chk:spec-commuting
是的，因为第二个矩阵是第一个矩阵加上$I$。向量$(1, 1)/\sqrt2$和$(1, -1)/\sqrt2$是共同特征向量，对应的特征值分别为 2 和 3，以及 0 和 1。
:::

::: answer chk:spec-positive
只有第二和第三项。第一项的特征值是$3$和$-1$，第二项的特征值是$1$和$3$，第三项的特征值是$0$和$2$，第四项的特征值是$0$和$-1$。
:::

::: answer chk:spec-polar
$T^*T = \operatorname{diag}(4, 9)$，所以 $P = \operatorname{diag}(2, 3)$ 和 $U = TP^{-1} = \operatorname{diag}(-1, i)$。
:::

## 练习题

::: solution exr:spec-normal-check
1. $A^{\mathsf T}A = AA^{\mathsf T} = 2I$，所以$A$是正规矩阵。它不是对称矩阵，也不是正交矩阵，因为它的列向量长度为$\sqrt2$。它是$\sqrt2$倍的旋转，旋转角为$-45$度。
2. 它是上三角矩阵且不是对角矩阵，因此由@lem:spec-triangular-normal可知它不是正规矩阵。
3. $A^* = -A$和$A^*A = -A^2 = I$。所以$A$是酉矩阵，也是正规矩阵，但不是自伴矩阵。
4. 对角线是实数，元素$1 + i$和$1 - i$互为共轭，因此$A$是自伴矩阵，也是正规矩阵。它的第一列的长度为$\sqrt6$，所以它不是酉矩阵。
:::

::: solution exr:spec-schur-2
特征多项式是 $\lambda^2 - 6\lambda + 9$，所以 3 是唯一的特征值，对应的特征向量是 $(1, 1)$。取 $Q = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$。则 $Q^*AQ = \begin{pmatrix} 3 & -4 \\ 0 & 3 \end{pmatrix}$。验证：$\lVert A \rVert_F^2 = 1 + 4 + 4 + 25 = 34 = 9 + 9 + 16$。三角因子不是对角矩阵，因此由 @lem:spec-triangular-normal可知，$A$ 不是正规矩阵。此外，以 3 为唯一特征值的正规矩阵是 $3I$。
:::

::: solution exr:spec-diagonalize
矩阵是自伴的，特征值为 0 和 2，对应的单位特征向量为 $u_1 = (1, i)/\sqrt2$ 和 $u_2 = (i, 1)/\sqrt2$。因此 $U = \frac{1}{\sqrt2}\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$ 和 $D = \operatorname{diag}(0, 2)$。投影为 $P_1 = u_1u_1^* = \frac12\begin{pmatrix} 1 & -i \\ i & 1 \end{pmatrix}$ 和 $P_2 = u_2u_2^* = \frac12\begin{pmatrix} 1 & i \\ -i & 1 \end{pmatrix}$，满足 $P_1 + P_2 = I$ 和 $A = 0P_1 + 2P_2$。
:::

::: solution exr:spec-sqrt-2
$P$在$(1, 1)$上的特征值为16，在$(1, -1)$上的特征值为4。因此$\sqrt P$在相同的特征向量上具有特征值4和2，并且$\sqrt P = \begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$。一个平方根$R$与$P = R^2$可交换，因此它将$P$的每一个特征子空间映射到自身。两个特征子空间都是直线，所以$R$在这些直线上具有特征值$\pm4$和$\pm2$。这给出了$\pm\begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$和$\pm\begin{pmatrix} 1 & 3 \\ 3 & 1 \end{pmatrix}$四个平方根，它们都是自伴矩阵。
:::

::: solution exr:spec-polar-2
$T^{\mathsf T}T = \operatorname{diag}(1, 4)$，所以 $P = \operatorname{diag}(1, 2)$和$U = TP^{-1} = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$。因子$P$将第二个坐标轴拉伸2倍，而$U$将平面逆时针旋转90度。奇异值为2和1。
:::

::: solution exr:spec-normal-parts
1. $T^* = A - iB$. 因此 $T^*T = A^2 + iAB - iBA + B^2$ 和 $TT^* = A^2 - iAB + iBA + B^2$。两者的差是 $2i(AB - BA)$。
2. 这由第一部分得出。
3. $A$与$B$可交换，因此@thm:spec-commuting给出一个正交归一基$u_1, \dots, u_n$，满足$Au_k = a_ku_k$和$Bu_k = b_ku_k$。则$Tu_k = (a_k + ib_k)u_k$成立。该基对角化了$T$，所以这些都是$T$的所有特征值。
:::

::: solution exr:spec-circulant
1. $(Sf_k)_j = f_k(j + 1) = \omega^{(j + 1)k}/\sqrt N = \omega^kf_k(j)$. 指标 $j + 1$ 按模 $N$ 计算，这是允许的，因为 $\omega^{Nk} = 1$。
2. $Cf_k = \sum_j c_jS^jf_k = \sum_j c_j\omega^{jk}f_k$.
3. $\hat c_k = 1 + 2i^k$，所以特征值为 $3$、$1 + 2i$、$-1$ 和 $1 - 2i$。一个计算 $U^*CU$ 的程序得到 $\operatorname{diag}(3, 1 + 2i, -1, 1 - 2i)$，其余元素小于 $10^{-15}$。
:::

::: solution exr:spec-positive-tests
1. $P + Q$是自伴的，且$\langle v, (P + Q)v \rangle = \langle v, Pv \rangle + \langle v, Qv \rangle \ge 0$。
2. $\langle v, Pv \rangle = \langle \sqrt Pv, \sqrt Pv \rangle = \lVert \sqrt Pv \rVert^2$。如果它等于0，那么$\sqrt Pv = 0$，所以$Pv = \sqrt P\sqrt Pv = 0$。
3. 由@thm:spec-commuting可知，存在一组正交归一基$u_k$，满足$Pu_k = p_ku_k$和$Qu_k = q_ku_k$，其中$p_k$与$q_k$都不小于0。则$PQ$是自伴矩阵，特征值为$p_kq_k \ge 0$，所以由@thm:spec-square-root可知它是正的。
4. 积为$\begin{pmatrix} 1 & 0 \\ 1 & 0 \end{pmatrix}$，它不是对称矩阵。
:::

::: solution exr:spec-rotation-axis
1. $Q$的所有特征值都在单位圆上，因此其实正规形有对角元素$\pm1$和带有参数 $r = 1$ 的旋转块。每个块的行列式为1。由于3是奇数，至少有一个对角元素为$\pm1$。如果只有一个块，这个元素是$\det Q = 1$。如果有三个对角元素，它们的乘积为1，所以其中一个为1。因此1是特征值。它的特征向量是轴向量，而在轴上垂直于它的平面内，$Q$是一个旋转块。
2. 迹在$Q \mapsto O^{\mathsf T}QO$下不变，所以$\operatorname{tr} Q = 1 + 2\cos\theta$。
3. $\operatorname{tr} Q = 2$，因此是$\cos\theta = \frac12$和$\theta = 60$度。矩阵$3Q$的每一行元素之和为3，所以$Q(1, 1, 1) = (1, 1, 1)$，且轴是过$(1, 1, 1)$的直线。
:::

::: solution exr:spec-skew
1. $T^*T = -T^2 = TT^*$. 若 $Tv = \lambda v$ 与 $\lVert v \rVert = 1$，则 $\overline{\lambda} = \langle Tv, v \rangle = \langle v, T^*v \rangle = -\lambda$。所以 $\lambda$ 在虚轴上。
2. 由第1部分可知，$T$的实特征值为0，它的旋转块都有$a = 0$。由于$n$是奇数，实正规形中在旋转块之外至少有一个对角元素，这个元素是0。因此$\det T = 0$。
3. $I - T$的特征值$1 - \lambda$都不为0，所以$I - T$可逆。令$W = (I + T)(I - T)^{-1}$。这两个因子是$T$的多项式，因此它们可交换。于是$W^* = (I + T)^{-1}(I - T)$，从而$W^*W = (I + T)^{-1}(I - T)(I + T)(I - T)^{-1} = I$。
:::

::: solution exr:spec-newton-2
1. $T^{-1} = \begin{pmatrix} 0 & 1 \\ -\frac12 & 0 \end{pmatrix}$，所以$X_0^{-*} = \begin{pmatrix} 0 & -\frac12 \\ 1 & 0 \end{pmatrix}$和$X_1 = \begin{pmatrix} 0 & -\frac54 \\ 1 & 0 \end{pmatrix}$。同理$X_2 = \begin{pmatrix} 0 & -\frac{41}{40} \\ 1 & 0 \end{pmatrix}$。
2. $\begin{pmatrix} 0 & -s \\ 1 & 0 \end{pmatrix}$的逆是$\begin{pmatrix} 0 & 1 \\ -1/s & 0 \end{pmatrix}$，其共轭转置是$\begin{pmatrix} 0 & -1/s \\ 1 & 0 \end{pmatrix}$。平均值给出该规则。
3. 六步。$s_k - 1$的值为$0.25$、$0.025$、$3.0 \cdot 10^{-4}$、$4.6 \cdot 10^{-8}$和$1.1 \cdot 10^{-15}$，第六步没有变化。结果是$U = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$和$P = \operatorname{diag}(1, 2)$，如@exr:spec-polar-2所示。
:::

::: hint exr:spec-normal-poly
1. $p(T)^* = \overline{p}(T^*)$，其中$\overline{p}$具有共轭系数。由于$T$和$T^*$可交换，因此$p(T)$和$\overline{p}(T^*)$也可交换。
2. 设$\lambda_1, \dots, \lambda_m$为互异的特征值。拉格朗日插值给出$q$，其中$q(\lambda_j) = \overline{\lambda_j}$。则$q(T) = \sum_j q(\lambda_j)P_j = \sum_j \overline{\lambda_j}P_j = T^*$，因为每个$P_j$是自伴的。
3. 如果 $ST = TS$，则 $S$ 与 $q(T) = T^*$ 可交换。
:::

::: hint exr:spec-schur-inequality
把 $A = QTQ^*$ 写成上三角矩阵的形式，其中 $T$ 是上三角矩阵。弗罗贝尼乌斯范数在乘以酉矩阵时不变，因此由@eq:spec-schur-norm得到该不等式。当且仅当$T$是对角矩阵时取等号。若$T$是对角矩阵，则$A$是正规矩阵。若$A$是正规矩阵，则$T$是正规矩阵，也是上三角矩阵，因此由@lem:spec-triangular-normal可知它是对角矩阵。
:::

::: hint exr:spec-polar-unique
1. $\sqrt{T^*T} = T$，以及$U = I$和$U = \operatorname{diag}(1, -1)$都有效。
2. 对 $T^*$ 应用 @thm:spec-polar，得到 $T^* = V\sqrt{TT^*}$，再取伴随。
3. 若$UP = PU$，则$TT^* = UP^2U^* = P^2 = T^*T$。反之，若$T$是正规的，则$P^2 = UP^2U^*$。算子$UPU^*$是正算子，其平方为$UP^2U^*$，所以$UPU^* = P$由@thm:spec-square-root中的唯一性得出。
:::

::: hint exr:spec-go-normal
1. $A = \operatorname{diag}(1, 2)$和$B = \operatorname{diag}(1, 0)$，所以$H = \operatorname{diag}(1 + c, 2)$。当$c = 1$时，它有一个重特征值。
2. 取$c = 1$时，矩阵$QHQ^*$是$2I$。雅可比方法看到的是一个对角矩阵，于是返回$U = I$。这样，数值$\langle u_k, T'u_k \rangle$是矩阵$T'$的对角元素，而不是它的特征值，并且$U^*T'U$不是对角矩阵。例如，$Q = \frac{1}{\sqrt5}\begin{pmatrix} 1 & 2i \\ 2i & 1 \end{pmatrix}$会得到错误的值$1.8 + 0.2i$和$1.2 + 0.8i$。
3. 给定$c$，取两个满足$a_k + cb_k = a_l + cb_l$的特征值。对于随机正规矩阵，其特征值满足这个等式的概率为0。
:::

::: hint exr:spec-numerical-range-normal
1. 在舒尔形式$Q^*TQ = \begin{pmatrix} \lambda_1 & c \\ 0 & \lambda_2 \end{pmatrix}$中，弗罗贝尼乌斯范数与$T$相同。
2. 椭圆是线段当且仅当$c = 0$，且$c = 0$成立当且仅当$T$是正规的，依据@lem:spec-triangular-normal。
3. 两个焦点都是 0，短轴的长是 2，因此$W(T)$是以 0 为中心、半径为 1 的闭圆盘。这是 Toeplitz 的路径 [@toeplitz1918]。
:::

::: hint exr:spec-newton-converges
1. $\frac12(s + 1/s) - 1 = (s^2 - 2s + 1)/(2s)$.
2. 写$T = W\Sigma V^*$。于是$X_k = W\Sigma_kV^*$，$X_k - U = W(\Sigma_k - I)V^*$。对每个奇异值应用第 1 部分，并使用$\lVert X_k^{-1} \rVert_2 = 1/\min s$。
3. 一个小的$\sigma_n$使第一步从$1/(2\sigma_n)$附近开始，之后的步骤只将大的奇异值减半。这大约需要$\log_2(1/\sigma_n)$步。对于$\mu_k$，数$\mu_k\sigma_1$和$\mu_k\sigma_n$的乘积为 1，因此一步之后它们变成同一个值。Higham 证明缩放方法只需很少几步 [@higham1986]。
:::
