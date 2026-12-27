---
title: 实二次域
---

对于$d > 0$存在无穷多个单位，且这些形式取正值和负值。这两点使得类数的计算更加困难。它们也相互帮助：简化形式以周期出现，而一个周期的循环对应一个单位。

## 单位

::: proposition prop:qfld-units (实二次域的单位) {lean="none: this library has only the solutions of the Pell equation, not the units of the ring of integers"}
设$d > 0$为基本判别式。在$\mathcal{O}_K$中存在最小的单位$\varepsilon > 1$，每个单位都可写成$\pm\varepsilon^k$，其中$k \in \mathbb{Z}$是唯一的。我们有$\varepsilon = (x + y\sqrt d)/2$，其中$y$是使$dy^2 - 4$或$dy^2 + 4$为平方数$x^2$的最小正整数。若两者都是平方数（这只在$d = 5$时发生），则$x^2 = dy^2 - 4$。
:::

::: proof
由@thm:pell-existence可知，存在正整数满足$x^2 - dy^2 = 1$，因此存在一个单位$x + y\sqrt d > 1$。设$\eta = (x + y\sqrt d)/2$为任意一个单位$> 1$。则$\eta' = \pm\eta^{-1}$，所以$\lvert \eta' \rvert < 1$。故$x = \eta + \eta' > 0$且$y\sqrt d = \eta - \eta' > 0$。因此$x, y \geq 1$，且在任何有界范围内，这样的单位只有有限个。设$\varepsilon$为最小的一个。

设$\eta > 0$为单位，并设$\varepsilon^k \leq \eta < \varepsilon^{k + 1}$。则$\eta\varepsilon^{-k}$是区间$[1, \varepsilon)$中的一个单位，所以它等于$1$。当$\eta < 0$时，取$-\eta$。

由@eq:qfld-integers可知，单位$> 1$是具有$(x + y\sqrt d)/2$且满足$x, y \geq 1$与$x^2 - dy^2 = \pm 4$的数。奇偶性条件成立，因为$x^2 \equiv dy^2 \pmod 4$。设$\varepsilon^k = (x_k + y_k\sqrt d)/2$，则$y_{k+1} = (x_1y_k + y_1x_k)/2$。对于$x_1 \geq 2$，这给出$y_{k+1} > y_k$，因此$\varepsilon$具有最小的$y$。若$x_1 = 1$，则$dy_1^2 = 5$，所以$d = 5$且$\varepsilon = (1 + \sqrt 5)/2$。若$dy^2 + 4$和$dy^2 - 4$均为平方数，它们相差$8$，故它们是$9$和$1$，从而$d = 5$再次出现。
:::

这比@thm:pell-all-solutions更进一步，后者仅涉及范数$1$且仅考虑$\mathbb{Z}[\sqrt d]$。我们称$\varepsilon$为$K$的*基本单位*。对于$d = 5, 8, 12, 13$而言，它即是
$$ \frac{1 + \sqrt 5}{2}, \qquad 1 + \sqrt 2, \qquad 2 + \sqrt 3, \qquad \frac{3 + \sqrt{13}}{2}, $$
它们的范数依次是$-1, -1, 1, -1$。对于$d = 40$，它是$3 + \sqrt{10}$，范数为$-1$。对于$d = 61$，它是$\varepsilon = (39 + 5\sqrt{61})/2$，范数为$-1$。这里$\varepsilon^3 = 29718 + 3805\sqrt{61}$是$\mathbb{Z}[\sqrt{61}]$中的第一个幂。

设$\eta$为最小单位$> 1$，其范数为$1$。它为$\varepsilon$或$\varepsilon^2$，范数为$1$的正单位是$\eta$的幂。

## 约化形式与约化基

对于$d > 0$，判别式为$d$的形式$[a, b, c]$称为*约化*的，如果
$$ ac < 0 \quad\text{and}\quad b > \lvert a + c \rvert . $$ {#eq:qfld-reduced-real}
这样的形式只有有限多个，因为$b^2 + 4\lvert ac \rvert = d$。我们把条件翻译成@eq:qfld-root的根$\theta = (b + \sqrt d)/(2a)$和$\theta' = (b - \sqrt d)/(2a)$。

::: lemma lem:qfld-reduced-real (用根刻画约化形式) {lean="none: Mathlib does not describe the reduced indefinite forms through their roots, and the proof is a long chain of inequalities"}
判别式为$d > 0$的形式$[a, b, c]$是约化的，当且仅当$\theta\theta' < 0$且$\lvert \theta \rvert > 1 > \lvert \theta' \rvert$，也当且仅当$0 < \sqrt d - b < 2\lvert a \rvert < \sqrt d + b$。
:::

::: proof
我们有$\theta\theta' = c/a$，所以$ac < 0$意味着$\theta\theta' < 0$，也意味着$\lvert b \rvert < \sqrt d$。设它成立。那么$\lvert \theta \rvert = (\sqrt d + b)/(2\lvert a \rvert)$和$\lvert \theta' \rvert = (\sqrt d - b)/(2\lvert a \rvert)$，于是不等式$\lvert \theta \rvert > 1 > \lvert \theta' \rvert$变成$0 < \sqrt d - b < 2\lvert a \rvert < \sqrt d + b$。反过来，后一个不等式给出$b < \sqrt d$和$b > 0$。所以$b^2 < d$和$ac < 0$，而且用同样的$\lvert \theta \rvert$和$\lvert \theta' \rvert$的值可得第二个等价关系。对于第一个等价关系，我们计算
$$ (\lvert \theta \rvert - 1)(1 - \lvert \theta' \rvert) = \lvert \theta \rvert + \lvert \theta' \rvert - 1 - \lvert \theta\theta' \rvert = \frac{\sqrt d - \lvert a \rvert - \lvert c \rvert}{\lvert a \rvert} . $$
所以$\lvert \theta \rvert > 1 > \lvert \theta' \rvert$表示$\lvert \theta \rvert > \lvert \theta' \rvert$和$\sqrt d > \lvert a \rvert + \lvert c \rvert$。第一个条件是$b > 0$。第二个是$b^2 - 4ac > (a - c)^2$，即$b^2 > (a + c)^2$。两者共同说明$b > \lvert a + c \rvert$。
:::

固定一个非零的分式理想$\mathfrak{a}$。如果$\mathfrak{a}$的一个基$(u, v)$满足下式，就称它为*约化基*：
$$ 0 < u < v, \qquad \lvert u' \rvert > \lvert v' \rvert, \qquad u'v' < 0 . $$ {#eq:qfld-reduced-basis}
设$\sigma = \pm 1$为$u'$的符号。那么$(u, \sigma v)$是定向的，因为$\sigma(u'v - uv') > 0$。它的形式满足$\theta = \sigma v/u$，所以由引理可知它是约化的。它有$a = \operatorname{N}(u)/\operatorname{N}\mathfrak{a}$和$c = \operatorname{N}(v)/\operatorname{N}\mathfrak{a}$。反过来，设$(\alpha, \beta)$是定向基，且它的形式是约化的，并设$\alpha > 0$是将两个分量同时变号后得到的。那么$\theta = \beta/\alpha$的符号与$a$相同，也就是与$\alpha'$的符号相同，所以$(\alpha, \lvert \beta \rvert)$是约化基。因此，$\mathfrak{a}$的类中的约化形式，正是$\mathfrak{a}$的约化基所对应的形式。

::: theorem thm:qfld-cycles (约化形式的循环) {lean="none: Mathlib has no theory of the cycles of reduced indefinite forms"}
设$d > 0$为基本判别式。判别式为$d$的每个形式类都含有一个约化形式。对于约化形式$[a, b, c]$，恰有一个判别式为$d$的约化形式$[c, b', c']$，满足$b' \equiv -b \pmod{2c}$，称为它的*右邻*。向右邻移动这一步把每个类中的约化形式排成一个循环，并且每个循环中形式的个数是偶数。所以数$h^+(d)$是有限的，它就是循环的个数。
:::

::: proof
*存在性。* 在这个类的形式中，令首项系数$a$的绝对值最小。平移得到一个形式$[a, b, c]$，使$\lvert b \rvert \leq \lvert a \rvert$成立，由$a$的选取得$\lvert c \rvert \geq \lvert a \rvert$。若$ac > 0$，则$d \leq a^2 - 4a^2 < 0$，这与事实矛盾。所以$d = b^2 + 4\lvert ac \rvert \geq 4a^2$。再平移一次，使得$\sqrt d - 2\lvert a \rvert < b < \sqrt d$。于是$b > 0$和$2\lvert a \rvert \leq \sqrt d < \sqrt d + b$。由@lem:qfld-reduced-real可知这个形式是约化的。

*邻元。* 对于约化形式$[c, b', c']$，引理给出$\sqrt d - 2\lvert c \rvert < b' < \sqrt d$。在这个区间里，$-b$模$2c$的剩余类中恰好有一个数。所以右邻至多有一个。为了找到它，设$(u, v)$是形式为$[a, b, c]$的约化基。令
$$ w = u + kv, \qquad k = \Bigl\lfloor \frac{\lvert u' \rvert}{\lvert v' \rvert} \Bigr\rfloor \geq 1 . $$ {#eq:qfld-successor}
于是$w > v$。由于$u'$和$v'$符号相反，$w' = u' + kv'$的绝对值是$\lvert u' \rvert - k\lvert v' \rvert$，它介于$0$和$\lvert v' \rvert$之间，而且它的符号与$u'$相同。它不等于$0$，因为$w \neq 0$。所以$(v, w)$是约化基。它的形式与$[a, b, c]$等价，首项系数是$c$。定向基$(v, -\sigma w)$在公共因子$\sigma$的意义下就是基$(\sigma v, -u - kv)$。这是交换$(\alpha, \beta) \mapsto (\beta, -\alpha)$再平移一次，所以中间系数模$2c$等于$-b$。

*只有一个后继和一个前驱。* 若$(v, w)$是具有给定$v$的任一约化基，则$w = \pm u + kv$具有$k \in \mathbb{Z}$。对于符号$-$，数$w' = -u' + kv'$与$v'$符号相反，当且仅当$k < 0$，此时$w < 0$。因此符号为$+$，而$0 < \lvert u' \rvert - k\lvert v' \rvert < \lvert v' \rvert$给出了$k$的@eq:qfld-successor。同样地，$(u, v)$恰好有一个前驱$(t, u)$，其为$t = v - \lfloor v/u \rfloor u$。因此存在一条正数链$\dots, e_{-1}, e_0, e_1, \dots$，其中所有$(e_j, e_{j+1})$都是$\mathfrak{a}$的约化基。由$e_{j+2} \geq e_j + e_{j+1} > 2e_j$可知，当$j \to \infty$有$e_j \to \infty$；当$j \to -\infty$有$e_j \to 0$。

*只有一条链。* 我们断言：若$(u, v)$是约化基，且$\xi \in \mathfrak{a}$不是$0$与$\lvert \xi \rvert < v$，则$\lvert \xi' \rvert \geq \lvert u' \rvert$。设$\xi = xu + yv$。若$y = 0$，结论成立。若$y \neq 0$，则$x$与$y$符号相反，否则$\lvert \xi \rvert \geq v$。由于$u'$与$v'$符号也相反，故$\lvert \xi' \rvert = \lvert x \rvert\lvert u' \rvert + \lvert y \rvert\lvert v' \rvert > \lvert u' \rvert$。

现在设$(u, v)$为$\mathfrak{a}$的任一约化基，且设$e_j \leq u < e_{j+1}$。对$(e_j, e_{j+1})$和$\xi = u$的结论给出$\lvert u' \rvert \geq \lvert e_j' \rvert$。对$(u, v)$和$\xi = e_j < v$的结论给出$\lvert e_j' \rvert \geq \lvert u' \rvert$。所以$u' = \pm e_j'$，因此$u = \pm e_j$，且$u = e_j$，因为两者均为正数。由后继$v = e_{j+1}$的唯一性得证。

*循环。* $\mathfrak{a}$的两个约化基$(u, v)$和$(u_1, v_1)$何时形式相同？这时$v/u = v_1/u_1$，所以$(u_1, v_1) = (\lambda u, \lambda v)$，且$\lambda > 0$。由$\lambda\mathfrak{a} = \mathfrak{a}$可知$\lambda$是单位，由$\operatorname{N}(u_1) = \operatorname{N}(u)$得$\operatorname{N}(\lambda) = 1$。反之，范数为$1$的任一正单位都保持该形式。乘以$\eta$把该链映到自身并保持顺序，所以存在$n \geq 1$，使得对所有$j$有$\eta e_j = e_{j+n}$。范数为$1$的所有正单位都是$\eta$的幂。因此$(e_0, e_1), \dots, (e_{n-1}, e_n)$的形式各不相同，然后重复。它们都是该类的约化形式。$e_j'$的符号每一步都改变，且$\eta' > 0$，所以$n$是偶数。
:::

同一类中，用相邻步得到的约化形式构成一组**约化形式的循环**。证明还说明了一轮变换的作用：它把基乘以$\eta$。由于对第$j$个形式的根$\theta_j$有$e_{j+1}/e_j = \lvert \theta_j \rvert$，我们得到
$$ \eta = \prod_{j=1}^{n} \frac{b_j + \sqrt d}{2\lvert a_j \rvert} $$ {#eq:qfld-unit-product}
对于任一循环的$n$个形式$[a_j, b_j, c_j]$。又$e_{j+2}/e_{j+1} = k_j + e_j/e_{j+1}$，其中$k_j$是@eq:qfld-successor的数。因此周期序列$(k_j)$就是这些根的连分数，倒过来读。这是第二个证明：连分数的周期给出一个单位，如@thm:pell-from-cf。

::: algorithm alg:qfld-cycles (约化形式的循环) {lean="none: the algorithm computes the cycles of reduced indefinite forms, which Mathlib does not have"}
输入：一个基本判别式$d > 0$；第一个函数还需一个约化形式。输出：该形式的右邻居；所有循环的列表，其长度为$h^+(d)$。

```go file=examples/T2/quadratic/quadratic.go region=cycles
// Next returns the right neighbor of the reduced form f of discriminant d > 0.
func Next(f Form, d int64) Form {
    s, m := isqrt(d), 2*abs(f.C)
    b := s - mod(s+f.B, m) // the largest b <= s with b = -f.B mod 2c
    return Form{f.C, b, (b*b - d) / (4 * f.C)}
}

// Cycles returns the cycles of the reduced forms of the fundamental
// discriminant d > 0. Their number is the narrow class number.
func Cycles(d int64) [][]Form {
    var cycles [][]Form
    seen := map[Form]bool{}
    for b := mod(d, 2); b*b < d; b += 2 {
        n := (d - b*b) / 4 // a and c have opposite signs, and |ac| = n
        for a := int64(1); a <= n; a++ {
            for _, f := range []Form{{a, b, -n / a}, {-a, b, n / a}} {
                if n%a != 0 || b <= abs(f.A+f.C) || seen[f] {
                    continue
                }
                var cycle []Form
                for g := f; !seen[g]; g = Next(g, d) {
                    seen[g] = true
                    cycle = append(cycle, g)
                }
                cycles = append(cycles, cycle)
            }
        }
    }
    return cycles
}
```
:::

## 类数与狭义类数

::: proposition prop:qfld-narrow (类数与狭义类数) {lean="none: the proof that the narrow class number is the class number or twice it, by the sign of the norm of the fundamental unit, needs the exact sequence of the narrow class group, which Mathlib does not have"}
设$d > 0$为基本判别式。若$\operatorname{N}(\varepsilon) = -1$，则$h^+(d) = h(d)$。若$\operatorname{N}(\varepsilon) = 1$，则$h^+(d) = 2h(d)$。
:::

证明是@exr:qfld-narrow。它用到$\sqrt d\,\mathcal{O}_K$的类，其形式为$-f$，其中$f$是主形式。当$\operatorname{N}(\varepsilon) = -1$时，形式$[1, b, c]$和$[-1, b, -c]$在同一个循环中。

::: example ex:qfld-cycles (判别式 40、12 和 229)
对于$d = 40$有八个约化形式，分为两个循环（@fig:qfld-cycles）：
$$ \begin{gathered} [1, 6, -1], [-1, 6, 1]; \\ [2, 4, -3], [-3, 2, 3], [3, 4, -2], [-2, 4, 3], [3, 2, -3], [-3, 4, 2] . \end{gathered} $$
所以$h^+(40) = 2$。第一个循环的单位是$\bigl(\frac{6 + \sqrt{40}}{2}\bigr)^2 = (3 + \sqrt{10})^2 = 19 + 6\sqrt{10} = \eta$。由于$\operatorname{N}(3 + \sqrt{10}) = -1$，我们也有$h(40) = 2$。

对于$d = 12$，循环为$[1, 2, -2], [-2, 2, 1]$和$[-1, 2, 2], [2, 2, -1]$。这里$\varepsilon = 2 + \sqrt 3$的范数为$1$。所以$h^+(12) = 2$且$h(12) = 1$。$\mathbb{Z}[\sqrt 3]$的每个理想都是主理想，但$\sqrt 3\,\mathbb{Z}[\sqrt 3]$没有范数为正的生成元。

对于$d = 229$，有三个循环，共$14$个约化形式，分别为$2$、$6$、$6$个形式。由于$\varepsilon = (15 + \sqrt{229})/2$的范数为$-1$，我们有$h(229) = h^+(229) = 3$。
:::

::: figure fig:qfld-cycles {fig=t2-qfld-cycles width=0.95}
判别式$d = 40$的两个约化形式循环。箭头从一个形式指向它的右邻居。每一步第一个系数都变号。
:::

## 范数方程的解

在T1中，$x^2 - dy^2 = n$的解在乘以单位下分成有限多个族（@prop:pell-general-classes）。理想告诉我们有多少个族。$\mathcal{O}_K$中范数同为$n \neq 0$的两个元素生成同一个理想，当且仅当它们的商是范数为$1$的单位。因此，在范数为$1$的单位作用下，范数为$n$的元素族对应于范数为$\lvert n \rvert$且其生成元范数为$n$的理想。

例如，在$\mathbb{Z}[\sqrt 2]$中考虑$x^2 - 2y^2 = 7$。范数为$7$的理想有两个，即$7$上的两个素理想，而该环的所有理想都是主理想。单位$1 + \sqrt 2$的范数为$-1$，所以它们各有一个范数为$7$的生成元。这就是@ex:pell-general-7的两个族。

::: check chk:qfld-real
1. 由@prop:qfld-units求$d = 24$和$d = 60$的基本单位。
2. 求出判别式为$13$的所有约化形式及其循环。验证@eq:qfld-unit-product。
3. $x^2 - 10y^2 = 2$在整数中有没有解？用$d = 40$的循环判断$x^2 - 10y^2 = -1$和$2x^2 + 4xy - 3y^2 = 3$是否也有解。
:::
