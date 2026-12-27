---
title: 练习
---

::: exercise exr:card-explicit-bijections {level=1}
给出每一对集合之间的双射，并给出其逆映射。检验这两个函数是否互为逆映射。

1. $\mathbb{N}$ 和 $\{5, 6, 7, \dots\}$。
2. $\mathbb{N}$和集合$\{0, 3, 6, 9, \dots\}$，即$\mathbb{N}$中 3 的倍数组成的集合。
3. $\mathbb{Z}$与奇数集合。
4. $[0, 1]$ 和 $[2, 5]$。
5. $\{1, 2, 3\} \times \{1, 2\}$ 和 $\{1, 2, 3, 4, 5, 6\}$。
:::

::: exercise exr:card-finite-or-not {level=1}
判断每个集合是有限集、可数无穷集还是不可数集。尽量用本章的结论，给出简要理由。

1. $\{n \in \mathbb{N} \mid n^2 < 1000\}$.
2. 素数集合。
3. $[0, 1]$中的有理数集合。
4. $[0, 1]$中无理数的集合。
5. $\mathcal{P}(\{1, 2, \dots, 10\})$.
6. 由字母 a 到 z 组成的所有有限长单词的集合。
7. $\mathcal{P}(\mathbb{N})$.
:::

::: exercise exr:card-pairing-compute {level=1 compute=true}
设$\pi(m, n) = T(m + n) + n$为@prop:card-pairing中的坎托配对，其中$T(d) = d(d + 1)/2$。

1. 计算 $\pi(5, 2)$ 和 $\pi(0, 10)$。
2. 找出第50个和第1000个位置上的数对。
3. 证明$T(d) \leq p$当且仅当$2d + 1 \leq \sqrt{8p + 1}$。由此可得，位置$p$所在的对角线为$d = \big\lfloor (\sqrt{8p + 1} - 1)/2 \big\rfloor$，其中$\lfloor x \rfloor$是不超过$x$的最大整数。
4. 编写程序，用这个公式计算$\pi$的逆。使用整数平方根，例如 Go 中的`math/big`或 Python 中的`math.isqrt`，以免产生舍入误差。对$p = 0, 1, \dots, 10^5$，用@alg:pairing的`Unpair`测试这个程序。
:::

::: exercise exr:card-pigeonhole-apply {level=1}
使用鸽巢原理（@cor:card-pigeonhole）。在每一部分中，指出哪些是鸽子，哪些是洞。

1. 在每组367人中，有两人同一天生日。
2. 从$\{1, 2, \dots, 10\}$中选出六个不同的数。证明其中有两个数的和是 11。
3. 任意五个整数中，总有两个数的差是 4 的倍数。
4. 从$\{1, 2, \dots, 100\}$中选出51个不同的数。证明其中有两个是连续的。
:::

::: exercise exr:card-diagonal-list {level=1}
一个由0和1组成的序列列表如下。仅显示了每个序列的前五项。

| | | | | | |
| --- | --- | --- | --- | --- | --- |
| $f(0)$ | 0 | 0 | 0 | 0 | 0 |
| $f(1)$ | 1 | 1 | 1 | 1 | 1 |
| $f(2)$ | 0 | 1 | 0 | 1 | 0 |
| $f(3)$ | 1 | 0 | 1 | 0 | 1 |
| $f(4)$ | 1 | 1 | 0 | 0 | 1 |

1. 写出由@thm:cantor-diagonal得到的$d$数列的前五项。
2. 对每个$k \leq 4$，找出$d$与$f(k)$首次不同的位置。
3. 你的朋友把$d$作为新的第一行加到列表中，并把其他行向下移动。新列表包含所有序列吗？请解释。
:::

::: exercise exr:card-lean-pigeonhole {level=1 lean=true}
用 Mathlib 在 Lean 中完成证明：

```lean
example (f : Fin 10 → Fin 9) : ∃ x y, x ≠ y ∧ f x = f y := by
  sorry
```

使用@sec:cardinality-in-lean中的引理。用语言说明：10 只鸽子飞进 9 个洞，意味着什么。
:::

::: exercise exr:card-finite-subsets {level=2}
设$F$为$\mathbb{N}$的有限子集的集合。

1. 对于有限集合$S \subseteq \mathbb{N}$，设$b(S) = \sum_{n \in S} 2^n$，其中$b(\varnothing) = 0$。计算$b(\{0, 2, 3\})$，并找出满足$b(S) = 100$的集合$S$。
2. 证明$b \colon F \to \mathbb{N}$是一个双射。（使用二进制表示数字的方式。）
3. 由此可得，$\mathbb{N}$的无限子集组成的集合不可数。
:::

::: exercise exr:card-interval-bijection {level=2}
1. 证明$x \mapsto \frac{x}{1 - x}$是从$(0, 1)$到$(0, \infty)$的双射，并求其逆映射。
2. 证明$x \mapsto \frac1x$是从$(0, 1)$到$(1, \infty)$的双射。
3. 从$\mathbb{R}$到$(0, \infty)$构造一个双射。
4. 利用第1部分和第3部分以及@prop:card-equinumerous-equivalence，给出一个不同于@ex:card-interval-line的$(0, 1) \approx \mathbb{R}$的第二证明。
:::

::: exercise exr:card-union-finite {level=2}
1. 设$A$和$B$是互不相交的有限集合，具有$\lvert A \rvert = m$和$\lvert B \rvert = n$。建立从$A \cup B$到$\{1, \dots, m + n\}$的双射，并得出$\lvert A \cup B \rvert = m + n$。
2. 对于任意有限集合$A$和$B$，证明$\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$。（将$A \cup B$表示为不相交集合$A$与$B \setminus A$的并集。）
3. 用关于$\lvert B \rvert$的数学归纳法证明$\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$。
:::

::: exercise exr:card-equinumerous-power {level=2}
设$h \colon A \to B$是一个双射。

1. 证明$S \mapsto h(S)$是从$\mathcal{P}(A)$到$\mathcal{P}(B)$的双射。（求其反函数。）
2. 证明$(a, a') \mapsto (h(a), h(a'))$是从$A \times A$到$B \times B$的双射。
3. 得出$\mathcal{P}(\mathbb{Q}) \approx \mathcal{P}(\mathbb{N})$和$\mathbb{Q} \times \mathbb{Q} \approx \mathbb{N}$。
:::

::: exercise exr:card-calkin-wilf-compute {level=2}
使用@fig:calkin-wilf-tree的卡灵-威尔夫树。

1. 从左到右写出第五层的 16 个分数。
2. $\frac ab$的父节点是$\frac{a}{b - a}$，如果$a < b$，且是$a > b$时为$\frac{a - b}{b}$。说明原因，并追溯$\frac37$的父节点直到根节点。
3. 把从根节点到$\frac37$的路径写成由 L（左孩子）和 R（右孩子）组成的词。把 L 读作 0，R 读作 1，按二进制读出这个数。将它与$\frac37$所在层中的位置比较，位置从左边数起，最左边记为 0。
4. $\frac37$出现在所有正有理数列表中的哪个位置？
:::

::: exercise exr:card-irrationals-uncountable {level=2}
1. 证明无理数集合$\mathbb{R} \setminus \mathbb{Q}$不可数。（如果它可数，@prop:card-union-two会对$\mathbb{R}$得出什么结论？）
2. 证明：当$a < b$时，每个区间$(a, b)$都包含不可数个无理数。
3. 一个实数若为一个非零整数系数多项式的根，则称为代数数；否则称为超越数。假设@exr:card-algebraic-countable成立。证明存在超越数。
:::

::: exercise exr:card-no-universal-set {level=2}
假设存在一个集合$V$，每个集合都是它的元素。

1. 证明$\mathcal{P}(V) \subseteq V$。
2. 利用包含关系$\mathcal{P}(V) \to V$，构造从$V$到$\mathcal{P}(V)$的满射。
3. 结合@thm:cantor-power-set，得出不存在这样的集合$V$。
4. 写出第2部分满射在康托尔定理证明中的集合$D$，并将它与@thm:russell中的罗素集进行比较。
:::

::: exercise exr:card-lean-cantor {level=2 lean=true}
`diagonal`的证明对@sec:cardinality-in-lean中任何代替`ℕ`的类型都成立。完成该证明：

```lean
example {α : Type} (f : α → α → Bool) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf (fun x => !f x x)
  sorry
```

然后解释：为什么这个结果在$\alpha = \mathbb{N}$时是@thm:cantor-diagonal，以及为什么对任何$\alpha$，它是一种@thm:cantor-power-set的形式。
:::

::: exercise exr:card-closed-open-interval {level=3}
1. 构造从$[0, 1]$到$(0, 1)$的双射。（像希尔伯特旅馆中的客人那样移动点$0, 1, \frac12, \frac13, \frac14, \dots$，并保持所有其他点不动。）
2. 从$[0, 1)$到$(0, 1)$构造一个双射。
3. 设$A$为一个无限集，且$a \in A$。假设$A$有一个可数无限子集。证明$A \setminus \{a\} \approx A$。
:::

::: exercise exr:card-functions-uncountable {level=3}
设$\mathbb{N}^{\mathbb{N}}$为从$\mathbb{N}$到$\mathbb{N}$的所有函数的集合。

1. 用对角线法证明$\mathbb{N}^{\mathbb{N}}$是不可数的。（从列表$f_0, f_1, \dots$构造$g$，使其满足$g(n) \neq f_n(n)$。）
2. 用从$\{0, 1\}^{\mathbb{N}}$出发的单射给出第二个证明。
3. 证明严格递增函数$\mathbb{N} \to \mathbb{N}$的集合是不可数的。（将这样的函数与它的值集对应起来，并使用@exr:card-finite-subsets。）
4. 证明在某一项之后恒为0的函数$\mathbb{N} \to \mathbb{N}$的集合是可数的。
:::

::: exercise exr:card-infinite-countable-subset {level=3}
设$A$为一个无限集。

1. 构造由$A$的元素组成的单射序列$a_0, a_1, a_2, \dots$：选取$a_0 \in A$，再在$A \setminus \{a_0, \dots, a_n\}$中选取$a_{n+1}$。解释为什么这个集合永远不为空。
2. 可得$A$有一个可数无限子集。第1部分使用了哪个公理？
3. 证明$A$与它的一个真子集等势。（像希尔伯特旅馆那样，将每个$a_n$移到$a_{n+1}$。）这是@prop:card-finite-proper-subset的逆命题。
:::

::: exercise exr:card-divisor-pigeonhole {level=3}
设 $n \geq 1$，从 $\{1, 2, \dots, 2n\}$ 中选取 $n + 1$ 个不同的数。

1. 将每个选定的数写成 $2^k m$，其中 $k \in \mathbb{N}$ 和 $m$ 为奇数。$m$ 可以取多少个值？
2. 证明所选的数中有一个能整除另一个。
3. 说明$n$个数不够：在$\{1, \dots, 2n\}$中找出$n$个数，其中没有一个能整除另一个。
4. 证明所选的两个数没有大于1的公因数。
:::

::: exercise exr:card-lean-odd {level=3 lean=true}
按照@sec:cardinality-in-lean的`evenEquiv`，完成$\mathbb{N}$与奇自然数之间的双射：

```lean
def oddEquiv : ℕ ≃ {n : ℕ // Odd n} where
  toFun n := ⟨2 * n + 1, odd_two_mul_add_one n⟩
  invFun m := m.1 / 2
  left_inv n := by
    sorry
  right_inv m := by
    sorry
```

在 Mathlib 中，`Odd n`表示`∃ k, n = 2 * k + 1`。手动计算`(oddEquiv 4).1`和`oddEquiv.symm ⟨11, by decide⟩`，然后用`#eval`验证结果。
:::

::: exercise exr:card-algebraic-countable {level=4 source=cantor1874}
一个实数如果是一个非零整数系数多项式的根，则称为代数数。1874年，康托尔证明代数数构成一个可数集，因而给出了超越数存在的新证明 [@cantor1874]。

1. 证明：次数为$k \geq 1$的多项式最多有$k$个实根。（使用因式定理：若$p(r) = 0$，则$p(x) = (x - r) q(x)$，其中$q$是次数为$k - 1$的多项式。）
2. 利用@ex:card-polynomials和@prop:card-countable-union证明代数数的集合是可数的。
3. 康托尔没有使用多项式列表。他为每个多项式$c_0 + c_1 x + \dots + c_k x^k$（其中$c_k \neq 0$）定义高度$N = k + \lvert c_0 \rvert + \lvert c_1 \rvert + \dots + \lvert c_k \rvert$。证明：对每个$N$，高度为$N$的多项式只有有限个；并利用这一事实给出第2部分的第二个证明。
4. 列出高度不超过3的多项式，以及它们所给出的代数数。
:::

::: exercise exr:card-plane-line {level=4 source=cantor1878}
1877年，康托尔发现正方形并不比它的一条边有更多的点，他写信给戴德金说：“我看到了，但我不敢相信。”他于1878年发表了这一证明[@cantor1878]。设$Q = (0, 1) \times (0, 1)$。

1. 从$(0, 1)$到$Q$构造一个单射。
2. 将每个$x \in (0, 1)$写成不以连续9结尾的十进制小数$0.x_1 x_2 x_3 \dots$。设$g(x, y) = 0.x_1 y_1 x_2 y_2 x_3 y_3 \dots$，其中$x$和$y$的数字交替出现。证明$g$是从$Q$到$(0, 1)$的单射。
3. 证明$g$不是满射。（观察数$0.191919\dots$。）
4. 由此得出$Q \approx (0, 1)$，然后得出$\mathbb{R} \times \mathbb{R} \approx \mathbb{R}$。
:::

## 讨论

- 希尔伯特旅馆已经住满，却还能接纳一位新客人。向朋友解释有限集合的哪条性质在这里不再成立，并找出@sec:finite-sets中有限集合表现不同的地方。
- 伽利略在1638年发现，平方数可以与所有自然数一一配对，于是得出结论：“较少”、“相等”和“更多”不适用于无限集合。康托尔沿用了这些词，并赋予了它们新的含义。与同伴讨论：谁说得对？“大小相同”的一个好定义必须满足什么？
- 大多数实数没有有限的描述（@sec:diagonal-argument）。这类数是否以与$\sqrt 2$或$\pi$相同的意义存在？谈谈在证明中“存在”意味着什么。
- 从通常的公理出发，既不能证明也不能否定连续统假设。它是对还是错，还是这个问题本身没有意义？为每种观点收集论据。
