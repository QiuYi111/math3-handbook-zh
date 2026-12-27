---
title: 阅读图书馆
---

本节梳理文件夹`Mathlib/CategoryTheory`，给出其中第 8 到第 12 章的名称，并说明如何查找名称。最后指出 Mathlib 与本书选择不同的地方。

## 文件夹

在本书所用的固定版本处，文件夹`Mathlib/CategoryTheory`包含$1140$个 Lean 文件。其中$57$个在顶层，包括`Iso.lean`、`NatTrans.lean`、`Equivalence.lean`和`Yoneda.lean`，其余文件分布在$60$个文件夹中。@fig:ctml-folders显示了最大的几个文件夹。一个简短的脚本统计了每个文件夹的文件数。

```python
import os
from collections import Counter

root = "Mathlib/CategoryTheory"
count = Counter()
for folder, _, files in os.walk(root):
    top = os.path.relpath(folder, root).split(os.sep)[0]
    count[top] += sum(f.endswith(".lean") for f in files)
for name, n in count.most_common(15):
    print(n, name)
```

条目`"."`汇总了顶层的$57$个文件，其余每个条目是一个文件夹，包含其子文件夹中的文件。脚本输出顶层和最大的$14$个文件夹。

::: figure fig:ctml-folders {fig=f6-ctml-folders width=0.95}
在本书所用的固定版本处，按 Lean 文件数（含子文件夹）排出的 Mathlib/CategoryTheory 前$14$大文件夹。Limits 有$214$个文件，Sites 有$119$个，Monoidal 有$100$个。彩色条标出包含第 1、2、5、6、7、9、10、11、12 章定义的文件夹。这$14$个文件夹合计包含$1140$个文件中的$827$个。
:::

第8到第12章的章节名称在这些文件夹里。

- *单子*（第 8 章）在`Monad`中：结构`Monad`及其单位`Monad.η`和乘法`Monad.μ`，代数`Monad.Algebra`，范畴`Kleisli`，以及伴随对应的单子`Adjunction.toMonad`。
- *阿贝尔范畴*（第 9 章）在`Preadditive`和`Abelian`中：类`Preadditive`和`Abelian`，以及`Limits`中的`Limits.kernel`和`Limits.cokernel`。
- *幺半与闭范畴*（第10章）位于`Monoidal`：类`MonoidalCategory`、类`BraidedCategory`，以及子文件夹`Monoidal/Closed`中；该文件夹有$14$个文件，包含类`MonoidalClosed`和内部 hom 函子`ihom`。顶层没有文件夹`Closed`。笛卡尔闭范畴是带有`MonoidalClosed`的`CartesianMonoidalCategory`。
- *Kan 扩张*（第11章）位于`Functor/KanExtension`，共有$13$个文件：`Functor.LeftExtension`、`Functor.IsLeftKanExtension`和伴随`Functor.lanAdjunction`。
- *层*（第12章）位于`Sites`，用于带有`GrothendieckTopology`的范畴上的层；也位于`Mathlib/Topology/Sheaves`，共有$30$个文件，用于空间上的层：`TopCat.Sheaf`和`TopCat.Presheaf.stalk`。

## 找一个名字

命令`#check`打印名称的类型，包括其隐式参数。在名称前加`@`，它会将陈述作为一个 ∀-公式打印，并使用新的宇宙名称`u_1`和`u_2`。

```lean
#check @Category.assoc
```

Lean 用公理的陈述作答：对对象`W X Y Z`和态射`f`、`g`、`h`，有等式`(f ≫ g) ≫ h = f ≫ g ≫ h`。策略`exact?`在库中搜索能闭合目标的项，并将它打印出来。取上下文中的目标`m ≤ n`和预序 ℕ 的态射`f : m ⟶ n`。于是它找到@prop:ctml-preorder-thin的一个证明，例如`leOfHom f`，也可能打印别名`f.le`。

名字遵循规则，因此常常可以猜出。定理以其陈述命名，使用小写字母和下划线：`Functor.map_comp`说明`map`保持`comp`，而`limit.hom_ext`是到`limit F`的态射的外延性。结构或类用大写字母命名，例如`IsLimit`或`HasLimit`。以`_assoc`结尾的名字来自`@[reassoc]`。含有`Iso`的名字涉及同构`X ≅ Y`，即 Mathlib 中@def:cat-isomorphism的结构。

## 数学库与本书的不同之处

1. *Hom 集生活在一个宇宙中。* 本书要求局部小范畴，其中每个$\operatorname{Hom}(X, Y)$是一个集合。Mathlib 要求每个`X ⟶ Y`生活在一个宇宙`Type v`中，该宇宙随范畴固定。本书中的集合变成`Type v`类型，而类`LocallySmall.{w}`比较一个范畴与另一个宇宙。
2. *类型间的态射是包装的。* `Type u`的态射是包裹函数的结构`TypeCat.Hom`中的项，由`↾f`构造，而不是函数本身（@sec:ctml-categories）。
3. *对象是打包的。* 本书的$\mathsf{Grp}$以群为对象。在 Mathlib 中，其对象是类型`GrpCat`的结构，其态射包装同态，而转向未打包库的途径经过`GrpCat.of`、`f.hom`和`GrpCat.ofHom`（@sec:ctml-bundled）。
4. 复合按照箭头的顺序进行。这本书的$g \circ f$是`f ≫ g`，这本书的$G \circ F$对于函子是`F ⋙ G`。
5. 存在性与数据是分开的。书中说“一个极限”，然后又提到“该极限”，它在唯一同构的意义下是唯一的。Mathlib将命题`HasLimit F`与数据`IsLimit`区分开来，而`limit F`是一个选择（@sec:ctml-limits）。

这些改动都不改变本书的定理。它们改变陈述的写法，并使 Lean 中的证明能处理本书隐含的宇宙、包装结构和选择。

::: check chk:ctml-library
1. 在书的锚定版本（pin）中，第8章的定义位于哪个文件夹？该文件夹有多少个文件（包括子文件夹）？
2. `#check @Functor.map_comp`会打印什么内容？
3. 本书中对群$X$和$Y$的$\operatorname{Hom}(X, Y)$，在 Mathlib 中如何表示？
:::
