---
title: 练习
---

::: exercise exr:nq-peano-or-not {level=1}
判断每个带有起点$z$和步骤$s$的集合是否构成皮亚诺系统（@def:peano-system）。如果不是，请指出每条不成立的公理，并说明理由。

1. 2的幂，$\{1, 2, 4, 8, \dots\}$，配以$z = 1$和$s(x) = 2x$。
2. $\mathbb{Z}$，配以$z = 0$和$s(n) = n + 1$。
3. $\mathbb{N}$，配以$z = 0$和$s(n) = n + 2$。
4. 集合$\{0\}$，配以$z = 0$和$s(0) = 0$。
5. $\mathbb{N}$，配以$z = 1$和$s(n) = n + 1$。
:::

::: exercise exr:nq-compute-recursion {level=1}
1. 由@eq:nq-add和@eq:nq-mul逐步计算$2 + 3$和$3 \cdot 2$，如@sec:nat-arithmetic所示。需要时，将每个数写成后继形式，例如$3 = s(2)$。
2. 递推定理（@thm:recursion-theorem）结合$X = \mathbb{N}$、$a = 3$与$g(x) = x^2$，得到函数$f$。计算$f(0)$、$f(1)$、$f(2)$和$f(3)$，并找出$f(n)$的公式。
3. 对于$X = \{0, 1\}$、$a = 0$和$g(x) = 1 - x$，定理给出了哪个函数$f$？描述满足$f(n) = 1$的$n$的集合。
:::

::: exercise exr:nq-add-assoc {level=1}
证明$(k + m) + n = k + (m + n)$对所有$k, m, n \in \mathbb{N}$成立。只对$n$用归纳法，并且只用@eq:nq-add。然后利用@sec:nat-arithmetic的结果证明$s(n) = n + 1$和$n + 1 = 1 + n$。
:::

::: exercise exr:nq-pairs-compute {level=1}
用代表元进行计算，并将每个结果表示为普通的整数或最简分数。

1. $[(3, 7)] + [(5, 1)]$和$[(3, 7)] \cdot [(5, 1)]$在$\mathbb{Z}$中。
2. $-[(4, 9)]$，以及整数 $x$ 与 $x + [(6, 2)] = [(1, 8)]$。
3. $\frac23 + \frac{-1}{6}$和$\frac{3}{-4} \cdot \frac{8}{9}$在$\mathbb{Q}$中的运算，按@eq:nq-rat-ops进行。
4. 求$\frac{-4}{6}$的加法逆元，并求类中的一对$(a, b)$，满足$b > 0$。
:::

::: exercise exr:nq-decimals-compute {level=1 compute=true}
1. 用长除法求出$\frac{1}{13}$、$\frac37$和$\frac{1}{12}$的小数展开。标出循环节。
2. 写出$0.\overline{36}$和$0.1\overline{6}$作为最简分数。
3. 用@sec:rationals中的函数`Expand`找出每个$q$（满足$3 \leq q \leq 50$），使得$\frac{1}{q}$的循环节有$q - 1$位，这是@prop:nq-decimal-repeats允许的最长长度。这些数有什么共同点？
:::

::: exercise exr:nq-lean-add-assoc {level=1 lean=true}
在@sec:numbers-in-lean的设定下，完成证明`MyNat`上的加法是结合的：

```lean
theorem add_assoc' (a b c : MyNat) : add (add a b) c = add a (add b c) := by
  induction c with
  | zero => sorry
  | succ k ih => sorry
```

将步骤与你对@exr:nq-add-assoc的证明进行比较。
:::

::: exercise exr:nq-mul-comm {level=2}
证明@prop:nq-mul-rules的第1、3、4部分。对于第3部分，对$n$进行归纳，并在步骤中使用第1部分。
:::

::: exercise exr:nq-int-order {level=2}
对于整数，令$[(a, b)] \leq [(c, d)]$表示$a + d \leq b + c$，如@sec:integer-pairs中所定义。

1. 证明这个关系是良定义的：如果$(a, b) \sim (a', b')$和$(c, d) \sim (c', d')$，则$a + d \leq b + c$成立当且仅当$a' + d' \leq b' + c'$成立。
2. 证明它在$\mathbb{Z}$上构成一个全序。
3. 证明对所有整数$x, y, w$，$x \leq y$给出$x + w \leq y + w$。
:::

::: exercise exr:nq-minus-times-minus {level=2}
1. 仅使用@prop:nq-int-rules中的规则1和规则2，证明对所有整数$x, y$，成立$x \cdot 0 = 0$、$(-x) y = -(xy)$和$(-x)(-y) = xy$。
2. 设$\odot$是$\mathbb{Z}$上的任意乘法运算，该运算满足@prop:nq-int-rules中的规则1和规则2，其中$\odot$代替乘积。假设$\odot$在$\mathbb{N}$的副本$m \odot n = mn$上与$\mathbb{N}$的乘积一致：对所有$m, n \in \mathbb{N}$成立。证明：对所有整数$x$和$y$，有$x \odot y = xy$。
3. 解释第2部分说明了“负负得正”这一规则的什么。
:::

::: exercise exr:nq-rat-order {level=2}
对于分母为正的有理数$b, d > 0$，令$\frac{a}{b} \leq \frac{c}{d}$表示$ad \leq bc$，如@sec:rationals所示。

1. 证明这个关系是良定义的。利用$u \leq v$和$w > 0$可得$uw \leq vw$在$\mathbb{Z}$中成立，并且反之亦然。
2. 证明$x \leq y$得出$x + w \leq y + w$，且$0 \leq x$与$0 \leq y$得出$0 \leq xy$。
3. 证明$\frac{a}{b} > 0$成立当且仅当$a$和$b$同号（即都为正或都为负）。
:::

::: exercise exr:nq-dense {level=2}
1. 设$x < y$为有理数。证明$x < \frac{x + y}{2} < y$。
2. 由此推出，在$x$与$y$之间有无穷多个有理数。
3. 证明不存在有理数$x > 0$是最小的正有理数。
4. 对每一个有理数$x > 0$，都存在一个自然数$n$，使得$\frac{1}{n + 1} < x$成立。
:::

::: exercise exr:nq-lean-succ-mul {level=2 lean=true}
同意@sec:numbers-in-lean中的设定，并使用那里定义的`mul`，完成以下证明：

```lean
theorem succ_mul (m n : MyNat) : mul (succ m) n = add (mul m n) n := by
  induction n with
  | zero => rfl
  | succ k ih =>
    show add (mul (succ m) k) (succ m) = add (add (mul m k) m) (succ k)
    sorry
```

使用`ih`、`add_succ`、`add_assoc`和`add_comm`。这是@prop:nq-mul-rules中的哪一部分？
:::

::: exercise exr:nq-decimals-rational {level=3}
1. 设$x = 0.\overline{b_1 b_2 \cdots b_l}$，是一个小数，其从第一位开始重复的数字块为$l$位。设$B$为由数字$b_1 b_2 \cdots b_l$组成的自然数。证明$x = \frac{B}{10^l - 1}$。可使用$(10^l - 1) x = B$，如@sec:rationals中的例子$0.\overline{27}$。
2. 把这个结论推广到从第$k + 1$位开始循环的小数$0.a_1 \cdots a_k \overline{b_1 \cdots b_l}$。
3. 由此推出：一个实数是有理数，当且仅当它的小数展开是循环的。第1部分的公式对$0.\overline{9}$给出什么？
:::

::: exercise exr:nq-gap-three {level=3}
设 $B = \{q \in \mathbb{Q} : q^2 < 3\}$。

1. 证明不存在平方为3的有理数。
2. 找出一个映射$M(b)$，使其类似于@sec:gaps-in-q中$N$的映射，并证明两条恒等式，用来替换@eq:nq-newton。
3. 证明$B$在$\mathbb{Q}$中没有最小上界。
4. 从 2 开始，应用 $M$三次。结果与 $\sqrt3$相差多少？
:::

::: exercise exr:nq-recursion-parameter {level=3}
设$X$为一个集合，设$a \in X$，且设$h \colon \mathbb{N} \times X \to X$为一个函数。

1. 证明：对每个$n$，恰好存在一个函数$f \colon \mathbb{N} \to X$，满足$f(0) = a$和$f(s(n)) = h(n, f(n))$。将@thm:recursion-theorem应用于集合$Y = \mathbb{N} \times X$、初始值$(0, a)$和递推步骤$g(n, x) = (s(n), h(n, x))$。
2. 利用第1部分来定义$n!$。
3. 斐波那契数满足$F_0 = 0$、$F_1 = 1$和$F_{n + 2} = F_{n + 1} + F_n$。取一个集合$Y$，再选定起始值和递推步骤，使@thm:recursion-theorem产生数对$(F_n, F_{n + 1})$。
:::

::: exercise exr:nq-lean-add-cancel {level=3 lean=true}
在@sec:numbers-in-lean的设定下，证明右消去律：

```lean
theorem add_right_cancel' (m n k : MyNat) (h : add m k = add n k) : m = n := by
  sorry
```

对`k`进行数学归纳。Lean 根据`MyNat`的定义得出引理`MyNat.succ.inj : succ a = succ b → a = b`。该引理表达了@def:peano-system的哪一个公理？
:::

::: exercise exr:nq-peano-unique {level=4 source=dedekind1888}
设$(P, z, s)$和$(P', z', s')$为两个皮亚诺系统。

1. 使用@thm:recursion-theorem可得到函数$\varphi \colon P \to P'$，其中包含$\varphi(z) = z'$和$\varphi(s(n)) = s'(\varphi(n))$。
2. 证明$\varphi$是一个双射。
3. 证明$\varphi$保持和与积：$\varphi(m + n) = \varphi(m) + \varphi(n)$和$\varphi(mn) = \varphi(m) \varphi(n)$，其中每个系统都具有@sec:nat-arithmetic的运算。

所以任意两个皮亚诺系统仅在于其元素的名称不同。戴德金于1888年证明了这一点。
:::

::: exercise exr:nq-ordered-field-contains-q {level=4}
设$F$为有序域：一个带有全序的域，其中$x \leq y$推出$x + w \leq y + w$，且$0 \leq x$与$0 \leq y$推出$0 \leq xy$。

1. 证明 $0 < 1$ 在 $F$ 中成立。
2. 定义$\iota \colon \mathbb{N} \to F$通过递归方式，初始值为$\iota(0) = 0$和$\iota(s(n)) = \iota(n) + 1$。证明$\iota$保持和、积以及顺序，并且是单射的。
3. 将$\iota$扩展至$\mathbb{Z}$由$\iota([(a, b)]) = \iota(a) - \iota(b)$实现，再扩展至$\mathbb{Q}$由$\iota(\frac{a}{b}) = \iota(a) \, \iota(b)^{-1}$实现。证明这两个规则都是良定义的，并且映射$\mathbb{Q} \to F$是单射的，且保持加法、乘法和顺序。

所以每个有序域都包含一个$\mathbb{Q}$的副本。特别地，$\mathbb{R}$也是如此。
:::

## 谈谈它

- 皮亚诺公理并未说明数是什么。它们只说明数之间如何关联。数3是一个对象，还是一个链中的位置？和同伴讨论一下，@exr:nq-peano-unique是否解决了这个问题。
- “负负得正”这一规则常被当作一个事实来教。学完@exr:nq-minus-times-minus后，你会怎样不用数对，向低年级的学生解释这个规则？
- 有理数$\frac12$在这一章中被描述为无穷多个数对组成的集合，而在Lean中则被描述为一个约分后的数对。两种描述给出相同的运算。你更喜欢哪一种描述？为什么？
- 有理数有间隙，但实际中的每次测量都得到有理数。那么，我们到底为什么需要实数？收集支持和反对的理由。
