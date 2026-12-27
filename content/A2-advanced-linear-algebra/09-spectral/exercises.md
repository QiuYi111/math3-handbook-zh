---
title: 练习
---

::: exercise exr:spec-normal-check {level=1}
下列哪些矩阵是正规矩阵？哪些是自伴矩阵？哪些是酉矩阵？

1. $\begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}$
2. $\begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$
3. $\begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$
4. $\begin{pmatrix} 2 & 1 + i \\ 1 - i & 3 \end{pmatrix}$
:::

::: exercise exr:spec-schur-2 {level=1}
设 $A = \begin{pmatrix} 1 & 2 \\ -2 & 5 \end{pmatrix}$。求一个酉矩阵 $Q$ 和一个上三角矩阵 $T$，使得 $A = QTQ^*$成立。然后验证 @eq:spec-schur-norm，并解释为何 $A$不是正规矩阵。
:::

::: exercise exr:spec-diagonalize {level=1}
设 $A = \begin{pmatrix} 1 & i \\ -i & 1 \end{pmatrix}$。求一个酉矩阵 $U$ 和一个对角矩阵 $D$，满足 $A = UDU^*$。将 $A$ 写成形式 @eq:spec-decomposition，并给出两个正交投影。
:::

::: exercise exr:spec-sqrt-2 {level=1}
求 $P = \begin{pmatrix} 10 & 6 \\ 6 & 10 \end{pmatrix}$ 的正平方根。$P$ 有多少个自伴平方根？
:::

::: exercise exr:spec-polar-2 {level=1}
求矩阵 $T = \begin{pmatrix} 0 & -2 \\ 1 & 0 \end{pmatrix}$ 的极分解 $T = UP$，并以文字描述 $U$ 和 $P$。给出 $T$ 的奇异值。
:::

::: exercise exr:spec-normal-parts {level=2}
设$T = A + iB$，其中$A$和$B$为自伴算子。

1. 证明 $T^*T - TT^* = 2i(AB - BA)$。
2. 由此可得：$T$是正规矩阵，当且仅当$AB = BA$。
3. 设$T$为正规矩阵。证明$T$的特征值是数$a_k + ib_k$，其中$a_k$和$b_k$是$A$和$B$在同一个特征向量上的特征值。
:::

::: exercise exr:spec-circulant {level=2 compute=true}
设$C = c_0I + c_1S + \dots + c_{N-1}S^{N-1}$为阶数为$N$的循环矩阵，其中$(Sx)_j = x_{j+1}$及下标取模$N$。

1. 证明每个傅里叶向量$f_k(j) = \omega^{jk}/\sqrt N$都是$S$的特征向量，对应的特征值为$\omega^k$。
2. 得出 $Cf_k = \hat c_kf_k$ 与 $\hat c_k = \sum_j c_j\omega^{jk}$ 的结论。
3. 取$N = 4$和$c = (1, 2, 0, 0)$，求四个特征值。用一个在傅里叶矩阵$U$上计算$U^*CU$的程序来检验。
:::

::: exercise exr:spec-positive-tests {level=2}
设$P$和$Q$为正算子。

1. 证明$P + Q$是正算子。
2. 证明若$\langle v, Pv \rangle = 0$，则$Pv = 0$。提示：使用$\sqrt P$。
3. 若$PQ = QP$，则$PQ$是正算子。
4. 证明$\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$不是自伴算子。因此第3部分需要$PQ = QP$。
:::

::: exercise exr:spec-rotation-axis {level=2}
设$Q$为一个实正交$3 \times 3$矩阵，满足$\det Q = 1$。

1. 使用@cor:spec-real-normal-form证明$Q$具有特征值1。因此$Q$是绕轴的一个旋转，旋转角为$\theta$。
2. 证明 $\operatorname{tr} Q = 1 + 2\cos\theta$。
3. 对于$Q = \frac13\begin{pmatrix} 2 & -1 & 2 \\ 2 & 2 & -1 \\ -1 & 2 & 2 \end{pmatrix}$，求轴和角度。
:::

::: exercise exr:spec-skew {level=2}
一个算子$T$在$T^* = -T$时是斜自伴的。

1. 证明$T$是正规矩阵，且其特征值位于虚轴上。
2. 设$T$为一个实反对称$n \times n$矩阵，其维度$n$为奇数。利用@cor:spec-real-normal-form证明$\det T = 0$。
3. 证明$I - T$可逆，且$(I + T)(I - T)^{-1}$是酉矩阵。
:::

::: exercise exr:spec-newton-2 {level=2 compute=true}
设$T = \begin{pmatrix} 0 & -2 \\ 1 & 0 \end{pmatrix}$，如@exr:spec-polar-2所示。

1. 手算牛顿迭代法@eq:spec-newton中的$X_1$和$X_2$。
2. 证明$X_k = \begin{pmatrix} 0 & -s_k \\ 1 & 0 \end{pmatrix}$，其中$s_0 = 2$，且$s_{k+1} = \frac12(s_k + 1/s_k)$。
3. 运行 `polar.Decompose` 在 $T$ 上，容差为 $10^{-12}$。需要多少步？
:::

::: exercise exr:spec-normal-poly {level=3}
设$T$是有限维复内积空间上的正规算子。

1. 证明对每个具有复系数的多项式$p$，$p(T)$都是正规的。
2. 证明存在某个多项式$q$，使得$T^* = q(T)$。提示：使用@eq:spec-decomposition，并对每个特征值构造多项式，使$q(\lambda_j) = \overline{\lambda_j}$。
3. 推得，每一个与$T$对易的算符也与$T^*$对易。
:::

::: exercise exr:spec-schur-inequality {level=3 lean=true}
设$A$为一个复$n \times n$矩阵，其特征值为$\lambda_1, \dots, \lambda_n$，按重数计。证明舒尔不等式
$$ |\lambda_1|^2 + \dots + |\lambda_n|^2 \le \lVert A \rVert_F^2 , $$
并证明等号成立当且仅当$A$是正规的。
:::

::: exercise exr:spec-polar-unique {level=3}
1. 设 $T = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$。求两个不同的酉矩阵 $U$，满足 $T = U\sqrt{T^*T}$。
2. 每一个算子也具有一个左极分解 $T = P'U'$，其中 $P' = \sqrt{TT^*}$ 和 $U'$ 为酉算子。
3. 设$T$可逆且满足$T = UP$。证明$T$是正规矩阵当且仅当$UP = PU$。
:::

::: exercise exr:spec-go-normal {level=3 compute=true}
函数`normal.Diagonalize`使用$H = A + cB$并结合$c = 0.618\dots$。

1. 设 $T = \operatorname{diag}(1 + i, 2)$。对于哪些 $c$，$H$ 有重特征值？
2. 设$Q$是一个非对角的酉矩阵，且定义$T' = QTQ^*$。将常数更改为$c$的值，对$T'$执行`Diagonalize`，并说明结果可能是错误的。解释该错误。
3. 解释为什么每个固定的$c$都会对某些正规矩阵失效，以及为什么随机选取的正规矩阵几乎不会让该方法失效。
:::

::: exercise exr:spec-numerical-range-normal {level=4 source=toeplitz1918}
设$T$是作用于$\mathbb{C}^2$上的算子，其特征值为$\lambda_1$和$\lambda_2$。由@exr:cip-numerical-range可知，$W(T)$是一个满椭圆，焦点为$\lambda_1$和$\lambda_2$，短轴为$|c|$，其中$c$是$T$的舒尔形式中对角线以上的元素。

1. 使用@eq:spec-schur-norm证明$|c|^2 = \lVert T \rVert_F^2 - |\lambda_1|^2 - |\lambda_2|^2$。
2. 可得，当$T$垂直时，$W(T)$恰好是从$\lambda_1$到$\lambda_2$的线段。
3. 求$T = \begin{pmatrix} 0 & 2 \\ 0 & 0 \end{pmatrix}$的$W(T)$。
:::

::: exercise exr:spec-newton-converges {level=4 source=higham1986}
设$T$可逆，且具有极分解$T = UP$，并设$X_k$满足@eq:spec-newton。

1. 证明对于规则$s_{k+1} = \frac12(s_k + 1/s_k)$，有$s_{k+1} - 1 = (s_k - 1)^2/(2s_k)$；对于$k \ge 1$，有$s_k \ge 1$。
2. 使用奇异值分解（SVD）证明 $\lVert X_{k+1} - U \rVert_2 \le \frac12\lVert X_k^{-1} \rVert_2\lVert X_k - U \rVert_2^2$。
3. 解释为什么当$\sigma_n$很小时误差一开始下降得不快，以及为什么取$\mu_k = (\sigma_1\sigma_n)^{-1/2}$的缩放步$X_{k+1} = \frac12(\mu_kX_k + \mu_k^{-1}X_k^{-*})$有帮助。
:::
