---
title: Σ型
---

一个具有某些长度的向量是一对数$n$和一种类型的向量$\mathrm{Vec}\,n$。乘积$A \times B$无法表达这一点，因为其第二部分的类型是固定的。Σ型是具有依赖性第二部分的乘积。

::: definition def:dept-sigma (Σ型)
设 $\Gamma \vdash A : \mathrm{Type}$ 和 $\Gamma, x : A \vdash B : \mathrm{Type}$。**Σ型** $\Sigma x{:}A.B$是具有 $(a, b)$ 的数对类型，其中满足 $a : A$ 和 $b : B[x := a]$。其规则为
$$ \dfrac{\Gamma \vdash A : \mathrm{Type} \quad \Gamma, x : A \vdash B : \mathrm{Type}}{\Gamma \vdash \Sigma x{:}A.B : \mathrm{Type}}\ \Sigma\mathrm{F} \qquad \dfrac{\Gamma \vdash a : A \quad \Gamma \vdash b : B[x := a]}{\Gamma \vdash (a, b) : \Sigma x{:}A.B}\ \Sigma\mathrm{I} $$
$$ \dfrac{\Gamma \vdash p : \Sigma x{:}A.B}{\Gamma \vdash \mathrm{fst}\,p : A}\ \Sigma\mathrm{E}_1 \qquad \dfrac{\Gamma \vdash p : \Sigma x{:}A.B}{\Gamma \vdash \mathrm{snd}\,p : B[x := \mathrm{fst}\,p]}\ \Sigma\mathrm{E}_2 $$
运用计算规则$\mathrm{fst}\,(a, b) \to a$和$\mathrm{snd}\,(a, b) \to b$。依赖消除规则是该规则
$$ \dfrac{\Gamma, z : \Sigma x{:}A.B \vdash C : \mathrm{Type} \quad \Gamma, x : A, y : B \vdash c : C[z := (x, y)] \quad \Gamma \vdash p : \Sigma x{:}A.B}{\Gamma \vdash \mathrm{rec}_{z.C}(x.y.c,\ p) : C[z := p]}\ \Sigma\mathrm{E} $$
依照计算规则$\mathrm{rec}_{z.C}(x.y.c,\ (a, b)) \to c[x := a, y := b]$。在$\mathrm{rec}_{z.C}(x.y.c,\ p)$中，变量$z$在$C$中被绑定，而$x, y$在$c$中被绑定。
:::

::: lean def:dept-sigma
:::

当$x$在$B$中不自由时，Σ型是积型$A \times B$。第二个投影的类型使用第一个。对于$p : \Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$，$\mathrm{snd}\,p : \mathrm{Vec}\,(\mathrm{fst}\,p)$。@fig:dept-sigma将Σ型表示为类型的家族。

::: figure fig:dept-sigma {fig=f7-dept-sigma width=1.0}
Σ型$(n : \mathrm{Nat}) \times \mathrm{Fin}\,(n + 1)$作为覆盖$\mathrm{Nat}$的纤维族。在每一个$n$上方，存在类型$\mathrm{Fin}\,(n + 1)$，其形式为一组$n + 1$个项构成的列。Σ型的每一项是某列中的一个点：对$(3, 2)$位于覆盖$3$的列中，且$\mathrm{fst}$下降至其底点。
:::

消去函數$\Sigma\mathrm{E}$對所有對稱對定義了一個函數，其值由$(x, y)$決定，具有可依賴於該對的類型$C$。

::: proposition prop:dept-projections (从消去子出发的投影)
在一个包含$\Sigma\mathrm{F}$、$\Sigma\mathrm{I}$和$\Sigma\mathrm{E}$的系统中，定义
$$ \mathrm{fst}\,p := \mathrm{rec}_{z.A}(x.y.x,\ p), \qquad \mathrm{snd}\,p := \mathrm{rec}_{z.B[x := \mathrm{fst}\,z]}(x.y.y,\ p). $$
然后规则$\Sigma\mathrm{E}_1$和$\Sigma\mathrm{E}_2$成立，以及它们的计算规则也成立。
:::

::: proof
对于$\mathrm{fst}$取$C = A$。$c$的前提是$\Gamma, x : A, y : B \vdash x : A$，结论是$\mathrm{fst}\,p : A$，且$\mathrm{fst}\,(a, b) = \mathrm{rec}_{z.A}(x.y.x,\ (a, b)) \to x[x := a, y := b] = a$。

对于$\mathrm{snd}$取$C = B[x := \mathrm{fst}\,z]$。$c$的前提要求$y : B[x := \mathrm{fst}\,(x, y)]$，而$\mathrm{fst}\,(x, y)$计算得$x$，因此这类形式在计算上等于$B$。结论是$\mathrm{snd}\,p : B[x := \mathrm{fst}\,p]$，且$\mathrm{snd}\,(a, b)$以同样的方式计算为$b$。
:::

::: lean prop:dept-projections
:::

逆命题需要 η 规则：$p$等于$(\mathrm{fst}\,p, \mathrm{snd}\,p)$在计算上（@exr:dept-elim-from-proj）。具有投影的 Σ 类型，或具有依赖消去规则的 Σ 类型，称为强和类型。

在命题作为类型的观点中，一个$\Sigma x{:}A.\,P\,x$类型的项是证明存在一个具有$P\,x$的$x$，而$\mathrm{fst}$返回其见证。弱和仅包含一个消去规则，其类型为$C$，其中$z$不是自由的。在$C := A$的情况下，它仍然给出$\mathrm{fst}$，但不给出$\mathrm{snd}$。

lean 有四种 Σ 类型，它们在两个部分的类型上有所不同：

```lean
example : (n : Nat) × Vector Nat n := ⟨2, #v[0, 0]⟩
example : (n : Nat) ×' Vector Nat n := ⟨2, #v[0, 0]⟩
example : { n : Nat // n > 2 } := ⟨3, by decide⟩
example : ∃ n : Nat, n > 2 := ⟨3, by decide⟩
example (h : ∃ n : Nat, n > 2) : ∃ n : Nat, n > 1 :=
  h.elim fun n hn => ⟨n, by omega⟩
```

`Sigma`包含于宇宙`Type u`和`Type v`之中，`PSigma`存在于任何类型中，`Subtype`将一个术语与其关于该术语的证明配对，而`Exists`本身是一个命题。前三个是强和类型。`Exists`弱于弱和类型：`Exists.elim`仅提供命题的证明，因此甚至不会产生见证值。

::: proposition prop:dept-exists (“存在”没有第一个投影。)
在Lean中，并不存在一个函数`w : (∃ n : Nat, True) → Nat`，使得`w ⟨n, trivial⟩ = n`对每个`n : Nat`成立。
:::

::: proof
在Lean中，任何命题的两个证明都是相等的（@prop:typ-proof-irrelevance），因此命题`∃ n : Nat, True`的证明`⟨0, trivial⟩`和`⟨1, trivial⟩`是相等的。如果`w`存在，那么`0 = w ⟨0, trivial⟩ = w ⟨1, trivial⟩ = 1`，但`0 ≠ 1`在`Nat`中。
:::

::: lean prop:dept-exists
:::

一个返回见证值为数字的 `match` 会失败：递归器 `Exists.casesOn` 只能消去到 `Prop`（@exr:dept-exists-snd）。

::: check chk:dept-sigma
1. $(\mathrm{zero}, \mathrm{nil})$在$\Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$中的两个投影的类型是什么？
2. `Sigma`、`PSigma`、`Subtype`和`Exists`中，哪一项允许命题作为第一部分的类型？
:::
