---
title: 用降维法研究同余数
---

本节对同余数曲线$E_n : y^2 = x^3 - n^2x$做完整的2-降维，其中$e_1 = 0$、$e_2 = n$、$e_3 = -n$和$n$无平方因子。2阶点的像为
$$ \delta(T_1) = (-1, -n) , \qquad \delta(T_2) = (n, 2) , \qquad \delta(T_3) = (-n, -2n) , $$
先去掉$(-n^2, -n)$、$(n, 2n^2)$和$(-n, -2n)$中的平方因子。当$n$为偶数时，$-2n$表示它的无平方因子部分$-n/2$。@sec:tdsc-local的实检验保留满足$d_1d_2 > 0$的数对。

## 三角形与点

边长为有理数$a$、$b$、$c$、面积为$n = ab/2$的直角三角形，给出点
$$ (x, y) = \left( \frac{c^2}{4}, \; \frac{c(a^2 - b^2)}{8} \right) $$
它在$E_n$上。确实$x^2 - n^2 = (c^4 - 4a^2b^2)/16 = (a^2 - b^2)^2/16$，所以$x^3 - n^2x = y^2$。这里$a \neq b$，因为$c = a\sqrt{2}$是无理数，所以$y \neq 0$。三角形3、4、5给出$E_6$上的点$(25/4, -35/8)$，即开头的点$2P$。第11章证明逆命题：满足$y \neq 0$的点对应一个三角形。

所以，若$E_n(\mathbb{Q})$只有四个点$O$、$T_1$、$T_2$、$T_3$，则$n$不是同余数。对$n = 1, 2, 3$，扭子群也不更大。素数$p = 7$和$p = 11$不整除$2n$，且$\#\tilde{E}_n(\mathbb{F}_7) = 8$，$\#\tilde{E}_n(\mathbb{F}_{11}) = 12$。由@thm:tors-reduction-injective，扭子群的阶整除4。

## 秩为 0

::: proposition prop:tdsc-x3-minus-x (曲线 $y^2 = x^3 - x$)
曲线$y^2 = x^3 - x$的秩为0，且$E(\mathbb{Q}) = \{O, (0, 0), (1, 0), (-1, 0)\}$。所以1不是同余数。
:::

::: proof
这里$(e_1 - e_2)(e_1 - e_3) = -1$且$(e_2 - e_1)(e_2 - e_3) = 2$。所以$d_1 \in \{\pm 1\}$且$d_2 \in \{\pm 1, \pm 2\}$，共八个候选。实检验保留$(1, 1)$、$(1, 2)$、$(-1, -1)$和$(-1, -2)$。它们分别是$\delta(O)$、$\delta(T_2)$、$\delta(T_1)$和$\delta(T_3)$。所以像有4个元素，由@thm:tdsc-rank-formula得$r = 0$。扭子群的阶整除4，所以$E(\mathbb{Q})$就是上面列出的四个点。
:::

实检验就足以判定$n = 1$。这就是费马定理：不存在面积为1、边长为有理数的直角三角形。它是@thm:dio-right-triangle的一个情形。对于$n = 2$和$n = 3$，还需要2进检验。

::: proposition prop:tdsc-n2-n3 (曲线 $y^2 = x^3 - 4x$ 和 $y^2 = x^3 - 9x$)
曲线$E_2$和$E_3$的秩为0，其有理点是$O$以及三个2阶点。所以2和3不是同余数。
:::

::: proof
通过实数检验的数对构成一个群$G$，$\delta$的像是$G$的子群。设$H$是由$O$、$T_1$、$T_2$、$T_3$的四个像生成的子群。这四个像互不相同，因为每个$\delta(T_i)$都有一个坐标不是1。如果像比$H$大，它就包含一个完整的陪集$gH \neq H$，特别是包含我们选定的代表元。

对于$n = 2$，候选数满足$d_1, d_2 \in \{\pm 1, \pm 2\}$，所以$G$有8个元素，且$H = \{(1, 1), (-1, -2), (2, 2), (-2, -1)\}$。另一个陪集包含$(1, 2)$，而@sec:tdsc-local证明了$C_{1,2}$没有2进点。

对于$n = 3$，$d_1 \in \{\pm 1, \pm 3\}$，且$d_2 \in \{\pm 1, \pm 2, \pm 3, \pm 6\}$，所以$G$有16个元素。这里$H = \{(1, 1), (-1, -3), (3, 2), (-3, -6)\}$，另外三个陪集分别包含$(1, 2)$、$(1, 3)$和$(1, 6)$。覆盖$C_{1, k}$是
$$ u^2 - kv^2 = 3t^2 , \qquad u^2 - kw^2 = -3t^2 . $$
取一个$\mathbb{Z}_2$上的本原解，并回想：平方数模8只能是0、1或4。

- $k = 2$。模2，$u \equiv t$。如果两者都是偶数，$2v^2 = u^2 - 3t^2 \equiv 0 \pmod 4$会使$v$为偶数，同理$w$。所以$u$和$t$是奇数，且$2v^2 = u^2 - 3t^2 \equiv 6 \pmod 8$。于是$v^2 \equiv 3 \pmod 4$，这是不可能的。
- $k = 3$。$u^2 - 3v^2$模8的取值是0、1、4、5和6，所以$t$是偶数。于是$u^2 - 3v^2 \equiv 0 \pmod 4$迫使$u$和$v$为偶数，同理$w$。
- $k = 6$。$u^2 - 6w^2$模8的取值是0、1、2、3、4和6，从不等于$-3 \equiv 5$，所以$t$是偶数。于是$u^2 \equiv 2v^2 \pmod 4$迫使$u$为偶数，进而$v$为偶数，同理$w$。

所以除了$H$之外，没有其他陪集与像相交，且$r = 0$。挠群的阶整除4，证明完毕。
:::

## 秩为1

对于$n = 6$，点$P = (-3, 9)$不是2阶点，它给出下降法必须找到的八组配对。

::: proposition prop:tdsc-n6 (曲线$y^2 = x^3 - 36x$)
曲线$E_6 : y^2 = x^3 - 36x$的秩为1，而$\delta(E_6(\mathbb{Q}))$是
$$ \{(1, 1), (-1, -6), (6, 2), (-6, -3), (-3, -1), (3, 6), (-2, -2), (2, 3)\} . $$
:::

::: proof
前四组是$O$和$T_i$的像，它们构成$H$。$P$的像是$(-3, -1) \notin H$。所以像包含由$H$和$(-3, -1)$生成的8元子群$H'$，它就是所列的集合。

候选数满足$d_1, d_2 \in \{\pm 1, \pm 2, \pm 3, \pm 6\}$，实数检验留下一个由32组配对构成的群$G$。所以$G/H'$有四个元素，除$H'$外的三个陪集分别包含$(1, 2)$、$(1, 3)$和$(1, 6)$。对于$n = 3$，我们排除$C_{1, k}$，这时用方程$u^2 - kv^2 = 6t^2$和$u^2 - kw^2 = -6t^2$。

- $k = 2$这里$u$是偶数。代入$u = 2u_1$后，方程变为$2u_1^2 - v^2 = 3t^2$和$2u_1^2 - w^2 = -3t^2$。所以$v \equiv t \equiv w \pmod 2$，且这三个数都是奇数，因为$u$是偶数。于是$2u_1^2 = v^2 + 3t^2 \equiv 4 \pmod 8$，且$u_1^2 \equiv 2 \pmod 4$，这是不可能的。
- $k = 3$。模2，$u \equiv v \equiv w$。如果它们都是偶数，$6t^2 \equiv 0 \pmod 4$会使$t$为偶数。所以$u$、$v$、$w$是奇数。两式相减得$3(w^2 - v^2) = 12t^2$，且$w^2 - v^2 \equiv 0 \pmod 8$，所以$t$是偶数。于是$u^2 - 3v^2 \equiv 6 \pmod 8$，而$6t^2 \equiv 0 \pmod 8$。
- $k = 6$。这里$u = 2u_1$是偶数，且$2u_1^2 = 3(v^2 + t^2) = 3(w^2 - t^2)$。所以$v$、$w$、$t$奇偶性相同，且它们都是奇数。于是$v^2 + t^2 \equiv 2 \pmod 8$给出$2u_1^2 \equiv 6 \pmod 8$，且$u_1^2 \equiv 3 \pmod 4$。

所以像是$H'$，有$8 = 2^{1+2}$个元素，且由@thm:tdsc-rank-formula得$r = 1$。
:::

@fig:tdsc-grid展示了$E_6$的全部64个候选数。网格算法发现，像以外的每个候选数都在2处不通过，搜索则为像中的八组配对各找到一个点。例如$(2, 3)$由$x = 18$取到，$(1, 1)$由$2P$取到。

::: figure fig:tdsc-grid {fig=t4-tdsc-grid width=0.85}
$(d_1, d_2)$的64个候选数$y^2 = x^3 - 36x$，横向是$d_1$，纵向是$d_2$。标R的格子不通过实数检验，标2的格子不通过2处的检验，八个填实的格子由有理点取到，用其$x$坐标标注。
:::

数字5也是如此。在$E_5$上，点$(-4, 6)$满足$\delta = (-4, -9) = (-1, -1)$，它不在$O$的四个像和$T_i$之中。实数检验从32个候选数中留下16个，所以剩下一个陪集，即$(1, 2)$的陪集。在$C_{1,2}$上，与$n = 3$的情形一样，$u^2 - 2v^2 = 5t^2$迫使$u$和$t$为奇数，于是$2v^2 \equiv -4 \pmod 8$，所以$v^2 \equiv 2 \pmod 4$。因此$E_5$的秩为1，且5是同余数，相应的三角形边长为$3/2$、$20/3$和$41/6$。

## 这个程序

这些步骤合并为一个算法。它的输出给出秩的上界和下界。

::: algorithm alg:tdsc-rank (用完全2-下降求秩)
输入：互不相同的整数$e_1$、$e_2$、$e_3$，以及搜索上界$B$。

1. 运行 @alg:tdsc-grid。设 $\Sigma$为它保留的数对集合，设 $\Sigma$有 $2^{s+2}$个元素。
2. 对$\Sigma$中的每一组配对，用上界$B$运行@alg:tdsc-search。
3. 设$F$是由$\delta(E(\mathbb{Q})_{\mathrm{tors}})$以及找到点的各配对生成的群，设$F$有$2^{f+2}$个元素。若没有4阶点，则$\delta(E(\mathbb{Q})_{\mathrm{tors}})$就是$O$、$T_1$、$T_2$、$T_3$的像构成的集合。
4. 返回$f \leq r \leq s$，以及$\Sigma$中不在$F$里的配对。
:::

这些界限成立，是因为$F \subseteq \delta(E(\mathbb{Q})) \subseteq \Sigma$，且$F$和$\Sigma$都是群。当$f = s$时，秩就确定了。

```go file=examples/T4/descent/search.go region=rank
// Rank runs a complete 2-descent. The image of E(Q) contains the group
// generated by the pairs where Search finds a point, and lies in the set
// of locally soluble candidates, so the rank r has Lower <= r <= Upper.
func (c Curve) Rank(bound int64) Result {
    sel := c.Selmer()
    res := Result{Selmer: sel, Points: map[Pair]Point{}}
    gens := c.Torsion()
    for _, d := range sel {
        if p, ok := c.Search(d, bound); ok {
            res.Points[d] = p
            gens = append(gens, d)
        }
    }
    found := Generate(gens)
    for _, d := range sel {
        if !found[d] {
            res.Missing = append(res.Missing, d)
        }
    }
    res.Lower = log2(len(found)) - 2
    res.Upper = log2(len(sel)) - 2
    return res
}

```

对于$n = 1, 2, 3$，程序返回$0 \leq r \leq 0$；对于$n = 5, 6, 7$，它返回$1 \leq r \leq 1$。$n = 7$对应的点是$(25, 120)$，其$\delta = (1, 2)$。

::: check chk:tdsc-examples
1. 在$E_{10} : y^2 = x^3 - 100x$上计算$\delta(T_1)$、$\delta(T_2)$、$\delta(T_3)$。
2. 在$E_5$上，检查$(-4, 6)$是一个点，且$2(-4, 6)$的$x$坐标是$1681/144$。哪个三角形给出这个点？
3. 在$E_6$上，验证$x = 18$对应一个点，并计算该点在$\delta$作用下的像。
:::
