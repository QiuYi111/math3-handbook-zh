---
title: Fitting 引理
---

## 自同态的分解

设$f$是模$M$的一个自同态。它的幂次给出两条链：
$$ \ker f \subseteq \ker f^2 \subseteq \ker f^3 \subseteq \cdots , \qquad f(M) \supseteq f^2(M) \supseteq f^3(M) \supseteq \cdots . $$
如果$M$的长度有限，两条链都会停止。Fitting 证明了此时$M$可分解成两部分：一部分上$f$幂零，另一部分上$f$可逆 [@fitting1933]。

::: theorem thm:flen-fitting (Fitting 引理)
设$M$的长度有限，且$f$是$M$的自同态。存在$n \geq 0$，使得
$$ M = \ker f^n \oplus f^n(M) . $$ {#eq:flen-fitting}
两个直和项都被$f$映射到自身。在$\ker f^n$上，$f$幂零；在$f^n(M)$上，$f$是自同构。
:::

::: proof
由@thm:flen-finite-length可知，$M$既是诺特的又是阿廷的。因此存在$n$，使得$\ker f^m = \ker f^n$，且对所有$m \geq n$都有$f^m(M) = f^n(M)$。设$x \in \ker f^n \cap f^n(M)$，即$x = f^n(y)$。则$f^{2n}(y) = f^n(x) = 0$，所以$y \in \ker f^{2n} = \ker f^n$，且$x = f^n(y) = 0$。再设$m \in M$。由于$f^n(m) \in f^n(M) = f^{2n}(M)$，存在$y$，使得$f^n(m) = f^{2n}(y)$。于是
$$ m = \bigl(m - f^n(y)\bigr) + f^n(y) , $$
第一项在$\ker f^n$中，第二项在$f^n(M)$中。所以这是直和，且等于$M$。

若$f^n(x) = 0$，则$f^n(f(x)) = 0$，且$f(f^n(M)) = f^{n+1}(M) \subseteq f^n(M)$。所以$f$把两个直和项都映到自身，且$f^n$在$\ker f^n$上是$0$。在$f^n(M)$上，$f$是满射，因为$f(f^n(M)) = f^{n+1}(M) = f^n(M)$；它也是单射，因为$\ker f \cap f^n(M) \subseteq \ker f^n \cap f^n(M) = 0$。
:::

::: lean thm:flen-fitting
:::

::: example ex:flen-fitting-matrix (一个$3 \times 3$矩阵)
设$A = \begin{bmatrix} 2 & 1 & 1 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}$作用在$\mathbb{Q}^3$上。则$A^2 = \begin{bmatrix} 4 & 2 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$和$A^3 = 2A^2$。$A, A^2, A^3$的秩为$2, 1, 1$，因此链在$n = 2$处停止，且
$$ \ker A^2 = \{(a, b, c) : 4a + 2b + 3c = 0\} , \qquad A^2(\mathbb{Q}^3) = \mathbb{Q}e_1 . $$
在平面 $\ker A^2$ 上，以基 $u = (0, 3, -2)$ 和 $Au = (1, -2, 0)$，$A$ 映射 $u \mapsto Au \mapsto 0$。在直线 $\mathbb{Q}e_1$ 上，$A$ 是乘以 $2$ 的运算。在基 $u, Au, e_1$ 下，矩阵是块矩阵，包含 $\begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ 和 $\begin{bmatrix} 2 \end{bmatrix}$。
:::

@fig:flen-fitting展示了两条链。在域上，链可由秩读出：$\dim f^k(V)$是$A^k$的秩$r_k$，而$\dim \ker f^k = d - r_k$。

::: figure fig:flen-fitting {fig=a6-flen-fitting width=0.9}
@ex:flen-fitting-matrix中矩阵$A$的两条链。左图：核$\ker A^k$的维数$1, 2, 2, \dots$上升，到$k = 2$后停止。右图：像$A^k(\mathbb{Q}^3)$的维数$2, 1, 1, \dots$下降，到$k = 2$后停止。从$k = 2$起，核与像只交出$0$，并且一起张成$\mathbb{Q}^3$。
:::

::: algorithm alg:flen-fitting (用秩求 Fitting 分解) {lean="none: this library has not stated the loop on the ranks yet"}
输入：$\mathbb{Q}$上的$d \times d$矩阵$A$。输出：@eq:flen-fitting的$n$，以及$\ker A^n$和$A^n(\mathbb{Q}^d)$的基。

1. $P \gets I$, $r_0 \gets d$, $k \gets 0$
2. 重复：$P \gets PA$，$k \gets k + 1$，$r_k \gets \operatorname{rank} P$，直到$r_k = r_{k-1}$
3. $n \gets k - 1$，然后$P \gets A^n$
4. 返回 $n$，$P$的零空间的一个基，以及$P$的列空间的一个基
:::

若$A^{k+1}(V) = A^k(V)$，则$A^{k+2}(V) = A(A^{k+1}(V)) = A^{k+1}(V)$，因此像只要有两个秩相等就停止，核也随之停止。在此之前，$r_k$每一步都在下降，所以$n \leq d$。函数`Fitting`位于`examples/A6/length`中，按算法执行，使用精确的有理数：

```go file=examples/A6/length/length.go region=fitting
p := identity(d)
rank := d
for {
    next := mul(p, a)
    r := Rank(next)
    if r == rank {
        break // the images stop, and p is A^n
    }
    n++
    p, rank = next, r
}
```

## 不可分解模

::: definition def:flen-indecomposable (不可分解模)
模$M$是**不可分解**的，如果$M \neq 0$，且$M = N \oplus K$蕴含$N = 0$或$K = 0$。
:::

::: lean def:flen-indecomposable
:::

由@thm:lmod-summands-idempotents可知，$M \neq 0$不可分解当且仅当$0$和$1$是$\operatorname{End}_R(M)$中唯一的幂等元。简单模是不可分解的。$\mathbb{Z}$也是不可分解的，因为两个非零子群$a\mathbb{Z}$和$b\mathbb{Z}$的交集包含$ab \neq 0$。群$\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$不是不可分解的，且乘以$3$是$\operatorname{End}(\mathbb{Z}/6)$的一个幂等元，因为$9 = 3$在$\mathbb{Z}/6$中。

::: corollary cor:flen-nilpotent-or-unit (幂零或可逆)
设$M$长度有限且不可分解。则$M$的每个自同态要么幂零，要么是自同构。
:::

::: proof
在@eq:flen-fitting中，有一个直和项是$0$。若$f^n(M) = 0$，则$f$幂零。若$\ker f^n = 0$，则$M = f^n(M)$，且$f$是自同构。
:::

::: lean cor:flen-nilpotent-or-unit
:::

有限长度是必需的。在不可分解模$\mathbb{Z}$上，乘以$2$既不是幂零的，也不是满射的。两条链永不停止：对所有$k$都有$\ker 2^k = 0$，且像$2^k\mathbb{Z}$一直下降。

::: check chk:flen-fitting
1. 求$\mathbb{Z}/12$对于乘以$2$的 Fitting 分解。
2. 设$A = \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix}$是$\mathbb{Q}$上的矩阵。求$n$、$\ker A^n$和$A^n(\mathbb{Q}^2)$。
3. 证明$\mathbb{Q}$作为$\mathbb{Z}$-模是不可分解的。
:::
