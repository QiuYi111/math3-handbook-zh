---
title: 结构规则
---

根岑的演算有三条不涉及联结词的规则，称为*结构规则*。交换规则改变左侧公式的顺序，而LJ不需要它，因为它的左侧是多重集。另外两条是弱化和收缩：
$$ \dfrac{\Gamma \Rightarrow C}{\Gamma, A \Rightarrow C}\ \mathrm{W} \qquad\qquad \dfrac{\Gamma, A, A \Rightarrow C}{\Gamma, A \Rightarrow C}\ \mathrm{C} $$
弱化添加一个未被使用的假设，收缩则将同一个假设使用两次。本节说明，LJ 并不需要这些规则，然后引入本章其余部分将要讨论的规则——切规则。

如果一条规则的前提都可推导时其结论也可推导，就称该规则在LJ中是*可容许的*。如果进一步，高度为$h$的前提推导能给出高度至多为$h$的结论推导，就称它是*保持高度可容许的*。

## 弱化

::: lemma lem:cutel-weaken (弱化)
如果$\Gamma \Rightarrow C$有高度为$h$的推导，那么对每个公式$A$，$\Gamma, A \Rightarrow C$都有高度为$h$的推导。
:::

::: proof
在推导中每个语句的左边加上$A$。每一步仍是其规则的实例，因为LJ的每条规则都允许任意上下文。公理$\Gamma, p \Rightarrow p$变为公理$\Gamma, A, p \Rightarrow p$；在其他每条规则中，$A$进入结论和每个前提的上下文。树形不变，所以高度也不变。
:::

::: lean lem:cutel-weaken
:::

```go file=examples/F7/seq/admissible.go region=cutel-weaken
// Weaken adds a to the left side of every sequent of d: a derivation of Γ ⇒ C becomes one of Γ, a ⇒ C with the
// same height (lem:cutel-weaken).
func Weaken(d *Deriv, a *P) *Deriv {
    return down(d, func(g []*P) []*P { return with(g, a) }, func(p *Deriv) *Deriv { return Weaken(p, a) })
}
```

助手`down`以新的左端和新的前提重建推导的最后一步，且`with`向左端添加公式。

## 可逆性

如果一条规则的结论可推导时其前提也可推导，就称它是*可逆的*。LJ的大多数规则都是可逆的，这使搜索在应用它们时无需做选择。

::: proposition prop:cutel-inversion (可逆性)
设$h$是左边语句的推导高度。右边的每个语句都有高度至多为$h$的推导。

1. 由$\Gamma, A \wedge B \Rightarrow C$得到语句$\Gamma, A, B \Rightarrow C$。
2. 由$\Gamma, A \vee B \Rightarrow C$得到语句$\Gamma, A \Rightarrow C$和$\Gamma, B \Rightarrow C$。
3. 由$\Gamma, A \to B \Rightarrow C$得到语句$\Gamma, B \Rightarrow C$。
4. 由$\Gamma \Rightarrow A \to B$得到语句$\Gamma, A \Rightarrow B$。
5. 由$\Gamma \Rightarrow A \wedge B$得到语句$\Gamma \Rightarrow A$和$\Gamma \Rightarrow B$。
:::

::: proof
我们对$h$进行归纳，证明第1部分；@exr:cutel-admissible-proof要求证其余部分，证明方法类似。设$d$是$\Gamma, A \wedge B \Rightarrow C$的一个高度为$h$的推导，考察它的最后一条规则。

如果它是作用于$A \wedge B$的$\mathrm{L}{\wedge}$，其前提为$\Gamma, A, B \Rightarrow C$，推导高度为$h - 1$。如果它是$\mathrm{Ax}$，则$C$是左侧的一个原子，并且不是$A \wedge B$，所以$C$在$\Gamma$中，$\Gamma, A, B \Rightarrow C$也是公理。如果它是$\mathrm{L}{\bot}$，则$\bot$在$\Gamma$中，同样成立。其他情况下，规则作用于右侧或$\Gamma$中的一个公式，它的每个前提左侧都有$A \wedge B$。这是因为左规则只移除其主公式，而$\mathrm{L}{\to}$的左前提不移除任何公式。各前提的高度都小于$h$，因此归纳假设可把每个前提中的$A \wedge B$换成$A, B$，高度不增加；再使用同一条规则，得到高度至多为$h$的$\Gamma, A, B \Rightarrow C$。
:::

::: lean prop:cutel-inversion
:::

第2部分和第3部分的函数`InvOr`和`InvImpL`，与第1部分的`InvAnd`形式相同。这里是`InvAnd`和第4部分的函数`InvImpR`，后者必须使用弱化：

```go file=examples/F7/seq/admissible.go region=cutel-invert
// InvAnd turns a derivation of Γ, A ∧ B ⇒ C into one of Γ, A, B ⇒ C, no higher (prop:cutel-inversion).
func InvAnd(d *Deriv, ab *P) *Deriv {
    if acts(d, ab) {
        return d.Prem[0]
    }
    edit := func(g []*P) []*P { return with(without(g, ab), ab.A, ab.B) }
    return down(d, edit, func(p *Deriv) *Deriv { return InvAnd(p, ab) })
}

// InvImpR turns a derivation of Γ ⇒ A → B into one of Γ, A ⇒ B. Every premise of a left rule has A → B on the
// right, except the left premise of L→, which gets A by weakening.
func InvImpR(d *Deriv) *Deriv {
    ab := d.Seq.C
    if d.Rule == RImp {
        return d.Prem[0]
    }
    prem := make([]*Deriv, len(d.Prem))
    for i, p := range d.Prem {
        if d.Rule == LImp && i == 0 {
            prem[i] = Weaken(p, ab.A)
        } else {
            prem[i] = InvImpR(p)
        }
    }
    return mk(with(d.Seq.Gamma, ab.A), ab.B, d.Rule, d.Main, prem...)
}
```

函数`acts`判断最后一条规则是否为作用于给定公式的左规则。在公理`InvAnd`处它转到`down`，在新的左侧下把公理仍保留为公理；这就是证明的论据。

列表中缺少一些规则。规则$\mathrm{R}{\vee}_1$和$\mathrm{R}{\vee}_2$不可逆：$p \vee q \Rightarrow p \vee q$可由@lem:cutel-identity导出，但$p \vee q \Rightarrow p$和$p \vee q \Rightarrow q$都不能。规则$\mathrm{L}{\to}$的左前提也不能由结论确定：$p \to q \Rightarrow p \to q$可导出，但$p \to q \Rightarrow p$不可。对于$p \vee q \Rightarrow p$，没有公理适用，唯一的其他规则是$\mathrm{L}{\vee}$，它的前提$q \Rightarrow p$不是任何规则的结论。对于$p \to q \Rightarrow p$，唯一适用的规则是$\mathrm{L}{\to}$，它的左前提又是$p \to q \Rightarrow p$；因此，高度最小的推导中会包含同一序式的高度更小的推导，这是不可能的。搜索必须带着回溯尝试这些规则，@sec:cutel-g4ip正建立在此之上。

## 收缩

::: theorem thm:cutel-admissible (弱化与收缩是可采纳的)
弱化和收缩在LJ中是可采纳的，而且保持高度。高度为$h$的$\Gamma \Rightarrow C$的推导，可得到高度为$h$的$\Gamma, A \Rightarrow C$的推导；高度为$h$的$\Gamma, A, A \Rightarrow C$的推导，可得到高度至多为$h$的$\Gamma, A \Rightarrow C$的推导。
:::

::: proof
弱化是@lem:cutel-weaken。对收缩使用对$h$的归纳，同时涵盖所有$\Gamma$、$A$和$C$。设$d$以高度$h$导出$\Gamma, A, A \Rightarrow C$。

假设$d$的最后一条规则不作用于$A$的一个副本。那么，如同@prop:cutel-inversion的证明，公理仍是公理，只是少了一个$A$的副本；在其他每条规则中，$A$的两个副本都在每个前提的左侧。归纳假设从每个前提中去掉一个副本，用同样的规则得到$\Gamma, A \Rightarrow C$。

如果最后一条规则作用于$A$的一个副本，我们考察$A$的形式。

若$A = B \wedge D$，则前提为$\Gamma, A, B, D \Rightarrow C$，高度为$h - 1$。反演（@prop:cutel-inversion，第一部分）得到$\Gamma, B, D, B, D \Rightarrow C$，其高度至多为$h - 1$，对归纳假设应用两次得$\Gamma, B, D \Rightarrow C$，其高度至多为$h - 1$，而$\mathrm{L}{\wedge}$推出$\Gamma, A \Rightarrow C$。

若$A = B \vee D$，前提为$\Gamma, A, B \Rightarrow C$和$\Gamma, A, D \Rightarrow C$。反演（第2部分）把第一个前提变为$\Gamma, B, B \Rightarrow C$，把第二个前提变为$\Gamma, D, D \Rightarrow C$；归纳假设对它们做收缩，$\mathrm{L}{\vee}$得到$\Gamma, A \Rightarrow C$。

若$A = B \to D$，前提为$\Gamma, A, A \Rightarrow B$和$\Gamma, A, D \Rightarrow C$，因为$\mathrm{L}{\to}$的左前提保留了两个副本。归纳假设把第一个前提变为$\Gamma, A \Rightarrow B$。反演（第3部分）把第二个前提变为$\Gamma, D, D \Rightarrow C$，再用归纳假设得到$\Gamma, D \Rightarrow C$。然后$\mathrm{L}{\to}$得到$\Gamma, A \Rightarrow C$。

$A$是原子或为$\bot$的情况在这里不会出现，因为没有规则作用于原子，也没有规则作用于左侧的$\bot$。每种情况下，新推导的高度至多为$h$。
:::

::: lean thm:cutel-admissible
:::

这个证明就是一个程序。函数`Contract`按情况逐个实现它。

```go file=examples/F7/seq/admissible.go region=cutel-contract
// Contract turns a derivation of Γ, A, A ⇒ C into one of Γ, A ⇒ C, no higher (thm:cutel-admissible). If the last
// rule acts on one copy of A, the other copy is taken apart by an inversion, and the parts are contracted.
func Contract(d *Deriv, a *P) *Deriv {
    g, c := without(d.Seq.Gamma, a), d.Seq.C
    if !acts(d, a) {
        return down(d, func(h []*P) []*P { return without(h, a) }, func(p *Deriv) *Deriv { return Contract(p, a) })
    }
    switch a.Kind {
    case cuho.And:
        p := InvAnd(d.Prem[0], a) // Γ', A, B, A, B ⇒ C
        return mk(g, c, LAnd, a, Contract(Contract(p, a.A), a.B))
    case cuho.Or:
        p0 := Contract(InvOr(d.Prem[0], a, 0), a.A)
        p1 := Contract(InvOr(d.Prem[1], a, 1), a.B)
        return mk(g, c, LOr, a, p0, p1)
    }
    p0 := Contract(d.Prem[0], a)               // Γ', A → B ⇒ A
    p1 := Contract(InvImpL(d.Prem[1], a), a.B) // Γ', B ⇒ C
    return mk(g, c, LImp, a, p0, p1)
}
```

## 切割规则

::: definition def:cutel-cut (切割)
**切割规则**是这条规则
$$ \dfrac{\Gamma \Rightarrow D \qquad \Gamma, D \Rightarrow C}{\Gamma \Rightarrow C}\ \mathrm{Cut} $$
对任意多重集$\Gamma$和公式$D$与$C$。公式$D$是*切割公式*。加入切割规则的LJ称为演算LJ + Cut。
:::

::: lean def:cutel-cut
:::

切割是数学家使用引理的方式：从$\Gamma$证明$D$，再用带$\Gamma$的$D$证明$C$。对序式的读法而言，它是可靠的，也是使推导变短的规则。它也是唯一破坏子公式性质的规则。切割公式$D$不出现在结论中，所以自下而上搜索时，必须从无穷多个公式中猜出它。格岑的Hauptsatz（@sec:cutel-hauptsatz）指出，切割规则在LJ中是可采纳的。@sec:cutel-translation首先说明，自然演绎的消去规则所产生的正是切割。

::: check chk:cutel-structural
1. 用$r$对@sec:cutel-sequents中$p \wedge q \Rightarrow q \wedge p$的推导做弱化。有什么变化？
2. 求$p \to q, p \Rightarrow q$的一个推导，并按@prop:cutel-inversion的第3部分对它做反演。你得到哪个序式？
3. 为什么@thm:cutel-admissible的证明需要@prop:cutel-inversion的第3部分，而不需要适用于$\mathrm{L}{\to}$左前提的类似形式？
:::
