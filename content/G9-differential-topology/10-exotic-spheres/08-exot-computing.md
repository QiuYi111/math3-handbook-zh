---
title: 计算
---

证明已完成，剩下的只是整数和分数的运算。我们让程序来做。它接收流形$W$的两个数，输出其边界的两个数。另一个程序计算群$bP_{4k}$的阶。

## 边界上的数值

::: algorithm alg:exot-numbers (7 的模运算与 28 的模运算)
输入：紧致定向8维流形$W$的两个整数$p = p_1^2[W]$和$\sigma = \sigma(W)$，其边界$\Sigma$是一个同伦球面。对于丛$W_{h,1-h}$，令$k = 2h - 1$、$p = 4k^2$和$\sigma = 1$。

1. $\ell$是$2p - \sigma$对$7$取模的余数。
2. 将$p - 4\sigma$除以$32$。若除法有余数，则停止：$W$不为3-连通，或输入错误。
3. 取模$28$的商。

输出：$\ell(\Sigma)$和$28\mu(\Sigma)$。
:::

*为何正确。* 第一步是@eq:exot-invariant。对于3连通的$W$，@thm:exot-eells-kuiper指出$28\mu = (p - 4\sigma)/32$是整数，步骤2和3计算它模$28$的值。对于丛，$p$和$\sigma$来自@thm:exot-seven-spheres的证明。在 Go 中，负数的余数可以是负数，所以函数`mod`会加以修正。

```go file=examples/G9/spheres/numbers.go region=numbers
// Bounding holds the two numbers of a compact oriented 8-manifold W whose
// boundary is a homotopy sphere: the square of the first Pontryagin class
// and the signature.
type Bounding struct {
    P1Square, Signature int64
}

// Bundle returns the numbers of the disc bundle with the boundary M(h, 1-h).
func Bundle(h int64) Bounding {
    k := 2*h - 1
    return Bounding{P1Square: 4 * k * k, Signature: 1}
}

// Mod7 returns Milnor's invariant 2 p - s modulo 7.
func (w Bounding) Mod7() int64 {
    return mod(2*w.P1Square-w.Signature, 7)
}

// Mod28 returns (p - 4 s)/32 modulo 28, which is 28 times the number of Eells
// and Kuiper. It returns false if 32 does not divide p - 4 s.
func (w Bounding) Mod28() (int64, bool) {
    d := w.P1Square - 4*w.Signature
    return mod(d/32, 28), d%32 == 0
}

func mod(a, n int64) int64 { return (a%n + n) % n }
```

这些数很小，所以`int64`就够了。下一个函数遍历所有满足$|h| \leq 100$的$h$，并统计这些值。再下一个函数对每一对$m$、$-m$只保留一个数。

```go file=examples/G9/spheres/numbers.go region=classes
// Values returns the set of all Mod28 values of the bundles with |h| <= top
// in increasing order, and how often each value occurs.
func Values(top int64) ([]int64, map[int64]int) {
    count := map[int64]int{}
    for h := -top; h <= top; h++ {
        m, _ := Bundle(h).Mod28()
        count[m]++
    }
    var list []int64
    for m := range count {
        list = append(list, m)
    }
    sort.Slice(list, func(i, j int) bool { return list[i] < list[j] })
    return list, count
}

// WithoutOrientation returns one number for each pair m, -m modulo 28 that
// meets the list: the smaller one of the two.
func WithoutOrientation(list []int64) []int64 {
    seen := map[int64]bool{}
    var out []int64
    for _, m := range list {
        if r := min(m, mod(-m, 28)); !seen[r] {
            seen[r] = true
            out = append(out, r)
        }
    }
    sort.Slice(out, func(i, j int) bool { return out[i] < out[j] })
    return out
}
```

对于$201$个丛，我们得到以下数值。第三行给出具有该值的最小$h \geq 1$，最后一行说明$201$个数$h$中有多少个具有该值。

| $28\mu$ | 0 | 1 | 3 | 6 | 7 | 8 | 10 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\ell$ | 0 | 1 | 3 | 6 | 0 | 1 | 3 | 6 |
| 最小的$h \geq 1$ | 1 | 2 | 3 | 4 | 14 | 9 | 5 | 18 |
| $h$的个数 | 12 | 14 | 14 | 6 | 16 | 14 | 13 | 8 |

| $28\mu$ | 14 | 15 | 17 | 20 | 21 | 22 | 24 | 27 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\ell$ | 0 | 1 | 3 | 6 | 0 | 1 | 3 | 6 |
| 最小的$h \geq 1$ | 21 | 6 | 10 | 25 | 7 | 13 | 17 | 11 |
| $h$的个数 | 16 | 14 | 14 | 8 | 14 | 16 | 16 | 6 |

这些是@eq:exot-sixteen的$16$个值。函数$h(h-1)/2$模$28$的周期为$56$，所以更大的$h$不会产生新值。不计定向时剩下$11$类，如@ex:exot-sixteen所示。

所以$201$个丛中有$12$个是标准球面$S^7$。它们属于$h = -63, -56, -55, -48, -7, 0, 1, 8, 49, 56, 57$和$64$。其余$46$个中，$\ell = 0$，而$28\mu$为$7$、$14$或$21$。这些都是奇异的，米尔诺数看不出来。剩下$143$个丛满足$\ell \neq 0$，@thm:exot-seven-spheres证明它们是奇异的。对它们，除@thm:exot-pontryagin-facts中的事实外，不需要其他已陈述的定理。

*管道。* 程序测试中还包括$E_8$。它发现行列式为$1$，所有顺序主子式均为正，且逆矩阵的元素为整数。取$p = 0$和$\sigma = 8$时，算法得到$\ell = 6$和$28\mu = 27$。

## 边界群的阶数

@eq:exot-bp-order需要伯努利数。它们从$B_0 = 1$开始，对于$m \geq 1$
$$ B_m = -\frac{1}{m+1} \sum_{i=0}^{m-1} \binom{m+1}{i} B_i . $$ {#eq:exot-bernoulli}

::: algorithm alg:exot-boundary-orders ($bP_{4k}$的阶)
一个整数 $K \geq 2$。

1. 令$B_0 = 1$。对于$m = 1, \dots, 2K$，用@eq:exot-bernoulli计算$B_m$。
2. 对于$k = 2, \dots, K$，把$4|B_{2k}|/k$写成最简分数。将其分子乘以$2^{2k-2}(2^{2k-1} - 1)$。

$bP_8, bP_{12}, \dots, bP_{4K}$的阶。
:::

*为何成立。* Bernoulli 数由 $x/(e^x - 1) = \sum B_m x^m/m!$定义。将此式乘以 $e^x - 1 = \sum_{r \geq 1} x^r/r!$，并比较两边 $x^{m+1}$的系数。对于 $m \geq 1$，这得到 $\sum_{i=0}^{m} \binom{m+1}{i} B_i = 0$。含 $i = m$的项是 $(m+1)B_m$，因此 @eq:exot-bernoulli成立。第二步是 @eq:exot-bp-order。

分子需要精确的分数：四舍五入的数没有分子。Go 的类型`big.Rat`把每个分数都保持为最简分数。

```go file=examples/G9/spheres/orders.go region=bernoulli
// Bernoulli returns the numbers B_0, B_1, ..., B_top with B_1 = -1/2. They
// come from the rule that binom(m+1, 0) B_0 + ... + binom(m+1, m) B_m = 0 for
// all m >= 1.
func Bernoulli(top int) []*big.Rat {
    b := []*big.Rat{big.NewRat(1, 1)}
    for m := 1; m <= top; m++ {
        sum := new(big.Rat)
        for i, bi := range b {
            c := new(big.Int).Binomial(int64(m+1), int64(i))
            sum.Add(sum, new(big.Rat).Mul(new(big.Rat).SetInt(c), bi))
        }
        b = append(b, sum.Mul(sum, big.NewRat(-1, int64(m+1))))
    }
    return b
}
```

```go file=examples/G9/spheres/orders.go region=orders
// BoundaryOrder returns the order of the group of homotopy spheres of
// dimension 4k-1 that bound a parallelizable manifold, for k >= 2. The
// argument b2k is the Bernoulli number B_2k.
func BoundaryOrder(k int, b2k *big.Rat) *big.Int {
    c := new(big.Rat).Mul(big.NewRat(4, int64(k)), new(big.Rat).Abs(b2k))
    one := big.NewInt(1)
    order := new(big.Int).Lsh(one, uint(2*k-1))
    order.Sub(order, one)
    order.Lsh(order, uint(2*k-2))
    return order.Mul(order, c.Num())
}

// BoundaryOrders returns the orders for k = 2, ..., top. Entry i belongs to
// k = i + 2, and so to the dimension 4i + 7.
func BoundaryOrders(top int) []*big.Int {
    b := Bernoulli(2 * top)
    var list []*big.Int
    for k := 2; k <= top; k++ {
        list = append(list, BoundaryOrder(k, b[2*k]))
    }
    return list
}
```

| $k$ | 维度 $4k - 1$ | $2^{2k-2}(2^{2k-1} - 1)$ | $4\lvert B_{2k} \rvert/k$的分子 | $bP_{4k}$的阶 |
| --- | --- | --- | --- | --- |
| 2 | 7 | 28 | 1 | 28 |
| 3 | 11 | 496 | 2 | 992 |
| 4 | 15 | 8128 | 1 | 8128 |
| 5 | 19 | 130816 | 2 | 261632 |
| 6 | 23 | 2096128 | 691 | 1448424448 |
| 7 | 27 | 33550336 | 2 | 67100672 |
| 8 | 31 | 536854528 | 3617 | 1941802827776 |
| 9 | 35 | 8589869056 | 87734 | 753623571759104 |
| 10 | 39 | 137438691328 | 174611 | 23998307331473408 |

前四行是 @ex:exot-bp-orders。对于 $k = 6$，素数 $691$ 出现。它是 $|B_{12}| = \frac{691}{2730}$ 的分子。当 $k$ 很大时，阶数增长速度超过任何固定数的幂，因为伯努利数也是这样增长的。在维度 $39$ 中，已经存在超过 $10^{16}$ 个奇异球面。

::: check chk:exot-computing
1. 用@alg:exot-numbers处理$M_{5,-4}$。两个结果一致吗？
2. 直接证明对所有束$W_{h,1-h}$，$32$整除$p - 4\sigma$。
3. 一位朋友在@alg:exot-boundary-orders的第2步中忘了分子。对于表格中的哪一个$k$，结果仍然是正确的？他得到的$k = 3$是多少？
:::
