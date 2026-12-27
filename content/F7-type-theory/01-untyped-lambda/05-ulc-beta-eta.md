---
title: β 和 η
---

本节定义计算的步骤。β 步把一个函数应用到它的参数上。η 步去掉一个什么也不做的$\lambda$。如果一个项中没有任何步骤可以应用，它就处于正规形；本节最后给出一些没有正规形的项。

## 归约

β-归约式是形如$(\lambda x.M) N$的项，它的约化体是$M[x := N]$。一步归约是在项中的任意位置约化一个归约式。

::: definition def:ulc-beta-eta (β-约简和η-约简)
1. 关系$\to_\beta$是项上满足以下条件的最小关系：对所有$x$、$M$和$N$都有$(\lambda x.M) N \to_\beta M[x := N]$，并且在下面三条规则下封闭：若$M \to_\beta M'$，则$M N \to_\beta M' N$，$N M \to_\beta N M'$，且$\lambda x.M \to_\beta \lambda x.M'$。一步$M \to_\beta M'$称为 β 步。
2. $M \twoheadrightarrow_\beta N$是指存在序列$M = M_0 \to_\beta M_1 \to_\beta \dots \to_\beta M_n = N$，其中$n \ge 0$；这表示经过零步或多步的 β-归约。关系$=_\beta$是包含$\to_\beta$的最小等价关系。
3. **η-归约** 是按同样方式由步骤$\lambda x.M x \to_\eta M$定义的关系$\to_\eta$，其中$x \notin \operatorname{FV}(M)$。我们用$\to_{\beta\eta}$表示任一种步骤，用$\twoheadrightarrow_\eta$和$\twoheadrightarrow_{\beta\eta}$表示零步或多步。
4. **βη-转换** 是包含$\to_{\beta\eta}$的最小等价关系$=_{\beta\eta}$。

没有β-归约式的项称为β归约正常式，或简称正常式；这是F4在规则β下的正常式。一个处于正常形式的项$N$带有$M \twoheadrightarrow_\beta N$，是$M$的正常式。
:::

::: lean def:ulc-beta-eta
:::

若$M \to_\beta N$，则$N$是$M$的一步归约；若$M \twoheadrightarrow_\beta N$，则$N$是$M$的一个归约。

规则 η 表示函数由它的值确定：$\lambda x.M x$把每个$N$映射到$M N$，$M$也做同样的事。条件$x \notin \operatorname{FV}(M)$很重要：$\lambda x.x x$不是 η-归约式，因为那样$M$就会变成$x$，去掉$\lambda x$会让绑定的$x$变成自由的。用下标表示时，η-归约式是$\lambda.M\,0$，其中下标$0$在$M$中不自由，它的约化体是$\mathrm{shift}^{-1}_0(M)$。Lean 的定义相等（@def:typ-definitional-equality）把一个`fun`应用到它的参数上，这就是 β；而 Lean 的内核也按 η 检查项。所以`rfl`证明下面两个等式。

```lean
example (f : Nat → Nat) : (fun x => f x) = f := rfl
example : (fun (x : Nat) => (fun (y : Nat) => y) x) = (fun (y : Nat) => y) := rfl
```

Lean 接受这两行，不给出任何消息。

该包用子项从根出发的路径来表示子项的位置：`f`表示应用的函数部分，`a`表示应用的参数部分，`b`表示$\lambda$的主体。`Redexes`按每个归约式的第一个符号的位置，从左到右列出归约式的路径；`Contract`约化指定路径上的归约式。

```go file=examples/F7/ulc/reduce.go region=contract
// Contract contracts the redex at the path p of m, and gives the new term.
func Contract(m *Term, p Path) *Term {
    if p == "" {
        if IsBetaRedex(m) {
            return Beta(m.Fun.Body, m.Arg)
        }
        if IsEtaRedex(m) {
            return Shift(-1, 0, m.Body.Fun)
        }
        panic("no redex at the path")
    }
    switch p[0] {
    case 'f':
        return A(Contract(m.Fun, p[1:]), m.Arg)
    case 'a':
        return A(m.Fun, Contract(m.Arg, p[1:]))
    }
    return &Term{Kind: Lam, Name: m.Name, Body: Contract(m.Body, p[1:])}
}

```

项$M = (\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$有三个 β-归约式：$M$本身在根处，$(\lambda y.y)x$在路径`fba`处，$(\lambda z.z)w$在路径`a`处。`ExampleContract`依次约化它们，先约化`fba`处的，再约化`a`处的，最后约化根处（空路径）的，并打印每个新项及其路径：

```text
fba (λx.xx)((λz.z)w)
a (λx.xx)w
 ww
```

项的归约图由它所能到达的各项，以及它们之间的步骤组成。$M$的图有$10$个项；@fig:ulc-opening是$(\lambda x.x x)((\lambda y.y)z)$的图，有$6$个项。加上 η 后，`Reducts`能找到更多步骤。`ExampleReducts_eta`打印每个项经一步 β 步或 η 步所能到达的各项：

```text
λx.(λy.fy)x -> λy.fy
λx.(λy.y)x -> λy.y
λx.λy.fxy -> λx.fx
λx.xx ->
```

第一个项有三步：根处的 η、内部的 β，以及对内层$\lambda y.f y$的 η。这三步在 α 等价意义下得到同一个项，该包只打印一次。第二个项也一样，它的两步都得到$\lambda y.y$。第三个项有一个 η 步，在外层$\lambda$内部。最后一个项没有步骤，因为$\lambda x.x x$不是 η-归约式。

## 正规形与正规化

::: definition def:ulc-normalizing (正规化项)
项$M$如果有正规形，就称为**弱正规化**的。如果不存在无限序列$M = M_0 \to_\beta M_1 \to_\beta M_2 \to_\beta \cdots$，就称为**强正规化**的。WN 和 SN 分别是弱正规化项和强正规化项的集合。对于$M \in \mathrm{SN}$，$\nu(M)$是$M$的最长归约的长度。
:::

::: lean def:ulc-normalizing
:::

强正规化项也是弱正规化的：不能无限进行下去的归约终会停下，停在一个正规形处。对于$M \in \mathrm{SN}$，数$\nu(M)$存在，因为一个项只有有限个归约式，所以$M$的归约构成一棵有限分支树，且没有无限路径，而这样的树是有限的（@exr:ulc-nu）。强正规化项仍可能有很大的图，归约也可能很长。项$(\lambda f.\lambda x.f(f x))(\lambda f.\lambda x.f(f x))$按照本章末尾 Link 一节回顾的“用项编码数”的方式，计算出$2^2$。它的归约图有$12$个项，并且$\nu = 6$。该包中的函数`Longest`通过在图中搜索来计算$\nu$。表中，$S = \lambda x.\lambda y.\lambda z.x z(y z)$和$K = \lambda x.\lambda y.x$是 Curry 的两个组合子，也就是他用作基本函数的闭项[@curry1958]。

```text
(λx.xx)((λy.y)z)               6 terms   ν = 3
(λx.x((λy.y)x))((λz.z)w)      10 terms   ν = 4
S K K                          9 terms   ν = 5
(λx.xx)(λy.(λz.z)y)            8 terms   ν = 4
```

并非每个项都有归约式。项$\omega = \lambda x.x x$将其参数应用到自身，项$\Omega = \omega\,\omega$也将其参数应用到自身。

::: proposition prop:ulc-omega (没有正规形的项)
1. $\Omega = (\lambda x.x x)(\lambda x.x x)$恰好有一个 β 步，即$\Omega \to_\beta \Omega$，所以它不是弱正规化的。
2. $(\lambda x.y)\,\Omega$是弱正规化的，但不是强正规化的。
3. $(\lambda x.x x x)(\lambda x.x x x)$只有一种归约。它不会停止，且它所含各项的大小依次为$13, 20, 27, \dots$，所以没有项重复。
:::

::: proof
1. $\Omega$唯一的归约式就是$\Omega$本身，因为这两个$\lambda$项$\lambda x.x x$都已处于正规形。它的约化体是$(x x)[x := \lambda x.x x] = \Omega$。所以$\Omega$的每次归约都是$\Omega \to_\beta \Omega \to_\beta \cdots$，永远达不到正规形。
2. 约化根处的归约式得到$y[x := \Omega] = y$，这是一个正规形。约化内部的$\Omega$又得到原来的项，所以$(\lambda x.y)\,\Omega \to_\beta (\lambda x.y)\,\Omega \to_\beta \cdots$是无限归约。
3. 设$D = \lambda x.x x x$，其规模为$6$；设$T_k = D D D \cdots D$由$k + 2$个$D$组成，括号向左，因此$T_0 = D D$，且$T_{k+1} = T_k D$。项$D$处于规范形式，所以$T_k$的唯一β-可约式（red ex）是其第一个$D D$。将其收缩后，$(x x x)[x := D] = D D D$取代了$D D$，故$T_k \to_\beta T_{k+1}$，且这是$T_k$的唯一一步。所以$T_0$的唯一归约是$T_0 \to_\beta T_1 \to_\beta T_2 \to_\beta \cdots$$T_k$的规模是$13 + 7k$，且没有$T_k$是规范形式。
:::

::: lean prop:ulc-omega
:::

@fig:ulc-omega画出$\Omega$和$(\lambda x.y)\,\Omega$的图，以及$K I \Omega$的图，其中$I = \lambda x.x$：它在两步内到达$\lambda x.x$，并且它的前两项都各自能一步回到自身。

::: figure fig:ulc-omega {fig=f7-ulc-omega width=1.0}
三个带环的归约图。左图，$\Omega$只归约到自身，因此没有规范形式。中图，$(\lambda x.y)\,\Omega$经一步归约到达规范形式$y$，但它也有沿环的无限归约。右图，$(\lambda x.\lambda y.x)(\lambda x.x)\,\Omega$经两步归约到达$\lambda x.x$，它的前两项都有环。规范形式的方框颜色各不相同，环用另一种颜色。
:::

能把$\Omega$归约的程序会再次看到同一个项，于是可以停下来。$(\lambda x.x x x)(\lambda x.x x x)$的归约从不重复某个项，所以这个检查对它没有帮助。没有检查能适用于所有项：丘奇证明了不存在算法能判定一个项是否有规范形式[@church1936a]。F5在可计算性部分讨论这个问题。

::: check chk:ulc-beta-eta
1. 将$(\lambda x.\lambda y.y x)\,a\,(\lambda z.z)$化为规范形式。
2. $\lambda x.(\lambda y.y)x$是η-可约式吗？$\lambda x.f x x$呢？
3. $K I \Omega$是弱规范化的吗？是强规范化的吗？
:::
