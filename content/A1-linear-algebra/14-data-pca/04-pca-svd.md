---
title: 用 SVD 计算 PCA
---

协方差矩阵是$S = X_c^{\mathsf T}X_c/(N - 1)$，而第 13 章在$A$的奇异值分解（SVD）中找到了矩阵$A^{\mathsf T}A$的特征向量。因此，主方向可以从中位数化数据的 SVD 得到，不必再使用$S$。

::: theorem thm:pca-svd (用 SVD 进行 PCA)
设$X_c$为$N \times d$数据矩阵的中心化数据，其奇异值分解为$X_c = U\Sigma W^{\mathsf T}$，奇异值为$\sigma_1 \ge \sigma_2 \ge \dots$。则：

1. $W$的各列$\mathbf{w}_1, \dots, \mathbf{w}_d$是数据的主方向；
2. $\mathbf{w}_k$上的方差为$\lambda_k = \sigma_k^2/(N - 1)$，其中$\sigma_k = 0$对应于$k > \min(N, d)$；
3. 分数矩阵是$Z = X_cW = U\Sigma$，因此在方向$k$上的分数是$\mathbf{z}_k = \sigma_k\mathbf{u}_k$。
:::

::: proof
因为 $U^{\mathsf T}U = I$，
$$ S = \frac{1}{N - 1}W\Sigma^{\mathsf T}U^{\mathsf T}U\Sigma W^{\mathsf T} = W\Bigl(\frac{1}{N - 1}\Sigma^{\mathsf T}\Sigma\Bigr)W^{\mathsf T} . $$
括号中的矩阵是对角矩阵，其元素$\sigma_k^2/(N - 1)$按递减顺序排列，且$W$是正交矩阵。因此，这是$S$的谱分解，第1和第2部分得证。对于第3部分，$X_cW = U\Sigma W^{\mathsf T}W = U\Sigma$，$U\Sigma$的第$k$列是$\sigma_k\mathbf{u}_k$。
:::

::: lean thm:pca-svd
:::

该定理还给出正方差方向个数的上界。$X_c$的秩不超过$d$，也不超过$N - 1$，因为它的$d$列都位于向量和为 0 的$\mathbb{R}^N$子空间中。所以$\lambda_k$中至多有$\min(N - 1, d)$个为正。两个点只有一个正方差方向，就是从其中一个点指向另一个点的方向。

::: example ex:pca-five-svd
对于五个点，@ex:pca-five-directions给出$\lambda_1 = 9$和$\lambda_2 = 1$。所以$\sigma_1 = \sqrt{4 \cdot 9} = 6$和$\sigma_2 = \sqrt{4 \cdot 1} = 2$。左奇异向量就是得分除以奇异值：
$$ \mathbf{u}_1 = \frac{\mathbf{z}_1}{6} = \frac{1}{3\sqrt2}(-3, -1, 0, 2, 2), \qquad \mathbf{u}_2 = \frac{\mathbf{z}_2}{2} = \frac{1}{\sqrt2}(0, 0, 0, 1, -1) . $$
两者长度均为1，且$X_c = 6\,\mathbf{u}_1\mathbf{w}_1^{\mathsf T} + 2\,\mathbf{u}_2\mathbf{w}_2^{\mathsf T}$。
:::

## 算法

::: algorithm alg:pca (主成分分析)
输入：一个$N \times d$数据矩阵$X$，其中$N \ge 2$。

1. $\mathbf{m} \leftarrow$$X$各行的平均值；$X_c \leftarrow X - \mathbf{1}\mathbf{m}^{\mathsf T}$
2. 计算薄奇异值分解$X_c = U\Sigma W^{\mathsf T}$
3. $\lambda_k \leftarrow \sigma_k^2/(N - 1)$，对每个$k$
4. $Z \leftarrow U\Sigma$，即得分
5. 返回$\mathbf{m}$、方向$W$、方差$\lambda_k$和得分$Z$
:::

在 Go 中，函数`PCA`按该算法执行。它调用`Centre`，还调用第 13 章`examples/A1/svd`包中的函数`SVD`，该函数用@alg:svd-jacobi的单边雅可比方法计算薄 SVD：

```go file=examples/A1/pca/pca.go region=svd
mean, xc := Centre(x)
u, sigma, w, _ := svd.SVD(xc) // xc = U Σ W^T
n := float64(len(x))
variances := make([]float64, len(sigma))
for k, s := range sigma {
    variances[k] = s * s / (n - 1)
}
```

然后它修正符号，如@pit:pca-sign所述，并计算得分：

```go file=examples/A1/pca/pca.go region=scores
scores := make(Matrix, len(u))
for i := range u {
    scores[i] = make([]float64, len(sigma))
    for k, s := range sigma {
        scores[i][k] = u[i][k] * s // the row i of U Σ
    }
}
```

该程序包的测试在五个点上运行`PCA`，检验均值$(4, 5)$、方差 9 和 1、方向$(1, 1)/\sqrt2$，以及@ex:pca-five-directions的得分。

## 为何不用协方差矩阵

你也可以用`Covariance`算出$S$，再把它交给特征值程序，例如第 12 章的雅可比方法。对于规模适中、各方差大小相近的数据，两种做法给出相同的数值。SVD 做法在两种情况下更好。

第一种情况是精度。$S$的特征值之比$\lambda_1/\lambda_d$等于$X_c$的奇异值之比$\sigma_1/\sigma_d$的平方，这一点已在@sec:conditioning中对正规方程指出过。约为最大方差$10^{-16}$倍的方差，已经和$S$各元素的舍入误差处于同一量级，所以对$S$使用特征值程序时，这个方差一位正确数字也得不到。@ex:svd-lauchli用一个小矩阵展示了这一点。$X_c$的 SVD 直接处理平方根，即$\sigma_k$，能算出同一个很小的方差，并有好几位正确数字。小方差在寻找相互依赖的特征时很重要：方差接近 0 说明特征的某种组合几乎不变。

第二种情况是形状。由$N = 100$张尺寸为$64 \times 64$像素的图片组成的数据集有$d = 4096$个特征。这时$S$约有$1.7 \cdot 10^7$个元素，构造它大约需要$Nd^2 \approx 1.7 \cdot 10^9$次乘法。$X_c$的薄 SVD 只需要 100 个奇异向量，雅可比方法只在 100 列上运算，每列长 4096。@exr:pca-eigenfaces用到了这一点。

::: check chk:pca-svd
1. 11 个样本的中心化数据，其奇异值为 10、5 和 0。求沿各主方向的方差和总方差。
2. 一个数据矩阵具有 $N = 3$ 和 $d = 5$。最多有多少个主方向具有正方差？
3. 在@ex:pca-five-svd中，检查$6\,\mathbf{u}_1\mathbf{w}_1^{\mathsf T} + 2\,\mathbf{u}_2\mathbf{w}_2^{\mathsf T}$的第 4 行是否是$(1, 3)$。
:::
