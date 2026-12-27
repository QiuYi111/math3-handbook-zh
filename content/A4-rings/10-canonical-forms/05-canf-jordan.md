---
title: 约当标准形
---

当特征多项式分裂时，每个初等因子都是$(x - \lambda)^e$的形式，每个直和项$F[x]/((x - \lambda)^e)$都有一组基，使得$x$在这些基上的作用是一个 Jordan 块。由结构定理，这给出了 A2 第6章的 Jordan 形。

::: theorem thm:canf-jordan (由初等因式得到的若尔当标准形)
设$A$是域$F$上的$n \times n$矩阵，且$\chi_A$在$F$上分裂。则$A$的每个初等因子都是对应特征值$\lambda$和$e \geq 1$的$(x - \lambda)^e$，且$A$相似于 Jordan 块$J_e(\lambda)$的直和，每个初等因子$(x - \lambda)^e$对应一个 Jordan 块。两个这样的直和相似，当且仅当它们的块相同，仅顺序可以不同。
:::

::: proof
不变因子相乘等于$\chi_A$，至多相差一个单位（@sec:canf-presentation），因此它们的不可约因子是$\chi_A$的因子。由于$\chi_A$分裂，这些就是满足$\chi_A(\lambda) = 0$的$x - \lambda$。所以初等因子是$(x - \lambda)^e$形式的幂。

由@thm:snf-elementary可知，$V_A$是模$F[x]/((x - \lambda)^e)$的直和，这些模对应它的初等因子。在一个直和项中，对$j = 1, \dots, e$取$b_j = (x - \lambda)^{e - j}$。这些类在$F$上构成一组基，因为多项式$(x - \lambda)^{e-j}$的次数为$0, \dots, e - 1$，如@lem:canf-companion-basis所示。现在
$$ x b_j = \lambda b_j + (x - \lambda)^{e - j + 1} = \lambda b_j + b_{j-1}, $$
其中$b_0 = (x - \lambda)^e = 0$在商中。所以$x$的矩阵的第$j$列，对角线上有$\lambda$，紧上方有$1$。这就是$J_e(\lambda)$。所有直和项的这些基合起来，给出$V_A$的一组基，在这组基下，$x$，即$A$，具有定理中的分块对角矩阵。

对于最后一个结论，单个块$J_e(\lambda)$的初等因子是$(x - \lambda)^e$，这由上面的基反推可知。因此直和的各个块给出它的初等因子，而@thm:snf-uniqueness与@thm:canf-similarity完成了证明。
:::

在代数闭域（如$\mathbb{C}$）上，每个$\chi_A$都分裂，所以每个矩阵都有 Jordan 形。该定理的存在性（@thm:jor-existence）和唯一性（@thm:jor-uniqueness）都是它的推论。A2 在每个广义特征空间中构造了向量链。这里的链就是基$b_1, \dots, b_e$，结构定理找出了它们。

第九章的唯一性证明也计算块的个数。对于$p = x - \lambda$，该证明中的数$c_k(p) = \dim p^{k-1}T / p^k T$是两个秩之差。

::: proposition prop:canf-block-count (由秩得到块)
设$A$是域$F$上的$n \times n$矩阵，设$\lambda \in F$，并设$r_k = \operatorname{rank}\, (A - \lambda I)^k$，其中$r_0 = n$。那么$A$中满足$e \geq k$的初等因子$(x - \lambda)^e$的个数是$r_{k-1} - r_k$。满足$e = k$的个数是$r_{k-1} - 2r_k + r_{k+1}$。如果$\chi_A$分裂，这些数就是若尔当标准形中满足$e \geq k$和满足$e = k$的分块$J_e(\lambda)$的个数。
:::

::: proof
设$p = x - \lambda$。在$V_A$中，子模$p^k V_A$是$(A - \lambda I)^k$的像，它在$F$上的维数为$r_k$。所以
$$ \dim_F\, p^{k-1}V_A / p^k V_A = r_{k-1} - r_k . $$
这里由$f \mapsto f(\lambda)$可得$F[x]/(p) \cong F$，所以这就是@thm:snf-uniqueness的证明中的数$c_k(p)$。该证明表明，$c_k(p)$是满足$e \geq k$的初等因子$p^e$的个数。满足$e = k$的个数是$c_k(p) - c_{k+1}(p)$。最后一个结论是@thm:canf-jordan。
:::

该命题在每个域上都成立，而且不需要若尔当标准形。A2 通过把$A - \lambda I$限制到广义特征空间，证明了同样的计数（@thm:jor-uniqueness）。秩随$k$的增大而下降，到$m_A$中$x - \lambda$的指数时不再下降。

::: example ex:canf-ranks (由秩读出块)
设
$$ A = \begin{pmatrix} 0 & 1 & -1 & 0 \\ -2 & 3 & -1 & 0 \\ 2 & -1 & 3 & 0 \\ 1 & 1 & -1 & -1 \end{pmatrix} . $$
它的不变因子是 $x - 2$ 和 $(x - 2)^2(x + 1)$，所以 $\chi_A = (x - 2)^3(x + 1)$。对于 $\lambda = 2$，
$$ A - 2I = \begin{pmatrix} -2 & 1 & -1 & 0 \\ -2 & 1 & -1 & 0 \\ 2 & -1 & 1 & 0 \\ 1 & 1 & -1 & -3 \end{pmatrix}, \qquad (A - 2I)^2 = \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ -9 & 0 & 0 & 9 \end{pmatrix} , $$
简单计算可得$(A - 2I)^3 = -3(A - 2I)^2$。所以秩为$r_0, r_1, r_2, r_3 = 4, 2, 1, 1$。下降量$2, 1, 0$告诉我们：有两个大小至少为$1$的块，一个大小至少为$2$的块，没有大小至少为$3$的块。所以$2$对应的块是$J_2(2)$和$J_1(2)$。对于$\lambda = -1$，秩为$4, 3, 3$，所以有一个块$J_1(-1)$。Jordan 形为$J_2(2) \oplus J_1(2) \oplus J_1(-1)$，其初等因子为$(x - 2)^2$、$x - 2$和$x + 1$。@fig:canf-ranks展示了$\lambda = 2$的秩。
:::

::: figure fig:canf-ranks {fig=a4-canf-ranks width=0.8}
@ex:canf-ranks的矩阵的秩$r_k$和$(A - 2I)^k$，其中$k = 0, 1, 2, 3$。相邻值之差$2$、$1$和$0$，分别是特征值$2$的大于等于$1$、$2$、$3$的 Jordan 块的个数。
:::

对于幂零矩阵，所有初等因子都是$x$的幂。一组和为$n$的块大小$e_1 \geq e_2 \geq \dots$是$n$的一个划分，我们把它画成图，每个块画一行，共$e_i$个方框。图的第$k$列有$r_{k-1} - r_k$个方框。所以行是块，列是秩的下降量，如@fig:canf-jordan-blocks所示。幂零$n \times n$矩阵的相似类对应$n$的划分（@cor:jor-nilpotent-classes）。这个图就是 A2 的点图，只是转了个方向。

::: figure fig:canf-jordan-blocks {fig=a4-canf-jordan-blocks width=0.9}
左：幂零的$6 \times 6$矩阵$N = J_3(0) \oplus J_1(0) \oplus J_1(0) \oplus J_1(0)$，其中的分块以阴影标出。右：分块大小$3, 1, 1, 1$的图示，每个分块占一行。$N^0, N^1, N^2, N^3$的秩为$6, 2, 1, 0$，其降幅$4, 1, 1$就是各列的长度。
:::

秩的方法需要知道$F$中的特征值。在$\mathbb{Q}$上，我们用有理根定理求$m_A = d_s$的有理根。对每个根$\lambda$，计算$(A - \lambda I)^k$的秩，直到秩不再下降，再读出各个块。

::: algorithm alg:canf-jordan (有理数域上的若尔当标准形)
输入：域 $\mathbb{Q}$ 上的一个 $n \times n$ 矩阵 $A$。输出：$A$ 在有理特征值处的若尔当块，以及这些块是否填满 $\mathbb{Q}^n$。

1. 用@alg:canf-rational求$A$的不变因子，并求最后一个$d_s = m_A$的有理根
2. 对每一个根 $\lambda$
3. | $r_0 \gets n$, $k \gets 1$
4. | $r_k \gets \operatorname{rank}\, (A - \lambda I)^k$；如果 $r_k < r_{k-1}$，增加 $k$ 并重复第4步
5. | 对每个$k$，添加$(r_{k-1} - r_k) - (r_k - r_{k+1})$个$J_k(\lambda)$块
6. 返回这些块，并给出它们的大小之和是否等于$n$
:::

大小之和等于$n$，当且仅当$\chi_A$在$\mathbb{Q}$上分裂。该包的测试构造特征值较小的随机 Jordan 块直和，用随机的相似变换把它们隐藏起来，再检查算法能否重新找出这些块。测试还把算法的结果与从不变因子读出的初等因子作比较。

```go file=examples/A4/canonical/jordan.go region=jordan
// Jordan returns the Jordan blocks of a, for each rational root lambda of
// the minimal polynomial in increasing order and with the larger blocks
// first. The number of blocks of size at least k is r_{k-1} - r_k, where r_k
// is the rank of (a - lambda I)^k. The second result is false when the
// sizes add up to less than n, that is when the characteristic polynomial
// of a does not split over Q; then the blocks cover only the part of Q^n
// that belongs to the rational eigenvalues.
func Jordan(a Matrix) ([]Block, bool) {
    n := len(a)
    ds := InvariantFactors(a)
    var blocks []Block
    total := 0
    for _, lam := range RationalRoots(ds[len(ds)-1]) {
        b := Zero(n) // b = a - lambda I
        for i := range n {
            for j := range n {
                b[i][j].Set(a[i][j])
            }
            b[i][i].Sub(b[i][i], lam)
        }
        ranks := []int{n}
        power := b
        for {
            r := Rank(power)
            if r == ranks[len(ranks)-1] {
                break
            }
            ranks = append(ranks, r)
            power = Mul(power, b)
        }
        // atLeast[k] = r_{k-1} - r_k blocks have size at least k.
        atLeast := make([]int, len(ranks)+1)
        for k := 1; k < len(ranks); k++ {
            atLeast[k] = ranks[k-1] - ranks[k]
        }
        for k := len(ranks) - 1; k >= 1; k-- {
            for range atLeast[k] - atLeast[k+1] {
                blocks = append(blocks, Block{Lambda: lam, Size: k})
                total += k
            }
        }
    }
    return blocks, total == n
}
```

当$\chi_A$不分裂时，$A$在$F$上没有 Jordan 形，但在一个使$\chi_A$分裂的更大域上有 Jordan 形。在更大域上的这些块，就是$A$在该域上的 Jordan 形，且由@prop:canf-field-extension可知，有理标准形保持不变。

::: example ex:canf-field-change (有复 Jordan 形的实矩阵)
@ex:canf-field-extension的矩阵$A = \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$的特征多项式是$\chi_A = x^2 - 2x + 2$，没有实根。它没有实特征向量：它把$\mathbb{R}^2$中的每个向量旋转$45$度，再拉伸$\sqrt{2}$倍。在$\mathbb{C}$上，初等因子是$x - (1 + i)$和$x - (1 - i)$，所以 Jordan 形是$\operatorname{diag}(1 + i, 1 - i)$，特征向量为$(1, -i)$和$(1, i)$。@fig:canf-field-change展示了这两种视角。A2 的实 Jordan 形（@thm:jor-real）用$C(x^2 - 2x + 2)$或一个旋转块代替两个复块，从而保持矩阵为实矩阵。
:::

::: figure fig:canf-field-change {fig=a4-canf-field-change width=0.9}
@ex:canf-field-change的实矩阵$A$。左图：$A$作用于$\mathbb{R}^2$，把每个向量旋转$45$度并拉伸$\sqrt{2}$倍，所以没有过$0$的直线被映到自身。右图：复平面上的特征值$1 + i$和$1 - i$，它们给出$\mathbb{C}$上的 Jordan 形$\operatorname{diag}(1 + i, 1 - i)$。
:::

::: check chk:canf-jordan
1. 一个在$\mathbb{C}$上的矩阵有初等因式$(x - 3)^2$、$x - 3$和$(x + 1)^3$。写出它的若尔当标准形及其不变因子。
2. 对于一个幂零矩阵$5 \times 5$，$N^k$的秩为$5, 2, 0$。求块的大小。
3. 解释为什么$r_{k-1} - r_k$随$k$增大而不会增大。
:::
