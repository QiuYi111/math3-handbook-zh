---
title: QR算法
---

兰兰提出的A1的幂法（@alg:power-method）可求得一个特征值，即模最大的那个。J. Francis[@francis1961]与V. Kublanovskaya[@kublanovskaya1962]提出的QR算法可求得所有特征值，它是每个数值库中特征值计算程序的基础。该算法分为两个阶段：一个有限阶段将矩阵化为许多零元素的形式，随后通过迭代使对角线以下的剩余元素趋近于零。

## 上赫森伯格形式

::: definition def:nla-hessenberg (赫森伯格矩阵)
若方阵$H$满足：只要$i > j + 1$，就有$h_{ij} = 0$，则称它是**上赫森伯格矩阵**。若还对每个$j$都有$h_{j + 1, j} \neq 0$，则称它是不可约的。
:::

::: lean def:nla-hessenberg
:::

也就是说，次对角线以下的所有元素都是 0。三角矩阵会更好，但一般情况下，通过有限次有理运算和平方根的过程无法达到它，因为这将通过伴随矩阵给出每个多项式的根。赫森伯格形式是有限过程中能达到的最佳形式。

::: theorem thm:nla-hessenberg (化为上赫森伯格形式) {lean="none: the proof is long: an induction on the columns with one Householder reflection for each column"}
对每个$n \times n$实矩阵$A$，都存在一个正交矩阵$Q$，它是$n - 2$个 Householder 反射的乘积，使得$Q^{\mathsf T} A Q$是上赫森伯格矩阵。
:::

::: proof
我们依次处理第$k = 1, \dots, n - 2$列，并假设第$k$列之前的各列其子对角线以下都已经是零。由@prop:orth-householder-target可知，存在只作用在坐标$k + 1, \dots, n$上的反射$P_k$，它把第$k$列中的元素$k + 1, \dots, n$映射为$e_{k + 1}$的倍数。左乘$P_k$后，第$k$列中的元素$k + 2, \dots, n$变为零，而第$1, \dots, k$行保持不变。右乘$P_k = P_k^{\mathsf T}$只混合列$k + 1, \dots, n$，所以前$1, \dots, k$列中的零保持不变。经过$n - 2$步后，$Q = P_1 P_2 \cdots P_{n - 2}$。
:::

若用反射把第一列对角线以下的元素变为零，这个反射会作用在全部行上，它的右乘结果又会把第一列重新填满。所以约化在次对角线处停止。它约需$\frac{10}{3} n^3$次运算，`Hessenberg`在`examples/A2/qralg`中实现它。

## QR 步骤

::: theorem thm:nla-qr-step (一个QR步骤)
设$H$为$n \times n$上 Hessenberg 矩阵，$s$为实数。设$G_1, \dots, G_{n - 1}$为平面旋转，其中$G_k$作用于坐标$k$和$k + 1$，把$H - sI$化为上三角矩阵$R = G_{n - 1}^{\mathsf T} \cdots G_1^{\mathsf T} (H - sI)$，并设$Q = G_1 \cdots G_{n - 1}$。那么
$$ H' = RQ + sI = Q^{\mathsf T} H Q , $$ {#eq:nla-qr-step}
所以$H'$的特征值为$H$，且$H'$是上Hessenberg矩阵。
:::

::: proof
由$H - sI = QR$得$R = Q^{\mathsf T}(H - sI)$，因此$RQ + sI = Q^{\mathsf T}(H - sI) Q + sI = Q^{\mathsf T} H Q$。相似变换保持特征值不变。至于零元素的位置，$RQ = R G_1 \cdots G_{n - 1}$，而右乘$G_k$只混合列$k$和$k + 1$，对角线以下最多只能填上位置$(k + 1, k)$。从三角矩阵$R$出发，$n - 1$个乘积最多填上一条次对角线。
:::

::: lean thm:nla-qr-step
:::

若$s$不是特征值，则$H - sI$可逆，并且它的 QR 分解在$Q$各列符号的意义下唯一。因此每个 QR 分解都如此。一步约需$6n^2$次乘法，而稠密矩阵需要$n^3$次。在 Go 中，该步骤存储这些旋转，先把它们作用于行，再作用于$R$的列：

```go file=examples/A2/qralg/qralg.go region=step
c := make([]float64, n)
sn := make([]float64, n)
for k := 0; k < n-1; k++ { // rotate rows k, k+1 to zero r[k+1][k]
    x, y := r[k][k], r[k+1][k]
    d := math.Hypot(x, y)
    c[k], sn[k] = 1, 0
    if d > 0 {
        c[k], sn[k] = x/d, y/d
    }
    for j := k; j < n; j++ {
        a, b := r[k][j], r[k+1][j]
        r[k][j] = c[k]*a + sn[k]*b
        r[k+1][j] = -sn[k]*a + c[k]*b
    }
}
for k := 0; k < n-1; k++ { // R Q: rotate columns k, k+1 back
    top := k + 2
    if top > n {
        top = n
    }
    for i := 0; i < top; i++ {
        a, b := r[i][k], r[i][k+1]
        r[i][k] = c[k]*a + sn[k]*b
        r[i][k+1] = -sn[k]*a + c[k]*b
    }
}
for i := 0; i < n; i++ {
    r[i][i] += s
}
```

## 为何这些步骤会收敛

取$s = 0$，写出$H_0 = A$和$H_{k - 1} = Q_k R_k$，$H_k = R_k Q_k$。由归纳法得$A^k = (Q_1 \cdots Q_k)(R_k \cdots R_1)$（@exr:nla-qr-power），这是$A^k$的 QR 分解。因此$Q_1 \cdots Q_k$的第一列就是$A^k e_1$缩放至长度为 1 后的向量，即幂法中的向量。前$j$列张成$A^k$作用在$e_1, \dots, e_j$张成空间上的结果。若各特征值的模互不相同$\lvert \lambda_1 \rvert > \cdots > \lvert \lambda_n \rvert$，这些张成空间收敛于不变子空间，且$H_k$的$(j + 1, j)$元素趋于 0，速度如$\lvert \lambda_{j + 1} / \lambda_j \rvert^k$。@fig:nla-opening用比值$1/2$展示了这一点。

比值接近 1 会使收敛变慢，而移位可以弥补这一点。由$A^{-k} = (R_k \cdots R_1)^{-1} (Q_1 \cdots Q_k)^{\mathsf T}$可知，$Q_1 \cdots Q_k$的最后一列是经过缩放的$(A^{\mathsf T})^{-k} e_n$，因此它做的是逆迭代。带移位$s$时，它做的是带$(A^{\mathsf T} - sI)^{-1}$的逆迭代，$(n, n - 1)$元素每一步缩小$\lvert \lambda_n - s \rvert / \lvert \lambda_{n - 1} - s \rvert$倍，其中$\lambda_n$是最接近$s$的特征值，$\lambda_{n - 1}$是第二接近的特征值。若移位接近$\lambda_n$，这个因子就会很小。瑞利移位$s = h_{nn}$是当前对$\lambda_n$的估计，每一步使正确数字的位数加倍。威尔金森移位，即$H$最后$2 \times 2$块中离$h_{nn}$较近的特征值，效果同样好，而且避免了瑞利移位停滞的情形（@exr:nla-qr-by-hand）。@fig:nla-qr-convergence比较了这三种选择。

::: figure fig:nla-qr-convergence {fig=a2-nla-qr-convergence width=0.95}
矩阵@fig:nla-opening中，$H_k$的$(6, 5)$元素的大小。无移位（圆圈）时，每步缩小$\lambda_6 / \lambda_5 = 1/2$倍。用瑞利移位$s = h_{nn}$和威尔金森移位时，六步内降到$10^{-15}$以下。
:::

当$\lvert h_{n, n - 1} \rvert$小于容差乘以$\lvert h_{n - 1, n - 1} \rvert + \lvert h_{nn} \rvert$时，我们把它设为 0。于是$h_{nn}$是与$H$相差不超过容差的某个矩阵的特征值，我们接着处理前$n - 1$行和列。这就是缩减。

::: algorithm alg:nla-qr (带移位的 QR 算法)
1. 用@thm:nla-hessenberg把$A$化为上赫森伯格形式$H$
2. 当$H$大于$1 \times 1$时
3. | 若$\lvert h_{n, n - 1} \rvert$低于容差，则记录$h_{nn}$，并删除最后一行和最后一列
4. | 否则，取 Wilkinson 位移$s$，并通过@thm:nla-qr-step把$H$替换为$RQ + sI$
5. 记录最后一个元素
:::

实际上每个特征值平均约需两步，因此整个算法约需$10 n^3$次运算，其中大部分用在约化上。每一步都是正交变换，所以由@prop:nla-householder-stable的论证，算出的特征值是某个矩阵$A + E$的精确特征值，且$\lVert E \rVert_2$只是$u \lVert A \rVert_2$的一个不大的倍数。实矩阵可能有复特征值，而实移位无法收敛到它们。Francis 的双移位法在实数运算中处理它们（@exr:nla-francis）。对对称矩阵，赫森伯格形式是三对角线矩阵，一步只需$O(n)$次运算（@exr:nla-tridiagonal）。

::: check chk:nla-qr-algorithm
1. 一个$5 \times 5$上赫森伯格矩阵中哪些位置的元素必须为 0？
2. 为什么 QR 步骤能保持特征值不变？
3. 在没有位移的情况下，特征值为$10$、$9.9$和$1$时，哪个次对角线元素缓慢趋近于0？
:::
