---
title: 第一唯一性定理
---

分解中可能带有冗余。理想$(x^2, xy)$也是$(x) \cap (x^2, y) \cap (x, y)^2$，而第三部分没有增加任何东西。我们先去掉冗余，再证明剩下的部分的根由该理想唯一确定。

## 最简分解

::: definition def:pdec-minimal-decomposition (最小素分解)
设$I$是环$A$的一个理想。$I$的一个素分解是表达式$I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$，其中每个$\mathfrak{q}_i$都是准素理想。如果满足下列条件，就称它为**极小素分解**：

1. 各理想$\operatorname{rad}(\mathfrak{q}_1), \dots, \operatorname{rad}(\mathfrak{q}_r)$的根互不相同，且
2. 每个$\mathfrak{q}_i$都不包含其余理想的交$\bigcap_{j \neq i} \mathfrak{q}_j$，这对$r = 1$的情况即为$A$。
:::

::: lean def:pdec-minimal-decomposition
:::

每个准素分解都可以化为极小分解。由@lem:pdec-intersection知，根相同的准素理想的交仍是一个具有相同根的准素理想，因此我们用它们的交代替这些理想。然后，只要某个理想包含其余理想的交，就把它去掉。每一步中，交都保持为$I$，且各根互不相同。结合A4中的@thm:noeth-lasker-noether，由此得到：

::: proposition prop:pdec-minimal-exists (存在最小分解)
在诺特环中，每个真理想$I \neq A$都有一个极小准素分解。
:::

::: lean prop:pdec-minimal-exists
:::

所以$(x^2, xy) = (x) \cap (x^2, y)$是最小的：根式$(x)$和$(x, y)$不同，$x \notin (x^2, y)$，且$y \notin (x)$。在$\mathbb{Z}$中，A4的分解$(360) = (8) \cap (9) \cap (5)$，@sec:noeth-primary是最小的。一般地，由A4，@prop:noeth-primary-z可知，$\mathbb{Z}$的非零素理想是$(p^e)$，其中$p$为素数且$e \ge 1$。具有不同$p$的此类理想的有限交集由$p^e$的乘积生成。因此，$(n)$在$n \ge 2$下的最小分解实际上是$n = p_1^{e_1} \cdots p_r^{e_r}$的因式分解。@exr:pdec-integers确实$n = 12$。

## 根号是固定的

$(I : x)$对@eq:pdec-colon取商，可以检测出根。在分解中，用$x$作除式所得的商，其根是满足$x \notin \mathfrak{q}_i$的$\mathfrak{p}_i$的交。

::: theorem thm:pdec-first-uniqueness (第一唯一性定理)
设$I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$是极小准素分解，且$\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$。那么，$\mathfrak{p}_1, \dots, \mathfrak{p}_r$恰是满足$x \in A$的理想$\operatorname{rad}(I : x)$中的所有素理想。因此，集合$\{\mathfrak{p}_1, \dots, \mathfrak{p}_r\}$和个数$r$只依赖于$I$。
:::

::: proof
元素$a$满足$ax \in I$，当且仅当它对每个$i$都满足$ax \in \mathfrak{q}_i$。所以$(I : x) = \bigcap_i (\mathfrak{q}_i : x)$。有限个理想的交的根等于各理想的根的交，而@lem:pdec-colon-primary给出了每个$(\mathfrak{q}_i : x)$的根。因此
$$ \operatorname{rad}(I : x) = \bigcap_{i \,:\, x \notin \mathfrak{q}_i} \mathfrak{p}_i . $$ {#eq:pdec-radical-colon}
这里空交集表示$A$。

假设$\operatorname{rad}(I : x) = \mathfrak{p}$是素理想。则$\mathfrak{p} \neq A$，因此@eq:pdec-radical-colon中的交是在集合$T \neq \emptyset$上取的。如果$\mathfrak{p}$中没有任何满足条件$i \in T$的$\mathfrak{p}_i$，那么对每个$i \in T$，我们都可选取$a_i \in \mathfrak{p}_i \setminus \mathfrak{p}$。它们的乘积属于每个满足$i \in T$的$\mathfrak{p}_i$，因而属于$\mathfrak{p}$，这与$\mathfrak{p}$是素理想矛盾。所以对某个$i \in T$，有$\mathfrak{p} \supseteq \mathfrak{p}_i$。又有$\mathfrak{p} \subseteq \mathfrak{p}_i$，所以$\mathfrak{p} = \mathfrak{p}_i$。

反之，固定$i$。由@def:pdec-minimal-decomposition的第2部分，存在$x_i \in \bigcap_{j \neq i} \mathfrak{q}_j$满足$x_i \notin \mathfrak{q}_i$。在@eq:pdec-radical-colon中只有指标$i$保留下来，因此$\operatorname{rad}(I : x_i) = \mathfrak{p}_i$。
:::

::: lean thm:pdec-first-uniqueness
:::

@exr:pdec-first-uniqueness给出了这些步骤。该证明不使用链条件。极小性很重要：在上述冗余的分解中，根$(x, y)$出现了两次。

这兑现了A4中的承诺，见@sec:noeth-primary。各个部分本身不必固定，如@eq:pdec-opening-a所示。素理想$\mathfrak{p}_i$称为属于$I$的素理想。在诺特环上，@sec:pdec-associated表明它们就是模$A/I$的相伴素理想。

::: example ex:pdec-colon-xy ($(x^2, xy)$的商)
设$I = (x^2, xy)$是$k[x, y]$中的理想。对单项式$m = x^a y^b$，其商为
$$ (I : m) = \begin{cases} I & \text{if } a = b = 0, \\ (x) & \text{if } a = 0, \ b \ge 1, \\ (x, y) & \text{if } a = 1, \ b = 0, \\ A & \text{if } a \ge 2 \text{ or } a, b \ge 1 . \end{cases} $$
它们的根分别是$(x)$、$(x)$、$(x, y)$和$A$。其中素理想是$(x)$和$(x, y)$，它们是@eq:pdec-opening的根。@fig:pdec-colon展示了次数不超过$3$的单项式对应的商。
:::

::: figure fig:pdec-colon {fig=a7-pdec-colon width=0.7}
单项式$x^a y^b$位于点$(a, b)$，按商$(I : x^a y^b)$的根着色，其中$I = (x^2, xy)$。根$(x)$出现在纵轴上，而$(x, y)$位于点$x$，这是分量$(x^2, y)$的证明中所用的元素$x_i$。其他单项式都属于$I$，得到的商是$A$。
:::

在$\mathbb{Z}$中，取$I = (12) = (4) \cap (3)$。则$\operatorname{rad}(12 : 3) = \operatorname{rad}(4) = (2)$和$\operatorname{rad}(12 : 4) = (3)$，而$\operatorname{rad}(12 : 1) = (6)$不是素理想。

## 以单项式为除式的商

对于单项式理想，除以单项式所得的商仍然是单项式理想，而且很容易计算。设$I = (g_1, \dots, g_s)$是$k[x_1, \dots, x_n]$ (A4, @def:noeth-monomial-ideal) 的一个单项式理想，$m$是一个单项式。根据 A4 的 @lem:noeth-monomial-membership，单项式$u$满足$um \in I$，当且仅当某个$g_j$整除$um$。当$g_j / \gcd(g_j, m)$整除$u$时，该条件成立。根据同一引理的第 2 部分，多项式$f$属于$(I : m)$，当且仅当它的每一项都如此。因此
$$ (I : m) = \left( \frac{g_1}{\gcd(g_1, m)}, \dots, \frac{g_s}{\gcd(g_s, m)} \right) . $$ {#eq:pdec-monomial-colon}

::: algorithm alg:pdec-colon (用单项式作除式得到的商)
输入：单项式理想$I$的一组生成元$g_1, \dots, g_s$的指数向量，以及单项式$m$的指数向量。输出：$(I : m)$的极小生成元。

1. 对于每一个$j$，形成$h_j = g_j / \gcd(g_j, m)$：$x_i$在$h_j$中的指数是$0$与$x_i$在$g_j$中的指数减去$m$中指数的较大值。
2. 去掉每一个被另一个$h_l$整除的$h_j$，保留相等项的一个副本，如A4，@alg:noeth-minimal-generators。
3. 返回剩余各项。只有一个生成元$1$，就意味着$m \in I$，且$(I : m) = A$。
:::

```go file=examples/A7/primdec/primdec.go region=colon
q := make([]Mono, len(I))
for j, g := range I {
    h := make(Mono, len(g))
    for i := range g {
        h[i] = max(g[i]-m[i], 0) // the exponent of x_i in g / gcd(g, m)
    }
    q[j] = h
}
return Minimalize(q) // a generator 1 means that m lies in I and (I : m) = (1)
```

该程序包的测试用@thm:pdec-first-uniqueness作为检验。它保留$\operatorname{rad}(I : m)$中的素理想，其中$m$是整除各生成元的最小公倍数的单项式。这些素理想正是@sec:pdec-computing的分解中的素理想，而@exr:pdec-monomial-witness表明这些$m$已经足够。

::: check chk:pdec-first-uniqueness
1. $(12) = (4) \cap (6)$是$\mathbb{Z}$中的准素分解吗？
2. 求 $((x^3, y) : x^2)$ 及其根式。
3. 把$(x) \cap (x^2, y) \cap (x^2, y + x)$化为极小分解。
:::
