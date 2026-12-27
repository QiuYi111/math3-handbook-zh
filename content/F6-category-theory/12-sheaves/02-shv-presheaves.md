---
title: 空间上的预层
---

本节把拓扑空间上的预层定义为它的开集范畴上的预层。本节给出函数、常值、截面和开子集的预层，并把有限空间上的预层存入程序。

## 开集的范畴

一个空间的开集按包含关系排序，而一个偏序是一个范畴（@ex:cat-preorder-category）。

::: definition def:shv-open-sets (开集范畴)
设$X$为一个拓扑空间。开集的**范畴**$\mathsf{Open}(X)$以$X$的开集为对象，当$U \subseteq V$时，存在唯一的态射$U \to V$，否则不存在。
:::

::: lean def:shv-open-sets
:::

复合是两个包含关系的传递，且$U$上的恒等态射是$U \subseteq U$。空集是初始对象，$X$是终对象。两个开集$U$和$V$的积是$U \cap V$，余积是$U \cup V$，因为一个开集含于两者当且仅当它含于$U \cap V$，而包含两者当且仅当它包含$U \cup V$。

::: example ex:shv-open-sets (三种开集范畴)
1. *直线。* 在$\mathsf{Open}(\mathbb{R})$中，有态射$(0, 1) \to (0, 2) \to \mathbb{R}$，没有从$(0, 2)$到$(0, 1)$的态射。每个开集族都有余积，即它们的并集。区间$(-1/n, 1/n)$的交集是$\{0\}$，它不是开集；它们在$\mathsf{Open}(\mathbb{R})$中的积是$\varnothing$，即包含于这些区间中的最大开集。
2. *离散空间。* 对于离散空间 $\{p, q\}$，每个子集都是开集，因此 $\mathsf{Open}(\{p, q\})$ 是幂集范畴。它有 $4$ 个对象和 $9$ 个态射，每对 $U \subseteq V$ 对应一个态射。
3. *Sierpiński 空间。* 空间 $S = \{0, 1\}$ 的开集为 $\varnothing$、$\{1\}$ 和 $S$（@ex:tmap-sierpinski），它的范畴是 $\varnothing \to \{1\} \to S$，有 $3$ 个对象和 $6$ 个态射。
:::

在有限空间中，每个点$x$都属于一个最小开集$U_x$，它是包含$x$的有限多个开集的交集。开集就是这些集合$U_x$的并集。*span 空间* 是集合$X = \{a, b, c\}$，其开集为$\varnothing$、$\{a\}$、$\{b\}$、$\{a, b\}$和$X$，因此有$U_a = \{a\}$、$U_b = \{b\}$和$U_c = X$。@fig:shv-open-sets把它连同其开集范畴画了出来。这个空间的名字来自@prop:shv-finite，在那里它的层被证明是集合的 span。

::: figure fig:shv-open-sets {fig=f6-shv-open-sets width=0.95}
span 空间及其开集范畴。左图：集合$X = \{a, b, c\}$，开集为$\varnothing$、$\{a\}$、$\{b\}$、$\{a, b\}$和$X$。包含$c$的最小开集是$X$。右图：范畴$\mathsf{Open}(X)$，每个包含关系$U \subseteq V$对应一条箭头$U \to V$。图中画出了不是复合的$5$条箭头。加上$5$个恒等态射和$4$个复合，共有$14$个态射。
:::

## 预层

::: definition def:shv-presheaf (一个空间上的预层)
空间 $X$ 上的预层就是 $\mathsf{Open}(X)$ 上的预层（@def:yon-presheaf），即函子 $F \colon \mathsf{Open}(X)^{\mathrm{op}} \to \mathsf{Set}$。一个元素 $s \in F(U)$ 是预层 $F$ 在 $U$ 上的**截面**，而 $F(X)$ 中的元素称为全局截面。对开集 $V \subseteq U$，映射 $F(U) \to F(V)$ 称为**限制映射**，记作 $s \mapsto s|_V$。$\varphi \colon F \to G$ 上的预层态射就是自然变换。空间 $X$ 上的预层构成范畴 $\mathsf{PSh}(X)$。
:::

::: lean def:shv-presheaf
:::

由于$\mathsf{Open}(X)$在两个对象之间至多有一个态射，因此函子公理仅说明
$$ s|_U = s , \qquad (s|_V)|_W = s|_W \quad \text{for } W \subseteq V \subseteq U . $$ {#eq:shv-restriction}
一个态射$\varphi$对每个开集$U$都有一个映射$\varphi_U \colon F(U) \to G(U)$，自然性说明$\varphi_U(s)|_V = \varphi_V(s|_V)$。由@thm:fnt-componentwise-iso可知，$\varphi$是同构当且仅当每个$\varphi_U$是双射。一个阿贝尔群预层具有阿贝尔群$F(U)$以及作为限制映射的群同态。环预层或向量空间预层是以相同方式定义的。

::: example ex:shv-presheaves (函数、常值函数和截面的预层)
1. *连续映射。* 对于一个空间 $Y$，设 $C(U, Y)$为连续映射 $U \to Y$（@def:tmap-continuous）的集合，配备映射的限制。函子公理成立，因为两次限制等同于一次限制。对于 $Y = \mathbb{R}$，这构成了空间 $C$上的预层 @sec:shv-opening，是一个环的预层。光滑函数也以同样的方式构成空间 $\mathbb{R}$上的预层 $D$。
2. *常值。* 对集合$A$，常值预层$P_A$在每个非空开集$U$上取$P_A(U) = A$，在空集上取单点集$P_A(\varnothing)$。它的限制映射是不同非空开集之间的恒等映射，以及指向$P_A(\varnothing)$的唯一映射。
3. *映射的截面。* 对连续映射 $p \colon E \to X$，设 $\Gamma(U, p)$ 为连续映射 $s \colon U \to E$ 的集合，其中对每个 $x \in U$，有 $p(s(x)) = x$。这些就是 $p$ 在 $U$ 上的截面，截面一词的含义正由此而来。对投影 $p \colon X \times Y \to X$，$U$ 上的截面是 $x \mapsto (x, g(x))$，其中连续映射 $g \colon U \to Y$ 唯一确定，因此 $\Gamma(-, p) \cong C(-, Y)$。
:::

下一个实例的预层在有限空间上取有限集，因此程序可以存储它。设$O(U)$为开集$W \subseteq U$的集合，限制映射是$W \mapsto W \cap V$。函子公理成立，因为$W \cap U = W$，且对$W' \subseteq V$，有$(W \cap V) \cap W' = W \cap W'$。由@prop:yon-sierpinski知，到 Sierpiński 空间的连续映射$\chi \colon U \to S$对应于开集$\chi^{-1}(1)$。限制$\chi|_V$对应于$\chi^{-1}(1) \cap V$，因此这些双射构成同构$C(-, S) \cong O$。@fig:shv-presheaf画出了 span 空间上的$O$。

::: figure fig:shv-presheaf {fig=f6-shv-presheaf width=0.95}
span 空间上的开集预层。左图：预层$F$，其中$F(U)$是开集$W \subseteq U$的集合，对$V \subseteq U$，限制映射是$W \mapsto W \cap V$。箭头从$F(U)$指向$F(V)$，方向与包含关系相反；各集合分别有$1$、$2$、$2$、$4$和$5$个元素。右图：限制$F(X) \to F(\{a, b\})$把$5$个开集$\varnothing$、$\{a\}$、$\{b\}$、$\{a, b\}$、$X$分别映到$\varnothing$、$\{a\}$、$\{b\}$、$\{a, b\}$、$\{a, b\}$。
:::

预层之间的态射来自逐个开集作用、并与限制相容的映射。

::: example ex:shv-morphisms (预层的态射)
1. 一个连续映射$g \colon Y \to Y'$给出态射$C(-, Y) \to C(-, Y')$，其分量为$h \mapsto g \circ h$。它是自然的，因为$(g \circ h)|_V = g \circ (h|_V)$。
2. 在$\mathbb{R}$上，每一个可导函数都是连续的，因此包含关系$D(U) \subseteq C(U)$构成一个态射$D \to C$。导数不是一个态射$D \to C$：可导函数的导数不一定连续。
3. 对于带有离散拓扑的集合$A$，把$a$映到取值为$a$的常值映射的各个映射$P_A(U) \to C(U, A)$构成态射$P_A \to C(-, A)$。它的各个分量在非空开集上是单射。在$U = (0, 1) \cup (2, 3)$上它们不是满射，因为连续映射$U \to A$可以在每个区间上取不同的值。
:::

## 有限空间上的预层

包`sheaf`用$U_x$中的集合作为位掩码来存储有限空间，类似于 G1 的包`finitetop`（@alg:tsp-count）。函数`Opens`列出开集，函数`New`构造预层，函数`Check`检验@eq:shv-restriction。

::: algorithm alg:shv-presheaf (在有限空间上存储一个预层)
1. 列出$X$的开集，即对每个$x \in U$满足$U_x \subseteq U$的子集$U$
2. 对于每个开集 $U$，令 $F(U)$ 为集合 $\{0, \dots, n_U - 1\}$
3. 每一对开集$V \subseteq U$
4. | 将限制映射$F(U) \to F(V)$存储为它的$n_U$个值的列表
5. 验证每个从$U$到$U$的映射是恒等映射，并且先从$U$到$V$再至$W$的限制，等于从$U$到$W$的限制。
:::

::: lean alg:shv-presheaf
:::

```go file=examples/F6/sheaf/sheaf.go region=presheaf
for i, u := range p.Opens {
    p.Res[i] = make([][]int, n)
    for j, v := range p.Opens {
        if v&^u != 0 {
            continue // v is not a subset of u
        }
        p.Res[i][j] = make([]int, p.Size[i])
        for x := range p.Res[i][j] {
            p.Res[i][j][x] = res(u, v, x)
        }
    }
}
```

掩码`v&^u`是$V$中不在$U$内的点的集合，所以当且仅当$V \subseteq U$时它为零。当$m$个开集中每个$F(U)$至多有$n$个元素时，第 5 行需要$O(m^3 n)$步。函数`OpenSubsets`构造预层$O$，在跨度空间上它给出由@fig:shv-presheaf的$1$、$2$、$2$、$4$和$5$个元素组成的各集合。函数`Constant`用$A = \{0, \dots, k - 1\}$构造$P_A$。

::: check chk:shv-presheaves
1. $\mathsf{Open}(X)$对由$3$个点组成的离散空间$X$有多少个态射？
2. 当$U \mapsto \{0, 1\}$对每个开集$U$（包括$\varnothing$）都成立，且限制映射都是恒等映射时，它是一个预层吗？
3. 对于跨度空间上的预层$O$，哪些开集$W \subseteq X$在$\{a, b\}$上的限制为$\{a\}$？
:::
