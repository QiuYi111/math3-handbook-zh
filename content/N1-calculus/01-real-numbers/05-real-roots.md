---
title: 平方根与n次根
---

在中学，$\sqrt{2}$是平方为2的数，计算器显示$1.4142135\dots$。这两种说法都不能说明这样的数存在。在$\mathbb{Q}$中它不存在。现在我们来证明它在$\mathbb{R}$中存在，并且每个正数都恰有一个正的$n$次根。证明取@sec:rationals-not-enough的集合，把它看作实数集合，然后证明它的上确界就是这个根。

## 上确界证明

我们需要一个代数事实。对满足$0 \le a < b$的数以及整数$n \ge 1$，
$$ b^n - a^n = (b - a)\bigl(b^{n-1} + b^{n-2}a + \dots + a^{n-1}\bigr) , $$
第二个因式中的每一个$n$项最多为$b^{n-1}$。所以
$$ 0 < b^n - a^n \le n\, b^{n-1} (b - a) . $$ {#eq:reals-power-difference}
换句话说：在$[0, b]$上，幂$t^n$的增长最多是$t$的增长的$n b^{n-1}$倍。左边的不等式说明，$t \mapsto t^n$在满足$t \ge 0$的数上是严格递增的。

::: theorem thm:reals-nth-root (n次方根的存在性)
设$x > 0$为一个实数，$n \ge 1$为一个整数。则存在唯一的实数$y > 0$满足$y^n = x$。
:::

::: proof
唯一性由@eq:reals-power-difference得出：若$0 < y_1 < y_2$，则$y_1^n < y_2^n$，因此至多存在一个正的$y$满足$y^n = x$。

为证明存在性，设 $A = \{ t > 0 : t^n < x \}$。集合 $A$ 非空：数 $t = x / (1 + x)$ 满足 $0 < t < 1$ 和 $t < x$，所以 $t^n \le t < x$。集合 $A$ 有上界 $1 + x$：若 $t \ge 1 + x$，则 $t > 1$，所以 $t^n \ge t > x$，从而 $t \notin A$。由完备性，$A$ 有上确界 $y$，且 $y \ge x/(1+x) > 0$。我们证明 $y^n < x$ 和 $y^n > x$ 都不成立。

假设 $y^n < x$。选择 $h$，满足 $0 < h < 1$ 和
$$ h < \frac{x - y^n}{n (y + 1)^{n-1}} . $$
由@eq:reals-power-difference及$a = y$与$b = y + h$，
$$ (y + h)^n - y^n \le n (y + h)^{n-1} h \le n (y + 1)^{n-1} h < x - y^n . $$
所以 $(y + h)^n < x$ 和 $y + h \in A$。这与 $y$ 是 $A$ 的上界相矛盾。

假设 $y^n > x$。设
$$ k = \frac{y^n - x}{n y^{n-1}} . $$
于是 $0 < k < y$，因为 $y^n - x < y^n \le n y^n$。对每个满足 $t < y$ 的 $t \ge y - k$，由 @eq:reals-power-difference 取 $a = t$，且 $b = y$，可得
$$ y^n - t^n \le n y^{n-1} (y - t) \le n y^{n-1} k = y^n - x , $$
所以 $t^n \ge x$ 和 $t \notin A$。每一个 $t \ge y$ 都有 $t^n \ge y^n > x$。因此，$A$ 中没有元素是 $\ge y - k$，而 $y - k$ 是 $A$ 的上界，且小于 $y$。这与 $y$ 是最小上界矛盾。

所以 $y^n = x$。
:::

::: lean thm:reals-nth-root
:::

我们把根写作$\sqrt[n]{x}$或$x^{1/n}$，并记$\sqrt{x}$表示$n = 2$。我们还规定$\sqrt[n]{0} = 0$。取$x = 2$和$n = 2$，该定理给出一个实数$\sqrt{2}$，F1第3章表明它不是有理数。所以$\mathbb{R}$严格大于$\mathbb{Q}$，而$\mathbb{R} \setminus \mathbb{Q}$中的数就是无理数。

这个证明在某一点上仿照了@prop:reals-rationals-gap的论证。那里用间隙附近的数来说明没有有理数是最小上界。这里，同样的估计说明，现已存在的那个上确界不可能在根的任一侧。所以它就是根。@fig:reals-root-bisection(a) 画出了证明中的集合$A$。

::: figure fig:reals-root-bisection {fig=n1-root-bisection width=1}
求2的平方根的两种方法。(a) 集合$A = \{t > 0 : t^2 < 2\}$是数轴上脚在$y = t^2$的曲线上、曲线位于直线$y = 2$下方的部分；它的上确界是$\sqrt{2}$。(b) 在$[1, 2]$上二分：每步把区间减半，保留含$\sqrt{2}$的那一半。图中从上往下画出了前七个区间。
:::

## 二分法

证明不给出具体数字。二分法用精确有理数运算，可以给出任意多位数字。从区间$[a, b]$开始，它满足$a^2 < 2 \le b^2$，例如$[1, 2]$。考察中点$m$。如果$m^2 < 2$，根在$[m, b]$；否则根在$[a, m]$。保留含根的那一半区间，重复这个步骤。

::: algorithm alg:reals-bisection-sqrt (平方根的二分法)
1. 给定$x > 0$和$a < b$，满足$a^2 < x \le b^2$
2. 重复 $n$ 次
3. | 集合 $m = (a + b)/2$
4. | 如果 $m^2 < x$ 则设 $a = m$，否则设 $b = m$
5. 返回 $[a, b]$
:::

每一步都保持规则$a^2 < x \le b^2$，所以根$\sqrt{x}$始终在$[a, b]$中，这由@thm:reals-nth-root的唯一性部分可知。经过$k$步后，区间长度为$(b - a)/2^k$。对于$\sqrt{2}$，从$[1, 2]$开始，前几步是：

| $k$ | $a_k$ | $b_k$ | $b_k - a_k$ |
| --- | --- | --- | --- |
| 0 | $1$ | $2$ | $1$ |
| 1 | $1$ | $3/2 = 1.5$ | $1/2$ |
| 2 | $5/4 = 1.25$ | $3/2$ | $1/4$ |
| 3 | $11/8 = 1.375$ | $3/2$ | $1/8$ |
| 4 | $11/8$ | $23/16 = 1.4375$ | $1/16$ |
| 5 | $45/32 = 1.40625$ | $23/16$ | $1/32$ |
| 6 | $45/32$ | $91/64 = 1.421875$ | $1/64$ |
| 7 | $181/128 = 1.4140625$ | $91/64$ | $1/128$ |

经过七步后，我们知道$1.4140 < \sqrt{2} < 1.4219$。每一步多给出一位二进制数字，所以得到一位十进制数字大约需要$\log_2 10 \approx 3.3$步。由于$2^{-107} < 10^{-32}$，107步就能给出$\sqrt{2}$的30位小数，还留有余量。示例中的Go函数`SqrtBisect`用`math/big`的精确有理数运行@alg:reals-bisection-sqrt，所以不会引入舍入误差。它的测试会检查上面的表，还会检查第110个区间给出的$\sqrt{2} = 1.414213562373095048801688724210$在30位小数上是否准确。

```go file=examples/N1/bisection/sqrt.go region=bisect
lo, hi := new(big.Rat).Set(a), new(big.Rat).Set(b)
out := [][2]*big.Rat{{lo, hi}}
for k := 0; k < n; k++ {
    m := new(big.Rat).Add(lo, hi)
    m.Quo(m, two) // the midpoint
    sq := new(big.Rat).Mul(m, m)
    if sq.Cmp(x) < 0 {
        lo = m // m*m < x: the root lies to the right of m
    } else {
        hi = m // m*m >= x: the root is m or lies to its left
    }
    out = append(out, [2]*big.Rat{lo, hi})
}
return out
```

分数的分母越来越大：第110个区间的端点，其分母大约有34位数字。精确运算很可靠，代价是数值规模变大。第6章对任意连续函数用浮点数做二分法，第13章将它与更快的方法作比较。

只要我们已知长度趋于0的嵌套区间相交于一点，二分法也就再次证明了该定理。这正是下一节的主题。

::: check chk:real-roots
1. 为什么证明中的集合$A$包含数$x/(1+x)$？
2. 对$x = 3$，从$[1, 2]$开始运行两步@alg:reals-bisection-sqrt。
3. 从$[1, 2]$开始做二分法，要多少步才能使$\sqrt{2}$的误差在$10^{-6}$以内？
:::
