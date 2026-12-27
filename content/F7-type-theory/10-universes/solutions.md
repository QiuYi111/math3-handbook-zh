---
title: 答案与解法
---

## 自我检测

::: answer chk:univ-why
1. 由规则$(\square, \square)$，$* \to *$具有类型$\square$。由规则$(\square, *)$，$\Pi A{:}*.\,A$具有类型$*$。在构造演算中，$\square$没有类型，所以$\square \to *$也没有类型。
2. `Type : Type 1`，所以`Type → Type`位于`Sort (imax 2 2)`，即`Type 1`。
:::

::: answer chk:univ-hierarchy
1. `Bool : Type`，所以`ULift.{3} Bool : Type (max 0 3)`，即`Type 3`。
2. `Type`中的一个类型：`PLift : Sort u → Type u`，取`u = 0`时结果为`Type 0`。Lean 输出`PLift (1 = 1) : Type`。
:::

::: answer chk:univ-levels
1. $\mathrm{imax}\,3\,0 = 0$，$\mathrm{imax}\,0\,3 = 3$，以及$\mathrm{imax}\,u\,(v + 1) \equiv \max\,u\,(v + 1)$，因为对$v$的每个值都有$v + 1 \ge 1$。
2. 两者都成立。$\max\,u\,u = u$对每个值都成立。对于$\mathrm{imax}\,u\,u$，当$u = 0$时值为0，当$u \ge 1$时值为$\max\,u\,u = u$。`univ -leq`在每种情况下都确认了两个方向。
:::

::: answer chk:univ-prop
1. 在`Prop`中。`Nonempty α : Prop`，所以Π型位于`Sort (imax 5 0)`，即`Prop`，虽然`Type 3 : Type 4`。Lean 输出`∀ (α : Type 3), Nonempty α : Prop`。
2. `def PExists {α : Sort u} (p : α → Prop) : Prop := ∀ c : Prop, (∀ x, p x → c) → c`.
:::

::: answer chk:univ-girard-paradox
1. $* : *$和规则$(*, *)$给出$\Pi q{:}*.\,q : *$。由应用规则，该类型的项$t$对每个$A : *$给出$t\,A : A$。
2. 规则$(\triangle, \square)$。类型$U = \Pi X{:}\square.\,\dots$要对所有种类量化，所以需要这条规则。
:::

::: answer chk:univ-irrelevance
1. 不对。它的构造函数`Nonempty.intro (val : α)`带有参数`val`，这是数据而不是索引，所以`Nonempty.rec`的动机指向`Prop`。Lean 中没有项能从`Nonempty α`的证明中读出`α`的项，因此`Classical.choice`必须是一条公理。
2. 它们定义相等：`⟨4, h₄⟩`和`⟨5, h₅⟩`是同一命题的两个证明，所以`f ⟨4, h₄⟩ ≡ f ⟨5, h₅⟩`，而`rfl`证明了这个等式。
:::

::: answer chk:univ-sizes
1. 一个。该类型是一个命题，且有证明`fun _ h => h`，所以它的集合是$\{\emptyset\}$。
2. `Type 0`包含`ℕ`，其集合$\omega$是无限的。$V_\omega$的每个成员都是有限的，所以$\omega \notin V_\omega$。
:::

## 解法

::: solution exr:univ-nat-prop
`ℕ : Sort 1`和`Prop : Sort 1`，所以`ℕ → Prop`位于`Sort (imax 1 1) = Sort 1`，即`Type`。于是`ℕ → ℕ → Prop`是`ℕ → (ℕ → Prop)`，两部分都位于`Sort 1`，所以它也在`Type`中。Lean 输出`ℕ → Prop : Type`。`ℕ`上的谓词是数据，不是命题，因为余域`Prop`是类型而不是命题。
:::

::: solution exr:univ-poly-id
在语境`α : Type`中，类型`α → α`位于`Sort (imax 1 1) = Sort 1`。定义域`Type`位于`Sort 2`，所以`∀ α : Type, α → α`位于`Sort (imax 2 1) = Sort 2`，即`Type 1`。取`α : Sort u`时，类型`α → α`位于`Sort (imax u u)`，定义域`Sort u`位于`Sort (u + 1)`。所以整个类型位于$\mathrm{imax}\,(u + 1)\,(\mathrm{imax}\,u\,u)$。由@prop:univ-imax-prop，$\mathrm{imax}\,u\,u \equiv u$，所以层级是$\mathrm{imax}\,(u + 1)\,u$，Lean 输出`Sort (imax (u + 1) u)`。当$u = 0$时为 0，否则为$u + 1$。
:::

::: solution exr:univ-imax-1-0
$\mathrm{imax}\,1\,0 = 0$，因为第二个参数是 0。类型`∀ n : ℕ, n = n`的定义域位于`Sort 1`，余域位于`Prop`，所以它位于`Prop`。$\mathrm{imax}\,0\,1 = \max\,0\,1 = 1$。类型`1 = 1 → ℕ`，即从`1 = 1`的证明到数的函数，位于`Type`，Lean 输出`1 = 1 → ℕ : Type`。Lean 还通过`rfl`证明了`Sort (imax 1 0) = Prop`和`Sort (imax 0 1) = Type`。
:::

::: solution exr:univ-constraint-fails
1. 不成立。在情形$u \ge 1$中，右边是$u + 1 \ge 2$，但在情形$u = 0$中它是 1。`univ`输出`u≥1: 2 ≤ u+1 yes`和`u=0: 2 ≤ 1 no`。
2. 成立。第二个参数$v + 1$对每个值都至少为 1，所以右边在每种情形下都是$\max\,u\,(v + 1)$，`univ`给出`true`。
3. 不成立。在情形$u \ge 1$、$v = 0$、$w \ge 1$中，左边是$\mathrm{imax}\,u\,w = \max\,u\,w$，右边是$\mathrm{imax}\,0\,w = w$。`univ`输出`u≥1 v=0 w≥1: max(u, w) ≤ w no`。在$u = 2$、$v = 0$、$w = 1$时，两个值分别是 2 和 1。
:::

::: solution exr:univ-ulift
`Bool : Type`，所以`ULift.{2} Bool : Type (max 0 2)`，即`Type 2`。`Type 1 : Type 2`，所以`ULift.{0} (Type 1) : Type (max 2 0)`，即`Type 2`。`2 + 2 = 4 : Prop`，所以`PLift (2 + 2 = 4) : Type`。Lean 输出这三个宇宙。映射是`toU b := ULift.up b`和`ofU x := x.down`。然后由投影的 ι 规则得到`ofU (toU b) ≡ b`，由结构的 η 规则得到`toU (ofU x) ≡ x`，如@prop:univ-ulift所示。Lean 通过`rfl`接受这两个等式。
:::

::: solution exr:univ-or-large
@thm:univ-no-large-or的证明使用了同一命题的两个证明，它们分别由`True ∨ True`的两个不同构造器`Or.inl trivial`和`Or.inr trivial`构造。无关性使它们相等，而ι规则把它们送到不同的值。由构造器构造的`Ev 4`的证明没有这种选择。构造器`zero`只给出`Ev 0`，所以`Ev 4`的证明是`add_two 2 h`。于是`h : Ev 2`是`add_two 0 h'`，`h' : Ev 0`是`zero`。因此`Ev 4`只有一个由构造器构造的证明，即`add_two 2 (add_two 0 zero)`，这个论证不适用。Lean 仍给`Ev.rec`提供动机`(a : ℕ) → Ev a → Prop`，因为@def:univ-subsingleton-elim统计构造器的数量，而`Ev`有两个。
:::

::: solution exr:univ-subsingleton-test
1. 只能是命题。参数`p`的类型是`Prop`，这是类型而不是命题，所以`p`是数据，而`Box`没有索引。若允许大消除，`Box`的证明会返回一个命题。
2. 任何排序均可。参数`h : a`是一个证明。
3. 任何排序均可。参数`x`是结果`Pt α x`的索引。
4. 只能是命题。参数`y`是数据，而且结果的唯一索引是`x`。

Lean 给`Box.rec`和`Sq.rec`提供指向`Prop`的动机，给`Wrap.rec`和`Pt.rec`提供指向`Sort u_1`的动机。`LargeElim`给出相同的答案。
:::

::: solution exr:univ-pand
`def POr (a b : Prop) : Prop := ∀ c : Prop, (a → c) → (b → c) → c`。由@prop:univ-prop-impredicative，它是一个命题。由`h : POr a b`，项`h (a ∨ b) Or.inl Or.inr`证明了`a ∨ b`。反过来，由`h : a ∨ b`，项`fun c f g => h.elim f g`证明了`POr a b`。Lean 接受两者。`POr a b`的任何证明都不会计算出`Bool`。量词范围是`c : Prop`，而`Bool`不是命题。另外，`POr a b`是命题，所以由它到`Bool`的每个函数都是常数，依据是@prop:univ-exists-truncated，其证明对每个命题都适用。
:::

::: solution exr:univ-compute-levels
对于`Arr`，主体`α → β`位于`Sort (imax (w + 1) (z + 1))`，声明的类型是`Sort (max w z + 1)`，即$\max\,(w + 1)\,(z + 1)$。`univ -leq "imax (w+1) (z+1)" -than "max (w+1) (z+1)"`在四种情形下都成立，反方向也成立。对于`Fam`，主体`Type w → Type w`位于`Sort (imax (w + 2) (w + 2))`，声明的类型是`Sort (w + 2)`；两个方向都成立。对于`Pred`，主体`α → Prop`位于`Sort (imax w 1)`，声明的类型`Type`是`Sort 1`。方向$1 \le \mathrm{imax}\,w\,1$成立，但`univ -leq "imax w 1" -than "1"`输出`w≥1: w ≤ 1 no`，在$w = 2$时值为 2。Lean 接受`Arr`和`Fam`，拒绝`Pred`，并提示`α → Prop`的类型是`Sort (max 1 w)`，而期望的是`Type`。结果为`Sort (max 1 w)`的声明被接受。
:::

::: solution exr:univ-compute-hurkens
初始时，这个项有 2553 个节点。每过 1000 步，大小依次为 19175、26083、31383、36695、40151、43847、47311、50503、52583、58331、57883、61883、66203、67035、68507、71415、73371、76763、75715 和 79239，运行以`no normal form within 20000 steps`结束。大小并非每次报告都增加：它从 58331 降到 57883，又从 76763 降到 75715。在 λC 中，程序报告`Π(X : *). (((X → *) → *) → X) → (X → *) → *`不匹配`*`。这里是$U$，一种 λC。在$\sigma = \lambda s{:}U.\,s\,U\,\tau$中，项$s$的第一个参数要求类型`*`，所以它不能接受$U$。
:::

::: solution exr:univ-lean-prop
Lean 接受例题`rfl`，因为两边是同一个项。这里`Eq`在其类型`Prop : Type`中取两边，因此这个等式是两个命题之间的关系，这两个命题是`Prop`类型的项。类型`∀ α : Type, α → α`对`Type`和`Type : Type 1`进行量化，因此它存在于`Sort (imax 2 1)`中，即`Type 1`。Lean 输出`(α : Type) → α → α : Type 1`。如果它在`Type`中，则`Type`会包含一个对所有`Type`进行量化的类型，而规则@def:univ-imax禁止除`Prop`之外的所有宇宙中存在这样的类型。
:::

::: solution exr:univ-lean-lift
`example (α : Type) : Type 1 := ULift.{1} α`被接受，因为`ULift.{1} α : Type (max 0 1)`。两个证明是`fun _ h₁ h₂ => proof_irrel h₁ h₂`和`fun _ _ _ => rfl`。第二个证明用到了定义性证明无关性，见@prop:univ-irrelevance。Lean 三者都接受。
:::

::: solution exr:univ-imax-prop-proof
证明与正文相同。若$b = 0$，则$\mathrm{imax}\,a\,b = 0 \le \max\,a\,b$。若$b \ge 1$，则$\mathrm{imax}\,a\,b = \max\,a\,b \ge 1$。所以$\mathrm{imax}\,a\,b = 0$当且仅当$b = 0$，且两部分均成立。对于结合律，取$a = 2$、$b = 0$和$c = 1$。则$\mathrm{imax}\,2\,(\mathrm{imax}\,0\,1) = \mathrm{imax}\,2\,1 = 2$，但$\mathrm{imax}\,(\mathrm{imax}\,2\,0)\,1 = \mathrm{imax}\,0\,1 = 1$。对于最后一个恒等式，若$b = c = 0$，两边均为0。若$b \ge 1$且$c \ge 1$，两边均为$\max\,a\,b\,c$。若$b \ge 1$且$c = 0$，左边是$\max\,a\,b$，右边是$\max\,(\max\,a\,b)\,0 = \max\,a\,b$。情形$b = 0$、$c \ge 1$相同。
:::

::: solution exr:univ-level-decidable-proof
固定一个情形$Z$及其对该情形的赋值$\rho$，其中$\rho(u) = 0$对应$u \in Z$，其余情况为$\rho(u) \ge 1$。我们对$l$进行归纳，证明第2步中的形式$F(l)$的值为$[\![l]\!]_\rho$。当$0$时，该形式为$0$。对于$Z$中的变量，其值为$0$，即该变量的实际值。对于位于$Z$之外的变量$u$，其值为$u + 0$。对于$l + 1$，将每部分及常数部分都加1，则最大值也增加1。对于$\max\,l\,m$，两形式的各部分保持不变，每个变量取较大的偏移量，常数取较大者，从而得到两个值的最大值。对于$\mathrm{imax}\,l\,m$：若$F(m)$为$0$，则$[\![m]\!]_\rho = 0$，值为0；否则$F(m)$的常数项为$c \ge 1$或某部分$u + k$满足$\rho(u) \ge 1$，因此$[\![m]\!]_\rho \ge 1$，值为$\max$的两个值之和。去掉$c$时，当某部分$u + k$满足$k + 1 \ge c$，值保持不变，因为$\rho(u) + k \ge k + 1 \ge c$。

若步骤 3 在某情形下成功，则该情形的每个$\rho$上，$F(l)$的每一部分至多是$F(m)$的某一对应部分：即$u + k \le u + k'$，以及$c \le d$或$c \le k' + 1 \le \rho(v) + k'$。因此$[\![l]\!]_\rho \le [\![m]\!]_\rho$。若步骤 3 因某一部分$u + k$而失败，令$K$为$F(m)$的常数和偏移量的上界。取$\rho(u) = N$使$N > K + 1$，令$Z$之外的其余变量为 1，令$Z$中的变量为 0。则$[\![l]\!]_\rho \ge N + k$，但$F(m)$的每一部分至多是$K + 1 < N$或$N + k'$，其中$k' < k$。若步骤 3 因$c$而失败，令$Z$之外的每个变量为 1。则$[\![l]\!]_\rho \ge c$，但$F(m)$的值为$\max\,(d, k'_1 + 1, \dots) < c$。因此$l \le m$当且仅当步骤 3 在每个$2^n$情形中都成功，而$l \equiv m$是两次这样的检查。
:::

::: solution exr:univ-subsingleton-proof
证明同@thm:univ-subsingleton。记$c : \Pi \vec{x}.\,T\,\vec{p}\,\vec{\imath}(\vec{x})$，并设$c\,\vec{a}$与$c\,\vec{b}$有相同类型。对$k$归纳，得$a_j \equiv b_j$对$j < k$成立，因此第$k$个参数类型相同。若它是命题，则由无关性得$a_k \equiv b_k$。否则第$k$个参数是结果的索引$\imath_j$，两个类型$T\,\vec{p}\,\vec{\imath}(\vec{a})$与$T\,\vec{p}\,\vec{\imath}(\vec{b})$相等，故$a_k \equiv b_k$。ι-约简由相同构件组成，因此相等。对传输，`h ▸ x`是以`fun b _ => C b`为动机、`x`为值、`h`为证明的`Eq.rec`。由`h : a = a`与`Eq.refl a : a = a`，无关性给出`h ≡ Eq.refl a`。`Eq`的 ι 规则把`Eq.rec x (Eq.refl a)`约简为`x`。两条规则是定义性证明无关性和 ι 规则。Lean 接受`(h ▸ x : C a) = x := rfl`。
:::

::: solution exr:univ-hurkens-steps
展开$\sigma$和$\tau$。于是$\sigma\,(\tau\,t) \to \tau\,t\,U\,\tau$，且$\tau$的三个参数$t$、$U$、$\tau$各经一步 β 归约，得到$\lambda p{:}\mathcal{P}U.\,t\,(\lambda x{:}U.\,p\,(\tau\,(x\,U\,\tau)))$。项$x\,U\,\tau$是$\sigma\,x$的归约式，因此@eq:univ-sigma-tau在 β 意义下成立。

在$\ell_1$中，有$p : \mathcal{P}U$和$h_1 : \Pi x{:}U.\,\sigma\,x\,p \to p\,x$。于是$h_1\,\Omega : \sigma\,\Omega\,p \to p\,\Omega$。取$t_0 = \lambda p{:}\mathcal{P}U.\,\Pi x{:}U.\,(\sigma\,x\,p \to p\,x)$，有$\Omega = \tau\,t_0$和$\sigma\,\Omega\,p =_\beta t_0\,p' =_\beta \Pi x{:}U.\,\sigma\,x\,p' \to p'\,x$。接着$h_1\,(\tau\,(\sigma\,x)) : \sigma\,(\tau\,(\sigma\,x))\,p \to p\,(\tau\,(\sigma\,x))$，它与$\sigma\,x\,p' \to p'\,x$β-相等。因此由转换，$\lambda x{:}U.\,h_1\,(\tau\,(\sigma\,x))$具有类型$\sigma\,\Omega\,p$，且$\ell_1\,p\,h_1 : p\,\Omega$。

规则$(\triangle, \square)$给$U$定类型：$X : \square$，且$\square : \triangle$，而体$(\mathcal{P}\mathcal{P}X \to X) \to \mathcal{P}\mathcal{P}X$按规则$(\square, \square)$是一个类。类型$\mathcal{P}\mathcal{P}U \to U$是从类到类的 Π 型，因此规则$(\square, \square)$给它定类型。
:::

::: solution exr:univ-girard1972
本文沿用 Burali-Forti 悖论（@thm:wo-burali-forti）。它在系统 U 中构造所有良序的类型，按大小排序，并证明这个序本身是良序的，因此它是该类型中的一个序，且比自身小。规则$(\triangle, *)$构造对所有类进行量化的命题。Hurkens 的项不含这样的命题。它唯一以$\square$为量词域的式子位于$U = \Pi X{:}\square.\,\dots$，其体是一个类，因此用规则$(\triangle, \square)$。它的命题对$U$的点和类进行量化，用规则$(\square, *)$和$(*, *)$。因此 λU⁻ 就够了。
:::

::: solution exr:univ-hurkens1995
用集合记号，对每个$t$∈$\mathcal{P}\mathcal{P}U$，等式是$\sigma(\tau(t)) = \{p \mid \{y \mid \tau(\sigma(y)) \in p\} \in t\}$：类$p$属于$\sigma(\tau(t))$，当且仅当点$y$中满足$\tau(\sigma(y)) \in p$的类属于$t$。用@eq:univ-hurkens-defs的项，成员关系就是应用，而类$\{y \mid \tau(\sigma(y)) \in p\}$是$p' = \lambda y{:}U.\,p\,(\tau\,(\sigma\,y))$。因此该等式表示$\sigma\,(\tau\,t)\,p =_\beta t\,p'$，即@eq:univ-sigma-tau，已在@exr:univ-hurkens-steps中验证。被证明良序又被反驳为良序的点是$\Omega$。
:::
