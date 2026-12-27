---
title: 答案与解法
---

## 自我检测

::: answer chk:sysf-rules
1. $\mathrm{id} = \Lambda X.\lambda x{:}X.x$具有类型$\forall X.X \to X$，由变量${\to}\mathrm{I}$、${\forall}\mathrm{I}$得出。然后${\forall}\mathrm{E}$与$B = \forall X.X \to X$结合得到$\vdash \mathrm{id}\,[\forall X.X \to X] : (\forall X.X \to X) \to \forall X.X \to X$，而${\to}\mathrm{E}$与$\mathrm{id}$的第二个副本结合得到类型$\forall X.X \to X$。`sysf -check`打印出相同的树，其叶节点为$\mathrm{id}$。
2. $\forall W.X \to W \to Y$：被约束变量$Y$被改名，这样被替换进来的$Y$就不会被捕获。
3. 先做一步$\beta\forall$-归约，得到$(\lambda x{:}A.x)\,N$；再做一步$\beta$-归约，得到$N$。各步的擦除分别是$(\lambda x.x)\,|N|$、$(\lambda x.x)\,|N|$和$|N|$。
:::

::: answer chk:sysf-encodings
1. $\mathrm{and} = \lambda a{:}\mathrm{Bool}.\lambda b{:}\mathrm{Bool}.a\,[\mathrm{Bool}]\,b\,\mathrm{false}$.
2. 它不具有形式$\Lambda X.\lambda f.\lambda x.f^n x$，因为没有$\lambda x$。把它应用到$[A]$、$f$和$a$上，得到$f\,a$，与$\overline{1}$一样；它的η-展开是$\overline{1}$。
3. $\mathrm{cons}\,[A]\,a\,(\mathrm{cons}\,[A]\,b\,(\mathrm{nil}\,[A]))$。追加操作是$\Lambda X.\lambda c{:}A \to X \to X.\lambda n{:}X.c\,a\,(c\,b\,n)$，它是$[a, b]$的标准形；当$a = \overline{1}$、$b = \overline{2}$时，`sysf -norm`用$26$步找到它。
:::

::: answer chk:sysf-logic
1. $\lambda p{:}A \wedge B.\Lambda X.\lambda k{:}B \to A \to X.p\,[X]\,(\lambda a{:}A.\lambda b{:}B.k\,b\,a)$.
2. 由@prop:sysf-connectives的第4部分，取$B = \forall Z.Z \to Z$和$M = \mathrm{id}$，得到$\Lambda X.\lambda k{:}(\forall Y.Y \to X).k\,[\forall Z.Z \to Z]\,\mathrm{id}$。该公式表示某个命题成立，而$\forall Z.Z \to Z$就是这样一个成立的命题。
3. 否则这条规则会推出过多结论。取$A = Y$、$C = Y$和$N = y$，它会把$\exists Y.Y$的闭证明变成$Y$的证明，且不需要任何开放假设；然后${\forall}\mathrm{I}$会给出$\bot$的闭证明。在项上，$P\,[Y]$期望一个经过约束变元改名后类型为$\forall Y'.Y' \to Y$的参数，而$\Lambda Y.\lambda y{:}Y.y$没有这个类型。
:::

::: answer chk:sysf-parametricity
1. 对所有闭类型$B$、$C$，对所有$R : B \leftrightarrow C$和所有$(b, c), (b', c') \in R$，都有：$(f\,[B]\,b\,b', g\,[C]\,c\,c') \in R$。
2. 若$u =_\beta b$且$u =_\beta u'$，则$u' =_\beta b$，因为$=_\beta$是等价关系；对$v$也同样成立。
3. 两边都β-等于$\mathrm{nil}\,[C]$：空列表的像是空的。这个命题对这个$r$没有更多的内容。
:::

## 解答

::: solution exr:sysf-derive
对$\mathrm{id}\,[\mathrm{Bool}]\,\mathrm{true}$：由$\vdash \mathrm{id} : \forall X.X \to X$经${\forall}\mathrm{E}$得到$\vdash \mathrm{id}\,[\mathrm{Bool}] : \mathrm{Bool} \to \mathrm{Bool}$，再对前提${\to}\mathrm{E}$使用它；$\vdash \mathrm{true} : \mathrm{Bool}$则由对 var$x : X, y : X \vdash x : X$依次使用两次${\to}\mathrm{I}$和${\forall}\mathrm{I}$得到。对$\mathrm{comp}$：在语境$g : Y \to Z, f : X \to Y, x : X$中，${\to}\mathrm{E}$给出$f\,x : Y$，再给出$g\,(f\,x) : Z$；三次${\to}\mathrm{I}$在空语境中给出$(Y \to Z) \to (X \to Y) \to X \to Z$，三次${\forall}\mathrm{I}$给出该类型，由于语境为空，它们的附加条件成立。`sysf -check`把$\mathrm{id}$和$\mathrm{true}$作为定义叶子打印出来。
:::

::: solution exr:sysf-typable
1. $\forall X.X \to (X \to X) \to X$.
2. 它在${\to}\mathrm{E}$处失败：$x$的类型是$\forall X.X \to X$，不是箭头类型。这个项需要一个实例，如$x\,[\forall X.X \to X]\,x$中那样。
3. 它在${\forall}\mathrm{E}$处失败：$x$的类型是$X$，不是$\forall X.A$类型的。
:::

::: solution exr:sysf-bool-ops
$\mathrm{or} = \lambda a{:}\mathrm{Bool}.\lambda b{:}\mathrm{Bool}.a\,[\mathrm{Bool}]\,\mathrm{true}\,b$。在正规序下，$\mathrm{or}\,\mathrm{false}\,\mathrm{true}$经两次$\beta$-归约得到$\mathrm{false}\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{true}$，经一次$\beta\forall$-归约得到$(\lambda x{:}\mathrm{Bool}.\lambda y{:}\mathrm{Bool}.y)\,\mathrm{true}\,\mathrm{true}$，再经两次$\beta$-归约得到$\mathrm{true}$：共$4$步$\beta$-归约和$1$步$\beta\forall$-归约，正如`sysf -norm`打印的那样。
:::

::: solution exr:sysf-exp
1. 在$\mathrm{exp}_1$、$n\,[\mathrm{Nat}] : (\mathrm{Nat} \to \mathrm{Nat}) \to \mathrm{Nat} \to \mathrm{Nat}$和$\mathrm{mul}\,m : \mathrm{Nat} \to \mathrm{Nat}$中。在$\mathrm{exp}_2$中，$m\,[X] : (X \to X) \to X \to X$的类型是$(X \to X) \to (X \to X)$，所以$n\,[X \to X]\,(m\,[X]) : (X \to X) \to X \to X$，而${\forall}\mathrm{I}$给出$\mathrm{Nat}$。由@prop:sysf-numerals得$\mathrm{exp}_1\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta (\mathrm{mul}\,\overline{m})^n\,\overline{1} \twoheadrightarrow_\beta \overline{m^n}$。对于$\mathrm{exp}_2$，$\overline{m}\,[X]\,f \twoheadrightarrow_\beta \lambda x{:}X.f^m x$和$\overline{m}\,[X]\,(\lambda x{:}X.f^j x) \twoheadrightarrow_\beta \lambda x{:}X.f^{jm} x$。因此，通过对$n \ge 1$进行归纳，$\overline{m}\,[X]$对$f$应用$n$次得到$\lambda x{:}X.f^{m^n} x$，以及$\mathrm{exp}_2\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \overline{m^n}$。对于$n = 0$，应用$0$次得到$f$，所以$\mathrm{exp}_2\,\overline{m}\,\overline{0} \twoheadrightarrow_\beta \Lambda X.\lambda f{:}X \to X.f$，即@prop:sysf-booleans的额外正规项。它是不等于$\overline{1}$的正规形，因此由@thm:sysf-church-rosser可知，它不与$\overline{1}$β相等，尽管$\overline{1}$是它的η展开。
2. 在$\overline{2}$和$\overline{3}$上：$\mathrm{exp}_1$走$206$步（$160$ $\beta$步，$46$ $\beta\forall$步），而$\mathrm{exp}_2$走$24$步（$16$ $\beta$步，$8$ $\beta\forall$步）。前者通过重复相加，把每个幂构建为数词；后者组合迭代器，数词$\overline{8}$只出现在正规形中。
3. 两者都不是，两种类型共用一个$N_A$。删除$\lambda m.\lambda n.n\,(\mathrm{mul}\,m)\,\overline{1}$需要$n : N_{N_A}$，而$\mathrm{exp}_2$的删除$\lambda m.\lambda n.n\,m$需要$m : N_A$和$n : N_{A \to A}$。在系统F中，一个数词同时用于两种类型。
:::

::: solution exr:sysf-sum-swap
$\mathrm{swap} = \Lambda A.\Lambda B.\lambda s{:}A + B.s\,[B + A]\,(\mathrm{inr}\,[B]\,[A])\,(\mathrm{inl}\,[B]\,[A])$；第一个函数的类型是$A \to B + A$，第二个是$B \to B + A$。然后$\mathrm{swap}\,[A]\,[B]\,(\mathrm{inl}\,[A]\,[B]\,a) \twoheadrightarrow_\beta \mathrm{inl}\,[A]\,[B]\,a\,[B + A]\,(\mathrm{inr}\,[B]\,[A])\,(\mathrm{inl}\,[B]\,[A]) \twoheadrightarrow_\beta \mathrm{inr}\,[B]\,[A]\,a$。对于$\overline{2}$，`sysf -norm`经过$12$步（$5$ $\beta$步，$7$ $\beta\forall$步）得到$\mathrm{inr}\,[\mathrm{Bool}]\,[\mathrm{Nat}]\,\overline{2}$的正规形。
:::

::: solution exr:sysf-two-points
$R$在转换下封闭，$(\mathrm{true}, b) \in R$因为$\mathrm{true}\,[B]\,b\,c =_\beta b$，且$(\mathrm{false}, c) \in R$。由@thm:sysf-abstraction可知，$(M, M) \in [\![\forall X.X \to X \to X]\!]$。第3条结合$\mathrm{Bool}$、$B$和$R$，再应用两次第2条，得到$(M\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}, M\,[B]\,b\,c) \in R$，这就是结论。
:::

::: solution exr:sysf-exists
1. 取$A = Y \times (Y \to \mathrm{Bool})$、$B = \mathrm{Bool}$和$M = \mathrm{pair}\,[\mathrm{Bool}]\,[\mathrm{Bool} \to \mathrm{Bool}]\,\mathrm{true}\,\mathrm{not}$，它们的类型是$A[Y := \mathrm{Bool}]$。
2. $\mathrm{run} = \lambda p{:}T.p\,[\mathrm{Bool}]\,(\Lambda Y.\lambda q{:}Y \times (Y \to \mathrm{Bool}).\mathrm{snd}\,[Y]\,[Y \to \mathrm{Bool}]\,q\,(\mathrm{fst}\,[Y]\,[Y \to \mathrm{Bool}]\,q))$，用$C = \mathrm{Bool}$消去。`sysf -norm`经过$31$步（$18$ $\beta$步，$13$ $\beta\forall$步）得到$\mathrm{false}$，即$\mathrm{not}\,\mathrm{true}$的值。
3. 该状态具有类型$Y$。要把它返回，消去需要$C = Y$，且侧条件禁止在$C$中出现$Y$。程序只能通过该方法使用该状态。类型$\exists Y.A$就是这样隐藏数据的类型的。
:::

::: solution exr:sysf-lean-connectives
```lean
def ImpOr (A B : Prop) : Prop := ∀ C : Prop, (A → C) → (B → C) → C
def ImpEx {α : Type} (P : α → Prop) : Prop := ∀ C : Prop, (∀ a, P a → C) → C

theorem impOr_iff (A B : Prop) : ImpOr A B ↔ A ∨ B :=
  Iff.intro (fun h => h (A ∨ B) Or.inl Or.inr) (fun h _ f g => h.elim f g)

theorem impEx_iff {α : Type} (P : α → Prop) : ImpEx P ↔ ∃ a, P a :=
  Iff.intro (fun h => h (∃ a, P a) (fun a p => ⟨a, p⟩)) (fun ⟨a, p⟩ _ k => k a p)

#print axioms impOr_iff  -- does not depend on any axioms
#print axioms impEx_iff  -- does not depend on any axioms
```
:::

::: solution exr:sysf-erasure
1. 由$M$进行归纳；擦除会消除类型，而类型替换仅改变类型。
2. 在根部，由第1部分得到$|(\lambda x{:}A.M)\,N| = (\lambda x.|M|)\,|N| \to_\beta |M|[x := |N|] = |M[x := N]|$，以及$|(\Lambda X.M)\,[B]| = |M| = |M[X := B]|$。一个项内的步骤会在擦除的同一位置产生一个步骤，或者若为$\beta\forall$-步则无步骤。
3. 一个$\beta\forall$-步移除一个$\Lambda$且不添加任何内容，因为$M[X := B]$仅改变类型。所以该项中的$\Lambda$数量减少。
4. 依第3部分，$M$的无限约简具有无穷多个$\beta$步；依第2部分，其擦除是一个$|M|$的无限约简。
:::

::: solution exr:sysf-numeral-free
设$\rho X = R$，即成对关系$(u, v)$与$h\,u =_\beta v$。则$(k, k') \in [\![X \to X]\!]\rho$：若$h\,u =_\beta v$，则$h\,(k\,u) =_\beta k'\,(h\,u) =_\beta k'\,v$。亦有$(b, h\,b) \in R$。由@thm:sysf-abstraction及第3条和第2条，得$(M\,[B]\,k\,b, M\,[C]\,k'\,(h\,b)) \in R$，这就是结论。对于$\overline{n}$，它表示$h\,(k^n b) =_\beta k'^n (h\,b)$。对于$\Lambda X.\lambda f{:}X \to X.f$，它表示$h\,(k\,b) =_\beta k'\,(h\,b)$，即情形$n = 1$。
:::

::: solution exr:sysf-identity-extension
设$b' = b\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}$，且设$B$、$C$、$R$和$(u, u'), (v, v') \in R$已知。我们需要$(b\,[B]\,u\,v, b'\,[C]\,u'\,v') \in R$。关系$R''$在转换下封闭。由于$\mathrm{true}\,[C]\,u'\,v' =_\beta u'$，$(u, \mathrm{true}) \in R''$，同样地，$(v, \mathrm{false}) \in R''$成立。由@thm:sysf-abstraction、$(b, b) \in [\![\mathrm{Bool}]\!]$，因此第3条结合$B$、$\mathrm{Bool}$和$R''$得到$(b\,[B]\,u\,v, b') \in R''$，即$(b\,[B]\,u\,v, b'\,[C]\,u'\,v') \in R$。
:::

::: solution exr:sysf-filter
定理：$\mathrm{map}\,[B]\,[C]\,f\,(s\,[B]\,(\lambda u{:}B.p\,(f\,u))\,l) =_\beta s\,[C]\,p\,l'\,[\mathrm{List}\,C]\,(\mathrm{cons}\,[C])\,(\mathrm{nil}\,[C])$。设$\rho X = R$为$f$的图，如@prop:sysf-map的证明中那样。由@thm:sysf-abstraction知，对每个类型为$\mathrm{Bool}$的闭项$t$，有$(t, t) \in [\![\mathrm{Bool}]\!]$，因此由@lem:sysf-relation的第1部分可知，$\mathrm{Bool}$中每一对β相等的闭项都在$[\![\mathrm{Bool}]\!]$中。故有$(\lambda u{:}B.p\,(f\,u), p) \in [\![X \to \mathrm{Bool}]\!]\rho$：若$f\,u =_\beta v$，则$p\,(f\,u) =_\beta p\,v$。取该证明中的$(l, l') \in [\![\mathrm{List}\,X]\!]\rho$，有$(s\,[B]\,(\lambda u.p\,(f\,u))\,l, s\,[C]\,p\,l') \in [\![\mathrm{List}\,X]\!]\rho$，该证明的结尾即得此定理。对于滤子，它说明：先对$f$作映射，再保留满足$p$的项，等同于先保留像满足$p$的项，再作$f$映射。
:::

::: solution exr:sysf-wadler1989
设$E : B \leftrightarrow B$为β相等，$G : B \leftrightarrow C$为$f$的图，$\rho$把$X$映到$E$，把$Y$映到$G$。由@thm:sysf-abstraction并应用两次第3条，得$(m\,[B]\,[B], m\,[B]\,[C]) \in [\![(X \to Y) \to \mathrm{List}\,X \to \mathrm{List}\,Y]\!]\rho$。对$(\lambda x{:}B.x, f)$属于$[\![X \to Y]\!]\rho$，因为$u =_\beta u'$给出$f\,((\lambda x.x)\,u) =_\beta f\,u'$。@prop:sysf-map证明的第一步中，取$f$的恒等映射，得到$(l, l) \in [\![\mathrm{List}\,X]\!]\rho$。所以$(m\,[B]\,[B]\,(\lambda x.x)\,l, m\,[B]\,[C]\,f\,l) \in [\![\mathrm{List}\,Y]\!]\rho$；该证明的结尾结合$c_1 = \lambda a.\lambda t.\mathrm{cons}\,[C]\,(f\,a)\,t$、$c_2 = \mathrm{cons}\,[C]$和$\mathrm{nil}\,[C]$，给出该等式。
:::

::: solution exr:sysf-reynolds1984
1. $F(\mathrm{id})(\varphi) = \lambda q.\varphi(q) = \varphi$，以及$F(g' \circ g)(\varphi) = \lambda q.\varphi(q \circ g' \circ g) = F(g')(F(g)(\varphi))$。
2. $(F(T), F(\mathrm{in}))$是一个代数，因此存在$h \colon T \to F(T)$，具有$h \circ \mathrm{in} = F(\mathrm{in}) \circ F(h)$。则$\mathrm{in} \circ h$满足$(\mathrm{in} \circ h) \circ \mathrm{in} = \mathrm{in} \circ F(\mathrm{in} \circ h)$，正如$\mathrm{id}_T$所做，所以由唯一性得$\mathrm{in} \circ h = \mathrm{id}_T$。且$h \circ \mathrm{in} = F(\mathrm{in} \circ h) = \mathrm{id}$。
3. 在$D$中，设$U = S \to D$和$d_0 \ne d_1$。由对角线论证，不存在从$U$到$U \to D = F(S)$的满射：对$e \colon U \to F(S)$，函数$q \mapsto$（一个不同于$e(q)(q)$的元素）不是$e$的值。从$s$到这样一个函数的映射是单射$S \to U$，该函数在$s$处取$d_1$，在其他处取$d_0$。单射$F(S) \to S$会给出单射$F(S) \to U$，又因$F(S)$非空，从而给出满射$U \to F(S)$。
4. 根据第2部分，初始代数给出一个双射$\mathrm{in} \colon F(T) \to T$，但第3部分禁止了这一点，因为$D$包含两个元素$\mathrm{true}$和$\mathrm{false}$。
:::
