---
title: 非负矩阵
---

A1对具有正元素的随机矩阵运用了佩龙定理，即@thm:perron-positive，并将其证明留到本卷。这里我们证明一个更强的形式，它由佩龙[@perron1907]和弗罗贝尼乌斯[@frobenius1912]给出，适用于元素可能为零的非负矩阵。

当$A$的每个元素都至少为$0$时，我们记作$A \ge 0$；当每个元素都为正时，记作$A > 0$。相同的符号也用于向量，$|x|$是分量为$|x_i|$的向量。若$A \ge 0$且$x \ge y$，则$Ax \ge Ay$。$A$中零元素的位置构成一个以$1, \dots, n$为顶点的有向图，当$a_{ij} > 0$时有边$j \to i$。于是$A^k$的元素$(i, j)$为正，当且仅当图中存在从$j$到$i$、长度为$k$的路径。

::: definition def:man-irreducible (不可约矩阵)
我们称一个方阵$A \ge 0$为**不可约矩阵**，如果对所有$i$和$j$，也对$i = j$，其图中从$j$到$i$存在长度至少为1的路径。
:::

::: lean def:man-irreducible
:::

::: definition def:man-primitive (原始矩阵)
如果方阵$A \ge 0$满足$A^m > 0$对某个$m \ge 1$成立，我们称它为**原始矩阵**。
:::

::: lean def:man-primitive
:::

原始矩阵是不可约的，因为$A^m > 0$给出了任意两个顶点之间长度为$m$的路径。反之不成立。循环移位$C = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$是不可约的，但它的幂是$C$和$I$，而且总是含有零元素。它的特征值$1$和$-1$的模相同。对随机矩阵来说，原始就是在@def:regular-chain的意义下的正则性。

::: lemma lem:man-irreducible-positive (正数次幂) {lean="none: the proof needs the paths of the graph of an irreducible matrix and a count of their lengths, and it is long"}
若$n \times n$矩阵$A \ge 0$不可约，则$(I + A)^{n - 1} > 0$。
:::

::: proof
$(I + A)^{n - 1}$是$\binom{n-1}{k} A^k$各项之和，其中$0 \le k \le n - 1$。当$i \ne j$时，从$j$到$i$的最短路径不重复经过任何顶点，所以它的长度$k$至多为$n - 1$，且$(A^k)_{ij} > 0$。当$i = j$时，项$k = 0$给出$1$。
:::

对$x \ge 0$且$x \ne 0$，令$r(x)$为商$(Ax)_i / x_i$在满足$x_i > 0$的所有$i$上的最小值。则$r(x)$是满足$Ax \ge t x$的最大$t$，并且对$c > 0$有$r(cx) = r(x)$。L. Collatz[@collatz1942]和 H. Wielandt[@wielandt1950]用这个函数把佩龙特征值求为最大。

::: theorem thm:man-perron-frobenius (佩龙与弗罗贝尼乌斯)
设$A \ge 0$是不可约的$n \times n$矩阵，且$r = \rho(A)$。

1. $r > 0$，且$r$是$A$的一个特征值，对应的特征向量为$x > 0$。
2. 特征值$r$的代数重数为1。
3. $A$的每个特征向量$y \ge 0$都是$x$的倍数。
4. 若$A$是原始的，则每个特征值$\lambda \ne r$都满足$|\lambda| < r$。
:::

::: proof
设$B = (I + A)^{n - 1}$。则由@lem:man-irreducible-positive得$B > 0$，且$B$与$A$可交换。我们分五步进行。

*第1步：最大值。* 设$\Delta$为满足$x \ge 0$且分量之和为$1$的向量集合。若$Ax \ge tx$，则$A Bx = B Ax \ge t Bx$，从而$r(Bx) \ge r(x)$。集合$B(\Delta)$是紧集，其中只含正向量，而$r$在其上连续。所以$r$在$B(\Delta)$上取得最大值$s$，在某个$z > 0$处达到，且对每个$x \in \Delta$都有$r(x) \le r(Bx) \le s$。

*第2步：特征向量。* 我们有$Az - sz \ge 0$。若$Az - sz \ne 0$，则$B(Az - sz) > 0$，从而$A(Bz) > s Bz$和$r(Bz) > s$，矛盾。所以$Az = sz$。又有$s > 0$，因为若$Az = 0$且$z > 0$，会得到$A = 0$。论证还说明：若$w \ge 0$、$w \ne 0$且$Aw \ge sw$，则$Aw = sw$。

*步骤3：$s = r$.* 设 $Aw = \lambda w$，其中 $w \ne 0$。三角不等式给出 $|\lambda| \, |w| = |Aw| \le A|w|$，因此 $|\lambda| \le r(|w|) \le s$。所以 $s = \rho(A) = r$，且第1部分成立，其常数为 $x = z$。

*第4步：一个特征向量。* 设$Aw = rw$，其中$w$为实数，且不是$x$的倍数。必要时改变$w$的符号，使$w$有一个正元素，再取满足$x - tw \ge 0$的最大$t$。则$v = x - tw$是$r$的特征向量，且含零元素，但$v = Bv / (1 + r)^{n - 1} > 0$，矛盾。对复数$w$，对实部和虚部分别应用此论证。所以$r$的特征空间是$x$所在的直线。现在$A^{\mathsf T}$也不可约，故它有特征向量$u > 0$，满足$u^{\mathsf T} A = r u^{\mathsf T}$。若$r$的代数重数至少为2，则若尔当标准形会给出$v$满足$(A - rI) v = x$，于是$u^{\mathsf T} x = u^{\mathsf T} (A - rI) v = 0$。但$u^{\mathsf T} x > 0$。这就证明了第2部分。对第3部分，设$Ay = \mu y$，其中$y \ge 0$、$y \ne 0$。则$r u^{\mathsf T} y = u^{\mathsf T} A y = \mu u^{\mathsf T} y$，且$u^{\mathsf T} y > 0$，所以$\mu = r$。

*第5步：原始情形。* 设$A^m > 0$、$Aw = \lambda w$、$w \ne 0$和$|\lambda| = r$。第3步给出$A|w| \ge r|w|$，所以由第2步得$A|w| = r|w|$，且$|w| = c x > 0$。于是$|A^m w| = r^m |w| = A^m |w|$。在第$i$行中，这表示$|\sum_j (A^m)_{ij} w_j| = \sum_j (A^m)_{ij} |w_j|$，其中每个$(A^m)_{ij} > 0$。三角不等式取等号迫使所有$w_j$有相同辐角，所以$w = e^{i\theta} |w|$。于是$\lambda w = e^{i\theta} A|w| = r w$，且$\lambda = r$。
:::

::: lean thm:man-perron-frobenius
:::

我们称$r = \rho(A)$为$A$的**佩龙根**。分量之和为$1$的正特征向量$x$称为佩龙向量。第1步求得$r$是$r(x)$的最大值，第4步的左向量$u$给出相匹配的上界。

::: corollary cor:man-collatz-wielandt (柯拉茨与维兰特)
设$A \ge 0$不可约，佩龙根为$r$。对每个$x > 0$，
$$ \min_i \frac{(Ax)_i}{x_i} \le r \le \max_i \frac{(Ax)_i}{x_i} . $$
特别地，$r$位于$A$的最小行和与最大行和之间。
:::

::: proof
设$m$和$M$为两个界，则$mx \le Ax \le Mx$。乘以$u^{\mathsf T}$，其中$u > 0$如第4步：得$m \, u^{\mathsf T} x \le r \, u^{\mathsf T} x \le M \, u^{\mathsf T} x$。除以$u^{\mathsf T} x > 0$。对行和，取$x = (1, \dots, 1)$。
:::

::: lean cor:man-collatz-wielandt
:::

@fig:man-perron-cone展示了几何意义。正矩阵把满足$x \ge 0$的向量构成的锥$Q$映入自身，而它的幂会把这个锥挤合到佩龙向量所在的直线上。在此过程中，@cor:man-collatz-wielandt的两个界逐渐逼近$r$。

::: figure fig:man-perron-cone {fig=a2-man-perron-cone width=0.95}
(a) 对$A = \begin{bmatrix} 1 & 1 \\ 1/4 & 1 \end{bmatrix}$，特征值为$3/2$和$1/2$，锥$A(Q) \supset A^2(Q) \supset A^3(Q)$向内挤合到佩龙向量$(2, 1)$所在的直线上。(b) 对非负$4 \times 4$矩阵$M$，且$r \approx 3.548$，取$x = M^k (1, 1, 1, 1)$时@cor:man-collatz-wielandt的界，其中$k = 0, \dots, 12$。它们从行和$3$和$4$开始。
:::

这些界给出一种自带误差范围的计算。`examples/A2/perron`在$A + I$上运行 A1 的幂法，当两个界的相对误差达到容差时停止：

```go file=examples/A2/perron/perron.go region=power
x := make([]float64, n)
for i := range x {
    x[i] = 1 / float64(n)
}
y := make([]float64, n)
for step := 1; step <= maxSteps; step++ {
    sum := 0.0
    for i, row := range a {
        s := x[i] // the shift: (A + I)x
        for j, v := range row {
            s += v * x[j]
        }
        y[i] = s
        sum += s
    }
    for i := range x {
        x[i] = y[i] / sum
    }
    lo, hi := Bounds(a, x)
    if hi-lo <= tol*hi {
        return Result{Lower: lo, Upper: hi, X: x, Steps: step}, nil
    }
}
```

平移$I$很关键。$A + I$的特征值是$\lambda + 1$，且$|\lambda + 1| \le |\lambda| + 1 \le r + 1$，仅当$\lambda = r$时取等号。所以$r + 1$的模大于$A + I$的其他任何特征值，即使$A$不是原始的（例如循环移位）也是如此。

现在@thm:perron-positive的证明很短。设$P > 0$是随机的。则$P$是原始的，向量$(1, \dots, 1)$是$P^{\mathsf T}$对应特征值$1$的正特征向量。由$P^{\mathsf T}$的第3部分得$\rho(P) = 1$。第1、2和4部分由此给出正稳态$q$、重数为1以及界$|\lambda| < 1$。收敛$P^k x \to q$将在下一节讨论。

::: check chk:man-perron-frobenius
1. $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$、$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$和$\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$中哪些是不可约的，哪些是本原的？
2. 估计$\begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 3 \\ 1 & 1 & 1 \end{bmatrix}$的佩龙根。
3. 求$\begin{bmatrix} 1 & 1 \\ 2 & 2 \end{bmatrix}$的佩龙根和佩龙向量。
:::
