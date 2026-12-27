---
title: 答案与解法
---

## 自我检测

::: answer chk:eym-opening
1. 这三个像素的中心化列都是0，因此对每个这样的像素，$S$的第$l$列为0。于是$S e_l = 0$，这三个像素的单位向量$e_l$是特征值为0的特征向量。
2. 中心化后的数据乘以2，因此$S$乘以4。特征值乘以4，而特征向量保持不变。所以主方向以及方差贡献比例不会改变。
3. 不。由@thm:best-subspace可知，前两个主方向包含所有平面中最大的方差，且在形式@eq:eym-trace-max中，$\operatorname{tr}(W^{\mathsf T} S W)$的最大值为$\lambda_1 + \lambda_2$。
:::

::: answer chk:eym-svd
1. $\lambda_j = \sigma_j^2 / (n - 1)$给出$36 / 9 = 4$、$9 / 9 = 1$和0。第一主成分的方差占比是$4 / 5 = 0.8$。
2. SVD必须成立：$X_c = U \Sigma V^{\mathsf T}$需要$u_j = X_c v_j / \sigma_j$。如果$v_j$改变符号而$u_j$不变，那么项$\sigma_j u_j v_j^{\mathsf T}$也会改变符号，乘积就不再等于$X_c$。
3. 它直接计算阶数为50的Gram矩阵$G = X_c X_c^{\mathsf T}$的对角化，代替阶数为10000的$S$。
:::

::: answer chk:eym-choose
1. 特征值之和等于迹。相关矩阵的每个对角元素是变量与自身的相关系数，其值为1。因此，迹为$p$。
2. 特征值的平均值是$4.5729 / 4 = 1.1432$。只有$\lambda_1 = 4.2282$高于它，所以Kaiser准则保留一个成分。
3. 样本协方差矩阵的最大特征值是所有单位方向上最大的样本方差。因此，它至少不小于每一列的样本方差。每列的样本方差均以真实方差为均值，所以最大特征值的均值中至少不小于真实方差，实际中通常更大。
:::

::: answer chk:eym-milestone
1. 奇异值为4、2和1，最佳矩阵是$\operatorname{diag}(4, 0, 0)$。误差在2-范数下为2，在弗罗贝尼乌斯范数下为$\sqrt{2^2 + 1^2} = \sqrt 5$，在核范数下为$2 + 1 = 3$。
2. 不对。它是一个范数，交换元素不会改变它，但改变符号会：$\Phi(1, -1) = 1$和$\Phi(1, 1) = 3$。
3. 这里$\sigma_1 = \sigma_2 = 1$，因此条件$\sigma_k > \sigma_{k+1}$不成立。对每个单位向量$u$，矩阵$u u^{\mathsf T}$的秩为1，且$I - u u^{\mathsf T}$的弗罗贝尼乌斯范数为1，即误差最小。所以存在无穷多个最佳逼近。
:::

::: answer chk:eym-stability
1. 载荷只确定到符号，因此$v_j$和$-v_j$描述的是同一成分。两条直线之间的夹角不依赖于这些符号。
2. 由于$0.1 \le g / 2$，第二种形式给出$\sin \theta_{\max} \le 2 \cdot 0.1 / 1 = 0.2$。
3. $S$的前两个特征向量张成的子空间。它在@thm:eym-direction-stability下由$k = 2$保持稳定，因为间隙$\lambda_2(\Sigma) - \lambda_3(\Sigma)$为正。单个方向$v_1$和$v_2$不稳定。
:::

::: answer chk:eym-mds
1. 行均值和总均值都是$\frac12$，所以由@eq:eym-double-centre得到$b_{11} = b_{22} = \frac14$和$b_{12} = -\frac14$。特征值$\frac12$的特征向量是$(1, -1) / \sqrt 2$，经典缩放得到点$\frac12$和$-\frac12$，距离为1。
2. 由于$J \mathbf{1} = 0$，得$B \mathbf{1} = -\frac12 J D J \mathbf{1} = 0$。
3. 由@thm:eym-torgerson的证明可知，$B = (JY)(JY)^{\mathsf T}$中$Y$的尺寸为$100 \times 5$。因此$\operatorname{rank} B \le 5$。
:::

::: answer chk:eym-beyond
1. $h_j$的元素是变量$j$与前两个得分的相关系数。取全部$p$个成分时，得分恰好给出$Z = U \Sigma V^{\mathsf T}$，且变量$j$与所有得分的相关系数的平方之和等于其方差1。所以前两个相关系数的平方之和至多为1。
2. $\hat \sigma^2 = (1 + 1 + 1) / 3 = 1$。当$R = I$时，$\hat W$的列向量的长度平方为$6 - 1 = 5$和$3 - 1 = 2$。当$R$为其他值时，列向量会变化，但长度平方之和保持为7。
3. 主成分最小化残差的平方和。大小为10的残差会使平方和增加100，大小为1的残差则增加1。因此，一个远离的点的影响力相当于许多靠近的点，最优平面会朝向它调整。
:::

## 练习题

::: solution exr:eym-iris-share
总方差是$4.2282 + 0.2427 + 0.0782 + 0.0238 = 4.5729$。各比例分别为92.46%、5.31%、1.71%和0.52%。一个成分占92.46%，两个成分合计占97.77%，因此两个成分就覆盖了95%的方差。
:::

::: solution exr:eym-rank-one
矩阵是对称的，特征值为4和2，对应的特征向量是$(1, 1) / \sqrt 2$和$(1, -1) / \sqrt 2$。两个特征值均为正，所以$A = U \Sigma U^{\mathsf T}$是一个SVD，其中$\Sigma = \operatorname{diag}(4, 2)$，$U = V$是由这两个特征向量组成的矩阵。于是
$$ A_1 = 4 \cdot \frac12 \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} = \begin{pmatrix} 2 & 2 \\ 2 & 2 \end{pmatrix} , \qquad A - A_1 = \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix} . $$
矩阵$A - A_1$具有唯一的非零奇异值$\sigma_2 = 2$。因此两个误差均为2。
:::

::: solution exr:eym-double-centre
平方距离给出
$$ D = \begin{pmatrix} 0 & 1 & 9 \\ 1 & 0 & 4 \\ 9 & 4 & 0 \end{pmatrix} , \qquad r = \bigl( \tfrac{10}{3}, \tfrac53, \tfrac{13}{3} \bigr) , \qquad m = \tfrac{28}{9} . $$
然后 @eq:eym-double-centre 给出
$$ B = \frac19 \begin{pmatrix} 16 & 4 & -20 \\ 4 & 1 & -5 \\ -20 & -5 & 25 \end{pmatrix} = y y^{\mathsf T} , \qquad y = \bigl( -\tfrac43, -\tfrac13, \tfrac53 \bigr) . $$
所以$B$的秩为1。它的特征值是$\lVert y \rVert^2 = \frac{42}{9} = \frac{14}{3}$，对应的特征向量是$y / \lVert y \rVert$。经典缩放得到$Y_1 = y$以及它的负值：点$-\frac43$、$-\frac13$和$\frac53$。这些是给定的点减去其均值$\frac43$后的结果。
:::

::: solution exr:eym-ky-fan-small
当$n - 1 = 149$时，奇异值为$\sqrt{149 \cdot 4.2282} = 25.10$、$6.01$、$3.41$和$1.88$。由@thm:eym-mirsky-approximation及其推论，2-范数下的最小误差为$\sigma_2 = 6.01$，弗罗贝尼乌斯范数下的最小误差为$(\sigma_2^2 + \sigma_3^2 + \sigma_4^2)^{1/2} = 7.17$。核范数下为$\sigma_2 + \sigma_3 + \sigma_4 = 11.31$，Ky Fan 2-范数下为$\sigma_2 + \sigma_3 = 9.43$。矩阵$A_1 = \sigma_1 u_1 v_1^{\mathsf T} = X_c v_1 v_1^{\mathsf T}$是由第一成分重构中心化鸢尾花数据的结果，它同时达到这四个最小值。测试`TestIrisEigenvalues`检验这些值。
:::

::: solution exr:eym-gauge-monotone
我们对$\nu$进行归纳，证明$x$是向量$D y$的凸组合。当$\nu = 1$时：若$y_1 > 0$则令$t = x_1 / y_1$，若$y_1 = 0$则令$t = 1$。于是$x_1 = \frac{1 + t}{2} y_1 + \frac{1 - t}{2} (-y_1)$。

归纳步：写出$x = (x', x_\nu)$和$y = (y', y_\nu)$，其中$x', y' \in \mathbb{R}^{\nu - 1}$。由归纳假设得$x' = \sum_{D'} c_{D'} D' y'$，其中$c_{D'} \ge 0$，$\sum c_{D'} = 1$。由$\nu = 1$的情形得$x_\nu = a y_\nu + (1 - a)(-y_\nu)$，其中$0 \le a \le 1$。于是
$$ x = \sum_{D'} c_{D'} \Bigl( a \begin{pmatrix} D' y' \\ y_\nu \end{pmatrix} + (1 - a) \begin{pmatrix} D' y' \\ -y_\nu \end{pmatrix} \Bigr) , $$
向量$D y$的凸组合，权重为$c_{D'} a$和$c_{D'} (1 - a)$。

范数是凸函数，且对每个$D$有$\Phi(D y) = \Phi(y)$。所以$\Phi(x) \le \sum_D c_D \Phi(D y) = \Phi(y)$。
:::

::: solution exr:eym-ui-gauge
1. 这里$\nu = 2$，$\operatorname{diag}(x)$是$2 \times 3$矩阵，其两行是$(x_1, 0, 0)$和$(0, x_2, 0)$。取
$$ \tilde P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} , \qquad \tilde P' = \begin{pmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix} . $$
因子$\tilde P$交换两行，因子$\tilde P'^{\mathsf T}$交换前两列。所以$\tilde P \operatorname{diag}(x) \tilde P'^{\mathsf T}$的两行是$(x_2, 0, 0)$和$(0, x_1, 0)$，也就是$\operatorname{diag}(Px)$。
2. $\operatorname{diag}(1, 0)$与$\operatorname{diag}(0, 1)$的奇异值都是$(1, 0)$，所以对两者都是$N$=$\Phi(1, 0) = 1$。它们的和$I$的奇异值是$(1, 1)$，而$N(I) = 3$。由于$3 > 1 + 1$，三角不等式不成立。
:::

::: solution exr:eym-gram-trick
由薄SVD，$G = U \Sigma V^{\mathsf T} V \Sigma U^{\mathsf T} = U \Sigma^2 U^{\mathsf T}$，因为$V^{\mathsf T} V = I_r$。所以对$j \le r$，$G u_j = \sigma_j^2 u_j$成立，且$G$在$U$的列空间的正交补上为0。接着$X_c^{\mathsf T} u_j = V \Sigma U^{\mathsf T} u_j = \sigma_j v_j$，由此得到@eq:eym-gram-trick的第一个公式。最后$X_c v_j = U \Sigma V^{\mathsf T} v_j = \sigma_j u_j$。

计算$G$约需$n^2 p = 2 \cdot 10^8$次运算，其特征值的计算量约为$n^3 = 10^6$。计算$S$约需$n p^2 = 4 \cdot 10^{10}$次运算，其特征值的计算量约为$p^3 = 8 \cdot 10^{12}$。所以经过$G$的途径大约快$4 \cdot 10^4$倍。
:::

::: solution exr:eym-two-norm-unique
$A - B = \operatorname{diag}(2 - b, 1)$的2-范数是$\max(\lvert 2 - b \rvert, 1)$。它等于$\sigma_2 = 1$，即@thm:eym-mirsky-approximation给出的最小误差，当且仅当$1 \le b \le 3$。弗罗贝尼乌斯误差$\sqrt{(2 - b)^2 + 1}$仅在$b = 2$时取最小值，即$B = A_1$。@thm:eym-frobenius-unique只声称弗罗贝尼乌斯范数下的逼近唯一，而在该情形中$\sigma_1 = 2 > \sigma_2 = 1$时，唯一的最佳逼近是$B = A_1$。在2-范数下，最佳逼近未必唯一。
:::

::: solution exr:eym-standardize
$Z$的每一列方差为1，因此$R$的每个对角线元素为1，$R$的特征值之和为$\operatorname{tr} R = p$。它们的平均值为1，Kaiser准则保留高于平均值的成分。对于企鹅数据，$2.754 + 0.773 + 0.365 + 0.108 = 4.000 = p$。

在协方差矩阵上，阈值是平均值$\operatorname{tr}(S) / p$。质量以克为单位时，特征值约为$6.43 \cdot 10^5$、51.54、16.04和2.34，平均值为160840.63。Kaiser准则保留一个成分。它占方差的99.99%，其载荷几乎沿着质量轴。质量以千克为单位时，特征值为213.44、16.12、2.37和0.15，平均值为58.02。Kaiser准则仍保留一个成分，占方差的91.97%，但现在载荷最大的是鳍长。

所以数量相同，但判别出的变量不同。单位的变化会把方差乘以一个常数，从而决定哪个变量占主导。这就是不同单位的变量要先标准化的原因。测试`TestPenguinUnits`检验这些数量、比例和载荷。
:::

::: solution exr:eym-schatten-direct
由@eq:eym-weyl-shift，$\sigma_i(A - B) \ge \sigma_{i+k}(A) \ge 0$，其中当$i + k > \nu$时$\sigma_{i+k}(A) = 0$。由于$t \mapsto t^p$在$[0, \infty)$上递增，
$$ \lVert A - B \rVert_{S_p}^p = \sum_{i=1}^{\nu} \sigma_i(A - B)^p \ge \sum_{i=1}^{\nu - k} \sigma_{i+k}(A)^p = \sum_{j > k} \sigma_j^p . $$
对于2-范数，$\lVert A - B \rVert_2 = \sigma_1(A - B) \ge \sigma_{k+1}(A)$，即$i = 1$的情形。两种情形中$A_k$都达到下界。这些论证替代了@prop:eym-gauge-monotone，因为单调性是一步步逐项得到的。它们也替代了@prop:eym-ui-gauge，因为C3已经把这些范数写成奇异值的函数。
:::

::: solution exr:eym-frobenius-unique
1. 这里$\sigma_1 = \sigma_2 = 1$和$\sigma_3 = 0$，所以秩为1时的最小误差是1。对$e_1$和$e_2$的张成空间中的单位向量$w$，有$A w = w$，所以$B = w w^{\mathsf T}$的秩为1。此时$A - B$是该平面内垂直于$w$的方向上的正交投影，其弗罗贝尼乌斯范数为1。所以每个这样的$B$都是最佳逼近，且它们互不相同。
2. 设$P$是投影到$B$的列空间上的正交投影，因此$PB = B$。如同@eq:eym-pythagoras中一样，$\lVert A - B \rVert_F^2 = \lVert (I - P) A \rVert_F^2 + \lVert PA - B \rVert_F^2$。矩阵$PA$的列在$B$的列空间中，所以它的秩至多为$k$，且$\lVert A - PA \rVert_F \le \lVert A - B \rVert_F$。若$B$是最佳逼近，则取等号，所以$\lVert PA - B \rVert_F = 0$且$B = PA$。
:::

::: solution exr:eym-torgerson
1. 我们有$B \mathbf{1} = 0$。特征向量$q_1, \dots, q_r$对应非零特征值，所以它们与$\mathbf{1}$（特征值 0 对应的特征向量）正交。因此$\mathbf{1}^{\mathsf T} Q_r = 0$且$\mathbf{1}^{\mathsf T} Y = \mathbf{1}^{\mathsf T} Q_r \Lambda_r^{1/2} = 0$。
2. 不同点之间的距离为正。这四个点中任意三个构成两对相邻点和一对相对点，边长为 1、1 和 2。由于 $2 \le 1 + 1$，三角不等式成立，所以这是一个度量。按循环顺序排列这些点，
$$ D = \begin{pmatrix} 0 & 1 & 4 & 1 \\ 1 & 0 & 1 & 4 \\ 4 & 1 & 0 & 1 \\ 1 & 4 & 1 & 0 \end{pmatrix} . $$
所有行均值和整体均值都是 $\frac32$，因此 $b_{ij} = -\frac12 (d_{ij} - \frac32)$。所以 $B$ 是首行为 $(\frac34, \frac14, -\frac54, \frac14)$ 的循环矩阵。它的特征向量是 $(1, \omega, \omega^2, \omega^3)$，对应 $\omega = 1, \mathrm{i}, -1, -\mathrm{i}$。特征值为 $\frac34 + \frac14 \omega - \frac54 \omega^2 + \frac14 \omega^3$，即 0、2、$-1$ 和 2。特征值 $-1$ 为负，因此由 @thm:eym-torgerson 可知，任何 $\mathbb{R}^k$ 中的点都不具有这些距离。
:::

::: solution exr:eym-direction-stability
设 $\varepsilon = \lVert S - \Sigma \rVert_2$。由 @cor:man-weyl 得 $\lvert \lambda_k(S) - \lambda_k(\Sigma) \rvert \le \varepsilon$，所以 $\lambda_k(S) \ge \lambda_k(\Sigma) - \varepsilon$。当 $\varepsilon \le g / 2$ 时，$\delta = \lambda_k(S) - \lambda_{k+1}(\Sigma) \ge g - \varepsilon \ge g / 2$ 成立。第一个结论给出 $\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le \varepsilon / \delta \le 2 \varepsilon / g$。

对于 $\Sigma = \operatorname{diag}(1, 0)$，间隙是 $g = 1$，第一个方向是 $e_1$。设 $S = \operatorname{diag}(\frac12, \frac12 + \varepsilon)$。则 $S - \Sigma = \operatorname{diag}(-\frac12, \frac12 + \varepsilon)$ 的 2-范数是 $\frac12 + \varepsilon$。$S$ 的最大特征值是 $\frac12 + \varepsilon$，特征向量是 $e_2$，所以 $\sin \theta = 1$。因此对每个 $\varepsilon > 0$，第一个方向都转过一个直角；一旦 $\lVert S - \Sigma \rVert_2 > g / 2$，就不存在小于 1 的界。
:::

::: solution exr:eym-mirsky-gauge
函数 $\Phi^D$ 是 $\Phi$（@def:cond-dual-norm）的对偶范数，因此它是一个范数。设 $Q$ 是置换矩阵，或对角元均为 $\pm 1$ 的对角矩阵。则 $Q$ 是正交矩阵，且 $\Phi(Q^{\mathsf T} x) = \Phi(x)$，所以
$$ \Phi^D(Q y) = \max_{\Phi(x) \le 1} (Q^{\mathsf T} x)^{\mathsf T} y = \max_{\Phi(x') \le 1} x'^{\mathsf T} y = \Phi^D(y) . $$
所以 $\Phi^D$ 是对称规范函数。公式 $\Phi(x) = \max \{ x^{\mathsf T} y : \Phi^D(y) \le 1 \}$ 表明，$\Phi^D$ 的对偶是 $\Phi$，即 @prop:cond-dual-dual。由 $\Phi^D$ 的定义，对任意 $x$ 和 $y$，$x^{\mathsf T} y \le \Phi(x) \Phi^D(y)$ 都成立。

设 $\Phi^D(\sigma(B)) \le 1$。由 @eq:cond-trace-inequality，
$$ \operatorname{tr}(B^{\mathsf T} A) \le \sum_i \sigma_i(A) \sigma_i(B) \le \Phi(\sigma(A)) \, \Phi^D(\sigma(B)) \le \Phi(\sigma(A)) . $$
对于等式，选择 $y$ 与 $\Phi^D(y) \le 1$ 和 $\sigma(A)^{\mathsf T} y = \Phi(\sigma(A))$，这由 @prop:cond-dual-dual 所保证。设 $A = U \operatorname{diag}(\sigma(A)) V^{\mathsf T}$ 为一个完整的奇异值分解，且 $B = U \operatorname{diag}(y) V^{\mathsf T}$。矩阵 $B$ 的奇异值是 $\lvert y_i \rvert$，按降序排列，因此 $\Phi^D(\sigma(B)) = \Phi^D(y) \le 1$ 由 $\Phi^D$ 的对称性得出。且 $\operatorname{tr}(B^{\mathsf T} A) = \sum_i y_i \sigma_i(A) = \Phi(\sigma(A))$。这证明了该公式。

现在考虑 $\operatorname{tr}(B^{\mathsf T} (A + A')) = \operatorname{tr}(B^{\mathsf T} A) + \operatorname{tr}(B^{\mathsf T} A')$。在左边对 $B$ 取最大值，并把右端每一项用它自己的最大值来放缩。这就得到 $\Phi(\sigma(A + A')) \le \Phi(\sigma(A)) + \Phi(\sigma(A'))$。
:::

::: solution exr:eym-ppca
设 $C = W W^{\mathsf T} + \sigma^2 I$。函数 $\log \det C$ 的导数是 $\operatorname{tr}(C^{-1} \, dC)$，函数 $\operatorname{tr}(C^{-1} S_n)$ 的导数是 $-\operatorname{tr}(C^{-1} \, dC \, C^{-1} S_n)$。由 $dC = dW \, W^{\mathsf T} + W \, dW^{\mathsf T}$ 可得
$$ d \ell = -n \operatorname{tr} \bigl( W^{\mathsf T} (C^{-1} - C^{-1} S_n C^{-1}) \, dW \bigr) . $$
在驻点处 $C^{-1} W = C^{-1} S_n C^{-1} W$。乘以 $C$ 得到 $W = S_n C^{-1} W$。

设 $W = U L R^{\mathsf T}$，其中 $U$ 是 $p \times q$ 矩阵，各列标准正交，$L = \operatorname{diag}(l_1, \dots, l_q)$，且 $R$ 是正交矩阵。则 $C U = U (L^2 + \sigma^2 I)$，所以 $C^{-1} U = U (L^2 + \sigma^2 I)^{-1}$。方程变为 $S_n U (L^2 + \sigma^2 I)^{-1} L R^{\mathsf T} = U L R^{\mathsf T}$。两边乘以 $R$，并比较第 $j$ 列。对于 $l_j > 0$，这给出 $S_n u_j = (l_j^2 + \sigma^2) u_j$。所以 $u_j$ 是 $S_n$ 的特征向量，特征值为 $\lambda$，且 $l_j^2 = \lambda - \sigma^2$。

为求最大值，设 $c_1 \ge \dots \ge c_p$ 是 $C$ 的特征值。它们按某种顺序排列为：当 $i \le q$ 时是 $\sigma^2 + l_i^2$，当 $i > q$ 时是 $\sigma^2$。对 $S_n$ 和半正定矩阵 $c_p^{-1} I - C^{-1}$ 应用 @eq:cond-trace-inequality，后者的特征值按降序排列为 $c_p^{-1} - c_i^{-1}$。这就得到 $\operatorname{tr}(C^{-1} S_n) \ge \sum_i \lambda_i / c_i$，当 $C$ 以相同顺序具有特征向量 $v_i$ 时取等号。所以
$$ -\frac{2 \ell}{n} - p \log 2 \pi \ge \sum_{i \le q} \Bigl( \log c_i + \frac{\lambda_i}{c_i} \Bigr) + \sum_{i > q} \Bigl( \log \sigma^2 + \frac{\lambda_i}{\sigma^2} \Bigr) . $$
函数 $c \mapsto \log c + \lambda / c$ 在 $c = \lambda$ 处取得最小值。在 $c_i \ge \sigma^2$ 的条件下，对 $i \le q$，最佳选择是 $c_i = \max(\lambda_i, \sigma^2)$。

把这一选择代入右端，记结果为 $h(\sigma^2)$。当 $s = \sigma^2 \le \lambda_q$ 时，$h(s) = \sum_{i \le q} (\log \lambda_i + 1) + (p - q) \log s + \sum_{i > q} \lambda_i / s$。它的导数只在 $s = \hat \sigma^2 = \frac{1}{p - q} \sum_{i > q} \lambda_i$ 处为零，且 $\hat \sigma^2 \le \lambda_{q+1} < \lambda_q$。当 $s > \lambda_q$ 时，$h$ 中每个依赖于 $s$ 的项都等于 $\log s + \lambda_i / s$，其中 $\lambda_i < s$，且其导数 $(s - \lambda_i) / s^2$ 为正。所以 $h$ 在 $\hat \sigma^2$ 处取得最小值，此时对 $i \le q$，$c_i = \lambda_i$。

所以最大值取最大的 $q$ 个特征值，其中 $l_i^2 = \lambda_i - \hat \sigma^2$，且 $U$ 的各列张成的空间与 $v_1, \dots, v_q$ 张成的相同。对正交矩阵 $R$，这给出 $\hat W = V_q (\Lambda_q - \hat \sigma^2 I)^{1/2} R$。条件 $\lambda_q > \lambda_{q+1}$ 使该子空间唯一。
:::

::: solution exr:eym-digits-tails
1. 数值为 13、21 和 29 个成分；当 $k = 13$ 时，方差占 80.29%。
2. 对每个 $k$，$X_c - A_k$ 的三个范数分别与 $\sigma_{k+1}$、$(\sum_{j > k} \sigma_j^2)^{1/2}$ 和 $\sum_{j > k} \sigma_j$ 的差，相对于 $\lVert X_c \rVert_F$ 不超过 $10^{-9}$。测试 `TestEckartYoungTails` 对 $k$ 的七个取值检查这一点。
3. 取 $\sigma_1 = 567.01$、$\lVert X_c \rVert_F = 1469.37$ 和 $\lVert X_c \rVert_* = 8175.50$，则当 $k = 13$ 时，相对误差在 2-范数下为 $195.70 / 567.01 = 0.3451$，在 Frobenius 范数下为 $652.35 / 1469.37 = 0.4440$，在核范数下为 $3696.86 / 8175.50 = 0.4522$。由 @cor:eym-ky-fan，Ky Fan 2-范数下的误差为 $\sigma_{14} + \sigma_{15} = 373.68$。
:::

::: solution exr:eym-cities-chord
1. $B$ 有 10 个正特征值和 9 个负特征值，并且对 $\mathbf{1}$ 有特征值 0。因此，大圆距离不是任何 $\mathbb{R}^k$ 中点的距离。
2. 弦距是 $\mathbb{R}^3$ 中球面上两点间直线段的长度。因此由 @thm:eym-torgerson，$B$ 是半正定矩阵，秩至多为 3；计算得到三个正特征值，另有 17 个特征值由于舍入误差而视为 0。点 $Y_3$ 还原出弦距，精确到 $10^{-9}$ 千米。
3. 两个最大特征值之和占正特征值总和的 75.07%，三个最大特征值之和占 95.42%。
:::

::: solution exr:eym-lean-trace
```lean
import Mathlib.Analysis.Matrix.Spectrum

theorem eym_trace_eq_sum_eigenvalues {n : Type*} [Fintype n] [DecidableEq n]
    (S : Matrix n n ℝ) (hS : S.IsHermitian) :
    S.trace = ∑ i, hS.eigenvalues i := by
  simpa using hS.trace_eq_sum_eigenvalues
```
引理 `Matrix.IsHermitian.trace_eq_sum_eigenvalues` 断言 $\operatorname{tr} S = \sum_i \lambda_i$，其中每个实数 $\lambda_i$ 被转换为标量。在 $\mathbb{R}$ 上，这一转换是恒等映射，而 `simpa` 将其消去。
:::
