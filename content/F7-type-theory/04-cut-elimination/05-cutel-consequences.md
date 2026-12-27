---
title: 消去割的后果
---

无切割导出从其公式的组成部分出发，不依赖其他任何内容来构建最终序贯。本节得出四个结论：子公式性质、与析取性质的一致性、可判定性以及克雷格插值定理。第三章通过正规证明项证明了前三个结论；此处则从规则的形式出发得出这些结论。

## 子公式性质

::: proposition prop:cutel-subformula (子公式性质)
lj推导中的每一个公式都是其结论序列中某个公式的子公式。
:::

::: proof
对 LJ 的每条规则，前提中的每个公式都是结论中某个公式的子公式。$\wedge$和$\vee$的右规则与左规则把一个公式替换为它的组成部分。$\mathrm{L}{\to}$的前提右边有$A$，左边有$B$，二者都是$A \to B$的组成部分。对高度作归纳，就得到整个推导的结论。
:::

::: lean prop:cutel-subformula
:::

由@thm:cutel-hauptsatz，在 LJ + Cut 中可导出的序列在 LJ 中有一个推导，其中每个公式都是末序列中某个公式的子公式。

## 一致性与析取性质

序列$\Rightarrow \bot$在 LJ + Cut 中不可导出。由@thm:cutel-hauptsatz它就会在 LJ 中可导出。但 LJ 的任何规则都不以$\Rightarrow \bot$结尾。公理和$\mathrm{L}{\bot}$需要左边有公式，左规则需要有公式可作用，右规则则在右边产生复合公式。所以 LJ + Cut 是一致的，由@thm:cutel-translation知直觉主义自然演绎也一致。

::: proposition prop:cutel-disjunction (析取性质) {lean="none: this library has only the case of a derivation without cuts, not the step that removes the cuts"}
如果$\Rightarrow A \vee B$在 LJ + Cut 中可导出，那么$\Rightarrow A$或$\Rightarrow B$可导出。
:::

::: proof
由@thm:cutel-hauptsatz，取 LJ 中的一个推导。其末序列的左边为空，所以最后一条规则不是公理、$\mathrm{L}{\bot}$或左规则，而是$\vee$的右规则，其前提为$\Rightarrow A$或$\Rightarrow B$。
:::

该证明仅考察最后一条规则。比较@prop:cuho-disjunction，它需要所有正常项的形态。

## 可判定性

子公式性质限制了公式，但不限制左边的公式可以重复多少次，而规则$\mathrm{L}{\to}$在其左前提中保留主公式。所以按@sec:cutel-sequents搜索可能永远持续下去，@sec:cutel-g4ip给出了这样的一个序列。@sec:cutel-structural的结构规则给出了我们搜索所需的高度上界。

::: proposition prop:cutel-decidable (兰兰是可判定的) {lean="none: the proof needs the equivalence of G4ip and LJ or the Hauptsatz, which are not yet in Lean"}
存在一个算法，对每个序列判定它是否在 LJ 中可导出。
:::

::: proof
固定序列$S$，令$\mathrm{Sub}$为其公式的子公式集合，令$s$为$\mathrm{Sub}$的元素个数。由@prop:cutel-subformula，$S$的推导中的每个序列$\Gamma \Rightarrow C$，其公式都在$\mathrm{Sub}$中。对可导出的序列，令$h^*(\Gamma \Rightarrow C)$为其推导的最小高度。

值$h^*(\Gamma \Rightarrow C)$只取决于$\Gamma$的公式集合和$C$，而与副本的个数无关。事实上，若$\Gamma$和$\Gamma'$有相同的公式，收缩把$\Gamma$变成它的公式集合，弱化把这个集合变成$\Gamma'$，两者都保持高度（@lem:cutel-weaken，@thm:cutel-admissible）。

现在由$h^*(T)$的归纳，对每个可导出序列$T$构造一个推导$e(T)$。取$T$的高度最小的推导，把其最后一条规则的每个前提$T'$的推导替换为$e(T')$。由于$h^*(T') \leq h^*(T) - 1$，归纳表明$e(T)$的高度为$h^*(T)$，且$e(T)$的每条分支上，每走一步$h^*$的值都严格下降。因此分支上两个序列的$h^*$值不同，所以它们要么左边的公式集合不同，要么右边的公式不同。左边的集合最多有$2^s$个，右边最多有$s$种，所以一条分支最多有$s \cdot 2^s$个序列，且$h^*(S) \leq s \cdot 2^s$。

所以$S$可导出，当且仅当它有一个高度至多为$s \cdot 2^s$的推导。每个序列都是有限多条规则实例的结论，所以这样的推导只有有限多个，把全部搜一遍即可判定。
:::

## 插值

若$A \to B$是经典逻辑的重言式，且$A$与$B$有公共原子，则存在只含这些公共原子的公式$I$，使$A \to I$和$I \to B$都是重言式。可取$I$为“存在一种对$A$中不在$B$内的原子的赋值使$A$为真”的公式，用$\vee$对有限多种选择写出。Craig 用无割演算对谓词逻辑证明了这个定理[@craig1957]。对直觉主义逻辑没有真值表可用，但无割推导给出了这个公式。

::: theorem thm:cutel-interpolation (克雷格插值) {lean="none: the proof needs the Hauptsatz, which is not yet in Lean"}
若$\Gamma_1, \Gamma_2 \Rightarrow C$可在LJ中导出，则存在一个公式$I$，使得$\Gamma_1 \Rightarrow I$和$\Gamma_2, I \Rightarrow C$可在LJ中导出，且$I$的每一个原子同时出现在$\Gamma_1$和$\Gamma_2, C$中。特别地，若$A \Rightarrow B$可导出，则存在一个公式$I$，使得$A \Rightarrow I$和$I \Rightarrow B$可导出，其原子同时出现在$A$和$B$中。
:::

公式$I$是一个**插值式**，该定理称为**克雷格插值定理**。它可能完全没有原子；此时它由$\bot$和公式$\top$构成，我们将其定义为$\bot \to \bot$。序列$\Gamma \Rightarrow \top$对每个$\Gamma$都是可导出的，这通过$\mathrm{R}{\to}$作用于$\mathrm{L}{\bot}$来实现。该证明归功于舞原（Maehara），其做法是对无切削推导进行归纳，手头掌握左端的两个部分。

::: proof
对$\Gamma_1, \Gamma_2 \Rightarrow C$在LJ中的推导$d$的高度进行归纳，对把左端划分为$\Gamma_1$和$\Gamma_2$的所有方式进行归纳。我们说左端的一个公式*在第一部分*或*在第二部分*。每种情形我们给出$I$，并请读者检查它的原子是否在正确的位置；这一点由前提的插值式具有同一性质推出。

*公理* $\Gamma, p \Rightarrow p$。如果$p$在第一部分，取$I = p$：那么$\Gamma_1 \Rightarrow p$和$\Gamma_2, p \Rightarrow p$是公理。如果$p$在第二部分，取$I = \top$：那么$\Gamma_1 \Rightarrow \top$，且$\Gamma_2, \top \Rightarrow p$是公理。规则$\mathrm{L}{\bot}$相同，当$\bot$在第一部分时取$I = \bot$，否则取$I = \top$。

*右规*。对于$\mathrm{R}{\wedge}$，前提给出$I_1$和$I_2$，其划分相同，以及$I = I_1 \wedge I_2$：我们由$\mathrm{R}{\wedge}$得到$\Gamma_1 \Rightarrow I_1 \wedge I_2$，由$\mathrm{L}{\wedge}$得到$\Gamma_2, I_1 \wedge I_2 \Rightarrow A \wedge B$，再结合$\mathrm{R}{\wedge}$与弱化规则。对于$\mathrm{R}{\vee}$，取前提的插值式。对于$\mathrm{R}{\to}$，将$A$代入第2部分：$\Gamma_1 \mid \Gamma_2, A \Rightarrow B$的一个插值式$I$由$\mathrm{R}{\to}$得到$\Gamma_2, I \Rightarrow A \to B$，其原子在$\Gamma_2, A, B$中也存在于$\Gamma_2, A \to B$中。

*$\wedge$和$\vee$的左规则。* 主公式的各部分归入它所在的那一部分。对于$\mathrm{L}{\wedge}$，前提给出结论的$I$。对于第一部分中对$A \vee B$施用$\mathrm{L}{\vee}$，前提给出$I_1$和$I_2$，并给出$I = I_1 \vee I_2$：我们由$\mathrm{L}{\vee}$和$\mathrm{R}{\vee}$得到$\Gamma_1 \Rightarrow I_1 \vee I_2$，由$\mathrm{L}{\vee}$得到$\Gamma_2, I_1 \vee I_2 \Rightarrow C$。在第二部分中，$I = I_1 \wedge I_2$。

*在第二部分对$A \to B$使用$\mathrm{L}{\to}$。* 左前提$\Gamma, A \to B \Rightarrow A$在相同划分下给出$J$，其中包含$\Gamma_1 \Rightarrow J$和$\Gamma_2, J \Rightarrow A$。右前提中$B$位于第二部分，给出$K$，其中包含$\Gamma_1 \Rightarrow K$和$\Gamma_2', B, K \Rightarrow C$，且$\Gamma_2 = \Gamma_2', A \to B$。取$I = J \wedge K$。则$\Gamma_1 \Rightarrow J \wedge K$，而$\Gamma_2, J \wedge K \Rightarrow C$由$\mathrm{L}{\wedge}$和$\mathrm{L}{\to}$作用于$A \to B$，从上述两个序列经弱化得到。

*在第一部分对$A \to B$使用$\mathrm{L}{\to}$。* 这里左前提的右边是$A$，而$A$来自第一部分，所以我们按另一种方式划分。以$\Gamma_2$为第一部分，它给出$J$，其中包含$\Gamma_2 \Rightarrow J$和$\Gamma_1, J \Rightarrow A$。右前提中$B$位于第一部分，给出$K$，其中包含$\Gamma_1', B \Rightarrow K$和$\Gamma_2, K \Rightarrow C$，且$\Gamma_1 = \Gamma_1', A \to B$。取$I = J \to K$。对于$\Gamma_1 \Rightarrow J \to K$，先应用$\mathrm{R}{\to}$，再对$A \to B$应用$\mathrm{L}{\to}$，得到$\Gamma_1, J \Rightarrow A$和$\Gamma_1', J, B \Rightarrow K$。对于$\Gamma_2, J \to K \Rightarrow C$，对$J \to K$应用$\mathrm{L}{\to}$，作用于$\Gamma_2, J \to K \Rightarrow J$（由$\Gamma_2 \Rightarrow J$经弱化得到）和$\Gamma_2, K \Rightarrow C$。$J$的原子出现在$\Gamma_2$和$\Gamma_1, A$中，因此出现在$\Gamma_1$中；$K$的原子出现在$\Gamma_1$和$\Gamma_2, C$中。

对于最后一个结论，取$\Gamma_1 = A$和$\Gamma_2$为空。
:::

函数`Interpolate`就是这一证明。它还借助$\top$和$\bot$的法则进行化简，例如$\top \wedge A = A$，使插值式保持较小；化简后的公式与证明中的公式等价，并且不引入新的原子。下面按最后一条规则分情形给出，其中`in1`表示主公式位于$\Gamma_1$中，而`sub`和`two`对给定的$\Gamma_1$取前提的插值式：

```go file=examples/F7/seq/interp.go region=cutel-interpolate
switch d.Rule {
case Ax:
    if index(g1, c) >= 0 {
        return c, nil
    }
    return Top(), nil
case LBot:
    if index(g1, cuho.Falsum()) >= 0 {
        return cuho.Falsum(), nil
    }
    return Top(), nil
case RAnd:
    return two(g1, g1, cuho.Cj)
case ROr1, ROr2, RImp:
    return sub(0, g1)
case LAnd:
    if in1 {
        return sub(0, with(without(g1, m), m.A, m.B))
    }
    return sub(0, g1)
case LOr:
    if in1 {
        rest := without(g1, m)
        return two(with(rest, m.A), with(rest, m.B), cuho.Dj)
    }
    return two(g1, g1, cuho.Cj)
case LImp:
    if in1 { // J with Γ2 ⇒ J and Γ1, J ⇒ A; K from the right premise; I = J → K
        return two(g2, with(without(g1, m), m.B), cuho.Im)
    }
    return two(g1, g1, cuho.Cj)
}
```

命令`seq -interpolate`接受一个序列，其中$\Gamma_1$与$\Gamma_2$之间有一条竖线。它用@sec:cutel-g4ip的证明程序找到一个推导，把它转换为LJ，消去切削，读出插值式，并在`interpolant:`之后打印出来。六个例子：

| 输入 | 插值式 |
|---|---|
| `p ∧ q \| q → r ⇒ r ∨ s` | `q` |
| `p → q, p \| q → r ⇒ r` | `q` |
| `p ∨ q, ¬p \| q → r ⇒ r` | `q` |
| `p \| p → q ∧ r ⇒ q` | `p` |
| `s ∧ (p ∨ q) \| (p → r) ∧ (q → r) ⇒ r ∨ t` | `p ∨ q` |
| `p → q \| (p → q) → r ⇒ r` | `p → q` |

第三行中，$p \vee q$与$\neg p$合起来得到$q$，而$q$正是右边所需的一切。第五行中，原子$s$只在第一部分，$t$只在右边，两者都不在插值式中。最后一行用到了$\mathrm{L}{\to}$的两种情形。在第二部分对$(p \to q) \to r$的规则给出$I = J \wedge K$，其中$K = \top$，因为它的右前提在第二部分有$r$。在它的左前提中，$\mathrm{R}{\to}$把$p$放入第二部分，而在第一部分对$p \to q$的规则给出蕴含式$J = p \to q$。程序将$(p \to q) \wedge \top$写为$p \to q$。

::: check chk:cutel-consequences
1. 为什么不存在$\Rightarrow p \vee q$的无切削推导？利用@prop:cutel-disjunction的证明。
2. 给出$p \wedge q \mid \;\Rightarrow q \vee r$的一个插值式。
3. 在@prop:cutel-decidable的证明中，对序列$\Rightarrow p \to p$来说$s$是什么？高度的上界是多少？
:::
