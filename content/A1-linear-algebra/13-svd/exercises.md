---
title: 练习
---

::: exercise exr:svd-two-by-two {level=1}
求矩阵 $A = \begin{bmatrix} 2 & 2 \\ -1 & 1 \end{bmatrix}$的奇异值分解。画出单位圆，向量 $\mathbf{v}_1$、$\mathbf{v}_2$，以及由向量 $\sigma_1\mathbf{u}_1$、$\sigma_2\mathbf{u}_2$确定的椭圆。
:::

::: exercise exr:svd-rank-one {level=1}
设 $A = \mathbf{a}\mathbf{b}^{\mathsf T}$，并设 $\mathbf{a} = (1, 2, 2)$ 和 $\mathbf{b} = (1, 2)$。

1. 写出$A$并求其秩。
2. 求$A$的简化奇异值分解（SVD）。$\sigma_1$如何用$\mathbf{a}$和$\mathbf{b}$表示？
3. 完成其完整的奇异值分解：求出$\mathbf{v}_2$以及两个向量$\mathbf{u}_2$、$\mathbf{u}_3$。
:::

::: exercise exr:svd-diagonal {level=1}
求每个矩阵的奇异值分解（SVD）。注意顺序和符号。

1. $\begin{bmatrix} 3 & 0 \\ 0 & -5 \end{bmatrix}$
2. $\begin{bmatrix} 0 & -2 \\ 1 & 0 \end{bmatrix}$
:::

::: exercise exr:svd-read {level=1}
设一个$4 \times 3$矩阵的奇异值分解为$A = U\Sigma V^{\mathsf T}$，奇异值为$6$、$2$、$0$，$U$的列为$\mathbf{u}_1, \dots, \mathbf{u}_4$，$V$的列为$\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3$。请用这些向量作答。

1. $A$的秩是多少？给出其四个子空间的一个基。
2. 求 $\lVert A \rVert$ 和 $\lVert A \rVert_F$。
3. 求解$A\mathbf{x} = \mathbf{0}$和$A\mathbf{x} = \mathbf{u}_1$的所有解。$A\mathbf{x} = \mathbf{u}_3$有解吗？
:::

::: exercise exr:svd-norm-condition {level=2}
设$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$，即第3章的剪切矩阵。

1. 求$A$的奇异值。证明它们是$\varphi$和$1/\varphi$，其中$\varphi = (1 + \sqrt5)/2$。
2. 求$\lVert A \rVert$、$\lVert A \rVert_F$和$\kappa(A)$，并检验@thm:norm-sigma是否对弗罗贝尼乌斯范数成立。
3. $A$的特征值都是1。为什么它们不能说明$A$的拉伸情况？
:::

::: exercise exr:svd-pinv-small {level=2}
利用矩阵的奇异值分解（SVD）求出每个矩阵的伪逆，并验证$AA^{+}A = A$。

1. $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$
2. 列向量$\begin{bmatrix} 1 \\ 1 \end{bmatrix}$
3. 行向量$\begin{bmatrix} 1 & 2 & 2 \end{bmatrix}$
4. $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$
:::

::: exercise exr:svd-symmetric {level=2}
设对称矩阵$A$有谱分解$A = Q\Lambda Q^{\mathsf T}$。

1. 证明$A$的奇异值是$|\lambda_i|$，并按降序排列。
2. 利用$Q$和$\Lambda$求$A$的奇异值分解（SVD）。在什么情况下可以取$U = V = Q$？
3. 对$A = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$完成上述任务。
:::

::: exercise exr:svd-orthogonal {level=2}
1. 求正交矩阵$Q$的奇异值，以及$Q$的奇异值分解。
2. 证明奇异值全为 1 的方阵是正交矩阵。
3. $cQ$的奇异值是什么？其中$c$是一个数。
:::

::: exercise exr:svd-tall-full {level=2}
求$A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}$的完整奇异值分解，其中$U$的阶数为3。$U$的哪一列张成左零空间？将答案与$A^{\mathsf T}\mathbf{y} = \mathbf{0}$对照验证。
:::

::: exercise exr:svd-ellipse {level=2}
设$A$为一个可逆的$2 \times 2$矩阵。

1. 证明：$\mathbf{y} = A\mathbf{x}$有$\lVert \mathbf{x} \rVert = 1$当且仅当$\mathbf{y}^{\mathsf T}(AA^{\mathsf T})^{-1}\mathbf{y} = 1$。
2. 请针对$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$写出这个方程，并验证$\sigma_1\mathbf{u}_1$满足该方程。
3. 使用@cor:principal-axes从方程中读出椭圆的半轴。与@prop:ellipse比较。
:::

::: exercise exr:svd-condition-sensitivity {level=2 compute=true}
设 $A = \begin{bmatrix} 1 & 1 \\ 1 & 1.001 \end{bmatrix}$。

1. 解$A\mathbf{x} = (2, 2.001)$和$A\mathbf{x} = (2, 2.002)$。比较$\mathbf{b}$的相对变化与$\mathbf{x}$的相对变化。
2. 计算奇异值和$\kappa(A)$，可以手算，也可以使用Go包。这里的界@eq:condition-bound接近紧致吗？
3. 用椭圆的图示来解释这个结果。
:::

::: exercise exr:svd-jacobi-step {level=2}
对$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$的列施加一次旋转@alg:svd-jacobi。求出$\alpha$、$\beta$、$\gamma$、$\zeta$、$t$、$c$、$s$以及新的列向量。证明一次旋转即可得到完整的奇异值分解，并与@ex:svd-square比较。
:::

::: exercise exr:svd-best-rank-one {level=2}
对于$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$：

1. 求$A_1$，并求出误差$\lVert A - A_1 \rVert$和$\lVert A - A_1 \rVert_F$。
2. 矩阵$B = \begin{bmatrix} 0 & 0 \\ 4 & 5 \end{bmatrix}$的秩也为一。求$\lVert A - B \rVert$，并验证它大于$\lVert A - A_1 \rVert$。
:::

::: exercise exr:svd-transpose {level=3 lean=true}
证明$A$和$A^{\mathsf T}$具有相同的正奇异值，且左奇异向量与右奇异向量互换角色。由此可得$\lVert A^{\mathsf T} \rVert = \lVert A \rVert$；当$A$是方阵且可逆时，还有$\kappa(A^{\mathsf T}) = \kappa(A)$。
:::

::: exercise exr:svd-norm-sigma {level=3 lean=true}
证明@thm:norm-sigma的弗罗贝尼乌斯部分：$\lVert A \rVert_F^2 = \sigma_1^2 + \dots + \sigma_p^2$。
:::

::: exercise exr:svd-polar {level=3}
1. 证明每个方阵都可写成$A = QS$，即正交矩阵$Q$与对称半正定矩阵$S$的乘积。这就是极分解。利用$Q = UV^{\mathsf T}$和$S = V\Sigma V^{\mathsf T}$。
2. 求$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$对应的$Q$和$S$。
3. 证明$S^2 = A^{\mathsf T}A$。利用@exr:sym-square-root证明$S$唯一；当$A$可逆时，$Q$也唯一。
:::

::: exercise exr:svd-penrose {level=3}
验证$X = A^{+}$满足@rem:penrose中的四个方程。再证明满足这四个性质的矩阵$X$是唯一的：如果$X$和$Y$都满足这四个性质，则$X = XAX = \dots = Y$。
:::

::: exercise exr:svd-eigen-bound {level=3}
设$A$是方阵，有一个实特征值$\lambda$。

1. 证明 $\sigma_n \le |\lambda| \le \sigma_1$。
2. 证明：当所有特征值都是实数时，$|\det A| = \sigma_1\cdots\sigma_n$等于$|\lambda_i|$的乘积。
3. 对于$A = \begin{bmatrix} 1 & 10 \\ 0 & 1 \end{bmatrix}$，将特征值与奇异值进行比较。这说明了$A^k$与$\sigma_1^k$之间的关系是什么？
:::

::: exercise exr:svd-randomized {level=4 compute=true source=halko2011}
Go 包中的函数`Randomized(a, k, p, q, rng)`估算最大的$k$个奇异值。它将$A$乘以一个随机数构成的$n \times (k + p)$矩阵$\Omega$，使$Y = A\Omega$的列正交归一，并返回小矩阵$Q^{\mathsf T}A$的奇异值。

1. 用$k = 20$、$p = 10$和$q = 0, 1, 2$次幂步在测试图片上运行它，并与`SVD`比较。测试`TestRandomized`打印出最差的相对误差。
2. $q$次幂迭代把$A$换成$(AA^{\mathsf T})^qA$。这个矩阵的奇异值是什么？用它们解释误差为什么随$q$下降。
3. 计算一次运行中的乘法次数，并与一次@alg:svd-jacobi扫描在$m \times n$矩阵上的乘法次数比较。
:::

::: exercise exr:svd-interlacing {level=4 source=hornjohnson2013}
设$A$是$m \times n$矩阵，且$m \ge n$；再设$B$是将$A$的最后一列去掉后得到的矩阵。证明奇异值交错：
$$ \sigma_1(A) \ge \sigma_1(B) \ge \sigma_2(A) \ge \sigma_2(B) \ge \dots \ge \sigma_{n-1}(B) \ge \sigma_n(A) . $$
用$A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 1 \end{bmatrix}$检验该结论。
:::

## 讨论

- 和同伴一起，用图画说明你选择的一个矩阵的@fig:svd-opening的三个步骤。然后让同伴挑选一个矩阵，并猜一猜这三个步骤中哪一个改变得最多。
- 讨论为什么矩阵的奇异值往往比它的特征值更有用。找一个两者相差很大的矩阵，再找一类两者相同的矩阵。
- 和朋友谈谈，当一张秩为128的图片被压缩到秩为20时，会丢失什么内容？图片中的哪些部分在低秩压缩后仍然保留，哪些部分会消失？试着设计一张压缩效果很差的图片。
- 一个小项目：编写一个 Go 程序，读取 PGM 格式的灰度图像，保留$k$个奇异值，并写出结果。将一张照片转换成 PGM 格式，用它来试运行程序，并把误差与@fig:eckart-young-error比较。
