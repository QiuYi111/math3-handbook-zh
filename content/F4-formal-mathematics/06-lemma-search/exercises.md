---
title: 练习
---

::: exercise exr:srch-exact-ten {level=1 lean=true}
对每个目标用`exact?`找到一个引理，然后用它输出的那一行替换`exact?`。除非题目另有说明，变量都是实数。(a)$|a \cdot b| = |a| \cdot |b|$。(b)$a \le |a|$。(c)$0 < e^x$。(d)$a < b \to e^a < e^b$。(e)$0 \le \sqrt{x}$。(f)$\ln 1 = 0$。(g)当$n : \mathbb{N}$时，$n < n + 1$。(h)当$m, n : \mathbb{N}$时，$\gcd(m, n) \mid m$。(i)当$s$是自然数的有限集时，$s \subseteq t \to |s| \le |t|$。(j)$\min(a, b) \le a$。
:::

::: exercise exr:srch-loogle-five {level=1}
为每个事实写一条 Loogle 查询，运行它，并给出它找到的名称。(a) 和的指数等于指数的乘积。(b) 对数在$(0, \infty)$上严格递增，写成`↔`的形式。(c) 若一个素数整除一个乘积，则它整除其中一个因子。(d) 差的绝对值是对称的。(e) 正自然数的因数不超过它本身。对每条查询，说明有多少个声明通过了第一步。
:::

::: exercise exr:srch-guess-family {level=1 lean=true}
这个引理`Real.add_one_le_exp`说明了$x + 1 \le e^x$。猜一猜这些邻居的名字，并用`#check`逐一验证：(a) $x + 1 < e^x$对于$x \ne 0$；(b) $0 < e^x$；(c) $e^a \le e^b \leftrightarrow a \le b$；(d) $e^a < e^b \leftrightarrow a < b$。
:::

::: exercise exr:srch-rw-choose {level=1 lean=true}
在实数上，对目标`(a + b) * c = c * (a + b)`运行`rw?`。它提示了哪个引理？为什么这个选择有些奇怪？换作你，会自己写哪条重写规则？
:::

::: exercise exr:srch-f1-steps {level=2 lean=true}
F1 的证明说明素数有无穷多个，它取了$n! + 1$的一个素因子$p$，并证明$p > n$。用本章的方法为每一步找一个引理，并各用一行证明每个目标。

```text
example (n : ℕ) : 0 < n ! := sorry
example (n : ℕ) : n ! + 1 ≠ 1 := sorry
example (m : ℕ) (h : m ≠ 1) : (Nat.minFac m).Prime := sorry
example (m : ℕ) : Nat.minFac m ∣ m := sorry
example (p n : ℕ) (hp : 0 < p) (h : p ≤ n) : p ∣ n ! := sorry
```

将`open Nat`置于目标之上，以表示`n !`。
:::

::: exercise exr:srch-missing-style {level=2 lean=true}
用`exact?`和一条 Loogle 查询，说明实数$x$满足$0 < x^2 + x + 1$这一事实不在 Mathlib 中。用`nlinarith`和一个平方和来证明它。然后按 Mathlib 的风格陈述它：用最一般的类型，名称符合命名约定，写上文档字符串，放在你自己的命名空间里。
:::

::: exercise exr:srch-apply-read {level=2 lean=true}
在自然数上对目标 `a ^ 2 + 1 < b ^ 2 + 1` 运行 `apply?`，并带有 `h : a < b`。在前十个建议中，标记那些导致虚假目标的。选择一个仅留下真实目标的建议，并完成证明。
:::

::: exercise exr:srch-worked-exp {level=2 lean=true}
N1 由$e^x > 1 + x$证明了$\ln(1 + x) < x$。在 Lean 里按这条路线走。从`Real.add_one_lt_exp`出发，通过搜索找到把$1 + x < e^x$变成$\ln(1 + x) < x$的引理，条件是$1 + x > 0$。把你的证明长度与第6.6节比较。
:::

::: exercise exr:srch-unify {level=2}
对于每一对目标与引理的结论，给出未知量的取值以使二者统一，或说明为何不存在这样的取值。（a）`a * c ≤ b * c` 和 `?a * ?c ≤ ?b * ?c`。（b）`2 * x = x + x` 和 `2 * ?a = ?a + ?a`。（c）`x + x = 2 * x` 和 `2 * ?a = ?a + ?a`。（d）`Real.log (x * y) = Real.log x + Real.log y` 和 `Real.log (?a * ?b) = Real.log ?a + Real.log ?b`。（e）`Real.log (1 + x) < x` 和 `Real.log ?y < ?y - 1`。其中哪些可以通过交换方程两边仍能被 `exact?` 关闭？
:::

::: exercise exr:srch-words-translate {level=2 lean=true}
把每个事实写成 Lean 命题，用任何方法找到对应的引理，并给出它的名称。(a) 两个单射函数的复合是单射。(b) 一个素数整除两个自然数的乘积，当且仅当它整除其中一个自然数。(c) $x^2$的平方根是$|x|$。(d) 从$\mathbb{R}$到$\mathbb{R}$的两个连续函数之和是连续的。
:::

::: exercise exr:srch-a1-fact {level=3 lean=true}
A1 证明：有限维空间上的线性映射$T \colon V \to V$是单射当且仅当它是满射。在不使用该名称的情况下，通过搜索在 Mathlib 中找到这一事实。写下你尝试的每个查询及其结果，然后用 Lean 对域`K`和空间`V`陈述该事实，并用该引理予以证明。
:::

::: exercise exr:srch-time-imports {level=3 lean=true}
在文件中对自然数目标`a + c ≤ b + c`给第一次`exact?`计时，一次用`import Mathlib`，一次用`import Mathlib.Order.Basic`。然后在每个文件里放进第二个`exact?`，目标换成另一个。借助第6.2节的步骤，解释为什么第二次搜索的代价比第一次小。
:::

::: exercise exr:srch-generalize {level=3 lean=true}
对实数证明$2ab \le a^2 + b^2$。然后找出这个证明成立的最一般类型，按命名约定在那里陈述该引理并命名，再到 Mathlib 中搜索它。如果它在 Mathlib 里，就把它和它的类型类与你的作比较。
:::

::: exercise exr:srch-discrimination-tree {level=4 source=lean2026librarysearch}
阅读 Lean 4 中库搜索的源代码（标签`v4.36.0`下的`src/Lean/Meta/Tactic/LibrarySearch.lean`）以及它用到的判别树。用一页说明这棵树如何存储引理的结论。说明为什么结论只是一个未知量的引理（如`?p`）需要特别处理，以及搜索对`↔`会做什么。
:::

::: exercise exr:srch-history {level=4 source=mathlib2020}
2020年那篇关于 Mathlib 的论文说，Lean 3 的一些搜索策略能输出成功搜索的追踪信息，以便该调用在编辑器中替换自己。读一读那段文字。然后把它与 Lean 4 中`exact?`、`apply?`和`simp?`打印的内容作比较，并写一页，谈谈会自我替换的调用有哪些好处和局限。
:::
