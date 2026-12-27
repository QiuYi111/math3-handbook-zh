---
title: 空间 L(D)
---

一个除式可以看作是一组权限列表：在每一个点上，它说明了极点可能有多坏，或者零点必须有多高。

## 定义与基本性质

::: definition def:divl-space (空间 L(D))
设$D$是紧黎曼曲面$X$上的一个除子。$D$的**黎曼-罗赫空间**是
$$ L(D) = \{ f : f \text{ is a nonzero meromorphic function on } X \text{ with } \operatorname{div} f + D \geq 0 \} \cup \{ 0 \} . $$ {#eq:divl-space}
其作为复向量空间的维数写作$l(D)$。
:::

::: lean def:divl-space
:::

设 $D = \sum_p n_p \, p$。函数 $f \neq 0$属于 $L(D)$，当且仅当对每个 $p$有 $\operatorname{ord}_p f \geq - n_p$。其中 $n_p > 0$时，允许极点阶数至多为 $n_p$。其中 $n_p < 0$时，要求零点阶数至少为 $- n_p$。在其他所有点上，$f$必须是全纯的。由于 $\operatorname{ord}_p(f + g) \geq \min(\operatorname{ord}_p f, \operatorname{ord}_p g)$当 $f$时，$g$和 $f + g$不是 $0$，因此 $L(D)$构成一个向量空间。若 $D \leq E$，则 $L(D) \subseteq L(E)$。对于 $D = 0$，它由全纯函数组成，因此 $L(0) = \mathbb{C}$且 $l(0) = 1$。

::: theorem thm:divl-dimension-bound (l(D) 的初等界限) {lean="none: the proof needs that a principal divisor has degree 0, which rests on the degree of a holomorphic map that Mathlib does not have"}
设$D$和$E$是紧黎曼曲面$X$上的除子。

1. 如果 $D \sim E$，那么 $l(D) = l(E)$。
2. 如果 $\deg D < 0$，那么 $L(D) = 0$。
3. 对于每一个点$p$，$L(D - p)$是$L(D)$和$\dim L(D)/L(D - p) \leq 1$的子空间。
4. 如果 $\deg D \geq 0$，那么 $l(D) \leq \deg D + 1$。
:::

::: proof
1. 设 $D = E + \operatorname{div} h$。对于 $f \neq 0$，我们有 $\operatorname{div}(f h) + E = \operatorname{div} f + D$。因此 $f \mapsto f h$将 $L(D)$映射到 $L(E)$，而除以 $h$是其逆映射。
2. 如果 $f \in L(D)$ 不是 $0$，则 $0 \leq \deg(\operatorname{div} f + D) = \deg D$ 由 @thm:divl-principal-degree 得出。
3. 设 $n = D(p)$，设 $z$ 是以 $p$ 为中心的坐标图。每个 $f \in L(D)$ 在 $p$ 附近是 $c z^{-n} + (\text{higher powers of } z)$，有一个数 $c = c(f)$，它可能是 $0$。映射 $f \mapsto c(f)$ 是线性的，其核为 $L(D - p)$。因此商空间的维数至多为 $1$。
4. 设$d = \deg D$，任取一点$p$。由第2部分，$L(D - (d + 1) p) = 0$。由第3部分，从$D - (d + 1) p$到$D$的$d + 1$步中，每一步使维数至多增加$1$。所以$l(D) \leq d + 1$，特别地，$L(D)$是有限维的。
:::

所以$l(D)$仅依赖于$D$的类。第4部分中的上界在球面上达到。由@exr:divl-dimension-equality可知，它在任何其他曲面上正度的任意除子上均不会达到。

## 球体

::: proposition prop:divl-sphere-spaces (球面上的空隙）{lean="none: 空间 L(D) on the Riemann sphere need the sphere as a complex manifold, which Mathlib does not have"}
对于$n \geq 0$的$L(n \infty)$空间在$\mathbb{P}^1$上，由次数不超过$n$的多项式构成。对于$D$在$\mathbb{P}^1$上的每个次数为$d \geq 0$的除式，$l(D) = d + 1$。
:::

::: proof
在$L(n \infty)$中的函数是$\mathbb{C}$处无极点的有理函数，因此它是多项式。它在$\infty$处的阶为负的次数。这证明了第一个命题以及$l(n \infty) = n + 1$。由@prop:divl-sphere-classes得$D \sim d \, \infty$。现在使用@thm:divl-dimension-bound的第一部分。
:::

## 环面

::: proposition prop:divl-torus-spaces (环面的空隙) {lean="none: the proof needs the count of the zeros and the poles of an elliptic function, which Mathlib does not have"}
设 $X = \mathbb{C}/\Lambda$。

1. $L(0) = L([0]) = \mathbb{C}$. 对于 $n \geq 2$ 的函数 $1, \wp, \wp', \dots, \wp^{(n - 2)}$ 构成 $L(n [0])$ 的一组基。因此 $l(n [0]) = n$ 对于 $n \geq 1$。
2. 对于每个次数为$D$的除子$n \geq 1$，都有$l(D) = n$。若$\deg D = 0$，则当$D$是主除子时为$l(D) = 1$，否则为$l(D) = 0$。
:::

::: proof
1. 一个在$L([0])$中的函数至多有一个单极点，因此由@cor:ell-no-order-one知它是常数。设$n \geq 2$。函数$\wp^{(k)}$在$[0]$处有阶为$k + 2$的极点，且无其他极点。所以$n$类函数属于$L(n [0])$，且它们线性无关，因为它们在$[0]$处的阶不同。设$f \in L(n [0])$在$[0]$处有阶为$m \geq 2$的极点。减去$\wp^{(m - 2)}$的倍数可降低极点的阶。经过有限步后，极点的阶至多为$1$，其余部分为常数。因此这些函数张成$L(n [0])$。
2. 设 $n \geq 1$，并选取 $b \in \mathbb{C}/\Lambda$ 满足 $n b = S(D)$。则 $D - n [b]$ 的次数为 $0$，和为 $0$，因此 $D \sim n [b]$ 由 @prop:divl-torus-classes 得出。映射 $f(z) \mapsto f(z + b)$ 是一个同构 $L(n [b]) \to L(n [0])$，所以 $l(D) = n$。设 $\deg D = 0$，且令 $f \in L(D)$ 非零。则 $\operatorname{div} f + D$ 是次数为 $0$ 的有效除子，因此它是 $0$，且 $D = \operatorname{div}(1/f)$ 是主除子。在这种情况下 $l(D) = l(0) = 1$。
:::

在$l(D) = \deg D$上，当次数为正时，这比球面上的情形少一。

## 双曲面

设$h$为一个次数为$2g + 1$、根互异的多项式，根为$g \geq 1$，设$X$为亏格为$g$的紧致曲面$y^2 = h(x)$。该曲面上有一点$\infty$在$x = \infty$上方。在坐标图@eq:sdf-hyperelliptic-charts中，函数$v$是该坐标图上的局部坐标，$u = 1/x$的阶为$2$，$y = v/u^{g + 1}$的阶为$1 - 2(g + 1)$。所以
$$ \operatorname{ord}_\infty x = -2 , \qquad \operatorname{ord}_\infty y = -(2g + 1) . $$ {#eq:divl-hyperelliptic-orders}

::: proposition prop:divl-hyperelliptic-basis (仅有无穷远点为极点的函数）{lean="none: 该证明需要在曲线 y² = h(x) 的各点上求 x 和 y 的阶数), read in charts that Mathlib does not have"}
设$X$为表面$y^2 = h(x)$带有$\deg h = 2g + 1$。在$X$上没有极点位于$\infty$外的亚纯函数是函数$a(x) + b(x) \, y$，其具有多项式$a$和$b$。对于$n \geq 0$，这些函数
$$ x^i y^j , \qquad i \geq 0 , \quad j \in \{ 0, 1 \} , \quad 2i + (2g + 1) j \leq n , $$ {#eq:divl-hyperelliptic-basis}
构成$L(n \infty)$的一个基。
:::

::: proof
设$\sigma(x, y) = (x, -y)$，它可扩展为$X$到$\sigma(\infty) = \infty$的双全纯映射。设$f$在$\infty$之外无极点。则$A = \frac{1}{2} (f + f \circ \sigma)$和$B = \frac{1}{2} (f - f \circ \sigma)$在$\infty$之外、$f = A + B$、$A \circ \sigma = A$及$B \circ \sigma = - B$之外均无极点。

*$A$是关于$x$的多项式。* 对于$t \in \mathbb{C}$，具有$x = t$的点在$\sigma$下被交换，因此$A$在这些点上取值为$a(t)$。当$h(t) \neq 0$时，$x$是一个坐标图，所以$a$在$t$附近是全纯的。在$t_0$处，$h$的根附近，函数$a$是有界的，因为$A$在$t_0$上方的点处连续，且$x$是分支覆盖，因此$t$上方的点趋近于$t \to t_0$。根据黎曼可去奇点定理，$a$在$\mathbb{C}$上是全纯的。由于$A$在$\infty$处最多有一个极点，故对充分大的$|t|$有$|a(t)| \leq C |t|^m$，其中存在常数$C$和$m$。因此$a$是多项式，由柯西不等式可知。

$B$的部分是$b(x) \, y$。在$y = 0$处有$B = B \circ \sigma = - B$，所以$B$在那里消失，而$y$有一个一阶零点。因此$B/y$在$\infty$之外没有极点。它在$\sigma$下不变，所以由第一部分可知它是多项式$b(x)$。

*基。*根据@eq:divl-hyperelliptic-orders $x^i$具有偶阶$-2i$在$\infty$处，而$x^i y$具有奇阶$-2i - 2g - 1$。因此，函数$x^i y^j$与$j \leq 1$在$\infty$处阶数不同。于是，线性组合的阶是其各项阶数中的最小者，并且该组合属于$L(n \infty)$当且仅当其每一项都属于。同一事实表明这些函数线性无关。
:::

@fig:divl-pole-orders计算这些函数在$g = 2$的情况，即在$y^2 = x^5 - 1$的情况。在$\infty$处的可能极点阶数为$2i + 5j$，即$0, 2, 4, 5, 6, 7, \dots$，而阶数$1$和$3$不会出现。所以
$$ l(n \infty) = 1, 1, 2, 2, 3, 4, 5 \qquad \text{for } n = 0, 1, \dots, 6 . $$ {#eq:divl-genus-two-dimensions}

::: figure fig:divl-pole-orders {fig=g6-divl-pole-orders width=0.85}
把函数$x^i y^j$在$y^2 = x^5 - 1$上的点$(i, j)$处画成点，并在每个点旁标出其在$\infty$处的极点阶$2i + 5j$。斜线为$2i + 5j = 7$。这条斜线上及其左侧的六个点，是$L(7 \infty)$的基$1, x, x^2, x^3, y, xy$。
:::

对于$n = 3$，@thm:divl-dimension-bound的上界是$4$，但$l(3 \infty) = 2$。对于$n \geq 2g - 1$，基础@eq:divl-hyperelliptic-basis有$n + 1 - g$个元素，因此上界恰好大了$g$。@exr:divl-compute对$g = 2$进行了验证，第六章说明了在每一块紧致曲面上的情况。

::: algorithm alg:divl-basis ($L(n \infty)$在$y^2 = h(x)$上的一组基)
输入：曲面$y^2 = h(x)$的亏格$g \geq 1$，其中$\deg h = 2g + 1$；以及一个整数$n$。

输出：使函数$x^i y^j$构成$L(n \infty)$的基的$(i, j)$的配对，按在$\infty$处极点阶数$2i + (2g + 1) j$递增的顺序排列。

1. 对于$m = 0, 1, \dots, n$：如果$m$是偶数，则输出$(m/2, 0)$。
2. 如果$m$是奇数且$m \geq 2g + 1$，输出$((m - 2g - 1)/2, 1)$。
:::

::: lean alg:divl-basis
:::

第2步不输出奇数$m < 2g + 1$的配对。这些都是$1, 3, \dots, 2g - 1$这$g$个数，即极点阶数列表中的空缺。Go 包`divisors`的函数`Basis`完成这一操作。

```go file=examples/G6/divisors/divisors.go region=basis
// Monomial is the function x^I y^J on a surface y^2 = h(x).
type Monomial struct{ I, J int }

// Pole returns the order of the pole of m at oo when deg h = 2g + 1.
func (m Monomial) Pole(g int) int { return 2*m.I + (2*g+1)*m.J }

// Basis returns the functions x^i y^j that form a basis of L(n oo) on
// y^2 = h(x) with deg h = 2g + 1, by increasing order of the pole.
func Basis(g, n int) []Monomial {
    var b []Monomial
    for m := 0; m <= n; m++ {
        if m%2 == 0 {
            b = append(b, Monomial{m / 2, 0})
        } else if m >= 2*g+1 {
            b = append(b, Monomial{(m - 2*g - 1) / 2, 1})
        }
    }
    return b
}
```

## 范数下的零点

对于函数$f = a(x) + b(x) \, y \neq 0$，范数$N = f \cdot (f \circ \sigma) = a^2 - b^2 h$是$x$的多项式。它给出$f$的零点。假设$a$和$b$无公共根，并设$r$是$N$的重数为$k$的根。若$b(r) = 0$，则$a(r)^2 = N(r) = 0$，这是不可能的。所以$b(r) \neq 0$，$f$在$x = r$上只在点$P = (r, - a(r)/b(r))$处为零，别处不为零。若$h(r) \neq 0$，则$f(\sigma(P)) \neq 0$，且$x - r$在$P$处的阶为$1$，所以$\operatorname{ord}_P f = \operatorname{ord}_P N(x) = k$。若$h(r) = 0$，则$\sigma(P) = P$，且$x - r$在$P$处的阶为$2$，所以$2 \operatorname{ord}_P f = 2k$，又有$\operatorname{ord}_P f = k$。两种情况下，$P$都是阶为$k$的零点。

::: algorithm alg:divl-divisor (函数的除子) {lean="none: this library has only the orders of functions of x, not the case a + b y"}
输入：$\mathbb{P}^1$上的有理函数$p/q$，其中$p$和$q$是非零多项式；或$y^2 = h(x)$上的函数$a(x) + b(x) \, y \neq 0$，其中$\deg h = 2g + 1$，且$h$的根互不相同。所有系数都是有理数。

输出：除子，写成带阶的点的列表。

1. 对于$p/q$：将$p$和$q$除以它们的最大公约数。输出$p$的根及其重数，$q$的根及其负重数，以及$\infty$，其阶为$\deg q - \deg p$。
2. 对于$a + b y$：设$G$为$a$和$b$的最大公约数，且$a = G a_1$，$b = G b_1$。
3. 对于$G$的每个重数为$m$的根$r$：若$h(r) \neq 0$，在两个点$(r, \pm \sqrt{h(r)})$处的阶上都加$m$。若$h(r) = 0$，在$(r, 0)$处的阶上加$2m$。
4. 对于$N_1 = a_1^2 - b_1^2 h$的每个重数为$k$的根$r$：在$(r, - a_1(r)/b_1(r))$处的阶上加$k$。
5. 输出第3步和第4步的点及其阶，以及$\infty$，其阶为$- \max(2 \deg a, \, 2 \deg b + 2g + 1)$；其中在取最大值时不计零多项式。
:::

该程序精确计算最大公约数和重数，只对根做数值计算。例如，$y^2 = x^5 - 1$上的$f = x - 1 + y$的范数为
$$ (x - 1)^2 - x^5 + 1 = - (x - 1)(x^4 + x^3 + x^2 + 2) . $$
所以$f$在$Q_0 = (1, 0)$处有单零点，在满足$r^4 + r^3 + r^2 + 2 = 0$的四个点$(r, 1 - r)$处也有单零点，并在$\infty$处有一个阶为$5$的极点。

::: check chk:divl-spaces
1. 求$\mathbb{P}^1$上$L(2 [0])$和$L(\infty - [1])$的基。
2. 在环面上，设$a \neq 0$。求一个张成空间$L([a] + [-a] - 2 [0])$的函数。
3. 在$y^2 = x^5 - 1$上求$l(2 \infty - P_+)$和$l(2 \infty - P_+ - P_-)$。
:::
