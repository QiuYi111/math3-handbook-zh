---
title: 可约性候选集
---

候选集是满足泰特证明所用三个性质的一个项集。本节给出候选集的定义，证明它们在一类型所需的两种构造下封闭，并找出其中最小的一个。

## 中性项与候选集

::: definition def:girsn-neutral (中性项)
**中性项**是不是抽象的项：一个变量或一个应用，如@def:stlc-reducible。
:::

::: lean def:girsn-neutral
:::

中性项$M$放在一个论元前面时，不会产生新的可约式：$M N$的可约式就是$M$和$N$的可约式。这就是下面条件CR3的由来，与@prop:stlc-reducible-sn的证明中相同。

::: definition def:girsn-candidate (可约性候选集)
**可约性候选集**是具有三个性质的项集$R$。

1. (CR1) $R \subseteq \mathrm{SN}$。
2. （CR2）如果$M \in R$和$M \to_\beta M'$，那么$M' \in R$。
3. （CR3）如果$M$是中性且每一个$M'$带有$M \to_\beta M'$都属于$R$，那么$M \in R$。

我们用$\mathcal{C}$表示所有候选集的集合。
:::

::: lean def:girsn-candidate
:::

处于正规形式的中性项没有归约项，所以CR3把它放入每个候选集。特别地，每个候选集都包含每个变量，因此不是空集。

CR3也从下往上填充一个候选集。设一个中性项属于SN，且它所能到达的每一项也都是中性的。那么CR3先放入正规形式的项，再按$\nu$的顺序（@fig:girsn-conditions）逐个放入归约项已经都在集合中的项。抽象会打断这个过程，因为CR3没有对抽象作任何规定。

::: figure fig:girsn-conditions {fig=f7-girsn-conditions width=1.0}
CR3在两个归约图上的作用。左图，$(\lambda x.x\,y)\,((\lambda z.z)\,w)$到达的四个项全是中性的。数字给出CR3把它们放入每个候选集的顺序：先是$w\,y$，它没有归约项；然后是两个满足$\nu = 1$的项，顺序任意；最后是上面的项，满足$\nu = 2$。右图，$(\lambda x.x)\,(\lambda y.y)$唯一的归约项是抽象$\lambda y.y$，所以CR3不会把这两个项中的任何一个强制放入每个候选集。
:::

::: proposition prop:girsn-sn-candidate (SN是一个候选集)
集合SN是一个候选集，并且包含每个候选集。
:::

::: proof
CR1由定义成立。对CR2，$M'$的无限归约会给出$M$的无限归约，归约策略为在$M \to_\beta M'$前面进行。对CR3，$M$的无限归约从一步到某个$M'$开始，然后继续为$M'$的无限归约；如果每个这样的$M'$都属于SN，就不会存在这样的无限归约。由CR1，每个候选集都是SN的子集。
:::

::: lean prop:girsn-sn-candidate
:::

## 箭头与交集

对于项集$R$和$S$，令
$$ R \to S = \{ M \mid M N \in S \text{ for every } N \in R \}. $$
对于候选集$R$和$S$，这就是泰特方法赋予箭头类型的集合，其中$R$和$S$代替了$\mathrm{Red}_A$和$\mathrm{Red}_B$。

::: proposition prop:girsn-arrow (候选集的箭头)
如果$R$和$S$是候选集，那么$R \to S$也是候选集。
:::

::: proof
的证明@prop:stlc-reducible-sn对于类型$A \to B$只用到关于$\mathrm{Red}_A$和$\mathrm{Red}_B$的 CR1 至 CR3。我们用$R$和$S$重述它。对于 CR1，令$M \in R \to S$。变量$x$属于$R$，因此$M x \in S \subseteq \mathrm{SN}$，而$M$的无限归约将给出$M x$之一。对于 CR2，若$M \in R \to S$且$M \to_\beta M'$，则对于$N \in R$，我们有$M N \in S$和$M N \to_\beta M' N$，因此由关于$M' N \in S$的 CR2 得$S$。对于 CR3，令$M$为中性项，且其所有一步归约式都在$R \to S$中，并令$N \in R$。我们对$M N \in S$关于$\nu(N)$作归纳证明$R$，而由关于$M N$的 CR1，该$S$存在。项$M N$是中性项，因此由关于$S$的 CR3，只需$M$的每个一步归约式都在$M N$中。由于$M N$不是抽象，故$M$不是可归约式，于是$N$的一步是$M' N$的一步或$M' \in R \to S$的一步。到$M' N \in S$的一步有$M N'$，因此$N' \in R$。到$R$的一步由关于$\nu(N') < \nu(N)$和$M N' \in S$的 CR2 有
:::

::: lean prop:girsn-arrow
:::

::: proposition prop:girsn-forall (候选集的交集)
1. 非空候选集族的交集是候选集。
2. 设$\mathrm{N}_0$为所有满足$M$的归约不会终止于抽象的$M \in \mathrm{SN}$项的集合。则$\mathrm{N}_0$是一个候选项，且它包含于每一个候选项之中。因此$\mathrm{N}_0$是所有候选项的交集。
:::

::: proof
1. 设 $R = \bigcap_i R_i$，至少有一个下标 $i_0$。则 $R \subseteq R_{i_0} \subseteq \mathrm{SN}$。若 $M \in R$ 且 $M \to_\beta M'$，则对每个 $i$，由 CR2 对 $R_i$ 得 $M' \in R_i$。若 $M$ 是中性项，且它的约简都属于 $R$，则这些约简都属于每个 $R_i$，因此对每个 $i$，由 CR3 对 $R_i$ 得 $M \in R_i$。
2. CR1 由定义成立。对于 CR2，形如 $M'$ 的 $M$ 的约简，是 $M$ 的约简的一部分。对于 CR3，设 $M$ 是中性项，且它所有的一步约简都属于 $\mathrm{N}_0$。则 $M \in \mathrm{SN}$，如 @prop:girsn-sn-candidate 所示。$M$ 的约简要么为空，终止于中性项 $M$；要么从一步约简到一个约简开始，之后不终止于抽象。因此 $M \in \mathrm{N}_0$。现在设 $R$ 为一个候选项。我们用关于 $\nu(M)$ 的归纳法证明每个 $M \in \mathrm{N}_0$ 都属于 $R$。项 $M$ 是中性项，因为空约简终止于 $M$。它的一步约简都属于 $\mathrm{N}_0$，其 $\nu$ 更小，因此由归纳假设，它们都属于 $R$，再由关于 $R$ 的 CR3 得 $M \in R$。
:::

::: lean prop:girsn-forall
:::

所以，按包含关系排列，候选者位于最小候选者$\mathrm{N}_0$与最大候选者 SN（@fig:girsn-lattice）之间。任一族候选者都有最大下界：其交集，空族则为 SN。任一族也都有最小上界：包含其所有成员的候选者的交集。因此$\mathcal{C}$是一个完备格。@exr:girsn-reach给出了许多位于两端之间的候选者。

::: figure fig:girsn-lattice {fig=f7-girsn-lattice width=1.0}
介于$\mathrm{N}_0$与 SN 之间的候选者。内层集合$\mathrm{N}_0$包含变量$x\,(\lambda y.y)$和$(\lambda y.y)\,x$，以及 SN 中永远不会达到抽象的项。候选者$\mathrm{N}_0 \to \mathrm{N}_0$属于@prop:girsn-arrow，加入了$\lambda y.y$和$\lambda x.x\,x$，它们把$\mathrm{N}_0$中的每个项都映到$\mathrm{N}_0$中的一个项。候选者 SN 包含所有强规范化项，其中有$\lambda x.\lambda y.y$，它把$x$映到$\lambda y.y$。项$\Omega$不属于任何候选者。
:::

## 检验条件

候选者是无限集，程序无法直接检验它。程序可以检验 SN 中的一个有限项集$U$；该集合在一步归约下封闭。若$R$是候选者，则$R \cap U$在$U$内部通过 CR2 和 CR3 的检验，因为$U$中项的约简都属于$U$。函数`Close`从项列表构造这样的$U$，并为每个项附上$\nu$。`Check`检验一个子集，`Least`按$\nu$的顺序，由 CR3 计算$\mathrm{N}_0 \cap U$：

```go file=examples/F7/girsn/cand.go region=girsn-neutral
// Neutral tells whether m is neutral: a variable or an application, and not
// an abstraction. Put in front of an argument, a neutral term makes no redex.
func Neutral(m *ulc.Term) bool { return m.Kind != ulc.Lam }

// Universe is a finite set of strongly normalizing terms that is closed under
// one-step reduction: Next[i] lists the reducts of Terms[i], and Nu[i] is ν.
type Universe struct {
    Terms []*ulc.Term
    Next  [][]int
    Nu    []int
}

// Check tests CR2 and CR3 for the subset r of u, where r[i] says whether
// Terms[i] is in it. CR1 holds since every term of u is strongly normalizing.
// It gives "" when r passes, or the first failure.
func (u *Universe) Check(r []bool) string {
    for i, m := range u.Terms {
        all := true
        for _, j := range u.Next[i] {
            if r[i] && !r[j] {
                return fmt.Sprintf("CR2 fails: %s is in, its reduct %s is not", ulc.Show(m), ulc.Show(u.Terms[j]))
            }
            all = all && r[j]
        }
        if !r[i] && Neutral(m) && all {
            return fmt.Sprintf("CR3 fails: %s is neutral, its reducts are in, it is not", ulc.Show(m))
        }
    }
    return ""
}

// Least gives the least subset of u that satisfies CR3: a term is in it when
// it is neutral and all its reducts are in it. The reducts of a term have a
// smaller ν, so the terms are decided in the order of ν.
func (u *Universe) Least() []bool {
    r := make([]bool, len(u.Terms))
    for v := 0; ; v++ {
        more := false
        for i, m := range u.Terms {
            if u.Nu[i] != v {
                more = more || u.Nu[i] > v
                continue
            }
            r[i] = Neutral(m)
            for _, j := range u.Next[i] {
                r[i] = r[i] && r[j]
            }
        }
        if !more {
            return r
        }
    }
}
```

`ExampleUniverse`取五项所能到达的项作为$U$。所有这些项的集合通过检验。正规项的集合未通过，它失败在 CR3 最先强制加入的那一项上；最小集合包含不达到抽象的中性项：

```text
U: (λx.x)y, (λx.x)(λy.y), (λx.xx)(λy.y), x(λy.y), λx.(λy.y)x, y, λy.y
all of U: passes
normal terms: CR3 fails: (λx.x)y is neutral, its reducts are in, it is not
least: (λx.x)y, x(λy.y), y
least set: passes
```

::: check chk:girsn-candidates
1. $(\lambda x.x)\,y$和$(\lambda x.x)\,(\lambda y.y)$中哪些在$\mathrm{N}_0$里？
2. 为什么每个候选者都包含$x\,y$？
3. 为什么 SN 中的中性项集合不是候选者？
:::
