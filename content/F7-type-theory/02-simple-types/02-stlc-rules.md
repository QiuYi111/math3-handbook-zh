---
title: 简单类型 λ 演算
---

本节定义简单类型、类型上下文和类型判断，并给出导出类型判断的三条规则。本节用两种风格给出规则：丘奇（Church）风格在每个绑定变量后写出类型，柯里（Curry）风格使用未带类型的项。最后介绍积类型与和类型。

## 类型与上下文

::: definition def:stlc-type (简单类型)
固定一组基本类型 $o, o', o'', \dots$ 和一组类型变量 $\alpha, \beta, \gamma, \dots$；两者均为原子。**简单类型**是通过以下两条规则构建的表达式。

1. 每一个原子都是一个简单类型。
2. 如果$A$和$B$是简单类型，那么$A \to B$是简单类型。

$A \to B$是从$A$到$B$的函数的类型。箭头右侧的组：$A \to B \to C$是$A \to (B \to C)$，即接受类型为$A$的参数并返回类型为$B \to C$的函数的类型。
:::

::: lean def:stlc-type
:::

简单类型如同命题逻辑中的公式一样构建起来，其原子为命题变量，连接符为箭头。关于所有类型的陈述通过公式上的归纳法来证明。类型是一种树结构，当两个类型是相同的树时，它们相等。基本类型代表给定集合，例如Lean中的类型`Nat`，类型变量代表任意类型；它们在@sec:stlc-inference中被用于计算项的类型。

::: definition def:stlc-context (类型上下文)
**类型上下文**是变量及其类型的有限列表$\Gamma = x_1 : A_1, \dots, x_n : A_n$，其中变量$x_1, \dots, x_n$互不相同。集合$\{ x_1, \dots, x_n \}$是$\Gamma$的定义域$\operatorname{dom}(\Gamma)$。对于变量$x \notin \operatorname{dom}(\Gamma)$，上下文$\Gamma, x : A$是在$\Gamma$的末尾加上$x : A$。空上下文什么也不写：$\vdash M : A$表示$\emptyset \vdash M : A$。
:::

::: lean def:stlc-context
:::

上下文列出了项中自由变量的类型，如同自然演绎证明中的前提列表列出证明所假设的公式。以下规则中，列表的顺序无关紧要，因为每个变量仅出现一次。

## 规则

丘奇（Church）风格的项，是@def:ulc-term中的纯 λ 项，每个绑定变量都带有类型：
$$ M, N ::= x \mid \lambda x{:}A.M \mid M N. $$
自由变量、α等价、代入和β归约与第一章相同，$\lambda$处的类型保持不变：$(\lambda x{:}A.M)N \to_\beta M[x := N]$。重命名绑定变量不会改变其类型，因此$\lambda x{:}A.x =_\alpha \lambda y{:}A.y$。 Curry 风格的项就是第一章中的纯λ项本身。

::: definition def:stlc-typing (类型判断)
一个**类型判断**是陈述$\Gamma \vdash M : A$，读作“$M$在上下文$\Gamma$中具有类型$A$”。如果一个判断是用三条规则构造出的有限树的结论，那么称它是在丘奇（Church）风格的**简单类型 λ 演算**中可导出的。
$$ \begin{gathered} \dfrac{}{\Gamma \vdash x : A}\ \mathrm{var}\ (x : A \text{ in } \Gamma) \qquad \dfrac{\Gamma, x : A \vdash M : B}{\Gamma \vdash \lambda x{:}A.M : A \to B}\ {\to}\mathrm{I} \\[1ex] \dfrac{\Gamma \vdash M : A \to B \quad \Gamma \vdash N : A}{\Gamma \vdash M N : B}\ {\to}\mathrm{E} \end{gathered} $$
其中，在${\to}\mathrm{I}$中，变量$x$不在$\operatorname{dom}(\Gamma)$里。这样的树叫做类型推导。在柯里（Curry）风格中，$M$和$N$是纯 λ 项，规则${\to}\mathrm{I}$由$\Gamma, x : A \vdash M : B$推出$\Gamma \vdash \lambda x.M : A \to B$。如果对某些$\Gamma$和$A$，$\Gamma \vdash M : A$可以导出，那么称项$M$是可赋型的。
:::

::: lean def:stlc-typing
:::

判断$\Gamma \vdash M : A$使用的是 F2 中的符号$\vdash$，在 F2 中，$\Gamma \vdash \varphi$表示$\varphi$可由$\Gamma$推出。这种对应并非巧合。如果把项从类型推导中删去，这些规则就变成 F2 中关于蕴涵的规则：var 是假设，${\to}\mathrm{I}$是$\to$的引入规则，${\to}\mathrm{E}$是假言推理。这些规则的名称由此而来，第三章讨论这种对应。

$x \notin \operatorname{dom}(\Gamma)$在${\to}\mathrm{I}$中的条件不会带来麻烦，因为项是按 α 等价关系看待的：在应用规则之前，可以把$\lambda x{:}A.M$中的绑定变量改名为$\operatorname{dom}(\Gamma)$中不出现的变量。因此，$x : o \vdash \lambda x{:}o \to o.x : (o \to o) \to o \to o$可以作为$\lambda x'{:}o \to o.x'$的判断导出。

@fig:stlc-rules列出了三条规则。每条规则横线下方只有一种项的形式，所以$M$的形式决定了$\Gamma \vdash M : A$的推导用的是哪一条规则。这些规则是语法导向的。正是这一点使 F4 的检查器成为一个算法。要确定$M$的类型，就应用适合$M$的那一条规则，再以同样的方式确定$M$各部分的类型。

::: figure fig:stlc-rules {fig=f7-stlc-rules width=1.0}
简单类型λ演算的三条规则。每个方框中，线上方为前提，线下方为结论。结论中的项形式——变量、一个$\lambda$或一个应用——决定了适用哪条规则；结论的类型由前提的类型构成。
:::

这里用$\Gamma$表示上下文$f : o \to o, x : o$，给出$\vdash \lambda f{:}o \to o.\lambda x{:}o.f(f x) : (o \to o) \to o \to o$的推导：
$$ \dfrac{\dfrac{\dfrac{\dfrac{}{\Gamma \vdash f : o \to o}\ \mathrm{var} \qquad \dfrac{\dfrac{}{\Gamma \vdash f : o \to o}\ \mathrm{var} \quad \dfrac{}{\Gamma \vdash x : o}\ \mathrm{var}}{\Gamma \vdash f x : o}\ {\to}\mathrm{E}}{\Gamma \vdash f(f x) : o}\ {\to}\mathrm{E}}{f : o \to o \vdash \lambda x{:}o.f(f x) : o \to o}\ {\to}\mathrm{I}}{\vdash \lambda f{:}o \to o.\lambda x{:}o.f(f x) : (o \to o) \to o \to o}\ {\to}\mathrm{I} $$
从下往上读，每一步都选用适合该项的那一条规则。规则${\to}\mathrm{I}$用了两次，对应两个$\lambda$，把$f$和$x$加入上下文；然后每个应用都用${\to}\mathrm{E}$，每个变量都用 var。如@fig:stlc-opening所示，推导的结构与项的树形相同。

::: algorithm alg:stlc-check (丘奇（Church）风格的类型检查)
输入：一个丘奇（Church）风格的上下文$\Gamma$和项$M$。输出：对某个$A$，$\Gamma \vdash M : A$的一个推导；或者指出失败的那条规则。

1. 如果$M$是变量$x$，就在$\Gamma$中查找$x$。如果$x : A$在$\Gamma$中，那么推导就是规则 var，结论为$\Gamma \vdash x : A$；否则在 var 处失败。
2. 若$M = \lambda x{:}A.P$，则通过此算法推导出$\Gamma, x : A \vdash P : B$，先将$x$重命名，若它出现在$\operatorname{dom}(\Gamma)$中。在下方添加规则${\to}\mathrm{I}$，其结论为$\Gamma \vdash M : A \to B$。
3. 如果$M = P Q$，就分别求$\Gamma \vdash P : C$和$\Gamma \vdash Q : A$的推导。如果$C$不是箭头类型，或者$C = A' \to B$与$A' \ne A$，就在${\to}\mathrm{E}$处失败。否则，把两个推导放在规则${\to}\mathrm{E}$上方，以$\Gamma \vdash P Q : B$为结论。
:::

::: lean alg:stlc-check
:::

该包的函数`Check`实现了这一算法。它将上下文以列表形式保存，其中较晚的条目会隐藏同名的早期条目，从而产生步骤2中的重命名效果。因此，打印出的上下文可能重复出现名称，而起作用的是较晚的条目。每个错误都会指出失效的规则以及不符合的类型。

```go file=examples/F7/stlc/check.go region=stlc-check
// Check finds the type of m in the context g and returns its derivation, or
// an error that names the first rule that cannot be applied.
func Check(g Context, m *Term) (*Deriv, error) {
    d := &Deriv{Ctx: g, Term: m}
    switch m.Kind {
    case Var:
        a, ok := g.lookup(m.Name)
        if !ok {
            return nil, fmt.Errorf("(var) %s is not in the context", m.Name)
        }
        d.Rule, d.Type = "var", a
    case Lam:
        p, err := Check(g.extend(m.Name, m.Ann), m.M)
        if err != nil {
            return nil, err
        }
        d.Rule, d.Type, d.Premises = "→I", Fn(m.Ann, p.Type), []*Deriv{p}
    case App:
        p, err := Check(g, m.M)
        if err != nil {
            return nil, err
        }
        q, err := Check(g, m.N)
        if err != nil {
            return nil, err
        }
        if p.Type.Kind != Arrow {
            return nil, fmt.Errorf("(→E) %s has type %s, not a function type", m.M, p.Type)
        }
        if !TEqual(p.Type.L, q.Type) {
            return nil, fmt.Errorf("(→E) %s needs an argument of type %s, but %s has type %s",
                m.M, p.Type.L, m.N, q.Type)
        }
        d.Rule, d.Type, d.Premises = "→E", p.Type.R, []*Deriv{p, q}
```

`ExampleCheck`检查@fig:stlc-opening中的项和两个无类型的项。推导打印时先写结论，每个前提写在它所属结论的下方，并再向右缩进一级，每行开头用方括号标出所用的规则：

```text
(→I) ⊢ λf:o → o.λx:o.f(fx) : (o → o) → o → o
  (→I) f:o → o ⊢ λx:o.f(fx) : o → o
    (→E) f:o → o, x:o ⊢ f(fx) : o
      (var) f:o → o, x:o ⊢ f : o → o
      (→E) f:o → o, x:o ⊢ fx : o
        (var) f:o → o, x:o ⊢ f : o → o
        (var) f:o → o, x:o ⊢ x : o
 <nil>
(→E) x has type o, not a function type
(→E) x needs an argument of type o, but x has type o → o
```

第一行`<nil>`是第一个项的无错误结果。最后两行是$\lambda x{:}o.x x$和$\lambda x{:}o \to o.x x$的错误。无论给$x$指定什么类型，这两种错误中都会出现一种，正如@sec:stlc-why所论证的。包中的命令`stlc`会对读者输入的项运行检查器，所以在`examples`中运行`go run ./F7/stlc/cmd/stlc 'λf:o->o.λx:o.f(fx)'`，就会打印出上面的推导。

## 丘奇与柯里

在丘奇（Church）风格中，项带有其绑定变量的类型，下一节的@prop:stlc-unique-type证明它在给定上下文中至多有一个类型。在柯里（Curry）风格中，一个项可以有多个类型。丘奇（Church）风格项$M$的擦除$|M|$是去掉类型后的纯项：$|x| = x$、$|\lambda x{:}A.M| = \lambda x.|M|$和$|M N| = |M|\,|N|$。丘奇（Church）风格的推导中，每个项都擦除后，就变成柯里（Curry）风格的推导，因为规则一一对应。反过来，柯里（Curry）风格的推导$\Gamma \vdash P : A$给出一个丘奇（Church）风格项$M$，满足$|M| = P$和$\Gamma \vdash M : A$：在$P$的每个$\lambda x$上，写出推导中规则${\to}\mathrm{I}$赋给$x$的类型。所以，柯里（Curry）风格的判断就是丘奇（Church）风格判断擦除类型后的结果。

@fig:stlc-church-curry展示了同一个项在两种风格下的写法。柯里（Curry）风格的项带有类型变量，它的类型是$\alpha \to \beta \to \alpha$，而且它可能具有的每个类型都是$A \to B \to A$的形式。Lean 采用丘奇（Church）风格：在`fun (x : Nat) => x`中，绑定变量的类型是项的一部分。但 Lean 也允许用户省略类型，如`fun x => x + 1`所示，这时精化器会找出类型，就像@sec:stlc-inference对柯里（Curry）风格的项所做的那样。第五章引入了类型$\forall \alpha.\,A$，让一个丘奇（Church）风格的项同时代表恒等函数的所有$A \to A$类型。

::: figure fig:stlc-church-curry {fig=f7-stlc-church-curry width=1.0}
一项以两种风格呈现。左式按丘奇风格，$\lambda x{:}o.\lambda y{:}o \to o.x$恰好有一个类型，即$o \to (o \to o) \to o$。右式按柯里风格，其擦除式$\lambda x.\lambda y.x$具有最一般的类型$\alpha \to \beta \to \alpha$，即@sec:stlc-inference意义上的主类型。它的每个类型都可通过为$\alpha$和$\beta$指定类型而得到。左式的丘奇类型对应$\alpha := o$，$\beta := o \to o$。
:::

## 积与和

另有两种类型形式：$A \times B$和$A + B$。它们分别表示配对与二选一。它们是 Lean 中的类型`A × B`和`A ⊕ B`（即`Prod`和`Sum`），到第3章会分别对应合取与析取。项如下：
$$ M ::= \dots \mid \langle M, N \rangle \mid \operatorname{fst} M \mid \operatorname{snd} M \mid \operatorname{inl}_B M \mid \operatorname{inr}_A M \mid \operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2, $$
其中，最后一种形式里$x$在$N_1$中受约束，$y$在$N_2$中受约束。规则如下：
$$ \dfrac{\Gamma \vdash M : A \quad \Gamma \vdash N : B}{\Gamma \vdash \langle M, N \rangle : A \times B}\ {\times}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : A \times B}{\Gamma \vdash \operatorname{fst} M : A}\ {\times}\mathrm{E}_1 \qquad \dfrac{\Gamma \vdash M : A \times B}{\Gamma \vdash \operatorname{snd} M : B}\ {\times}\mathrm{E}_2 $$
$$ \begin{gathered} \dfrac{\Gamma \vdash M : A}{\Gamma \vdash \operatorname{inl}_B M : A + B}\ {+}\mathrm{I}_1 \qquad \dfrac{\Gamma \vdash M : B}{\Gamma \vdash \operatorname{inr}_A M : A + B}\ {+}\mathrm{I}_2 \\[8pt] \dfrac{\Gamma \vdash M : A + B \quad \Gamma, x : A \vdash N_1 : C \quad \Gamma, y : B \vdash N_2 : C}{\Gamma \vdash \operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 : C}\ {+}\mathrm{E} \end{gathered} $$
此外还有四步归约，分别对应拆开引入规则所构造内容的一种方式：
$$ \begin{gathered} \operatorname{fst} \langle M, N \rangle \to M, \qquad \operatorname{snd} \langle M, N \rangle \to N, \\ \operatorname{case} (\operatorname{inl}_B M) \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 \to N_1[x := M], \end{gathered} $$
同样地，用$\operatorname{inr}_A M$换$N_2[y := M]$。类型$B$用于项$\operatorname{inl}_B M$，它是和类型的另一半，项$M$并未显示这一点；加上它之后，每个丘奇风格项又至多只有一个类型。乘积比和结合得更紧，而二者都比箭头结合得更紧，所以$o \times o \to o + o$就是$(o \times o) \to (o + o)$。

该包的解析器可读这些形式，其中`inl[B] M`对应$\operatorname{inl}_B M$，而`Check`为每条规则设有一个分支。`ExampleParse`检查交换数对两半的函数和交换和式两边的函数：

```text
λp:o × o.⟨snd p, fst p⟩ : o × o → o × o <nil>
λs:o + o.case s of inl x ⇒ inr[o] x | inr y ⇒ inl[o] y : o + o → o + o <nil>
```

本章的定理只针对箭头陈述和证明，箭头承载了这些思想。@exr:stlc-products把@sec:stlc-properties和@sec:stlc-tait的证明推广到积。

::: check chk:stlc-rules
1. 写出$\vdash \lambda x{:}o.\lambda y{:}o \to o.y x : o \to (o \to o) \to o$的类型推导。
2. 下列判断$x : o \to o \vdash x x : o$、$\ f : o \to o \vdash \lambda x{:}o.f x : o \to o$和$\ \vdash \lambda x{:}o.\lambda x{:}o \to o.x : o \to (o \to o) \to o$中哪些是可以推出的？
3. 给出一个丘奇风格的项$M$，满足$|M| = \lambda x.x$和$\vdash M : (o \to o) \to o \to o$。
:::
