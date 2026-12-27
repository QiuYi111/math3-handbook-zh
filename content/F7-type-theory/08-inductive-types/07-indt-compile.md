---
title: 从模式匹配到递归器
---

Lean 用户用模式匹配定义函数，并在更小的参数上进行递归调用。Lean 把该定义转换为由递归器构成的项，因此内核只需检查递归器和ι步。本节跟随结构递归（structural recursion）和良基递归（well-founded recursion）的转换过程。

## 通过`brecOn`进行结构递归

取按匹配给出的定义

```lean
def double : Nat → Nat
  | 0 => 0
  | n + 1 => double n + 2
#print double   -- def double : ℕ → ℕ := fun x => Nat.brecOn x double._f
```

再打印 Lean 在此过程中生成的函数`double._f`（@fig:indt-compile）。递归调用`double n`变成了`x.1`，即`x : Nat.below (n + 1)`的第一个元素。类型`Nat.below`由递归器定义为`Nat.rec PUnit (fun n n_ih => motive n ×' n_ih)`，因此`Nat.below n`保存函数在`n - 1`，…，`0`处的值。`Nat.brecOn`每轮执行一次`Nat.rec`，算出`n`处的值及对应的元组，匹配变成`Nat.casesOn`。

::: figure fig:indt-compile {fig=f7-indt-compile width=1.0}
按匹配给出的定义，以及 Lean 由此产生的递归器项。递归调用`double n`成为表`x : Nat.below (n + 1)`的第一项`x.1`，而`Nat.brecOn`通过`Nat.rec`填满该表。
:::

表里保存了所有更小参数上的值，因此一次调用可以跳过多个构造器。对于列表，`List.below l`是`List.rec PUnit (fun head tail tail_ih => motive tail ×' tail_ih) l`，即`l`所有尾部的值。

::: proposition prop:indt-compile (用递归器实现结构递归)
设`motive : List α → Sort v`和`F : (l : List α) → List.below l → motive l`。用`List.rec`定义$\mathit{go} : (l : \mathrm{List}\,\alpha) \to \mathrm{motive}\,l \times \mathrm{List.below}\,l$，其中
$$ \mathit{go}\,[\,] = \langle F\,[\,]\,(), () \rangle, \qquad \mathit{go}\,(x :: t) = \langle F\,(x :: t)\,(\mathit{go}\,t),\ \mathit{go}\,t \rangle, $$
并设$g\,l$为$\mathit{go}\,l$的第一个元素。设$b_{[\,]} = ()$和$b_{x :: t} = \langle g\,t, b_t \rangle$。那么，由ι步和投影，对每个构造器给出的列表$l$，$\mathit{go}\,l$都归约为$\langle g\,l, b_l \rangle$，并且
$$ g\,l \equiv F\,l\,b_l. $$
:::

::: proof
$\mathit{go}\,(x :: t)$的第二个元素的类型是$\mathrm{motive}\,t \times \mathrm{List.below}\,t$，经一个ι步就是$\mathrm{List.below}\,(x :: t)$，所以该定义有类型。对$l$的长度归纳证明$\mathit{go}\,l \equiv \langle g\,l, b_l \rangle$。对于$[\,]$，ι规则给出$\mathit{go}\,[\,] \equiv \langle F\,[\,]\,(), () \rangle$，其第一个元素是$g\,[\,]$，且$b_{[\,]} = ()$。对于$x :: t$，ι规则给出$\mathit{go}\,(x :: t) \equiv \langle F\,(x :: t)\,(\mathit{go}\,t), \mathit{go}\,t \rangle$，由归纳假设得$\mathit{go}\,t \equiv \langle g\,t, b_t \rangle = b_{x :: t}$。所以第一个元素是$g\,(x :: t) \equiv F\,(x :: t)\,b_{x :: t}$，第二个是$b_{x :: t}$。
:::

::: lean prop:indt-compile
:::

所以，递归调用落在参数尾部上的定义，对某个合适的$F$可写成$g$。对第$k$个尾部的调用，要进入第二个元素，再取$b$的第一个元素，这需要$k - 1$步。Lean 就是这样构造`List.brecOn`的。对于

```lean
def alt : List Int → Int
  | [] => 0
  | [a] => a
  | a :: b :: l => a - b + alt l
example : alt [5, 3, 2] = 4 := rfl
```

调用`alt l`落在`a :: b :: l`的第二个尾部上，而`#print alt._f`把它显示为`x.2.1`。`rfl`能成立，是因为每一步都是ι步或投影。

## 良基递归

`n` 的二进制位数在 `n / 2` 上调用自身，`n` 不是由构造子构造的一部分。Lean 要求一个递减的度量，并根据 `<` 在 ℕ 上的良基性构造该函数：

```lean
def bits (n : Nat) : Nat :=
  if n = 0 then 0 else bits (n / 2) + 1
termination_by n
decreasing_by omega
example : bits 6 = 3 := by simp [bits]
```

这里`#print bits`显示了`@[irreducible] def bits : ℕ → ℕ := WellFounded.Nat.fix ...`，而`rfl`和`decide`都不能证明`bits 6 = 3`；`simp`用到的是 Lean 为这个定义证明的方程。原因在于良基关系背后的谓词：可达性。

```text
inductive Acc {α : Sort u} (r : α → α → Prop) : α → Prop where
  | intro (x : α) (h : (y : α) → r y x → Acc r y) : Acc r x
```

当它下面的所有元素都可达时，这个元素就是可达的；`WellFounded r`断言每个元素都可达。`Acc r x`的证明是一棵树，根为`x`，对每个满足`r y x`的`y`都有一棵子树`Acc r y`（@fig:indt-acc）。

::: figure fig:indt-acc {fig=f7-indt-acc width=1.0}
3 在 ℕ 上关于 `<` 的可访问树。每个节点 $n$ 都有一条分支指向每个 $m < n$，每条分支最终终止于叶节点 0。`Acc` 的递归沿着该树进行。
:::

::: proposition prop:indt-acc (对可达性的递归处理)
设 `r : α → α → Prop` 和 `C : α → Sort v`。
1. 若`Acc r x`，则对任意$i$均不存在满足$r\,x_{i+1}\,x_i$的序列$x = x_0, x_1, x_2, \dots$。
2. 设$\mathit{wf} : \mathrm{WellFounded}\,r$和$F : (x : \alpha) \to ((y : \alpha) \to r\,y\,x \to C\,y) \to C\,x$。那么由`Acc.rec`给出的函数$\mathit{fix}$，其情形$\lambda x\,h\,\mathit{ih}.\,F\,x\,\mathit{ih}$作用于证明$\mathit{wf}\,x$，满足
$$ \mathit{fix}\,x = F\,x\,(\lambda y\,\_.\,\mathit{fix}\,y) $$
对每一个$x$，作为命题等式。
:::

::: proof
1. 对`Prop`使用`Acc.rec`，动机是“不存在从$x$开始的递减序列”。在`intro x h ih`情形中，从$x$开始的序列满足$r\,x_1\,x$，而$\mathit{ih}\,x_1$说明不存在从$x_1$开始的递减序列，但$x_1, x_2, \dots$正是这样一个序列。
2. 记$\phi\,x\,a = \mathrm{Acc.rec}\,(\lambda x\,h\,\mathit{ih}.\,F\,x\,\mathit{ih})\,a$为$a : \mathrm{Acc}\,r\,x$，使$\mathit{fix}\,x = \phi\,x\,(\mathit{wf}\,x)$成立。`Acc`的ι规则给出$\phi\,x\,(\mathrm{intro}\,x\,h) \equiv F\,x\,(\lambda y\,p.\,\phi\,y\,(h\,y\,p))$。对$a$按`Prop`分类讨论，对每个$a : \mathrm{Acc}\,r\,x$证明$\phi\,x\,a = F\,x\,(\lambda y\,\_.\,\mathit{fix}\,y)$，然后取$a = \mathit{wf}\,x$。对于$a = \mathrm{intro}\,x\,h$，`Acc r y`的证明$h\,y\,p$和$\mathit{wf}\,y$按定义相等，因为证明无关性是 Lean 定义相等性的规则。因此$\lambda y\,p.\,\phi\,y\,(h\,y\,p) \equiv \lambda y\,\_.\,\mathit{fix}\,y$，ι规则给出结论。
:::

::: lean prop:indt-acc
:::

第二部分的方程是定理，而不是一步规则：`Acc`的ι规则只在证明`intro x h`上触发，而$\mathit{wf}\,x$可能用到不归约为`intro`的引理和公理。Lean 有`WellFounded.fix`和方程`WellFounded.fix_eq`，上面的`bits`用的是 ℕ 上的变体。手动计算：

```lean
noncomputable def bits' : Nat → Nat :=
  WellFounded.fix (wellFounded_lt (α := Nat)) fun n r =>
    if h : n = 0 then 0 else r (n / 2) (Nat.div_lt_self (Nat.pos_of_ne_zero h) (by decide)) + 1
theorem bits'_eq (n : Nat) : bits' n = if n = 0 then 0 else bits' (n / 2) + 1 := by
  rw [bits', WellFounded.fix_eq]
  split <;> rfl
```

这里`rfl`在`bits' 6 = 3`上失效，但用`bits'_eq`并以`decide`推导的四次重写可以证明它：`alt`的结构递归在内核中计算，而`bits'`的良基递归只通过其方程计算。因此，Lean 将这类定义标记为不可约，并优先选择结构递归。第10章会回到`Acc`：它虽然存在于`Prop`中，却可消去到任何`Sort`。
