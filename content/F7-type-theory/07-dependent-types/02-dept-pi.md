---
title: Π型
---

在依赖类型中，一个类型可以包含变量，因此除了$\Gamma \vdash t : A$（@def:stlc-typing）之外，判断$\Gamma \vdash A : \mathrm{Type}$表示$A$在上下文$\Gamma$中是一个类型。上下文$x_1 : A_1, \dots, x_n : A_n$会每个变量仅声明一次，且每个$A_i$在它之前都是该上下文中的一个类型，因此$A_i$可以包含$x_1, \dots, x_{i-1}$。

::: definition def:dept-pi (Π型)
设 $\Gamma \vdash A : \mathrm{Type}$，且设 $B$ 是上下文 $\Gamma, x : A$ 中的一种类型。**Π型** $\Pi x{:}A.B$ 是将每个 $a : A$ 映射到 $B[x := a]$ 的一个项的函数类型。它的形成规则、引入规则和消去规则是
$$ \begin{gathered} \dfrac{\Gamma \vdash A : \mathrm{Type} \quad \Gamma, x : A \vdash B : \mathrm{Type}}{\Gamma \vdash \Pi x{:}A.B : \mathrm{Type}}\ \Pi\mathrm{F} \qquad \dfrac{\Gamma, x : A \vdash b : B}{\Gamma \vdash \lambda x{:}A.b : \Pi x{:}A.B}\ \Pi\mathrm{I} \\[8pt] \dfrac{\Gamma \vdash f : \Pi x{:}A.B \quad \Gamma \vdash a : A}{\Gamma \vdash f\,a : B[x := a]}\ \Pi\mathrm{E} \end{gathered} $$
它的计算规则是β规则$(\lambda x{:}A.b)\,a \to_\beta b[x := a]$。变量$x$在$B$和$b$中被绑定。
:::

::: lean def:dept-pi
:::

@fig:dept-pi将四则运算并列呈现。在$\Pi\mathrm{E}$中，$f\,a$的类型取决于论元$a$，而不仅取决于其类型。对于$\mathrm{cons}$和论元$\mathrm{succ}\,\mathrm{zero}$，它给出
$$ \mathrm{cons}\,(\mathrm{succ}\,\mathrm{zero}) : \mathrm{Nat} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero}) \to \mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero})). $$

::: figure fig:dept-pi {fig=f7-dept-pi width=1.0}
形成、引入、消去与计算规则的 Π 型。下图显示了$x$在$B$中不是自由变量的情况：Π 型是箭头，其规则与简单类型论一致。
:::

上下文的顺序很重要：在$n : \mathrm{Nat}, v : \mathrm{Vec}\,n$中，声明不能互换位置。直到@sec:dept-cube规定转换规则之前，经过计算后相等的类型被视为同一类型。

::: proposition prop:dept-arrow (箭头是Π型)
设$x$是不在$B$中自由出现的变量，用$A \to B$表示$\Pi x{:}A.B$。则规则$\Pi\mathrm{F}$、$\Pi\mathrm{I}$和$\Pi\mathrm{E}$是关于$A \to B$的函数类型规则，而规则$\to\mathrm{I}$和$\to\mathrm{E}$是简单类型论中这些规则的特例。
:::

::: proof
由于$x$在$B$中不是自由的，因此代入$B[x := a]$是$B$。所以$\Pi\mathrm{E}$由$f : A \to B$和$a : A$推出$f\,a : B$，这是$\to\mathrm{E}$。规则$\Pi\mathrm{I}$由$\Gamma, x : A \vdash b : B$推出$\lambda x{:}A.b : A \to B$，这是$\to\mathrm{I}$。在$\Pi\mathrm{F}$中，类型$B$未使用$x$，因此前提$\Gamma, x : A \vdash B : \mathrm{Type}$恰好当$\Gamma \vdash B : \mathrm{Type}$成立时成立。这使用了弱化与加强，即删除一个未使用的声明，这些规则在本章所有系统中均成立[@barendregt1992]。
:::

::: lean prop:dept-arrow
:::

在 Lean 中，`(x : A) → B x`是$\Pi x{:}A.B$，而`∀ n : Nat, P n`与`(n : Nat) → P n`（@sec:typ-dependent）是同一个项。

```lean
example : (∀ n : Nat, n + 0 = n) = ((n : Nat) → n + 0 = n) := rfl
example (P : Nat → Prop) (h : ∀ n, P n) : P 3 := h 3
```

根据命题作为类型（@def:typ-propositions-as-types），全称量词是进入`Prop`的Π型。

::: proposition prop:dept-forall-rules (全称量词的规则就是积类型的规则。)
设$A$为一个类型，设$P$为在$A$上的命题族，使得$\Gamma, x : A \vdash P\,x : \mathrm{Prop}$。将$\forall x{:}A.\,P\,x$读作$\Pi x{:}A.\,P\,x$，并将证明视为命题的项。则@def:fnd-forall-rules的规则${\forall}\mathrm{E}$是$\Pi\mathrm{E}$，规则${\forall}\mathrm{I}$及其特征变量条件（@def:fnd-eigenvariable）是$\Pi\mathrm{I}$。
:::

::: proof
对于$f : \Pi x{:}A.\,P\,x$和$a : A$，规则$\Pi\mathrm{E}$得到$f\,a : P\,a$，即${\forall}\mathrm{E}$。代入避免了捕获（@sec:ulc-substitution），因此该项始终是可代入的。

对于${\forall}\mathrm{I}$，设$b$是在上下文$\Gamma, x : A$中$P\,x$的一个证明。它的开放假设是上下文$\Gamma$中的证明变量$h : C$，且$x$出现在所有$\Gamma$之后，因此$x$在任何$C$中均不自由：这就是特征变量条件。然后$\Pi\mathrm{I}$推出$\lambda x{:}A.b : \Pi x{:}A.\,P\,x$。反之，若$x$在某个开放假设$h : C$中是自由的，则$x$在$h$之前被声明，且$\Pi\mathrm{I}$仅绑定上下文中的最后一个变量。因此该规则无法绑定$x$，因为特征变量条件要求如此。
:::

::: lean prop:dept-forall-rules
:::

::: check chk:dept-pi
1. 给出$\mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil}$的类型，每次使用$\Pi\mathrm{E}$时都说明其类型。
2. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n \to \mathrm{Nat}$是箭头类型吗？
3. 为何情境$v : \mathrm{Vec}\,n, n : \mathrm{Nat}$无法出现？
:::
