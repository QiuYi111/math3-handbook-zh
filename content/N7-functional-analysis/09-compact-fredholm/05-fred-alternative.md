---
title: Fredholm 二择一
---

对方阵而言，由秩-零化度定理，单射与满射是同一性质。在无限维中这不再成立：右移算子是单射但不是满射，左移算子是满射但不是单射。本节证明：对$z - T$，当$T$是紧算子且$z \ne 0$时，这两个性质又一致了。@fig:fred-alternative展示了这两种情形。

::: figure fig:fred-alternative {fig=n7-fred-alternative width=0.95}
$z - T$的 Fredholm 二择一的两种情形。左图：核是$\{0\}$，且$z - T$将$X$映满$X$。右图：核的维数为$n \ge 1$，值域是余维数为$n$的闭子空间。在值域上为零的泛函构成$z - T'$的核。
:::

::: theorem thm:fred-alternative (Fredholm 选代定理)
设$X$为巴拿赫空间，设$T \in B(X)$为紧集，且设$z \in \mathbb{K}$满足$z \ne 0$。

1. $z - T$是单射当且仅当它是满射。此时它的逆是有界的。
2. $\dim \ker(z - T) = \dim \ker(z - T')$，这个数是有限的。
:::

::: lean thm:fred-alternative
:::

这就是 **Fredholm 二择一**：要么对每个$y$，方程$(z - T) x = y$恰有一个解；要么齐次方程$(z - T) x = 0$有非零解。

::: proof
取$z = 1$，并使用第9.4节中的链$N_k$和$R_k$。

1. 设$I - T$是单射，并假设$R_1 \ne X$成立。每个幂$(I - T)^k$都是单射。它将$X$映满$R_k$，将$R_1$映满$R_{k+1}$。由$R_1 \ne X$，对每个$k$都得$R_{k+1} \ne R_k$，这与@prop:fred-chains矛盾。反之，设$I - T$是满射，并假设$x_1 \ne 0$属于$N_1$。由于$I - T$的每个幂都是满射，存在$x_k$使$(I - T)^{k-1} x_k = x_1$。于是$x_k \in N_k$，且$x_k \notin N_{k-1}$，所以核链永不终止，这再次与@prop:fred-chains矛盾。由@thm:omap-bounded-inverse，逆是有界的。
2. 由@thm:fred-schauder可知，$T'$在Banach空间$X^*$上是紧的。因此，由@thm:fred-riesz可知$n = \dim \ker(I - T)$和$m = \dim \ker(I - T')$都是有限的。假设$n < m$。设$x_1, \dots, x_n$为$\ker(I - T)$的一组基，取$f_1, \dots, f_n \in X^*$，当$i = j$时令$f_i(x_j) = 1$，其余情形令$0$（@prop:hahn-finite-complemented）。设$g_1, \dots, g_m$为$\ker(I - T')$的一组基。从$X$到$\mathbb{K}^m$的映射$y \mapsto (g_1(y), \dots, g_m(y))$是满射。否则，它的像包含在$\mathbb{K}^m$上非零线性泛函$(a_i) \mapsto \sum_i c_i a_i$的核中，于是有$\sum_i c_i g_i = 0$。因此存在$y_1, \dots, y_m$，当$i = j$时令$g_i(y_j) = 1$，其余情形令$0$。设
$$ T_1 x = T x + \sum_{i=1}^{n} f_i(x) \, y_i , $$
由@prop:fred-ideal可知，它是紧算子。设$x - T_1 x = 0$。则$(I - T) x = \sum_i f_i(x) y_i$。对$j \le n$，应用$g_j$。由于$g_j((I - T) x) = ((I - T') g_j)(x) = 0$，我们得到$f_j(x) = 0$。所以$(I - T) x = 0$，且$x = \sum_i f_i(x) x_i = 0$。由第1部分可知，$I - T_1$是满射，故对某个$x$有$(I - T_1) x = y_{n+1}$。应用$g_{n+1}$：左边给出$0 - \sum_{i \le n} f_i(x) g_{n+1}(y_i) = 0$，右边给出$1$。这一矛盾表明$m \le n$。

将上述结果应用于$X^*$上的紧算子$T'$：$\dim \ker(I - T'') \le m$。与@thm:fred-schauder证明中一样，自然嵌入$J$满足$T'' J = J T$，因此$J$把$\ker(I - T)$映到$\ker(I - T'')$中，并且是单射。所以$n \le m$。
:::

## 可解性

设$R$为$I - T$的值域。泛函$f$在$R$上恒为零，当且仅当对每个$x$有$f(x - T x) = 0$，即$f - T' f = 0$。因此，零化空间$R^0$是$\ker(I - T')$。

::: proposition prop:fred-solvability (可解性)
设$X$是巴拿赫空间，设$T \in B(X)$是紧的，且设$z \ne 0$。

1. 方程$(z - T) x = y$有解，当且仅当对每个满足$T' f = z f$的$f \in X^*$，都有$f(y) = 0$。
2. $z - T$的值域的余维数是$\dim \ker(z - T)$。
:::

::: proof
取$z = 1$。由@thm:fred-riesz可知，值域$R$是闭的。

1. 若$y \in R$，则对$f \in R^0$有$f(y) = 0$。若$y \notin R$，则$\operatorname{dist}(y, R) > 0$，且@prop:hahn-distance给出一个$f \in R^0$，使得$f(y) \ne 0$。
2. 设$x_1, \dots, x_k$模$R$线性无关。在$E = R + \operatorname{span}(x_1, \dots, x_k)$上，泛函$\varphi_i(r + \sum_j a_j x_j) = a_i$是有界的。它是到$E/R$的商映射与一个坐标泛函的复合；该商空间是$k$维赋范空间，因为$R$是闭的。把每个$\varphi_i$通过@thm:hahn-norming延拓到$X$。延拓是$R^0$中$k$个线性无关的元素。所以$R$的余维至多为$\dim R^0$，它由@thm:fred-alternative是有限的。现在设余维为$k$，且$X = R \oplus \operatorname{span}(x_1, \dots, x_k)$。每个$f \in R^0$由$f(x_1), \dots, f(x_k)$唯一确定，所以$\dim R^0 \le k$。因此余维为$\dim R^0 = \dim \ker(I - T') = \dim \ker(I - T)$。
:::

::: lean prop:fred-solvability
:::

在希尔伯特空间中，按第9.3节的Riesz–Fréchet定理理解，满足$T' f = z f$的泛函$f$正是满足$T^* h = \bar z h$的$\langle h, \cdot \rangle$。所以@prop:fred-solvability的第1部分要求对这些$h$有$\langle h, y \rangle = 0$。对第9.1节中$L^2[0, 1]$上的算子$A$，伴随算子$A^*$的核为$y x$，因此$A^* = A$。对$z = \frac13$，$\frac13 - A^*$的核由$x$张成。所以$f - 3 A f = g$有解当且仅当$\int_0^1 y \, g(y) \, dy = 0$，这正是第9.1节得到的结论。对$g = 2 - 3 x$，该条件成立，因为$\int_0^1 (2 y - 3 y^2) \, dy = 1 - 1 = 0$，且解为$f = 2 + t x$，其中$t \in \mathbb{K}$。对$g = 1$，该条件不成立。

## 连续核函数

Fredholm方程的核函数$k$在$[0, 1]^2$上连续，函数也连续。取实标量。设$T$为$C[0, 1]$上以$k$为核的积分算子，由@thm:asc-integral-operator知它是紧的，并设$\lambda \ne 0$。方程$f - \lambda T f = g$是$(z - T) f = z g$型的，其中$z = 1/\lambda$。有符号Radon测度$\nu$属于$\ker(I - \lambda T')$，当且仅当
$$ \nu(f) = \lambda \int_0^1 \!\! \int_0^1 k(x, y) f(y) \, dy \, d\nu(x) = \int_0^1 f(y) \, \psi(y) \, dy , \qquad \psi(y) = \lambda \int_0^1 k(x, y) \, d\nu(x) , $$
对每个$f$。第二种形式对$\nu$的正部和负部使用Fubini定理（@thm:fub-fubini）。函数$\psi$连续，因为$k$一致连续。所以$\nu$具有密度$\psi$，于是$\psi(y) = \lambda \int_0^1 k(x, y) \, \psi(x) \, dx$。反过来，该转置方程的每个连续解$\psi$都给出$\ker(I - \lambda T')$中的元素$\psi \, dy$。由@thm:fred-alternative和@prop:fred-solvability，这就证明了Fredholm交替定理：要么对每个连续$g$，$f - \lambda T f = g$都恰有一个连续解；要么齐次方程有$n \ge 1$个线性无关解，转置齐次方程也有$n$个解，且$f - \lambda T f = g$可解当且仅当对转置方程的每个解$\psi$都有$\int_0^1 g \psi = 0$。N3在第8章和第10章承诺，本书对每个$\lambda$讨论Fredholm理论。第9.6节表明，$\lambda$的例外值组成没有有限聚点的集合。

## 数值解法

Nyström于1930年通过用求积公式代替积分来求解这类方程@nystrom1930。取节点$x_j$和权重$w_j$，节点处的方程成为关于$f_j \approx f(x_j)$值的线性方程组。

::: algorithm alg:fred-nystrom (Nyström方法)
1. 给定$\lambda$，核函数$k$，函数$g$，以及在$[0, 1]$上的数值积分规则，其节点为$x_1, \dots, x_n$，权重为$w_1, \dots, w_n$。
2. 求解关于$i = 1, \dots, n$的线性方程组$f_i - \lambda \sum_j w_j \, k(x_i, x_j) \, f_j = g(x_i)$；若方程组奇异，则报告。
3. 返回函数 $f(x) = g(x) + \lambda \sum_j w_j \, k(x, x_j) \, f_j$
:::

```go file=examples/N7/fredholm/fredholm.go region=nystrom
n := len(r.X)
a := make([][]float64, n)
b := make([]float64, n)
for i := range n {
    a[i] = make([]float64, n)
    for j := range n {
        a[i][j] = -lambda * r.W[j] * k(r.X[i], r.X[j])
    }
    a[i][i] += 1
    b[i] = g(r.X[i])
}
f, err := solve(a, b)
if err != nil {
    return nil, err
}
interp := func(x float64) float64 {
    s := g(x)
    for j := range n {
        s += lambda * r.W[j] * k(x, r.X[j]) * f[j]
    }
    return s
}
```

第3步在节点处与$f_i$一致。对核函数$x y$、$g = 1$，以及取$n$个等距节点、步长为$h = 1/(n - 1)$的梯形公式，该方法可手算求解。该公式精确积分$y$，并给出$\frac13 + \frac{h^2}{6}$作为$\int_0^1 y^2 \, dy$的结果。因此Nyström解为$1 + \lambda c_n x$，其中$c_n = \frac12 / \big( 1 - \lambda (\frac13 + \frac{h^2}{6}) \big)$。@fig:fred-nystrom将它和$\lambda = 2$的精确解作比较。

::: figure fig:fred-nystrom {fig=n7-fred-nystrom width=0.95}
左图：对核函数$x y$、$g = 1$和$\lambda = 2$，使用梯形法则在$4$、$8$和$16$个节点上的Nyström解，与精确解$1 + 3 x$对比。右图：误差在$x = 1$处随节点数变化的对数尺度图。在$x = 1$处的值分别为$4.375$、$4.0625$和约$4.0134$。
:::

::: check chk:fred-alternative
1. 设$T$在$X$上紧，且设$z \ne 0$。假设$(z - T) x = 0$只有解$x = 0$。$z - T'$是否满射到$X^*$？
2. 在$A$的例子中，对于哪些常数$a$，$f - 3 A f = a + x$是可解的？
3. 对核函数$x y$和$\lambda = 2$，在Nyström方法中使用梯形公式，节点数$n$取何值时线性方程组奇异？
:::
