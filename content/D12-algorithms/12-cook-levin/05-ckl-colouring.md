---
title: 三色着色
---

## 问题

对于固定的$k$，**着色问题**用$k$种颜色，记作$k$-COLOURING，它问一个图能否用$k$种颜色着色（@def:coloring）。对于$k = 2$，该问题属于P：一个图能用两种颜色着色当且仅当它是二部图（@def:bipartite-graph），广度优先搜索可在$O(n + m)$步内检验，如D1所示。对于$k = 3$，该问题是NP完全的。从3-SAT出发的归约用三种部件构造一个图。

1. 调色板是一个三角形，顶点为$T$、$F$和$B$。它的三个顶点染上三种不同的颜色，我们以它们命名这些颜色：真、假和基色。
2. 每个变量$x_i$有两个顶点$x_i$和$\neg x_i$，它们彼此相连，并且都与$B$相连。因此其中一个染上$T$的颜色，另一个染上$F$的颜色。
3. “或”部件取两个顶点$a$和$b$。它添加一个三角形$p$、$q$、$r$以及边$ap$和$bq$，$r$是它的输出。每个子句$(\ell_1 \vee \ell_2 \vee \ell_3)$依次使用两个“或”部件：第一个作用于$\ell_1$和$\ell_2$，第二个作用于它的输出和$\ell_3$。最终输出与$F$和$B$相连。

@fig:ckl-colouring展示了一个子句的部件。图有$3 + 2n + 6m$个顶点，其中有$n$个变量、每个变量两个顶点，还有对应$m$个子句的顶点。

::: figure fig:ckl-colouring {fig=d12-ckl-colouring width=0.95}
子句$C_1 = (x_1 \vee \neg x_2 \vee x_3)$的图。调色板三角形在顶部，每个变量有一对顶点与$B$相连。文字下方的两个“或”三角形通向输出，虚边把输出与$F$和$B$相连，所以它必须取$T$的颜色。颜色来自赋值$x_1 = x_2 = 1$，$x_3 = 0$。
:::

::: lemma lem:ckl-or-gadget (“或”部件)
取一种使用$T$、$F$和$B$三种颜色的着色。

1. 如果$a$和$b$都具有$F$的颜色，那么$r$具有$F$的颜色。
2. 设$a$和$b$的颜色属于$\{T, F\}$，且其中至少一个具有$T$的颜色。那么$a$和$b$的颜色可以扩展为该部件的一种着色，使$r$具有$T$的颜色。
:::

::: proof
1. 顶点$p$和$q$分别与$a$和$b$相连，所以它们都不具有$F$的颜色。它们颜色不同，所以分别具有$T$和$B$的颜色，而$r$具有第三种颜色，即$F$的颜色。
2. 如果$a$具有$T$的颜色，就给$p$染上$F$的颜色，给$q$染上$B$的颜色，给$r$染上$T$的颜色。边$bq$没有问题，因为$b$没有染成$B$。如果$b$具有$T$的颜色，就交换$p$和$q$的角色。
:::

::: lean lem:ckl-or-gadget
:::

## 归约

::: theorem thm:ckl-colouring (三色着色是NP完全的) {lean="none: the proof needs the NP-completeness of 3-SAT, which this library has not stated yet"}
3-COLOURING 是NP完全的，对每个$k \ge 3$，$k$-COLOURING 也是NP完全的。
:::

::: proof
着色是一种证书，验证者可以逐条边检查，所以$k$-COLOURING 属于NP。设$G$为上面针对3-SAT公式$\varphi$构造的图。它可在时间$O(n + m)$内构造。

设某个赋值满足$\varphi$。给调色板着色，令每个真文字具有$T$的颜色，每个假文字具有$F$的颜色。成对顶点的边以及到$B$的边都满足条件。取一个子句。若$\ell_1$或$\ell_2$为真，由@lem:ckl-or-gadget的第 2 部分，第一个小部件的输出着色为$T$，由第 2 部分，第二个小部件也同样如此。若$\ell_1$和$\ell_2$为假，则与第 1 部分一样，第一个小部件中$p$和$q$的颜色被强制确定，且其输出具有$F$的颜色。于是$\ell_3$为真，由第 2 部分，第二个小部件的输出着色为$T$。该输出着色为$T$，因此它到$F$和$B$的边都满足条件。

反过来，取$G$的一种三色着色，并按调色板命名颜色。每个文字顶点都与$B$相连，所以它具有$T$或$F$的颜色，同一变量的两个顶点颜色不同。当顶点$x_i$具有$T$的颜色时，设$x_i$为真。假设某个子句的三个文字都为假。由@lem:ckl-or-gadget的第1部分，第一个输出具有$F$的颜色，然后第二个输出也具有该颜色。但最终输出与$F$相连。这一矛盾说明每个子句都有一个真文字，所以$\varphi$是可满足的。

对于$k > 3$，添加$k - 3$个新顶点，它们彼此相连，并且与图$H$的所有顶点相连。新图能用$k$种颜色着色，当且仅当$H$能用三种颜色着色，因为这些新顶点使用了$k - 3$种颜色，而$H$的任何顶点都不能使用这些颜色。
:::

```go file=examples/D12/sat/reduce.go region=three-sat-to-colouring
const T, F, B = 0, 1, 2 // the palette triangle: true, false, base
n, m := f.N, len(f.Clauses)
g := np.NewGraph(3+2*n+6*m, nil)
join := func(u, v int) { g[u][v], g[v][u] = true, true }
lit := func(l int) int { return 3 + l } // the vertex of the literal l
join(T, F)
join(T, B)
join(F, B)
for i := range n {
    join(lit(Pos(i)), lit(Neg(i)))
    join(lit(Pos(i)), B)
    join(lit(Neg(i)), B)
}
// or joins a and b to two corners of a new triangle and returns its third corner
next := 3 + 2*n
or := func(a, b int) int {
    p, q, r := next, next+1, next+2
    next += 3
    join(p, q)
    join(p, r)
    join(q, r)
    join(a, p)
    join(b, q)
    return r
}
for _, c := range f.Clauses {
    out := or(or(lit(c[0]), lit(c[1])), lit(c[2]))
    join(out, F)
    join(out, B) // so out must have the colour of T
}
return g
```

测试比较了图上的`Colourable`（一种回溯搜索）与公式上的`DPLL`，使用的是400个含3或4个变量的随机3-SAT公式。Karp的论文把3-SAT归约到色数问题，使用$n + 1$种颜色对应$n$个变量，所以颜色数随公式增长@karp1972。L. Stockmeyer 于1973年证明，即使对平面图，三种颜色也已经很难@stockmeyer1973，而@exr:ckl-planar展示了如何用一个处理交叉的部件得到这一结论。M. R. Garey、D. S. Johnson 和 L. Stockmeyer 于1976年给出了更多这类归约@garey1976。上面的部件是教科书中这类证明的常见形式@kleinberg2006。对平面图来说，四种颜色总是足够，所以4-COLOURING 在平面图上是平凡的，而3-COLOURING 则很难。

所以色数（@def:chromatic-number）很难计算：问题“是否为$\chi(G) \le 3$？”是NP完全问题。从两种颜色到三种颜色的步骤，类似于从2-SAT到3-SAT的步骤。

::: check chk:ckl-colouring
1. 为什么文字顶点与$B$相连？
2. 在“或”装置中，让$a$具有$B$的颜色，$b$具有$F$的颜色。$r$可能得到哪些颜色？
3. 运行示例（@ex:ckl-running）的图有多少个顶点？
:::
