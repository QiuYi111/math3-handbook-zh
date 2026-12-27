---
title: 答案与解法
---

## 自我检测

::: answer chk:cuho-correspondence
1. $\lambda x_1{:}p.\lambda x_2{:}q.x_1$的类型是$p \to q \to p$。
2. 没有推导过程。在$f(f x)$中，规则${\to}\mathrm{E}$给出$f x$的类型$q$，但外层的$f$需要一个类型为$p$的参数。程序提示`(→E) f needs p, but f x has type q`。
3. 三个项：$\lambda x{:}p.\lambda y{:}p.\lambda z{:}p.x$，以及以$y$或$z$为体的同样形式。一个没有这种类型红项的闭项，是围绕一个类型为$p$的变量的三个$\lambda$，因为没有类型为$p$的变量可以被应用。推导也有三个：三个${\to}\mathrm{I}$规则位于一个假设$p$之上，三个规则中的一个消去该假设。
:::

::: answer chk:cuho-connectives
1. $\lambda x_1{:}p \wedge q.\operatorname{fst} x_1$.
2. $\lambda h{:}p \vee q \to r.\langle \lambda x{:}p.h(\operatorname{inl}_q x), \lambda y{:}q.h(\operatorname{inr}_p y) \rangle$.
3. `Or.inl`对应左边的${\vee}\mathrm{I}$，`False.elim`对应${\bot}\mathrm{E}$。项`h.1`是左边${\wedge}\mathrm{E}$的项。
:::

::: answer chk:cuho-normalization
1. 这是一种类型为$\bot$的迂回：消去$\operatorname{snd}$的主部分是中止。它的约简是$\operatorname{abort}_q f$。
2. 三步。类型为$\to$的步骤得到$\lambda a{:}p.\lambda b{:}q.\langle \operatorname{snd} \langle a, b \rangle, \operatorname{fst} \langle a, b \rangle \rangle$，两个类型为$\wedge$的步骤得到范式$\lambda a{:}p.\lambda b{:}q.\langle b, a \rangle$。
3. 两个项都是正规的。在每个项中，唯一的消去是分情况讨论，其大前提是变量$x$，而不是引入、中止或分情况讨论。
:::

::: answer chk:cuho-inhabitation
1. 目标$(p \to q \to r) \to q \to p \to r$给出三个$\lambda$，分别绑定$x_1 : p \to q \to r$、$x_2 : q$和$x_3 : p$。对于目标$r$，只有$x_1$有一条到达$r$的路径，这条路径要求类型为$p$和$q$的参数，它们分别是$x_3$和$x_2$。这个项是$\lambda x_1{:}p \to q \to r.\lambda x_2{:}q.\lambda x_3{:}p.x_1 x_3 x_2$。
2. 共有四条路径。空路径终止于$p \wedge (q \to r)$，路径$\operatorname{fst}$终止于$p$，路径$\operatorname{snd}$终止于$q \to r$，先走路径$\operatorname{snd}$再应用一次则终止于$r$。只有最后一条需要一个类型为$q$的参数。
3. 目标是变量$q$。$(p \to q) \to p$的路径终止于$(p \to q) \to p$和$p$，$p$的路径终止于$p$。没有路径终止于$q$或$\bot$，所以@alg:cuho-inhabit的第 5 步什么也找不到。
:::

::: answer chk:cuho-kripke
1. 没有世界之力$\neg p$，因为$w_1$之力$p$且超越两个世界。因此，两个世界施加$\neg\neg p$之力，且两者皆施加$p \to \neg\neg p$之力。
2. 取$w_0 \leq w_1$，其中$V(w_0) = \{p\}$，$V(w_1) = \{p, q\}$。没有世界强制$\neg q$，因为$w_1$强制$q$，所以两个世界都强制$\neg q \to \neg p$。但$w_0$强制$p$而不强制$q$，所以$w_0 \nVdash p \to q$。因此$w_0$不强制这个公式。
3. 在只有一个世界的模型中，强制就是世界赋值下的真，而经典重言式在每个赋值下都为真。
:::

::: answer chk:cuho-classical
1. $\neg(\neg(\neg\neg p \to \neg\neg q) \wedge \neg\neg\neg r)$.
2. $\lambda k{:}\neg\neg\bot.k(\lambda x{:}\bot.x)$ 和 $\lambda k{:}\neg\neg\neg p.\lambda c{:}p.k(\lambda j{:}\neg p.j c)$。
3. 不是。`#print axioms t`显示`t`不依赖任何公理。这个项就是@sec:cuho-bhk中的项，只是使用了 Lean 中的名称。
:::

## 练习题

::: solution exr:cuho-term-of-derivation
1. $\lambda x_1{:}p \to q.\lambda x_2{:}p \wedge r.\langle x_1(\operatorname{fst} x_2), \operatorname{snd} x_2 \rangle$的类型是$(p \to q) \to p \wedge r \to q \wedge r$。
2. $\lambda x_1{:}p \vee q.\operatorname{case} x_1 \operatorname{of} \operatorname{inl} x_2 \Rightarrow \operatorname{inr}_q x_2 \mid \operatorname{inr} x_3 \Rightarrow \operatorname{inl}_p x_3$的类型是$p \vee q \to q \vee p$。
3. $\lambda x_1{:}\neg(p \vee \neg p).x_1(\operatorname{inr}_p(\lambda x_2{:}p.x_1(\operatorname{inl}_{\neg p} x_2)))$的类型是$\neg\neg(p \vee \neg p)$。
:::

::: solution exr:cuho-derivation-of-term
`cuho -derive`输出推导，每条规则名后写它的结论，前提再缩进一级：

```text
→I 1  (p → q → r) → q → p → r
  →I 2  q → p → r
    →I 3  p → r
      →E  r
        →E  q → r
          [1]  p → q → r
          [3]  p
        [2]  q
```

```text
→I 1  (p → q) → p → q
  →I 2  p → q
    →E  q
      →E  p → q
        →I 3  (p → q) → p → q
          →I 4  p → q
            →E  q
              [3]  p → q
              [4]  p
        [1]  p → q
      →E  p
        →I 5  p → p
          [5]  p
        [2]  p
```

第二个推导有两个迂回，每个红项一个。规则${\to}\mathrm{I}^{3}$是上层${\to}\mathrm{E}$的大前提，结论为$p \to q$；${\to}\mathrm{I}^{5}$是${\to}\mathrm{E}$的大前提，结论为$p$。`cuho -normalize`去掉第一个迂回，得到新的迂回$(\lambda b{:}p.f b)((\lambda c{:}p.c) a)$，整个过程共需三步类型为$\to$的步骤。范式是$\lambda f{:}p \to q.\lambda a{:}p.f a$。
:::

::: solution exr:cuho-three-p
1. $\lambda x{:}p.\lambda y{:}p.x$和$\lambda x{:}p.\lambda y{:}p.y$。如@chk:cuho-correspondence所示，这种类型的闭正规项是围绕一个变量的两个$\lambda$。所以有两条正规推导：假设$p$被下面的规则${\to}\mathrm{I}$消去，或被上面的规则消去。
2. 项$\lambda f{:}p \to p.\lambda x{:}p.f^n x$（其中$f$应用$n$次）和$\lambda f{:}p \to p.f$都是闭的、正规的，且彼此不同。由@lem:stlc-closed-normal，把基类型$o$换为$p$，这些就是该类型的全部闭正规项。所以$(p \to p) \to p \to p$有无穷多个正规证明，每个丘奇数对应一个。
:::

::: solution exr:cuho-de-morgan
1. 这三个项是
$$ \lambda k{:}\neg(p \vee q).\langle \lambda x{:}p.k(\operatorname{inl}_q x), \lambda y{:}q.k(\operatorname{inr}_p y) \rangle, $$
$$ \lambda h{:}\neg p \wedge \neg q.\lambda d{:}p \vee q.\operatorname{case} d \operatorname{of} \operatorname{inl} x \Rightarrow \operatorname{fst} h\,x \mid \operatorname{inr} y \Rightarrow \operatorname{snd} h\,y, $$
$$ \lambda d{:}\neg p \vee \neg q.\lambda c{:}p \wedge q.\operatorname{case} d \operatorname{of} \operatorname{inl} x \Rightarrow x(\operatorname{fst} c) \mid \operatorname{inr} y \Rightarrow y(\operatorname{snd} c). $$
2. 取根世界$w_0$，其中$V(w_0) = \emptyset$，其上方有两个世界$w_1$和$w_2$，其中$V(w_1) = \{p\}$，$V(w_2) = \{q\}$。没有世界强制$p \wedge q$，所以每个世界都强制$\neg(p \wedge q)$。世界$w_0$不强制$\neg p$，因为$w_1$；也不强制$\neg q$，因为$w_2$。所以$w_0 \nVdash \neg p \vee \neg q$，且$w_0$不强制这个蕴含。`cuho -kripke`输出这个模型。
:::

::: solution exr:cuho-remove-detour
1. $M$具有类型$q \vee (p \to p)$。`cuho -derive`打印了推导过程：

```text
→E  q ∨ (p → p)
  →I 1  ((p → p) ∨ q → q ∨ (p → p)) → q ∨ (p → p)
    →E  q ∨ (p → p)
      [1]  (p → p) ∨ q → q ∨ (p → p)
      ∨I1  (p → p) ∨ q
        →I 2  p → p
          [2]  p
  →I 3  (p → p) ∨ q → q ∨ (p → p)
    ∨E 4,5  q ∨ (p → p)
      [3]  (p → p) ∨ q
      ∨I2  q ∨ (p → p)
        [4]  p → p
      ∨I1  q ∨ (p → p)
        [5]  q
```

2. 迹有三步：

```text
0  → detour   (λf:(p → p) ∨ q → q ∨ (p → p).f (inl[q] (λy:p.y))) (λs:(p → p) ∨ q.case s of inl u ⇒ inr[q] u | inr v ⇒ inl[p → p] v)
1  → detour   (λs:(p → p) ∨ q.case s of inl u ⇒ inr[q] u | inr v ⇒ inl[p → p] v) (inl[q] (λy:p.y))
2  ∨ detour   case inl[q] (λy:p.y) of inl u ⇒ inr[q] u | inr v ⇒ inl[p → p] v
3  normal     inr[q] (λy:p.y)
```

第一步把函数的推导，即下面的${\to}\mathrm{I}^{3}$，放到假设$[1]$的位置。第二步把$(p \to p) \vee q$的推导${\vee}\mathrm{I1}$放到假设$[3]$的位置，此时规则${\vee}\mathrm{E}$的大前提是一个引入。第三步取左支，把$p \to p$的推导放到$[4]$的位置。正规推导是：假设$[2]$$p$，其下是${\to}\mathrm{I}^{2}$，结论为$p \to p$，再其下是${\vee}\mathrm{I2}$，结论为$q \vee (p \to p)$。
3. 范式$\operatorname{inr}_q(\lambda y{:}p.y)$证明了右边：$p \to p$。
:::

::: solution exr:cuho-search-by-hand
`cuho -inhabit` 的树是：

```text
⊢ ((p → q) → r) → q → r   λx1
  (p → q) → r ⊢ q → r   λx2
    (p → q) → r, q ⊢ r   try x1: x1 (λx3:p.x2)
      (p → q) → r, q ⊢ p → q   λx3
        (p → q) → r, p, q ⊢ q   try x2: x2
term: λx1:(p → q) → r.λx2:q.x1 (λx3:p.x2)
```

```text
⊢ ¬¬(¬¬p → p)   λx1
  ¬(¬¬p → p) ⊢ ⊥   try x1: x1 (λx2:¬¬p.abort[p] (x2 (λx3:p.x1 (λx4:¬¬p.x3))))
    ¬(¬¬p → p) ⊢ ¬¬p → p   λx2
      ¬(¬¬p → p), ¬¬p ⊢ p   try x2: abort[p] (x2 (λx3:p.x1 (λx4:¬¬p.x3)))
        ¬(¬¬p → p), ¬¬p ⊢ ¬p   λx3
          p, ¬(¬¬p → p), ¬¬p ⊢ ⊥   try x2, then x1: x1 (λx4:¬¬p.x3)
            p, ¬(¬¬p → p), ¬¬p ⊢ ¬p   λx4: fail
              p, ¬(¬¬p → p), ¬¬p ⊢ ⊥   repeats a goal above: fail
            p, ¬(¬¬p → p), ¬¬p ⊢ ¬¬p → p   λx4
              p, ¬(¬¬p → p), ¬¬p ⊢ p   try x4, then x3: x3
                p, ¬(¬¬p → p), ¬¬p ⊢ ¬p   λx5: fail
                  p, ¬(¬¬p → p), ¬¬p ⊢ ⊥   repeats a goal above: fail
term: λx1:¬(¬¬p → p).x1 (λx2:¬¬p.abort[p] (x2 (λx3:p.x1 (λx4:¬¬p.x3))))
```

在第二棵树中，目标$p, \neg(\neg\neg p \to p), \neg\neg p \vdash \bot$由$x_1$满足。搜索先尝试$x_2 : \neg\neg p$，它要求$\neg p$。这个目标给出类型为$p$的$\lambda$，而由于$p$已在集合中，新目标与上面的目标相同，所以在第 2 步失败。同样的情况也出现在更下面：搜索尝试用$x_4 : \neg\neg p$满足目标$p$，并进而要求$\neg p$。这些是仅有的失败。这个项读作：设$x_1$反驳$\neg\neg p \to p$。$p$的一个证明$x_3$给出$\neg\neg p \to p$的证明$\lambda x_4.x_3$，这与$x_1$矛盾；所以$\neg p$成立。然后由$x_2 : \neg\neg p$得到$\bot$，再用中止得到$p$。这就证明了$\neg\neg p \to p$，又与$x_1$矛盾。
:::

::: solution exr:cuho-kripke-refute
前三个中，取根世界$w_0$，其中$V(w_0) = \emptyset$，其上方有两个世界：$w_1$其中$V(w_1) = \{p\}$，$w_2$其中$V(w_2) = \{q\}$。在每种情况下，$w_0$都不强制该公式。

1. $w_0 \nVdash p \to q$，因为$w_1$强制$p$而不强制$q$；又$w_0 \nVdash q \to p$，因为$w_2$。
2. 没有世界强制$p \wedge q$，所以每个世界都强制$(p \wedge q) \to r$。如同第 1 部分，$w_0 \nVdash p \to r$因为$w_1$，$w_0 \nVdash q \to r$因为$w_2$。
3. 每个世界上方都有$w_1$或$w_2$，所以没有世界强制$\neg(p \vee q)$，且$w_0 \Vdash \neg\neg(p \vee q)$。但$w_2 \Vdash \neg p$，所以$w_0 \nVdash \neg\neg p$；$w_1 \Vdash \neg q$，所以$w_0 \nVdash \neg\neg q$。
4. 取$w_0$，其上方有两个世界：$w_1$其中$V(w_1) = \{p\}$，$w_2$其中$V(w_2) = \emptyset$。世界$w_2$强制$\neg p$，所以$w_0$和$w_2$都不强制$\neg\neg p$；唯一强制$\neg\neg p$的世界是$w_1$，它强制$p$。所以$w_0 \Vdash \neg\neg p \to p$。但$w_0 \nVdash p$，且$w_0 \nVdash \neg p$因为$w_1$。

`cuho -kripke`打印这些模型。
:::

::: solution exr:cuho-disjunction-use
1. 若$\vdash_{\mathrm{i}} (p \to q) \vee (q \to p)$，则根据@prop:cuho-disjunction，有$\vdash_{\mathrm{i}} p \to q$或$\vdash_{\mathrm{i}} q \to p$。直觉主义推导也是经典推导，所以二者之一会是重言式。但$p \to q$在$p$为真而$q$为假时为假，$q \to p$在另一种情况下为假。同样，$\neg p$在$p$为真时为假，$\neg\neg p$在$p$为假时为假，所以$\nvdash_{\mathrm{i}} \neg p \vee \neg\neg p$。
2. 不是。这个公式不是析取式，所以析取性质对它没有说明。皮尔士定律和$\neg\neg p \to p$需要对@sec:cuho-inhabitation做搜索，或者需要克里普克模型，例如@sec:cuho-kripke中两个世界的模型。
:::

::: solution exr:cuho-twenty
1. $(\neg q \to \neg p) \to p \to q$的模型是@chk:cuho-kripke第二部分的模型。$((p \to q) \to q) \to (q \to p) \to p$的模型包含$w_0 \leq w_1$，以及$V(w_0) = \emptyset$和$V(w_1) = \{p\}$。没有世界使$q$成立，因此两个世界都使$q \to p$成立。没有世界使$p \to q$成立，因为$w_1$使$p$成立而不使$q$成立，所以两个世界都使$(p \to q) \to q$成立。但$w_0 \nVdash p$。
2. 在$\lambda x_1{:}\neg\neg\neg p.\lambda x_2{:}p.x_1(\lambda x_3{:}\neg p.x_3 x_2)$中，应用$x_3 x_2$的类型是$\bot$，所以$\lambda x_3{:}\neg p.x_3 x_2 : \neg\neg p$，而它的$x_1$的类型是$\bot$。两个$\lambda$给出$\neg\neg\neg p \to \neg p$。在项中
$$ \lambda x_1{:}\neg\neg p \to \neg\neg q.\lambda x_2{:}\neg(p \to q).x_2(\lambda x_3{:}p.\operatorname{abort}_q(x_1(\lambda x_4{:}\neg p.x_4 x_3)(\lambda x_4{:}q.x_2(\lambda x_5{:}p.x_4)))), $$
项$\lambda x_4{:}\neg p.x_4 x_3$的类型是$\neg\neg p$，因此它的$x_1$具有类型$\neg\neg q$。项$\lambda x_5{:}p.x_4$的类型是$p \to q$，所以$\lambda x_4{:}q.x_2(\lambda x_5{:}p.x_4)$具有类型$\neg q$。把这两个项相应用，得到类型$\bot$；中止操作给出$q$，而$\lambda x_3$给出$p \to q$，再把$x_2$应用到它上面。
3. `cuho -inhabit`找出
$$ \lambda x_1{:}\neg((\neg p \to p) \to p).x_1(\lambda x_2{:}\neg p \to p.x_2(\lambda x_3{:}p.x_1(\lambda x_4{:}\neg p \to p.x_3))). $$
在$x_1$（即$(\neg p \to p) \to p$被驳斥）这一假设下，一个证明$x_3$给出了$p$的证明，从而得到该公式的证明$\lambda x_4.x_3$，于是产生矛盾；所以$\neg p$成立，而$x_2$把它转化为$p$。
:::

::: solution exr:cuho-lean-terms
```lean
theorem syl' (p q r : Prop) : (p → q) ∧ (q → r) → p → r := fun h a => h.2 (h.1 a)
theorem orSwap (p q : Prop) : p ∨ q → q ∨ p := fun h => h.elim Or.inr Or.inl
theorem deMorgan1 (p q : Prop) : ¬(p ∨ q) → ¬p ∧ ¬q :=
  fun k => ⟨fun a => k (Or.inl a), fun b => k (Or.inr b)⟩
theorem deMorgan2 (p q : Prop) : ¬p ∨ ¬q → ¬(p ∧ q) :=
  fun d c => d.elim (fun n => n c.1) (fun n => n c.2)
theorem efq (p q : Prop) : p → ¬p → q := fun a n => absurd a n
theorem dne (p : Prop) : ¬¬p → p := fun h => Classical.byContradiction h
#print axioms syl'
#print axioms orSwap
#print axioms deMorgan1
#print axioms deMorgan2
#print axioms efq
#print axioms dne
```

`#print axioms`打印出的信息表明，前五个命题不依赖任何公理。对`dne`，它打印出`[propext, Classical.choice, Quot.sound]`。`Classical.byContradiction`的证明使用了排中律，而 Lean 从`Classical.choice`推出排中律，正如@sec:cuho-classical所说。总还需要某条公理：类型$\neg\neg p \to p$在本章的 λ 演算中没有闭合项，搜索和两个世界模型都说明了这一点。
:::

::: solution exr:cuho-negative-compute
1. $(p \wedge \neg q)^{\mathrm{N}} = \neg\neg p \wedge \neg\neg\neg q$，$(\neg\neg p \to p)^{\mathrm{N}} = \neg\neg\neg\neg p \to \neg\neg p$和$(p \vee \neg p)^{\mathrm{N}} = \neg(\neg\neg\neg p \wedge \neg\neg\neg\neg p)$。
2. $\lambda x_1{:}\neg\neg\neg\neg p.\lambda x_2{:}\neg p.x_1(\lambda x_3{:}\neg\neg p.x_3 x_2)$。这里$x_3 x_2 : \bot$，因此$x_1$的参数具有类型$\neg\neg\neg p$。
3. 经过两个$\lambda$之后，目标是$\bot$，此时有$x_1 : \neg\neg\neg\neg p$和$x_2 : \neg p$。搜索先尝试最新的变量；$x_2$有一条通往$\bot$的路径，该路径要求$p$。对目标$p$，$x_2$和$x_1$的路径都终止于$\bot$，所以搜索尝试中止，先试$x_2$。$x_2$的路径再次要求$p$，这是重复的目标，因此失败。$x_1$的路径要求$\neg\neg\neg p$，搜索在此成功：它构造$\lambda x_3$，应用$x_3$，该应用要求$\neg p$，于是构造$\lambda x_4$。在目标$\bot$且上下文为$x_4 : p$时，它先试$x_3 : \neg\neg p$，因目标重复而失败，然后试$x_2$，参数为$x_4$。该术语是$\lambda x_1{:}\neg\neg\neg\neg p.\lambda x_2{:}\neg p.x_2(\operatorname{abort}_p(x_1(\lambda x_3{:}\neg\neg p.x_3(\lambda x_4{:}p.x_2 x_4))))$。搜索返回它找到的第一个项，因此从不为目标$\bot$尝试$x_1$。
:::

::: solution exr:cuho-stable-facts
1. $\lambda k{:}\neg\neg(C \wedge D).\lambda n{:}\neg C.k(\lambda x{:}C \wedge D.n(\operatorname{fst} x))$.
2. $\lambda k{:}\neg\neg(C \to D).\lambda c{:}C.\lambda n{:}\neg D.k(\lambda f{:}C \to D.n(f c))$.
3. $\lambda h{:}\neg\neg C \wedge \neg\neg D.\lambda n{:}\neg(C \wedge D).\operatorname{fst} h(\lambda c{:}C.\operatorname{snd} h(\lambda d{:}D.n \langle c, d \rangle))$.

在每个项中，最内层的应用具有类型$\bot$。对$C = p$和$D = q$，`TypeOf`检查这三个项。
:::

::: solution exr:cuho-glue
1. 对$A$进行归纳。变量的情况、$\bot$、$\wedge$和$\vee$仅考察世界$v$，或由归纳假设推出。对于$A \to B$，世界$u \geq v$属于$K$的所有世界均在$K_w$中，因为$u \geq v \geq w$，且它们是$K_w$的世界$u \geq v$。因此，$\to$的子句在两个模型中提出相同的问题，归纳假设给出$A$和$B$相同的答案。
2. 由@thm:cuho-kripke-complete可知，存在一个有限模型，其中有世界$w_1 \nVdash A$；并且由第1部分可知，模型$K_{w_1}$是有限的，有根$w_1$，且其中有$w_1 \nVdash A$。这就是$K_1$，而$K_2$也以同样方式得出。设$K$以$K_1$、$K_2$和$r$的世界为世界集，以$K_1$和$K_2$的序为序，并对每个世界$u$取$r \leq u$。这是一个偏序，而且$V$是单调的，因为$V(r)$为空。在$K$中位于$r_1$之上的世界正是$K_1$中的那些，因此由第1部分可知，$r_1 \nVdash A$在$K$中成立。若$r \Vdash A$，则由@lem:cuho-persistence得$r_1 \Vdash A$，这是假的。所以$r \nVdash A$；同理$r \nVdash B$，因而$r \nVdash A \vee B$。
3. 由@prop:cuho-kripke-sound可知，每个模型中的每个世界都迫使一个可导出公式成立。所以$\nvdash_{\mathrm{i}} A \vee B$。这证明了@prop:cuho-disjunction：若$\vdash_{\mathrm{i}} A \vee B$，则$\vdash_{\mathrm{i}} A$或$\vdash_{\mathrm{i}} B$。
:::

::: solution exr:cuho-unravel
1. $T$中的一个序列是互不相同世界构成的链$w_0 < \dots < w_k$，所以$k < |W|$，并且$T$是有限的。"是初始部分"这一关系是偏序。一个序列下方的序列是它的初始部分；这些初始部分构成一个链，而$(w)$是每个序列的初始部分，所以这个序构成一棵树，根为$(w)$。若$s$是$s'$的初始部分，则$s$的最后一个世界是$\leq$$s'$的最后一个世界，因此$V$映射$T$是单调的。
2. 对$A$进行归纳。设$s$的最后一个世界为$u$。除$\to$外的情形都是直接的。设$u \Vdash A \to B$在$K$中，并设$s' \geq s$在$T$中迫使$A$成立。$s'$的最后一个世界$u'$是$\geq u$，由归纳假设它迫使$A$成立，所以它迫使$B$，且$s' \Vdash B$成立。反之，设$s \Vdash A \to B$在$T$中，并设$v \geq u$在$K$中迫使$A$成立。若$v = u$，取$s' = s$；否则$u < v$，而$s'$是$s$再接$v$。两种情形下都有$s' \geq s$，并且由归纳假设$s'$迫使$A$成立，所以$s' \Vdash B$且$v \Vdash B$。
3. 若$w \nVdash A$在$K$中，则由第2部分可知$(w) \nVdash A$在$T$中，并且$T$是一棵有限树。
:::

::: solution exr:cuho-glivenko
1. 对$A$进行归纳。唯一可能的世界$v \geq w$是$w$，所以$w \Vdash B \to C$成立当且仅当$w \Vdash B$蕴含$w \Vdash C$，这正是$\to$的真值表。其余情形分别是$\wedge$和$\vee$的真值表，而$\bot$为假。
2. 从$w$开始。只要某个世界严格位于当前世界之上，就走到这样一个世界。途经的世界互不相同，所以走不到$|W|$步就停止，停在$w$之上的一个极大世界。
3. 假设$\nvdash_{\mathrm{i}} \neg\neg A$。由@thm:cuho-kripke-complete可知，某个有限模型有世界$w \nVdash \neg\neg A$，所以某个$v \geq w$使$\neg A$成立。设$u$是位于$v$之上的一个极大世界。由持久性可得$u \Vdash \neg A$，所以$u \nVdash A$；而由第1部分可知，在赋值$V(u)$下公式$A$为假。所以$A$不是重言式。
4. 对$A = \neg\neg p \to p$，Glivenko 给出$\neg\neg(\neg\neg p \to p)$，而翻译给出$\neg\neg\neg\neg p \to \neg\neg p$。对$A = p \vee \neg p$，Glivenko 给出$\neg\neg(p \vee \neg p)$，而翻译给出$\neg(\neg\neg\neg p \wedge \neg\neg\neg\neg p)$。Glivenko 在整个公式前加一个双重否定，而翻译则在变量和析取处加双重否定。在一阶逻辑中只有翻译可行：对于经典定理$\forall x.(P x \vee \neg P x)$，公式$\neg\neg \forall x.(P x \vee \neg P x)$在直觉主义中不可导出，而哥德尔–根岑翻译则把它扩充为$(\forall x.A)^{\mathrm{N}} = \forall x.A^{\mathrm{N}}$。
:::

::: solution exr:cuho-linear
1. 设$w$为一个世界，并假设$w \nVdash p \to q$和$w \nVdash q \to p$。那么某个$v \geq w$使$p$成立而不使$q$成立，某个$u \geq w$使$q$成立而不使$p$成立。序是线性的，所以$v \leq u$或$u \leq v$。若$v \leq u$，则由持久性得$u \Vdash p$，这是假的。若$u \leq v$，则得$v \Vdash q$，这是假的。所以$w$使两个蕴含式中的一个成立。
2. 设$w \nVdash \neg p$。则某个$v \geq w$使$p$成立。对每个$u \geq w$，该模型有一个位于$u$和$v$之上的世界$t$，由持久性得$t \Vdash p$，所以$u \nVdash \neg p$。因此，没有位于$w$之上的世界使$\neg p$成立，从而$w \Vdash \neg\neg p$。
3. 左边的模型是线性的，因而也是有向的。中间和右边的模型既不是线性的，也不是有向的，因为它们的两个上层世界没有共同的上层世界。中间的模型反驳了$\neg p \vee \neg\neg p$，因此由第2部分可知，它不可能是有向的。
:::

::: solution exr:cuho-howard1980
1. 在每条规则中，$x$是一个个体变元，$t$是语言中的一个项：
$$ \dfrac{\Gamma \vdash M : A}{\Gamma \vdash \lambda x.M : \forall x.A}\ {\forall}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : \forall x.A}{\Gamma \vdash M t : A[x := t]}\ {\forall}\mathrm{E} $$
$$ \dfrac{\Gamma \vdash M : A[x := t]}{\Gamma \vdash \langle t, M \rangle : \exists x.A}\ {\exists}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : \exists x.A \quad \Gamma, y : A \vdash N : C}{\Gamma \vdash \operatorname{let} \langle x, y \rangle = M \operatorname{in} N : C}\ {\exists}\mathrm{E} $$
在${\forall}\mathrm{I}$中，$x$不在$\Gamma$的公式中自由出现。在${\exists}\mathrm{E}$中，$x$既不在$C$中自由出现，也不在$\Gamma$的公式中自由出现。这些是特征变元条件。
2. 绕路是$(\lambda x.M) t \to M[x := t]$，属于$\forall$类，是$\operatorname{let} \langle x, y \rangle = \langle t, M \rangle \operatorname{in} N \to N[x := t][y := M]$，属于$\exists$类。消去一个$\operatorname{let}$会得到一个可交换转换，如某例所示。证明使用一个引理：若$\Gamma \vdash M : A$，则$\Gamma[x := t] \vdash M[x := t] : A[x := t]$，其中$\Gamma[x := t]$在$\Gamma$中的每个公式里将$t$代入$x$。该结论通过归纳推导成立，因为每个规则在将$t$代入$x$后仍保持为规则。对于$\forall$，$x$在$\Gamma$中不是自由出现的，因此$\Gamma \vdash M : A$（${\forall}\mathrm{I}$的前提）与引理结合可得$\Gamma \vdash M[x := t] : A[x := t]$。对于$\exists$，将引理应用于$\Gamma, y : A \vdash N : C$可得$\Gamma, y : A[x := t] \vdash N[x := t] : C$，因为$x$在$\Gamma$或$C$中均不是自由出现的，且@prop:stlc-substitution与$\Gamma \vdash M : A[x := t]$结合可得$\Gamma \vdash N[x := t][y := M] : C$。
3. $M$对$\forall x.A$的证明是一个函数，它把项$t$映射为$A[x := t]$的证明，且结果的类型随参数变化。这就是依赖函数类型，即第7章中的$\Pi$类型。$\langle t, M \rangle$对$\exists x.A$的证明是一个有序对，其中第二部分的类型$A[x := t]$依赖于第一部分，即第7章中的$\Sigma$类型。在Lean中，`∀ x, A x`是一个$\Pi$类型，构造子`Exists.intro`用于构造`∃ x, A x`，它接受这样的有序对。
:::

::: solution exr:cuho-statman1979
对于变量在某个出现$\varphi$处被绑定，给定其上这些绑定变量的赋值$v$，令$\Delta_v$在$v(p)$为真时包含$t_p$，在$v(p)$为假时包含$f_p$。这些变量包括$\varphi$的自由变量。我们通过对$\varphi$的归纳来证明：$\varphi$在$v$下为真，当且仅当$\Gamma, \Delta_v \vdash_{\mathrm{i}} a_\varphi$。对于$\varphi = \Phi$的情形，$\Delta_v$为空，此即所证命题。

若$\varphi$在$v$下成立：对于变量$p$、$t_p \in \Delta_v$，公式$t_p \to a_\varphi$给出$a_\varphi$；$\neg p$与$f_p$相同。对于$\psi \wedge \chi$和$\psi \vee \chi$，使用归纳假设及该情形的公式。对于$\forall p.\psi$，在$v$下，当$p$为真且$p$为假时，$\psi$成立，因此归纳假设给出$\Gamma, \Delta_v, t_p \vdash a_\psi$和$\Gamma, \Delta_v, f_p \vdash a_\psi$。然后${\to}\mathrm{I}$给出$t_p \to a_\psi$和$f_p \to a_\psi$，该情形的公式给出$a_\varphi$。对于$\exists p.\psi$，二者之一即可。

若$\Gamma, \Delta_v \vdash a_\varphi$:由@thm:cuho-normalization，$a_\varphi$存在一个规范项。该类型是一个原子，且没有$\wedge$、$\vee$或$\bot$，因此由@lem:cuho-normal-shape，该项是一个脊$x\,N_1 \cdots N_k$，且$x$类型中的路径终止于$a_\varphi$。蕴含式的路径终止于该蕴含式本身，或终止于其中某个箭头的右侧。原子$a_\varphi$只是发生$\varphi$处的$\Gamma$中公式的最后一个原子，并且它在其他公式中只出现在箭头的左侧。所以$x$是$\varphi$的公式之一，而$N_i$是它的参数。若$\varphi = p$，则$N_1$是$t_p$的一个项。$\Gamma$中没有任何公式以$t_p$结尾，所以$N_1$的头部在$\Delta_v$中，于是$t_p \in \Delta_v$:$p$为真。情形$\neg p$相同。对于$\wedge$和$\vee$，参数给出$a_\psi$的项，或$a_\chi$的项，或两者的项，归纳假设适用。对于$\forall p.\psi$，参数的类型为$t_p \to a_\psi$和$f_p \to a_\psi$。将它们应用于一个新变量，得到$\Gamma, \Delta_v, t_p \vdash a_\psi$和$\Gamma, \Delta_v, f_p \vdash a_\psi$。由于$p$只被绑定一次，$\Delta_v$中既没有$t_p$也没有$f_p$，所以这两个集合$\Delta$就是扩展$v$的两个赋值。归纳假设表明$\psi$在两个赋值下都为真，因此$\varphi$为真。情形$\exists p.\psi$相同，只是只有一个参数。

集合$\Gamma$对每个子公式的出现至多有两个公式，每个公式至多有五个原子。因此，公式$C_1 \to \dots \to C_m \to a_\Phi$，连同$\Gamma$的公式$C_i$，其大小与$\Phi$的大小呈线性关系。该公式可被居留当且仅当$\Phi$为真。每个量化布尔公式都能在多项式时间内化为该习题的形式，办法是重命名约束变量并把$\neg$向内移。量化布尔公式的真值问题是PSPACE完全的，因此$\to$的居留问题是PSPACE难的。
:::
