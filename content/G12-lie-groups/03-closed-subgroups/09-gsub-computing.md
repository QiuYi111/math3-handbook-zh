---
title: 计算
---

本节计算轨道的维数，以及极分解的两个因子。

## 轨道的维数

设$G$在$\mathbb{R}^n$上线性作用，并设$\mathfrak{g}$的一组基中的元素按$n \times n$矩阵$X_1, \dots, X_d$作用。由@prop:gsub-orbit的第1部分，$v$的轨道的维数等于$X_1v, \dots, X_dv$的张成空间的维数。因此，它是一个矩阵的秩。

::: algorithm alg:gsub-orbit-dimension (轨道的维数)
输入：有理$n \times n$矩阵$X_1, \dots, X_d$，$\mathfrak{g}$的一组基的作用，以及$v \in \mathbb{Q}^n$。输出：$\dim Gv$。

1. 计算向量 $X_1v, \dots, X_dv$。
2. 将它们作为$d \times n$矩阵的行写出，并通过在$\mathbb{Q}$上做行化简求出它的秩。
3. 返回秩。
:::

第一章的程序包中含有行化简。秩等于$n$减去零空间的维数。

```go file=examples/G12/subgroups/orbit.go region=orbit
func OrbitDimension(xs []Matrix, v []*big.Rat) int {
    rows := liealgebra.New(len(xs), len(v))
    for i, x := range xs {
        for r := range v {
            for c := range v {
                p := new(big.Rat).Mul(x[r][c], v[c])
                rows[i][r].Add(rows[i][r], p)
            }
        }
    }
    return len(v) - len(liealgebra.NullSpace(rows, len(v)))
}
```

::: example ex:gsub-binary-cubics (二元三次形式)
$SL(2, \mathbb{R})$通过变量的线性变换作用于形式$ax^3 + bx^2y + cxy^2 + dy^3$构成的空间，其维数为$4$。忽略符号，李代数通过$y\partial_x$、$x\partial_y$和$x\partial_x - y\partial_y$作用。对于$f = x^3$，这给出$3x^2y$、$0$和$3x^3$，因此轨道的维数为$2$。对于$x^2y$，我们得到$2xy^2$、$x^3$和$x^2y$，维数为$3$。对于$x^3 + y^3$，维数也是$3$。没有轨道的维数为$4$，因为$\dim SL(2, \mathbb{R}) = 3$。
:::

## 极因子

A2 通过牛顿迭代法计算可逆矩阵$A$的酉因子。
$$ X_0 = A , \qquad X_{k+1} = \tfrac12\big( X_k + (X_k^*)^{-1} \big) , $$ {#eq:gsub-newton}
并简要说明其收敛原因（@alg:spec-polar-newton）。在这里我们找出精确的误差，并给出停止迭代的判据。设$s_1, \dots, s_n > 0$为$A$的奇异值。对于矩阵$M$，令$\lVert M \rVert$为其算子范数。

::: proposition prop:gsub-newton (牛顿迭代的误差) {lean="none: the statement uses the polar decomposition of a matrix, which Mathlib does not have"}
设$A$是可逆的复$n \times n$矩阵，且$A = UP$，其中$U$是酉矩阵，$P$是正定矩阵。则$X_k$中所有@eq:gsub-newton都可逆，且$X_k \to U$。取$\tau = \max_i |s_i - 1|/(s_i + 1) < 1$，
$$ \lVert X_k - U \rVert = \frac{2\tau^{2^k}}{1 - \tau^{2^k}} \quad (k \ge 1) , \qquad \lVert X_{k+1} - U \rVert \le \lVert X_{k+1} - X_k \rVert^2 \quad (k \ge 0) . $$ {#eq:gsub-newton-error}
:::

::: proof
写成$P = V\operatorname{diag}(s_1, \dots, s_n)V^{-1}$，其中$V$是酉矩阵。若$X_k = UV\operatorname{diag}(s_i^{(k)})V^{-1}$且$s_i^{(k)} > 0$，则$(X_k^*)^{-1} = UV\operatorname{diag}(1/s_i^{(k)})V^{-1}$。因此$X_{k+1}$具有相同的形式，
$$ s_i^{(k+1)} = \frac12\Big( s_i^{(k)} + \frac{1}{s_i^{(k)}} \Big) > 0 . $$
因此所有$X_k$都是可逆的。令$t_i^{(k)} = (s_i^{(k)} - 1)/(s_i^{(k)} + 1)$。则$|t_i^{(k)}| < 1$，且$s_i^{(k+1)}$的公式给出$t_i^{(k+1)} = (t_i^{(k)})^2$。所以$t_i^{(k)} = (t_i^{(0)})^{2^k} \to 0$。由于$U$和$V$是酉矩阵，$\lVert X_k - U \rVert = \max_i |s_i^{(k)} - 1|$，且$s - 1 = 2t/(1 - t)$。对于$k \ge 1$，所有$t_i^{(k)}$都至少为$0$。函数$2t/(1 - t)$在$[0, 1)$上递增，由此得到第一个公式。

对于第二个情况，设$s > 0$为$s_i^{(k)}$和$s' = \frac12(s + 1/s)$之一。则$s' - 1 = (s - 1)^2/(2s)$且$s - s' = (s - 1)(s + 1)/(2s)$。所以
$$ s' - 1 = (s - s')^2 \, \frac{2s}{(s + 1)^2} \le \tfrac12(s - s')^2 , $$
因为$4s \le (s + 1)^2$。对$i$取最大值。
:::

正确数字位数在每一步中翻倍，只要$\tau^{2^k}$足够小。若某步使矩阵改变$10^{-8}$，则新误差在精确算术下小于$10^{-16}$。若$A$不可逆，则$X_1$不存在。程序在遇到主元$0$时会返回错误，但舍入误差可能掩盖一个奇异矩阵。

::: algorithm alg:gsub-polar (在群中的极分解)
输入：如@thm:gsub-polar所述的群$G$中的一个元素$A$，以及容差$\delta > 0$。输出：$k \in K$和$P = e^X$的近似值，满足$A = ke^X$。

1. 令$Y = A$。
2. 计算$Y' = \frac12(Y + (Y^*)^{-1})$，令$c$为$Y' - Y$的弗罗贝尼乌斯范数。令$Y = Y'$。
3. 如果 $c > \delta$，则重复步骤 2。
4. 返回$k = Y$和$P = k^*A$。
:::

弗罗贝尼乌斯范数不小于算子范数，因此该检验偏于安全。矩阵$X$是$P$的对数，由$P$的特征值得到。由@thm:gsub-polar，极限$k$属于$K$。迭代序列$X_1, X_2, \dots$不一定属于$G$。

```go file=examples/G12/subgroups/polar.go region=polar
func Polar(a Mat, tol float64) (Mat, int, error) {
    x := a
    for k := 1; k <= 100; k++ {
        y, err := step(x)
        if err != nil {
            return nil, k, err
        }
        if y.Dist(x) <= tol {
            return y, k, nil
        }
        x = y
    }
    return nil, 100, ErrSlow
}

func step(x Mat) (Mat, error) {
    inv, err := x.Inverse()
    if err != nil {
        return nil, err
    }
    y := inv.Star()
    for i := range y {
        for j := range y {
            y[i][j] = (x[i][j] + y[i][j]) / 2
        }
    }
    return y, nil
}
```

::: example ex:gsub-polar-shear (五步)
设$A = \begin{pmatrix} 2 & 1 \\ 0 & 1 \end{pmatrix}$。矩阵$\begin{pmatrix} 3 & 1 \\ -1 & 3 \end{pmatrix}/\sqrt{10}$是旋转$k$，且$P = k^{\mathsf{T}}A = \begin{pmatrix} 6 & 2 \\ 2 & 4 \end{pmatrix}/\sqrt{10}$是正定的。因此这两个就是两个因子，且
$$ k \approx \begin{pmatrix} 0.9487 & 0.3162 \\ -0.3162 & 0.9487 \end{pmatrix} . $$
奇异值为$(\sqrt{10} \pm \sqrt 2)/2$，即$2.2882$和$0.8740$。因此$\tau = 0.39177$，而@eq:gsub-newton-error给出误差

| $k$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- |
| $\lVert X_k - U \rVert$ | $0.3626$ | $0.0483$ | $1.11 \cdot 10^{-3}$ | $6.16 \cdot 10^{-7}$ | $1.90 \cdot 10^{-13}$ |

五步得到的因式误差小于 $10^{-12}$。
:::

测试将该程序与奇异值分解进行比较，对象是1000个随机的实矩阵和复矩阵，尺寸从$1$到$6$，且满足$s_{\max} \le 100 \, s_{\min}$。两个酉因子在$10^{-12}$范围内一致。

::: check chk:gsub-computing
1. 对于$G = SO(3)$在$\mathbb{R}^3$和$v \ne 0$上的作用，从向量$X_iv$求$\dim Gv$。
2. 如果$A$是幺正矩阵，迭代会如何进行？
3. 设$A = aI$且$a > 0$。求$X_1$，并在$k = 1$处检验@eq:gsub-newton-error的第一个公式。
:::
