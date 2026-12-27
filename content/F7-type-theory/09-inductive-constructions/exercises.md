---
title: 练习
---

::: exercise exr:cic-which-rule {level=1}
在本章的环境中，用@def:cic-judgement写出每个判断的推导，并在每个节点标出规则名。

1. $\mathcal{E}; \cdot \vdash \mathrm{Nat.succ}\,\mathrm{Nat.zero} : \mathrm{Nat}$
2. $\mathcal{E}; \cdot \vdash \lambda x{:}\mathrm{Nat}.\,x : \mathrm{Nat} \to \mathrm{Nat}$
3. $\mathcal{E}; \cdot \vdash \Pi A{:}\mathrm{Prop}.\,A : \mathrm{Prop}$
:::

::: exercise exr:cic-delta-step {level=1}
定义`double`为$\lambda (n : \mathrm{Nat}).\,\mathrm{Nat.add}\,n\,n$。写出它的 δ 步，以及把$\mathrm{double}\,1$化为弱头范式的步骤。然后补全到数字$2$的步骤，并把各步的名称与`cic -conv 'double 1' -with 2`的输出比较。
:::

::: exercise exr:cic-is-nested {level=1}
对每个声明，说明它是否按@def:cic-nested的意义嵌套；若是，再说明它是否可容许。

1. `inductive Tm | var : Nat → Tm | app : Tm → List Tm → Tm`
2. `inductive T | mk : (Nat → T) → T`
3. `inductive T | mk : List Nat → T → T`
4. `inductive T | mk : Option T → T`
5. `inductive T | mk : (List T → Nat) → T`
:::

::: exercise exr:cic-universe-check {level=1}
这些声明中哪些满足@def:cic-inductive的条件 5？

1. `inductive Box : Type 1 | mk : Type → Box`
2. `inductive P : Prop | mk : Type → P`
3. `inductive S : Type | mk : (α : Type) → α → S`
4. `inductive Wrap (α : Type 1) : Type 1 | mk : α → Wrap α`
:::

::: exercise exr:cic-even-odd {level=2}
把@sec:cic-inductives中的`Even`和`Odd`写成一个带三个构造子的族`EO : Bool → Nat → Prop`，像在@prop:cic-mutual中那样保留索引`n`。定义`Even n`为`EO true n`，`Odd n`为`EO false n`，用构造子证明`Even 2`，并写出`EO.rec`的类型。其中哪一部分给出了 Lean 的`Even.rec`的两个动机？
:::

::: exercise exr:cic-rose-rec {level=2}
用@sec:cic-inductives打印的递归子`Rose.rec`，定义`size : Rose → Nat`，即节点数，两个动机都取`fun _ => Nat`。用 ι 步计算`size (Rose.node [Rose.node [], Rose.node []])`，并在 Lean 中用`rfl`检验结果。
:::

::: exercise exr:cic-four-reductions {level=2}
手算证明
$$ \mathcal{E}; \cdot \vdash \mathrm{Eq.refl}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ} : \mathrm{Eq}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ}\,(\lambda x{:}\mathrm{Nat}.\,\mathrm{Nat.add}\,x\,1), $$
并给每一步转换命名。它用了@def:cic-judgement的四种步骤中的哪些？@alg:cic-defeq按什么顺序使用它们？
:::

::: exercise exr:cic-guard-fail {level=2}
这些不动点中哪些满足@def:cic-guard的守卫条件？对每个不满足的，指出失败的调用。

1. `fix half (n : nat) : nat := match n with O => O | S O => O | S (S k) => S (half k) end`
2. `fix f (n : nat) : nat := match n with O => O | S k => f (pred (S k)) end`
3. `fix g (n m : nat) {struct n} : nat := match n with O => m | S k => g k (S m) end`
4. `fix loop (n : nat) : nat := loop n`

第 2 项的不动点对每个输入都终止吗？
:::

::: exercise exr:cic-imax {level=2}
按@def:cic-judgement中 Π 的规则，求每个类型的类型。

1. $\Pi A{:}\mathrm{Type}.\,A \to A$
2. $\Pi P{:}\mathrm{Prop}.\,P \to P$
3. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Eq}\,\mathrm{Nat}\,n\,n$
4. $\mathrm{Nat} \to \mathrm{Prop}$
5. $\Pi \alpha{:}\mathrm{Type}\,1.\,\alpha \to \mathrm{Prop}$

把$\mathrm{imax}$换成$\max$，哪些答案会变？
:::

::: exercise exr:cic-lazy-delta {level=2}
把定义$\mathrm{quad} := \lambda (n : \mathrm{Nat}).\,\mathrm{double}\,(\mathrm{double}\,n)$加入本章环境。给出`Nat.add`、`double`和`quad`的高度。按@alg:cic-defeq计算$\mathrm{quad}\,1 \equiv \mathrm{double}\,(\mathrm{double}\,1)$和$\mathrm{double}\,(\mathrm{double}\,1) \equiv \mathrm{Nat.add}\,(\mathrm{double}\,1)\,(\mathrm{double}\,1)$，写出步骤。在$\mathrm{quad}\,1 \equiv 4$上，内核走 32 步。为什么惰性 δ 归约在那里一步也省不了？
:::

::: exercise exr:cic-compute {level=2 compute=true}
运行`cic -env`，打印本章的环境以及被拒绝的声明。将每个递归子与相同声明在 Lean 4.36.0 中运行`#print T.rec`的输出进行比较，并解释每处差异。
:::

::: exercise exr:cic-lean {level=2 lean=true}
在 Lean 中运行`#print Nat.rec`和`#check @Nat.add`，阅读 motive、各小前提和两条规则。用`rfl`证明`Nat.add n 0 = n`。再用`Nat.rec`证明`Nat.add 0 n = n`，并说明为什么`rfl`在那里不适用。
:::

::: lean exr:cic-lean
:::

::: exercise exr:cic-vec-iota {level=3}
针对`cic -env`打印出的递归子`Vec.rec.{1}`，在大前提`Vec.cons α a n v`处，手动检查@thm:cic-subject-reduction证明的 ι 情况。写出每一部分的类型、左侧的类型、ι 步骤右侧及其类型，以及使两种类型相等的转换。
:::

::: exercise exr:cic-defeq-ends {level=3}
设$\mathcal{E}$只包含公理和定义，不含 η。证明@alg:cic-defeq归结为两个强规范化的项$a$和$b$。当$s \to s'$或$s'$是$s$的真子部分时，使用关系$s \succ s'$；该关系从强规范化项出发没有无穷下降链。
:::

::: exercise exr:cic-nested-twice {level=3}
设`T`只有一个构造子`node : List (List T) → T`。写出把`List T`替换为`L1`、把`List (List T)`替换为`L2`的`T'`、`L1`和`L2`的互声明。定义映射$\varphi_1 : L1 \to \mathrm{List}\,T'$和$\varphi_2 : L2 \to \mathrm{List}\,(\mathrm{List}\,T')$及其逆映射，并证明@thm:cic-nested-reduction中四个方程之一对它们成立。
:::

::: exercise exr:cic-kernel-complete {level=3}
设 $\mathcal{E}$ 包含 `Nat` 及其构造器，且无定义。令该片段由变量、`Nat.zero`、`Nat.succ`、λ-项 $\lambda x{:}A.t$ 以及应用构成，其中每个类型 $A$ 均由 `Nat` 和 $\to$ 构成。证明 @alg:cic-kernel 接受每一个成立的判断 $\mathcal{E}; \Gamma \vdash t : A$，其中 $t$ 属于该片段，且 $A$ 以及 $\Gamma$ 中的类型均由 `Nat` 和 $\to$ 构成。为何当加入 $\mathrm{Nat.rec}.\{1\}$ 时，证明需要更多内容？
:::

::: exercise exr:cic-coquand1990 {level=4 source=coquand1990}
Coquand 和 Paulin 在构造演算中加入了归纳类型。比较两种表示自然数的方法。在构造演算中令$N = \Pi X{:}*.\,X \to (X \to X) \to X$成立，它包含零、后继和迭代。（1）用数对定义$N$上的前驱，并计算它在数$n$上的步数；用`Nat.rec`定义前驱，并计算步数。（2）用归纳类型`Nat`和$\mathrm{Nat.rec}.\{1\}$，证明$\mathrm{Eq}\,\mathrm{Nat}\,0\,1 \to \mathrm{False}$。（3）用每个类型为排序$*$的类型至多有一个元素的模型，说明构造演算无法证明$\neg(\mathrm{Eq}\,N\,0\,1)$，这里取莱布尼茨相等。
:::

::: exercise exr:cic-werner1994 {level=4 source=werner1994}
@thm:cic-sn只允许递归子归约到$\square$中这样的归纳类型：其构造子所带的参数，其类型都不在$\square$中。设`U : Prop`只有一个构造子`mk : Prop → U`。（1）假设`U`有归约到`Type`的递归子。用$\mathrm{El}\,(\mathrm{mk}\,A) \equiv A$定义$\mathrm{El} : U \to \mathrm{Prop}$。（2）在这样一个理论中：一个命题的两个证明按定义相等，如 Lean 中那样，利用转换规则推导出一个类型为`False`的项。（3）@thm:cic-sn的哪个条件排除了`U`？Lean 给`U.rec`的 motive 是什么？
:::
