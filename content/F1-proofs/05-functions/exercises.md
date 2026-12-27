---
title: 练习
---

::: exercise exr:fun-which-functions {level=1}
判断每个规则是否是从第一个集合到第二个集合的函数。如果不是，请说明@def:function中的哪个条件不满足。

1. $x \mapsto x^2 - 1$，从$\mathbb{Z}$到$\mathbb{N}$。
2. $x \mapsto \lvert x \rvert$，从$\mathbb{Z}$到$\mathbb{N}$。
3. $x \mapsto \tfrac{1}{x^2 - 4}$，从$\mathbb{R}$到$\mathbb{R}$。
4. 一个人映射到他的兄弟姐妹，从所有人的集合到它自身。
5. 集合$S$映射到它的最小元素，从$\{1, 2, 3\}$的所有非空子集构成的集合到$\{1, 2, 3\}$。
6. 把集合$\{(1, a), (2, b), (3, a)\}$看作从$\{1, 2, 3, 4\}$到$\{a, b\}$的图形（graph）。
:::

::: exercise exr:fun-image-preimage-compute {level=1}
1. 设$f \colon \{1, 2, 3, 4, 5\} \to \{p, q, r, s\}$，其中$f(1) = q$、$f(2) = s$、$f(3) = q$、$f(4) = p$、$f(5) = s$。求$f(\{1, 3\})$、$f(\{1, 2, 3\})$、$f$的值域、$f^{-1}(\{q\})$、$f^{-1}(\{r\})$和$f^{-1}(\{p, s\})$。
2. 设 $g \colon \mathbb{R} \to \mathbb{R}$, $g(x) = x^2 - 2x$。求 $g([0, 3])$, $g^{-1}(\{3\})$, $g^{-1}([-1, 0])$ 和 $g^{-1}((-\infty, -2))$。
3. 设 $h \colon \mathbb{Z} \to \mathbb{Z}$, $h(n) = n^2$。求 $h(\{-2, -1, 0, 1, 2\})$ 和 $h^{-1}(\{0, 1, 2, 3, 4\})$。
:::

::: exercise exr:fun-compose-compute {level=1}
1. 设$f(x) = x^2 + 1$，$g(x) = 3x - 2$，都在$\mathbb{R}$上。求$g \circ f$、$f \circ g$、$f \circ f$和$g \circ g$的公式，以及它们在$x = 2$处的值。
2. 设$u \colon \{1, 2, 3\} \to \{1, 2, 3\}$，其中$u(1) = 2$、$u(2) = 3$、$u(3) = 1$。求$u \circ u$和$u \circ u \circ u$。
3. 将$F(x) = \tfrac{1}{(x - 1)^2 + 4}$表示为关于$\mathbb{R}$的三个更简单的函数的复合。
:::

::: exercise exr:fun-decide-injective {level=1}
判断每个函数是否是单射的，是否是满射的。在每种情况下，给出证明或反例。

1. $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 5 - 4x$.
2. $g \colon \mathbb{Z} \to \mathbb{Z}$, $g(n) = n + 7$.
3. $h \colon \mathbb{N} \to \mathbb{N}$, $h(n) = 3n$.
4. $k \colon \mathbb{R} \to \mathbb{R}$, $k(x) = x^2 + 4x$.
5. $m \colon \mathbb{R} \to [0, 1)$, $m(x) = x - \lfloor x \rfloor$，其中$\lfloor x \rfloor$是不超过$x$的最大整数。
6. $s \colon \mathbb{Z} \times \mathbb{Z} \to \mathbb{Z}$, $s(a, b) = a + b$.
:::

::: exercise exr:fun-count-maps {level=1}
设 $A = \{1, 2, 3\}$ 和 $B = \{a, b\}$。

1. 列出从 $A$ 到 $B$ 的所有函数，以值列表 $(f(1), f(2), f(3))$ 的形式表示。一共有多少个？
2. 其中哪些是满射？有单射吗？
3. 从$B$到$A$有多少个函数？其中有多少个是单射？
4. 从$\{1, 2, 3, 4\}$到自身的双射有多少个？
:::

::: exercise exr:fun-image-intersection {level=2}
设 $f \colon A \to B$，设 $S$ 和 $S'$ 是 $A$ 的子集。

1. 证明 $f(S \cup S') = f(S) \cup f(S')$。
2. 证明 $f(S \cap S') \subseteq f(S) \cap f(S')$。
3. 证明：对所有$A$的子集$S$和$S'$，$f(S \cap S') = f(S) \cap f(S')$成立，当且仅当$f$是单射。
:::

::: exercise exr:fun-preimage-operations {level=2}
设 $f \colon A \to B$，设 $(T_i)_{i \in I}$是 $B$ 的一个子集族。证明
$$ f^{-1}\Bigl(\bigcup_{i \in I} T_i\Bigr) = \bigcup_{i \in I} f^{-1}(T_i), \qquad f^{-1}\Bigl(\bigcap_{i \in I} T_i\Bigr) = \bigcap_{i \in I} f^{-1}(T_i) $$
并证明：对$B$的子集$T$和$U$，$f^{-1}(T \setminus U) = f^{-1}(T) \setminus f^{-1}(U)$成立。再举一个例子说明$f(S \setminus S') = f(S) \setminus f(S')$可能不成立。
:::

::: exercise exr:fun-prove-bijective {level=2}
设$A = \mathbb{R} \setminus \{1\}$和$f \colon A \to A$，$f(x) = \tfrac{x + 1}{x - 1}$。

1. 验证对每个$x \in A$，$f(x) \neq 1$成立，使得$f$是从$A$到$A$的函数。
2. 计算 $f(f(x))$。
3. 由此得出$f$是双射，并求出$f^{-1}$。
:::

::: exercise exr:fun-image-preimage-equal {level=2}
设 $f \colon A \to B$。

1. 证明：对每个$T \subseteq B$，$f(f^{-1}(T)) = T$成立，当且仅当$f$是满射。
2. 证明：对每个$S \subseteq A$，$f^{-1}(f(S)) = S$成立，当且仅当$f$是单射。
:::

::: exercise exr:fun-lean-surjective-comp {level=2 lean=true}
在 Lean 中使用 Mathlib 时，`Function.Surjective f`表示`∀ b, ∃ a, f a = b`。完成@prop:comp-surjective的证明：

```lean
example {α β γ : Type} (f : α → β) (g : β → γ)
    (hf : Function.Surjective f) (hg : Function.Surjective g) :
    Function.Surjective (g ∘ f) := by
  intro c
  obtain ⟨b, hb⟩ := hg c
  sorry
```

策略`obtain ⟨b, hb⟩ := hg c`从`c`处取出`hg`给出的元素$b$，满足$g(b) = c$，并把方程命名为`hb`。把`sorry`换成两行：再加一行`obtain`，然后写`exact`，给出一对元素和证明。把你的证明和正文中的证明比较一下。
:::

::: exercise exr:fun-right-inverse-choice {level=3}
设$f \colon A \to B$是满射。

1. 用选择公理对族$(f^{-1}(\{b\}))_{b \in B}$作出选择，构造$f$的一个右逆$h$。
2. 证明$f$的每个右逆都是单射。
3. 求$f \colon \{1, 2, 3, 4\} \to \{a, b\}$的所有右逆，其中$f(1) = f(2) = a$，$f(3) = f(4) = b$。
4. 对$f \colon \mathbb{R} \to [0, \infty)$，$f(x) = x^2$，解释它为什么有右逆，而且这个右逆可以直接写出，无需使用选择公理。
:::

::: exercise exr:fun-comp-injective-converse {level=3}
设 $f \colon A \to B$ 和 $g \colon B \to C$。

1. 证明：如果$g \circ f$是单射的，则$f$也是单射的。
2. 证明：如果$g \circ f$是满射，则$g$是满射。
3. 求出$f$和$g$，使得$g \circ f$是双射，但$f$不是满射，且$g$不是单射。
4. 证明：如果$g \circ f$是单射且$f$是满射，则$g$是单射。
:::

::: exercise exr:fun-cancel {level=3}
设 $f \colon A \to B$。

1. 证明：$f$是单射，当且仅当对任意集合$X$和所有函数$u, v \colon X \to A$，由等式$f \circ u = f \circ v$可以推出$u = v$。
2. 证明：$f$是满射，当且仅当对任意集合$Y$和所有函数$u, v \colon B \to Y$，由等式$u \circ f = v \circ f$可以推出$u = v$。
:::

::: exercise exr:fun-finite-inj-surj {level=3}
设$A$为有限集，$f \colon A \to A$。

1. 证明：$f$是单射，当且仅当$f$是满射。利用$A$和$f(A)$的大小。
2. 说明当$A = \mathbb{N}$时两个方向都不成立：找出一个从$\mathbb{N}$到$\mathbb{N}$的单射函数，它不是满射；再找出一个满射函数，它不是单射。
3. 设$f \colon A \to A$是单射，且$A$是有限的。证明存在$f \circ f \circ \cdots \circ f$个$k \geq 1$的$f$的复合，结果为$\operatorname{id}_A$。（考察$A$上的$\operatorname{id}_A, f, f \circ f, \dots$个双射列表，这样的双射只有有限多个。）
:::

::: exercise exr:fun-lean-left-inverse {level=3 lean=true}
在 Lean 中，配合 Mathlib，`Function.LeftInverse g f`表示`∀ x, g (f x) = x`。证明@prop:left-inverse-injective的第1部分：

```lean
example {α β : Type} (f : α → β) (g : β → α)
    (h : Function.LeftInverse g f) : Function.Injective f := by
  sorry
```

从`intro a b hab`开始，如同@sec:functions-in-lean所示。然后将目标`a = b`用两个方程`h a`和`h b`从右到左重写。找出Mathlib中能一步得出该结果的引理。
:::

::: exercise exr:fun-imo-1987 {level=4 source=djukic2006}
证明：不存在函数$f \colon \mathbb{N} \to \mathbb{N}$满足：对每个$n \in \mathbb{N}$，都有$f(f(n)) = n + 1987$。这是1987年国际数学奥林匹克竞赛第4题[@djukic2006]。

1. 证明：对每个$n$，都有$f(n + 1987) = f(n) + 1987$。（用两种方法计算$f(f(f(n)))$。）
2. 由此可知，$f(n)$除以1987的余数只取决于$n$的余数，因此$f$给出一个从$\{0, 1, \dots, 1986\}$到它自身的函数$r$。
3. 证明：$r \circ r$是恒等映射，并且$r$有一个不动点，即有一个$k$满足$r(k) = k$。
4. 从不动点导出矛盾。
5. 对于哪些数$m \geq 1$，存在一个函数$f \colon \mathbb{N} \to \mathbb{N}$，使得对每个$n$成立$f(f(n)) = n + m$？
:::

## 谈谈它

- 向朋友解释：为什么“函数$x^2$”在本章的意义下还不是函数。你必须指出哪两个集合？当这两个集合改变时，“它是单射吗？”和“它是满射吗？”的答案会怎样改变？
- 一个城市及其居民的电话号码：「人到电话号码」是否是函数？「电话号码到人」是否是函数？讨论每种方向上存在的问题，并说明两个集合之间存在双射的含义。
- 为什么复合函数是从右到左读的？与同伴讨论，是否用$f ; g$来表示“先$f$，再$g$”会更好，并找出日常生活中顺序对两个步骤有影响的例子。
