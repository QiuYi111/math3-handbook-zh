---
title: 递归器
---

归纳原理为每个构造子对应一个情况，每个构造子的参数对应一个论元，每个递归参数对应一个归纳假设。本节将此方法精确化，证明其步骤保持类型，并将归纳理解为命题中的递归器。

::: definition def:indt-recursor (递归器)
取一个如@def:indt-declaration所示的声明。动机是一个类型族`motive : T p⃗ → Sort v`。对于构造函数$c : (a_1 : A_1) \to \cdots \to (a_m : A_m) \to T\,\vec{p}$，其小前提的类型是
$$ M_c = (a_1 : A_1) \to \cdots \to (a_m : A_m) \to H_{l_1} \to \cdots \to H_{l_q} \to \mathrm{motive}\,(c\,\vec{a}), $$
其中$l_1 < \cdots < l_q$是递归参数；当$A_l = (\vec{y} : \vec{B}) \to T\,\vec{p}$在$r \ge 0$时$\vec{y}$，且$H_l = (\vec{y} : \vec{B}) \to \mathrm{motive}\,(a_l\,\vec{y})$。对$c_1, \dots, c_n$的构造函数，$T$的递归器是一个常量，其类型为
$$ T.\mathrm{rec} : \{\vec{p}\} \to \{\mathrm{motive}\} \to M_{c_1} \to \cdots \to M_{c_n} \to (t : T\,\vec{p}) \to \mathrm{motive}\,t. $$
它的步骤是$c_j$，在情况$f_1, \dots, f_n$中为$\vec{f}$。
$$ T.\mathrm{rec}\,\vec{f}\,(c_j\,\vec{a}) \to f_j\,\vec{a}\,h_{l_1} \cdots h_{l_q}, \qquad h_l = \lambda \vec{y}.\,T.\mathrm{rec}\,\vec{f}\,(a_l\,\vec{y}). $$
:::

::: lean def:indt-recursor
:::

这些步骤是$T$的 ι 规则，它们共同构成 **ι-归约**，即消去子的计算。对于$r = 0$，项$h_l$是$T.\mathrm{rec}\,\vec{f}\,a_l$。在系统 T 中，$R_A\,a\,g\,n$是`Nat.rec (motive := fun _ => A) a g n`，其两个@def:indt-system-t步骤是`Nat`的 ι 规则。对于任意动机的`Nat`，定义给出@def:typ-recursor的 F4，而 ι 规则给出@thm:typ-nat-rec的两个方程。@fig:indt-recursor给出了配方。

::: figure fig:indt-recursor {fig=f7-indt-recursor width=1.0}
递归类型的配方。参数变为隐式参数，接着是动机，然后为每个构造器附上一个次要前提，最后是主要前提 $t$。一个次要前提复制其构造器的参数，为每个递归参数添加一个假设，并以该构造器的动机结束。
:::

`Minor`中的`examples/F7/indt`遵循此定义，并按 Lean 的方式命名各假设：

```go file=examples/F7/indt/recursor.go region=indt-recursor
// Minor gives the case of the recursor for the constructor c: its arguments,
// a hypothesis for each recursive one, and the motive at c.
func (d *Decl) Minor(c Ctor) *Ty {
    args, res := d.Args(c)
    bs := append([]Binder{}, args...)
    for _, a := range args {
        if !d.Recursive(a) {
            continue
        }
        ys, r := named(a.Ty)
        var yv []*Ty
        for _, y := range ys {
            yv = append(yv, Name(y.Name))
        }
        ih := App("motive", append(d.indices(r), App(a.Name, yv...))...)
        bs = append(bs, Binder{Name: a.Name + "_ih", Ty: Close(ys, ih)})
    }
    goal := App("motive", append(d.indices(res), d.ctorApp(c, args))...)
    return Close(bs, goal)
}
```

在二叉树上，`indt -decl Tree`打印声明、判定结果`strictly positive`，然后

```text
Tree.rec : {α : Type} → {motive : Tree α → Sort u} → motive Tree.leaf → ((l : Tree α) → (a : α) → (r : Tree α) → motive l → motive r → motive (Tree.node l a r)) → (t : Tree α) → motive t
  Tree.rec leaf node Tree.leaf ⟶ leaf
  Tree.rec leaf node (Tree.node l a r) ⟶ node l a r (Tree.rec leaf node l) (Tree.rec leaf node r)
```

以及兰兰，在设置`set_option pp.fieldNotation false`后，为`#check @Tree.rec`打印相同的类型，为`Sort u_1`打印`Sort u`。函数类型的递归参数为每个值获得一个假设：程序的类型`Ord`有构造函数`zero`、`succ`和`lim (f : Nat → Ord)`，而`lim`对应的分支是`(f : Nat → Ord) → ((a : Nat) → motive (f a)) → motive (Ord.lim f)`。

::: theorem thm:indt-recursor-type (递归器的类型)
与@def:indt-declaration中的声明一样，每条 ι 规则都保持类型：若左边有某个类型，则右边有相同的类型，即$\mathrm{motive}\,(c_j\,\vec{a})$。
:::

::: proof
设左边$T.\mathrm{rec}\,\vec{f}\,(c_j\,\vec{a})$具有一个类型，其参数和动机已给出。则每个$f_i$具有类型$M_{c_i}$，且$c_j\,\vec{a} : T\,\vec{p}$，因此每个$a_l$具有类型$A_l$，其中先前的参数已被代入。根据应用规则，左边具有类型$\mathrm{motive}\,(c_j\,\vec{a})$。

在右边，将$f_j : M_{c_j}$应用于$a_1, \dots, a_m$得到类型$H_{l_1} \to \cdots \to H_{l_q} \to \mathrm{motive}\,(c_j\,\vec{a})$，并且把给定的$\vec{a}$代入每个$H_l$；这是允许的，因为假设排在$M_{c_j}$中所有参数之后。剩下的是证明$h_l : H_l$。设$A_l = (\vec{y} : \vec{B}) \to T\,\vec{p}$。在绑定$\vec{y} : \vec{B}$之下，项$a_l\,\vec{y}$具有类型$T\,\vec{p}$，所以$T.\mathrm{rec}\,\vec{f}\,(a_l\,\vec{y}) : \mathrm{motive}\,(a_l\,\vec{y})$，而对$\vec{y}$作抽象得到$h_l : H_l$。因此右边的类型是$\mathrm{motive}\,(c_j\,\vec{a})$。
:::

::: lean thm:indt-recursor-type
:::

假设$H_l$是递归调用$h_l$的类型，这一步骤不再需要别的，所以动机可以是任意的类型族，同一个递归器既用于函数也用于证明。

## 对值的步骤

@fig:indt-iota展示了列表`[1, 2]`上的一个 ι 步。结果中的递归调用作用在更短的列表上，所以这些调用最终会停止。

::: figure fig:indt-iota {fig=f7-indt-iota width=1.0}
列表上的一个 ι 步。在`List.cons 1 [2]`处的递归器变为把分支`f`应用于表头、表尾，以及表尾上的递归器。根部的`cons`（橙色）被消去，表尾（蓝色）出现两次：一次作为`f`的参数，一次在递归器之下。
:::

::: proposition prop:indt-iota (每个构造函数对应一步 ι 步) {lean="none: the iota steps on the syntax of terms are not defined in Lean, where the recursor is a function"}
设$T$的构造函数的递归参数都具有形式$T\,\vec{p}$，且$r = 0$。设$v$是由构造函数构成的闭项，并设$|v|$是$T$的构造函数在$v$中出现的次数。设$\vec{f}$为变量。那么从$T.\mathrm{rec}\,\vec{f}\,v$出发的每串 ι 步都是有限的，并且每条最长的 ι 步串都有恰好$|v|$步，终止于一个不含递归器的项。
:::

::: proof
定义项的权重为$\sum |u|$，即其中$T.\mathrm{rec}\,\vec{f}\,u$的出现次数之和。每个这样的$u$都是$v$的子项，类型为$T\,\vec{p}$，所以它以构造函数开头。在$T.\mathrm{rec}\,\vec{f}\,(c\,\vec{a})$处执行一个 ι 步，会去掉权重$|c\,\vec{a}| = 1 + \sum_l |a_l|$，并加上$\sum_l |a_l|$，即调用项$h_l = T.\mathrm{rec}\,\vec{f}\,a_l$的权重；$c$的其他参数不属于类型$T\,\vec{p}$，不含递归器。因此每一步恰好使权重减少 1。含有递归器的项权重为正，并且存在 ι 可归约式，因为它的$u$以构造函数开头。第一项的权重是$|v|$，所以每条最长序列都恰好有$|v|$步，终止于权重 0，不再含递归器。
:::

在系统T中，数字$\underline{n}$有$n + 1$个构造函数，并且`TestSystemT`检验$R_{\mathbb{N}}\,0\,(\lambda k.\lambda r.S\,(S\,r))\,\underline{n}$执行了$n + 1$个ι步。

## 归纳法

当动机落在`Prop`时，构造函数的案例相当于归纳法的证明，而递归函数证明对每一个值都成立。

::: proposition prop:indt-induction (归纳与唯一性)
1. 对于动机`motive : T p⃗ → Prop`，$T.\mathrm{rec}$的类型就是$T$的结构归纳原理：如果该性质在每一个递归参数处成立时就在$c\,\vec{a}$处成立，那么它对每一个$t$都成立。
2. 设 `motive : T p⃗ → Sort v`，分情况讨论 $\vec{f}$，且设 $g : (t : T\,\vec{p}) \to \mathrm{motive}\,t$满足 ι 规则作为方程：$g\,(c_j\,\vec{a}) = f_j\,\vec{a}\,(\lambda \vec{y}.\,g\,(a_l\,\vec{y}))_l$对每个 $j$及所有 $\vec{a}$成立。则 $g\,t = T.\mathrm{rec}\,\vec{f}\,t$对每一个 $t$成立，给定函数扩展性。
:::

::: proof
第一部分是@def:indt-recursor读作$\mathrm{motive}\,t$一个命题：$M_c$是$c$的情况，且$H_l$在$a_l$处为前提。

对于第 2 部分，用第 1 部分以动机`fun t => g t = T.rec f⃗ t`来证明$g\,t = T.\mathrm{rec}\,\vec{f}\,t$。在$c_j\,\vec{a}$处，各假设给出$g\,(a_l\,\vec{y}) = T.\mathrm{rec}\,\vec{f}\,(a_l\,\vec{y})$对所有$\vec{y}$成立，所以由函数外延性得到$\lambda \vec{y}.\,g\,(a_l\,\vec{y}) = h_l$；当$r = 0$时不需要它。于是
$$ g\,(c_j\,\vec{a}) = f_j\,\vec{a}\,(\lambda \vec{y}.\,g\,(a_l\,\vec{y}))_l = f_j\,\vec{a}\,(h_l)_l = T.\mathrm{rec}\,\vec{f}\,(c_j\,\vec{a}), $$
这由$g$的方程和 ι 规则得出。
:::

::: lean prop:indt-induction
:::

对于`Nat`，第 2 部分就是@thm:typ-nat-rec中的唯一性。在 Lean 中，对列表的归纳证明是使用`List.rec`并取动机位于`Prop`中，而 ι 步是一个定义等式，由`rfl`证明：

```lean
theorem append_nil' {α : Type} (l : List α) : l ++ [] = l :=
  List.rec (motive := fun l => l ++ [] = l) rfl (fun x _ ih => congrArg (x :: ·) ih) l

example {α β : Type} (a : β) (f : α → List α → β → β) (x : α) (xs : List α) :
    List.rec (motive := fun _ => β) a f (x :: xs) = f x xs (List.rec (motive := fun _ => β) a f xs) := rfl
```

`x :: xs`的情况在执行`List.append`后具有类型`x :: (xs ++ []) = x :: xs`，而`congrArg`从中得到`ih : xs ++ [] = xs`。

::: check chk:indt-recursor
1. `Ord.rec`有多少个小前提？每个小前提接受哪些假设？
2. 在`Nat.succ n`处写出`Nat.rec`的 ι 规则。
:::
