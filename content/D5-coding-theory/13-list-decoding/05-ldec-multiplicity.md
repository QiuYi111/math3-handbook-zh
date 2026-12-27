---
title: 高重零点
---

在@fig:ldec-sudan中，$Q$的零点在两个因式的交点处是二重零点。Guruswami 和 Sudan 要求在所有接收点处都有多重零点。这样每个点需要满足更多线性条件，但每个一致的地方也会带来$Q(x, f(x))$的更多零点。我们先定义二元情形下的重零点。

设$F$是域，$Q = \sum q_{ij} x^i y^j \in F[x, y]$。由二项式定理得
$$ Q(x + a, y + b) = \sum_{u, v} \Bigl( \sum_{i, j} \binom{i}{u} \binom{j}{v} q_{ij} a^{i-u} b^{j-v} \Bigr) x^u y^v , $$ {#eq:ldec-shift}
其中内层求和只含满足$i \ge u$和$j \ge v$的项。

::: definition def:ldec-hasse (Hasse 导数)
对于$u, v \ge 0$，$Q$的$(u, v)$阶 **Hasse 导数**为
$$ Q^{[u,v]}(x, y) = \sum_{i \ge u, \, j \ge v} \binom{i}{u} \binom{j}{v} q_{ij} x^{i-u} y^{j-v} . $$
所以$Q^{[u,v]}(a, b)$是$Q(x + a, y + b)$中$x^u y^v$的系数。
:::

::: lean def:ldec-hasse
:::

在一元情形下，$g^{[u]} = \sum_i \binom{i}{u} g_i x^{i-u}$满足$u! \, g^{[u]} = g^{(u)}$，即通常的$u$阶导数。若在域$F$中$u! = 0$，则$g^{(u)}$恒为 0，但$g^{[u]}$未必为 0。例如域$\mathbb{F}_2$上的$g = x^2$。其形式导数（@def:sepn-formal-derivative）为$2x = 0$，二阶导数也为 0。但$g^{[2]} = 1$，这说明根 0 的重数为 2，而不是更大。

::: definition def:ldec-multiplicity (点处的重数)
设$Q \in F[x, y]$且$Q \ne 0$。函数$Q$在点$(a, b) \in F^2$处的**重数**，是$Q(x + a, y + b)$中单项式$x^u y^v$的最小总次数$u + v$。
:::

::: lean def:ldec-multiplicity
:::

若某个单项式的系数不为 0，则它出现在多项式中。重数为正，当且仅当$Q(a, b) = 0$。例如，$xy$在$(0, 0)$处的重数为 2，在$(1, 0)$处的重数为 1，在$(1, 1)$处的重数为 0。在@fig:ldec-multiplicity中可以看到重数为 3 的条件。

::: figure fig:ldec-multiplicity {fig=d5-ldec-multiplicity width=0.55}
点处重数至少为 3。满足$u + v \le 2$的六个 Hasse 导数$Q^{[u,v]}$在该点处必须为 0，图中用实心点表示。其余不受限制。
:::

::: proposition prop:ldec-hasse-conditions (重数为 r 的条件) {lean="none: needs the Hasse derivatives of polynomials in two variables, which Mathlib does not have"}
设$Q \ne 0$且$r \ge 1$。$Q$在$(a, b)$处的重数，是使$Q^{[u,v]}(a, b) \ne 0$成立的最小非负整数$u + v$。它至少为$r$，当且仅当对所有满足$u + v < r$的$u, v \ge 0$都有$Q^{[u,v]}(a, b) = 0$。这些是对$Q$的系数的$r(r + 1)/2$个线性条件。
:::

::: proof
由@eq:ldec-shift，$Q(x + a, y + b)$中$x^u y^v$的系数为$Q^{[u,v]}(a, b)$。这给出了前两个结论。当$a$和$b$固定时，这个数是$q_{ij}$的线性函数。对每个满足$0 \le m < r$的$m$，共有$m + 1$对满足$u + v = m$的取值，所以$1 + 2 + \dots + r = r(r + 1)/2$。
:::

::: proposition prop:ldec-composition (沿曲线的重数)
设$Q \ne 0$在$(a, b)$处的重数至少为$r$，并设$f \in F[x]$满足$f(a) = b$。则$(x - a)^r$整除$Q(x, f(x))$。
:::

::: proof
设$c_{uv} = Q^{[u,v]}(a, b)$。在@eq:ldec-shift中，把$x$换成$x - a$，把$y$换成$y - b$。得到
$$ Q(x, y) = \sum_{u + v \ge r} c_{uv} (x - a)^u (y - b)^v . $$
令$y = f(x)$。由于$f(a) = b$，由因式定理（@prop:pring-factor-theorem）可得$f(x) - b = (x - a) h(x)$，其中某个$h \in F[x]$。所以$(u, v)$项为$c_{uv} h^v (x - a)^{u + v}$，从而$u + v \ge r$。
:::

::: lean prop:ldec-composition
:::

因此，若$Q(x, f(x)) \ne 0$，则$a$是重数至少为$r$的根（@def:pgr-multiplicity）。下一个定理给出@prop:ldec-divides在重数情形下的形式。

::: theorem thm:ldec-multiplicity (零点很多就会有一个因式)
设$k \ge 2$和$r \ge 1$。设$Q \in \mathbb{F}_q[x, y]$、$Q \ne 0$，在每个点$(\alpha_i, y_i)$处带权次数至多为$D$，且重数至少为$r$。若$\deg f < k$和$f(\alpha_i) = y_i$对$t$个索引$i$成立，且满足$rt > D$，则$y - f(x)$整除$Q(x, y)$。
:::

::: proof
设 $g(x) = Q(x, f(x))$。它的次数至多为 $D$，或为 0。由 @prop:ldec-composition知，对每个 $t$ 类索引，$(x - \alpha_i)^r$ 整除 $g$。这些点互不相同，因此这些 $t$ 次方在成对之间没有公因式，它们的乘积整除 $g$。该乘积的次数为 $rt > D$。所以 $g = 0$，且 $y - f$ 整除 $Q$，如同证明 @prop:ldec-divides 中所述。
:::

::: lean thm:ldec-multiplicity
:::

我们获得了什么？借助$r = 1$，我们需要大约$\sqrt{2n(k - 1)}$个协议。多重性$r$带来$nr(r + 1)/2$个条件。因此$D$与$\sqrt{nr(r + 1)(k - 1)}$相关，且$t > D/r$个协议就足够了。其数量约为$\sqrt{(1 + 1/r) \, n(k - 1)}$。当$r$较大时，它接近$\sqrt{n(k - 1)}$，我们节省了一个因子$\sqrt{2}$。

::: check chk:ldec-multiplicity
1. 令 $Q = y^2 - x^3$ 除以 $\mathbb{F}_5$。求其在 $(0, 0)$、$(1, 1)$ 和 $(1, 2)$ 处的重数。
2. 求 $g^{[1]}$、$g^{[2]}$ 和 $g^{[3]}$ 对 $g = x^3$ 除以 $\mathbb{F}_3$ 的导数。与通常的导数进行比较。
3. 三重乘法性在32个点上给出多少个线性条件？13.1节表格中的哪一行有这个数值？
:::
