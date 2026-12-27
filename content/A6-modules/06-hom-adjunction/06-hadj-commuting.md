---
title: 矩阵模之间的映射
---

## 可交换的矩阵

设$k$是一个域，$A$是一个$n \times n$矩阵，$B$是$k$上的$m \times m$矩阵。它们使$k^n$和$k^m$成为$k[x]$-模$V_A$和$V_B$（@def:canf-module-of-operator）。一个$k$-线性映射$X: k^n \to k^m$是一个$m \times n$矩阵。对所有$v$有$X(Av) = B(Xv)$时，它恰好是$k[x]$-线性的，因为此时对每个多项式$f$都有$X(f(A)v) = f(B)Xv$。所以
$$ \operatorname{Hom}_{k[x]}(V_A, V_B) = \{ X \in k^{m \times n} : XA = BX \} . $$
当$B = A$时，这是与$A$可交换的矩阵构成的环，即$V_A$的自同态环（@def:lmod-endomorphism-ring）。第1章通过解线性方程组得到了它（@alg:lmod-commutant）。结构定理无需解方程就能给出它的维数。

::: theorem thm:hadj-commuting-dimension (具有$XA = BX$的矩阵) {lean="none: the proof needs the rational canonical form and the dimension of Hom between cyclic modules over a polynomial ring, which Mathlib does not have"}
设$A$的不变因子为$d_1 \mid \dots \mid d_s$，且$B$的不变因子为$e_1 \mid \dots \mid e_t$。则
$$ \dim_k \{ X \in k^{m \times n} : XA = BX \} = \sum_{i=1}^{s} \sum_{j=1}^{t} \deg \gcd(d_i, e_j) . $$
:::

::: proof
由@thm:canf-rational，$V_A \cong \bigoplus_i k[x]/(d_i)$和$V_B \cong \bigoplus_j k[x]/(e_j)$。由@prop:hadj-sums-products第3部分，
$$ \operatorname{Hom}_{k[x]}(V_A, V_B) \cong \bigoplus_{i, j} \operatorname{Hom}_{k[x]}\bigl(k[x]/(d_i), k[x]/(e_j)\bigr) $$
作为群。由于$k[x]$交换，这个映射是$k[x]$-线性的，因此也是$k$上向量空间的同构。由@prop:hadj-cyclic-hom第2部分（主理想整环$k[x]$），每个直和项同构于满足$g_{ij} = \gcd(d_i, e_j)$的$k[x]/(g_{ij})$。这个空间有基$1, x, \dots, x^{\deg g_{ij} - 1}$。
:::

::: example ex:hadj-gcd-table (最大公约数表)
设$A$的不变因子为$d_1 = x - 1$和$d_2 = (x - 1)^2(x - 2)$，$B$的不变因子为$e_1 = x - 2$和$e_2 = (x - 1)(x - 2)^2$。两者都是$4 \times 4$。这些最大公约数分别是$1$、$x - 1$、$x - 2$和$(x - 1)(x - 2)$，其次数为$0, 1, 1, 2$。因此，满足$XA = BX$的$X$构成的空间维数为$4$，总维数为$16$。@fig:hadj-gcd-table给出了这个表。
:::

::: figure fig:hadj-gcd-table {fig=a6-hadj-gcd-table width=0.8}
不变因子为@ex:hadj-gcd-table时的$\deg \gcd(d_i, e_j)$表。行是$d_1 = x - 1$和$d_2 = (x - 1)^2(x - 2)$，列是$e_1 = x - 2$和$e_2 = (x - 1)(x - 2)^2$。每个格子给出最大公约数及其次数。这些次数相加为$4$，即满足$XA = BX$的$X$构成的空间的维数。
:::

## 一个矩阵的交换子

当$B = A$时，$\gcd(d_i, d_j) = d_{\min(i, j)}$。指标$i$是对$(i, i)$以及$2(s - i)$对其他对各取较小的那个。因此，与$A$可交换的矩阵构成一个维数为
$$ \sum_{i=1}^{s} \bigl(2(s - i) + 1\bigr) \deg d_i . $$ {#eq:hadj-commutant}
这至少是$\sum_i \deg d_i = n$。$A$中的多项式与$A$可交换。它们构成一个维数为$\deg d_s$的空间，即最小多项式的次数（@cor:canf-char-min）。当$s = 1$两个数都等于$n$时，每个与$A$可交换的矩阵都是$A$的多项式。

大小为$n$的若尔当块$J = \lambda I + N$只有一个不变因子$(x - \lambda)^n$。因此，与$J$可交换的矩阵是多项式$c_0 I + c_1 N + \dots + c_{n-1} N^{n-1}$：即每条对角线上取常值的上三角矩阵。@fig:hadj-commuting展示了它们。

::: figure fig:hadj-commuting {fig=a6-hadj-commuting width=0.95}
与幂零若尔当矩阵可交换的矩阵。(a) 对一个大小为$4$的块：满足$XJ = JX$的矩阵$X$在每条对角线上取常值，在该对角线下方全为$0$，且有$4$个自由元素。(b) 对大小为$2$和$1$的块：可交换矩阵$\begin{bmatrix} a & b & c \\ 0 & a & 0 \\ 0 & d & e \end{bmatrix}$有$5$个自由元素，即$p = (2, 1)$时的数$\sum_{i, j} \min(p_i, p_j)$。
:::

若幂零矩阵的若尔当块大小为$p_1 \geq \dots \geq p_s$，则不变因子为$x^{p_s} \mid \dots \mid x^{p_1}$。维数是$\sum_{i, j} \min(p_i, p_j)$。对块$(2, 1)$，该值为$2 + 1 + 1 + 1 = 5$，如@fig:hadj-commuting所示。

## 西尔维斯特方程

映射$L(X) = XA - BX$在$k^{m \times n}$上是线性的。它的核是$\operatorname{Hom}_{k[x]}(V_A, V_B)$。因此，当每个$\gcd(d_i, e_j)$都是$1$时，对于每个$C$，$XA - BX = C$恰好有一个解。由于$d_i \mid d_s$和$e_j \mid e_t$，这一结论成立当且仅当最小多项式$d_s$和$e_t$互素。当$k$增大时，最大公因式不变，因为欧几里得算法可得。所以条件是：$A$和$B$在包含$k$的代数闭域中没有公共特征值。在$\mathbb{C}$上，这对矩阵$-B$和$A$而言是@cor:tp-sylvester。此处的证明对任意域都成立。

例如，设 $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ 和 $B = \operatorname{diag}(1, 2)$。则 $d_1 = (x - 1)^2$，$e_1 = (x - 1)(x - 2)$，其最大公约数为 $x - 1$。所以方程 $XA = BX$ 的解构成一条直线，由 $X = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ 张成，且对某些 $C$，$XA - BX = C$ 无解。

::: algorithm alg:hadj-commutant-dimension ($X$的空间维度，带有$XA = BX$) {lean="none: the proof that the method is correct rests on the dimension formula for the matrices X with XA = BX, which is not in Lean yet"}
输入一个$n \times n$矩阵$A$和一个$m \times m$矩阵$B$，元素属于$\mathbb{Q}$。输出：$\dim \{X : XA = BX\}$，通过两种方法计算。

1. 在$X$的项中建立$mn \times mn$系统：$(XA - BX)_{ij} = \sum_l X_{il} A_{lj} - \sum_l B_{il} X_{lj}$
2. $D_1 \gets mn - \operatorname{rank}$的系统，通过行简化
3. $d_1, \dots, d_s \gets$$A$的不变因子，以及$e_1, \dots, e_t$$B$（@alg:canf-rational）的不变因子
4. $D_2 \gets \sum_{i, j} \deg \gcd(d_i, e_j)$
5. 返回$D_1$和$D_2$。
:::

由@thm:hadj-commuting-dimension得$D_1 = D_2$。函数`EliminationDim`在`examples/A6/hom`中构造第1步的方程组，`GcdDim`按第3、4步计算。测试`TestRandom`在具有重复特征值的随机矩阵上比较这两个结果。

```go file=examples/A6/hom/hom.go region=system
n, m := len(a), len(b)
sys := make([][]*big.Rat, 0, m*n)
for i := 0; i < m; i++ {
    for j := 0; j < n; j++ {
        row := make([]*big.Rat, m*n)
        for t := range row {
            row[t] = new(big.Rat)
        }
        for l := 0; l < n; l++ { // (XA)_ij = sum_l X_il A_lj
            row[i*n+l].Add(row[i*n+l], a[l][j])
        }
        for l := 0; l < m; l++ { // (BX)_ij = sum_l B_il X_lj
            row[l*n+j].Sub(row[l*n+j], b[i][l])
        }
        sys = append(sys, row)
    }
}
return len(modules.NullSpace[*big.Rat](field.Q{}, sys, m*n))
```

::: check chk:hadj-commuting
1. 求与$\operatorname{diag}(2, 2, 3, 3, 3)$交换的矩阵空间的维数，通过@eq:hadj-commutant及直接方法。
2. 求所有与$\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$交换的$2 \times 2$矩阵。
3. 对于哪些$\lambda$，每个$C$对应的$X \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix} - \lambda X = C$恰好有一个解$X \in k^{1 \times 2}$？
:::
