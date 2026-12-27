---
title: 矩阵环上的模
---

$M_n(k)$上的每个模都是简单模$k^n$（列向量）（@prop:ssm-matrix-simple，@thm:ssm-ring-modules）的若干个直和。

## 同一个空间的两份

设 $S = M_2(k)$，设 $N$ 是一个左 $S$-模。幂等元 $E_{11}$ 和 $E_{22}$ 的和为 $1$，积为 $0$，因此 $N = E_{11}N \oplus E_{22}N$。令 $V = E_{11}N$。由于 $E_{21}E_{11} = E_{22}E_{21}$，矩阵 $E_{21}$ 将 $V$ 映射到 $E_{22}N$，且 $E_{12}$ 将其映射回，满足 $E_{12}E_{21} = E_{11}$ 和 $E_{21}E_{12} = E_{22}$。所以 $N = V \oplus E_{21}V$，我们将元素 $v + E_{21}v'$，其中 $v, v' \in V$，表示为列向量 $(v, v')$。然后
$$ \begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} v \\ v' \end{bmatrix} = \begin{bmatrix} av + bv' \\ cv + dv' \end{bmatrix} . $$
所以$N$是$V$的两份（@fig:mrt-columns）。

::: figure fig:mrt-columns {fig=a6-mrt-columns width=0.85}
$N$作为$M_2(k)$上的模，可写成$V \oplus E_{21}V$，其中$V = E_{11}N$。矩阵$E_{21}$和$E_{12}$把每一份$V$互换到另一份上。
:::

## 两段文字

设$R$是环，$n \geq 1$，$S = M_n(R)$。记$E_{ij}$为矩阵单位，记$rE_{ij}$为这样的矩阵：在位置$(i, j)$处为$r$，其余位置为$0$。对于左$R$-模$M$，其列$M^n$构成左$S$-模，作用为$(Am)_i = \sum_j a_{ij}m_j$。对于左$S$-模$N$，集合$E_{11}N$是左$R$-模，作用为$r \cdot x = (rE_{11})x$。它是$E_{11}N$中的元素，因为$E_{11}(rE_{11}) = rE_{11}$。

::: theorem thm:mrt-matrix (矩阵环上的模)
设$R$为一个环，$n \geq 1$和$S = M_n(R)$。

1. 对于每一个左 $R$-模 $M$，映射 $m \mapsto (m, 0, \dots, 0)$ 是 $R$-模 $M \to E_{11}M^n$ 的同构。
2. 对于每一个左 $S$-模 $N$，该映射
$$ \varphi_N \colon (E_{11}N)^n \to N, \qquad (x_1, \dots, x_n) \mapsto E_{11}x_1 + E_{21}x_2 + \dots + E_{n1}x_n , $$
是$S$-模的同构。
3. 映射$L \mapsto L^n$和$U \mapsto \{m : (m, 0, \dots, 0) \in U\}$是$M$的子模与$M^n$的子模之间的互逆双射，并且保持包含关系。

同态$f \colon M \to M'$给出映射$f^n$，它对每个分量作用$f$，而$S$-线性映射$g \colon N \to N'$把$E_{11}N$映入$E_{11}N'$。第1部分和第2部分中的同构与这些映射相容。
:::

::: proof
1. $E_{11}(m_1, \dots, m_n) = (m_1, 0, \dots, 0)$，所以$E_{11}M^n$是形如$(m, 0, \dots, 0)$的列的集合，且$(rE_{11})(m, 0, \dots, 0) = (rm, 0, \dots, 0)$。

2. 在$S$中，$A E_{j1} = \sum_i a_{ij}E_{i1}$和$E_{i1}(aE_{11}) = aE_{i1}$。所以
$$ A\varphi_N(x) = \sum_{i,j} a_{ij}E_{i1}x_j = \sum_i E_{i1} \sum_j (a_{ij}E_{11})x_j = \varphi_N(Ax) , $$
其中$Ax$是$S$-模$(E_{11}N)^n$中的乘积。因此$\varphi_N$是$S$-线性的。设$\psi(y) = (E_{11}y, E_{12}y, \dots, E_{1n}y)$，其元素属于$E_{11}N$，因为$E_{11}E_{1j} = E_{1j}$。则$\varphi_N\psi(y) = \sum_j E_{j1}E_{1j}y = \sum_j E_{jj}y = y$。此外$\psi\varphi_N(x)_i = E_{1i}\sum_j E_{j1}x_j = E_{11}x_i = x_i$，因为$x_i \in E_{11}N$。

3. $L^n$ 是一个子模，$\{m : (m, 0, \dots, 0) \in L^n\} = L$ 也是。设 $U$ 是 $M^n$ 的一个子模，且 $L$ 是 $m$ 中满足 $(m, 0, \dots, 0) \in U$ 的元素集合。它是一个子模，因为 $(rE_{11})(m, 0, \dots, 0) = (rm, 0, \dots, 0)$。对于 $u \in U$，列 $E_{1i}u$ 等于 $(u_i, 0, \dots, 0)$，因此 $u_i \in L$。反之，$E_{i1}$ 将 $(m, 0, \dots, 0)$ 移动到具有 $m$ 的列，位置为 $i$。因此 $U = L^n$，且这两个映射互为逆映射。两者都保持包含关系。

映射$f^n$与矩阵可交换，因为$f$是$R$-线性的，而$g$与每个矩阵都可交换，所以它把$E_{11}N$映入$E_{11}N'$和$g\varphi_N = \varphi_{N'}g^n$。
:::

::: lean thm:mrt-matrix
:::

由第3部分可知，$M^n$是单模时$M$恰好是单模，而@thm:mrt-keeps的第4部分表明，投射模的情形也一样。函数`Glue`（属于`examples/A6/morita`）用于对由矩阵给出的模计算$\varphi_N$（@alg:mrt-columns）。

::: example ex:mrt-lattices (子模格的两种情形)
对于 $R = k$ 和 $M = k$，$M_n(k)$ 上的列模 $M^n = k^n$ 有两个子模，$k$ 也是如此；并且它是单模，如 @prop:ssm-matrix-simple 所示。对于 $M = k^2$ 和 $n = 2$，模 $M^2$ 是行位于 $k^2$ 中的 $2 \times 2$ 矩阵的集合，其中 $A$ 通过 $X \mapsto AX$ 作用。因此 $M^2 = M_2(k)$，即环作为其自身的左模。它的子模是 $L^2$，对应 $k^2$ 的子空间 $L$：即行位于 $L$ 中的矩阵。在 $\mathbb{F}_q$ 上有 $q + 1$ 条直线，因此 $M_2(\mathbb{F}_q)$ 有 $q + 3$ 个左理想。这又是 @prop:artw-left-ideals（@fig:mrt-lattices）。
:::

::: figure fig:mrt-lattices {fig=a6-mrt-lattices width=0.95}
$\mathbb{F}_2$ 上对应的子模格。左图：$\mathbb{F}_2^2$ 在 $M_2(\mathbb{F}_2)$ 上的子模和 $\mathbb{F}_2$ 在 $\mathbb{F}_2$ 上的子模，各有两个。右图：$M_2(\mathbb{F}_2)$ 的五个左理想和 $\mathbb{F}_2^2$ 的五个子空间。
:::

::: algorithm alg:mrt-columns (由矩阵给出的模的两种转换) {lean="none: the proof needs modules over a free algebra given by matrices and a long computation, which are not in Lean yet"}
输入：一个素数$p$，$n \geq 1$，以及 $M_n(R)$ 上的一个模 $N = \mathbb{F}_p^D$，其中 $R = \mathbb{F}_p\langle t_1, \dots, t_s \rangle$，该模由 $E_{ij}$ 和 $t_kI$ 的矩阵给出。输出：模 $E_{11}N$ 以及 $\varphi_N$ 的矩阵。

1. 验证：当 $j = k$ 时 $E_{ij}E_{kl}$ 等于 $E_{il}$，否则等于 $0$；$\sum_i E_{ii} = 1$；并且每个 $t_kI$ 都与每个 $E_{ij}$ 可交换
2. 设$B$是一个矩阵，其各列构成$E_{11}$的像的一组基；对每个$k$，解方程$BT_k = t_kB$，求出$t_k$在$E_{11}N$上的作用$T_k$
3. 将块 $E_{j1}B$（$j = 1, \dots, n$）并排放在一起，构成 $\Phi$
4. 验证$\Phi$可逆，并且它把$(E_{11}N)^n$上的作用变为$N$上的作用；返回$T_1, \dots, T_s$和$\Phi$
:::

```go file=examples/A6/morita/morita.go region=glue
// Glue returns the matrix Phi of steps 3 and 4, in the basis B of Corner,
// and checks it.
func Glue(m MatModule) (Mat, error) {
    c, b, err := Corner(m)
    if err != nil {
        return nil, err
    }
    d := c.D // Check gives dim N = n d, as the E_ii are conjugate
    phi := Zero(m.D, m.D)
    for j := range m.N {
        col := Mul(m.P, m.E[j][0], b) // the image of block j
        for r := range m.D {
            copy(phi[r][j*d:j*d+d], col[r])
        }
    }
    if err := IsoCheck(Columns(c, m.N), m, phi); err != nil {
        return nil, err
    }
    return phi, nil
}
```

第2步的方程有解，因为$t_k$与$E_{11}$可交换，从而把$E_{11}$的像映入其自身。

::: check chk:mrt-matrices
1. 哪个$R$-模给出$M_3(R)$上的列模$R^3$？
2. $M_2(\mathbb{F}_3)$有多少个左理想？
3. $R \oplus R$来自$M_2(R)$上的哪个模？
:::
