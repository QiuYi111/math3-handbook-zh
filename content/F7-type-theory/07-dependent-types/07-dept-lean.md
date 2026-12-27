---
title: Lean 中的依赖类型
---

Lean 把$\Pi x{:}A.B$写成`(x : A) → B`或`∀ x : A, B`，把$\Sigma x{:}A.B$写成`(x : A) × B`，后者是`Sigma (fun x : A => B)`的记号。

```lean
#check @Vector.append
example : ((n : Nat) → Vector Nat n) = (∀ n : Nat, Vector Nat n) := rfl
example : ((n : Nat) × Fin (n + 1)) = Sigma (fun n : Nat => Fin (n + 1)) := rfl
#check ((n : Nat) ×' n > 2)
#check {n : Nat // n > 2}
```

第一行打印了@fig:dept-opening中函数的类型：

```text
@Vector.append : {α : Type u_1} → {n m : Nat} → Vector α n → Vector α m → Vector α (n + m)
```

## 隐式参数

`Vector.append`中花括号里的绑定是隐式的：Lean 从向量的类型推出它们。这是展开（@def:tac-elaboration）的功能，不是对类型理论的修改：内核（@def:tac-proof-kernel）会检查带全部五个参数的项。

@fig:dept-elaboration跟踪一次使用。对`Vector.append v w`，其中`v : Vector Nat 2`和`w : Vector Nat 3`，展开器生成元变量${?}\alpha$、${?}n$和${?}m$。问题`Vector Nat 2 =?= Vector ?α ?n`给出${?}\alpha := \mathrm{Nat}$和${?}n := 2$，第二个向量给出${?}m := 3$。内核检查`@Vector.append Nat 2 3 v w`，其中`@`关闭隐式绑定：

```lean
def v : Vector Nat 2 := #v[1, 2]
def w : Vector Nat 3 := #v[3, 4, 5]
#check Vector.append v w
#check @Vector.append Nat 2 3 v w
example : Vector Nat 5 := Vector.append v w
```

两行`#check`都打印`v.append w : Vector Nat (2 + 3)`。最后一行因转换规则而通过，因为`2 + 3`计算为`5`。

::: figure fig:dept-elaboration {fig=f7-dept-elaboration width=1.0}
`Vector.append v w`的展开：为每个隐式参数生成元变量，与`v`和`w`的类型统一，再把完整项交给内核，由它再次检查。
:::

内核判断定义相等的方式与@sec:dept-checking不同。它只把两边归约到头部可比较为止，只在必须时展开定义，并加入η和证明无关等规则。

## 转换的实际应用

我们自建的向量类型显示了转换规则在哪些地方有效、哪些地方无效。`Nat`上的加法按第二个参数递归定义，所以`n + 0`计算为`n`；但当`n`是变量时，`0 + n`不计算。

```lean
namespace Dept
inductive Vec (α : Type) : Nat → Type where
  | nil : Vec α 0
  | cons {n : Nat} : α → Vec α n → Vec α (n + 1)

def Vec.append {α : Type} {m : Nat} : {n : Nat} → Vec α n → Vec α m → Vec α (m + n)
  | _, .nil, w => w
  | _, .cons a v, w => .cons a (Vec.append v w)

example {α : Type} {n : Nat} (v : Vec α n) : Vec α (n + 0) := v
example {α : Type} {n : Nat} (v : Vec α n) : Vec α (0 + n) := by
  rw [Nat.zero_add]; exact v
end Dept
```

`Vec.append`的各情形需要`Vec α m`与`Vec α (m + 0)`符合，`(m + n) + 1`与`m + (n + 1)`符合，二者都由计算成立。若结果类型是`Vec α (n + m)`，各情形需要`0 + m`与`n + 1 + m`，但它们不计算。Lean 拒绝这两种情形，第二个的提示是

```text
Type mismatch
  cons a (append v w)
has type
  Vec α (n✝ + m + 1)
but is expected to have type
  Vec α (n✝ + 1 + m)
```

对每个数，这两个类型都相等，但只能靠归纳，而转换规则不做归纳。最后一个例子给出了补救办法：用`Nat.zero_add`改写，沿`0 + n = n`（一个等号类型，第11章的主题）的证明改变目标。

::: check chk:dept-lean
1. 把`Vector.append`的类型写成@def:dept-pi中的一个项，全部绑定都显式写出。
2. `Vector.append v w`中展开器求解的是什么，什么检查结果？
3. `example {n : Nat} (v : Dept.Vec Nat n) : Dept.Vec Nat (n + 1 + 0) := Dept.Vec.cons 0 v`能通过类型检查吗？
:::
