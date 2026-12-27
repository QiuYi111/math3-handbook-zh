---
title: Householder 反射
---

Gram-Schmidt 法用$A$的列逐列构造$Q$，并在旁边得到$R$。到达$A = QR$还有另一种方法，方向正好相反。用正交矩阵左乘$A$，每次清除一列中对角线以下的元素，就像消元法用行变换做的那样。结果是三角形矩阵，那就是$R$。每个因子都是关于镜面的反射，这些反射给出一个$Q$，它的各列在机器精度的最后一位上都是正交归一的，无论$A$的各列有多么接近线性相关。

## 反射

::: definition def:householder-reflection (Householder 反射)
设$\mathbf{v}$为$\mathbb{R}^m$中的非零向量。以$\mathbf{v}$为法向量的**Householder 反射**是$m \times m$矩阵。
$$ H = I - \frac{2\,\mathbf{v}\mathbf{v}^{\mathsf T}}{\mathbf{v}^{\mathsf T}\mathbf{v}} . $$ {#eq:orth-householder}
:::

矩阵$\mathbf{v}\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$是沿直线（方向为$\mathbf{v}$）的投影，由@eq:orth-line-matrix给出。因此，$H\mathbf{x}$等于$\mathbf{x}$减去它沿$\mathbf{v}$方向的分量的两倍：平面$\mathbf{v}^{\perp}$中的部分保持不变，沿$\mathbf{v}$的部分反向。这是关于镜面$\mathbf{v}^{\perp}$的反射，正如@ex:orth-symmetric-reflection在$\mathbb{R}^3$中针对向量$\mathbf{v}$所证明的。只有$\mathbf{v}$的方向重要：对每个$c \neq 0$，$c\mathbf{v}$给出相同的$H$。

::: proposition prop:orth-householder (反射的性质)
设$H$为法向量是$\mathbf{v}$的 Householder 反射。则$H^{\mathsf T} = H$，$H^{\mathsf T}H = H^2 = I$，$H\mathbf{v} = -\mathbf{v}$，并且对每个与$\mathbf{v}$正交的$\mathbf{w}$，有$H\mathbf{w} = \mathbf{w}$。特别地，$H$是正交的。
:::

::: proof
记$P = \mathbf{v}\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$，则$H = I - 2P$。于是$P^{\mathsf T} = P$且$P^2 = P$，与每个投影矩阵一样（@prop:orth-projection-matrix）。所以$H^{\mathsf T} = H$，且$H^2 = I - 4P + 4P^2 = I$。接下来，$P\mathbf{v} = \mathbf{v}(\mathbf{v}^{\mathsf T}\mathbf{v})/(\mathbf{v}^{\mathsf T}\mathbf{v}) = \mathbf{v}$，所以$H\mathbf{v} = \mathbf{v} - 2\mathbf{v} = -\mathbf{v}$。若$\mathbf{v}^{\mathsf T}\mathbf{w} = 0$，则$P\mathbf{w} = \mathbf{0}$且$H\mathbf{w} = \mathbf{w}$。
:::

::: lean prop:orth-householder
:::

一个反射可以把一个向量送到任意具有相同长度的向量。镜面是位于它们正中间的那个平面。

::: proposition prop:orth-householder-target (把给定向量反射到指定向量)
设$\mathbf{x} \neq \mathbf{y}$是$\mathbb{R}^m$中的向量，且$\lVert \mathbf{x} \rVert = \lVert \mathbf{y} \rVert$，并设$H$是法向量为$\mathbf{v} = \mathbf{x} - \mathbf{y}$的 Householder 反射。则$H\mathbf{x} = \mathbf{y}$。
:::

::: proof
因为 $\lVert \mathbf{x} \rVert^2 = \lVert \mathbf{y} \rVert^2$，
$$ \mathbf{v}^{\mathsf T}\mathbf{v} = \lVert \mathbf{x} \rVert^2 - 2\,\mathbf{x}^{\mathsf T}\mathbf{y} + \lVert \mathbf{y} \rVert^2 = 2(\lVert \mathbf{x} \rVert^2 - \mathbf{y}^{\mathsf T}\mathbf{x}) = 2\,\mathbf{v}^{\mathsf T}\mathbf{x} . $$
所以 $H\mathbf{x} = \mathbf{x} - \mathbf{v}\,(2\mathbf{v}^{\mathsf T}\mathbf{x})/(\mathbf{v}^{\mathsf T}\mathbf{v}) = \mathbf{x} - \mathbf{v} = \mathbf{y}$。
:::

要清除某列中第一个元素以下的部分，取$\mathbf{y} = \alpha\mathbf{e}_1$，其中$\alpha = \pm\lVert \mathbf{x} \rVert$。两个符号都可以。

::: example ex:orth-reflect-34 (同一向量的两个镜面)
设$\mathbf{x} = (3, 4)$，则$\lVert \mathbf{x} \rVert = 5$。对于$\mathbf{y} = (5, 0)$，法向量为$\mathbf{v} = (-2, 4)$，$\mathbf{v}^{\mathsf T}\mathbf{v} = 20$，并且
$$ H = I - \frac{2}{20}\begin{bmatrix} 4 & -8 \\ -8 & 16 \end{bmatrix} = \begin{bmatrix} 0.6 & 0.8 \\ 0.8 & -0.6 \end{bmatrix}, \qquad H\mathbf{x} = \begin{bmatrix} 1.8 + 3.2 \\ 2.4 - 2.4 \end{bmatrix} = \begin{bmatrix} 5 \\ 0 \end{bmatrix} . $$
对于$\mathbf{y} = (-5, 0)$，法向量为$\mathbf{v} = (8, 4)$，$\mathbf{v}^{\mathsf T}\mathbf{v} = 80$，并且
$$ H = I - \frac{2}{80}\begin{bmatrix} 64 & 32 \\ 32 & 16 \end{bmatrix} = \begin{bmatrix} -0.6 & -0.8 \\ -0.8 & 0.6 \end{bmatrix}, \qquad H\mathbf{x} = \begin{bmatrix} -5 \\ 0 \end{bmatrix} . $$
@fig:householder-mirror展示了这两个镜面。
:::

::: figure fig:householder-mirror {fig=a1-householder-mirror width=0.95}
把$\mathbf{x} = (3, 4)$送到第一坐标轴的两个反射。（a）与$\mathbf{v} = (-2, 4)$垂直的镜面把$\mathbf{x}$送到$(5, 0)$。（b）与$\mathbf{v} = (8, 4)$垂直的镜面把$\mathbf{x}$送到$(-5, 0)$。半径为 5 的圆弧表明长度保持不变。
:::

在精确运算中，这两种选择同样良好。在浮点运算中，其中一种要好得多。$\mathbf{v} = \mathbf{x} - \alpha\mathbf{e}_1$的第一个元素是$x_1 - \alpha$。如果$\alpha$与$x_1$同号，且$\mathbf{x}$几乎与$\mathbf{e}_1$共线，则$x_1$和$\alpha$几乎相等，它们的差值因抵消而丢失了大部分有效数字。如果$\alpha$与$x_1$符号相反，则差值会将两个同号的数相加，不会丢失任何有效数字。因此我们取$\alpha = -\operatorname{sign}(x_1)\lVert \mathbf{x} \rVert$。Go函数`Reflector`作出这一选择。

```go file=examples/A1/qr/householder.go region=reflector
alpha = Norm(x)
if x[0] > 0 {
    alpha = -alpha // alpha has the sign opposite to x_1
}
v = append([]float64(nil), x...)
v[0] -= alpha // v = x - alpha e_1, the normal of the mirror
return v, alpha
```

对于$\mathbf{x} = (3, 4)$，它返回$\mathbf{v} = (8, 4)$和$\alpha = -5$，即@fig:householder-mirror中的第二个镜面。

::: pitfall pit:orth-householder-sign
取$\mathbf{x} = (1, 10^{-9})$，以及把它送到$+\lVert \mathbf{x} \rVert\mathbf{e}_1$的那个符号。在双精度下，$\lVert \mathbf{x} \rVert = \sqrt{1 + 10^{-18}}$舍入为 1，所以$\mathbf{v}$的第一个元素计算为$1 - 1 = 0$，而真实值约为$-5 \cdot 10^{-19}$。计算出的$\mathbf{v} = (0, 10^{-9})$沿$\mathbf{e}_2$方向，它的反射把$\mathbf{x}$送到$(1, -10^{-9})$，而不是$(1, 0)$：本应为 0 的那个元素是$10^{-9}$，是机器舍入误差的一千万倍。用另一个符号，$\mathbf{v} = (2, 10^{-9})$，结果精确到最后一位。
:::

## 用反射做 QR 分解

设$A$为$m \times n$矩阵，且$m \ge n$。第一次反射$H_1$把$A$的第一列送到$\alpha_1\mathbf{e}_1$，所以$H_1A$的第一个元素以下全为零。第二次反射只作用于位置$2, \dots, m$上的元素：它的法向量在第 1 个位置是 0，所以保持第 1 行，也保持第一列的零。它清除第二列对角线以下的元素。经过$n$步（若$m = n$，则为$n - 1$步）后，矩阵$R = H_n \cdots H_2H_1A$是上三角的。每个$H_k$都是正交矩阵，并且等于自己的逆，所以
$$ A = H_1H_2 \cdots H_n R = QR, \qquad Q = H_1H_2 \cdots H_n . $$ {#eq:orth-householder-qr}
由@prop:orth-matrix-group，$Q$是$m \times m$阶正交矩阵，而$R$是$m \times n$矩阵，对角线以下为零。取$Q$的前$n$列和$R$的前$n$行，就得到如@def:qr-factorization所述的分解。

::: algorithm alg:householder-qr (Householder QR 分解)
1. $R \leftarrow A$, $Q \leftarrow I_m$
2. 对$k = 1, \dots, \min(n, m - 1)$：
3. | $\mathbf{x} \leftarrow$列$k$中$R$的第$k, \dots, m$个元素
4. | $\alpha \leftarrow -\operatorname{sign}(x_1)\lVert \mathbf{x} \rVert$, $\mathbf{v} \leftarrow \mathbf{x} - \alpha\mathbf{e}_1$
5. | 对$R$的每一列$j = k, \dots, n$：把它的第$k, \dots, m$个元素（记为$\mathbf{r}$）替换为$\mathbf{r} - 2\mathbf{v}(\mathbf{v}^{\mathsf T}\mathbf{r})/\mathbf{v}^{\mathsf T}\mathbf{v}$
6. | 对$Q$的每一行：把它的第$k, \dots, m$个元素（记为$\mathbf{s}^{\mathsf T}$）替换为$\mathbf{s}^{\mathsf T} - 2(\mathbf{s}^{\mathsf T}\mathbf{v})\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$
7. 返回 $Q$ 和 $R$
:::

第 5 步把$H_k$作用于$R$，第 6 步在右边把$Q$乘以$H_k$，两者都不构造出$H_k$。Go 函数`Householder`按这些步骤进行；Go 从 0 开始计数，所以只要`k < n`和`k < m-1`成立，循环就继续。

```go file=examples/A1/qr/householder.go region=factor
for k := 0; k < n && k < m-1; k++ {
    v, _ := Reflector(Column(r, k)[k:]) // the part of column k on and below the diagonal
    vv := Dot(v, v)
    if vv == 0 {
        continue // that part is already zero
    }
    for j := k; j < n; j++ { // r <- H r, one column at a time
        s := 0.0
        for i := k; i < m; i++ {
            s += v[i-k] * r[i][j]
        }
        for i := k; i < m; i++ {
            r[i][j] -= 2 * s / vv * v[i-k]
        }
    }
    for i := 0; i < m; i++ { // q <- q H, one row at a time
        s := 0.0
        for l := k; l < m; l++ {
            s += q[i][l] * v[l-k]
        }
        for l := k; l < m; l++ {
            q[i][l] -= 2 * s / vv * v[l-k]
        }
    }
}
```

::: example ex:orth-householder-qr ($2 \times 2$矩阵的 Householder QR 分解)
设$A = \begin{bmatrix} 3 & 1 \\ 4 & 3 \end{bmatrix}$。第 1 列是$(3, 4)$，所以$\alpha = -5$，$\mathbf{v} = (8, 4)$，而$H_1$是@ex:orth-reflect-34中的第二个矩阵。于是有$H_1(3, 4) = (-5, 0)$，$H_1(1, 3) = (-0.6 - 2.4, -0.8 + 1.8) = (-3, 1)$：
$$ R = H_1A = \begin{bmatrix} -5 & -3 \\ 0 & 1 \end{bmatrix}, \qquad Q = H_1 = \begin{bmatrix} -0.6 & -0.8 \\ -0.8 & 0.6 \end{bmatrix} . $$
这些是`Householder`检验的数值。$R$的对角线元素为$-5 < 0$。将$R$的第1行和$Q$的第1列的符号翻转；这样乘积不变，因为插入了$D^2 = I$，其中$D = \operatorname{diag}(-1, 1)$。结果是$R = \begin{bmatrix} 5 & 3 \\ 0 & 1 \end{bmatrix}$和$Q = \begin{bmatrix} 0.6 & -0.8 \\ 0.8 & 0.6 \end{bmatrix}$。由@thm:qr可知，这正是Gram-Schmidt方法给出的结果，确实如此：$\mathbf{q}_1 = (3, 4)/5$，$r_{12} = (1, 3) \cdot \mathbf{q}_1 = 3$，$\mathbf{v}_2 = (1, 3) - 3\mathbf{q}_1 = (-0.8, 0.6)$，$r_{22} = 1$。
:::

## 成本与准确性

第5步在阶段$k$中处理一个包含$m - k + 1$行和$n - k + 1$列的块，每个元素约需4次运算。对$k$求和，$R$约需$2mn^2 - \tfrac23 n^3$次运算，方阵则约需$\tfrac43 n^3$次运算[@trefethenbau1997，第10讲]。Gram-Schmidt法约需$2mn^2$次运算。因此，方阵用Householder方法更省；又高又窄的矩阵用两种方法代价大致相同。第6步是额外工作，只需要$Q^{\mathsf T}\mathbf{b}$的程序会跳过它：它们保留向量$\mathbf{v}$，并逐个把反射作用到$\mathbf{b}$上。

精度差异很大。@fig:loss-of-orthogonality用@sec:cost的希尔伯特矩阵来度量，这些矩阵的列接近线性相关。每种方法都计算$\lVert Q^{\mathsf T}Q - I \rVert$，即各元素平方之和的平方根；列精确正交时为0。Go测试`TestLossOfOrthogonality`对阶数为10的情形做同样的计算，得到经典Gram-Schmidt约为$3.5$，修改型Gram-Schmidt约为$2.6 \cdot 10^{-4}$，Householder方法约为$2.5 \cdot 10^{-15}$。

::: figure fig:loss-of-orthogonality {fig=a1-loss-of-orthogonality width=0.75}
计算得到的$Q$的正交性损失$\lVert Q^{\mathsf T}Q - I \rVert$。图中横轴是$n$阶希尔伯特矩阵的阶数，单位为 10 的幂。经典 Gram-Schmidt 在$n = 7$时完全失去正交性，修正 Gram-Schmidt 保留几位数字，Householder 对每个$n$都保留全部数字。
:::

Householder方法的每一步都乘以一个在舍入误差范围内正交的矩阵，而正交矩阵的乘积仍正交。因此，无论$A$是什么，计算出的$Q$直到最后几位仍保持正交[@higham2002，第19章]。当$A$的列接近线性相关时，Gram-Schmidt方法产生的列是几乎相等向量的差，其中的舍入误差与剩余部分相比并不小。修改型Gram-Schmidt方法的正交性损失与列接近线性相关的程度成比例；经典Gram-Schmidt方法的损失则与该程度的平方成比例。第11章用一个数来衡量“接近线性相关”，即条件数，并说明了正规方程与QR分解之间同样的差别。

还有一种得到$R$的方法，用旋转代替反射。在两个坐标张成的平面内旋转，称为Givens旋转，每次消去一个元素。对满矩阵来说，它代价更高；但当$A$对角线以下的非零元素很少时，它是首选方法。

::: pitfall pit:orth-householder-form-h
绝不要显式构造$H$这个$m \times m$矩阵。乘积$H\mathbf{r} = \mathbf{r} - 2\mathbf{v}(\mathbf{v}^{\mathsf T}\mathbf{r})/(\mathbf{v}^{\mathsf T}\mathbf{v})$约需$4m$次运算；而构造$H$再乘以它，需要$m^2$的存储空间，每列需要$2m^2$次运算。
:::

::: check chk:householder
1. 求将$(0, 1)$映射到$(1, 0)$的Householder反射，并描述其镜面。
2. 对$\mathbf{x} = (-3, 4)$，`Reflector`返回怎样的$\mathbf{v}$？这个反射把$\mathbf{x}$送到哪里？
3. 为什么QR过程中的第二次反射不会破坏第一次在第1列中产生的零？
:::
