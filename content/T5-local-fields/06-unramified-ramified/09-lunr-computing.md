---
title: 使用扩张进行计算
---

@cor:lunr-structure 给出 $\mathbb{Q}_p$ 的有限扩张 $L$ 的元素的一种数据类型。我们用模 $p$ 不可约的首一多项式 $A(z)$ 表示无分歧部分，其次数为 $f$。我们用 $K_f$ 上次数为 $e$ 的艾森斯坦多项式 $g(x)$ 表示第二步。于是 $\mathcal{O}_L$ 的一个元素是
$$ x = \sum_{j = 0}^{e - 1} \sum_{i = 0}^{f - 1} c_{ij}z^i\Pi^j , \qquad c_{ij} \in \mathbb{Z}_p . $$ {#eq:lunr-digits}
我们保留$c_{ij}$对$p^N$的余数。因此我们知道$x$对$\Pi^{eN}$的余数。

::: algorithm alg:lunr-arithmetic (两步运算)
输入：$p$、$N$、多项式 $A(z)$ 和 $g(x)$，以及如 @eq:lunr-digits 所示的元素 $x, y \in \mathcal{O}_L$。

1. 求和：将数字$c_{ij}$模$p^N$相加。
2. 乘积。在 $\Pi$ 中按多项式相乘，系数在 $\mathbb{Z}[z]/(A)$ 中。然后把 $\Pi^d$ 中的 $d = 2e - 2, \dots, e$ 替换为 $\Pi^{d - e} \cdot (\Pi^e - g(\Pi))$。
3. *估值。* $v_L(x) = \min_{i, j} \bigl( e\,v_p(c_{ij}) + j \bigr)$。
4. 单位的逆。从 $y_0 = x^{q - 2}$ 开始，其中 $q = p^f$。重复 $y \leftarrow y(2 - xy)$ 直到模 $p^N$ 有 $xy = 1$。
:::

为什么赋值是正确的？$1, z, \dots, z^{f - 1}$ 的类是 $\ell$ 的一组基。因此第 $\sum_i c_{ij}z^i$ 项关于 $p$ 的赋值是 $\min_i v_p(c_{ij})$。将各项乘以 $\Pi^j$ 后，它们的赋值模 $e$ 互不相同。所以最小的一个就是和的赋值。在第4步中有 $x^{q - 1} \equiv 1 \pmod \Pi$ 和 $1 - xy(2 - xy) = (1 - xy)^2$。所以正确数字的位数在每一步都翻倍。不是单位的元素可写成 $\Pi^mu$ 乘单位 $u$，我们对 $u$ 取逆。

```go file=examples/T5/extensions/extensions.go region=mul
// Mul multiplies two elements: first as polynomials in Pi, then it replaces
// each power Pi^d with d >= E from the top down by the Eisenstein polynomial.
func (k *Field) Mul(x, y Elem) Elem {
    r := make(Elem, 2*k.E-1)
    for d := range r {
        r[d] = make([]int, k.F)
    }
    add := func(d, sign int, row []int) {
        for i, c := range row {
            r[d][i] = k.mod(r[d][i] + sign*c)
        }
    }
    for i := range x {
        for j := range y {
            add(i+j, 1, k.mulLow(x[i], y[j]))
        }
    }
    for d := 2*k.E - 2; d >= k.E; d-- {
        for j, g := range k.G {
            add(d-k.E+j, -1, k.mulLow(r[d], g))
        }
    }
    return r[:k.E]
}

// Val is the valuation v_L(x), at most E*N.
func (k *Field) Val(x Elem) int {
    v := k.E * k.N
    for j, row := range x {
        if low := k.low(row); low < k.N {
            v = min(v, k.E*low+j)
        }
    }
    return v
}
```

::: example ex:lunr-arithmetic (三个小计算)
设 $L = \mathbb{Q}_2(z, \Pi)$，其中 $z^2 + z + 1 = 0$ 且 $\Pi^3 = 2$。于是 $e = 3$、$f = 2$ 和 $q = 4$。

元素$x = 2z + \Pi^2$具有$c_{10} = 2$和$c_{02} = 1$。因此$v_L(x) = \min(3, 2) = 2$。

元素 $1 + z + \Pi$ 是单位，因为 $1 + z$ 在 $\mathbb{F}_4$ 中的类不是 $0$。元素 $1 + z + z^2 + \Pi$ 的赋值是 $\Pi$。

兰兰使用$(1 + \Pi)(1 - \Pi + \Pi^2) = 1 + \Pi^3 = 3$求$1 + \Pi$的逆。因此，逆是$\frac13(1 - \Pi + \Pi^2)$，且$\frac13 = \dots 10101011_2$在$\mathbb{Z}_2$中。程序得到相同的数字。
:::

## 字段列表

两个同次数的艾森斯坦多项式 $g(x)$ 和 $h(x)$ 何时给出同构的域？当且仅当 $h(x)$ 在 $L$ 的域 $g(x)$ 中有一个根。这些根的个数还告诉我们更多：对于 $h = g$，它等于 $L$ 的自同构个数。因此我们需要一种计算 $\mathcal{O}_L$ 中根的个数的方法。

::: algorithm alg:lunr-roots (整数环中的根)
输入：一个在 $\mathbb{Z}_p$ 上的首一可分离多项式 $h(x)$，以及 $L$。输出：多项式 $h(x)$ 在 $\mathcal{O}_L$ 中的根的个数。从 $m = 1$ 和模 $\Pi$ 的 $q$ 个类 $t$ 开始。

1. 若 $v_L(h(t)) < m$，则该类没有根。
2. 若 $v_L(h(t)) > 2v_L(h'(t))$ 且 $m > v_L(h'(t))$，则用牛顿法判定。模 $\Pi^m$ 的 $t$ 类中，若 $v_L(h(t)) - v_L(h'(t)) \geq m$，则恰有一个根，否则没有根。
3. 否则将该类替换为其$q$子类模$\Pi^{m + 1}$。
:::

第1步正确，因为对类中的每个 $\xi$ 都有 $h(\xi) \equiv h(t) \pmod{\Pi^m}$。在第2步中，@prop:lhen-newton 恰好给出一个根 $\xi$，满足 $v_L(\xi - t) > v_L(h'(t))$ 和 $v_L(\xi - t) = v_L(h(t)) - v_L(h'(t))$。类中所有点都满足该不等式，因为 $m > v_L(h'(t))$。算法会停止，因为 $h(x)$ 是可分离的：在根附近 $v_L(h'(t))$ 为常数，远离所有根时 $v_L(h(t))$ 有界。

::: example ex:lunr-roots-trace (手算算法)
取$L = \mathbb{Q}_2$，得$\Pi = 2$和$q = 2$。

*多项式 $h(x) = x^2 - 17$.* 模 $2$ 的类 $t = 0$ 有 $v(h(0)) = 0 < 1$，因此它没有根。对于 $t = 1$，我们有 $h(1) = -16$ 和 $h'(1) = 2$，其赋值分别为 $4$ 和 $1$。这里 $4 > 2 \cdot 1$，但 $m = 1$ 不大于 $1$。我们转到 $m = 2$，考虑模 $4$ 的类 $1$ 和 $3$。对于 $t = 1$，差值为 $4 - 1 = 3 \geq 2$，因此这个类有一个根。对于 $t = 3$，我们有 $h(3) = -8$ 和 $h'(3) = 6$，其差值为 $3 - 1 = 2 \geq 2$。因此这个类也有一个根，输出为 $2$。

*多项式 $h(x) = x^2 - 5$.* 同样只有 $t = 1$ 能用于 $m = 1$。对于 $m = 2$，我们有 $h(1) = -4$ 和 $h(3) = 4$。两个赋值都是 $2$，而 $2 > 2 \cdot 1$ 不成立。所以我们转到 $m = 3$，考虑模 $8$ 的类 $1, 5, 3, 7$。所有值 $-4, 20, 4, 44$ 的赋值都是 $2 < 3$。因此输出为 $0$，并且 $5$ 不是 $\mathbb{Q}_2$ 中的平方数。

若没有条件 $m > v_L(h'(t))$，第一个多项式中模 $2$ 的类 $t = 1$ 会得出“有一个根”的答案，这是错误的。
:::

要列出 $\mathbb{Q}_p$ 的所有次数为 $n$ 的全分歧扩张，我们遍历系数模 $p^m$ 的艾森斯坦多项式。如果一个多项式在我们已有的域中没有根，就保留它。怎么知道 $m$ 足够大，而且列表是完整的呢？质量公式回答了这个问题。如果列表中各项之和为 $n$，就没有遗漏。

```go file=examples/T5/extensions/extensions.go region=list
// Class is a class of isomorphic totally ramified extensions of Q_p.
type Class struct {
    G      []int // an Eisenstein polynomial, lowest degree first, without the 1
    D      int   // the number d(L)
    Aut    int   // the number of automorphisms
    Number int   // how many polynomials of the search give this class
}

// List goes through the Eisenstein polynomials of degree n with coefficients
// modulo p^m and puts each into a class: g belongs to the class of L exactly
// if g has a root in L.
func List(p, n, m, prec int) ([]Class, error) {
    var classes []Class
    var fields []*Field
    for _, g := range eisenstein(p, n, m) {
        d, found := D(p, g), false
        for i := range classes {
            if classes[i].D != d {
                continue
            }
            r, err := fields[i].Roots(g)
            if err != nil {
                return nil, err
            }
            if r > 0 {
                classes[i].Number++
                found = true
                break
            }
        }
        if found {
            continue
        }
        rows := make([][]int, n)
        for j, c := range g {
            rows[j] = []int{c}
        }
        k, err := New(p, prec, []int{0}, rows)
        if err != nil {
            return nil, err
        }
        aut, err := k.Roots(g)
        if err != nil {
            return nil, err
        }
        classes, fields = append(classes, Class{g, d, aut, 1}), append(fields, k)
    }
    return classes, nil
}
```

::: example ex:lunr-cubic-three ($\mathbb{Q}_3$ 的三次扩张)
一个三次扩张是未分歧的。对于全分歧扩张，我们取 $n = 3$，系数模 $27$。 $a_0$ 有 $6$ 个值，$a_1$ 和 $a_2$ 各有 $9$ 个值，因此共有 $486$ 个多项式。程序找到九个类。

| 多项式 | $d(L)$ | 自同构 | 子域 | 各项之和 | 描述 |
| --- | --- | --- | --- | --- | --- |
| $x^3 + 3x + 3$ | $3$ | $1$ | $3$ | $1$ | $\mathbb{Q}_3(\sqrt[3]2)$ |
| $x^3 + 6x + 3$ | $3$ | $1$ | $3$ | $1$ | 闭包包含 $\sqrt3$ |
| $x^3 + 3x^2 + 3$ | $4$ | $1$ | $3$ | $\frac13$ | 闭包包含 $\sqrt{-1}$ |
| $x^3 - 3x^2 + 3$ | $4$ | $3$ | $1$ | $\frac19$ | 循环，位于 $\mathbb{Q}_3(\zeta_9)$ |
| $x^3 - 3x^2 + 12$ | $4$ | $3$ | $1$ | $\frac19$ | 循环 |
| $x^3 - 3x^2 + 21$ | $4$ | $3$ | $1$ | $\frac19$ | 循环 |
| $x^3 - 3$ | $5$ | $1$ | $3$ | $\frac19$ | $\mathbb{Q}_3(\sqrt[3]3)$ |
| $x^3 - 6$ | $5$ | $1$ | $3$ | $\frac19$ | $\mathbb{Q}_3(\sqrt[3]6)$ |
| $x^3 - 12$ | $5$ | $1$ | $3$ | $\frac19$ | $\mathbb{Q}_3(\sqrt[3]{12})$ |

各项之和为 $1 + 1 + \frac13 + 3 \cdot \frac19 + 3 \cdot \frac19 = 3$。所以列表是完整的。加上未分歧域，一共有十个类和 $22$ 个 $\bar{\mathbb{Q}}_3$ 的子域。

第四列和第五列由 $d(L)$ 和自同构的个数得出。最后一列来自多项式的判别式。如果 $L$ 除恒等自同构外没有其他自同构，那么它的闭包的群是 $S_3$，并且包含判别式的平方根。例如，$x^3 + 3x^2 + 3$ 的判别式是 $-567 = -7 \cdot 81$，且 $-7 \equiv -1 \pmod 3$。所以闭包包含 $\sqrt{-1}$，它生成未分歧二次扩张。

还有一个检验。T6 表明，次数为 $3$ 的循环扩张对应于 $\mathbb{Q}_3^\times$ 中指数为 $3$ 的子群。群 $\mathbb{Q}_3^\times/\mathbb{Q}_3^{\times3}$ 有 $9$ 个元素，因此这样的子群共有 $4$ 个。我们找到了 $3$ 个分歧的循环域和一个未分歧的循环域。
:::

::: example ex:lunr-quartic-two ($\mathbb{Q}_2$ 的全分歧四次扩张)
有多少个呢？我们不用列出它们也能回答。固定一个数 $d$，把所有满足 $d(L) = d$ 的域所占的份额 @eq:lunr-share 加起来。如果 $N_d$ 是 $\bar{\mathbb{Q}}_2$ 中这些子域的个数，那么具有这个 $d$ 的多项式所占的份额是 $\frac{N_d}4 \cdot 2^{-(d - 3)}$。所以 $N_d$ 是这个份额的 $2^{d - 1}$ 倍。

设 $g(x) = x^4 + a_3x^3 + a_2x^2 + a_1x + a_0$，其中 $v = v_2$。由 @eq:lunr-d-formula，$d$ 是 $4v(a_1)$、$4v(a_2) + 5$、$4v(a_3) + 2$ 和 $11$ 这几个数中最小的。

| $d$ | 条件 | 份额 | 子域数 $N_d$ |
| --- | --- | --- | --- |
| $4$ | $v(a_1) = 1$ | $\frac12$ | $4$ |
| $6$ | $v(a_1) \geq 2$ 和 $v(a_3) = 1$ | $\frac14$ | $8$ |
| $8$ | $v(a_1) = 2$ 和 $v(a_3) \geq 2$ | $\frac18$ | $16$ |
| $9$ | $v(a_1) \geq 3$、$v(a_3) \geq 2$和$v(a_2) = 1$ | $\frac1{16}$ | $16$ |
| $10$ | $v(a_1) \geq 3$、$v(a_2) \geq 2$和$v(a_3) = 2$ | $\frac1{32}$ | $16$ |
| $11$ | $v(a_1) \geq 3$、$v(a_2) \geq 2$和$v(a_3) \geq 3$ | $\frac1{32}$ | $32$ |

所以有 $92$ 个子域。能列出域的程序必须对每个 $d$ 都找到相同的数，而不只是总和相同。对于 $\mathbb{Q}_3$ 上次数为 $3$ 的情形，同样的论证给出 $6$、$6$ 和 $9$ 个子域，对应 $d(L) = 3, 4, 5$，如上一例的表格所示。
:::

::: check chk:lunr-computing
1. 设 $L$ 如 @ex:lunr-arithmetic 所述。在这个基下计算 $v_L(4 + 2\Pi + 2z\Pi^2)$ 和 $\Pi^2 \cdot \Pi^2$。
2. 用 @alg:lunr-roots 计算 $x^2 + x + 1$ 在 $\mathbb{Q}_2(\sqrt[3]2)$ 中以及在 $\mathbb{Q}_7$ 中的根数。
3. 模 $9$ 搜索 $\mathbb{Q}_3$ 的三次扩张，仅找到七个类，其和为 $\frac{25}9$。缺失的类中恰好有一个具有 $d(L) = 5$。其余缺失类的 $d(L)$ 是什么？共有多少个？
:::
