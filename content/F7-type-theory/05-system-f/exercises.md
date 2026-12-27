---
title: 练习
---

::: exercise exr:sysf-derive {level=1}
给出$\vdash \mathrm{id}\,[\mathrm{Bool}]\,\mathrm{true} : \mathrm{Bool}$和$\vdash \mathrm{comp} : \forall X.\forall Y.\forall Z.(Y \to Z) \to (X \to Y) \to X \to Z$的推导，其中$\mathrm{comp}$如@sec:sysf-why所示。每一步写出所用规则，并与`sysf -check`比较。
:::

::: exercise exr:sysf-typable {level=1}
对每一项，给出其类型，或说明每次尝试失败所依据的规则及原因。

1. $\Lambda X.\lambda x{:}X.\lambda f{:}X \to X.f\,(f\,x)$
2. $\lambda x{:}\forall X.X \to X.x\,x$
3. $\Lambda X.\lambda x{:}X.x\,[X]$
:::

::: exercise exr:sysf-bool-ops {level=1}
写出$\mathrm{or} : \mathrm{Bool} \to \mathrm{Bool} \to \mathrm{Bool}$只带一个实例的类型。按正常次序手算化简$\mathrm{or}\,\mathrm{false}\,\mathrm{true}$，数出$\beta$步和$\beta\forall$步，并与`sysf -norm`比较。
:::

::: exercise exr:sysf-exp {level=2}
设$\mathrm{exp}_1 = \lambda m{:}\mathrm{Nat}.\lambda n{:}\mathrm{Nat}.n\,[\mathrm{Nat}]\,(\mathrm{mul}\,m)\,\overline{1}$，$\mathrm{exp}_2 = \lambda m{:}\mathrm{Nat}.\lambda n{:}\mathrm{Nat}.\Lambda X.n\,[X \to X]\,(m\,[X])$。

1. 证明两者都有类型$\mathrm{Nat} \to \mathrm{Nat} \to \mathrm{Nat}$，且当$n \ge 1$时，两者都把$\overline{m}$、$\overline{n}$送到一个β-等于$\overline{m^n}$的项。$\mathrm{exp}_2$对$n = 0$给出什么？
2. 当$\overline{2}$是$\overline{3}$时，数出两者在`sysf -norm`下的化简步数，并解释差异。
3. 两者中哪一个能在简单类型λ演算中给出类型，其中对某个固定的$A$把$\mathrm{Nat}$换成$N_A$？
:::

::: exercise exr:sysf-sum-swap {level=2}
用@sec:sysf-encodings中的库写出闭项$\mathrm{swap} : \forall A.\forall B.A + B \to B + A$，并证明$\mathrm{swap}\,[A]\,[B]\,(\mathrm{inl}\,[A]\,[B]\,a) =_\beta \mathrm{inr}\,[B]\,[A]\,a$。当$A = \mathrm{Nat}$、$B = \mathrm{Bool}$、$a = \overline{2}$时，用`sysf -norm`检验。
:::

::: exercise exr:sysf-two-points {level=2}
设$\vdash M : \mathrm{Bool}$。用@thm:sysf-abstraction以及配对$(u, v)$和$u\,[B]\,b\,c =_\beta v$的关系$R : \mathrm{Bool} \leftrightarrow B$，证明：对任意闭类型$B$和闭项$b$、$c$，若它们的类型为$B$，则$M\,[B]\,b\,c =_\beta M\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}\,[B]\,b\,c$。不得使用规范化。
:::

::: exercise exr:sysf-exists {level=2}
设$T = \exists Y.Y \times (Y \to \mathrm{Bool})$，它表示带一个隐藏状态和一个方法的对象类型。

1. 证明$\mathrm{pack} = \Lambda X.\lambda k{:}(\forall Y.Y \times (Y \to \mathrm{Bool}) \to X).k\,[\mathrm{Bool}]\,(\mathrm{pair}\,[\mathrm{Bool}]\,[\mathrm{Bool} \to \mathrm{Bool}]\,\mathrm{true}\,\mathrm{not})$具有类型$T$，符合@prop:sysf-connectives的第4部分。
2. 写出一个把方法作用于状态的闭项$\mathrm{run} : T \to \mathrm{Bool}$，并用`sysf -norm`化简$\mathrm{run}\,\mathrm{pack}$。
3. 为何消去$\exists$不会让程序将状态从类型$T$的项中取出？
:::

::: exercise exr:sysf-lean-connectives {level=2 lean=true}
按@sec:sysf-logic的风格，在Lean中用$\vee$和$\exists$的非直谓定义来定义`ImpOr (A B : Prop) : Prop`和`ImpEx {α : Type} (P : α → Prop) : Prop`，证明`ImpOr A B ↔ A ∨ B`和`ImpEx P ↔ ∃ a, P a`，并用`#print axioms`检查证明没有用到公理。
:::

::: lean exr:sysf-lean-connectives
:::

::: exercise exr:sysf-erasure {level=3}
1. 证明 $|M[x := N]| = |M|[x := |N|]$ 和 $|M[X := B]| = |M|$。
2. 证明一个$\beta$步$M \to_\beta N$得到$|M| \to_\beta |N|$，且一个$\beta\forall$步得到$|M| = |N|$。
3. 证明：每一个仅使用$\beta\forall$步的归约都是有限的。
4. 由此推出：如果$|M|$强规范化，那么$M$也强规范化。
:::

::: exercise exr:sysf-numeral-free {level=3}
设$\vdash M : \mathrm{Nat}$，再设$h : B \to C$、$k : B \to B$、$k' : C \to C$和$b : B$为闭项，并且对类型$B$的每个闭项$u$，都有$h\,(k\,u) =_\beta k'\,(h\,u)$。证明$h\,(M\,[B]\,k\,b) =_\beta M\,[C]\,k'\,(h\,b)$。当$M = \overline{n}$时这说明什么？当$M = \Lambda X.\lambda f{:}X \to X.f$时又说明什么？
:::

::: exercise exr:sysf-identity-extension {level=3}
证明：对类型$\mathrm{Bool}$的每个闭项$b$，都有$(b, b\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}) \in [\![\mathrm{Bool}]\!]$，不用规范化。对$b$使用@thm:sysf-abstraction；对给定的$R : B \leftrightarrow C$和$(u, u'), (v, v') \in R$，使用由满足$(x, y\,[C]\,u'\,v') \in R$的对$(x, y)$构成的关系$R'' : B \leftrightarrow \mathrm{Bool}$。
:::

::: exercise exr:sysf-filter {level=3}
陈述并证明类型$\forall X.(X \to \mathrm{Bool}) \to \mathrm{List}\,X \to \mathrm{List}\,X$的自由定理，形式为@prop:sysf-map。对于这种类型的项$s$，闭合$f : B \to C$和$p : C \to \mathrm{Bool}$，以及标准列表$l$和$l'$，将$\mathrm{map}\,[B]\,[C]\,f\,(s\,[B]\,(\lambda u{:}B.p\,(f\,u))\,l)$与$s\,[C]\,p\,l'$关联起来。这说明了过滤列表的函数具有什么性质？
:::

::: exercise exr:sysf-wadler1989 {level=4 source=wadler1989b}
设$\vdash m : \forall X.\forall Y.(X \to Y) \to \mathrm{List}\,X \to \mathrm{List}\,Y$，设$f : B \to C$为闭项，且$l = [b_1, \dots, b_n]_B$。证明
$$ m\,[B]\,[C]\,f\,l\,[\mathrm{List}\,C]\,(\mathrm{cons}\,[C])\,(\mathrm{nil}\,[C]) =_\beta \mathrm{map}\,[B]\,[C]\,f\,(m\,[B]\,[B]\,(\lambda x{:}B.x)\,l). $$
所以，类型与$\mathrm{map}$相同的项，除了结果的重建之外，由它对恒等函数的作用唯一确定。对@thm:sysf-abstraction取$X$：把$B$映射到β-相等，把$Y$映射到$f$的图像。
:::

::: exercise exr:sysf-reynolds1984 {level=4 source=reynolds1984}
设$D$是至少有两个元素的集合。对集合$S$，设$F(S) = (S \to D) \to D$，其中$S \to D$是所有函数的集合。对$g \colon S \to S'$，设$F(g)(\varphi) = \lambda q.\varphi(q \circ g)$。

1. 证明$F$是从$\mathsf{Set}$到$\mathsf{Set}$的函子。
2. 一个$F$-代数是一个集合$T$，配备一个函数$\mathrm{in} \colon F(T) \to T$，若对每个代数$(S, a)$，都存在唯一一个$h \colon T \to S$使得$h \circ \mathrm{in} = a \circ F(h)$成立，则称其为初始代数。证明$\mathrm{in}$是双射。
3. 用康托尔定理证明：对任意集合$S$，都不存在从$S$到$F(S)$的单射。
4. 设模型如@thm:sysf-reynolds所示，设$D$是$\mathrm{Bool}$的集合。证明的难点在于：从类型为$\forall X.(F(X) \to X) \to X$的集合出发，构造一个初始的$F$-代数。接受这一步，完成证明。
:::
