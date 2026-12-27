---
title: 伴随、米田嵌入与伴随函子定理
---

本节阅读 Mathlib 中第 6 章的伴随，以自由群为主要例子。接着陈述 Mathlib 中第 4 章的米田引理和第 7 章的一般伴随函子定理，按 Mathlib 的表述方式。

## 伴随

伴随$F \dashv G$（@def:adj-adjunction）是 Mathlib 中的一个结构，由它的单位与余单位（@thm:adj-unit-counit）给出。

```lean
structure Adjunction (F : C ⥤ D) (G : D ⥤ C) where
  unit : 𝟭 C ⟶ F.comp G
  counit : G.comp F ⟶ 𝟭 D
  left_triangle_components (X : C) :
    dsimp% F.map (unit.app X) ≫ counit.app (F.obj X) = 𝟙 (F.obj X) := by cat_disch
  right_triangle_components (Y : D) :
    dsimp% unit.app (G.obj Y) ≫ G.map (counit.app Y) = 𝟙 (G.obj Y) := by cat_disch
```

类型`F ⊣ G`就是`Adjunction F G`，而`F.comp G`就是`F ⋙ G`。余单位之后的两个字段是三角恒等式，逐分量给出。用本书的记号，它们写作$\varepsilon_{FX} \circ F(\eta_X) = 1_{FX}$和$G(\varepsilon_Y) \circ \eta_{GY} = 1_{GY}$。标记`dsimp%`要求 Lean 先用定义化简该陈述，使`(F ⋙ G).obj X`显示为`G.obj (F.obj X)`。

@def:adj-adjunction的定义使用了同态集合之间的自然双射。函数`Adjunction.mkOfHomEquiv`将这种双射转化为一个伴随。它的输入是一个具有字段`homEquiv X Y : (F.obj X ⟶ Y) ≃ (X ⟶ G.obj Y)`且满足两个自然性方程的结构。从该双射中，它构建出单位，即`𝟙 (F.obj X)`的像，以及余单位。项`adj : F ⊣ G`可将该双射还原为`adj.homEquiv X Y`。

## 自由群

类型`α`上的自由群是`FreeGroup α`，它的泛性质是：对每个群`G`，有双射`FreeGroup.lift : (α → G) ≃ (FreeGroup α →* G)`。函子`GrpCat.free : Type u ⥤ GrpCat`把`α`映到`GrpCat.of (FreeGroup α)`。

::: theorem thm:ctml-free-group-adjunction (Mathlib 中的自由群伴随)
函子`GrpCat.free`是遗忘函子`forget GrpCat`的左伴随。在 Mathlib 中，这个伴随是`GrpCat.adj : GrpCat.free ⊣ forget GrpCat.{u}`。
:::

::: proof
Mathlib 对双射应用`Adjunction.mkOfHomEquiv`
```lean
(GrpCat.free.obj α ⟶ G) ≃ (α ⟶ (forget GrpCat).obj G)
```
它分三步构建。由`ConcreteCategory.homEquiv`，`GrpCat`的态射成为`FreeGroup α →* G`的同态；由`FreeGroup.lift.symm`，同态成为函数`α → G`；由`TypeCat.homEquiv.symm`，函数成为类型间的态射。对`α`的自然性成立，因为从自由群出发的两个同态只要在生成元上一致就相等，这就是`FreeGroup.ext_hom`。这是@prop:adj-free-group的证明。
:::

::: lean thm:ctml-free-group-adjunction
:::

Mathlib 中还有两个形式相同的自由函子。`AddCommGrpCat.adj`是自由阿贝尔群的伴随，`CommRingCat.adj`是$\mathbb{Z}$上关于变量`α`的多项式交换环`MvPolynomial α ℤ`的伴随。它们是@ex:adj-free-three的自由对象。三角恒等式是伴随的字段，所以对两者都可用。

```lean
example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C} (adj : F ⊣ G) (Y : D) :
    adj.unit.app (G.obj Y) ≫ G.map (adj.counit.app Y) = 𝟙 (G.obj Y) :=
  adj.right_triangle_components Y
```

## 米田引理

米田嵌入（@def:yon-embedding）是`yoneda : C ⥤ Cᵒᵖ ⥤ Type v₁`，其中范畴`C`的态射属于`Type v₁`。它把`X`映到预层`yoneda.obj X`，其取值为`unop Y ⟶ X`。由于`C`的态射属于`Type v₁`，该预层取值于`Type v₁`，而`C`是局部小范畴这一条件由宇宙层级保证。

::: theorem thm:ctml-yoneda (Mathlib 中的 Yoneda 引理)
对`C`的对象`X`和预层`F : Cᵒᵖ ⥤ Type v₁`，Mathlib 有双射
```lean
yonedaEquiv : (yoneda.obj X ⟶ F) ≃ F.obj (op X)
```
它把自然变换`η`映到`η.app (op X) (𝟙 X)`。它的逆把`ξ`映到分量为`f ↦ F.map f.op ξ`的自然变换。
:::

::: proof
这是@thm:yon-lemma的第 1 部分，包含$\alpha \mapsto \alpha_X(1_X)$及其逆$\alpha^x_Y(f) = F(f)(x)$。在 Mathlib 中，证明这两个映射互为逆用的是`ext`再用`simp`，其中用到`η`的自然性，形式为`NatTrans.naturality_apply`。
:::

::: lean thm:ctml-yoneda
:::

本书的$\operatorname{Hom}(-, X)$是`yoneda.obj X`，本书的$F(X)$是`F.obj (op X)`，本书的态射$f \colon Y \to X$在`Cᵒᵖ`中记作`f.op`。该引理的三个例子：取`F = yoneda.obj X'`时，它给出可表预层的自然变换与态射`X ⟶ X'`之间的双射，这就是@thm:yon-embedding的米田嵌入。对于预序的预层，它说明`U ≤ V`当且仅当每个`W ≤ U`都有`W ≤ V`。对于幺半群$M$对应的单对象范畴，它说明从右$M$-集合$M$到右集合$S$的映射与$S$的元素一一对应。

## 一般伴随函子定理

一般伴随函子定理（@thm:aft-general）见文件`Adjunction/AdjointFunctorTheorems.lean`。解集条件（@def:aft-solution-set）是一个定义，`SolutionSetCondition G`，其中解集的索引类型`ι`属于一个固定的宇宙`Type w`。该定理内容如下。

```lean
lemma isRightAdjoint_of_preservesLimits_of_solutionSetCondition [HasLimitsOfSize.{w, w} D]
    [PreservesLimitsOfSize.{w, w} G] (hG : SolutionSetCondition.{w} G)
    [LocallySmall.{w} D] : G.IsRightAdjoint
```

书中所说的「完备」指`HasLimitsOfSize.{w, w} D`，即形状在`Type w`中为小的那些图的极限。书中的「集合」是`Type w`的类型，而`LocallySmall.{w} D`要求`D`的每个 hom 类型都等价于`Type w`中的某个类型。结论`G.IsRightAdjoint`是一个命题：它说左伴随存在，而`G.leftAdjoint`作出选择，给出一个左伴随。@thm:aft-general的反方向是`solutionSetCondition_of_isRightAdjoint`，在同一文件中。右伴随保持极限（@thm:adj-preserves-limits）这一事实是`Adjunction.rightAdjoint_preservesLimits`，在文件`Adjunction/Limits.lean`中。Mathlib 的证明沿用书中的证明：由解集和积得到弱始对象，再由它和宽等化子得到始对象，在每个逗号范畴中进行。

::: check chk:ctml-adjunctions
1. 对类型`α`，`GrpCat.adj.unit.app α`的类型是什么？
2. 对于`F = yoneda.obj X'`，@thm:ctml-yoneda的类型`F.obj (op X)`是什么？
3. Mathlib 中一般伴随函子定理的哪个假设在书中陈述中没有对应，以及原因是什么？
:::
