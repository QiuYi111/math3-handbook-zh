---
title: 自同态环
---

从一个模到自身的同态可以相加且可复合，因此它们构成一个环。这个环是本章最有力的工具。它将环转化为矩阵环，找出模的直和因子，并衡量模所具有的对称性。

## 自同态环

::: definition def:lmod-endomorphism-ring (自同态环)
设 $M$ 是一个左 $R$-模。**自同态环** $\operatorname{End}_R(M)$ 是集合 $\operatorname{Hom}_R(M, M)$，配备加法 $(\varphi + \psi)(m) = \varphi(m) + \psi(m)$ 和乘法 $\varphi\psi = \varphi \circ \psi$。
:::

::: lean def:lmod-endomorphism-ring
:::

两个同态的复合仍是同态；复合满足结合律，并对加法分配，所以$\operatorname{End}_R(M)$是以$\mathrm{id}_M$为单位元的环。模$M$通过$\varphi \cdot m = \varphi(m)$成为$\operatorname{End}_R(M)$上的左模，条件$\varphi(rm) = r\varphi(m)$说明这两个作用可交换。

对$R = k$、$M = k^n$，环$\operatorname{End}_k(k^n)$是$M_n(k)$。对$R = k[x]$、$M$，模$A$的自同态是满足$XA = AX$的矩阵$X$，所以$\operatorname{End}_{k[x]}(M)$是$A$的交换子。在@sec:lmod-concrete中，我们对小的$A$计算了它的维数；@alg:lmod-commutant能求出任意一族矩阵的交换子的一组基。

::: algorithm alg:lmod-commutant (若干矩阵的交换子) {lean="none: this library has the linear system, but not the row reduction and the basis"}
输入：域$k$上的$n \times n$矩阵$A_1, \dots, A_s$。输出：$\{X : XA_i = A_iX \text{ for all } i\}$的一组基。

1. 写出$X$，含$n^2$个未知元素。每个方程$XA_i - A_iX = 0$给出关于这些未知量的$n^2$个线性方程。
2. 将所有$sn^2$方程组合成一个矩阵，并化为简化行阶梯形。
3. 对每个自由未知量，返回零空间的一组基向量，并写成一个$n \times n$矩阵。
:::

```go file=examples/A6/modules/modules.go region=commutant
var eqs [][]E
for _, a := range mats {
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            // (XA - AX)_{ij} = sum_k X_{ik} A_{kj} - A_{ik} X_{kj}
            row := make([]E, n*n)
            for t := range row {
                row[t] = f.Zero()
            }
            for k := 0; k < n; k++ {
                row[i*n+k] = f.Add(row[i*n+k], a[k][j])
                row[k*n+j] = f.Add(row[k*n+j], f.Neg(a[i][k]))
            }
            eqs = append(eqs, row)
        }
    }
}
vecs := NullSpace(f, eqs, n*n)
```

代价是对$sn^2$行、$n^2$列做一次高斯消元。该软件包的测试检查了@sec:lmod-concrete中得到的维数。这些维数分别是：$4$（阶为$2$的单位矩阵），$2$（阶为$2$的幂零矩阵，满足$N \neq 0$），$5$（对$\operatorname{diag}(1, 1, 2)$），以及$1$（对$E_{12}$、$E_{21}$）。

## 环自身的自同态

$\operatorname{End}_R(R)$是什么？它是左模${}_R R$的自同态环。$\varphi$由$a = \varphi(1)$决定，因为$\varphi(r) = \varphi(r \cdot 1) = r\varphi(1) = ra$。所以每个自同态都是右乘$\rho_a : r \mapsto ra$，且每个$\rho_a$都是同态，因为$\rho_a(sr) = sra = s\rho_a(r)$。现在复合：$\rho_a\rho_b(r) = rba = \rho_{ba}(r)$。顺序反过来了。@fig:lmod-endomorphism画出了$R = \mathbb{Z}/6$的情形。

::: theorem thm:lmod-end-of-r (环的自同态)
映射$R^{\mathrm{op}} \to \operatorname{End}_R({}_R R)$，$a \mapsto \rho_a$且$\rho_a(r) = ra$，是环同构。
:::

::: proof
上面的段落说明这个映射是满射；它也是单射，因为$\rho_a(1) = a$。它保持加法，且$\rho_{a * b} = \rho_{ba} = \rho_a\rho_b$，所以是从$R^{\mathrm{op}}$出发的环同态。
:::

::: lean thm:lmod-end-of-r
:::

::: figure fig:lmod-endomorphism {fig=a6-lmod-endomorphism width=0.9}
${}_R R$在$R = \mathbb{Z}/6$下的自同态，画在6个点的钟面上。左图：$r = 5$的左作用，它交换$1$与$5$，也交换$2$与$4$。右图：自同态由$1$的像$a$决定，它是右乘$a$；箭头表示$\rho_2$。先做$\rho_a$再做$\rho_b$，是右乘从右往左读的乘积$ab$，即相反环中的乘积$b * a$。
:::

对于交换环，$R^{\mathrm{op}} = R$，该定理说$\operatorname{End}_R(R) = R$；A4 以@prop:modh-hom-from-r的形式用过它。将同样的论证用于自由模，就得到矩阵。

::: theorem thm:lmod-end-free (自由模的自同态)
对于$n \geq 1$，$\operatorname{End}_R(R^n) \cong M_n(R^{\mathrm{op}})$。
:::

::: proof
设$e_1, \dots, e_n$为标准基，把$R^n$中的元素写成行$(r_1, \dots, r_n) = \sum r_i e_i$。线性变换$\varphi$由行$\varphi(e_i) = \sum_j a_{ij} e_j$决定，因为$\varphi(\sum r_i e_i) = \sum_i r_i\varphi(e_i)$。所以$\varphi$是$r \mapsto rA$，即行$r$右乘矩阵$A = (a_{ij})$；每个$A \in M_n(R)$都这样给出一个线性变换。若$\varphi$是$r \mapsto rA$，$\psi$是$r \mapsto rB$，则$\varphi\psi$是$r \mapsto rBA$。所以$\operatorname{End}_R(R^n)$是$M_n(R)$，乘法顺序相反，即$M_n(R)^{\mathrm{op}}$。最后，转置给出同构$M_n(R)^{\mathrm{op}} \to M_n(R^{\mathrm{op}})$：$(BA)^{\mathsf{T}}$的$(i, j)$项是$\sum_k b_{jk}a_{ki} = \sum_k a_{ki} * b_{jk}$，它等于$A^{\mathsf{T}}$与$B^{\mathsf{T}}$在$M_n(R^{\mathrm{op}})$中乘积的$(i, j)$项。
:::

::: lean thm:lmod-end-free
:::

当$n = 1$时，这给出@thm:lmod-end-of-r。当$R = k$是域时，就是熟悉的$\operatorname{End}_k(k^n) \cong M_n(k)$。

## 幂等元与直和项

设环中的元素$e$满足$e^2 = e$（A4，@def:rng-idempotent），就称它是幂等元。在$\operatorname{End}_R(M)$中，幂等元就是投影，它们给出直和项（@fig:lmod-idempotent-summand）。

::: theorem thm:lmod-summands-idempotents (直和项与幂等元)
设$M$是左$R$-模。

1. 如果$e \in \operatorname{End}_R(M)$是幂等的，则$M = eM \oplus (1 - e)M$，且$(1 - e)M = \ker e$。
2. 若$M = N \oplus K$，则沿$K$到$N$的投影$e$是$\operatorname{End}_R(M)$中的一个幂等元，且满足$eM = N$和$\ker e = K$。
3. 这两个构造互逆。因此，分解$M = N \oplus K$与$\operatorname{End}_R(M)$的幂等元一一对应。
:::

::: proof
1. 集合$eM$和$(1 - e)M$分别是同态$e$和$1 - e$的像，所以它们是子模。每个$m$都满足$em + (1 - e)m$，所以$M = eM + (1 - e)M$。若$m = ex = (1 - e)y$，则$m = ex = e^2 x = e(1 - e)y = (e - e^2)y = 0$。因此和是直和。最后，$e(1 - e) = 0$给出$(1 - e)M \subseteq \ker e$，$m \in \ker e$给出$m = (1 - e)m$。
2. 投影$e(n + k) = n$是同态，且$e^2 = e$，因为对$n \in N$有$e(n) = n$。它的像是$N$，它的核是$K$。
3. 从$e$出发，第一部分给出对$(eM, \ker e)$，而沿$\ker e$到$eM$的投影仍是$e$。从$(N, K)$出发，第二部分给出$e$，满足$eM = N$和$\ker e = K$。
:::

::: lean thm:lmod-summands-idempotents
:::

::: figure fig:lmod-idempotent-summand {fig=a6-lmod-idempotent-summand width=0.85}
幂等元$e = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$作用于$\mathbb{R}^2$。它的像为直线$\mathbb{R}e_1$，核为由$(1, -1)$张成的直线，每个向量$m$都是$em$在第一条直线上的分量与$(1 - e)m$在第二条直线上的分量之和。
:::

在$R = k$上，每个子空间都是直和项，而且幂等元很多。对于别的模，幂等元可能很少，这时该模的直和项也很少。

::: example ex:lmod-few-idempotents (没有直和项的模)
1. $\mathbb{Z}/4$上的$\mathbb{Z}$-线性映射也是$\mathbb{Z}/4$-线性的，因为$\mathbb{Z}/4$的作用来自$\mathbb{Z}$的作用。所以由@thm:lmod-end-of-r得$\operatorname{End}_\mathbb{Z}(\mathbb{Z}/4) = \operatorname{End}_{\mathbb{Z}/4}(\mathbb{Z}/4) \cong \mathbb{Z}/4$，它的幂等元只有$0$和$1$。因此$\mathbb{Z}/4$不能分解为两个非零子模的直和。同样，$\operatorname{End}_\mathbb{Z}(\mathbb{Z}/6) \cong \mathbb{Z}/6$的幂等元是$0, 1, 3, 4$，且有$\mathbb{Z}/6 = 3\mathbb{Z}/6 \oplus 4\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$。
2. 幂零矩阵$N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$对应的$k[x]$-模，其交换子为$\{aI + bN\}$。它的幂等元满足$(aI + bN)^2 = a^2I + 2abN = aI + bN$，所以有$a \in \{0, 1\}$和$b = 0$。由它在@sec:lmod-concrete中列出的三个子模可知，这个模除了$0$和自身以外没有别的直和项。
:::

一个模如果不是零模，而且除了$0$和自身以外没有别的直和项，就称为不可分解模。第九章说明，每个有限长度的模都是不可分解模的直和，并且这些直和项除同构和顺序外是唯一的（克鲁尔-施密特定理）。其证明依赖于@thm:lmod-summands-idempotents。

## 交换子

自同态环是作用在$M$上的第二个环，这两个作用可交换。设$S$是$k$上的一组$n \times n$矩阵，则交换子$S' = \{X : XA = AX \text{ for all } A \in S\}$是$S$在$M_n(k)$中的中心化子。它是$k^n$作为由$S$生成的代数上的模的自同态环。把这一构造做两次，就得到双重交换子$S''$，它包含$S$。第13章说明，当$S$是$M_n(k)$中包含单位元的单子代数时，有$S'' = S$；而@exr:lmod-double-commutant计算了一个$S$不是单代数的例子。

::: check chk:lmod-endomorphisms
1. 求 $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/12)$ 及其幂等元。
2. $\operatorname{End}_{M_2(k)}(M_2(k))$作为一个环是什么？
3. 求$\operatorname{diag}(1, 1, 2)$的交换子中的幂等元。
:::
