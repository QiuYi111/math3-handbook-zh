---
title: 勾股数组
---

::: definition def:dio-pythagorean-triple (勾股数组)
勾股数组是满足$a^2 + b^2 = c^2$的正整数三元组$(a, b, c)$。由勾股定理，它们就是以整数为边长的直角三角形的三边长。
:::

若$(a, b, c)$是勾股数组，则对每个$k \geq 1$，$(ka, kb, kc)$也是勾股数组。反之，若$d$整除$a$、$b$、$c$中的两个，则$d^2$整除第三个的平方，所以$d$整除第三个。因此可以除以公因数，归结为下面的情形。

::: definition def:dio-primitive (本原勾股数组)
勾股数组$(a, b, c)$若满足$\gcd(a, b) = 1$，就称为**本原勾股数组**。此时也有$\gcd(a, c) = \gcd(b, c) = 1$。
:::

在本原勾股数组中，$a$和$b$不会都是偶数。它们也不会都是奇数，否则$a^2 + b^2 \equiv 2 \pmod 4$就会成为一个平方数。所以恰有一条直角边为偶数，而$c$为奇数。我们把奇数边列在前面。

::: theorem thm:dio-pythagorean (本原勾股数组)
满足$b$为偶数的本原勾股数组$(a, b, c)$恰好是
$$
a = m^2 - n^2, \qquad b = 2mn, \qquad c = m^2 + n^2,
$$
其中$m > n > 0$是互质且奇偶性相反的整数。不同的数对$(m, n)$给出不同的勾股数组。
:::

::: proof
设$(a, b, c)$是本原勾股数组，且$b$为偶数。则$c - a$和$c + a$都是偶数，并且
$$
\left(\frac b2\right)^2 = \frac{c + a}{2} \cdot \frac{c - a}{2} .
$$
令$u = (c + a)/2$，$v = (c - a)/2$。$u$与$v$的公因数也整除$u + v = c$和$u - v = a$，所以$\gcd(u, v) = 1$。由唯一分解定理，两个互质的正整数若乘积是平方数，则它们都是平方数。所以$u = m^2$、$v = n^2$，且$m > n > 0$、$\gcd(m, n) = 1$。于是$c = m^2 + n^2$、$a = m^2 - n^2$、$b = 2mn$。由于$c$是奇数，$m$和$n$奇偶性相反。

反之，设$m$和$n$满足上述条件。恒等式$(m^2 - n^2)^2 + (2mn)^2 = (m^2 + n^2)^2$给出一个勾股数组，且$a$为奇数。若素数$p$整除$a$和$c$，则$p$为奇数，并且整除$2m^2 = c + a$和$2n^2 = c - a$，所以$p$整除$m$和$n$。这不可能，因此该勾股数组是本原的。最后，由$m^2 = (c + a)/2$和$n^2 = (c - a)/2$可以从勾股数组反推出$m$和$n$。
:::

数对$(2, 1)$、$(3, 2)$、$(4, 1)$、$(4, 3)$、$(5, 2)$分别给出$(3, 4, 5)$、$(5, 12, 13)$、$(15, 8, 17)$、$(7, 24, 25)$和$(21, 20, 29)$。数对$(3, 1)$被排除：它给出$(8, 6, 10)$，是$(4, 3, 5)$的两倍。

## 圆上的有理点

将$a^2 + b^2 = c^2$除以$c^2$，得到单位圆$x^2 + y^2 = 1$上一个坐标为有理数的点$(a/c, b/c)$。所以勾股数组对应于单位圆上的有理点。这些点可以用几何方法找到。单位圆上有一个有理点$(-1, 0)$。过这个点、斜率为有理数$t$的直线与圆交于另一个点，这个点也是有理点（@fig:dio-rational-circle）。

::: figure fig:dio-rational-circle {fig=t1-dio-rational-circle width=0.45}
过点$(-1, 0)$、斜率为$t = 1/2$的直线与单位圆再次交于点$(3/5, 4/5)$。这个点给出勾股数组$(3, 4, 5)$。
:::

::: proposition prop:dio-rational-circle (圆的有理点)
坐标为有理数的$x^2 + y^2 = 1$的点是$(-1, 0)$和
$$
\left( \frac{1 - t^2}{1 + t^2}, \frac{2t}{1 + t^2} \right), \qquad t \in \mathbb{Q} .
$$
:::

::: proof
将$y = t(x + 1)$代入$x^2 + y^2 = 1$。得到$x^2 - 1 + t^2 (x + 1)^2 = 0$，即$(x + 1)\bigl((1 + t^2) x - (1 - t^2)\bigr) = 0$。根$x = -1$对应已知点，另一个根是$x = (1 - t^2)/(1 + t^2)$，其中$y = t(x + 1) = 2t/(1 + t^2)$。当$t$是有理数时，这些点是有理点。反之，若$(x, y) \neq (-1, 0)$是有理点，则$x \neq -1$，斜率$t = y/(x + 1)$是有理数，并可由它反推出$(x, y)$。
:::

取$t = n/m$时，点为$\bigl((m^2 - n^2)/(m^2 + n^2), 2mn/(m^2 + n^2)\bigr)$，这又是@thm:dio-pythagorean中的公式。这个几何证明适用于任何有一个有理点的圆锥曲线，如@sec:dio-conics所示。

## 巴比伦泥板

已知最古老的勾股数组列表是普林顿322号泥板，现藏于哥伦比亚大学。它约在公元前1800年写于伊拉克南部的拉尔萨城 [@robson2002]。泥板的十五行给出了边长用六十进制数字表示的直角三角形的短边$s$和斜边$d$。少数条目抄写有误，@fig:dio-plimpton给出了改正后的各行。

::: figure fig:dio-plimpton {fig=t1-dio-plimpton width=0.95}
普林顿322（Plimpton 322）泥板上的各行，用现代数字表示：短边$s$、对角线$d$和长边$l$，其中长边并未刻在泥板上。彩色标出的条目是根据[@robson2002]对抄写错误的更正。
:::

三元组并不小：第四行是$(12709, 13500, 18541)$。它们不可能通过尝试得到。每一行都来自一个数$x$及其倒数，结合$s/l = (x - 1/x)/2$和$d/l = (x + 1/x)/2$[@robson2002]。通过$x = m/n$，这些就是@thm:dio-pythagorean除以$2mn$的公式。$x$的值从第一行的$12/5$递减到最后一行的$9/5$。罗布森认为，这块泥板是一份教师列出的问题清单，而不是三元组的理论[@robson2002]。

## 本原勾股三元组之树

每个本原三元组$(a, b, c)$只要其$a$为奇数且不等于$(3, 4, 5)$，就都有一个父三元组，因此这些三元组构成一棵树。B·贝格伦（B. Berggren）于1934年描述了这棵树[@berggren1934]。
$$
\begin{aligned} A(a, b, c) &= (a - 2b + 2c,\ 2a - b + 2c,\ 2a - 2b + 3c), \\ B(a, b, c) &= (a + 2b + 2c,\ 2a + b + 2c,\ 2a + 2b + 3c), \\ C(a, b, c) &= (-a + 2b + 2c,\ -2a + b + 2c,\ -2a + 2b + 3c) \end{aligned}
$$
把一个$a$为奇数的本原三元组，映射成另一个斜边更大的本原三元组。@fig:dio-berggren-tree展示了树的前三层。每个映射都保持$a^2 + b^2 - c^2$不变。对于$(3, 4, 5)$以外、且$a$为奇数的本原三元组，三个逆映射中恰好有一个各项均为正，并使$c$变小。@exr:dio-berggren证明了每一个$a$为奇数的本原三元组都在树中恰好出现一次。

::: figure fig:dio-berggren-tree {fig=t1-dio-berggren-tree width=0.95}
本原勾股三元组之树的前三层。映射$A$、$B$、$C$分别把每个三元组送到它的三个子三元组，从左到右排列。每个三元组中奇数脚都排在最前面。
:::

::: algorithm alg:dio-triples (用这棵树列出本原三元组)
1. 给定上界$M$
2. 把$(3, 4, 5)$放入栈中
3. 当栈非空时
4. | 从栈中取出一个三元组$(a, b, c)$
5. | 若 $c \leq M$
6. | | 输出三元组
7. | | 把$A(a, b, c)$、$B(a, b, c)$和$C(a, b, c)$压入栈中
:::

Go 函数`Triples`实现该算法，并按$c$对结果排序。它的测试对$c \leq 10^4$把它与@thm:dio-pythagorean作比较：

```go file=examples/T1/dio/dio.go region=triples
// Triples returns every primitive Pythagorean triple (a, b, c) with a odd and
// c <= max. It starts at (3, 4, 5) and applies the three maps of Berggren's
// tree. Each map sends a primitive triple with a odd to another one with a
// larger c, and every such triple other than (3, 4, 5) has exactly one
// parent, so each triple appears once.
func Triples(max int64) []Triple {
    var out []Triple
    stack := []Triple{{3, 4, 5}}
    for len(stack) > 0 {
        t := stack[len(stack)-1]
        stack = stack[:len(stack)-1]
        if t.C > max {
            continue
        }
        out = append(out, t)
        a, b, c := t.A, t.B, t.C
        stack = append(stack,
            Triple{a - 2*b + 2*c, 2*a - b + 2*c, 2*a - 2*b + 3*c},
            Triple{a + 2*b + 2*c, 2*a + b + 2*c, 2*a + 2*b + 3*c},
            Triple{-a + 2*b + 2*c, -2*a + b + 2*c, -2*a + 2*b + 3*c})
    }
    sort.Slice(out, func(i, j int) bool {
        if out[i].C != out[j].C {
            return out[i].C < out[j].C
        }
        return out[i].A < out[j].A
    })
    return out
}
```

::: check chk:dio-pythagoras
1. 哪一对$(m, n)$对应三元组$(20, 21, 29)$？
2. 列出满足$c < 50$的本原三元组。
3. 哪个$t$在@prop:dio-rational-circle中的值对应点$(5/13, 12/13)$？
:::
