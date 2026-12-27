---
title: 计算分解
---

对于$k[x_1, \dots, x_n]$中的单项式理想，可以手算或用一个简短的程序求出分解。一个恒等式就能完成全部工作。

## 分解一个生成元

::: proposition prop:pdec-monomial (分解单项式)
设$I$是$k[x_1, \dots, x_n]$的单项式理想，$u$、$v$是互没有公共变量的单项式。记$(I, u)$为理想$I + (u)$。则
$$ (I, uv) = (I, u) \cap (I, v) . $$ {#eq:pdec-split}
:::

::: proof
乘积$uv$同时属于右边的两个理想，这给出一个包含关系。这三个理想都是单项式理想。由A4、@lem:noeth-monomial-membership，一个多项式属于一个单项式理想，当且仅当它的每一项都属于该理想，所以只需对位于右边两个理想中的单项式$w$进行检验。若$w \in I$，则结论成立。否则，由同一引理的第1部分，$u$整除$w$，且$v$整除$w$。由于$u$和$v$没有公共变量，$uv$整除$w$，因此$w \in (I, uv)$。
:::

::: lean prop:pdec-monomial
:::

@exr:pdec-monomial要求给出细节。为了使用这个恒等式，取$I$的一个含有至少两个变量的极小生成元$m$，将其写成$m = uv$，其中$u = x_i^{a}$是$m$中某个变量的全幂。于是$I = (I, u) \cap (I, v)$，且两个新理想都严格大于$I$，因为$u$和$v$都真整除$m$。对每个新理想重复此步骤。出现的每个生成元都整除$I$的生成元的最小公倍数$L$，而每一步都使理想中至少多包含一个$L$的因式。所以一条分支的步数至多为$L$的因数个数。每一步产生两个理想，因此整个过程会终止。过程结束时，得到的理想都由变量的幂生成。

::: lemma lem:pdec-monomial-pieces (由变量幂生成的理想)
在$A = k[x_1, \dots, x_n]$中，设$\mathfrak{q} = (x_{i_1}^{a_1}, \dots, x_{i_s}^{a_s})$，其中变量互不相同，且所有$a_j \ge 1$。

1. 理想$\mathfrak{q}$是准素的，其根为$\mathfrak{p} = (x_{i_1}, \dots, x_{i_s})$。
2. 若$J_1, \dots, J_t$是单项式理想且无$J_l$属于$\mathfrak{q}$，则$J_1 \cap \dots \cap J_t$不属于$\mathfrak{q}$。
:::

::: proof
一个单项式属于$\mathfrak{q}$，当且仅当它关于某个$x_{i_j}$的指数至少为$a_j$。对于第2部分，选取不在$\mathfrak{q}$中的单项式$w_l \in J_l$。它们的最小公倍式属于每一个$J_l$。它关于$x_{i_j}$的指数是各$w_l$关于$x_{i_j}$的指数中的最大值，而该值小于$a_j$。所以它不属于$\mathfrak{q}$。

对于第1部分，根理想包含每个$x_{i_j}$，而$\mathfrak{p}$是素理想，所以$\operatorname{rad}(\mathfrak{q}) = \mathfrak{p}$。设$B$是其余变量上的多项式环。每个$f$都可以写成$f_0 + f_1$，其中$f_0 \in B$且$f_1 \in \mathfrak{p}$。$f_1$在模$\mathfrak{q}$下是幂零的，因为当$N$足够大时$\mathfrak{p}^N \subseteq \mathfrak{q}$。在$\mathfrak{p}$的变量中，不属于$\mathfrak{q}$的单项式构成$A/\mathfrak{q}$作为$B$-模的一组基。因此$A/\mathfrak{q}$是整环$B$上的自由模，并且若$f_0 \neq 0$，则$f_0 g \in \mathfrak{q}$迫使$g \in \mathfrak{q}$。现在设$f \notin \mathfrak{p}$，所以$f_0 \neq 0$，再设$fg \in \mathfrak{q}$。则$f_0 g \equiv -f_1 g$，所以模$\mathfrak{q}$下$f_0^N g \equiv (-f_1)^N g \equiv 0$，且$g \in \mathfrak{q}$。因此模$\mathfrak{q}$的每个零因子都属于$\mathfrak{p}$并且是幂零的。
:::

::: lean lem:pdec-monomial-pieces
:::

叶结点上的部分不一定是极小的。一个叶结点可以包含另一个叶结点，几个叶结点也可以有相同的根。因此我们像@sec:pdec-first-uniqueness中那样进行整理。

::: algorithm alg:pdec-monomial (用拆分法求极小分解)
输入：一个单项式理想$I$的生成元的指数向量，以及$I \neq 0$和$I \neq A$，其中$A = k[x_1, \dots, x_n]$。输出：$I$的一个极小准素分解，以及每个分量的根。

1. 将$I$的极小生成元列在需分解的理想列表中。
2. 从列表中选取一个理想$J$。如果$J$的每一个极小生成元都是一个变量的幂，则将$J$作为叶节点。
3. 否则，设$m$是一个含至少两个变量的极小生成元，$x_i$是它的第一个变量，$u = x_i^{a}$是它关于$x_i$的全幂，且$v = m/u$。把$(J, u)$和$(J, v)$的极小生成元加入列表。重复第2步，直到列表为空。
4. 去掉包含其他叶子的叶子，保留相同叶子的一个副本。
5. 按叶中出现的变量对叶子分组，并对每组取交集。每个交集是一个成分，其根由这些变量生成。
:::

```go file=examples/A7/primdec/primdec.go region=monomial
todo := [][]Mono{Minimalize(I)}
var pieces [][]Mono
for len(todo) > 0 {
    J := todo[len(todo)-1]
    todo = todo[:len(todo)-1]
    k := slices.IndexFunc(J, func(g Mono) bool { return len(support([]Mono{g})) >= 2 })
    if k < 0 {
        pieces = append(pieces, J) // only powers of variables: J is a leaf
        continue
    }
    m := J[k]
    i := support([]Mono{m})[0] // the first variable of m
    u := make(Mono, len(m))    // u = x_i^{m_i}
    u[i] = m[i]
    v := slices.Clone(m) // v = m / u, prime to u
    v[i] = 0
    todo = append(todo, with(J, u), with(J, v)) // J = (J, u) ∩ (J, v)
}
```

输出是一个极小的准素分解。由@eq:pdec-split，各叶结点的交为$I$，而第4步保持了这个交。由@lem:pdec-monomial-pieces的第1部分，叶结点都是准素的，因此由@lem:pdec-intersection，每组的交都是准素理想，且这些准素理想的根互不相同。假设某个分量包含其余分量的交。那么它所在组中的每个叶结点$\mathfrak{q}$都会包含其他组中某些叶结点的交。由@lem:pdec-monomial-pieces的第2部分，$\mathfrak{q}$会包含其中一个叶结点，这与第4步矛盾。

::: algorithm alg:pdec-associated (分解中的关联素理想)
输入：一个单项式理想$I$，满足$I \neq 0$和$I \neq A$。输出：$A/I$的关联素理想，并逐个标明是孤立的还是嵌入的。

1. 运行 @alg:pdec-monomial，列出各成分的根。
2. 如果一个根理想严格包含列表中的另一个根理想，就把它标为嵌入的；否则标为孤立的。
:::

```go file=examples/A7/primdec/primdec.go region=associated
comps := Decompose(I)
ass := make([]Prime, len(comps))
for j, c := range comps {
    ass[j].Vars = c.Prime // the radical of a component: these depend only on I
    for _, d := range comps {
        if len(d.Prime) < len(c.Prime) && subset(d.Prime, c.Prime) {
            ass[j].Embedded = true // it strictly contains another associated prime
        }
    }
}
return ass
```

由@prop:pdec-ass-decomposition，该列表是$\operatorname{Ass}(A/I)$；由@prop:pdec-isolated-minimal，其中孤立的元素就是$I$的极小素理想，也就是@alg:prsp-components的输出。

## 三个例子

::: example ex:pdec-three-examples (三个单项式理想)
1. $I = (x^2, xy)$。生成元$xy$先拆成$u = x$和$v = y$，再分别得到$(x^2, xy, x) = (x)$和$(x^2, xy, y) = (x^2, y)$。两者都是叶结点，根分别为$(x)$和$(x, y)$。这就是@eq:pdec-opening，且$\operatorname{Ass}(A/I) = \{(x), (x, y)\}$，其中$(x, y)$是嵌入素理想。
2. $I = (x^2, xy, y^3)$。同样的拆分得到叶结点$(x, y^3)$和$(x^2, y)$。它们有相同的根$(x, y)$，所以第5步对它们取交，结果就是$I$本身。因此$I$是准素的，正如@prop:pdec-maximal-radical所预言的。这两个叶结点都是不可约的，所以$I$是两个不可约理想的交，但只有一个准素分量。
3. $I = (xy, xz, yz)$在$k[x, y, z]$中。$xy$的分裂产生$(x, yz)$和$(y, xz)$。这些再次分裂为$(x, y)$、$(x, z)$、$(x, y)$和$(y, z)$（@fig:pdec-tree）。第4步去掉$(x, y)$的第二个副本，
$$ (xy, xz, yz) = (x, y) \cap (x, z) \cap (y, z) . $$ {#eq:pdec-three-lines}
这三个素数都是孤立的。零点集是三条坐标轴的并集（@fig:pdec-three-lines）。
:::

::: figure fig:pdec-tree {fig=a7-pdec-tree width=0.85}
$(xy, xz, yz)$的分裂树。带生成元$uv$的节点$J$分裂为子节点$(J, u)$和$(J, v)$，每个子节点都删去了冗余的生成元。四个叶节点都是变量生成的，叶节点$(x, y)$出现了两次。
:::

::: figure fig:pdec-three-lines {fig=a7-pdec-three-lines width=0.55}
$(xy, xz, yz)$在$\mathbb{R}^3$中的零点集：三条坐标轴。每条轴都是@eq:pdec-three-lines的一个分量的零点集，例如$(x, y)$的$z$轴。
:::

@fig:pdec-staircase给出了$(x^2, xy)$的阶梯式分裂图，另一选择$(x, y)^2$也位于原点。

::: figure fig:pdec-staircase {fig=a7-pdec-staircase width=0.95}
$k[x, y]$中的阶梯结构，其中单项式$x^a y^b$位于$(a, b)$处，每个理想对应的单项式都用了阴影标出。从左到右依次为：$(x)$、$(x^2, y)$、$(x, y)^2$和$(x^2, xy)$。最后一块区域既是第一块与第二块的重叠，也是第一块与第三块的重叠。
:::

## 超越单项式的情形

理想不是单项式理想时，@eq:pdec-split可能不成立。取$I = (x + y)$，并令$u = x$，$v = y$，则左边是$(x + y, x^2)$，右边是$(x, y)$。因此分解需要更多的工具。第13章用格罗布纳基计算$k[x_1, \dots, x_n]$中理想的交和消去。理想商随后介绍，因为当$f \neq 0$时，$(I : f) = \{g : fg \in I \cap (f)\}$正是理想$I \cap (f)$除以$f$。完整的分解算法建立在这些步骤之上，但超出了本书的范围。

::: check chk:pdec-computing
1. 用@alg:pdec-monomial分解$(x^2 y, y^2)$。
2. 求 $\operatorname{Ass}(k[x, y]/(x^2 y, y^2))$，并标出其中的嵌入质数。
3. 为什么@eq:pdec-split在$u = x$和$v = x$时不成立？
:::
