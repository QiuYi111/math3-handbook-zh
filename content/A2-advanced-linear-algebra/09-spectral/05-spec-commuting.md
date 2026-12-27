---
title: 可交换族
---

第4章表明，两个可对角化算子有共同的特征向量基，当且仅当它们可交换（@thm:inv-simultaneous-diagonal）。对正规算子来说，这组公共基可以取为正交归一基。这样，只需借助厄米矩阵的工具，就能对正规矩阵进行对角化。

## 一族算子的同一个正交归一基

::: theorem thm:spec-commuting (可交换的正规算子) {lean="none: Mathlib has a common basis of eigenvectors for commuting symmetric operators, but not for commuting normal operators on a complex space"}
设$\mathcal{F}$是有限维复内积空间$V$上的一族正规算子，对任意$S$、$T$∈$\mathcal{F}$，都有$ST = TS$。那么$V$有一组正交归一基，其中每个向量都是$\mathcal{F}$中每个算子的特征向量。反之，具有共同的正交归一特征向量基的算子都是正规的，并且两两可交换。
:::

::: proof
逆命题成立，因为对角矩阵两两可交换，再由@thm:spec-complex即得。对于主要命题，我们对$\dim V$作归纳。若$\mathcal{F}$中每个算子都是$I$的倍数，则任意正交归一基都可以。否则，取$\mathcal{F}$中的一个$S$，它不是$I$的倍数。它的特征子空间$E_1, \dots, E_m$两两正交，直和为$V$，且每个维数都小于$\dim V$。

设$T$属于$\mathcal{F}$。因为$ST = TS$，每个$E_k$在$T$下不变（@prop:inv-commuting-eigenspaces）。伴随算子满足$T^*S^* = S^*T^*$，由@eq:spec-decomposition可知，$S^*$的特征子空间恰好就是$E_k$。因此每个$E_k$也在$T^*$下不变。于是$T$在$E_k$上的限制的伴随是$T^*|_{E_k}$，所以它是正规的。$\mathcal{F}$中各算子在$E_k$上的限制两两可交换。由归纳假设，$E_k$有一组由公共特征向量构成的正交归一基。把各$k = 1, \dots, m$的这些基合并起来。
:::

@fig:spec-commuting展示了两个二阶对称矩阵的定理。

::: figure fig:spec-commuting {fig=a2-spec-commuting width=0.95}
单位圆（灰色）及其在对称矩阵作用下的像。左图：$S = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$（彩色）与$T = \frac14\begin{pmatrix} 5 & -3 \\ -3 & 5 \end{pmatrix}$可交换，且两个椭圆的主轴都在两条对角线上。右图：$R = \operatorname{diag}(2.5, 0.8)$与$S$不可交换，其主轴为坐标轴。
:::

两个可交换的正规算子的和与积都是正规的：在它们共同的基下，两者都是对角矩阵。这就弥补了@pit:spec-normal-sum。

## 通过厄米部分对角化

设$T = A + iB$是正规算子的笛卡尔分解。由@sec:spec-normal可知，$A$与$B$可交换。@thm:spec-commuting给出一组正交归一基$u_1, \dots, u_n$，满足$Au_k = a_ku_k$和$Bu_k = b_ku_k$，于是有$Tu_k = (a_k + ib_k)u_k$。因此只需同时对角化两个厄米矩阵$A$和$B$即可。

有一种简便的方法。固定实数$c$，令$H = A + cB$，它是一个厄米矩阵。每个$u_k$都是$H$的特征向量，特征值为$a_k + cb_k$。$T$的两个不同特征值$a_k + ib_k \neq a_l + ib_l$对应$H$的同一个特征值，仅当$c = (a_k - a_l)/(b_l - b_k)$时成立。选取一个避开这些值的$c$。那么$H$的每个特征子空间都是$T$的特征子空间，并且$H$的任意一组正交归一特征向量都对$T$对角化。

::: algorithm alg:spec-normal-diag (正规矩阵的酉对角化)
1. 输入：一个$n \times n$正规矩阵$T$和一个实数$c$
2. $A \leftarrow (T + T^*)/2$ 和 $B \leftarrow (T - T^*)/(2i)$
3. $H \leftarrow A + cB$
4. 用雅可比方法为厄米矩阵求一个酉矩阵$U$，使$U^*HU$为对角矩阵
5. 对于$k = 1, \dots, n$：
6. | $\lambda_k \leftarrow \langle u_k, Tu_k \rangle$，其中$u_k$是$U$的第$k$列
7. 返回 $U$ 和 $\lambda_1, \dots, \lambda_n$
:::

第4步使用A1中的雅可比方法（@alg:jacobi-eigen），对复元素只做一处改动。每次平面旋转之前，在一个坐标上乘以因子$e^{-i\varphi}$，使元素$h_{pq} = re^{i\varphi}$变为实数。Go 包`normal`取无理数$c = 0.618\dots$，以避免其测试矩阵中出现不合适的值。

```go file=examples/A2/normal/normal.go region=diagonalize
ts := cmat.ConjTranspose(t)
h := cmat.Zero(n, n) // h = A + cB
for j := 0; j < n; j++ {
    for k := 0; k < n; k++ {
        a := (t[j][k] + ts[j][k]) / 2  // the entry of A
        b := (t[j][k] - ts[j][k]) / 2i // the entry of B
        h[j][k] = a + Mix*b
    }
}
_, u, err := EigHermitian(h, tol)
if err != nil {
    return nil, nil, err
}
tu, _ := cmat.Mul(t, u)
lambda := make([]complex128, n)
for k := range lambda {
    col := make([]complex128, n)
    for i := range col {
        col[i] = u[i][k]
    }
    tcol := make([]complex128, n)
    for i := range tcol {
        tcol[i] = tu[i][k]
    }
    lambda[k] = cmat.Inner(col, tcol) // <u_k, T u_k>
}
```

这些测试对@ex:spec-complex-2进行对角化，也测试具有重复特征值的随机正规矩阵，以及来自@sec:cip-fourier的8阶傅里叶矩阵$U$。最后一个矩阵只有特征值$1$、$-1$、$i$和$-i$，重数分别为3、2、2和1。

## 循环矩阵

一个 [循环矩阵]{.idx} 的每一行都等于上一行向右平移一位，末尾绕回到开头：
$$ C = \begin{pmatrix} c_0 & c_1 & c_2 & c_3 \\ c_3 & c_0 & c_1 & c_2 \\ c_2 & c_3 & c_0 & c_1 \\ c_1 & c_2 & c_3 & c_0 \end{pmatrix} = c_0I + c_1S + c_2S^2 + c_3S^3 , $$
其中$S$是满足$c_1 = 1$且其余$c_j = 0$的循环矩阵。移位算子$S$是酉矩阵，因此是正规的，并且每个循环矩阵都是$S$的多项式。所以所有$N$阶循环矩阵都是正规矩阵，而且两两可交换。由@thm:spec-commuting可知，它们共用一组正交归一特征向量基。这个基就是@sec:cip-fourier的傅里叶基，如@exr:spec-circulant所示。离散傅里叶变换能同时对角化所有循环矩阵，这也是快速傅里叶变换能快速计算多项式乘积的原因。

::: check chk:spec-commuting
$\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$和$\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$可交换吗？如果可交换，求一组共同特征向量的标准正交基。
:::
