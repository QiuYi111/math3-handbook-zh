---
title: 渐近分数
---

把展开式截断，就得到一列逼近这个数的分数。

::: definition def:cfr-convergent (渐近分数)
设$x = [a_0; a_1, a_2, \dots]$为有限或无限展开式。对每个使$a_n$存在的$n$，数$c_n = [a_0; a_1, \dots, a_n]$称为$x$的第$n$个**渐近分数**。
:::

对于$67/29 = [2; 3, 4, 2]$，渐近分数是$2$、$2 + \frac13 = \frac73$、$[2; 3, 4] = \frac{30}{13}$和$\frac{67}{29}$。从里到外逐个计算很慢。递推关系可以一趟算出全部渐近分数。

::: theorem thm:cfr-recurrence (渐近分数的递推公式)
设 $a_0, a_1, \dots$ 为实数，且满足 $a_i \geq 1$ 对 $i \geq 1$ 成立。定义 $p_{-2} = 0$，$p_{-1} = 1$，$q_{-2} = 1$，$q_{-1} = 0$，以及对 $n \geq 0$
$$
p_n = a_n p_{n-1} + p_{n-2}, \qquad q_n = a_n q_{n-1} + q_{n-2} .
$$
然后对于 $n \geq 0$ 和每一个实数 $t \geq 1$，
$$
[a_0; a_1, \dots, a_{n-1}, t] = \frac{t p_{n-1} + p_{n-2}}{t q_{n-1} + q_{n-2}}, \qquad\text{and in particular}\qquad [a_0; a_1, \dots, a_n] = \frac{p_n}{q_n} .
$$
:::

::: proof
我们对 $n$ 进行归纳。对于 $n = 0$，左边是 $[t] = t$，右边是 $(t \cdot 1 + 0)/(t \cdot 0 + 1) = t$。假设公式对 $n$ 成立，则
$$
\begin{aligned} [a_0; \dots, a_n, t] &= [a_0; \dots, a_{n-1}, a_n + 1/t] = \frac{(a_n + 1/t) p_{n-1} + p_{n-2}}{(a_n + 1/t) q_{n-1} + q_{n-2}} \\ &= \frac{p_n + p_{n-1}/t}{q_n + q_{n-1}/t} = \frac{t p_n + p_{n-1}}{t q_n + q_{n-1}} . \end{aligned}
$$
$t = a_n$的情形给出$c_n = p_n/q_n$。
:::

$67/29$的表格从两列$n = -2, -1$开始，每个新列等于$a_n$乘上一列，再加上前一列：

| $n$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- | --- |
| $a_n$ | | | 2 | 3 | 4 | 2 |
| $p_n$ | 0 | 1 | 2 | 7 | 30 | 67 |
| $q_n$ | 1 | 0 | 1 | 3 | 13 | 29 |

当$a_n$为整数时，递推关系可以写成矩阵乘积。从$n - 1$到$n$的一步是在右边乘一个行列式为$-1$的矩阵：
$$
\begin{pmatrix} p_n & p_{n-1} \\ q_n & q_{n-1} \end{pmatrix} = \begin{pmatrix} p_{n-1} & p_{n-2} \\ q_{n-1} & q_{n-2} \end{pmatrix} \begin{pmatrix} a_n & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} a_0 & 1 \\ 1 & 0 \end{pmatrix} \cdots \begin{pmatrix} a_n & 1 \\ 1 & 0 \end{pmatrix} .
$$

::: proposition prop:cfr-determinant (行列式恒等式)
对于$n \geq -1$，$p_n q_{n-1} - p_{n-1} q_n = (-1)^{n-1}$。对于$n \geq 0$，$p_n q_{n-2} - p_{n-2} q_n = (-1)^n a_n$。如果$a_n$是整数，则$\gcd(p_n, q_n) = 1$，所以每个渐近分数$p_n/q_n$都已是最简分数，并且
$$
\frac{p_n}{q_n} - \frac{p_{n-1}}{q_{n-1}} = \frac{(-1)^{n-1}}{q_n q_{n-1}} \qquad (n \geq 1) .
$$
:::

::: proof
对于$n = -1$，$p_{-1} q_{-2} - p_{-2} q_{-1} = 1 = (-1)^{-2}$。递推关系给出$p_n q_{n-1} - p_{n-1} q_n = (a_n p_{n-1} + p_{n-2}) q_{n-1} - p_{n-1}(a_n q_{n-1} + q_{n-2}) = -(p_{n-1} q_{n-2} - p_{n-2} q_{n-1})$，所以每步变号。同样的代换给出$p_n q_{n-2} - p_{n-2} q_n = a_n (p_{n-1} q_{n-2} - p_{n-2} q_{n-1}) = (-1)^n a_n$。$p_n$与$q_n$的公因数整除$\pm 1$。把第一个恒等式除以$q_n q_{n-1}$，即得最后一条结论。
:::

对于$67/29$，$n = 3$处的恒等式为$67 \cdot 13 - 30 \cdot 29 = 1$。这是67与29的贝祖恒等式，直接从表中读出，无需逆向运行欧几里得算法。所以$x = 13$，$y = 30$是$67x - 29y = 1$的解。于是$x = 13c$，$y = 30c$是$67x - 29y = c$的解。若$(x, y)$是另一组解，则$67(x - 13c) = 29(y - 30c)$，由欧几里得引理得$29 \mid x - 13c$。所以所有解为$x = 13c + 29t$，$y = 30c + 67t$，其中$t \in \mathbb{Z}$。

一般地，若$a/b = [a_0; \dots, a_n]$为最简分数且$b > 0$，则$p_n = a$、$q_n = b$和$a q_{n-1} - b p_{n-1} = (-1)^{n-1}$。收敛分数的分子分母很快就需要用大整数表示，因为$q_n$的增长速度至少与斐波那契数一样快。Go 代码使用`math/big`。

```go file=examples/T1/contfrac/contfrac.go region=convergents
// Convergents returns the numerators p_n and the denominators q_n of the
// convergents of [a_0; a_1, ...], from p_{-1} = 1, q_{-1} = 0, p_0 = a_0 and
// q_0 = 1 by p_n = a_n p_{n-1} + p_{n-2} and q_n = a_n q_{n-1} + q_{n-2}.
func Convergents(a []*big.Int) (p, q []*big.Int) {
    p0, q0 := big.NewInt(1), big.NewInt(0)
    p1, q1 := new(big.Int).Set(a[0]), big.NewInt(1)
    p, q = []*big.Int{p1}, []*big.Int{q1}
    for _, an := range a[1:] {
        p2 := new(big.Int).Add(new(big.Int).Mul(an, p1), p0)
        q2 := new(big.Int).Add(new(big.Int).Mul(an, q1), q0)
        p0, q0, p1, q1 = p1, q1, p2, q2
        p, q = append(p, p2), append(q, q2)
    }
    return p, q
}
```

::: check chk:cfr-convergents
1. 用表格计算$[2; 3, 1, 4]$的收敛分数，并在$n = 3$处验证行列式恒等式。
2. 用该结果求解$43x - 19y = 1$。
3. 为什么$n \geq 1$时$q_n \geq q_{n-1}$，而$n \geq 2$时$q_n > q_{n-1}$？
:::
