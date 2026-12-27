---
title: 答案与解法
---

## 自我检测

::: answer chk:inconsistent-systems
1. 平均值 $3$。误差是 $-2$、$-1$ 和 $3$，因此最小的和是 $4 + 1 + 9 = 14$。
2. 点$(0, 0)$给出$c = 0$，而$(1, 1)$则给出$d = 1$。点$(2, 1)$要求$c + 2d = 1$，但$c + 2d = 2$。
3. 然后 $A^{\mathsf T}\mathbf{b} = \mathbf{0}$ 和 $\mathbf{p} = \mathbf{0}$。最小二乘解是满足 $\mathbf{x}$ 且 $A\mathbf{x} = \mathbf{0}$ 的解，即零空间 $N(A)$，而 $\mathbf{x} = \mathbf{0}$ 是其中的一个解。
:::

::: answer chk:normal-equations
1. $A$的各行是$(1, 0)$、$(0, 1)$和$(1, 1)$，且$\mathbf{b} = (1, 1, 0)$。法方程为$2x_1 + x_2 = 1$和$x_1 + 2x_2 = 1$，所以$\hat{\mathbf{x}} = (\tfrac13, \tfrac13)$。
2. $(A^{\mathsf T}A)^{\mathsf T} = A^{\mathsf T}(A^{\mathsf T})^{\mathsf T} = A^{\mathsf T}A$由@prop:transpose-product得出。
3. 这些解组成$\hat{\mathbf{x}} + N(A)$，且由@thm:rank-nullity得$\dim N(A) = 3 - 2 = 1$。所以它们在$\mathbb{R}^3$中构成一条直线。
4. $A^{\mathsf T}A = \begin{bmatrix} 4 & 2 \\ 2 & 2 \end{bmatrix}$的行列式为$4$，所以面积是$2$。
:::

::: answer chk:fitting
1. $\bar t = 1$和$\bar y = \tfrac23$。和为$\sum (t_i - \bar t)(y_i - \bar y) = \tfrac23 + 0 + \tfrac13 = 1$和$\sum (t_i - \bar t)^2 = 2$，因此$\hat d = \tfrac12$，$\hat c = \tfrac16$，该直线为$y = \tfrac16 + \tfrac12 t$。
2. 第一个正规方程说明残差之和为 0，除以 $m$ 得到 $\bar y - \hat c - \hat d\,\bar t = 0$。
3. 这些行是$(1, t_i, t_i^2)$：$(1, -1, 1)$、$(1, 0, 0)$、$(1, 1, 1)$和$(1, 2, 4)$。
4. 这些行$(2x_i, 2y_i, 1)$和右端项$x_i^2 + y_i^2$给出$c = 0$、$4a + c = 4$、$4b + c = 4$和$4a + 4b + c = 8$。这个方程组有精确解$a = b = 1$和$c = 0$：四个点位于以$(1, 1)$为圆心、以$\sqrt2$为半径的圆上。
:::

::: answer chk:least-squares-qr
1. 由$Q^{\mathsf T}\mathbf{b} = \tfrac12(1 + 0 + 1 + 2, 1 - 0 + 1 - 2) = (2, 0)$，在$2x_1 + x_2 = 2$中回代，当$x_2 = 0$时，得到$\hat{\mathbf{x}} = (1, 0)$。
2. $\lVert \mathbf{c}_2 \rVert^2$是平方误差的最小和，当$\mathbf{b}$在$C(A)$时等于$0$。所以$\mathbf{c}_2 = \mathbf{0}$。
3. 在$1$旁边，双精度数之间的间距为$2^{-52} \approx 2.2 \cdot 10^{-16}$。数$1 + 10^{-16}$比$1$高出不到半个间距，因此舍入到$1$。数$1 + 10^{-8}$比$1$高出几百万个间距。
:::

::: answer chk:approximation
1. $\mathbf{c}_0 = (1, 1, 1, 1)$、$\mathbf{c}_1 = (1, 0, -1, 0)$和$\mathbf{s}_1 = (0, 1, 0, -1)$。这三个点积分别是$1 - 1 = 0$、$1 - 1 = 0$和$0$。
2. $a_0 = \tfrac14(1 + 2 + 3 + 2) = 2$，$a_1 = \tfrac24(1 - 3) = -1$和$b_1 = \tfrac24(2 - 2) = 0$。
3. 这些向量是正交的，因此每个向量的系数是$(\mathbf{f} \cdot \mathbf{v})/(\mathbf{v} \cdot \mathbf{v})$，它与其他向量无关。
:::

::: answer chk:conditioning
1. $\lVert A\mathbf{x} \rVert^2 = 4x_1^2 + 0.0001x_2^2$，所以 $\sigma_{\max} = 2$，$\sigma_{\min} = 0.01$ 和 $\kappa(A) = 200$。
2. 当 $\mathbf{b}$ 与 $C(A)$ 正交时，即当 $A^{\mathsf T}\mathbf{b} = \mathbf{0}$。则 $\hat{\mathbf{x}} = \mathbf{0}$ 若列向量线性无关，相对界限无意义。
3. QR 方法损失约 6 位数字，保留约 10 位。正常方程损失约 12 位，仅保留约 4 位。
:::

## 练习题

::: solution exr:lsq-normal-small
1. $A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$，$A^{\mathsf T}\mathbf{b} = (5, 6)$，所以$\hat{\mathbf{x}} = (\tfrac43, \tfrac73)$，$\mathbf{r} = (-\tfrac13, -\tfrac13, \tfrac13)$。验证：$-\tfrac13 + \tfrac13 = 0$。
2. $A^{\mathsf T}A = \begin{bmatrix} 4 & 6 \\ 6 & 14 \end{bmatrix}$，$A^{\mathsf T}\mathbf{b} = (11, 23)$，所以$\hat{\mathbf{x}} = (\tfrac45, \tfrac{13}{10})$，$\mathbf{r} = (-0.4, 0.2, -0.1, 0.3)$。验证：各项相加为 0，且$2(-0.4) + 0 - 0.1 + 3(0.3) = 0$。
3. $A^{\mathsf T}A = 9$，$A^{\mathsf T}\mathbf{b} = 9$，所以$\hat x = 1$，$\mathbf{r} = (2, -2, 1)$。验证：$2 - 4 + 2 = 0$。
:::

::: solution exr:lsq-regression-points
1. $\bar t = 2$、$\bar y = \tfrac83$、$\hat d = 3/2$和$\hat c = -\tfrac13$。这条线是$y = -\tfrac13 + \tfrac32 t$，残差为$-\tfrac16$、$\tfrac13$、$-\tfrac16$，平方和为$\tfrac16$。
2. $\bar t = 0.5$、$\bar y = 2$、$\hat d = 7/5 = 1.4$和$\hat c = 1.3$。这条线是$y = 1.3 + 1.4t$，残差为$0.1$、$-0.3$、$0.3$、$-0.1$，平方和为$0.2$。
3. $\bar t = 2$、$\bar y = 2$、$\hat d = -13/10 = -1.3$和$\hat c = 4.6$。这条线是$y = 4.6 - 1.3t$，残差为$0.4$、$-0.3$、$0$、$-0.7$、$0.6$，平方和为$1.1$。
:::

::: solution exr:lsq-is-solution
$A^{\mathsf T}\mathbf{r}$的分量是$r_1 + r_2 + r_3$和$r_2 + 2r_3$。

1. $\mathbf{x} = (1, 1)$：$\mathbf{r} = (-1, 1, 0)$和$A^{\mathsf T}\mathbf{r} = (0, 1)$。不是最小二乘解。
2. $\mathbf{x} = (\tfrac12, \tfrac32)$：$\mathbf{r} = (-\tfrac12, 1, -\tfrac12)$和$A^{\mathsf T}\mathbf{r} = (0, 0)$。最小二乘解，且是唯一的，因为列向量线性无关。
3. $\mathbf{x} = (0, 2)$：$\mathbf{r} = (0, 1, -1)$和$A^{\mathsf T}\mathbf{r} = (0, -1)$。不是最小二乘解。
:::

::: solution exr:lsq-through-origin
$\mathbf{t} \cdot \mathbf{y} = 0.9 + 4.2 + 8.7 + 16.8 = 30.6$，$\mathbf{t} \cdot \mathbf{t} = 30$，所以$\hat d = 1.02$。残差是$-0.12$、$0.06$、$-0.16$和$0.12$，平方和是$0.058$。完整的回归直线是$y = -0.15 + 1.07t$，其残差是$-0.02$、$0.11$、$-0.16$、$0.07$，平方和是$0.043$。完整拟合不会更差，因为过原点的直线也是所有直线中的一部分：它在更大的范围内取最小值。
:::

::: solution exr:lsq-parabola
$A$的各行是$(1, -1, 1)$、$(1, 0, 0)$、$(1, 1, 1)$和$(1, 2, 4)$，并且
$$ A^{\mathsf T}A = \begin{bmatrix} 4 & 2 & 6 \\ 2 & 6 & 8 \\ 6 & 8 & 18 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{y} = \begin{bmatrix} 7 \\ 7 \\ 19 \end{bmatrix} . $$
解是$(c_0, c_1, c_2) = (\tfrac{3}{20}, -\tfrac{11}{20}, \tfrac54)$。残差是$\tfrac{1}{20}$、$-\tfrac{3}{20}$、$\tfrac{3}{20}$和$-\tfrac{1}{20}$，平方和是$\tfrac{1}{20}$。回归直线$y = 1.4 + 0.7t$的平方和是$6.3$。直线是$c_2 = 0$的抛物线，因此最佳抛物线至少和它一样好。
:::

::: solution exr:lsq-projection-matrix
1. $A^{\mathsf T}A = \begin{bmatrix} 3 & 3 \\ 3 & 5 \end{bmatrix}$，$(A^{\mathsf T}A)^{-1} = \tfrac16\begin{bmatrix} 5 & -3 \\ -3 & 3 \end{bmatrix}$，所以
$$ P = \frac16\begin{bmatrix} 5 & 2 & -1 \\ 2 & 2 & 2 \\ -1 & 2 & 5 \end{bmatrix} . $$
它是对称的，展开后得到$P^2 = P$。
2. $I - P = \tfrac16\begin{bmatrix} 1 & -2 & 1 \\ -2 & 4 & -2 \\ 1 & -2 & 1 \end{bmatrix} = \mathbf{u}\mathbf{u}^{\mathsf T}/(\mathbf{u}^{\mathsf T}\mathbf{u})$，其中$\mathbf{u} = (1, -2, 1)$。向量$\mathbf{u}$与两列都正交，且$C(A)^{\perp}$的维数是$3 - 2 = 1$，所以它是经过$\mathbf{u}$的直线。
3. $P\mathbf{b} = (\tfrac12, 2, \tfrac72)$和$(I - P)\mathbf{b} = (-\tfrac12, 1, -\tfrac12)$，如@exr:lsq-is-solution所示。
:::

::: solution exr:lsq-weighted
1. 新系统具有矩阵$W^{1/2}A$和右端项$W^{1/2}\mathbf{b}$，其中$W^{1/2}$是对角阵，其对角线元素为$\sqrt{w_i}$。其残差的元素为$\sqrt{w_i}\,r_i$，平方长度为$\sum w_i r_i^2$。其法方程为$(W^{1/2}A)^{\mathsf T}W^{1/2}A\hat{\mathbf{x}} = (W^{1/2}A)^{\mathsf T}W^{1/2}\mathbf{b}$，即$A^{\mathsf T}WA\hat{\mathbf{x}} = A^{\mathsf T}W\mathbf{b}$。
2. 加权平均 $(5.1 + 4.9 + 2 \cdot 5.3)/4 = 5.15$。
3. $2x = 6$的残差是$2(3 - x)$，其平方是$4(3 - x)^2$。因此它是$x = 3$，权重为4，加权平均值是$(1 \cdot 1 + 4 \cdot 3)/5 = 2.6$。
:::

::: solution exr:lsq-qr-hand
1. $r_{11} = 3$，$\mathbf{q}_1 = \tfrac13(1, 2, 2)$。于是$r_{12} = \mathbf{q}_1 \cdot (3, 0, 3) = 3$，$\mathbf{v}_2 = (3, 0, 3) - (1, 2, 2) = (2, -2, 1)$，$r_{22} = 3$，$\mathbf{q}_2 = \tfrac13(2, -2, 1)$。
2. $Q^{\mathsf T}\mathbf{b} = (\tfrac53, \tfrac13)$。于是$3x_2 = \tfrac13$给出$x_2 = \tfrac19$，$3x_1 + 3x_2 = \tfrac53$给出$x_1 = \tfrac49$。法方程$9x_1 + 9x_2 = 5$、$9x_1 + 18x_2 = 6$给出相同的结果。
3. $3 - \tfrac{25}{9} - \tfrac19 = \tfrac19$。因为$Q$是完整的正交矩阵，所以$\lVert Q^{\mathsf T}\mathbf{b} \rVert^2 = \lVert \mathbf{b} \rVert^2$，因此$\lVert \mathbf{c}_2 \rVert^2 = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{c}_1 \rVert^2$。验证：$\mathbf{r} = (\tfrac29, \tfrac19, -\tfrac29)$的平方长度是$\lVert \mathbf{r} \rVert^2 = \tfrac19$。
:::

::: solution exr:lsq-exponential
1. 数据$\ln 2 = 0.693$、$\ln 3 = 1.099$和$\ln 7 = 1.946$在$t = 0, 1, 2$处给出$\hat k = (1.946 - 0.693)/2 = 0.626$和$\ln C = 1.246 - 0.626 = 0.620$，所以$C = 1.86$，$y \approx 1.86\,e^{0.626t}$。
2. $\delta y$的一个小变化会使$\ln y$大约变化$\delta y / y$。因此当$y$较小时，$y$中给定大小的误差在$\ln y$里影响更大。对数拟合接近于$y$的加权拟合，权重为$1/y_i^2$。
:::

::: solution exr:lsq-fourier-small
1. 由$\cos t_k = 1, \tfrac12, -\tfrac12, -1, -\tfrac12, \tfrac12$和$\cos 2t_k = 1, -\tfrac12, -\tfrac12, 1, -\tfrac12, -\tfrac12$：$a_0 = \tfrac86 = \tfrac43$，$a_1 = \tfrac26(3 - 1) = \tfrac23$和$a_2 = \tfrac26(3 - 1) = \tfrac23$。正弦值为$b_1 = b_2 = 0$，因为样本$f(t_k)$和$f(t_{6-k})$相等，而它们的正弦值互为相反。
2. $\lVert \mathbf{f} \rVert^2 = 14$和$6a_0^2 = \tfrac{32}{3}$。次数1：$14 - \tfrac{32}{3} - 3 \cdot \tfrac49 = 2$。次数2：$2 - \tfrac43 = \tfrac23$。
3. 其余部分是$\tfrac13\mathbf{c}_3$：在$t_0$处拟合值为$\tfrac43 + \tfrac23 + \tfrac23 = \tfrac83$和$3 - \tfrac83 = \tfrac13$，其余依次正负交替。系数为$(\mathbf{f} \cdot \mathbf{c}_3)/(\mathbf{c}_3 \cdot \mathbf{c}_3) = \tfrac26$，且$\mathbf{c}_3 \cdot \mathbf{c}_3 = N$，而不是$N/2$，因为每个采样点处都有$\cos^2(3t_k) = 1$。
:::

::: solution exr:lsq-gram-volume
$A^{\mathsf T}A = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$的行列式为$2 \cdot 3 - 1 \cdot 1 + 1 \cdot (-1) = 4$，所以体积为$2$。对于该面，$2 \cdot 2 - 1^2 = 3$，面积为$\sqrt3$。
:::

::: solution exr:lsq-condition-diagonal
1. $\lVert A\mathbf{x} \rVert^2 = 4x_1^2 + \tfrac14 x_2^2$，所以 $\sigma_{\max} = 2$，$\sigma_{\min} = \tfrac12$ 和 $\kappa(A) = 4$。
2. $\hat{\mathbf{x}} = (1, 0)$和$\mathbf{p} = (2, 0, 0)$。这一变化得到$\delta\hat{\mathbf{x}} = (0, 0.02)$。@eq:lsq-sensitivity的左边是$0.02$，右边是$4 \cdot 0.01/2 = 0.02$。
3. 若各列两两正交，长度均为$L$，则$\lVert A\mathbf{x} \rVert^2 = \sum_j x_j^2 L^2 = L^2\lVert \mathbf{x} \rVert^2$；所以每次拉伸都是$L$，且$\kappa(A) = L/L = 1$。
:::

::: hint exr:lsq-normal-proof
展开式为$\lVert \mathbf{r} - A\mathbf{y} \rVert^2 = \lVert \mathbf{r} \rVert^2 - 2\,\mathbf{y} \cdot A^{\mathsf T}\mathbf{r} + \lVert A\mathbf{y} \rVert^2$。若$A^{\mathsf T}\mathbf{r} = \mathbf{0}$，中间项为零。否则，取$\mathbf{y} = s\,A^{\mathsf T}\mathbf{r}$，其中$s > 0$很小：中间项为$-2s\lVert A^{\mathsf T}\mathbf{r} \rVert^2$，末项为一个常数乘以$s^2$。
:::

::: hint exr:lsq-ata-proof
1. 见@thm:ata-invertible的证明：$A^{\mathsf T}A\mathbf{x} = \mathbf{0}$得出$\lVert A\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = 0$。
2. 两个矩阵都有$n$列。
3. 因为$C(A^{\mathsf T}A) \subseteq C(A^{\mathsf T})$（因$A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}(A\mathbf{x})$）。由第2部分和$\operatorname{rank} A^{\mathsf T} = \operatorname{rank} A$可知，两者维数均为$\operatorname{rank} A$。
:::

::: hint exr:lsq-mean-minimizes
1. 写$b_i - x = (b_i - \bar b) - (x - \bar b)$，使用$\sum (b_i - \bar b) = 0$。
2. $\mathbf{b}$在通过$\mathbf{1}$的直线上的投影是$\frac{\mathbf{b} \cdot \mathbf{1}}{\mathbf{1} \cdot \mathbf{1}}\mathbf{1} = \bar b\,\mathbf{1}$。
3. 当$\bar t = 0$时，$\mathbf{1} \cdot \mathbf{t} = m\bar t = 0$，并且$A^{\mathsf T}A$是对角矩阵。
:::

::: hint exr:lsq-residual-fit
1. $\mathbf{p}$位于$C(A)$中，$\mathbf{r}$位于$C(A)^{\perp}$中。然后使用勾股定理。
2. 如果$\mathbf{1}$在$C(A)$中，则$\mathbf{1} \cdot \mathbf{r} = 0$。
3. 试着取点$(1, 1)$和$(2, 1)$：斜率为$\tfrac35$。
:::

::: hint exr:lsq-history
1. 勒让德：一条简单的规则，能平衡误差；只有一个未知数时，它给出平均值。高斯：在误差服从正态分布时，给出最可能的值。
2. 高斯问：误差遵循什么规律时，平均值最可能是真实值？他发现了正态分布律。按这条规律，最可能的值使$\sum r_i^2$最小，这一点由密度函数的指数部分看出。
3. 看看斯蒂格勒对高斯笔记、信件以及其他天文学家报告的论述。
:::

::: hint exr:lsq-outlier
1. 由@eq:lsq-regression-line，坏读数使斜率变化$20(t_9 - \bar t)/\sum (t_i - \bar t)^2 = 20 \cdot 4.5/82.5 \approx 1.1$。
2. 有45对。其中最优的一对在$y_9$变化时几乎不动，因为它能经过两个好点，并且只需支付$|r_9|$一次。
3. 在最小二乘法中，一个点的误差会使其影响无限增大。在最小绝对偏差法中，这种影响有界。
:::
