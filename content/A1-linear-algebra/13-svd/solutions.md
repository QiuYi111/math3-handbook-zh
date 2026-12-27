---
title: 答案与解法
---

## 自我检测

::: answer chk:svd-circle
1. $A^{\mathsf T}A = \begin{bmatrix} 9 & 0 \\ 0 & 4 \end{bmatrix}$，因此奇异值为3和2。长度$\lVert A\mathbf{x} \rVert$在$\mathbf{x} = \pm\mathbf{e}_1$处最大，此时$A\mathbf{x} = \pm(0, 3)$。
2. 这里 $p = \min(1, 2) = 1$。因为$AA^{\mathsf T} = 25$，所以 $\sigma_1 = 5$就是该行的长度。
3. 椭圆的半轴分别为4和1，因此其面积是$4\pi$。
:::

::: answer chk:svd-decomposition
1. $A^{\mathsf T}A = \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix}$的特征值为 4 和 0，因此$\sigma_1 = 2$，$\sigma_2 = 0$。取$\mathbf{v}_1 = (1, 1)/\sqrt2$，得$\mathbf{u}_1 = A\mathbf{v}_1/2 = (1, 1)/\sqrt2$。再取$\mathbf{v}_2 = \mathbf{u}_2 = (-1, 1)/\sqrt2$。完整形式为$U = V = \frac{1}{\sqrt2}\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$，$\Sigma = \begin{bmatrix} 2 & 0 \\ 0 & 0 \end{bmatrix}$。简化形式为$A = 2\mathbf{u}_1\mathbf{v}_1^{\mathsf T}$。
2. $A\mathbf{v}_2 = (-3, 1)/\sqrt2 = \sqrt5\,(-3, 1)/\sqrt{10}$，因为$\sqrt5/\sqrt{10} = 1/\sqrt2$。并且$A^{\mathsf T}\mathbf{u}_2 = (-9 + 4, 5)/\sqrt{10} = 5(-1, 1)/\sqrt{10} = \sqrt5\,(-1, 1)/\sqrt2$。
3. 特征值是 $1$ 和 $10^{-20}$。计算出的 $A^{\mathsf T}A$ 的元素约有 $10^{-16}$ 的舍入误差，这是小特征值的十万倍，所以它没有一个数字可靠。
:::

::: answer chk:svd-reading
1. 秩为2。行空间的维数为2，零空间的维数为1，均在$\mathbb{R}^3$中。列空间的维数为2，左零空间的维数为3，均在$\mathbb{R}^5$中。
2. 左零空间由$\mathbf{u}_3$张成。零空间是$\{\mathbf{0}\}$，因此不需要$V$的任何列：这两列对应的都是正奇异值。
3. $|\det A| = 5 \cdot 2 \cdot 0.1 = 1$。$A^{-1}$的最大奇异值是$1/0.1 = 10$。
:::

::: answer chk:svd-norms
1. 奇异值为 4、2、1。所以 $\lVert A \rVert = 4$、$\lVert A \rVert_F = \sqrt{21}$ 和 $\kappa(A) = 4$。
2. 所有奇异值均为1，因此$\lVert Q \rVert = 1$和$\kappa(Q) = 1$。
3. 约有 $10 - 6 = 4$ 位数字。
:::

::: answer chk:svd-pinv
1. 零矩阵，大小为$n \times m$。
2. $A^{+} = \operatorname{diag}(\tfrac12, 0, -\tfrac15)$.
3. $B^{+}\mathbf{b} = \tfrac13(2 - 1 + 2, 2 + 2 - 1) = (1, 1)$，$B(1, 1) = (2, 1, 1) = \mathbf{b}$。这里$\mathbf{b}$位于列空间中，因为$b_1 = b_2 + b_3$。
:::

::: answer chk:svd-low-rank
1. 谱范数为$\sigma_3 = 1$，Frobenius 范数为$\sqrt{1 + 0.25} \approx 1.118$。
2. 两个奇异值均为5，因此@thm:eckart-young给出界$\sigma_2 = 5$。最优矩阵不唯一：$B = 5\mathbf{w}\mathbf{w}^{\mathsf T}$对每个单位向量$\mathbf{w}$的误差为$\lVert 5(I - \mathbf{w}\mathbf{w}^{\mathsf T}) \rVert = 5$。
3. $k(m + n + 1)$个数字：$k$个长度为$m$的向量，$k$个长度为$n$的向量，以及$k$个奇异值。
:::

::: answer chk:svd-picture
1. $10 \cdot 257 = 2570$数字，约15.7%的$128^2 = 16384$。
2. 秩为1，除非图像全为黑色。则$A_1 = A$，误差为0。
3. 所有元素都为正且大小相近，因此$A$接近于一个秩为 1 的矩阵，它的所有元素都等于平均灰度值。取$\mathbf{x} = \mathbf{y} = (1, \dots, 1)/\sqrt{128}$，则$\sigma_1 \ge \mathbf{y}^{\mathsf T}A\mathbf{x}$≥ 128 乘以平均值，而$\lVert A \rVert_F$= 128 乘以元素的均方根。当元素变化很小时，两者很接近。
:::

## 练习题

::: solution exr:svd-two-by-two
$A^{\mathsf T}A = \begin{bmatrix} 5 & 3 \\ 3 & 5 \end{bmatrix}$的特征值为8和2，对应$\mathbf{v}_1 = (1, 1)/\sqrt2$和$\mathbf{v}_2 = (-1, 1)/\sqrt2$。因此$\sigma_1 = 2\sqrt2$和$\sigma_2 = \sqrt2$。接着$A\mathbf{v}_1 = (4, 0)/\sqrt2 = 2\sqrt2\,\mathbf{e}_1$和$A\mathbf{v}_2 = (0, 2)/\sqrt2 = \sqrt2\,\mathbf{e}_2$，所以$\mathbf{u}_1 = \mathbf{e}_1$和$\mathbf{u}_2 = \mathbf{e}_2$：
$$ A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}\begin{bmatrix} 2\sqrt2 & 0 \\ 0 & \sqrt2 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ -1 & 1 \end{bmatrix} . $$
椭圆的长轴，半长为$2\sqrt2$，沿$x$轴方向；短轴，半长为$\sqrt2$，沿$y$轴方向。
:::

::: solution exr:svd-rank-one
1. $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \\ 2 & 4 \end{bmatrix}$。所有行都是$(1, 2)$的倍数，所以秩为 1。
2. $A = \lVert \mathbf{a} \rVert\,\lVert \mathbf{b} \rVert\,\frac{\mathbf{a}}{\lVert \mathbf{a} \rVert}\frac{\mathbf{b}^{\mathsf T}}{\lVert \mathbf{b} \rVert}$，所以 $\sigma_1 = \lVert \mathbf{a} \rVert\,\lVert \mathbf{b} \rVert = 3\sqrt5$，$\mathbf{u}_1 = (1, 2, 2)/3$ 和 $\mathbf{v}_1 = (1, 2)/\sqrt5$。
3. $\mathbf{v}_2 = (-2, 1)/\sqrt5$。要得到$U$，我们需要平面$x + 2y + 2z = 0$的一组标准正交基，例如$\mathbf{u}_2 = (2, -1, 0)/\sqrt5$和$\mathbf{u}_3 = (2, 4, -5)/(3\sqrt5)$，后者由$3\mathbf{u}_1$与$\sqrt5\,\mathbf{u}_2$的叉积除以其长度得到。
:::

::: solution exr:svd-diagonal
1. $A^{\mathsf T}A = \operatorname{diag}(9, 25)$，所以$\sigma_1 = 5$，对应$\mathbf{v}_1 = \mathbf{e}_2$；$\sigma_2 = 3$对应$\mathbf{v}_2 = \mathbf{e}_1$。于是$\mathbf{u}_1 = A\mathbf{e}_2/5 = -\mathbf{e}_2$，$\mathbf{u}_2 = \mathbf{e}_1$：
$$ A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}\begin{bmatrix} 5 & 0 \\ 0 & 3 \end{bmatrix}\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} . $$
2. $A^{\mathsf T}A = \operatorname{diag}(1, 4)$，所以$\sigma_1 = 2$，对应$\mathbf{v}_1 = \mathbf{e}_2$；$\sigma_2 = 1$对应$\mathbf{v}_2 = \mathbf{e}_1$。于是$\mathbf{u}_1 = A\mathbf{e}_2/2 = -\mathbf{e}_1$，$\mathbf{u}_2 = A\mathbf{e}_1 = \mathbf{e}_2$：
$$ A = \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} . $$
:::

::: solution exr:svd-read
1. 秩为2。由@thm:svd-rank知，$\mathbf{v}_1, \mathbf{v}_2$是行空间的一组基，$\mathbf{v}_3$是零空间的一组基，$\mathbf{u}_1, \mathbf{u}_2$是列空间的一组基，$\mathbf{u}_3, \mathbf{u}_4$是左零空间的一组基。
2. $\lVert A \rVert = 6$ 和 $\lVert A \rVert_F = \sqrt{36 + 4} = 2\sqrt{10}$。
3. $A\mathbf{x} = \mathbf{0}$的精确解是$\mathbf{x} = c\,\mathbf{v}_3$。由于$A\mathbf{v}_1 = 6\mathbf{u}_1$，$A\mathbf{x} = \mathbf{u}_1$的解为$\mathbf{x} = \mathbf{v}_1/6 + c\,\mathbf{v}_3$。$\mathbf{u}_3$与列空间正交且不为零，所以$A\mathbf{x} = \mathbf{u}_3$无解。
:::

::: solution exr:svd-norm-condition
1. $A^{\mathsf T}A = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$的特征多项式为$\lambda^2 - 3\lambda + 1$，特征值为$(3 \pm \sqrt5)/2$。由于$\varphi^2 = (6 + 2\sqrt5)/4 = (3 + \sqrt5)/2$和$\varphi^{-2} = (3 - \sqrt5)/2$，奇异值为$\varphi \approx 1.618$和$1/\varphi \approx 0.618$。
2. $\lVert A \rVert = \varphi$、$\kappa(A) = \varphi^2 \approx 2.618$和$\lVert A \rVert_F = \sqrt{1 + 1 + 1} = \sqrt3$。验证：$\varphi^2 + \varphi^{-2} = 3$。
3. 特征值仅说明$A$对其实特征向量的作用。剪切保持$\mathbf{e}_1$的直线，因此特征值为1，但它会拉伸其他方向，例如$\mathbf{v}_1$，最多可达$\varphi$。奇异值的乘积是$\det A = 1$，如同特征值的情况。
:::

::: solution exr:svd-pinv-small
1. $A = \mathbf{e}_1\mathbf{e}_1^{\mathsf T}$与$\sigma_1 = 1$结合，所以$A^{+} = \mathbf{e}_1\mathbf{e}_1^{\mathsf T} = A$，并且$AA^{+}A = A^3 = A$。
2. $\sigma_1 = \sqrt2$、$\mathbf{u}_1 = (1, 1)/\sqrt2$和$v_1 = 1$。所以$A^{+} = v_1\mathbf{u}_1^{\mathsf T}/\sqrt2 = \begin{bmatrix} \tfrac12 & \tfrac12 \end{bmatrix}$，和$AA^{+}A = A \cdot 1 = A$。
3. $\sigma_1 = 3$、$u_1 = 1$和$\mathbf{v}_1 = (1, 2, 2)/3$。所以$A^{+} = (1, 2, 2)^{\mathsf T}/9$、$AA^{+} = 9/9 = 1$和$AA^{+}A = A$。
4. $\sigma_1 = 2$和$\mathbf{u}_1 = \mathbf{v}_1 = (1, 1)/\sqrt2$，所以$A^{+} = \tfrac12\mathbf{v}_1\mathbf{u}_1^{\mathsf T} = A/4$。由于$A^2 = 2A$，$AA^{+}A = A^3/4 = 4A/4 = A$。
:::

::: solution exr:svd-symmetric
1. $A^{\mathsf T}A = A^2 = Q\Lambda^2Q^{\mathsf T}$的特征值为$\lambda_i^2$（已排序），因此$\sigma_i = \sqrt{\lambda_i^2} = |\lambda_i|$。
2. 将特征值排序，使$|\lambda_1| \ge \dots \ge |\lambda_n|$，并令$S$为对角矩阵：当$\lambda_i < 0$时，对角元为$s_i = -1$；否则为$s_i = 1$。则有$\Lambda = S|\Lambda|$，且$A = (QS)|\Lambda|Q^{\mathsf T}$是一个奇异值分解，因为$QS$是正交矩阵。当没有负特征值时，即当$A$为半正定矩阵时，可取$U = V = Q$。
3. $\lambda_1 = 3$与$\mathbf{q}_1 = (1, 1)/\sqrt2$以及$\lambda_2 = -1$与$\mathbf{q}_2 = (1, -1)/\sqrt2$相乘。奇异值为3和1，对应$V = [\mathbf{q}_1 \; \mathbf{q}_2]$和$U = [\mathbf{q}_1 \; -\mathbf{q}_2]$。
:::

::: solution exr:svd-orthogonal
1. $Q^{\mathsf T}Q = I$的所有特征值都是1，因此所有奇异值都是1。一个SVD是$Q = Q\,I\,I^{\mathsf T}$。
2. 若所有奇异值都是 1，则$\Sigma = I$，且$A = UV^{\mathsf T}$是正交矩阵的乘积；由@prop:orth-matrix-group可知它是正交矩阵。
3. $(cQ)^{\mathsf T}(cQ) = c^2I$，所以所有奇异值都是$|c|$。
:::

::: solution exr:svd-tall-full
$A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$的特征值为 3 和 1，对应的特征向量是$\mathbf{v}_1 = (1, 1)/\sqrt2$和$\mathbf{v}_2 = (-1, 1)/\sqrt2$。因此$\sigma_1 = \sqrt3$、$\sigma_2 = 1$、$\mathbf{u}_1 = A\mathbf{v}_1/\sqrt3 = (1, 1, 2)/\sqrt6$和$\mathbf{u}_2 = A\mathbf{v}_2 = (-1, 1, 0)/\sqrt2$。与这两者都正交的单位向量是$\mathbf{u}_3 = (1, 1, -1)/\sqrt3$。于是
$$ A = \begin{bmatrix} 1/\sqrt6 & -1/\sqrt2 & 1/\sqrt3 \\ 1/\sqrt6 & 1/\sqrt2 & 1/\sqrt3 \\ 2/\sqrt6 & 0 & -1/\sqrt3 \end{bmatrix}\begin{bmatrix} \sqrt3 & 0 \\ 0 & 1 \\ 0 & 0 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ -1 & 1 \end{bmatrix} . $$
列$\mathbf{u}_3$张成左零空间。验证：$A^{\mathsf T}\mathbf{y} = (y_1 + y_3, y_2 + y_3) = \mathbf{0}$得$\mathbf{y} = c(1, 1, -1)$。
:::

::: solution exr:svd-ellipse
1. $\mathbf{x} = A^{-1}\mathbf{y}$，所以 $\lVert \mathbf{x} \rVert^2 = \mathbf{y}^{\mathsf T}(A^{-1})^{\mathsf T}A^{-1}\mathbf{y} = \mathbf{y}^{\mathsf T}(AA^{\mathsf T})^{-1}\mathbf{y}$。
2. $AA^{\mathsf T} = \begin{bmatrix} 9 & 12 \\ 12 & 41 \end{bmatrix}$，行列式为 225，所以$(AA^{\mathsf T})^{-1} = \frac{1}{225}\begin{bmatrix} 41 & -12 \\ -12 & 9 \end{bmatrix}$，且该椭圆为$41y_1^2 - 24y_1y_2 + 9y_2^2 = 225$。取$\sigma_1\mathbf{u}_1 = 3\sqrt5\,(1, 3)/\sqrt{10} = (3, 9)/\sqrt2$时得$(41 \cdot 9 - 24 \cdot 27 + 9 \cdot 81)/2 = (369 - 648 + 729)/2 = 225$。
3. $(AA^{\mathsf T})^{-1} = U\Sigma^{-2}U^{\mathsf T}$，特征值为$1/\sigma_i^2$，特征向量为$\mathbf{u}_i$。在@cor:principal-axes的坐标系中，方程为$y_1'^2/\sigma_1^2 + y_2'^2/\sigma_2^2 = 1$，是一个椭圆，长轴为$\sigma_1$沿$\mathbf{u}_1$，短轴为$\sigma_2$沿$\mathbf{u}_2$，如@prop:ellipse所述。
:::

::: solution exr:svd-condition-sensitivity
1. 解为$(1, 1)$和$(0, 2)$。右边移动了$0.001$，相对变化为$0.001/\lVert (2, 2.001) \rVert \approx 3.5 \times 10^{-4}$。解移动了$\lVert (-1, 1) \rVert = \sqrt2$，相对变化为$\sqrt2/\sqrt2 = 1$。比值约为2800。
2. $\sigma_1 \approx 2.0005$和$\sigma_2 \approx 4.999 \times 10^{-4}$，所以$\kappa(A) \approx 4002$。观测到的因子 2800 与上界相差不超过一个因子$\sqrt2$：$\mathbf{b}$几乎沿$\mathbf{u}_1 \approx (1, 1)/\sqrt2$方向，而$\delta\mathbf{b} = (0, 0.001)$与$\mathbf{u}_2 \approx (1, -1)/\sqrt2$的夹角为$45°$。
3. 单位圆的像是沿$(1, 1)$方向的一条细长椭圆，半宽为$5 \times 10^{-4}$。当$\mathbf{b}$沿椭圆移动一点点时，$\mathbf{x}$需要沿$\mathbf{v}_2$方向移动约 2000 倍的量。
:::

::: solution exr:svd-jacobi-step
列是$\mathbf{w}_1 = (3, 4)$和$\mathbf{w}_2 = (0, 5)$，所以是$\alpha = 25$、$\beta = 25$和$\gamma = 20$。然后是$\zeta = 0$、$t = 1$和$c = s = 1/\sqrt2$。新列是$(\mathbf{w}_1 - \mathbf{w}_2)/\sqrt2 = (3, -1)/\sqrt2$和$(\mathbf{w}_1 + \mathbf{w}_2)/\sqrt2 = (3, 9)/\sqrt2$，点积为$(9 - 9)/2 = 0$，长度为$\sqrt5$和$3\sqrt5$。矩阵$V$的列变为$(1, -1)/\sqrt2$和$(1, 1)/\sqrt2$。下一轮消去找到正交列并停止。排序后，$\sigma_1 = 3\sqrt5$与$\mathbf{v}_1 = (1, 1)/\sqrt2$和$\mathbf{u}_1 = (1, 3)/\sqrt{10}$，以及$\sigma_2 = \sqrt5$与$\mathbf{v}_2 = (1, -1)/\sqrt2$和$\mathbf{u}_2 = (3, -1)/\sqrt{10}$。这是@ex:svd-square，其中$\mathbf{u}_2$和$\mathbf{v}_2$的符号都改变。
:::

::: solution exr:svd-best-rank-one
1. $A_1 = \begin{bmatrix} 1.5 & 1.5 \\ 4.5 & 4.5 \end{bmatrix}$来自@sec:reading-the-svd。误差$A - A_1$的秩为一，且具有单一奇异值$\sqrt5$，因此两个误差都是$\sqrt5 \approx 2.236$。
2. $A - B = \begin{bmatrix} 3 & 0 \\ 0 & 0 \end{bmatrix}$的范数是3，大于$\sqrt5$，正如@thm:eckart-young所述。
:::

::: solution exr:svd-transpose
由$A = U\Sigma V^{\mathsf T}$得$A^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}$。这里$V$和$U$正交，$\Sigma^{\mathsf T}$是一个$n \times m$矩阵，其对角线上是相同的正数$\sigma_1, \dots, \sigma_r$。所以这是$A^{\mathsf T}$的一个奇异值分解，左奇异向量是$V$的列，右奇异向量是$U$的列。于是由@thm:norm-sigma得$\lVert A^{\mathsf T} \rVert = \sigma_1 = \lVert A \rVert$。对方阵可逆的$A$，它的$n$个奇异值都相等，所以$\kappa(A^{\mathsf T}) = \sigma_1/\sigma_n = \kappa(A)$。
:::

::: solution exr:svd-norm-sigma
$\lVert A \rVert_F^2 = \operatorname{tr}(A^{\mathsf T}A)$，再由@thm:trace-det-eigenvalues可知，迹是$A^{\mathsf T}A$的特征值之和。这些特征值是$\sigma_1^2, \dots, \sigma_p^2$和若干零。另一种证法：对正交矩阵$Q$，$\lVert QB \rVert_F = \lVert B \rVert_F$，因为$Q$保持$B$每一列的长度。转置后同样适用于$BR$。所以$\lVert A \rVert_F = \lVert U\Sigma V^{\mathsf T} \rVert_F = \lVert \Sigma \rVert_F$，等于$\sqrt{\sigma_1^2 + \dots + \sigma_p^2}$。
:::

::: solution exr:svd-polar
1. $A = U\Sigma V^{\mathsf T} = (UV^{\mathsf T})(V\Sigma V^{\mathsf T})$。第一个因子是正交矩阵的乘积，因此是正交矩阵。第二个因子是对称矩阵，其特征值为$\sigma_i \ge 0$，因此是半正定的。
2. 利用$V = \frac{1}{\sqrt2}\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$和$U = \frac{1}{\sqrt{10}}\begin{bmatrix} 1 & -3 \\ 3 & 1 \end{bmatrix}$中的@ex:svd-square，
$$ S = 3\sqrt5\,\mathbf{v}_1\mathbf{v}_1^{\mathsf T} + \sqrt5\,\mathbf{v}_2\mathbf{v}_2^{\mathsf T} = \sqrt5\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} , \qquad Q = UV^{\mathsf T} = \frac{1}{\sqrt5}\begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix} . $$
验证：$QS = \begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix}\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$。$Q$是正切值为$\tfrac12$的旋转角。
3. $S^2 = V\Sigma^2V^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}U\Sigma V^{\mathsf T} = A^{\mathsf T}A$。若$A = QS$，其中$Q$正交、$S$半正定，则$A^{\mathsf T}A = SQ^{\mathsf T}QS = S^2$，所以$S$是$A^{\mathsf T}A$的半正定平方根，由@exr:sym-square-root知它是唯一的。当$A$可逆时，$S$也可逆，且$Q = AS^{-1}$也是唯一的。
:::

::: solution exr:svd-penrose
写出$A = U\Sigma V^{\mathsf T}$和$X = V\Sigma^{+}U^{\mathsf T}$。则$AXA = U\Sigma\Sigma^{+}\Sigma V^{\mathsf T} = A$，因为对角线上的$\sigma \cdot \sigma^{-1} \cdot \sigma = \sigma$，且零仍为零。同理$XAX = V\Sigma^{+}\Sigma\Sigma^{+}U^{\mathsf T} = X$。接下来，$AX = U(\Sigma\Sigma^{+})U^{\mathsf T}$，其中$\Sigma\Sigma^{+}$是对角矩阵，对角线上有$r$个 1 和若干零，所以$AX$是对称的。$XA = V(\Sigma^{+}\Sigma)V^{\mathsf T}$也是对称的。

为唯一性，设$X$和$Y$都满足四个方程。将它们依次代入，
$$ X = XAX = X(AX)^{\mathsf T} = XX^{\mathsf T}A^{\mathsf T} = XX^{\mathsf T}A^{\mathsf T}Y^{\mathsf T}A^{\mathsf T} = X(AX)^{\mathsf T}(AY)^{\mathsf T} = XAXAY = XAY , $$
$$ Y = YAY = (YA)^{\mathsf T}Y = A^{\mathsf T}Y^{\mathsf T}Y = A^{\mathsf T}X^{\mathsf T}A^{\mathsf T}Y^{\mathsf T}Y = (XA)^{\mathsf T}(YA)^{\mathsf T}Y = XAYAY = XAY . $$
所以 $X = Y$。
:::

::: solution exr:svd-eigen-bound
1. 设$A\mathbf{x} = \lambda\mathbf{x}$，其中$\mathbf{x}$是实单位向量。那么$\lambda^2 = \lVert A\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x}$；由@thm:rayleigh可知，它位于$A^{\mathsf T}A$的最小特征值与最大特征值之间，也就是位于$\sigma_n^2$与$\sigma_1^2$之间。
2. 由@thm:trace-det-eigenvalues可知，$\det A$是特征值的乘积，由@eq:svd-det可知，$|\det A| = \sigma_1\cdots\sigma_n$。
3. 两个特征值都是 1，而 $\sigma_1 \approx 10.099$ 和 $\sigma_2 \approx 0.099$ 的乘积为 1。幂次是 $A^k = \begin{bmatrix} 1 & 10k \\ 0 & 1 \end{bmatrix}$，因此 $\lVert A^k \rVert$ 的增长类似于 $10k$，远慢于上界 $\sigma_1^k$。特征值决定了 $A^k$ 在大 $k$ 时的增长情况；奇异值决定了单步中的最大拉伸。
:::

::: solution exr:svd-randomized
1. 该测试打印了$q = 0, 1, 2$最坏的相对误差$1.2 \times 10^{-1}$、$2.2 \times 10^{-2}$和$3.6 \times 10^{-3}$。
2. $(AA^{\mathsf T})^qA = U\Sigma^{2q+1}V^{\mathsf T}$，奇异值为$\sigma_i^{2q+1}$，奇异向量相同。样本$Y$是$\sigma_i^{2q+1}\mathbf{u}_i$的随机组合。沿$\mathbf{u}_i$方向、满足$i > k + p$的各分量都缩小了因子$(\sigma_i/\sigma_k)^{2q+1}$，所以$Y$更接近$\mathbf{u}_1, \dots, \mathbf{u}_k$张成的子空间。图像的奇异值在$\sigma_{20}$之后下降缓慢，因此比值$\sigma_{31}/\sigma_{20}$并不小，取幂会有帮助。
3. 记$l = k + p$。乘积$A\Omega$与$Q^{\mathsf T}A$各需$mnl$次乘法，每个幂步需$2mnl$次乘法，每次正交化约需$2ml^2$次乘法。对小的$l$，这个$l \times n$矩阵的 SVD 计算并不费时。当$m = n = 128$、$l = 30$、$q = 2$时，这约需$3 \times 10^6$次乘法。@alg:svd-jacobi的一轮扫描需$n(n - 1)/2$次旋转，每次旋转约需$7m + 4n$次乘法，合计约$10^7$次乘法，而作图需要 13 轮扫描。
:::

::: solution exr:svd-interlacing
$B^{\mathsf T}B$是$A^{\mathsf T}A$去掉最后一行和最后一列。把$\lambda_k$和$\mu_k$记作$A^{\mathsf T}A$和$B^{\mathsf T}B$的特征值，并把$\mathbb{R}^{n-1}$与$\mathbb{R}^n$中最后一个分量为0的向量子空间$H$对应。对$H$中的$\mathbf{x}$，两个瑞利商相等，因为$B\mathbf{x}' = A\mathbf{x}$。

由@exr:sym-courant-fischer，$\mu_k$等于所有$k$维子空间$W$⊂$H$上的瑞利商最小值之最大值，其中最小值在$W$上取。这些$W$是$\mathbb{R}^n$的$k$维子空间，所以$\mu_k \le \lambda_k$。接着，设$V$是$\mathbb{R}^n$的任意$k + 1$维子空间。那么$V \cap H$的维数至少为$k$，所以它包含一个$k$维子空间$W$。商在$V$上的最小值至多是它在$W$上的最小值，而后者至多为$\mu_k$。对$V$取最大值，得到$\lambda_{k+1} \le \mu_k$。开平方保持大小顺序，所以$\sigma_k(A) \ge \sigma_k(B) \ge \sigma_{k+1}(A)$。

例如，$\sigma(A) = \sqrt7, 1, 1$和$\sigma(B) = \sqrt5, 1$，且$\sqrt7 \ge \sqrt5 \ge 1 \ge 1 \ge 1$。
:::

::: hint exr:svd-two-by-two
$A^{\mathsf T}A$的对角线元素相等，因此其特征向量是$(1, 1)$和$(-1, 1)$。
:::

::: hint exr:svd-rank-one
对于矩阵$\mathbf{a}\mathbf{b}^{\mathsf T}$，将$\mathbf{a}$和$\mathbf{b}$除以它们的长度。
:::

::: hint exr:svd-diagonal
奇异值永不为负。把符号放进$U$的一列。
:::

::: hint exr:svd-norm-condition
黄金比例满足 $\varphi^2 = \varphi + 1$。
:::

::: hint exr:svd-symmetric
由谱分解计算 $A^{\mathsf T}A = A^2$。
:::

::: hint exr:svd-ellipse
令$\mathbf{x} = A^{-1}\mathbf{y}$，并使用$(A^{-1})^{\mathsf T}A^{-1} = (AA^{\mathsf T})^{-1}$。
:::

::: hint exr:svd-polar
在$U$和$\Sigma$之间插入$V^{\mathsf T}V = I$。
:::

::: hint exr:svd-penrose
为证明唯一性，用四个等式从$X$推出$XAY$，并从$Y$推出$XAY$。
:::

::: hint exr:svd-eigen-bound
取一个单位特征向量 $\mathbf{x}$，用两种方法计算 $\lVert A\mathbf{x} \rVert$。
:::

::: hint exr:svd-randomized
用$A$的SVD写出$q$个幂次步骤。
:::

::: hint exr:svd-interlacing
$B^{\mathsf T}B$是$A^{\mathsf T}A$的一个主子矩阵。两次使用@exr:sym-courant-fischer的极小极大原理。
:::
