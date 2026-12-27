---
title: 二阶逻辑即类型
---

第3章把简单类型看作公式，把项看作证明。用同样的方式解读系统F，就得到一种逻辑：其中类型变量$X$是命题变量，$\forall X.A$表示对每个命题$X$，$A$都成立。

## 逻辑

**二阶命题逻辑** 包含公式@def:sysf-types，其中$X, Y, \dots$作为命题变量。其自然演绎规则是第3章中$\to$的规则，以及两个关于$\forall$的规则。从$A$出发，若$X$在任何开放假设中均不自由，可推出$\forall X.A$；从$\forall X.A$可推出对任意公式$B$成立的$A[X := B]$。这些是类型系统F中消去项后的类型规则。规则${\forall}\mathrm{I}$的附加条件是F2（@def:fnd-eigenvariable）的特征变量条件，适用于范围覆盖命题的变量。公式@thm:cuho-curry-howard的证明可通过这两个新规则完成：一个公式$A$可以从假设$B_1, \dots, B_k$中导出，当且仅当存在一个项$M$使得$x_1 : B_1, \dots, x_k : B_k \vdash M : A$成立。

$B$在${\forall}\mathrm{E}$中的实例可以是任何公式，甚至包含$\forall X.A$本身的公式（@sec:sysf-impredicative）。

## 联结词

这种逻辑只有$\to$和$\forall$。其他联结词是@def:sysf-encoding中的类型，按公式来解读：$A \wedge B$是积类型，$A \vee B$是和类型，$\bot$是空类型。存在量词则是再添一个：
$$ \exists Y.A = \forall X.(\forall Y.A \to X) \to X, \qquad X \text{ not free in } A. $$
每条定义都说明了这个联结词有什么用。证明$A \vee B$，就是要给出一种办法：对任意的$Y$，从$A$出发得到$X$的证明，再从$B$出发得到$X$的证明，由此证明任意$X$。证明$\exists Y.A$，就能证明任意$X$，只要它能从$A$推出。

::: proposition prop:sysf-connectives (定义的联结词)
有了这些定义，$\wedge$、$\vee$、$\bot$和$\exists$的引入规则和消去规则都能在系统F中推导出来。用项来表示：
1. 如果$\Gamma \vdash M : A$和$\Gamma \vdash N : B$，则$\Gamma \vdash \Lambda X.\lambda k{:}A \to B \to X.k\,M\,N : A \wedge B$。如果$\Gamma \vdash P : A \wedge B$，则$\Gamma \vdash P\,[A]\,(\lambda a{:}A.\lambda b{:}B.a) : A$，且$B$同样成立。
2. 如果$\Gamma \vdash M : A$，那么$\Gamma \vdash \Lambda X.\lambda f{:}A \to X.\lambda g{:}B \to X.f\,M : A \vee B$，且$B$同样成立。如果$\Gamma \vdash P : A \vee B$、$\Gamma, x : A \vdash N_1 : C$和$\Gamma, y : B \vdash N_2 : C$，那么$\Gamma \vdash P\,[C]\,(\lambda x{:}A.N_1)\,(\lambda y{:}B.N_2) : C$。
3. 如果 $\Gamma \vdash P : \bot$，那么 $\Gamma \vdash P\,[C] : C$。
4. 若$\Gamma \vdash M : A[Y := B]$，则$\Gamma \vdash \Lambda X.\lambda k{:}(\forall Y.A \to X).k\,[B]\,M : \exists Y.A$。若$\Gamma \vdash P : \exists Y.A$且$\Gamma, y : A \vdash N : C$，其中$Y$在$\Gamma$和$C$中都不自由出现，则$\Gamma \vdash P\,[C]\,(\Lambda Y.\lambda y{:}A.N) : C$。

第3章中的绕路可按$\beta$和$\beta\forall$归约；对于$\exists$，引入后紧接消去的绕路归约为$N[Y := B][y := M]$。
:::

::: proof
选一个在$\Gamma$、$A$、$B$、$C$、$M$和$N$中都不自由出现的$X$作为约束变量。第1部分：在上下文$\Gamma, k : A \to B \to X$中有$k\,M\,N : X$；然后由${\to}\mathrm{I}$和${\forall}\mathrm{I}$得到$A \wedge B$，因为$X \notin \operatorname{FTV}(\Gamma)$。实例$P\,[A]$的类型是$(A \to B \to A) \to A$。第2部分相同，只是改用$A \to X$和$B \to X$，实例为$P\,[C]$，类型是$(A \to C) \to (B \to C) \to C$。第3部分只需用一次${\forall}\mathrm{E}$。第4部分中$k\,[B] : A[Y := B] \to X$，所以$k\,[B]\,M : X$。消去时，$\Gamma \vdash \lambda y{:}A.N : A \to C$，且可应用${\forall}\mathrm{I}$，因为$Y$在$\Gamma$中不自由出现，由此得到$\Lambda Y.\lambda y{:}A.N : \forall Y.A \to C$，因为$Y$在$C$中不自由出现。实例$P\,[C]$的类型是$(\forall Y.A \to C) \to C$。

$\wedge$和$\vee$的归约见@sec:sysf-encodings。对于$\exists$，项$(\Lambda X.\lambda k.k\,[B]\,M)\,[C]\,(\Lambda Y.\lambda y{:}A.N)$先经过一个$\beta\forall$步骤和一个$\beta$步骤，归约到$(\Lambda Y.\lambda y{:}A.N)\,[B]\,M$，再经过一个$\beta\forall$步骤和一个$\beta$步骤，归约到$N[Y := B][y := M]$。
:::

::: lean prop:sysf-connectives
:::

这些定义给出了规则及其绕路归约，但并没有涵盖积类型应有的所有等式。对于类型为$A \wedge B$的变量$p$，$\mathrm{fst}\,p$和$\mathrm{snd}\,p$组成的对的正规形式是$\Lambda X.\lambda k.k\,(p\,[A]\,(\lambda a.\lambda b.a))\,(p\,[B]\,(\lambda a.\lambda b.b))$，其中省略了$k$、$a$和$b$的类型。它不等于$p$，所以根据@thm:sysf-church-rosser，它与$p$不是$\beta$相等的。

公式$\bot = \forall X.X$说的是每个命题都成立。它的闭正规项应当是$\Lambda X.N$，其中$\vdash N : X$和$N$都是闭正规项，因此$N$要么是$\lambda$，要么是$\Lambda$，而这两种都没有类型$X$。所以$\bot$没有闭正规项。第6章一旦证明每个项都有正规形式，就能由此得到二阶命题逻辑的一致性，正如@prop:cuho-consistency为第3章的逻辑所证明的那样。

## Lean 中的对应定义

在 Lean 中，命题可以对所有命题量化（@sec:sysf-impredicative）。因此，我们可以在 Lean 中写出这些定义，并证明它们等价于 Lean 的联结词，而不使用任何公理：

```lean
def ImpAnd (A B : Prop) : Prop := ∀ C : Prop, (A → B → C) → C
def ImpFalse : Prop := ∀ C : Prop, C

theorem impAnd_iff (A B : Prop) : ImpAnd A B ↔ A ∧ B :=
  Iff.intro (fun h => h (A ∧ B) (fun a b => ⟨a, b⟩))
    (fun ⟨a, b⟩ _ k => k a b)

theorem impFalse_iff : ImpFalse ↔ False :=
  Iff.intro (fun h => h False) (fun h => h.elim)

#print axioms impAnd_iff  -- does not depend on any axioms
```

`impAnd_iff`的第一个方向是取$C = A \wedge B$处的实例，以该对作为参数。

::: check chk:sysf-logic
1. 用上面的定义，写出类型$A \wedge B \to B \wedge A$的项。
2. 给出一个类型为$\exists Y.Y$的闭项，并说明这个公式为什么成立。
3. 为什么在消去$\exists$时，要求$Y$不在$C$中自由出现？
:::
