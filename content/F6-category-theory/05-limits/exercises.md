---
title: 练习
---

::: exercise exr:lim-grp-terminal {level=1}
证明平凡群既是$\mathsf{Grp}$的初始对象，又是终端对象。找出$\mathsf{Ring}$的初始对象和终端对象，并证明它们不同构。
:::

::: exercise exr:lim-poset-product {level=1}
设$P$和$Q$是偏序集。在$P \times Q$上定义序：$(p, q) \le (p', q')$当且仅当$p \le p'$且$q \le q'$。证明$P \times Q$连同两个投影是$\mathsf{Pos}$中$P$和$Q$的积。当$P$和$Q$是全序时，它也是全序吗？
:::

::: exercise exr:lim-z-equalizer {level=1}
设$f, g \colon \mathbb{Z} \to \mathbb{Z}$为同态$f(n) = 4n$和$g(n) = 10n$。在$\mathsf{Ab}$中求它们的等化子和余等化子。证明两个同态$\mathbb{Z} \to \mathbb{Z}$的等化子总是$\{0\}$或$\mathbb{Z}$。
:::

::: exercise exr:lim-sets-two-three {level=1}
设$X$有$2$个元素，$Y$有$3$个元素。写出$X$和$Y$在$\mathsf{Set}$中的余积与积。对于一个有$4$个元素的集合$Z$，计算映射$X \sqcup Y \to Z$的个数，以及映射对$X \to Z$、$Y \to Z$的个数，并解释这两个数为何相等。
:::

::: exercise exr:lim-mono-kernel-pair {level=2}
设$f \colon X \to Y$是一个态射。证明$f$是单态射当且仅当以$1_X$、$1_X$为两边，以$f$、$f$为另两边的方块是拉回方块。在$\mathsf{Set}$中，当$f$不是单射时，描述$f$沿自身的拉回。
:::

::: exercise exr:lim-cring-coproduct {level=2}
设$A$和$B$为交换环。概要地说明，带有乘法$(a \otimes b)(a' \otimes b') = a a' \otimes b b'$和映射$a \mapsto a \otimes 1$、$b \mapsto 1 \otimes b$的$A \otimes_{\mathbb{Z}} B$，是$A$和$B$在$\mathsf{CRing}$中的余积。求$\mathbb{Z}[x]$和$\mathbb{Z}[y]$的余积，以及$\mathbb{Z}/2$和$\mathbb{Z}/3$的余积。
:::

::: exercise exr:lim-divisibility-lattice {level=2}
按整除关系给$\mathbb{N} = \{0, 1, 2, \dots\}$排序。证明这个偏序集是一个完备格。求所有素数构成的族的积与余积，以及空族的积与余积。
:::

::: exercise exr:lim-grp-coproduct {level=2}
设$U \colon \mathsf{Grp} \to \mathsf{Set}$为遗忘函子，$\iota_1, \iota_2 \colon \mathbb{Z} \to \mathbb{Z} \ast \mathbb{Z}$为一个余积的包含映射。证明由$U(\iota_1)$和$U(\iota_2)$给出的映射$U(\mathbb{Z}) \sqcup U(\mathbb{Z}) \to U(\mathbb{Z} \ast \mathbb{Z})$既不是单射也不是满射。因此$U$不保持二元余积。
:::

::: exercise exr:lim-wedge-pushout {level=2}
设$X$和$Y$是空间，$x_0$和$y_0$分别是其中的点。证明带$X \sqcup Y$的商拓扑的楔和$X \vee Y$，是$\mathsf{Top}$中映射$\{\ast\} \to X$和$\{\ast\} \to Y$（像分别为$x_0$和$y_0$）的推出。使用不相交并和商空间的万有性质。
:::

::: exercise exr:lim-colimits-construction {level=3}
证明@thm:lim-products-equalizers的对偶：如果范畴具有所有由集合索引的族的余积和所有余等化子，那么它是余完备的。写出两个态射$\coprod_{u \colon i \to j} D(i) \to \coprod_i D(i)$，并验证它们余等化子的万有性质。对于$\mathsf{Set}$，将其结果与@prop:lim-set进行比较。
:::

::: exercise exr:lim-hom-colimits {level=3}
设$\mathcal{C}$是局部小的，$X$是一个对象，$(S, s)$是图$D \colon J \to \mathcal{C}$的余极限。证明映射$h \mapsto (h \circ s_i)_i$是从$\operatorname{Hom}(S, X)$到$\lim_i \operatorname{Hom}(D(i), X)$的双射。推出$\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$把$\mathcal{C}$中的余极限变为$\mathsf{Set}$中的极限。这对群的余等化子意味着什么？
:::

::: exercise exr:lim-pushout-pasting {level=3}
陈述并证明推出的粘贴引理（pushout pasting lemma），它是@prop:lim-pasting的对偶。设$A \to B$、$A \to C$和$C \to E$为空间上的映射。利用该引理，证明将$B$沿$A$粘接到$C$，然后将结果沿$C$粘接到$E$，所得空间与将$B$沿$A$粘接到$E$所得空间相同。
:::

::: exercise exr:lim-filtered-groups {level=3}
设$J$小且滤过，设$D \colon J \to \mathsf{Grp}$是一个图。设$S$为底层集合的余极限，如@prop:lim-filtered-set所述。

1. 证明对于任意$u \colon i \to k$和$v \colon j \to k$，$[i, x] \cdot [j, y] = [k, D(u)(x) \, D(v)(y)]$在$S$上构成一个良定义的群运算。
2. 证明在此运算下，$S$是$D$在$\mathsf{Grp}$中的余极限，并且遗忘函子创造滤过余极限。
3. 用第2问证明阿贝尔群链的并是阿贝尔群。举例说明有限群链的并不一定是有限群。
:::

::: exercise exr:lim-fields-square {level=3}
设$\mathbb{F}_4$是含$4$个元素的域。证明在域的范畴中，不存在$\mathbb{F}_4$与自身的积。计算同态$\mathbb{F}_4 \to \mathbb{F}_4$的个数，并把从$\mathbb{F}_4$到积的同态与到两个因子的同态对作比较。为什么@prop:lim-fields的论证在这里不适用？
:::

::: exercise exr:lim-kan {level=4 source=kan1958}
Kan 通过对角函子 $\Delta \colon \mathcal{C} \to [J, \mathcal{C}]$ 描述了极限，该函子将 $T$ 映射到常值函子 $\Delta T$。

1. 证明$\Delta$是一个函子，且以$T$为顶点、对$D$构成的锥是$\Delta T \Rightarrow D$的自然变换。
2. 假设每个形状为$J$的图$D$都有极限。证明$D \mapsto \lim D$可延拓为函子$[J, \mathcal{C}] \to \mathcal{C}$，且双射$\operatorname{Hom}(T, \lim D) \cong \operatorname{Hom}(\Delta T, D)$关于$T$和$D$都是自然的。
3. 描述第2问中的函子：当$J$是有两个对象的离散范畴时，以及当$J$是平行对且$\mathcal{C} = \mathsf{Set}$时。

第六章把这个双射称为伴随：极限函子是$\Delta$的右伴随。
:::

::: exercise exr:lim-compactly-generated {level=4 source=riehl2016}
称空间 $X$ 为紧生成的，当且仅当一个子集 $A \subseteq X$ 是闭集，当且仅当对每个从紧 Hausdorff 空间 $K$ 出发的连续映射 $u \colon K \to X$，其像 $u^{-1}(A)$ 是闭集。令 $\mathsf{CG}$ 为 $\mathsf{Top}$ 的所有此类空间构成的满子范畴。概要如下：

1. 证明：在$\mathsf{Top}$中，图的余极限若由紧生成空间组成，则仍是紧生成的。因此$\mathsf{CG}$是余完备的，其余极限取的正是$\mathsf{Top}$中的余极限。
2. 对于一个空间$X$，设$kX$为集合$X$，其闭集为$A$，使得每一个$u^{-1}(A)$都是闭集。证明$kX$是紧致生成的，恒等映射$kX \to X$是连续的，且从紧致生成空间到$X$的每一个连续映射都是连续地映入$kX$。
3. 推出$\mathsf{CG}$是完备的，其中$D$的极限等于把$k$作用于$D$在$\mathsf{Top}$中的极限所得的结果。
:::

::: exercise exr:lim-coeq-compute {level=2 compute=true}
设$f, g \colon \{0, \dots, 4\} \to \{0, \dots, 7\}$由表$f = (0, 1, 2, 3, 4)$和表$g = (1, 2, 0, 5, 6)$给出。

1. 手算$f$和$g$的余等化子：列出等价类。运行`Coequalizer(8, f, g)`并作比较，如测试`TestCoequalizerFiveToEight`所做的那样。
2. 设$A = \{0, 1\}$、$B = \{0\}$、$C = \{0, 1, 2\}$，且$f = (0, 0)$、$g = (0, 2)$。手算$f$和$g$的推出，并与`Pushout(1, 3, f, g)`比较。
3. 将第1部分中的$g$修改，使得余合并恰好有$3$个类，并用程序验证之。
:::

::: exercise exr:lim-lean-terminal {level=2 lean=true}
在 Mathlib 中，`IsTerminal T`指出 `T`是终对象。对于 `hT : IsTerminal T`，态射 `hT.from X : X ⟶ T`是到 `T`的态射，而 `hT.hom_ext f g`证明了两个态射 `f g : X ⟶ T`相等。证明终对象的 @prop:lim-terminal-unique，使用这两个名称：

```lean
import Mathlib.CategoryTheory.Limits.Shapes.IsTerminal
open CategoryTheory Limits

example {C : Type*} [Category C] {T T' : C} (hT : IsTerminal T) (hT' : IsTerminal T') : T ≅ T' where
  hom := sorry
  inv := sorry
  hom_inv_id := sorry
  inv_hom_id := sorry
```

然后找出只用`IsTerminal.uniqueUpToIso`的一行证明。
:::

::: lean exr:lim-lean-terminal
:::

## 讨论

- 群、环和空间的积在前几册中已经定义过三次。向朋友解释@def:lim-product增加了什么，又没有告诉我们什么：它没有说积存在，也没有说它的元素是什么。
- 同态的核是等化子，商群是余等化子。A3 和 G1 中还有哪些构造是极限或余极限？它们对应什么形状？
- 为什么交换环范畴有所有极限，而域范畴的极限却这么少？讨论域做不到而环能做到的事情。
- 遗忘函子$\mathsf{Top} \to \mathsf{Set}$保持所有极限和余极限，但不创造任何极限或余极限。讨论这说明一个空间在多大程度上由它的点集决定。
- 小项目：用包`finlim`找出一个有限集的平行对图，使其极限和余极限都只有一个元素。然后找出一个极限为空、余极限只有一个元素的图。
