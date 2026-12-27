---
title: 归纳类型
---

系统T有一个归纳类型，其规则内建其中。证明助手则采用声明的方式，对其进行检查，并从中生成规则。F4将Lean中的声明读作类型的定义（@def:typ-inductive-type）；本节将其读作规则。

::: definition def:indt-declaration (归纳声明)
归纳声明赋予一个名称$T$，参数$(p_1 : P_1) \cdots (p_k : P_k)$，一个类型$s$，以及一组构造函数。写出$T\,\vec{p}$对于$T\,p_1 \cdots p_k$。每个构造函数有一个类型
$$ c : (a_1 : A_1) \to \cdots \to (a_m : A_m) \to T\,\vec{p}, $$
其中每个$A_l$可使用$\vec{p}$和$a_1, \dots, a_{l-1}$。一个论证$a_l$若是递归的，则$T$出现在$A_l$中。那么$A_l$必须具有形式$(y_1 : B_1) \to \cdots \to (y_r : B_r) \to T\,\vec{p}$，其中$T$不在任何$B_j$中，且$r = 0$是允许的。
:::

::: lean def:indt-declaration
:::

对递归参数的条件是严格正性，这是 @sec:indt-positivity 的主题。在 Lean 中，这种声明用 `inductive` 书写，参数写在名称之后，构造函数写在 `|` 之后。每个构造函数中的参数都相同，所以 Lean 将它们从构造函数的类型中省去，并使它们成为构造函数的隐式参数。Mathlib 有自己的 `Tree`，因此在打开 Mathlib 的情况下，把这个代码块放进一个命名空间：

```lean
inductive Tree (α : Type) where
  | leaf : Tree α
  | node (l : Tree α) (a : α) (r : Tree α) : Tree α
#check @Tree.node   -- {α : Type} → Tree α → α → Tree α → Tree α
```

本章中反复出现五个声明：`Nat`、`List α`、`Tree α`、`Bool`，配有构造函数`false`和`true`，以及没有构造函数的`Empty`。除`Tree`外，其余均属于Lean的核心部分。

## 四条规则

一个声明给出四条规则，仿照马丁-洛夫为他的理论中每个类型给出的四种规则，其中第四条称为等式规则 [@martinlof1984]。对 `Tree α` 来说，它们是下面这些，其中动机 $C$ 是树上的一个类型族。

1. 组成：每个`Tree α : Type`对应一个`α : Type`。
2. 引入：有 `Tree.leaf : Tree α`，以及对 `l r : Tree α` 和 `a : α` 有 `Tree.node l a r : Tree α`。
3. 消去：给定 `z : C Tree.leaf` 和一个函数 `s`，它由 `l`、`a`、`r` 以及 `C l` 和 `C r` 的值给出 `C (Tree.node l a r)`，对每棵树 `t` 可得 `C t` 的一个值。
4. 计算：规则 3 的函数在 `Tree.leaf` 处给出 `z`，把 `s l a r` 作用于 `l` 和 `r` 处的值，在 `Tree.node l a r` 处得到结果。

形成规则和引入规则就是声明本身。消去规则是一个新常量，即该类型的**消去子**，它的类型陈述了这条规则，而计算规则就是它内核中的步骤。Lean 把 $T$ 的消去子称为递归器 `T.rec`。“递归器”这一名称强调用于定义函数，“消去子”则指该规则在逻辑中的位置，与第三章的消去规则并列。Lean 由它构造出其他消去子，例如 `T.casesOn`，它去掉归纳假设。

两个极值情况展示了规则的内容。`Bool`有两个无参数的构造函数，因此其消去法则需要一个在`false`处的值和一个在`true`处的值：它是条件表达式，其类型可能依赖于该值。`Empty`没有构造函数，因此消去法则无需分情况：

```lean
#check @Empty.rec   -- Empty.rec : (motive : Empty → Sort u_1) → (t : Empty) → motive t
```

从`Empty`的一项可得到每一类项。命题`False`在`Prop`中具有相同的断言，其消去规则是第三章的规则：从$\bot$可推出任何命题。动机是显而易见的，因为没有任何情况决定它。

本章程序以接近Lean的语法读取声明，每个构造类型均完整写出。`ParseDecl`将二叉树表示为

```text
inductive Tree (α : Type) | leaf : Tree α | node : (l : Tree α) → (a : α) → (r : Tree α) → Tree α
```

并且`Chapter`以这种形式保留了本章的声明，其中包含@sec:indt-positivity中的不良项。
