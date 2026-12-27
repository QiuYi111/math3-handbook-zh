---
title: 归一化与规范性
---

归一化还说明了归纳类型的闭项是什么样的：一个构造子作用于若干参数。对`Nat`来说，它是一个数。本节对第9章的演算证明这一点，并说明Lean的公理如何破坏它。

## 规范性

$\underline{k}$表示由$k$个$\mathrm{Nat.succ}$组成的数$\mathrm{Nat.succ}\,(\cdots(\mathrm{Nat.succ}\,\mathrm{Nat.zero}))$。

::: definition def:tstr-canonicity (规范性)
如果每个闭项$t : \mathrm{Nat}$都按定义等于一个数$\underline{k}$，就说一个类型论对`Nat`具有**规范性**。更一般地，如果每个类型为$T$的闭项都按定义等于$T$的一个构造子作用于若干参数，就说它对归纳类型$T$具有规范性。
:::

::: lean def:tstr-canonicity
:::

有了规范性，函数$f : \mathrm{Nat} \to \mathrm{Nat}$就是一个程序：归约求得$f\,\underline{k}$的数。

::: theorem thm:tstr-canonicity (第九章演算的规范性) {lean="none: the proof needs the strong normalization of the calculus, which is not yet in Lean"}
在@thm:cic-sn的演算中，若环境中没有公理，则每个闭项$t : \mathrm{Nat}$按定义等于唯一的数。
:::

::: proof
由@thm:cic-sn，$t$归约为闭的正规形$t'$。由@thm:cic-subject-reduction，$t' : \mathrm{Nat}$。我们来证形状引理：一个闭正规项$u$，若其类型是归纳类型$T$，则它是$T$的构造子$c$作用于若干参数。证明对$u$的大小做归纳。

写$u = h\,a_1 \cdots a_k$，其中$h$不是应用。头部$h$不是变量，因为$u$是闭的。它不是类型或Π型，因为它们的类型是类型。它不是归纳类型，因为这时$u$的类型是类型或Π型，由@thm:cic-confluence的第1部分，它与$T$不可转换。它不是λ：若$k > 0$，则$u$是β-可归约式；若$k = 0$，则$u$的类型是Π型，由@thm:cic-confluence的第1部分，它与$T$不可转换。它不是定义，因为此时δ步可以应用；它也不是公理，因为没有公理。若$h$是递归子$T'.\mathrm{rec}$，在给出全部参数之前，它的类型是Π型，所以大前提$a_j$存在。它是归纳类型的一个闭正规项，并且小于$u$。由归纳假设，它是构造子作用于若干参数，于是ι步可以作用于$u$，这与它是正规项矛盾。所以$h$是构造子。

对于$T = \mathrm{Nat}$，要么$t' = \mathrm{Nat.zero}$，要么$t' = \mathrm{Nat.succ}\,a$，其中$a$是类型为`Nat`的闭正规项。对大小做归纳，得$t'$是一个数。两个不同的数就是两个不同的正规形，所以由@thm:cic-confluence，它们不按定义相等。
:::

同样的证明给出了闭证明的性质，第3章曾在简单类型演算中证明过这些性质（@prop:cuho-disjunction）。$A \vee B$的闭证明归约为$\mathrm{Or.inl}\,a$或$\mathrm{Or.inr}\,b$，所以$A$或$B$有一个闭证明。这就是析取性质。$\exists n : \mathrm{Nat},\ P\,n$的闭证明归约为$\mathrm{Exists.intro}\,m\,p$，其中$p : P\,m$成立，而由规范性，$m$是一个数$\underline{k}$。这就是存在性质：存在语句的闭证明包含一个见证，计算可以找出这个见证。

## Lean的公理

Lean给它的内核加了三条公理：`propext`、`Quot.sound`和`Classical.choice`（@sec:lkern-axioms）。公理是一个没有归约规则的常量。所以上面的证明在一步上失败：头部$h$可以是一个公理。头部是公理的项是正规项，而形状引理对它不成立。

::: proposition prop:tstr-choice-breaks-canonicity (Lean的公理破坏规范性) {lean="none: the statement is about the definitional equality that Lean checks, which a statement in Lean cannot express"}
带公理的Lean中，下面这些类型为`Nat`的闭项不按定义等于任何数：

1. `Classical.choice ⟨0⟩`，其中 `⟨0⟩ : Nonempty Nat`；
2. `@Eq.rec Prop (True ∧ True) (fun _ _ => Nat) 5 True h`，其中`h : (True ∧ True) = True`是使用`propext`的证明。
:::

::: proof
对第1部分，该词的头部是公理`Classical.choice`，并作用于它的全部参数。没有归约规则以这个常量为头部，所以该词的每个归约结果都是`Classical.choice`作用于各参数归约后的结果。数的每个归约结果就是它本身。公理不增加任何规则，所以@thm:cic-confluence的第1部分仍然成立，该词与任何数都没有共同的归约结果。证明无关性和结构的η都不适用，因为`Nat`既不是命题也不是结构。所以该词不按定义等于任何数。

对第2部分，对`Eq.rec`做ι步需要大前提`h`归约到`Eq.refl`。但`h`的头部是公理`propext`，所以它不会归约。当大前提的类型各索引相等时，也就是当`True ∧ True ≡ True`时，Lean也接受ι步。这两个词都是正规的，头部不同，分别是`And`和`True`，所以它们不按定义相等。因此该词卡住了，并且和第1部分一样，它不是数。
:::

在 Lean 4.36.0 中，把这两个词命名为`c0`和`e`，`#reduce`会输出`Classical.choice c0._proof_1`和`tt ▸ 5`，其中`tt`是用`propext`得出的证明。`rfl`和`decide`都在`e = 5`上失败。该命题仍然成立，`simp [e]`证明了它：转换到常族仍保持其值。公理破坏了规范性，但没有破坏一致性：@sec:tstr-set-model给出了一个三条公理都成立的模型。@fig:tstr-canonicity展示了一个会计算的词和一个会卡住的词。

::: figure fig:tstr-canonicity {fig=f7-tstr-canonicity width=1.0}
第9章的内核加上公理`choice`后，类型为`Nat`的两个闭词。上：`double 2`经过五轮弱头正规形归约，归约为数$4$。下：`Nat.add (choice Nat p) 1`，其中$p$是证明`Nonempty.intro Nat 0`，先给出一个`Nat.succ`，然后它的参数是作用于其参数的公理`choice`，没有规则能归约它。
:::

## 运行闭合项

下面的算法读出一个类型为`Nat`的闭项所对应的数，或者找出公理让它停下的位置。

::: algorithm alg:tstr-canonical (闭项所对应的数)
输入：一个环境和闭项$t : \mathrm{Nat}$。输出：一个使$t \equiv \underline{k}$成立的数$\underline{k}$，或者找到的$\mathrm{Nat.succ}$的个数，以及不再归约的词。

1. 设$k := 0$。
2. 用@alg:cic-whnf把$t$化为弱头正规形。
3. 如果结果是 $\mathrm{Nat.zero}$，输出 $\underline{k}$。
4. 如果它是$\mathrm{Nat.succ}\,a$，则设$k := k + 1$和$t := a$，然后转到第2步。
5. 否则输出$k$和该结果。如果它的头部是递归子，阻塞它的常量就是它大前提的头部。
:::

::: lean alg:tstr-canonical
:::

```go file=examples/F7/tstr/canonical.go region=tstr-canonical
// Canonical evaluates a closed term of type Nat in the kernel k: it puts
// the term in weak head normal form, counts a Nat.succ and goes on with its
// argument, and ends at Nat.zero or at a head that is neither.
func Canonical(k *cic.Kernel, t cic.Term) Result {
    var r Result
    for round := 1; ; round++ {
        var steps []string
        w := k.Whnf(t, &steps)
        name, as := head(w)
        if len(steps) == 0 {
            steps = []string{"no step"}
        }
        shape := cic.Show(w)
        switch {
        case name == "Nat.zero" && len(as) == 0:
            r.Trace = append(r.Trace, fmt.Sprintf("%d  %s  ⇒  Nat.zero", round, strings.Join(steps, ", ")))
            r.Done = true
            return r
        case name == "Nat.succ" && len(as) == 1:
            r.Trace = append(r.Trace, fmt.Sprintf("%d  %s  ⇒  Nat.succ ·", round, strings.Join(steps, ", ")))
            r.N++
            t = as[0]
        default:
            r.Trace = append(r.Trace, fmt.Sprintf("%d  %s  ⇒  %s", round, strings.Join(steps, ", "), shape))
            r.Stuck, r.Blocked = w, blocker(k, w)
            return r
        }
    }
}
```

由@thm:tstr-canonicity，在没有公理的环境中，循环在第3步结束。每轮去掉一个$\mathrm{Nat.succ}$，而@thm:cic-sn限制了每轮的步数。第9章带`double`的环境，再添加`Prop`中的归纳`Nonempty`和公理`choice : Π(α : Type). Nonempty α → α`，得到两次运行。命令`tstr -canon 'double 2'`输出

```text
1  δ double, β, δ Nat.add, β, β, ι Nat.rec, β, β  ⇒  Nat.succ ·
2  ι Nat.rec, β, β  ⇒  Nat.succ ·
3  ι Nat.rec  ⇒  Nat.succ ·
4  no step  ⇒  Nat.succ ·
5  no step  ⇒  Nat.zero
numeral 4
```

而对`Nat.add (choice Nat (Nonempty.intro Nat 0)) 1`输出

```text
1  δ Nat.add, β, β, ι Nat.rec, β, β  ⇒  Nat.succ ·
2  ι Nat.rec  ⇒  choice Nat (Nonempty.intro Nat 0)
stuck after 1 succ: choice blocks the reduction
```

`Nonempty`的递归只能消去到`Prop`，因此没有公理时，任何项都无法从证明`Nonempty.intro Nat 0`中取出数值。

::: check chk:tstr-canonicity
1. 在@thm:tstr-canonicity的证明中，证明何时使用了环境没有公理这一条件？
2. 项`(λ(x : Nat). 3) (choice Nat (Nonempty.intro Nat 0))`包含公理`choice`。它与某个数码在定义上相等吗？
:::
