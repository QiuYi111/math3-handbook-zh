---
title: 归纳声明
---

第8章把声明读作规则。在内核把这些规则加入环境之前，它先检查这些规则是否保持演算的一致性。然后，它把互递归声明和嵌套声明化简为普通的那种。

::: definition def:cic-inductive (声明的条件)
设$\mathcal{E}$是良构环境。$T$的一个声明，带参数$(\vec{p} : \vec{P})$和类型构造器
$$ T : (\vec{p} : \vec{P}) \to (\vec{\imath} : \vec{I}) \to \mathrm{Sort}\,\ell, $$
带构造器$c_j : (\vec{p} : \vec{P}) \to (a_1 : A_1) \to \cdots \to (a_m : A_m) \to T\,\vec{p}\,\vec{e}$，在$\mathcal{E}$中是可容许的，当：

1. $T$的类型是$\mathcal{E}$中的一个类型；
2. 每个$c_j$的类型，在把$T$作为公理加入后的$\mathcal{E}$中，是一个类型；
3. 每个构造器以及其中每次出现的$T$，都依次以$\vec{p}$作为最先的实参，从而参数是一致的；
4. $T$在每个$A_i$中严格正（@def:indt-positive）；
5. 如果$\ell > 0$，那么每个$A_i$的类型都是$\mathrm{Sort}\,u_i$，且$u_i \le \ell$。

于是@def:indt-recursor的递归子$T.\mathrm{rec}$显式地接收所有实参，顺序是：参数、动机、小前提、指标、主前提。如果$\ell > 0$，它的动机在每个层级$u$处以$\mathrm{Sort}\,u$结尾；如果$\ell = 0$，则以`Prop`结尾。
:::

::: lean def:cic-inductive
:::

条件5是宇宙约束，它不适用于参数：`List (α : Type) : Type`是可容许的。`Big : Type`的构造器`Big.mk : Type → Big`违反该约束，因为`Type`的排序是`Type 1`。Lean 4.36.0拒绝`Big`：`Big.mk`的参数类型是宇宙层级2上的`Type`，而层级2不大于也不等于层级1，即`Big`的层级。如果允许`Big`，类型`Type`就会落在`Type`之内，第10章的悖论就会随之而来。在`Prop`中不需要这个约束，因为非直谓排序可以容纳任何东西。作为代替，动机受到限制：在本章的内核中，`Prop`中的类型只能消去到`Prop`。Lean允许某些命题，例如`Eq`和`Acc`，消去到每个排序，第10章说明了是哪些命题。

本章的内核按这个顺序检查五个条件。它拒绝`chapter.go`中`Rejected`的四个声明：

```text
rejected: positivity: D.lam, argument 1 of type D → D: D occurs to the left of an arrow, in D
rejected: positivity: Rose.node, argument 1 of type List Rose: Rose occurs inside an argument of List, in List Rose
rejected: Big.mk: the argument A : Type lives in Type 1, above Type
rejected: positivity: V.mk returns V Nat: the parameter α is replaced by Nat
```

第二行拒绝了Lean所接受的声明。本节其余部分展示如何将它化约为满足@def:cic-inductive的声明。

**互归纳类型**一同声明，每一个都可能出现在其他类型的构造器中。偶性和奇性就是这样一对：

```lean
mutual
  inductive Even : Nat → Prop
    | zero : Even 0
    | succ : (n : Nat) → Odd n → Even (n + 1)
  inductive Odd : Nat → Prop
    | succ : (n : Nat) → Even n → Odd (n + 1)
end
```

Lean 4.36.0给`Even.rec`两个动机：`motive_1`用于`Even`，`motive_2`用于`Odd`，并且三个构造器各有一个小前提。Lean的内核按原样检查互递归声明。由下一个结果可知，它们不添加任何新东西。

::: proposition prop:cic-mutual (把互递归类型作为一个族) {lean="none: this library has only the example of trees and forests, not the general case"}
设$T_1, \dots, T_n$是互归纳类型，参数为$\vec{p} : \vec{P}$，没有指标，每个都在$\mathrm{Sort}\,\ell$中。设$K$是`Type`中的归纳类型，有$n$个构造器$k_1, \dots, k_n$，没有实参。设$U : (\vec{p} : \vec{P}) \to K \to \mathrm{Sort}\,\ell$（下文$\vec{p}$隐含）是这样的族：对每个$T_j$的每个构造器$c$，它有一个构造器$c'$。构造器$c'$的实参与$c$相同，但每个$T_m$替换为$U\,k_m$，并且以$U\,k_j$结尾。那么，带构造器$c'$的$T_j := U\,k_j$满足互递归声明的规则。构造器的类型是正确的，并且互递归及其ι规则可以由$U.\mathrm{rec}$定义，其中每个ι规则按转换都是等式。
:::

::: proof
由$U$的定义，构造子的类型是正确的。取动机$M_j : T_j \to \mathrm{Sort}\,u$用于$j = 1, \dots, n$。对指标分情形定义$U$的动机$M$，其使用$K.\mathrm{rec}$，可消去至任意种类，从而得到差一个 β 转换的$M\,k_j\,t \to_\iota M_j\,t$。用于$c'$、动机为$M$的$U.\mathrm{rec}$的小前提，与用于$c$、动机为$M_1, \dots, M_n$的相互递归子的小前提可转换。令$T_j.\mathrm{rec}$为$\lambda \vec{f}\,t.\,U.\mathrm{rec}\,M\,\vec{f}\,k_j\,t$。$U.\mathrm{rec}$在$c'\,\vec{a}$上的一个 ι-步，给出$c$的情形，它作用于$\vec{a}$以及递归变元$a_l : U\,k_m$的假设$U.\mathrm{rec}\,M\,\vec{f}\,k_m\,a_l$。差一个 β 转换，这些就是$T_m.\mathrm{rec}\,\vec{f}\,a_l$，由此可得相互递归子的 ι-规则。
:::

对于两个类型，指标可以是`Bool`。本章的内核用这种方式声明树和森林，其中`TF Bool.true`表示树，`TF Bool.false`表示森林，即树的列表：

```text
inductive TF : Bool → Type | node : (cs : TF Bool.false) → TF Bool.true | nil : TF Bool.false | cons : (t : TF Bool.true) → (f : TF Bool.false) → TF Bool.false
```

并打印递归子，用一个动机$\Pi(a : \mathrm{Bool}).\,\mathrm{TF}\,a \to \mathrm{Type}$代替Lean中的两个动机。

::: definition def:cic-nested (嵌套归纳类型)
设$F$是在$T$之前声明的归纳类型。当$T$的某个构造器的某个实参的类型包含$F\,\vec{q}$，且$T$作为参数出现在$\vec{q}$中时，$T$的声明是一个**嵌套归纳类型**。如果按下面的方法用新类型替换$F\,\vec{q}$后，得到可容许的互递归声明，那么这个声明是可容许的。
:::

::: lean def:cic-nested
:::

玫瑰树是第一个例子：`inductive Rose | node : List Rose → Rose`，其中一棵树包含一个子树列表。`Rose`在`List Rose`中的出现并非严格正向的，按照@def:indt-positive的含义，仅允许在头部使用$T$。这种情形无害，因为`List`仅在其参数的严格正向位置上使用它。Lean将`List Rose`替换为一个新的类型`RoseList`，该类型具有`List`的构造函数，并检查相互依赖关系。对于`#check @Rose.rec`，Lean 4.36.0会打印

```text
@Rose.rec : {motive_1 : Rose → Sort u_1} → {motive_2 : List Rose → Sort u_1} →
  ((a : List Rose) → motive_2 a → motive_1 (Rose.node a)) → motive_2 [] →
  ((head : Rose) → (tail : List Rose) → motive_1 head → motive_2 tail → motive_2 (head :: tail)) →
  (t : Rose) → motive_1 t
```

第二个动机和最后两个小前提来自这一对互递归类型，其中`RoseList`被翻译回`List Rose`。@fig:cic-nested给出了这个翻译。

::: figure fig:cic-nested {fig=f7-cic-nested width=1.0}
一个嵌套类型及其相互转换。左图：`Rose`有一个构造函数，其参数为`List Rose`。右图：一个互译类型对`Rose`和`RoseList`，其中`RoseList`包含`List`的每个构造函数的副本，参数设为`Rose`。`RoseList`与`List Rose`之间的映射把每个构造函数映射到名称相同的构造函数。
:::

::: theorem thm:cic-nested-reduction (嵌套类型是互译类型) {lean="none: this library has only the example of lists of trees, not the general case"}
设$F$是一个带一个参数$\alpha$且无索引的归纳类型，其中$\alpha$只以严格正的方式出现，其递归参数的类型为$F\,\alpha$。设$T$是嵌套类型，其构造函数的参数中含有$F\,T$。设$T'$和$F'$是一个互译类型对，其中$T$的构造函数中的每个$F\,T$变成$F'$。对于$F$的每个构造函数，类型$F'$有一个对应的构造函数，其中$\alpha$被替换为$T'$，$F\,\alpha$被替换为$F'$。则存在映射$\varphi : F' \to F\,T'$和$\psi : F\,T' \to F'$，使得对所有$x$和$y$，$\psi\,(\varphi\,x) = x$和$\varphi\,(\psi\,y) = y$在`Eq`中成立。
:::

::: proof
用互译类型对的递归器定义$\varphi$，在$T'$处的动机是$T'$，在$F'$处的动机是$F\,T'$。每种情形把$T'$中的一个元素映到它自身，并把$F'$的构造函数$d'$映到$F$的构造函数$d$，其中类型为$F'$的递归参数换成了它们的像。用$F$在参数$T'$处的递归器定义$\psi$，方向相反：$d$映到$d'$，每个递归参数映到它的像。两者都良类型，因为$F'$的每个构造函数的每个参数，其类型都与$F$中对应参数的类型相同，其中在$\alpha$处有$T'$，在$F\,\alpha$处有$F'$。

对于$\psi\,(\varphi\,x) = x$，用互译类型对的递归器映到`Prop`，在$F'$处的动机是$\lambda x.\,\psi\,(\varphi\,x) = x$，在$T'$处的动机为真。在$d'\,\vec{a}$的情形，两次ι步给出$\psi\,(\varphi\,(d'\,\vec{a})) \equiv d'\,\vec{b}$，其中当$a_i$是递归参数时$b_i = \psi\,(\varphi\,a_i)$，否则$b_i = a_i$。归纳假设给出$b_i = a_i$，同余性推出该等式。$\varphi\,(\psi\,y) = y$的证明相同，对$y$归纳，用$F$的递归器映到`Prop`。
:::

Lean 内核把`Rose`按互译类型对检查，其中`List Rose`对应$F'$，并把递归器和它的ι规则的类型翻译回来。映射$\varphi$和$\psi$表明翻译不丢失任何东西。

::: check chk:cic-inductives
1. `inductive W (α : Type) : Type 1 | mk : (α → Type) → W α`是否可接受？由哪个条件决定？
2. `RoseList`有哪些构造函数，它们的类型各是什么？
:::
