---
title: Mathlib中的极限
---

本节阅读第5章在Mathlib中的极限内容。Mathlib把一个给定的极限（作为数据）与极限存在的事实（作为命题）区分开来。本节展示两者、类型上的极限，以及拉回方块。

## 锥与极限锥

本节的名称位于命名空间`CategoryTheory.Limits`中。形状为`J`、取值于`C`的图是一个函子`F : J ⥤ C`，锥（@def:lim-cone）是一种带有顶点和自然变换的结构。

```lean
structure Cone (F : J ⥤ C) where
  pt : C
  π : (Functor.const J).obj pt ⟶ F
```

顶点是`t.pt`，连接到`F.obj j`的边是`t.π.app j`。一个极限锥（@def:lim-limit）是一个具有万有性质的锥，而Mathlib将万有性质作为数据进行存储。

```lean
structure IsLimit (t : Cone F) where
  lift : ∀ s : Cone F, s.pt ⟶ t.pt
  fac : ∀ (s : Cone F) (j : J), lift s ≫ t.π.app j = s.π.app j := by cat_disch
  uniq : ∀ (s : Cone F) (m : s.pt ⟶ t.pt) (_ : ∀ j : J, m ≫ t.π.app j = s.π.app j), m = lift s := by
    cat_disch
```

一个项`h : IsLimit t`为每个锥`s`给出态射`h.lift s`，以及它关于边的交换性证明`fac`和唯一性证明`uniq`。由于`uniq`确定了`lift`，`IsLimit t`中的两个项相等，Mathlib有实例`Subsingleton (IsLimit t)`。终端对象也是如此：`IsTerminal T`是空图的极限，`IsTerminal.uniqueUpToIso`给出@prop:lim-terminal-unique的两个终端对象之间的同构。

## 命题`HasLimit`

极限的存在是一个命题。

::: definition def:ctml-has-limit (拥有极限)
对于函子`F : J ⥤ C`，命题`HasLimit F`说明存在`F`的极限锥。它的字段是`exists_limit : Nonempty (LimitCone F)`，其中`LimitCone F`是一个带有`IsLimit`项的锥。
:::

::: lean def:ctml-has-limit
:::

命题的证明不携带任何数据，所以对`HasLimit F`的证明不会告诉你取的是哪个极限。于是 Mathlib 用选择公理挑选一个：`getLimitCone F`就是`Classical.choice HasLimit.exists_limit`。所选锥的顶点是`limit F`，它的边是`limit.π F j`。从锥`c`到它的态射是`limit.lift F c : c.pt ⟶ limit F`。引理`limit.hom_ext`说，两个态射`f f' : X ⟶ limit F`在每一个`j`上都有`f ≫ limit.π F j = f' ≫ limit.π F j`时相等。这是@def:lim-limit的泛性质中的唯一性部分，以证明中使用的形式给出。@fig:ctml-limits把这两种形式并列展示。

::: figure fig:ctml-limits {fig=f6-ctml-limits width=0.95}
类型范畴中$X = \{0, 1\}$与$Y = \{0, 1, 2\}$乘积的`IsLimit`数据与`HasLimit`命题对照。左：对应锥$t$（顶点为$X \times Y$）的一个`IsLimit t`项。它给出每个锥$s$的提升，图中以顶点为$\{0, 1, 2, 3\}$、两边为$n \mapsto n \bmod 2$和$n \mapsto n \bmod 3$的锥为例。提升把$0, 1, 2, 3$送到$(0, 0), (1, 1), (0, 2), (1, 0)$，这是唯一与两边都交换的映射。右：对`HasLimit F`的证明不携带数据，`limit F`是由`Classical.choice`选出的锥的顶点。
:::

两种形式各有用途。明确命名其极限的构造（如下面的类型极限）给出`IsLimit`，并且可以计算。只需要某个极限存在的定理假设`HasLimit`，然后使用`limit F`、`limit.lift`和`limit.hom_ext`。一个范畴拥有某一规模的所有极限，由类`HasLimitsOfSize.{v₁, u₁} C`表示。它要求对每个`F : J ⥤ C`，只要`J : Type u₁`且态射在`Type v₁`中，就有`HasLimit F`。类`HasLimits C`是`J`及其态射都位于`C`的态射所在宇宙中的情形。

## 类型的极限

由@prop:lim-set可知，集合图的极限是其相容族的集合。Mathlib 为类型构建了这一极限。

::: proposition prop:ctml-types-limits (类型的极限)
设`J : Type v`是一个范畴，`F : J ⥤ Type (max v u)`是一个函子。锥`Types.limitCone F`的顶点是满足`x j : F.obj j`的族`x`的类型`F.sections`。这样的族对每个`f : j ⟶ j'`都满足`F.map f (x j) = x j'`。它的边是映射`x ↦ x j`。由`Types.limitConeIsLimit F`可知它是极限锥。
:::

::: proof
对于锥`s`及其顶点的一个元素`v`，提升把`v`映到族`j ↦ s.π.app j v`。由`s.π`的自然性，这族是相容的；由定义，提升与各边可交换。一个与各边可交换的态射`m`对每个`j`都满足`(m v) j = s.π.app j v`，所以`m`就是该提升。这是@prop:lim-set的证明，`Types.limitConeIsLimit`的定义由此得出。
:::

::: lean prop:ctml-types-limits
:::

宇宙`max v u`使形状`J`所处的宇宙层级比图示中类型的更低。同一文件中有一个实例，表明范畴`Type u`有所有极限，行`example : HasLimits (Type u) := inferInstance`对此作了验证。下面是三种类型的极限。

1. *乘积。* 对`X Y : Type u`，函子`pair X Y`的形状是有两个对象的离散范畴。一个截面是`X`中一个元素和`Y`中一个元素的组合，所以`(Types.limitCone (pair X Y)).pt`是`X`与`Y`的乘积。
2. *终对象类型。* 空图只有一个截面，即空族，所以它的极限是只有一个元素的类型，即`Type u`的终对象。
3. *拉回。* 对映射`f : X ⟶ Z`和`g : Y ⟶ Z`，余跨度的截面是满足$f(x) = z = g(y)$的三元组$(x, y, z)$，即@ex:lim-pullbacks的拉回。

## 拉回方块

对于拉回，Mathlib 也有一个关于已画出的方块的命题。

```lean
structure IsPullback {P X Y Z : C} (fst : P ⟶ X) (snd : P ⟶ Y) (f : X ⟶ Z) (g : Y ⟶ Z) : Prop
    extends CommSq fst snd f g where
  isLimit' : Nonempty (IsLimit (PullbackCone.mk _ _ w))
```

`IsPullback fst snd f g`断言，由`CommSq`可知方块可交换，并且它的锥是极限。字段`isLimit'`把数据`IsLimit`包装在`Nonempty`中，使`IsPullback`成为一个命题。这样的陈述可以传递和组合，例如在粘合引理（@prop:lim-pasting）中，而不必带上数据中的选择。

::: check chk:ctml-limits
1. `IsLimit t`、`HasLimit F`和`IsPullback fst snd f g`中哪些是命题？
2. 在类型范畴中，当`J`只有一个对象且只有恒等态射时，`Types.limitCone F`的顶点是什么？
3. 为什么`limit F`需要选择公理？
:::
