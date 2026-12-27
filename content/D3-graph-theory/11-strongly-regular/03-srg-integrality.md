---
title: 整数性条件
---

重数$f$和$g$计数的是特征向量，因此它们是整数。@eq:srg-multiplicities中含有平方根，这为参数集提供了一个有力的检验。

::: theorem thm:srg-integrality (整数性条件) {lean="none: rests on the multiplicities of the eigenvalues"}
设$G$是一个具有参数$(n, k, a, c)$和$k < n - 1$的连通强正则图，则下列情形之一成立：

1. $f = g$，参数为$(4c + 1, 2c, c - 1, c)$；
2. $\Delta$是一个完全平方数，且$r$和$s$是整数。
:::

::: proof
假设 $f \ne g$。由 @eq:srg-multiplicities可知，$g - f = (2k + (n - 1)(a - c))/\sqrt\Delta$是一个非零整数，因此 $\sqrt\Delta$是有理数。一个整数的平方根是有理数，当且仅当该整数是完全平方数。所以 $\sqrt\Delta$是整数，且 $r$和 $s$是 @eq:srg-quadratic的有理根。首一多项式且系数为整数的有理根必为整数，因此 $r$和 $s$都是整数。

假设 $f = g$。则 $2k + (n - 1)(a - c) = 0$，所以 $a - c = -2k/(n - 1)$。由于 $0 < 2k < 2(n - 1)$，整数 $a - c$严格位于 $-2$ 和 $0$ 之间。因此 $a - c = -1$ 且 $n - 1 = 2k$。现在 @eq:srg-relation 写作 $k(k - a - 1) = kc$，所以 $k = a + c + 1 = 2c$。故 $a = c - 1$ 且 $n = 2k + 1 = 4c + 1$。
:::

::: definition def:srg-conference-graph (会议图)
具有参数$(4c + 1, 2c, c - 1, c)$的强正则图，对于某些$c \ge 1$而言，称为**会议图**。
:::

::: lean def:srg-conference-graph
:::

圈 $C_5$ 是 $c = 1$ 的会议图，其特征值 $\frac12(-1 \pm \sqrt5)$ 是无理数。@sec:srg-paley 为每个满足 $p \equiv 1 \pmod 4$ 的素数 $p$ 构造了一个会议图。@sec:srg-eigenvalues 的表格中所有其他图的特征值都是整数，正如该定理所述。

该条件排除了大量满足@eq:srg-relation的参数组。以$(17, 4, 0, 1)$为例。由于$4 \cdot 3 = 12 \cdot 1$，该关系成立。但$\Delta = 1 + 12 = 13$不是完全平方数，而$f = g$需要$k = 8$。因此不存在具有这些参数的图。具有$(17, 4, 0, 1)$的图将是一个有17个顶点、度为4、围长为5、直径为2的正则图，而@sec:srg-moore说明了它为何不成立。

## 更多条件

有些参数组通过了两个检验，却仍然没有对应的图。关于这一主题的专著 [@brouwer2012，第9章] 中还有两个条件。我们不加证明地陈述它们。

::: theorem thm:srg-krein (Krein 条件与绝对上界) {lean="none: needs the Bose-Mesner algebra and its idempotents; the proof is long"}
设$G$是一个参数为$(n, k, a, c)$的强正则图，其阶数为$0 < c < k < n - 1$，特征值为$r^f$和$s^g$。则
$$ (r + 1)(k + r + 2rs) \le (k + r)(s + 1)^2 , \qquad (s + 1)(k + s + 2rs) \le (k + s)(r + 1)^2 , $$ {#eq:srg-krein}
以及 $n \le \frac12 f(f + 3)$ 和 $n \le \frac12 g(g + 3)$。
:::

参数组$(28, 9, 0, 4)$满足该关系，因为$9 \cdot 8 = 18 \cdot 4$。这里$\Delta = 36$，所以$r = 1$和$s = -5$，其中$f = 21$和$g = 6$。这些是整数。第二个Krein不等式写作$(-4)(-6) \le 4 \cdot 4$，即$24 \le 16$，这是不成立的。

这些测试共同构成一个步骤。

::: algorithm alg:srg-feasible (一个参数集的检验方法)
输入：四个整数 $(n, k, a, c)$。

1. 若非$0 < c < k < n - 1$且$0 \le a < k$，则输出无
2. 如果 $k(k - a - 1) \ne (n - k - 1)c$，输出否
3. 设$t = 2k + (n - 1)(a - c)$；若$t \ne 0$，则输出“否”，除非$\Delta$是完全平方数且$r$、$s$、$f$和$g$均为整数。
4. 计算 $r$、$s$、$f$ 和 $g$；若 @eq:srg-krein 不成立，或 $n$ 超过两个绝对上界之一，则输出否
5. 输出是
:::

通过检验的集合称为[可行参数集]{.idx}。该检验假设满足 $c > 0$，因此图是连通的，且满足 $c < k$，因此其补图也是连通的（@exr:srg-disconnected）。函数 `Feasible` 在 `examples/D3/srg` 中实现了这一过程：

```go file=examples/D3/srg/srg.go region=feasible
if !(0 < c && c < k && k < n-1 && 0 <= a && a < k) {
    return false, "range"
}
if k*(k-a-1) != (n-k-1)*c {
    return false, "relation"
}
disc := (a-c)*(a-c) + 4*(k-c)
t := 2*k + (n-1)*(a-c) // (g - f) times the square root of disc
if t != 0 {            // not a conference graph: the eigenvalues must be integers
    d, square := isqrt(disc)
    if !square || (a-c+d)%2 != 0 {
        return false, "integrality"
    }
    r, s := (a-c+d)/2, (a-c-d)/2
    if (-k-(n-1)*s)%(r-s) != 0 || (k+(n-1)*r)%(r-s) != 0 {
        return false, "integrality"
    }
}
r, s, f, g := Eigen(p)
const eps = 1e-9
kf := float64(k)
if (r+1)*(kf+r+2*r*s) > (kf+r)*(s+1)*(s+1)+eps || (s+1)*(kf+s+2*r*s) > (kf+s)*(r+1)*(r+1)+eps {
    return false, "krein"
}
if float64(n) > f*(f+3)/2+eps || float64(n) > g*(g+3)/2+eps {
    return false, "absolute"
}
return true, ""
```

整数$r$和$s$来自整数平方根，因此第3步无需浮点运算。Krein步使用浮点运算，带有较小的容差，因为会议图具有无理特征值。测试列出了56组可行参数，其中包含$n \le 50$。一组可行参数未必对应一个图，注释中给出了两组这样的例子。

::: check chk:srg-integrality
1. 证明$(21, 10, 4, 5)$通过@eq:srg-relation，并判断它是会议图还是具有整数特征值。
2. 证明$(15, 4, 1, 1)$不满足@alg:srg-feasible，并找出它是在哪一步失败的。
:::
