---
title: 路径与 I - xA 的行列式
---

由@thm:walks可知，矩阵$A^n$的第$(i, j)$个元素计数了邻接矩阵为$A$的图中从$i$到$j$长度为$n$的路径数。本节把所有幂放进一个生成函数。这是一个各项均为有理数的矩阵，公共分母为$\det(I - xA)$，闭合路径也有自己的生成函数。

## 幂的级数

设$A$为一个$m \times m$矩阵。我们不要求其元素为0或1，因为下一节会赋予它们作为权重的意义。元素是形式幂级数的矩阵，等同于系数为矩阵的幂级数，我们写作
$$ \sum_{n \ge 0} A^n x^n $$
其中矩阵的第$(i, j)$个元素是级数$\sum_n (A^n)_{ij} x^n$。此类矩阵的和与积遵循矩阵的通常规则，元素的乘积按 D1 的定义计算。

::: theorem thm:tfm-walk-gf (矩阵幂的级数)
设$A$为一个$m \times m$矩阵。则$I - xA$在幂级数矩阵中具有逆矩阵，且
$$ \sum_{n \ge 0} A^n x^n = (I - xA)^{-1} . $$ {#eq:tfm-walk-gf}
:::

::: proof
设 $S = \sum_n A^n x^n$。$x^n$在$(I - xA) S$中的系数为$A^n - A \cdot A^{n-1} = 0$，对$n \ge 1$而言，是$I$，对$n = 0$而言。因此$(I - xA) S = I$，同样地$S (I - xA) = I$。
:::

::: lean thm:tfm-walk-gf
:::

这个证明把 D1 的等比级数（@thm:geometric-series-formal）中的数换成矩阵后相加。为求逆矩阵的元素，我们使用伴随矩阵。它在 A1 中的证明只用到元素的加法和乘法，因此只要行列式有逆，@prop:adjugate对幂级数矩阵也成立。设$M_{(j,i)}$是去掉$M$的第$j$行和第$i$列后得到的矩阵。

::: proposition prop:tfm-cramer-entries (各项作为行列式的商) {lean="none: this library has only the adjugate identity, not the formula for the series of the entries"}
设$A$为一个$m \times m$矩阵且$Q(x) = \det(I - xA)$。则
$$ \sum_{n \ge 0} (A^n)_{ij} x^n = \frac{(-1)^{i+j} \det (I - xA)_{(j,i)}}{Q(x)} . $$ {#eq:tfm-cramer-entries}
分母的常数项为 1，次数至多为$m$，分子的次数至多为$m - 1$。多项式$Q$是$x^m p_A(1/x)$，其中$p_A$是$A$的特征多项式，并且
$$ Q(x) = 1 - (\operatorname{tr} A) x + \dots + (-1)^m (\det A) x^m . $$
:::

::: proof
$I - xA$的每个元素都是$x$的多项式，所以$Q$是多项式，且在$x = 0$处等于$\det I = 1$。因此$Q$在幂级数中有逆。$I - xA$的伴随矩阵的第$(i, j)$个元素是元素$(j, i)$的余子式，它是@eq:tfm-cramer-entries的分子，@prop:adjugate给出了该公式。$I - xA$的每个元素次数至多为 1，所以阶数为$m$或$m - 1$的行列式次数至多为$m$或$m - 1$。最后，$I - xA = x (x^{-1} I - A)$对$x \ne 0$成立，所以$Q(x) = x^m \det(x^{-1} I - A) = x^m p_A(1/x)$。$Q$的系数是$p_A$的系数按相反次序排列，@prop:eig-charpoly-coefficients给出了这些系数。
:::

因此每个序列$(A^n)_{ij}$都有一个分母为$Q$的有理生成函数，并且由@thm:gf-rational可知，它在$n \ge m$时满足递推关系$a_n = c_1 a_{n-1} + \dots + c_m a_{n-m}$，其中$Q(x) = 1 - c_1 x - \dots - c_m x^m$。行列式的商可能有公因式，此时该元素的递推关系会更短。

对于矩阵$A = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$，我们得到$Q(x) = (1 - x) \cdot 1 - x^2 = 1 - x - x^2$，以及
$$ (I - xA)^{-1} = \frac{1}{1 - x - x^2} \begin{bmatrix} 1 & x \\ x & 1 - x \end{bmatrix} . $$
由@eq:gf-fibonacci可知，$(1, 2)$项为$\sum F_n x^n$，因此$A^n$在$(1, 2)$处有$F_n$项，在$(1, 1)$处有$F_{n+1}$项。

## 闭合路径与迹

长度为$n$的闭合路径起点和终点是同一个顶点。从$i$出发的闭合路径数是$(A^n)_{ii}$，所有带标记起点的闭合路径总数是迹$\operatorname{tr}(A^n)$。它的生成函数只依赖于$Q$。

::: theorem thm:tfm-cycle-trace (闭合路径与对数导数）{lean="none: 需要计算 `det(I - xA` 的对数导数)` over power series, long"}
设$A$为一个$m \times m$矩阵且$Q(x) = \det(I - xA)$。则
$$ \sum_{n \ge 1} \operatorname{tr}(A^n) \, x^n = \frac{-x Q'(x)}{Q(x)} . $$ {#eq:tfm-cycle-trace}
:::

::: proof
$I - xA$的第$k$行是$\mathbf{e}_k - x \mathbf{a}_k$，其中$\mathbf{a}_k$是$A$的第$k$行。把$\det(I - xA)$写成@thm:det-formula，即$m$个元素的乘积之和，每个元素来自一行，再用乘积法则（@prop:gf-derivative）对每个乘积求导。第$k$行的导数是$-\mathbf{a}_k$，所以
$$ Q'(x) = \sum_{k=1}^{m} \det B_k , $$
其中$B_k$是$I - xA$的第$k$行换成$-\mathbf{a}_k$后得到的。沿第$k$行展开$\det B_k$（@prop:cofactor-expansion）：$\det B_k = -\sum_j a_{kj} C_{kj}$，其中$C_{kj}$是$(k, j)$在$I - xA$中的余子式。余子式$C_{kj}$是伴随矩阵的第$(j, k)$个元素，等于$Q(x)$乘以$(I - xA)^{-1}$的第$(j, k)$个元素。所以
$$ Q'(x) = -Q(x) \sum_{k, j} a_{kj} \bigl( (I - xA)^{-1} \bigr)_{jk} = -Q(x) \operatorname{tr} \Bigl( A \sum_{n \ge 0} A^n x^n \Bigr) = -Q(x) \sum_{n \ge 0} \operatorname{tr}(A^{n+1}) x^n . $$
乘以 $-x/Q(x)$。
:::

如果$A$的特征值（含重数）为$\lambda_1, \dots, \lambda_m$，那么$Q(x) = (1 - \lambda_1 x) \cdots (1 - \lambda_m x)$，@eq:tfm-cycle-trace变为$\sum_i \lambda_i x/(1 - \lambda_i x)$。因此$\operatorname{tr}(A^n) = \lambda_1^n + \dots + \lambda_m^n$。对于斐波那契数对应的矩阵，$-xQ'/Q = (x + 2x^2)/(1 - x - x^2)$，迹$1, 3, 4, 7, 11, \dots$是卢卡斯数$\phi^n + \psi^n$。

## 计算 det(I - xA)

比较$x^k$在$-x Q'(x) = Q(x) \sum_{n \ge 1} \operatorname{tr}(A^n) x^n$中的系数。由$Q(x) = \sum_k q_k x^k$可知，这给出
$$ q_0 = 1 , \qquad q_k = -\frac{1}{k} \sum_{j=0}^{k-1} q_j \operatorname{tr}(A^{k-j}) \quad (1 \le k \le m) , $$ {#eq:tfm-newton}
这些是牛顿恒等式，将系数与幂的迹联系起来。代入$M_k = \sum_{j < k} q_j A^{k-1-j}$，可得$M_1 = I$和$M_{k+1} = A M_k + q_k I$。则@eq:tfm-newton中的和为$\operatorname{tr}(A M_k)$。这是法德耶夫与勒维里尔的递推关系，需要约$m$次矩阵乘积。

::: algorithm alg:tfm-faddeev (多项式 det(I - xA))
1. 输入：一个$m \times m$矩阵$A$
2. $q_0 \leftarrow 1$, $M \leftarrow I$
3. 对$k = 1, 2, \dots, m$：
4. | $M \leftarrow A M$
5. | $q_k \leftarrow -\operatorname{tr}(M)/k$
6. | $M \leftarrow M + q_k I$
7. 返回 $q_0 + q_1 x + \dots + q_m x^m$
:::

除以$k$是精确的，但中间步骤一般需要分数，因此`DetIMinusXA`中的`examples/D2/transfer`使用类型`big.Rat`：

```go file=examples/D2/transfer/transfer.go region=faddeev
for k := 1; k <= m; k++ {
    AM := make([][]*big.Rat, m)
    tr := new(big.Rat)
    for i := range m {
        AM[i] = make([]*big.Rat, m)
        for j := range m {
            s := new(big.Rat)
            for l := range m {
                a := new(big.Rat).SetInt64(A[i][l])
                s.Add(s, a.Mul(a, M[l][j]))
            }
            AM[i][j] = s
        }
        tr.Add(tr, AM[i][i])
    }
    c[k] = tr.Neg(tr.Quo(tr, big.NewRat(int64(k), 1)))
    for i := range m {
        AM[i][i].Add(AM[i][i], c[k])
    }
    M = AM
}
```

该函数返回`examples/D2/poly`的多项式。函数`WalkGF`将它乘以$\sum_n (A^n)_{ij} x^n$的前$m$项，并把乘积截断到次数$m - 1$，得到@eq:tfm-cramer-entries的分子，无需再算第二个行列式。测试对大小不超过 5 的随机矩阵检查级数$P/Q$与$A$的幂是否一致。

::: check chk:tfm-walks
1. 求$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$的$\det(I - xA)$，以及$A^n$各元素的递推关系。
2. 求同一矩阵的$\sum_n (A^n)_{11} x^n$，以及它的前四个系数。
3. 使用@eq:tfm-newton，由$\operatorname{tr} A$和$\operatorname{tr}(A^2)$求$2 \times 2$矩阵的$q_1$和$q_2$。
:::
