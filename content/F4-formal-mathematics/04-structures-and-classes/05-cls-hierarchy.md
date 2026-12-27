---
title: 代数层级
---

A1 把向量空间和域都定义为带有运算和公理的结构。群和环也有类似的定义。Mathlib 把这些结构都定义为类型类，并用`extends`从较小的类构造较大的类。本节阅读其中几个类型类，并说明如何为它们创建实例。

## 阅读一个类型类

命令 `#print`显示了一个类：它的父类、它的字段以及它的构造函数。半群是一种具有结合乘法的类型：

```lean
#print Semigroup
```

```text
class Semigroup.{u_2} (G : Type u_2) : Type u_2
number of parameters: 1
parents:
  Semigroup.toMul : Mul G
fields:
  Mul.mul : G → G → G
  Semigroup.mul_assoc : ∀ (a b c : G), a * b * c = a * (b * c)
constructor:
  Semigroup.mk.{u_2} {G : Type u_2} [toMul : Mul G] (mul_assoc : ∀ (a b c : G), a * b * c = a * (b * c)) : Semigroup G
field notation resolution order:
  Semigroup, Mul
```

父类`Mul G`提供运算，父类`Semigroup`增加一条公理。投影`Semigroup.toMul`是一个实例，因此每个半群都可通过实例搜索得到乘法。幺半群有父类`One`、`Mul`、`Semigroup`、`MulOneClass`和`NPow`，以及八个字段。群在幺半群的基础上增加逆元：

```lean
#check @Group.mk
```

```text
@Group.mk : {G : Type u_1} → [toDivInvMonoid : DivInvMonoid G] → (∀ (a : G), a⁻¹ * a = 1) → Group G
```

要构成一个群，你需要一个`DivInvMonoid`，它是一个带有逆元和除法的幺半群，并满足一条公理：逆元是左逆元。类`Field`有 54 个字段，从`Zero.zero`一直到有理数类型转换的公理。没有人会手动写出 54 个字段。较大的类由较小的实例构造而成，大多数字段都有默认值。

::: definition def:cls-algebraic-hierarchy (代数层级) {lean="none: a family of classes of Mathlib, not one declaration"}
**代数层级** 是 Mathlib 中的一组代数类，例如 `Monoid`、`Group`、`Ring`、`Field` 和 `Module`。每一类都扩展其他类，且每个对父类的投影都是一个实例。因此，一个类的实例会提供其上方所有类的实例。
:::

这个层级结构是一个图，而不是一棵树。环扩展了半环和加法群，域扩展了交换环和除环。@fig:cls-opening展示了其中的一部分，第 4.4 节中的菱形来自两条路径交汇之处。

## 构造一个群

`Group`的构造函数要求比A1的公理更多，因为它需要除法和乘方。Mathlib提供了从少量公理列表中构造实例的函数。`Group.ofLeftAxioms`需要一个乘法、一个逆元和一个单位元，并满足三个公理：

```lean
#check @Group.ofLeftAxioms
```

```text
@Group.ofLeftAxioms : {G : Type u_1} →
  [inst : Mul G] →
    [inst_1 : Inv G] →
      [inst_2 : One G] →
        (∀ (a b c : G), a * b * c = a * (b * c)) → (∀ (a : G), 1 * a = a) → (∀ (a : G), a⁻¹ * a = 1) → Group G
```

这些公理只把单位元和逆元放在左边。由此可推出定律$a \cdot 1 = a$和$a \cdot a^{-1} = 1$，`Group.ofLeftAxioms`中包含了该证明。借此，只要每个元素都有左逆元，一个幺半群就是群。

::: proposition prop:cls-group-from-monoid (具有左逆元的幺半群是群) {lean="none: a definition of the text, F4.groupOfMonoid"}
设$G$是一个幺半群，设$i : G \to G$是定义在每个$a$上的函数，且满足$i(a) \cdot a = 1$。则$G$配备逆元$i$构成一个群。
:::

::: proof
```lean
namespace F4
@[instance_reducible]
def groupOfMonoid {G : Type} [Monoid G] (inv : G → G) (h : ∀ a : G, inv a * a = 1) : Group G :=
  letI : Inv G := ⟨inv⟩
  Group.ofLeftAxioms mul_assoc one_mul h
end F4
```

语句`letI`使`inv`成为`Inv G`的实例，在剩余的作用域内一直有效，因此`a⁻¹`在第三条公理的类型中表示`inv a`。这些公理是幺半群的`mul_assoc`和`one_mul`，以及假设`h`。
:::

属性`@[instance_reducible]`告诉 Lean，在实例搜索时它可以展开该定义，就像展开一个实例一样。如果没有它，Lean 会警告：类类型的定义是半可归约的。像`groupOfMonoid`这样的定义本身不是实例，因此要在`letI`或`instance`声明中使用它。@exr:cls-zmod5以这种方式构造了一个五元群，每条公理都用`decide`证明。

## 向量空间

A1 把向量空间定义为一个集合$V$，带有加法和数乘，并满足八条公理（@def:vector-space），然后让标量取自任意域（@def:field）。Mathlib 没有`VectorSpace`这个类。它有`Module R M`，其中`R`是半环，`M`是加法交换幺半群：

```lean
#print Module
```

```text
class Module.{u, v} (R : Type u) (M : Type v) [Semiring R] [AddCommMonoid M] : Type (max u v)
number of parameters: 4
parents:
  Module.toDistribMulAction : DistribMulAction R M
fields:
  SMul.smul : R → M → M
  SemigroupAction.mul_smul : ∀ (x y : R) (b : M), (x * y) • b = x • y • b
  MulAction.one_smul : ∀ (b : M), 1 • b = b
  DistribMulAction.smul_zero : ∀ (a : R), a • 0 = 0
  DistribMulAction.smul_add : ∀ (a : R) (x y : M), a • (x + y) = a • x + a • y
  Module.add_smul : ∀ (r s : R) (x : M), (r + s) • x = r • x + s • x
  Module.zero_smul : ∀ (x : M), 0 • x = 0
constructor:
  Module.mk.{u, v} {R : Type u} {M : Type v} [Semiring R] [AddCommMonoid M] [toDistribMulAction : DistribMulAction R M]
    (add_smul : ∀ (r s : R) (x : M), (r + s) • x = r • x + s • x) (zero_smul : ∀ (x : M), 0 • x = 0) : Module R M
field notation resolution order:
  Module, DistribMulAction, MulAction, SemigroupAction, SMul
```

该类不要求域或群。同一个类也给出环上的模，例如阿贝尔群是`ℤ`上的模，同时也给出向量空间。域`K`上的向量空间写作`[Field K] [AddCommGroup V] [Module K V]`：用三个实例参数代替一个定义。

::: proposition prop:cls-module-is-vector-space (一个域上的模是一个向量空间) {lean="none: eight lemmas of Mathlib, not one declaration"}
设$K$为一个域，$V$为一个加法交换群，`Module K V`为一个实例。则$V$配备标量乘法`•`满足@def:vector-space的八个公理，标量来自$K$，如@sec:other-fields所示。
:::

::: proof
每条公理都是 Mathlib 中的一个引理，实例搜索会把它用于`V`：

```lean
section
variable {K V : Type} [Field K] [AddCommGroup V] [Module K V]
example (u v : V) : u + v = v + u := add_comm u v
example (u v w : V) : u + v + w = u + (v + w) := add_assoc u v w
example (v : V) : v + 0 = v := add_zero v
example (v : V) : v + -v = 0 := add_neg_cancel v
example (v : V) : (1 : K) • v = v := one_smul K v
example (a b : K) (v : V) : (a * b) • v = a • b • v := mul_smul a b v
example (a : K) (u v : V) : a • (u + v) = a • u + a • v := smul_add a u v
example (a b : K) (v : V) : (a + b) • v = a • v + b • v := add_smul a b v
end
```

前四个来自`AddCommGroup V`，后四个来自`Module K V`。
:::

引理`add_comm`对每个加法交换熔群成立，`smul_add`对每个具有分配标量作用的类型成立。实例搜索会找到从`AddCommGroup V`向上到这些小类的路径。对所需的最小类证明一次的引理，适用于它下面的每个类。这就是层级结构中有许多小类的原因。

::: check chk:cls-hierarchy
1. 你需要给`Group.mk`哪些字段？
2. 为什么 Mathlib 有`Module`却没有向量空间的类？
3. 引理`add_comm`需要一个`AddCommMagma`。Lean 如何为向量空间`V`找到它？
:::
