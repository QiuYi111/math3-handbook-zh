---
title: 偏递归函数
---

第3章的规则只要指明结果在哪里有定义，就可以直接用于部分函数。用@def:rgm-partial-function中的记号$\simeq$，复合和原始递归写作
$$ h(x) \simeq g(f_1(x), \dots, f_l(x)), \qquad h(x, 0) \simeq f(x), \quad h(x, y + 1) \simeq g(x, y, h(x, y)). $$ {#eq:murec-rules}

::: proposition prop:murec-composition-partial (规则的定义域)
设$f$、$g$、$f_1, \dots, f_l$为参数个数正确的部分函数。

1. 复合函数$h = g \circ (f_1, \dots, f_l)$在$x$处有定义，当且仅当每一个$f_i(x)$有定义，且$g$在$(f_1(x), \dots, f_l(x))$处有定义。
2. 递推式$h = \operatorname{Rec}(f, g)$在$(x, y)$处有定义，当且仅当对于每一个$z < y$，$f(x)$和$g(x, z, h(x, z))$均有定义。于是，对于每一个$z \le y$，$h(x, z)$均有定义：$h(x, \cdot)$的定义域是$\mathbb{N}$的一个初始段。
3. 最小化$h(x) = \mu y \, [\, f(x, y) = 0 \,]$在$x$处有定义，当且仅当存在一个$y$，使得$f(x, y) = 0$和$f(x, z)$对所有$z < y$均有定义。
:::

::: proof
第一部分是复合的$\simeq$的含义。第二部分对$y$归纳：$f(x)$有定义时$h(x, 0) \simeq f(x)$有定义；$h(x, y)$有定义且$g$在$(x, y, h(x, y))$处有定义时，$h(x, y + 1)$有定义。第三部分是@def:murec-minimization。
:::

::: lean prop:murec-composition-partial
:::

在第一部分中，当某些$f_i(x)$未定义时，复合表达式也未定义，即使$g$并未使用该参数：在$f$未定义的地方，$\operatorname{zero}(f(x))$也是未定义的。这是程序所遵循的规则。它在调用$g$之前会计算所有参数，正如@prop:rgm-macro宏所做的那样。

::: definition def:murec-partial-recursive (部分递归函数)
**部分递归函数**是形如$\mathbb{N}^k \rightharpoonup \mathbb{N}$的部分函数（其中$k \ge 1$），且属于满足以下条件的最小函数类：包含@def:prec-initial的初始函数$\operatorname{zero}$、$\operatorname{succ}$和$\operatorname{proj}^k_i$，并在复合、原始递归和最小化下封闭。其定义域由@prop:murec-composition-partial给出。
:::

::: lean def:murec-partial-recursive
:::

如同第3章所述，一个函数是部分递归的，当且仅当某个项表示它。这些项就是第3章中的项，再增加一条规则$\operatorname{Mu}(f)$，用于$\mu y \, [\, f(x, y) = 0 \,]$，其中$f$有$k + 1 \ge 2$个参数。我们不需要第3章中的常数递归$\operatorname{Rec}(a, g)$。由于$\operatorname{zero}$和投影函数至少需要一个参数，所以一元递归可以带一个虚的首个参数，包`mu`中$\operatorname{pred}$的项就是这样做的。

::: definition def:murec-total-recursive (完全递归函数)
**完全递归函数**是处处有定义的部分递归函数。如果一个谓词的指示函数是完全递归的，就称这个谓词是*递归的*。
:::

::: lean def:murec-total-recursive
:::

许多书把完全递归函数称为“递归函数”，把指示函数递归的集合称为“递归集”。每个原始递归函数都是完全递归的，因为第3章的规则已包含在本章的规则中。根据@sec:murec-minimization末尾的搜索可知，阿克曼-彼得函数是完全递归的，但不是原始递归的。因此，完全递归函数构成一个更大的类。

## 例

::: proposition prop:murec-inverse (严格递增函数的反函数)
设$f \colon \mathbb{N} \to \mathbb{N}$是总递归且严格递增的。

1. 偏函数$f^{-1}(y) = \mu x \, [\, f(x) = y \,]$是部分递归的。它恰好在$f$的值域上有定义，并且在值域上满足$f(f^{-1}(y)) = y$。
2. $f$的值域是递归集。如果$f$是原始递归函数，则其值域是原始递归集。
:::

::: proof
1. 函数$(y, x) \mapsto |f(x) - y|$是全递归的，而$f^{-1}$是它的最小化。一个严格递增的$f$是一对一的，因此当存在时，$f^{-1}(y)$是具有$f(x) = y$的唯一$x$，否则未定义。
2. 一个严格递增的$f$满足$f(x) \ge x$，通过关于$x$的归纳法。因此$f(x) \ge y$对$x = y$成立，搜索$g(y) = \mu x \, [\, f(x) \ge y \,]$在某个$x \le y$处停止。那么$y$在$f$的值域中当且仅当$f(g(y)) = y$，因为$f(x) < y$对$x < g(y)$成立且$f(x) > f(g(y))$对$x > g(y)$成立。搜索被$y$所限制，因此对于一个原始递归函数$f$，它是@def:prec-bounded-minimization的有界最小化，该测试是原始递归的。
:::

::: lean prop:murec-inverse
:::

对于$f(x) = x^2$，这给出了平方数上的精确平方根。对于$f(n) = p_n$，即@prop:prec-nth-prime所依据的$n$的第 个素数，它给出了素数的一个索引$\mu n \, [\, p_n = y \,]$，这个索引在素数上有定义。

下一个例子展示了一个部分递归函数，目前没有人能用手计算出来。哥德巴赫猜想说，每一个偶数$2n \ge 4$都是两个质数的和。设
$$ \gamma(x) = \mu n \, [\, n \ge 2 \text{ and } 2n \text{ is not the sum of two primes} \,]. $$ {#eq:murec-goldbach}
方括号内的谓词是原始递归的，量词以$2n$为界。因此$\gamma$是部分递归的。它不依赖于$x$：要么它是取值为$n$的常数函数，其中$2n$是最小反例；要么它是空函数，正如猜想所断言的那样。两者都是部分递归的，但没有人知道$\gamma$是哪一种。通过搜索给出的定义只能告诉我们一个函数是部分递归的，不能告诉我们它的定义域。

## 带预算的求值

仅凭@alg:prec-eval的递归无法对含有$\mu$的项求值，因为求值可能永远进行下去。该包中的求值器带有一个调用预算。预算用完时，它会报告“目前未定义”：值可能确实未定义，也可能需要更大的预算，而任何预算都无法区分这两种情况。

::: algorithm alg:murec-eval (带预算求值一个部分递归项)
输入：一个包含$k$个参数$x \in \mathbb{N}^k$的项$t$，以及预算$b$。输出：$t(x)$，或“目前未定义”。

1. 若$b = 0$，报告“目前未定义”；否则从$b$中取$1$
2. 对于初始函数、复合或递归，按@alg:prec-eval执行；一旦某部分报告“目前未定义”，就把它向上传递
3. 对于$\operatorname{Mu}(f)$：对于$y = 0, 1, 2, \dots$，用$b$中剩余的部分计算$f(x, y)$；把“尚未定义”向上传递，返回值为$0$的第一个$y$。
:::

```go file=examples/F5/mu/mu.go region=eval
// Eval returns t(x) when the evaluation needs at most *budget calls, one
// for each application of an initial function or a rule, and takes the calls
// from *budget. It returns ok = false, "undefined so far", when the budget
// runs out; the value is then undefined or needs a larger budget.
func (t *Term) Eval(budget *int, x ...int) (v int, ok bool) {
    if *budget == 0 {
        return 0, false
    }
    *budget--
    switch t.Kind {
    case KZero:
        return 0, true
    case KSucc:
        return x[0] + 1, true
    case KProj:
        return x[t.I-1], true
    case KComp:
        ys := make([]int, len(t.Sub)-1)
        for j, f := range t.Sub[1:] {
            if ys[j], ok = f.Eval(budget, x...); !ok {
                return 0, false
            }
        }
        return t.Sub[0].Eval(budget, ys...)
    case KRec:
        k := len(x) - 1
        h, ok := t.Sub[0].Eval(budget, x[:k]...)
        for y := 0; ok && y < x[k]; y++ {
            h, ok = t.Sub[1].Eval(budget, append(append([]int{}, x[:k]...), y, h)...)
        }
        return h, ok
    default: // KMu: try y = 0, 1, 2, ... in turn
        for y := 0; ; y++ {
            v, ok := t.Sub[0].Eval(budget, append(append([]int{}, x...), y)...)
            if !ok {
                return 0, false
            }
            if v == 0 {
                return y, true
            }
        }
    }
}
```

每次调用占用一个预算单位，因此第3步的循环会结束：要么某个$f(x, y)$是$0$，要么预算耗尽。如果$t(x)$有定义，就存在足够大的预算，即求值所进行的调用次数。如果$t(x)$未定义，则所有预算都会耗尽。因此，使得求值器返回值的$(x, b)$的集合是可判定的，并且$t(x)$有定义当且仅当某个$b$属于该集合。第8章将这种形式“当某次搜索成功时有定义”归为一类集合。

@fig:murec-search、$\operatorname{Mu}(\operatorname{sq})$ 的整数平方根，通过使用加法、乘法和 $\mathbin{\dot -}$ 构造出 $\operatorname{sq}(x, y) = (x + 1) \mathbin{\dot -} (y + 1)^2$，可在 $x = 10$ 处以 $604$ 次调用的预算得到 $3$，并在 $603$ 处报告“尚未定义”。对于 $\mu y \, [\, x + 1 = 0 \,]$，$\operatorname{Mu}(\operatorname{succ} \circ \operatorname{proj}^2_1)$ 在任意预算下均报告“尚未定义”。

::: check chk:murec-partial
1. 设$f$处处未定义。$\operatorname{proj}^2_1(x, f(x))$和$\operatorname{Rec}(\operatorname{proj}^1_1, f')(x, y)$在何处有定义，$f'(x, z, w) \simeq f(w)$呢？
2. 使用@prop:murec-inverse判断$50$是否为$x \mapsto x^2 + 1$的值。
3. 为什么任何预算都无法区分“未定义”与“需要更多调用”？
:::
