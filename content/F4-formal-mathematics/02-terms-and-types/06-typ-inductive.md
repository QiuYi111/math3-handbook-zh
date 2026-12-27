---
title: 归纳类型
---

到目前为止，Lean 提供的类型有：`ℕ`、`Bool`和函数类型。本节要定义新类型。有一种定义方式叫归纳类型，它可以定义自然数、列表、树，以及@sec:typ-propositions中的联结词。

## 构造函数

在 F1 中，@sec:numbers-in-lean用两行复制了自然数：一行是`zero`，一行是`succ`。每一行都给出一种构造新类型中项的方法。有多少种方法，都可以按同样的形式写出来。

```lean
namespace F4

inductive Day where
  | mon | tue | wed | thu | fri | sat | sun
  deriving Repr

def Day.next : Day → Day
  | mon => tue | tue => wed | wed => thu | thu => fri
  | fri => sat | sat => sun | sun => mon

#eval Day.next Day.sun

end F4
```

```text
F4.Day.mon
```

::: definition def:typ-inductive-type (归纳类型) {lean="none: a form of definition of the type theory, not one declaration"}
一个**归纳类型**$T$由有限个**构造函数**给出。每个构造函数都是一个函数，它的类型以$T$结尾，它的参数也可以是$T$本身的项。$T$的项，就是通过有限次应用这些构造函数得到的项。由不同构造函数得到的项互不相同，并且每个构造函数都是单射。
:::

类型`Day`有七个不带参数的构造函数。Lean 中的类型`Bool`类似，有两个构造函数：`false`和`true`。自然数的构造函数有一个参数，其类型就是正在定义的这个类型：`Nat.succ`接受一个自然数，并给出一个自然数。命令`#print`可以显示这个定义。

```lean
#print Nat
```

```text
inductive Nat : Type
number of parameters: 0
constructors:
Nat.zero : ℕ
Nat.succ : ℕ → ℕ
```

数字`3`表示`Nat.succ (Nat.succ (Nat.succ Nat.zero))`，不过 Lean 的内核为了提高速度，用二进制存储数字。@fig:typ-nat-tree把这一项画成由构造函数组成的链。

::: figure fig:typ-nat-tree {fig=f4-typ-nat-tree width=1.0}
`3 : ℕ`作为构造函数的树：`succ`应用三次，底部为`zero`。归纳类型的项是有限树，其节点为构造函数。
:::

@def:typ-inductive-type的最后一句是皮亚诺公理的内容：`succ n ≠ zero`；由`succ m = succ n`可得`m = n`。Lean 从类型的定义直接证明这两点，不需要公理。

```lean
example (n : ℕ) : n + 1 ≠ 0 := Nat.succ_ne_zero n
example (m n : ℕ) (h : m + 1 = n + 1) : m = n := Nat.succ.inj h
```

## 参数：列表和选项

归纳类型可以把一个类型作为参数。由`α`的项组成的列表，这种类型有两个构造函数：空列表，以及把一个项放在一个列表前面。

```lean
namespace F4

inductive MyList (α : Type) where
  | nil : MyList α
  | cons (a : α) (l : MyList α) : MyList α

#check MyList.cons 1 (MyList.cons 2 MyList.nil)

end F4
```

```text
MyList.cons 1 (MyList.cons 2 MyList.nil) : MyList ℕ
```

Lean 中的`List`有同样的两个构造函数，`List.nil`和`List.cons`，分别写作`[]`和`a :: l`。因此`[1, 2, 3]`就是`1 :: 2 :: 3 :: []`，即@fig:typ-list-tree中的树。

::: figure fig:typ-list-tree {fig=f4-typ-list-tree width=1.0}
把列表`[1, 2, 3]`画成由构造函数组成的树。每个`cons`节点有两个子节点：头，即一个类型为`ℕ`的项；尾，即一个类型为`List ℕ`的项。最后一段尾是`nil`。
:::

类型`Option α`有构造函数`none`和`some a`。它表示可能不存在的值，比如自然数的前驱，而`0`没有前驱。

```lean
def F4.pred? : ℕ → Option ℕ
  | 0 => none
  | n + 1 => some n

#eval (F4.pred? 0, F4.pred? 5)
```

```text
(none, some 4)
```

## 模式匹配

从归纳类型出发的函数，要对每个构造函数写一种情况，正如`Day.next`和`F4.pred?`那样。Lean 会检查这些情况是否覆盖了所有构造函数，如果有遗漏，就报错。一棵二叉树，每个节点上有一个数，可以用两个递归参数展示这种写法。

```lean
namespace F4

inductive BTree where
  | leaf : BTree
  | node (l : BTree) (a : ℕ) (r : BTree) : BTree

def BTree.sum : BTree → ℕ
  | leaf => 0
  | node l a r => l.sum + a + r.sum

def BTree.mirror : BTree → BTree
  | leaf => leaf
  | node l a r => node r.mirror a l.mirror

#eval (BTree.node (.node .leaf 1 .leaf) 2 .leaf).sum

end F4
```

```text
3
```

函数`sum`和`mirror`会在子树`l`和`r`上调用自身。这样的定义是递归；@sec:typ-recursion说明了 Lean 为什么接受它。

## 逻辑作为归纳类型

@sec:typ-propositions中的联结词也是归纳类型，它们定义在`Prop`中。类型`Or a b`有两个构造函数，而`False`没有构造函数。

```lean
#print Or
#print False
```

```text
inductive Or : Prop → Prop → Prop
number of parameters: 2
constructors:
Or.inl : ∀ {a b : Prop}, a → a ∨ b
Or.inr : ∀ {a b : Prop}, b → a ∨ b
inductive False : Prop
number of parameters: 0
constructors:
```

这就解释了这些规则。`a ∨ b`的一个证明是由两个构造函数之一构造出来的，所以要使用这个证明，就得为每种情况各给一种处理方式（@fig:typ-or-cases）。`False`的证明本应由某个构造函数构造出来，但这样的构造函数并不存在；因此，从`False`出发的函数不需要分情况，而且它可以有任意类型。类型`And a b`有一个带两个参数的构造函数；类型`Exists P`也有一个构造函数，它接受一个见证`w`和`P w`的一个证明。相等是一个归纳类型，它唯一的构造函数是`Eq.refl`，`rfl`就使用这个构造函数。

::: figure fig:typ-or-cases {fig=f4-typ-or-cases width=1.0}
`a ∨ b` 的证明是两个盒子中的一个：`Or.inl ha` 或 `Or.inr hb`。要从该证明推出 `c`，需给出从每个盒子到 `c` 的一个函数。两条箭头在 `c` 相遇，而该点就是 `Or.elim`。
:::

只有一个构造函数的类型叫做*结构*。它的参数就是字段，Lean 为每个字段取一个名字，并提供一个投影，比如`And`的`h.1`和`h.2`。第4章就是这样构造代数中的结构的。

归纳类型也可以是一族类型，由项来索引。自然数`ℕ`上的顺序`m ≤ n`就是这样的一族类型`Nat.le m n`，它有两个构造函数：`n ≤ n`，以及一个从`n ≤ m`到`n ≤ m + 1`的构造函数。@exr:typ-even就用这种方式定义了偶数。

::: check chk:typ-inductive
1. 一个归纳类型有构造函数`a`、`b`和`c`，它们都没有参数。这个归纳类型有多少个项？
2. 给出`Option Bool`的构造器，并列出其所有项。
3. 为什么从`False`出发的函数可以一种情况都不写？
:::
