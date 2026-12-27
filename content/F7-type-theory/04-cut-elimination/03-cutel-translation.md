---
title: 自然演绎与序式
---

本节把第三章的证明项，也就是自然演绎的推导，转换为LJ + Cut的推导，再转换回来，并说明切割从哪里来。

全节中，$\Gamma = A_1, \ldots, A_n$，且$g$是变量互异的上下文$x_1 : A_1, \ldots, x_n : A_n$，因此带$g \vdash M : C$的证明项$M$是从假设$\Gamma$（@thm:cuho-curry-howard）推出$C$的推导。

## 从项到序式

引入规则变成其联结词的右规则。消去$E[N]$（主部$N$的类型为$A$，记法见@sec:cuho-normalization）变成$A$的左规则。若$N$是变量$y$，则$A$已在左侧，左规则作用于它。否则，$N$的推导给出$\Gamma \Rightarrow A$，对$A$做一次切割就把$A$放到左侧。

::: theorem thm:cutel-translation (自然演绎与LJ系统)
1. 若$g \vdash M : C$，则$\Gamma \Rightarrow C$在LJ + Cut中有推导，其中$M$的主部不是变量的每次消去对应一次切割。
2. 若$\Gamma \Rightarrow C$在LJ + Cut中有推导，则存在证明项$M$使$g \vdash M : C$；若该推导不含切割，则$M$是正规的。

所以$\Gamma \Rightarrow C$在LJ + Cut中可导出，当且仅当$C$能从$\Gamma$经直觉主义推导得到。
:::

::: proof
第一部分：对$M$归纳。类型为$C$的变量给出$\Gamma \Rightarrow C$，其中$C$在$\Gamma$中，这由@lem:cutel-identity导出。若$M = \lambda x{:}A.N$，归纳假设从$N$得到$\Gamma, A \Rightarrow B$，再由$\mathrm{R}{\to}$得到$\Gamma \Rightarrow A \to B$。对偶与注入同理，分别用$\mathrm{R}{\wedge}$、$\mathrm{R}{\vee}_1$和$\mathrm{R}{\vee}_2$。

设$M = E[N]$是一次消去，其主部$N$是变量$y : A$，因此$\Gamma = \Gamma', A$。若$M = y P$且$A = B \to C$，归纳假设从$P$得到$\Gamma \Rightarrow B$，@lem:cutel-identity得到$\Gamma', C \Rightarrow C$，$\mathrm{L}{\to}$得到$\Gamma \Rightarrow C$。若$M = \operatorname{fst} y$且$A = C \wedge B$，则在恒等序式$\Gamma', C, B \Rightarrow C$上用$\mathrm{L}{\wedge}$得到$\Gamma \Rightarrow C$，$\operatorname{snd} y$同理。若$M = \operatorname{abort}_C y$，则$A = \bot$，且$\mathrm{L}{\bot}$得到$\Gamma \Rightarrow C$。若$M = \operatorname{case} y \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} z \Rightarrow N_2$且$A = B_1 \vee B_2$，归纳假设给出$\Gamma, B_1 \Rightarrow C$和$\Gamma, B_2 \Rightarrow C$；然后$\mathrm{L}{\vee}$得到含两个$A$副本的$\Gamma, A \Rightarrow C$，收缩（@thm:cutel-admissible）得到$\Gamma \Rightarrow C$。

若主部$N$不是变量，归纳假设从$N$得到$\Gamma \Rightarrow A$。把前一段构造中的$y$换成$A$的一个新副本，就得到$\Gamma, A \Rightarrow C$；它从$M$的其他部分取用的推导，通过弱化（@lem:cutel-weaken）得到额外的$A$。对$A$做一次切割得到$\Gamma \Rightarrow C$。这是唯一进行切割的地方。该证明用到收缩和弱化，@thm:cutel-admissible和@lem:cutel-weaken为LJ给出了它们。同样的证明在带切割规则的LJ中也成立，因为切割规则的前提和结论具有相同的上下文。

第二部分：对推导归纳，每条规则对应一个项。$\mathrm{Ax}$给出类型为$p$的变量，上下文$g$；$\mathrm{L}{\bot}$给出对应$y : \bot$的$\operatorname{abort}_C y$。右规则给出引入。对左规则，设$y : A$是上下文中主公式$g$的变量，$g'$是去掉该主公式后的上下文$g$。若$\mathrm{L}{\wedge}$的前提（$A = B \wedge D$）在$g', x_1 : B, x_2 : D$中有项$N$，则取$N[x_1 := \operatorname{fst} y][x_2 := \operatorname{snd} y]$。若$\mathrm{L}{\vee}$的两个前提有项$N_1$和$N_2$，则取$\operatorname{case} y \operatorname{of} \operatorname{inl} x_1 \Rightarrow N_1 \mid \operatorname{inr} x_2 \Rightarrow N_2$。若$\mathrm{L}{\to}$的前提（$A = B \to D$）分别在$g$中有项$S$、在$g', x : D$中有项$N$，则取$N[x := y S]$。对$D$做切割，前提项$N$在$g$中和$P$在$g, x : D$中，得到$(\lambda x{:}D.P) N$。由第三章的类型规则和代入引理（@prop:stlc-substitution），每个项的类型都是$C$。

若推导中没有切割，这个构造产生的每次消去都是$\operatorname{fst} y$、$\operatorname{snd} y$、$y S$、对$y$的case分析或对$y$的中止，且主部都是变量$y$。代入只把$\operatorname{fst} y$、$\operatorname{snd} y$和$y S$代入变量。因此，$M$的每次消去，其主部要么是变量，要么是前三类消去，绝不会是引入、case分析或中止，所以$M$没有绕道（@def:cuho-detour）。

定理的最后一句话由第1部分和第2部分以及@thm:cuho-curry-howard得出。
:::

::: lean thm:cutel-translation
:::

第一部分是函数`FromTerm`，它检查项的类型并调用`fromTerm`。函数`fromTerm`的辅助函数`left`构建消去规则的左规则，如证明所示。当主部不是变量时，先对其类型作切割，然后`left`用它弱化其他部分的推导：

```go file=examples/F7/seq/translate.go region=cutel-from-nd
// fromTerm is FromTerm for a term that has a type in g, and so has each of its parts.
func fromTerm(g cuho.Context, m *cuho.Term) *Deriv {
    gamma := make([]*P, len(g))
    for i, b := range g {
        gamma[i] = b.Type
    }
    c, _ := cuho.TypeOf(g, m)
    ext := func(x string, a *P) cuho.Context {
        return append(append(cuho.Context{}, g...), cuho.Binding{Name: x, Type: a})
    }
    switch m.Kind {
    case cuho.Var:
        return Id(without(gamma, c), c)
    case cuho.Lam:
        return mk(gamma, c, RImp, nil, fromTerm(ext(m.X, m.T), m.M))
    case cuho.Pair:
        return mk(gamma, c, RAnd, nil, fromTerm(g, m.M), fromTerm(g, m.N))
    case cuho.Inl:
        return mk(gamma, c, ROr1, nil, fromTerm(g, m.M))
    case cuho.Inr:
        return mk(gamma, c, ROr2, nil, fromTerm(g, m.M))
    }
    // an elimination: the left rule for its major premise, of type a. If the major premise is a variable, a is in Γ
    // and the left rule acts on it. Otherwise a cut on a comes first, whose right premise Γ, a ⇒ C ends with the
    // left rule.
    a, _ := cuho.TypeOf(g, m.M)
    if m.M.Kind == cuho.Var {
        return left(g, gamma, m, a, c, false)
    }
    return mk(gamma, c, Cut, a, fromTerm(g, m.M), left(g, with(gamma, a), m, a, c, true))
}
```

第二部分是文件`translate.go`中的函数`ToTerm`，它逐条沿用证明规则，并按遇到的顺序命名新变量$x_1$、$x_2$、……。

## 割是一次迂回。

取@fig:cuho-detour中的项$\lambda x{:}p \wedge q.\operatorname{fst} \langle \operatorname{snd} x, \operatorname{fst} x \rangle$。其消去$\operatorname{fst}$以该对为主部，因此翻译在该对的类型$q \wedge p$上作一次割。命令`seq -cut`翻译一个闭项并打印推导：

```text
R→   ⇒ p ∧ q → q
  Cut  p ∧ q ⇒ q   cut formula q ∧ p
    R∧   p ∧ q ⇒ q ∧ p
      L∧   p ∧ q ⇒ q
        Ax   p, q ⇒ q
      L∧   p ∧ q ⇒ p
        Ax   p, q ⇒ p
    L∧   p ∧ q, q ∧ p ⇒ q
      Ax   p ∧ q, q, p ⇒ q
rules 9, cuts 1
```

割的左前提以$\mathrm{R}{\wedge}$结束，是$q \wedge p$的引入；右前提以$\mathrm{L}{\wedge}$作用于$q \wedge p$结束，是消去。一般而言，第一类迂回（@def:cuho-detour）是一种消去，其主要部分是同一联结词的引入。因此，它的割的左前提以割公式对应的右规则结束，右前提以该公式的左规则结束。@sec:cutel-hauptsatz将这种割称为*主割*，并通过在割公式部分上进行割来消除它，如同约简步骤消除迂回一样。

并非每个割都是迂回。项$\lambda x{:}(p \to q) \wedge (p \to r).\lambda y{:}p.\langle \operatorname{fst} x\, y, \operatorname{snd} x\, y \rangle$是正规的，但它的两次应用的主部分别是$\operatorname{fst} x$和$\operatorname{snd} x$，它们都不是变量。命令`seq -cut`给出一个$21$条规则的推导，其中有两次割，分别在$p \to q$和$p \to r$上。它们的左前提以$\mathrm{L}{\wedge}$结束，而不是以右规则结束。去掉这两次割，得到一个$11$条规则、项相同的正规推导。相继演算的左规则只能作用于左侧的公式，而自然演绎的消去规则可以作用于另一个消去规则的结论。翻译中的割弥补了这一差别。

::: check chk:cutel-translation
1. 翻译对项$\lambda x{:}p \to q.\lambda y{:}q \to r.\lambda z{:}p.y (x z)$作多少次割？为什么？
2. 第二部分@thm:cutel-translation对$p \wedge q \Rightarrow q \wedge p$@sec:cutel-sequents的导出提供了什么项，结合$x_1 : p \wedge q$？
3. 一个推导以在$p \to p$上的割结束，其前提分别导出$\Rightarrow p \to p$和$p \to p \Rightarrow p \to p$。第2部分为它给出哪个重写项？
:::
