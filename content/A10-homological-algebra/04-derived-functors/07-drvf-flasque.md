---
title: 松弛层与粘合
---

## 总能延拓的截面

要计算 $H^i(X, \mathcal{F})$，我们需要一眼就能认出的无环层。

::: definition def:drvf-flasque (松弛层（flasque sheaf）)
一个层$\mathcal{F}$在$X$上称为**弗拉克层**，当且仅当对每一个开集$U \subseteq X$，其限制$\mathcal{F}(X) \to \mathcal{F}(U)$是满射。
:::

::: lean def:drvf-flasque
:::

若 $\mathcal{F}$ 是松弛的，则对每个开集 $U$，$\mathcal{F}|_U$ 也是松弛的：在 $V \subseteq U$ 上的截面可延拓到 $X$，从而延拓到 $U$。每个层都包含在一个松弛层中。层 $\prod_{x \in X} x_\ast\mathcal{F}_x$ 在 $U$ 上的截面是 $\prod_{x \in U} \mathcal{F}_x$，而 $U$ 上的截面可按 $0$ 延拓。各芽给出从 $\mathcal{F}$ 到它的单射。所以每个层都有松弛消解，即像 @thm:drvf-acyclic 那样的消解，其中每一项都是松弛层。这个词在法语中是“松弛”的意思。

::: lemma lem:drvf-flasque-sequence (松弛层的核)
设 $0 \to \mathcal{F} \to \mathcal{G} \xrightarrow{p} \mathcal{H} \to 0$ 是 $X$ 上层的正合序列，且 $\mathcal{F}$ 是松弛层。

1. 对于每个开集$U$，映射$\mathcal{G}(U) \to \mathcal{H}(U)$是满射的。
2. 如果$\mathcal{G}$是软的，则$\mathcal{H}$是软的。
3. 每个内射层都是松弛层。
:::

::: proof
*第一部分。* 设 $h \in \mathcal{H}(U)$。考虑数对 $(V, g)$，其中 $V \subseteq U$ 是开集，$g \in \mathcal{G}(V)$ 满足 $p(g) = h|_V$。按延拓关系给它们排序。一条链中的截面拼接成并集上的截面，所以每条链都有上界。由 Zorn 引理，存在极大的数对 $(V, g)$。假设存在点 $x \in U \setminus V$。因为 $p$ 在茎上满射，所以存在开集 $W \subseteq U$，满足 $x \in W$，并存在 $g' \in \mathcal{G}(W)$，满足 $p(g') = h|_W$。在 $V \cap W$ 上，差 $g - g'$ 属于 $p$ 的核，因此是 $\mathcal{F}$ 的截面。因为 $\mathcal{F}$ 是松弛的，它可延拓到 $e \in \mathcal{F}(W)$。于是 $g' + e$ 是 $h|_W$ 的提升，并且在 $V \cap W$ 上与 $g$ 一致。所以二者拼接成 $V \cup W$ 上的提升，这与 $(V, g)$ 的极大性矛盾。故 $V = U$。@fig:drvf-flasque 展示了这一步。

*第二部分.* 复合映射$\mathcal{G}(X) \to \mathcal{G}(U) \to \mathcal{H}(U)$由第一部分可知是满射。它经$\mathcal{H}(X)$分解，因此$\mathcal{H}(X) \to \mathcal{H}(U)$是满射。

*第三部分。* 设 $\mathcal{I}$ 是内射层，$u\colon \mathcal{I} \to \mathcal{P}$ 是到某个松弛层的单射。因为 $\mathcal{I}$ 是内射的，所以存在 $r\colon \mathcal{P} \to \mathcal{I}$，满足 $ru = 1$。对 $s \in \mathcal{I}(U)$，把 $u(s)$ 延拓到 $t \in \mathcal{P}(X)$。于是 $r(t)|_U = r(u(s)) = s$。
:::

::: lean lem:drvf-flasque-sequence
:::

::: figure fig:drvf-flasque {fig=a10-drvf-flasque width=0.95}
分两步延伸一个提升。左图：在$V$上的提升$g$与在$W$上的局部提升$g'$在$V \cap W$上相差$\mathcal{F}$的一个截面。中图：这个截面可延伸至$W$上的$e$。右图：$g$与$g' + e$在$V \cap W$上一致，因此可以拼接。
:::

::: theorem thm:drvf-flasque (松弛层是无环的) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
1. 如果$\mathcal{F}$是软的，则$H^i(X, \mathcal{F}) = 0$对所有$i > 0$成立。
2. 设 $\mathcal{F} \to \mathcal{G}$ 是由松弛层 $\mathcal{G}^n$ 构成的消解。则对每个开集 $U$ 和每个 $i$，都有 $H^i(U, \mathcal{F}) \cong H^i(\mathcal{G}(U))$。对开集 $U \subseteq V$，$\mathcal{G}$ 的截面的限制诱导了从 $H^i(V, \mathcal{F})$ 到 $H^i(U, \mathcal{F})$ 的映射 $\alpha \mapsto \alpha|_U$。
:::

::: proof
*第一部分。* 设 $0 \to \mathcal{F} \to \mathcal{I} \to \mathcal{Q} \to 0$ 正合，且 $\mathcal{I}$ 是内射的。由 @lem:drvf-flasque-sequence，$\mathcal{I}$ 和 $\mathcal{Q}$ 都是松弛的，并且 $\mathcal{I}(X) \to \mathcal{Q}(X)$ 满射。所以由 @eq:drvf-sheaf-long 得 $H^1(X, \mathcal{F}) = 0$，且对 $i \geq 1$ 有 $H^{i+1}(X, \mathcal{F}) \cong H^i(X, \mathcal{Q})$。由归纳得到 $0$，因为 $\mathcal{Q}$ 是松弛的。

*第二部分。* 层 $\mathcal{G}^n|_U$ 是松弛的，所以由第一部分，它们是无环的。它们构成 $\mathcal{F}|_U$ 的消解，并由 @thm:drvf-acyclic 给出同构。对于限制，我们可以取 $V = X$。函子 $\mathcal{F} \mapsto \mathcal{F}|_U$ 是正合的，并把内射层映为松弛层。由 @prop:drvf-exact-composite，函子 $\mathcal{F} \mapsto H^i(U, \mathcal{F})$ 是 $\mathcal{F} \mapsto \mathcal{F}(U)$ 在 $\mathsf{Sh}(X, \mathsf{Ab})$ 上的导出函子。自然变换 $\mathcal{F}(X) \to \mathcal{F}(U)$ 诱导出导出函子之间的映射。在 $\mathcal{F}$ 的内射消解 $\mathcal{I}$ 上，这些映射就是 $H^i(\mathcal{I}(X)) \to H^i(\mathcal{I}(U))$，并且它们与 $\delta$ 交换。由 @prop:drvf-pullback 中的唯一性，它们就是映射 $\alpha \mapsto \alpha|_U$。同构 $H^i(\mathcal{I}(U)) \cong H^i(U, \mathcal{F})$ 在 $\mathcal{F}$ 中对 @thm:drvf-acyclic 是自然的，与 $\delta$ 交换，并且在次数 $0$ 处是恒等映射。所以它们就是 @prop:drvf-exact-composite 中的同构。恒等映射 $\mathcal{F}$ 的提升 $\mathcal{G} \to \mathcal{I}$ 与限制交换，所以结论对 $\mathcal{G}$ 也成立。
:::

## 两个开集

::: theorem thm:drvf-mayer-vietoris (Mayer-Vietoris 对两个开集的情形)
设 $X = U \cup V$，其中 $U$ 和 $V$ 是开集，并设 $\mathcal{F}$ 是 $X$ 上的阿贝尔群层。存在长正合序列
$$ \cdots \to H^i(X, \mathcal{F}) \to H^i(U, \mathcal{F}) \oplus H^i(V, \mathcal{F}) \to H^i(U \cap V, \mathcal{F}) \xrightarrow{\ \delta\ } H^{i+1}(X, \mathcal{F}) \to \cdots . $$ {#eq:drvf-mayer-vietoris}
第一个映射是 $\alpha \mapsto (\alpha|_U, \alpha|_V)$，第二个映射是 $(\beta, \gamma) \mapsto \beta|_{U \cap V} - \gamma|_{U \cap V}$。
:::

::: proof
设 $\mathcal{F} \to \mathcal{G}$ 是松弛消解。序列
$$ 0 \to \mathcal{G}^n(X) \to \mathcal{G}^n(U) \oplus \mathcal{G}^n(V) \to \mathcal{G}^n(U \cap V) \to 0 , $$
在映射$s \mapsto (s|_U, s|_V)$和$(s, t) \mapsto s|_{U \cap V} - t|_{U \cap V}$下，序列是精确的。在前两个位置，这是由$U$和$V$构成的覆盖所满足的层条件。在最后的位置，每个截面都能延拓到$U$，因为$\mathcal{G}^n$是软层。因此我们得到了一个复形的短正合序列。其对应的长正合序列即为命题，由@thm:drvf-flasque得出。
:::

::: lean thm:drvf-mayer-vietoris
:::

这就是**层的 Mayer–Vietoris 序列**。

::: example ex:drvf-finite-circle (一个圆上有四个点)
设$X = \{a, b, c, d\}$，其最小的开邻域为$U_a = \{a\}$、$U_b = \{b\}$、$U_c = \{a, b, c\}$和$U_d = \{a, b, d\}$。取$U = U_c$和$V = U_d$。由@ex:drvf-one-point可知，二者在正度上均无上同调。它们的交集$\{a, b\}$是离散的。其全局截面是各茎的乘积，因此在正度上也无上同调。对于群$A$的常值层，@eq:drvf-mayer-vietoris是
$$ 0 \to H^0(X, A) \to A \oplus A \to A \oplus A \to H^1(X, A) \to 0 , \qquad (x, y) \mapsto (x - y, x - y) , $$
并且对 $i \geq 2$ 有 $H^i(X, A) = 0$。所以 $H^0(X, A) \cong A$，且 $H^1(X, A) \cong A$。四个点就足以有次数为 $1$ 的上同调类。
:::

## 两个闭集

设 $i\colon Z \to X$ 是闭子集的包含映射。$Z$ 上层 $i_\ast\mathcal{G}$ 在 $x \in Z$ 处的茎为 $\mathcal{G}_x$。在 $x \notin Z$ 处，茎为 $0$，因为开集 $X \setminus Z$ 不与 $Z$ 相交。所以 $i_\ast$ 是正合的。

::: proposition prop:drvf-closed (闭集的上同调) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
设$i\colon Z \to X$是闭子集的包含映射。对于在$Z$上的层$\mathcal{G}$，存在自然同构$H^n(X, i_\ast\mathcal{G}) \cong H^n(Z, \mathcal{G})$。对于在$X$上的层$\mathcal{F}$，复合映射$H^n(X, \mathcal{F}) \to H^n(X, i_\ast(\mathcal{F}|_Z)) \cong H^n(Z, \mathcal{F})$是映射$\alpha \mapsto \alpha|_Z$。
:::

::: proof
若 $\mathcal{G}$ 是松弛的，则 $i_\ast\mathcal{G}$ 也是松弛的，因为 $i_\ast\mathcal{G}(U) = \mathcal{G}(U \cap Z)$。所以 $i_\ast$ 是正合的，并把内射层映为无环层，且 $\Gamma(X, i_\ast\mathcal{G}) = \Gamma(Z, \mathcal{G})$。现在 @prop:drvf-exact-composite 给出同构，且它们与 $\delta$ 交换。复合映射对 $\mathcal{F}$ 是自然的，并与 $\delta$ 交换，因为 $\mathcal{F} \mapsto i_\ast(\mathcal{F}|_Z)$ 是正合的。在次数 $0$ 处，它是截面的限制。由 @prop:drvf-pullback，它就是 $\alpha \mapsto \alpha|_Z$。
:::

::: proposition prop:drvf-mayer-vietoris-closed (两个闭集的 Mayer–Vietoris 序列) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
设 $X = Z_1 \cup Z_2$，其中 $Z_1$ 和 $Z_2$ 是闭集。对 $X$ 上每个阿贝尔群层 $\mathcal{F}$，存在长正合序列
$$ \cdots \to H^i(X, \mathcal{F}) \to H^i(Z_1, \mathcal{F}) \oplus H^i(Z_2, \mathcal{F}) \to H^i(Z_1 \cap Z_2, \mathcal{F}) \xrightarrow{\ \delta\ } H^{i+1}(X, \mathcal{F}) \to \cdots $$ {#eq:drvf-mayer-vietoris-closed}
与@thm:drvf-mayer-vietoris中的映射公式相同。
:::

::: proof
对于闭集 $Z$，若有包含关系 $e\colon Z \to X$，则定义 $\mathcal{F}_Z = e_\ast(\mathcal{F}|_Z)$，并令 $D = Z_1 \cap Z_2$。这些限制构成一个序列
$$ 0 \to \mathcal{F} \to \mathcal{F}_{Z_1} \oplus \mathcal{F}_{Z_2} \to \mathcal{F}_D \to 0 $$
与作为第二个映射的差。在$x \in D$处的茎上，它把$s \mapsto (s, s)$和$(s, t) \mapsto s - t$映为$0 \to \mathcal{F}_x \to \mathcal{F}_x \oplus \mathcal{F}_x \to \mathcal{F}_x \to 0$。在两个集合中仅属于其中一个的点处，它是$0 \to \mathcal{F}_x \to \mathcal{F}_x \to 0 \to 0$。因此它是正合的。其与@prop:drvf-closed的同构构成的长正合序列即为断言。第一个映射由限制构成，依据同一命题。序列中的映射$H^i(Z_k, \mathcal{F}) \to H^i(D, \mathcal{F})$关于$\mathcal{F}|_{Z_k}$是自然的，与$\delta$交换，并且在度$0$上是限制。因此它是$\beta \mapsto \beta|_D$，由@prop:drvf-pullback得出。
:::

## 有限空间

在有限空间上，所有这些都可以计算。设$X$有限，并假设不同点$x$有不同的最小开邻域$U_x$。当$y \in U_x$且$y \neq x$时，我们记作$y < x$。由@prop:shv-finite可知，层$\mathcal{F}$是一族群$\mathcal{F}_x = \mathcal{F}(U_x)$，对$y < x$有映射$\mathcal{F}_x \to \mathcal{F}_y$。对于$z < y < x$，复合映射$\mathcal{F}_x \to \mathcal{F}_y \to \mathcal{F}_z$就是限制$\mathcal{F}_x \to \mathcal{F}_z$。令
$$ C^n(X, \mathcal{F}) = \prod_{x_0 > x_1 > \cdots > x_n} \mathcal{F}_{x_n} , $$ {#eq:drvf-finite-complex}
$$ (dc)(x_0 > \cdots > x_{n+1}) = \sum_{j=0}^{n} (-1)^j c(\cdots > \widehat{x_j} > \cdots) + (-1)^{n+1} c(x_0 > \cdots > x_n)|_{x_{n+1}} , $$
其中帽子符号表示移除一个点。

::: proposition prop:drvf-finite-space (有限空间的上同调) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
设$X$为上述有限空间。则对每个阿贝尔群层$\mathcal{F}$和每个$n$，有$H^n(X, \mathcal{F}) \cong H^n(C(X, \mathcal{F}))$。
:::

::: proof
$ddc$的每个值都是对移除点对的求和。每一对出现两次，符号相反，所以$dd = 0$。对于最后两个点，这里用到限制的复合性质。群$\mathcal{G}^n(U) = C^n(U, \mathcal{F}|_U)$在$X$上构成一个层。它是所有链的乘积，每个链对应在$x_0$处、群为$\mathcal{F}_{x_n}$的天厦层，因为$x_0 \in U$推出整条链都在$U$中。所以$\mathcal{G}^n$是松弛的，且$\mathcal{G}^n(X) = C^n(X, \mathcal{F})$。我们证明$\mathcal{F} \to \mathcal{G}$$s \mapsto (s|_{x_0})$是一个分解。在$x$处的茎是复形$U_x$，其前面是$\mathcal{F}_x$。对度为$n$的余链$c$，令
$$ (hc)(x_0 > \cdots > x_{n-1}) = \begin{cases} c(x > x_0 > \cdots > x_{n-1}) & \text{if } x_0 \neq x, \\ 0 & \text{if } x_0 = x, \end{cases} $$
且当$n = 0$时$hc = c(x) \in \mathcal{F}_x$。我们检验$dh + hd = 1$。对于满足$x_0 \neq x$的链，$(dc)(x > x_0 > \cdots)$的第一项是$c(x_0 > \cdots)$，其余各项是$-(dhc)(x_0 > \cdots)$的项。对于$x_0 = x$，$hdc$的值是$0$。在$dhc$中，只剩不含$x_0$的项，它是$c(x > x_1 > \cdots)$，或者当$n = 0$时是$c(x)$。所以各茎是正合的，由@thm:drvf-flasque得出结论。
:::

::: algorithm alg:drvf-finite-space (一个有限空间上层的上同调)
输入：一个有限偏序集，以及$\mathbb{F}_p$上有限维向量空间的层，由对$y < x$的矩阵$\mathcal{F}_x \to \mathcal{F}_y$给出，且与复合相容。输出：所有$H^n(X, \mathcal{F})$的维数。

1. 对每个$n$列出链$x_0 > \cdots > x_n$，并给每条链一组$\dim \mathcal{F}_{x_n}$个坐标。
2. 将$d\colon C^n \to C^{n+1}$的@eq:drvf-finite-complex的矩阵按块写出，并在$\mathbb{F}_p$上求其秩$r_n$。
3. 每$n$返回$\dim C^n - r_n - r_{n-1}$。
:::

该程序将移除点的符号填入每个区块。

```go file=examples/A10/drvf/drvf.go region=differential
for k, c := range dst {
    sign, end := int64(1), len(c)-1
    for j := range c {
        face := slices.Delete(slices.Clone(c), j, j+1)
        block := chcx.Identity(f.Dim[c[end]])
        if j == end { // the last point goes, so restrict to it
            block = f.Res[[2]int{c[end-1], c[end]}]
        }
        l := slices.IndexFunc(src, func(s []int) bool { return slices.Equal(s, face) })
        for r, row := range block {
            for s, v := range row {
                d[to[k]+r][from[l]+s] += sign * v
            }
        }
        sign = -sign
    }
}
```

对于有四个点的圆，有四条一条点的链和四条两条点的链。$d$的秩是$3$，所以$H^0$和$H^1$具有维度$1$，如@ex:drvf-finite-circle所示。

::: check chk:drvf-flasque
1. 常值层 $\underline{\mathbb{Z}}$ 在 $\mathbb{R}$ 上是软层吗？
2. 设 $X = U \cup V$ 可表示为不相交的两个开集 $U$ 和 $V$。@thm:drvf-mayer-vietoris 说明了什么？
3. 在@prop:drvf-closed中，对于一个不闭合的开集$Z$，哪一步失败了？
:::
