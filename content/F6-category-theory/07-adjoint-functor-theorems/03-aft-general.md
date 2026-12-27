---
title: 一般伴随函子定理
---

本节把前两节的内容结合起来。在$X$处的左伴随，是由$X$和$G$构造出的范畴中的初始对象。当$G$保持极限时，这个范畴是完备的，而解集条件使它具有一个弱初始集。

## 逗点范畴

::: definition def:aft-comma (逗号范畴)
设$G \colon \mathcal{D} \to \mathcal{C}$是一个函子，设$X$是$\mathcal{C}$中的一个对象。**逗号范畴**$(X \downarrow G)$的对象，是由$\mathcal{D}$中的对象$A$和态射$a \colon X \to G(A)$构成的对$(A, a)$。态射$(A, a) \to (B, b)$是$\mathcal{D}$中的态射$h \colon A \to B$，满足$G(h) \circ a = b$。复合和恒等态射都取自$\mathcal{D}$。
:::

::: lean def:aft-comma
:::

函子$(A, a) \mapsto A$是$(X \downarrow G)$到$\mathcal{D}$的遗忘函子。从$(A, a)$到$(B, b)$的同态集是$\mathcal{D}(A, B)$的子集，因此$(X \downarrow G)$是局部小的。当$\mathcal{C} = \mathsf{Set}$且$X = \{\ast\}$时，态射$\{\ast\} \to G(A)$是$G(A)$中的一个元素。于是$(\{\ast\} \downarrow G)$是@def:yon-elements的元素范畴$\operatorname{el}(G)$。一般地，$(X \downarrow G) = \operatorname{el}(\mathcal{C}(X, G(-)))$。下面有三个实例。

1. 设$U \colon \mathsf{Grp} \to \mathsf{Set}$为遗忘函子，设$S$为一个集合。$(S \downarrow U)$的对象是带有映射$f \colon S \to H$的群$H$，其态射是保持从$S$出发的映射的同态。
2. 设$G \colon Q \to P$是偏序集之间的单调映射，视为函子。对于$x \in P$，逗号范畴$(x \downarrow G)$就是集合$\{ y \in Q : x \le G(y) \}$，其序来自$Q$。
3. 设$I \colon \mathsf{CHaus} \to \mathsf{Top}$是紧豪斯多夫空间的满子范畴的包含，设$X$是一个空间。$(X \downarrow I)$中的对象是紧豪斯多夫空间$K$以及一个连续映射$X \to K$。

::: lemma lem:aft-comma-initial (泛箭头就是初始对象)
一对$(A, \eta)$是从$X$到$G$的泛箭头，当且仅当它是$(X \downarrow G)$中的初始对象。因此，$G$有左伴随，当且仅当对$\mathcal{C}$的每个对象$X$，$(X \downarrow G)$都有初始对象。
:::

::: proof
由@def:adj-universal-arrow，当$(X \downarrow G)$的每个对象$(Y, f)$都恰好有一个$h \colon A \to Y$满足$G(h) \circ \eta = f$时，$(A, \eta)$是泛的。这些$h$正是态射$(A, \eta) \to (Y, f)$，所以这说明$(A, \eta)$是初始对象。第二个论断由@thm:adj-universal-arrows得出。
:::

::: lean lem:aft-comma-initial
:::

::: lemma lem:aft-comma-complete (逗号范畴是完备的)
设$\mathcal{D}$是完备的，且$G \colon \mathcal{D} \to \mathcal{C}$保持极限。则对$\mathcal{C}$中的每个对象$X$，$(X \downarrow G)$都是完备的，其到$\mathcal{D}$的遗忘函子保持极限。
:::

::: proof
设$K \colon J \to (X \downarrow G)$是一个图，其中$J$是小范畴，且$K(j) = (A_j, a_j)$。设$(L, p)$是图$j \mapsto A_j$在$\mathcal{D}$中的极限。由于$G$保持极限，$(G(L), G(p))$是$j \mapsto G(A_j)$的极限。对$J$中的每个$u \colon j \to j'$，$K(u)$是逗号范畴中的态射，因此$G(K(u)) \circ a_j = a_{j'}$。于是$a_j$构成从$X$出发的锥，且存在唯一的$\ell \colon X \to G(L)$，使得对所有$j$都有$G(p_j) \circ \ell = a_j$。进而每个$p_j$都是态射$(L, \ell) \to (A_j, a_j)$，这些态射构成$K$上的锥。

设$(B, b)$是一个对象，有一个态射锥$q_j \colon (B, b) \to (A_j, a_j)$。$q_j$在$\mathcal{D}$中构成$j \mapsto A_j$上的锥，因此存在唯一的$m \colon B \to L$，使得对所有$j$都有$p_j \circ m = q_j$。进而对所有$j$有$G(p_j) \circ G(m) \circ b = G(q_j) \circ b = a_j$，所以由$\ell$的唯一性得$G(m) \circ b = \ell$。因此$m$是态射$(B, b) \to (L, \ell)$，且是唯一满足$p_j \circ m = q_j$的态射。于是$(L, \ell)$是$K$的极限，其边为$p_j$。
:::

::: lean lem:aft-comma-complete
:::

## 解集条件

当$\mathcal{D}$完备且$G$保持极限时，只要每个逗号范畴都有一个弱初始集，@lem:aft-comma-complete、@thm:aft-initial和@lem:aft-comma-initial就给出一个左伴随。这就是弗雷德的条件。

::: definition def:aft-solution-set (解集条件)
函子$G \colon \mathcal{D} \to \mathcal{C}$满足**解集条件**，意思是对$\mathcal{C}$的每个对象$X$，都存在一族态射$f_i \colon X \to G(A_i)$，$i \in I$，具有如下性质：每个态射$f \colon X \to G(Y)$都可对某个$i \in I$和某个$h \colon A_i \to Y$写成$f = G(h) \circ f_i$。这些对$(A_i, f_i)$构成的集合是在$X$处的解集。
:::

::: lean def:aft-solution-set
:::

因此，在$X$处的解集是$(X \downarrow G)$的弱初始集。态射$h$不必唯一。@fig:aft-solution-set展示了这一条件以及它的一个有限情形。下面有四个实例。

::: figure fig:aft-solution-set {fig=f6-aft-solution-set width=0.9}
解集条件：通过一组对象分解。左图：函子$G$在对象$X$处的条件。每个态射$f \colon X \to G(Y)$经由解集中的一个态射$f_i \colon X \to G(A_i)$，借助虚线所示的态射$h \colon A_i \to Y$，分解为$f = G(h) \circ f_i$。右图：从单元素集合$\{x\}$到对称群$S_3$的映射，每个$S_3$的元素对应一个映射，以及每个映射的像所生成的子群。每个映射都经由其子群的包含分解，因此这五个子群构成从$\{x\}$到$S_3$的映射的解集。程序计算每个元素生成的子群，并检查共有$5$个，阶分别为$1$、$2$、$2$、$2$和$3$，且映射$x \mapsto \sigma$的取值在$\sigma$生成的子群中。
:::

1. 当$\mathcal{D}$是小的时，所有满足$f \colon X \to G(A)$的对$(A, f)$构成一个集合，而这个集合是$X$处的解集。因此，小范畴的每个函子都满足该条件。这涵盖了偏序集间的单调映射。
2. 如果$G$有左伴随$F$，那么由@def:adj-universal-arrow，单个单位$\eta_X \colon X \to G(F(X))$就是$X$处的解集。
3. 对于遗忘函子$U \colon \mathsf{Grp} \to \mathsf{Set}$，每个映射$f \colon S \to H$都经由子群$\langle f(S) \rangle$分解。这些子群的大小有界，但它们构成一个真类。@sec:aft-free-groups从中（相差同构）选出一个集合。
4. @sec:aft-question的函子$G \colon \mathsf{Ord}^{\mathrm{op}} \to \mathbf{1}$不满足该条件。在$\ast$处的解集将是一个在$\mathsf{Ord}^{\mathrm{op}}$中弱初始的序数集合$W$，而@sec:aft-initial已证明不存在这样的集合。

## 主定理

::: theorem thm:aft-general (广义伴随函子定理)
设$\mathcal{D}$为一个完备范畴，设$G \colon \mathcal{D} \to \mathcal{C}$为一个函子。则$G$存在左伴随，当且仅当$G$保持极限且满足解集条件。
:::

::: proof
如果$G$有左伴随，则由@thm:adj-preserves-limits，$G$保持极限；并且由上面的第二个实例，单位构成解集。

反之，设$G$保持极限且满足解集条件，并固定$\mathcal{C}$中的一个对象$X$。我们分四步找出$(X \downarrow G)$的初始对象。

1. 由@lem:aft-comma-complete，范畴$(X \downarrow G)$是完备且局部小的。
2. 在$X$处的解集$\{(A_i, f_i)\}$是$(X \downarrow G)$的弱初始集。它的积是$(P, p)$，其中$P = \prod_i A_i$，$p \colon X \to G(P)$是以$f_i$为分量的态射，正如@lem:aft-comma-complete的证明中那样。
3. 设$(E, x)$是$(P, p)$在$(X \downarrow G)$中所有自同态的联合等化子。
4. 由@thm:aft-initial的证明可知，$(E, x)$是$(X \downarrow G)$的初始对象。

由@lem:aft-comma-initial可知，$(E, x)$是从$X$到$G$的普遍箭头。由于$X$是任意的，故由@thm:adj-universal-arrows可知，$G$具有左伴随。
:::

::: lean thm:aft-general
:::

这个定理就是**广义伴随函子定理**。证明把$F(X)$构造为解集对象之积中的等化子。@fig:aft-general展示了各个步骤，并在每一步都能看清的情形中运行它们。

::: figure fig:aft-general {fig=f6-aft-general width=0.95}
证明一般伴随函子定理的步骤。左图：在$G$上的逗号范畴$X$。对象是态射$X \to G(A)$，从$(A, a)$到$(B, b)$的态射是满足$G(h) \circ a = b$的态射$h \colon A \to B$。由于$G$保持极限，解集$A_1, \dots, A_k$的乘积$P$带有态射$p \colon X \to G(P)$，其分量为$f_i$。右图：四个步骤：从解集到乘积$(P, p)$，从$(P, p)$到其所有自同态的等化子$(E, x)$，从$(E, x)$到泛箭头$(F(X), \eta_X)$。对于把空间的闭集映入其所有子集的包含函子$G$，该程序对每个$29$种$3$点上的拓扑都运行这些步骤。对于每个子集$A$，解集是包含$A$的闭集组成的集合。其乘积是它们的交集；在预序中，等化子这一步什么也不改变；结果就是$A$的闭包。该程序检查：结果是最小的、包含$A$的闭集，并且它是$G$的左伴随。
:::

左伴随在同构意义下唯一（@thm:adj-unique），所以构造方式不影响结果。但证明说明了更多：$F(X)$到解集中各对象之积中存在一个单态射。对于群，这表示以$S$为生成元的自由群，是一个群的乘积的子群，而该乘积由$S$的像生成。

## 偏序集

设$Q$是满足下列条件的偏序集：它的每个子集都有最大下界。设$G \colon Q \to P$是映入偏序集$P$的单调映射。作为范畴，$Q$是完备的；且$G$保持极限，当且仅当它保持所有最大下界。解集条件由上面第一种情形满足。因此，@thm:aft-general说明：$G$有左伴随，当且仅当它保持所有最大下界。证明给出
$$ F(x) = \bigwedge \{ y \in Q : x \le G(y) \} , $$
逗号范畴$(x \downarrow G)$的乘积，因为等化子这一步什么也不做。这就是@prop:adj-galois-meets，其中$P$是任意偏序集。对于把空间的闭集映入其所有子集的包含函子，$F$是闭包，如@fig:aft-general所示。

::: algorithm alg:aft-poset (用交运算得到有限偏序集之间映射的左伴随)
1. 对每一个 $x \in P$
2. | 令$T_x = \{ y \in Q : x \le G(y) \}$，逗号范畴$(x \downarrow G)$
3. | 设 $m$为 $T_x$在 $Q$中的最大下界；若不存在，则终止：没有左伴随
4. | 若 $x \not\le G(m)$，停止：不存在左伴随
5. | 令$F(x) = m$
6. 验证$x \le G(y)$当且仅当$F(x) \le y$，对所有$x$和$y$成立。
:::

::: lean alg:aft-poset
:::

当$G$保持最大下界时，$G(m)$是$G(T_x)$的最大下界，因此$x \le G(m)$成立，步骤4不会终止。于是$m$是$T_x$的最小元，所以@alg:aft-poset返回与@alg:adj-galois相同的映射。步骤2对每个$x$进行$O(|Q|)$次比较。在步骤3中，`Meet`把$Q$的每个元素与$T_x$的所有元素逐一比较，共需$O(|Q|^2)$次比较。步骤6耗时$O(|P| \, |Q|)$，因此整个算法的耗时为$O(|P| \, |Q|^2)$。下面是循环。

```go file=examples/F6/aft/aft.go region=poset
for x := 0; x < P.N; x++ {
    var comma []int
    for y := 0; y < Q.N; y++ {
        if P.Leq[x][G[y]] {
            comma = append(comma, y)
        }
    }
    m, ok := Meet(Q, comma)
    if !ok || !P.Leq[x][G[m]] {
        return nil, false // the meet is not in the comma set
    }
    F[x] = m
}
```

函数`PreservesMeets`检验定理的另一侧：它遍历$Q$的所有子集，把每个最大下界的$G$与该下界的像的最大下界比较。这些测试检查：对于小格之间的随机单调映射，`LeftAdjoint`成功当且仅当`PreservesMeets`成立。

::: check chk:aft-general
1. 设$G \colon \mathsf{Ab} \to \mathsf{Set}$为遗忘函子，且$S = \{a\}$。描述$(S \downarrow G)$中的两个对象及其之间的态射。
2. 设$G \colon \{0 < 1\} \to \{0 < 1 < 2\}$是具有$G(0) = 0$和$G(1) = 2$的单调映射。计算逗号范畴$(x \downarrow G)$，并求其左伴随。
3. 在证明@thm:aft-general的第二步中，为何将乘积$(P, p)$按$\mathcal{D}$中的乘积$P$来计算？
:::
