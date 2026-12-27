---
title: Vélu 公式
---

每个有限子群都是某个同源的核，并有显式公式。

## 关于有限子群的商

设$G$是$E(\overline{K})$的有限子群。为了得到一个在陪集$P + G$上为常数的函数，把$x$在该陪集上的值相加：
$$ X(P) = x(P) + \sum_{T \in G,\ T \neq O} \bigl(x(P + T) - x(T)\bigr) . $$ {#eq:isog-velu-sum}
常数$x(T)$使它（在$O$附近）的展开与$x$的展开形式相同。加法公式使它成为$x(P)$的有理函数，由此得到下面的 Vélu 定理 [@velu1971]。

::: theorem thm:isog-velu (Vélu 公式)
设$E$为曲线@eq:isog-curve，$G$是$E(\overline{K})$的有限子群。设$S$从每一对$\{Q, -Q\}$中各取一个点，其中$Q \in G$，$Q \neq O$。对$Q = (x_Q, y_Q) \in S$，令
$$ g_Q = f'(x_Q) , \qquad v_Q = \begin{cases} g_Q & \text{if } 2Q = O , \\ 2g_Q & \text{otherwise} , \end{cases} \qquad u_Q = 4f(x_Q) , $$
并令$v = \sum_{Q \in S} v_Q$和$w = \sum_{Q \in S}(u_Q + x_Qv_Q)$。则
$$ E' : \ y^2 = x^3 + a_2x^2 + (a_4 - 5v)x + (a_6 - 4a_2v - 7w) $$ {#eq:isog-velu-curve}
是椭圆曲线，且$\phi(x, y) = (X, \ y\,X')$，其中$X'$是……的导数
$$ X = x + \sum_{Q \in S}\Bigl(\frac{v_Q}{x - x_Q} + \frac{u_Q}{(x - x_Q)^2}\Bigr) , $$ {#eq:isog-velu-map}
是可分同源$E \to E'$，其核为$G$，次数为$\#G$。若$\prod_{Q \in S}(x - x_Q)$的系数在$K$中，则$E'$和$\phi$在$K$上定义。
:::

我们不证明这个定理；参见[@velu1971]或[@washington2008，第 12.3 节]。其要点如下：@eq:isog-velu-map等于@eq:isog-velu-sum，因此它在$G$的陪集上为常数，极点位于$G$的点处。@exr:isog-velu1971处理了阶为 2 的情形。$v$和$w$的公式合起来称为 **Vélu 公式**，而$E'$记作$E/G$。

次数可以从@eq:isog-velu-map直接读出。若$G$中有$t$个阶为 2 的点，且$\#G = 1 + t + 2m$，则$X$的分母次数为$t + 2m$，分子次数再多 1。它们互素，因为当$2Q = O$时$v_Q = f'(x_Q) \neq 0$，否则$u_Q = 4y_Q^2 \neq 0$。由于第二个坐标为$y\,X'$，我们在@lem:isog-differential中有$s = X'$和$c_\phi = 1$。设$K$是完全域，或者设$G$的点的坐标在$K$上可分。那么，当$\overline{K}$在$K$上的每个自同构都把$G$映到自身时，对$K$的条件成立。

::: algorithm alg:isog-velu (Vélu 公式)
输入：$a_2, a_4, a_6$；一个集合$S$中各元素的首坐标$x_Q$，如@thm:isog-velu所述，并标明每个属于阶为 2 或不属于阶为 2。
1. $v \gets 0$; $w \gets 0$
2. 对每个$x_Q$：
3. | $g \gets 3x_Q^2 + 2a_2x_Q + a_4$；$v_Q \gets g$若为二阶，否则$2g$；$u_Q \gets 4f(x_Q)$
4. | $v \gets v + v_Q$; $w \gets w + u_Q + x_Qv_Q$
5. 返回$a_2$，$a_4 - 5v$，$a_6 - 4a_2v - 7w$
:::

程序包`examples/T4/isogeny`可在$\mathbb{Q}$和$\mathbb{F}_p$上运行。核是一组首坐标的列表，每个首坐标带一个阶为 2 的标记。

```go file=examples/T4/isogeny/velu.go region=velu
// Velu returns the curve E/G: with v = sum v_Q and w = sum (u_Q + x_Q v_Q),
// it is y^2 = x^3 + a2 x^2 + (a4 - 5v) x + (a6 - 4 a2 v - 7w).
func Velu[E any](c *ellcurve.Curve[E], k Kernel[E]) (*ellcurve.Curve[E], error) {
    F := c.F
    if !F.Equal(c.A1, F.Zero()) || !F.Equal(c.A3, F.Zero()) {
        return nil, ErrForm
    }
    vs, us := terms(c, k)
    v, w := F.Zero(), F.Zero()
    for i := range vs {
        v = F.Add(v, vs[i])
        w = F.Add(w, F.Add(us[i], F.Mul(k.X[i], vs[i])))
    }
    A4 := F.Sub(c.A4, F.Mul(F.Int(5), v))
    A6 := F.Sub(F.Sub(c.A6, F.Mul(F.Mul(F.Int(4), c.A2), v)), F.Mul(F.Int(7), w))
    return ellcurve.New(F, F.Zero(), c.A2, F.Zero(), A4, A6), nil
}

```

## 例

对于$y^2 = x^3 - x$和$G = \{O, (0, 0)\}$，我们有$g = f'(0) = -1$、$v = -1$、$u = 0$和$w = 0$。所以$E'$是$y^2 = x^3 + 4x$，而$X = x - 1/x$是@fig:isog-opening的映射。使用$(1, 0)$代替，得到$v = f'(1) = 2$和$w = 2$，从而得出$y^2 = x^3 - 11x - 14$。使用$(-1, 0)$可得$y^2 = x^3 - 11x + 14$。这些是@fig:isog-kernel的曲线，而`TestTwoIsogenyX3MinusX`验证了全部三项。

第4章的2-同构是韦卢公式的一个例子，在平移了$x$之后得到。

::: proposition prop:isog-two-isogeny (第4章的2-同构)
设 $E : y^2 = x^3 + ax^2 + bx$与$b(a^2 - 4b) \neq 0$，且$T = (0, 0)$。Vélu的公式对$\{O, T\}$给出$y^2 = (x + a)(x^2 - 4b)$，而移位$x \mapsto x - a$将其变为$\bar{E}$。映射$\phi$为@prop:mord-two-isogeny的Vélu同态后接此移位。它是阶为2的可分离同态，其核为$\{O, T\}$。
:::

::: proof
这里 $g = f'(0) = b$，所以 $v = b$，$u = 0$ 和 $w = 0$。然后 $a_4 - 5v = -4b$ 和 $a_6 - 4a_2v - 7w = -4ab$，得到 $y^2 = x^3 + ax^2 - 4bx - 4ab = (x + a)(x^2 - 4b)$。移位 $x \mapsto x - a$ 将这个三次曲线变为 $x(x^2 - 2ax + a^2 - 4b)$，即 $\bar{E}$ 的三次曲线。Vélu 的映射具有 $X = x + b/x$。第四章的映射的第一个坐标是
$$ \frac{y^2}{x^2} = \frac{x^2 + ax + b}{x} = X + a , $$
第二个坐标$y(x^2 - b)/x^2 = y\,X'$。因此是韦卢同态后接平移，而@thm:isog-velu给出了其度数和核。
:::

在$y^2 = x^3 + 1$上我们有$\psi_3 = 3x(x^3 + 4)$，而$x_Q = 0$给出$G = \{O, (0, 1), (0, -1)\}$。这里$g = 0$、$v = 0$、$u = 4$和$w = 4$。所以$E'$是$y^2 = x^3 - 27$，与
$$ \phi(x, y) = \Bigl(x + \frac{4}{x^2}, \ y\Bigl(1 - \frac{8}{x^3}\Bigr)\Bigr) . $$
$E$的有理 torsion 是阶为 6 的循环群，由 $P = (2, 3)$生成，包含 $2P = (0, 1)$、$3P = (-1, 0)$和 $4P = (0, -1)$。共轭类 $P + G = \{(2, 3), (-1, 0), (2, -3)\}$映射到 $E'$上的阶为 2 的点 $(3, 0)$（@fig:isog-velu）。

::: figure fig:isog-velu {fig=t4-isog-velu width=0.95}
从$y^2 = x^3 + 1$（左）到$y^2 = x^3 - 27$（右）的3-同构，其核为$G = \{O, (0, 1), (0, -1)\}$。两个空圈是$G$中除$O$外的点；它们映射到$O'$。三个实心点构成陪集$\{(2, 3), (-1, 0), (2, -3)\}$，三条箭头将这些点映射到单个点$(3, 0)$。
:::

在有限域上，$G$的点不必是理数。取$y^2 = x^3 + x + 1$在$\mathbb{F}_5$上的情形，共有9个点。模5时，
$$ \psi_3 = 3(x - 1)(x - 2)(x^2 + 3x + 4) , $$
二次因式的判别式为$9 - 16 \equiv 3$，是一个非平方数，所以它的根在$\mathbb{F}_{25}$中。有两个阶为 3 的子群定义在$\mathbb{F}_5$上。

1. 对于$x_Q = 2$，点$(2, \pm1)$是有理点。这里$v = 1$和$w = 1$，所以$E'$是$y^2 = x^3 + x + 4$，共有 9 个点。$E(\mathbb{F}_5)$的像有$9/3 = 3$个点。
2. 对于$x_Q = 1$我们需要$y^2 = 3$，它在$\mathbb{F}_5$中没有根。这个子群仍定义在$\mathbb{F}_5$上。这里$v = 3$和$w = 0$，所以$E'$就是$E$本身。Vélu的同构是次数为3的内射，且在$E(\mathbb{F}_5)$上是双射。

第 9.5 节在$E$的自同态环中找到了这两个映射。

## 2-同调的图像

在$\mathbb{F}_p$上，对$f$在$\mathbb{F}_p$中的每个根，曲线$y^2 = f(x)$都有一个定义在$\mathbb{F}_p$上的 2-同态。对每个根把$j(E)$与$j(E/G)$相连，就得到一个关于 j-不变量的图。

::: algorithm alg:isog-graph (曲线在 2-同构图中的分量)
输入：定义在$\mathbb{F}_p$上的曲线$E$，$p$是一个奇素数。
1. 标记 $j(E)$；将 $E$ 放入队列
2. 而队列不为空时：
3. | 从队列中取出一条曲线 $C$
4. | 对$C$的三次方程的每个根$e \in \mathbb{F}_p$：
5. | | $C' \gets$ @alg:isog-velu应用于$\{O, (e, 0)\}$；添加从$j(C)$到$j(C')$的边
6. | | 若$j(C')$尚未标记：标记它，并把$C'$放入队列
7. 返回标记的顶点和边
:::

对于$\mathbb{F}_{101}$上的$y^2 = x^3 + 2x + 3$，共有 96 个点，三次方程只有一个根$100$。函数`TwoGraph`找到 12 个顶点（@fig:isog-graph）。每条边都从两端找到，与@sec:isog-dual的预测一致。按@exr:isog-isogenous-count，找到的每条曲线都有 96 个点。

::: figure fig:isog-graph {fig=t4-isog-graph width=0.85}
$\mathbb{F}_{101}$上 2-同态图中$y^2 = x^3 + 2x + 3$所在的分量，有 12 个顶点，用 j-不变量标号。最上面三个顶点 28、30 和 65 构成一个三角形。下面连着 27、98 和 60，每个上面连一个；再下面连着六个叶子 45、68、22、74、39 和 62，每个上面连两个。曲线$y^2 = x^3 + 2x + 3$是叶子 74。
:::

这种图形称为「火山图」：顶部是一个环，即火山口，下方连接着树状结构。火山口的深度和大小来自曲线的自同态环，这部分我们不作讨论。此处的迹是 $a = 6$，和 $a^2 - 4p = -368 = -16 \cdot 23$。

::: check chk:isog-velu
1. 将@alg:isog-velu应用于$y^2 = x^3 + x$和$G = \{O, (0, 0)\}$。你会得到哪条曲线？
2. 在@thm:isog-velu与$G = E[2]$中，$\deg \phi$是什么？$\phi$与$[2]$相比如何？
3. 为什么$\mathbb{F}_p$上满足$\#E(\mathbb{F}_p)$为奇数的曲线，没有@alg:isog-graph所找到的那种定义在$\mathbb{F}_p$上的 2-同态？
:::
