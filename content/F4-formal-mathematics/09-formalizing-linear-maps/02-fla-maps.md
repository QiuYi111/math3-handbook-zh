---
title: 线性映射
---

A1 在@def:linear-map中定义了线性映射：一个映射$T \colon V \to W$，满足$T(\mathbf{u} + \mathbf{v}) = T\mathbf{u} + T\mathbf{v}$和$T(c\mathbf{v}) = cT\mathbf{v}$。Mathlib 有线性映射，但我们先自己构造一个，就像第 4 章构造函数那样。这展示了库为我们做出的设计选择。然后我们证明自己构造的映射和 Mathlib 的映射是一样的。

## 自己定义的结构

线性映射是一个函数加上两个证明。一个结构包含三个部分。

::: definition def:fla-linmap (线性映射的自定义版本) {lean="none: the structure LinMap of this chapter, below"}
对域`K`以及`K`上的向量空间`V`和`W`，`LinMap K V W`的项包含一个函数`toFun : V → W`以及两条法则`map_add`和`map_smul`的证明。它形式化了@def:linear-map。
:::

```lean
variable {K V W U : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W] [AddCommGroup U] [Module K U]

namespace F4

structure LinMap (K V W : Type*) [Field K] [AddCommGroup V] [Module K V]
    [AddCommGroup W] [Module K W] where
  toFun : V → W
  map_add : ∀ u v, toFun (u + v) = toFun u + toFun v
  map_smul : ∀ (c : K) (v : V), toFun (c • v) = c • toFun v

namespace LinMap

instance : CoeFun (LinMap K V W) (fun _ => V → W) := ⟨LinMap.toFun⟩
```

`CoeFun`的实例让我们可以把`T.toFun v`写成`T v`，第 4.6 节解释过这一点。域`K`是`LinMap`的显式参数，因为 Lean 无法从`V`和`W`推出它：同一个群`V`可以是多个域上的向量空间。

两个值处处相同的线性映射相等。证明是结构的一部分，但根据证明无关性，同一命题的两个证明相等，所以只有函数起作用。属性`@[ext]`使这条引理可供策略`ext`使用。

```lean
@[ext] theorem ext {S T : LinMap K V W} (h : ∀ v, S v = T v) : S = T := by
  cases S
  cases T
  congr
  funext v
  exact h v
```

在`cases`之后，目标是两个用`LinMap.mk`构造的结构之间的等式。`congr`策略把它化为函数之间的等式，并自行完成两个证明部分的等式。

## 恒等映射、复合与第一批法则

恒等映射是线性的，复合映射也是。这是 A1 的@prop:composition-linear。在 Lean 中，证明就是一个定义：我们构造复合映射，其中的两个证明部分就是 A1 的证明。

```lean
def id : LinMap K V V where
  toFun v := v
  map_add _ _ := rfl
  map_smul _ _ := rfl

def comp (S : LinMap K W U) (T : LinMap K V W) : LinMap K V U where
  toFun v := S (T v)
  map_add u v := by rw [T.map_add, S.map_add]
  map_smul c v := by rw [T.map_smul, S.map_smul]
```

@prop:linear-map-rules的第一部分说明$T\mathbf{0} = \mathbf{0}$和$T(-\mathbf{v}) = -T\mathbf{v}$。A1 借助$c = 0$和$c = -1$，从标量法则出发证明这两条。Lean 的证明也这样做。

```lean
theorem map_zero (T : LinMap K V W) : T 0 = 0 := by
  have h := T.map_smul 0 0
  rwa [zero_smul, zero_smul] at h

theorem map_neg (T : LinMap K V W) (v : V) : T (-v) = -T v := by
  have h := T.map_smul (-1) v
  rwa [neg_one_smul, neg_one_smul] at h

theorem map_sub (T : LinMap K V W) (u v : V) : T (u - v) = T u - T v := by
  rw [sub_eq_add_neg, T.map_add, T.map_neg, ← sub_eq_add_neg]
```

在`map_zero`中，假设`h`是`T (0 • 0) = 0 • T 0`。第一个`zero_smul`把左边的`0 • 0`变成`0`，第二个把右边的`0 • T 0`变成`0`。之后目标就是`h`，`rwa`将其证毕。线性组合法则，即@prop:linear-map-rules的最后一部分，是@exr:fla-linear-map-rules。

## Mathlib 中的线性映射

Mathlib 将线性映射的类型写作 `V →ₗ[K] W`。它也是一种结构，包含相同的三个部分。命令 `#print LinearMap` 列出其字段；这里就是 Lean 输出的内容。

```text
fields:
  AddHom.toFun : M → M₂
  AddHom.map_add' : ∀ (x y : M), self.toFun (x + y) = self.toFun x + self.toFun y
  MulActionHom.map_smul' : ∀ (m : R) (x : M), self.toFun (m • x) = σ m • self.toFun x
```

与`LinMap`相比，有两个不同之处，体现了大型库的设计。第一，`LinearMap`扩展了更小的结构：`AddHom`对应保持加法的映射，`MulActionHom`对应保持标量作用的映射。为这些更小结构证明一次的引理，对线性映射也成立。第二，标量法则带有一个环同态`σ`：它说的是$T(m\mathbf{x}) = \sigma(m)\,T\mathbf{x}$。这样的映射称为半线性映射，复共轭是主要例子。记号`V →ₗ[K] W`是`σ`为`K`的恒等映射的情形，这时`σ m`就是`m`。

## 两者相同

两种映射互相对应。一个方向把`LinMap`的字段放进`LinearMap`，另一个方向把它们取出来。由于`σ m`经计算化为`m`，`T.map_smul`可以直接用作字段`map_smul'`，无需改动。

```lean
def toLinearMap (T : LinMap K V W) : V →ₗ[K] W where
  toFun := T
  map_add' := T.map_add
  map_smul' := T.map_smul

def ofLinearMap (T : V →ₗ[K] W) : LinMap K V W where
  toFun := T
  map_add := T.map_add
  map_smul := T.map_smul

def equivLinearMap : LinMap K V W ≃ (V →ₗ[K] W) where
  toFun := toLinearMap
  invFun := ofLinearMap
  left_inv _ := rfl
  right_inv _ := rfl
```

两个证明`rfl`说明：往返一次会经计算得到相同的结构。@fig:fla-two-definitions展示这两种结构以及它们之间的`Equiv`。`Equiv`也保持运算。`LinMap`的复合对应 Mathlib 中`∘ₗ`的复合，这里的证明同样是`rfl`。

::: figure fig:fla-two-definitions {fig=f4-fla-two-definitions width=1.0}
左：本节的结构`LinMap K V W`，有三个字段。右：Mathlib 的结构`V →ₗ[K] W`，也有同样的三个字段，其中两个来自父结构`AddHom`和`MulActionHom`。箭头`toLinearMap`和`ofLinearMap`把字段互相传送，它们组成名为`equivLinearMap`的`Equiv`。
:::

```lean
example (S : LinMap K W U) (T : LinMap K V W) :
    (S.comp T).toLinearMap = S.toLinearMap ∘ₗ T.toLinearMap := rfl

end LinMap

end F4
```

## 用哪一个

从现在起，文件使用`V →ₗ[K] W`。`Equiv`表明没有丢失任何信息：关于`LinMap`的每条陈述都可以转到`→ₗ[K]`再转回来。作为回报，Mathlib 为每个`T : V →ₗ[K] W`提供了引理`map_zero`、`map_neg`、`map_sub`、`map_sum`以及更多引理，策略`simp`也知道它们。这是形式化的常见路径：先手工构造一个概念，看它需要什么，证明它与库中的定义一致，然后使用库。

::: check chk:fla-maps
1. 为什么类型`LinMap K V W`把域`K`写在类型里？举一个在两个不同域上都是向量空间的群。
2. 在`ext`中，为什么不需要关于`map_add`和`map_smul`的假设？
3. 在`V →ₗ[K] W`中`σ`是什么，`σ m`化简成什么？
:::
