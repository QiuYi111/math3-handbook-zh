---
title: 分解
---

@prop:ellipse的向量对任意矩阵都存在，无论是否为方阵，无论是否可逆。仅数量不同：秩为$r$的矩阵有$r$个正奇异值，其余方向趋于$\mathbf{0}$。

::: definition def:singular-vectors (奇异向量)
设$A$是实$m \times n$矩阵，$\sigma > 0$是它的一个奇异值。若$\mathbb{R}^n$中的单位向量$\mathbf{v}$与$\mathbb{R}^m$中的单位向量$\mathbf{u}$满足
$$ A\mathbf{v} = \sigma\mathbf{u} \qquad\text{and}\qquad A^{\mathsf T}\mathbf{u} = \sigma\mathbf{v} $$
则称$\mathbf{v}$为$A$对应$\sigma$的一个**右奇异向量**，$\mathbf{u}$为一个**左奇异向量**。
:::

两个方程合起来得到$A^{\mathsf T}A\mathbf{v} = \sigma A^{\mathsf T}\mathbf{u} = \sigma^2\mathbf{v}$和$AA^{\mathsf T}\mathbf{u} = \sigma^2\mathbf{u}$。所以右奇异向量是$A^{\mathsf T}A$的特征向量，左奇异向量是$AA^{\mathsf T}$的特征向量，特征值都是$\sigma^2$。在@sec:circle-to-ellipse的例子中，$A^{\mathsf T}\mathbf{u}_1 = (3 + 12, 15)/\sqrt{10} = 15(1, 1)/\sqrt{10} = 3\sqrt5\,\mathbf{v}_1$，正符合定义。

::: theorem thm:svd (奇异值分解)
设$A$是秩为$r$的实$m \times n$矩阵。存在阶数为$m$的正交矩阵$U$、阶数为$n$的正交矩阵$V$，以及满足 $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_r > 0$ 的数
$$ A = U\Sigma V^{\mathsf T} , \qquad \Sigma = \begin{bmatrix} \operatorname{diag}(\sigma_1, \dots, \sigma_r) & 0 \\ 0 & 0 \end{bmatrix} \quad (m \times n) . $$ {#eq:svd}
数$\sigma_i$是$A$的正奇异值；$V$的列$\mathbf{v}_1, \dots, \mathbf{v}_r$和$U$的列$\mathbf{u}_1, \dots, \mathbf{u}_r$分别是它们对应的右奇异向量和左奇异向量；并且对$i > r$有$A\mathbf{v}_i = \mathbf{0}$。
:::

::: proof
阶数为$n$的矩阵$A^{\mathsf T}A$是对称矩阵。由@thm:spectral-real，它有一组由特征向量组成的标准正交基$\mathbf{v}_1, \dots, \mathbf{v}_n$，并可排序为$\lambda_1 \ge \dots \ge \lambda_n$。每个$\lambda_i = \lVert A\mathbf{v}_i \rVert^2 \ge 0$都满足@eq:svd-length-squared。设$s$是正特征值的个数，对$i \le s$令$\sigma_i = \sqrt{\lambda_i}$，并令$\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$。由@eq:svd-images-orthogonal，向量$\mathbf{u}_1, \dots, \mathbf{u}_s$标准正交，且对$i > s$有$A\mathbf{v}_i = \mathbf{0}$。

由@cor:orth-basis-exists，列表$\mathbf{u}_1, \dots, \mathbf{u}_s$可扩充为$\mathbb{R}^m$的标准正交基$\mathbf{u}_1, \dots, \mathbf{u}_m$。设$U$和$V$是以这些基向量为列的矩阵。那么$AV$的列是$\sigma_1\mathbf{u}_1, \dots, \sigma_s\mathbf{u}_s, \mathbf{0}, \dots, \mathbf{0}$，$U\Sigma$的列也相同，逐列看去都是如此。所以$AV = U\Sigma$，并且因为$VV^{\mathsf T} = I$，有$A = U\Sigma V^{\mathsf T}$。

还需证明$s = r$。向量$A\mathbf{v}_1, \dots, A\mathbf{v}_n$张成列空间$C(A)$，因为$\mathbf{v}_i$是$\mathbb{R}^n$的一组基。其中$\sigma_1\mathbf{u}_1, \dots, \sigma_s\mathbf{u}_s$线性无关，其余为零向量。所以$s = \dim C(A) = r$。最后，$A^{\mathsf T}\mathbf{u}_i = A^{\mathsf T}A\mathbf{v}_i/\sigma_i = \sigma_i\mathbf{v}_i$，因此$\mathbf{u}_i$和$\mathbf{v}_i$是奇异向量。
:::

::: lean thm:svd
:::

::: definition def:svd (奇异值分解)
若$A$的一个分解@eq:svd成立，则称它是$A$的一个**奇异值分解**，$U$和$V$的列分别是它的左奇异向量和右奇异向量。只保留$U$和$V$的前$r$列，就得到**简化奇异值分解**
$$ A = U_r\Sigma_rV_r^{\mathsf T} = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \sigma_2\mathbf{u}_2\mathbf{v}_2^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T} , $$ {#eq:svd-reduced}
其中$U_r$的大小为$m \times r$，$\Sigma_r = \operatorname{diag}(\sigma_1, \dots, \sigma_r)$和$V_r$的大小为$n \times r$。
:::

这种分解常称为 SVD。简化形式去掉了$U$和$V$中乘以$\Sigma$的零的那些列。这些列不改变乘积，但补全了基，@sec:reading-the-svd会用到这些列。@fig:svd-factors画出了各因子的形状。程序也会用瘦型形式：$U$和$V$都取$p = \min(m, n)$列，$\Sigma$为$p$阶矩阵；它介于完整形式和简化形式之间。

::: figure fig:svd-factors {fig=a1-svd-factors width=0.8}
$A = U\Sigma V^{\mathsf T}$的形状：高矩阵、秩为3（$6 \times 4$），正方阵且可逆（$4 \times 4$），宽矩阵、秩为3（$3 \times 5$）。$U$中的深色列与$V^{\mathsf T}$中的深色行构成简化分解。$\Sigma$中浅色部分乘以零行和零列，其唯一非零项是深色$\sigma_1, \dots, \sigma_r$。
:::

::: example ex:svd-square
对$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$，@sec:circle-to-ellipse中的向量给出
$$ A = U\Sigma V^{\mathsf T} = \frac{1}{\sqrt{10}}\begin{bmatrix} 1 & -3 \\ 3 & 1 \end{bmatrix}\begin{bmatrix} 3\sqrt5 & 0 \\ 0 & \sqrt5 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ -1 & 1 \end{bmatrix} . $$
乘开验证：两个标量的乘积是$1/\sqrt{20}$，即$\begin{bmatrix} 1 & -3 \\ 3 & 1 \end{bmatrix}\begin{bmatrix} 3\sqrt5 & 3\sqrt5 \\ -\sqrt5 & \sqrt5 \end{bmatrix} = \sqrt5\begin{bmatrix} 6 & 0 \\ 8 & 10 \end{bmatrix}$，也就是$\sqrt5/\sqrt{20} = \tfrac12$。$U$和$V$都是旋转，这正是@fig:svd-opening所示的情形。行列式是$\det A = 15 = \sigma_1\sigma_2$，因为$\det U = \det V = 1$。
:::

::: example ex:svd-tall
取一个高矩阵$B = \begin{bmatrix} 1 & 1 \\ 0 & 1 \\ 1 & 0 \end{bmatrix}$，其秩为2。则$B^{\mathsf T}B = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$的特征值为3和1，对应的特征向量分别为$\mathbf{v}_1 = (1, 1)/\sqrt2$和$\mathbf{v}_2 = (-1, 1)/\sqrt2$。因此$\sigma_1 = \sqrt3$和$\sigma_2 = 1$，以及
$$ \mathbf{u}_1 = \frac{B\mathbf{v}_1}{\sqrt3} = \frac{1}{\sqrt6}\begin{bmatrix} 2 \\ 1 \\ 1 \end{bmatrix} , \qquad \mathbf{u}_2 = \frac{B\mathbf{v}_2}{1} = \frac{1}{\sqrt2}\begin{bmatrix} 0 \\ 1 \\ -1 \end{bmatrix} . $$
简化分解为$B = \sqrt3\,\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \mathbf{u}_2\mathbf{v}_2^{\mathsf T}$。要得到完整分解，$\mathbf{u}_3$是一个与$\mathbf{u}_1$和$\mathbf{u}_2$都正交的单位向量，例如$\mathbf{u}_3 = (1, -1, -1)/\sqrt3$。它张成左零空间：$B^{\mathsf T}\mathbf{u}_3 = \mathbf{0}$。
:::

分解不唯一。每一对$\mathbf{u}_i$和$\mathbf{v}_i$可以同时变号。当奇异值重复时，$A^{\mathsf T}A$的对应特征空间中任一组标准正交基都可以，例如单位矩阵，此时$U = V$可以是任意正交矩阵。奇异值本身是唯一的，因为它们来自$A^{\mathsf T}A$的特征值。

::: pitfall pit:svd-independent-u
不要从$AA^{\mathsf T}$的特征向量计算$U$，也不要从$A^{\mathsf T}A$的特征向量计算$V$。特征向量仅在符号上确定，错误的符号配对会得到$U\Sigma V^{\mathsf T} \neq A$。对于$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$，选择$\mathbf{u}_1 = -(1, 3)/\sqrt{10}$配合$\mathbf{v}_1 = (1, 1)/\sqrt2$是两个矩阵的特征向量对，但其在第一项中会得到$-A$。先取$\mathbf{v}_i$，再取$\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$。
:::

## 计算分解

上述证明给出一种计算方法：构造$A^{\mathsf T}A$，求它的特征值和特征向量，再开平方。精确计算时这是对的。用浮点数计算时，小的奇异值可能一位数字都留不下。原因是构造$A^{\mathsf T}A$会把奇异值平方。奇异值$10^{-9}$变成特征值$10^{-18}$，把它加到 1 上就消失了，因为`float64`只保留约 16 位数字。

::: example ex:svd-lauchli
Läuchli 的矩阵，
$$ A = \begin{bmatrix} 1 & 1 \\ \varepsilon & 0 \\ 0 & \varepsilon \end{bmatrix} , \qquad A^{\mathsf T}A = \begin{bmatrix} 1 + \varepsilon^2 & 1 \\ 1 & 1 + \varepsilon^2 \end{bmatrix} , $$
奇异值为$\sqrt{2 + \varepsilon^2}$和$\varepsilon$，因为$A^{\mathsf T}A$的特征值为$2 + \varepsilon^2$和$\varepsilon^2$。由$\varepsilon = 10^{-9}$可知，计算得到的元素$1 + \varepsilon^2$恰好为1。计算得到的$A^{\mathsf T}A$是奇异矩阵$\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$，该方法返回$\sigma_2 = 0$，且无正确有效数字。矩阵$A$本身在此意义上并不接近奇异：它的两列相互独立，夹角约为$10^{-9}$弧度。
:::

好的方法直接作用于$A$，且只用正交矩阵改变它；正交矩阵保持长度，所以不会放大舍入误差。Go 包中的方法是 Hestenes [@hestenes1958] 提出的单侧雅可比法。它对$A$的各列反复做平面旋转，直到各列两两正交。若$AV = W$的列$\mathbf{w}_1, \dots, \mathbf{w}_n$两两正交，且$V$是正交矩阵，则$\sigma_i = \lVert \mathbf{w}_i \rVert$，于是$\mathbf{u}_i = \mathbf{w}_i/\sigma_i$是单位正交向量，且$A = W V^{\mathsf T} = U\Sigma V^{\mathsf T}$。

一个旋转作用于两列$\mathbf{w}_p$和$\mathbf{w}_q$。它就是@sec:rayleigh中雅可比方法所用的旋转，作用在$W^{\mathsf T}W$中对应$p$和$q$的$2 \times 2$部分：
$$ \begin{bmatrix} \alpha & \gamma \\ \gamma & \beta \end{bmatrix} = \begin{bmatrix} \mathbf{w}_p \cdot \mathbf{w}_p & \mathbf{w}_p \cdot \mathbf{w}_q \\ \mathbf{w}_p \cdot \mathbf{w}_q & \mathbf{w}_q \cdot \mathbf{w}_q \end{bmatrix} . $$
新列为$c\,\mathbf{w}_p - s\,\mathbf{w}_q$和$s\,\mathbf{w}_p + c\,\mathbf{w}_q$，它们的点积为$cs(\alpha - \beta) + (c^2 - s^2)\gamma$。与@eq:jacobi-angle一样，当$t = s/c$且$\zeta = (\beta - \alpha)/(2\gamma)$时，点积为零，
$$ t = \frac{\operatorname{sign}\zeta}{|\zeta| + \sqrt{\zeta^2 + 1}} , \qquad c = \frac{1}{\sqrt{t^2 + 1}} , \qquad s = tc . $$ {#eq:svd-jacobi-angle}
相同的旋转作用于$V$的第$p$列和第$q$列，该变换初始为单位矩阵。

::: algorithm alg:svd-jacobi (单侧雅可比法)
1. 设定$W = A$和$V = I$
2. 重复扫掠，直到$W$中没有一对列需要旋转
3. | 每一对$p < q$
4. | | 如果$\mathbf{w}_p$和$\mathbf{w}_q$不正交，用@eq:svd-jacobi-angle求出$c$、$s$
5. | | 旋转$W$和$V$的列$p$、$q$
6. 设定$\sigma_j = \lVert \mathbf{w}_j \rVert$和$\mathbf{u}_j = \mathbf{w}_j/\sigma_j$用于$\sigma_j > 0$。
7. 将$\sigma_j$按降序排列，同时对应$U$和$V$的列。
:::

在 Go 中，旋转会计算三个点积，再变换这两列。若$|\gamma| \le \text{tol}\sqrt{\alpha\beta}$，或$\gamma$在整矩阵的舍入误差范围内，则这对列就算正交：已经小到舍入误差以下的列不必再旋转。

```go file=examples/A1/svd/svd.go region=rotate
alpha, beta, gamma := 0.0, 0.0, 0.0 // the entries pp, qq, pq of U^T U
for i := range u {
    alpha += u[i][p] * u[i][p]
    beta += u[i][q] * u[i][q]
    gamma += u[i][p] * u[i][q]
}
if math.Abs(gamma) <= tol*math.Sqrt(alpha*beta) || math.Abs(gamma) <= floor {
    return false
}
zeta := (beta - alpha) / (2 * gamma)
t := 1 / (math.Abs(zeta) + math.Sqrt(zeta*zeta+1))
if zeta < 0 {
    t = -t
}
c := 1 / math.Sqrt(t*t+1)
s := t * c
for i := range u {
    uip, uiq := u[i][p], u[i][q]
    u[i][p], u[i][q] = c*uip-s*uiq, s*uip+c*uiq
}
for i := range v {
    vip, viq := v[i][p], v[i][q]
    v[i][p], v[i][q] = c*vip-s*viq, s*vip+c*viq
}
return true
```

函数`SVD`作用于行数不少于列数的矩阵；对于宽矩阵，它分解$A^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}$并交换$U$与$V$的角色。它反复进行扫除操作，直到某一次扫除不再产生旋转，然后将奇异值读出为各列的长度。

```go file=examples/A1/svd/svd.go region=sweep
m, n := len(a), len(a[0])
u, v = clone(a), zeros(n, n)
for i := range v {
    v[i][i] = 1
}
tol := float64(m) * 1e-16
floor := 0.0 // (tol times the Frobenius norm of a), squared
for i := range a {
    for j := range a[i] {
        floor += a[i][j] * a[i][j]
    }
}
floor *= tol * tol
for sweeps = 1; sweeps <= 40; sweeps++ {
    rotated := false
    for p := 0; p < n-1; p++ { // one sweep: every pair p < q once
        for q := p + 1; q < n; q++ {
            if rotate(u, v, p, q, tol, floor) {
                rotated = true
            }
        }
    }
    if !rotated {
        break
    }
}
sigma = make([]float64, n)
for j := range sigma { // the lengths of the columns are the singular values
    for i := 0; i < m; i++ {
        sigma[j] += u[i][j] * u[i][j]
    }
    sigma[j] = math.Sqrt(sigma[j])
    for i := 0; i < m && sigma[j] > 0; i++ {
        u[i][j] /= sigma[j]
    }
}
sortColumns(u, sigma, v)
return u, sigma, v, sweeps
```

对于 Läuchli 矩阵，第一次旋转有$\alpha = \beta = 1$和$\gamma = 1$，因此$\zeta = 0$、$t = 1$和$c = s = 1/\sqrt2$。新的第一列是$(\mathbf{w}_1 - \mathbf{w}_2)/\sqrt2 = (0, \varepsilon, -\varepsilon)/\sqrt2$，长度恰好为$\varepsilon$。减法$1 - 1$是精确的，$\varepsilon$的一位都没有丢失。软件包的测试从两个方面来检验：

```go file=examples/A1/svd/svd_test.go region=lauchli
const eps = 1e-9
a := Matrix{{1, 1}, {eps, 0}, {0, eps}}
// The way through A^T A: its entries are 1 + eps², 1, 1, 1 + eps².
ata := mul(Transpose(a), a)
if ata[0][0] != 1 { // 1 + 1e-18 rounds to 1
    t.Fatalf("A^T A = %v", ata)
}
// The eigenvalues of [[p, 1], [1, p]] are p + 1 and p - 1.
lambda2 := ata[0][0] - ata[0][1]
if lambda2 != 0 {
    t.Fatalf("lambda2 = %g", lambda2)
}
// The way through one-sided Jacobi, on A itself.
_, sigma, _, _ := SVD(a)
if math.Abs(sigma[1]-eps) > 1e-15*eps {
    t.Fatalf("sigma2 = %g, want %g", sigma[1], eps)
}
```

测试通过：路径$A^{\mathsf T}A$得到$\sigma_2 = 0$，单侧雅可比方法得到$\sigma_2 = 10^{-9}$，误差在$10^{15}$以内。其他测试在若干种形状的随机矩阵上验证了$A = U\Sigma V^{\mathsf T}$、$U^{\mathsf T}U = I$和$V^{\mathsf T}V = I$。一次扫掠包含约$7m + 4n$次乘法的$n(n - 1)/2$次旋转。对于随机矩阵，几次扫掠就足够了，因为收敛速度变为二次收敛，如同对称雅可比方法。$128 \times 128$图中的@sec:image-compression需要13次扫掠。

LAPACK 等库使用了另一种方法，源自戈卢布与卡汉 [@golub1965]。它首先用豪斯霍尔德反射将$A$化为双对角矩阵，如@sec:householder所示；然后用一种 QR 算法求出这个双对角矩阵的奇异值。它计算大矩阵更快，也同样从不形成$A^{\mathsf T}A$[@golubvanloan2013, 第 8 章]。单侧雅可比方法较慢，但步骤少，而且能以很高的相对精度求出小的奇异值。

::: check chk:svd-decomposition
1. 求$A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$的奇异值分解，分别写出完整形式和简化形式。
2. 验证$\mathbf{u}_2 = (-3, 1)/\sqrt{10}$和$\mathbf{v}_2 = (-1, 1)/\sqrt2$是否满足@def:singular-vectors中的两个方程，对应$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$和$\sigma_2 = \sqrt5$。
3. 一个矩阵有一个奇异值$10^{-10}$和一个奇异值1。$A^{\mathsf T}A$有哪些特征值？在`float64`中，较小的那个特征值会发生什么？
:::
