---
title: 函子、自然变换与自动化
---

本节在Lean中书写函子与自然变换。它们的公理是态射的等式，Mathlib用自动化证明了其中大部分。本节展示实现这一点所用的策略、它所使用的`simp`引理，以及属性`reassoc`。

## 函子

一个函子（@def:fnt-functor）是一种结构。

```lean
structure Functor (C : Type u₁) [Category.{v₁} C] (D : Type u₂) [Category.{v₂} D] :
    Type max v₁ v₂ u₁ u₂ where
  obj : C → D
  map : ∀ {X Y : C}, (X ⟶ Y) → ((obj X) ⟶ (obj Y))
  map_id : ∀ X : C, map (𝟙 X) = 𝟙 (obj X) := by cat_disch
  map_comp : ∀ {X Y Z : C} (f : X ⟶ Y) (g : Y ⟶ Z), map (f ≫ g) = map f ≫ map g := by cat_disch
```

函子的类型写作`C ⥤ D`。本书中的$F(X)$和$F(f)$对应`F.obj X`和`F.map f`，复合$G \circ F$对应`F ⋙ G`，同样按箭头的顺序，而`𝟭 C`是恒等函子。这里有三个函子。

1. *可选。* 类型`Option X`向`X`添加一个新元素`none`，`Option.map f`把`f`应用到其余元素上。只需给出数据：
   ```lean
   def optionF : Type u ⥤ Type u where
     obj X := Option X
     map f := ↾(Option.map f)
   ```
   `map_id`和`map_comp`这两个字段被省略了，因此Lean通过`cat_disch`来证明它们。Mathlib拥有与`ofTypeFunctor Option`相同的函子，其对这两个字段的证明是手动完成的。
2. *后继。* 映射$n \mapsto n + 1$在$\mathbb{N}$上是单调的，因此它是前序范畴的函子`ℕ ⥤ ℕ`。@sec:ctml-project通过`Monotone.functor`来构造它。
3. *遗忘。* @sec:ctml-bundled上的函子`forget GrpCat : GrpCat ⥤ Type u`把群映射到它的载体。

## 自然变换

一个自然变换（@def:fnt-natural）也是一种结构。

```lean
structure NatTrans (F G : C ⥤ D) : Type max u₁ v₂ where
  app (X : C) : F.obj X ⟶ G.obj X
  naturality ⦃X Y : C⦄ (f : X ⟶ Y) : F.map f ≫ app Y = app X ≫ G.map f := by cat_disch
```

函子范畴`C ⥤ D`是一个范畴，其态射`F ⟶ G`是自然变换。分量$\alpha_X$是`α.app X`。自然性方块有默认证明`cat_disch`，因此如果自然性是显而易见的，变换只需给出其分量。设`f : X ⟶ Y`是`C`中的态射。常值函子`(Functor.const J).obj X`和`(Functor.const J).obj Y`把`J`的每个对象分别映射到`X`和`Y`，并把每个态射映射为恒等态射。态射`f`给出它们之间的变换，每个分量为`f`。

```lean
def constNat {C : Type*} [Category C] {X Y : C} (f : X ⟶ Y) (J : Type*) [Category J] :
    (Functor.const J).obj X ⟶ (Functor.const J).obj Y where
  app _ := f
```

自然性方块写作`𝟙 X ≫ f = f ≫ 𝟙 Y`，并由`cat_disch`证明。另外两个例子是函子的恒等变换`𝟙 F`和映射`X → Option X`，后者是从`𝟭 (Type u)`到`optionF`的变换。两个自然变换相等当且仅当它们的分量相等。对于函子范畴中的态射`F ⟶ G`，带属性`@[ext]`的引理`NatTrans.ext'`使这成为策略`ext`的规则。

```lean
example {C D : Type*} [Category C] [Category D] {F G : C ⥤ D} (a b : F ⟶ G)
    (h : ∀ X, a.app X = b.app X) : a = b := by
  ext X
  exact h X
```

## 自动化

策略`cat_disch`证明范畴论中的简单等式。在本版所用的版本中，它默认运行`aesop_cat`：这是策略`aesop`用一组范畴规则进行的搜索，其中应用了`simp`和扩展性引理。当选项`mathlib.tactic.category.grind`开启时，它改用策略`grind`，而Mathlib中的$9$个文件会开启该选项。早期版本的Mathlib在默认证明中写入`aesop_cat`，该策略至今仍存在。

`simp`引理承担了大部分工作。其中一些就是公理本身：`Category.id_comp`、`Category.comp_id`和`Category.assoc`。最后一条把`(f ≫ g) ≫ h`改写为`f ≫ g ≫ h`，因此`simp`把所有括号移到右边。函子公理`Functor.map_id`和`Functor.map_comp`也是`simp`引理，还有`Functor.comp_map`，它说明`(F ⋙ G).map f = G.map (F.map f)`。有了它们，`simp`就能证明复合函子保持复合。

```lean
example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    {X Y Z : C} (f : X ⟶ Y) (g : Y ⟶ Z) :
    (F ⋙ G).map (f ≫ g) = (F ⋙ G).map f ≫ (F ⋙ G).map g := by simp
```

策略`simp`把所有括号移到右边。因此，等式`f ≫ g = h ≫ k`不再能在更长的复合`f ≫ g ≫ l`中匹配，也就是`f ≫ (g ≫ l)`。属性`@[reassoc]`修复了这个问题。对于结论为`f ≫ g = h ≫ k`的引理`square`，它添加第二个引理`square_assoc`：
```lean
square_assoc : ∀ {Z'} (l : Z ⟶ Z'), f ≫ g ≫ l = h ≫ k ≫ l
```
这个新引理说明同一个方块在末尾多了一个箭头，括号方式正是`simp`所产生的。Mathlib用这种方式给自然性方块打标签，因此除了`NatTrans.naturality`之外还有`NatTrans.naturality_assoc`。@fig:ctml-reassoc画出一个方块及其`reassoc`形式，并在有限集的映射上检查两者。

::: figure fig:ctml-reassoc {fig=f6-ctml-reassoc width=0.95}
一个等式及其`reassoc`形式，在有限集的映射上检查。左：方块`f ≫ g = h ≫ k`，顶点为$W = \{0, 1, 2, 3\}$、$X = \{0, 1\}$、$Y = \{0, \dots, 9\}$和$Z = \{0, 1, 2\}$。映射为$f(w) = w \bmod 2$、$g(x) = 2x$、$h(w) = 3w$和$k(y) = 2 (y \bmod 2)$，两条路径都把$0, 1, 2, 3$送到$0, 2, 0, 2$。右：引理`square_assoc`在方块后添加映射$l \colon Z \to \{0, 1\}$，其中$l(0) = 0$且$l(1) = l(2) = 1$。两条路径再接上$l$后，都把$0, 1, 2, 3$送到$0, 1, 0, 1$。
:::

该引理`square_assoc`适用于`f ≫ g ≫ l`，因为`simp`保持原状，将其改写为`h ≫ k ≫ l`。若没有它，证明就必须手动重新括号化复合表达式。

::: check chk:ctml-automation
1. 在Lean的记法中，先应用`G`再应用`F`的复合函子是什么？
2. `@[reassoc]`为`foo : f ≫ g = h`添加了哪个引理？
3. 为什么自然性方块`constNat`对每个`f`都成立？
:::
