---
title: 练习
---

::: exercise exr:quant-truth-values {level=1}
给出每个命题的真假。若含$\exists$的命题为真，请给出一个例子；若含$\forall$的命题为假，请给出一个反例。

1. $\forall n \in \mathbb{N}, \; n^2 \ge 0$.
2. $\exists n \in \mathbb{N}, \; n + 5 = 2$.
3. $\exists x \in \mathbb{Z}, \; x + 5 = 2$.
4. $\forall x \in \mathbb{R}, \; x^2 + 1 > 0$.
5. $\forall n \in \mathbb{N}, \; n^2 + n$是偶数。
6. $\exists x \in \mathbb{Q}, \; x^2 = \tfrac94$.
7. $\forall x \in \mathbb{R}, \; |x| = x$.
:::

::: exercise exr:quant-truth-sets {level=1}
定义域是从 1 到 12 的全部整数。给出每个谓词的真值集。

1. $x$整除12。
2. $x^2 > 50$.
3. $x$是偶数且$x$整除12。
4. $x$是奇数或$x > 9$。
5. $x^2 - 7x + 12 = 0$.
6. 如果$x$是偶数，则$x > 6$。
:::

::: exercise exr:quant-symbols {level=1}
把每个句子写成符号形式，并说明每个字母的取值范围。

1. 每一个整数都是偶数或奇数。
2. 有些实数等于它的平方。
3. 没有自然数是负数。
4. 每一个正实数都有一个平方根。
5. 存在一个最小的自然数。
6. 并非每一个质数都是奇数。
:::

::: exercise exr:quant-negate-words {level=1}
否定每个句子。用日常语言写出否定，把“不”推到尽可能靠里。

1. 房间里的每个学生都有一部手机。
2. 有些火车在七点前出发。
3. 对每个整数 $n$, $n^2 \ge n$。
4. 存在一个实数$x$，满足$x^2 = -1$。
5. 每一个大于2的偶数都是两个质数的和。
6. 每天国家的某个地方都会下雨。
:::

::: exercise exr:quant-lean-read {level=1 lean=true}
这里有四行Lean代码。

```lean
example : ∃ n : ℕ, n + n = 10 := ⟨5, rfl⟩
example : ∀ n : ℕ, 0 + n = n := fun n => Nat.zero_add n
example (h : ∀ x : ℤ, x * 0 = 0) : (7 : ℤ) * 0 = 0 := h 7
example : ∃ n : ℕ, n * n = 10 := ⟨3, rfl⟩
```

1. 将每行的陈述用本书的符号写出。
2. 在每条包含$\exists$的语句中，指出证人。在第三条语句中，说明证明`h`应用于哪个对象。
3. Lean 不接受其中一行。是哪一行？为什么换一个对象也无法补救？
:::

::: exercise exr:quant-nested-truth {level=2}
给出每个命题的真假，并说明理由：例子、Prover 的规则，或 Doubter 的获胜走法。

1. $\forall x \in \mathbb{N}, \; \exists y \in \mathbb{N}, \; y > x$.
2. $\exists x \in \mathbb{N}, \; \forall y \in \mathbb{N}, \; y \ge x$.
3. $\exists x \in \mathbb{Z}, \; \forall y \in \mathbb{Z}, \; y \ge x$.
4. $\forall x, y \in \mathbb{Q}, \; x < y \Rightarrow \exists z \in \mathbb{Q}, \; x < z < y$.
5. $\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; x = 2y \vee x = 2y + 1$.
6. $\forall x \in \mathbb{Q}, \; x \ne 0 \Rightarrow \exists y \in \mathbb{Q}, \; xy = 1$.
7. $\forall x \in \mathbb{Z}, \; x \ne 0 \Rightarrow \exists y \in \mathbb{Z}, \; xy = 1$.
8. $\exists x \in \mathbb{R}, \; \forall y \in \mathbb{R}, \; xy = y$.
:::

::: exercise exr:quant-negate-nested {level=2}
用符号写出每个命题的否定，并把“非”一直推进到最里面。然后判断：原命题和它的否定，哪一个是真的？

1. $\forall x \in \mathbb{R}, \; \exists y \in \mathbb{R}, \; x + y = 1$.
2. $\exists M \in \mathbb{R}, \; \forall n \in \mathbb{N}, \; n \le M$.
3. $\forall \varepsilon > 0, \; \exists \delta > 0, \; \delta < \varepsilon$，其中取值于$\mathbb{R}$。
4. $\forall x \in \mathbb{Z}, \; x \text{ even} \Rightarrow \exists y \in \mathbb{Z}, \; x = 4y$.
:::

::: exercise exr:quant-condition {level=2}
定义域是 $\mathbb{Z}$。

1. 写出$\forall x > 0, \; x^2 > x$不使用简写的形式，并判断它是否为真。
2. 写出$\exists x < 0, \; x^2 = 4$的完整形式，并判断其真假。
3. 说明为什么$\exists x, \; x > 100 \Rightarrow x^2 < 0$为真，尽管没有整数$x > 100$满足$x^2 < 0$。
4. $\forall x, \; x > 0 \wedge x^2 > 0$为假，尽管每个整数$x > 0$都有$x^2 > 0$。
:::

::: exercise exr:quant-finite-domain {level=2}
定义域是数字 1、2、3，而$P(x, y)$是“$x < y$”。

1. 写出$\forall x \, \exists y \, P(x, y)$，使用“和”与“或”，并写出九个陈述$P(a, b)$，不使用量词。是否为真？
2. 同样地做$\exists y \, \forall x \, P(x, y)$。
3. 请再次为谓词“$x \le y$”回答问题1和问题2。
:::

::: exercise exr:quant-unique-proofs {level=2}
证明或反驳每一个命题。对于证明，分别写出存在性与唯一性部分。

1. $\exists! \, x \in \mathbb{R}, \; 3x - 7 = 2$.
2. $\exists! \, x \in \mathbb{R}, \; x^2 - 2x + 1 = 0$.
3. $\exists! \, x \in \mathbb{Z}, \; x^2 = x$.
4. $\exists! \, n \in \mathbb{N}, \; n + n = n$.
:::

::: exercise exr:quant-limit-game {level=2}
作为证人玩@sec:nested-quantifiers的极限游戏。

1. 对于$a_n = \frac{1}{n + 1}$和$\varepsilon = 0.01$，找出一个索引$N$，使得$|a_n| < \varepsilon$对每个$n \ge N$成立。
2. 对于$a_n = \frac{3}{n}$和$\varepsilon = 0.01$，找出这样的$N$。
3. 对于$a_n = \frac3n$，给出一个规则，能从任意$\varepsilon > 0$求出$N$，并证明该规则获胜。
4. 现在扮演怀疑者。证明$b_n = 1 + \frac1n$不趋于0：给出一个$\varepsilon > 0$，使得每个索引$N$都失败。
:::

::: exercise exr:quant-lean-push-neg {level=2 lean=true}
将每个`sorry`替换为一个证明，并尝试在网页编辑器中验证你的答案。在`push Not`之后，先写下新的目标，再继续。

```lean
example : ¬ ∀ n : ℕ, n * n ≠ 16 := by
  push Not
  sorry

example : ¬ ∃ n : ℕ, n + 1 = 0 := by
  push Not
  sorry
```

用一对搭配一个目标，用`∃`；用`intro n`和`omega`搭配一个目标，用`∀`。
:::

::: exercise exr:quant-distribute {level=3}
设$P(x)$和$Q(x)$是定义在域$D$上的谓词。

1. 证明$\forall x \, (P(x) \wedge Q(x))$与$\forall x \, P(x) \wedge \forall x \, Q(x)$具有相同的真值。
2. 证明$\exists x \, (P(x) \vee Q(x))$与$\exists x \, P(x) \vee \exists x \, Q(x)$具有相同的真值。
3. 证明$\forall x \, (P(x) \vee Q(x))$和$\forall x \, P(x) \vee \forall x \, Q(x)$可以有不同的真值。哪一个蕴含另一个？
4. 对$\exists x \, (P(x) \wedge Q(x))$和$\exists x \, P(x) \wedge \exists x \, Q(x)$做同样的处理。
:::

::: exercise exr:quant-unique-forms {level=3}
设$P(x)$为一个谓词。证明@def:unique-existence的命题，
$$ \exists x \, \bigl( P(x) \wedge \forall y \, (P(y) \Rightarrow y = x) \bigr) , $$
与@sec:unique-existence的第二种形式具有相同的真值。
$$ \exists x \, P(x) \; \wedge \; \forall b \, \forall c \, \bigl( P(b) \wedge P(c) \Rightarrow b = c \bigr) . $$
:::

::: exercise exr:quant-bounded {level=3}
一个从$\mathbb{R}$到$\mathbb{R}$的函数$f$在$\exists M \in \mathbb{R}, \; \forall x \in \mathbb{R}, \; |f(x)| \le M$时是有界的。

1. 证明对每个函数$f$，$\forall x \in \mathbb{R}, \; \exists M \in \mathbb{R}, \; |f(x)| \le M$成立。为何这并不意味着每个函数有界？
2. 用符号和文字两种方式写出“$f$有界”的否定。
3. 证明$f(x) = x^2$无界。
4. 证明$f(x) = \frac{1}{1 + x^2}$是有界的。
:::

::: exercise exr:quant-unique-numbers {level=3}
证明关于实数的每一个唯一存在性命题。

1. 每一个实数$x$都恰好对应一个实数$e$满足$e \cdot x = x$。
2. 对于每一个实数$a$，都存在唯一的实数$b$满足$a + b = 0$。
3. 对于每一个$a \ne 0$，以及所有的$b$和$c$，都存在唯一的实数$x$满足$ax + b = c$。
4. 写出第2项的符号表达式。当$\forall a$和$\exists! \, b$互换时，它仍然成立吗？
:::

::: exercise exr:quant-prenex {level=4 source=enderton2001}
如果一个公式的量词都在最前面，就称它具有前束形式，例如$\forall x \, \exists y \, (P(x) \Rightarrow Q(y))$。设$P(x)$是论域$D$上的谓词，论域中至少有一个对象。再设$S$是一个不含字母$x$的命题。

1. 证明$\forall x \, P(x) \wedge S$与$\forall x \, (P(x) \wedge S)$具有相同的真值，且$\exists$与$\vee$也具有相同的真值。
2. 证明$(\forall x \, P(x)) \Rightarrow S$与$\exists x \, (P(x) \Rightarrow S)$具有相同的真值。在哪里需要$D$非空？
3. 求$\forall x \, P(x) \Rightarrow \exists y \, Q(y)$的前束范式。
4. 说明为什么每个由包含$\neg$、$\wedge$、$\vee$、$\Rightarrow$的谓词和量词构成的公式，都有一个等价的前束范式公式。

前束范式是数学逻辑中的一个标准步骤 [@enderton2001, 第2章]。
:::

## 谈谈它

- 向朋友解释开头段里“经理”和“清洁工”的话有什么不同。再找一对日常句子，它们只是“每个”和“某个”的先后顺序不同。
- 从你的课本里找三条定义，比如“一个数是偶数”或“一个三角形是等腰三角形”。它们隐藏了哪些量词？
- 与伙伴一起，对$a_n = \frac1n$和$b_n = (-1)^n$玩极限游戏。谁赢得每场游戏？获胜者是如何决定的？
- “闪光的东西并不都是金子。”讨论这句谚语是什么意思、字面又说的是什么，并把两者都用符号写出来。
- 与同伴讨论：为什么“对所有$x$”在空域上为真？这是否与第一章中蕴含命题在假前提下为真一致？
