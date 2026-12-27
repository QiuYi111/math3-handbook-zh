---
title: 答案与解法
---

## 自我检测

::: answer chk:card-same-size
1. $n \mapsto n - 1$。它的反函数是$n \mapsto n + 1$。
2. $f(x) = 4x + 3$，反函数是$f^{-1}(y) = \frac{y - 3}{4}$。两者都是递增的一次函数，且$f(0) = 3$，$f(1) = 7$。
3. $k(3) = \frac{3}{1 + 3} = \frac34$ 和 $h(-\frac12) = \frac{-1/2}{1 - 1/2} = -1$。验算：$k(-1) = \frac{-1}{1 + 1} = -\frac12$。
:::

::: answer chk:card-finite
1. 情况2：对某个$k \leq n + 1$，有$f(k) = n + 1$。因为$k \neq n + 2$，且$f$是单射，所以$f(n + 2) \neq f(k) = n + 1$。
2. 鸽子是13个人，洞是12个月。从有13个元素的集合到有12个元素的集合的函数不是单射，所以有两个人同月出生。
3. 函数$n \mapsto n^2$是从$\mathbb{N}$到这个集合的单射，因为$n^2 = m^2$且$n, m \geq 0$时，可得$n = m$。由@prop:card-nat-infinite可知，这个集合是无限集。
:::

::: answer chk:card-countable
1. $\pi(2, 5) = T(7) + 5 = 28 + 5 = 33$。对于位置 20：$T(5) = 15 \leq 20 < 21 = T(6)$，所以$d = 5$，$n = 20 - 15 = 5$，$m = 0$。这一对是$(0, 5)$。
2. $\frac57 \leftarrow \frac52 \leftarrow \frac32 \leftarrow \frac12 \leftarrow \frac11$。小于1的分数是左孩子，所以它的父节点是$\frac{a}{b - a}$。大于1的分数是右孩子，它的父节点是$\frac{a - b}{b}$。
3. 函数$n \mapsto 2n + 1$是从$\mathbb{N}$到正奇数集的双射。另一个理由：这个集合是$\mathbb{N}$的子集（@cor:card-subset-countable）。
:::

::: answer chk:card-unions
1. 房间 $\pi(3, 2) = T(5) + 2 = 17$。
2. $c(a_1, a_2, a_3) = 2^{a_1 + 1} 3^{a_2 + 1} 5^{a_3 + 1}$，所以$a_1 + 1 = 2$，$a_2 + 1 = 4$和$a_3 + 1 = 1$。列表是$(1, 3, 0)$。
3. 它是$\mathbb{Q} \times \mathbb{Q}$，也就是两个可数集的笛卡尔积（@prop:card-product-countable）。
:::

::: answer chk:card-diagonal
1. 对角线是 $f(0)_0 = 1$，$f(1)_1 = 0$，$f(2)_2 = 1$。翻转每一个：$d$以 $(0, 1, 0)$开始。
2. $(1, 0, 0, 1, 0, 0, 1)$。位置 0、3 和 6 都是3的倍数。
3. 是的。从某个位置起全为0的数列，可以由有限的0和1的列表给出，也就是列出到最后一个1为止的各项。自然数的有限列表构成可数集（@prop:card-finite-sequences），所以这些数列也构成可数集。
:::

::: answer chk:card-cantor
1. $1 \notin f(1) = \varnothing$，所以$1 \in D$。又$2 \in f(2)$，所以$2 \notin D$。因此$D = \{1\}$，它既不是$f(1)$，也不是$f(2)$。
2. 每个$n$都属于$f(n) = \{0, \dots, n\}$，所以$D = \varnothing$。每个函数值$f(n)$都包含0，所以$\varnothing$不是函数值。
3. 从$\mathbb{N}$到$\mathbb{Q}$的包含映射$n \mapsto n$是单射。
:::

::: answer chk:card-sb
1. 因为6是偶数，所以$h(6) = 7$；因为7是奇数，所以$h(7) = 6$。
2. $g(B)$是偶数集，所以$C_0$是奇数集。于是$C_1 = g(f(C_0)) = \{4m \mid m \text{ odd}\}$，$C_2 = \{16m \mid m \text{ odd}\}$。
3. 包含映射$\mathbb{N} \to \mathbb{Z}$，以及$n \mapsto 2n$（$n \geq 0$时）和$n \mapsto -2n - 1$（$n < 0$时）；映射从$\mathbb{Z}$到$\mathbb{N}$。
:::

::: answer chk:card-ch
1. $\aleph_0$是$\mathbb{N}$的大小，而连续统的大小是$\mathbb{R}$的大小，也是$\mathcal{P}(\mathbb{N})$的大小。连续统假设说，没有哪个大小严格介于这两者之间。
2. 可数个可数集的并（@prop:card-countable-union）用到了可数选择。康托尔定理和施罗德-伯恩斯坦定理都不需要选择。
:::

::: answer chk:card-lean
1. 这个值是5。代码行`invFun m := m.1 / 2`算出了它：$10 / 2 = 5$。
2. 它是$d_n$，是$f(n)_n$取反后的结果，所以$d_n = 1 - f(n)_n$，其中`false`和`true`分别对应0和1。
3. 目标为 `False`，假设为 `hf`，即`f`是满射。
:::

## 练习题

::: solution exr:card-explicit-bijections
1. $n \mapsto n + 5$，其逆为$m \mapsto m - 5$。
2. $n \mapsto 3n$，其逆为$m \mapsto m / 3$。
3. $n \mapsto 2n + 1$，反函数是$m \mapsto \frac{m - 1}{2}$。每个奇数$m$都对应一个整数$\frac{m - 1}{2}$。
4. $x \mapsto 3x + 2$，其逆为$y \mapsto \frac{y - 2}{3}$。
5. $(a, b) \mapsto 2(a - 1) + b$。它的反函数把$k$映到$(\lceil k/2 \rceil, 2 - (k \bmod 2))$，其中$\lceil x \rceil$是不小于$x$的最小整数。列成表：$1 \mapsto (1, 1)$，$2 \mapsto (1, 2)$，$3 \mapsto (2, 1)$，$4 \mapsto (2, 2)$，$5 \mapsto (3, 1)$，$6 \mapsto (3, 2)$。

每种情况下，以两种顺序组合两个函数，并验证得到的结果是恒等函数。
:::

::: solution exr:card-finite-or-not
1. 有限，共32个元素 $0, 1, \dots, 31$，因为 $31^2 = 961$ 且 $32^2 = 1024$。
2. 可数无穷。它是$\mathbb{N}$的一个子集，并且根据欧几里得定理（@thm:infinitely-many-primes）是无穷的。
3. 可数无穷。它是$\mathbb{Q}$的一个子集，且$n \mapsto \frac{1}{n + 1}$是从$\mathbb{N}$到它的一个单射。
4. 不可数。见@exr:card-irrationals-uncountable。
5. 有限，有$2^{10} = 1024$个元素。
6. 可数无穷。一个词是有限个字母的列表，因此@prop:card-finite-sequences适用，而单词 a、aa、aaa 等说明该集合是无限的。
7. 不可数，由@cor:card-power-nat-uncountable可知。
:::

::: solution exr:card-pairing-compute
1. $\pi(5, 2) = T(7) + 2 = 30$ 和 $\pi(0, 10) = T(10) + 10 = 65$。
2. $T(9) = 45 \leq 50 < 55 = T(10)$，所以$d = 9$，$n = 5$，$m = 4$：这一对是$(4, 5)$。而且$T(44) = 990 \leq 1000 < 1035 = T(45)$，所以$d = 44$，$n = 10$，$m = 34$：这一对是$(34, 10)$。
3. $T(d) \leq p$表示$d^2 + d \leq 2p$，即$4d^2 + 4d + 1 \leq 8p + 1$，也就是$(2d + 1)^2 \leq 8p + 1$。两边都为正，所以这等价于$2d + 1 \leq \sqrt{8p + 1}$，即$d \leq (\sqrt{8p + 1} - 1)/2$。$p$的对角线是满足$T(d) \leq p$的最大$d$，也就是右边取整后的值。对$p = 1000$：$\sqrt{8001} \approx 89.45$，且$(89.45 - 1)/2 \approx 44.2$，所以$d = 44$。
4. 在 Python 中：先`d = (math.isqrt(8*p + 1) - 1) // 2`，再`n = p - d*(d + 1)//2`和`m = d - n`。整数平方根给出$\lfloor \sqrt{8p + 1} \rfloor$；因为$2d + 1$是整数，$2d + 1 \leq \sqrt{8p+1}$成立当且仅当$2d + 1 \leq \lfloor \sqrt{8p+1} \rfloor$成立。所以这个公式对所有$p$都精确。
:::

::: solution exr:card-pigeonhole-apply
1. 鸽子是367个人，洞是全年最多366天。
2. 孔是五对$\{1, 10\}$、$\{2, 9\}$、$\{3, 8\}$、$\{4, 7\}$和$\{5, 6\}$，每个数都放进它所属的那一对里。五个孔里有六个数：两个数在同一对中，它们的和是11。
3. 孔是除以 4 后得到的四个余数$0, 1, 2, 3$。五个整数中有两个余数相同，所以它们的差是 4 的倍数。
4. 洞是五十对$\{1, 2\}, \{3, 4\}, \dots, \{99, 100\}$。51 个数中有两个在同一对里，所以它们相邻。
:::

::: solution exr:card-diagonal-list
1. 对角线是$0, 1, 0, 0, 1$，因此$d$以$1, 0, 1, 1, 0$开头。
2. $d$在第0位与$f(0)$不同，在第1位与$f(1)$不同，在第0位与$f(2)$不同，在第3位与$f(3)$不同，在第1位与$f(4)$不同。证明保证两者在第$k$位不同，但也可能在更早的位置就不同。
3. 不对。新列表仍然是无穷多个序列排成的列表，所以@thm:cantor-diagonal仍然适用，它自己的翻转对角线也不在其中。一个一个地添加序列，永远不能把列表列完。
:::

::: solution exr:card-lean-pigeonhole
```lean
example (f : Fin 10 → Fin 9) : ∃ x y, x ≠ y ∧ f x = f y :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)
```

`by simp`证明了`Fintype.card (Fin 9) < Fintype.card (Fin 10)`，即$9 < 10$。该命题指出：若10只鸽子坐在9个洞里，则两只不同的鸽子$x$和$y$会坐在同一个洞里。
:::

::: solution exr:card-finite-subsets
1. $b(\{0, 2, 3\}) = 1 + 4 + 8 = 13$。又因为$100 = 64 + 32 + 4 = 2^6 + 2^5 + 2^2$，所以$S = \{2, 5, 6\}$。
2. 每个自然数都能唯一地写成不同的 2 的幂之和，这就是二进制表示。存在性说明$b$是满射，唯一性说明$b$是单射。逆映射把$m$映到$m$的二进制表示中数字 1 所在位置的集合。
3. 由第 2 部分可知，集合$F$是可数的。如果无限子集组成的集合$I$也可数，那么由@prop:card-union-two可知$\mathcal{P}(\mathbb{N}) = F \cup I$可数。这与@cor:card-power-nat-uncountable矛盾。
:::

::: solution exr:card-interval-bijection
1. 当$0 < x < 1$时，值$\frac{x}{1 - x}$是正数。当$y > 0$时，方程$y = \frac{x}{1 - x}$解得$x = \frac{y}{1 + y}$，它在$(0, 1)$中。所以$y \mapsto \frac{y}{1 + y}$是它的反函数，由@thm:bijective-iff-inverse可知该函数是双射。
2. 当$0 < x < 1$时，$\frac1x > 1$。从$(1, \infty)$到$(0, 1)$的函数$y \mapsto \frac1y$是它的反函数，因为$\frac{1}{1/x} = x$。
3. $x \mapsto e^x$的反函数是$y \mapsto \ln y$。
4. 第 1 部分给出$(0, 1) \approx (0, \infty)$，第 3 部分给出$\mathbb{R} \approx (0, \infty)$。由对称性和传递性，$(0, 1) \approx \mathbb{R}$。一个显式的双射是$x \mapsto \ln \frac{x}{1 - x}$。
:::

::: solution exr:card-union-finite
1. 设$f \colon A \to \{1, \dots, m\}$和$g \colon B \to \{1, \dots, n\}$是双射。对$a \in A$令$h(a) = f(a)$，对$b \in B$令$h(b) = m + g(b)$。因为$A$和$B$不相交，这就定义了$A \cup B$上的一个函数。它的逆函数把$k \leq m$映到$f^{-1}(k)$，把$k > m$映到$g^{-1}(k - m)$。
2. $A$和$B \setminus A$不相交，并集是$A \cup B$。并且$B$是$A \cap B$和$B \setminus A$的不交并。由第 1 部分，$\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \setminus A \rvert$，$\lvert B \rvert = \lvert A \cap B \rvert + \lvert B \setminus A \rvert$。相减即得。
3. 若$\lvert B \rvert = 0$，则$B = \varnothing$，且$A \times B = \varnothing$。假设公式对含$n$个元素的集合成立。设$\lvert B \rvert = n + 1$。选$b \in B$，并令$B' = B \setminus \{b\}$。那么$A \times B$是$A \times B'$和$A \times \{b\}$的不交并，它们分别有$\lvert A \rvert n$和$\lvert A \rvert$个元素。由第 1 部分，$\lvert A \times B \rvert = \lvert A \rvert (n + 1)$。
:::

::: solution exr:card-equinumerous-power
1. 对$S \subseteq A$，令$H(S) = h(S)$；对$T \subseteq B$，令$K(T) = h^{-1}(T)$，后者是反函数下的像。那么$K(H(S)) = h^{-1}(h(S)) = S$，因为每个元素$h(s)$都映回$s$。同理$H(K(T)) = T$。所以$H$是双射。
2. 函数$(b, b') \mapsto (h^{-1}(b), h^{-1}(b'))$是它的反函数。
3. 取一个双射$h \colon \mathbb{Q} \to \mathbb{N}$（@thm:rationals-countable）。第 1 部分给出$\mathcal{P}(\mathbb{Q}) \approx \mathcal{P}(\mathbb{N})$。第 2 部分给出$\mathbb{Q} \times \mathbb{Q} \approx \mathbb{N} \times \mathbb{N}$，并由@prop:card-pairing得到$\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$。
:::

::: solution exr:card-calkin-wilf-compute
1. $\frac15, \frac54, \frac47, \frac73, \frac38, \frac85, \frac57, \frac72, \frac27, \frac75, \frac58, \frac83, \frac37, \frac74, \frac45, \frac51$.
2. 左孩子$\frac{a}{a + b}$小于 1，右孩子$\frac{a + b}{b}$大于 1。所以当$\frac ab$满足$a < b$时，父节点$\frac{a'}{b'}$满足$a' = a$和$a' + b' = b$，也就是$\frac{a}{b - a}$。当$a > b$时，右孩子的情况相同。$\frac37$的父节点是$\frac34$、$\frac31$、$\frac21$和$\frac11$。
3. 从根节点出发：$\frac21$是右孩子，$\frac31$是右孩子，$\frac34$是左孩子，$\frac37$是左孩子。这个词是 RRLL，即二进制数$1100$，也就是 12。第 1 部分中，分数$\frac37$排在第 12 个位置（从 0 开始编号）。
4. 前四层共有$1 + 2 + 4 + 8 = 15$个分数，所以$\frac37$是第$15 + 13 = 28$个分数。
:::

::: solution exr:card-irrationals-uncountable
1. $\mathbb{R} = \mathbb{Q} \cup (\mathbb{R} \setminus \mathbb{Q})$。如果两部分都可数，那么由@prop:card-union-two可知$\mathbb{R}$可数，这与@ex:card-reals-uncountable矛盾。
2. 函数$x \mapsto a + (b - a) x$是从$(0, 1)$到$(a, b)$的双射，所以$(a, b)$不可数。其中的有理数组成可数集，所以按第 1 部分的论证，其中的无理数组成不可数集。
3. 如果每个实数都是代数数，那么$\mathbb{R}$就是可数集。所以存在超越数，而且按第 1 部分的论证，超越数甚至组成不可数集。
:::

::: solution exr:card-no-universal-set
1. $V$的每个子集$S$都是集合，所以$S \in V$。
2. $V$非空，因为$\varnothing \in V$。当$x$是$V$的子集时，令$r(x) = x$；否则令$r(x) = \varnothing$。那么$r \colon V \to \mathcal{P}(V)$，并且对每个$S \in \mathcal{P}(V)$都有$r(S) = S$，所以$r$是满射。它是包含映射的左逆，正如@prop:left-inverse-injective所说。
3. @thm:cantor-power-set指出，没有函数$V \to \mathcal{P}(V)$是满射的。所以$V$不存在。
4. $D = \{x \in V \mid x \notin r(x)\}$。对每个$V$的子集$x$（由第 1 部分，这就是每个集合），都有$r(x) = x$，所以$D = \{x \mid x \notin x\}$。这就是罗素集。把康托尔的证明用到所有集合组成的集合上，就得到罗素悖论；罗素就是这样发现它的。
:::

::: solution exr:card-lean-cantor
```lean
example {α : Type} (f : α → α → Bool) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf (fun x => !f x x)
  have h := congrFun ha a
  simp at h
```

这些线就是`diagonal`中的线，其中`α`表示`ℕ`。当$\alpha = \mathbb{N}$时，函数`ℕ → Bool`是一串 0 和 1，所以`f`是序列的列表，结果是@thm:cantor-diagonal。对任意$\alpha$，函数$\alpha \to$`Bool`是$\alpha$的某个子集的指示函数，如@sec:diagonal-argument所示。所以`f`给$\alpha$的每个元素指定一个子集，而结果表明这样的指定不能取遍所有子集。翻转的对角线`fun x => !f x x`是康托尔集$D$的指示函数。
:::

::: hint exr:card-closed-open-interval
1. 设$h(0) = \frac12$，$h(1) = \frac13$，对$n \geq 2$令$h(\frac1n) = \frac{1}{n + 2}$，对其他每个$x$令$h(x) = x$。点$0, 1, \frac12, \frac13, \dots$表示住店的客人，每个点向前挪两间房。验证$h$是单射，并且$(0, 1)$中的每个点都能取到。
2. 用同样的思路：令$0 \mapsto \frac12$，并对$n \geq 2$令$\frac1n \mapsto \frac{1}{n + 1}$。
3. 设$c_0, c_1, \dots$是可数无限子集的元素，选取时使$c_0 = a$。（如果$a$不在该子集中，就加进去。）把$c_n$映到$c_{n+1}$，其他元素都不动。这是从$A$到$A \setminus \{a\}$的双射。
:::

::: hint exr:card-functions-uncountable
1. 设$g(n) = f_n(n) + 1$。那么$g(n) \neq f_n(n)$，所以对每个$n$都有$g \neq f_n$。
2. 由 0 和 1 组成的序列是取值于 0 和 1 的函数$\mathbb{N} \to \mathbb{N}$，所以包含映射是单射。可数集的子集是可数的。
3. 严格递增函数$f$由它的值集$f(\mathbb{N})$决定，这个值集是$\mathbb{N}$的无限子集。每个无限子集都是唯一一个严格递增函数的值集：把它的元素按从小到大列出。由@exr:card-finite-subsets可知，无限子集组成不可数集。
4. 这样的函数可由它的值组成的有限列表给出，一直列到最后一个非零值为止，所以@prop:card-finite-sequences适用。
:::

::: hint exr:card-infinite-countable-subset
1. 如果$A \setminus \{a_0, \dots, a_n\}$是空集，那么$A = \{a_0, \dots, a_n\}$就是有限集。这些元素互不相同，因为每个新元素都不同于以前的元素。
2. $n \mapsto a_n$是从$\mathbb{N}$到$\{a_0, a_1, \dots\}$的双射。第 1 部分在没有规则的情况下作了无穷多次选择，所以用到了选择公理的一种形式，叫做依赖选择。没有选择公理时，某些集合论模型中存在无穷集，其中没有可数无限子集。
3. 设$h(a_n) = a_{n+1}$，并且对不在序列中的每个$x$令$h(x) = x$。那么$h$是从$A$到$A \setminus \{a_0\}$的双射。
:::

::: hint exr:card-divisor-pigeonhole
1. 奇数部分$m$位于$\{1, 3, 5, \dots, 2n - 1\}$，其中有$n$个元素。
2. 选出的两个数有相同的奇数部分：$2^k m$和$2^l m$，其中$k < l$。前者整除后者。
3. $\{n + 1, n + 2, \dots, 2n\}$。其中任意两个数的商都大于 1 且小于 2。
4. 把$n$对$\{1, 2\}, \{3, 4\}, \dots, \{2n - 1, 2n\}$当作孔。两个相邻的数没有大于 1 的公约数。
:::

::: hint exr:card-lean-odd
两个证明都遵循`evenEquiv`。对于`left_inv`，先用`show`，目标是`(2 * n + 1) / 2 = n`，再由`omega`证明它。对于`right_inv`，先用`obtain ⟨k, hk⟩ := m.2`和`ext`，然后再用`show 2 * (m.1 / 2) + 1 = m.1`和`omega`。得到的值分别是`(oddEquiv 4).1 = 9`和`oddEquiv.symm ⟨11, by decide⟩ = 5`。
:::

::: hint exr:card-algebraic-countable
1. 对$k$进行归纳。一次多项式有一个根。若$k + 1$次多项式$p$有一个根$r$，则其余根是$q$的根。
2. 对于每个多项式$p \neq 0$，其实根的集合是有限的。多项式构成一个可数集，因此代数数是可数个有限集合的并集。
3. 每一个$\lvert c_i \rvert \leq N$都满足$k \leq N$，因此高度为$N$的多项式至多有$N (2N + 1)^{N + 1}$个。先列出高度为1的多项式的根，再列出高度为2的，依此类推，并跳过重复的根。此过程无需选择公理。
4. 最小高度是 2，对应 $x$ 和 $-x$。高度 3 对应 $\pm 2x$、$\pm x \pm 1$ 和 $\pm x^2$。根为 $0$、$1$ 和 $-1$。
:::

::: hint exr:card-plane-line
1. $x \mapsto (x, \frac12)$.
2. 若$g(x, y) = g(x', y')$，比较奇数位与偶数位上的数字。$g(x, y)$的十进制表示不以9结尾，因此它是该数唯一的这种十进制表示。
3. 如果$0.1919\dots = g(x, y)$，则$y$的所有数字都是9。
4. 对第1和第2部分使用@thm:schroeder-bernstein。然后使用$\mathbb{R} \times \mathbb{R} \approx (0, 1) \times (0, 1)$，如同@exr:card-equinumerous-power的第2部分。
:::
