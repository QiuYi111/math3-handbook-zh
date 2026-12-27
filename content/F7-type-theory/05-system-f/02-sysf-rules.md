---
title: 规则
---

系统 F 有两类变量：和以前一样的项变量 $x, y, z, \dots$，以及类型变量 $X, Y, Z, \dots$。

## 类型与项

::: definition def:sysf-types (系统F的类型)
系统 F 的类型按下面的语法生成：
$$ A, B ::= X \mid A \to B \mid \forall X.A. $$
在 $\forall X.A$ 中，类型变量 $X$ 被绑定，它的作用域是 $A$。自由类型变量 $\operatorname{FTV}(A)$ 和 λ-项的自由变量定义相同；只在绑定变量名字上不同的类型视为同一种类型，如 @def:ulc-alpha 所示。代入 $A[X := B]$ 把 $A$ 中自由的 $X$ 换成 $B$，并重命名 $A$ 中的绑定变量，使 $B$ 中任何自由变量都不被捕获，如 @def:ulc-substitution 所示。含有 $\forall$ 的类型是一个 **多态类型**。
:::

::: lean def:sysf-types
:::

所以 $\forall X.X \to X$ 和 $\forall Y.Y \to Y$ 是同一个类型，并且 $(\forall Y.X \to Y)[X := Y] = \forall Z.Y \to Z$。箭头向右分组，而 $\forall X$ 一直向右延伸到最远：$\forall X.X \to X$ 就是 $\forall X.(X \to X)$。

::: definition def:sysf-typing (系统 F)
按 Church 风格，系统 F 的项是
$$ M, N ::= x \mid \lambda x{:}A.M \mid M N \mid \Lambda X.M \mid M\,[A]. $$
项 $\Lambda X.M$ 把 $X$ 绑定在 $M$ 中，$M\,[A]$ 把 $M$ 应用到类型 $A$ 上。上下文 $\Gamma$ 由互不相同的项变量及其类型组成，是一个列表；$\operatorname{FTV}(\Gamma)$ 是这些类型中自由类型变量组成的集合。**系统 F** 用 @def:stlc-typing 中的规则 var、${\to}\mathrm{I}$ 和 ${\to}\mathrm{E}$，再加上两条新规则，推导判断 $\Gamma \vdash M : A$：
$$ \dfrac{\Gamma \vdash M : A}{\Gamma \vdash \Lambda X.M : \forall X.A}\ {\forall}\mathrm{I}\ (X \notin \operatorname{FTV}(\Gamma)) \qquad \dfrac{\Gamma \vdash M : \forall X.A}{\Gamma \vdash M\,[B] : A[X := B]}\ {\forall}\mathrm{E} $$
归约 $\to_\beta$ 是包含下面两条规则、并在项构造规则下封闭的最小关系：
$$ (\lambda x{:}A.M)\,N \to_\beta M[x := N], \qquad (\Lambda X.M)\,[B] \to_\beta M[X := B], $$
其中 $M[X := B]$ 把 $M$ 的类型中的 $X$ 换成 $B$。需要区分这两种归约时，说第二步是 $\beta\forall$ 步。我们用 $\twoheadrightarrow_\beta$ 表示零步或多步归约，用 $=_\beta$ 表示它们生成的等价关系，和第一章一样。
:::

::: lean def:sysf-typing
:::

每种项的形式只对应一条规则，所以项决定了推导的最后一条规则。对 $M$ 归纳即得：在同一个上下文中，一个项至多有一个类型，绑定类型变量的名字除外，如 @prop:stlc-unique-type 所示。${\forall}\mathrm{I}$ 的附加条件说的是：类型 $X$ 是任意的，$\Gamma$ 中没有一个假设提到它。如果没有这个条件，$x : X \vdash x : X$ 会给出 $x : X \vdash \Lambda X.x : \forall X.X$，接着得到 $x : X \vdash (\Lambda X.x)\,[\mathrm{Bool}] : \mathrm{Bool}$，其中 $\mathrm{Bool}$ 是 @sec:sysf-encodings 的类型，于是项 $\Lambda X.\lambda x{:}X.(\Lambda X.x)\,[\mathrm{Bool}]$ 就会有类型 $\forall X.X \to \mathrm{Bool}$，尽管它只是返回自己的参数。把 $\Lambda X_1.x$ 重命名后，这条规则其实可以用于上下文 $x : X$ 中的 $\Lambda X.x$，得到无害的类型 $\forall X_1.X$。

## 检查器

`examples/F7/sysf` 的检查器和第 2 章的检查器相同，只是多了两种情况。库里的项，例如 `id` 或一个数字，是一个叶子 `def`，带上其定义的类型。下面是新增的情况：

```go file=examples/F7/sysf/check.go region=sysf-check
case TLam:
    if g.freeIn(m.Name) { // rename the bound variable, so that it is not free in g
        y := fresh(m.Name, func(z string) bool { return g.freeIn(z) || ftv(z, m.M) })
        m = TL(y, SubstT(m.M, m.Name, TV(y)))
        d.Term = m
    }
    p, err := Check(g, m.M)
    if err != nil {
        return nil, err
    }
    d.Rule, d.Type, d.Premises = "∀I", All(m.Name, p.Type), []*Deriv{p}
case TApp:
    p, err := Check(g, m.M)
    if err != nil {
        return nil, err
    }
    if p.Type.Kind != Forall {
        return nil, fmt.Errorf("(∀E) %s has type %s, not a type ∀X.A", m.M, p.Type)
    }
    d.Rule, d.Type, d.Premises = "∀E", TSubst(p.Type.R, p.Type.Name, m.Ann), []*Deriv{p}
```

::: algorithm alg:sysf-check (系统 F 中的类型检查)
`Check(g, m)` 按照 `m` 的形式对应的那一条规则来走，先检查前提，再返回推导或失败的规则。在 $\Lambda X.M$ 处，如果 $X$ 在 $\Gamma$ 中是自由变量，就重命名 $X$；在 $M\,[B]$ 处，要求 $M$ 具有类型 $\forall X.A$，并用避免捕获的 `TSubst` 把 $X$ 换成 $B$。它访问每个子项一次，在每个子项处比较类型或做代换。
:::

::: lean alg:sysf-check
:::

命令 `sysf -check "id [Nat] 2"` 会打印推导过程，前提缩进在它的结论下面：

```text
(→E) ⊢ id [Nat] 2 : Nat
  (∀E) ⊢ id [Nat] : Nat → Nat
    (def) ⊢ id : ∀X.X → X
  (def) ⊢ 2 : Nat
```

类型 $\mathrm{Nat}$ 在 @sec:sysf-encodings 中定义。项 $\lambda x{:}\forall X.X \to X.x\,[\forall X.X \to X]\,x$ 具有类型 $(\forall X.X \to X) \to \forall X.X \to X$：它先把参数实例化到参数自身的类型，再把这个参数应用到自身上。它的擦除 $\lambda x.x x$ 没有简单类型。

## 代换与主体归约

::: proposition prop:sysf-substitution (代换)
1. 如果 $\Gamma, x : A \vdash M : B$ 且 $\Gamma \vdash N : A$，那么 $\Gamma \vdash M[x := N] : B$。
2. 如果 $\Gamma \vdash M : A$，那么 $\Gamma[X := B] \vdash M[X := B] : A[X := B]$，其中 $\Gamma[X := B]$ 是分别在 $\Gamma$ 中每个类型里做代换得到的。
:::

::: proof
1. 对 $M$ 归纳，和 @prop:stlc-substitution 一样，只是多了两种情况。若 $M = \Lambda Y.P$，重命名 $Y$，使它不在 $\Gamma$、$A$ 或 $N$ 中自由出现。于是 $B = \forall Y.C$，其中 $\Gamma, x : A \vdash P : C$；由归纳假设得 $\Gamma \vdash P[x := N] : C$，再由 $Y \notin \operatorname{FTV}(\Gamma)$ 即得 ${\forall}\mathrm{I}$。若 $M = P\,[C]$，先对 $P$ 用归纳假设，再用 ${\forall}\mathrm{E}$。
2. 对推导归纳。对于 var，$x : A$ 在 $\Gamma$ 中给出 $x : A[X := B]$ 在 $\Gamma[X := B]$ 中。关于 $\to$ 的规则与代换可交换。对于 ${\forall}\mathrm{I}$，设 $M = \Lambda Y.P$ 且 $A = \forall Y.C$，其中 $\Gamma \vdash P : C$ 且 $Y \notin \operatorname{FTV}(\Gamma)$；重命名 $Y$，使得还有 $Y \ne X$ 且 $Y \notin \operatorname{FTV}(B)$。由归纳假设得 $\Gamma[X := B] \vdash P[X := B] : C[X := B]$，又因 $Y$ 在 $\Gamma[X := B]$ 中不是自由变量，${\forall}\mathrm{I}$ 给出类型 $\forall Y.C[X := B] = A[X := B]$。对于 ${\forall}\mathrm{E}$，设 $M = P\,[D]$ 且 $A = C[Y := D]$，其中 $\Gamma \vdash P : \forall Y.C$，把 $Y$ 像前面一样重命名。由归纳假设和 ${\forall}\mathrm{E}$ 得类型 $C[X := B][Y := D[X := B]]$，按照类型的代换引理，它就是 $C[Y := D][X := B]$；该引理通过对 $C$ 归纳证明，如同 @thm:ulc-substitution-lemma。
:::

::: lean prop:sysf-substitution
:::

::: theorem thm:sysf-subject-reduction (主体归约)
如果 $\Gamma \vdash M : A$ 且 $M \to_\beta N$，那么 $\Gamma \vdash N : A$。
:::

::: proof
对步数归纳，同时对任意的 $\Gamma$ 和 $A$ 成立。根处的 $\beta$ 步就是 @thm:stlc-subject-reduction 的情形，用到 @prop:sysf-substitution 的第 1 部分。根处的 $\beta\forall$ 步有 $M = (\Lambda X.P)\,[B]$ 和 $N = P[X := B]$。推导的最后一条规则是 ${\forall}\mathrm{E}$，所以 $A = C[X := B]$，其中 $\Gamma \vdash \Lambda X.P : \forall X.C$；它上面的规则是 ${\forall}\mathrm{I}$，所以 $\Gamma \vdash P : C$，其中 $X \notin \operatorname{FTV}(\Gamma)$，这里同时在 $P$ 和 $C$ 中重命名 $X$。第 2 部分给出 $\Gamma[X := B] \vdash P[X := B] : C[X := B]$，又因为 $X$ 在 $\Gamma$ 中不是自由变量，得到 $\Gamma[X := B] = \Gamma$。项内部的步由归纳假设和该形式的项的规则推出，和 @thm:stlc-subject-reduction 一样。对于 $\Lambda X.P$ 和 $P\,[B]$，规则是 ${\forall}\mathrm{I}$ 和 ${\forall}\mathrm{E}$，而 ${\forall}\mathrm{I}$ 的附加条件仍然成立，因为 $\Gamma$ 不变。
:::

::: lean thm:sysf-subject-reduction
:::

程序包中的测试 `TestArithmetic` 对它做的每一步归约都检查该定理：归约中的每个项都具有第一个项的类型。

::: theorem thm:sysf-church-rosser (系统 F 的 Church–Rosser 定理) {lean="none: the proof needs parallel reduction for the terms and types of System F with the lemmas on two kinds of substitution, which is long"}
如果 $M \twoheadrightarrow_\beta N_1$ 且 $M \twoheadrightarrow_\beta N_2$，那么对某个 $P$，有 $N_1 \twoheadrightarrow_\beta P$ 且 $N_2 \twoheadrightarrow_\beta P$。
:::

::: proof
@thm:ulc-church-rosser 的证明照样适用。在 @def:ulc-parallel 的平行归约中加上规则：若 $M \Rightarrow M'$，则 $\Lambda X.M \Rightarrow \Lambda X.M'$ 和 $M\,[B] \Rightarrow M'\,[B]$；若 $M \Rightarrow M'$，则 $(\Lambda X.M)\,[B] \Rightarrow M'[X := B]$。在完全展开中加上条款 $(\Lambda X.M)^* = \Lambda X.M^*$、$((\Lambda X.M)\,[B])^* = M^*[X := B]$，以及当 $M$ 不是 $\Lambda$ 时的 $(M\,[B])^* = M^*\,[B]$。@lem:ulc-parallel 成立，并多出一部分：由 $M \Rightarrow M'$ 可得 $M[X := B] \Rightarrow M'[X := B]$，它对 $\Rightarrow$ 的规则归纳证明；类型不做归约，所以类型中的代换不会改变可归约项。在 @thm:ulc-triangle 的证明中，新的情形 $M = (\Lambda X.P)\,[B]$ 就是情形 4，用这一部分代替 @lem:ulc-parallel 的第 3 部分。其余证明不变。
:::

## Church 风格与 Curry 风格

一个项的消去$|M|$会移除它的类型：$|x| = x$、$|\lambda x{:}A.M| = \lambda x.|M|$、$|M N| = |M|\,|N|$、$|\Lambda X.M| = |M|$和$|M\,[A]| = |M|$。对$M$做一次$\beta$步，就得到对$|M|$做一次$\beta$步；而一次$\beta\forall$步不改变$|M|$。因此，$M$的一次约简与它得到的$|M|$的约简含有相同数目的$\beta$步，带类型的约简还多出$\beta\forall$步。对于$\mathrm{add}\,\overline{2}\,\overline{3}$和$\mathrm{mul}\,\overline{2}\,\overline{3}$，`sysf -norm`计得：$10$有$30$个$\beta$步，$3$有$9$个$\beta\forall$步，$10$和$30$是消去步。

在 Curry 风格下，项是纯 λ-项，$\forall$的规则不改变项本身：
$$ \dfrac{\Gamma \vdash M : A}{\Gamma \vdash M : \forall X.A}\ (X \notin \operatorname{FTV}(\Gamma)) \qquad \dfrac{\Gamma \vdash M : \forall X.A}{\Gamma \vdash M : A[X := B]} $$
由推导的归纳可知，$\Gamma \vdash M : A$以 Curry 风格成立当且仅当$M = |M'|$对一个 Church 风格项$M'$成立，且满足$\Gamma \vdash M' : A$，其中在$\Gamma$中项变量携带相同的类型。Curry 风格的规则不受语法引导：$M$中没有任何内容表明两个新规则使用的位置，或与哪一个$B$相关。对于简单类型，第二章通过合一方法找到了主类型。对于系统 F 并不存在这样的算法。

::: theorem thm:sysf-wells (威尔斯) {lean="none: the proof needs a reduction from the semi-unification problem, which is long"}
对于纯 λ-项$M$，在 Curry 风格的系统 F 中，无法判定是否存在$\Gamma$和$A$，使$\Gamma \vdash M : A$成立。给定$\Gamma$、$M$和$A$，也无法判定$\Gamma \vdash M : A$是否成立。
:::

我们不给出这个定理的证明@wells1999。证明把半合一问题——一个关于项之间方程的不可判定问题——归约为类型检查。在 Church 风格下，@alg:sysf-check能同时判定这两个问题，因为项本身带有实例。这就是 Lean 要求显式给出类型参数、或从其他参数中找出类型参数的原因。

::: check chk:sysf-rules
1. 给出$\vdash \mathrm{id}\,[\forall X.X \to X]\,\mathrm{id} : \forall X.X \to X$的推导。
2. $(\forall Y.X \to Y \to Z)[Z := Y]$是什么？
3. $(\Lambda X.\lambda x{:}X.x)\,[A]\,N$会经过哪些$\beta$步和$\beta\forall$步？各步之后各项的消去是什么？
:::
