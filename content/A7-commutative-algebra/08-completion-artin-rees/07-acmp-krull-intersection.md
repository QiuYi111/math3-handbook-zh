---
title: 克鲁尔交集定理
---

映射$M \to \hat{M}$的核是$\bigcap_n I^nM$，即对任意阶都接近$0$的元素。对于诺特环，可以用Artin-Rees引理求出这个核。

::: theorem thm:acmp-krull-intersection (克鲁尔交集定理)
设$A$是诺特环，$I$是理想，$M$是有限生成的$A$-模，且$N = \bigcap_{n \ge 0} I^nM$。

1. $IN = N$。存在$r \in I$使得$(1 - r)N = 0$，并且
$$ N = \{ x \in M : (1 - a)x = 0 \text{ for some } a \in I \} . $$
2. 若$I$在$A$的 Jacobson 根中，则$N = 0$。特别地，当$A$是局部环且$I \neq A$时，结论成立。
3. 若$A$是整环且$I \neq A$，则$\bigcap_{n \ge 0} I^n = 0$。
:::

::: proof
1. 设$c$如@thm:acmp-artin-rees中关于$N \subseteq M$所述。由于$N \subseteq I^{c+1}M$，
$$ N = N \cap I^{c+1}M = I(N \cap I^cM) = IN . $$
由A4、@prop:noeth-fg-module，模$N$是有限生成的。对$N$的恒等映射应用行列式技巧（@lem:intx-determinant-trick）。由此得到$a_1, \dots, a_m \in I$，其中$(1 + a_1 + \dots + a_m)N = 0$，所以$r = -(a_1 + \dots + a_m)$满足$(1 - r)N = 0$。这证明了最后一个结论中的一个包含关系。对于另一个包含关系，设$x = ax$，其中$a \in I$。则对每个$n$都有$x = a^nx \in I^nM$。
2. 我们有$IN = N$，且$I$属于 Jacobson 根。因此由中山引理（A6，@thm:jrad-nakayama）得$N = 0$。在局部环中，Jacobson 根就是极大理想，它包含每个满足$I \neq A$的理想。
3. 取$M = A$。在第1部分中，由$1 \notin I$知$1 - r \neq 0$。在整环中，$(1 - r)N = 0$于是推出$N = 0$。
:::

::: lean thm:acmp-krull-intersection
:::

第2部分就是通常所说的**克鲁尔交集定理**。第3部分对整环上的模$M$有相同的证明，只要$ax = 0$蕴含$a = 0$或$x = 0$。必须对$I$加一些条件。在$\mathbb{Z}/6$中取$I = (3)$时，交集是$N = (3)$，且$r = 3$满足$(1 - 3) \cdot 3 = -6 = 0$。$\mathbb{Z}/6$关于$(3)$的完备化是$\mathbb{Z}/3$，因此它丢掉了$N$。

::: corollary cor:acmp-embeds (诺特局部环可嵌入其完备化)
设$A$是局部诺特环，极大理想为$\mathfrak{m}$，$\hat{\ }$为它的$\mathfrak{m}$-进完备化。

1. 对有限生成的$A$-模$M$，映射$M \to \hat{M}$是单射。特别地，$A \to \hat{A}$是单射。
2. $M$的每个子模$N$在$\mathfrak{m}$-进拓扑下都是闭的：$N = \bigcap_{n \ge 0} (N + \mathfrak{m}^nM)$。
3. 对$A$的每个理想$J$，都有$J\hat{A} \cap A = J$。
:::

::: proof
第一部分是第二部分的定理，因为核是$\bigcap \mathfrak{m}^nM$。对于第二部分，把定理应用于$M/N$，其子模$\mathfrak{m}^n(M/N)$是$(N + \mathfrak{m}^nM)/N$。对于第三部分，令$a \in J\hat{A} \cap A$。映射$\hat{A} \to A/\mathfrak{m}^n$将$J\hat{A}$送到$(J + \mathfrak{m}^n)/\mathfrak{m}^n$。因此对所有$n$有$a \in J + \mathfrak{m}^n$，并且由第二部分得$a \in J$。
:::

::: lean cor:acmp-embeds
:::

第三部分让我们在$\hat{A}$中判断$A$中的元素是否属于一个理想，其中可以进行幂级数的计算。

## 定理失效的情形

::: example ex:acmp-roots-of-x (一个满足$\mathfrak{m}^2 = \mathfrak{m}$的局部域)
设$B$为$k$上关于$x, x^{1/2}, x^{1/4}, x^{1/8}, \dots$的多项式环。它是多项式环$k[x^{1/2^j}]$的并，所以是整环。设$\mathfrak{n}$为常数项为$0$的元素构成的理想，这是极大理想，且$A = B_{\mathfrak{n}}$。每个生成元$x^{1/2^j}$都是$x^{1/2^{j+1}}$的平方，所以$\mathfrak{n}^2 = \mathfrak{n}$，且$A$的极大理想$\mathfrak{m} = \mathfrak{n}A$满足$\mathfrak{m}^2 = \mathfrak{m}$。所以$\bigcap \mathfrak{m}^n = \mathfrak{m} \neq 0$是满足$\hat{A} = A/\mathfrak{m} = k$的局部整环。由定理$A$知它不是诺特环。链$(x) \subsetneq (x^{1/2}) \subsetneq (x^{1/4}) \subsetneq \cdots$直接说明了这一点。Artin-Rees 引理也失效。对于$N = (x)$，对所有$n$有$N \cap \mathfrak{m}^n = N$。稳定的滤过会给出$\mathfrak{m}N = N$，于是$x = bx$且$b \in \mathfrak{m}$，这在整环中不可能。
:::

@fig:acmp-krull将这个环与$\mathbb{Z}$作比较。

::: figure fig:acmp-krull {fig=a7-acmp-krull width=0.85}
左图：把$\mathbb{Z}$中$(2)$的幂画成逐渐变短的条形，所有条形中都只有$0$。右图：@ex:acmp-roots-of-x的环中$\mathfrak{m}$的幂。所有条形等长，且$x$属于每一个幂。
:::

结论对一些不是诺特环的环成立，对另一些则不成立。在直线上光滑实函数在$0$处的芽环中，极大理想为$(x)$，是主理想。函数$e^{-1/x^2}$在$0$处取值为$0$，它在$0$处的各阶导数都是$0$。所以对每个$n$，它都属于$(x^n)$，交集不为零。它的泰勒级数为$0$，而到完备化的映射把它丢掉。

::: pitfall
定理的第三部分不需要局部环，但第二部分确实需要 Jacobson 根。$\mathbb{Z}$-模$M = \mathbb{Z}/3$，其中$I = (2)$，对所有$n$都有$I^nM = M$，尽管$\mathbb{Z}$是诺特整环且$I \neq \mathbb{Z}$。这里$(1 - r)M = 0$，其中$r = 4$。
:::

::: check chk:acmp-krull-intersection
1. 对$A = \mathbb{Z}/12$和$I = (2)$求出$\bigcap_n I^n$和$r$，如第1部分那样。
2. 设$A = k[x]$，$I = (x)$。对$M = k[x]/(x^3(x - 1))$求$\bigcap_n I^nM$。
3. 设$A$是诺特局部环，$J_1, J_2$是满足$J_1\hat{A} = J_2\hat{A}$的理想。证明$J_1 = J_2$。
:::
