---
title: 构造演算
---

立方体的顶角包含全部三种依赖形式。科坎与于埃把它作为程序、命题和证明的统一系统引入[@coquand1988]，Lean 的逻辑正源自于此。

::: definition def:dept-coc (构造演算)
**构造演算** $\lambda C$ 是具有种类 $*$ 和 $\square$ 的纯类型系统，带有公理 $* : \square$，以及四条规则 $(*, *)$、$(\square, *)$、$(*, \square)$ 和 $(\square, \square)$。
:::

::: lean def:dept-coc
:::

在 $\lambda C$ 中，$*$ 扮演 `Prop` 的角色，像 $\mathrm{Nat}$ 这样的数据类型也属于 $*$。规则 $(\square, *)$ 使 $*$ 成为非直谓的（@sec:sysf-impredicative）：$\Pi P{:}*.\,P \to P$ 对所有命题（包括它自身）进行量化，结果仍是一个命题。Lean 的 `Prop` 通过 $(s, \mathrm{Prop}, \mathrm{Prop})$ 规则（@fig:dept-pts）成为非直谓的，而它的宇宙 `Type u` 是直谓的。`LeanSorts` 的各个种类 `examples/F7/dept` 显示了这一区别：

```text
Π(P : Prop). P → P : Prop
Π(A : Type0). A → A : Type1
Π(A : Type0). Prop : Type1
```

系统 F 包含在 $\lambda C$ 中（@prop:dept-system-f），高阶逻辑也是如此。对 $A$ 的谓词是一个项 $P : A \to *$，依据 $(*, \square)$；对谓词的谓词具有类型 $(A \to *) \to *$，依据 $(\square, \square)$；对谓词的量词使用 $(\square, *)$。联结词的编码与系统 F 相同（@sec:sysf-logic）：
$$ \begin{gathered} \bot := \Pi C{:}*.\,C, \qquad A \wedge B := \Pi C{:}*.\,(A \to B \to C) \to C, \\ \exists x{:}A.\,P\,x := \Pi C{:}*.\,(\Pi x{:}A.\,P\,x \to C) \to C. \end{gathered} $$ {#eq:dept-hol}

莱布尼茨说，如果一件事物的每个性质也都是另一件事物的性质，那么两者相等。在 $\lambda C$ 中，这被定义为一个定义：
$$ \mathrm{Eq} := \lambda A{:}*.\,\lambda x{:}A.\,\lambda y{:}A.\,\Pi P{:}A \to *.\,P\,x \to P\,y, \qquad \mathrm{refl} := \lambda A{:}*.\,\lambda x{:}A.\,\lambda P{:}A \to *.\,\lambda h{:}P\,x.\,h. $$ {#eq:dept-leibniz}
检查器为两者都给出类型，并标明它们属于哪些角：

```text
λ(A : *). λ(x : A). λ(y : A). Π(P : A → *). P x → P y
  : Π(A : *). A → A → *
  in λC
λ(A : *). λ(x : A). λ(P : A → *). λ(h : P x). h
  : Π(A : *). Π(x : A). Π(P : A → *). P x → P x
  in λP2, λC
```

这个等式需要全部四条规则：$A \to *$ 使用 $(*, \square)$，关于 $P$ 的量词使用 $(\square, *)$，类型 $\Pi A{:}*.\,A \to A \to *$ 使用 $(\square, \square)$。自反性是一个证明，因此不需要 $(\square, \square)$。在 Lean 中，用 `Prop` 表示 $*$：

```lean
namespace Dept
def Leibniz {A : Type} (x y : A) : Prop := ∀ P : A → Prop, P x → P y
theorem Leibniz.refl {A : Type} (x : A) : Leibniz x x := fun _ h => h
theorem Leibniz.trans {A : Type} {x y z : A} (h : Leibniz x y) (k : Leibniz y z) :
    Leibniz x z :=
  fun P px => k P (h P px)
end Dept
```

对称性需要一个为特定目的而选定的性质（@exr:dept-leibniz）。

::: theorem thm:dept-coc-sn (构造演算的强规范化) {lean="none: the proof of strong normalization for the calculus of constructions is long"}
在 $\lambda C$ 中具有类型的每个项都是强规范化的。
:::

我们陈述这一定理，但不给出证明。科坎与于埃的证明推广了第六章的可归约候选（@thm:girsn-girard）[@coquand1988]。由 @thm:dept-cube 的第 1 部分，该定理涵盖全部八个角。它表明 $\lambda C$ 是一致的，因为不存在具有类型 $\bot$ 的闭范式（@exr:dept-coquand1988），并且它使转换成为可判定的（@sec:dept-checking）。

::: check chk:dept-coc
1. 在 $\lambda C$ 中，$\Pi P{:}*.\,P$ 是种类 $*$ 的项，还是种类 $\square$ 的项？
2. 将$A \vee B$以@eq:dept-hol的风格写出。
3. 计算 $\mathrm{Eq}\,A$ 的种类时，使用 $\lambda C$ 的哪条规则？
:::
