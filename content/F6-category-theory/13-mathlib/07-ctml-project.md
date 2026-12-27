---
title: 一个小型项目
---

本节从头开始在 Lean 中构建一小部分范畴论。取两个有限偏序集，把单调映射变成函子，把伽罗瓦连接变成伴随，并验证三角恒等式。

## 两个有限偏序集

类型`Fin n`的元素是数$0, 1, \dots, n - 1$，按大小排序。由@prop:ctml-preorder-thin，`Fin 4`和`Fin 8`是范畴，对每对$i \le j$恰有一个态射`i ⟶ j`，所以它们分别有$10$个和$36$个态射。该项目使用加倍映射和减半映射：
```lean
def dbl (i : Fin 4) : Fin 8 := ⟨2 * i.val, by omega⟩
def half (j : Fin 8) : Fin 4 := ⟨j.val / 2, by omega⟩
```
`Fin n`的一个元素是一个数，并带有它小于$n$的证明；策略`omega`证明界$2i < 8$和$\lfloor j/2 \rfloor < 4$。自然数的除法`j.val / 2`向下取整。

## 单调映射是函子

预序之间的函子把每个态射`i ⟶ j`送到态射`f i ⟶ f j`，所以每当`i ≤ j`成立，就需要`f i ≤ f j`。函子的两条公理是预序中态射之间的等式，它们由@prop:ctml-preorder-thin成立。

::: proposition prop:ctml-functor-monotone (单调映射是函子)
设`α`和`β`为预序，`f : α → β`单调。设`h`是`f`单调的证明。则`Monotone.functor h : α ⥤ β`是函子，其`obj = f`把态射`i ⟶ j`送到态射`f i ⟶ f j`。
:::

::: proof
态射`i ⟶ j`经`leOfHom`给出`i ≤ j`，所以`h`给出`f i ≤ f j`，而`homOfLE`给出态射`f i ⟶ f j`。公理`map_id`和`map_comp`比较映射`f i ⟶ f k`的两个态射，任意两个这样的态射都相等。
:::

::: lean prop:ctml-functor-monotone
:::

$\mathbb{N}$上的后继映射是一个例子。引理`Nat.succ_le_succ`把$m \le n$变为$m + 1 \le n + 1$，所以它证明了单调性。
```lean
def succF : ℕ ⥤ ℕ := Monotone.functor (f := Nat.succ) (fun _ _ h => Nat.succ_le_succ h)
example : succF.obj 3 = 4 := rfl
```
映射`dbl`和`half`也是单调的，因此给出函子`Fin 4 ⥤ Fin 8`和`Fin 8 ⥤ Fin 4`。第三个例子是向下取整$\mathbb{Q} \to \mathbb{Z}$，它是单调的。

## 伽罗瓦连接是伴随

在 Mathlib 中，`GaloisConnection l u` 说的是：对所有 `a` 和 `b`，有 `l a ≤ b ↔ a ≤ u b`，即下伴随 `l` 和上伴随 `u` 满足条件 @eq:adj-galois。证明 `gc.monotone_l` 和 `gc.monotone_u` 表明 `l` 和 `u` 是单调的，所以由 @prop:ctml-functor-monotone，它们是函子。

::: theorem thm:ctml-galois-adjunction (伽罗瓦连接是伴随)
设`α`和`β`为预序，设`gc : GaloisConnection l u`。则`gc.adjunction : gc.monotone_l.functor ⊣ gc.monotone_u.functor`是伴随。
:::

::: proof
由@prop:ctml-preorder-thin，当`l a ≤ b`成立时类型`l a ⟶ b`有一个元素，否则没有元素。当`a ≤ u b`成立时类型`a ⟶ u b`有一个元素，否则没有元素。由伽罗瓦连接，这两个条件等价，所以两个类型之间存在双射。`Adjunction.mkOfHomEquiv`的自然性方程比较预序中源和目标相同的两个态射，因此成立。Mathlib 以这种方式构造`gc.adjunction`。
:::

::: lean thm:ctml-galois-adjunction
:::

对`dbl`和`half`，伽罗瓦连接说明$2i \le j$当且仅当$i \le \lfloor j/2 \rfloor$。展开定义后，策略`omega`可证明它。
```lean
theorem gc : GaloisConnection dbl half := by
  intro i j
  simp only [dbl, half, Fin.le_iff_val_le_val]
  omega

def adjDH : gc.monotone_l.functor ⊣ gc.monotone_u.functor := gc.adjunction
```
引理`Fin.le_iff_val_le_val`把`Fin n`中的`i ≤ j`变成同样的自然数不等式。Mathlib 中另两个伽罗瓦连接以同样方式给出伴随。第一个是`Int.gc_coe_floor`：对有理数$x$和整数$n$，$n \le x$当且仅当$n \le \lfloor x \rfloor$。第二个是`Set.image_preimage`：对映射$f$，像$f(A)$包含于$B$当且仅当$A$包含于$f^{-1}(B)$。

## 三角恒等式

`adjDH`在$i$处的单位是态射$i \to \lfloor 2i/2 \rfloor = i$，在$j$处的余单位是态射$2 \lfloor j/2 \rfloor \to j$。单位是恒等态射；余单位是恒等态射当且仅当$j$为偶数。@fig:ctml-project画出了这两个函子。

::: figure fig:ctml-project {fig=f6-ctml-project width=0.95}
本节的项目。左图：偏序集 `Fin 4` 和 `Fin 8` 画成两条链，其中 `dbl` 把 $i$ 送到 $2i$，`half` 把 $j$ 送到 $\lfloor j/2 \rfloor$。右图：余单位 $2 \lfloor j/2 \rfloor \le j$，对 $4$ 为偶数的 $j$ 是等式，对 $4$ 为奇数的 $j$ 是严格不等式。程序检验：对所有 $32$ 对，$2i \le j$ 当且仅当 $i \le \lfloor j/2 \rfloor$。
:::

三角恒等式是预序中源和目标相同的两个态射之间的等式，所以由@prop:ctml-preorder-thin成立。在 Lean 中，`Subsingleton.elim`证明它。
```lean
example (j : Fin 8) : adjDH.unit.app (half j) ≫ (gc.monotone_u.functor).map (adjDH.counit.app j)
    = 𝟙 (half j) := Subsingleton.elim _ _

example (i : Fin 4) : half (dbl i) = i := by
  ext
  simp only [dbl, half]
  omega
```
第二个例子是单位背后的结论：先加倍再加倍后减半得到$i$。所以单位是同构，`dbl`把`Fin 4`嵌入`Fin 8`成为偶数。在$j$处的余单位选取不超过$j$的最大偶数。

## 结构与类 {#sec:ctml-link-f4 link=F4}

本节把本章与 F4 联系起来，本书其余部分不依赖它。F4 讲解 Lean 中的结构、类和实例，并称一个结构同时保存数据和证明的概念为“打包”（@def:cls-bundled）。@sec:ctml-bundled中的范畴两次应用了这一思想。`GrpCat`的态射保存同态`A →* B`，F4 称之为打包的；`GrpCat`的对象保存一个类型及其类`Group`的实例。F4 中的强制转换就是@sec:ctml-bundled的转换：从对象到其载体，从态射到其函数。类`Category`是 F4 意义上的类，Lean 用 F4 的搜索找到它的实例。

::: check chk:ctml-project
1. `adjDH`在$j = 5$和$j = 6$处的余单位态射是什么？
2. `half`是否也是某个映射`Fin 4 → Fin 8`的下伴随？
3. 为什么`Subsingleton.elim`能证明`adjDH`中的每一个三角恒等式？
:::
