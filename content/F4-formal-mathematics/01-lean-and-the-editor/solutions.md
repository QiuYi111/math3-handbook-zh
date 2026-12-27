---
title: 答案与解法
---

## 检查题的答案

::: answer chk:ide-install
1. `elan`就是最底层本身。`lake build`从工具链中运行 Lake，并你的项目与 Mathlib 核对，因此它用到了全部四层。`lean --version`运行 elan 选定的工具链，并打印它的版本。
2. 关闭文件，使用“打开文件夹”功能打开项目文件夹（包含`lakefile.toml`的文件夹）。然后从该文件夹的文件列表中打开`Basic.lean`。
3. 例如：选择 Lean 和 Mathlib 的版本，维护一个含多个互相导入文件的项目并用`lake build`构建它，以及在没有网络连接的情况下工作。
:::

::: answer chk:ide-file
1. `#eval (3 : ℕ) - 5 + 5`打印`5`，因为在`ℕ`中差值$3 - 5$为$0$。`#eval (3 : ℤ) - 5 + 5`打印`3`。
2. `def`和`theorem`会新增一个名称。`example`检查一个命题及其证明，但不新增名称。`#check`、`#eval`和`#print`只是提问。
3. 输入`\forall x \in s, x \le 3`时，每个缩写后面空一格。编辑器会把它变成`∀ x ∈ s, x ≤ 3`。
:::

::: answer chk:ide-infoview
1. 变量是`x`和`y`，类型为`ℝ`。前提为`hx`和`hxy`。目标是`0 < y`。
2. 假设`hm`指出存在一个数`r`，满足`m = r + r`。在`obtain`之后，上下文中有这样一个数`a`，以及方程`ha`。这些内容恰好表达了`hm`所说的全部内容，且以`rw`可以使用的形式呈现。
3. 两个目标。Lean 将 `p ∧ q ∧ r`解读为 `p ∧ (q ∧ r)`，因此目标是 `p`和`q ∧ r`。对第二个目标进行第二次`constructor`，将其再次拆分。
:::

::: answer chk:ide-errors
1. (i) 类型不匹配：`Nat.le_refl 3`证明的是`3 ≤ 3`，但这里需要的是`2 ≤ 3`。(ii) 未知标识符，`add_zeroo`；正确的名称是`add_zero`。(iii) 未解决的目标：`left`留下目标`p`，没有东西能证明它。在`left`之后加上`exact hp`。
2. 第 12 行的第一个错误。后面的错误可能是由它引起的；修好第 12 行后，这个错误可能就消失了。
3. `main`的证明直接或间接地用到了一个包含`sorry`的声明。对`main`用到的定理运行`#print axioms`，沿着列出`sorryAx`的那些定理往下追，直到找到带有这条警告的声明。在项目文件中搜索`sorry`这个词也能找到它。
:::

::: answer chk:ide-project
1. 把`lakefile.toml`中的标签改为`rev`，并修改`lean-toolchain`中的工具链。运行`lake update`后，Lake 会生成新的`lake-manifest.json`。
2. `import MyProject.Sets.Basic`.
3. `lake exe cache get`命令，用于下载 Mathlib 的编译文件。
:::

::: answer chk:ide-help
1. 文档显示了最新的 Mathlib。该引理可能比你项目的版本更新，或者它可能有你项目尚未包含的新名称。（第三个原因：网站名称位于命名空间中，而你编写时未包含该命名空间。）
2. `#help tactic linarith`。将鼠标悬停在`linarith`上会显示同样的文档字符串。
3. 把这个定义复制到示例中，或用 Mathlib 中能展示同样问题的定义替换它。示例必须能在一个只含`import Mathlib`的空文件中运行，不依赖其他任何东西。
:::

## 答案

::: hint exr:ide-first-run
Lean 能对任意大小的自然数进行计算。
:::

::: solution exr:ide-first-run
信息视图显示了下面四个答案，每行一个。

```text
4
1267650600228229401496703205376
2 ^ 100 : ℕ
"Lean 4"
```

数字`2 ^ 100`的类型是`ℕ`，Lean 会以所需位数存储自然数。因此`#eval`计算出精确值，而不是像计算器那样四舍五入到固定位数。第`#check`行指定类型且不进行计算。最后一行连接三个字符串。
:::

::: hint exr:ide-type-symbols
这两个希腊字母是`\e`（或`\epsilon`）和`\de`（或`\delta`）。逆元符号为`⁻¹`，可输入为`\-1`。
:::

::: solution exr:ide-type-symbols
这十二个符号分别是 `→`（`\to`）、`ℝ`（`\R`）、`↦`（`\mapsto`）、`∀`（`\forall`）、`ε`（`\e`）、`∃`（`\exists`）、`δ`（`\de`）、`ℕ`（`\N`）、`∩`（`\cap`）、`⊆`（`\sub`）、`∪`（`\cup`）和`⁻¹`（`\-1`）。Lean 把这三行代码的类型打印如下。

```text
fun f a => ∀ ε > 0, ∃ δ > 0, ∀ (x : ℝ), |x - a| < δ → |f x - f a| < ε : (ℝ → ℝ) → ℝ → Prop
∀ (s t : Set ℕ), s ∩ t ⊆ s ∪ t : Prop
fun x => x⁻¹ : ℝ → ℝ
```

第一条，用文字表述：对每一个$\varepsilon > 0$，存在一个$\delta > 0$，使得每个满足$|x - a| < \delta$的$x$，都有$|f(x) - f(a)| < \varepsilon$。这就是$f$在$a$处连续的陈述。`#check`给出了函数的类型：这个函数以$f$和$a$为参数，返回这一陈述，即一个映射到`Prop`的函数。
:::

::: solution exr:ide-predict
Lean 打印出下面这些行。

```text
3
7 / 2
1
2
3
1 < 2 : Prop
```

`ℕ`中的除法向下取整，因此$7 / 2 = 3$。在`ℚ`中除法是精确的，Lean 把分数$7/2$打印为`7 / 2`。符号`%`表示余数，而在`ℤ`中余数从不为负：$-7 = 3 \cdot (-3) + 2$。在`ℕ`中，$2 - 3 = 0$，所以第五行是$0 + 3 = 3$。最后一行是一条语句，因此它的类型是`Prop`。
:::

::: solution exr:ide-goal-steps
目标发生如下变化。

1. 在第一条线之前，背景是`a b c : ℕ`、`h1 : a ∣ b`和`h2 : b ∣ c`，目标是`a ∣ c`。
2. 第一个`obtain`将`k : ℕ`和`hk : b = a * k`代入`h1`的位置。
3. 第二个`obtain`将`l : ℕ`和`hl : c = b * l`代入`h2`的位置。
4. 在`use k * l`之后，目标是`c = a * (k * l)`，目标的名字是`case h`。
5. 在`rw [hl, hk]`之后，目标是`a * k * l = a * (k * l)`。然后`ring`关闭它，没有目标剩下。
:::

::: hint exr:ide-fix-five
在第3题中，需要改变的部分是假设。在第5题中，该策略证明不了平方的情况。
:::

::: solution exr:ide-fix-five
1. 类型不匹配：`hab`证明了`a < b`，但期望的是`a ≤ b`。使用`hab.le`。
2. 未知的标识符：该引理是`mul_add`。
3. 策略失败：目标`x = 5`中没有`x + 0`，而`rw [h]`正是在找它。先化简`h`：`rw [add_zero] at h`把它变成`x = 5`。
4. 未解决的目标：`constructor`产生两个目标，`exact hq`只完成了第一个。请用`exact hp`证明第二个。
5. 策略失败：`linarith`只使用线性事实，无法用$x \geq 2$来给$x^2$定界。该命题是真的。策略`nlinarith`把假设彼此相乘，配以$(x - 2)(x - 2) \geq 0$，它就能找到证明。

```lean
example (a b : ℝ) (hab : a < b) : a ≤ b := hab.le

example (a b c : ℕ) : a * (b + c) = a * b + a * c := mul_add a b c

example (x : ℕ) (h : x + 0 = 5) : x = 5 := by
  rw [add_zero] at h
  exact h

example (p q : Prop) (hp : p) (hq : q) : q ∧ p := by
  constructor
  · exact hq
  · exact hp

example (x : ℝ) (hx : 2 ≤ x) : 4 ≤ x ^ 2 := by
  nlinarith
```
:::

::: solution exr:ide-sorry-hunt
只有`t1`会收到警告，因为只有`t1`包含单词`sorry`。定理`t2`使用了`t1`，`t4`使用了`t2`，所以两者都依赖于`sorryAx`。定理`t3`不依赖它，其证明不使用任何公理。

```text
warning: declaration uses `sorry`
't2' depends on axioms: [sorryAx]
't3' does not depend on any axioms
't4' depends on axioms: [sorryAx]
```

Mathlib 有引理`Nat.le_mul_self`，`exact?`能找到它。有了它，就不再有`sorryAx`。

```lean
theorem t1' (n : ℕ) : n ≤ n * n := Nat.le_mul_self n
```
:::

::: solution exr:ide-bullets
每个`constructor`产生两个目标，每个目标前有一个点。第二个点包含第二个`constructor`及其两个目标，位于更深一层。

```lean
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : p ∧ (q ∧ r) := by
  constructor
  · exact hp
  · constructor
    · exact hq
    · exact hr
```
:::

::: solution exr:ide-mwe
定义`u`和定理`u_pos`与这个失败无关。失败的原因是`linarith`无法证明$y \leq y^2$对所有自然数$y$成立，而`u n`就是这样一个自然数。所以一个三行的文件就能显示同样的错误，不用自己定义任何东西。

文件中有`import Mathlib`这一行，其下方是`example (x : ℕ) : x ≤ x ^ 2 := by linarith`。消息内容如下。

```text
linarith failed to find a contradiction
x : ℕ
a✝ : x ^ 2 < x
⊢ False
failed
```

@pit:ide-false-claim中的策略`nlinarith`证明了它；引理`Nat.le_self_pow`也能证明，该引理说明：当$n \neq 0$时，$a \leq a^n$。

```lean
example (x : ℕ) : x ≤ x ^ 2 := by
  nlinarith

example (x : ℕ) : x ≤ x ^ 2 := Nat.le_self_pow two_ne_zero x
```
:::

::: solution exr:ide-read-docs
Lean 打印出下面三条语句。

```text
@Finset.sum_range_succ : ∀ {M : Type u_1} [inst : AddCommMonoid M] (f : ℕ → M) (n : ℕ),
  ∑ x ∈ Finset.range (n + 1), f x = ∑ x ∈ Finset.range n, f x + f n
@Nat.lt_two_pow_self : ∀ {n : ℕ}, n < 2 ^ n
@Nat.lt_add_one_of_le : ∀ {n m : ℕ}, n ≤ m → n < m + 1
```

用文字表述：对$x$在$\{0, \dots, n\}$中求和$f(x)$，等于对$\{0, \dots, n - 1\}$求和再加上$f(n)$。每个自然数$n$都小于$2^n$。如果$a \leq b$，那么$a < b + 1$。第一个引理在模块`Mathlib.Algebra.BigOperators.Group.Finset.Basic`中，文件是`Mathlib/Algebra/BigOperators/Group/Finset/Basic.lean`。
:::

::: solution exr:ide-project
文件 `MyProject/Odd.lean`:

```lean
def oddSum (n : ℕ) : ℕ := ∑ i ∈ Finset.range n, (2 * i + 1)

theorem oddSum_eq (n : ℕ) : oddSum n = n ^ 2 := by
  induction n with
  | zero => simp [oddSum]
  | succ k ih =>
    rw [oddSum, Finset.sum_range_succ, ← oddSum, ih]
    ring
```

它从`import Mathlib`开始。文件`MyProject/OddUse.lean`从`import MyProject.Odd`开始，并包含下面这个定理。

```lean
theorem oddSum_hundred : oddSum 100 = 10000 := by
  rw [oddSum_eq]
  norm_num
```

文件`MyProject.lean`包含`import MyProject.Odd`和`import MyProject.OddUse`这两行。如果`Odd.lean`也导入了`MyProject.OddUse`，两个文件就相互导入，Lake 会报错并指出导入循环。文件只能使用在它之前检查过的内容，所以导入必须有先后顺序。
:::

::: hint exr:ide-twice-sum
对`n`作归纳。在归纳步骤中，`Finset.sum_range_succ`分出最后一项，`mul_add`把它展开，然后`ih`和`ring`完成证明。
:::

::: solution exr:ide-twice-sum
```lean
example (n : ℕ) : 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, mul_add, ih]
    ring
```

该命题带有因子2，是因为`ℕ`中的除法向下取整。带有$n(n + 1) / 2$的形式也成立，因为$n(n + 1)$是偶数，但其证明的每一步都要处理取整。带有因子2的形式只需`ring`。
:::

::: solution exr:ide-source
该引理在文件`Mathlib/Algebra/BigOperators/Group/Finset/Basic.lean`中。编辑器显示定理`prod_range_succ`，它说明$\{0, \dots, n\}$上的乘积等于$\{0, \dots, n - 1\}$上的乘积乘以$f(n)$。它上面的一行是`@[to_additive]`。这个属性由第一个定理生成第二个定理：每个乘积变成和，每个`*`变成`+`，这个定理是`Finset.sum_range_succ`。所以和的形式没有自己的源代码，点击会跳转到乘积的形式。第5章会更多地介绍`to_additive`。

它前面的定理是`prod_range_succ_comm`，是同样的命题，只是在乘积前加上$f(n)$。文件顶部的文档字符串标题为“大运算符”，其中说该文件证明了关于由`Finset`索引的乘积与求和定理。
:::

::: solution exr:ide-release-notes
答案取决于你选择的版本。对于每一条笔记内容，要问：之前能用的文件现在会不会失败。有四类内容会让文件失效：声明被重命名或删除；策略的结果变了（比如`simp`用到的引理）；选项的默认值变了；语法变了。新功能本身不会破坏任何东西。

用户在新版本上运行`lake build`就能发现变化。重命名的声明通常先保留一个已弃用的别名，其警告会指出新名称。策略变了，会在用到它的那一行出现策略失败或未解决的目标。

保留旧名称和旧行为需要付出维护成本，还会阻碍设计改进。Lean 4 没有保留 Lean 3 的语法 [@demoura2021]，整个 Mathlib 都必须迁移。所以社区会通过弃用标记和说明让每项变更看得见，各项目自己决定何时迁移。
:::
