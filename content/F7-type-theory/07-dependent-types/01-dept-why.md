---
title: 依赖于项的类型
---

F4 在 Lean 中定义了族的类型（@sec:typ-dependent）：`Fin n` 包含位于 `n` 之下的数值，`Vector α n` 包含长度为 `n` 的列表，而陈述 `P n` 为每个 `n` 提供了证明的类型。返回此类族中项的函数具有依赖函数类型（@def:typ-dependent-function-type）：其结果类型的名称依赖于其参数。

```lean
#check @Vector.replicate
example : Vector Nat 3 := Vector.replicate 3 0
example (n : Nat) : Fin (n + 1) := 0
example : ∀ n : Nat, n + 0 = n := fun _ => rfl
```

```text
@Vector.replicate : {α : Type u_1} → (n : Nat) → α → Vector α n
```

系统F中不存在这样的类型：像`3`这样的项永远不会出现在其类型之中。

有三件事发生变化：出现了新的类型构造器 Π（@sec:dept-pi）和 Σ（@sec:dept-sigma），早期的系统变成了一个立方体的顶点（@sec:dept-cube，@sec:dept-coc），而检查器必须进行计算。上述最后一行能够通过类型检查，因为`n + 0`计算为`n`。@sec:dept-checking展示了检查器如何决定此类相等关系，而@sec:dept-lean则返回到 Lean。

形式系统中的运行示例使用了这些常量：

$$ \mathrm{Nat} : \mathrm{Type}, \quad \mathrm{zero} : \mathrm{Nat}, \quad \mathrm{succ} : \mathrm{Nat} \to \mathrm{Nat}, \quad \mathrm{Vec} : \mathrm{Nat} \to \mathrm{Type}, $$ {#eq:dept-signature}

$$ \mathrm{nil} : \mathrm{Vec}\,\mathrm{zero}, \qquad \mathrm{cons} : \Pi n{:}\mathrm{Nat}.\ \mathrm{Nat} \to \mathrm{Vec}\,n \to \mathrm{Vec}\,(\mathrm{succ}\,n). $$

向量包含数值，且$\mathrm{cons}$先取尾部的长度。函数`Vectors`属于`examples/F7/dept`，声明这些常数，其定义为$\mathrm{one} := \mathrm{succ}\,\mathrm{zero}$。

::: check chk:dept-why
1. 下列哪些类型依赖于一个项：`Nat → Nat`、`Fin 3`、`(n : Nat) → Fin (n + 1)`、`(α : Type) → α → α`？
2. 写出$\mathrm{cons}\,\mathrm{zero}$的类型。
:::
