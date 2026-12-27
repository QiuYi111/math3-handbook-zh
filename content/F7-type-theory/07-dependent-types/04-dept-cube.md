---
title: λ 立方体
---

在$\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$中，类型依赖于一个项。在$\forall X.X \to X$中，项以类型为参数。而在$\lambda X.X \to X$中，类型运算符是从类型到类型的函数。这三种依赖方向是形成 Π 型的三种方式。为了用一套规则表述它们，类型和项共用一种语法，并用排序对类型分类：$*$是类型的排序，$\square$是$*$的排序。

::: definition def:dept-pts (纯类型系统)
**纯类型系统**由以下四部分组成：排序的集合$\mathcal{S}$；公理的集合$\mathcal{A}$，其中$s_1 : s_2$，且$s_1, s_2 \in \mathcal{S}$；规则的集合$\mathcal{R}$，其中$(s_1, s_2, s_3)$，且$s_1, s_2, s_3 \in \mathcal{S}$。它的项为
$$ t ::= x \mid s \mid \Pi x{:}t.t \mid \lambda x{:}t.t \mid t\,t $$
其中 β 规则为$(\lambda x{:}A.b)\,a \to_\beta b[x := a]$，@def:ulc-beta-eta中的 β 相等关系为$=_\beta$。它的类型规则为
$$ \dfrac{}{\vdash s_1 : s_2}\ \mathrm{axiom}\ (s_1 : s_2 \in \mathcal{A}) \qquad \dfrac{\Gamma \vdash A : s}{\Gamma, x : A \vdash x : A}\ \mathrm{start} \qquad \dfrac{\Gamma \vdash t : C \quad \Gamma \vdash A : s}{\Gamma, x : A \vdash t : C}\ \mathrm{weakening} $$
$$ \begin{gathered} \dfrac{\Gamma \vdash A : s_1 \quad \Gamma, x : A \vdash B : s_2}{\Gamma \vdash \Pi x{:}A.B : s_3}\ \mathrm{product}\ ((s_1, s_2, s_3) \in \mathcal{R}) \\[8pt] \dfrac{\Gamma, x : A \vdash b : B \quad \Gamma \vdash \Pi x{:}A.B : s}{\Gamma \vdash \lambda x{:}A.b : \Pi x{:}A.B}\ \mathrm{abstraction} \end{gathered} $$
$$ \dfrac{\Gamma \vdash f : \Pi x{:}A.B \quad \Gamma \vdash a : A}{\Gamma \vdash f\,a : B[x := a]}\ \mathrm{application} \qquad \dfrac{\Gamma \vdash t : A \quad \Gamma \vdash B : s \quad A =_\beta B}{\Gamma \vdash t : B}\ \mathrm{conversion} $$
其中$s, s_1, s_2, s_3 \in \mathcal{S}$。在起始规则和弱化规则中，变量$x$未在$\Gamma$中声明。规则$(s_1, s_2)$表示$(s_1, s_2, s_2)$。
:::

::: lean def:dept-pts
:::

转换规则是@sec:dept-pi默认采用的规则。**λ 立方体**是由八个纯类型系统构成的族：它们都有$\mathcal{S} = \{*, \square\}$、公理$* : \square$和规则$(*, *)$，并且各自含有$(\square, *)$、$(*, \square)$、$(\square, \square)$中的任意一个子集。规则$(*, *)$形成简单类型演算的类型$A \to B$，规则$(\square, *)$形成系统 F 的类型$\Pi X{:}*.A$。规则$(*, \square)$形成$\mathrm{Vec}$这类族的种类$\mathrm{Nat} \to *$，规则$(\square, \square)$形成类型运算符的种类$* \to *$。@fig:dept-cube画出了这八个顶点。

::: figure fig:dept-cube {fig=f7-dept-cube width=1.0}
λ 立方体，$\lambda{\to}$位于左前下方。每一条箭头增加一条规则：向上是$(\square, *)$，向右是$(*, \square)$，向后是$(\square, \square)$。系统 F 是$\lambda 2$；系统 F$\omega$（带类型运算符的系统 F）是$\lambda\omega$；@sec:dept-pi中的 Π 型对应$\lambda P$；$\lambda C$则含有全部四条规则。
:::

@fig:dept-pts以数据形式给出了三个系统。Lean 不是纯类型系统，但它的排序和 Π 型遵循这一模式。

::: figure fig:dept-pts {fig=f7-dept-pts width=1.0}
三种纯类型系统，以排序$\mathcal{S}$、公理$\mathcal{A}$和规则$\mathcal{R}$的表格呈现。简单类型演算与$\lambda C$只在规则上不同。在 Lean 中，排序在$\mathrm{Prop}$之上构成一座塔，规则$(s, \mathrm{Prop}, \mathrm{Prop})$使每个 Π 型都仍是$\mathrm{Prop}$中的命题。
:::

::: lemma lem:dept-pts-basic (每个纯类型系统的性质) {lean="none: this library has only generation for a Π-type, not for the other forms of a term, and not Π-injectivity"}
在每一个纯类型系统中，以下结论成立。

1. 代入：如果$\Gamma, x : A, \Delta \vdash t : C$和$\Gamma \vdash a : A$，那么$\Gamma, \Delta[x := a] \vdash t[x := a] : C[x := a]$。
2. 生成：如果$\Gamma \vdash t : C$，则对某些排序和类型，$t$的外层形式所对应规则（公理、起始、乘积、抽象或应用）的前提成立，并且类型$C$与该规则结论中的类型 β 相等。
3. 类型有类型：如果$\Gamma \vdash t : C$，则$C$是某个排序，或对某个排序$s$有$\Gamma \vdash C : s$。
4. π-单射性：如果 $\Pi x{:}A.B =_\beta \Pi x{:}A'.B'$，则 $A =_\beta A'$ 和 $B =_\beta B'$。
:::

::: proof
对第 1 部分，对推导作归纳。代入后每条规则仍对应同一条规则，只是变量$x$的起始规则被$\Gamma \vdash a : A$的推导替代，并对$\Delta[x := a]$弱化。

对第 2 部分，$\Gamma \vdash t : C$的推导以$t$外层形式对应的规则结尾，其后是若干弱化和转换步骤。弱化作用到前提上，转换则保持$C$β 相等。

对第 3 部分，对推导作归纳。应用情形中，由$C = B[x := a]$，归纳假设给出$\Gamma \vdash \Pi x{:}A.B : s$，生成给出$\Gamma, x : A \vdash B : s_2$，代入给出$\Gamma \vdash B[x := a] : s_2$。

对第 4 部分，Church-Rosser 定理（@thm:ulc-church-rosser）可用同样的证明，因为$\Pi$只是多了一个绑定器。$\Pi x{:}A.B$的归约始终在$A$和$B$之内，因此公共归约项为$\Pi x{:}A_2.B_2$，其中$A \twoheadrightarrow_\beta A_2$、$A' \twoheadrightarrow_\beta A_2$、$B \twoheadrightarrow_\beta B_2$、$B' \twoheadrightarrow_\beta B_2$。
:::

::: theorem thm:dept-subject-reduction (主体归约) {lean="none: the proof needs the injectivity of Pi types, which needs the confluence of beta reduction, and the proof is long"}
在每一个纯类型系统中，如果$\Gamma \vdash t : C$和$t \to_\beta t'$，则$\Gamma \vdash t' : C$。
:::

::: proof
我们对推导作归纳，同时证明：上下文中一步$\Gamma \to_\beta \Gamma'$可给出$\Gamma' \vdash t : C$。当归约项是前提或$\Gamma$的一部分时，用归纳假设和同一条规则即可；若结论的类型发生变化，再用一步转换恢复。

剩下的情形是应用规则，其中$t = (\lambda x{:}A.b)\,a$是归约项，且$t' = b[x := a]$。前提是$\lambda x{:}A.b : \Pi x{:}A'.B'$和$a : A'$，且$C = B'[x := a]$。生成给出$\Gamma, x : A \vdash b : B$和$\Gamma \vdash \Pi x{:}A.B : s$，且$\Pi x{:}A.B =_\beta \Pi x{:}A'.B'$。由 Π 的单射性得$A =_\beta A'$和$B =_\beta B'$。生成给出$\Gamma \vdash A : s_1$，所以转换给出$\Gamma \vdash a : A$，代入给出$\Gamma \vdash b[x := a] : B[x := a]$。对$\Pi x{:}A'.B'$用第 3、2、1 部分，得到$\Gamma \vdash C : s_2$和$B[x := a] =_\beta C$，所以转换给出$\Gamma \vdash b[x := a] : C$。
:::

::: theorem thm:dept-cube (λ-立方体) {lean="none: this library has only the types of the three terms in the systems with the rule, not the claim that the eight systems differ"}
1. 若立方体中的两个系统，其规则集满足$\mathcal{R} \subseteq \mathcal{R}'$，则凡能用$\mathcal{R}$导出的判断都能用$\mathcal{R}'$导出。因此@fig:dept-cube中的每条箭头都表示包含关系。
2. 在上下文$A : *$中，项$\lambda B{:}*.\,\lambda x{:}B.x$恰好只在含有$(\square, *)$的系统中具有类型，项$\lambda x{:}A.A$恰好只在含有$(*, \square)$的系统中具有类型，项$\lambda B{:}*.\,B \to B$恰好只在含有$(\square, \square)$的系统中具有类型。因此，这八个系统能为八组不同的项确定类型。
:::

::: proof
第 1 部分成立，因为只用$\mathcal{R}$的推导只用到$\mathcal{R}'$中的规则。第 2 部分我们只处理第一个项，另外两项类似。在$(\square, *)$下，该类型为$\Pi B{:}*.\,B \to B$，因为$(*, *)$在上下文$A : *, B : *$中给出$B \to B : *$。

反过来，设$A : * \vdash \lambda B{:}*.\,\lambda x{:}B.x : C$。生成给出$\lambda x{:}B.x$在$\Gamma = A : *, B : *$中的类型$D$，且$A : * \vdash \Pi B{:}*.D : s$，接着得到$A : * \vdash * : s_1$、$\Gamma \vdash D : s_2$和一条规则$(s_1, s_2, s_3)$。对$*$生成得到$s_1 =_\beta \square$，所以$s_1 = \square$，因为不同的正规项不 β 相等。对内部的 λ 生成得到$D =_\beta B \to B$，再由 Church-Rosser 定理和主体归约得$\Gamma \vdash B \to B : s_2$。$B \to B$的两部分都具有排序$*$，而立方体中唯一从$(*, *)$开始的规则是$(*, *, *)$，所以$s_2 = *$。因此规则$(\square, *)$属于该系统。
:::

::: algorithm alg:dept-pts (纯类型系统的类型推断)
输入：系统的排序、公理和规则，一个上下文，以及一个项$t$。输出：$t$的一个类型，或第一条未满足的规则。

1. 如果$t$是某种$s$，则返回$s'$并附带$s : s' \in \mathcal{A}$，否则报错“无公理”。
2. 如果$t$是变量，返回它在上下文中的类型。
3. 如果$t = \Pi x{:}A.B$，则推导出$A$的排序$s_1$；再加入$x : A$，推导出$B$的排序$s_2$，两者都计算到正规形式。如果$(s_1, s_2, s_3) \in \mathcal{R}$，返回$s_3$，否则以“无规则”失败。
4. 如果$t = \lambda x{:}A.b$，加入$x : A$，推出$b$的类型$B$，用第 3 步检查$\Pi x{:}A.B$具有某个排序，然后返回$\Pi x{:}A.B$。
5. 如果$t = f\,a$，把$f$的类型归一化为$\Pi x{:}A.B$，推出$a$的类型$A'$，比较$A$和$A'$的正规形式，然后返回$B[x := a]$。
:::

::: lean alg:dept-pts
:::

这些步骤遵循生成，归一化采用@sec:dept-checking中的方法。`pts.go`中的第 3 步如下：

```go file=examples/F7/dept/pts.go region=dept-pts
case *Pi:
    s1, err := r.sortOf(env, t.A)
    if err != nil {
        return nil, err
    }
    env2, done := r.bind(env, t.X, Eval(env, t.A))
    defer done()
    s2, err := r.sortOf(env2, t.B)
    if err != nil {
        return nil, err
    }
    if s3, ok := r.spec.Rules[[2]string{s1, s2}]; ok {
        return &VSort{s3}, nil
    }
    return nil, fmt.Errorf("no rule (%s, %s)", s1, s2)
```

命令`dept -cube`在八个角上运行@thm:dept-cube的三个测试项以及$(*, *)$的普通恒等式$\lambda x{:}A.x$。这里`λω_`代表$\lambda\underline{\omega}$：

```text
rule  (*,*) (□,*) (*,□) (□,□)
λ→    yes   no    no    no
λ2    yes   yes   no    no
λω_   yes   no    no    yes
λω    yes   yes   no    yes
λP    yes   no    yes   no
λP2   yes   yes   yes   no
λPω_  yes   no    yes   yes
λC    yes   yes   yes   yes
```

在$\lambda{\to}$中，多态恒等项在第 3 步以`no rule (□, *)`失败。

::: proposition prop:dept-system-f (系统F是λ2) {lean="none: the translation needs one sequence of indices for the type variables and the term variables of System F, and the proof is long"}
翻译 System F（@def:sysf-typing）的类型和项：将$\forall X.A \mapsto \Pi X{:}*.A$翻译为$A \to B \mapsto \Pi y{:}A.B$，其中$y$是新变量；将$\Lambda X.M \mapsto \lambda X{:}*.M$翻译为$M\,[A] \mapsto M\,A$；并记$M'$为$M$的翻译。如果在 System F 中$\Gamma \vdash M : A$，那么在$\lambda 2$中$\Theta \vdash M' : A'$，对所有上下文$\Theta$都成立：该上下文列出$\Gamma'$，并对$\Gamma$、$M$或$A$中的每个自由类型变量，在其首次使用之前都给出声明$X : *$。
:::

::: proof
首先，若$A$的自由类型变量都在$\Theta$中声明，则$\Theta \vdash A' : *$；对$A$归纳：变量情形用起始和弱化规则，箭头情形用$(*, *)$，$\forall X.A$的情形用$(\square, *)$。

现在对推导进行归纳，证明它对所有这样的 $\Theta$ 都成立。规则 var、${\to}\mathrm{I}$ 和 ${\to}\mathrm{E}$ 分别对应以弱化、抽象和应用开头的步骤。对于 ${\forall}\mathrm{I}$，设 $\Gamma \vdash M : A$ 且 $X \notin \operatorname{FTV}(\Gamma)$。则 $\Theta, X : *$ 是所需形式的语境，因为 $\Gamma'$ 的任何类型都不使用 $X$。归纳假设给出 $\Theta, X : * \vdash M' : A'$，抽象得到 $\Theta \vdash \lambda X{:}*.M' : \Pi X{:}*.A'$。对于 ${\forall}\mathrm{E}$，第一个命题给出 $\Theta \vdash B' : *$，应用规则给出 $\Theta \vdash M'\,B' : A'[X := B']$，且 $A'[X := B']$ 是 $A[X := B]$ 的翻译。
:::

逆命题也成立 [@barendregt1992]。

::: check chk:dept-cube
1. 类型$\mathrm{Nat} \to *$需要哪条规则，哪些角有这条规则？
2. 在情境$A : *$中，$\lambda F{:}* \to *.\,F\,A$在哪些角落有类型？
3. 为什么公理$* : \square$不能给$\square$赋予类型？
:::
