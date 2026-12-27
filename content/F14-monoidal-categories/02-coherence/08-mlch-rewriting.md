---
title: 另外两个证明
---

能否从@sec:mlch-opening的图逐个面地证明相干定理？证明助手又如何判断两个形式态射相等？

## 加括号方式的图

固定$n$个不同的字母。我们考虑这样的词：每个字母恰好出现一次，顺序给定，且不含$I$。一个“步骤”是把词中的某一部分$(x \otimes y) \otimes z$替换为$x \otimes (y \otimes z)$，其中$x$、$y$和$z$是词。本章的代码包`coherence`中，词有字段`Left`和`Right`：前者对字母取`nil`，后者`Prod`用来构造乘积。函数`Steps`找出一个词的所有步骤。它先看最外层的括号，再看左因子，最后看右因子：

```go file=examples/F14/coherence/coherence.go region=steps
if w.Left == nil {
    return nil
}
var out []*Word
if v := w.Left; v.Left != nil {
    out = append(out, Prod(v.Left, Prod(v.Right, w.Right)))
}
for _, v := range Steps(w.Left) {
    out = append(out, Prod(v, w.Right))
}
for _, v := range Steps(w.Right) {
    out = append(out, Prod(w.Left, v))
}
return out
```

从所有括号都在左边的词出发，这些步骤得到@fig:mlch-associahedron的14个点和21条边。同一个词的两个不同步骤构成一个面的始端；程序数出3个正方形和6个五边形。由这些面构成的多面体是$3$维的**结合多面体**。这些数符合欧拉公式：$14 - 21 + 9 = 2$。Stasheff 在研究拓扑学中的环路时发现了这些多面体，每个因子个数对应一个@stasheff1963。四个因子时得到一个五边形。

一条路径有多长？在@sec:mlch-opening中我们看到一条有三步，一条有六步。

::: proposition prop:mlch-routes (最短路径与最长路径)
设$n \ge 2$。从所有括号都在左边的词到所有括号都在右边的词，每条路径至少有$n - 2$步，至多有$\frac{(n - 1)(n - 2)}{2}$步。这两个数都能达到。
:::

::: proof
设词$L_n = L_{n - 1} \otimes x_n$（$L_1 = x_1$）是第一个词，词$R_n = x_1 \otimes R'$是最后一个词，其中$R'$是$x_2, \dots, x_n$全部向右加括号后的乘积。

*下界。* 一个字母在词中的深度，是包含它的乘积的个数。一步$(x \otimes y) \otimes z \to x \otimes (y \otimes z)$使$z$中各字母的深度增加$1$，使$x$中各字母的深度减少$1$，其他字母的深度不变。最后一个字母$x_n$在$L_n$中的深度为$1$，在$R_n$中的深度为$n - 1$。所以至少需要$n - 2$步。

*一条最短路径。* 从$L_{n - 1} \otimes x_n$开始，总是执行最外层括号的步骤：
$$ (L_{k - 1} \otimes x_k) \otimes u \to L_{k - 1} \otimes (x_k \otimes u) \quad \text{for } k = n - 1, n - 2, \dots, 2 . $$
这些步骤共$n - 2$步，最后的词是$x_1 \otimes (x_2 \otimes \cdots)$，所有括号都在右边。

上界。对于一个词 $w$，令 $m(w)$ 为所有乘积 $u \otimes v$ 在 $w$ 中的总和，其中每个乘积的左因子的字母个数为 $u$。一步操作会改变两个乘积。操作前，这两个乘积的左因子分别是 $x \otimes y$ 和 $x$；操作后，它们变为 $x$ 和 $y$。因此，这一步使 $m$ 减少 $x$ 的字母个数，而该字母个数至少为 $1$。在 $L_n$ 中，左因子共有 $1, 2, \dots, n - 1$ 个字母。在 $R_n$ 中，每个 $n - 1$ 个左因子都只有一个字母。因此，一条路径的长度最多为
$$ m(L_n) - m(R_n) = \frac{n(n - 1)}{2} - (n - 1) = \frac{(n - 1)(n - 2)}{2} $$
步骤。

*一条最长路径。* 对$n$作归纳。当$n = 2$时，没有步骤可做。当$n \ge 3$时，先在$L_{n - 1} \otimes x_n$的左因子内从$L_{n - 1}$走到$R_{n - 1}$，需$\frac{(n - 2)(n - 3)}{2}$步，再把$x_n$推到右端：
$$ (x_1 \otimes (x_2 \otimes \cdots)) \otimes x_n \to x_1 \otimes ((x_2 \otimes \cdots) \otimes x_n) \to \cdots $$
对每个字母$x_1, \dots, x_{n - 2}$各走一步，得到$R_n$。总共$\frac{(n - 2)(n - 3)}{2} + (n - 2) = \frac{(n - 1)(n - 2)}{2}$。
:::

五个因子时，两个数是$3$和$6$，即@sec:mlch-opening中的两条路径。图@fig:mlch-routes以$m$为高度画出它们。

::: figure fig:mlch-routes {fig=f14-mlch-routes width=0.95}
五个因子的最短路径与最长路径。词的高度是其度量$m$，从$10$降到$4$。短路径分别下降$3$、$2$和$1$，即它移动的块$x$的大小。长路径每一步的块$x$都只有一个字母，所以每次下降$1$，共有六步。
:::

## 用重写证明

我们从图出发，证明不含单位的词的相干定理。每一步都使$m$减小，因此没有无限路径。如果$w$处没有可执行的步骤，那么$w$中所有左因子都是字母，$w$就是正规形。因此，任何一直走下去直到无法继续的路径都终止于正规形$r(\bar w)$。我们断言，从$w$到$r(\bar w)$的所有路径给出同一个形式态射$n_w$。对$m(w)$作归纳。设两条路径的第一步是$s \colon w \to w_1$和$t \colon w \to w_2$。若$s = t$，则由关于$w_1$的断言证完。若$s \neq t$，则按$s$和$t$作用在哪些乘积上，分两种情况：

- 一个步骤作用在另一个的左因子上。此时$w$中有一部分是$((x \otimes y) \otimes z) \otimes u$，而$s$和$t$分别是五边形两条边的第一步。
- 其余情况中，两个步骤改变不同的部分，或其中一个发生在另一个的块$x$、$y$、$z$内部。此时两者可按任一顺序执行。正方形可交换，因为$\otimes$是函子，或因为$\alpha$是自然的。

两种情形下都得到一个词$w_3$，以及两条路径$w_1 \to w_3$和$w_2 \to w_3$，它们构成一个可交换的面。再从$w_3$走到正规形。由关于$w_1$和关于$w_2$的断言，两条路径都可以经过$w_3$。由于这个面可交换，两条路径相等。

剩下的是从路径过渡到所有形式态射。对每一步$s \colon v \to w$，由上述断言有$n_w \circ s = n_v$。这是@eq:mlch-claim中的等式，并且对逆映射和复合仍然成立。因此，每个由结合子构造的形式态射$v \to w$都是$n_w^{-1} \circ n_v$。

五边形是函子规则和自然映射规则之外唯一需要的面。有单位时情况更多，还需要@thm:mnct-kelly中的三角形以及另外两个三角形。Mac Lane 的证明就是这种形式[@maclane1963natural]。

## 用正规化证明

第二个证明通过计算完成。把所有括号放在*左边*，并在开头保留一个单位：对字母序列$p$，令
$$ \hat{p} = ((I \otimes s_1) \otimes s_2) \otimes \cdots \otimes s_n , \qquad \widehat{()} = I . $$
那么对每个字母$s$有$\widehat{p \, s} = \hat p \otimes s$。现在词$v$从右边作用在这样的对象上。对每个$p$和$v$，按$v$递归定义形式态射$c_{p, v} \colon \hat p \otimes v \to \widehat{p \, \bar v}$：
$$ c_{p, s} = 1 , \qquad c_{p, I} = \rho_{\hat p} , \qquad c_{p, v \otimes w} = c_{p \bar v, w} \circ (c_{p, v} \otimes 1_w) \circ \alpha^{-1}_{\hat p, v, w} . $$ {#eq:mlch-normalize}
我们断言，对每个形式态射$f \colon v \to w$以及所有$p$
$$ c_{p, w} \circ (1_{\hat p} \otimes f) = c_{p, v} . $$ {#eq:mlch-normalize-claim}

- 对于$f = \alpha_{u, v, w}$，写出两边的@eq:mlch-normalize。由$\alpha$的自然性可知，二者之差为$\hat p$、$u$、$v$和$w$的五边形的两边。
- 对于$f = \lambda_v$，我们得出$c_{p, I \otimes v} = c_{p, v} \circ (\rho_{\hat p} \otimes 1_v) \circ \alpha^{-1}$。由三角形关系可知，这是$c_{p, v} \circ (1 \otimes \lambda_v)$。
- 对于$f = \rho_v$，我们得出$c_{p, v \otimes I} = \rho \circ (c_{p, v} \otimes 1_I) \circ \alpha^{-1} = c_{p, v} \circ \rho_{\hat p \otimes v} \circ \alpha^{-1}$。由@thm:mnct-kelly的第二个等式可知，这是$c_{p, v} \circ (1 \otimes \rho_v)$。
- 该命题在取逆和复合下仍然成立。对于$f \otimes f'$，我们对$f$在$p$时使用该命题，并对$f'$在$p \, \bar v = p \, \bar w$时使用该命题。

对于$p = ()$，该命题说明$1_I \otimes f = c_{(), w}^{-1} \circ c_{(), v}$仅依赖于$v$和$w$。由$\lambda$的自然性，我们得到$f = \lambda_w \circ (1_I \otimes f) \circ \lambda_v^{-1}$。因此至多存在一个$f \colon v \to w$。这又是所有词的相干定理。

族$c_{p, v}$说明，词$v$与操作“在末尾加上$v$的字母”是相同的。这再次体现了凯莱的想法。Mathlib 中的证明就是这样。

## 证明助手做了什么

在 Lean 中，结合子被显式写出，一个等式可以包含多个结合子。战术`monoidal_coherence`通过归一化证明两个形式态射之间的等式。对于等式$f = g$，战术`monoidal`在其中$f$和$g$还包含其他态射$h_1, \dots, h_k$时也适用。它把两边化为如下形式：
$$ a_0 , \; h_1 , \; a_1 , \; h_2 , \; \dots , \; h_k , \; a_k , $$
其中每个$a_i$都是形式的，每个$h_i$两边都乘上恒等态射。然后它比较两个列表。由相干性，形式部分相等；而两边的态射$h_i$必须相同。较早的战术`coherence`做几乎相同的事。没有哪种战术能证明需要用到$h_i$的性质的等式，例如$h_1 \circ h_2 = 1$。这一步必须由你自己完成。

::: check chk:mlch-rewriting
1. 从$(ab)((cd)e)$到$a(b(c(de)))$的一条路径有多少步？先用度量$m$。
2. 从$(((ab)c)d)e$出发有一步可以从三种方式开始。对每一对这样的步，判断它们构成的面是五边形还是正方形。
3. 如果$X \otimes X = X$成立，战术`monoidal`能否证明$\alpha_{X, X, X} = 1$？
:::
