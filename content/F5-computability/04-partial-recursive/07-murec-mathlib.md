---
title: “Mathlib”的模型
---

Mathlib 是 Lean 证明器[@mathlib2026]的数学库，它把可计算性建立在部分递归函数上，而不是建立在机器上。本节把它的定义与本章对照。下文中的名称已用`#check`对照本卷所用的 Mathlib 版本核对过。

## 部分取值

部分函数需要一种方式来表示某个值可能缺失。Mathlib 使用类型`Part α`：一个元素由一个命题`Dom`（它说明值存在）与一个值组成，该值在给定`Dom`的一个证明时给出。部分函数`ℕ →. ℕ`是函数`ℕ → Part ℕ`，而`x ∈ f n`表示`f n`有定义且其值为`x`。这就是第一章的$f(n) \downarrow$和$f(n) = x$。命题`Dom`不必是可判定的，对于搜索函数来说就不可判定：这正是部分函数的意义所在。

搜索是`Nat.rfind : (ℕ →. Bool) → Part ℕ`。它的值是最小的`n`，满足`true ∈ p n`，其中`p m`有定义，并且对每个`m < n`都有`false`；这个值就是谓词`p`的@def:murec-minimization。定义的两部分分别是定理`Nat.rfind_spec`（该值通过检验）和定理`Nat.rfind_min`（没有更小的数通过该检验）。

## 这个类

`Nat.Partrec : (ℕ →. ℕ) → Prop`是单变量的部分递归函数类。多个变量通过配对`Nat.pair`合并为一个，如第三章所述。它有八条规则：

- `zero`、`succ`以及`left`和`right`，一对的两半，`(Nat.unpair n).1`和`(Nat.unpair n).2`；
- `pair`: 由 `f` 和 `g` 得到函数 `n ↦ Nat.pair (f n) (g n)`；
- `comp`: 由 `f` 和 `g` 得到函数 `n ↦ f (g n)`；
- `prec`：在一对的后半部分上进行原始递归，递归步骤应用于 `Nat.pair a (Nat.pair y h)`；
- `rfind`：对`f (Nat.pair a n)`的第一个零点进行搜索`Nat.rfind`。

投影由`left`和`right`构成，多个函数的复合由`pair`构成。该类通过配对读取，属于@def:murec-partial-recursive。`Nat.Partrec'`作用于$k$个参数的向量，其规则与本章相近：每一个原始递归函数、复合以及对总函数的搜索（搜索变量在前）。它没有关于部分函数的原始递归规则，而`Nat.Partrec'.part_iff`证明了它产生的函数与`Partrec`相同，后者是适用于任意类型并将其编码为$\mathbb{N}$的版本。总函数具有`Computable f`，它说明`f`作为部分函数时是`Partrec`，而`Primrec`是第3章的原始递归类。

## 编码作为一种编程语言

类型`Nat.Partrec.Code`将各项变为数据。它的构造规则是上述规则：`zero`、`succ`、`left`、`right`、`pair`、`comp`、`prec`和`rfind'`，表示从给定数字开始的搜索。函数`Code.eval : Code → ℕ →. ℕ`给出了代码的意义，而`Code.exists_code`说明`Nat.Partrec f`成立当且仅当`f = Code.eval c`对某个代码`c`成立。因此`Code`是一种用于部分递归函数的编程语言，其解释器为`eval`。函数`Code.encodeCode`对代码进行编号，如同@prop:rgm-numbering对寄存器程序进行编号。

@fig:murec-code-tree画出了代码`prec Code.id (comp succ (comp right right))`，其中`Code.id = pair left right`。输入`Nat.pair a n`时，它从`a`开始，共$n$步，每一步都加上$1$，因此计算出$a + n$。它在`encodeCode`编码下的编号是$1\,215\,777\,621$。

::: figure fig:murec-code-tree {fig=f5-murec-code-tree width=1.0}
`prec Code.id (comp succ (comp right right))` 作为 `Nat.Partrec.Code` 的树。将 `Code.id = pair left right` 应用于 `a` 并返回结果。该步骤读取 `Nat.pair a (Nat.pair y h)` 右半部分的右半部分，即 `h`，并加上 $1$。在 `Nat.pair 3 4` = $19$ 时得到 $7$。每个节点旁标注其在 `encodeCode` 中的编号：根节点处为 $1$、$2$、$3$、$48$、$66$、$17\,434$ 和 $1\,215\,777\,621$。
:::

函数`Code.evaln : ℕ → Code → ℕ → Option ℕ`是带有预算@alg:murec-eval的求值器。当`c`在`n`上的运行在预算`k`内完成时，`evaln k c n`等于`some x`；否则，`none`成立；Mathlib的预算也限制了调用的输入，这些输入必须低于`k`。定理`evaln_sound`和`evaln_complete`说明`x ∈ eval c n`当且仅当存在`k`使得`evaln k c n = some x`成立，且`evaln_mono`表明更大的预算会保持答案不变。对于@fig:murec-code-tree在`Nat.pair 3 4`上的代码，预算$1\,000$得到`none`，预算$2\,000$得到`some 7`：该步骤在`Nat.pair 3 (Nat.pair 3 6)`=$1\,524$上被调用，且预算必须超过它。

## 证明如何遵循本章内容

定理`Code.primrec_evaln`说明：作为预算、代码和输入的函数，`evaln`是原始递归的。这正是@thm:murec-step-primitive和谓词$T$的作用：有界运行是原始递归的，而对预算做无界搜索，就能得到每个部分递归函数。Mathlib 中“解释器本身是部分递归的”这一证明，即定理`Code.eval_part`，正是这样通过`evaln`完成的；因此它就是第6章意义下的通用函数。

另一个方向，即从项到机器，是`Turing.PartrecToTM2.tr_eval`。它把代码编译成一台带多个栈的机器，并证明：恰好当代码有定义时，机器才停机并输出`eval`的值。它使用的代码是`Turing.ToPartrec.Code`的代码，这是基于数列表而非数对的变体，所以它是@thm:murec-recursive-computable在一种稍有不同的语言中的类比，而不是`Nat.Partrec.Code`本身的类比。

::: check chk:murec-mathlib
1. `Code.eval Code.id (Nat.pair 5 2)`是什么？
2. `Nat.Partrec`的哪条规则取代了本章中的复合$g \circ (f_1, f_2)$？是怎样取代的？
3. 虽然值有定义，为什么`evaln 20`作用于`Nat.pair 3 4`处@fig:murec-code-tree的代码时却给出`none`？
:::
