---
title: 基本性质
---

本节证明后续所有证明都会用到的类型事实：上下文可以扩展；类型可以按规则逐条拆开；可将同类型的项代入变量；β 步保持类型不变。最后一条称为**主体归约**。其逆命题不成立，本节最后会用一项来说明。

陈述采用柯里风格，针对纯 λ 项。证明则原样采用丘奇风格，两种风格的规则形状相同（@sec:stlc-rules），每个证明也是逐条按规则进行。两种风格有差异时，陈述会特别说明。

## 弱化与生成

如果$\Gamma$的每个条目$x : A$也是$\Delta$的条目，就记作$\Gamma \subseteq \Delta$。此时$\Delta$可能比$\Gamma$多出条目，顺序也可能不同。

::: proposition prop:stlc-weakening (自由变量与弱化)
设 $\Gamma \vdash M : A$。

1. $M$中的每一个自由变量都在$\operatorname{dom}(\Gamma)$中。
2. 如果 $\Gamma \subseteq \Delta$，那么 $\Delta \vdash M : A$。
3. 如果$\Gamma'$是$\Gamma$中包含$\operatorname{FV}(M)$中变量的部分，那么$\Gamma' \vdash M : A$。
:::

::: proof
第1部分和第2部分对$\Gamma \vdash M : A$的推导高度作归纳，并同时适用于所有$\Delta$。若最后一条规则是 var，则$M = x$，且$x : A$在$\Gamma$中，因此$x \in \operatorname{dom}(\Gamma)$；又$x : A$在$\Delta$中，所以 var 给出$\Delta \vdash x : A$。若最后一条规则是${\to}\mathrm{E}$，则由两个前提的归纳假设可得两部分，因为$\operatorname{FV}(P Q) = \operatorname{FV}(P) \cup \operatorname{FV}(Q)$。

若最后一条规则是${\to}\mathrm{I}$，则$M = \lambda x.P$、$A = B \to C$且$\Gamma, x : B \vdash P : C$。对第1部分，归纳假设给出$\operatorname{FV}(P) \subseteq \operatorname{dom}(\Gamma) \cup \{ x \}$和$\operatorname{FV}(\lambda x.P) = \operatorname{FV}(P) \setminus \{ x \}$。对第2部分，变量$x$可能在$\operatorname{dom}(\Delta)$中。先改名：选取$x'$，它不在$\Delta$中，也不在推导的任何地方出现。在$\Gamma, x : B \vdash P : C$的推导中把$x$处处替换为$x'$，得到高度相同的$\Gamma, x' : B \vdash P[x := x'] : C$的推导，因为每条规则仍然是规则。归纳所依据的是推导高度，所以归纳假设适用于这个推导，其中$\Gamma, x' : B \subseteq \Delta, x' : B$，从而得到$\Delta, x' : B \vdash P[x := x'] : C$。然后${\to}\mathrm{I}$给出$\Delta \vdash \lambda x'.P[x := x'] : B \to C$，并且$\lambda x'.P[x := x'] =_\alpha \lambda x.P$。第3部分见@exr:stlc-strengthening。
:::

::: lean prop:stlc-weakening
:::

第2部分取$\Delta$为$\Gamma$的一个重排，说明上下文顺序无关紧要。第3部分说明，闭的可类型化项在空上下文中就有类型。

::: proposition prop:stlc-generation (生成引理)
1. 如果$\Gamma \vdash x : A$，那么$x : A$在$\Gamma$中。
2. 若$\Gamma \vdash M N : B$，则存在类型$A$，使得$\Gamma \vdash M : A \to B$且$\Gamma \vdash N : A$。
3. 若$\Gamma \vdash \lambda x.M : C$且$x \notin \operatorname{dom}(\Gamma)$，则存在$A$和$B$，使得$C = A \to B$且$\Gamma, x : A \vdash M : B$。在丘奇风格中，项是$\lambda x{:}A.M$，类型$A$就是写在$\lambda$上的类型。
4. 可类型化的项的每个子项都可类型化。
:::

::: proof
每种项形式只会作为一条规则的结论。因此，$\Gamma \vdash M : A$的推导的最后一条规则是：若$M$是变量，则为 var；若$M$是应用，则为${\to}\mathrm{E}$；若$M$是抽象，则为${\to}\mathrm{I}$。第1部分和第2部分分别是 var 和${\to}\mathrm{E}$的前提。对于第3部分，最后一条规则是${\to}\mathrm{I}$，其前提是$\Gamma, x' : A \vdash M' : B$，其中某个$\lambda x'.M' =_\alpha \lambda x.M$；按@prop:stlc-weakening的证明中的做法在此推导里把$x'$改名为$x$，即得$\Gamma, x : A \vdash M : B$。第4部分由第2部分和第3部分对项作归纳得到：应用的各部分在$\Gamma$中有类型，抽象的主体在$\Gamma, x : A$中有类型。
:::

::: lean prop:stlc-generation
:::

下面的每个证明都使用生成引理，从关于某个判断式的判断推出关于其各部分的判断。正因如此，每个按推导作归纳的证明也可看作按项作归纳的证明。

::: proposition prop:stlc-unique-type (类型唯一性)
在丘奇风格下，若$\Gamma \vdash M : A$且$\Gamma \vdash M : A'$，则$A = A'$。
:::

::: proof
对$M$作归纳。若$M = x$，则根据@prop:stlc-generation的第1部分，$x : A$和$x : A'$都在$\Gamma$中；而$\Gamma$对$x$只有一个条目，所以$A = A'$。若$M = \lambda x{:}B.P$，则根据第3部分，有$A = B \to C$和$A' = B \to C'$，且$\Gamma, x : B \vdash P : C$和$\Gamma, x : B \vdash P : C'$成立；归纳假设给出$C = C'$。若$M = P Q$，则第2部分给出$\Gamma \vdash P : B \to A$和$\Gamma \vdash P : B' \to A'$，而对$P$的归纳假设给出$B \to A = B' \to A'$，所以$A = A'$。
:::

::: lean prop:stlc-unique-type
:::

在柯里风格下，该命题不成立：$\vdash \lambda x.x : o \to o$且$\vdash \lambda x.x : (o \to o) \to o \to o$。抽象的情形正是证明需要用到$\lambda$上的类型之处。Lean 采用丘奇风格，其`#check`会输出项的唯一类型：

```lean
#check fun (x : Nat) => x
#check fun (f : Nat → Nat) (x : Nat) => f (f x)
```

Lean 输出`fun x => x : Nat → Nat`和`fun f x => f (f x) : (Nat → Nat) → Nat → Nat`。

::: proposition prop:stlc-no-omega (自应用无类型)
可类型化的项不会有形如$x x$的子项，其中$x$是变量。因此，在任何上下文中，项$\lambda x.x x$、$\Omega = (\lambda x.x x)(\lambda x.x x)$和$Y = \lambda f.(\lambda x.f(x x))(\lambda x.f(x x))$都无类型。
:::

::: proof
由@prop:stlc-generation的第4部分，只需证明$x x$无类型。若$\Gamma \vdash x x : B$，则第2部分给出类型$A$，使得$\Gamma \vdash x : A \to B$和$\Gamma \vdash x : A$成立，第1部分又给出$x : A \to B$和$x : A$都在$\Gamma$中。由于$\Gamma$对$x$只有一个条目，所以$A = A \to B$。但类型$A \to B$作为一棵树，其节点数多于它的真部分$A$，所以这两个类型不相等。
:::

::: lean prop:stlc-no-omega
:::

## 代入与主体归约

::: proposition prop:stlc-substitution (类型推导的代入引理)
如果$\Gamma, x : A \vdash M : B$和$\Gamma \vdash N : A$，那么$\Gamma \vdash M[x := N] : B$。
:::

::: proof
对$M$作归纳，并同时适用于所有$\Gamma$和$B$。设$\Gamma, x : A \vdash M : B$且$\Gamma \vdash N : A$。

若$M = x$，则根据@prop:stlc-generation的第1部分，$B = A$，而$M[x := N] = N$具有类型$A$。若$M = y$且$y \ne x$，则$y : B$在$\Gamma$中，且由 var 规则，$M[x := N] = y$在$\Gamma$中具有类型$B$。若$M = P Q$，则第2部分给出：对某个$C$，有$\Gamma, x : A \vdash P : C \to B$和$\Gamma, x : A \vdash Q : C$；归纳假设给出$\Gamma \vdash P[x := N] : C \to B$和$\Gamma \vdash Q[x := N] : C$，再由${\to}\mathrm{E}$得到$\Gamma \vdash (P Q)[x := N] : B$。

若$M = \lambda y.P$，则给$y$改名，使得$y \ne x$、$y \notin \operatorname{dom}(\Gamma)$且$y \notin \operatorname{FV}(N)$。于是由@def:ulc-substitution，$M[x := N] = \lambda y.P[x := N]$。第3部分给出$B = C \to D$，其中$\Gamma, x : A, y : C \vdash P : D$，而由@prop:stlc-weakening可知这也是$\Gamma, y : C, x : A \vdash P : D$，并且$\Gamma, y : C \vdash N : A$。归纳假设在上下文$\Gamma, y : C$下给出$\Gamma, y : C \vdash P[x := N] : D$，再由${\to}\mathrm{I}$得到$\Gamma \vdash \lambda y.P[x := N] : C \to D$。
:::

::: lean prop:stlc-substitution
:::

这个引理是一条逻辑规则的书写形式：如果$B$可由$\Gamma$和$A$推出，且$A$可由$\Gamma$推出，那么$B$可由$\Gamma$推出。命题$A$的证明被放在命题$B$的证明用到假设$A$的每一处。这就是第三章中代入的读法。

::: theorem thm:stlc-subject-reduction (类型保持)
若$\Gamma \vdash M : A$且$M \to_\beta N$，则$\Gamma \vdash N : A$。所以若$\Gamma \vdash M : A$且$M \twoheadrightarrow_\beta N$，则$\Gamma \vdash N : A$。
:::

::: proof
对$\to_\beta$（@def:ulc-beta-eta）的定义作归纳，对所有$\Gamma$和$A$同时成立。体现这一想法的是根节点处的步骤，即$M = (\lambda x.P) Q \to_\beta P[x := Q] = N$，重命名变量后得到$x \notin \operatorname{dom}(\Gamma)$。@prop:stlc-generation的第2部分给出类型$B$，并有$\Gamma \vdash \lambda x.P : B \to A$和$\Gamma \vdash Q : B$。对其中第一个应用第3部分，得到$\Gamma, x : B \vdash P : A$；由于$B \to A = B' \to A'$推出$B = B'$，$x$的类型$B$就是同一个类型$B$。于是@prop:stlc-substitution给出$\Gamma \vdash P[x := Q] : A$。

其余情况是项内部的步骤。若$M = P Q \to_\beta P' Q = N$且$P \to_\beta P'$，则第2部分给出$\Gamma \vdash P : B \to A$和$\Gamma \vdash Q : B$；归纳假设给出$\Gamma \vdash P' : B \to A$，再由${\to}\mathrm{E}$得到$\Gamma \vdash P' Q : A$。参数中的步骤也一样。若$M = \lambda x.P \to_\beta \lambda x.P' = N$，则第3部分给出$A = B \to C$和$\Gamma, x : B \vdash P : C$，归纳假设给出$\Gamma, x : B \vdash P' : C$，由${\to}\mathrm{I}$得到$\Gamma \vdash \lambda x.P' : A$。第二句由对步数的归纳得到。
:::

::: lean thm:stlc-subject-reduction
:::

所以β-步保持类型。这是有类型语言的一个性质：程序运行时不会出错，即类型为$A$的程序算出的值仍具有类型$A$。在Curry的写法中，一步可以使类型集合变大：$N$保留$M$的所有类型，还可能有更多类型。`ExampleTypable`在大小不超过$10$的所有闭项上检验该定理，其中大小是树的节点数，如第一章所述。对每个可赋类型的项$M$和每个一步归约项$N$，它计算@sec:stlc-inference定义的主类型，并检验$N$可赋类型，以及$M$的每个类型都是$N$的类型。其输出以这一行开始：`10180 6376 5417 301`。

大小不超过$10$的闭项有$10180$个，其中$6376$个可赋类型。它们共有$5417$个一步归约项，测试未发现失败。在$301$对中，归约项的类型比原项严格更多。按搜索顺序，其中第一对是
$$ \lambda x.\lambda y.(\lambda z.y)(y x) \;:\; \alpha \to (\alpha \to \beta) \to \alpha \to \beta, \qquad \lambda x.\lambda y.y \;:\; \alpha \to \beta \to \beta. $$
左边的项把$y$应用于$x$，所以$y$的类型必须以$x$的类型为参数。这一步删去$y x$，归约项不再把这两个类型联系在一起。

逆命题不成立，即类型扩展不成立：有可赋类型的归约项的项未必可赋类型。`ExampleTypable_expansion`按大小搜索闭项，第一个没有类型而却有可赋类型的归约项的项是
$$ \lambda x.(\lambda y.x)(x x) \to_\beta \lambda x.x \;:\; \alpha \to \alpha. $$
左边有子项$x x$，所以由@prop:stlc-no-omega它没有类型，但这一步删去了$x x$。函数$\lambda y.x$忽略它的参数，而参数正是没有类型的部分。所以可赋类型的项集在归约下封闭，但在扩展下不封闭。带类型演算中的等式也比无类型演算少：$(\lambda y.x)(x x) =_\beta x$在无类型项之间成立，但只有一边是带类型的项。

::: check chk:stlc-properties
1. 使用 @prop:stlc-generation 证明 $\lambda x.\lambda y.x y(y x)$ 在空上下文中没有类型。
2. 在步骤$(\lambda x.x)(\lambda y.y) \to_\beta \lambda y.y$中，归约项具有主类型$\alpha \to \alpha$。左边项的主类型是什么？该步骤是否使类型集合变大？
3. @prop:stlc-substitution的证明在哪里用到了条件$y \notin \operatorname{FV}(N)$？
:::
