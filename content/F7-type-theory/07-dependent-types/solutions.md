---
title: 答案与解法
---

## 自测

::: answer chk:dept-why
1. `Fin 3`包含项`3`；在`(n : Nat) → Fin (n + 1)`中，结果类型依赖于参数`n`。`Nat → Nat`没有依赖，而`(α : Type) → α → α`依赖于一个类型，正如系统 F 中那样。
2. $\mathrm{cons}\,\mathrm{zero} : \mathrm{Nat} \to \mathrm{Vec}\,\mathrm{zero} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
:::

::: answer chk:dept-pi
1. $\Pi\mathrm{E}$作用于$\mathrm{zero}$得到$\mathrm{cons}\,\mathrm{zero} : \mathrm{Nat} \to \mathrm{Vec}\,\mathrm{zero} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$。两次使用箭头情形，分别用$\mathrm{zero} : \mathrm{Nat}$和$\mathrm{nil} : \mathrm{Vec}\,\mathrm{zero}$，得到$\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$。
2. 不对。变量$n$在$\mathrm{Vec}\,n \to \mathrm{Nat}$中是自由的。内层类型$\mathrm{Vec}\,n \to \mathrm{Nat}$是箭头类型。
3. 类型 $\mathrm{Vec}\,n$ 在声明 $n$ 之前提到了 $n$，因此它在之前上下文中不是一个有效类型。
:::

::: answer chk:dept-sigma
1. $\mathrm{fst}\,(\mathrm{zero}, \mathrm{nil}) : \mathrm{Nat}$和$\mathrm{snd}\,(\mathrm{zero}, \mathrm{nil}) : \mathrm{Vec}\,(\mathrm{fst}\,(\mathrm{zero}, \mathrm{nil}))$，与$\mathrm{Vec}\,\mathrm{zero}$互为等价。
2. `PSigma`、`Subtype`和`Exists`。在它们之中，第一部分在任何类型`Sort u`中都有，该类型可能是`Prop`。`Sigma`需要在`Type`中的两部分。
:::

::: answer chk:dept-cube
1. kind $\mathrm{Nat} \to *$ 是一个从类型到 kind 的 Π 类型，因此需要 $(*, \square)$。角落 $\lambda P$、$\lambda P2$、$\lambda P\underline{\omega}$ 和 $\lambda C$ 都具备它。
2. 这个类型是$(* \to *) \to *$，$* \to *$和这种类型都需要规则$(\square, \square)$，且不需要其他规则。因此，该项的类型在$\lambda\underline{\omega}$、$\lambda\omega$、$\lambda P\underline{\omega}$和$\lambda C$中。
3. 一个类只有在公理$s : s'$给出时才有类型。唯一的公理是$* : \square$，它的左边是$*$。
:::

::: answer chk:dept-coc
1. 它是类$*$的。在$\lambda C$中，规则是$(s_1, s_2, s_2)$，主体$P$具有类$*$，所以规则$(\square, *)$使该积成为类型。这就是$*$的非直谓性。
2. $A \vee B := \Pi C{:}*.\,(A \to C) \to (B \to C) \to C$.
3. $\mathrm{Eq}\,A : A \to A \to *$，并且这种类中的两个积都依照规则$(*, \square)$从类型得到类。
:::

::: answer chk:dept-checking
1. 其结论与前提具有相同的项，因此该项的形式并未说明何时使用。
2. $x\,y$，前提是$x$在上下文中具有Π类型，并且该带标注的项能推出$A \to A$。单独的λ只能被检查。
3. 它对新变量$x'$调用闭包，并返回$\lambda x'.\,x'$。
:::

::: answer chk:dept-lean
1. $\Pi \alpha{:}\mathrm{Type}\,u.\,\Pi n{:}\mathrm{Nat}.\,\Pi m{:}\mathrm{Nat}.\,\mathrm{Vector}\,\alpha\,n \to \mathrm{Vector}\,\alpha\,m \to \mathrm{Vector}\,\alpha\,(n + m)$.
2. 它求解元变量${?}\alpha$、${?}n$和${?}m$，并得到$\mathrm{Nat}$、$2$和$3$。核检查将解代入项后的结果。
3. 是的。`n + 1 + 0`等于`n + 1`，因此适用转换规则。
:::

## 解法

::: solution exr:dept-replicate
类型是$\mathrm{replicate} : \Pi n{:}\mathrm{Nat}.\,\mathrm{Nat} \to \mathrm{Vec}\,n$。因为$\mathrm{succ}\,\mathrm{zero} : \mathrm{Nat}$，规则$\Pi\mathrm{E}$给出$\mathrm{replicate}\,(\mathrm{succ}\,\mathrm{zero}) : (\mathrm{Nat} \to \mathrm{Vec}\,n)[n := \mathrm{succ}\,\mathrm{zero}]$，即$\mathrm{Nat} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$。再用一次规则，代入$\mathrm{zero} : \mathrm{Nat}$，此时约束变量在陪域中不自由，得到$\mathrm{replicate}\,(\mathrm{succ}\,\mathrm{zero})\,\mathrm{zero} : \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$。
:::

::: solution exr:dept-arrow
由@prop:dept-arrow可知，当$x$在$B$中不自由时，$\Pi x{:}A.B$是箭头类型。

1. 不是箭头类型：$n$在$\mathrm{Vec}\,n$中自由。
2. 一个箭头：$\mathrm{Nat} \to \mathrm{Nat}$。
3. 是箭头类型：$\mathrm{Vec}\,\mathrm{zero} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$。
4. 不是箭头类型：$A$在$A \to A$中自由。内层类型$A \to A$是箭头类型。
:::

::: solution exr:dept-pair-projections
由$\Sigma\mathrm{E}_1$得$\mathrm{fst}\,p : \mathrm{Nat}$。由$\Sigma\mathrm{E}_2$得$\mathrm{snd}\,p : (\mathrm{Vec}\,n)[n := \mathrm{fst}\,p] = \mathrm{Vec}\,(\mathrm{fst}\,p)$。规则$\mathrm{fst}\,(a, b) \to a$给出$\mathrm{fst}\,p \to \mathrm{succ}\,\mathrm{zero}$，且转换是同余，因此$\mathrm{Vec}\,(\mathrm{fst}\,p) \equiv \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$。
:::

::: solution exr:dept-corner
1. $F\,(F\,X) : *$ 对 $X : *$ 的抽象通过规则 $(\square, \square)$ 得到类型 $* \to *$，对 $F$ 的抽象通过同一规则得到 $(* \to *) \to * \to *$。最小的角落是 $\lambda\underline{\omega}$。
2. $P\,x \to P\,x : *$由$(*, *)$得出。对$x : A$的抽象得到$A \to *$，由$(*, \square)$。域$A \to *$具有类型$\square$，因此对$P$的抽象得到$(A \to *) \to A \to *$，由$(\square, \square)$。最小的角落是$\lambda P\underline{\omega}$。
3. $\Pi Z{:}*.\,(X \to Y \to Z) \to Z : *$除以$(\square, *)$，两个抽象得到$* \to * \to *$除以$(\square, \square)$。最小的角是$\lambda\omega$。
:::

::: solution exr:dept-elim-from-proj
设$\Gamma, z : \Sigma x{:}A.B \vdash C : s$，设$\Gamma, x : A, y : B \vdash c : C[z := (x, y)]$，且设$\Gamma \vdash p : \Sigma x{:}A.B$。投影得到$\mathrm{fst}\,p : A$和$\mathrm{snd}\,p : B[x := \mathrm{fst}\,p]$。将$x$代入，再将$y$（@lem:dept-pts-basic）代入，得到
$$ \Gamma \vdash c[x := \mathrm{fst}\,p, y := \mathrm{snd}\,p] : C[z := (\mathrm{fst}\,p, \mathrm{snd}\,p)]. $$
由 η 规则和同余性，得 $C[z := (\mathrm{fst}\,p, \mathrm{snd}\,p)] \equiv C[z := p]$。将 $C$ 的前提进行代入可得 $\Gamma \vdash C[z := p] : s$，因此转换得到 $\Sigma\mathrm{E}$ 的类型 $C[z := p]$。在一对 $p = (a, b)$ 上，该项通过两个投影规则归约为 $c[x := a, y := b]$，这是消去规则的计算规则。

没有 η 规则，类型会失效。取一个定义在 Σ 类型上的族$P$，令$C = P\,z$，再取一个变量$p$。那么$P\,(\mathrm{fst}\,p, \mathrm{snd}\,p)$和$P\,p$是不同的范式，因此它们不能通过@thm:dept-decidable相互转换。
:::

::: solution exr:dept-place
系统 F 是$\lambda 2$，带有规则$(*, *)$和$(\square, *)$。项$\lambda X{:}*.\,\lambda x{:}X.\,x$需要$(\square, *)$，因此在$\lambda{\to}$中没有类型。系统$F\omega$是$\lambda\omega$，带有规则$(*, *)$、$(\square, *)$和$(\square, \square)$。@exr:dept-corner第 3 部分中的项$\lambda X{:}*.\,\lambda Y{:}*.\,\Pi Z{:}*.\,(X \to Y \to Z) \to Z$同时需要$(\square, *)$和$(\square, \square)$，因此在$\lambda 2$或$\lambda\underline{\omega}$中都没有类型。LF 是$\lambda P$，带有规则$(*, *)$和$(*, \square)$。在上下文$A : *$中，项$\lambda x{:}A.\,A$的类型是$A \to *$，该类型需要$(*, \square)$，因此在$\lambda{\to}$中没有类型。@alg:dept-pts在@sec:dept-cube中运行，证实了首尾两点。
:::

::: solution exr:dept-conversion
类型保持为范式，因此给定的类型经一步 β 归约变为$\mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero}))$。该项既不是 λ 也不是对，因此模式转换适用，检查器推断出它的类型。常量规则给出$\mathrm{cons} \Rightarrow \Pi n{:}\mathrm{Nat}.\,\mathrm{Nat} \to \mathrm{Vec}\,n \to \mathrm{Vec}\,(\mathrm{succ}\,n)$。应用规则检验$\mathrm{succ}\,\mathrm{zero} \Leftarrow \mathrm{Nat}$，并推断出
$$ \mathrm{cons}\,(\mathrm{succ}\,\mathrm{zero}) \Rightarrow \mathrm{Nat} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero}) \to \mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero})). $$
另外两次应用检查$\mathrm{zero} \Leftarrow \mathrm{Nat}$和$\mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil} \Leftarrow \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$，最后一次如@fig:dept-conversion所示。该项推断出$\mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero}))$。外层的模式转换将它和给定的类型进行比较。按原样，给定类型含有可归约式，而推断出的类型不含，因此这里使用的是转换规则，且两个类型不同。其他所有模式转换比较的都是相等的项。
:::

::: solution exr:dept-exists-snd
1. 第二个投影会是一个项$\mathrm{snd}' : \Pi h{:}(\exists n{:}\mathrm{Nat}.\,P\,n).\,P\,(w\,h)$，它作用于类型为$(\exists n{:}\mathrm{Nat}.\,P\,n) \to \mathrm{Nat}$的项$w$。它要以$h$的见证为前提给出$P$的证明，因此$w$必须返回该见证：$w\,\langle n, q\rangle = n$。所以$w$是第一个投影。对于$P\,n := \mathrm{True}$，@prop:dept-exists表明没有$w$满足$w\,\langle n, \mathrm{trivial}\rangle = n$。因此，第二个投影的类型无法构造。
2. 该消息说明：递归器`Exists.casesOn`只能消去到`Prop`中。它执行了@sec:dept-sigma中`Exists`的限制：其消去器只给出类型为命题的项$C$。这里$C$是`Nat`，它不是命题。
3. 证明是`fun ⟨n, hn⟩ => ⟨n, by omega⟩`。见证者用于构建一个命题的证明，消去规则允许这一过程。
:::

::: solution exr:dept-leibniz
设
$$ \mathrm{sym} := \lambda A{:}*.\,\lambda x{:}A.\,\lambda y{:}A.\,\lambda h{:}\mathrm{Eq}\,A\,x\,y.\ h\,(\lambda z{:}A.\,\mathrm{Eq}\,A\,z\,x)\,(\mathrm{refl}\,A\,x). $$
在上下文$A : *, x : A, y : A$中，类型$\mathrm{Eq}\,A\,x\,y$可转换为$\Pi P{:}A \to *.\,P\,x \to P\,y$。性质$Q := \lambda z{:}A.\,\mathrm{Eq}\,A\,z\,x$的类型是$A \to *$。因此$h\,Q : Q\,x \to Q\,y$，经 β 归约转换为$\mathrm{Eq}\,A\,x\,x \to \mathrm{Eq}\,A\,y\,x$。由于$\mathrm{refl}\,A\,x : \mathrm{Eq}\,A\,x\,x$，函数体的类型是$\mathrm{Eq}\,A\,y\,x$，抽象后得到本题所需的类型。在 Lean 中，同一项写作`fun h => h (fun z => Leibniz z x) (Leibniz.refl x)`。
:::

::: solution exr:dept-nbe-hand
自由变量$y$被送交中性值$y$。对$\lambda x\,y.\,x$求值得到一个闭包。对参数求值得到中性值$y$，于是调用时在$x$送交中性值$y$的情况下对函数体$\lambda y.\,x$求值。得到的值是$\lambda y.\,x$的一个闭包$c$，其中自由变量$y$是$x$。回读时发现$y$正在被使用，于是取新名$y'$，并在中性值$y'$上调用$c$。函数体$x$给出中性值$y$，回读为$y$。结果是$\lambda y'.\,y$。若使用名称$y$，结果会是$\lambda y.\,y$，即恒等函数：绑定变量会捕获自由变量（@def:ulc-substitution）。
:::

::: solution exr:dept-compute
在文件夹`examples`中，命令是`go run ./F7/dept/cmd/dept -check "λn v. cons n zero v" -type "Π(n : Nat). Vec n → Vec (succ n)"`，以及把`-check "(one, cons zero zero nil)" -type "Σ(n : Nat). Vec n"`替换进去的同样命令。Π 示例打印 17 行：6 行检查，7 行推理，4 个转换步骤。它的前几行是

```text
check λn. λv. cons n zero v ⇐ Π(n : Nat). Vec n → Vec (succ n)
  check λv. cons n zero v ⇐ Vec n → Vec (succ n)
    check cons n zero v ⇐ Vec (succ n)
      infer cons n zero v ⇒ Vec (succ n)
```

Σ 示例打印 19 行：6 行检查，8 行推理，5 个转换步骤。它的第五行和第六行是

```text
  check cons zero zero nil ⇐ Vec (succ zero)
    infer cons zero zero nil ⇒ Vec (succ zero)
```

对偶规则用$(\mathrm{Vec}\,n)[n := \mathrm{one}] = \mathrm{Vec}\,\mathrm{one}$检查第二部分。$\mathrm{one}$的值就是其定义的值，因此类型打印为$\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$，最后一步转换将它和推断出的类型比较。该类型经 δ 规则发生了变化。
:::

::: solution exr:dept-sr-sigma
该证明使用了三个事实，其中@lem:dept-pts-basic的证明如下。生成性：若$\Gamma \vdash (a, b) : C$，则存在$A'$和$B'$，使得$\Gamma \vdash a : A'$、$\Gamma \vdash b : B'[x := a]$和$C \equiv \Sigma x{:}A'.B'$成立；若$\Gamma \vdash \mathrm{fst}\,p : C$，则存在$C \equiv A$，使得$\Gamma \vdash p : \Sigma x{:}A.B$成立；若$\Gamma \vdash \mathrm{snd}\,p : C$，则同样存在$C \equiv B[x := \mathrm{fst}\,p]$。单射性：由$\Sigma x{:}A.B \equiv \Sigma x{:}A'.B'$可得$A \equiv A'$和$B \equiv B'$，因为这两个类型的公共可约项由@thm:dept-decidable可知是 Σ 类型。

设$\Gamma \vdash \mathrm{fst}\,(a, b) : C$。由生成性，存在$C \equiv A$，使得$\Gamma \vdash (a, b) : \Sigma x{:}A.B$成立；再由生成性，存在$\Sigma x{:}A'.B' \equiv \Sigma x{:}A.B$，使得$\Gamma \vdash a : A'$成立。由单射性可得$A' \equiv A \equiv C$。类型$C$总有类型，因为类型总能被赋予类型，因此由转换可得$\Gamma \vdash a : C$。

设$\Gamma \vdash \mathrm{snd}\,(a, b) : C$。与之前一样，$\Gamma \vdash b : B'[x := a]$成立，其中$B' \equiv B$且$C \equiv B[x := \mathrm{fst}\,(a, b)]$。由于$\mathrm{fst}\,(a, b) \to a$，且$\equiv$是同余关系，故$B'[x := a] \equiv B[x := a] \equiv C$，再由转换可得$\Gamma \vdash b : C$。项内部的步骤按@thm:dept-subject-reduction的证明处理，只是用$\equiv$代替 β-相等。
:::

::: solution exr:dept-decidable-go
设$A$和$B$是有类型的类型，其值分别为$a$和$b$。求值把每个自由变量映射到自身，把每个已定义的常量映射到其定义的值，这是一步 δ，因此加入 δ 后@prop:dept-nbe成立。证明把 δ 步当作 β 步处理。项$A$和$B$是强正规化的，这由@rem:dept-sn-hypothesis的假设可知。因此`Quote`返回它们的正规形。集合`used`包含所有在作用域内的名称，所以新名称不会造成捕获，`Alpha`在不计绑定名称的情况下比较结果。根据@thm:dept-decidable的第 2 部分，`conv`回答“是”当且仅当$A \equiv B$。

第 2 部分取$(\lambda x.\,y)\,\Omega$，其中$\Omega = (\lambda x.\,x\,x)\,(\lambda x.\,x\,x)$。它的正规形是$y$，但`Eval`会先计算参数$\Omega$，而这个计算不会终止。失败的步骤是@prop:dept-nbe证明中的终止性：对闭包的调用构成了从该项出发的无限归约，这之所以可能，是因为该项不是强正规化的。
:::

::: solution exr:dept-bidir-annotate
记$t^\dagger$为从$t$中去掉定义域并加上标注后得到的项。每个用到的 λ 或成对投影$u$（类型为$T$）都变成$(u' : T')$，其中$u'$是把$u$内部做同样修改后得到的项，$T'$是$T$的正规形。正规形中的类型绝不是 λ 或对，因为 λ 和拥有 Π 型，对拥有 Σ 型，而它们的类型不是种类。所以$T'$是种类、Π 型、Σ 型或中性项，而@thm:dept-bidirectional第 2 部分的证明表明它能推出自己的种类。

我们对$t$做归纳，证明$\Gamma \vdash t : A$对每个$A' \equiv A$都给出$\Gamma \vdash t^\dagger \Leftarrow A'$。我们还证明：若$t$不是 λ 或对，则$t^\dagger$推出一个与$A$可转换的类型。变量、λ、对、种类、Π 型和 Σ 型的情形与@thm:dept-bidirectional第 2 部分的证明相同。对于应用$f\,u$，当$f$不是 λ 时，归纳假设为$f^\dagger$推出一个类型，该情形与中性项的情形相同。若$f$是类型为$T$的 λ，则$f^\dagger = (f' : T')$。这里$T'$推出一个种类，归纳假设检查了$f' \Leftarrow T'$，因为$T' \equiv T$。于是标注规则推出$T'$，它是一个 Π 型，应用规则与之前一样适用。带标注的对的投影与此相同，只是改用 Σ 型。改变模式后即得到检查的结论。
:::

::: solution exr:dept-fomega
系统$F\omega$有种类$K ::= * \mid K \to K$、类型$A ::= X \mid A \to A \mid \forall X{:}K.\,A \mid \lambda X{:}K.\,A \mid A\,A$，以及项$x$、$\lambda x{:}A.\,t$、$t\,u$、$\Lambda X{:}K.\,t$和$t\,A$。在种类上定义$|*| = *$和$|K \to K'| = |K| \to |K'|$；在类型上定义$|X| = X$、$|A \to B| = |A| \to |B|$、$|\forall X{:}K.\,A| = \Pi X{:}|K|.\,|A|$、$|\lambda X{:}K.\,A| = \lambda X{:}|K|.\,|A|$和$|A\,B| = |A|\,|B|$；在项上定义$|\Lambda X{:}K.\,t| = \lambda X{:}|K|.\,|t|$和$|t\,A| = |t|\,|A|$，变量、λ 和应用的情形与类型相同。对$F\omega$的上下文，按声明逐个映射。

对推导做归纳。由公理和规则$(\square, \square)$得$\vdash |K| : \square$；$\Theta \vdash A : K$给出$|\Theta| \vdash |A| : |K|$，其中$\forall$用规则$(\square, *)$，$\to$用规则$(*, *)$，$\lambda X{:}K$用规则$(\square, \square)$；$\Theta; \Gamma \vdash t : A$给出$|\Theta|, |\Gamma| \vdash |t| : |A|$。该映射与代入可交换，即$|A[X := B]| = |A|[X := |B|]$，因此类型中的 β 步映射为 β 步。所以$F\omega$中把类型变为 β-相等类型的规则映射为转换规则，而情形$t\,B$由应用规则给出$|t|\,|B| : |A|[X := |B|] = |A[X := B]|$。
:::

::: solution exr:dept-coquand1988
1. 设$t$是封闭的正规项，具有$\vdash t : \bot$。它既不是变量也不是中性项，因为它是封闭的。它也不是种类或乘积，因为它们的类型是种类，而$\bot$是不同于种类的正规形。所以$t = \lambda C{:}D.\,u$。生成性和 Π-单射性给出$D \equiv *$和$C : * \vdash u : C$，并且由于二者都是正规的，得到$D = *$。现在$u$是正规的。它不是 λ，因为$C$不与乘积可转换。它不是种类或乘积，因为$C$不是种类。所以$u$是中性项，头变量为$C$，这是唯一的变量。由于$C : *$不是乘积，故$u = C$，而$C : * \vdash C : C$需要$* \equiv C$，这不可能成立。若对某个$t$有$\vdash t : \bot$，则由@thm:dept-coc-sn可知$t$有正规形，再由@thm:dept-subject-reduction，该正规形具有类型$\bot$。因此没有封闭项具有类型$\bot$，故$\lambda C$是一致的。
2. 与第 1 部分一样，类型为$\Pi X{:}*.\,X \to X$的封闭正规项$t$形如$\lambda X{:}*.\,u$，其中$X : * \vdash u : X \to X$。中性项$u$的头将是$X$，其类型为$*$，不与$X \to X$可转换。所以$u = \lambda x{:}X.\,v$，其中$X : *, x : X \vdash v : X$。项$v$不是 λ、种类或乘积，因此它是中性项，头为$X$或$x$。这两个类型都不是乘积，所以$v$是$X$或$x$，而只有$x$具有类型$X$。唯一的封闭正规项是$\lambda X{:}*.\,\lambda x{:}X.\,x$。
:::

::: solution exr:dept-barendregt1992
在种类上，对每个种类$K$都有$|K| = *$，所以变量$P : K$变成类型变量$P : *$。对类型$B$做归纳，可知对任意项$t$都有$|B[x := t]| = |B|$，因为该映射删除了类型中的项。在项上，对$t$做归纳得$|t[x := u]| = |t|[x := |u|]$。

1. 类型中的一个 β 步要么收缩某个族参数内部的项的红式，而该映射删去这些项，要么收缩一个族的红式$(\lambda x{:}A.B)\,t \to B[x := t]$。在第二种情况下，由第一个事实，两边都映射到$|B|$。Π 型某一部分内部的步骤不改变$|A| \to |B|$的任何部分，这由归纳法可知。因此 β 步不改变像，$\equiv$也不改变像，因为它由这些步骤生成。
2. 对推导做归纳，同时证明：类型$A$给出$|\Gamma| \vdash |A| : *$。对于前提为$\Gamma, x : A \vdash b : B$的抽象规则，归纳假设给出$\lambda x{:}|A|.\,|b| : |A| \to |B|$。对于前提为$f : \Pi x{:}A.B$和$a : A$的应用规则，归纳假设给出$|f|\,|a| : |B|$，并且$|B[x := a]| = |B|$。起始规则和弱化规则让项变量保留其擦除后的类型。对于转换规则，第 1 部分给出$|A| = |B|$。
3. 这一步骤$(\lambda x{:}A.\,t)\,u \to t[x := u]$映射为$(\lambda x{:}|A|.\,|t|)\,|u| \to |t|[x := |u|] = |t[x := u]|$。在上下文$\mathrm{Nat} : *, \mathrm{Vec} : \mathrm{Nat} \to *, \mathrm{zero} : \mathrm{Nat}$中，该步骤$\lambda v{:}(\lambda n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n)\,\mathrm{zero}.\,v \to \lambda v{:}\mathrm{Vec}\,\mathrm{zero}.\,v$不映射为任何步骤：两边都映射为$\lambda v{:}\mathrm{Vec}.\,v$。
:::

::: solution exr:dept-lean-sigma
```lean
def p : (n : Nat) × Fin (n + 1) := ⟨3, 2⟩
example : p.fst = 3 := rfl
example : p.snd = 2 := rfl
```

由规则$\Sigma\mathrm{E}_2$，项`p.snd`具有类型`Fin (p.fst + 1)`。所以第二个陈述是该类型中的等式，数码`2`被展开成`Fin (p.fst + 1)`的项。两个证明都是`rfl`，因此内核用转换判定它们。内核用 δ 规则展开`p`，并收缩对的投影。于是`p.fst`变成`3`，`2`的类型变成`Fin (3 + 1)`，后者计算得到`Fin 4`。
:::
