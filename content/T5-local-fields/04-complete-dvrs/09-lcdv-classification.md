---
title: 所有局部域
---

我们已遇到两类局部域：$\mathbb{Q}_p$及其有限扩张，以及$\mathbb{F}_q((t))$。没有其他类型。

::: theorem thm:lcdv-classification (局部域的分类) {lean="none: Mathlib has local fields, but not their classification"}
设$K$为局部域，其剩余域为$\mathbb{F}_q$，特征为$p$。

1. 若$K$的特征为$0$，则$K$是$\mathbb{Q}_p$的有限扩张。其度为$e_Kf$，其中$q = p^f$。
2. 若$K$具有正特征，则其特征为$p$，且$K \cong \mathbb{F}_q((t))$。

在特征为$p$时，$q$和$K$的特征决定了$K$的同构类。
:::

::: proof
第一部分是@prop:lcdv-over-qp。在第二部分中，$K$的特征与$k$的特征相同，所以$K$具有等特征，且$k$有限，因此是完美域。现在由@thm:lcdv-equal-characteristic得到$K \cong k((t))$。最后的断言来自第二部分，因为有限域由其元素个数决定。
:::

反过来，每个$\mathbb{F}_q((t))$都是局部域（@prop:lcmp-laurent-field）。$\mathbb{Q}_p$的每个有限扩张也是局部域。为此必须延拓绝对值，第五章作了这一工作。在特征$0$时，二元组$(e_K, f)$不能确定$K$：域$\mathbb{Q}_3(\sqrt3)$和$\mathbb{Q}_3(\sqrt{-3})$有相同的二元组$(2, 1)$，而其中只有一个含阶为$3$的元素。第六章表明，每个次数只有有限多个域。

| | 特征 $0$ | 特征 $p$ |
| --- | --- | --- |
| 域 | $\mathbb{Q}_p$的有限扩张 | $\mathbb{F}_q((t))$ |
| $e_K$ | $\geq 1$ | $\infty$ |
| 高层的$p$次幂 | $n \mapsto n + e_K$ | $n \mapsto pn$ |
| $U_K^{(1)}$作为$\mathbb{Z}_p$-模 | $\mu_{p^r} \times \mathbb{Z}_p^d$ | 可数多个$\mathbb{Z}_p$的乘积 |
| $K^\times/K^{\times p}$ | 有限的 | 无限的 |
| $U_K^{(1)}$上的对数 | 是 | 否 |

让$e_K$增长而$q$保持不变。则由@lem:lcdv-p-power可知，特征$0$下的前几层的表现与特征$p$下相同。我们还能说得更多。模$p$有$(x + y)^{p^n} \equiv x^{p^n} + y^{p^n}$，所以由@thm:lcdv-teichmuller得$[a + b] \equiv [a] + [b] \pmod p$。因此模$p$的数字构成一个域，且$\mathcal{O}_K/p\mathcal{O}_K \cong \mathbb{F}_q[t]/(t^{e_K})$。在这个意义上，$\mathbb{F}_q((t))$是特征$0$的域的极限。第10章用到这个想法。

## 有限精度计算

计算机知道$x \in \mathbb{Z}_p$模$p^N$。代表元$[a]$容易求：迭代$p$次幂即可。

::: algorithm alg:lcdv-teichmuller (泰希米勒数字)
输入：素数$p$，整数$x$和$N \geq 1$。输出：满足$x \equiv \sum [a_i]p^i \pmod{p^N}$的数字$a_0, \dots, a_{N - 1} \in \{0, \dots, p - 1\}$。

1. 对整数$a$，计算$[a]$模$p^N$，结果为$a^{p^{N - 1}}$，方法是把幂的指数取为$p$，共乘$N - 1$次。
2. 对于$i = 0, \dots, N - 1$，让$a_i$为$x$对$p$的余数。将$x$替换为$(x - [a_i])/p$。

```go file=examples/T5/units/units.go region=teichmuller
// Teichmuller returns the representative [a] in Z_p modulo p^n.
func Teichmuller(a, p int64, n int) *big.Int {
    q := Pow(p, n)
    x := new(big.Int).Mod(big.NewInt(a), q)
    for i := 1; i < n; i++ {
        x.Exp(x, big.NewInt(p), q)
    }
    return x
}

// TeichmullerDigits returns a_0, ..., a_(n-1) with x = sum [a_i] p^i mod p^n.
func TeichmullerDigits(x *big.Int, p int64, n int) []int64 {
    bp, digits := big.NewInt(p), make([]int64, n)
    x = new(big.Int).Mod(x, Pow(p, n))
    for i := range digits {
        digits[i] = new(big.Int).Mod(x, bp).Int64()
        x.Sub(x, Teichmuller(digits[i], p, n-i))
        x.Div(x, bp)
    }
    return digits
}
```
:::

由@thm:lcdv-teichmuller的第2部分，第一步是对的，因为$a^{1/p^n} = a$在$\mathbb{F}_p$中成立。经过$i$步后，$x$模$p^{N - i}$已知，而这已足以确定其余数字。

对对数而言，分母会消耗位数。要知道$x^n/n$模$p^N$，就必须知道$x^n$模$p^{N + v_p(n)}$。

::: algorithm alg:lcdv-log (模 $p^N$ 的对数)
输入：素数$p$，满足$p \mid x$的整数$u = 1 + x$，以及$N \geq 1$。输出：$\log u$模$p^N$。

1. 设 $m = v_p(x)$。若 $x = 0$ 或 $m \geq N$，输出 $0$。否则找出满足 $nm - v_p(n) < N$ 的最大 $n$，并称其为 $T$。
2. 设$g$为满足$p^g \leq T$的最大整数。计算到$N + g$位数字。
3. 对$n \leq T$中的每个$n = p^ab$加上$\pm x^n/n$，其中$p \nmid b$。将整数$x^n$除以$p^a$得整商，再乘以$b$模$p^N$的逆元。

```go file=examples/T5/units/units.go region=log
// Log returns log(u) modulo p^n for u = 1 modulo p.
func Log(u *big.Int, p int64, n int) *big.Int {
    x := new(big.Int).Sub(u, big.NewInt(1))
    sum, q := new(big.Int), Pow(p, n)
    if x.Sign() == 0 {
        return sum
    }
    last := LastTerm(Valuation(x, p), p, n)
    guard, power := Pow(p, n+Guard(last, p)), big.NewInt(1)
    for k := 1; k <= last; k++ {
        power.Mul(power, x).Mod(power, guard)
        term := Divide(power, int64(k), p, q)
        if k%2 == 0 {
            term.Neg(term)
        }
        sum.Add(sum, term)
    }
    return sum.Mod(sum, q)
}

// LastTerm returns the largest k with k m - v_p(k) < n, or 0. For k > 2 n + 1
// we have k - log_2(k) >= n, so the search can stop there.
func LastTerm(m int, p int64, n int) (last int) {
    for k := 1; k <= 2*n+1; k++ {
        if k*m-Valuation(big.NewInt(int64(k)), p) < n {
            last = k
        }
    }
    return last
}
```
:::

::: example ex:lcdv-precision (分母的代价)
要在$\mathbb{Q}_5$中求出$\log 6$的$N = 100$位，需要$T = 100$项，因为第$n = 100$项的赋值为$98$。分母中至多含$5^2$，所以$g = 2$，我们按$102$位计算。在$\mathbb{Q}_2$中，取$u = 3$和$N = 100$，需要$T = 100$和$g = 6$。@fig:lcdv-precision把$g$画成$T$的函数。损失按$\log_pT$增长，所以很小。
:::

::: figure fig:lcdv-precision {fig=t5-lcdv-precision width=0.95}
@alg:lcdv-log中额外位数$g$与项数$T$的关系，分别取$p = 2$和$p = 5$。每当$p$升到幂次时出现一个台阶。
:::

还有一个想法能省项。我们有$\log u = p^{-s}\log(u^{p^s})$，而$u^{p^s}$的层级更高。当$s$接近$\sqrt N$时，项数从约$N$降到约$\sqrt N$，代价是损失$s$位。

指数要更小心，因为$v_p(n!)$的增长像$\frac n{p - 1}$，而不像对数。

::: algorithm alg:lcdv-exp (指数模$p^N$)
输入：素数$p$，满足$v_p(x) > \frac1{p - 1}$的整数$x$，以及$N \geq 1$。输出：$\exp x$模$p^N$。

1. 设 $m = v_p(x)$。若 $x = 0$ 或 $m \geq N$，输出 $1$。否则找出满足 $nm - \lfloor \frac{n - 1}{p - 1} \rfloor < N$ 的最大 $n$，并称其为 $T$。
2. 计算幂$x^n$，用$N + \lfloor \frac T{p - 1} \rfloor + 1$位精度。把$n! = p^{l_n}b_n$保留为指数$l_n$与$b_n$模$p^N$的数对。
3. 对$0 \leq n \leq T$中的每个$\frac{x^n}{p^{l_n}} \cdot b_n^{-1}$求和。

```go file=examples/T5/units/units.go region=exp
// Exp returns exp(x) modulo p^n for v_p(x) > 1/(p-1).
func Exp(x *big.Int, p int64, n int) *big.Int {
    if x.Sign() == 0 {
        return big.NewInt(1)
    }
    m, last := Valuation(x, p), 0
    for k := 1; k*m-(k-1)/int(p-1) < n; k++ {
        last = k
    }
    q := Pow(p, n)
    guard := Pow(p, n+last/int(p-1)+1)
    sum, power, fact, lost := big.NewInt(1), big.NewInt(1), big.NewInt(1), 0
    for k := 1; k <= last; k++ {
        power.Mul(power, x).Mod(power, guard)
        r := int64(k)
        for ; r%p == 0; r /= p {
            lost++
        }
        fact.Mul(fact, big.NewInt(r)).Mod(fact, q)
        term := new(big.Int).Quo(power, Pow(p, lost))
        sum.Add(sum, term.Mul(term, new(big.Int).ModInverse(fact, q)))
    }
    return sum.Mod(sum, q)
}
```
:::

由@eq:lcdv-denominators得$l_n \leq \frac{n - 1}{p - 1}$，所以含$n > T$的项都能被$p^N$整除，而第二步保留了足够的位数。对$\mathbb{Q}_5$，取$x = 5$和$N = 100$，分别多出$T = 131$和$33$位，而对数需要$2$位。该软件包的测试计算$\exp(\log u)$，又得到$u$，精确到$40$位。

::: pitfall pit:lcdv-precision (不存在的数字)
若$u$仅已知模$p^N$，则由@thm:lcdv-log-exp的第2部分可知，$\log u$仅已知模$p^N$。对于$p = 2$，需要$N \geq 2$。无法通过更高的计算精度获得更多信息。步骤2中多出的数字是某个固定整数$x$的幂$x^n$，而非$u$的未知数字。
:::

::: check chk:lcdv-classification
1. 局部域$K$的剩余域有$25$个元素，$5$在$K$中不为$0$，且其赋值为$3$。关于$K$你能得出什么？
2. $\mathbb{Q}(\sqrt[3]7)$在$7$的一个素理想上的完备化是否同构于$\mathbb{F}_7((t))$？
3. @alg:lcdv-log在$\mathbb{Q}_3$中计算模$3^{10}$的$\log 4$时，需要多少项和多少额外位数？
:::
