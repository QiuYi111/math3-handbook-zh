---
title: 经典序式
---

根岑在@gentzen1935中给出了两种演算：LJ 用于直觉逻辑，LK 用于经典逻辑。在 LK 中，序式右边也可以有公式的多重集，其规则与 LJ 的相同，只是右边不加限制。本节以克莱尼的形式给出 LK，在@troelstra2000中称为 G3cp，说明在其中搜索可以判定经典真值，并由此得到 LK 割消去的一个简短证明。

## 演算 LK

LK 的一个蕴涵式为 $\Gamma \Rightarrow \Delta$，包含公式组成的多重集 $\Gamma$ 和 $\Delta$。在某个真值赋值（@def:plf-truth-assignment）下，若 $\Gamma$ 中某个公式为假，或 $\Delta$ 中某个公式为真，则该蕴涵式成立：左端的合取蕴含右端的析取。规则如下：
$$ \Gamma, p \Rightarrow \Delta, p\ \mathrm{Ax} \qquad \Gamma, \bot \Rightarrow \Delta\ \mathrm{L}{\bot} $$
$$ \dfrac{\Gamma, A, B \Rightarrow \Delta}{\Gamma, A \wedge B \Rightarrow \Delta}\ \mathrm{L}{\wedge} \qquad \dfrac{\Gamma \Rightarrow \Delta, A \qquad \Gamma \Rightarrow \Delta, B}{\Gamma \Rightarrow \Delta, A \wedge B}\ \mathrm{R}{\wedge} $$
$$ \dfrac{\Gamma, A \Rightarrow \Delta \qquad \Gamma, B \Rightarrow \Delta}{\Gamma, A \vee B \Rightarrow \Delta}\ \mathrm{L}{\vee} \qquad \dfrac{\Gamma \Rightarrow \Delta, A, B}{\Gamma \Rightarrow \Delta, A \vee B}\ \mathrm{R}{\vee} $$
$$ \dfrac{\Gamma \Rightarrow \Delta, A \qquad \Gamma, B \Rightarrow \Delta}{\Gamma, A \to B \Rightarrow \Delta}\ \mathrm{L}{\to} \qquad \dfrac{\Gamma, A \Rightarrow \Delta, B}{\Gamma \Rightarrow \Delta, A \to B}\ \mathrm{R}{\to} $$
其中$p$是一个原子。存在一条规则$\mathrm{R}{\vee}$，它保持两个部分，而$\mathrm{L}{\to}$的左前提不保持$A \to B$。贡策的LJ是LK，其每个蕴涵式右侧最多只有一个公式@gentzen1935，这一限制使得它具有直觉主义特征。在此条件下，$\mathrm{R}{\vee}$必须选择其中一个部分，如同$\mathrm{R}{\vee}_1$和$\mathrm{R}{\vee}_2$所做的那样，而$\mathrm{L}{\to}$的左前提，其结论右侧含有$A$，会失去结论右侧的公式。

下面是在 LK 中的皮尔士定律，`seq -lk "((p → q) → p) → p"`输出如下：

```text
R→   ⇒ ((p → q) → p) → p
  L→   (p → q) → p ⇒ p
    R→   ⇒ p, p → q
      Ax   p ⇒ p, q
    Ax   p ⇒ p
```

LJ 无法做的一步是第三行：序式$\Rightarrow p, p \to q$证明$p \to q$时，右边保留着$p$，它上面的公理用到了这个$p$。在 LJ 中，$\mathrm{L}{\to}$的左前提右边只能是$p \to q$，而$p \Rightarrow q$不可导出。定律$\neg\neg p \to p$也一样：

```text
R→   ⇒ ¬¬p → p
  L→   ¬¬p ⇒ p
    R→   ⇒ p, ¬p
      Ax   p ⇒ p, ⊥
    L⊥   ⊥ ⇒ p
```

## 搜索决定经典真值

LK 的每条规则都有一个 LJ 所没有的性质：一个真值赋值否定结论，当且仅当它否定某个前提。对 $\mathrm{L}{\to}$ 来说，结论在 $v$ 下不成立，当且仅当 $\Gamma$ 和 $A \to B$ 全为真、而 $\Delta$ 全为假。于是 $A$ 为假或 $B$ 为真，所以左前提或右前提有一个不成立。其他规则也照此检验。因此，规则的顺序无关紧要，搜索从不需要回溯。

::: algorithm alg:cutel-lk (在 LK 中搜索) {lean="none: the classical calculus LK is not yet defined in Lean"}
输入：一个相继式$\Gamma \Rightarrow \Delta$。输出：LK 中的一个推导，或一个否定该相继式的真值赋值。

1. 如果 $\Delta$ 中的某个原子在 $\Gamma$ 中，或者 $\bot$ 在 $\Gamma$ 中，就返回相应的公理或 $\mathrm{L}{\bot}$。
2. 如果 $\Gamma$ 或 $\Delta$ 含有一个既不是原子也不是 $\bot$ 的公式，就对该公式应用相应的规则，先处理左侧，再分别搜索每个前提。如果某个前提给出一个赋值，就返回它；否则，对前提的推导应用该规则并返回。
3. 否则，每个公式都是原子或 $\bot$，没有原子同时出现在两边，且 $\bot$ 不在左边。返回使 $\Gamma$ 中的原子为真、其余原子全为假的赋值。
:::

这里是函数`ProveLK`中的第 2 步，其中`step`依次搜索各个前提：

```go file=examples/F7/seq/lk.go region=cutel-lk
for _, m := range g {
    rest := without(g, m)
    switch m.Kind {
    case cuho.And:
        return step(LAnd, m, [2][]*P{with(rest, m.A, m.B), delta})
    case cuho.Or:
        return step(LOr, m, [2][]*P{with(rest, m.A), delta}, [2][]*P{with(rest, m.B), delta})
    case cuho.Imp:
        return step(LImp, m, [2][]*P{rest, with(delta, m.A)}, [2][]*P{with(rest, m.B), delta})
    }
}
for _, m := range delta {
    rest := without(delta, m)
    switch m.Kind {
    case cuho.And:
        return step(RAnd, m, [2][]*P{g, with(rest, m.A)}, [2][]*P{g, with(rest, m.B)})
    case cuho.Or:
        return step("R∨", m, [2][]*P{g, with(rest, m.A, m.B)})
    case cuho.Imp:
        return step(RImp, m, [2][]*P{with(g, m.A), with(rest, m.B)})
    }
}
```

::: theorem thm:cutel-lk (LK 的无割完备性) {lean="none: the classical calculus LK and its invertible rules are not yet defined in Lean"}
相继式$\Gamma \Rightarrow \Delta$在 LK 中可推导，当且仅当它在每个真值赋值下都成立。@alg:cutel-lk对每个相继式都会停止：如果相继式在每个赋值下都成立，它就返回一个推导；否则返回一个反驳赋值。
:::

::: proof
每条规则的前提都比结论少一个联结词，所以搜索会停止。每条规则都是可靠的，因为否定结论就能否定某个前提，所以可推导的相继式在每个赋值下都成立。如果搜索在第 3 步停止于一个只含原子的相继式，那么这个赋值就否定了该相继式：它使左边所有原子为真、右边所有原子为假，且 $\bot$ 不在左边。否定一个前提就否定了结论，所以该赋值会沿分支一直传到 $\Gamma \Rightarrow \Delta$。因此，如果相继式在每个赋值下都成立，搜索就不可能返回赋值，于是它返回一个推导。
:::

测试`TestLK`在$2000$个随机公式上运行搜索，并检查它推导出的恰好是真值表中的重言式。在 $p \to q$ 时，它打印 `no derivation; refuted by p = 1, q = 0`。

该定理直接给出了 LK 的割消去。在 LK 中加入割规则
$$ \dfrac{\Gamma \Rightarrow \Delta, D \qquad \Gamma, D \Rightarrow \Delta}{\Gamma \Rightarrow \Delta}\ \mathrm{Cut}. $$
它是可靠的：如果某个赋值否定了结论，那么根据 $D$ 的取值，它否定了左前提或右前提。因此，在 LK + Cut 中可推导的相继式在每个赋值下都成立，再由 @thm:cutel-lk，它在 LK 中可推导。这个证明很短，但没有给出把带割的推导变换为无割推导的方法，也没有给出结果大小的界。它还依赖于完备性定理，而谓词逻辑的完备性定理本身就需要单独证明。Gentzen 对 LK 的证明@gentzen1935包含了@lem:cutel-cut的各种情况，并且也适用于谓词逻辑；在那里，消去割的代价远大于在@prop:cutel-growth中的情形。F13《证明论》对此有讨论。

::: check chk:cutel-lk
1. 对 $\Rightarrow p \vee \neg p$ 使用 @alg:cutel-lk。它用到了哪些规则？
2. @alg:cutel-lk对$(p \to q) \to p \Rightarrow q$返回哪个赋值？
3. 为什么@thm:cutel-lk的证明对 LJ 不成立？
:::
