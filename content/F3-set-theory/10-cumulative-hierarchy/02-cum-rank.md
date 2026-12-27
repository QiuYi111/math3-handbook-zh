---
title: 秩与基础公理
---

每个集合都会在某个阶段出现吗？这些阶段是从空集开始构建的，所以具有无限递降链$x_0 \ni x_1 \ni x_2 \ni \dots$的集合永远不会出现。基础公理（@def:zfc-foundation）排除了这样的链，本节说明它正是我们所需要的。证明考察$x$的成员、成员的成员，如此一直向下。

::: definition def:cum-transitive-closure (传递闭包)
设$x$为一个集合。按$n$递归定义$x_0 = x$和$x_{n+1} = \bigcup x_n$。集合$x$的**传递闭包**是集合$\operatorname{TC}(x) = \bigcup_{n \in \omega} x_n$。
:::

::: lean def:cum-transitive-closure
:::

集合$x_n$由第2章的递归定理（@thm:zrel-recursion）存在，并由替换公理和并集公理得到这个并集。所以$\operatorname{TC}(x)$包含$x$的成员、成员的成员，依此类推。它是传递的：如果$z \in y \in x_n$，那么$z \in x_{n+1}$。它包含$x$，因为$x = x_0$。它是满足上述条件的最小集合。如果$T$是传递的且$x \subseteq T$，那么由归纳法每个$x_n \subseteq T$都成立，所以$\operatorname{TC}(x) \subseteq T$。传递集是自己的传递闭包。@fig:cum-transitive-closure展示了一个例子。

::: figure fig:cum-transitive-closure {fig=f3-cum-transitive-closure width=0.85}
集合$x = \{\{\{\emptyset\}\}, 2\}$画成树，其中$2 = \{\emptyset, \{\emptyset\}\}$。传递闭包$\operatorname{TC}(x)$是根下方的节点组成的集合：$\{\emptyset\}$、$\{\{\emptyset\}\}$、$2$和$\emptyset$。根下方的节点用颜色标出。挂在不同位置的相等集合在$\operatorname{TC}(x)$中是同一个成员。
:::

::: theorem thm:cum-foundation-hierarchy (基础公理使每个集合都处于某个阶段)
在ZF公理之下，每个集合都是某个阶段$V_\alpha$的成员。所以$V$是所有集合构成的类。
:::

::: proof
假设某个集合$x$不在任何阶段中。设$T = \operatorname{TC}(\{x\})$，这是一个满足$x \in T$的传递集。由分离公理，$Y = \{z \in T : z \text{ is in no stage}\}$是一个集合，且$x \in Y$。由基础公理，$Y$有一个成员$z$满足$z \cap Y = \emptyset$。每个$w \in z$都在$T$中，因为$T$是传递的，且$w \notin Y$。所以每个$w \in z$都在某个阶段中；设$\alpha_w$是满足$w \in V_\alpha$的最小$\alpha$。由替换公理，$\alpha = \sup\{\alpha_w : w \in z\}$存在。于是由@prop:cum-stage-transitive，对每个$w \in z$有$w \in V_{\alpha_w} \subseteq V_\alpha$。所以$z \subseteq V_\alpha$，且$z \in V_{\alpha + 1}$。这与$z \in Y$矛盾。
:::

::: lean thm:cum-foundation-hierarchy
:::

每个集合都会在某个最先的阶段出现，我们用这个阶段来度量它。

::: definition def:cum-rank (秩)
一个集合 $x$ 的**秩**，记作 $\operatorname{rank}(x)$，是满足 $x \subseteq V_\alpha$ 的最小序数 $\alpha$。
:::

::: lean def:cum-rank
:::

最小的$\alpha$由@thm:cum-foundation-hierarchy保证存在：若$x \in V_\beta$，则$x \subseteq V_\beta$，因为$V_\beta$是传递的。由于$x \subseteq V_\alpha$等价于$x \in V_{\alpha + 1}$，$x$的秩也是满足$x \in V_{\alpha + 1}$的最小$\alpha$。Mathlib采用这个定义，如第10.7节所示。例如，$\operatorname{rank}(\emptyset) = 0$和$\operatorname{rank}(\{\emptyset\}) = 1$。@fig:cum-rank标出了一个小集合中各集合的秩。

::: figure fig:cum-rank {fig=f3-cum-rank width=0.85}
一个集合和它的成员分别画在各自秩的高度上。一条线连接每个集合和它的成员。每个集合的秩比其成员中最大的秩大1，顶端的集合$\{3, \{\{\emptyset\}\}\}$的秩为$4$。
:::

::: proposition prop:cum-rank-properties (秩的性质)
对所有集合$x$、$y$以及每个序数$\alpha$：

1. $x \in V_\alpha$ 当且仅当 $\operatorname{rank}(x) < \alpha$；因此 $V_\alpha = \{x : \operatorname{rank}(x) < \alpha\}$；
2. 如果 $y \in x$，那么 $\operatorname{rank}(y) < \operatorname{rank}(x)$；
3. $\operatorname{rank}(x) = \sup\{\operatorname{rank}(y) + 1 : y \in x\}$;
4. $\operatorname{rank}(\alpha) = \alpha$.
:::

::: proof
第一部分。如果$\operatorname{rank}(x) = \beta < \alpha$，那么$x \in V_{\beta + 1} \subseteq V_\alpha$。反过来，设$x \in V_\alpha$，并设$\beta$是满足$x \in V_\beta$的最小序数。那么$\beta$不是$0$，也不是极限序数，因为并集$\bigcup_{\gamma < \beta} V_\gamma$的每个成员都在更早的阶段中。所以$\beta = \gamma + 1$，且$x \subseteq V_\gamma$，还有$\operatorname{rank}(x) \le \gamma < \beta \le \alpha$。

第二部分：设 $\alpha = \operatorname{rank}(x)$。则 $y \in x \subseteq V_\alpha$，所以 $\operatorname{rank}(y) < \alpha$由第一部分得出。

第三部分：设$\alpha$为上确界。由第二部分可知，对每个$y \in x$，有$\operatorname{rank}(y) + 1 \le \operatorname{rank}(x)$，因此$\alpha \le \operatorname{rank}(x)$。反之，每个$y \in x$都有$\operatorname{rank}(y) < \alpha$，所以由第一部分得$y \in V_\alpha$，且$x \subseteq V_\alpha$。故$\operatorname{rank}(x) \le \alpha$。

第4部分。对$\alpha$归纳并用第3部分，得$\operatorname{rank}(\alpha) = \sup\{\beta + 1 : \beta < \alpha\} = \alpha$。
:::

::: lean prop:cum-rank-properties
:::

第4部分表明，$V$包含每个序数。因此，$V$不是集合，由第3章的布拉利-福尔蒂悖论可知。第3部分根据成员的秩来计算秩，而不涉及阶段。对于由阿克曼码给出的有限递归集，这一过程是一个简短的递归。

::: algorithm alg:cum-rank (一个编码集合的秩)
1. 一个有限集的阿克曼码 $x$
2. $r \gets 0$
3. 对于$x$中每一位被置为1的$y$：
4. | $r \gets \max(r, \operatorname{rank}(y) + 1)$
5. 输出$r$
:::

```go file=examples/F3/hfset/cum.go region=rank
r := 0 // the supremum of the empty set
for _, y := range Members(x) {
    if s := Rank(y) + 1; s > r {
        r = s // rank(x) = sup{rank(y) + 1 : y ∈ x}
    }
}
return r
```

$x$的每个成员的编码都小于$x$，所以递归会停止。$x$的成员$y$的编码小于$x$的位长，由归纳法，$\operatorname{rank}(x)$至多是$x$的位长。测试对所有小于$65536$的编码检查这个界限。测试还检查@prop:cum-rank-properties的第1部分：编码$x$是$V_{\operatorname{rank}(x)}$的子集，且不是任何更小阶段的子集。有编码的集合的传递闭包由一个搜索过程得到，该过程收集成员的成员。

::: algorithm alg:cum-transitive-closure (一个编码集合的传递闭包)
1. 输入：一个遗传有限集的代码$x$
2. $t \gets x$；$s \gets$由$x$的成员组成的列表
3. 当$s$不为空时：
4. | 从 $s$ 中移除代码 $y$
5. | 对$y$中满足$z \notin t$的每个成员$z$：
6. | | 将 $z$ 加到 $t$ 和 $s$ 上
7. 输出 $t$
:::

```go file=examples/F3/hfset/cum.go region=closure
tc := x
todo := Members(x)
for len(todo) > 0 {
    y := todo[len(todo)-1]
    todo = todo[:len(todo)-1]
    for _, z := range Members(y) {
        if !In(z, tc) { // z is a member of a member: put it in
            tc |= 1 << z
            todo = append(todo, z)
        }
    }
}
return tc
```

第4章用@alg:tfr-rank计算有限良基关系的秩。传递集上的成员关系就是这种关系，它的秩正是本节的秩。测试验证两个程序结果一致：对每个小于$4096$的编码$x$，它们把@alg:tfr-rank应用于$\in$上的$\operatorname{TC}(x)$。

*不用基础公理*。@thm:cum-foundation-hierarchy的证明是我们唯一用到基础公理的地方。没有它，良基集合的类$\mathrm{WF} = \bigcup_\alpha V_\alpha$可能比全集小。把ZF每条公理中的量词都只限制在$\mathrm{WF}$上时，每条公理仍然成立，包括基础公理。所以如果去掉基础公理的ZF是一致的，那么ZF@kunen2011也是一致的。因此，基础公理不会带来矛盾的风险。

::: check chk:cum-rank
1. 求$\{\{\emptyset\}\}$、$\{\emptyset, \{\{\emptyset\}\}\}$和$\omega$的秩。
2. 求 $\operatorname{TC}(\{\{\{\emptyset\}\}\})$。
3. 若$\operatorname{rank}(x) = 5$，哪些阶段包含$x$？
:::
