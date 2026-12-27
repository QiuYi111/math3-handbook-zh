---
title: 答案与解法
---

## 检查题的答案

::: answer chk:mlib-what
1. Lean会为许多命令自动生成声明，例如`match`的辅助定义和递归定义的方程。没有人写过它们，如果把它们算进去，库看起来会比实际更大。
2. 一个定义只有在与它相关的事实结合时才有用。每一个新概念都伴随着许多小引理：它与加法的关系、与顺序的关系、与各种映射及特殊情形的关系。
3. 一个拉取请求等待期间，其他变更也会被合并。两个各自都能单独构建通过的变更，合并后可能一起让库出错。Bors在当前主分支之上构建，所以主分支始终能构建。
:::

::: answer chk:mlib-folders
1. 连续函数在`Topology`，导数在`Analysis`（在`Analysis/Calculus`），质数在`Data/Nat/Prime`，深层理论在`NumberTheory`。
2. Lean在处理命令时报告错误`Unknown constant`，所以`#eval`根本不会运行：双反引号在那个时候检查名称。名称`nat.prime`是mathlib3的；Mathlib 4写作`Nat.Prime`。
3. 行列式需要对排列求和，还需要关于排列的事实。`Data/Matrix`保存了基本数据，使许多文件能以很低的代价导入它，而排列理论会让它变得昂贵。
:::

::: answer chk:mlib-imports
1. `Mathlib.Logic.Basic`保持深度 0，`Mathlib.Order.Basic`保持深度 1。`Mathlib.Algebra.Group`现在导入一个深度为 1 的文件，因此其深度为 2，`Mathlib.Algebra.Order`导入深度为 1 和 2 的文件，因此其深度为 3。
2. 每个文件的深度至少比另一个大1，因此它会大于自身。没有哪个数具有这种性质。程序遇到错误`import cycle through ...`时停止，Lean拒绝第二次导入。
3. 只有这个文件本身。在图里它上面没有别的文件，所以没有其他文件依赖它。
:::

::: answer chk:mlib-namespaces
1. 这意味着`F4.double`。在命名空间外部，你写`F4.double`，或在`open F4`后写`double`。
2. `Function.Injective.comp hf hg`，因为`hf`的类型以`Function.Injective`为头。该定理说明：当`f`和`g`是单射时，`f ∘ g`也是单射。
3. `h`的类型是`LT.lt a b`，因此Lean查找`LT.lt.trans`，它是`lt_trans`的别名。作者只需知道`h`是一个严格不等式。
:::

::: answer chk:mlib-naming
1. `mul_comm`和`add_nonneg`。两者在Mathlib中都存在，陈述如下。
2. `m < n.succ ↔ m ≤ n`：左边按这个顺序是`lt`和`succ`，`iff`随之成立。
3. `a / a = 1`需要`a ≠ 0`，因为`0 / 0 = 0`在Lean中成立。`#check div_self`的输出显示了假设`(h : a ≠ 0)`。
:::

::: answer chk:mlib-style
1. 警告允许构建继续进行，因此缺陷会不断累积。作为错误，缺陷会在持续集成（CI）中终止构建，且直到作者修复该问题或在该声明处标注`@[nolint ...]`并附上理由，拉取请求才可被合并。
2. `simp`将`x * 1`改写为`x`，先通过`mul_one`，因此当`simp`查找时左侧项不会出现。该规则应针对`x`表述。
3. 删除会立即中断所有使用该名称的项目。别名让每个项目有时间迁移，并向项目告知新名称。
:::

## 解答

::: solution exr:mlib-guess-ten
```lean
#check add_comm
#check mul_assoc
#check add_zero
#check mul_zero
#check sub_self
#check lt_trans
#check le_antisymm
#check abs_nonneg
#check add_pos
#check lt_irrefl

example (a b : ℝ) (ha : 0 < a) (hb : 0 < b) : 0 < a + b := add_pos ha hb
```

十个名字都存在。其中两个有意外之处。`mul_assoc`陈述的是`a * b * c = a * (b * c)`：Lean把`a * b * c`读作`(a * b) * c`，所以该定理是从左结合形式推出右结合形式，与所给事实的方向相反。而`add_pos`在固定版本中的陈述更一般，是`b < c → 0 < a → b < c + a`。所给事实是它的特例$b = 0$，`add_pos ha hb`就能证明它，因为Lean通过合一找到了这个特例。
:::

::: solution exr:mlib-find-files
```lean
open Lean in
/-- The module that declares the constant `n`. -/
def F4.moduleOf (n : Name) : CoreM Name := do
  let env ← getEnv
  let some i := env.getModuleIdxFor? n | throwError "{n} is not imported"
  return env.header.moduleNames[i.toNat]!

#eval F4.moduleOf ``Finset.card
#eval F4.moduleOf ``Real.sqrt
#eval F4.moduleOf ``Matrix.det
#eval F4.moduleOf ``Nat.gcd
#eval F4.moduleOf ``ZMod
```

```text
`Mathlib.Data.Finset.Card
`Mathlib.Analysis.Real.Sqrt
`Mathlib.LinearAlgebra.Matrix.Determinant.Basic
`Init.Data.Nat.Gcd
`Mathlib.Data.ZMod.Defs
```

平方根在`Analysis`中，因为Mathlib从实数的顺序性和完备性出发，借助分析工具来定义它。`Nat.gcd`在Lean本身中，位于`Init`，因为Lean需要它来进行自身的算术运算。
:::

::: solution exr:mlib-read-header
（a）`Mathlib.Algebra.Order.Ring.Lemmas`、`Mathlib.Data.Nat.Prime.Defs`和`Mathlib.Tactic.NormNum`，以及这些文件所导入的所有文件。

(b) `B`可以使用该文件自身的公开声明，以及它导入的两个文件中的声明`public import`。对`Mathlib.Tactic.NormNum`的直接导入仅对该文件有效，因此`B`必须自行导入它才能使用。

（c）它导入文件的最大深度加一：$55 + 1 = 56$。
:::

::: solution exr:mlib-dot-read
```lean
section

variable (a b c : ℝ) (h : a ≤ b) (h' : b ≤ c) (p : ℕ) (hp : p.Prime)

#check h.trans h'
#check h.antisymm
#check hp.two_le
#check hp.pos
#check p.succ

end
```

```text
LE.le.trans h h' : a ≤ c
LE.le.antisymm h : b ≤ a → a = b
Nat.Prime.two_le hp : 2 ≤ p
Nat.Prime.pos hp : 0 < p
p.succ : ℕ
```

`h.trans h'`是`LE.le.trans h h'`，这是`a ≤ c`的一个证明。`h.antisymm`是`LE.le.antisymm h`，它仍在等待`b ≤ a`的证明，然后得出`a = b`。`hp.two_le`和`hp.pos`是`Nat.Prime.two_le hp`和`Nat.Prime.pos hp`。`p.succ`是数字`Nat.succ p`，Lean将其打印为`p.succ`。
:::

::: solution exr:mlib-names-to-statements
`mul_self_nonneg a : 0 ≤ a * a`.`Nat.lt_succ_iff : m < n.succ ↔ m ≤ n`.`neg_add_cancel a : -a + a = 0`.`abs_sub_comm a b : |a - b| = |b - a|`.`Nat.le_of_lt_succ : m < n.succ → m ≤ n`. 每一项都与`#check`在第5.5节或更早的输出一致：

```lean
#check abs_sub_comm
#check Nat.le_of_lt_succ
```

```text
abs_sub_comm.{u_1} {α : Type u_1} [Lattice α] [AddGroup α] (a b : α) : |a - b| = |b - a|
Nat.le_of_lt_succ {m n : ℕ} : m < n.succ → m ≤ n
```
:::

::: solution exr:mlib-import-chain
一条链有七个步骤：

```text
Mathlib.LinearAlgebra.Dimension.Finrank
→ Mathlib.LinearAlgebra.Dimension.Basic
→ Mathlib.Data.Set.Card
→ Mathlib.SetTheory.Cardinal.Finite
→ Mathlib.Data.ZMod.Defs
→ Mathlib.Data.Nat.ModEq
→ Mathlib.Data.Int.GCD
→ Mathlib.Order.Basic
```

不存在更短的链：从第一个文件出发搜索导入图，得到最少需要七步。深度给出的界较弱。`Dimension.Finrank`的深度为69，`Order.Basic`的深度为20。每一步至少把深度降低1（@prop:mlib-depth），但一步也可能降低更多，所以仅凭深度，一条链可以只有一步。深度给出的最长链长度上界是49步。
:::

::: solution exr:mlib-namespace-file
```lean
namespace F4.Seq

/-- The sum of the first n odd numbers. -/
def oddSum : ℕ → ℕ
  | 0 => 0
  | n + 1 => oddSum n + (2 * n + 1)

theorem oddSum_eq_sq (n : ℕ) : oddSum n = n ^ 2 := by
  induction n with
  | zero => rfl
  | succ n ih =>
    rw [oddSum, ih]
    ring

end F4.Seq

example : F4.Seq.oddSum 10 = 100 := F4.Seq.oddSum_eq_sq 10

open F4.Seq in
example : oddSum 7 = 49 := oddSum_eq_sq 7
```
:::

::: solution exr:mlib-section-variables
```lean
section

variable {α : Type*} [LinearOrder α] (a b c : α)

theorem F4.min_le_left' : min a b ≤ a := min_le_left a b

theorem F4.min_comm' : min a b = min b a := min_comm a b

theorem F4.max_le_iff' : max a b ≤ c ↔ a ≤ c ∧ b ≤ c := max_le_iff

end

#check F4.min_le_left'
#check F4.min_comm'
#check F4.max_le_iff'
```

```text
F4.min_le_left'.{u_1} {α : Type u_1} [LinearOrder α] (a b : α) : min a b ≤ a
F4.min_comm'.{u_1} {α : Type u_1} [LinearOrder α] (a b : α) : min a b = min b a
F4.max_le_iff'.{u_1} {α : Type u_1} [LinearOrder α] (a b c : α) : max a b ≤ c ↔ a ≤ c ∧ b ≤ c
```

前两个定理接受`α`（类型类实例）、`a`和`b`，但不接受`c`，因为它们的陈述用不到它。第三个定理接受全部三个。
:::

::: solution exr:mlib-lint-repair
有四处缺陷。定义`sq`没有文档字符串，`sq_pos`有未使用的参数`m`。simp规则`sq_add_zero`的左边是`sq (n + 0)`，而`simp`会先用`add_zero`把它改写为`sq n`。另外，`sq_le`有未使用的假设`h`，因为`n ≤ n * n`对每个自然数都成立，包括$0$。修复后的文件在后文给出；`#lint`的报告统计了本解答文件中所有声明的数量。

```lean
namespace F4

/-- The square of a natural number. -/
def sq (n : ℕ) : ℕ := n * n

theorem sq_pos (n : ℕ) (h : 0 < n) : 0 < sq n := by
  unfold sq
  exact Nat.mul_pos h h

@[simp] theorem sq_eq (n : ℕ) : sq n = n * n := rfl

theorem sq_le (n : ℕ) : n ≤ sq n := Nat.le_mul_self n

end F4

#lint only docBlame unusedArguments simpNF
```

```text
-- Found 0 errors in 10 declarations (plus 8 automatically generated ones) in the current file with 3 linters


-- All linting checks passed!
```
:::

::: solution exr:mlib-folder-count
`NumberTheory`在固定版本中有254个文件和79 557行。要统计定理，在`File`中添加一个字段`Theorems`，在`Read`中把它设为以`theorem `或`lemma `开头的行数，然后在`Folders`中求和。在至少有40个文件的文件夹中，每千行中定理行数最多的是`SetTheory`（126）、`Basic`（113）、`Data`（111）、`Order`（103）和`Logic`（95）。这些文件夹里有很多关于基本对象的短引理。最少的是`Tactic`（16）和`CategoryTheory`（45），它们的文件里是程序和较长的构造。

以`theorem`开头的行不一定都是定理。定理也可能在一行中以`protected theorem`、`private theorem`或`@[simp] theorem`开头，这些都被漏掉了。属性`to_additive`能让一行再生成一个定理。另外，注释里的行也可能以这个词开头。
:::

::: solution exr:mlib-rename
`positive_product`是`mul_pos`；`SquareNonneg`是`mul_self_nonneg`，位于`snake_case`中，行文用词采用`a * a`的写法；`le_from_lt`是`le_of_lt`；`prime_ge_2`是`Nat.Prime.two_le`，用`le`代替`ge`，并放在其假设所在的命名空间中。这四个都存在。对于`two_times`，左边是`n + n`，所以名称会以`add_self`开头。Mathlib没有这种形式：它陈述的是`two_mul : 2 * n = n + n`，证明使用`(two_mul n).symm`，或用`← two_mul`重写。
:::

::: solution exr:mlib-reverse-closure
反转每条边：建立从每个文件到导入它的文件的映射。然后从$b$出发，沿反向边做广度优先搜索，会访问所有直接或间接导入$b$的文件。访问的文件数就是所求，但不计$b$。在`tiny`上，`Mathlib.Logic.Basic`的计数为3，`Mathlib.Order.Basic`和`Mathlib.Algebra.Group`的计数为1，`Mathlib.Algebra.Order`的计数为0。在固定版本处，搜索得到7933和1673，与文中一致。

修改一个文件会让它上面的每个文件重新编译，所以修改的代价随该计数增长。文件的深度衡量的是它下面的链，这些文件必须在它之前编译，而修改该文件时这部分工作不会重做。文件`Order.Basic`的深度为20，计数为7933；最深的文件深度为178，计数为0。
:::

::: solution exr:mlib-depth-proof
（a）从任意顶点出发，沿着出边能走多远就走多远。因为图中没有环，不会有顶点出现两次，所以这条路径在少于顶点数的步数后结束，停在某个没有出边的顶点。

（b）对顶点数作归纳。根据（a），先放一个没有出边的顶点$v$。去掉$v$后的图没有环，所以由归纳假设，它的顶点有这样的列表；把这个列表放在$v$之后。整个图的每条边，要么在较小的图中，从后指向先；要么指向排在最前面的$v$；没有边从$v$出发。

（c）按深度递增的顺序列出顶点，同一深度内顺序任意。由@prop:mlib-depth可知，边$a \to b$满足$\operatorname{depth}(a) > \operatorname{depth}(b)$，所以$a$排在$b$之后。按这个顺序编译文件：每个文件都排在所有导入它的文件之后。
:::

::: solution exr:mlib-one-library
一个库有两个理由。第一，各部分相容：关于群的定理和它所用到的关于环的定理使用相同的定义，所以项目之间不需要转换。2020年的论文说，作者“把各自的项目彼此集成，也与 mathlib 本身集成”[@mathlib2020]。第二，基本定义的修改只在一个拉取请求中完成，持续集成（CI）会立即显示每个受影响的文件，因此整个库一同更新。

两种代价。第一是构建：7933个文件依赖`Order.Basic`，那里一改，几乎整个库都要重新编译，所以修改底层文件要小心，需要审查。第二是审查：同一时间约有1500个拉取请求待处理，每个都要等所在领域的审查者。独立项目则不用等任何人。导入图的长链平均深度为77.7，说明各领域相互依赖。这就是一个库的收益与代价。
:::

::: solution exr:mlib-port
一个文件只有在它导入的文件处理完之后才能移植，因为移植后的文件必须能通过编译它们。所以移植沿着导入图从深度0向上进行，每一步中可移植的是那些导入项都已完成的文件。深度决定了它能多快完成。位于深度$d$的文件要等待其下方由$d$个文件组成的链，所以最长的链决定了时间的下限，无论有多少人参与。在@fig:mlib-import-depth的宽阔中部，可以有很多人同时工作，而深度大的文件要等各自的链完成。

Lean 4 带来了新的命名习惯。在 mathlib3 中，所有名称都用`snake_case`格式：素数写作`nat.prime`，定理写作`nat.prime.two_le`。在 Mathlib 4 中，类型和命题用`UpperCamelCase`格式，命名空间也遵循这一格式，所以名称分别为`Nat.Prime`和`Nat.Prime.two_le`。
:::
