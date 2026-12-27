---
title: 图的极限
---

积、等化子、拉回和终对象有一个共同的结构。它们都从某些对象和态射出发，并要求一个最佳对象，该对象有到这些对象的态射，且与给定的态射一致。本节对任意一个小的索引范畴统一陈述这一结构。

## 图与锥

::: definition def:lim-diagram (图)
设$\mathcal{C}$是一个范畴，$J$是一个小范畴。范畴$\mathcal{C}$中形状为$J$的**图**是一个函子$D \colon J \to \mathcal{C}$。当$J$只有有限多个态射时，它称为有限的。
:::

::: lean def:lim-diagram
:::

形状说明了图中包含哪些对象和态射，而函子$D$将它们绘制在$\mathcal{C}$中。以下是前面各节中的图的形状。

1. 空范畴：空图。
2. 集合$I$上的离散范畴：一族对象$(X_i)_{i \in I}$，除恒等态射外没有其他态射。
3. 平行对 $0 \rightrightarrows 1$（@ex:cat-finite）：两个态射 $f, g \colon X \to Y$。
4. 余跨度$0 \to 2 \leftarrow 1$：两个态射$f \colon X \to Z$和$g \colon Y \to Z$。
5. 跨度$1 \leftarrow 0 \to 2$：两个态射$f \colon A \to B$和$g \colon A \to C$。
6. 这个偏序集$\mathbb{N}$，或其反序：一条链$X_0 \to X_1 \to X_2 \to \cdots$，或一座塔$\cdots \to X_2 \to X_1 \to X_0$。

::: definition def:lim-cone (锥与余锥)
设$D \colon J \to \mathcal{C}$是一个图。**图$D$上的锥**是一个对象$T$（称为顶点），以及对$J$中每个对象$i$都有一个态射$t_i \colon T \to D(i)$，使得对$J$中每个态射$u \colon i \to j$都有$D(u) \circ t_i = t_j$。从$(T, t)$到$(T', t')$的锥态射是一个态射$m \colon T \to T'$，使得对每个$i$都有$t'_i \circ m = t_i$。

一个**余锥**$D$是一个对象$S$，带有态射$s_i \colon D(i) \to S$，使得对每个$u \colon i \to j$都有$s_j \circ D(u) = s_i$。
:::

::: lean def:lim-cone
:::

以$D$为底的锥及其态射构成一个范畴，其中$\mathcal{C}$的复合就是该范畴中的复合。图$D \colon J \to \mathcal{C}$上的锥就是图$D^{\mathrm{op}} \colon J^{\mathrm{op}} \to \mathcal{C}^{\mathrm{op}}$上的余锥。

以$T$为顶点的锥是一个自然变换。设$\Delta T \colon J \to \mathcal{C}$是常值函子，其中$\Delta T(i) = T$和$\Delta T(u) = 1_T$。自然变换$t \colon \Delta T \Rightarrow D$的分量为$t_i \colon T \to D(i)$，它关于$u \colon i \to j$的方块可写成$D(u) \circ t_i = t_j \circ 1_T$。这正是锥的条件。

## 极限

::: definition def:lim-limit (极限与余极限)
**图$D \colon J \to \mathcal{C}$的极限**是$D$上的锥$(L, p)$，使得对$D$上的每个锥$(T, t)$，都存在唯一的态射$u \colon T \to L$，满足：$J$中每个对象$i$都有$p_i \circ u = t_i$。**图$D$的余极限**是余锥$(S, s)$，使得对每个余锥$(T, t)$，都存在唯一的$v \colon S \to T$，满足：每个$i$都有$v \circ s_i = t_i$。
:::

::: lean def:lim-limit
:::

所以极限是$D$上的锥的范畴中的终对象，余极限是余锥范畴中的始对象。我们用$\lim D$表示极限的顶点，用$\operatorname{colim} D$表示余极限的顶点。态射$p_i$是极限的投影，而$s_i$是余极限的包含映射，即使它们不是集合的投影或包含映射。@fig:lim-cone画出余跨度形状的锥、极限以及分解。

::: figure fig:lim-cone {fig=f6-lim-cone width=0.7}
形状$\bullet \to \bullet \leftarrow \bullet$的图上的一个锥及其因式分解。该图为$f \colon X \to Z \leftarrow Y \colon g$。顶点为$T$的锥有到$X$、$Y$和$Z$的三条边，且三角形可交换。到$Z$的边是$f \circ t_X = g \circ t_Y$，所以图中为$T$省略了它，并将$p_Z$以$L$淡化绘制。每个锥都通过唯一的一个映射（虚线）经由极限$L$分解。程序读取$X = \{0, 1, 2, 3\}$、$Y = \{0, 1, 2\}$、$Z = \{0, 1\}$和$f$，并取$g$除以$2$的余数。它把$L$计算为相容族$(x, y, z)$，找出其中的$6$个，并检查$43$个顶点至多含两个元素的锥全都通过唯一的一个映射经由$L$分解。
:::

前几节讨论的都是 @def:lim-limit 的特例。离散图表 $(X_i)$ 上的锥就是一族态射 $T \to X_i$，没有其他条件，所以它的极限就是积（@def:lim-product）。平行态射对上的锥由 $t_0 \colon T \to X$ 和 $t_1 \colon T \to Y$ 组成，满足 $f \circ t_0 = t_1$ 和 $g \circ t_0 = t_1$。这个锥完全由 $t_0$ 决定，而它必须满足 $f \circ t_0 = g \circ t_0$，因此极限就是等化子（@def:lim-equalizer）。同理，余跨度的极限是拉回，空图表的极限是终对象。相应的余极限依次是余积、余等化子、推出和始对象。

::: theorem thm:lim-unique (极限是唯一的)
设$(L, p)$和$(L', p')$是同一个图$D$的两个极限。存在唯一的态射$m \colon L' \to L$，使得对所有$i$都有$p_i \circ m = p'_i$，并且$m$是同构。两个余极限的情形也一样。
:::

::: proof
这两个极限都是关于$D$的锥范畴中的终对象。由@prop:lim-terminal-unique，存在唯一的锥态射$m \colon (L', p') \to (L, p)$，并且它是锥的同构。它的逆也是锥态射，所以它是$\mathcal{C}$的同构。余极限的情形是对偶的命题。
:::

::: lean thm:lim-unique
:::

该定理并没有说两个极限相等，也没有说$L$和$L'$之间只有一个同构。它说的是：有一个同构保持投影，而且只有一个这样的同构。对于含两个或更多元素的集合$X$的积$X \times X$，交换两个坐标的置换是$X \times X$的一个同构，但它不保持投影。

## 极限作为表示

第四章用表示给出了所有普遍性质唯一性的第二个证明。极限就是一个例子。对对象$T$，记$\operatorname{Cone}(T, D)$为底为$D$、顶点为$T$的所有锥的集合。态射$h \colon T' \to T$把锥$(T, t)$映到锥$(T', t \circ h)$，其边为$t_i \circ h$。当$\mathcal{C}$是局部小范畴时，这就使$\operatorname{Cone}(-, D)$成为$\mathcal{C}$上的预层。

::: proposition prop:lim-representation (极限表示锥)
设$\mathcal{C}$是局部小范畴，$D \colon J \to \mathcal{C}$是一个图。锥$(L, p)$是$D$的极限，当且仅当它是预层$\operatorname{Cone}(-, D)$的普遍元素。此时映射$u \mapsto p \circ u$构成自然同构$\operatorname{Hom}(-, L) \cong \operatorname{Cone}(-, D)$。
:::

::: proof
$\operatorname{Cone}(-, D)$的普遍元素是一个对象$L$和一个元素$p \in \operatorname{Cone}(L, D)$，使得每个元素$t \in \operatorname{Cone}(T, D)$都恰好是唯一的$u \colon T \to L$下的$\operatorname{Cone}(u, D)(p) = p \circ u$（@def:yon-universal-element）。这正是@def:lim-limit的条件。由@prop:yon-universal，普遍元素给出自然同构$u \mapsto p \circ u$。
:::

::: lean prop:lim-representation
:::

由本命题，@thm:lim-unique是@thm:yon-unique的特例。该命题还说，$\operatorname{Hom}(T, \lim D)$是顶点为$T$的所有锥的集合。在这个意义上，极限是所有锥的对象。

## 集合的极限

在$\mathsf{Set}$中，顶点为$\{\ast\}$的锥是一个元素族$x_i = t_i(\ast) \in D(i)$，每个对象对应一个元素，并且对每个$u \colon i \to j$都有$D(u)(x_i) = x_j$。称这样的元素族为相容的。由@prop:lim-representation，这些元素族必须就是极限的元素。

::: proposition prop:lim-set (集合的极限与余极限)
设$D \colon J \to \mathsf{Set}$是一个图，其中$J$是小范畴。

1. 相容族$(x_i) \in \prod_i D(i)$的集合$L$，连同投影$p_i(x) = x_i$，是$D$的极限。
2. 设$\sim$是不交并$\coprod_i D(i)$上的等价关系，由对所有$u \colon i \to j$和$x \in D(i)$的$(i, x) \sim (j, D(u)(x))$生成。商集$\coprod_i D(i) / {\sim}$连同$s_i(x) = [(i, x)]$，是$D$的余极限。
:::

::: proof
1. 每个$p_i$都是映射，而$D(u) \circ p_i = p_j$正是相容条件，所以$(L, p)$是锥。设$(T, t)$是锥。对$\tau \in T$，族$(t_i(\tau))_i$是相容的，因为$D(u)(t_i(\tau)) = t_j(\tau)$。所以$m(\tau) = (t_i(\tau))_i$是映射$T \to L$，满足$p_i \circ m = t_i$。它是唯一的，因为这些等式确定了$m(\tau)$的每个坐标。
2. 映射$s_i$构成余锥，因为$(i, x) \sim (j, D(u)(x))$。设$(T, t)$是余锥。对$(i, x)$和$(j, y)$的关系$t_i(x) = t_j(y)$是等价关系，并且包含生成对，因为$t_j(D(u)(x)) = t_i(x)$。所以$v([(i, x)]) = t_i(x)$是良定义的，满足$v \circ s_i = t_i$。它是唯一这样的映射，因为每个类都是某个$s_i(x)$。
:::

::: lean prop:lim-set
:::

对于余跨图，这给出@ex:lim-pullbacks的纤维积；对于平行对，这给出@ex:lim-equalizers和@ex:lim-coequalizers的等化子和余等化子。

## 计算有限集合的极限

包`finlim`把有限集合的图存储为从第一章的包`fincat`中的有限范畴出发的函子。对象$i$处的集合是$\{0, \dots, n_i - 1\}$，每个态射都有其映射的表格。函数`Limit`通过搜索列出相容族。它按顺序$0, 1, 2, \dots$逐个对象地固定各项，一旦已固定对象之间的某个态射不满足条件，就舍弃这个部分族。

::: algorithm alg:lim-finset (有限集合的有限图的极限)
1. 在对象$k$处填入一项，且已固定的$x_0, \dots, x_{k-1}$是相容的
2. | 若所有项都已固定，保持该族并返回
3. | 对每个 $v$ 在 $D(k)$ 中
4. | | 集合 $x_k = v$
5. | | 若每个态射 $u \colon i \to j$ 与 $i, j \le k$ 和 $k \in \{i, j\}$ 有 $D(u)(x_i) = x_j$
6. | | | 填入$k + 1$
:::

::: lean alg:lim-finset
:::

```go file=examples/F6/finlim/finlim.go region=limit
var fill func(k int)
fill = func(k int) { // the entries x_0, ..., x_{k-1} are fixed and compatible
    if k == C.Objects {
        out = append(out, append([]int{}, x...))
        return
    }
    for v := 0; v < d.Size[k]; v++ {
        x[k] = v
        ok := true
        for f := range C.Src { // test each morphism between fixed objects
            i, j := C.Src[f], C.Tgt[f]
            if i <= k && j <= k && (i == k || j == k) && d.Map[f][x[i]] != x[j] {
                ok = false
                break
            }
        }
        if ok {
            fill(k + 1)
        }
    }
}
fill(0)
```

每个态射只测试一次，就在它的两个端点中较晚获得一项的那个端点处。所以搜索恰好保留@prop:lim-set的相容族。函数`Colimit`用并查集计算@prop:lim-set的余极限，就像@sec:lim-equalizers中`Coequalizer`的做法一样。

搜索使用了@prop:lim-set，所以其结果仍需对照@def:lim-limit检验。函数`IsLimitCone`接受锥$(L, p)$和大小$t$。它列出顶点为$\{0, \dots, t - 1\}$的所有锥，以及从这个顶点到$L$的所有映射，并统计每个锥的分解方式有多少种。

::: algorithm alg:lim-check (检查锥是否为极限)
1. 对底为$D$、顶点为$\{0, \dots, t - 1\}$的每个锥$q$
2. | 数出从顶点到$L$的映射$u$，使对每个对象$i$都有$p_i \circ u = q_i$
3. | 如果计数不等于 $1$，则报告 $(L, p)$不是极限
:::

::: lean alg:lim-check
:::

```go file=examples/F6/finlim/finlim.go region=check
for _, q := range d.Cones(t) {
    found := 0
    for _, u := range us { // count the maps u with p_i ∘ u = q_i for each i
        ok := true
        for i := range q {
            for a := range u {
                if p[i][u[a]] != q[i][a] {
                    ok = false
                }
            }
        }
        if ok {
            found++
        }
    }
    if found != 1 {
        return false, fmt.Sprintf("a cone factors in %d ways", found)
    }
}
```

这种检查是穷尽的，而且很慢：对于大小为$n$的极限，有$n^t$个映射$u$。它检验的是定义，而不是公式。测试`TestProductOfTwoAndThree`计算大小为$2$和$3$的集合的积，并且`IsLimitCone`对直到$3$的每个顶点大小都接受它。它拒绝一个含$5$个元素、漏掉一对元素的锥，也拒绝一个含$6$个元素、重复了配对$(1, 1)$的锥。测试`TestPullback`找出余跨图$\{0, 1\} \to \{\ast\} \leftarrow \{0, 1, 2\}$的$6$个族，即一点上的积，并对直到$2$的顶点大小检验@fig:lim-pullback的奇偶纤维积。

## 塔与链

塔的极限可以从旧对象构造新对象。固定素数$p$，令对$n \ge 1$有$D(n) = \mathbb{Z}/p^n$，并取约化映射$\mathbb{Z}/p^{n+1} \to \mathbb{Z}/p^n$。由@prop:lim-set，$\mathsf{Set}$中的极限是序列$(x_n)$的集合，其中$x_n \in \mathbb{Z}/p^n$且$x_{n+1} \equiv x_n \pmod{p^n}$。@fig:lim-padic画出了$p = 2$时塔的前三个集合。

::: figure fig:lim-padic {fig=f6-lim-padic width=0.7}
塔$\mathbb{Z}/8 \to \mathbb{Z}/4 \to \mathbb{Z}/2$和一个相容族。每个剩余类都有一条线连到下一列中它的余数。相容族在每一列选一个剩余类，这些剩余类由线相连。着重显示的族是$(7, 3, 1)$，即$-1$的像，它的二进制数字全是$1$。程序检查该塔恰好有$8$个相容族，每个对应模$8$的一个剩余类。对直到$\mathbb{Z}/2^{10}$的塔，它检查由$-1$给出的族是$(2^n - 1)_n$。
:::

序列可以逐项相加和相乘，因为约化都是环同态。在这些运算下，极限是一个环，@sec:lim-preservation表明它就是$\mathsf{Ring}$中的极限。一个相容序列有以$p$为底的数字$c_0, c_1, \dots$，满足模$p^n$有$x_n = c_0 + c_1 p + \dots + c_{n-1} p^{n-1}$。它们正是N3（@def:cmpl-p-adic-numbers）中$\mathbb{Z}_p$进整数的数字，其部分和就是$x_n$。所以这个极限同构于$\mathbb{Z}_p$，而且构造时没有用到距离。整数$-1$给出族$x_n = p^n - 1$，其数字全是$p - 1$，如@fig:lim-padic所示。测试`TestTwoAdic`计算直到$\mathbb{Z}/64$的塔的极限：它有$64$个族，每个对应$\mathbb{Z}/64$的一个元素，且$-1$的族是$(2^n - 1)_n$。

有限塔$D(N) \to \dots \to D(1)$的极限是它的首项$D(N)$。由所有$n$构成的塔，其极限比每个$D(n)$都大，而且实际上不可数，因为每个数字序列都给出一个族。

链的余极限是并集。设$X_0 \subseteq X_1 \subseteq X_2 \subseteq \cdots$为集合，以包含映射为映射。由@prop:lim-set可知，余极限是$X_n$的不交并，其中每个$x \in X_n$与其在$X_{n+1}$中的副本等同。因此它是并集$\bigcup_n X_n$，以包含映射为映射$s_n$。测试`TestChainColimit`计算$\{0\} \subseteq \{0, 1\} \subseteq \{0, 1, 2\}$的余极限，并得到$3$个类。@sec:lim-filtered研究了群中的这些余极限。

::: check chk:lim-general
1. 形状为$\mathsf{2}$、有一条态射$f \colon X \to Y$的图，它的锥是什么？证明$(X, 1_X, f)$是极限。
2. 求$\mathsf{Set}$中塔$\mathbb{Z}/9 \to \mathbb{Z}/3$的极限，以及在所有$\mathbb{Z}/3^n$构成的塔中整数$5$的相容族。
3. 设$J$有一个对象，其态射构成一个群$G$，于是图$D \colon J \to \mathsf{Set}$是$G$在集合$X$上的作用。证明$\lim D$是固定点的集合，$\operatorname{colim} D$是轨道的集合。
:::
