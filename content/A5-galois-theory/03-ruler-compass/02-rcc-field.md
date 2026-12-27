---
title: 可构造数构成一个域
---

S16 表明，四则运算和开平方会把可构造长度变成可构造长度（@thm:cns-field）。我们先将这一结论推广到复数，然后证明逆命题：直尺和圆规每走一步，最多只相当于开一个平方根。

## 和、积与平方根

::: proposition prop:rcc-field (可构造数构成一个域) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
可构造数构成$\mathbb{C}$的一个子域。若$z$可构造，则$z$的两个平方根都可构造，共轭复数$\bar z$也可构造。
:::

::: proof
先设$a$和$b$是可构造实数。若两者都是正数，则由@thm:cns-field可知$a + b$、$ab$、$a/b$和$\sqrt a$都是可构造长度，$\lvert a - b\rvert$也是可构造长度。点$-a$是以 0 为圆心、过$a$的圆与实轴的第二个交点。所以符号不花任何代价，可构造实数构成$\mathbb{R}$的一个子域，其中每个正元素都有一个可构造的平方根。

现在设$z = a + bi$和$w = c + di$是可构造的，且$a, b, c, d$为实数。由@prop:rcc-coordinates可知，$a, b, c, d$是可构造的。这些数
$$ z \pm w = (a \pm c) + (b \pm d)i, \qquad zw = (ac - bd) + (ad + bc)i, \qquad \frac1z = \frac{a}{a^2 + b^2} - \frac{b}{a^2 + b^2}\,i $$
具有可构造的坐标，所以它们是可构造的，$\bar z = a - bi$也是可构造的。为求平方根，设可构造实数$r = \sqrt{a^2 + b^2}$。令
$$ x = \sqrt{\frac{r + a}{2}}, \qquad y = \pm\sqrt{\frac{r - a}{2}} , $$
使$y$的符号与$b$的符号相同（若$b = 0$，则任取一个符号）。因为$r \geq \lvert a\rvert$，所以两个被开方数都不小于 0，因此$x$和$y$可构造。于是$x^2 - y^2 = a$和$(2xy)^2 = r^2 - a^2 = b^2$，其中$2xy$的符号与$b$的符号相同，所以$(x + iy)^2 = a + bi$。另一个平方根是$-(x + iy)$。
:::

@fig:rcc-square-root在平面上展示了这两个平方根。实数根就是把 S16（@prop:cns-root）中的构造放在坐标轴上。复数根则把角度减半，再对长度开平方，这就是上面的公式在极坐标形式下的样子。

::: figure fig:rcc-square-root {fig=a5-rcc-square-root width=0.95}
左图：以$-a$到 1 的线段为直径的圆与虚轴交于$i\sqrt a$，这里取$a = 2.5$。这是@prop:cns-root中的直角三角形。右图：$z = re^{i\varphi}$的一个平方根是$\sqrt r\,e^{i\varphi/2}$，做法是把角度平分，再对长度开平方。
:::

每一个有理数都是可构造的，因为$\mathbb{Q}$是$\mathbb{C}$的最小子域。这样的数还包括$\sqrt{2 + \sqrt 3}$、$\sqrt[4]{5} = \sqrt{\sqrt 5}$和$\sqrt{1 + i}$。

## 一步最多只加一个平方根

逆命题需要一个能记录坐标的域。设$F$是$\mathbb{R}$的子域，当一点的两个坐标都在$F$中时，就说这个点位于$F$之上。

::: proposition prop:rcc-new-point-degree (新点的次数是 1 或 2) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
设$F$是$\mathbb{R}$的子域，且已有的所有点都位于$F$之上。那么，再走一步得到的点位于$F(\sqrt d)$之上，其中某个$d \in F$满足$d \geq 0$。特别地，$[F(\sqrt d) : F]$是 1 或 2。
:::

::: proof
过$F$上的两个点$(x_1, y_1)$和$(x_2, y_2)$的直线方程为
$$ (y_2 - y_1)(x - x_1) - (x_2 - x_1)(y - y_1) = 0 , $$
形式为$ax + by = c$的式子，其中$a, b, c \in F$。以$(p, q)$（在$F$上）为圆心、半径为$F$上两点间距离的圆，满足$r^2 \in F$。它的方程$x^2 + y^2 - 2px - 2qy + (p^2 + q^2 - r^2) = 0$的系数都在$F$中。接下来讨论@fig:rcc-moves中的三种情况。

两条交于一点的直线给出两个系数在$F$中的线性方程。用克拉默法则可在$F$中解出这个交点，因此该点位于$F$之上，取$d = 1$即可。

直线$ax + by = c$与圆。假设$b \neq 0$；$a \neq 0$的情形只需交换$x$和$y$，道理相同。把$y = (c - ax)/b$代入圆的方程，得到$Ax^2 + Bx + C = 0$，其中$A, B, C \in F$，$A = 1 + a^2/b^2 \neq 0$。实数解为
$$ x = \frac{-B \pm \sqrt d}{2A}, \qquad d = B^2 - 4AC \geq 0 , $$
所以$x$以及随后的$y$都在$F(\sqrt d)$中。

两个圆。把两个方程相减，$x^2 + y^2$项消去，剩下的方程系数在$F$中。圆心到圆心的距离不为零，因为同心圆要么重合，要么不相交。所以这个方程不是恒等式，它就是经过两圆公共点的直线。这两个公共点就是这条直线与任一个圆的交点，也就是上一种情形。

最后，$\sqrt d$是$x^2 - d \in F[x]$的一个根。所以$[F(\sqrt d) : F] \leq 2$，当且仅当$\sqrt d \notin F$时取等号。
:::

## 二次扩张的塔

一种构造是一系列步骤，每个步骤都形成次数为1或2的扩展。次数为1的步骤不产生变化，而其他步骤则形成一个次数为2的扩展链。

::: definition def:rcc-quadratic-tower (二次扩张的塔)
**二次扩张塔**是$\mathbb{C}$的一列子域
$$ \mathbb{Q} = K_0 \subset K_1 \subset \dots \subset K_n $$
以$[K_i : K_{i-1}] = 2$表示$i = 1, \dots, n$。根据塔法则，$[K_n : \mathbb{Q}] = 2^n$。
:::

::: lean def:rcc-quadratic-tower
:::

只要域中$2 \neq 0$，次数为 2 的扩张总是由一个平方根给出。设$[L : K] = 2$，取$\alpha \in L \setminus K$。则$L = K(\alpha)$，而$\alpha$在$K$上的最小多项式是$x^2 + bx + c$。配方得$(\alpha + b/2)^2 = b^2/4 - c$。所以$L = K(\sqrt d)$，其中$d = b^2/4 - c \in K$，这里$\sqrt d$表示$\alpha + b/2$。

::: theorem thm:rcc-tower (可构造数是指一个平方根的塔。) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
一个复数$z$恰好是可构造的，当且仅当存在一个二次扩张的塔$\mathbb{Q} = K_0 \subset \dots \subset K_n$，满足$z \in K_n$。
:::

::: proof
设$z = x + iy$是可构造的，由一种构造方式形成，其新点依次为$P_1, \dots, P_m$，并满足$P_m = z$。令$F_0 = \mathbb{Q}$，并设$F_j$是$F_{j-1}$上由$P_j$的坐标生成的域。每个$F_j$都是$\mathbb{R}$的子域。点$0, 1, P_1, \dots, P_{j-1}$位于$F_{j-1}$之上，因此由@prop:rcc-new-point-degree可知，$[F_j : F_{j-1}]$为1或2。去掉次数为1的步骤。剩下的是一系列二次扩张，顶端为$F_m \subset \mathbb{R}$和$x, y \in F_m$。由于$F_m \subset \mathbb{R}$，域$F_m(i)$在$F_m$上次数为2。它包含$z$，因此将该扩张链延伸至顶端为$z$的形式。

反之，我们通过关于 $i$ 的归纳法证明，$K_i$ 中的每一个元素都是可构造的。对于 $i = 0$，由 @prop:rcc-field 可知成立，因为 $K_0 = \mathbb{Q}$。设 $i \geq 1$。根据定理前的注记，$K_i = K_{i-1}(\sqrt d)$ 与 $d \in K_{i-1}$。由归纳法可知 $d$ 是可构造的，而由 @prop:rcc-field 可知 $\sqrt d$ 也是可构造的。$K_i$ 中的每一个元素都具有形式 $a + b\sqrt d$，其中 $a, b \in K_{i-1}$，因此由 @prop:rcc-field 可知它是可构造的。
:::

所以，可构造数构成$\mathbb{C}$的最小子域，且在平方根运算下封闭。@fig:rcc-tower向上延伸三层，每层增加一个点。

::: figure fig:rcc-tower {fig=a5-rcc-tower width=0.95}
左图：塔$\mathbb{Q} \subset \mathbb{Q}(\sqrt 3) \subset \mathbb{Q}(\sqrt 3, \sqrt{2 + \sqrt 3}) \subset \mathbb{Q}(\sqrt 3, \sqrt{2 + \sqrt 3}, i)$，每一步的次数都是 2。右图：每层引入一个新点：先在单位圆上取$\sqrt 3$，再取$\sqrt{2 + \sqrt 3} = 2\cos 15^\circ$，最后取$e^{i\pi/12}$。
:::

::: example ex:rcc-tower-15 (15度角)
由半角公式，$\cos^2 15^\circ = \frac{1 + \cos 30^\circ}{2} = \frac{2 + \sqrt 3}{4}$。所以$2\cos 15^\circ = \sqrt{2 + \sqrt 3}$，而$2\sin 15^\circ = \sqrt{2 - \sqrt 3} = 1/\sqrt{2 + \sqrt 3}$，因为两个被开方数的乘积是 1。取$K_1 = \mathbb{Q}(\sqrt 3)$和$K_2 = K_1(\sqrt{2 + \sqrt 3})$。由于$\sqrt{2 + \sqrt 3} = (\sqrt 6 + \sqrt 2)/2$，域$K_2$就是$\mathbb{Q}(\sqrt 2, \sqrt 3)$，它在$\mathbb{Q}$上的次数为 4（@ex:fext-degrees）。所以$[K_2 : K_1] = 2$。于是$K_3 = K_2(i)$包含$e^{i\pi/12} = \cos 15^\circ + i\sin 15^\circ$，而$15^\circ$就是可构造的。
:::

## 从公式读取塔结构

嵌套平方根的公式会给出一个塔：从最内层向外列出各个平方根。每个平方根都在由它前面的平方根生成的域中，所以每一步的次数是 1 或 2。代码包`construct`就是这样做的。

::: algorithm alg:rcc-tower-check (嵌套平方根的塔)
1. 从最内层向外遍历表达式
2. | 每个平方根 $\sqrt r$，若 $r$ 是有理数的平方或之前已遇到，则跳过它
3. | 否则将 $r$ 添加到列表中
4. 返回列表 $r_1, \dots, r_k$ 和上界 $2^k$
:::

```go file=examples/A5/construct/construct.go region=tower
// Tower lists the radicands of the square roots that e needs, inner ones
// first, so that the i-th square root lies in the field generated over Q by
// the ones before it. A radicand that is the square of a rational number
// needs no step, and a radicand met twice is listed once. The degree of e
// over Q divides 2^k, where k is the length of the list.
func Tower(e Expr) []string {
    var out []string
    seen := map[string]bool{}
    var walk func(Expr)
    walk = func(e Expr) {
        switch x := e.(type) {
        case Bin:
            walk(x.L)
            walk(x.R)
        case Sqrt:
            walk(x.X)
            if n, ok := x.X.(Num); ok && rationalSquareRoot(n.R) {
                return
            }
            if s := x.X.String(); !seen[s] {
                seen[s] = true
                out = append(out, s)
            }
        }
    }
    walk(e)
    return out
}

// DegreeBound returns 2^k for the k steps of Tower(e).
func DegreeBound(e Expr) int { return 1 << len(Tower(e)) }

```

这个按此顺序构造的域$\mathbb{Q}(\sqrt{r_1}, \dots, \sqrt{r_k})$是链条的顶端，链中每一步的次数为1或2。因此，$\mathbb{Q}$上方数的次数整除$2^k$。它可能更小，因为列表中的平方根可能已在前面的域中存在。

::: example ex:rcc-gauss-17 (高斯关于正 17 边形的公式)
高斯于1796年发现
$$ 16\cos\frac{2\pi}{17} = -1 + \sqrt{17} + \sqrt{34 - 2\sqrt{17}} + 2\sqrt{17 + 3\sqrt{17} - \sqrt{34 - 2\sqrt{17}} - 2\sqrt{34 + 2\sqrt{17}}} . $$
@alg:rcc-tower-check列出了四个被开方数：$17$、$34 - 2\sqrt{17}$、$34 + 2\sqrt{17}$以及一个较长的被开方数。因此上界为$2^4 = 16$，而检验`TestTowerHeptadecagon`把该值核验到小数点后九位。真实次数是 8。第二个与第三个平方根的乘积是$\sqrt{34^2 - 4 \cdot 17} = 8\sqrt{17}$，所以第三个根位于前两个根所生成的域中。第七章解释了这个公式的来源。
:::

::: check chk:rcc-field
1. 把$\sqrt{i}$和$\sqrt{-3 + 4i}$写成形如$x + iy$的形式，利用@prop:rcc-field的公式。
2. 过两点$F$的直线与圆$x^2 + y^2 = 2$相交。$y = x$与这个圆的交点位于哪个域中？
3. 给出一个二次扩张的塔，其顶层包含$\sqrt{1 + \sqrt 2}$。
:::
