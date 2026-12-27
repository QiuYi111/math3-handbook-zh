---
title: 经典逻辑与控制
---

直觉逻辑是经典逻辑的一部分：它包含的定理更少。本节说明，它也可以反过来理解为一种包含经典逻辑的逻辑，通过一种翻译实现。然后介绍归谬法（RAA）的证明项应当如何运作，以及莱恩（Lean）实际采用的方法。

## 双重否定翻译

在经典逻辑中$\neg\neg A$与$A$等价，但在直觉主义逻辑中$\neg\neg A$更弱：它说的是$A$不能被反驳，而不是说$A$有构造。这个翻译在经典推理需要的位置给公式加上了双重否定。

::: definition def:cuho-negative (负平移)
公式$A$的**否定翻译**$A^{\mathrm{N}}$按$A$归纳定义：
$$ \begin{gathered} p^{\mathrm{N}} = \neg\neg p, \qquad \bot^{\mathrm{N}} = \bot, \qquad (A \wedge B)^{\mathrm{N}} = A^{\mathrm{N}} \wedge B^{\mathrm{N}}, \\ (A \to B)^{\mathrm{N}} = A^{\mathrm{N}} \to B^{\mathrm{N}}, \qquad (A \vee B)^{\mathrm{N}} = \neg(\neg A^{\mathrm{N}} \wedge \neg B^{\mathrm{N}}). \end{gathered} $$
对于公式集合$\Gamma$，$\Gamma^{\mathrm{N}}$是其公式的翻译集合。
:::

::: lean def:cuho-negative
:::

该翻译保留$\wedge$和$\to$，结果中没有$\vee$。析取式变成“两边不能同时被反驳”这一陈述，这正是$\vee$的经典含义，不涉及哪一边成立。由于$\neg A$是$A \to \bot$，所以$(\neg A)^{\mathrm{N}} = \neg A^{\mathrm{N}}$。哥德尔和根岑于 1933 年各自独立发现了这一翻译[@sorensen2006]。该程序包可以计算它：

```go file=examples/F7/cuho/kripke.go region=cuho-negative
// Negative gives the double negation translation of Gödel and Gentzen: p becomes ¬¬p, ⊥ stays, ∧ and → are kept,
// and A ∨ B becomes ¬(¬A' ∧ ¬B'), where A' and B' are the translations of A and B.
func Negative(a *Prop) *Prop {
    switch a.Kind {
    case Atom:
        return Not(Not(a))
    case Bot:
        return a
    case Imp:
        return Im(Negative(a.A), Negative(a.B))
    case And:
        return Cj(Negative(a.A), Negative(a.B))
    }
    return Not(Cj(Not(Negative(a.A)), Not(Negative(a.B))))
}
```

排中律$p \vee \neg p$的翻译是$\neg(\neg\neg\neg p \wedge \neg\neg\neg\neg p)$，并且@sec:cuho-inhabitation的搜索找到了一个项
$$ \begin{aligned} &\lambda x_1{:}\neg\neg\neg p \wedge \neg\neg\neg\neg p.\operatorname{fst} x_1 \\ &\quad (\lambda x_2{:}\neg p.x_2(\operatorname{abort}_p(\operatorname{snd} x_1 (\lambda x_3{:}\neg\neg p.x_3(\lambda x_4{:}p.x_2 x_4))))). \end{aligned} $$
$\neg\neg p \to p$的翻译是$\neg\neg\neg\neg p \to \neg\neg p$，对应的项是$\lambda x_1{:}\neg\neg\neg\neg p.\lambda x_2{:}\neg p.x_2(\operatorname{abort}_p(x_1(\lambda x_3{:}\neg\neg p.x_3(\lambda x_4{:}p.x_2 x_4))))$。

使翻译成立的关键是一个关于双重否定的引理。公式$B$若满足$\vdash_{\mathrm{i}} \neg\neg B \to B$，则称为稳定。

::: lemma lem:cuho-stable (稳定性)
对于每一个公式$A$，其翻译$A^{\mathrm{N}}$是稳定的。
:::

::: proof
对$A$归纳。三个事实各有一个短项：$\vdash_{\mathrm{i}} \neg\neg\neg C \to \neg C$，由$\lambda k.\lambda c.k(\lambda j.j\,c)$；$\vdash_{\mathrm{i}} \neg\neg(C \wedge D) \to \neg\neg C$，对$D$同理；以及$\vdash_{\mathrm{i}} \neg\neg(C \to D) \to C \to \neg\neg D$。

对于变量，$p^{\mathrm{N}} = \neg\neg p$是一个否定；每个否定$\neg C$根据第一条事实都是稳定的，这里的情况是$C = \neg p$中取$\neg\neg\neg\neg p \to \neg\neg p$。析取式的翻译也是一个否定，所以它稳定。对于$\bot$，项$\lambda k{:}\neg\neg\bot.k(\lambda x{:}\bot.x)$的类型是$\neg\neg\bot \to \bot$。对于$A \wedge B$，由$\neg\neg(A^{\mathrm{N}} \wedge B^{\mathrm{N}})$用第二条事实得到$\neg\neg A^{\mathrm{N}}$和$\neg\neg B^{\mathrm{N}}$，再用归纳假设得到$A^{\mathrm{N}}$和$B^{\mathrm{N}}$。对于$A \to B$，由$\neg\neg(A^{\mathrm{N}} \to B^{\mathrm{N}})$和$A^{\mathrm{N}}$用第三条事实得到$\neg\neg B^{\mathrm{N}}$，再由归纳假设得到$B^{\mathrm{N}}$；然后用${\to}\mathrm{I}$得到该蕴含。
:::

::: lean lem:cuho-stable
:::

::: proposition prop:cuho-double-negation (双重否定翻译)
在经典逻辑中，$\Gamma \vdash A$当且仅当$\Gamma^{\mathrm{N}} \vdash_{\mathrm{i}} A^{\mathrm{N}}$。
:::

::: proof
若$\Gamma^{\mathrm{N}} \vdash_{\mathrm{i}} A^{\mathrm{N}}$，则在经典逻辑中$\Gamma^{\mathrm{N}} \vdash A^{\mathrm{N}}$。在经典逻辑中，每个公式都与它的翻译等价，这一点可由公式归纳证明，因为$\neg\neg p$等价于$p$，且$\neg(\neg B \wedge \neg C)$等价于$B \vee C$。所以对每个$B \in \Gamma$用$\Gamma \vdash B^{\mathrm{N}}$做割，再用$A^{\mathrm{N}} \vdash A$做割，就得到$\Gamma \vdash A$。

反过来，我们对$A$从$\Gamma$得到的经典推导做归纳，证明$\Gamma^{\mathrm{N}} \vdash_{\mathrm{i}} A^{\mathrm{N}}$。关于$\wedge$和$\to$的每条规则都翻译成同一条规则，因为翻译保留了这些联结词。假设翻译后仍是假设。对于${\bot}\mathrm{E}$，由$\bot^{\mathrm{N}} = \bot$利用${\bot}\mathrm{E}$得到$A^{\mathrm{N}}$。其余三条规则需要单独处理。

${\vee}\mathrm{I}$：由$A^{\mathrm{N}}$可得项$\lambda k.\operatorname{fst} k\,a$，其中$a$是$A^{\mathrm{N}}$的已知证明，这就证明了$\neg(\neg A^{\mathrm{N}} \wedge \neg B^{\mathrm{N}})$。右规则用$\operatorname{snd}$。

${\vee}\mathrm{E}$：我们有 $\neg(\neg A^{\mathrm{N}} \wedge \neg B^{\mathrm{N}})$，以及从 $\Gamma^{\mathrm{N}}$ 中通过 $A^{\mathrm{N}}$ 和 $B^{\mathrm{N}}$ 得到的 $C^{\mathrm{N}}$。根据 @lem:cuho-stable，只需推导出 $\neg\neg C^{\mathrm{N}}$ 即可。假设 $\neg C^{\mathrm{N}}$。那么有 $\neg A^{\mathrm{N}}$，因为从 $A^{\mathrm{N}}$ 可得 $C^{\mathrm{N}}$，从而得到 $\bot$；同样地，可得 $\neg B^{\mathrm{N}}$；而这对矛盾与第一个前提相冲突。因此，${\to}\mathrm{I}$ 推出 $\neg\neg C^{\mathrm{N}}$。

反证法：由$\Gamma$加上$\neg A$得到$\bot$，所以由归纳假设，由$\Gamma^{\mathrm{N}}$加上$(\neg A)^{\mathrm{N}} = \neg A^{\mathrm{N}}$得到$\bot$。然后由${\to}\mathrm{I}$得$\neg\neg A^{\mathrm{N}}$，再由@lem:cuho-stable得$A^{\mathrm{N}}$。
:::

::: lean prop:cuho-double-negation
:::

该命题把经典逻辑嵌入直觉主义逻辑：经典定理$A$变成直觉主义定理$A^{\mathrm{N}}$，没有任何损失。一个推论：如果经典逻辑证明了$\bot$，那么直觉主义逻辑就会证明$\bot^{\mathrm{N}} = \bot$，而这是@prop:cuho-consistency所排除的。所以归约定理也证明了经典逻辑的一致性。

`TestNegative`用$\vee$检查了该命题在 300 个随机公式上的情况：由@sec:cuho-inhabitation的搜索可知，翻译有项当且仅当该公式是重言式。根据 F2 的完备性定理（@thm:psc-completeness），重言式就是有经典推导的公式。

## 经典证明作为控制

一个$\neg\neg A \to A$的证明项会把一个类型为$\neg A \to \bot$的函数$k$变成$A$的一个证明。λ演算中没有这样的项，但编程语言中有这类操作。在Scheme中，`call/cc f`以当前延续为参数调用$f$，这个参数$k$就是剩下的计算过程。如果$f$把一个值$a$传给$k$，计算就会跳回去，继续下去，就好像`call/cc f`已经返回了$a$。Griffin指出，在具有这种操作的类型化语言中，控制运算符的类型正是经典逻辑定律。运算符`call/cc`的类型是皮尔士定律（Peirce's law）的类型$((A \to B) \to A) \to A$，Felleisen的运算符$\mathcal{C}$的类型是$\neg\neg A \to A$[@griffin1990]。

## Lean如何处理

Lean的逻辑是经典逻辑，但其类型论没有被改动去让经典证明能够计算。排中律是`Classical.em : ∀ (p : Prop), p ∨ ¬p`，它是Lean依据迪亚科内苏的论证（@prop:tac-em-from-choice），从公理`Classical.choice`结合`propext`和`Quot.sound`推出的一个定理；第12章给出了证明。RAA规则是`Classical.byContradiction : (¬p → False) → p`，Lean也是从同样的公理推出它的。这些项不能计算。公理是有类型但没有定义的常量。用到它的项在Lean归约时会卡住：`Classical.choice`没有归约步骤，正如$\operatorname{abort}$作用于一个变量时也没有归约步骤。

Lean会记录这一点。对通过`Classical.em`分情况证明皮尔士定律的证明，

```lean
theorem peirce (A B : Prop) : ((A → B) → A) → A :=
  fun h => (Classical.em A).elim id (fun na => h (fun a => absurd a na))
#print axioms peirce
```

会输出`peirce`依赖于公理`[propext, Classical.choice, Quot.sound]`，而@sec:cuho-connectives的直觉主义`syl`不依赖任何公理。

::: check chk:cuho-classical
1. 计算 $((p \to q) \vee r)^{\mathrm{N}}$。
2. 分别给出$\neg\neg\bot \to \bot$和$\neg\neg\neg p \to \neg p$的一个闭项。
3. `theorem t (p : Prop) : ¬¬(p ∨ ¬p) := fun k => k (Or.inr (fun a => k (Or.inl a)))`是否依赖于任何公理？
:::
