---
title: 所有NP完全集合都是同一个集合吗？
---

公式和图看起来不同。但从$\mathrm{SAT}$到$\mathrm{CLIQUE}$以及反向的归约，把一边的每个问题都转换成另一边的问题。$\mathrm{CLIQUE}$会不会就是$\mathrm{SAT}$，只是词的叫法不同？

::: definition def:npcr-isomorphic (同构集合) {lean="none: not in Mathlib"}
两个集合$A, B \subseteq \{0, 1\}^*$称为**多项式时间同构**，如果存在双射$h : \{0, 1\}^* \to \{0, 1\}^*$，使得$x \in A$当且仅当$h(x) \in B$，且$h$和$h^{-1}$都可在多项式时间内计算。
:::

由施罗德-伯恩斯坦定理（@thm:schroeder-bernstein），两个方向相反的单射给出一个双射。L. Berman和J. Hartmanis在1977年[@bermanhartmanis1977]使用了这一点。他们让两个归约都是单射，并按该定理把它们接起来。计算这个双射需要小心，因为F1中的证明沿着一条可能无穷的链走。

## 可消去的填充

一个归约可能把许多词映射成同一个词。为弥补这一点，我们把词$x$本身写进结果中，放在以后还能找到的位置。

::: definition def:npcr-paddable (可填充集合) {lean="none: not in Mathlib"}
集合$A$称为**可填充集合**，如果存在可在多项式时间内计算的函数$\mathrm{pad} : \{0, 1\}^* \times \{0, 1\}^* \to \{0, 1\}^*$和$\mathrm{dec} : \{0, 1\}^* \to \{0, 1\}^*$，使得对所有词$x$和$y$，

1. $\mathrm{pad}(x, y) \in A$当且仅当$x \in A$；
2. $|\mathrm{pad}(x, y)| > |x| + |y|$;
3. $\mathrm{dec}(\mathrm{pad}(x, y)) = y$.
:::

::: proposition prop:npcr-sat-paddable (常见问题都是可填充的) {lean="none: tested in the program"}
$\mathrm{SAT}$、$\mathrm{3SAT}$和$\mathrm{CLIQUE}$都是可填充集合。
:::

::: proof
列表的编码比各部分编码合起来还长。所以只要添加内容，性质2就成立。不是编码的词$x$不在集合中。我们把它换成比$x$更长的对象，并回答“否”。

*$\mathrm{SAT}$。* 设$x$是公式$\varphi$的编码。取新变量$u, v_1, \dots, v_{|y|}$，其编号都大于$\varphi$中的所有编号。在$\varphi$后面写两遍子句$(u)$，作为标记。然后对$y$的每个字母：若$y_i = 1$，写子句$(v_i)$；若$y_i = 0$，写子句$(\neg v_i)$。新子句与$\varphi$没有公共变量，并且可以被满足。所以新公式可满足当且仅当$\varphi$可满足。解码时，找最后一条写了两遍的子句，即两份直接相邻的那条。标记后面的子句各不相同，所以能找到它，而它后面的符号就是$y$。若没有标记，令$\mathrm{dec}$给出空词。若$x$不是编码，就用公式$(x_1) \wedge (\neg x_1) \wedge (x_1) \wedge \dots$，含$|x| + 2$个子句，代替$\varphi$。

*$\mathrm{3SAT}$.* 每个新子句使用三个新变量。标记是一个子句$(u \vee u' \vee u'')$，出现两次。字母$1$变成一个含三个正文字的子句，字母$0$变成一个含三个负文字的子句。对于不是编码的词$x$，取基于三个变量的八个子句，按此顺序重复$|x| + 1$次。

*$\mathrm{CLIQUE}$.* 一条新边是一个包含两个顶点的团，因此小$k$需要特别注意。首先添加三个互相连接且与所有旧顶点相连的顶点，并将$k$替换为$k + 3$。然后，对$y$的每一个码字母添加一对顶点，对于$1$添加一条边，对于$0$不添加边。包含$k + 3$个顶点的团中不包含这样的顶点对。@exr:npcr-graph-padding给出了详细说明，并且也讨论了哈密顿路径。
:::

::: example ex:npcr-pad (填充公式)
对于$\varphi = (x_1 \vee \neg x_2) \wedge (x_2)$和$y = 101$，新公式是$\varphi \wedge (x_3) \wedge (x_3) \wedge (x_4) \wedge (\neg x_5) \wedge (x_6)$。最后一个写成两次的子句是$(x_3)$，其后是符号$1, 0, 1$。如果$\varphi$本身以写成两次的子句结尾，也不会出错，因为标记出现得更晚。
:::

在程序中，负数是变量的否定。函数`Unpad`进行解码：它从末尾寻找标记，并读取标记后面的符号。

```go file=examples/D14/npsets/pad.go region=pad
// Pad appends the word y to the formula f. The marker is a clause with one new variable, written
// twice. Then comes one clause with a new variable for each letter: v for 1, and -v for 0.
func Pad(f CNF, y []int) CNF {
    g := CNF{f.Vars + 1 + len(y), slices.Clone(f.Clauses)}
    mark := f.Vars + 1
    g.clause(mark)
    g.clause(mark)
    for i, a := range y {
        g.clause((2*a - 1) * (mark + 1 + i))
    }
    return g
}
```

## 伯曼与哈特曼尼斯定理

::: theorem thm:npcr-berman-hartmanis (伯曼与哈特曼尼斯) {lean="none: not in Mathlib"}
设$A$和$B$是可填充集合，且$A \le_p B$、$B \le_p A$。则$A$和$B$在多项式时间内同构。特别地，所有可填充的NP完全集合在多项式时间内同构。
:::

::: proof
*良归约。* 设$f_0$是从$A$到$B$的归约。定义$f(x) = \mathrm{pad}_B(f_0(x), x)$。由性质1，这是从$A$到$B$的归约；由性质2，有$|f(x)| > |x|$。它是单射，因为$\mathrm{dec}_B(f(x)) = x$。它的逆也可以计算：给定$z$，计算$x = \mathrm{dec}_B(z)$，并检查是否$f(x) = z$。若不满足，则$z$不是$f$的取值。同样地，我们得到具有这些性质的从$B$到$A$的归约$g$。

*链。* 取两份$\{0, 1\}^*$，左边用于$A$，右边用于$B$。从左边的词$x$开始尽量往回追：先到$g^{-1}(x)$，再到$f^{-1}(g^{-1}(x))$，依此类推。每往回一步，词都会变短，因为$f$和$g$使词变长。所以链至多经过$|x|$步就停止。如果最后的词不是$g$的取值，链就停在左边；如果最后的词不是$f$的取值，链就停在右边。在@thm:schroeder-bernstein的一般证明中，链可能是无限的。现在，如果链停在左边，令$h(x) = f(x)$；如果链停在右边，令$h(x) = g^{-1}(x)$。@fig:npcr-zigzag画出了几条链。在第二种情形下，$x$是$g$的取值，否则链会在左边停在$x$。

*$h$是双射。* 设$z$是右边的词，从$z$往回走。如果它的链停在左边，那么对某个$x$有$z = f(x)$，$x$的链也停在那里，所以$h(x) = z$。如果它停在右边，令$x = g(z)$。$x$的链经过$z$，所以$h(x) = z$。因此$h$是满射，而且这条规则能算出$h^{-1}$。如果$h(x) = h(x') = z$，那么$x$、$z$和$x'$的链停在同一侧。所以$x$和$x'$都由同一条规则得到，并且$x = x'$，因为$f$和$g$是单射。

*$h$是归约。* 如果$h(x) = f(x)$，那么$x \in A$当且仅当$h(x) \in B$，因为$f$是归约。如果$h(x) = g^{-1}(x)$，令$z = h(x)$。那么$z \in B$当且仅当$g(z) = x \in A$。

*时间。* 我们至多计算$|x|$次长度不超过$|x|$的词的逆，然后再计算一次$f$或$g^{-1}$的值。这是多项式时间，$h^{-1}$也类似。
:::

::: figure fig:npcr-zigzag {fig=d14-npcr-zigzag width=0.85}
两条词副本之间的三条链，其中点的高度是词的长度。箭头表示$f$和$g$的取值。粗箭头是$h$所取的配对：第一条链（从左开始）中来自$f$的配对，以及另外两条链中来自$g$的逆向配对。
:::

所以$\mathrm{SAT}$、$\mathrm{3SAT}$和$\mathrm{CLIQUE}$是同一个集合的三个名称。伯曼和哈特曼尼斯检查过的其他自然NP完全问题也都是可填充的。

::: remark rem:npcr-conjecture (同构猜想)
**伯曼与哈特曼尼斯同构猜想**指出，所有NP完全集在多项式时间内彼此同构。该猜想截至2026年12月24日仍未解决。它蕴含$\mathrm{P} \neq \mathrm{NP}$。因为若$\mathrm{P} = \mathrm{NP}$成立，则有限集$\{1\}$是NP完全集，而它与无限集$\mathrm{SAT}$不互为同构。
:::

许多研究者怀疑这个猜想。设$f$是一个容易计算、难以求逆的单射，并且使任何词的长度缩短不超过多项式。那么$f(\mathrm{SAT})$是NP完全的，但还不清楚如何填充这个集合。该猜想蕴含没有稀疏集是NP完全的。因为$\mathrm{SAT}$中长度不超过$n$的词有指数多个，而$h$使词的长度最多增加多项式倍。若$\mathrm{P} \neq \mathrm{NP}$，这个推论就是一个定理，我们接下来证明它。

::: check chk:npcr-isomorphism
1. 解码 $(x_1 \vee x_2) \wedge (x_1 \vee x_2) \wedge (x_5) \wedge (x_5) \wedge (\neg x_6) \wedge (x_7)$。
2. 设对所有的词$x$，有$f(x) = x0$和$g(x) = x1$。求$h(1)$、$h(01)$和$h(0)$。
3. 证明中哪里用到了$f$和$g$使词变长，而不只是它们是单射？
:::
