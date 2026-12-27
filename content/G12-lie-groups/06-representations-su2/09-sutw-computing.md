---
title: 计算
---

## 威格纳矩阵

在@eq:sutw-wigner-formula中，各项均有正负号，且对于大的$m$，它们远大于其和。对于$m = 40$和$\beta = 90^\circ$，中间项为$P_{20}(0) \approx 0.176$，但其和中的最大项为$\binom{20}{10}^2/2^{20} \approx 32553$。因此会丢失数字。通过在次数上建立递推关系可避免这一问题。

::: proposition prop:sutw-recursion (从次数$m - 1$到次数$m$）{lean="none: 该陈述使用了 SU(2) 的表示 V_m), which this library has not defined yet"}
对于$m \ge 1$，设线性映射$W \colon V_m \to V_{m-1} \otimes V_1$满足
$$ Wp_k = \sqrt{\tfrac{m-k}{m}} \; p_k \otimes p_0 + \sqrt{\tfrac km} \; p_{k-1} \otimes p_1 $$ {#eq:sutw-lift}
是一个保持标量积的$G$-映射。所以$D^m(g) = W^*\big( D^{m-1}(g) \otimes g \big)W$。
:::

::: proof
由@eq:sutw-basis$W$可知，它是从$z$的多项式到$z$和$w$的多项式的映射$p \mapsto \frac{1}{\sqrt m}\big( w_1\frac{\partial p}{\partial z_1} + w_2\frac{\partial p}{\partial z_2} \big)$。这是$p$沿方向$w$的导数，所以$W$与代入$g^{-1}z$和$g^{-1}w$可交换。向量$Wp_k$是正交归一基，因为两个因子的平方和等于$1$。所以$W^*W = 1$，并且$W^*(D^{m-1}(g) \otimes g)W = W^*WD^m(g) = D^m(g)$。
:::

::: algorithm alg:sutw-wigner-d (通过递推关系得到的威格纳矩阵)
$m \ge 0$ 和 $g$ 的元素为 $a$、$b$，如 @eq:sutw-element 所示。输出：$D^m(g)$。

1. 设$D$为$1 \times 1$矩阵$(1)$。
2. 对于$n = 1, \dots, m$，设$D'$为$(n+1) \times (n+1)$矩阵$0$。对每个元素$D_{jk}$，置$x = D_{jk}/n$并相加。
$$ \begin{aligned} & \sqrt{(n-j)(n-k)}\,ax \text{ to } D'_{j,k} , & & \sqrt{(n-j)(k+1)}\,bx \text{ to } D'_{j,k+1} , \\ & -\sqrt{(j+1)(n-k)}\,\bar bx \text{ to } D'_{j+1,k} , & & \sqrt{(j+1)(k+1)}\,\bar ax \text{ to } D'_{j+1,k+1} . \end{aligned} $$
然后将$D$替换为$D'$。
3. 返回 $D$。
:::

```go file=examples/G12/su2/wigner.go region=wigner
func Wigner(m int, g Element) [][]complex128 {
    a, b := g.A, g.B
    d := [][]complex128{{1}}
    for n := 1; n <= m; n++ {
        e := make([][]complex128, n+1)
        for j := range e {
            e[j] = make([]complex128, n+1)
        }
        for j, row := range d {
            for k, x := range row {
                x /= complex(float64(n), 0)
                p, q := root(n-j), root(j+1)
                u, v := root(n-k), root(k+1)
                e[j][k] += p * u * a * x
                e[j][k+1] += p * v * b * x
                e[j+1][k] -= q * u * cmplx.Conj(b) * x
                e[j+1][k+1] += q * v * cmplx.Conj(a) * x
            }
        }
        d = e
    }
    return d
}
```

运算次数是$m^3$阶的。映射$W$、$W^*$和$D^{n-1} \mapsto D^{n-1} \otimes g$不会增大范数。所以单步误差不会被后续步骤放大。对于$m = 40$和$90^\circ$的转角，$D^{\mathsf{T}}D - 1$的元素都小于$10^{-14}$。利用伽马函数对数的阶乘项，有限和的误差大于$10^{-10}$。

## 张量积的系数

这里$a$和$b$是次数。设$M = a + b - 2r$，其中$0 \le r \le \min(a, b)$。$V_a \otimes V_b$的子空间$V_M$有一个正交归一基$q_0, \dots, q_M$，$E$和$F$在其中的作用如@eq:sutw-ladder。仅由权重可知，$q_j$中只出现满足$i + k = j + r$的乘积$p_i \otimes p_k$。向量$q_0 = \sum_i c_i \, p_i \otimes p_{r-i}$满足$Eq_0 = 0$，由@eq:sutw-ladder可知这意味着
$$ \sqrt{(i+1)(a-i)} \; c_{i+1} = -\sqrt{(r-i)(b-r+i+1)} \; c_i , \qquad 0 \le i < r . $$ {#eq:sutw-highest}
所以$q_0$在乘以一个因子的意义下是唯一的。我们选择$c_0 > 0$。

::: algorithm alg:sutw-cg-coefficient (通过梯形图得到的系数)
$a$，$b$，$r$。输出$q_0, \dots, q_M$的系数。

1. 置$c_0 = 1$，由@eq:sutw-highest计算$c_1, \dots, c_r$，再除以范数。得到的就是$q_0$。
2. 对于$j = 0, \dots, M - 1$代入$q_{j+1} = Fq_j/\sqrt{(j+1)(M-j)}$，其中$F(p_i \otimes p_k) = Fp_i \otimes p_k + p_i \otimes Fp_k$。
:::

```go file=examples/G12/su2/couple.go region=couple
func Couple(a, b, r int) [][]float64 {
    // step is the factor in F p_i = step(m, i) p_{i+1}.
    step := func(m, i int) float64 { return math.Sqrt(float64((i + 1) * (m - i))) }
    m := a + b - 2*r
    c := make([][]float64, m+1)
    for j := range c {
        c[j] = make([]float64, a+1)
    }
    c[0][0] = 1
    norm := 1.0
    for i := range r {
        c[0][i+1] = -c[0][i] * step(b, r-i-1) / step(a, i)
        norm += c[0][i+1] * c[0][i+1]
    }
    for i := range r + 1 {
        c[0][i] /= math.Sqrt(norm)
    }
    for j := range m {
        for i, x := range c[j] {
            k := j + r - i
            if k < 0 || k > b {
                continue
            }
            if i < a {
                c[j+1][i+1] += x * step(a, i) / step(m, j)
            }
            if k < b {
                c[j+1][i] += x * step(b, k) / step(m, j)
            }
        }
    }
    return c
}
```

对于$a = b = 1$，得到$1$和$\frac{1}{\sqrt2}$，如@ex:sutw-one-one所示。对于$a = 2$、$b = 1$、$r = 1$，得到$q_0 = \sqrt{\frac23}\,p_0 \otimes p_1 - \frac{1}{\sqrt3}\,p_1 \otimes p_0$。对于$a, b \le 6$，向量$q_j$在$10^{-14}$范围内是正交归一的。一根长梯子会丢失有效数字：对于$a = b = 20$，误差约为$10^{-9}$。@exr:sutw-coefficients有闭式解。

::: check chk:sutw-computing
1. 对$n = 1$执行@alg:sutw-wigner-d的第2步。$D^1(g)$是什么？
2. 求 $q_0$ 对 $a = b = 2$ 和 $r = 2$ 的导数。
3. 哪一个检验表明$V_a \otimes V_b$的系数表是完备且正交的？
:::
