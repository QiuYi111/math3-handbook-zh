---
title: 韦达跳跃
---

本章开头把一个方程的解变成了一个更小的解。做法是：把二次方程的一个根换成另一个根。$x^2 - sx + q = 0$的两根之和为$s$，两根之积为$q$，所以不需要解方程，由一个根就能得到另一个根。

::: definition def:oly-vieta-jump (韦达跳跃)
设 $F(x, y) = x^2 - B(y) x + C(y)$，其中 $B$ 和 $C$ 是具有整数系数的多项式。若 $(x, y)$ 是 $F(x, y) = 0$ 的整数解，则
$$
x' = B(y) - x, \qquad \text{and} \qquad x' = C(y)/x \ \text{ if } x \neq 0 ,
$$
就是另一个根，并且$(x', y)$也是整数解。由$(x, y)$到$(x', y)$的这一步，或在$y$中同样的这一步，叫做韦达跳跃。利用这种跳跃的下降法（@prop:dio-descent）称为**韦达跳跃**。
:::

$x'$的第一种形式说明它是整数。第二种形式给出它的大小和符号的范围。这就是开头的问题。

::: proposition prop:oly-imo1988 (IMO 1988 第6题)
如果$a$和$b$是正整数，且$k = (a^2 + b^2)/(ab + 1)$是整数，则$k$是平方数。
:::

::: proof
假设$k$不是平方数。在$x^2 + y^2 = k(xy + 1)$的所有正整数解中（其中包括$(a, b)$），选取一个$x + y$最小的解，并按对称性令$x \geq y$。方程$t^2 - ky \cdot t + (y^2 - k) = 0$的另一个根是
$$
x' = ky - x = \frac{y^2 - k}{x} .
$$
它不是 0，因为$y^2 \neq k$。如果$x' < 0$，那么$x'^2 + y^2 = k(x'y + 1) \leq 0$，这是不成立的。所以$x' \geq 1$，且$x' < y^2/x \leq x$。于是$(x', y)$是正整数解，且满足$x' + y < x + y$，这与$(x, y)$的取法矛盾。
:::

恩格尔说，澳大利亚问题委员会的六名成员都没能解出这道题，而在奥林匹克竞赛中，有十一名学生给出了完整的解法[@engel1998]。商数为$k = m^2$的解经过同样的下降，最终会到达$(m, 0)$或$(0, m)$，如@fig:oly-vieta-descent所示。反过来看，所有解都来自$x_0 = 0$、$x_1 = m$和$x_{i+1} = m^2 x_i - x_{i-1}$。

::: figure fig:oly-vieta-descent {fig=t1-oly-vieta-descent width=0.55}
在$k = 4$和$k = 9$的情形下，$x^2 - kxy + y^2 = k$的下降过程（对数坐标）。每次跳跃把较大的项换成另一个根，所以路径每一步都穿过对角线$x = y$。对于$k = 4$，路径从$(21728, 5822)$下降到$(8, 2)$；对于$k = 9$，路径从$(18957, 2133)$到$(3, 27)$。再跳跃一次，就得到一个项 0。
:::

## 马尔可夫三元组

1879年，马尔可夫研究了这个方程
$$
x^2 + y^2 + z^2 = 3xyz
$$
在他关于二次型的工作中[@markov1879; @markov1880]。正整数解称为**马尔科夫三元组**，它的各项称为马尔科夫数。固定$x$和$y$时，这个方程是关于$z$的二次方程，两根之和为$3xy$，所以$z \mapsto 3xy - z$是一种韦达跳跃；对$x$和$y$也一样。从$(1, 1, 1)$出发，依次跳跃得到$(1, 1, 2)$，再得到$(1, 2, 5)$，接着得到$(1, 5, 13)$和$(2, 5, 29)$。

::: theorem thm:oly-markov-tree (马尔可夫树)
把马尔可夫三元组写成$x \leq y \leq z$。如果它不是$(1, 1, 1)$或$(1, 1, 2)$，那么$x < y < z$，跳跃$z \mapsto 3xy - z$就得到一个马尔可夫三元组，其最大项为$y < z$。因此，每个马尔可夫三元组都可以由$(1, 1, 1)$经过一串韦达跳跃得到。
:::

::: proof
若$x = y$，则$z^2 = x^2(3z - 2)$，所以$x \mid z$。结合$z = xw$可得$w^2 = 3xw - 2$，所以$w \mid 2$。于是$w = 1$给出$(1, 1, 1)$，$w = 2$给出$(1, 1, 2)$。若$x < y = z$，则$x^2 = y^2(3x - 2) \geq y^2$，这为假。所以$x < y < z$。

$f(t) = t^2 - 3xy \cdot t + x^2 + y^2$的根是$z$和$z' = 3xy - z = (x^2 + y^2)/z > 0$。又因为$f(y) = x^2 - y^2(3x - 2) \leq x^2 - y^2 < 0$，所以$y$严格位于两根之间：$z' < y < z$。新的三元组$x, z', y$的最大项是$y$。重复这一过程，最大项不断减小，直到到达$(1, 1, 2)$或$(1, 1, 1)$，而$(1, 1, 2)$跳跃到$(1, 1, 1)$。把这条链反过来，就证明了最后的结论。
:::

由$x < y < z$，$x$和$y$的跳跃分别得到$3yz - x > z$和$3xz - y > z$。所以除前三个以外，每个三元组都有一个较小的邻项和两个较大的邻项，这些三元组构成@fig:oly-markov-tree中的树。小于1000的马尔科夫数是 1, 2, 5, 13, 29, 34, 89, 169, 194, 233, 433, 610 和 985。分支$(1, 5, 13), (1, 13, 34), \dots$由斐波那契数组成，分支$(2, 5, 29), (2, 29, 169), \dots$由佩尔数组成。

::: figure fig:oly-markov-tree {fig=t1-oly-markov-tree width=1.0}
深度为5的马尔可夫树。在$(1, 1, 1)$、$(1, 1, 2)$和$(1, 2, 5)$之后，每个三元组$(x, y, z)$有两个子节点$(x, z, 3xz - y)$和$(y, z, 3yz - x)$。最底部的分支保持$x = 1$，由奇数下标的斐波那契数组成。
:::

弗罗贝尼乌斯于1913年猜想，每个马尔科夫数都只在一个三元组中作为最大项出现。这一唯一性猜想至今仍未解决[@aigner2013]。@alg:oly-markov用跳跃列出这棵树，测试则把它与搜索所有不超过200的三元组的结果进行比对。

::: algorithm alg:oly-markov (有上界的马尔可夫三元组)
1. 给定上界$L$；建立一个队列，初始为$(1, 1, 1)$
2. 当队列不为空时，从中取出一个三元组$(x, y, z)$
3. | 对跳到$(3yz - x, y, z)$、$(x, 3xz - y, z)$、$(x, y, 3xy - z)$的每一次跳跃
4. | | 对新的三元组进行排序；如果其最大项不超过 $L$ 且是新的，则将其加入队列
5. 返回出现过的所有三元组
:::

```go file=examples/T1/olympiad/olympiad.go region=markov
// Triple is a solution x <= y <= z of x^2 + y^2 + z^2 = 3xyz.
type Triple [3]int64

// Markov returns the Markov triples with largest entry at most limit. It
// starts at (1, 1, 1) and jumps each entry to its other root:
// z -> 3xy - z, and likewise for x and y. A jump that makes the largest
// entry larger leads to a child in the tree.
func Markov(limit int64) []Triple {
    sorted := func(x, y, z int64) Triple {
        t := Triple{x, y, z}
        slices.Sort(t[:])
        return t
    }
    seen := map[Triple]bool{{1, 1, 1}: true}
    queue := []Triple{{1, 1, 1}}
    for len(queue) > 0 {
        t := queue[0]
        queue = queue[1:]
        x, y, z := t[0], t[1], t[2]
        for _, u := range []Triple{
            sorted(3*y*z-x, y, z), sorted(x, 3*x*z-y, z), sorted(x, y, 3*x*y-z),
        } {
            if u[2] <= limit && !seen[u] {
                seen[u] = true
                queue = append(queue, u)
            }
        }
    }
    out := make([]Triple, 0, len(seen))
    for t := range seen {
        out = append(out, t)
    }
    slices.SortFunc(out, func(s, t Triple) int {
        return cmp.Or(cmp.Compare(s[2], t[2]), cmp.Compare(s[1], t[1]), cmp.Compare(s[0], t[0]))
    })
    return out
}
```

::: check chk:oly-vieta
1. 验证$(27, 240)$在$k$为整数时满足$x^2 + y^2 = k(xy + 1)$，并向下跳跃到一个项 0。
2. 求$(5, 29, 433)$在马尔可夫树中的子节点。
3. 证明：满足$x \leq y \leq z$的马尔可夫三元组$(x, y, z)$有$\gcd(x, y) = 1$。
:::
