---
title: 函数
---

在 F1 中，从$A$到$B$的函数是一组有序对构成的集合，它是$A \times B$的子集（@def:function），其中$A$的每个元素恰好对应一对。在 Lean 中，函数是单独一类项，有单独一类类型。本节介绍如何写函数、应用函数和读函数的类型。

## 函数类型

::: definition def:typ-function-type (函数类型) {lean="none: the arrow is a primitive of the type theory"}
对于类型$\alpha$和$\beta$，**函数类型**$\alpha \to \beta$是从$\alpha$到$\beta$的函数的类型。如果$f : \alpha \to \beta$且$a : \alpha$，那么应用$f\,a$的类型是$\beta$。
:::

Lean 把`f`对`a`的应用写作`f a`，中间有一个空格，不加括号。括号只用于分组：`f (a + 1)`把`f`应用于`a + 1`，而`f a + 1`是把$1$加到`f a`上。

一个函数写作 `fun`。术语 `fun x => x ^ 2 + 1`是指将 `x`映射到 $x^2 + 1$的函数。这是一个 **lambda 抽象**：它从包含变量 `x`的项 `x ^ 2 + 1`中构造出一个函数。（该名称源自 Church 的记号 $\lambda x.\, x^2 + 1$[@church1940]。）Lean 输出 `fun x => ...`，编辑器接受 `↦`作为 `=>`的替代。

```lean
#check fun (x : ℕ) => x ^ 2 + 1
#eval (fun (x : ℕ) => x ^ 2 + 1) 3
def sq1 (x : ℕ) : ℕ := x ^ 2 + 1
#check sq1
#print sq1
```

```text
fun x => x ^ 2 + 1 : ℕ → ℕ
10
sq1 (x : ℕ) : ℕ
def sq1 : ℕ → ℕ :=
fun x => x ^ 2 + 1
```

命令 `def sq1 (x : ℕ) : ℕ := ...`是书写 `def sq1 : ℕ → ℕ := fun x => ...`的简写方式，而 `#print`展示了完整写法。变量 `x`被绑定：`fun x => x ^ 2 + 1`和`fun y => y ^ 2 + 1`是相同的函数，$\sum_i a_i$和$\sum_j a_j$是相同的和。

## 有两个参数的函数

一个有两个参数的函数先取第一个参数，返回一个接受第二个参数的函数。因此，加法在`ℕ`上的类型是`ℕ → ℕ → ℕ`，Lean将其读作`ℕ → (ℕ → ℕ)`：箭头向右结合。这种书写多个参数函数的方式称为*柯里化*，以哈斯凯尔·柯里命名。@fig:typ-function-arrow对此进行了图示。

::: figure fig:typ-function-arrow {fig=f4-typ-function-arrow width=1.0}
`ℕ → ℕ → ℕ`以嵌套盒子的形式出现。函数`Nat.add`接受`3`，返回函数`Nat.add 3`，其类型为`ℕ → ℕ`。该函数接受`4`，并返回`7`。因此，`Nat.add 3 4`是`(Nat.add 3) 4`。
:::

应用向左结合，箭头向右结合，方向相反：`Nat.add 3 4`就是`(Nat.add 3) 4`。这两条规则让彼此都容易读。有两个参数的函数可以先接受一个参数，再等第二个参数。

```lean
#check Nat.add
#check Nat.add 3
#eval Nat.add 3 4
#eval List.map (Nat.add 10) [1, 2, 3]
```

```text
Nat.add : ℕ → ℕ → ℕ
Nat.add 3 : ℕ → ℕ
7
[11, 12, 13]
```

最后一行给出了函数`Nat.add 10`到`List.map`，将其应用于列表的每个元素。函数是一个像其他项一样的术语，因此它可以作为参数，也可以是结果。

## 组合与计算

F1 中的复合$g \circ f$在 Lean 中是`g ∘ f`（类型`\circ`）。它也是一个函数，由`fun x => g (f x)`定义。

```lean
#eval ((fun (x : ℕ) => x + 1) ∘ (fun x => 2 * x)) 5
#reduce fun (f g : ℕ → ℕ) => g ∘ f
```

```text
11
fun f g x => g (f x)
```

命令`#eval`把项当作程序运行，并打印其值。命令`#reduce`按逻辑规则计算项，并把结果作为项打印。主要规则是*β 归约*：应用`(fun x => t) a`归约为`t`，其中用`a`替换`x`。这里`#reduce`展开`∘`并归约这个应用，然后停在`fun f g x => g (f x)`，因为它不知道`f`和`g`。两个命令对数字的结果一致，但得到结果的方式不同，@sec:typ-defeq会回到逻辑内部的计算。

::: example ex:typ-two-ways (写了两遍的两参数函数)
将$a$和$b$映射到$a^2 + b$的函数可以用两个变量表示，也可以用嵌套的`fun`表示。

```lean
def f2 (a b : ℕ) : ℕ := a ^ 2 + b
def f2' : ℕ → ℕ → ℕ := fun a => fun b => a ^ 2 + b
example : f2 = f2' := rfl
example : f2 3 = fun b => 9 + b := rfl
```

第三行说明两个定义给出同一个函数，`rfl`通过展开两者来证明。第四行将`f2`应用于一个参数，得到一个关于`b`的函数。
:::

Lean 中大多数函数会计算其值，而`#eval`会将其作为程序运行。Mathlib 中也存在一些无法通过程序计算的函数，例如某个基的选择或数列的极限。这些函数是基于公理构建的，Lean 会用`noncomputable`标记使用了这些公理的定义。第三章将再次涉及公理。

::: check chk:typ-functions
1. `fun (x : ℕ) (b : Bool) => if b then x else 0`的类型是什么？
2. Lean 如何读取`f a b + c`，以及如何读取`α → β → γ`？
3. `#reduce (fun (f : ℕ → ℕ) => f (f 1)) (fun x => x + 3)`会打印什么？
:::
