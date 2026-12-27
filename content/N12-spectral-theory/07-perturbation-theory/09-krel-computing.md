---
title: 计算扰动算子的特征值
---

在@ex:sadj-oscillator的 Hermite 基$g_n$中，$x = (a + a^*)/\sqrt2$，且$a g_n = \sqrt n \, g_{n-1}$，所以$x$是三对角矩阵，满足$\langle g_{n-1}, x g_n \rangle = \sqrt{n/2}$。于是$x^2 g_i$落在$g_{i-2}, \ldots, g_{i+2}$张成的空间里，而$x^4 g_i$落在$g_{i-4}, \ldots, g_{i+4}$张成的空间里。所以$x$的$(n + 4) \times (n + 4)$矩阵的幂的$n \times n$块是精确的。由于$-\frac{d^2}{dx^2} = H_{osc} - x^2$和$H_{osc} g_i = (2i + 1) g_i$，$-\frac{d^2}{dx^2} + c_2 x^2 + c_4 x^4$的矩阵随之得出。

::: algorithm alg:krel-hermite-matrix (埃尔米特基下的非谐振子)
1. 大小 $n$ 与系数 $c_2$、$c_4$
2. 令$X$为$(n + 4) \times (n + 4)$矩阵，满足$X_{m-1, m} = X_{m, m-1} = \sqrt{m/2}$；并令$X_2 = X X$，$X_4 = X_2 X_2$
3. 对$0 \le i, j < n$，令$h_{ij} = (c_2 - 1) (X_2)_{ij} + c_4 (X_4)_{ij} + (2i + 1) \delta_{ij}$
4. 求$h$的特征值，采用循环雅可比方法计算
:::

```go file=examples/N12/perturbation/perturbation.go region=hermite-matrix
x := XMatrix(n + 4)
x2 := mul(x, x)
x4 := mul(x2, x2)
h := make([][]float64, n)
for i := range h {
    h[i] = make([]float64, n)
    for j := range h[i] {
        h[i][j] = (c2-1)*x2[i][j] + c4*x4[i][j]
    }
    h[i][i] += float64(2*i + 1)
}
```

$h$的最小特征值是作用在$g_0, \ldots, g_{n-1}$张成空间的单位向量上的形式的最小值。因此它是基态的一个上界，且当$n$增大时不会增加。加入奇数个$g_{2j+1}$无影响，因为矩阵会分裂为偶数块和奇数块。

| $n$ | $-\frac{d^2}{dx^2} + x^2 + x^4$ | $-\frac{d^2}{dx^2} + x^4$ |
| --- | --- | --- |
| $4$ | $1.412602834411$ | $1.071091654200$ |
| $8$ | $1.394907011271$ | $1.065027659535$ |
| $12$ | $1.392566045772$ | $1.060452950654$ |
| $16$ | $1.392355491642$ | $1.060387843121$ |
| $20$ | $1.392353919521$ | $1.060365527703$ |
| $60$ | $1.392351641530$ | $1.060362090484$ |

平均而言，两种误差大约以相同的速度减小，每增加四个或五个基函数，误差会缩小一个因子$10$（@fig:krel-x4）。

::: figure fig:krel-x4 {fig=n12-krel-x4 width=0.95}
(a) 对$-\frac{d^2}{dx^2} + x^4$，当$n$时，@alg:krel-hermite-matrix的$n \times n$矩阵的最低本征值，它递减趋于$1.0603620905$（虚线）。(b) 该本征值相对$n$的误差（对数坐标），以及与$-\frac{d^2}{dx^2} + x^2 + x^4$的误差对比。
:::

## 这个级数

将$H(\beta)$的基态写成$e^{-x^2/2} \sum_k \beta^k P_k$的形式，带有$P_0 = 1$。由于$H(\beta) (e^{-x^2/2} P) = e^{-x^2/2} (L P + P + \beta x^4 P)$与$L = -\frac{d^2}{dx^2} + 2x \frac{d}{dx}$，阶数为$\beta^k$的项给出
$$ L P_k = \sum_{j=1}^{k} E_j P_{k-j} - x^4 P_{k-1} , \qquad L x^{2m} = 4m \, x^{2m} - 2m(2m - 1) \, x^{2m-2} . $$ {#eq:krel-bender-wu-recursion}
$P_k$是偶的指数$4k$的多项式，我们选取它使常数项为零。由$P_k = \sum_{m=1}^{2k} c_m x^{2m}$和右端$\sum_m r_m x^{2m} + E_k$，$x^{2m}$的系数给出$4m \, c_m - (2m + 2)(2m + 1) c_{m+1} = r_m$；它可从$m = 2k$往下递推求解，常数项则给出$E_k = -2 c_1 - r_0$。

::: algorithm alg:krel-bender-wu (Bender–Wu 递推)
1. 输入：阶数$K$
2. 设$P_0 = 1$和$E_0 = 1$
3. 对$k = 1, \ldots, K$：写出$\sum_{j=1}^{k-1} E_j P_{k-j} - x^4 P_{k-1}$的系数$r_m$；令$c_{2k+1} = 0$，并对$m = 2k, \ldots, 1$，令$c_m = (r_m + (2m + 2)(2m + 1) c_{m+1}) / (4m)$；再令$E_k = -2 c_1 - r_0$，并令$P_k = \sum_m c_m x^{2m}$
4. 返回 $E_0, \ldots, E_K$，作为精确的有理数
:::

```go file=examples/N12/perturbation/perturbation.go region=bender-wu
for m, c := range p[order-1] {
    rhs[m+2].Sub(rhs[m+2], c)
}
// E_order times P_0 is the unknown part; the other terms are known.
for j := 1; j < order; j++ {
    for m, c := range p[order-j] {
        rhs[m].Add(rhs[m], new(big.Rat).Mul(e[j], c))
    }
}
c := make([]*big.Rat, top+2)
for m := range c {
    c[m] = new(big.Rat)
}
for m := top; m >= 1; m-- {
    v := new(big.Rat).Mul(big.NewRat(int64((2*m+2)*(2*m+1)), 1), c[m+1])
    v.Add(v, rhs[m])
    c[m].Quo(v, big.NewRat(int64(4*m), 1))
}
// The constant term: -2 c_1 = rhs_0 + E_order.
eo := new(big.Rat).Mul(big.NewRat(-2, 1), c[1])
eo.Sub(eo, rhs[0])
e = append(e, eo)
p = append(p, c[:top+1])
```

输出的开头为$1, \frac34, -\frac{21}{16}, \frac{333}{64}, -\frac{30885}{1024}, \frac{916731}{4096}$，与@eq:krel-anharmonic-series一致。下面是对比：部分和与由$80$个埃尔米特函数算出的精确值$E(\beta)$。

| 顺序 | $\beta = 0.01$ | $\beta = 0.1$ | $\beta = 1$ |
| --- | --- | --- | --- |
| $1$ | $1.0075$ | $1.075$ | $1.75$ |
| $2$ | $1.00736875$ | $1.061875$ | $0.4375$ |
| $3$ | $1.00737395313$ | $1.067078125$ | $5.640625$ |
| $4$ | $1.00737365151$ | $1.06406201172$ | $-24.5205078125$ |
| $6$ | $1.0073736719$ | $1.06430066159$ | $-1800.17$ |
| $8$ | $1.00737367208$ | $1.06392147877$ | $-226712.26$ |
| $10$ | $1.00737367208$ | $1.06239645755$ | $-44781121.4$ |
| 精确值 | $1.00737367208$ | $1.06528550954$ | $1.39235164153$ |
