---
title: 弱零点定理
---

设 $P = k[x_1, \dots, x_n]$。对于点 $a = (a_1, \dots, a_n) \in k^n$，定义
$$ \mathfrak{m}_a = (x_1 - a_1, \dots, x_n - a_n) . $$ {#eq:nlst-point-ideal}
这是所有在$a$处为零的多项式的理想。确实，把$f$重写成关于差$x_i - a_i$的多项式。它的常数项是$f(a)$，其余各项都属于$\mathfrak{m}_a$。所以$\mathfrak{m}_a$是求值映射$P \to k$在$a$处的核，它是极大理想，剩余域为$k$。这在任意域上都成立。也可以从理想重新找到这个点，因为$V(\mathfrak{m}_a) = \{a\}$。

**希尔伯特零点定理**的弱形式是说：在代数闭域上，没有别的极大理想。

::: theorem thm:nlst-weak (弱零点定理)
设$k$是一个代数闭域，且$P = k[x_1, \dots, x_n]$。

1. 映射$a \mapsto \mathfrak{m}_a$是$k^n$到$P$的极大理想集合的双射。
2. $P$的每个真理想$J$都有零点，即$V(J) \neq \emptyset$。
3. 多项式$f_1, \dots, f_m \in P$在$k^n$中没有公共零点，当且仅当存在$g_1, \dots, g_m \in P$满足$1 = g_1 f_1 + \dots + g_m f_m$。
:::

::: proof
1. 设$\mathfrak{m}$是$P$的极大理想。由@prop:nlst-residue-fields的第1部分，映射$k \to P/\mathfrak{m}$是同构。所以对每个$i$，存在$a_i \in k$使$x_i - a_i \in \mathfrak{m}$。因此$\mathfrak{m}_a \subseteq \mathfrak{m}$。又因$\mathfrak{m}_a$是极大理想，两者相等。点$a$是唯一的，因为$V(\mathfrak{m}_a) = \{a\}$。
2. 真理想$J$含于某个极大理想中，这个极大理想是某个$a$对应的$\mathfrak{m}_a$。每个$f \in J$都在$\mathfrak{m}_a$中，所以$f(a) = 0$，从而$a \in V(J)$。
3. 如@sec:nlst-opening所示，证书能排除公共零点。若没有公共零点，则理想$J = (f_1, \dots, f_m)$满足$V(J) = \emptyset$。由第2部分，它不是真理想，所以$1 \in J$。
:::

::: lean thm:nlst-weak
:::

@fig:nlst-maximal展示了平面情形中的双射。

::: figure fig:nlst-maximal {fig=a7-nlst-maximal width=0.85}
代数闭域$k$上$k[x, y]$的点和极大理想。左侧平面上的每个点$(a, b)$，对应右侧在它上面为零的多项式的理想$(x - a, y - b)$。没有别的极大理想。
:::

这个定理回答了A4中@sec:noeth-varieties的问题：哪些理想有零点。

## 其他域

若域$k$不是代数闭域，零点会出现在它的代数闭包$\overline{k}$中（A5，@thm:aclo-existence）。

::: corollary cor:nlst-any-field (代数闭包中的零点)
设$k$为任意域，$\overline{k}$为$k$的代数闭包，$P = k[x_1, \dots, x_n]$。

1. $P$的每个极大理想，都是对某个点$a \in \overline{k}^n$，由所有满足$f(a) = 0$的$f \in P$组成的集合。反之，对每个$a \in \overline{k}^n$，这个集合都是极大理想。
2. $P$的每个真理想在$\overline{k}^n$中都有零点。
3. 若$f_1, \dots, f_m \in P$在$\overline{k}^n$中没有公共零点，则存在$1 = g_1 f_1 + \dots + g_m f_m$，使$g_i \in P$。
:::

::: proof
1. 设$\mathfrak{m}$是极大理想。由@prop:nlst-residue-fields知，$P/\mathfrak{m}$是$k$的有限扩张。由A5中的@thm:aclo-uniqueness，存在$k$上的同态$\tau : P/\mathfrak{m} \to \overline{k}$。设$a_i$是$\tau$作用于$x_i$的类所得的像。那么$f(a_1, \dots, a_n)$是$f$的类的像。由于$\tau$是单射，所以$0$成立当且仅当$f \in \mathfrak{m}$成立。反过来，求值映射$f \mapsto f(a)$的像是$k[a_1, \dots, a_n]$。它是在$k$上整的整环，所以由@prop:intx-field知它是域，其核是极大理想。
2. 真理想含于某个极大理想中，所以第1部分给出了一个零点。
3. 由第2部分可知，$P$中的理想$(f_1, \dots, f_m)$不是真理想。
:::

::: lean cor:nlst-any-field
:::

若有理多项式无公共复零点，则第3部分可给出一个有理系数的证书。

::: example ex:nlst-real-plane ($\mathbb{R}[x, y]$的极大理想)
由推论知，$\mathbb{R}[x, y]$的极大理想$\mathfrak{m}$是在某点$a \in \mathbb{C}^2$处为零的实多项式组成的集合。在$a$处为零的实多项式，在共轭点$\bar{a}$处也为零。所以$a$和$\bar{a}$给出同一个理想。

反过来，设$a$和$b$给出同一个理想$\mathfrak{m}$。那么$x \mapsto a_1$、$y \mapsto a_2$和$x \mapsto b_1$、$y \mapsto b_2$在$\mathbb{R}$上定义了两个同态$\mathbb{R}[x, y]/\mathfrak{m} \to \mathbb{C}$。若剩余域是$\mathbb{R}$，则二者相同。否则它同构于$\mathbb{C}$，而它在$\mathbb{R}$上的自同构只有恒等映射和共轭。所以$b = a$或$b = \bar{a}$。

因此，$\mathbb{R}[x, y]$的极大理想对应实点和共轭复点对$\{a, \bar{a}\}$。曲线$x^2 + y^2 + 1 = 0$上没有实点。点对$\{(i, 0), (-i, 0)\}$在曲线上，对应的极大理想是$(x^2 + 1, y)$，它包含$x^2 + y^2 + 1$。
:::

## 寻找证书

若各$g_i$的次数至多为$N$，则@eq:nlst-certificate是关于它们系数的线性方程组。所以可以依次尝试$N = 0, 1, 2, \dots$。

::: algorithm alg:nlst-certificate (次数有界的证书)
输入：多项式$f, g, h \in \mathbb{Q}[x_1, \dots, x_n]$，满足$n \leq 4$，以及一个界$N$。输出：总次数至多为$N$的多项式$u, v$，满足$h = uf + vg$；或者回答不存在这样的多项式。当$h = 1$时，这是$f$和$g$没有公共零点的证书。

```go file=examples/A7/nullstellensatz/nullstellensatz.go region=certificate
mons := Monomials(vars(f, g, h), N) // the monomials of total degree at most N
var cols []Poly                     // the products (monomial)*f, then (monomial)*g
for _, p := range []Poly{f, g} {
    for _, m := range mons {
        cols = append(cols, p.Shift(m))
    }
}
c, ok := solve(cols, h) // one linear equation for each monomial that occurs
if !ok {
    return nil, nil, false // no u and v of degree at most N
}
u, v = make(Poly), make(Poly)
for i, m := range mons {
    u.add(m, c[i])
    v.add(m, c[len(mons)+i])
}
return u, v, true
```
:::

`examples/A7/nullstellensatz`中的测试在$N = 1$时找到$u = -1$和$v = y$，使$xy - 1$和$x$满足要求；在$N = 0$时什么都找不到。由推论的第3部分，对每一对在$\overline{\mathbb{Q}}^n$中没有公共零点的多项式，搜索都会结束。对其他多项式对，除非已知$N$的界（@sec:nlst-effective），否则搜索会一直进行下去。

::: check chk:nlst-weak
1. $\mathbb{C}^2$中的哪个点属于$\mathbb{C}[x, y]$的极大理想$(x + y - 3, x - y - 1)$？
2. $\mathbb{C}^2$中哪些点给出$\mathbb{Q}[x, y]$的极大理想$(x^2 - 2, y^2 - 3)$？
3. 求$\mathbb{R}[x, y]$中对应点对$(1 + i, i)$、$(1 - i, -i)$的极大理想的生成元。
:::
