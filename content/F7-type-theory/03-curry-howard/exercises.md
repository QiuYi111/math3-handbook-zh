---
title: 练习
---

::: exercise exr:cuho-term-of-derivation {level=1}
用@alg:cuho-extract，把这些推导的证明项写成F2规定的文本格式，并给出每个项的类型。用`cuho -extract`检查答案。

1. `(impI 1 {(p → q) → ((p ∧ r) → (q ∧ r))} (impI 2 {(p ∧ r) → (q ∧ r)} (andI {q ∧ r} (impE {q} (hyp 1 {p → q}) (andE1 {p} (hyp 2 {p ∧ r}))) (andE2 {r} (hyp 2 {p ∧ r})))))`
2. `(impI 1 {(p ∨ q) → (q ∨ p)} (orE 2 3 {q ∨ p} (hyp 1 {p ∨ q}) (orI2 {q ∨ p} (hyp 2 {p})) (orI1 {q ∨ p} (hyp 3 {q}))))`
3. `(impI 1 {¬¬(p ∨ ¬p)} (impE {⊥} (hyp 1 {¬(p ∨ ¬p)}) (orI2 {p ∨ ¬p} (impI 2 {¬p} (impE {⊥} (hyp 1 {¬(p ∨ ¬p)}) (orI1 {p ∨ ¬p} (hyp 2 {p})))))))`
:::

::: exercise exr:cuho-derivation-of-term {level=1}
画出这些闭项的推导，并在每个假设以及消去它的规则上标上标签。

1. $\lambda x{:}p \to q \to r.\lambda y{:}q.\lambda z{:}p.x z y$
2. $\lambda f{:}p \to q.\lambda a{:}p.(\lambda g{:}p \to q.\lambda b{:}p.g b) f ((\lambda c{:}p.c) a)$

第二个项含有可归约式。找出它们在推导中造成的迂回，并给出该项的标准形。
:::

::: exercise exr:cuho-three-p {level=1}
1. 列出类型为$p \to p \to p$的所有闭标准项。忽略标签的名称，这个公式有多少个标准推导？
2. 证明类型 $(p \to p) \to p \to p$有无穷多个闭合的正常项。第二章的哪个引理列出了这些项？
:::

::: exercise exr:cuho-de-morgan {level=2}
1. 给出类型$\neg(p \vee q) \to \neg p \wedge \neg q$、$\neg p \wedge \neg q \to \neg(p \vee q)$和$\neg p \vee \neg q \to \neg(p \wedge q)$的闭合项。
2. 构造一个包含三个世界的克里普克模型，以反驳$\neg(p \wedge q) \to \neg p \vee \neg q$。用`cuho -kripke`验证该模型。
:::

::: exercise exr:cuho-remove-detour {level=2}
设$M$为项
$$ \begin{aligned} &(\lambda f{:}(p \to p) \vee q \to q \vee (p \to p).f(\operatorname{inl}_q(\lambda y{:}p.y))) \\ &\quad (\lambda s{:}(p \to p) \vee q.\operatorname{case} s \operatorname{of} \operatorname{inl} u \Rightarrow \operatorname{inr}_q u \mid \operatorname{inr} v \Rightarrow \operatorname{inl}_{p \to p} v). \end{aligned} $$

1. 给出$M$的类型，并画出它的导数。
2. 用@alg:cuho-normalize把$M$规范化为标准形。给出每个迂回的种类，以及每一步之后的推导。
3. 标准形证明了析取式的哪一边？用`cuho -normalize`检查追踪记录。
:::

::: exercise exr:cuho-search-by-hand {level=2}
手动运行@alg:cuho-inhabit，分别作用于$((p \to q) \to r) \to q \to r$和$\neg\neg(\neg\neg p \to p)$。画出两棵搜索树，写出得到的项，并与`cuho -inhabit`的输出比较。第二棵树中哪些目标失败了？为什么？
:::

::: exercise exr:cuho-kripke-refute {level=2}
为每个公式找一个反驳它的克里普克模型，并说明是哪个世界不使它成立。

1. $(p \to q) \vee (q \to p)$
2. $((p \wedge q) \to r) \to (p \to r) \vee (q \to r)$
3. $\neg\neg(p \vee q) \to \neg\neg p \vee \neg\neg q$
4. $(\neg\neg p \to p) \to p \vee \neg p$

用`cuho -kripke`检验每个模型。
:::

::: exercise exr:cuho-disjunction-use {level=2}
1. 用@prop:cuho-disjunction和真值表证明$\nvdash_{\mathrm{i}} (p \to q) \vee (q \to p)$和$\nvdash_{\mathrm{i}} \neg p \vee \neg\neg p$，尽管这两个公式都是经典永真式。
2. 同样的论证能否说明$\nvdash_{\mathrm{i}} \neg\neg p \to p$？本章中的哪种方法可以证明它？
:::

::: exercise exr:cuho-twenty {level=2 compute=true}
运行`cuho -twenty`，对二十个公式分别打印一个项或一个反模型。

1. 手动检查$(\neg q \to \neg p) \to p \to q$和$((p \to q) \to q) \to (q \to p) \to p$的反模型确实反驳它们。
2. 手动检查$\neg\neg\neg p \to \neg p$和$(\neg\neg p \to \neg\neg q) \to \neg\neg(p \to q)$中的项确实具有这些类型。
3. 五个没有项的公式都是经典永真式。对$(\neg p \to p) \to p$，用一个项或用`cuho -inhabit`证明它的双重否定是可满足的。
:::

::: exercise exr:cuho-lean-terms {level=2 lean=true}
在 Lean 中，用项而不是策略来证明这些命题。使用 `fun`，匿名构造子 `⟨_, _⟩`，以及 `.1`、`.2`、`Or.inl`、`Or.inr`、`Or.elim` 和 `absurd`。

1. `(p → q) ∧ (q → r) → p → r`
2. `p ∨ q → q ∨ p`
3. `¬(p ∨ q) → ¬p ∧ ¬q` 和 `¬p ∨ ¬q → ¬(p ∧ q)`
4. `p → ¬p → q`

使用 `#print axioms` 检查没有任何证明使用了公理。然后用 `Classical.byContradiction` 证明 `¬¬p → p`，并说明 `#print axioms` 对其的输出内容以及原因。
:::

::: lean exr:cuho-lean-terms
:::

::: exercise exr:cuho-negative-compute {level=2 compute=true}
1. 用@def:cuho-negative计算$(p \wedge \neg q)^{\mathrm{N}}$、$(\neg\neg p \to p)^{\mathrm{N}}$ 和 $(p \vee \neg p)^{\mathrm{N}}$的规范形，并用`Negative`验证。
2. @sec:cuho-classical中属于类型$(\neg\neg p \to p)^{\mathrm{N}}$的项含有一个$\operatorname{abort}$。找一个同一类型的、不含$\operatorname{abort}$的更短的闭项。
3. 为什么@alg:cuho-inhabit的搜索会先找到较长的项？
:::

::: exercise exr:cuho-stable-facts {level=2}
对公式$C$和$D$，给出这些类型的闭项。前两个是@lem:cuho-stable的证明中文中没有给出项的事实。

1. $\neg\neg(C \wedge D) \to \neg\neg C$
2. $\neg\neg(C \to D) \to C \to \neg\neg D$
3. $\neg\neg C \wedge \neg\neg D \to \neg\neg(C \wedge D)$
:::

::: exercise exr:cuho-glue {level=3}
本题用克里普克模型证明析取性质（@prop:cuho-disjunction）。

1. 设$w$是Kripke模型$K$中的一个世界，设$K_w$是具有世界$v \geq w$、顺序和映射$V$的模型$K$。证明对$K_w$中的每个世界$v$，$v \Vdash A$在$K_w$中当且仅当$v \Vdash A$在$K$中。
2. 假设$\nvdash_{\mathrm{i}} A$和$\nvdash_{\mathrm{i}} B$。取有限模型$K_1$和$K_2$，其根分别为$r_1 \nVdash A$和$r_2 \nVdash B$，包含部分1和@thm:cuho-kripke-complete。由这两个模型构造一个新模型$K$，两者无公共世界，且在两者之下有一个新的根$r$，带有$V(r) = \emptyset$。证明$K$是一个克里普克模型，并且$r \nVdash A \vee B$。
3. 由此得出$\nvdash_{\mathrm{i}} A \vee B$。
:::

::: exercise exr:cuho-unravel {level=3}
设$K = (W, \leq, V)$为一个有限的克里普克模型，且$w \in W$。设$T$为所有有限序列$(w_0, w_1, \dots, w_k)$的集合，其中$w_0 = w$和$w_0 < w_1 < \dots < w_k$属于$K$。以“是初始部分”关系对$T$进行排序，并为每个序列赋予其最后世界中的变量$V(w_k)$。

1. 证明$T$是一个有限的克里普克模型，其序关系构成一棵以$(w)$为根的树。
2. 证明：一个序列在$T$中迫使$A$，当且仅当它的最后一个世界在$K$中迫使$A$。
3. 由此得出：如果一个公式有有限反模型，那么它有一个序关系为有限树的反模型。
:::

::: exercise exr:cuho-glivenko {level=3}
1. 设$w$是克里普克模型的一个极大世界：没有其他世界在它之上。证明$w \Vdash A$当且仅当$A$在 F2 的赋值$V(w)$下为真。
2. 证明：在有限克里普克模型中，每个世界的上方都有一个极大世界。
3. 证明格利文科定理：若$A$是经典重言式，则$\vdash_{\mathrm{i}} \neg\neg A$。利用第2部分及@thm:cuho-kripke-complete。
4. 对于$A = \neg\neg p \to p$和$A = p \vee \neg p$，将格利文科定理的公式$\neg\neg A$与@prop:cuho-double-negation的翻译$A^{\mathrm{N}}$进行比较。
:::

::: exercise exr:cuho-linear {level=3}
1. 证明在每一个顺序为线性的克里普克模型的每个世界中，$(p \to q) \vee (q \to p)$都必然成立。
2. 称一个 Kripke 模型是有向的，如果世界$w$上方的任意两个世界之上都有共同的世界。证明：在有向模型的每个世界中，$\neg p \vee \neg\neg p$都被迫成立。
3. @fig:cuho-kripke中的哪些模型是线性的，哪些是定向的？
:::

::: exercise exr:cuho-howard1980 {level=4 source=howard1980}
霍华德将这种对应关系扩展到了一阶逻辑。在证明项中增加对个体变量 $\lambda x.M$ 的抽象 $x$，对语言中项 $t$ 的应用 $M t$，以及对对 $\langle t, M \rangle$ 和 $\operatorname{let} \langle x, y \rangle = M \operatorname{in} N$ 的构造。

1. 为这些项写出符合 F2 规则的 typing 规则，适用于 $\forall$ 和 $\exists$（@def:fnd-forall-rules、@def:fnd-exists-rules），并满足 @def:fnd-eigenvariable中的特征变量条件。
2. 给出类型$\forall$和$\exists$的偏移及其约简，证明约简保持类型。
3. 在$M t$的规则中，项的类型取决于项$t$。这说明一阶逻辑的类型与第7章所述的依赖类型之间存在关联。
:::

::: exercise exr:cuho-statman1979 {level=4 source=statman1979}
本题说明，$\to$的可满足性问题属于PSPACE-hard。Statman的证明将量化布尔公式编码化；此处的归约是同类但更简单的形式。设$\Phi$为一个闭合的量化布尔公式，其中每个变量仅被绑定一次，且$\neg$仅出现在变量前面。对于每个变量$p$，取两个原子$t_p$和$f_p$，对于每个子公式$\varphi$的出现，取一个原子$a_\varphi$。令$\Gamma$包含这些公式：

1. $t_p \to a_\varphi$如果$\varphi$是$p$，且$f_p \to a_\varphi$如果$\varphi$是$\neg p$；
2. $a_\psi \to a_\chi \to a_\varphi$若$\varphi = \psi \wedge \chi$，且$a_\psi \to a_\varphi$和$a_\chi \to a_\varphi$若$\varphi = \psi \vee \chi$；
3. $(t_p \to a_\psi) \to (f_p \to a_\psi) \to a_\varphi$若 $\varphi = \forall p.\psi$；
4. $(t_p \to a_\psi) \to a_\varphi$ 和 $(f_p \to a_\psi) \to a_\varphi$ 如果 $\varphi = \exists p.\psi$。

证明 $\Phi$ 成立当且仅当 $\Gamma \vdash_{\mathrm{i}} a_\Phi$。使用关于 $\varphi$ 的归纳法以及正常项的结构（@lem:cuho-normal-shape），并构造一个集合 $\Delta$，该集合对每个位于 $\varphi$ 之上的绑定变量包含 $t_p$ 或 $f_p$。由此可得出该问题属于 PSPACE-hard 类，因为量化布尔公式的真值问题是 PSPACE-完全的。
:::
