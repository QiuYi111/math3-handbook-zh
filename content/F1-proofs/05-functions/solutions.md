---
title: 答案与解法
---

## 自我检测

::: answer chk:fun-rules
1. 是：值$1, 0, 1$都在$\{0, 1\}$中。否：2 处的值是$3$，它不在陪域$\{0, 1, 2\}$中。
2. 只有$\{(1, a), (2, a)\}$。第二个集合有两个以1开头的数对，没有以2开头的；第三个集合没有以2开头的数对。
3. $(-\infty, 3]$。每个值$3 - x^2$至多为3。反过来，对$y \leq 3$，数$x = \sqrt{3 - y}$给出$h(x) = y$。
:::

::: answer chk:fun-images
1. $f(\{1, 2\}) = \{a, b\}$，$f^{-1}(\{a\}) = \{1, 3, 4\}$，$f^{-1}(\{c\}) = \varnothing$和$f^{-1}(\{b, c\}) = \{2\}$。
2. $g([0, 1]) = [1, 3]$。而$0 \leq 2x + 1 \leq 1$恰好当$-\tfrac12 \leq x \leq 0$时成立，所以$g^{-1}([0, 1]) = [-\tfrac12, 0]$。
3. 按定义，$f^{-1}(B) \subseteq A$。反过来，对$a \in A$，值$f(a)$落在$B$中，所以$a \in f^{-1}(B)$。
:::

::: answer chk:fun-composition
1. $(g \circ f)(2) = g(r) = x$和$(g \circ f)(3) = g(r) = x$。元素1映射到$y$，因为$g(f(1)) = g(p) = y$。
2. $(g \circ f)(x) = 2x + 6$，$(f \circ g)(x) = 2x + 3$和$(f \circ f)(x) = x + 6$。
3. 例如，$f(x) = x + 1$和$g(x) = x + 2$：两个复合结果都是$x + 3$。另一个答案是$f(x) = 2x$和$g(x) = 3x$。
:::

::: answer chk:fun-inj-surj
1. 两者都对。若$x^3 = x'^3$，则$x$和$x'$都是同一个数的实立方根，所以$x = x'$。对$y \in \mathbb{R}$，立方根$x = \sqrt[3]{y}$给出$x^3 = y$。
2. 是单射，因为$n + 1 = n' + 1$推出$n = n'$。不是满射，因为$n + 1 \geq 1$，所以$0$不是函数值。
3. 没有单射的函数，因为三个元素中必有两个取同一个值。一个满射是$1 \mapsto a$，$2 \mapsto b$，$3 \mapsto b$。
:::

::: answer chk:fun-inverses
1. 解$y = 5 - 2x$得$f^{-1}(y) = \tfrac{5 - y}{2}$。检验：$f^{-1}(f(x)) = \tfrac{5 - (5 - 2x)}{2} = x$和$f(f^{-1}(y)) = 5 - (5 - y) = y$。
2. 左逆$g$必须满足$g(c) = 1$和$g(a) = 2$，且$g(b)$可以取1或2。这样得到两个左逆。右逆会由@prop:left-inverse-injective使$f$成为满射，但$b$不是$f$的值。
3. $(f^{-1} \circ f)(7) = 7$。还有$f^{-1}(f^{-1}(f(f(7)))) = f^{-1}(f(7)) = 7$。
:::

::: answer chk:fun-sequences
1. $0, 0, 2, 6, 12$。不是单射，因为$c_0 = c_1 = 0$。
2. 共有$3^2 = 9$个函数，其中$3 \cdot 2 = 6$个是单射。没有一个是满射，因为两个值无法覆盖三个元素。
3. $\{2, 3\}$.
:::

::: answer chk:fun-lean
1. 类型是`ℕ → ℕ`，命令输出`5`。
2. `Function.Injective (fun n : ℕ => n + 1)`.
3. 目标 `f a = f b`。
:::

## 练习题

::: solution exr:fun-which-functions
1. 不对。在$x = 0$处值为$-1 \notin \mathbb{N}$。
2. 是的。每个整数都有唯一一个绝对值，且它属于$\mathbb{N}$。
3. 不对。该法则在$x = 2$和$x = -2$处无定义。
4. 不是。没有兄弟姐妹的人得不到值，有两个兄弟姐妹的人得到两个值。
5. 是的。$\{1, 2, 3\}$的每个非空子集都恰好有一个最小元素。
6. 不是。元素4不是任何一对的第一项。这个集合是从$\{1, 2, 3\}$到$\{a, b\}$的函数的图像。
:::

::: solution exr:fun-image-preimage-compute
1. $f(\{1, 3\}) = \{q\}$，$f(\{1, 2, 3\}) = \{q, s\}$，值域是$\{p, q, s\}$。$f^{-1}(\{q\}) = \{1, 3\}$，$f^{-1}(\{r\}) = \varnothing$和$f^{-1}(\{p, s\}) = \{2, 4, 5\}$。
2. $g(x) = (x - 1)^2 - 1$。在$[0, 3]$处，最小值是$g(1) = -1$，最大值是$g(3) = 3$，因此$g([0, 3]) = [-1, 3]$。方程$x^2 - 2x - 3 = (x - 3)(x + 1) = 0$给出$g^{-1}(\{3\}) = \{-1, 3\}$。条件$-1 \leq (x - 1)^2 - 1 \leq 0$表示$(x - 1)^2 \leq 1$，所以$g^{-1}([-1, 0]) = [0, 2]$。最后$g(x) \geq -1$对所有$x$成立，因此$g^{-1}((-\infty, -2)) = \varnothing$。
3. $h(\{-2, -1, 0, 1, 2\}) = \{0, 1, 4\}$。在$\{0, 1, 2, 3, 4\}$中，平方数是$0$，$1$和$4$，所以$h^{-1}(\{0, 1, 2, 3, 4\}) = \{-2, -1, 0, 1, 2\}$。
:::

::: solution exr:fun-compose-compute
1. $(g \circ f)(x) = 3x^2 + 1$、$(f \circ g)(x) = (3x - 2)^2 + 1 = 9x^2 - 12x + 5$、$(f \circ f)(x) = (x^2 + 1)^2 + 1 = x^4 + 2x^2 + 2$和$(g \circ g)(x) = 9x - 8$。在$x = 2$处，数值为$13$、$17$、$26$和$10$。
2. $u \circ u$把$1 \mapsto 3$，$2 \mapsto 1$，$3 \mapsto 2$。然后$u \circ u \circ u$把每个元素送回自身，所以它是$\operatorname{id}_{\{1, 2, 3\}}$。
3. 设$a(x) = x - 1$在$\mathbb{R}$上，$b(y) = y^2 + 4$从$\mathbb{R}$到$(0, \infty)$，$c(z) = \tfrac1z$从$(0, \infty)$到$\mathbb{R}$。则$F = c \circ b \circ a$。
:::

::: solution exr:fun-decide-injective
1. 是双射。若$5 - 4x = 5 - 4x'$，则$x = x'$。对$y \in \mathbb{R}$，数$x = \tfrac{5 - y}{4}$给出$f(x) = y$。
2. 双射的。若$n + 7 = n' + 7$，则$n = n'$，且对每个$m \in \mathbb{Z}$有$g(m - 7) = m$。
3. 是单射，因为$3n = 3n'$推出$n = n'$。不是满射：$3n = 1$在$\mathbb{N}$中无解。
4. 都不是。$k(0) = k(-4) = 0$。由于$k(x) = (x + 2)^2 - 4 \geq -4$，数$-5$不是函数值。
5. 是满射，因为对$y \in [0, 1)$有$m(y) = y$。不是单射，因为$m(0) = m(1) = 0$。
6. 是满射，因为$s(n, 0) = n$。不是单射，因为$s(0, 1) = s(1, 0) = 1$。
:::

::: solution exr:fun-count-maps
1. 八组列表$aaa$、$aab$、$aba$、$abb$、$baa$、$bab$、$bba$和$bbb$，正如@prop:fun-count-functions所预测：$2^3 = 8$。
2. 除$aaa$和$bbb$外，共有六个是满射的。没有一个是单射的，因为三个元素无法在仅包含两个元素的集合中取到三个不同的值。
3. 共有$3^2 = 9$个函数，其中$3 \cdot 2 = 6$个是单射。
4. $4 \cdot 3 \cdot 2 \cdot 1 = 24$。从四元素集合到它自身的每个单射都是双射。
:::

::: solution exr:fun-image-intersection
1. 对于$b \in B$：$b \in f(S \cup S')$意味着$b = f(s)$对$s$在$S$或$S'$中成立。这意味着$b = f(s)$对某个$s \in S$成立，或者$b = f(s)$对某个$s \in S'$成立，即$b \in f(S) \cup f(S')$。
2. 设 $b \in f(S \cap S')$，所以 $b = f(s)$，其中 $s \in S$ 和 $s \in S'$。则 $b \in f(S)$ 和 $b \in f(S')$。
3. 设$f$是单射，且设$b \in f(S) \cap f(S')$。则$b = f(s) = f(s')$，其中$s \in S$和$s' \in S'$。由单射性得$s = s'$，因此$s \in S \cap S'$且$b \in f(S \cap S')$。结合第2部分，两集合相等。反过来，假设对所有子集等式都成立，且设$f(a) = f(a')$。取$S = \{a\}$和$S' = \{a'\}$。则$f(S) \cap f(S') = \{f(a)\}$非空，所以$f(S \cap S')$非空，所以$S \cap S' \neq \varnothing$。因此$a = a'$。
:::

::: solution exr:fun-preimage-operations
对$a \in A$：$a \in f^{-1}(\bigcup_{i} T_i)$意味着存在$i$使$f(a) \in T_i$，也就是存在$i$使$a \in f^{-1}(T_i)$，即$a \in \bigcup_{i} f^{-1}(T_i)$。把“存在$i$”换成“对所有$i$”，交集的情况相同。至于差集，$a \in f^{-1}(T \setminus U)$意味着$f(a) \in T$且$f(a) \notin U$，也就是$a \in f^{-1}(T)$且$a \notin f^{-1}(U)$。例子中，设$f(x) = x^2$在$\mathbb{R}$上，$S = \{-1, 1\}$和$S' = \{1\}$。则$f(S \setminus S') = f(\{-1\}) = \{1\}$，但$f(S) \setminus f(S') = \{1\} \setminus \{1\} = \varnothing$。
:::

::: solution exr:fun-prove-bijective
1. 若$\tfrac{x + 1}{x - 1} = 1$，则$x + 1 = x - 1$，所以$1 = -1$，这是错误的。因此$f(x) \in A$对每个$x \in A$成立。
2. 把分子和分母同乘以$x - 1$：
$$ f(f(x)) = \frac{\frac{x + 1}{x - 1} + 1}{\frac{x + 1}{x - 1} - 1} = \frac{(x + 1) + (x - 1)}{(x + 1) - (x - 1)} = \frac{2x}{2} = x . $$
3. 第2部分说明了$f \circ f = \operatorname{id}_A$。所以$f$是自己的逆，且$f$由@thm:bijective-iff-inverse是双射，并且$f^{-1} = f$。
:::

::: solution exr:fun-image-preimage-equal
1. 设$f$是满射且$T \subseteq B$。由@prop:fun-image-preimage得$f(f^{-1}(T)) \subseteq T$。反之，设$b \in T$。则存在$a \in A$使得$b = f(a)$，且$f(a) \in T$推出$a \in f^{-1}(T)$，所以$b \in f(f^{-1}(T))$。若对所有$T$等式成立，取$T = B$：则$B = f(f^{-1}(B)) = f(A)$，因此$f$是满射。
2. 设$f$是单射且$S \subseteq A$。由@prop:fun-image-preimage得$S \subseteq f^{-1}(f(S))$。反之，设$a \in f^{-1}(f(S))$。则$f(a) \in f(S)$，所以$f(a) = f(s)$对某个$s \in S$成立，单射性给出$a = s \in S$。若等式对所有$S$成立，令$f(a) = f(a')$，取$S = \{a\}$。则$a' \in f^{-1}(f(\{a\})) = \{a\}$，所以$a' = a$。
:::

::: solution exr:fun-lean-surjective-comp
```lean
example {α β γ : Type} (f : α → β) (g : β → γ)
    (hf : Function.Surjective f) (hg : Function.Surjective g) :
    Function.Surjective (g ∘ f) := by
  intro c
  obtain ⟨b, hb⟩ := hg c
  obtain ⟨a, ha⟩ := hf b
  exact ⟨a, by rw [Function.comp_apply, ha, hb]⟩
```

第二个`obtain`给出$a$与$f(a) = b$。最后一行给出$a$并证明了$(g \circ f)(a) = c$：它先把$(g \circ f)(a)$改写为$g(f(a))$，再把$f(a)$改写为$b$，最后把$g(b)$改写为$c$。这些是@prop:comp-surjective证明的步骤。Mathlib中的版本是`hg.comp hf`，用的是引理`Function.Surjective.comp`。
:::

::: hint exr:fun-right-inverse-choice
1. 每组$f^{-1}(\{b\})$均非空，因为$f$是满射。选择函数选取$h(b) \in f^{-1}(\{b\})$，这意味着$f(h(b)) = b$。
2. 如果$h$是$f$的右逆，则$f$是$h$的左逆。使用@prop:left-inverse-injective。
3. $h(a)$是1或2，且$h(b)$是3或4：共有四个右逆。
4. 取$h(y) = \sqrt{y}$。一个公式一次完成所有选择。
:::

::: hint exr:fun-comp-injective-converse
1. 如果 $f(a) = f(a')$，对两边应用 $g$。
2. 每个$c \in C$都是某个$a$的$g(f(a))$，所以它是$g$的一个值。
3. 设$A = C = \{1\}$，$B = \{1, 2\}$，$f(1) = 1$和$g(1) = g(2) = 1$。
4. 设 $g(b) = g(b')$，并写出 $b = f(a)$ 和 $b' = f(a')$，因为 $f$ 是满射。则 $(g \circ f)(a) = (g \circ f)(a')$。
:::

::: hint exr:fun-cancel
1. 一个方向用@prop:fun-equal-functions：对每个$x$，比较$u(x)$和$v(x)$。另一个方向，取一个只含一个元素的集合$X = \{0\}$，令两元素满足$u(0) = a$和$v(0) = a'$，且$f(a) = f(a')$。
2. 对较难的方向，取$Y = \{0, 1\}$。令$u(b) = 1$对值域$f(A)$中的$b$成立，否则$u(b) = 0$，并令$v(b) = 1$对所有$b$成立。则$u \circ f = v \circ f$。
:::

::: hint exr:fun-finite-inj-surj
1. 若$f$是单射，则$f(A)$是$A$的子集，且元素个数与$A$相同。若$f$不是单射，则有两个元素取同一个值，且$f(A)$的元素个数少于$A$。
2. 试一下$n \mapsto n + 1$和$n \mapsto \lfloor n/2 \rfloor$。
3. 由第1部分可知，函数$f$是双射，其复合函数也是双射。$A$上的双射只有有限多个，因此两个复合函数$f^{i}$和$f^{j}$在$i < j$处相等。将两边各与$f^{-1}$复合$i$次。
:::

::: hint exr:fun-lean-left-inverse
在`intro a b hab`之后，直线`rw [← h a, ← h b, hab]`将目标$a = b$转化为$g(f(a)) = g(f(b))$，再转化为$g(f(b)) = g(f(b))$，Lean 从而完成证明。该一行证明为`h.injective`，依赖引理`Function.LeftInverse.injective`。
:::

::: hint exr:fun-imo-1987
1. $f(f(f(n)))$是$f(n + 1987)$，也是$f(n) + 1987$。
2. 由第1部分可知，对每个$k \in \mathbb{N}$，有$f(n + 1987k) = f(n) + 1987k$。
3. $r(r(k))$是$f(f(k)) = k + 1987$除以1987的余数，这个余数是$k$。满足$r(k) \neq k$的元素$k$两两配对成$\{k, r(k)\}$，所以这样的元素有偶数个。因为1987是奇数，至少有一个$k$满足$r(k) = k$。
4. 然后 $f(k) = k + 1987t$ 对于某个 $t \in \mathbb{N}$ 成立，因为 $f(k) \geq 0$ 和 $k < 1987$。利用第2部分计算 $f(f(k))$，并与 $k + 1987$ 比较：得到 $2t = 1$。
5. 正是偶数$m$。对于$m = 2j$取$f(n) = n + j$。对于奇数$m$，同样的证明成立。
:::
