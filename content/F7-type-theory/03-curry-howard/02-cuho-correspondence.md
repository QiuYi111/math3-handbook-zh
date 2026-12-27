---
title: 公式作为类型
---

本节把自然演绎的推导与第2章的类型项对应起来，先看蕴涵，这里的对应已经完备，并证明两个系统推导出相同的公式。@sec:cuho-connectives加入其他联结词。

## 两套系统并列呈现

下面是F2中蕴涵的规则，以及第2章中$\lambda$和应用的定型规则：
$$ \begin{gathered} \dfrac{\begin{matrix} [A]^{n} \\ \vdots \\ B \end{matrix}}{A \to B}\ {\to}\mathrm{I}^{n} \qquad \dfrac{A \to B \quad A}{B}\ {\to}\mathrm{E} \\[8pt] \dfrac{\Gamma, x : A \vdash M : B}{\Gamma \vdash \lambda x{:}A.M : A \to B}\ {\to}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : A \to B \quad \Gamma \vdash N : A}{\Gamma \vdash M N : B}\ {\to}\mathrm{E} \end{gathered} $$
如果从定型规则中去掉项和上下文，就得到逻辑的规则。项记录了推导做了什么。上下文中变量为$x$的记号是一条假设；规则var在$x : A$属于$\Gamma$时推出$\Gamma \vdash x : A$，它是推导的叶子$A$。规则${\to}\mathrm{I}$从上下文中去掉$x$，而$\lambda$把它绑定：这就是消去标号为$n$的假设。规则${\to}\mathrm{E}$是肯定前件，应用$M N$记录了它结合了哪一条$A \to B$的推导和哪一条$A$的推导。

变量的名称起着标签的作用。同一公式带不同标签的两个假设，可以由不同的规则消去，而变量使它们保持区分。公式$p \to p \to p$有两种推导，二者仅在标签上不同：其一，最下方的规则${\to}\mathrm{I}^{1}$消去叶节点$p$；其二，上方的规则${\to}\mathrm{I}^{2}$消去该叶节点。它们分别是项$\lambda x{:}p.\lambda y{:}p.x$和$\lambda x{:}p.\lambda y{:}p.y$，是两个不同的函数。

## 证明项

::: definition def:cuho-proof-term (证明项)
证明项是第2章中教会风格的项，其类型是公式，由以下语法生成：
$$ \begin{aligned} M ::= {} & x \mid \lambda x{:}A.M \mid M N \mid \langle M, N \rangle \mid \operatorname{fst} M \mid \operatorname{snd} M \mid \operatorname{inl}_B M \mid \operatorname{inr}_A M \\ &\mid \operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 \mid \operatorname{abort}_A M. \end{aligned} $$
类型规则包括变量、${\to}\mathrm{I}$和${\to}\mathrm{E}$（见@def:stlc-typing）；@sec:stlc-rules中乘积与和的规则，其中$A \wedge B$对应$A \times B$，$A \vee B$对应$A + B$；以及关于$\bot$的一条规则：
$$ \dfrac{\Gamma \vdash M : \bot}{\Gamma \vdash \operatorname{abort}_A M : A}\ {\bot}\mathrm{E} $$
上下文$\Gamma$中$A$的证明项是项$M$，满足$\Gamma \vdash M : A$。
:::

::: lean def:cuho-proof-term
:::

上下文$\Gamma$是互不相同的变量及其公式组成的列表，如@def:stlc-context所示。只含$\lambda$和应用的项是蕴含片段中的项；本节其余部分讨论这些项，@sec:cuho-connectives讨论其他项。由于每个项形成式只有一条类型规则，每个项在给定上下文中至多有一个类型，且$\Gamma \vdash M : A$的推导由$M$唯一确定，如@prop:stlc-unique-type所示。

## 从导出到项，再回到导出

从推导到项的映射是从结论开始向上读取推导。每个带标签$n$的假设变为变量$x_n$；未被任何规则消去的假设则将其变量保留在上下文中。

::: algorithm alg:cuho-extract (推导的证明项) {lean="none: the input is a derivation in the format of another volume, which is not defined in Lean"}
输入：采用@alg:pnd-check格式的直觉主义推导$D$。输出：一个证明项$M$，以及开放假设的上下文$\Delta$，满足$\Delta \vdash M : A$，其中$A$是$D$的结论。

1. 如果$D$是$B$中带标签$n$的假设，则$M = x_n$。如果其下方没有规则消去标签$n$，就把$x_n : B$加入$\Delta$，除非它已在其中。如果$n = 0$，或者如果$x_n$与另一个公式一起出现在$\Delta$中，则对每个公式使用新变量$u_k$取代$x_n$，以用于$B$。
2. 如果$D$以${\to}\mathrm{I}^{n}$结束，结论为$B \to C$，前提推导为$D_1$，则$M = \lambda x_n{:}B.M_1$，其中$M_1$是$D_1$的项。
3. 如果$D$以${\to}\mathrm{E}$结束，前提推导为$D_1$（推出$B \to C$）和$D_2$（推出$B$），则$M = M_1 M_2$。
4. 对于其他规则，按同样方式使用@sec:cuho-connectives中表格给出的项构造子。
5. 如果$D$使用了反证法规则（RAA），则失败：该推导不是直觉主义的。

反向映射把带$\Delta \vdash M : A$的证明项$M$变回一个推导。它由外向内，依次为$\Delta$中的变量赋予标签$1, 2, \dots$，并为每个$\lambda$赋予下一个自由标签，然后逆转第1至4步。
:::

包中的函数`Extract`就是第一个映射。

```go file=examples/F7/cuho/check.go region=cuho-extract
// Extract turns an intuitionistic derivation of examples/F2/nd into a proof term. The assumption with the label n
// becomes the variable xn, and each rule becomes its term former. An open assumption with the label 0, or with a
// label that an open assumption of another formula has, becomes a variable un instead, one for each formula.
// Extract also gives the context of the open assumptions.
func Extract(d *nd.Derivation) (*Term, Context, error) {
    var open Context
    var ext func(d *nd.Derivation, bound map[int]bool) (*Term, error)
    ext = func(d *nd.Derivation, bound map[int]bool) (*Term, error) {
        a := FromF2(d.Concl)
        x := func(i int) string { return fmt.Sprintf("x%d", d.Labels[i]) }
        with := func(ls ...int) map[int]bool {
            b := map[int]bool{}
            for k := range bound {
                b[k] = true
            }
            for _, l := range ls {
                b[l] = true
            }
            return b
        }
        var ms []*Term
        for k, s := range d.Sub {
            b := bound
            if d.Rule == "impI" {
                b = with(d.Labels[0])
            } else if d.Rule == "orE" && k > 0 {
                b = with(d.Labels[k-1])
            }
            m, err := ext(s, b)
            if err != nil {
                return nil, err
            }
            ms = append(ms, m)
        }
        switch d.Rule {
        case "hyp":
            if bound[d.Labels[0]] {
                return Va(x(0)), nil
            }
            for _, b := range open {
                if b.Type.String() == a.String() && (b.Name == x(0) || d.Labels[0] == 0 && b.Name[0] == 'u') {
                    return Va(b.Name), nil
                }
            }
            name := x(0)
            if _, used := open.lookup(name); used || d.Labels[0] == 0 {
                name = fmt.Sprintf("u%d", len(open)+1)
            }
            open = append(open, Binding{name, a})
            return Va(name), nil
        case "impI":
            return La(x(0), a.A, ms[0]), nil
        case "impE":
            return Ap(ms[0], ms[1]), nil
        case "andI":
            return &Term{Kind: Pair, M: ms[0], N: ms[1]}, nil
        case "andE1":
            return &Term{Kind: Fst, M: ms[0]}, nil
        case "andE2":
            return &Term{Kind: Snd, M: ms[0]}, nil
        case "orI1":
            return &Term{Kind: Inl, T: a.B, M: ms[0]}, nil
        case "orI2":
            return &Term{Kind: Inr, T: a.A, M: ms[0]}, nil
        case "orE":
            return &Term{Kind: Case, M: ms[0], X: x(0), N: ms[1], Y: x(1), P: ms[2]}, nil
        case "botE":
            return &Term{Kind: Abort, T: a, M: ms[0]}, nil
        }
        return nil, fmt.Errorf("the rule %s has no proof term: the derivation is not intuitionistic", d.Rule)
    }
    m, err := ext(d, map[int]bool{})
    if err != nil {
        return nil, nil, err
    }
    if _, err := TypeOf(open, m); err != nil {
        return nil, nil, err
    }
    return m, open, nil
}
```

函数`Derive`是反向映射。`ExampleExtract`把这两个映射作用在逆否命题$(p \to q) \to (\neg q \to \neg p)$的一个推导上，该推导采用F2格式。推导的上部是在@sec:pnd-or-negation中由$p \to q$和$\neg q$推出$\neg p$，随后三条规则${\to}\mathrm{I}$携带标签$1$、$2$、$3$，从顶部开始消去其中的假设：

```text
(impI 3 {(p → q) → (¬q → ¬p)} (impI 2 {¬q → ¬p} (impI 1 {¬p}
  (impE {⊥} (hyp 2 {¬q}) (impE {q} (hyp 3 {p → q}) (hyp 1 {p}))))))
```

程序先打印该项及其类型，再打印由`Derive`从该项构建的推导：

```text
λx3:p → q.λx2:¬q.λx1:p.x2 (x3 x1) : (p → q) → ¬q → ¬p
→I 1  (p → q) → ¬q → ¬p
  →I 2  ¬q → ¬p
    →I 3  ¬p
      →E  ⊥
        [2]  ¬q
        →E  q
          [1]  p → q
          [3]  p
```

这个项用一句话说明了证明过程：已知$x_3 : p \to q$、$x_2 : \neg q$和$x_1 : p$，把$x_3$作用于$x_1$得到$q$，再把$x_2$作用于它得到$\bot$。`Derive`构建的推导就是输入，只是标签从底部开始编号；F2的检查器接受它，且没有开放假设。

## 对应关系

::: proposition prop:cuho-proof-to-term (导出与项)
1. 如果$D$是$A$的直觉主义推导，那么@alg:cuho-extract给出项$M$和上下文$\Delta$，满足$\Delta \vdash M : A$，且$\Delta$的公式正是$D$的开放假设的公式。
2. 如果$\Delta \vdash M : A$，则反向映射给出$A$的一个直觉主义推导，其开放假设的公式都在$\Delta$中。
3. 这两个映射彼此互为逆映射，只是绑定变量的名称和标签的编号不同。
:::

::: proof
第一部分通过对$D$进行归纳来证明，我们给出蕴含的情形。如果$D$是$B$的假设，那么$M$是一个变量，$\Delta$为它赋予类型$B$，规则var推出$\Delta \vdash M : B$。如果$D$以${\to}\mathrm{I}^{n}$结尾，结论为$B \to C$，则前提推导$D_1$（推出$C$）根据归纳假设得到项$M_1$，满足$\Delta_1 \vdash M_1 : C$，其中$\Delta_1$列出了$D_1$的开放假设。标签为$n$的开放假设根据${\to}\mathrm{I}$的附带条件具有公式$B$。因此$\Delta_1$就是加入$x_n : B$的$\Delta$（或者如果$D_1$中没有这样的假设，就是$\Delta$本身，之后由弱化规则@prop:stlc-weakening将其加入）。规则${\to}\mathrm{I}$得到$\Delta \vdash \lambda x_n{:}B.M_1 : B \to C$。如果$D$以${\to}\mathrm{E}$结尾，两个前提推导分别得到$\Delta_1 \vdash M_1 : B \to C$和$\Delta_2 \vdash M_2 : B$，两个上下文都是$\Delta$的一部分，弱化规则和${\to}\mathrm{E}$得到$\Delta \vdash M_1 M_2 : C$。给同一公式的不同开放假设分配不同变量的那一步，使$\Delta$保持为一个上下文。

第二部分通过对$\Delta \vdash M : A$的推导进行归纳来证明，每条类型规则都变成同名的逻辑规则。规则var变成带该变量标签的叶节点，${\to}\mathrm{E}$变成规则${\to}\mathrm{E}$。关于$\lambda x{:}B.M_1$的规则${\to}\mathrm{I}$变成带标签$x$的规则${\to}\mathrm{I}$，后者消去$x$的叶节点且只消去这些叶节点，因为不同变量的标签互不相同。第三部分成立，是因为一个映射的每一步恰好抵消另一个映射的一步。
:::

::: lean prop:cuho-proof-to-term
:::

::: theorem thm:cuho-curry-howard (Curry-Howard 对应关系)
设$\Gamma = B_1, \dots, B_k$为公式。则$\Gamma \vdash_{\mathrm{i}} A$当且仅当存在证明项$M$，满足$x_1 : B_1, \dots, x_k : B_k \vdash M : A$。特别地，$\vdash_{\mathrm{i}} A$当且仅当$A$（把它看作类型）有闭合项。
:::

::: proof
如果$\Gamma \vdash_{\mathrm{i}} A$，取$A$的一个直觉主义推导$D$，其开放假设都在$\Gamma$中。@prop:cuho-proof-to-term的第一部分给出$\Delta \vdash M : A$，其中$\Delta$的公式都在$\Gamma$中。把公式$B_i$的每个变量$\Delta$替换为$x_i$；同一公式的两个变量变成同一个变量，这使$M$的类型保持不变。弱化规则加入没有出现的$x_i$。反过来，第二部分把项变成$A$的一个直觉主义推导，其开放假设的公式都在$B_1, \dots, B_k$中。
:::

::: lean thm:cuho-curry-howard
:::

这种对应关系对每个联结词都成立：@sec:cuho-connectives给出了$\wedge$、$\vee$和$\bot$在证明中的情形。这就是**Curry-Howard对应**：公式是类型，直觉主义推导是证明项，可推出的公式就是拥有闭合项的类型。

::: check chk:cuho-correspondence
1. 给出$p \to (q \to p)$的推导在F2格式下的证明项：`(impI 1 {p → (q → p)} (impI 2 {q → p} (hyp 1 {p})))`。
2. 给出项$\lambda f{:}p \to q.\lambda x{:}p.f(f x)$的推导，或者给出失效的规则。
3. 类型$p \to p \to p \to p$有多少个没有可归约项的闭合项？该公式有多少个推导只用到规则${\to}\mathrm{I}$和假设？
:::
