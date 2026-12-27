---
title: 纳格尔-卢茨定理
---

除法多项式可以找出给定阶的扭点，但不说明该尝试哪些阶。在$\mathbb{Q}$上，纳格尔-卢茨定理解决了这个问题：它给出一个有限的候选点列表，这些点的坐标都是整数。

## 定理的表述

::: theorem thm:tors-nagell-lutz (纳格尔-卢茨定理)
设$E : y^2 = x^3 + ax + b$，其中$a, b \in \mathbb{Z}$，且$D = 4a^3 + 27b^2 \neq 0$。设$P = (x, y) \in E(\mathbb{Q})$为有限阶点。则$x$和$y$都是整数，并且要么$y = 0$，要么$y^2$整除$D$。
:::

这是**纳格尔-卢茨定理**。$E$的判别式是$\Delta = -16D$，所以$D \neq 0$说明$E$是一个椭圆曲线。证明见@sec:tors-proof。以下是它的四个步骤。

1. 有理点可以写成$x = m/e^2$和$y = n/e^3$，两者都已约到最简形式，且具有相同的$e$。
2. 对每个素数$p$，满足$p \mid e$的点连同$O$构成子群$E(p)$，其中除$O$外没有挠元素。
3. 所以，一个扭点具有$e = 1$：它的坐标是整数。
4. 若$P$是挠元素且$y \neq 0$，则$2P$是挠元素且$2P \neq O$。因此$x(2P)$也是整数，且作为多项式间的恒等式，迫使$y^2 \mid D$成立。

第4步基于如下恒等式
$$ (3x^2 + 4a)(x^4 - 2ax^2 - 8bx + a^2) - (3x^3 - 5ax - 27b)(x^3 + ax + b) = 4a^3 + 27b^2 , $$ {#eq:tors-identity}
在$\mathbb{Z}[a, b, x]$中成立，可通过展开验证。在第一个乘积中，因子$x^4 - 2ax^2 - 8bx + a^2$由$4y^2x(2P)$乘以@eq:tors-double-x得到。在第二个乘积中，因子$x^3 + ax + b$为$y^2$。

每个假设都很重要。系数必须是整数。点$(2, 3)$在$y^2 = x^3 + 1$上的阶为6，代入$x = 4x'$、$y = 8y'$后，曲线变为$y'^2 = x'^3 + \tfrac{1}{64}$，其中同一个点是$(\tfrac12, \tfrac38)$。

简写形式也很重要。对于系数为整数的一般韦尔斯特拉斯方程，扭点的分母中可能出现因子2，此时命题需要修改 [@silverman2009，第八章第7节]。

这个定理不是逆命题。通过测试的候选者不一定具有有限阶，如下例所示。

## 使用该定理

定理给出有限的候选列表：满足$y^2 \mid D$的整数$y = 0$和$y > 0$，以及每个这样的值对应的$x^3 + ax + b - y^2$的整数根$x$。一个点是扭点，当且仅当它的倍数始终是候选点，并且最终达到$O$。如果某个倍数$kP \neq O$不是候选点，那么$kP$不是扭点，因此$P$也不是扭点。

::: proposition prop:tors-x3-plus-1 (y^2 = x^3 + 1 的扭点)
在$y^2 = x^3 + 1$上，$E(\mathbb{Q})$的挠子群是阶为6的循环群@prop:glaw-e1-z6，由$(2, 3)$生成。
:::

::: proof
这里 $a = 0$ 和 $b = 1$，所以 $D = 27$。整数 $y \geq 0$ 满足 $y = 0$ 或 $y^2 \mid 27$ 的是 0、1 和 3。方程 $x^3 = y^2 - 1$ 对这三个值有整数解 $x = -1$、$x = 0$ 和 $x = 2$。因此候选点是 $(-1, 0)$、$(0, \pm 1)$ 和 $(2, \pm 3)$。结合 $O$，它们是 @prop:glaw-e1-z6 的六个点，这些点都有有限阶。
:::

@fig:tors-nagell-lutz展示了这个证明中的五条直线$y = 0, \pm 1, \pm 3$及其上的整数点。

::: figure fig:tors-nagell-lutz {fig=t4-tors-nagell-lutz width=0.62}
这是兰兰对$y^2 = x^3 + 1$进行的纳格尔-卢茨检验，其中$D = 27$。候选的 y 值为$y = 0$和$y = \pm 1, \pm 3$，即满足$y^2 \mid 27$的$y$。这些直线上的整数点就是五个有限阶的仿射点。
:::

::: example ex:tors-x3-plus-8 (无穷阶候选者)
取$y^2 = x^3 + 8$，其中$D = 27 \cdot 64 = 1728 = 2^6 \cdot 3^3$。满足$y^2 \mid D$的$y > 0$为 1，2，3，4，6，8，12 和 24。逐一检验，$x^3 + 8 = y^2$只在$y = 3$和$y = 4$时有整数解，分别对应$x = 1$和$x = 2$。结合$y = 0$和$x = -2$，候选点为$(-2, 0)$、$(1, \pm 3)$和$(2, \pm 4)$。

点$(-2, 0)$的阶为2。对于$(1, 3)$，切线的斜率为$3/6 = 1/2$，所以$x(2P) = \tfrac14 - 2 = -\tfrac74$，不是整数。对于$(2, 4)$，斜率为$12/8 = 3/2$，再次得到$x(2P) = \tfrac94 - 4 = -\tfrac74$。因此，四个点$(1, \pm 3)$和$(2, \pm 4)$具有无穷阶，且$E(\mathbb{Q})_{\mathrm{tors}} = \{O, (-2, 0)\}$。
:::

这里$9 \mid 1728$和$16 \mid 1728$，却$(1, 3)$和$(2, 4)$具有无穷阶。条件$y^2 \mid D$是必要条件，而非充分条件。

## 算法

::: algorithm alg:tors-nagell-lutz (用纳格尔-卢茨定理求扭点)
输入：整数$a$、$b$，满足$D = 4a^3 + 27b^2 \neq 0$。
1. $T \gets \{O\}$
2. 对每个整数 $y \geq 0$ 满足 $y = 0$ 或 $y^2 \mid D$：
3. 对于$x^3 + ax + b - y^2$的每个整数根$x$，以及每个$P \in \{(x, y), (x, -y)\}$：
4. $Q \gets P$; $k \gets 1$
5. 当$Q \neq O$和$Q$的坐标均为整数，且满足$y(Q) = 0$或$y(Q)^2 \mid D$时：$Q \gets Q + P$；$k \gets k + 1$
6. 如果$Q = O$：把$P$加入$T$，其阶为$k$
7. 返回 $T$
:::

第5步的循环结束。候选集合是有限集，如果每个$P$的倍数都是候选，则其中两个会相同，且$P$的阶是有限的。由@thm:tors-nagell-lutz可知，每个扭点的倍数都是候选，因此该算法会找到所有扭点。第3步中的整数根是$b - y^2$的因数，或当$b = y^2$成立时为0以及$-a$的整数平方根。

```go file=examples/T4/torsion/torsion.go region=nagell-lutz
// NagellLutz returns the affine points of finite order of y^2 = x^3 + ax + b,
// ordered by x and then by y, for a curve with 4a^3 + 27b^2 != 0. The
// candidates are the integer points with y = 0 or y^2 | 4a^3 + 27b^2. A
// candidate P has finite order when its multiples reach O while every
// multiple is again a candidate; a multiple that is not a candidate shows
// that P has infinite order.
func NagellLutz(a, b int64) []Point {
    E := ellcurve.NewQ(0, 0, 0, a, b)
    D := Disc(a, b)
    var out []Point
    for _, y := range candidateY(D) {
        for _, x := range intRoots(a, b-y*y) {
            for _, s := range signs(y) {
                P := E.PointInt(x, s)
                if n := order(E, P, D); n > 0 {
                    out = append(out, Point{x, s, n})
                }
            }
        }
    }
    sort.Slice(out, func(i, j int) bool {
        if out[i].X != out[j].X {
            return out[i].X < out[j].X
        }
        return out[i].Y < out[j].Y
    })
    return out
}

// order follows P, 2P, 3P, ... and returns the first k with kP = O, or 0 as
// soon as a multiple breaks the conditions of the Nagell-Lutz theorem.
func order(E *ellcurve.Curve[*big.Rat], P ellcurve.Point[*big.Rat], D *big.Int) int {
    R := P
    for k := 1; ; k++ {
        if R.Inf {
            return k
        }
        if !candidate(R, D) {
            return 0
        }
        var err error
        if R, err = E.Add(R, P); err != nil {
            return 0
        }
    }
}
```

测试检验了十一条曲线的$E(\mathbb{Q})_{\mathrm{tors}}$，其中包括阶为6、2、4、4的$y^2 = x^3 + 1$、$x^3 + 8$、$x^3 - x$和$x^3 + 4x$。在$y^2 = x^3 + 4x$上，点$(2, 4)$的阶为4，因为$2(2, 4) = (0, 0)$。

::: check chk:tors-nagell-lutz
1. 列出定理在$y^2 = x^3 - 2$上允许的$y$。
2. 为何必须假设$a$和$b$是整数？
3. 在$y^2 = x^3 + 8$上，点$(1, 3)$通过了测试$y^2 \mid D$。它有有限阶吗？
:::
