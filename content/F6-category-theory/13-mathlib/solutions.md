---
title: 答案与解法
---

## 自我检测

::: answer chk:ctml-categories
1. 第一层是态射的层面，因此是`X ⟶ Y : Type 2`和`C : Type 3`。
2. `g ≫ h ≫ k` 表示 `g ≫ (h ≫ k)`，由结合律，$(k \circ h) \circ g$ 等于 $k \circ (h \circ g)$。
3. 它证明了`3 ≤ 5`。
:::

::: answer chk:ctml-bundled
1. `GrpCat.{2} : Type 3`，其态射存在于`Type 2`中。
2. `f.hom : R →+* S`，一个环同态。
3. 类型 `R` 本身。等式 `(forget RingCat).obj (RingCat.of R) = R` 由 `rfl` 成立。
:::

::: answer chk:ctml-automation
1. `G ⋙ F`，这本书的$F \circ G$。
2. `foo_assoc : ∀ {Z'} (l : Z ⟶ Z'), f ≫ g ≫ l = h ≫ l`.
3. 两个常值函子都将`J`中的每个态射映为恒等态射，因此该矩形可写为`𝟙 X ≫ f = f ≫ 𝟙 Y`。两边均等于`f`，由`Category.id_comp`和`Category.comp_id`得出。
:::

::: answer chk:ctml-limits
1. `HasLimit F`和`IsPullback fst snd f g`是命题。`IsLimit t`是一种数据，最多包含一个元素。
2. 一个节是 `F.obj j` 中的一个元素 `x j`，唯一条件是 `F.map (𝟙 j) (x j) = x j`，该条件始终成立。因此，顶点是一个 `F.obj j` 的拷贝。
3. `HasLimit F` 的证明只是说明存在一个极限锥。要具体命名一个极限锥，Lean 必须从 `Nonempty (LimitCone F)` 中取出一个元素，而这需要 `Classical.choice`。
:::

::: answer chk:ctml-adjunctions
1. `(𝟭 (Type u)).obj α ⟶ (GrpCat.free ⋙ forget GrpCat).obj α`。展开后，这是从 `α` 到 `FreeGroup α` 的类型态射，它把 `a` 送到生成元 `FreeGroup.of a`。
2. `(yoneda.obj X').obj (op X)` 是 `unop (op X) ⟶ X'`，即 `X ⟶ X'`。
3. 假设 `LocallySmall.{w} D`。本书的范畴按定义是局部小的。在 Mathlib 中，`D` 的态射可能位于比 `Type w` 更大的宇宙中，所以必须写出这个假设。
:::

::: answer chk:ctml-library
1. 在`Monad`文件夹里，有$12$个文件。
2. 它打印方程`F.map (f ≫ g) = F.map f ≫ F.map g`。这里`F : C ⥤ D`是一个函子，`f : X ⟶ Y`和`g : Y ⟶ Z`是`C`的态射。
3. 作为类型 `X ⟶ Y` 的 `X Y : GrpCat`。它的项是类型 `GrpCat.Hom X Y` 的结构，这些结构包着一个同态 `X →* Y`。
:::

::: answer chk:ctml-project
1. 在 $j = 5$ 处，态射是 $4 \to 5$，因为 $2 \lfloor 5/2 \rfloor = 4$。在 $j = 6$ 处，是 $6$ 的恒等态射。
2. 是的。设 $o(i) = 2i + 1$。则 $\lfloor j/2 \rfloor \le i$ 当且仅当 $j < 2i + 2$，即当且仅当 $j \le 2i + 1$。所以 `half` 的上伴随是 $o$，且它既是上伴随也是下伴随。
3. 每个三角恒等式将一个序范畴中源与目标相同的两个态射相等，且这些态射的类型至多包含一个元素，由实例`Preorder.subsingleton_hom`可知。
:::

## 练习题

::: solution exr:ctml-assoc-check
隐式参数是对象类型 `obj` 和对象 `W`、`X`、`Y` 和 `Z`。实例参数是 `self : Category.{u_1, u_2} obj`，显式参数是 `f`、`g` 和 `h`。宇宙层级 `u_2` 属于对象，因为 `obj : Type u_2`；而 `u_1` 属于态射。用本书的记号，该等式写为 $h \circ (g \circ f) = (h \circ g) \circ f$。
:::

::: solution exr:ctml-preorder-instance
对 $\{0, 1, 2\}$ 中的每一对 $i \le j$，都有一个态射 `i ⟶ j`。所以有 $3$ 个恒等态射，再加上 $3$ 个，共 $6$ 个。该态射是 `homOfLE (by decide) : (0 : Fin 3) ⟶ 2`。若有态射 `f : (2 : Fin 3) ⟶ 0`，会得到 `leOfHom f : 2 ≤ 0`，这是不成立的。对 $\{a, b\}$ 的子集 $A \subseteq B$，每个元素要么不在两个集合中，要么只在 $B$ 中，要么同时在两个集合中，所以共有 $3^2 = 9$ 个态射。
:::

::: solution exr:ctml-op-op
项 `op (op X)` 的类型是 `Cᵒᵖᵒᵖ`，而 `X` 的类型是 `C`。在 Lean 中，等式比较两个同一类型的项，所以这个陈述在任何证明之前就被拒绝了。函子 `opOp C : C ⥤ Cᵒᵖᵒᵖ` 把 `X` 送到 `op (op X)`，把 `f` 送到 `f.op.op`，而 `opOpEquivalence C : Cᵒᵖᵒᵖ ≌ C` 说明这两个范畴等价。在 `αᵒᵖ` 中，态射 `op a ⟶ op b` 就是 `α` 中从 `b ⟶ a` 出发的态射，所以它存在当且仅当 `b ≤ a`：这就是逆序构成的范畴。
:::

::: solution exr:ctml-forget-grp
对象是 `G` 的载体，是一个有 $4$ 个元素的类型；态射是把余数 $0, 1, 2, 3$ 送到 $0, 1, 0, 1$ 的函数。如果两个态射 `f f' : G ⟶ H` 的函数相同，则由同态的扩张性，`f.hom = f'.hom`，又因 `GrpCat.ofHom` 可以撤销 `hom`，所以 `f = f'`。因此该函子是忠实的。取值为 `ZMod 2` 的 $1$ 的常值函数不是同态，因为同态把恒等元 $0$ 送到恒等元 $0$。
:::

::: solution exr:ctml-double-direct
```lean
def double2 : ℕ ⥤ ℕ where
  obj n := 2 * n
  map {m n} f := homOfLE (show 2 * m ≤ 2 * n by have := leOfHom f; omega)
```
对于 `f : m ⟶ n`，`leOfHom f` 证明 `m ≤ n`，tactic `omega` 证明 `2 * m ≤ 2 * n`，而 `homOfLE` 把它转成态射。字段 `map_id` 和 `map_comp` 是偏序 ℕ 中源和目标相同的态射之间的等式。由 @prop:ctml-preorder-thin，这些态射相等，而 `cat_disch` 证明了这一点。
:::

::: solution exr:ctml-iso-epi
```lean
example {C : Type*} [Category C] {X Y : C} (f : X ⟶ Y) [IsIso f] : Epi f :=
  ⟨fun g h w => by simpa using congrArg (inv f ≫ ·) w⟩
```
由`w : f ≫ g = f ≫ h`，在左侧复合`inv f`得`inv f ≫ f ≫ g = inv f ≫ f ≫ h`。`simp`引理`IsIso.inv_hom_id_assoc`消去`inv f ≫ f`，得到`g = h`。Mathlib 也将其作为实例，因此`inferInstance`也能证明它。
:::

::: solution exr:ctml-const-nat
两个自然变换的分量都相等时，这两个自然变换相等。`constNat (𝟙 X) J` 和 `𝟙 _` 的分量都是 `𝟙 X`。`constNat (f ≫ g) J` 和 `constNat f J ≫ constNat g J` 的分量都是 `f ≫ g`。所以 `ext` 同时证明了这两个等式。它们是函子 `C ⥤ (J ⥤ C)` 的两条公理；该函子把 `X` 送到 `X` 处的常值函子，把 `f` 送到 `constNat f J`。这就是 Mathlib 中的函子 `Functor.const J`，而 `constNat` 的定义已经用到了它的对象。
:::

::: solution exr:ctml-map-comp
```lean
example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    {X Y Z : C} (f : X ⟶ Y) (g : Y ⟶ Z) :
    (F ⋙ G).map (f ≫ g) = (F ⋙ G).map f ≫ (F ⋙ G).map g := by
  simp only [Functor.comp_map, Functor.map_comp]
```
书中符号表示：$(G \circ F)(g \circ f) = G(F(g \circ f)) = G(F(g) \circ F(f)) = G(F(g)) \circ G(F(f)) = (G \circ F)(g) \circ (G \circ F)(f)$。
:::

::: solution exr:ctml-reassoc-read
把 `F.map f ≫ α.app Y = α.app X ≫ G.map f` 的两边在右侧与 `h` 复合，再用 `Category.assoc` 把括号移到右边。一个 `simp` 范式中的项含有 `F.map f ≫ (α.app Y ≫ h)`，其中 `F.map f ≫ α.app Y` 不是它的子项。所以普通的方块匹配不上，而 `_assoc` 形式可以匹配。关于 $W$：路径 $f, g, l$ 把 $0, 1, 2, 3$ 经 $0, 1, 0, 1$ 和 $0, 2, 0, 2$ 送到 $0, 1, 0, 1$。路径 $h, k, l$ 把它们经 $0, 3, 6, 9$ 和 $0, 2, 0, 2$ 送到 $0, 1, 0, 1$。
:::

::: solution exr:ctml-floor
下取整 $\lfloor x \rfloor$ 是不超过 $x$ 的最大整数。若 $n \le \lfloor x \rfloor$，则 $n \le \lfloor x \rfloor \le x$。若 $n \le x$，则 $n$ 是不超过 $x$ 的整数，所以 $n \le \lfloor x \rfloor$。在 Mathlib 中，这表示为 `Int.gc_coe_floor`，伴随关系是 `(Int.gc_coe_floor (α := ℚ)).adjunction`。在 $n$ 处的单位是 $n \le \lfloor n \rfloor = n$，它是恒等态射，所以是同构。在 $x$ 处的余单位是 $\lfloor x \rfloor \le x$，它当且仅当 $x$ 是整数时是同构。下取整不是包含映射的左伴随：$\lfloor 1/2 \rfloor \le 0$，而 $1/2 \not\le 0$。上取整是。
:::

::: solution exr:ctml-product-types
`pair X Y` 的形状是两个对象上的离散范畴，对象是 `left` 和 `right`，只有恒等态射。截面由两个元素组成：`left` 处的一个 `X` 的元素，和 `right` 处的一个 `Y` 的元素；对恒等态射，兼容条件成立。这个双射把截面 `x` 送到它两个元素组成的对，并把一对元素送回截面。在这个双射下，锥的两条边就是两个投影，而边为 `a` 和 `b` 的锥的提升把 `w` 送到对 $(a(w), b(w))$。
:::

::: solution exr:ctml-right-triangle
用 $U$ 表示 `forget GrpCat`。恒等式写成 $U(\varepsilon_G) \circ \eta_{UG} = 1_{UG}$，在 Lean 中为：
```lean
example (G : GrpCat.{u}) :
    GrpCat.adj.unit.app ((forget GrpCat).obj G) ≫ (forget GrpCat).map (GrpCat.adj.counit.app G)
      = 𝟙 _ :=
  GrpCat.adj.right_triangle_components G
```
在元素上：$\eta_{UG}$ 把 $g$ 送到 $G$ 上自由群中长度为 $1$ 的词 $g$；$\varepsilon_G$ 则把 $G$ 中一个词的字母乘起来。所以它把这个词送回 $g$。复合是载体上的恒等映射。
:::

::: solution exr:ctml-terminal-iso
同构是`IsTerminal.uniqueUpToIso h h' : T ≅ T'`。若`e e' : T ≅ T'`是两个同构，则由`h'.hom_ext`得`e.hom = e'.hom`，因为这两个同构都是到`T'`的态射，而两个同构若有相同的`hom`，就相等。在`Type 0`中，类型`Unit`和`Fin 1`各有一个元素，因此每个类型都恰好有一个到它的映射，同构把其中一个元素送到另一个元素。
:::

::: solution exr:ctml-yoneda
对于`F = yoneda.obj X'`，定理给出`(yoneda.obj X ⟶ yoneda.obj X') ≃ (X ⟶ X')`。该映射是`η ↦ η.app (op X) (𝟙 X)`，满足`𝟙 X : unop (op X) ⟶ X`。对于`Fin 3`，其中`X = 1`且`X' = 2`，右边`1 ⟶ 2`只有一个元素。在左边，自然变换在`op W`的每一处都有一个分量，即从`W ⟶ 1`到`W ⟶ 2`的映射。当`W ≤ 1`时，两种类型各只有一个元素；当`W = 2`时，第一个类型是空集，所以恰好只有一个变换。两边都只有一个元素。
:::

::: solution exr:ctml-design
实例`[Group G]`是半捆绑的：载体`G`是一个参数，运算存在于实例中。对象`G : GrpCat`是捆绑的：一个项同时包含载体和实例。类型`G →* H`是一个捆绑的态射：一个结构同时包含函数及其证明该函数保持运算的性质。捆绑态射的复合构成一个新的结构`g.comp f`，并附带其证明，因此无需通过类搜索来证明$g \circ f$是同态。线性映射`M →ₗ[R] N`在加法下构成阿贝尔群，因此`ModuleCat R`的同态类型携带了第九章预加法范畴所需的结构。一个范畴的对象是某类型的项，而半捆绑群由两个部分组成——一个类型和一个实例，因此群范畴需要采用捆绑形式。
:::

::: solution exr:ctml-gaft
在本书的证明中，逗号范畴$(X \downarrow G)$在 Mathlib 中是`StructuredArrow X G`，其完备性来自`D`的极限，而`G`保持这些极限。第二步，由解集和积构造弱初始对象，对应`has_weakly_initial_of_weakly_initial_set_and_hasProducts`。第三步和第四步，由所有自同态的联合等化子构造初始对象，对应`hasInitial_of_weakly_initial_and_hasWideEqualizers`。每个逗号范畴的初始对象就是一个万有箭头，`isRightAdjointOfStructuredArrowInitials`把这些初始对象变成左伴随。宽等化子以弱初始对象的自同态为索引，而`HasLimitsOfSize.{w, w} D`只给出形状在`Type w`中的图表的极限。因此证明要求这些自同态构成类型`Type w`，而`LocallySmall.{w} D`正是为此提供的。本书在第一步用了同样的假设，那里逗号范畴是完备且局部小的，因为它的范畴按定义是局部小的。
:::

::: solution exr:ctml-compute
在书签处，脚本在`Limits`和$12$子文件夹的顶层打印$42$个文件。最多的是`Shapes`，有$75$个文件；`Preserves`有$32$个，`Types`有$18$个；总数加起来是$214$。文件夹`Mathlib/Algebra/Category`有$154$个文件，其中最大的子文件夹是`ModuleCat`，有$76$个；`Grp`有$27$个；`Ring`有$17$个。
:::

::: solution exr:ctml-lean
单调性的证明从$m \le n$推出$2m \le 2n$。`show`以函数`fun n => 2 * n`作用于其参数的形式陈述了目标，`omega`证明了不等式。

```lean
def double : ℕ ⥤ ℕ :=
  Monotone.functor (f := fun n : ℕ => 2 * n) (fun a b h => show 2 * a ≤ 2 * b by omega)

example : double.obj 3 = 6 := rfl
```
:::
