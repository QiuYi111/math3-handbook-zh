---
title: 合取、析取与假
---

本节为对应关系添加其他连接词。Lean 使用与 F4 相同的名称表示相同术语。

## 规则作为项构造子

F2的规则（@def:pnd-rule）就是@fig:pnd-rule-chart中的规则，乘积与和的类型规则就是@sec:stlc-rules中的规则。如果记$A \wedge B$为$A \times B$，记$A \vee B$为$A + B$，那么每条逻辑规则都是（省略项之后）的一条类型规则：

| F2的规则 | 结论的项 | 前提给出 |
| --- | --- | --- |
| $A$的假设，标签为$n$ | $x_n$ | |
| ${\to}\mathrm{I}^{n}$ | $\lambda x_n{:}A.M$ | $M : B$ |
| ${\to}\mathrm{E}$ | $M N$ | $M : A \to B$, $N : A$ |
| ${\wedge}\mathrm{I}$ | $\langle M, N \rangle$ | $M : A$, $N : B$ |
| ${\wedge}\mathrm{E}$（左） | $\operatorname{fst} M$ | $M : A \wedge B$ |
| ${\wedge}\mathrm{E}$（右） | $\operatorname{snd} M$ | $M : A \wedge B$ |
| ${\vee}\mathrm{I}$（左） | $\operatorname{inl}_B M$ | $M : A$ |
| ${\vee}\mathrm{I}$（右） | $\operatorname{inr}_A M$ | $M : B$ |
| ${\vee}\mathrm{E}^{m,n}$ | $\operatorname{case} M \operatorname{of} \operatorname{inl} x_m \Rightarrow N_1 \mid \operatorname{inr} x_n \Rightarrow N_2$ | $M : A \vee B$, $N_1 : C$, $N_2 : C$ |
| ${\bot}\mathrm{E}$ | $\operatorname{abort}_A M$ | $M : \bot$ |
| RAA | 无 | |

规则${\vee}\mathrm{E}$消去两组假设。在第一个$C$的推导中，它消去$A$中的假设，标号为$m$；在第二个的推导中，消去$B$中的假设，标号为$n$。case 项以同样方式约束两个变量：$x_m$在$N_1$中，$x_n$在$N_2$中。

类型$\bot$没有自己特有的项形成规则，也没有产生它的归约。它是空类型。项$\operatorname{abort}_A M$表明，对$\bot$的证明$M$可以变成一个对任意公式$A$的证明。因为$\bot$没有闭合项（如@sec:cuho-normalization所证），所以这在空上下文中永远不会发生。

RAA没有项形成规则。简单类型演算中没有任何项具有类型$\neg\neg p \to p$，@sec:cuho-inhabitation和@sec:cuho-kripke以两种方法证明了这一点。

## 证明中的各种情形

@prop:cuho-proof-to-term在@sec:cuho-correspondence中的证明已经给出了蕴含的情形。新的情形依照表格进行，我们给出其中两种。

如果$D$以${\vee}\mathrm{E}^{m,n}$结尾，那么由归纳假设，前提推导$D_0$的$A \vee B$、$D_1$的$C$和$D_2$的$C$，得到项$M$、$N_1$和$N_2$。$D_1$中标签为$m$的开放假设具有公式$A$，因此在上下文$\Delta, x_m : A$中可判定$N_1$的类型，同理在$\Delta, x_n : B$中可判定$N_2$的类型。弱化规则和case的类型规则给出$\Delta \vdash \operatorname{case} M \operatorname{of} \operatorname{inl} x_m \Rightarrow N_1 \mid \operatorname{inr} x_n \Rightarrow N_2 : C$。反方向上，一个case项变成规则${\vee}\mathrm{E}$，并带有其两个绑定变量的标签。

如果$D$以${\bot}\mathrm{E}$结尾，结论为$A$，那么前提推导$\bot$得到$\Delta \vdash M : \bot$，而项的规则${\bot}\mathrm{E}$给出$\Delta \vdash \operatorname{abort}_A M : A$。${\wedge}\mathrm{I}$、${\wedge}\mathrm{E}$和${\vee}\mathrm{I}$三种情形都不作消去，处理方式与${\to}\mathrm{E}$的情形相同。因此，@prop:cuho-proof-to-term和@thm:cuho-curry-howard对所有联结词都成立。

## 三个提取

F2包把规则写为`andI`、`andE1`、`andE2`、`orI1`、`orI2`、`orE`和`botE`，`Extract`对每条规则各有一个分支。下面是用这种格式写出的三个推导，以及`Extract`给出的项：

```text
(impI 1 {(p ∨ q) → (q ∨ p)} (orE 2 3 {q ∨ p} (hyp 1 {p ∨ q})
  (orI2 {q ∨ p} (hyp 2 {p})) (orI1 {q ∨ p} (hyp 3 {q}))))
λx1:p ∨ q.case x1 of inl x2 ⇒ inr[q] x2 | inr x3 ⇒ inl[p] x3 : p ∨ q → q ∨ p

(impI 1 {((p → q) ∧ (q → r)) → (p → r)} (impI 2 {p → r} (impE {r}
  (andE2 {q → r} (hyp 1 {(p → q) ∧ (q → r)}))
  (impE {q} (andE1 {p → q} (hyp 1 {(p → q) ∧ (q → r)})) (hyp 2 {p})))))
λx1:(p → q) ∧ (q → r).λx2:p.snd x1 (fst x1 x2) : (p → q) ∧ (q → r) → p → r

(impI 1 {p → (¬p → q)} (impI 2 {¬p → q} (botE {q} (impE {⊥} (hyp 2 {¬p}) (hyp 1 {p})))))
λx1:p.λx2:¬p.abort[q] (x2 x1) : p → ¬p → q
```

第一个是第2章中关于和的交换规则，其中用${\vee}\mathrm{E}$的标签$2$和$3$作为绑定变量的名称。第二个读作：给定一对$x_1$，即对$p \to q$的证明和对$q \to r$的证明，再给定对$x_2$的证明$p$，把前半部分应用于$x_2$，再把后半部分应用于结果。第三个是F2的“假推出任意命题”规则作为项的写法：$x_2$应用于$x_1$是$\bot$的证明，abort使它成为$q$的证明。

## Lean 中的相同项

F4把命题读作类型（@def:typ-propositions-as-types），并把每个证明存为项（@def:tac-proof-term）。在Lean中，`A ∧ B`是结构`And A B`，其构造子为`And.intro`，投影为`And.left`和`And.right`，写作`h.1`和`h.2`。析取`A ∨ B`是`Or A B`，其构造子为`Or.inl`和`Or.inr`，消去子为`Or.elim`。命题`False`没有构造子，有消去子`False.elim`，而`¬A`定义为`A → False`。以下命令

```lean
#check @And.intro
#check @Or.elim
#check @False.elim
#check @absurd
```

打印这些项构造子的类型：

```text
@And.intro : ∀ {a b : Prop}, a → b → a ∧ b
@Or.elim : ∀ {a b c : Prop}, a ∨ b → (a → c) → (b → c) → c
@False.elim : {C : Sort u_1} → False → C
@absurd : {a : Prop} → {b : Sort u_1} → a → ¬a → b
```

`Or.elim h f g`是带两个分支的case项，两个分支以函数形式给出；`absurd a na`是第三次提取中的项$\operatorname{abort}_B(na\,a)$。上述三个项，以及来自@sec:cuho-bhk的项$\neg\neg(A \vee \neg A)$，都是Lean项，名称如下：

```lean
variable (A B C : Prop)
example : A ∨ B → B ∨ A := fun h => h.elim (fun a => Or.inr a) (fun b => Or.inl b)
example : (A → B) ∧ (B → C) → A → C := fun h a => h.2 (h.1 a)
example : A → ¬A → B := fun a na => absurd a na
example : ¬¬(A ∨ ¬A) := fun k => k (Or.inr (fun a => k (Or.inl a)))
```

Lean会检查它们中的每一个。它不需要在绑定变量上标注类型，类型取自冒号后面的类型；`Or.inl`和`Or.inr`上也不需要标注类型，因为缺失的那一半和式是从预期类型中取得的。

类型`And`、`Or`和`False`不是Lean的内置类型。它们是归纳类型，用第8章的方法在库中定义，它们的消去子是那一章的递归子。定理会保存它的项，`#print`展示了这一点。对于`theorem syl : (A → B) → (B → C) → A → C := fun f g a => g (f a)`，`#print syl`给出`fun A B C f g a => g (f a)`，而`#print axioms syl`说明它不依赖任何公理。

::: check chk:cuho-connectives
1. 给出推导`(impI 1 {(p ∧ q) → p} (andE1 {p} (hyp 1 {p ∧ q})))`的证明项。
2. 给出一个类型为$(p \vee q \to r) \to (p \to r) \wedge (q \to r)$的闭项。
3. 在Lean中，对于左边的${\vee}\mathrm{I}$你会用`h.1`、`Or.inl`、`False.elim`中的哪一个，对于${\bot}\mathrm{E}$又用哪一个？
:::
