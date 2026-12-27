---
title: 捆绑范畴
---

本节在 Mathlib 中构建了群、环、模和空间的范畴。每个对象包含一个类型及其结构，每个态射则包装一个同态。本节随后展示了在证明中包装所带来的开销。

## 捆绑对象

Mathlib 中大部分关于群的陈述以「半捆绑」形式呈现：一个类型 `G` 及其实例 `[Group G]`，以及一个同态 `φ : G →* H`。一个范畴的对象是某类型中的项，因此群的范畴需要一个类型，其项为群。Mathlib 将每个群打包成一个结构。

```lean
structure GrpCat : Type (u + 1) where
  (carrier : Type u)
  [str : Group carrier]

structure GrpCat.Hom (A B : GrpCat.{u}) where
  hom' : A →* B
```

`str`外的方括号使群结构成为实例，因此 Lean 会自动找到它。对象`G : GrpCat`可以当作其载体类型来用；`GrpCat.of M`则把一个类型`M`和实例`[Group M]`一起打包。态射`f : G ⟶ H`是只有一个字段的结构：函数`f.hom`给出同态`G →* H`，而`GrpCat.ofHom φ`把同态`φ : M →* N`包成形如`GrpCat.of M ⟶ GrpCat.of N`的态射。

::: definition def:ctml-bundled (捆绑范畴)
设有一类“类型上的结构”，例如群、环或拓扑空间，并配有相应的同态。此类结构的**捆绑范畴**，以“把类型与该类的一个实例打包成的结构”为对象，以“包裹该类的一个同态的结构”为态射。
:::

::: lean def:ctml-bundled
:::

类型`GrpCat.{u}`位于`Type (u + 1)`中，其态射位于`Type u`中，所以`GrpCat`是一个大范畴，与`Type u`类似。对于任意类`c`，Mathlib 还有一个通用结构`Bundled c`，它包含类型`α`和实例`str : c α`。本节中的各个范畴都遵循这一模式，但各自使用自己的结构。@fig:ctml-bundled画出`GrpCat`的一个对象和一个态射。

::: figure fig:ctml-bundled {fig=f6-ctml-bundled width=0.95}
捆绑范畴`GrpCat`。左：对象`GrpCat.of (Multiplicative (ZMod 4))`，该结构包含模$4$的$4$个剩余类构成的类型，以及它上面的`Group`实例。右：从该对象到`GrpCat.of (Multiplicative (ZMod 2))`的态射，该结构包含按模$2$取余的同态。该同态把剩余类$0, 1, 2, 3$送到$0, 1, 0, 1$，并在所有$16$对上都保持运算。
:::

同样的模式给出了第 1 章和第 2 章中的范畴。

| 范畴 | 对象 | 态射的字段 |
| --- | --- | --- |
| `GrpCat` | 群 | `hom' : A →* B` |
| `AddCommGrpCat` | Abel群，用`+`表示 | `hom' : A →+ B` |
| `RingCat` | 环 | `hom' : R →+* S` |
| `ModuleCat R` | 一个环上的模 `R` | `hom' : M →ₗ[R] N` |
| `TopCat` | 拓扑空间 | `hom' : C(X, Y)` |

于是阿贝尔群构成范畴`AddCommGrpCat`，环构成范畴`RingCat`，拓扑空间构成范畴`TopCat`，其中连续映射`C(X, Y)`是空间之间的同态。下面是从字段`hom'`直接读出的三个事实。

```lean
example (G H : GrpCat) (f : G ⟶ H) : G →* H := f.hom
example (R S : RingCat) (f : R ⟶ S) : R →+* S := f.hom
example (X Y : TopCat) (f : X ⟶ Y) : Continuous f := f.hom.continuous
```

## 具体范畴与遗忘函子

这些范畴都是具体范畴（@def:fnt-concrete）：它们的对象有元素，态射是函数。Mathlib 用一个类来记录这一点。

```lean
class ConcreteCategory (C : Type u) [Category.{v} C]
    (FC : outParam <| C → C → Type*) {CC : outParam <| C → Type w}
    [outParam <| ∀ X Y, FunLike (FC X Y) (CC X) (CC Y)] where
  (hom : ∀ {X Y}, (X ⟶ Y) → FC X Y)
  (ofHom : ∀ {X Y}, FC X Y → (X ⟶ Y))
```

这个类的其余部分（下面从断层处接续）说明：`hom`和`ofHom`互为逆运算，并且`hom`把恒等映射和复合映射分别送到恒等映射与复合映射。这里，`FC X Y`是同态的类型，对群来说`X →* Y`，而`FunLike`说明同态可以作用于元素。实例`ConcreteCategory GrpCat (· →* ·)`把`hom f`取作`f.hom`。这样一来，遗忘函子对所有具体范畴都用同一个定义。

```lean
abbrev forget : C ⥤ Type w where
  obj X := ToType X
  map f := ↾f
```

对象`ToType X`是`X`中元素的类型，态射`↾f`是`f`的函数。因此，`forget GrpCat : GrpCat ⥤ Type u`将群映射到其载体，并将态射映射到其函数。相同的定义给出了`forget RingCat`和`forget TopCat`。

## 封装层的成本

对于群的态射`f : G ⟶ H`和`x y : G`，表达式`f x`经过三层传递。群`G`表示其载体，`f`表示同态`f.hom`，同态表示其函数。Lean 自动插入这三个转换，接下来的行检查`f`是否保持乘积。

```lean
example (G H : GrpCat) (f : G ⟶ H) (x y : G) : f (x * y) = f x * f y := by simp
example (G H : GrpCat) (f : G ⟶ H) (x y : G) : f (x * y) = f x * f y := map_mul f.hom x y
example (G H : GrpCat) (f : G ⟶ H) (x : G) : (forget GrpCat).map f x = f x := rfl
```

策略`simp`展开转换，并使用引理`map_mul`。第二个证明称`f.hom`本身，因为`map_mul`是关于同态的引理，而非关于`GrpCat`的态射。第三行表明遗忘函子不改变任何内容：它给出相同的函数。当一个非封装库中的引理遇到某个范畴的态射时，就会产生代价。该证明必须经过`f.hom`，或依靠`simp`来完成。同样，复合`f ≫ g`可应用为`(f ≫ g) x = g (f x)`，依据`simp`引理`comp_apply`，而该引理由字段`ConcreteCategory.comp_apply`证明。

::: check chk:ctml-bundled
1. `GrpCat.{2}`是什么类型？它的态射在哪个宇宙中？
2. 对于`RingCat`中的`f : R ⟶ S`，`f.hom`的类型是什么？
3. 对于一个环`R`，`(forget RingCat).obj (RingCat.of R)`给出什么？
:::
