---
title: 弗雷德霍姆方程
---

本节对每个$\lambda$求解开篇的方程，然后求解核为有限个乘积之和的方程。解答已显示出全章的规律。N3 第8.3节只对小$|\lambda|$求解了方程，并预告将用弗雷德霍姆理论研究其他值。第9.5节对每个连续核兑现了这一预告。

## 核 xy

设$A$为以$x y$为核的算子，定义在$C[0, 1]$或$L^2[0, 1]$上：
$$ (A f)(x) = x \int_0^1 y \, f(y) \, dy . $$
它的值域是由$x$的倍数组成的直线。对给定的$g$，我们求解$f - \lambda A f = g$。令$c = \int_0^1 y f(y) \, dy$。则每个解都有形式$f = g + \lambda c x$。将其乘以$y$再积分。由于$\int_0^1 y^2 \, dy = \frac13$，
$$ c = \int_0^1 y \, g(y) \, dy + \frac{\lambda c}{3} , \qquad \text{so} \qquad \Big( 1 - \frac{\lambda}{3} \Big) c = \int_0^1 y \, g(y) \, dy . $$
反之，每一个解这个标量方程的$c$都给出解$f = g + \lambda c x$。有两种情况发生。

1. 若$\lambda \ne 3$，则$c$唯一，且对每个$g$方程恰有一个解。对于$g = 1$，有$\int_0^1 y \, dy = \frac12$，所以$c = \frac{3}{2 (3 - \lambda)}$，它是@ex:cmap-fredholm的解。
2. 若$\lambda = 3$，标量方程成为$0 = \int_0^1 y \, g(y) \, dy$。若此式不成立，则无解。对于$g = 1$，它不成立，因为$\int_0^1 y \, dy = \frac12$。若成立，则每个$c$都可行，解$g + 3 c x$构成一条直线。齐次方程$f = 3 A f$有非零解$c x$。

在情形2中，对$g$的条件是：$g$在$L^2[0, 1]$中与$x$正交，即齐次方程的解。核$x y$是对称的。若核$k(x, y)$不对称，第9.5节表明条件要用转置核$k(y, x)$。

## 有限秩核

同样的方法适用于每个形如
$$ k(x, y) = \sum_{i=1}^m a_i(x) \, b_i(y) $$
其中$a_i$和$b_i$是$[0, 1]$上的连续函数。这样的核称为退化核。设$T$为其积分算子。若$f$是$f - \lambda T f = g$的解，令$c_i = \int_0^1 b_i(y) f(y) \, dy$。则$f = g + \lambda \sum_j c_j a_j$。乘以$b_i$并积分，得到线性方程组
$$ c_i - \lambda \sum_{j=1}^m \Big( \int_0^1 b_i a_j \Big) c_j = \int_0^1 b_i \, g \qquad (i = 1, \dots, m) . $$
设矩阵$B_{ij} = \int_0^1 b_i a_j$，方程组为$(I - \lambda B) c = r$，其中$r_i = \int_0^1 b_i g$。若$\det(I - \lambda B) \ne 0$，则对每个$g$恰有一解。$\det(I - \lambda B)$的零点至多有$m$个，对应$\lambda$的取值。对核$x y$，有$m = 1$和$\det(I - \lambda B) = 1 - \frac{\lambda}{3}$。

::: algorithm alg:fred-degenerate (具有退化核的方程)
1. 其中λ = $\lambda$，$a_1, \dots, a_m$、$b_1, \dots, b_m$和$g$是$[0, 1]$上给定的函数，并给定求积规则，其节点为$t_q$，权重为$w_q$
2. 对于$i, j = 1, \dots, m$，设$B_{ij} = \sum_q w_q \, b_i(t_q) \, a_j(t_q)$和$r_i = \sum_q w_q \, b_i(t_q) \, g(t_q)$。
3. 求解$(I - \lambda B) c = r$；若矩阵奇异，则报告之
4. 返回 $f = g + \lambda \sum_j c_j a_j$
:::

```go file=examples/N7/fredholm/fredholm.go region=degenerate
m := len(a)
r := Gauss(q)
mat := make([][]float64, m)
rhs := make([]float64, m)
for i := range m {
    mat[i] = make([]float64, m)
    for j := range m {
        s := 0.0
        for t, x := range r.X {
            s += r.W[t] * b[i](x) * a[j](x)
        }
        mat[i][j] = -lambda * s
    }
    mat[i][i] += 1
    for t, x := range r.X {
        rhs[i] += r.W[t] * b[i](x) * g(x)
    }
}
c, err := solve(mat, rhs)
if err != nil {
    return nil, err
}
f := func(x float64) float64 {
    s := g(x)
    for i := range m {
        s += lambda * c[i] * a[i](x)
    }
    return s
}
```

Go 代码使用$q$节点的高斯求积规则，对次数不超过$2q - 1$的多项式精确。对于$a_1(x) = b_1(x) = x$、$g = 1$和$\lambda = 2$，它给出$B_{11} = \frac13$、$r_1 = \frac12$和$c_1 = \frac32$，因此$f(x) = 1 + 3 x$。对于$\lambda = 3$，它报告矩阵奇异。

## 本章安排

退化核对应的算子值域有限维，线性代数即可解决一切。核$K$和$V$不是退化核。第9.2节表明，它们的算子是有限维值域算子的极限。这类极限是紧算子；第9.3至9.6节证明，对每个紧算子，上面两种情况是仅有的可能。第9.7和9.8节进一步讨论带紧算子的线性方程之外的问题。

::: check chk:fred-examples
1. 求方程$f - \lambda A f = x$的解，其中$\lambda \ne 3$。
2. 对于$\lambda = 3$，$f - 3 A f = x^2 - \frac12$是否有解？若有，求出所有解。
3. 求核$k(x, y) = 1 + x y$的矩阵$B$，使用$a_1 = b_1 = 1$和$a_2(x) = b_2(x) = x$。
:::
