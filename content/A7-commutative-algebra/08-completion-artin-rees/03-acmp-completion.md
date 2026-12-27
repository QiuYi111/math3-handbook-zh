---
title: 完备化
---

商$M/I^nM$记录了$M$中的一个元素，其误差在$I^nM$内。这些商构成一个塔$\cdots \to M/I^3M \to M/I^2M \to M/IM$，带有自然的满射（@fig:acmp-inverse-limit）。它在A5@def:igal-inverse-limit的意义下构成一个反系，属于模或环的范畴。

::: definition def:acmp-completion ($I$-进完备化)
**$I$-进完成**是一个$A$-模$M$的逆极限
$$ \hat{M} = \varprojlim M/I^nM = \Big\{ (x_n)_{n \ge 1} : x_n \in M/I^nM , \; x_{n+1} \mapsto x_n \text{ for all } n \Big\} . $$
当$M = A$时，它是一个环$\hat{A}$，运算逐项进行，且$\hat{M}$是$\hat{A}$-模，其中$(a_n)(x_n) = (a_nx_n)$。
:::

::: lean def:acmp-completion
:::

::: figure fig:acmp-inverse-limit {fig=a7-acmp-inverse-limit width=0.7}
环塔 $A/I^n$ 与其之间的自然满射，以及顶部的完备化 $\hat{A}$。$\hat{A}$ 中的每一个元素映射到每一层的一个元素，且这些元素是相容的。
:::

自然映射$M \to \hat{M}$将$x$映射为它的类构成的序列。其核是
$$ \ker(M \to \hat{M}) = \bigcap_{n \ge 1} I^nM , $$ {#eq:acmp-kernel}
所以，它恰好在$I$-进拓扑下$M$是豪斯多夫空间时是单射。投影$\hat{M} \to M/I^nM$是满射，因为$M$已经满射到$M/I^nM$上。$\hat{M}$中的一个元素由$M$中元素构成的序列$m_1, m_2, \dots$给出，其中$m_{n+1} - m_n \in I^nM$；当且仅当对所有$n$都有$m_n - m'_n \in I^nM$时，两个这样的序列表示同一个元素。特别地，满足$y_n \in I^nM$的无穷和$\sum_{n \ge 0} y_n$定义了$\hat{M}$中的一个元素。

两种极端情形很有用。如果对某个$n$有$I^n = 0$，那么塔从那里起是常值的，且$\hat{M} = M$。如果$I = A$，那么每个商都是$0$，且$\hat{M} = 0$。

::: lemma lem:acmp-compare (按另一滤过作完备化)
设$(M_n)$是$M$的一个滤过，且存在$c \ge 0$，使得对所有$n$都有$I^nM \subseteq M_n$和$M_{n+c} \subseteq I^nM$。则自然映射$\hat{M} \to \varprojlim M/M_n$是同构。
:::

::: proof
包含关系$I^nM \subseteq M_n$给出映射$(x_n) \mapsto (x_n \bmod M_n)$。另一个方向，$M_{n+c} \subseteq I^nM$给出映射$M/M_{n+c} \to M/I^nM$。它们把$(y_n)$映到第$y_{n+c} \bmod I^nM$项为其像的序列。两个复合映射都把序列映到自身，因为它的各项相容。
:::

::: lean lem:acmp-compare
:::

由@prop:acmp-same-topology的证明可知，每个稳定的$I$-滤过都满足该条件。

## 幂级数与 $p$-进整数

::: proposition prop:acmp-power-series (幂级数作为完备化)
对每个环$A$，$A[x_1, \dots, x_n]$关于$(x_1, \dots, x_n)$的完备化就是形式幂级数环$A[[x_1, \dots, x_n]]$。
:::

::: proof
设$\mathfrak{a} = (x_1, \dots, x_n)$。理想$\mathfrak{a}^m$由所有每一项次数都至少为$m$的多项式构成。所以模$\mathfrak{a}^m$的每个类都有一个次数小于$m$的代表元。相容序列是次数小于$m$的多项式$s_m$构成的序列，其中$s_m$是$s_{m+1}$去掉次数至少为$m$的项所得。这等同于一个形式和，即幂级数$f$，其截断为$s_m$（@fig:acmp-power-series）。和或积中次数小于$m$的项只依赖于因子的这类项，所以运算一致。
:::

::: lean prop:acmp-power-series
:::

::: figure fig:acmp-power-series {fig=a7-acmp-power-series width=0.75}
$k[[x]]$中的幂级数$1/(1 - x) = 1 + x + x^2 + \cdots$。它的截断是塔$k[x]/(x^n)$每层上的一个点。每个箭头去掉最高次项。
:::

我们在固定次数内用幂级数计算。$f = f_0 + f_1x + \cdots$的逆恰好当$f_0$是单位时存在。它的系数由$f g = 1$逐个给出。

::: algorithm alg:acmp-power-series (截断幂级数的逆)
一个素数$p$，一个整数$m \ge 1$，以及$f$模$x^m$在域$\mathbb{F}_p$上，满足$f_0 \neq 0$。输出：$g$模$x^m$，满足$fg = 1$。

1. 令$g_0 = f_0^{-1}$。
2. 对$n = 1, \dots, m - 1$，令$g_n = -g_0(f_1g_{n-1} + f_2g_{n-2} + \dots + f_ng_0)$。
:::

```go file=examples/A7/completion/completion.go region=power-series
g[0] = inv
for n := 1; n < len(f); n++ {
    var s int64 // the coefficient of x^n in f*g without the term f_0*g_n
    for i := 1; i <= n; i++ {
        s = (s + f[i]*g[n-i]) % p
    }
    g[n] = (p - s) % p * inv % p // so that the coefficient of x^n in f*g is 0
}
```

对$\mathbb{Z}$和$I = (p)$，由A5中的定义，完备化是$p$-进整数环$\mathbb{Z}_p$。每个$x_n \in \mathbb{Z}/p^n$都有一个代表元$c_0 + c_1p + \dots + c_{n-1}p^{n-1}$，其数字$0 \le c_j < p$，且$x_{n+1}$保留$x_n$的数字。所以$p$-进整数是一列数字，记作$c_0 + c_1p + c_2p^2 + \cdots$。与$p$互素的整数$b$在每个模$p^n$下都是单位，所以$\mathbb{Z}_p$包含局部化$\mathbb{Z}_{(p)}$，即分式$a/b$，其中$p \nmid b$。

::: algorithm alg:acmp-digits (一个分数的$p$进制数字)
输入：素数$p$，整数$a$和$b$满足$p \nmid b$，以及$n \ge 0$。输出：$a/b$在$\mathbb{Z}_p$中的前$n$位数字。重复$n$次：

1. 输出数字$c$，其中$0 \le c < p$且$bc \equiv a \pmod p$。
2. 将$a$替换为$(a - bc)/p$。
:::

这一步是正确的，因为$a/b = c + p\,a'/b$，且$a' = (a - bc)/p$。对$\mathbb{Z}_5$中的$1/3$，$a$的取值为$1, -1, -2, -1, -2, \dots$，数字为$2, 3, 1, 3, 1, \dots$。分数的数字从某一项起是周期的：由于$|a'| \le \max(|a|, |b|)$，数$a$只取有限多个值。反之，从某一项起周期出现的数字给出一个分数。如果一段$l$位数字、值为$u$，它重复出现，其和为$u(1 + p^l + p^{2l} + \cdots) = u/(1 - p^l)$，而它之前的数字只贡献一个整数和一个因子$p^j$。$-1$在$\mathbb{Z}_5$中没有平方根，所以它的数字$2, 1, 2, 1, 3, 4, \dots$永远不会变成周期的。

## 完备化是完备的

::: definition def:acmp-complete-local (完备局部环)
若$M \to \hat{M}$是同构，则称$A$-模$M$是$I$-进完备的。**完备局部环**是极大理想为$\mathfrak{m}$、且$\mathfrak{m}$-进完备的局部环$A$。
:::

::: lean def:acmp-complete-local
:::

所以完备模是豪斯多夫的，每个和$\sum y_n$（其中$y_n \in I^nM$）在$M$中都有唯一值。$\hat{M}$本身完备吗？它的拓扑由子模$I^n\hat{M}$给出。我们必须把它们与映射$\hat{M} \to M/I^nM$的核比较，这里要求理想是有限生成的。

::: proposition prop:acmp-complete (完备化是完备的)
设$I$是$A$的有限生成理想，$M$是任意$A$-模。对每个$n \ge 1$，映射$\hat{M} \to M/I^nM$的核是$I^n\hat{M}$，所以
$$ \hat{M}/I^n\hat{M} \cong M/I^nM . $$ {#eq:acmp-same-quotients}
模$\hat{M}$是$I$-进完备的。环$\hat{A}$是$I\hat{A}$-进完备的。
:::

::: proof
$I^n\hat{M}$在$M/I^nM$中的像是$0$。反之，设$\xi$属于核，它由$m_1, m_2, \dots$给出，其中$m_{j+1} - m_j \in I^jM$。可取$m_n = 0$。令$I^n = (b_1, \dots, b_s)$。对$j \ge n$，有$I^jM = I^nI^{j-n}M$，所以
$$ m_{j+1} - m_j = \sum_{i=1}^{s} b_i\, y_{ij} \qquad \text{with } y_{ij} \in I^{j-n}M . $$
和$\eta_i = \sum_{j \ge n} y_{ij}$定义了$\hat{M}$中的一个元素。则$\sum_i b_i\eta_i$和$\xi$在每个$M/I^mM$中一致，因为当$l$充分大时，两者都是$\sum_{n \le j < l} (m_{j+1} - m_j) = m_l$的类。所以$\xi = \sum_i b_i\eta_i \in I^n\hat{M}$。

由@eq:acmp-same-quotients可知，$M$与$\hat{M}$的塔相同，且$\hat{M}$同构地映射到其自身塔的极限。对于$\hat{A}$，注意$I^n\hat{A} = (I\hat{A})^n$。
:::

::: lean prop:acmp-complete
:::

在诺特环中每个理想都是有限生成的，所以在那里命题总是适用。若理想不是有限生成的，$\hat{M}$可能不完备。这里不作证明。

::: proposition prop:acmp-local (在极大理想处的完备化)
设$\mathfrak{m}$是环$A$的一个极大理想，$\hat{A}$是$\mathfrak{m}$-进完备化。

1. 环$\hat{A}$是局部环。它的极大理想是$\hat{A} \to A/\mathfrak{m}$的核，剩余域是$A/\mathfrak{m}$。
2. 若$\mathfrak{m}$是有限生成的，则极大理想为$\mathfrak{m}\hat{A}$，且$\hat{A}$是完备局部环。
:::

::: proof
设$\mathfrak{n}$为满射$\hat{A} \to A/\mathfrak{m}$的核。它是一个真理想，且满足$\hat{A}/\mathfrak{n} \cong A/\mathfrak{m}$。设$a = (a_n)$是位于$\mathfrak{n}$外的一个元素。环$A/\mathfrak{m}^n$的唯一素理想是$\mathfrak{m}/\mathfrak{m}^n$，而$a_n$不在其中。因此$a_n$是单位，其逆元为$b_n$。逆元唯一，所以$b_n$是相容的，且$(b_n)$是$a$的逆元。因此，所有位于$\mathfrak{n}$外的元素都是单位，环$\hat{A}$是局部环，其极大理想为$\mathfrak{n}$（A6，@prop:flen-local-ideal）。第二部分是@prop:acmp-complete，其中$n = 1$对应理想$\mathfrak{n} = \mathfrak{m}\hat{A}$。
:::

::: lean prop:acmp-local
:::

所以$\mathbb{Z}_p$是极大理想为$(p)$、剩余域为$\mathbb{F}_p$的完备局部环，而$k[[x_1, \dots, x_n]]$是剩余域为$k$的完备局部环。对任意极大理想$\mathfrak{m}$，局部化$A \to A_{\mathfrak{m}}$给出同构$A/\mathfrak{m}^n \cong A_{\mathfrak{m}}/\mathfrak{m}^nA_{\mathfrak{m}}$，因为$A/\mathfrak{m}^n$本身已经是局部环。所以$A$和$A_{\mathfrak{m}}$有相同的完备化。

::: check chk:acmp-completion
1. 写出$1/3$在$\mathbb{Z}_5$中的序列的前三项，并加以验证。
2. 求$1 + 2x + x^2$在$\mathbb{F}_3[[x]]$中模$x^4$的逆。
3. 求$k[x]$在$I = (x^2)$及在$I = (1)$处的完备化。
:::
