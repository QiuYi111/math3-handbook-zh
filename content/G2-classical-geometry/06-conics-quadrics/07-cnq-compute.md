---
title: 电脑绘制圆锥曲线
---

包 examples/G2/conic 用分数系数进行圆锥曲线计算，运算在 Go 的`math/big`中精确进行。一个圆锥曲线由$x^2$、$xy$、$y^2$、$x$、$y$和$1$的系数表示，所以程序把$xy$、$x$和$y$的系数减半，得到@def:cnq-conic-matrix的矩阵$\hat A$。这里精确分数很关键：行列式经过$0$时类型会改变，舍入误差可能把退化圆锥曲线推向任意一侧。

## 圆锥曲线的类型

根据@thm:cnq-affine-classification，二次曲线的类型由两个符号差给出。程序用对称消元法求出一个符号差：先用行变换把矩阵化为对角形，每次行变换后紧接着对列做同样的变换，因此每个新矩阵都与上一个矩阵合同。假设尚未用到的那些行中，某个对角元$a_{pp}$不为$0$。那么用它所在的行和列$p$去消去其他行和列（从其他行和列中减去它们的适当倍数），并计入$a_{pp}$的符号。如果这些对角元全为$0$，但存在$a_{ij} \ne 0$，就先给第$i$行和列加上第$j$行和列。新的对角元是$a_{ii} + 2 a_{ij} + a_{jj} = 2 a_{ij} \ne 0$。当剩下的元素全为$0$时，计数就完成了。

::: algorithm alg:cnq-classify (圆锥曲线的仿射类型)
1. 形成$A$和$\hat A$；若$A = 0$，停止：$q$不是圆锥曲线
2. 计算 $(n_+, n_-)$ 的 $A$ 和 $(\hat n_+, \hat n_-)$ 的 $\hat A$ 的签名
3. 如果$n_- > n_+$，或者$n_- = n_+$和$\hat n_- > \hat n_+$，就交换$n_+$与$n_-$，再交换$\hat n_+$与$\hat n_-$；这会把$q$换成$-q$
4. 在@thm:cnq-affine-classification的表格中，返回具有此签名对的类型。
:::

该包的函数`Classify`执行这些步骤，并以定理中的表格作为从签名对到类型的映射。

## 过五个点的圆锥曲线

由@thm:cnq-five-points的证明知，经过$P_1, \dots, P_5$的圆锥曲线是六个未知数、五个线性方程组的非零解。程序把以$(x_i^2, x_i y_i, y_i^2, x_i, y_i, 1)$为行的$5 \times 6$矩阵化为简化行阶梯形。若它有五个主元，则恰好一列$f$没有主元。把第$f$列的未知数设为$1$，即可确定其余未知数。

::: algorithm alg:cnq-five-points (过五个点的圆锥曲线)
1. 用行$(x_i^2, \ x_i y_i, \ y_i^2, \ x_i, \ y_i, \ 1)$构造$5 \times 6$矩阵
2. 将其化为简化行阶梯形；若主元少于五个，则停止：这些点在多于一条圆锥曲线上。
3. 设$f$为无主元的列；设$c_f \gets 1$，并对每行$r$的主元列$k$设$c_k \gets -m_{r f}$
4. 返回 $c_1 x^2 + c_2 xy + c_3 y^2 + c_4 x + c_5 y + c_6$
:::

```go file=examples/G2/conic/conic.go region=fivepoints
// FivePoints returns the conic through five points. It fails when the
// conditions do not fix the conic up to a factor, that is when four of the
// points lie on a line.
func FivePoints(p [5]Point) (Conic, error) {
    m := make([][]*big.Rat, 5)
    for i, v := range p {
        m[i] = []*big.Rat{mul(v.X, v.X), mul(v.X, v.Y), mul(v.Y, v.Y), v.X, v.Y, R(1, 1)}
    }
    pivots := reduce(m)
    if len(pivots) < 5 {
        return Conic{}, errors.New("the five points lie on more than one conic")
    }
    free := 5
    for k, col := range pivots {
        if col != k {
            free = k
            break
        }
    }
    // The null vector has the entry 1 at the free column and -m[r][free]
    // at the pivot column of row r.
    c := make([]*big.Rat, 6)
    for k := range c {
        c[k] = R(0, 1)
    }
    c[free] = R(1, 1)
    for r, col := range pivots {
        c[col] = new(big.Rat).Neg(m[r][free])
    }
    return Conic{c[0], c[1], c[2], c[3], c[4], c[5]}, nil
}
```

由@thm:cnq-five-points及其后的注记可知，当且仅当五个不同点中任意四点都不共线时，其零空间的维数为$1$。函数`reduce`是使用精确主元的高斯-约旦消元法。对@ex:cnq-five-points中的点，它返回二次曲线$11 x^2 + 10 xy + 11 y^2 - 35 x - 35 y$的$1/11$倍，而`Classify`称其为椭圆。

## 一条直线与二次曲线

在直线$P + t v$上，二次曲线化为$q(P + t v) = \alpha t^2 + 2 \beta t + \gamma$，其中$\alpha = \hat v^{\mathsf T} \hat A \hat v$，$\beta = \hat P^{\mathsf T} \hat A \hat v$，$\gamma = q(P)$，且$\hat v = (v_1, v_2, 0)$。这就是对不一定在二次曲线上的点$P$而言的@eq:cnq-restrict。若$\alpha \ne 0$，则直线与二次曲线有两个、一个或没有公共点，分别取决于$\beta^2 - \alpha \gamma$为正、为零或为负。若$\alpha = 0$，则方向$v$是二次曲线的渐近方向；当$\beta \ne 0$时，直线与二次曲线有一个公共点；当$\beta = 0 \ne \gamma$时，直线与二次曲线无公共点；当$\alpha = \beta = \gamma = 0$时，直线落在二次曲线上。

函数`Meets`返回这个计数；若直线在二次曲线内，则返回$-1$。与抛物线轴平行的直线，或与双曲线渐近线平行的直线，都有$\alpha = 0$。由@def:cnq-tangent可知，具有$\beta^2 = \alpha \gamma$的直线是切线。@exr:cnq-compute-five在随机点上运行程序。

::: check chk:cnq-compute
1. 手动对$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$进行符号计数，即$xy - 1$的矩阵$A$。
2. @alg:cnq-classify对$q = -x^2 - y^2 + 1$返回什么类型？
3. 求抛物线$x^2 - y$与过点$(0, 1)$、方向为$(1, 0)$的直线所对应的$\alpha$、$\beta$、$\gamma$。它们有多少个公共点？
:::
