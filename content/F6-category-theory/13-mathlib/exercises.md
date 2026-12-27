---
title: 练习
---

::: exercise exr:ctml-assoc-check {level=1}
命令 `#check @Category.assoc`打印
```lean
@Category.assoc : ∀ {obj : Type u_2} [self : Category.{u_1, u_2} obj] {W X Y Z : obj}
  (f : W ⟶ X) (g : X ⟶ Y) (h : Y ⟶ Z), (f ≫ g) ≫ h = f ≫ g ≫ h
```
指出隐式参数、实例参数和显式参数。哪个宇宙层级属于对象，哪个属于态射？用本书记号写出方程，使用$\circ$。
:::

::: exercise exr:ctml-preorder-instance {level=1}
在预序范畴`Fin 3`中，列出所有态射并统计它们的数量。写出态射`(0 : Fin 3) ⟶ 2`与`homOfLE`。用`leOfHom`说明类型`(2 : Fin 3) ⟶ 0`为什么没有元素。再对含有$2$个元素的集合的所有子集做同样的计数，顺序按$\subseteq$排列。
:::

::: exercise exr:ctml-op-op {level=1}
设`X`是`C`中的对象。说明方程`op (op X) = X`在Lean中甚至不是类型正确的语句。那么`opOp C`和`opOpEquivalence C`分别给出了什么？设`α`是一个预序，描述`αᵒᵖ`的态射。
:::

::: exercise exr:ctml-forget-grp {level=1}
设`G = GrpCat.of (Multiplicative (ZMod 4))`，`H = GrpCat.of (Multiplicative (ZMod 2))`，并设`f : G ⟶ H`是@fig:ctml-bundled模$2$的约简。描述`(forget GrpCat).obj G`和`(forget GrpCat).map f`。证明`forget GrpCat`是忠实的，并给出两个载体之间的一个函数，它不是任何态射的像。
:::

::: exercise exr:ctml-double-direct {level=2}
直接定义函子`ℕ ⥤ ℕ`，取`obj n := 2 * n`，字段为`obj`和`map`，不使用`Monotone.functor`。用`leOfHom`、`homOfLE`和`omega`给出`map`，并解释为什么字段`map_id`和`map_comp`可以省略。
:::

::: exercise exr:ctml-iso-epi {level=2}
在Lean中证明：同构是满态射。在Mathlib中，`Epi f`是一个类，其字段为`left_cancellation : ∀ g h, f ≫ g = f ≫ h → g = h`。当存在实例`[IsIso f]`时，项`inv f`是`f`的逆。

```lean
example {C : Type*} [Category C] {X Y : C} (f : X ⟶ Y) [IsIso f] : Epi f := by
  sorry
```
:::

::: exercise exr:ctml-const-nat {level=2}
设`constNat f J`是@sec:ctml-automation中常值函子（分别取值于`X`和`Y`）之间的自然变换。证明`constNat (𝟙 X) J = 𝟙 _`和`constNat (f ≫ g) J = constNat f J ≫ constNat g J`。由此推出`X ↦ (Functor.const J).obj X`是从`C`到`J ⥤ C`的函子，并在Mathlib中找到这个函子。
:::

::: exercise exr:ctml-map-comp {level=2}
证明复合函子保持复合，即`(F ⋙ G).map (f ≫ g) = (F ⋙ G).map f ≫ (F ⋙ G).map g`。只用`simp only`以及两个引理`Functor.comp_map`和`Functor.map_comp`。用书中的记号写出同样的证明。
:::

::: exercise exr:ctml-reassoc-read {level=2}
命令`#check @NatTrans.naturality_assoc`输出关于`h : G.obj Y ⟶ Z`的命题`F.map f ≫ self.app Y ≫ h = self.app X ≫ G.map f ≫ h`。用手算从`NatTrans.naturality`推出它，并说明为什么`simp`可以用它，却不能用普通的自然性方块。在$W$的全部$4$个元素上验证@fig:ctml-reassoc的`square_assoc`。
:::

::: exercise exr:ctml-floor {level=3}
对包含映射$\mathbb{Z} \to \mathbb{Q}$和向下取整$\mathbb{Q} \to \mathbb{Z}$，证明@thm:ctml-galois-adjunction：对$n \in \mathbb{Z}$和$x \in \mathbb{Q}$，说明$n \le x$当且仅当$n \le \lfloor x \rfloor$。描述伴随`(Int.gc_coe_floor (α := ℚ)).adjunction`的单位和余单位，并指出其中哪一个是同构。向下取整也是包含映射的左伴随吗？
:::

::: exercise exr:ctml-product-types {level=3}
设`X Y : Type u`。描述函子`pair X Y`的截面，并构造`(Types.limitCone (pair X Y)).pt`与`X × Y`之间的双射。在这个双射下，锥的各边是什么？顶点为`W`、两边为`a : W ⟶ X`和`b : W ⟶ Y`的锥，其提升是什么？
:::

::: exercise exr:ctml-right-triangle {level=3}
陈述群`G`的右三角恒等式`GrpCat.adj`，分别用书中的记号和Lean写出。在元素$g \in G$上计算两边。`G`处的单位把$g$送到集合$G$上自由群的生成元$g$，余单位把词在$G$中乘出来。然后用字段`right_triangle_components`在Lean中证明这个恒等式。
:::

::: exercise exr:ctml-terminal-iso {level=3}
设`h : IsTerminal T`和`h' : IsTerminal T'`。用`IsTerminal.uniqueUpToIso`写出同构`T ≅ T'`，并用`IsTerminal.hom_ext`证明它是唯一的同构。在`Type u`中，给出两个终对象以及它们之间的同构。
:::

::: exercise exr:ctml-yoneda {level=3}
对预层`F = yoneda.obj X'`，用`yonedaEquiv`陈述Yoneda引理，并说明该双射把自然变换`η`送到态射`η.app (op X) (𝟙 X) : X ⟶ X'`。对于预序`Fin 3`的范畴，取`X = 1`和`X' = 2`，统计两边的元素个数。
:::

::: exercise exr:ctml-design {level=4 source=mathlib2020}
Mathlib的论文把群的定义称为「捆绑的」（bundled），如果一个群是一个自带载体的结构。如果载体和运算都是参数，就称为「未捆绑的」（unbundled）；如果只有载体是参数，就称为「半捆绑的」（semi-bundled），如`Group G`所示。用这些术语给实例`[Group G]`、对象`G : GrpCat`和态射类型`G →* H`分类。论文更偏好捆绑的态射，因为捆绑映射的复合不需要通过类型类搜索来证明它是同态，而且映射的类型可以携带结构。请用`GrpCat`和`ModuleCat R`中的线性映射`M →ₗ[R] N`分别说明这两个理由。为什么`GrpCat`的对象必须完全捆绑？
:::

::: exercise exr:ctml-gaft {level=4 source=mathlib2026}
对照@thm:aft-general的证明，阅读文件`Adjunction/AdjointFunctorTheorems.lean`中`isRightAdjoint_of_preservesLimits_of_solutionSetCondition`的证明。把书中证明的每一步与Mathlib中的一个名称对应起来。解释为什么这个证明需要`LocallySmall.{w} D`，以及书中在哪里用了同一个假设却没有点明它。
:::

::: exercise exr:ctml-compute {level=2 compute=true}
把@sec:ctml-library的脚本根目录改为`Mathlib/CategoryTheory/Limits`，并打印它的顶层和各个子文件夹中Lean文件的数量。哪三个子文件夹最大？这些数量加起来是否等于@fig:ctml-folders的$214$个文件？对`Mathlib/Algebra/Category`重复上述操作，它存放@sec:ctml-bundled的捆绑范畴。在更新版本的Mathlib中，这些数字会不同。
:::

::: exercise exr:ctml-lean {level=2 lean=true}
由$n \mapsto 2n$是单调的证明，用`Monotone.functor`构造函子`ℕ ⥤ ℕ`，并取`obj n = 2 * n`。检查它把$3$送到$6$。

```lean
import Mathlib.CategoryTheory.Category.Preorder
open CategoryTheory

def double : ℕ ⥤ ℕ := Monotone.functor (f := fun n : ℕ => 2 * n) (by sorry)

example : double.obj 3 = 6 := rfl
```
:::

::: lean exr:ctml-lean
:::

## 说一说

- Lean用`f ≫ g`表示书中的$g \circ f$。在长串的图追踪中，哪种写法读起来更顺？在函子作用于参数的公式中，哪种写法更合适？
- 命题`HasLimit F`和数据`IsLimit t`分别表示“存在一个极限”和“这就是一个极限”。在第五章中找出只需要第一个的定理，以及只需要第二个的定理。
- 小项目：沿映射`Fin 3 → Fin 2`，用像和原像在`Fin 3`的子集与`Fin 2`的子集之间构造伴随。使用`Monotone.functor`和`GaloisConnection.adjunction`，并验证三角恒等式。
