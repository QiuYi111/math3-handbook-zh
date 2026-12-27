---
title: 找因数
---

算法的第4步需要所有次数小于$k$的$f$，其中$y - f(x)$整除$Q(x, y)$。由@thm:pring-division可知，这意味着$Q(x, f(x)) = 0$。罗思和鲁克斯坦依次求出$f$的系数，从常数项开始。

设 $f = c_0 + c_1 x + \dots + c_{k-1}x^{k-1}$ 和 $Q(x, f(x)) = 0$。令 $x = 0$。则 $Q(0, c_0) = 0$，所以 $c_0$ 是多项式 $Q(0, y)$ 的一个一元根。这仅在 $Q(0, y) \ne 0$ 成立时才有帮助。因此，我们首先将 $Q$ 除以能整除它的最高次幂的 $x$。然后写出 $f = c_0 + x f_1$，并以相同方式在多项式 $Q(x, xy + c_0)$ 中寻找 $f_1$。

::: algorithm alg:ldec-roth-ruckenstein (罗思与鲁克斯坦)
1. 一个关于$\mathbb{F}_q[x, y]$和$k \ge 1$的多项式$Q \ne 0$；运行$\operatorname{visit}(Q; \;)$，不包含系数
2. $\operatorname{visit}(P; c_0, \dots, c_{s-1})$:
3. 如果 $s = k$：输出 $c_0 + \dots + c_{k-1}x^{k-1}$ 如果 $P(x, 0) = 0$；返回
4. 将$P$除以能整除它的$x$的最高次幂
5. 对每一个$\gamma \in \mathbb{F}_q$带$P(0, \gamma) = 0$：执行$\operatorname{visit}(P(x, xy + \gamma); c_0, \dots, c_{s-1}, \gamma)$
:::

```go file=examples/D5/listdecode/listdecode.go region=roots
var visit func(p Poly2, g gf.Poly)
visit = func(p Poly2, g gf.Poly) {
    nodes[len(g)]++
    if len(g) == k {
        if p[0].Deg() < 0 { // p(x, 0) = 0
            list = append(list, g)
        }
        return
    }
    p = divideX(p)
    for _, c := range f.Roots(atZero(p)) {
        visit(substitute(f, p, c), append(slices.Clone(g), c))
    }
}
visit(q, nil)
```

这里`divideX`是第4步，`atZero`返回$P(0, y)$，`substitute`返回$P(x, xy + \gamma)$，而`nodes`统计调用次数。

::: theorem thm:ldec-roth-ruckenstein (罗思与鲁克斯坦) {lean="none: needs an invariant of the recursion over the coefficients of the roots and a count of its calls; the proof is long"}
设 $Q \in \mathbb{F}_q[x, y]$与 $Q \ne 0$，且设 $k \ge 1$。@alg:ldec-roth-ruckenstein恰好返回满足 $f$的多项式，其中 $\deg f < k$，且 $y - f(x)$整除 $Q$，每个恰好一次。对于每个 $s$满足 $1 \le s \le k$，至多有 $\deg_y Q$次调用，每次使用 $s$个系数。
:::

::: proof
*不变量*。在每次调用中，对于$s$个系数，存在一个数$a \ge 0$，使得
$$ x^a P(x, y) = Q(x, \, c_0 + c_1 x + \dots + c_{s-1}x^{s-1} + x^s y) . $$ {#eq:ldec-invariant}
对于$s = 0$此式成立于$a = 0$。第4步将$P$乘以$x$的幂，这个因子并入$a$。然后在等式两边将$y$替换为$xy + \gamma$，得到下一次调用的方程。此外$P \ne 0$：将$y$替换为$g(x) + x^s y$会使$y$中的首项系数乘以$x$的幂。

*只接受正确答案。* 对于$s = k$，将$y = 0$代入@eq:ldec-invariant。因此$P(x, 0) = 0$当且仅当$Q(x, g(x)) = 0$对$g = c_0 + \dots + c_{k-1}x^{k-1}$成立。这意味着$y - g$整除$Q$。使用不同$k$个系数的调用对应不同的多项式$g$。

*所有答案。* 设$Q(x, f(x)) = 0$，其中$f = c_0 + \dots + c_{k-1}x^{k-1}$。我们对$s$进行归纳，证明该调用对$c_0, \dots, c_{s-1}$会被执行。当$s = 0$时成立。若它对$s < k$成立，则将$y = f_s(x) = c_s + c_{s+1}x + \dots + c_{k-1}x^{k-1-s}$代入@eq:ldec-invariant。右边为$Q(x, f(x)) = 0$，因此$P(x, f_s(x)) = 0$，且第 4 步后仍成立。在$x = 0$处得到$P(0, c_s) = 0$。因此第 5 步尝试$\gamma = c_s$。

*调用次数。* 设$P$为第 4 步后的多项式，设$\gamma$是$P(0, y)$的根，重数为$m$。写出$P(x, y + \gamma) = \sum_j p_j(x) y^j$。则对$j < m$有$p_j(0) = 0$，且$p_m(0) \ne 0$。下一次调用得到$P(x, xy + \gamma) = \sum_j x^j p_j(x) y^j$。含有$j = m$的项表明最多可约去$x^m$。含有$j > m$的项能被$x^{m+1}$整除。因此，在下一次调用的第 4 步后，位于$x = 0$处的多项式，在$y$中的次数至多为$m$。

对于固定的$s < k$，设$\sigma_s$为所有以$s$为系数的调用中、第 4 步后$P(0, y)$的次数之和。多项式的根的重数之和不超过其次数。因此，以$s + 1$为系数的调用至多有$\sigma_s$次，当$s + 1 < k$成立时至多有$\sigma_{s+1} \le \sigma_s$次。由于$\sigma_0 \le \deg_y Q$，命题得证。
:::

@fig:ldec-roots展示了一个例子。

::: figure fig:ldec-roots {fig=d5-ldec-roots width=0.85}
在$Q = (y - 1 - 2x - 3x^2)(y - 1 - 2x)(y - 4 - x^2)(y - 5 - x^3)(y^2 - x)$中寻找$k = 3$除以$\mathbb{F}_7$。每个节点显示添加的系数。三个叶子给出因式。
:::

::: example ex:ldec-roots (树)
在@fig:ldec-roots中，$Q(0, y) = (y - 1)^2(y - 4)(y - 5)y^2$的根为1、4、5和0。对于$\gamma = 0$，因子$y^2 - x$变为$x^2 y^2 - x$，除以$x$后得到$x y^2 - 1$。因此下一个多项式在$x = 0$处无根，该分支结束。分支5遵循$5 + x^3$，其次数过大，最后的检验将其剔除。列表为$1 + 2x$、$1 + 2x + 3x^2$和$4 + x^2$。
:::

## 代价

::: proposition prop:ldec-cost (Guruswami-Sudan 算法的代价) {lean="none: the count of the operations of the algorithm; the module has no model of its cost"}
设$2 \le k \le n \le q$，设$r \ge 1$，并设$D$为@alg:ldec-parameters和$\ell = \lfloor D/(k - 1) \rfloor$中的数值。插值需要$O(n^3 r^6)$次$\mathbb{F}_q$运算，寻找因式需要$O(k\ell^2(\ell D + q))$次，最后测试需要$O(\ell n k)$次。这里$D < rn$，因此对于$r \le n(k - 1)$，总和至多是关于$n$和$q$的多项式。
:::

::: proof
*插值。* 有$N = nr(r + 1)/2$个方程。只需消去$N + 1$个未知量，因为未知量多于方程的齐次方程组有非零解。这需要$O(N^3) = O(n^3 r^6)$次运算。

*因式。* 在@eq:ldec-invariant中，$Q$的单项式$x^i y^j$给出含$y^v$的项，而$v \le j$，因$s \le k$，这些项在$x$中的次数至多为$i + (k - 1)(j - v) + sv \le D + v$。因此$P$在$y$中的次数至多为$\ell$，在$x$中的次数至多为$D + \ell \le 2D$。作代换$y \to xy + \gamma$会增加$O(\ell^2)$个$x$中多项式的倍数，代价为$O(\ell^2 D)$。为求$P(0, y)$的根，我们尝试全部$q$个元素，代价为$O(q\ell)$。由@thm:ldec-roth-ruckenstein可知，至多有$1 + k\ell$次调用。

*测试。* 至多对$\ell$个多项式在$n$个点上求值，每次求值需$O(k)$次运算。对于$r \le n(k - 1)$，数$D < rn$和$\ell \le D$至多是关于$n$的多项式。
:::

对于$n = q$或$n = q - 1$的码，这是关于$n$的多项式。插值耗时最多。更快的方法利用方程组的结构@rothruckenstein2000。也有分解二元多项式的算法，但我们只需要分解$y - f(x)$。

::: check chk:ldec-roots
1. 用$k = 2$在$\mathbb{F}_5$上对$Q = y^2 - x^2$运行@alg:ldec-roth-ruckenstein。对每个$s$，各有多少次调用？
2. 用$k = 1$对$Q = xy - x$运行它。如果没有第 4 步，会怎样？
3. 对于$\operatorname{RS}_{32}[32, 4]$和$r = 3$，有$D = 32$。最多可能有多少次以$s = 2$为系数的调用？
:::
