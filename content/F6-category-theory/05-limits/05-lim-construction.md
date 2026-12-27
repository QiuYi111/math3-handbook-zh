---
title: 由积和等化子得到极限
---

图的形状和小范畴一样多，但两种形状就足以构造所有极限。积收集图中的所有对象，等化子施加图中的所有态射。本节证明这一点，并用它判断哪些常见范畴具有所有极限。

## 完备范畴

::: definition def:lim-complete (完备范畴与余完备范畴)
一个范畴$\mathcal{C}$称为**完备范畴**，当每一个具有$J$个元素的小图$D \colon J \to \mathcal{C}$都有极限。它称为**余完备范畴**，当每一个这样的图都有余极限。当每一个有限图都有极限时，称该范畴具有有限极限。
:::

::: lean def:lim-complete
:::

形状必须是小范畴，而所关心的完备范畴是大范畴。第七章说明，具有所有小极限的小范畴是一个前序。

## 构造

设$D \colon J \to \mathcal{C}$为一个图。在$\mathsf{Set}$中，相容族是乘积$\prod_i D(i)$中的一个元素，它对每个态射$u \colon i \to j$满足一个方程$D(u)(x_i) = x_j$。我们可以把这些方程合并为第二个乘积中两个元素之间的一个方程，对每个态射$u \colon i \to j$取一个因子$D(j)$。那么相容族的集合就是一个等化子。同样的构造在具有积和等化子的每个范畴中都成立。

::: theorem thm:lim-products-equalizers (由积和等化子导出的极限)
设$\mathcal{C}$是一个范畴，具有以集合为指标族的积，以及所有等化子。那么$\mathcal{C}$是完备的。更精确地说，设$D \colon J \to \mathcal{C}$是一个图，其指标范畴$J$是小范畴，并设
$$ s, t \colon \prod_{i} D(i) \to \prod_{u \colon i \to j} D(j) $$
设每个$J$中的态射$u \colon i \to j$对应态射$\pi_u \circ s = \pi_j$和$\pi_u \circ t = D(u) \circ \pi_i$。这里$\pi$表示两个积的投影。若$e \colon L \to \prod_i D(i)$是$s$和$t$的等化子，则$L$与态射$p_i = \pi_i \circ e$构成$D$的极限。若$\mathcal{C}$具有有限积和等化子，则它具有有限极限。
:::

::: proof
态射$s$和$t$的存在性来自第二个积的性质，逐个分量验证即可。第一个积以$J$的对象集合为指标，第二个积以其态射集合为指标。它们是集合，因为$J$是小范畴。

态射$p_i$构成一个锥。对$u \colon i \to j$，
$$ D(u) \circ p_i = D(u) \circ \pi_i \circ e = \pi_u \circ t \circ e = \pi_u \circ s \circ e = \pi_j \circ e = p_j . $$

设$(T, q)$是$D$的锥。由第一个乘积的性质，存在唯一的$h \colon T \to \prod_i D(i)$，使得对所有$i$都有$\pi_i \circ h = q_i$。对每个$u \colon i \to j$，
$$ \pi_u \circ s \circ h = q_j = D(u) \circ q_i = \pi_u \circ t \circ h . $$
两个指向积的态射若具有相同的分量，则它们相等，所以 $s \circ h = t \circ h$。因此，恰好存在一个 $m \colon T \to L$ 满足 $e \circ m = h$，然后 $p_i \circ m = \pi_i \circ h = q_i$。

为唯一性，设$m' \colon T \to L$满足$p_i \circ m' = q_i$对所有$i$成立。则$e \circ m'$的分量为$q_i$，因此$e \circ m' = h$。由于$e$是单射，故$m' = m$。对于有限图，两者均为有限积，这证明了最后的结论。
:::

::: lean thm:lim-products-equalizers
:::

@fig:lim-construction画出这两个平行的态射。

::: figure fig:lim-construction {fig=f6-lim-construction width=0.8}
极限是两个积之间的两个态射的等化子。对于图$D \colon J \to \mathcal{C}$，极限$L$是$s, t \colon \prod_i D(i) \to \prod_{u \colon i \to j} D(j)$的等化子$e$。$s$在$u \colon i \to j$处的分量是到$D(j)$的投影，而$t$在$u$处的分量是先投影到$D(i)$，再作用$D(u)$。程序对余跨（cospan）和并行对分别生成$300$个有限集合的随机图。它把极限计算为相容族的集合，也计算为这个等化子，并验证两个集合相等。
:::

对偶陈述构造余极限。具有所有余积和所有余等化子的范畴是余完备的，其中$\operatorname{colim} D$是两个态射$\coprod_{u \colon i \to j} D(i) \to \coprod_i D(i)$的余等化子。在$u \colon i \to j$的分量上，第一个是$D(i)$的包含，第二个是$\iota_j \circ D(u)$。在$\mathsf{Set}$中，这就是@prop:lim-set的商。

包 `finlim` 中的函数 `ByEqualizer` 按照证明进行。它遍历集合 $D(i)$ 的乘积，计算两个元组 $s(x)$ 和 $t(x)$，并在它们相等时保留 $x$。

```go file=examples/F6/finlim/finlim.go region=byequalizer
for _, x := range Tuples(d.Size) { // the product over the objects
    s := make([]int, C.Morphisms())
    t := make([]int, C.Morphisms())
    for f := range C.Src { // one entry for each morphism f: i → j
        s[f] = x[C.Tgt[f]]
        t[f] = d.Map[f][x[C.Src[f]]]
    }
    if equal(s, t) {
        out = append(out, x)
    }
}
```

测试`TestByEqualizer`对并行对、余跨（cospan）和塔$X_2 \to X_1 \to X_0$分别取$200$个随机图。它验证`ByEqualizer`和`Limit`返回相同的族。$J$的恒等态射也在第二个积中给出因子，但它们的方程$x_i = x_i$总是成立。

## 哪些范畴是完备的

::: theorem thm:lim-top (空间的极限与余极限)
范畴$\mathsf{Top}$是完备且余完备的。设$D \colon J \to \mathsf{Top}$是一个图，$J$是小范畴，并设$(L, p)$和$(S, s)$分别是底层集合在$\mathsf{Set}$中的极限和余极限（@prop:lim-set）。给$L$赋予由映射$p_i$确定的初始拓扑，给$S$赋予由映射$s_i$确定的最终拓扑。则$(L, p)$是极限，$(S, s)$是余极限，它们是$D$在$\mathsf{Top}$中的。
:::

::: proof
在初始拓扑下，每个$p_i$都连续，因此$(L, p)$是$\mathsf{Top}$中的一个锥。设$(T, t)$是一个连续映射的锥。它的底层集合锥通过恰好一个映射$m$分解，满足$p_i \circ m = t_i$，且分解经过$L$。每个$p_i \circ m$都连续，因此由初始拓扑的性质（G1，@thm:tmap-initial-universal），$m$连续。所以$m$是$\mathsf{Top}$中使该锥分解的唯一态射。

余极限的情形相同，只需把初始拓扑换成最终拓扑。从$S$出发的映射连续，当且仅当它与每个$s_i$的复合都连续（G1，@thm:tmap-final-universal）。
:::

::: lean thm:lim-top
:::

对于积，投影的初始拓扑是积拓扑。对于等化子，它是子空间拓扑；对于余等化子，一个映射的最终拓扑是商拓扑。因此@thm:lim-top包含了前几节用到的G1的三个泛性质。

代数范畴由@thm:lim-products-equalizers及其对偶推出。

1. *集合。* 由@prop:lim-set可知，$\mathsf{Set}$是完备且余完备的。
2. *群。* $\mathsf{Grp}$有族的积（即直积，运算逐坐标进行）和有等化子（@ex:lim-equalizers），因此是完备的。@ex:lim-coproducts的自由积也适用于族$(G_i)$，生成元为$\coprod_i G_i$的元素。配合@ex:lim-coequalizers的余等化子，$\mathsf{Grp}$是余完备的。
3. *阿贝尔群和模。* $\mathsf{Ab}$和$\mathsf{Mod}_R$有积和核，因此是完备的。它们的余积是直和，即只有有限多个非零项的族，它们的余等化子是$B / \operatorname{im}(f - g)$的商。因此它们是余完备的。
4. *环。* $\mathsf{Ring}$和$\mathsf{CRing}$具有乘积和等化子，因此是完备的。它们也是余完备的。在$\mathsf{CRing}$中，$A$与$B$的余积是张量积$A \otimes_{\mathbb{Z}} B$（@exr:lim-cring-coproduct）。我们不构造非交换环的余积。

## 偏序集

在偏序集的范畴中，两个对象之间至多有一个态射，所以每个图都自动交换。因此极限和余极限就是界。回想一下：偏序集中每个子集都有最小上界和最大下界时，它就是完备格。

::: proposition prop:lim-complete-lattice (完备偏序集是完备格。) {lean="none: this library has only some of the implications, not the equivalence of the four statements"}
设$P$为一个偏序集，视为范畴。下列条件等价。

1. $P$是完备的。
2. $P$的每个子集都有最大下界。
3. $P$是一个完备格。
4. $P$是余完备的。
:::

::: proof
基于图$D \colon J \to P$、以$t$为顶点的锥存在，当且仅当$t$是值集合$\{D(i)\}$的下界，且此时该锥唯一。从$t$到$t'$的锥态射存在，当且仅当$t \le t'$。因此$D$的极限是值集合的最大下界。每个子集$A \subseteq P$都是以$A$为指标的离散图的值集合。所以1和2等价。

假设2。设$A \subseteq P$，并令$U$为其上界集合。设$b$是$U$的最大下界。每个$a \in A$都是$U$的下界，所以$a \le b$，且$b$是$A$的上界。$A$的每个上界$c$都属于$U$，所以$b \le c$。因此$b$是$A$的最小上界，3成立。由定义，3蕴含2。对偶论证表明3和4等价，因为余极限是最小上界。
:::

一个集合的子集按包含关系排序，构成一个完备格，其下界是交集，上界是并集。一个空间的开集也构成一个完备格，但它的最大下界是交集的内部，而不是交集本身。偏序集$\mathbb{R}$不完备，因为$\mathbb{R}$本身没有最大下界。扩展直线$[-\infty, \infty]$是完备的，因为$\mathbb{R}$具有最小上界性质。

## 域

并非每个代数范畴都有极限。考虑域范畴，其态射是环同态。域的环同态$f \colon K \to K'$是单射，因为它的核是$K$的一个理想，且不包含$1$，所以它是$\{0\}$。因此，$f$把$K$的素域满射到$K'$的素域上，且$K$与$K'$有相同的特征。

::: proposition prop:lim-fields (域的极限很少)
域的范畴中，没有$\mathbb{F}_2$与$\mathbb{F}_3$的积，没有$\mathbb{F}_2$与$\mathbb{F}_3$的余积，没有初始对象，也没有终端对象。
:::

::: proof
一个乘积$P$由$\mathbb{F}_2$和$\mathbb{F}_3$构成，它有态射$P \to \mathbb{F}_2$和$P \to \mathbb{F}_3$。因此$P$的特征是$2$，又是$3$，这是不可能的。余积需要有从$\mathbb{F}_2$和$\mathbb{F}_3$到它的态射，同样不成立。初始对象有到$\mathbb{F}_2$和$\mathbb{F}_3$的态射，终端对象有从它们各自出发的态射，同样不成立。
:::

::: lean prop:lim-fields
:::

特征为$p$的域构成的范畴有一个初始对象，即素域$\mathbb{F}_p$（当$p = 0$时为$\mathbb{Q}$）。它同样很少有积：@exr:lim-fields-square表明$\mathbb{F}_4$和$\mathbb{F}_4$没有积。问题在于，域没有真商，而两个域的积不是域。范畴$\mathsf{CRing}$包含域作为满子范畴，具有所有极限，其中两个域的积$\mathbb{F}_2 \times \mathbb{F}_3$是环$\mathbb{Z}/6$，它不是域。

::: check chk:lim-construction
1. 将@thm:lim-products-equalizers应用于$\mathsf{Set}$中的平行对$f, g \colon X \to Y$。两个乘积分别是什么？$s$与$t$的等化子是什么？
2. 求集合$\{(0, 1), (2, 3)\}$在$\mathbb{R}$的开子集格中的最大下界和最小上界。
3. 存在一个域同态 $\mathbb{Q} \to K$ 当且仅当 $K$ 的特征为 $0$。
:::
