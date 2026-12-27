---
title: 依赖函数类型
---

在函数类型$\alpha \to \beta$中，每个值都有相同的类型$\beta$。有些函数不符合这种形式。将$n$映射到$\mathbb{R}^n$的零向量的函数，对每个$n$都有不同的空间作为值。将$n$映射到$n + 0 = n$的证明的函数，对每个$n$都有不同的陈述作为值。Lean 对这两种情况都使用一种类型构造。

## 结果的类型取决于参数

对每个自然数`n`，Lean 都有类型`Fin n`，它的项是小于`n`的自然数，每个都附带一个证明，说明它小于`n`。因此`Fin 3`有三个项：`0`、`1`和`2`，而`Fin 0`没有项。在 Mathlib 中，长度为`n`的向量是一个函数`Fin n → ℝ`，对每个下标给出一个实数。

```lean
#check Fin 3
#check (2 : Fin 3)
#check fun (n : ℕ) => (0 : Fin (n + 1))
#check fun (n : ℕ) => fun (_ : Fin n) => (0 : ℝ)
```

```text
Fin 3 : Type
2 : Fin 3
fun n => 0 : (n : ℕ) → Fin (n + 1)
fun n x => 0 : (n : ℕ) → Fin n → ℝ
```

第三行是一个函数，它在`n`处的值具有类型`Fin (n + 1)`。它的类型`(n : ℕ) → Fin (n + 1)`给参数命名`n`，因此结果的类型可以使用这个参数。第四行给出每个长度的零向量：在`n`处，它给出一个`Fin n → ℝ`项。

::: definition def:typ-dependent-function-type (依赖函数类型) {lean="none: the dependent arrow is a primitive of the type theory"}
设$\alpha$为一个类型，对每个$x : \alpha$，设$\beta\,x$为一个类型。**依赖函数类型**$(x : \alpha) \to \beta\,x$是将每个$x : \alpha$映射到一个项$f\,x : \beta\,x$的函数$f$的类型。当$\beta\,x$不依赖于$x$时，它是函数类型$\alpha \to \beta$。
:::

一种类型理论，其中类型可以依赖于项，例如`Fin n`依赖于`n`，称为**依赖类型理论**。Lean的逻辑属于此类，Automath的逻辑也是如此。在集合论中，同一对象既是族$(B_x)_{x \in A}$，又是积$\prod_{x \in A} B_x$的元素；许多文献因此将依赖函数类型写作$\prod_{x : \alpha} \beta\,x$。@fig:typ-dependent将其描绘为一个在$\alpha$之上的类型族，每个元素对应一个值。

::: figure fig:typ-dependent {fig=f4-typ-dependent width=1.0}
一个依赖函数作用于`ℕ`。在每个`n`上方标有类型`Fin (n + 1)`，以一列其`n + 1`项的形式表示。函数`fun n => (n : Fin (n + 1))`从每一列中选取一项，选取最上面的一项。一个普通函数`ℕ → β`则在每个`n`上都有相同的列。
:::

## “对所有”是一个依赖函数

在 F1 的@sec:quantifiers-in-lean中说明了，`∀ n : ℕ, P n`的证明是一个函数：它接受`n`，返回`P n`的证明。这个证明的类型是`P n`，并且依赖`n`。因此，命题`∀ n : ℕ, P n`是依赖函数类型`(n : ℕ) → P n`。Lean 对两者用同一条规则：`∀`是用来写值为证明的依赖函数类型的方式。

```lean
#check ∀ n : ℕ, n + 0 = n
#check (n : ℕ) → n + 0 = n
theorem F4.add_zero_fun : ∀ n : ℕ, n + 0 = n := fun _ => rfl
#check @F4.add_zero_fun
```

```text
∀ (n : ℕ), n + 0 = n : Prop
∀ (n : ℕ), n + 0 = n : Prop
F4.add_zero_fun : ∀ (n : ℕ), n + 0 = n
```

前两行表明，箭头形式与`∀`形式是同一术语：Lean 以`∀`的形式打印两者。当函数值为证明时，Lean 用`∀`表示依赖函数类型；否则用箭头表示。证明`fun _ => rfl`是一个接受数字`n`并给出`n + 0 = n`证明的函数。标记`_`代表体中未命名的变量。要使用证明`h : ∀ n, P n`，需将其应用：`h 5 : P 5`。

## 隐含参数

一个函数可以接受一个由其他参数已经确定的参数。函数`List.length`对任意类型的列表`α`都适用，所以它把`α`作为参数。但列表本身就说明了`α`是什么。这样的参数用大括号`{α : Type}`写出来，它是*隐式的*：Lean 会通过合一（unification），根据其他参数的类型自动把它填上。

```lean
def twice {α : Type} (f : α → α) (a : α) : α := f (f a)
#check twice
#check @twice
#eval twice (fun n => n + 3) 10
#eval @twice ℕ (fun n => n + 3) 10
#check @List.length
```

```text
twice {α : Type} (f : α → α) (a : α) : α
@twice : {α : Type} → (α → α) → α → α
16
16
@List.length : {α : Type u_1} → List α → ℕ
```

符号`@`关闭隐式参数，这样你就得手动给出它们。`@twice`的类型是依赖函数类型：它的第一个参数是一个类型，其余参数的类型依赖于它。

Mathlib 到处都使用隐式参数。引理`add_comm`在每个可交换的加法结构中都成立，而你从不需要写出这个结构：你写出`add_comm a b`，Lean 就会从`a`中找出类型。第三种参数写在方括号里，如`[Add α]`；它既不由你填写，也不由合一填写，而是通过搜索一个*实例*来填写。第4章会解释这一点。

::: check chk:typ-dependent
1. 项`Fin.last n`是`Fin (n + 1)`的最大项。`fun (n : ℕ) => Fin.last n`的类型是什么？它是依赖函数类型吗？
2. 把`∀ x : ℝ, 0 ≤ x ^ 2`写成带箭头的依赖函数类型。
3. 在`@twice ℕ (fun n => n + 3) 10`中，第一个参数是什么？为什么`twice (fun n => n + 3) 10`不需要它？
:::
