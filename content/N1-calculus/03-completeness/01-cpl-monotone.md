---
title: 单调数列
---

一个仅朝一个方向移动的序列不会振荡。如果它还始终低于一个上界，那么它只能趋向于最低的上界，即它的上确界。本节将这一图景转化为一个定理。

::: definition def:monotone-sequence (单调数列)
一个数列$(a_n)$是**递增**的，如果$a_n \le a_{n+1}$对所有$n$成立，是**递减**的，如果$a_n \ge a_{n+1}$对所有$n$成立。若它是递增或递减，则称为**单调**的。使用严格不等式时，称其为严格递增或严格递减。
:::

有些书把这里的“递增”称为“非递减”。常数数列既递增又递减。数列$1/n$严格递减，$2n/(n + 1)$严格递增，$(-1)^n$不是单调的。

## 单调收敛定理

::: theorem thm:monotone-convergence (单调收敛定理)
1. 一个递增且有上界的数列收敛，其极限是$\sup \{ a_n : n \ge 1 \}$。
2. 一个递减且有下界的数列收敛，其极限是$\inf \{ a_n : n \ge 1 \}$。
:::

::: proof
1. 集合$A = \{ a_n : n \ge 1 \}$非空且有上界，因此由完备性公理（@def:reals-complete-field），它有上确界$s$。设$\varepsilon > 0$。数$s - \varepsilon$不是$A$的上界，所以有某一项满足$a_N > s - \varepsilon$。当$n \ge N$时，数列递增，且$s$是上界，所以
$$ s - \varepsilon < a_N \le a_n \le s . $$
因此对所有$\lvert a_n - s \rvert < \varepsilon$有$n \ge N$，且$a_n \to s$。
2. 数列$(-a_n)$递增且有上界$-\inf A$。由第1部分，它趋于$\sup(-A) = -\inf A$，所以由@thm:limit-algebra得$a_n \to \inf A$。
:::

::: lean thm:monotone-convergence
:::

证明以@fig:cpl-monotone-bounded的文字形式呈现。索引$N$来自上确界（@prop:reals-sup-approx）的近似性质，单调性则将$a_N$中的界限传递到后续各项。

该定理在$\mathbb{Q}$中不成立。$\sqrt{2}$的十进制截断$1, 1.4, 1.41, 1.414, \dots$是有理数，递增且始终小于 2，但没有任何有理数是它们的极限。因此，该定理是完备性的一种表现形式。@exr:cpl-mct-implies-complete表明，在阿基米德性质成立的前提下，它等价于完备性公理。

::: corollary cor:cpl-monotone-infinity (无界单调数列)
一个递增且无上界的数列趋向于$\infty$。因此，单调数列当且仅当有界时收敛。
:::

::: proof
设$M$给定。由于$M$不是上界，有某个$a_N > M$，从而对所有$n \ge N$都有$a_n \ge a_N > M$。第二个结论可由@prop:convergent-bounded及递减数列的类似结论得出。
:::

## 由递推关系给出的数列

单调收敛定理是处理递推关系$a_{n+1} = f(a_n)$的标准工具。具体步骤有三：用归纳法证明有界，用归纳法证明单调，再由方程$L = f(L)$求出极限。

::: example ex:cpl-sqrt-recursion (一个嵌套平方根)
设$a_1 = 1$和$a_{n+1} = \sqrt{2 + a_n}$。各项为$1, 1.7321, 1.9319, 1.9829, 1.9957, \dots$。

1. 有界性。若$0 < a_n < 2$，则$2 < 2 + a_n < 4$，因此$0 < a_{n+1} < 2$。由归纳法可知$0 < a_n < 2$对所有$n$成立。
2. 单调性。$a_{n+1}^2 - a_n^2 = 2 + a_n - a_n^2 = (2 - a_n)(1 + a_n) > 0$，所以$a_{n+1} > a_n$。
3. 极限。由@thm:monotone-convergence可知，该数列的极限为$L$，其中$1 \le L \le 2$由@prop:limit-preserves-le得出。平移后的数列$(a_{n+1})$具有相同的极限，因此将极限的运算法则应用于$a_{n+1}^2 = 2 + a_n$可得$L^2 = 2 + L$。该方程的根为$2$和$-1$，所以$L = 2$。
:::

::: pitfall pit:cpl-limit-first (先证明极限存在)
方程$L = f(L)$只说明：如果极限存在，它必须满足什么。对于$a_1 = 1$和$a_{n+1} = 2 a_n$，方程$L = 2L$给出$L = 0$，但$a_n = 2^{n-1} \to \infty$。第3步只有在第1、2步完成之后才成立。
:::

## 希罗迭代法

亚历山大的希罗于公元一世纪用以下规则计算平方根@heath1921。求$\sqrt{c}$时，先取一个猜测值$x > 0$。如果$x$过大，那么$c/x$就过小，反之亦然，因为它们的乘积是$c$。所以取它们的平均值作为下一个猜测值：
$$ x_{n+1} = \frac{1}{2} \Bigl( x_n + \frac{c}{x_n} \Bigr) . $$ {#eq:cpl-heron}
每个猜测都是一个面积为$c$的矩形，下一个矩形更接近正方形。@fig:cpl-heron-iteration展示了$c = 2$和$x_1 = 2$的两个图形。

::: figure fig:cpl-heron-iteration {fig=n1-heron-iteration width=1}
用希罗迭代法从$x_1 = 2$求$\sqrt{2}$。(a) 数列$x_n$（实心点）趋近$\sqrt{2}$，而数$2/x_n$（空心点）也趋近它；从$n = 3$起，两种点在当前尺度下重合。(b) 面积为 2 的矩形，边长分别为$x_n$和$2/x_n$：先是$2 \times 1$，再是$\tfrac32 \times \tfrac43$，然后是$\tfrac{17}{12} \times \tfrac{24}{17}$，已接近正方形。
:::

::: proposition prop:cpl-heron (海龙迭代法收敛)
设$c > 0$，$x_1 > 0$，并由@eq:cpl-heron定义$x_{n+1}$。那么当$n \ge 2$时$x_n \ge \sqrt{c}$，数列从$n = 2$起递减，且$x_n \to \sqrt{c}$。此外，
$$ x_{n+1} - \sqrt{c} = \frac{(x_n - \sqrt{c})^2}{2 x_n} . $$ {#eq:cpl-heron-error}
:::

::: proof
由归纳法，所有项都为正。展开平方：
$$ x_{n+1}^2 - c = \frac{1}{4} \Bigl( x_n^2 + 2c + \frac{c^2}{x_n^2} \Bigr) - c = \frac{1}{4} \Bigl( x_n - \frac{c}{x_n} \Bigr)^2 \ge 0 . $$
所以当$n \ge 2$时$x_n^2 \ge c$。于是$c/x_n \le x_n$，而这两个数的平均数$x_{n+1}$不超过$x_n$。从$n = 2$起，数列递减，且有下界0，所以由@thm:monotone-convergence，它有极限$L$。由$x_n^2 \ge c$得到$L^2 \ge c$，因此$L > 0$。对$2 x_n x_{n+1} = x_n^2 + c$应用极限的运算法则得$2L^2 = L^2 + c$，所以$L^2 = c$，且$L = \sqrt{c}$。对于@eq:cpl-heron-error，有$2 x_n (x_{n+1} - \sqrt{c}) = x_n^2 + c - 2 x_n \sqrt{c} = (x_n - \sqrt{c})^2$。
:::

由@eq:cpl-heron-error可知，每一步的误差被平方，最多乘以因子$1/(2x_n) \approx 0.35$。实际上，每一步正确数字的位数会翻倍。对于$c = 2$和$x_1 = 2$：

| $n$ | $x_n$ | $x_n$ 以小数表示 | $x_n^2 - 2$ |
| --- | --- | --- | --- |
| 1 | $2$ | $2$ | $2$ |
| 2 | $3/2$ | $1.5$ | $1/4$ |
| 3 | $17/12$ | $1.41667$ | $1/144$ |
| 4 | $577/408$ | $1.4142157$ | $1/166464$ |
| 5 | $665857/470832$ | $1.41421356237469$ | 关于 $4.5 \times 10^{-12}$ |

从$n = 2$起，每个$x_n = p/q$都满足$p^2 - 2q^2 = 1$，所以$x_n^2 - 2 = 1/q^2$。每一项都是有理数，而极限不是。这再次体现了第1章的缺口：迭代在$\mathbb{Q}$中进行，只有$\mathbb{R}$的完备性才使它有极限。

::: algorithm alg:cpl-heron (埃龙迭代)
1. 给定$c > 0$，起点$x > 0$和步数$n$
2. 重复 $n$ 次
3. | 集合 $x = (x + c/x)/2$
4. 返回 $x$
:::

下面的 Go 函数在精确有理数上运行 @alg:cpl-heron，使用 `math/big`，并保留所有项。对于 $c = 2$ 和 $x_1 = 2$，它返回表格中的分数，测试会检查 $x_n^2 - 2 = 1/q^2$ 中的每一项。这些分数增长很快：$x_n$ 的分母的数字位数大约是 $x_{n-1}$ 的两倍，因此精确算术只能维持几步，之后浮点运算便取而代之。

```go file=examples/N1/heron/heron.go region=heron
x := new(big.Rat).Set(x1)
out := []*big.Rat{x}
for k := 0; k < n; k++ {
    q := new(big.Rat).Quo(c, x) // c/x lies on the other side of the root
    next := new(big.Rat).Add(x, q)
    next.Quo(next, two) // the mean of x and c/x
    out = append(out, next)
    x = next
}
return out
```

::: check chk:cpl-monotone
1. $a_n = n/(n^2 + 1)$是否单调？证明你的答案。
2. 用$x_1 = 2$中的$c = 3$进行赫隆迭代，计算前三个项。
3. 设 $a_1 = 3$ 和 $a_{n+1} = (a_n + 4)/2$。证明 $(a_n)$ 收敛，并求其极限。
:::
