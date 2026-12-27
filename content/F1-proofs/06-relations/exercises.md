---
title: 练习
---

::: exercise exr:rel-test-properties {level=1}
对于每一个关系，判断它是否是自反的、对称的、反对称的和传递的。为每个答案给出一个简短的证明或反例。

1. 在$\mathbb{Z}$上：当$a \leq b + 1$时，$a \mathrel{R} b$。
2. 在$\mathbb{R}$上：当$xy > 0$时，$x \mathrel{R} y$。
3. 在$\mathbb{R}$上：当$xy \geq 0$时，$x \mathrel{R} y$。
4. 在$\mathbb{Z}$上：当$a - b$是5的倍数时，$a \mathrel{R} b$。
5. 在$\{1, 2, 3, 4\}$上：设$R = \{(1, 1), (2, 2), (3, 3), (4, 4), (1, 3), (3, 4), (1, 4)\}$。
6. 在镇上的人群集合中，每个人恰好住在一条街上：$p \mathrel{R} q$当$p$和$q$住在同一条街上时。
:::

::: exercise exr:rel-tables-graphs {level=1}
设 $A = \{1, 2, 3, 4\}$ 和 $R = \{(1, 2), (2, 3), (3, 4), (4, 1), (2, 2)\}$。

1. 写出$R$的表格，并绘制其有向图。
2. 将$R^{-1}$表示为有序对的集合，并画出它的有向图。
3. 要使$R$成为自反的，必须添加哪些有序对？要使它对称呢？
4. $R$是从$A$到$A$的函数的图像吗？$R^{-1}$呢？
:::

::: exercise exr:rel-classes-compute {level=1}
求等价类。

1. 在$\mathbb{Z}$上的模5同余关系。列出每个类中的五个元素。
2. 在$\mathbb{R}$上，当$x - y \in \mathbb{Z}$时，$x \sim y$。描述$[0]$、$[\frac12]$和$[\pi]$，并在区间$[0, 1)$中找出每一类的一个代表。
3. 在$\mathbb{R}^2$上，当$x^2 + y^2 = x'^2 + y'^2$时，$(x, y) \sim (x', y')$。用平面上的图形描述这些类。
4. @def:int-pair中的关系。列出满足$a, b \leq 5$且$(a, b)$与$(1, 3)$同类的有序对。
:::

::: exercise exr:rel-hasse-draw {level=1}
1. 画出30的因数在整除关系下的哈斯图。与@fig:hasse-subsets比较，并说明它们的相似之处。
2. 画出$\{1, 2, \dots, 8\}$在整除关系下的哈斯图。找出它的极大元和极小元。是否存在最大元？
3. 画出$\{1, 2, 3, 4\}$在$\leq$下的哈斯图。
:::

::: exercise exr:rel-bounds-compute {level=1}
在$(\mathbb{R}, \leq)$中，对每个集合，若存在，求出它的上界、下界、最小上界和最大下界。同时说明该集合是否有最大元和最小元。

1. $(0, 1]$.
2. $\{\frac{1}{n} : n = 1, 2, 3, \dots\}$.
3. $\{x \in \mathbb{R} : x^2 < 4\}$.
4. $\{(-1)^n : n \in \mathbb{N}\}$.
5. $\mathbb{Z}$.
:::

::: exercise exr:rel-five-equivalences {level=2}
1. 将$\{1, 2, 3\}$上的五个等价关系分别表示为有序对的集合，并给出每个关系对应的划分。
2. 证明一个包含四个元素的集合恰好有15种划分。按块的大小来计数：$4$，$3 + 1$，$2 + 2$，$2 + 1 + 1$ 和 $1 + 1 + 1 + 1$。
3. $\{1, 2, 3\}$上有多少个自反关系？有多少个既自反又对称的关系？
:::

::: exercise exr:rel-congruence-classes {level=2}
设$n$是正整数。

1. 证明：$a \equiv b \pmod{n}$当且仅当$a$和$b$除以$n$时余数相同。
2. 写出$\mathbb{Z}_4$的乘法表，元素为类$[0], [1], [2], [3]$。
3. 证明每个整数的平方在模4下同余于0或1。由此可知，不存在形如$4k + 3$的整数是两个平方数的和。
:::

::: exercise exr:rel-kernel-equivalence {level=2}
设$f \colon A \to B$是函数，在$A$上，$a \sim a'$表示$f(a) = f(a')$。

1. 证明$\sim$是一个等价关系。
2. 证明$a$的等价类是原像$f^{-1}(\{f(a)\})$。
3. 证明$\bar f([a]) = f(a)$定义了一个函数$\bar f \colon A/{\sim} \to B$，且$\bar f$是单射的。
4. 由此可知，$\bar f$是从$A/{\sim}$到值域$f(A)$的双射。
:::

::: exercise exr:rel-intersection-union {level=2}
设$R$和$S$是集合$A$上的等价关系，视为$A \times A$的子集。

1. 证明$R \cap S$是一个等价关系。它的等价类如何用$R$和$S$的等价类来表示？
2. 以$\{1, 2, 3\}$为例，说明$R \cup S$不必是等价关系。哪一性质可能失效？
3. $A$上的两个偏序的交集还是偏序吗？
:::

::: exercise exr:rel-well-defined {level=2}
判断每个规则是否定义良好。若定义良好，请证明；若不是，请给出同一类中两个值不同的代表。

1. $f \colon \mathbb{Z}_6 \to \mathbb{Z}_3$, $f([a]) = [a]$.
2. $g \colon \mathbb{Z}_3 \to \mathbb{Z}_6$, $g([a]) = [a]$.
3. $h \colon \mathbb{Z}_6 \to \mathbb{Z}_6$, $h([a]) = [3a]$.
4. $k \colon \mathbb{Z}_5 \to \mathbb{Z}_5$, $k([a]) = [a^3 + 2a]$.
5. $p \colon \mathbb{Z}_4 \to \mathbb{Z}_4$，$p([a]) = [2^a]$，仅对$a \geq 0$。
:::

::: exercise exr:rel-lean-equivalence {level=2 lean=true}
在带 Mathlib 的 Lean 中，`Equivalence r`表示关系`r`是自反的、对称的且传递的。下面的证明表明“除以3余数相同”是`ℕ`上的等价关系。策略`constructor`把目标拆成这三个性质，每个`·`开始证明其中一个。

```lean
example : Equivalence (fun a b : ℕ => a % 3 = b % 3) := by
  constructor
  · intro a
    rfl
  · intro a b h
    exact h.symm
  · intro a b c hab hbc
    sorry
```

第一部分由`rfl`成立，因为两边都是`a % 3`。在第二部分中，`h`是等式`a % 3 = b % 3`，而`h.symm`把两边反过来。用一条同样风格的式子替换`sorry`，从而由`hab`和`hbc`证明`a % 3 = c % 3`。然后修改证明，说明对除以 7 的余数也成立。
:::

::: exercise exr:rel-rationals-quotient {level=3}
设$F = \mathbb{Z} \times (\mathbb{Z} \setminus \{0\})$是所有整数对$(a, b)$组成的集合，其中$b \neq 0$。数对$(a, b)$表示分数$\frac{a}{b}$。设$(a, b) \sim (c, d)$表示$ad = bc$。

1. 证明$\sim$是$F$上的等价关系。在证明传递性时，使用$d \neq 0$。
2. 证明规则$[(a, b)] + [(c, d)] = [(ad + bc, bd)]$是良定义的。为什么$bd \neq 0$成立？
3. 证明规则$[(a, b)] \cdot [(c, d)] = [(ac, bd)]$是良定义的。
4. 证明规则$[(a, b)] \mapsto a$不明确。
:::

::: exercise exr:rel-maximal-finite {level=3}
1. 证明：偏序集的每个非空有限子集$S$都有极大元。（从任意一个元素开始；如果它不是极大元，就换一个更大的元素。这个过程为什么一定会停下？）
2. 证明：如果一个有限偏序集恰好只有一个极大元，那么这个元就是最大元。
3. 说明第 2 部分对无限偏序集不成立。取$A = \mathbb{N} \cup \{m\}$，其中$\mathbb{N}$按$\leq$排序，而$m$只与自身可比。证明$m$是唯一的极大元，且$A$没有最大元。
:::

::: exercise exr:rel-int-pairs-multiplication {level=3}
使用@def:int-pair中的关系$\sim$。

1. 找出数对$(e, f)$，使得规则$[(a, b)] \cdot [(c, d)] = [(e, f)]$与$(a - b)(c - d)$相符，其中$e$和$f$只由$a, b, c, d$通过加法和乘法得到。
2. 证明这个规则是良定义的。（每次只改变一对。）
3. 证明 $[(0, 1)] \cdot [(0, 1)] = [(1, 0)]$，即 $(-1) \cdot (-1) = 1$。
:::

::: exercise exr:rel-lub-lcm {level=3}
按整除关系给正整数排序。

1. 证明$\{a, b\}$的最小上界是$a$与$b$的最小公倍数。你可以用这个事实：任意一个$a$与$b$的公倍数，都是它们最小公倍数的倍数（第 8 章会证明这一点）。
2. 求全体正整数组成的集合的最小上界，或者证明它不存在。
3. 把 0 加入这个集合，按整除关系给$\mathbb{N}$排序，其中对每个$a$都有$a \mid 0$。证明 0 是最大元，并且$\mathbb{N}$的每个子集都有最小上界。（你可以用这个事实：每个非空的正整数集合都有最小元。）
:::

::: exercise exr:rel-lean-dvd-trans {level=3 lean=true}
在 Lean 中，`a ∣ b`（输入为`\mid`）表示`∃ c, b = a * c`。证明整除关系在`ℕ`上具有传递性：

```lean
example (a b c : ℕ) (h1 : a ∣ b) (h2 : b ∣ c) : a ∣ c := by
  obtain ⟨k, hk⟩ := h1
  sorry
```

用`obtain`取出后，假设`hk`就是`b = a * k`。用同样的方法取`h2`的因子。然后，像证明@ex:rel-divides-order时那样，把目标的因子写成一个数和一个证明组成的数对`⟨_, _⟩`。`rw`配合`hk`、第二个等式和`Nat.mul_assoc`就完成了证明。最后找出 Mathlib 中能用一行证明这个命题的引理。
:::

::: exercise exr:rel-szpilrajn {level=4 source=szpilrajn1930}
如果$a \preceq b$蕴含$a \leq b$，就说$A$上的全序$\leq$扩展了偏序$\preceq$。例如，正整数上的$\leq$扩展了整除关系。

1. 设$\preceq$是含有$n$个元素的有限集合$A$上的偏序。证明$A$上有一个全序扩展了$\preceq$。取$A$的一个极小元$a_1$（由@exr:rel-maximal-finite，把序反过来后，这个极小元存在），再取$A \setminus \{a_1\}$的一个极小元$a_2$，依此类推。把$A$排成$a_1, a_2, \dots, a_n$，并证明这个序扩展了$\preceq$。
2. 找出所有扩展整除关系的$\{1, 2, 3, 4, 6, 12\}$上的全序。
3. 1930 年，爱德华·什皮拉因证明，任意集合上的偏序（包括无限集合上的偏序）都能扩展为全序 [@szpilrajn1930]。对于$\mathbb{N}$的有限子集，你可以手动构造这样的序。在$\mathbb{N}$的全体有限子集组成的集合上，找出一个全序，使得$S \subsetneq T$蕴含$S$排在$T$之前。（比较$(S \setminus T) \cup (T \setminus S)$的最大元素。）
:::

## 讨论

- 向朋友解释：为什么“和……同一天生日”能把一所学校的人分成若干类，而“是……的朋友”不能。等价关系的三条性质中，友谊不满足哪一条？
- 商集“忽略”元素之间的一些差别。在数学以外，找出我们把不同物体当作同一个的例子，比如面值相同的硬币、同一本书的不同本子、一首歌在不同八度上的音符。每种情况中的等价关系是什么？每个类代表什么？
- 字典序对字典来说是最好的顺序吗？讨论字词的其他顺序，比如先按长度排，并讨论每种顺序具有全序的哪些性质。
