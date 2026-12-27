---
title: 公式与证明作为数据
---

取配对公理 $\forall x\, \forall y\, \exists z\, \forall w\, (w \in z \leftrightarrow w = x \vee w = y)$，把它写成不带字母的形式。我们把量词从外向内编号：第一个量词绑定变量 $0$，下一个绑定变量 $1$。于是它变成 $\forall\, \forall\, \exists\, \forall\, (3 \in 2 \leftrightarrow 3 = 0 \vee 3 = 1)$。没有丢失任何信息。现在一个公式是叶子上带数字的有限树，程序可以存储它、比较它，并数出它的符号个数。

## 公式是一个项

有两种方式让 Lean 知道配对。第一种方式是写一句程序的陈述：对类型 `ZFSet` 中的所有 $x$ 和 $y$，都存在一个具有该性质的 $z$。这句话可以证明，但程序无法问“它有多少个量词？”。

第二种方式是定义一个*公式类型*，配对公理是这个类型中的一个项，就像 $2$ 是 $\mathbb{N}$ 中的一个项一样。这是逻辑的**深层嵌入**。我们需要它，因为“不存在 CH 的证明”谈论的是作为对象的公式和证明。

Mathlib 为每种一阶语言都提供一个公式类型。其中配对公理的写法如下。

```lean
open FirstOrder Language

inductive MemRel : ℕ → Type
  | mem : MemRel 2

def setLang : Language := ⟨fun _ => Empty, MemRel⟩

abbrev F (n : ℕ) := setLang.BoundedFormula Empty n

def v {n : ℕ} (i : Fin n) : setLang.Term (Empty ⊕ Fin n) := .var (.inr i)

def mem {n : ℕ} (i j : Fin n) : F n :=
  Relations.boundedFormula₂ (L := setLang) MemRel.mem (v i) (v j)

def pairing : setLang.Sentence :=
  ∀' ∀' ∃' ∀' (mem 3 2 ⇔ ((v 3 =' v 0) ⊔ (v 3 =' v 1)) : F 4)
```

语言 `setLang` 没有函数符号，只有一个二元关系符号。`F n` 是其中变量 $0, \dots, n-1$ 可以自由出现的公式的类型。带小短横的符号，如 `∀'`，用来构造公式。它们不涉及真假。

真值有自己的定义。Mathlib 中的`M ⊨ φ`说，结构 `M` 满足 `φ`，这是按 @def:fol-satisfaction 递归定义的。要证明 `ZFSet ⊨ pairing`，展开这个定义，并使用 `ZFSet` 中关于有序对的定理。

## 证明也是一个项

Mathlib 中没有推导的类型。我们于 2026 年 12 月 25 日搜索了其 4.36.0 版的源代码。其中有公式、真值、理论和紧致性定理，但没有演算系统。所以我们自己写一个。为简洁起见，只取符号 $\bot$、$\in$、$=$、$\to$ 和 $\forall$。其余都是缩写：$\neg \varphi$ 是 $\varphi \to \bot$，$\exists x\, \varphi$ 是 $\neg \forall x\, \neg \varphi$，$\varphi \wedge \psi$ 是 $\neg(\varphi \to \neg \psi)$。

```lean
inductive Fml : ℕ → Type
  | fls {n} : Fml n
  | mem {n} (i j : Fin n) : Fml n
  | eq {n} (i j : Fin n) : Fml n
  | imp {n} (φ ψ : Fml n) : Fml n
  | all {n} (φ : Fml (n + 1)) : Fml n
```

这里我们从*内层*开始给变量编号，和 Lean 3 中的项目一样：在量词后面，新变量的编号是 $0$，原有变量的编号都加一。

从公式集合 $\Gamma$ 出发的推导使用八条规则。我们写 $\Gamma \vdash \varphi$，并把 $\Gamma, \varphi$ 写作 $\Gamma \cup \{\varphi\}$。

| 规则 | 如果 | 那么 |
|---|---|---|
| ax | $\varphi \in \Gamma$ | $\Gamma \vdash \varphi$ |
| 帝姆 | $\Gamma, \varphi \vdash \psi$ | $\Gamma \vdash \varphi \to \psi$ |
| impE | $\Gamma \vdash \varphi \to \psi$ 和 $\Gamma \vdash \varphi$ | $\Gamma \vdash \psi$ |
| 兰兰 | $\Gamma, \neg \varphi \vdash \bot$ | $\Gamma \vdash \varphi$ |
| allI | $\Gamma \vdash \varphi(x)$，其中 $x$ 是新变量 | $\Gamma \vdash \forall x\, \varphi(x)$ |
| 所有E | $\Gamma \vdash \forall x\, \varphi(x)$ | $\Gamma \vdash \varphi(y)$ |
| eqI（等号引入） | 无前提 | $\Gamma \vdash x = x$ |
| eqE | $\Gamma \vdash x = y$ 和 $\Gamma \vdash \varphi(x)$ | $\Gamma \vdash \varphi(y)$ |

该语言除了变量外没有其他术语，因此 allE 将变量$y$放入$\varphi$。在 Lean 中，这张表是一个含八行的定义。以下是包含$\to$和$\forall$的四行；完整内容见解答，最后一个问题的答案见下文。

```lean
  | impI {n} {Γ : Set (Fml n)} {φ ψ} : Prf (insert φ Γ) ψ → Prf Γ (imp φ ψ)
  | impE {n} {Γ : Set (Fml n)} {φ ψ} : Prf Γ (imp φ ψ) → Prf Γ φ → Prf Γ ψ
  | allI {n} {Γ : Set (Fml n)} {φ} : Prf (map Fin.succ '' Γ) φ → Prf Γ (all φ)
  | allE {n} {Γ : Set (Fml n)} {φ} (i) : Prf Γ (all φ) → Prf Γ (inst φ i)
```

在`allI`中，集合$\Gamma$向上移动一个数，因此变量$0$不出现在其中任何公式中。这就是书中“$x$是新的”这一条件，见@def:fnd-eigenvariable，以算术形式写出。在`allE`中，`inst φ i`就是$\varphi$，其中变量$i$取代了$0$。F2 的演算规则更多，因为它的符号更多。上述缩写可由这八条规则推出。有一点不同：没有自由变量时，我们的规则不能证明某物存在。ZFC 的公理断言了这一点，所以对 ZFC 来说没有变化。

::: example ex:fpax-derivation (没有集合包含所有集合。)
假设没有集合是自身的元素。那么没有集合包含所有集合：$\forall x\, \neg\, x \in x \ \vdash\ \forall x\, \neg \forall y\; y \in x$。@fig:fpax-syntax以树的形式展示了推导。固定$x$，并假设$\forall y\; y \in x$。取$y = x$中的元素$x \in x$。公理给出$\neg\, x \in x$，矛盾。在 Lean 中，该证明是一个与树形状相同的项。在`mem 0 1`中，数字$0$是$y$，而$1$是$x$。

```lean
theorem no_universal_set :
    Prf (n := 0) {all (neg (mem 0 0))} (all (neg (all (mem 0 1)))) :=
  .allI (.impI (.impE
    (.allE (φ := neg (mem 0 0)) 0 (.ax (.inr ⟨_, rfl, rfl⟩)))
    (.allE (φ := mem 0 1) 0 (.ax (.inl rfl)))))
```
:::

::: figure fig:fpax-syntax {fig=f9-fpax-syntax width=0.9}
@ex:fpax-derivation的推导。叶子在顶部，结论在底部。每个方框的右侧标有其规则。阴影部分的两个公式是我们用作假设的：公理，以及被 impI 移除的那个公式。
:::

## 独立性的陈述

::: definition def:fpax-independence-statement (独立语句)
设$T$为语句集，$\varphi$为语句。若从$T$不能推出$\varphi$，且从$T$不能推出$\neg \varphi$，则$\varphi$对$T$是*独立的*。
:::

```lean
def Independent (T : Set (Fml 0)) (φ : Fml 0) : Prop :=
  ¬ Prf T φ ∧ ¬ Prf T (neg φ)
```

需要用证明助手证明的定理是`Independent ZFC CH`。要完整陈述它，还需要两个定义：集合`ZFC : Set (Fml 0)`和语句`CH : Fml 0`。该集合是无限的，但定义很短。分离模式是一个*函数*，它接受一个公式并给出一个语句，该集合包含它的所有取值。在 Lean 3 中，这一行写作`theorem independence_of_CH : independent ZFC CH_f`，这两个定义分别在文件`zfc.lean`和`zfc_expanded.lean`中。

利用 Mathlib 已有的部分，我们可以陈述另一个定理：夏皮罗连续统假设在某些 ZFC 模型中成立，在另一些模型中不成立。由完备性定理（@thm:henk-completeness）可知，这两种说法等价，但你必须知道这个定理。

如何证明不存在推导？用可靠性（soundness）来证明。如果每条规则都从真公式得到真公式，那么从$T$出发的推导会得到一个公式，它在所有$T$为真的地方都为真（@thm:fnd-soundness）。因此，只需一个模型，使$T$为真而$\varphi$为假，就足够了（@cor:fnd-countermodel）。第12.5节再次证明了可靠性，只是用布尔代数中的值代替“真”和“假”。

::: check chk:fpax-syntax
1. 用数字写出$\exists x\, \forall y\, \neg\, y \in x$，一次从外向内数，一次从内向外数。
2. 如果`Fml`要描述 ZFC 的公式，为什么它不能有一条“对每个无穷公式列表给出一个公式”的规则？
3. 假设规则 allI 忘记了$x$是新的这一条件。那么可以从$\{x \in x\}$推出哪个公式？为什么这是错的？
4. 在解答中找出规则的完整 Lean 文本。哪一行说明一个公式可以由它自身推出？
:::
