---
title: 雷利商与雅可比方法
---

能量$\mathbf{x}^{\mathsf T}A\mathbf{x}$随$\mathbf{x}$的长度增长：把$\mathbf{x}$加倍，能量乘4。再除以长度的平方，剩下的只取决于$\mathbf{x}$的方向。

::: definition def:rayleigh-quotient (瑞利商)
对称矩阵$A$在向量$\mathbf{x} \neq \mathbf{0}$处的**瑞利商**是
$$ R(\mathbf{x}) = \frac{\mathbf{x}^{\mathsf T}A\mathbf{x}}{\mathbf{x}^{\mathsf T}\mathbf{x}} . $$
:::

在特征向量处，$A\mathbf{q} = \lambda\mathbf{q}$给出$R(\mathbf{q}) = \lambda\,\mathbf{q}^{\mathsf T}\mathbf{q}/\mathbf{q}^{\mathsf T}\mathbf{q} = \lambda$。在特征向量之间，$R$取特征值之间的值。

::: theorem thm:rayleigh (瑞利)
设$A$对称，特征值为$\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$，对应的正交单位特征向量为$\mathbf{q}_1, \dots, \mathbf{q}_n$。对每个$\mathbf{x} \neq \mathbf{0}$，
$$ \lambda_n \le R(\mathbf{x}) \le \lambda_1 . $$
最大值$\lambda_1$出现在$\mathbf{x} = \mathbf{q}_1$，最小值$\lambda_n$出现在$\mathbf{x} = \mathbf{q}_n$。
:::

::: proof
令$\mathbf{y} = Q^{\mathsf T}\mathbf{x}$，由@cor:principal-axes，有$\mathbf{x}^{\mathsf T}A\mathbf{x} = \sum_k \lambda_ky_k^2$；又因$Q$保持长度，有$\mathbf{x}^{\mathsf T}\mathbf{x} = \mathbf{y}^{\mathsf T}\mathbf{y} = \sum_k y_k^2$。所以
$$ R(\mathbf{x}) = \frac{\lambda_1y_1^2 + \dots + \lambda_ny_n^2}{y_1^2 + \dots + y_n^2} , $$
这是特征值的加权平均，权重是$y_k^2 \ge 0$，且不全为0。平均值介于被平均的数的最小值和最大值之间。在$\mathbf{x} = \mathbf{q}_1$时，向量$\mathbf{y}$是$\mathbf{e}_1$，且$R = \lambda_1$；在$\mathbf{q}_n$时，$R = \lambda_n$。
:::

::: lean thm:rayleigh
:::

该定理将最大的特征值转化为一个最大问题的解：$\lambda_1$是单位向量的最大能量。在单位球面上，$R$就是能量本身。@fig:rayleigh-sphere通过$R$对球面进行着色，针对$A = \operatorname{diag}(3, 2, 1)$。最暗的点是$\pm\mathbf{e}_1$，最亮的点是$\pm\mathbf{e}_3$。在$\mathbf{e}_2$处，商既不是最大值也不是最小值：它趋向于$\mathbf{e}_1$，又趋向于$\mathbf{e}_3$。中间的特征值是一个鞍点值，而@exr:sym-courant-fischer展示了如何通过同时达到最大值和最小值来实现它。

::: figure fig:rayleigh-sphere {fig=a1-rayleigh-sphere width=0.5}
$A = \operatorname{diag}(3, 2, 1)$在单位球面上的雷利商$3x^2 + 2y^2 + z^2$，值越大颜色越深。它在特征向量$\mathbf{e}_1$处最大，在$\mathbf{e}_3$处最小，在$\mathbf{e}_2$处为鞍点。
:::

定理给出了没有特征向量的情况下特征值的界限。任意一个向量都能给出$\lambda_1$的下界和$\lambda_n$的上界。对于矩阵$K$的@ex:sym-second-difference，$\mathbf{x} = (1, 1, 1)$给出$R = (2 + 2 + 2 - 2 - 2)/3 = \tfrac23$，所以$\lambda_3 \le 0.667$，而真实值是$2 - \sqrt2 \approx 0.586$。对角元素就是值$R(\mathbf{e}_i) = a_{ii}$，因此每一个对角元素介于$\lambda_n$和$\lambda_1$之间。

即使向量很粗糙，商也是很好的估计。设$\mathbf{x} = \mathbf{q}_1 + \varepsilon\mathbf{w}$，其中单位向量$\mathbf{w}$与$\mathbf{q}_1$正交。因交叉项为$2\varepsilon\,\mathbf{w}^{\mathsf T}A\mathbf{q}_1 = 2\varepsilon\lambda_1\,\mathbf{w} \cdot \mathbf{q}_1 = 0$，且有$\mathbf{x}^{\mathsf T}\mathbf{x} = 1 + \varepsilon^2$，所以$\mathbf{x}^{\mathsf T}A\mathbf{x} = \lambda_1 + \varepsilon^2\mathbf{w}^{\mathsf T}A\mathbf{w}$。于是
$$ R(\mathbf{x}) - \lambda_1 = \frac{\varepsilon^2\,(R(\mathbf{w}) - \lambda_1)}{1 + \varepsilon^2} . $$
向量中误差为$\varepsilon$，特征值的误差是$\varepsilon^2$阶：向量准确到3位，特征值就准确到约6位。

## 雅可比方法

1846年，雅可比用一系列旋转，计算了来自行星轨道的对称矩阵的特征值[@jacobi1846]。每次旋转作用于两个坐标构成的平面$p < q$，使元素$a_{pq}$变为零。旋转矩阵$J$除四个元素外都是单位矩阵的元素，
$$ j_{pp} = j_{qq} = c , \qquad j_{pq} = s , \qquad j_{qp} = -s , \qquad c^2 + s^2 = 1 , $$
该方法将$A$替换为$J^{\mathsf T}AJ$，后者具有相同的特征值且仍是对称矩阵。位置$(p, q)$的新元素为$cs(a_{pp} - a_{qq}) + (c^2 - s^2)a_{pq}$。除以$c^2a_{pq}$，并写出$t = s/c$和$\tau = (a_{qq} - a_{pp})/(2a_{pq})$。当该元素为零时
$$ t^2 + 2\tau t - 1 = 0 , \qquad t = \frac{\operatorname{sign}\tau}{|\tau| + \sqrt{\tau^2 + 1}} , $$ {#eq:jacobi-angle}
较小的根，使旋转的角度最多为$45^\circ$。然后$c = 1/\sqrt{t^2 + 1}$和$s = tc$。

设$\operatorname{off}(A)$为非对角元素平方和的平方根。一次旋转只改变第$p$和第$q$行与列。左上角的$2 \times 2$角块$\begin{bmatrix} a_{pp} & a_{pq} \\ a_{pq} & a_{qq} \end{bmatrix}$变成对角矩阵，特征值不变，所以由@eq:sym-sum-squares，它的对角元素平方和增加$2a_{pq}^2$。整个矩阵的平方和也不变，同样由@eq:sym-sum-squares，因为它的特征值不变。所以每次旋转都使$\operatorname{off}(A)^2$恰好减少$2a_{pq}^2$。后来的旋转会把一些零重新变成非零，但$\operatorname{off}(A)$在每一步都下降，并趋近于 0。对角元素趋近于特征值，旋转的乘积趋近于由特征向量组成的矩阵$Q$。

::: algorithm alg:jacobi-eigen (循环雅可比方法)
1. 设 $V = I$
2. 当 $\operatorname{off}(A)$ 大于容差时
3. | 对每一对$p < q$，逐行处理
4. | | 若$a_{pq} \neq 0$，按@eq:jacobi-angle求$c$和$s$
5. | | 将$A$替换为$J^{\mathsf T}AJ$，并将$V$替换为$VJ$
6. 返回$A$的对角线和$V$
:::

把所有数对过一遍叫一次扫除([sweep]{.idx})。Go中的旋转依次改变$A$的两列和两行，以及$V$的两列，而不构造$J$。约需$12n$次乘法。

```go file=examples/A1/jacobi/jacobi.go region=rotation
if a[p][q] == 0 {
    return
}
theta := (a[q][q] - a[p][p]) / (2 * a[p][q])
t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1)) // tan of the angle
if theta < 0 {
    t = -t
}
c := 1 / math.Sqrt(t*t+1)
s := t * c
for k := range a { // columns p and q of a J
    akp, akq := a[k][p], a[k][q]
    a[k][p], a[k][q] = c*akp-s*akq, s*akp+c*akq
}
for k := range a { // rows p and q of J^T (a J)
    apk, aqk := a[p][k], a[q][k]
    a[p][k], a[q][k] = c*apk-s*aqk, s*apk+c*aqk
}
a[p][q], a[q][p] = 0, 0 // zero in exact arithmetic
for k := range v {      // the eigenvectors collect the rotations
    vkp, vkq := v[k][p], v[k][q]
    v[k][p], v[k][q] = c*vkp-s*vkq, s*vkp+c*vkq
}
```

不断扫除，直到对角部分以外的元素相对矩阵的大小可以忽略：

```go file=examples/A1/jacobi/jacobi.go region=sweep
n := len(a0)
a := clone(a0)
v = make(Matrix, n)
for i := range v {
    v[i] = make([]float64, n)
    v[i][i] = 1
}
size := 0.0
for i := range a {
    for j := range a[i] {
        size += a[i][j] * a[i][j]
    }
}
size = math.Sqrt(size)
for sweeps = 0; sweeps < 30 && Off(a) > tol*size; sweeps++ {
    for p := 0; p < n-1; p++ { // one sweep: every pair p < q once
        for q := p + 1; q < n; q++ {
            rotate(a, v, p, q)
        }
    }
}
vals = make([]float64, n)
for i := range vals {
    vals[i] = a[i][i]
}
return vals, v, sweeps
```

对两个随机矩阵，@fig:jacobi-sweeps的变化服从$\operatorname{off}(A)$。前几遍扫描进展较慢。随后降得很快：非对角元素一旦变小，每遍扫描大约把它们的平方再取一次平方，所以正确数字的位数每遍扫描翻一番。程序包的测试检查了 50 阶随机对称矩阵是否满足$A = V\Lambda V^{\mathsf T}$和$V^{\mathsf T}V = I$；它需要 8 遍扫描，才能使$\operatorname{off}(A)$降到$A$大小的$10^{-15}$倍以下。

::: figure fig:jacobi-sweeps {fig=a1-jacobi-sweeps width=0.8}
循环雅可比方法每次扫除后$\operatorname{off}(A)/\operatorname{off}(A_0)$的$\log_{10}$，对10阶（虚线）和50阶（实线）随机对称矩阵。最后一个点之后，计算值恰为0，用点线箭头标出：对角部分以外剩下的元素在舍入中丢失。
:::

一次扫除约有$n^2/2$次旋转，约需$6n^3$次乘法，一个矩阵需要6到10次扫除。大型矩阵程序用更快的方法：先用正交步骤把$A$约化为三对角矩阵，再对它运行QR算法[@trefethenbau1997，第26至29讲]。雅可比方法仍在使用，因为编程简短，并行效果好：不同数对上的旋转可以同时进行。

::: check chk:sym-rayleigh
1. 计算$R(\mathbf{x})$在$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$中$\mathbf{x} = (1, 0)$、$(1, 1)$和$(1, -1)$处的值。哪些是特征值？
2. 用$\mathbf{x} = (1, 1, 1)$求@ex:sym-three-eigen中矩阵最大特征值的下界。它是最佳下界吗？
3. 对$\begin{bmatrix} 3 & 2 \\ 2 & 0 \end{bmatrix}$施加一次雅可比旋转。未计算$c$和$s$的情况下，结果是什么？
:::
