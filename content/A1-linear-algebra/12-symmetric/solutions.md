---
title: 答案与解法
---

## 自我检测

::: answer chk:sym-real
1. 特征多项式是$(1 - \lambda)^2 - 9$，根为4和$-2$。对应4的特征向量是$(1, 1)$，对应$-2$的特征向量是$(1, -1)$，并且$(1, 1) \cdot (1, -1) = 0$。
2. $\bar{\mathbf{x}}^{\mathsf T}\mathbf{x} = |1 + i|^2 + |2i|^2 = 2 + 4 = 6$.
3. 特征值不同，所以根据@thm:symmetric-real-eigenvalues第2部分，特征向量相互正交：$2 + 2a - 2 = 0$，因此$a = 0$。
:::

::: answer chk:sym-spectral
1. $Q = \frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ 和 $\Lambda = \begin{bmatrix} 4 & 0 \\ 0 & -2 \end{bmatrix}$。
2. $2\mathbf{e}_1\mathbf{e}_1^{\mathsf T} + 5\mathbf{e}_2\mathbf{e}_2^{\mathsf T}$，其中$P_1 = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$和$P_2 = \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$分别是到两个坐标轴上的投影矩阵。
3. $2\mathbf{q}_1\mathbf{q}_1^{\mathsf T} - \mathbf{q}_2\mathbf{q}_2^{\mathsf T} = \frac{2}{25}\begin{bmatrix} 9 & 12 \\ 12 & 16 \end{bmatrix} - \frac{1}{25}\begin{bmatrix} 16 & -12 \\ -12 & 9 \end{bmatrix} = \frac{1}{25}\begin{bmatrix} 2 & 36 \\ 36 & 23 \end{bmatrix}$.
:::

::: answer chk:sym-principal
1. $A = \begin{bmatrix} 3 & -1 \\ -1 & 3 \end{bmatrix}$，特征值4对应方向$(1, -1)/\sqrt2$，特征值2对应方向$(1, 1)/\sqrt2$。这条曲线是$4u^2 + 2v^2 = 1$，是一个椭圆，沿$(1, -1)/\sqrt2$的半轴长为$\tfrac12$，沿$(1, 1)/\sqrt2$的半轴长为$1/\sqrt2$。
2. 第一个矩阵是$\begin{bmatrix} 1 & 3 \\ 3 & 2 \end{bmatrix}$，其行列式为$-7 < 0$，因此特征值符号相反，曲线是双曲线。第二个矩阵是$\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$，其行列式为3，迹为4，因此特征值均为正数，曲线是椭圆。
3. $A = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 2 & -1 \\ 2 & -1 & -1 \end{bmatrix}$。每个交叉项$c\,x_ix_j$都在$(i, j)$和$(j, i)$这两个位置上填入$c/2$。
:::

::: answer chk:sym-tests
1. 第一个数4是正数，而且行列式$36 - b^2$为正，当且仅当$|b| < 6$。
2. 消元得到各行$(1, 2, 0)$、$(0, 1, 3)$和$(0, 0, 1)$，所以主元是$1, 1, 1$，矩阵是正定的。能量是$(x_1 + 2x_2)^2 + (x_2 + 3x_3)^2 + x_3^2$。
3. 行列式为0，迹为5，因此特征值为5和0。该矩阵是半正定的，$(2, -1)$的能量为0。
:::

::: answer chk:sym-cholesky
1. $l_{11} = 3$、$l_{21} = 1$和$l_{22} = \sqrt{5 - 1} = 2$，所以$L = \begin{bmatrix} 3 & 0 \\ 1 & 2 \end{bmatrix}$。
2. $l_{11} = 1$和$l_{21} = 2$。对于$j = 2$，数$d = 3 - 4 = -1$为负数，所以算法在第3步停止。这个矩阵不是正定的，其行列式为$-1$，所以它是不定的。
3. 四项乘法：第2步中的平方$l_{21}^2$、$l_{31}^2$和$l_{32}^2$，以及第5步中的乘积$l_{31}l_{21}$。此外还有三次除法和三次开方。
:::

::: answer chk:sym-rayleigh
1. $R(1, 0) = 2$、$R(1, 1) = 6/2 = 3$和$R(1, -1) = 2/2 = 1$。数值3和1是特征值，对应的特征向量分别是$(1, 1)$和$(1, -1)$。
2. $R(1, 1, 1) = 12/3 = 4$，所以$\lambda_1 \ge 4$。这个界是可以达到的：$(1, 1, 1)$是特征向量，且$\lambda_1 = 4$。
3. 对$2 \times 2$矩阵，一次旋转就得到一个对角矩阵，其特征值不变。迹为3，行列式为$-4$，所以特征值是4和$-1$，结果是$\begin{bmatrix} 4 & 0 \\ 0 & -1 \end{bmatrix}$。旋转角不超过$45^\circ$，因此较大的特征值取代了较大的对角元素。
:::

## 练习题

::: solution exr:sym-diagonalize-two
1. 特征值为 3 和 $-1$，对应的单位特征向量为 $(1, 1)/\sqrt2$ 和 $(1, -1)/\sqrt2$。因此 $Q = \frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ 和 $\Lambda = \begin{bmatrix} 3 & 0 \\ 0 & -1 \end{bmatrix}$。
2. 行列式为 0，迹为 5，因此特征值为 5 和 0，对应的单位特征向量是 $(2, -1)/\sqrt5$ 和 $(1, 2)/\sqrt5$。所以 $Q = \frac{1}{\sqrt5}\begin{bmatrix} 2 & 1 \\ -1 & 2 \end{bmatrix}$ 和 $\Lambda = \begin{bmatrix} 5 & 0 \\ 0 & 0 \end{bmatrix}$。矩阵是 $5\mathbf{q}_1\mathbf{q}_1^{\mathsf T}$，秩为 1。
:::

::: solution exr:sym-diagonalize-three
向量$\mathbf{e}_2$是对应特征值1的特征向量。在$x_1$与$x_3$张成的平面上，矩阵的作用是$\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$，其特征值为2和0。所以特征值是2、1、0，对应的标准正交特征向量是$(1, 0, 1)/\sqrt2$、$(0, 1, 0)$和$(1, 0, -1)/\sqrt2$。谱和为
$$ A = 2 \cdot \tfrac12\begin{bmatrix} 1 & 0 & 1 \\ 0 & 0 & 0 \\ 1 & 0 & 1 \end{bmatrix} + 1 \cdot \begin{bmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix} + 0 \cdot \tfrac12\begin{bmatrix} 1 & 0 & -1 \\ 0 & 0 & 0 \\ -1 & 0 & 1 \end{bmatrix} . $$
:::

::: solution exr:sym-classify-forms
1. $\begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$的主元是2和$\tfrac12$：正定。能量是$2(x + y/2)^2 + y^2/2$。
2. $\begin{bmatrix} 1 & -3 \\ -3 & 1 \end{bmatrix}$的特征值为4和$-2$：不定。
3. 其形式为$(2x + y)^2$，矩阵$\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$的特征值为5和0：半正定。
4. 其形式为$-(x - y)^2 - 2y^2$，除$(0, 0)$外均为负：负定。
:::

::: solution exr:sym-real-condition
1. 特征多项式是 $(1 - \lambda)^2 - ab$，根为 $1 \pm \sqrt{ab}$。它们是实数当且仅当 $ab \ge 0$。
2. 当且仅当$a = b$时。若$ab > 0$，特征向量为$(a, \sqrt{ab})$和$(a, -\sqrt{ab})$，它们的点积为$a^2 - ab = a(a - b)$，该点积为0当且仅当$a = b$。若$a = b = 0$，则$A = I$，任意一对互相垂直的向量都可以。若$a$、$b$中有一个为0而另一个不为0，则1是二重特征值，$A - I$的秩为1，所以特征向量只落在一条直线上。若$ab < 0$，则没有实特征向量。
:::

::: solution exr:sym-five-tests
顺序主子式为$1$、$2 - 1 = 1$和$\det A = 1$，全为正（检验4）。消元得到各行为$(1, 1, 1)$、$(0, 1, 1)$、$(0, 0, 1)$，所以主元为$1, 1, 1$（检验5）。$A$的元素$(i, j)$等于$\min(i, j)$，而上三角全1矩阵$R = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}$满足$R^{\mathsf T}R = A$。所以
$$ \mathbf{x}^{\mathsf T}A\mathbf{x} = |R\mathbf{x}|^2 = (x_1 + x_2 + x_3)^2 + (x_2 + x_3)^2 + x_3^2 . $$
特征值的乘积是 $\det A = 1$，它们的和等于迹，为6。
:::

::: solution exr:sym-conic
1. $A = \begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$的特征值沿$(1, 1)/\sqrt2$为4，沿$(-1, 1)/\sqrt2$为2。这条曲线是$4u^2 + 2v^2 = 8$，或$u^2/2 + v^2/4 = 1$：一个椭圆，其半轴沿$(1, 1)/\sqrt2$为$\sqrt2$，沿$(-1, 1)/\sqrt2$为2。
2. $A = \begin{bmatrix} 2 & -2 \\ -2 & -1 \end{bmatrix}$的特征值沿$(2, -1)/\sqrt5$为3，沿$(1, 2)/\sqrt5$为$-2$。这条曲线是$3u^2 - 2v^2 = 6$，或$u^2/2 - v^2/3 = 1$：一条与$u$轴相交于$u = \pm\sqrt2$的双曲线。渐近线是使形式等于 0 的直线，即$v = \pm\sqrt{3/2}\,u$；在原来的坐标系中，$2x^2 - 4xy - y^2 = 0$给出$y = (-2 \pm \sqrt6)x$。
:::

::: solution exr:sym-cholesky-hand
1. 第 1 列：$l_{11} = 1$、$l_{21} = 2$、$l_{31} = 3$。第 2 列：$l_{22} = \sqrt{8 - 4} = 2$和$l_{32} = (10 - 3 \cdot 2)/2 = 2$。第 3 列：$l_{33} = \sqrt{22 - 9 - 4} = 3$。所以$L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 2 & 0 \\ 3 & 2 & 3 \end{bmatrix}$。
2. $L\mathbf{y} = (4, 12, 25)$给出$\mathbf{y} = (4, 2, 3)$，且$L^{\mathsf T}\mathbf{x} = \mathbf{y}$给出$\mathbf{x} = (1, 0, 1)$。验证：$A(1, 0, 1) = (4, 12, 25)$。
3. $l_{11} = 1$、$l_{21} = 1$、$l_{31} = 1$，然后对$j = 2$取$d = 1 - 1 = 0$。算法在第 3 步停止：$2 \times 2$顺序主子式为 0，所以该矩阵不是正定矩阵。向量$(1, -2, 1)$有$A\mathbf{x} = (0, 1, 0)$，能量为$\mathbf{x} \cdot A\mathbf{x} = -2$，所以该矩阵是不定矩阵。
:::

::: solution exr:sym-spectral-powers
1. $\mathbf{q}_1 = (2, 1)/\sqrt5$和$\mathbf{q}_2 = (-1, 2)/\sqrt5$，所以
$$ A = \frac65\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix} + \frac15\begin{bmatrix} 1 & -2 \\ -2 & 4 \end{bmatrix} . $$
2. $P_1^2 = P_1$、$P_2^2 = P_2$和$P_1P_2 = P_2P_1 = 0$，所以$A^m = 6^mP_1 + P_2$。由$m = -1$、$A^{-1} = \tfrac16P_1 + P_2 = \frac16\begin{bmatrix} 2 & -2 \\ -2 & 5 \end{bmatrix}$，这与$2 \times 2$矩阵逆的公式一致。
3. $B = \sqrt6\,P_1 + P_2 = \frac15\begin{bmatrix} 4\sqrt6 + 1 & 2\sqrt6 - 2 \\ 2\sqrt6 - 2 & \sqrt6 + 4 \end{bmatrix}$.
:::

::: solution exr:sym-skew
1. 数$\mathbf{x}^{\mathsf T}A\mathbf{x}$等于它的转置$\mathbf{x}^{\mathsf T}A^{\mathsf T}\mathbf{x} = -\mathbf{x}^{\mathsf T}A\mathbf{x}$，所以它为 0。
2. 设$A\mathbf{x} = \lambda\mathbf{x}$，其中$\mathbf{x} \neq \mathbf{0}$为复数，并设$z = \bar{\mathbf{x}}^{\mathsf T}A\mathbf{x} = \lambda\,\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$。由于$A$是实数，$\bar z = \mathbf{x}^{\mathsf T}A\bar{\mathbf{x}}$，而这个数等于它的转置$\bar{\mathbf{x}}^{\mathsf T}A^{\mathsf T}\mathbf{x} = -z$。所以$z$的实部为 0。由@eq:sym-complex-length可知，$\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$是实数且为正，所以$\lambda = z/\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$的实部也为 0。
3. 特征多项式为$\lambda^2 + 1$，根为$i$和$-i$。
:::

::: solution exr:sym-rayleigh-bounds
在$(1, -1, 1)$处：$K\mathbf{x} = (3, -4, 3)$，所以$R = 10/3 \approx 3.333$，这是$\lambda_1$的一个下界。在$(1, 1.4, 1)$处：$K\mathbf{x} = (0.6, 0.8, 0.6)$，所以$R = 2.32/3.96 \approx 0.58586$，这是$\lambda_3$的一个上界。特征值为$2 + \sqrt2 \approx 3.414$、$2$和$2 - \sqrt2 \approx 0.58579$。第二个向量接近特征向量$(1, \sqrt2, 1)$，夹角约为$0.005$，$R$的误差约为该角度的平方，正如@sec:rayleigh所解释的那样。
:::

::: solution exr:sym-hessian
1. $H = \begin{bmatrix} 2 & 3 \\ 3 & 2 \end{bmatrix}$的行列式为$-5$，因此它是不定的，$(0, 0)$是一个鞍点。在直线$y = -x$上，函数是$-x^2$，而在$y = x$上，函数是$5x^2$。
2. $H = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$；项$x^4$对 0 处的二阶导数没有贡献。$H$是正定矩阵，所以$(0, 0)$是局部极小值。
3. $H = \begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}$的特征值为$-1$和$-3$。它为负定，因此$(0, 0)$是一个局部最大值。
:::

::: solution exr:sym-jacobi-rotation
1. $\tau = (3 - 4)/2 = -\tfrac12$和$t = -1/(\tfrac12 + \sqrt{5}/2) = -(\sqrt5 - 1)/2 \approx -0.618$。接着$c \approx 0.851$和$s \approx -0.526$。
2. $J^{\mathsf T}AJ \approx \begin{bmatrix} 4.618 & 0 & 0.526 \\ 0 & 2.382 & 0.851 \\ 0.526 & 0.851 & 2 \end{bmatrix}$。旋转之前，$\operatorname{off}(A)^2 = 2(1^2 + 1^2) = 4$。旋转之后，$2(0.526^2 + 0.851^2) = 2(s^2 + c^2) = 2$，减少了$2a_{12}^2 = 2$。
3. 它是$-s \cdot a_{23} \approx 0.526$。这次旋转混合了第 1 行和第 2 行，而第 2 行在第 3 列有非零元素$a_{23} = 1$。这就是该方法需要很多轮扫掠的原因。
:::

::: solution exr:sym-cholesky-tridiagonal
1. 由@eq:pivot-minors，主元为$d_k = \det K_k / \det K_{k-1} = (k + 1)/k$，所以$l_{kk} = \sqrt{d_k} = \sqrt{(k + 1)/k}$。对列作归纳，$L$的第$k + 1$行在第$k$列之前全为 0：$a_{k+1,j}$在$j < k$时为 0，而@alg:cholesky第 5 步中的和含有零项。所以$l_{k+1,k} = a_{k+1,k}/l_{kk} = -\sqrt{k/(k + 1)}$，对角线以下的其他元素全为 0。
2. 该测试构建$K_{100}$，并将$L$中的每一项与公式进行比较。

```go file=examples/A1/chol/chol_test.go region=k100
n := 100
a := make(Matrix, n)
for i := range a {
    a[i] = make([]float64, n)
    a[i][i] = 2
    if i > 0 {
        a[i][i-1], a[i-1][i] = -1, -1
    }
}
l, err := Cholesky(a)
if err != nil {
    t.Fatal(err)
}
for i := range l {
    k := float64(i + 1) // rows and columns count from 1 in the text
    for j := range l[i] {
        want := 0.0
        switch {
        case j == i:
            want = math.Sqrt((k + 1) / k)
        case j == i-1:
            want = -math.Sqrt((k - 1) / k)
        }
        if !near(l[i][j], want, 1e-14) {
            t.Fatalf("L[%d][%d] = %v, want %v", i, j, l[i][j], want)
        }
    }
}
```

在程序从 0 开始计数的第$i$行，文中是$k = i + 1$，对角线左侧的元素是$l_{k,k-1} = -\sqrt{(k - 1)/k}$。测试通过：舍入使这些元素只变化了几个最低有效单位。
:::

::: solution exr:sym-ata
1. $\mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = (A\mathbf{x}) \cdot (A\mathbf{x}) = |A\mathbf{x}|^2 \ge 0$，以及 $A^{\mathsf T}A$是对称的。
2. 能量$|A\mathbf{x}|^2$恰好在$A\mathbf{x} = \mathbf{0}$时等于 0。所以它对每个$\mathbf{x} \neq \mathbf{0}$都为正，当且仅当$A$的零空间为$\{\mathbf{0}\}$，也就是$A$的各列线性无关。
3. 在第 2 部分中把$A$换成$A^{\mathsf T}$，可知$AA^{\mathsf T}$正定当且仅当$A$的各行线性无关。两者都正定，当且仅当秩同时为$n$和$m$，也就是说，当且仅当$m = n$。
:::

::: solution exr:sym-sum-pd
1. $\mathbf{x}^{\mathsf T}(A + B)\mathbf{x} = \mathbf{x}^{\mathsf T}A\mathbf{x} + \mathbf{x}^{\mathsf T}B\mathbf{x} > 0$对于$\mathbf{x} \neq \mathbf{0}$。
2. $A^{-1}$是对称的。如果$A = Q\Lambda Q^{\mathsf T}$，则$A^{-1} = Q\Lambda^{-1}Q^{\mathsf T}$，其正特征值为$1/\lambda_k$。
3. $C^{\mathsf T}AC$是对称矩阵，且$\mathbf{x}^{\mathsf T}C^{\mathsf T}AC\mathbf{x} = (C\mathbf{x})^{\mathsf T}A(C\mathbf{x})$。只要$C\mathbf{x} \neq \mathbf{0}$，它就为正，所以它对所有$\mathbf{x} \neq \mathbf{0}$都为正，当且仅当$C$的各列线性无关。
4. 不是：$AB = \begin{bmatrix} 2 & 1 \\ 4 & 4 \end{bmatrix}$不是对称矩阵，所以它不是正定矩阵。不过它的特征值$3 \pm \sqrt5$是正数。这总是成立的：设$S$为@exr:sym-square-root中满足$S^2 = A$的正定矩阵。则$S^{-1}(AB)S = SBS$，由第 3 部分可知它是正定矩阵，所以$AB$具有$SBS$的正特征值。
:::

::: solution exr:sym-square-root
存在性：若$A = Q\Lambda Q^{\mathsf T}$，则$B = Q\sqrt\Lambda Q^{\mathsf T}$是半正定矩阵，且$B^2 = A$。

唯一性：设$C$是半正定的，且$C^2 = A$。把它写成$C = \sum_k \mu_k\mathbf{p}_k\mathbf{p}_k^{\mathsf T}$，其中$\mu_k \ge 0$。则$A\mathbf{p}_k = C^2\mathbf{p}_k = \mu_k^2\mathbf{p}_k$。所以每个$\mathbf{p}_k$都在$A$的属于$\lambda = \mu_k^2$的特征子空间中，并且$C\mathbf{p}_k = \sqrt\lambda\,\mathbf{p}_k$，因为$\mu_k \ge 0$。位于$A$的同一个特征子空间中的向量$\mathbf{p}_k$张成这个子空间，因为它们标准正交，而$A$的特征子空间合起来构成$\mathbb{R}^n$。所以，在$A$的属于$\lambda$的每个特征子空间上，矩阵$C$的作用是乘以$\sqrt\lambda$。对$B$也一样，所以$B$和$C$在$\mathbb{R}^n$的一组基上取值相同，从而$B = C$。
:::

::: solution exr:sym-courant-fischer
设$V$的维数为$k$，设$W$是由$\mathbf{q}_k, \dots, \mathbf{q}_n$张成的空间，维数为$n - k + 1$。维数之和为$n + 1$，所以$V \cap W$中含有向量$\mathbf{x} \neq \mathbf{0}$。在特征向量构成的基下，$\mathbf{x} = c_k\mathbf{q}_k + \dots + c_n\mathbf{q}_n$，并且
$$ R(\mathbf{x}) = \frac{\lambda_kc_k^2 + \dots + \lambda_nc_n^2}{c_k^2 + \dots + c_n^2} \le \lambda_k . $$
所以$R$在$V$上的最小值至多为$\lambda_k$。对于由$\mathbf{q}_1, \dots, \mathbf{q}_k$张成的$V$，同样的计算给出$V$上的$R(\mathbf{x}) \ge \lambda_k$，且在$\mathbf{q}_k$处取等号。所以所有$V$上的最大值为$\lambda_k$。

对于扰动，设$\rho$是$E$中最大的$|\lambda|$。由@thm:rayleigh，$|\mathbf{x}^{\mathsf T}E\mathbf{x}| \le \rho\,\mathbf{x}^{\mathsf T}\mathbf{x}$，所以在每个$\mathbf{x}$处，$A + E$的瑞利商至多为$A$的瑞利商加$\rho$。先对$V$取最小值，再对$V$取最大值：$\lambda_k(A + E) \le \lambda_k(A) + \rho$。对$A = (A + E) + (-E)$作同样的论证，得到$\lambda_k(A) \le \lambda_k(A + E) + \rho$。
:::

::: solution exr:sym-sylvester-semidefinite
1. 设$P$为$n \times k$矩阵，其列向量为$\mathbf{e}_{i_1}, \dots, \mathbf{e}_{i_k}$。子矩阵是$P^{\mathsf T}AP$，且$\mathbf{y}^{\mathsf T}P^{\mathsf T}AP\mathbf{y} = (P\mathbf{y})^{\mathsf T}A(P\mathbf{y}) \ge 0$。因此，该子矩阵是半正定的，其特征值至少为0，其行列式（即特征值的乘积）也至少为0。
2. $A = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & -1 \end{bmatrix}$的顺序主子式为$0, 0, 0$，$\mathbf{e}_3$的能量为$-1$。第 3 行第 3 列的主子式为$-1$。
3. 设所有主子式都至少为 0。则每个$E_k \ge 0$，所以对每个$t > 0$都有$\det(tI + A) \ge t^n > 0$。如果$A$有特征值$\lambda < 0$，则由$t = -\lambda > 0$会得到$\det(tI + A) = \det(A - \lambda I) = 0$。所以所有特征值都至少为 0，$A$是半正定矩阵。
:::

::: hint exr:sym-real-condition
求 $1 + \sqrt{ab}$ 和 $1 - \sqrt{ab}$ 的特征向量，并取它们的点积。单独处理情况 $ab = 0$。
:::

::: hint exr:sym-five-tests
看$A$的元素：元素$(i, j)$是$i$和$j$中较小的那个。试一个非零元素全为 1 的三角矩阵$R$。
:::

::: hint exr:sym-skew
像@thm:symmetric-real-eigenvalues第 1 部分的证明那样，把$z = \bar{\mathbf{x}}^{\mathsf T}A\mathbf{x}$与它的共轭作比较。
:::

::: hint exr:sym-jacobi-rotation
只有第 1、2 行和第 1、2 列改变。$AJ$的第 3 列就是$A$的第 3 列，然后$J^{\mathsf T}(AJ)$的第 1 行等于$c$乘第 1 行减去$s$乘第 2 行。
:::

::: hint exr:sym-cholesky-tridiagonal
第 1 部分：对$j$作归纳，证明$L$的第$j$列只在第$j$行和第$j + 1$行有非零元素。第 2 部分：程序包中已经有辅助函数`near`用于比较。
:::

::: hint exr:sym-ata
$A^{\mathsf T}A$在$\mathbf{x}$处的能量，是其中一个向量的长度平方。
:::

::: hint exr:sym-sum-pd
第4部分：计算乘积，再观察它的转置。
:::

::: hint exr:sym-square-root
把第二个根记作$C = \sum_k \mu_k\mathbf{p}_k\mathbf{p}_k^{\mathsf T}$，再看$A = C^2$如何作用于每个$\mathbf{p}_k$。
:::

::: hint exr:sym-courant-fischer
在$\mathbb{R}^n$中，维度为$k$的子空间与维度为$n - k + 1$的子空间总是至少共享一个非零向量。把第二个子空间取为最后$n - k + 1$个特征向量张成的空间。
:::

::: hint exr:sym-sylvester-semidefinite
第一部分，一个主子矩阵是$P^{\mathsf T}AP$，对于一个矩阵$P$，其列是某些$\mathbf{e}_i$。第三部分，一个特征值$\lambda < 0$属于$A$，使$\det(tI + A)$在正$t$处为零。
:::
