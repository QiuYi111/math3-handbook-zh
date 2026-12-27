---
title: 层
---

本节通过覆盖上的两个条件来定义层，并将这两个条件写成一个等化子。它说明满足局部条件的函数构成层，给出不满足每个条件的预层例子，并描述离散空间、Sierpiński空间和有限空间上的层。

## 局部性与粘合

一个开集$U$的覆盖是索引于一个集合$I$的开集家族$U_i$，其并集为$U$。一组截面$s_i \in F(U_i)$在所有$i, j \in I$处满足$s_i|_{U_i \cap U_j} = s_j|_{U_i \cap U_j}$，如@eq:shv-compatible所示。

::: definition def:shv-sheaf (层)
空间 $X$ 上的预层 $F$ 是**层**，如果对每个开集 $U$ 以及 $U$ 的每个由开集 $U_i$ 组成的覆盖：

1. （局部性）若两个截面$s, t \in F(U)$对每个$i$都满足$s|_{U_i} = t|_{U_i}$，则它们相等；
2. （粘合）对每个相容族$s_i \in F(U_i)$，存在截面$s \in F(U)$，使它对每个$i$都满足$s|_{U_i} = s_i$。

第二个条件是**粘合公理**。$X$上的层构成$\mathsf{Sh}(X)$，它是$\mathsf{PSh}(X)$的满子范畴。阿贝尔群层是指作为集合层也是层的阿贝尔群预层。
:::

::: lean def:shv-sheaf
:::

局部性使得粘合公理中的截面$s$唯一。空集有空覆盖，其中$I = \varnothing$。它恰好有一个族，即空族，空族是相容的。所以局部性说明$F(\varnothing)$至多有一个元素，粘合性说明它至少有一个元素。层有单点集$F(\varnothing)$。

一个包含$U$本身的覆盖不施加任何条件。如果$U_k = U$，则$s|_{U_k} = s$，因此局部性成立。一个相容族能粘贴到$s = s_k$上，因为$s_k|_{U_i} = s_k|_{U_k \cap U_i} = s_i|_{U_k \cap U_i} = s_i$。

## 等化子

固定$U$的一个由开集$U_i$构成的覆盖。让$e$把截面限制到每个$U_i$上，并让$p$和$q$把一族截面的第$i$项和第$j$项分别限制到$U_i \cap U_j$上：
$$ F(U) \xrightarrow{e} \prod_{i \in I} F(U_i) \rightrightarrows \prod_{(i, j) \in I \times I} F(U_i \cap U_j) , \qquad p((s_k)_k)_{ij} = s_i|_{U_i \cap U_j} , \quad q((s_k)_k)_{ij} = s_j|_{U_i \cap U_j} . $$ {#eq:shv-equalizer}

::: theorem thm:shv-equalizer (用等化子表述层条件)
一个在$X$上的预层$F$是层，当且仅当：对每个开集的每个覆盖，映射$e$都是@eq:shv-equalizer到$p$和$q$的等化子（@def:lim-equalizer）。
:::

::: proof
由@eq:shv-restriction，$p(e(s))_{ij} = (s|_{U_i})|_{U_i \cap U_j} = s|_{U_i \cap U_j} = q(e(s))_{ij}$，所以$p \circ e = q \circ e$。由@prop:lim-set，$p$与$q$在$\mathsf{Set}$中的等化子，是满足$p(t) = q(t)$的族$t$所成集合的包含映射，这些族就是相容族。因此，$e$是等化子，当且仅当它双射到该集合。它单射，当且仅当该覆盖满足局部性；它的像是相容族的集合，当且仅当满足粘合性。
:::

::: lean thm:shv-equalizer
:::

@fig:shv-equalizer画出了等化子，并在张量空间上对一个覆盖进行检验。

::: figure fig:shv-equalizer {fig=f6-shv-equalizer width=0.95}
用等化子表述层条件。左图：对$U$的由开集$U_i$构成的覆盖，映射$e \colon F(U) \to \prod F(U_i)$把截面限制到每个$U_i$上。两个映射$p, q \colon \prod F(U_i) \rightrightarrows \prod F(U_i \cap U_j)$把第$i$项和第$j$项分别限制到$U_i \cap U_j$上。对每个覆盖，当$e$是$p$与$q$的等化子时，$F$是层。右图：张量空间中，$\{a, b\}$的由$\{a\}$和$\{b\}$构成的覆盖。由于$\{a\} \cap \{b\} = \varnothing$，所有$4$对都相容。对于开子集的预层$F$，$e$双射到这些对上。对于取值为$\{0, 1\}$的常值预层$P$，$e$只取到$2$对$(0, 0)$和$(1, 1)$。
:::

从阿贝尔群到集合的遗忘函子是一个右伴随，因此保持等化子（@thm:adj-preserves-limits）；双射同态是同构。所以，阿贝尔群的预层是层，当且仅当图示@eq:shv-equalizer是阿贝尔群中的等化子。

## 函数层

::: proposition prop:shv-continuous (映射层与截面层)
设$X$和$Y$为空间。在$X$上的连续映射预层$C(-, Y)$是一个层。对于连续映射$p \colon E \to X$，映射$p$的截面预层$\Gamma(-, p)$是一个层。在$\mathbb{R}$上的可微函数预层$D$是一个层。
:::

::: proof
两个在$U$上的映射，若在每个$U_i$上一致，则在$U$的每一点上一致，因此局部性成立。对于一个兼容的连续映射族$s_i \colon U_i \to Y$，令$s(x) = s_i(x)$对任意$i$满足$x \in U_i$。兼容性使该定义与$i$无关。对于开集$W \subseteq Y$，其原像$s^{-1}(W)$是开集$s_i^{-1}(W)$的并集，因此$s$是连续的（@def:mcont-continuous）。若每个$s_i$都是$p$的截面，则$p(s(x)) = p(s_i(x)) = x$，所以$s$是截面。若每个$s_i$都是可微的，则$s$在以$x$为中心的开集$U_i$上与$s_i$一致，因此$s$在$x$处可微，其导数为$s'(x) = s_i'(x)$。
:::

::: lean prop:shv-continuous
:::

开集上的预层 $O$ 与 $C(-, S)$ 同构，因此它是一个层。同样的证明适用于由局部条件确定的每一类函数：光滑函数、在 $\mathbb{C}$ 上开集中的全纯函数，以及微分方程的解。

::: example ex:shv-non-sheaves (不是层的预层)
1. *有界函数。* 在$\mathbb{R}$上的有界连续函数预层$B$满足局部性，因为它的截面是函数。但对$\mathbb{R}$的由@fig:shv-opening的区间$(n - 1, n + 1)$构成的覆盖，粘合性不成立。
2. *常值。* 设$|A| \ge 2$。在$\mathbb{R}$上，用两个区间覆盖$U = (0, 1) \cup (2, 3)$，并在$P_A$中为它们各取一个截面$a \ne b$。这个族是相容的，因为重叠部分是空的，且$P_A(\varnothing)$是一个点。$P_A(U) = A$中没有元素能同时限制到这两个截面上，所以粘合性不成立。在张量空间中，$\{a, b\}$的由$\{a\}$和$\{b\}$构成的覆盖也同样不成立，如@fig:shv-equalizer所示。
3. *截面太多。* 在离散空间$\{p, q\}$上，设$F(\{p, q\}) = \{0, 1\}$，并设$F$在其他开集上都取一个点。粘合性成立，但对由$\{p\}$和$\{q\}$构成的覆盖，局部性不成立，因为$0$和$1$有相同的限制。
:::

如果$P_A(\varnothing)$由$A$代替，且$|A| \ne 1$，那么单凭空覆盖就会使$P_A$不是层。$P_A$在$\varnothing$处取一个点时是否为层，取决于连通开集。

::: proposition prop:shv-constant-connected (常值预层何时是层) {lean="none: the gluing of compatible constant families over a connected open set by a clopen argument and the converse with two disjoint open sets, with the constant presheaf as a functor on open sets, take over 150 lines"}
设$|A| \ge 2$。在$X$上的常值预层$P_A$是层，当且仅当$X$的每个非空开集都是连通的。
:::

::: proof
假设每个非空开集都连通，并设$(a_i)$是$U \ne \varnothing$的一个覆盖的相容族。若$U_i \cap U_j \ne \varnothing$，就称$i$与$j$相连，此时$a_i = a_j$；把相连的指标合并成类。同一类中$U_i$的并，与其余各类中$U_i$的并，是两个不相交的开集，因此由$U$连通，非空集合$U_i$只能有一类。于是所有满足$U_i \ne \varnothing$的$a_i$都等于同一个$a \in A$，它粘合了它们。局部性成立，因为$P_A(U) \to P_A(U_i)$在$U_i \ne \varnothing$上是恒等映射。反过来，如果$U = V \cup W$，其中$V$和$W$是互不相交的非空开集，那么$a \ne b$在$V$和$W$上各取一个元素，就构成一个不能粘合的相容族。
:::

## 小空间上的层

在离散空间中，层条件简化为仅涉及点的情况。

::: proposition prop:shv-discrete (离散空间上的层) {lean="none: the equivalence between sheaves on a discrete space and families of sets, with the product formula from unique gluing, is long"}
设 $X$ 为一个离散空间。对单点集的限制给出了从 $\mathsf{Sh}(X)$ 到 $\mathsf{Set}^X$ 类（即 $(A_x)_{x \in X}$ 的族）的等价，且一个层具有 $F(U) \cong \prod_{x \in U} F(\{x\})$。
:::

::: proof
覆盖$U$的所有点。不同点的交集为空，且$F(\varnothing)$是一个点，因此每个族都是相容的。这个覆盖的层条件说明$F(U) \to \prod_{x \in U} F(\{x\})$是双射。一个层之间的态射$\varphi$由其分量$\varphi_{\{x\}}$唯一确定，由自然性和局部性可知；任意一组映射$A_x \to B_x$可给出一个态射$\prod_{x \in U} A_x \to \prod_{x \in U} B_x$。反之，具有投影作为限制映射的预层$U \mapsto \prod_{x \in U} A_x$是一个层：一个覆盖上的族在重叠点处一致时，才称为相容。
:::

在谢尔宾斯基空间中，点$0$仅属于开集$S$，因此每个覆盖$S$的集合都包含$S$。每个覆盖$\{1\}$的集合都包含$\{1\}$。包含整个集合的覆盖不施加任何条件，因此只有$\varnothing$的空覆盖是有效的。

::: proposition prop:shv-sierpinski (谢尔宾斯基空间上的层) {lean="none: the sheaf condition on the Sierpiński space and the equivalence with the category of arrows between sets are long"}
在谢尔宾斯基空间 $S$ 上的预层 $F$ 是层，当且仅当 $F(\varnothing)$ 是一个点。所以 $S$ 上的层是集合映射 $F(S) \to F(\{1\})$，而 $\mathsf{Sh}(S)$ 等价于集合映射的范畴，态射是交换方形。
:::

程序证实了这一点。它列出了 $S$ 上元素个数为 $1$ 或 $2$ 的 $36$ 个预层，其中发现 $8$ 个层，即满足 $F(\varnothing)$ 为单点集的预层。

在有限空间中，每个点 $x$ 都有最小开集 $U_x$。每个开集 $U$ 都被满足 $x \in U$ 的开集 $U_x$ 覆盖。这个覆盖的层条件已经确定了 $F(U)$。

::: proposition prop:shv-finite (有限空间上的层) {lean="none: sheaves on a finite space are functors on the least open sets of the points, and both directions and the extension are long"}
设 $X$ 为有限空间，$F$ 是 $X$ 上的层。对每个开集 $U$，映射 $s \mapsto (s|_{U_x})_{x \in U}$ 是从 $F(U)$ 到族 $(s_x)_{x \in U}$ 的集合的双射，其中 $s_x \in F(U_x)$，且对所有 $y \in U_x$ 有 $s_x|_{U_y} = s_y$。集合 $U_x$ 及其包含关系上的每个函子，都按这种方式扩展成一个层。
:::

::: proof
由层条件，$F(U)$ 与由集合 $U_x$ 构成的覆盖的相容族一一对应。若 $y \in U_x$，则 $U_y \subseteq U_x$，所以在 $U_x \cap U_y = U_y$ 处的相容性给出 $s_x|_{U_y} = s_y$。反之，若该族满足此条件，则 $U_x \cap U_y$ 被集合 $U_z \subseteq U_x \cap U_y$ 覆盖。那里有 $s_x|_{U_z} = s_z = s_y|_{U_z}$，所以局部性在 $U_x \cap U_y$ 上给出相容性。对于第二个结论，定义 $F(U)$ 为这些族的集合，限制映射通过丢弃分量得到。在覆盖上两个族若在交集上一致，则在每一点处一致，因此可以拼成一个族。在 $U_x$ 上，一个族由它在 $x$ 处的分量确定，所以新层在集合 $U_x$ 上的取值就是给定的值。
:::

所以 $F(U)$ 是集合 $F(U_x)$ 在 $x \in U$ 上的极限。这个层是其取值（@def:kan-right）沿集合 $U_x$ 到 $\mathsf{Open}(X)^{\mathrm{op}}$ 的包含映射的右 Kan 扩展。

::: example ex:shv-span (张量积空间上的层)
在张量积空间上，$U_a = \{a\}$，$U_b = \{b\}$ 和 $U_c = X$。由 @prop:shv-finite，一个层由两个限制映射 $F(\{a\}) \leftarrow F(X) \to F(\{b\})$（即集合的张量积）和 $F(\{a, b\}) \cong F(\{a\}) \times F(\{b\})$ 给出。预层 $O$ 属于 @fig:shv-presheaf，有 $|O(\{a, b\})| = 4 = 2 \cdot 2$。程序列出了集合元素个数为 $1$ 或 $2$ 的 $904$ 个预层，其中 $26$ 个是层。
:::

## 检查层条件

在有限空间中，程序可以检验每一个覆盖。函数`Covers`列出$U$的开子集族，其并集为$U$，函数`Families`通过逐项选取来列出一个覆盖的相容族。

::: algorithm alg:shv-check (检查有限空间上的层条件。)
1. 对每个开集 $U$，以及由开集 $U_1, \dots, U_k$构成的 $U$ 的覆盖
2. | 对每个$s \in F(U)$，计算族$(s|_{U_1}, \dots, s|_{U_k})$
3. | 若两个区域属于同一族，则报告该地点失败
4. | 列出相容族，选取 $s_i \in F(U_i)$，使它在重叠部分与 $s_1, \dots, s_{i-1}$ 一致
5. | 若兼容族的数量多于层的数目，则报告胶合失败
6. 报告说 $F$ 是一个层
:::

::: lean alg:shv-check
:::

```go file=examples/F6/sheaf/sheaf.go region=check
seen := map[string]bool{}
for x := 0; x < p.Size[p.Index(u)]; x++ {
    key := make([]int, len(cover))
    for i, v := range cover {
        key[i] = p.Restrict(u, v, x)
    }
    if seen[fmt.Sprint(key)] {
        ok, why = false, fmt.Sprintf("locality fails for the cover %b of %b", cover, u)
        return false
    }
    seen[fmt.Sprint(key)] = true
}
if fams := p.Families(cover); len(fams) != len(seen) {
    ok, why = false, fmt.Sprintf("gluing fails for the cover %b of %b", cover, u)
    return false
}
```

第 2 行中的族是相容的，由 @thm:shv-equalizer 的证明可知。所以当它们互不相同，且个数与相容族的个数相等时，$e$ 是到相容族集合上的双射。有 $m$ 个开子集的开集至多有 $2^m$ 个覆盖，而张量积空间总共有 $32$ 个覆盖。由 @prop:shv-finite，由集合 $U_x$ 构成的覆盖对一个层已经足够，但程序会检验所有覆盖，因为定义要求如此。

程序还在所有 $3$ 个点上的 $29$ 个拓扑上检验 @prop:shv-constant-connected。取值为 $\{0, 1\}$ 的常值预层在其中 $16$ 个拓扑上是层，恰好是每个非空开集都连通的那些拓扑。

::: check chk:shv-sheaves
1. 常值函数预层 $\mathbb{R} \to \mathbb{R}$ 定义在 $\mathbb{R}$ 上，在 $\varnothing$ 上取一个点，它是空间 $\mathbb{R}$ 上的层吗？
2. 在谢尔宾斯基空间上，满足 $F(S) = \{0, 1\}$、$F(\{1\}) = \{0\}$ 和 $F(\varnothing) = \{0\}$ 的是层吗？
3. 在张量积空间上，对于满足 $|F(\{a\})| = 2$ 和 $|F(\{b\})| = 3$ 的层，$F(\{a, b\})$ 有多少个元素？
:::
