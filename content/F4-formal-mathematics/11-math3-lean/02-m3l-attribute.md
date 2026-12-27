---
title: 属性 book
---

本书的陈述与数学3-lean的宣告在一条字符串中相遇：该陈述的标签。

## 对应关系

::: definition def:m3l-tie (书的对应) {lean="none: a relation between a text and a Lean project, not a Lean object"}
**书的对应**是一对手册标签和命名空间`Math3`中的 math3-lean 声明，其中该声明带有属性`@[book "label"]`。标签的形式为`kind:slug`。类型是`def`、`thm`、`prop`、`lem`、`cor`、`alg`和`exr`之一。标识段（slug）不能为空，只能包含小写字母、数字和连字符，且不能以连字符开头或结尾。
:::

一个对应关系表示：该声明就是带有该标签的命题的 Lean 形式。Markdown 从不写出 Lean 声明的名字，因此 Lean 中的重命名不会改变正文。标签在发布后不会改变，因此 Lean 一侧变化时，对应关系仍然有效。

下面是 math3-lean 中的一个示例文件，已在固定版本下检查过。它导入 Mathlib 的两个小模块以及模块`Math3.Core`，后者定义该属性。

```lean
import Mathlib.Algebra.BigOperators.Intervals
import Mathlib.Tactic.Ring
import Math3.Core

namespace Math3.F4

/-- **Theorem (odd numbers and squares).** For each natural number $n$,
$2n + 1 + n^2 = (n + 1)^2$. -/
@[book "thm:m3l-odd-square"]
theorem odd_add_sq (n : ℕ) : 2 * n + 1 + n ^ 2 = (n + 1) ^ 2 := by
  ring

end Math3.F4
```

属性在Lean读取文件时检查标签的形式。标签若包含大写类型，或其slug中包含`_`，则会在标签处产生错误。

```text
error: `Thm:m3l-odd-square` is not a book label: write `kind:slug`, with a kind of def, thm, prop, lem, cor, alg, exr and a slug of lower case letters, digits and hyphens
```

命名空间`Math3`之外的声明不能带有标签。

```text
error: only a declaration in the namespace `Math3` can carry `@[book]`
```

这个属性是*参数化属性*：Lean 为每个带有它的声明存储一个字符串，并把这些字符串写入该模块的编译文件。因此标签随库一起分发，导入该库的程序可以读取全部标签。Lean 的一个细节决定了布局：一个模块注册的属性只在该模块被其他模块导入后才在那些模块中生效。这就是为什么属性放在 Core 中，而测试放在它们自己的库里。

## 文件 book.json

程序`lake exe bookexport`导入库，遍历所有声明，并将每个关联声明写入`book.json`。以下是测试库中一个定理的条目，正如第11.3节的黄金文件所保存的那样。

```json
{
 "name": "Math3Test.double_add",
 "label": "thm:double-add",
 "kind": "theorem",
 "library": "Math3Test",
 "module": "Math3Test.Fixture",
 "file": "Math3Test/Fixture.lean",
 "lines": [27, 32],
 "statement": "Math3Test.double_add (m n : Nat) : Math3Test.double (m + n) = Math3Test.double m + Math3Test.double n",
 "axioms": ["propext", "Quot.sound"],
 "complete": true,
 "status": "proved"
}
```

该条目还有卷、文档字符串以及字段`sorry`、`proves`和`deprecated`。这里省略了它们，而且文件以另一种顺序列出这些字段。@fig:m3l-attribute把声明和它的条目并排显示。

::: figure fig:m3l-attribute {fig=f4-m3l-attribute width=1.0}
`Math3Test/Fixture.lean`第27至32行及其在`book.json`中的条目的一些字段。标签、名称、文件、行号和公理来自声明。类型和状态由它们计算得出。
:::

状态的判定依次取决于类型和公理。若公理包含`sorryAx`，状态为`sorry`。否则，若公理包含三个标准公理之外的公理，状态为`axiom`。否则，定理为`proved`，类型以`Prop`结尾的定义为`stated`，其他定义为`defined`。

命题可以先于它的证明出现。此时它是一个带标签、类型为`Prop`的`def`，之后同类型的定理带有同一标签。对于这个定理，字段`proves`指明该命题。测试中有这样一对：`Math3Test.NoLargest`和`Math3Test.noLargest`。

在固定版本下，`book.json`有1398个条目：821个已证明，305个已陈述，272个已定义，没有`sorry`，也没有其他公理。305个已陈述条目是47道练习以及谓词的定义，例如`Math3.A1.Orthogonal`，其类型以`Prop`结尾。

::: check chk:m3l-attribute
1. `exr:2x2-inverse`、`rmk:note`和`def:dot-product-`中哪些是标签？
2. 一个证明使用了`Classical.choice`和`sorry`的定理目前处于什么状态？
3. 为何在 Lean 中重命名一个声明，并不会改变书中的文本内容？
:::
