---
title: 克里普克模型
---

搜索项表明，不含$\vee$的公式无法证明。第二种方法适用于所有公式，在直觉主义逻辑中起到真值表的作用：一个没有直觉主义证明的公式，可以被一种新型的有限模型反驳。本节定义这种模型，证明它对直觉主义命题逻辑既可靠又完备，并给出一个寻找反模型的程序。

## 世界与迫使

可以把一个世界看作研究某一阶段的知识状态。在每个阶段，有些原子事实已经确立；研究可以进入后面的阶段，那时知道得更多。已经确立的事实会一直保持确立，但现在还没确立的事实可能在以后被确立，不同的研究路线可能确立不同的事实。

::: definition def:cuho-kripke (克里普克模型)
一个**克里普克模型**$K = (W, \leq, V)$是一个非空的世界集合$W$，配备一个偏序关系$\leq$和一个映射$V$，该映射为每个世界$w$赋予一组变量$V(w)$，且满足$w \leq v$蕴含$V(w) \subseteq V(v)$。如果$W$是有限的，则称该模型为有限模型。若$w \leq v$，我们说$v$在$w$之上。
:::

::: lean def:cuho-kripke
:::

::: definition def:cuho-forcing (强迫)
在克里普克模型中，关系$w \Vdash A$，读作“$w$迫使$A$”，通过对$A$的归纳来定义：

1. $w \Vdash p$若 $p \in V(w)$，且 $w \Vdash \bot$永不成立；
2. $w \Vdash A \wedge B$若 $w \Vdash A$ 且 $w \Vdash B$；
3. $w \Vdash A \vee B$若 $w \Vdash A$ 或 $w \Vdash B$；
4. $w \Vdash A \to B$，若对每个满足 $v \Vdash A$ 的 $v \geq w$，都有 $v \Vdash B$。

我们用$w \nVdash A$表示$w$不迫使$A$，用$w \Vdash \Gamma$表示$w$迫使$\Gamma$中的每个公式。
:::

::: lean def:cuho-forcing
:::

只有第4条涉及其他世界。它以知识的形式解读蕴含的BHK条款：当在每一个后续阶段中，若$A$成立，则$B$也成立时，$A \to B$在$w$处被确立。对于否定，$w \Vdash \neg A$如果没有任何高于$w$的世界迫使$A$：当$A$永远无法被确立时，$\neg A$被确立。一个只有一个世界的模型是F2的一个赋值，在其中“迫使”等同于“真”。

::: lemma lem:cuho-persistence (持久性)
如果$w \Vdash A$和$w \leq v$，那么$v \Vdash A$。
:::

::: proof
由$A$进行归纳。对于变量，这是$V$的条件，而对于$\bot$，无需证明。$\wedge$和$\vee$的情况由归纳假设得出。若$w \Vdash A \to B$且$w \leq v$，则每个$u \geq v$也都是$\geq w$（由传递性），因此每个迫使$A$的$u \geq v$也迫使$B$。
:::

::: lean lem:cuho-persistence
:::

## 一个否定排中律的模型

取两个世界$w_0 \leq w_1$，其中$V(w_0) = \emptyset$且$V(w_1) = \{p\}$。在$w_0$处，事实$p$尚未确立，但将会确立。于是$w_0 \nVdash p$，且$w_0 \nVdash \neg p$，因为$w_1 \Vdash p$。所以$w_0 \nVdash p \vee \neg p$。在同一模型中，两个世界都不迫使$\neg p$，因此$w_0 \Vdash \neg\neg p$；又因为$w_0 \nVdash p$，所以$w_0 \nVdash \neg\neg p \to p$。对于皮尔士定律，$w_0 \nVdash p \to q$，因为$w_1 \Vdash p$且$w_1 \nVdash q$，并且$w_1 \Vdash p$；因此两个世界都迫使$(p \to q) \to p$，而$w_0$不迫使$p$。@fig:cuho-kripke画出了这个模型和另外两个模型。

::: figure fig:cuho-kripke {fig=f7-cuho-kripke width=1.0}
三个克里普克模型，树根在下、顺序向上。每个世界都标出了它的变量；模型下方的公式在根处不被迫使。左图：$w_0 \leq w_1$，$p$ 在 $w_1$ 处；它反驳$p \vee \neg p$、$\neg\neg p \to p$和皮尔士定律。中图：根$w_0$上面有两个世界，一个世界有$p$，另一个世界什么也没有；它反驳$\neg p \vee \neg\neg p$。根既不迫使$\neg p$（因为左边的世界），也不迫使$\neg\neg p$（因为右边的世界）。右图：根上面有两个世界，一个世界有$p$和$q$，另一个世界有$p$和$r$；它反驳$(p \to q \vee r) \to (p \to q) \vee (p \to r)$。
:::

## 可靠性

::: proposition prop:cuho-kripke-sound (可靠性)
若$\Gamma \vdash_{\mathrm{i}} A$，则在每个克里普克模型中，每个迫使$w \Vdash \Gamma$的世界$w$都迫使$A$。特别地，若某个模型的某个世界不迫使$A$，则$\nvdash_{\mathrm{i}} A$。
:::

::: proof
对$A$的直觉主义推导作归纳，其中未关闭的假设都在$\Gamma$中，同时对所有的$\Gamma$和$w$一起证明。假设都在$\Gamma$中，所以$w$迫使它成立。$\wedge$和${\vee}\mathrm{I}$的规则由第2条和第3条推出。对于${\to}\mathrm{E}$，$w \Vdash B \to A$和$w \Vdash B$给出$w \Vdash A$，此时第4条中的$v = w$成立。对于${\to}\mathrm{I}$，结论为$A = B \to C$，其中$C$的推导的未关闭假设都在$\Gamma \cup \{B\}$中；设$v \geq w$且$v \Vdash B$。由持久性，$v \Vdash \Gamma$，所以对$v$用归纳假设得$v \Vdash C$，从而$w \Vdash B \to C$。对于${\vee}\mathrm{E}$，由$w \Vdash B \vee C$得$w \Vdash B$或$w \Vdash C$；对相应分支的推导用归纳假设（分别取$\Gamma \cup \{B\}$或$\Gamma \cup \{C\}$），得$w \Vdash A$。对于${\bot}\mathrm{E}$，前提将给出$w \Vdash \bot$，而它永不成立，所以这种情况不会发生。
:::

::: lean prop:cuho-kripke-sound
:::

RAA 规则对克里普克模型来说不成立：上述模型在$\neg\neg p$处强制了$w_0$，但未强制$p$。因此证明在 RAA 处中断，这是必然的。

## 寻找反模型

程序尝试所有小模型。它把序取为以$w_0$为根的树，由@exr:cuho-unravel可知这样已经足够；并把$V$取为：对每个变量，指定一组世界，且该集合向上封闭。

::: algorithm alg:cuho-kripke (寻找反模型) {lean="none: the algorithm lists all tree models with at most m worlds, and this enumeration is long to write in Lean"}
输入：一个公式$A$和一个数$m$。输出：一个克里普克模型，其序是一棵至多含$m$个世界的树，根不迫使$A$，并使得世界数尽可能少；或者输出不存在这样的模型。

1. 对于$n = 1, 2, \dots, m$：
2. 对世界$w_0, \dots, w_{n-1}$上的每一棵树，树由父节点$w_j$给出，其中对每个满足$i \geq 1$的$w_i$有$j < i$：
3. 对$A$的每个变量，选取一个向上封闭的世界集合，从而构成一种选法；对每种选法，令$V(w)$为该世界$w$的集合所包含的那些变量组成的集合。如果$w_0 \nVdash A$，就返回这个模型。
4. 说明不存在模型。
:::

```go file=examples/F7/cuho/kripke.go region=cuho-forces
// Forces reports whether the world w forces a: a variable by Val, never ⊥, A ∧ B and A ∨ B part by part at w, and
// A → B when every world v ≥ w that forces A forces B.
func (k *Model) Forces(w int, a *Prop) bool {
    switch a.Kind {
    case Atom:
        return k.Val[w][a.Name]
    case Bot:
        return false
    case And:
        return k.Forces(w, a.A) && k.Forces(w, a.B)
    case Or:
        return k.Forces(w, a.A) || k.Forces(w, a.B)
    }
    for v := w; v < k.N; v++ {
        if k.Le[w][v] && k.Forces(v, a.A) && !k.Forces(v, a.B) {
            return false
        }
    }
    return true
}
```

```go file=examples/F7/cuho/kripke.go region=cuho-kripke
// Countermodel searches the Kripke models whose order is a tree with at most max worlds, fewest worlds first, for
// one whose root does not force a. It gives nil if there is none of that size.
func Countermodel(a *Prop, max int) *Model {
    atoms := Atoms(a)
    for n := 1; n <= max; n++ {
        parent := make([]int, n)
        var found *Model
        var trees func(w int) bool
        trees = func(w int) bool {
            if w == n {
                k := &Model{N: n, Le: tree(parent)}
                found = valuations(k, atoms, a)
                return found != nil
            }
            for p := 0; p < w; p++ {
                parent[w] = p
                if trees(w + 1) {
                    return true
                }
            }
            return false
        }
        if trees(1) {
            return found
        }
    }
    return nil
}

// valuations tries each choice of an up-closed set of worlds for each variable.
func valuations(k *Model, atoms []string, a *Prop) *Model {
    var ups []int
    for s := 0; s < 1<<k.N; s++ {
        up := true
        for w := 0; w < k.N && up; w++ {
            for v := 0; v < k.N; v++ {
                if s>>w&1 == 1 && k.Le[w][v] && s>>v&1 == 0 {
                    up = false
                }
            }
        }
        if up {
            ups = append(ups, s)
        }
    }
    choice := make([]int, len(atoms))
    var try func(i int) bool
    try = func(i int) bool {
        if i == len(atoms) {
            k.Val = make([]map[string]bool, k.N)
            for w := 0; w < k.N; w++ {
                k.Val[w] = map[string]bool{}
                for j, x := range atoms {
                    if choice[j]>>w&1 == 1 {
                        k.Val[w][x] = true
                    }
                }
            }
            return !k.Forces(0, a)
        }
        for _, s := range ups {
            choice[i] = s
            if try(i + 1) {
                return true
            }
        }
        return false
    }
    if try(0) {
        return k
    }
    return nil
}
```

这个模型会打印出每个世界、它正下方的世界以及它的变量。`ExampleCountermodel`给出了@fig:cuho-kripke的三个模型，分别对应皮尔士定律、$\neg p \vee \neg\neg p$和$(p \to q \vee r) \to (p \to q) \vee (p \to r)$：

```text
w0 {}; w1 > w0 {p}
w0 {}; w1 > w0 {p}; w2 > w0 {}
w0 {}; w1 > w0 {p q}; w2 > w0 {p r}
```

## 完备性

::: theorem thm:cuho-kripke-complete (有限克里普克模型的完备性)
若$\nvdash_{\mathrm{i}} A$，则存在某个有限克里普克模型，其中有一个世界不迫使$A$。该模型可以取为至多含$2^{s}$个世界，其中$s$是$\operatorname{Sub}(A)$中的公式个数。
:::

::: lean thm:cuho-kripke-complete
:::

证明由$S = \operatorname{Sub}(A)$中的公式构造了一个模型。它用到直觉主义推导中的弱化规则和切割规则：若$\Gamma \vdash_{\mathrm{i}} B$且$\Gamma \subseteq \Delta$，则$\Delta \vdash_{\mathrm{i}} B$；若$\Gamma \vdash_{\mathrm{i}} B$且$\Gamma \cup \{B\} \vdash_{\mathrm{i}} C$，则$\Gamma \vdash_{\mathrm{i}} C$。F2中@prop:pnd-weakening和@prop:pnd-cut的证明没有用RAA，因此对$\vdash_{\mathrm{i}}$也成立。

如果集合$w \subseteq S$满足以下三个条件，就称它为一个$S$的*素理论*：封闭，即如果$B \in S$且$w \vdash_{\mathrm{i}} B$，则$B \in w$；相容，即$w \nvdash_{\mathrm{i}} \bot$；素，即如果$B \vee C \in w$，则$B \in w$或$C \in w$。$A$的*典范模型*以$S$的素理论为世界，以包含关系为序，并令$V(w)$等于$w$中变量的集合。

::: lemma lem:cuho-prime (素理论扩张)
设$\Delta \subseteq S$且$C \in S$，且$\Delta \nvdash_{\mathrm{i}} C$。那么存在$S$的一个素理论$w \supseteq \Delta$，满足$w \nvdash_{\mathrm{i}} C$。
:::

::: proof
在所有满足$\Delta \subseteq v \subseteq S$且$v \nvdash_{\mathrm{i}} C$的集合$v$中（$\Delta$是其中之一），取一个极大的集合$w$；因为$S$有限，这样的集合存在。它是封闭的：若$w \vdash_{\mathrm{i}} B$且$B \in S$、$B \notin w$，则由$w$极大得$w \cup \{B\} \vdash_{\mathrm{i}} C$，再由切割规则得$w \vdash_{\mathrm{i}} C$，矛盾。它是相容的：若$w \vdash_{\mathrm{i}} \bot$，则由${\bot}\mathrm{E}$得$w \vdash_{\mathrm{i}} C$。它是素的：若$B \vee B' \in w$且$B \notin w$、$B' \notin w$，则由$w$极大得$w \cup \{B\} \vdash_{\mathrm{i}} C$和$w \cup \{B'\} \vdash_{\mathrm{i}} C$，再由${\vee}\mathrm{E}$得$w \vdash_{\mathrm{i}} C$。
:::

::: lean lem:cuho-prime
:::

::: lemma lem:cuho-truth (真理引理)
在$A$的典范模型中，对每个素理论$w$以及每个$B \in S$：$w \Vdash B$当且仅当$B \in w$。
:::

::: proof
由$B$进行归纳。对于变量，这是$V$的定义。对于$\bot$：没有世界迫使$\bot$，且$\bot \notin w$，因为$w$是一致的。对于$B \wedge C$：由于$w$是闭合的，且$B$和$C$都属于$S$，规则${\wedge}\mathrm{E}$和${\wedge}\mathrm{I}$说明$B \wedge C \in w$当且仅当$B \in w$且$C \in w$，于是可用归纳假设。对于$B \vee C$：若$B \vee C \in w$，则$B \in w$或$C \in w$，因为$w$是素理论；若$B \in w$，则由${\vee}\mathrm{I}$得$w \vdash_{\mathrm{i}} B \vee C$，因此$B \vee C \in w$，对$C$同理。

对于$B \to C$，先设$B \to C \in w$，并设$v \supseteq w$为一个素理论，满足$v \Vdash B$。则$B \in v$由归纳假设得出，且$B \to C \in v$，因此$v \vdash_{\mathrm{i}} C$由${\to}\mathrm{E}$和$C \in v$得到。由归纳假设可知$v \Vdash C$。所以$w \Vdash B \to C$。现在设$B \to C \notin w$。由于$w$是闭合的，故$w \nvdash_{\mathrm{i}} B \to C$，因而$w \cup \{B\} \nvdash_{\mathrm{i}} C$，否则${\to}\mathrm{I}$将导致$w \vdash_{\mathrm{i}} B \to C$。由@lem:cuho-prime可知存在一个素理论$v \supseteq w \cup \{B\}$，满足$v \nvdash_{\mathrm{i}} C$，所以$C \notin v$。由归纳假设得$v \Vdash B$和$v \nVdash C$，且$v \geq w$。所以$w \nVdash B \to C$。
:::

::: lean lem:cuho-truth
:::

::: proof
@thm:cuho-kripke-complete。标准模型是一个克里普克模型：包含关系构成一个偏序，且$w \subseteq v$推出$V(w) \subseteq V(v)$。它最多有$2^{s}$个世界。若$\nvdash_{\mathrm{i}} A$，则@lem:cuho-prime结合$\Delta = \emptyset$与$C = A$得到一个素理论$w$，其具有$A \notin w$，并由@lem:cuho-truth得$w \nVdash A$。
:::

函数`Canonical`构建不含$\vee$的公式的标准模型，其中每个闭合且一致的集合都是素集。它通过在公式$w_1 \to \cdots \to w_k \to B$上搜索@sec:cuho-inhabitation来判定$w \vdash_{\mathrm{i}} B$，其中$w_1, \dots, w_k$是$w$中的公式。`ExampleCanonical`为$\neg\neg p \to p$构建该模型，其子公式为$\neg\neg p \to p$、$\neg\neg p$、$\neg p$、$p$和$\bot$，并打印每个世界是否迫使$\neg\neg p \to p$。

```text
w0 = {}  false
w1 = {¬¬p → p}  true
w2 = {¬¬p}  false
w3 = {¬¬p → p, ¬p}  true
w4 = {¬¬p → p, ¬¬p, p}  true
w0 {}; w1 > w0 {}; w2 > w0 {}; w3 > w1 {}; w4 > w1, w2 {p}
```

@fig:cuho-canonical画出模型。世界$w_2$知道$\neg\neg p$但不知道$p$，它上方的$w_4$知道$p$；所以$w_2$不迫使$\neg\neg p \to p$，它下方的$w_0$也不迫使。这再次是在更大模型中的两世界反例模型。

::: figure fig:cuho-canonical {fig=f7-cuho-canonical width=0.8}
$\neg\neg p \to p$的标准模型。每个世界都是这五个子公式的素理论，画成一个方框，里面写它的公式。如果较低的世界是较高世界的子集，且两者之间没有别的世界，就用一条线连接这两个世界。不迫使$\neg\neg p \to p$、$w_0$和$w_2$的世界被标出。只有$w_4$包含$p$。
:::

该定理给出了另一种决策方法，适用于所有公式：由定理的证明可知，$A$可导出当且仅当$A$的典范模型中的每个世界都使$A$成立。

@exr:cuho-glue 用模型证明了析取性质本身。

::: check chk:cuho-kripke
1. 在两世界模型中，若$p$只在$w_1$处成立，哪些世界迫使$\neg p$、$\neg\neg p$和$p \to \neg\neg p$？
2. 找出一个反驳$(\neg q \to \neg p) \to p \to q$的模型，并说明原因。
3. 为什么单世界模型永远不会反驳经典重言式？
:::
