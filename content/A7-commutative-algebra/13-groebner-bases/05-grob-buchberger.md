---
title: 布赫贝格尔算法
---

我们如何检验一个格罗布纳基？$\operatorname{in}(I)$包含$I$中的无穷多个元素。只有在首项相消时，生成元的组合才会出现意外的首项。布赫伯格证明，只需检验每对生成元之间的一次相消即可。

## S-多项式

::: definition def:grob-s-polynomial (S-多项式)
固定一个单项式顺序。设$f, g \in P$非零，且$L$是$\mathrm{LM}(f)$与$\mathrm{LM}(g)$的最小公倍式。$f$与$g$的**S-多项式**是
$$ S(f, g) = \frac{L}{\mathrm{LT}(f)}\, f - \frac{L}{\mathrm{LT}(g)}\, g . $$ {#eq:grob-s-polynomial}
:::

::: lean def:grob-s-polynomial
:::

两个乘积的首项都是$L$，系数为$1$。因此$S(f, g)$等于$0$，或其首项单项式小于$L$。它属于$(f, g)$，且满足$S(g, f) = -S(f, g)$。对于grlex中的$f = x^3 - y^2$和$g = xy^2 - x$，有$L = x^3y^2$和
$$ S(f, g) = y^2(x^3 - y^2) - x^2(xy^2 - x) = x^3 - y^4 , $$
如同@fig:grob-s-polynomial所示。

::: figure fig:grob-s-polynomial {fig=a7-grob-s-polynomial width=0.7}
$f = x^3 - y^2$与$g = xy^2 - x$的S-多项式，其中$x^ay^b$在$(a, b)$处。乘以$y^2$将$f$的两项上移，乘以$x^2$将$g$的两项向右移动。首项在$L = x^3y^2$相遇并抵消。带环的点$y^4$和$x^3$保留。点$x^3$也是$f$的一项。
:::

::: lemma lem:grob-cancellation (约分)
固定一个单项式序，设$x^\delta$为一个单项式。

1. 设$p_1, \dots, p_e \in P$非零，且对所有$j$有$\mathrm{LM}(p_j) = x^\delta$，并设$c_1, \dots, c_e \in k$。假设$\sum_j c_j p_j$是$0$或其首项小于$x^\delta$。则$\sum_j c_j p_j$是$k$上的$S(p_1, p_e), \dots, S(p_{e - 1}, p_e)$的线性组合。这些项中的每一项都是$0$或其首项小于$x^\delta$。
2. 设$f, g \in P$非零，且设$u, v$为具有$u\,\mathrm{LM}(f) = v\,\mathrm{LM}(g) = x^\delta$的单项式。则$\mathrm{LM}(f)$与$\mathrm{LM}(g)$的最小公倍数$L$整除$x^\delta$，且$S(uf, vg) = (x^\delta/L)\, S(f, g)$。
:::

::: proof
*第一部分.* $x^\delta$与$x^\delta$的最小公倍数是$x^\delta$。所以$S(p_j, p_e) = p_j/\mathrm{LC}(p_j) - p_e/\mathrm{LC}(p_e)$，且$x^\delta$约去。得$d_j = c_j\,\mathrm{LC}(p_j)$。$x^\delta$在$\sum_j c_j p_j$中的系数是$d_1 + \dots + d_e$，由假设可知它是$0$。因此
$$ \sum_{j < e} d_j\, S(p_j, p_e) = \sum_{j < e} c_j p_j - \Bigl(\sum_{j < e} d_j\Bigr) \frac{p_e}{\mathrm{LC}(p_e)} = \sum_{j < e} c_j p_j + \frac{d_e}{\mathrm{LC}(p_e)}\, p_e = \sum_{j \le e} c_j p_j . $$

*第二部分.* 单项式 $x^\delta$ 是 $\mathrm{LM}(f)$ 和 $\mathrm{LM}(g)$ 的公倍式，因此 $L$ 整除它。由于 $\mathrm{LT}(uf) = u\,\mathrm{LT}(f)$ 和 $\mathrm{LT}(vg) = v\,\mathrm{LT}(g)$，
$$ S(uf, vg) = \frac{x^\delta}{\mathrm{LT}(f)}\, f - \frac{x^\delta}{\mathrm{LT}(g)}\, g = \frac{x^\delta}{L}\, S(f, g) . $$
:::

::: lean lem:grob-cancellation
:::

## 准则

::: theorem thm:grob-criterion (贝克伯格准则)
固定一个单项式顺序。设$g_1, \dots, g_s \in P$非零，且设$I = (g_1, \dots, g_s)$。下列条件等价。

1. 集合$\{g_1, \dots, g_s\}$是$I$的格罗布纳基。
2. 对于所有 $i < j$，$S(g_i, g_j)$除以列表 $g_1, \dots, g_s$ 的余数为 $0$。
3. 对于所有 $i < j$，多项式 $S(g_i, g_j)$ 有关于 $g_1, \dots, g_s$ 的标准表示。
:::

::: proof
*(1) 推出 (2)。* 由于 $S(g_i, g_j) \in I$，这由@cor:grob-membership可得。

*(2) 推出 (3)。* 余数为 $0$ 的除法根据@thm:grob-division的性质2给出标准表示。

(3) 推出 (1)。设 $f \in I$ 非零。我们证明某个 $\mathrm{LM}(g_i)$ 整除 $\mathrm{LM}(f)$。将
$$ f = h_1 g_1 + \dots + h_s g_s , $$ {#eq:grob-representation}
并设$x^\delta$为满足$h_i \ne 0$的单项式$\mathrm{LM}(h_i g_i)$中最大的一个。这样的方程有很多。由@prop:grob-well-ordered可知，我们可以选取其中一个使得$x^\delta$最小。则有$\mathrm{LM}(f) \le x^\delta$。若它们相等，则存在$i$使得$\mathrm{LM}(f) = \mathrm{LM}(h_i)\,\mathrm{LM}(g_i)$成立，问题得证。

假设$\mathrm{LM}(f) < x^\delta$。我们找到了一个最大单项式更小的方程，这就产生了矛盾。令$J$为所有满足$\mathrm{LM}(h_i g_i) = x^\delta$的$i$组成的集合。对$i \in J$，将$\mathrm{LT}(h_i) = c_i u_i$写成$c_i \in k$与单项式$u_i$的和，并设$p_i = u_i g_i$。则$\mathrm{LM}(p_i) = x^\delta$，且
$$ f = \sum_{i \in J} c_i p_i + \sum_{i \in J} \bigl(h_i - \mathrm{LT}(h_i)\bigr) g_i + \sum_{i \notin J} h_i g_i . $$ {#eq:grob-split}
最后两个和中的所有乘积都是$0$，或者首项单项式小于$x^\delta$。$f$也如此，因而$\sum_{i \in J} c_i p_i$也如此。设$e$是$J$中最大的指标。由@lem:grob-cancellation的第1部分，存在$b_j \in k$使
$$ \sum_{i \in J} c_i p_i = \sum_{j \in J,\ j \ne e} b_j\, S(p_j, p_e) . $$
由第2部分，对某个单项式$v_j$有$S(p_j, p_e) = v_j\, S(g_j, g_e)$。根据（3），$S(g_j, g_e) = \sum_l a_{jl}\, g_l$是标准表示。因此对$a_{jl} \ne 0$
$$ \mathrm{LM}(v_j a_{jl} g_l) \le v_j\,\mathrm{LM}\bigl(S(g_j, g_e)\bigr) = \mathrm{LM}\bigl(S(p_j, p_e)\bigr) < x^\delta . $$
将@eq:grob-split中的第一个和式替换为$\sum_j \sum_l b_j v_j a_{jl}\, g_l$，并合并每个$g_l$的倍数。结果是一个形如@eq:grob-representation的方程，其中每个乘积都是$0$，或者其首项单项式小于$x^\delta$。这与$x^\delta$的选择矛盾。
:::

::: lean thm:grob-criterion
:::

我们把这个定理称为**Buchberger准则**。它把无限多次检验化为有限次检验。条件3在证明中更容易使用，因为列表增大时，标准表示仍然是标准表示。

作为第一个应用，我们来证明关于阶梯的断言。设$g_1 = x^3 - y^2$、$g_2 = xy^2 - x$和$g_3 = y^4 - y^2$，按grlex序。则
$$ S(g_1, g_2) = x^3 - y^4 = g_1 - g_3 , \qquad S(g_1, g_3) = x^3y^2 - y^6 = y^2 g_1 - y^2 g_3 , \qquad S(g_2, g_3) = 0 . $$
在前两个方程中，乘积的首项都不高于左边的首项。因此它们是标准表示，从而$\{g_1, g_2, g_3\}$是格罗布纳基。

## 算法

如果某个余式不是$0$，就把它加入列表。这就是@fig:grob-flow的算法。

::: figure fig:grob-flow {fig=a7-grob-flow width=0.75}
Buchberger算法。余式$r \ne 0$加入列表$G$，并带来新的元素对。当没有元素对剩下时，算法结束。
:::

::: theorem thm:grob-algorithm (Buchberger算法)
固定一个单项式序，设$f_1, \dots, f_s \in P$。令$G$为由那些不为$0$的$f_i$组成的列表。以任意顺序考察$G$中元素的所有元素对。对每一对，计算其S多项式除以$G$所得的余式$r$。如果$r \ne 0$，就把$r$追加到$G$中；这样$r$与已有元素组成的元素对也须处理。这个过程会停止，最后$G$是$(f_1, \dots, f_s)$的一个格罗布纳基。
:::

::: proof
*它会停止。* 设$r \ne 0$，并把它追加到$G$。不存在满足$g \in G$的$\mathrm{LM}(g)$能整除$\mathrm{LM}(r)$，所以$\mathrm{LM}(r)$不在这些$\mathrm{LM}(g)$的首项单项式生成的理想中。因此，每加入一个新元素，这个单项式理想就严格增大。环$P$是诺特环（A4，@cor:noeth-polynomials），所以$P$中的理想满足升链条件。因此只会追加有限多个元素，元素对也只有有限多个。

*它是正确的。* 每个S多项式和每个余式都属于$I = (f_1, \dots, f_s)$，所以$G$始终生成$I$。设$g, g'$是最终列表中的一个元素对。处理它时，除法得到$S(g, g') = \sum_i q_i g_i + r$，其中$g_i$是当时列表中的元素。如果$r = 0$，这就是标准表示。如果$r \ne 0$，那么$r$在最终列表中，且$\mathrm{LM}(r) \le \mathrm{LM}(S(g, g'))$，所以这也是标准表示。由@thm:grob-criterion，$G$是$I$的一个格罗布纳基。
:::

::: lean thm:grob-algorithm
:::

这种形式的**Buchberger算法**处理每一个元素对。有些元素对可以跳过，例如当$\mathrm{LM}(g)$和$\mathrm{LM}(g')$没有公共变量时（@exr:grob-buchberger-thesis）。

## 约化基

格罗布纳基不唯一，因为可以加入$I$中任意其他非零元素。其中有一个由$I$和单项式序唯一确定。

::: definition def:grob-reduced (约化格罗布纳基)
格罗布纳基$G$是**约化格罗布纳基**，当且仅当对每个$g \in G$都有$\mathrm{LC}(g) = 1$，并且对任意满足$g' \ne g$的$g' \in G$，$g$的任何项都不被$\mathrm{LM}(g')$整除。
:::

::: lean def:grob-reduced
:::

::: theorem thm:grob-reduced (约化基的存在性与唯一性)
固定一个单项式序。$P$的每个理想$I$都恰有一个约化格罗布纳基。
:::

::: proof
令$M$为$\operatorname{in}(I)$中不被$\operatorname{in}(I)$中其他单项式整除的单项式组成的集合。$\operatorname{in}(I)$的每个单项式在$M$中都有一个因式，即$\operatorname{in}(I)$中度数最低的因式。所以$M$生成$\operatorname{in}(I)$。反之，由A4的@lem:noeth-monomial-membership，生成$\operatorname{in}(I)$的单项式集合一定包含$M$。所以由Dickson引理，$M$是有限的。记$M = \{m_1, \dots, m_s\}$。

*存在性。* 设 $r_i$ 为 $m_i$ 模 $I$ 的余式，且设 $g_i = m_i - r_i \in I$。$r_i$ 的任意一项都不在 $\operatorname{in}(I)$ 中，但 $m_i$ 在其中。因此，$m_i$ 在 $g_i$ 中以系数 $1$ 出现，且 $g_i \ne 0$。$g_i$ 的首项在 $\operatorname{in}(I)$ 中，且 $m_i$ 是 $g_i$ 在其中的唯一单项式。因此，$\mathrm{LT}(g_i) = m_i$，且 $\{g_1, \dots, g_s\}$ 构成一个格罗布纳基。它是约化的，因为没有 $m_j$ 整除 $r_i$ 的任一项，且没有 $m_j$ 满足 $j \ne i$ 整除 $m_i$。

*唯一性。* 设$G$是$I$的约化格罗布纳基。它的首项单项式生成$\operatorname{in}(I)$，所以其中包含$m_1, \dots, m_s$。$G$的每个首项单项式都是某个$m_i$的倍数。按定义，对不同的$g' \in G$，没有$\mathrm{LM}(g)$能被$\mathrm{LM}(g')$整除。所以$G$恰有$s$个元素，它们的首项为$m_1, \dots, m_s$。设$g \in G$的首项为$m_i$，并写成$g = m_i - r$。$r$的每一项都小于$m_i$，所以$m_i$不整除其中任何项。因为$G$是约化的，其他的$m_j$也不整除其中任何项。所以$r$的任何项都不在$\operatorname{in}(I)$中，故$m_i - r = g \in I$。由@prop:grob-unique-remainder，得$r = r_i$且$g = g_i$。
:::

::: lean thm:grob-reduced
:::

两个理想相等当且仅当它们在某一顺序下的简化格罗布纳基相同。特别地，$I = P$当且仅当简化基为$\{1\}$。

::: algorithm alg:grob-buchberger (约化 Gröbner 基)
输入：有理系数多项式的一个列表`fs`，每一项的项可任意排列。`Buchberger`的输出：@thm:grob-algorithm的 Gröbner 基。`Reduced`的输出：由@thm:grob-reduced的存在性证明得到的约化基，其中最大首项放在最前面。函数`minimal`检验$\mathrm{LM}(g_i)$是否属于$m_j$中的一个，并为每个$m_j$选出一个元素。

```go file=examples/A7/groebner/groebner.go region=buchberger
// sorted returns a copy of f with its terms sorted by o.
func (o Order) sorted(f Poly) Poly {
    g := slices.Clone(f)
    slices.SortFunc(g, func(s, t Term) int { return o(t.E, s.E) })
    return g
}

// Buchberger returns a Gröbner basis of the ideal generated by fs. It sorts
// a copy of each generator, so the terms of fs may come in any order.
func (o Order) Buchberger(fs []Poly) []Poly {
    var g []Poly
    for _, f := range fs {
        if len(f) > 0 {
            g = append(g, o.sorted(f))
        }
    }
    for j := 1; j < len(g); j++ {
        for i := 0; i < j; i++ {
            if _, r := o.Divide(o.SPoly(g[i], g[j]), g); len(r) > 0 {
                g = append(g, r)
            }
        }
    }
    return g
}

// Reduced returns the reduced Gröbner basis of the ideal generated by fs.
func (o Order) Reduced(fs []Poly) []Poly {
    g := o.Buchberger(fs)
    var out []Poly
    for i := range g {
        if !minimal(g, i) {
            continue
        }
        m := Poly{{big.NewRat(1, 1), g[i][0].E}}
        _, r := o.Divide(m, g)
        out = append(out, o.sub(m, Term{m[0].C, make([]int, len(m[0].E))}, r))
    }
    slices.SortFunc(out, func(f, h Poly) int { return o(h[0].E, f[0].E) })
    return out
}
```
:::

## 手工计算过程

设$I = (y - x^2, z - x^3)$是$k[x, y, z]$中的理想，取字典序$x > y > z$。我们把生成元写成首项系数为$1$的形式：$g_1 = x^2 - y$和$g_2 = x^3 - z$。第一个 S-多项式是
$$ S(g_1, g_2) = x(x^2 - y) - (x^3 - z) = -xy + z . $$
$xy$和$z$都不能整除首项单项式，所以余式是新的；不计符号，它就是$g_3 = xy - z$。配对列表从一对增加到三对。@fig:grob-buchberger展示了全程。新元素是$g_4 = xz - y^2$和$g_5 = y^3 - z^2$，所有含$g_5$的配对余式都是$0$。

::: figure fig:grob-buchberger {fig=a7-grob-buchberger width=0.9}
对字典序下的$g_1 = x^2 - y$和$g_2 = x^3 - z$，用 Buchberger 算法。十组配对，附 S-多项式与余式。强调行表示加入一个新元素：该元素是余式，其符号使首项系数为$1$。
:::

首项单项式是$x^2, x^3, xy, xz, y^3$。由于$x^2$整除$x^3$，去掉$g_2$。其余元素满足@def:grob-reduced，因此约化 Gröbner 基为
$$ x^2 - y, \qquad xy - z, \qquad xz - y^2, \qquad y^3 - z^2 . $$ {#eq:grob-cubic-lex}

::: check chk:grob-buchberger
1. 在字典序下，计算$f = 2x^2y - z$和$g = 3xy^2 + 1$的$S(f, g)$。
2. 手动检查@fig:grob-buchberger中行为$(2, 4)$和$(3, 4)$的两行。
3. 求$(2x + 4y,\ x + y)$在字典序下的约化 Gröbner 基。对次数为$1$的多项式，该算法会做什么？
:::
