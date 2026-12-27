---
title: 练习
---

练习使用 math3-lean 在本书固定版本 tag v0.2.8 处的版本。做 Lean 练习时，请使用同一版本的 Mathlib。涉及`book.json`的练习，请使用手册中`lean/`文件夹里的副本。

::: exercise exr:m3l-find-ties {level=1}
使用`book.json`找出A1的标签`thm:cauchy-schwarz`、`thm:rank-nullity`和`def:orthogonal`的Lean声明、文件及状态。
:::

::: exercise exr:m3l-read-entry {level=1}
定理`Math3Test.double_ne_one`在测试库中带有标签`cor:double-ne-one`，其证明使用了公理`Math3Test.fixtureAxiom`。它在`book.json`中的地位如何？第11.2节的哪条规则赋予了它？类似声明在A1中是否被允许？
:::

::: exercise exr:m3l-labels {level=1}
下列哪些字符串符合@def:m3l-tie中标签的定义，即符合“书关联”的定义？对每个不符合的字符串，说明理由：`thm:cauchy-schwarz`、`thm:Cauchy-Schwarz`、`exr:2x2`、`alg:-euclid`、`ex:sum`、`lem:a--b`、`def:`。
:::

::: exercise exr:m3l-extra-axiom {level=2 lean=true}
写一个文件，其中包含你自己的一条公理、一个使用这条公理的定理，以及一个用`native_decide`证明的定理。对这两个定理都运行`#print axioms`。在主代码库中，`checkaxioms`会拒绝哪一个定理？为什么？再把第二个定理重新证明一遍，使它通过检查。
:::

::: exercise exr:m3l-stub {level=2 lean=true}
按 math3-lean 的形式写一道练习题：指出对每个自然数$n$，$n(n+1)$都是偶数。它应包括一条带标签、类型为`Prop`的陈述，一个用`sorry`写成的占位证明，以及一个解答。用`Nat.even_mul_succ_self`证明该解答。假设这道题属于 F1 的第 1 章，给出各部分的命名空间和文件。
:::

::: exercise exr:m3l-imports {level=2}
使用`volumes.json`（第 11.1 节）和`checkimports`中的规则，判断下列导入是否能通过检查。对每一项不能通过的情况，给出原因。

1. `Math3/P1/Ch02Random.lean`导入 `Math3.A1.Basic`。
2. `Math3/N2/Ch01Paths.lean`导入`Math3.F1.Basic`。
3. `Math3/D1/Ch03Counting.lean`导入`Math3.Exercises.D1.Ch03Counting`。
4. `Math3/Solutions/N1/Ch02Sequences.lean`导入`Math3.Exercises.N1.Ch02Sequences`。
5. `Math3/Core/Order.lean`导入`Mathlib.Order.Basic`。
:::

::: exercise exr:m3l-stated-predicate {level=2}
A1 的标签`def:orthogonal`属于`Math3.A1.Orthogonal`，状态为`stated`；而`def:dot-product`属于`Math3.A1.dot`，状态为`defined`。两者都是定义。请根据第 11.2 节的规则解释二者的区别。`stated`条目算是代码库中的缺失项吗？
:::

::: exercise exr:m3l-solution-form {level=3 lean=true}
按代码库`Exercises`的形式陈述：对所有实$2 \times 2$矩阵$A$和$B$，都有$\operatorname{tr}(AB) = \operatorname{tr}(BA)$；并按`Solutions`的形式用`Matrix.trace_mul_comm`加以证明。`book.json`在该标签下会有哪些条目，各自是什么类型、什么状态？
:::

::: exercise exr:m3l-renamed {level=3 lean=true}
在固定版本处，这两个证明都会因弃用警告而无法编译。请修复它们，并用`#print axioms`检查修复结果。

```text
example : ¬ BddAbove {p | Nat.Prime p} := Nat.not_bddAbove_setOf_prime

example (s : Finset ℕ) (f g : ℕ → ℕ) (h : ∀ i ∈ s, f i ≤ g i) :
    ∏ i ∈ s, f i ≤ ∏ i ∈ s, g i :=
  Finset.prod_le_prod' h
```
:::

::: exercise exr:m3l-golden {level=3}
一个拉取请求修改`bookexport`，让它把运行日期也写入`book.json`。这会使`scripts/ci.sh`的哪一步失败？为什么？假设作者随后更新了基准文件，为什么这项改动对这本手册来说仍然是个坏主意？
:::

::: exercise exr:m3l-axioms-exercises {level=3}
参照@prop:m3l-axioms-check（即 checkaxioms 接受什么），陈述并证明：代码库`Exercises`的声明与之类似的性质是什么。然后解释第 11.3 节测试模块中`checkaxioms`输出的第二行：既然`Math3Test.fixtureAxiom`不是定理，为什么它被报告出来？
:::

::: exercise exr:m3l-design {level=4 source=math3lean2026}
在 math3-lean 中，一个关联把标签与一个声明连在一起。请设计一种更细的关联，把书中的一个证明逐步地与 Lean 证明的各部分对应起来，例如为证明中的每条引理各设一个关联。说明这个属性会保存什么，`book.json`中会记录什么，这样之后`mhb check`能检查什么，以及当 Lean 或 Mathlib 变化时会出什么问题。
:::
