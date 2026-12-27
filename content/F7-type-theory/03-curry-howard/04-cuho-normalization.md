---
title: 证明的归一化
---

一个推导可以用迂回的方式证明公式：先引入一个联结词，随即又把它拆开。本节把这样的步骤称为“绕路”，并说明去掉绕路是证明项的一步归约。随后用第2章的归约定理证明：每个推导都可以化去绕路。没有绕路的推导只用到所证公式的子公式，由此得出三个事实：直觉主义逻辑是一致的；它具有析取性质；对@sec:cuho-inhabitation的搜索只需检查范式项。

## 绕路

看一个以${\to}\mathrm{E}$结尾的推导，其主要前提$A \to B$由${\to}\mathrm{I}$推出。前提$A \to B$来自从假设$A$（标签为$n$）推出$B$的推导$D$，前提$A$来自推导$E$。同一个$B$可以不用这两条规则、也不出现这一次$A \to B$而推出：在$D$中，对每个标签为$n$的叶$A$，放入一份$E$。在项上，第一个推导是$(\lambda x_n{:}A.M) N$，第二个是$M[x_n := N]$，所以这一变化是一步$\beta$归约。

其他联结词也有同类的绕路，另有两种绕路来自$\bot$和$\vee$。用项的说法，*消去*是形如$M N$、$\operatorname{fst} M$、$\operatorname{snd} M$、$\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2$、$\operatorname{abort}_A M$之一的项，$M$是它的*主部*，即规则主要前提的项。*引入*是形如$\lambda x{:}A.M$、$\langle M, N \rangle$、$\operatorname{inl}_B M$、$\operatorname{inr}_A M$之一的项。一个消去用$E[M]$表示，主部为$M$，它说明该消去对$M$做了什么：例如$E[M] = M N$或$E[M] = \operatorname{fst} M$。

::: definition def:cuho-detour (绕路)
一个证明项中的**绕路**是以下三种类型之一的子项，每种类型都有一个归约。

1. 主要部分是同一联结词引入的消去。其归约是
$$ (\lambda x{:}A.M) N \to M[x := N], \qquad \operatorname{fst} \langle M, N \rangle \to M, \qquad \operatorname{snd} \langle M, N \rangle \to N, $$
$$ \operatorname{case} (\operatorname{inl}_B M) \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 \to N_1[x := M], $$
同样的情形也适用于$\operatorname{inr}_A M$与$N_2[y := M]$。我们称它们为种类$\to$、$\wedge$和$\vee$的绕路。
2. 主部为abort的消去$E[\operatorname{abort}_B M]$，属于$\bot$类。如果$E[\operatorname{abort}_B M]$的类型是$C$，它的归约是$\operatorname{abort}_C M$。
3. 主部为case的消去$E[\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2]$，属于$\vee\mathrm{c}$类。它的归约是$\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow E[N_1] \mid \operatorname{inr} y \Rightarrow E[N_2]$；如果$E$中自由出现$x$和$y$，则先对它们改名。

一步$M \to M'$把$M$中的一个绕路换成它的归约。没有绕路的证明项称为*范式*。一个推导有绕路或是范式的，当且仅当它的证明项有绕路或是范式的。
:::

::: lean def:cuho-detour
:::

第三类步骤称为*交换转换*。含${\vee}\mathrm{E}$的推导在两个分支中分别推出$C$，然后在规则下方消去$C$。交换转换把消去上移到两个分支中，在那里它可能与$C$的引入相遇，形成第一类绕路。没有这些步骤，范式项仍可能在一个case分支中引入联结词，又在case下方消去它，下面所说的子公式性质就会失效。

每一步都保持类型。第一类由@thm:stlc-subject-reduction结合替换引理（@prop:stlc-substitution）证明。另外两类中，归约项的类型按与原项相同的规则、以相反的顺序确定。因此由@thm:cuho-curry-howard，一步把一个$A$的推导变成同一开放假设集（或更少）下$A$的另一个推导。

@fig:cuho-detour展示了一个$\wedge$类绕路。该推导构造$q \wedge p$的对$\langle \operatorname{snd} x_1, \operatorname{fst} x_1 \rangle$，并取其前半部分，即$\operatorname{snd} x_1$。范式推导直接取$x_1$的后半部分。

::: figure fig:cuho-detour {fig=f7-cuho-detour width=1.0}
一个绕路及其消去。左边是$p \wedge q \to q$的推导，证明项为$\lambda x_1{:}p \wedge q.\operatorname{fst} \langle \operatorname{snd} x_1, \operatorname{fst} x_1 \rangle$：规则${\wedge}\mathrm{I}$构造$q \wedge p$，其下的规则${\wedge}\mathrm{E}$又把$q$取出。绕路的两条规则已标出。右边是一步之后的范式推导，证明项为$\lambda x_1{:}p \wedge q.\operatorname{snd} x_1$；推出$p$的分支已消失。
:::

## 归一化器

归一化器不断缩并最左最外层的绕路，直到不再有绕路为止，就像第1章的归约器对$\beta$-可归约式所做的那样，并打印每个绕路的种类。

::: algorithm alg:cuho-normalize (规范化一个证明项)
输入：一个证明项$M$，满足$\Gamma \vdash M : A$，以及步数上限。输出：从$M$开始的归约序列中的各个项，以及每一步的种类。

1. 如果$M$是绕路，就按@def:cuho-detour把它换成其归约；$\bot$类的归约要用到$M$的类型，该类型由上下文$\Gamma$给出。
2. 否则，在$M$的各个部分中寻找最左最外层的绕路，在下到$\lambda$之下或进入case分支时用绑定变量扩展$\Gamma$，然后替换它。
3. 重复，直到没有绕路或达到上限。
:::

::: lean alg:cuho-normalize
:::

```go file=examples/F7/cuho/normalize.go region=cuho-detour
// contract gives the reduct of m if m is a detour, with the kind of the detour: an introduction followed by the
// elimination of the same connective (→, ∧, ∨), an elimination of the conclusion of ⊥E (⊥), or an elimination of
// the conclusion of ∨E (∨c, a commuting conversion). The context g gives the types of the free variables.
func contract(g Context, m *Term) (*Term, string) {
    if !elim(m) {
        return nil, ""
    }
    p := m.M
    switch {
    case m.Kind == App && p.Kind == Lam:
        return Subst(p.M, p.X, m.N), "→"
    case m.Kind == Fst && p.Kind == Pair:
        return p.M, "∧"
    case m.Kind == Snd && p.Kind == Pair:
        return p.N, "∧"
    case m.Kind == Case && p.Kind == Inl:
        return Subst(m.N, m.X, p.M), "∨"
    case m.Kind == Case && p.Kind == Inr:
        return Subst(m.P, m.Y, p.M), "∨"
    case p.Kind == Abort:
        a, err := TypeOf(g, m)
        if err != nil {
            panic(err)
        }
        return &Term{Kind: Abort, T: a, M: p.M}, "⊥"
    case p.Kind == Case:
        // E[case M of inl x ⇒ N | inr y ⇒ P] becomes case M of inl x ⇒ E[N] | inr y ⇒ E[P]; x and y are renamed
        // first if E has them free.
        avoid := FreeVars(m)
        c := *p
        if avoid[c.X] {
            z := fresh(c.X, avoid)
            c.N, c.X = Subst(c.N, c.X, Va(z)), z
        }
        if avoid[c.Y] {
            z := fresh(c.Y, avoid)
            c.P, c.Y = Subst(c.P, c.Y, Va(z)), z
        }
        e1, e2 := *m, *m
        e1.M, e2.M = c.N, c.P
        c.N, c.P = &e1, &e2
        return &c, "∨c"
    }
    return nil, ""
}

// Step contracts the leftmost outermost detour of m. It gives the reduct, the kind of the detour and its path, a
// string of 1, 2 and 3 for the parts M, N and P; ok is false if m is normal.
func Step(g Context, m *Term) (r *Term, kind, path string, ok bool) {
    if r, kind := contract(g, m); r != nil {
        return r, kind, "", true
    }
    parts := []**Term{&m.M, &m.N, &m.P}
    for i, q := range parts {
        if *q == nil {
            continue
        }
        h := g
        switch {
        case m.Kind == Lam && i == 0:
            h = g.extend(m.X, m.T)
        case m.Kind == Case && i > 0:
            s, err := TypeOf(g, m.M)
            if err != nil {
                panic(err)
            }
            if i == 1 {
                h = g.extend(m.X, s.A)
            } else {
                h = g.extend(m.Y, s.B)
            }
        }
        if s, kind, path, ok := Step(h, *q); ok {
            c := *m
            *([]**Term{&c.M, &c.N, &c.P}[i]) = s
            return &c, kind, fmt.Sprint(i+1) + path, true
        }
    }
    return m, "", "", false
}

// Normalize contracts detours, leftmost outermost first, until none is left or limit steps are done. It gives the
// terms of the reduction and the kinds of the steps.
func Normalize(g Context, m *Term, limit int) ([]*Term, []string, bool) {
    terms, kinds := []*Term{m}, []string{}
    for len(kinds) < limit {
        r, kind, _, ok := Step(g, m)
        if !ok {
            return terms, kinds, true
        }
        m = r
        terms, kinds = append(terms, m), append(kinds, kind)
    }
    return terms, kinds, false
}
```

`ExampleTrace`打印两个归约过程。第一个有一个$\to$类绕路和一个$\wedge$类绕路。第二个从一次交换转换开始，它把case的一次应用变成两个$\to$类绕路：

```text
0  → detour   λz:p ∧ (p → q).(λx:p.snd z x) (fst ⟨fst z, snd z⟩)
1  ∧ detour   λz:p ∧ (p → q).snd z (fst ⟨fst z, snd z⟩)
2  normal     λz:p ∧ (p → q).snd z (fst z)
0  ∨c detour  λz:p ∨ p.λw:q.(case z of inl x ⇒ λv:q.⟨x, v⟩ | inr y ⇒ λv:q.⟨y, w⟩) w
1  → detour   λz:p ∨ p.λw:q.case z of inl x ⇒ (λv:q.⟨x, v⟩) w | inr y ⇒ (λv:q.⟨y, w⟩) w
2  → detour   λz:p ∨ p.λw:q.case z of inl x ⇒ ⟨x, w⟩ | inr y ⇒ (λv:q.⟨y, w⟩) w
3  normal     λz:p ∨ p.λw:q.case z of inl x ⇒ ⟨x, w⟩ | inr y ⇒ ⟨y, w⟩
```

## 归一化

::: theorem thm:cuho-normalization (证明的归一化) {lean="none: this library has only part 1 on strong normalization without the disjunction, not a normal form for every proof term"}
1. 在不含$\vee$的片段中，每个证明项都是强归一化的：从它出发不存在无限步序列。
2. 每个证明项都有范式：从它出发的某个步骤序列以范式项结束 [@prawitz1965]。
:::

我们证明第1部分，第2部分取自Prawitz。

::: proof
第一部分是泰特对@thm:stlc-strong-normalization的证明，其中用了@exr:stlc-products的乘积，并对$\bot$作了两处改动。设$\mathrm{Red}_\bot = \mathrm{SN}$，像原子一样；如果一个项既不是抽象，也不是对偶（pair），也不是中止，就称它为“中性”的。于是，CR1到CR3关于$A \to B$和$A \wedge B$的证明仍照原来的方式成立。在CR3的情形中，对中性项$M$的应用$M N$或投影$\operatorname{fst} M$在根部没有一步约简。这是因为只有在根部（位于头部）是引入或中止时，根部才会产生绕路。变量是中性的，因而仍是可约化的，和以前一样。剩下要把情形${\bot}\mathrm{E}$补到@thm:stlc-tait中：若$M = \operatorname{abort}_A P$且$\Gamma \vdash P : \bot$，则由归纳假设得$P[\vec{x} := \vec{N}] \in \mathrm{Red}_\bot = \mathrm{SN}$，而@lem:cuho-abort给出$M[\vec{x} := \vec{N}] \in \mathrm{Red}_A$。于是每个项都是可约化的，因此由CR1属于SN。

第二部分是帕尔维茨关于直觉主义自然演绎的规范化定理，其中包含交换转换。帕尔维茨在每一步都消去次数最大的绕路，和图灵对@thm:stlc-weak-normalization的证明一样。为了计算交换转换的次数，他不是量取单个公式[@prawitz1965]，而是量取由${\vee}\mathrm{E}$构成的结论链，称为段。
:::

::: lemma lem:cuho-abort (正规化项的中止是可约化的)
在去掉$\vee$的片段中，若$P \in \mathrm{SN}$具有类型$\bot$，则对每个公式$A$都有$\operatorname{abort}_A P \in \mathrm{Red}_A$。
:::

::: proof
对$A$作归纳。$\operatorname{abort}_A P$的一步约简是$\operatorname{abort}_A P'$且$P \to P'$，或者若$P = \operatorname{abort}_\bot Q$则是$\operatorname{abort}_A Q$，即在根部产生一种$\bot$类绕路。在两种情形下，新项$P'$或$Q$都有一个更小的对$(\nu, |\cdot|)$，按先$\nu$、后大小的顺序，因为$\nu(Q) \le \nu(P)$和$Q$小于$P$。

若$A$是原子或$\bot$，我们必须证明$\operatorname{abort}_A P \in \mathrm{SN}$。按$P$的二元组作归纳，每一步约简后的项都属于SN，所以$\operatorname{abort}_A P$属于SN。

若$A = B \to C$，设$N \in \mathrm{Red}_B$；因为该应用是中性的，由关于$C$的CR3即得$(\operatorname{abort}_A P) N \in \mathrm{Red}_C$。这里$N \in \mathrm{SN}$由CR1得，并且我们按$\nu(N)$和$P$的二元组作归纳。它的一步约简结果有两种。根部绕路的约简结果$\operatorname{abort}_C P$由对类型的归纳假设属于$\mathrm{Red}_C$。项$(\operatorname{abort}_A P') N$、$(\operatorname{abort}_A Q) N$和$(\operatorname{abort}_A P) N'$由关于$\nu(N)$的归纳以及$P$的二元组，并借助关于$N'$的CR2，属于$\mathrm{Red}_C$。若$A = B \wedge C$，同样的论证适用于$\operatorname{fst} (\operatorname{abort}_A P)$和$\operatorname{snd} (\operatorname{abort}_A P)$。
:::

::: lean lem:cuho-abort
:::

交换转换正是定理中分拆的原因。加入它们后强正规化仍成立，但其证明需要比第2章所给的塔特方法更多的东西。$A \vee B$的可约项必须借助将其拆开的case项来定义，吉拉德正是以这种形式给出了证明[@girard1989]。

## 正规项的形状

把$S$称为一条*脊*，即一个变量后跟一串既不是case也不是中止的消去：
$$ S ::= x \mid S N \mid \operatorname{fst} S \mid \operatorname{snd} S. $$
在$S = x\,E_1 \cdots E_k$中，变量$x$称为脊的*头部*。

::: lemma lem:cuho-normal-shape (正规项的形状)
每个正规证明项具有以下形式之一
$$ N ::= \lambda x{:}A.N \mid \langle N, N \rangle \mid \operatorname{inl}_B N \mid \operatorname{inr}_A N \mid S \mid \operatorname{abort}_A S \mid \operatorname{case} S \operatorname{of} \operatorname{inl} x \Rightarrow N \mid \operatorname{inr} y \Rightarrow N, $$
其中脊中的参数$N$也是正规的。
:::

::: proof
对正规项$M$作归纳。若$M$是变量或引入，则它具有以下形式之一，且其各部分都是正规的。若$M$是消去，则其主要部分$P$是正规的。它不是引入，否则$M$会构成第一类绕路（带类型的项不能消去另一联结词的引入）。它也不是中止或case，否则$M$会构成第二类或第三类绕路。所以由归纳假设，$P$是一条脊，而$M$是更长的脊，或者$\operatorname{abort}_A P$，或者是对$P$的case。
:::

::: lean lem:cuho-normal-shape
:::

## 子公式性质

::: theorem thm:cuho-subformula (子公式性质)
设$\Gamma \vdash N : A$且$N$是正规的。那么$N$中每个子项在其所出现的语境中的类型，都是$A$或$\Gamma$中某个公式的子公式。特别地，$A$的正规推导中的每个公式都是$A$的子公式或某个开假设的子公式。
:::

::: lean thm:cuho-subformula
:::

所以正规项具有**子公式性质**：正规推导里出现的公式，都是其结论或某个开假设的子公式。这里子公式取F2中的定义：集合$\operatorname{Sub}(A)$包含$A$；若$A$是$B \wedge C$、$B \vee C$或$B \to C$，则它还包含集合$\operatorname{Sub}(B)$和$\operatorname{Sub}(C)$。

::: proof
我们首先证明：对脊$S$且$\Gamma \vdash S : B$，$B$是$S$的头部类型的子公式。这通过关于$S$的归纳来证明：$S N$的类型是$S$的类型的右边部分，而$\operatorname{fst} S$或$\operatorname{snd} S$的类型是$S$的类型的一半。

现在我们通过关于 $N$ 的归纳法来证明该定理，使用 @lem:cuho-normal-shape 的形式。如果 $N = \lambda x{:}B.N_1$ 与 $A = B \to C$，那么 $N_1$ 中的类型根据归纳假设是 $C$、$B$ 或 $\Gamma$ 的子公式，且 $B$ 和 $C$ 是 $A$ 的子公式。对偶和注入是相同的。如果 $N$ 是一个脊 $x\,E_1 \cdots E_k$，那么头部具有类型 $\Gamma(x)$，且每个前缀 $x\,E_1 \cdots E_i$ 的类型都是 $\Gamma(x)$ 的子公式。在 $E_i$ 中的论证 $N_i$ 其类型是其前面前缀的类型 $D \to D'$ 的左侧部分 $D$。根据归纳假设，$N_i$ 中的类型是 $D$ 或 $\Gamma$ 的子公式，且 $D$ 是 $\Gamma(x)$ 的子公式。如果 $N = \operatorname{abort}_A S$，则根据脊的情况，$S$ 中的类型是 $\Gamma$ 的子公式，且 $N$ 的类型就是 $A$ 本身。如果 $N = \operatorname{case} S \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2$，则 $S$ 在 $\operatorname{Sub}$ 中有一个属于 $\Gamma$ 公式的类型 $B \vee C$。根据归纳假设，$N_1$ 中的类型是 $A$、$B$ 或 $\Gamma$ 的子公式，且 $B$ 是 $B \vee C$ 的子公式。对于 $N_2$ 也成立。
:::

证明只有一处用到正规项的形状：对于脊，类型来自头部而不是来自结论。@fig:cuho-detour的推导表明，带有第一类绕路的推导不满足该性质：$q \wedge p$不是$p \wedge q \to q$的子公式，尽管$p$和$q$是。

## 一致性与析取性质

::: proposition prop:cuho-consistency (一致性)
不存在$\bot$的闭合证明项。所以$\nvdash_{\mathrm{i}} \bot$：直觉主义逻辑是一致的。
:::

::: proof
设$\vdash M : \bot$。由@thm:cuho-normalization，$M$有正规形式$N$，且$\vdash N : \bot$。由@lem:cuho-normal-shape，$N$是引入、脊、脊的中止，或对脊的case。它不是引入，因为没有引入具有类型$\bot$。在另外三种形式中，$N$是$S$、$\operatorname{abort}_\bot S$或对$S$的case，其中脊$S$不位于$\lambda$之内，也不位于$N$的某个分支之内。$S$的头部是变量，且由于$S$不在$N$的任何约束之下，该头部在$N$中是自由的。所以$N$不是闭合的，矛盾。
:::

::: lean prop:cuho-consistency
:::

::: proposition prop:cuho-disjunction (析取性质)
若$\vdash_{\mathrm{i}} A \vee B$，则$\vdash_{\mathrm{i}} A$或$\vdash_{\mathrm{i}} B$。
:::

::: proof
取$A \vee B$的一个闭合项及其正规形式$N$。和上一个证明一样，$N$不是脊、中止或case，因为这些都含自由变量。所以$N$是类型$A \vee B$的引入，即$\operatorname{inl}_B N_1$且$\vdash N_1 : A$，或$\operatorname{inr}_A N_2$且$\vdash N_2 : B$。由@thm:cuho-curry-howard，第一种情形得$\vdash_{\mathrm{i}} A$，第二种情形得$\vdash_{\mathrm{i}} B$。
:::

::: lean prop:cuho-disjunction
:::

**析取性质**是$\vee$的BHK解读的体现：一个$A \vee B$的证明会指出哪一边成立，而该证明的正规则形式显示出是哪一边。经典逻辑没有这一性质：$\vdash p \vee \neg p$在经典逻辑下可证，但$p$和$\neg p$都不可证，因为每一个都在某个赋值下为假。

这个证明也给出了一种方法：要判断一个闭合的$A \vee B$证明中哪一边成立，把它正规化，再看最外层的构造子。

::: check chk:cuho-normalization
1. $\operatorname{snd} (\operatorname{abort}_{p \wedge q} f)$属于哪一类绕路，它的约简结果是什么？
2. 将$\lambda a{:}p.\lambda b{:}q.(\lambda x{:}p \wedge q.\langle \operatorname{snd} x, \operatorname{fst} x \rangle) \langle a, b \rangle$正规化，并指出每一步的类型。
3. 项$\lambda x{:}p \vee q.\operatorname{case} x \operatorname{of} \operatorname{inl} y \Rightarrow \operatorname{inr}_q y \mid \operatorname{inr} z \Rightarrow \operatorname{inl}_p z$是正规的吗？$\operatorname{case} x \operatorname{of} \operatorname{inl} y \Rightarrow y \mid \operatorname{inr} z \Rightarrow z$在上下文$x : p \vee p$中是正规的吗？
:::
