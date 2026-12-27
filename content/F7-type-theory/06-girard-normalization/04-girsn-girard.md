---
title: 吉拉德定理
---

本节证明每个带类型的项都属于其类型的解释，并由此推出强规范化。证明沿用@sec:stlc-tait的第2步到第4步，$\forall$的每条规则对应一种情形。

## 妥当性

${\to}\mathrm{I}$的情形需要第二章关于候选者的抽象引理。

::: lemma lem:girsn-abstraction (箭头中的抽象)
设$R$和$S$是候选者。若对每个$N \in R$都有$P[x := N] \in S$，则$\lambda x.P \in R \to S$。
:::

::: proof
@lem:stlc-abstraction的证明只用到$\mathrm{Red}_A$和$\mathrm{Red}_B$的 CR1、CR2 和 CR3，以及@lem:stlc-subst-step。把$R$和$S$替换进去，就证明了该引理。
:::

::: lean lem:girsn-abstraction
:::

与@thm:stlc-tait一样，该命题一次给出所有自由变量的项，并用到@sec:stlc-tait的同时代入$M[\vec{x} := \vec{N}]$及其性质@eq:stlc-simultaneous。

::: theorem thm:girsn-adequacy (妥当性)
设系统 F 中的$x_1 : A_1, \dots, x_n : A_n \vdash M : B$采用 Curry 风格。设$\rho$是一个赋值，并设对$i = 1, \dots, n$有$N_i \in [\![A_i]\!]\rho$。则$M[x_1 := N_1, \dots, x_n := N_n] \in [\![B]\!]\rho$。
:::

::: proof
由推导的归纳法，对所有赋值 $\rho$ 和所有列表 $\vec{N}$ 同时成立。设 $\Gamma = x_1 : A_1, \dots, x_n : A_n$。

如果最后一条规则是 var，则$M = x_i$且$B = A_i$，以及$M[\vec{x} := \vec{N}] = N_i \in [\![A_i]\!]\rho$。

如果最后一条规则是${\to}\mathrm{E}$，则$M = P Q$，其中$\Gamma \vdash P : C \to B$和$\Gamma \vdash Q : C$。$P[\vec{x} := \vec{N}] \in [\![C]\!]\rho \to [\![B]\!]\rho$和$Q[\vec{x} := \vec{N}] \in [\![C]\!]\rho$由归纳假设给出，所以它们的应用$M[\vec{x} := \vec{N}]$属于$[\![B]\!]\rho$。

如果最后一条规则是${\to}\mathrm{I}$，则$M = \lambda y.P$且$B = C \to D$，其中$\Gamma, y : C \vdash P : D$。$y$经过重命名，使它不同于每一个$x_i$，并且不在任何$N_i$中自由出现。对每个$N \in [\![C]\!]\rho$，@eq:stlc-simultaneous和带列表$\vec{N}, N$的归纳假设给出$P[\vec{x} := \vec{N}][y := N] \in [\![D]\!]\rho$。集合$[\![C]\!]\rho$和$[\![D]\!]\rho$由@thm:girsn-candidates是候选项，因此由@lem:girsn-abstraction得$M[\vec{x} := \vec{N}] = \lambda y.P[\vec{x} := \vec{N}] \in [\![C \to D]\!]\rho$。

如果最后一条规则是${\forall}\mathrm{I}$，则$B = \forall X.A$且$\Gamma \vdash M : A$和$X \notin \operatorname{FTV}(\Gamma)$。设$R$是一个候选项。赋值$\rho$和$\rho[X \mapsto R]$在每个$A_i$的自由变量上一致，因此由@prop:girsn-substitution得$N_i \in [\![A_i]\!]\rho[X \mapsto R]$。归纳假设取赋值$\rho[X \mapsto R]$，得出$M[\vec{x} := \vec{N}] \in [\![A]\!]\rho[X \mapsto R]$。这对每个$R$都成立，所以$M[\vec{x} := \vec{N}]$在交集$[\![\forall X.A]\!]\rho$中。

如果最后一条规则是${\forall}\mathrm{E}$，则$B = A[X := C]$且$\Gamma \vdash M : \forall X.A$。归纳假设给出$M[\vec{x} := \vec{N}] \in [\![\forall X.A]\!]\rho$。集合$[\![C]\!]\rho$由@thm:girsn-candidates是候选项，所以它是交集的$R$之一，并且由@prop:girsn-substitution得$M[\vec{x} := \vec{N}] \in [\![A]\!]\rho[X \mapsto [\![C]\!]\rho] = [\![A[X := C]]\!]\rho$。
:::

::: lean thm:girsn-adequacy
:::

${\forall}\mathrm{E}$的情形正体现了非直谓性。候选项$[\![C]\!]\rho$可能是比$\forall X.A$更大的类型的解释，甚至可能是$\forall X.A$本身的解释，而交集覆盖了它，因为交集在所有候选项上取。塔特的条款@eq:girsn-tait-forall正是在这一点上失效。

@fig:girsn-adequacy按对$\vdash \lambda x.x : \mathrm{Nat} \to \mathrm{Nat}$的推导进行归纳，其最后一条规则取$C = \mathrm{Nat}$。

::: figure fig:girsn-adequacy {fig=f7-girsn-adequacy width=1.0}
$\vdash \lambda x.x : \mathrm{Nat} \to \mathrm{Nat}$的推导的充分性，每行对应一个判断，列出其规则以及@thm:girsn-adequacy为它证明的事实。前两行在$\rho[X \mapsto R]$下，其中$R$是候选项。标出的最后一行在候选项$R = [\![\mathrm{Nat}]\!]\rho$处使用了所有$R$的交集，而它本身是所有候选项的交集。
:::

## 强规范化

::: theorem thm:girsn-girard (吉拉德的规范化定理)
在丘奇式或柯里式系统 F 中可类型化的每个项都是强规范化的。
:::

::: proof
设$x_1 : A_1, \dots, x_n : A_n \vdash M : B$为柯里式的。设$\rho$把每个类型变量都送到 SN，由@prop:girsn-sn-candidate，SN 是候选项。由@thm:girsn-candidates，每个$[\![A_i]\!]\rho$都是候选项，所以它包含变量$x_i$。由@thm:girsn-adequacy取$N_i = x_i$，得$M \in [\![B]\!]\rho$，再由 CR1 得$[\![B]\!]\rho \subseteq \mathrm{SN}$。丘奇式的推导擦除后，得到擦除项在柯里式下的推导。所以丘奇型的项$M$满足$|M| \in \mathrm{SN}$，由@lem:girsn-erasure，$M$是强规范化的。
:::

::: lean thm:girsn-girard
:::

这就是**吉拉德的规范化定理**。结合@thm:sysf-church-rosser，每个带类型的项都有唯一的正规形，并且每次归约都最终到达它。所以$\mathrm{Bool}$的闭项归约到$\mathrm{true}$或$\mathrm{false}$，正如@sec:sysf-encodings所预告的；而且两个带类型的项 β 相等，当且仅当它们的正规形相等，这一点程序可以判定。

## 最长的归约

该定理说明，$\nu(M)$对每个带类型的项都有定义，但不给出上界。@sec:sysf-encodings的类型$\mathrm{Nat}$显示了$\nu$有多大。擦除后的数$\overline{m}$作用于$\overline{n}$，通过$m$次乘以$n$，得到$m \ge 1$时的$n^m$。`Longest`在归约项上递归，并借助记忆表计算$\nu$，因此，被多次归约到达的项只会被搜索一次：

```go file=examples/F7/girsn/nu.go region=girsn-longest
// Longest computes ν(M) = 0 for a normal M, and ν(M) = 1 + max ν(M') over the
// one-step reducts M' of M. The memo table keeps ν of each term met, so a term
// that many reductions reach is searched once. Terms keeps the size of the table.
type Longest struct {
    memo   map[string]int
    active map[string]bool
    Limit  int // the largest number of terms to search
}

func NewLongest(limit int) *Longest {
    return &Longest{memo: map[string]int{}, active: map[string]bool{}, Limit: limit}
}

// Nu gives ν(m), or an error if a reduction of m comes back to a term on
// the current path, so that m is not strongly normalizing, or if the search
// meets more than Limit terms.
func (l *Longest) Nu(m *ulc.Term) (int, error) {
    k := ulc.Key(m)
    if v, ok := l.memo[k]; ok {
        return v, nil
    }
    if l.active[k] {
        return 0, fmt.Errorf("a cycle at %s", ulc.Show(m))
    }
    if len(l.memo)+len(l.active) >= l.Limit {
        return 0, fmt.Errorf("more than %d terms", l.Limit)
    }
    l.active[k] = true
    v := 0
    for _, n := range ulc.Reducts(m, false) {
        w, err := l.Nu(n)
        if err != nil {
            return 0, err
        }
        v = max(v, w+1)
    }
    delete(l.active, k)
    l.memo[k] = v
    return v, nil
}
```

`ExampleLongest`给出擦除后的$\overline{m}\,\overline{n}$的$\nu$、正常序的步数，以及记忆表中的项数：

| $m$ | $n$ | value $n^m$ | $\nu$ | 正常顺序 | 项 |
|---|---|---|---|---|---|
| 1 | 0 到 3 | $n$ | 2 | 2 | 3 |
| 2 | 0 | 0 | 3 | 2 | 4 |
| 2 | 1 | 1 | 4 | 4 | 6 |
| 2 | 2 | 4 | 6 | 6 | 12 |
| 2 | 3 | 9 | 8 | 8 | 30 |
| 3 | 0 | 0 | 4 | 2 | 5 |
| 3 | 1 | 1 | 6 | 6 | 13 |
| 3 | 2 | 8 | 14 | 14 | 412 |

在表中，对$n \ge 1$，正常序会找到最长归约。对$n = 0$和$m \ge 2$，它不会：$\overline{0}$丢弃其第一个参数，而正常序在收缩这些参数内部的可约项之前就把它们丢弃了。项数增长比$\nu$快（@fig:girsn-longest）。命令`girsn -nu`作用于项$\overline{3}\,\overline{3}$，限制为$300000$，在搜索了$175646$个项之后得到$\nu = 26$，这要花几分钟。

::: figure fig:girsn-longest {fig=f7-girsn-longest width=1.0}
表格已绘出，并加入了$\overline{3}\,\overline{3}$这一行。左图是$m = 1, 2, 3$时$\nu(\overline{m}\,\overline{n})$对$n$的图。右图是归约图中项数，采用对数尺度。对$m = 3$，从$n = 2$到$n = 3$，计数从$412$变到$175646$，而$\nu$从$14$变到$26$。
:::
