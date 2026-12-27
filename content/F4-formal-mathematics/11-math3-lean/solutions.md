---
title: 答案与解法
---

## 检查题的答案

::: answer chk:m3l-layout
1. 在代码库 N1 的文件`Math3/N1/Ch03Completeness.lean`中，命名空间`Math3.N1`。
2. 是。N2 依赖 N1，N1 依赖 F1，所以 F1 在 N2 先修要求的闭包中。在@fig:m3l-libraries中，从 N2 到 F1 有一条箭头的路径。
3. 主代码库是本书中已证明的数学内容。`Exercises`含有以`sorry`作占位证明的陈述，而导入了它的主代码库可能会用到一条没有人证明过的陈述。练习也排在正文之后，所以正文不能依赖练习。
:::

::: answer chk:m3l-attribute
1. 只有`exr:2x2-inverse`。`rmk`这种类型不在类型列表中，而且`def:dot-product-`的短名以连字符结尾。
2. `sorry`。关于`sorryAx`的规则排在最前，先于关于其他公理的规则，而且`Classical.choice`本来就是标准公理。
3. Markdown 只标明标签，而不标明 Lean 名称。重命名会改变 `book.json` 中条目的 `name` 字段，而文本保持不变。
:::

::: answer chk:m3l-checks
1. 第一步在正文中搜索，在主代码库中找到了`native_decide`，于是脚本停止。如果没有这一步，`checkaxioms`会拒绝该定理，因为`native_decide`在三条标准公理之外又加了一条公理。
2. 这是为了检查检查程序本身。如果某次改动破坏了`checkaxioms`，使它接受所有声明，那么在主代码库上的运行仍会通过。而在测试模块上运行必须失败并给出三条报告，这才能说明程序仍能发现`sorry`和额外的公理。
3. 有了时间戳，同一输入运行两次会得到不同的文件。这样每次运行时基准测试都会失败，手册中的`book.json`副本也就无法与同一提交的新构建结果作比较。
:::

::: answer chk:m3l-pin
1. `lean-toolchain`说明`elan`该跑哪个Lean版本。`lake-manifest.json`保存着Mathlib的提交记录。
2. 从同年9月1日起，即禁用六个月后。
3. 已弃用的名称只在别名被删除前有效。使用`--wfail`时，警告会在重命名后的首次更新时中止构建，而别名仍指向新名称，因此容易找到修复位置。
:::

::: answer chk:m3l-book
1. `Math3.A1.finrank_eq_finrank_ker_add_finrank_range`，在`Math3/A1/Ch06LinearMaps.lean`，第164至172行。
2. 这个占位声明没有标签，而在`Exercises`中，未标注的声明可以使用`sorryAx`。一个解答在`Solutions`中，其中只允许三个标准公理，并且该解答也带有标签。
3. A2、N2、D1 和 P1。在 A2 中，除 4 条陈述外，其余陈述都属于上述情况；在 N2 和 D1 中，所有陈述都属于这种情况；在 P1 中，第 8 章之后的 90 条陈述属于这种情况。
:::

## 练习题的解答

::: solution exr:m3l-find-ties
- `thm:cauchy-schwarz`是`Math3.A1.cauchy_schwarz`，在`Math3/A1/Ch01Vectors.lean`第181至214行，状态为`proved`。
- `thm:rank-nullity`是`Math3.A1.rank_add_finrank_ker`，在`Math3/A1/Ch02Systems.lean`第744至753行，状态为`proved`。
- `def:orthogonal`是`Math3.A1.Orthogonal`，在`Math3/A1/Ch01Vectors.lean`第166至169行，状态为`stated`。
:::

::: solution exr:m3l-read-entry
它的公理包含`Math3Test.fixtureAxiom`，这不是标准公理，并且没有`sorryAx`。根据第11.2节的规则，其状态为`axiom`。在A1中不允许这样：`checkaxioms`会拒绝使用三个标准公理之外公理的主库声明，而且对`scripts/ci.sh`中文本的搜索也会拒绝`axiom`这一行本身。
:::

::: solution exr:m3l-labels
- `thm:cauchy-schwarz`是标签。
- `thm:Cauchy-Schwarz`不是标签：标签名中有大写字母。
- `exr:2x2`是标签。数字允许使用，在标签名的开头也可以使用。
- `alg:-euclid`不是标签：标签名以连字符开头。
- `ex:sum`不是标签：`ex`不是一种类别。习题的类别是`exr`。
- `lem:a--b`按定义来说是标签，该定义只禁止连字符出现在两端。标签名中连续出现两个连字符是合法的，但风格不好。
- `def:`不是标签：标签名是空的。
:::

::: solution exr:m3l-extra-axiom
打开命名空间，可以使解答中的名称彼此区分开。

```lean
namespace F4.Sol

axiom two_pow_ten_ax : (2 : ℕ) ^ 10 = 1024

theorem by_axiom : (2 : ℕ) ^ 10 = 1024 := two_pow_ten_ax

theorem by_native : (2 : ℕ) ^ 10 = 1024 := by
  native_decide

theorem by_decide : (2 : ℕ) ^ 10 = 1024 := by
  decide

#print axioms by_axiom
#print axioms by_native
#print axioms by_decide
```

Lean打印出以下内容。在该命名空间内，它写出公理的名称时不带`F4.Sol`前缀。

```text
'F4.Sol.by_axiom' depends on axioms: [propext, two_pow_ten_ax]
'F4.Sol.by_native' depends on axioms: [propext, by_native._native.native_decide.ax_1_1]
'F4.Sol.by_decide' depends on axioms: [propext]
```

`checkaxioms`会拒绝`by_axiom`和`by_native`，因为两者都使用了三个标准公理之外的公理。文本搜索会更早地中止脚本：在`axiom`一行和`native_decide`处。使用`decide`的证明通过：内核自己计算$2^{10}$。
:::

::: solution exr:m3l-stub
在math3-lean中，这个陈述在`Math3/Exercises/F1/Ch01Statements.lean`中，位于命名空间`Math3.Exercises.F1`内，是一个类型为`Prop`的`def`，并带有属性`@[book "exr:..."]`，其中是习题的标签。同一文件中紧接着是占位声明，它没有该属性：

```text
theorem productEven : ProductEven := by
  sorry
```

解在`Math3/Solutions/F1/Ch01Statements.lean`中，位于命名空间`Math3.Solutions.F1`内，并具有相同的属性。此处两部分位于本书解题部分的命名空间内，该命名空间位于`Math3`之外，因此无法携带该属性。

```lean
def ProductEven : Prop :=
  ∀ n : ℕ, 2 ∣ n * (n + 1)

theorem productEven : ProductEven :=
  fun n => (Nat.even_mul_succ_self n).two_dvd

#print axioms productEven
```

`#print axioms`列出了`propext`、`Classical.choice`和`Quot.sound`，这三个标准公理，因此`checkaxioms`接受该解。
:::

::: solution exr:m3l-imports
1. 失败：P1需要N1和D1，而N1和D1又需要F1。A1不在这个闭包中。
2. 通过：N2需要N1，而N1需要F1。
3. 失败：主要库未导入`Exercises`或`Solutions`。
4. 通过：某一卷 习题的解答证明了同一卷习题中的陈述，因此它们导入了这些陈述。
5. 通过：核心库可以导入Lean、Std、Batteries和Mathlib，而`Mathlib.Order.Basic`是一个范围较窄的模块，并非整个`Mathlib`。
:::

::: solution exr:m3l-stated-predicate
`Math3.A1.Orthogonal`是一个类型以`Prop`结尾的定义：对两个向量，它给出一个命题。根据第11.2节的规则，它是一个陈述，而不使用`sorry`、也不使用其他公理的陈述状态为`stated`。`Math3.A1.dot`给出一个数，因此状态为`defined`。`stated`条目不算空缺。正交向量的定义是一个谓词，就其本身而言无需证明。空缺会是一个带`sorry`的定理，其状态为`sorry`。
:::

::: solution exr:m3l-solution-form
这个陈述是`Exercises`中类型为`Prop`的一个`def`，而解答是`Solutions`中该类型的一个定理。在math3-lean中，两者都带有属性，其中是习题的标签。

```lean
def TraceComm : Prop :=
  ∀ A B : Matrix (Fin 2) (Fin 2) ℝ, (A * B).trace = (B * A).trace

theorem traceComm : TraceComm :=
  fun A B => Matrix.trace_mul_comm A B
```

`book.json`中该标签有两个条目。该陈述的类别为`exercise`，因为它是`Exercises`中类型为`Prop`的一个`def`，状态为`stated`。解答的类别为`solution`，状态为`proved`，其字段`proves`写出该陈述的名称。占位声明没有标签，所以没有条目。
:::

::: solution exr:m3l-renamed
警告会列出新引理的名称。在固定版本处，`Finset.prod_le_prod`与旧的`Finset.prod_le_prod'`有相同的假设和结论。

```lean
example : ¬ BddAbove {p | Nat.Prime p} := Nat.not_bddAbove_setOfPred_prime

example (s : Finset ℕ) (f g : ℕ → ℕ) (h : ∀ i ∈ s, f i ≤ g i) :
    ∏ i ∈ s, f i ≤ ∏ i ∈ s, g i :=
  Finset.prod_le_prod h

end F4.Sol
```

两者都能编译，没有警告。要使用`#print axioms`，请用`theorem`给每个示例命名。
:::

::: solution exr:m3l-golden
黄金测试失败：测试模块新的`book.json`中有一个日期，而`tests/golden/fixture.json`中没有，因此`diff`报告有变化。如果作者把日期写进黄金文件，测试当天通过，次日失败。手册也会因此损失更多。同一提交的两次构建将不再产生相同的文件，因此没人能通过比较确认`lean/`中的副本来自固定的提交。提交本身已经指明了版本，日期没有增加任何信息。
:::

::: solution exr:m3l-axioms-exercises
类似地：设$d$是`Exercises`中的一个声明。那么`checkaxioms`接受$d$当且仅当`#print axioms d`中的每个公理都是三个标准公理之一，或者是`sorryAx`且$d$不带标签。

证明与@prop:m3l-axioms-check相同。两个程序都用`collectAxioms`计算出同一个列表，并且在`Exercises`中，程序允许公理$a$，当且仅当$a$是标准公理，或者$a$是`sorryAx`且$d$没有被关联。

函数`collectAxioms`从某个声明开始，遍历它用到的所有常量，并保留其中的公理。如果它从一条公理开始，就立即保留这条公理，因此对`Math3Test.fixtureAxiom`使用`#print axioms`时，列出的就是该公理本身。程序会检查包中的所有声明，包括公理，因此每条公理都有自己的行。
:::

::: solution exr:m3l-design
一种设计：该属性接受一个步骤标签列表，如`@[book "thm:x" step "lem:x-1"]`所示，或者给证明的每个引理各设一个标签，例如`thm:x/step-2`。该属性存储定理的标签和步骤的标签。`book.json`随后为每个定理保存其步骤列表，包括Lean中的名称、行号和状态，以及它们之间的边，就像蓝图一样（第10章）。`mhb check`随后可以检查书中每个证明的每一步是否都被关联。它还可以检查正文中的步骤和Lean中的步骤是否构成同一个图，以及PDF是否在每个步骤处打印标记。

成本在于版本更新。一个定理只有一个Lean名称，重命名只需改一处。而证明拆分成引理的方式要常变得多：Mathlib的新策略或引理会让一些步骤变短，另一些步骤会合并或消失。每次这样的变化都会破坏步骤层面的关联，而陈述保持不变。因此，更细的关联只对少数核心证明值得付出这些成本。
:::
