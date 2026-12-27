---
title: 答案与解法
---

## 自我检测

::: answer chk:quant-predicates
1. 关于$\mathbb{N}$：0, 1, 2, 3。关于$\mathbb{Z}$：$-3, -2, -1, 0, 1, 2, 3$。
2. $P(x) \wedge Q(x)$：6、8、10。蕴含$P(x) \Rightarrow Q(x)$只有在$x$为偶数且$x \le 4$时才为假，也就是 x=2 和 x=4 时。所以它的真值集是 1、3、5、6、7、8、9、10。
3. 是的，它为每一对实数给出一个陈述，且每一个这样的陈述都是正确的。因此，真值集合由所有这样的数对组成。
:::

::: answer chk:quant-for-all-exists
1. (a) 真：对每个$n$，都有$n + 1 > n$。(b) 假：$1^2 = 1$且$2^2 = 4$，而其余整数的平方是 0 或至少为 4。(c) 假：取$x = \tfrac12$，可得$x^3 = \tfrac18 < \tfrac12$。(d) 真，见证是$x = \tfrac23$。
2. $P(1) \vee P(2) \vee P(3) \vee P(4)$，其中 $P(x)$ 是 "$x^2 = x + 2$"。这些命题是 $1 = 3$、$4 = 4$、$9 = 5$ 和 $16 = 6$。第二个命题为真，因此“或”为真，其见证是 2。
3. $\forall n \in \mathbb{Z}, \; n \text{ odd} \Rightarrow n^2 \text{ odd}$.
4. 字母$y$是约束出现的，$x$不是。这句话说：对每个实数$y$，都有$x + y > y$，也就是$x > 0$。所以它恰好对实数$x > 0$成立。
:::

::: answer chk:quant-negation
1. (a) $\exists x \in \mathbb{R}, \; x^2 \le 0$. (b) $\forall n \in \mathbb{N}, \; n^2 \ne 2n$. (c) $\exists x > 0, \; \forall y > 0, \; y \ge x$.
2. (a) 这个否定是成立的，$x = 0$就是见证。(b) 这个命题成立，$n = 2$就是见证（或$n = 0$）。(c) 这个命题成立：对于$x > 0$，证明者回答$y = \tfrac{x}{2}$。
3. 班上有些学生没读过托尔斯泰的书。
:::

::: answer chk:quant-nested
1. (a) 真，见证是$x = 0$。(b) 假：取$y = 0$，找不到自然数$x < 0$。(c) 真：证明者回答$y = x^2$。(d) 假：一个$y$不可能既等于$0^2$又等于$1^2$。
2. 我们需要$\tfrac1n < 0.003$，也就是$n > 333.3\ldots$。所以$N = 334$是关键。
3. $\exists x \in \mathbb{R}, \; \forall y \in \mathbb{R}, \; y^2 \ne x$。这个否定是真的：$x = -1$是一个见证，因为实数的平方都不是负数。
:::

::: answer chk:quant-unique
1. 存在性：$5 \cdot 3 - 2 = 13$。唯一性：如果$5b - 2 = 13$且$5c - 2 = 13$，那么$5b = 5c$，于是$b = c$。
2. 第一个是正确的：0 是唯一具有 $x^2 < 1$的整数。第二个是错误的：$-1$、0 和 1 都具有 $x^2 < 2$。
3. 要么没有自然数$n$满足$P(n)$，要么有两个不同的自然数都满足$P$。
:::

::: answer chk:quant-lean
1. $\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; y > x$成立：证明者回答$y = x + 1$。
2. 见证是 4。
3. `∀ n, ∃ m, n < m`.
:::

## 练习题

::: solution exr:quant-truth-values
1. 对：一个数的平方永远不是负数。
2. 错：对每个自然数$n$，都有$n + 5 \ge 5 > 2$。
3. 正确，有见证 $x = -3$。
4. 真：$x^2 \ge 0$，所以 $x^2 + 1 \ge 1 > 0$。
5. 正确：$n^2 + n = n(n + 1)$，且两个连续数中有一个是偶数。
6. 正确，有见证 $x = \tfrac32$。
7. 错，反例是$x = -1$：$|-1| = 1 \ne -1$。
:::

::: solution exr:quant-truth-sets
1. 1, 2, 3, 4, 6, 12.
2. 8、9、10、11、12，因为$7^2 = 49$和$8^2 = 64$。
3. 2, 4, 6, 12.
4. 1, 3, 5, 7, 9, 10, 11, 12.
5. 3、4，因为$x^2 - 7x + 12 = (x - 3)(x - 4)$。
6. 这个蕴含只在偶数$x \le 6$时为假，也就是 2、4 和 6。因此真值集是 1、3、5、7、8、9、10、11、12。
:::

::: solution exr:quant-symbols
1. $\forall n \in \mathbb{Z}, \; n \text{ even} \vee n \text{ odd}$.
2. $\exists x \in \mathbb{R}, \; x^2 = x$.
3. $\neg \exists n \in \mathbb{N}, \; n < 0$，或具有相同含义的$\forall n \in \mathbb{N}, \; n \ge 0$。
4. $\forall x \in \mathbb{R}, \; x > 0 \Rightarrow \exists y \in \mathbb{R}, \; y^2 = x$.
5. $\exists m \in \mathbb{N}, \; \forall n \in \mathbb{N}, \; m \le n$.
6. $\neg \forall p \in \mathbb{N}, \; p \text{ prime} \Rightarrow p \text{ odd}$.
:::

::: solution exr:quant-negate-words
1. 房间里有些学生没有手机。
2. 每列火车都在 7 点或之后出发。
3. 存在一个整数$n$，使得$n^2 < n$成立。（这个否定是假的：该命题为真。）
4. 对每个实数$x$，都有$x^2 \ne -1$。
5. 有些大于2的偶数不是两个质数的和。
6. 有一日全国任何地方都没有下雨。
:::

::: solution exr:quant-lean-read
1. 这四个命题是：$\exists n \in \mathbb{N}, \; n + n = 10$；$\forall n \in \mathbb{N}, \; 0 + n = n$；在$\mathbb{Z}$中，$7 \cdot 0 = 0$在假设$\forall x \in \mathbb{Z}, \; x \cdot 0 = 0$下；以及$\exists n \in \mathbb{N}, \; n \cdot n = 10$。
2. 第一行的见证是 5。在第三行，公式`h`应用于整数 7。最后一行的见证是 3。
3. Lean 拒绝了最后一行，因为$3 \cdot 3 = 9 \ne 10$。没有其他见证可以满足：因为$3^2 = 9 < 10 < 16 = 4^2$，所以没有任何自然数的平方等于 10，该命题为假。
:::

::: solution exr:quant-nested-truth
1. 对。证明者回答 $y = x + 1$。
2. 对，$x = 0$就是见证：每个自然数都至少是 0。
3. 错。对于每个$x$，怀疑者回答$y = x - 1$，而$x - 1 \ge x$为假。
4. 对。对于$x < y$，证明者回答$z = \frac{x + y}{2}$，这是一个有理数，位于$x$与$y$之间。
5. 对。如果$x$是偶数，那么$x = 2y$，其中$y$是整数。如果$x$是奇数，那么$x - 1$是偶数，所以$x = 2y + 1$，其中$y$是整数。
6. 对。对于$x \ne 0$，证明者回答$y = \frac1x$，这是一个有理数。
7. 错。怀疑者选择$x = 2$。于是对每个整数$y$，$xy = 2y$都是偶数，所以$xy \ne 1$。
8. 对，$x = 1$就是见证：对每个$y$，都有$1 \cdot y = y$。
:::

::: solution exr:quant-negate-nested
1. $\exists x \in \mathbb{R}, \; \forall y \in \mathbb{R}, \; x + y \ne 1$。这个命题是假的：证明者回答$y = 1 - x$。
2. $\forall M \in \mathbb{R}, \; \exists n \in \mathbb{N}, \; n > M$。这个否定是成立的：对于每个$M$，都有一个自然数大于$M$。所以自然数没有上界。
3. $\exists \varepsilon > 0, \; \forall \delta > 0, \; \delta \ge \varepsilon$。这个命题是真的：证明者回答$\delta = \frac{\varepsilon}{2}$。
4. $\exists x \in \mathbb{Z}, \; x \text{ even} \wedge \forall y \in \mathbb{Z}, \; x \ne 4y$。这个否定是成立的，$x = 2$就是见证：它是偶数，而$4y = 2$没有整数解。
:::

::: solution exr:quant-condition
1. $\forall x, \; x > 0 \Rightarrow x^2 > x$。这是假的，反例是$x = 1$：$1 > 0$，但$1^2 = 1$不大于 1。
2. $\exists x, \; x < 0 \wedge x^2 = 4$. 正确，有见证 $x = -2$.
3. 取 $x = 0$。假设 $0 > 100$为假，因此蕴涵成立，0 是一个见证。该陈述使用了“某些 $x > 100$ 有 $x^2 < 0$”的错误连接词，应为 $\exists x, \; x > 100 \wedge x^2 < 0$，此式为假。
4. 对于$x = 0$，这一部分$x > 0$为假，所以“且”为假，0 就是反例。这句话说每个整数都是正数。原本要陈述的是$\forall x, \; x > 0 \Rightarrow x^2 > 0$，它是成立的。
:::

::: solution exr:quant-finite-domain
1. $\bigl(P(1,1) \vee P(1,2) \vee P(1,3)\bigr) \wedge \bigl(P(2,1) \vee P(2,2) \vee P(2,3)\bigr) \wedge \bigl(P(3,1) \vee P(3,2) \vee P(3,3)\bigr)$。第三部分为假，因为定义域里没有$y$大于 3。所以这个命题为假。
2. $\bigl(P(1,1) \wedge P(2,1) \wedge P(3,1)\bigr) \vee \bigl(P(1,2) \wedge P(2,2) \wedge P(3,2)\bigr) \vee \bigl(P(1,3) \wedge P(2,3) \wedge P(3,3)\bigr)$。每一部分都是假命题，即$P(1,1)$、$P(2,2)$和$P(3,3)$，所以整个命题是假的。
3. 对于“$x \le y$”，两个命题都成立。在第 2 题中，最后一部分成立，因为$1 \le 3$、$2 \le 3$和$3 \le 3$。根据@prop:exists-forall-implies-forall-exists，第 1 题的命题也成立；这里$y = 3$对每个$x$都成立。
:::

::: solution exr:quant-unique-proofs
1. 对。存在性：$3 \cdot 3 - 7 = 2$。唯一性：若$3b - 7 = 2$且$3c - 7 = 2$，则$3b = 3c$，所以$b = c$。
2. 对。存在性：$1 - 2 + 1 = 0$。唯一性：由$x^2 - 2x + 1 = (x - 1)^2$可知，一个平方数只有在该数为 0 时才是 0。所以每个解都有$x - 1 = 0$，也就是$x = 1$。
3. 错：0 和 1 是两个不同的解。
4. 对。存在性：$0 + 0 = 0$。唯一性：由$n + n = n$，两边同时减去$n$，得到$n = 0$。所以每个解都是 0。
:::

::: solution exr:quant-limit-game
1. 我们需要$\frac{1}{n + 1} < 0.01$，也就是$n + 1 > 100$。所以$N = 100$获胜。
2. 我们需要$\frac3n < 0.01$，也就是$n > 300$。所以$N = 301$是关键。
3. 规则：选择一个自然数 $N > \frac{3}{\varepsilon}$。然后对每一个 $n \ge N$，我们得到 $n > \frac3\varepsilon$，因此 $\frac3n < \varepsilon$，并且 $|a_n - 0| < \varepsilon$。
4. 怀疑者选择 $\varepsilon = 1$。对于每个索引 $N$，怀疑者回答 $n = N$（或在 $N = 0$时回答 $n = 1$）。然后 $|b_n| = 1 + \frac1n > 1$，因此 $|b_n| < 1$不成立。所以“$b_n$趋于 0”的说法是错误的。
:::

::: solution exr:quant-lean-push-neg
在`push Not`之后，第一个目标是`∃ n, n * n = 16`。证明就是一对`⟨4, rfl⟩`。第二个目标是`∀ n, n + 1 ≠ 0`，由第`intro n`行和第`omega`行证明。

```lean
example : ¬ ∀ n : ℕ, n * n ≠ 16 := by
  push Not
  exact ⟨4, rfl⟩

example : ¬ ∃ n : ℕ, n + 1 = 0 := by
  push Not
  intro n
  omega
```
:::

::: hint exr:quant-distribute
第 1、2 问：证明两边恰好同时为假。第 3 问：取整数，令$P(x)$为“$x$是偶数”，$Q(x)$为“$x$是奇数”。第 4 问：用同样的谓词。在每一对中，关于$\forall P \vee \forall Q$的命题与关于$\exists (P \wedge Q)$的命题互相蕴含。
:::

::: hint exr:quant-unique-forms
从第一种形式到第二种形式：见证$x$给出了存在性；具有该性质的任意两个对象$b$和$c$都等于$x$。从第二种形式到第一种形式：取第一部分的见证$x$，对$b = y$和$c = x$应用第二部分。
:::

::: hint exr:quant-bounded
1. 对于每一个$x$，证明者可以选择$M = |f(x)|$，这取决于$x$。在“$f$有界”中，一个$M$必须服务于所有$x$。比较管理者和清洁工。
2. $\forall M, \; \exists x, \; |f(x)| > M$: 没有任何一个数能涵盖所有数值。
3. 对于给定的$M$，尝试$x = |M| + 1$。
4. $1 + x^2 \ge 1$.
:::

::: hint exr:quant-unique-numbers
1. 存在性：$e = 1$。唯一性：如果$e$和$e'$都满足条件，把$x = 1$代入$e$的性质中，再把$e \cdot 1$与$e'$的性质比较。或者把一个式子中的$x = e'$换成$x = e$。
2. 存在性：$b = -a$。唯一性：如果$a + b = 0$和$a + b' = 0$，两式相减。
3. 存在性：$x = \frac{c - b}{a}$。唯一性：如同@ex:quant-unique-linear。
4. $\forall a \in \mathbb{R}, \; \exists! \, b \in \mathbb{R}, \; a + b = 0$。如果交换量词的顺序，就需要同一个$b$对每个$a$都成立。
:::

::: hint exr:quant-prenex
1. 如果$S$成立，两边都表示$\forall x \, P(x)$。如果$S$为假，左边为假。右边也为假：因为$D$中有元素$a$，而$P(a) \wedge S$为假。定义域非空这一点，对含$\forall$和$\wedge$的情形，以及含$\exists$和$\vee$的情形都很关键。
2. 使用$A \Rightarrow S \equiv \neg A \vee S$和交换法则。在空域上，左边是$S$，右边为假。
3. $\exists x \, \exists y \, (P(x) \Rightarrow Q(y))$，其定义域不为空。
4. 逐步构建公式。每一步，先把绑定字母改名，使没有两个量词使用同一个字母，再用第1部分和第2部分的规则以及交换规则，把量词移到公式前面。
:::
