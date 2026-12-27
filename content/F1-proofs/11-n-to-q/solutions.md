---
title: 答案与解法
---

## 自我检测

::: answer chk:nq-peano
1. 不对。起点 1 是后继的一处取值，因为$1 = 0 + 1$，所以公理2不成立。归纳公理也不成立：集合$\{1, 2, 3, \dots\}$包含 1，并对后继封闭，但它不是整个$\mathbb{N}$。后继是单射，所以公理1成立。
2. 在从$n$到$s(n)$这一步中，若数对$(s(m), g(w))$等于$(s(n), y)$，则有$s(m) = s(n)$；再由单射性得$m = n$。于是$n$处的值唯一，所以$w = x$，且$g(w) = g(x)$。
3. $f(n) = 5 + 3n$: $f(0) = 5$，和$f(n + 1) = f(n) + 3$。
:::

::: answer chk:nq-arith
1. $2 \cdot 2 = 2 \cdot s(1) = 2 \cdot 1 + 2 = (2 \cdot 0 + 2) + 2 = (0 + 2) + 2$. 下一题 $0 + 2 = s(0 + 1) = s(s(0 + 0)) = s(s(0)) = 2$. 上一题 $2 + 2 = s(2 + 1) = s(s(2 + 0)) = s(s(2)) = s(3) = 4$.
2. 在归纳步骤的最后一步，$s(k + m) = s(k) + m$。
3. $m + n = m + n$表明$m \leq m + n$，其中$k = n$。再由@lem:nq-add-left的第1部分可得$n = 0 + n$，所以$0 \leq n$。
:::

::: answer chk:nq-int
1. $[(1 \cdot 5 + 4 \cdot 2, \; 1 \cdot 2 + 4 \cdot 5)] = [(13, 22)]$，等于$-9$。验证：$[(1, 4)] = -3$，$[(5, 2)] = 3$，于是$(-3) \cdot 3 = -9$。
2. 设$x = [(a, b)]$，则$-x = [(b, a)]$，且$-(-x) = [(a, b)] = x$。
3. 测试$a \leq c$不是良定义的。数对$(0, 0)$和$(1, 1)$都属于 0 所在的类。把 0 和它自己比较。用数对$(1, 1)$和$(0, 0)$时，测试写成$1 \leq 0$，为假。用数对$(0, 0)$和$(0, 0)$时，测试写成$0 \leq 0$，为真。所以答案取决于所选数对。测试$a + d \leq b + c$比较差值，而差值与所选数对无关。
:::

::: answer chk:nq-rat
1. $2 \cdot 2 = 4$和$(-4) \cdot (-1) = 4$，所以$(2, -4) \sim (-1, 2)$。最简形式是$(-1, 2)$，这个数是$-\frac12$。
2. $\frac12 + \frac13 = \frac{1 \cdot 3 + 2 \cdot 1}{2 \cdot 3} = \frac56$. $\frac23 \cdot \frac94 = \frac{18}{12} = \frac32$.
3. 从余数 2 开始循环：数字依次是$2, 8, 5, 7, 1, 4$，然后余数 2 又出现。所以$\frac27 = 0.\overline{285714}$。
:::

::: answer chk:nq-gap
1. $N(\frac32) = \frac{9/4 + 2}{3} = \frac{17}{12}$，且$\left(\frac{17}{12}\right)^2 = \frac{289}{144} > \frac{288}{144} = 2$。
2. 第3部分。它的证明用到：没有上界的平方等于2。对新的集合来说，上界 2 的平方是 4，也就是定义中给出的上界，所以证明中的两种情况都不适用。把$\frac{b^2 + 4}{2b}$替换为$N$的映射把 2 送到 2，并没有给出更小的上界。
3. 数 1 是一个上界。设$b < 1$，则$\frac{b + 1}{2}$在集合中，且大于$b$，所以$b$不是上界。因此 1 是最小上界。对每个$q < 1$，数$\frac{q + 1}{2}$都是集合中更大的元素，所以这个集合没有最大元素。
:::

::: answer chk:nq-reals
1. 完备性。由平方小于 2 的有理数组成的集合$A$有上界，但在$\mathbb{Q}$中没有最小上界（@prop:rationals-gap）。
2. 分割$\{q \in \mathbb{Q} : q < \frac12\}$。
3. 由$n$个 9 组成的小数是$1 - 10^{-n}$。所以，对每个$n$，$0.999\ldots$至少是$1 - 10^{-n}$，至多是 1。若实数$d \geq 0$满足对每个$n$都有$d \leq 10^{-n}$，则这个实数就是 0，所以$1 - 0.999\ldots = 0$。
:::

::: answer chk:nq-lean
1. 公理1，它说明后继映射是单射：由`succ n = succ m`可得`n = m`。
2. 目标是`add (succ m) (succ k) = succ (add m (succ k))`。用`add_succ`重写后，左边变成`succ (add (succ m) k)`，然后可用假设`ih`。
3. 它打印出`2`。商$10/(-4)$的最简形式是$-5/2$。负号移到分子上，因为分母的类型是`ℕ`。
:::

## 参考答案

::: solution exr:nq-peano-or-not
1. 成立。映射$x \mapsto 2x$是单射，而且$2x = 1$在 2 的幂中没有解。包含 1 且在加倍下封闭的集合，对每个$n$都包含$2^n$；这可由关于$n$、在$\mathbb{N}$中进行的归纳得到。
2. 不成立。公理2不成立，因为$0 = s(-1)$。归纳公理不成立：$\mathbb{N}$包含 0，并对$s$封闭，但$\mathbb{N} \neq \mathbb{Z}$。后继是单射。
3. 不成立。后继是单射，且 0 不是后继的取值，因为$n + 2 \geq 2$。归纳公理不成立：偶数集包含 0，并对$s$封闭。
4. 不成立。公理2不成立，因为$s(0) = 0$。其余两条公理成立。
5. 不成立。公理2不成立，因为$s(0) = 1$；归纳公理也不成立，因为$\{1, 2, 3, \dots\}$包含 1，并对$s$封闭。后继是单射。
:::

::: solution exr:nq-compute-recursion
1. $2 + 3 = s(2 + 2) = s(s(2 + 1)) = s(s(s(2 + 0))) = s(s(s(2))) = s(s(3)) = s(4) = 5$。而$3 \cdot 2 = 3 \cdot 1 + 3 = (3 \cdot 0 + 3) + 3 = (0 + 3) + 3 = 3 + 3$，以及$3 + 3 = s(s(s(3))) = 6$也同样。
2. $f(0) = 3$, $f(1) = 9$, $f(2) = 81$, $f(3) = 6561$。通常有 $f(n) = 3^{2^n}$：这适用于 $n = 0$，以及 $f(n + 1) = \left(3^{2^n}\right)^2 = 3^{2^{n + 1}}$。
3. 数值交替出现：$0, 1, 0, 1, \dots$。对$k$进行归纳，得$f(2k) = 0$和$f(2k + 1) = 1$。因此，$f(n) = 1$恰好在奇数$n$上成立。
:::

::: solution exr:nq-add-assoc
固定 $k$ 和 $m$，并对 $n$ 进行归纳。对于 $n = 0$：$(k + m) + 0 = k + m = k + (m + 0)$。假设 $(k + m) + j = k + (m + j)$。那么
$$ (k + m) + s(j) = s((k + m) + j) = s(k + (m + j)) = k + s(m + j) = k + (m + s(j)) , $$
由@eq:nq-add、归纳假设，以及@eq:nq-add两次得出。规则$n + 1 = s(n)$是$n = 0$情形下的@eq:nq-add，如@sec:nat-arithmetic所示。且$1 + n = s(0) + n = s(0 + n) = s(n)$由@lem:nq-add-left得出。
:::

::: solution exr:nq-pairs-compute
1. $[(3, 7)] + [(5, 1)] = [(8, 8)] = 0$. $[(3, 7)] \cdot [(5, 1)] = [(15 + 7, \; 3 + 35)] = [(22, 38)] = -16$. 验证：$(-4) \cdot 4 = -16$.
2. $-[(4, 9)] = [(9, 4)] = 5$. 且 $x = [(1, 8)] + [(2, 6)] = [(3, 14)] = -11$. 验证：$-11 + 4 = -7$.
3. $\frac23 + \frac{-1}{6} = \frac{2 \cdot 6 + 3 \cdot (-1)}{18} = \frac{9}{18} = \frac12$. $\frac{3}{-4} \cdot \frac89 = \frac{24}{-36} = -\frac23$.
4. 逆是$\frac{6}{-4}$，且$(6, -4) \sim (-3, 2)$。所以逆是$-\frac32$。
:::

::: solution exr:nq-decimals-compute
1. $\frac{1}{13} = 0.\overline{076923}$，$\frac37 = 0.\overline{428571}$和$\frac{1}{12} = 0.08\overline{3}$。
2. $0.\overline{36} = \frac{36}{99} = \frac{4}{11}$。对于$x = 0.1\overline{6}$：$10x = 1.\overline{6} = 1 + \frac23 = \frac53$，所以$x = \frac16$。
3. $q = 7, 17, 19, 23, 29, 47$。这些数都是质数。当$q$是不等于 2 和 5 的质数时，每个循环节长度都整除$q - 1$；而这些质数正是循环节尽可能长的情形。
:::

::: solution exr:nq-lean-add-assoc
```lean
theorem add_assoc' (a b c : MyNat) : add (add a b) c = add a (add b c) := by
  induction c with
  | zero => rfl
  | succ k ih => rw [add_succ, add_succ, add_succ, ih]
```

对于`zero`，两边都化为`add a b`，且`rfl`验证了这一点。对于`succ k`，三次重写将每一个`succ`移到外面，正如在@exr:nq-add-assoc的证明中三次使用@eq:nq-add一样。然后`ih`关闭了目标。
:::

::: solution exr:nq-mul-comm
第一部分：先用数学归纳法证明$0 \cdot n = 0$，再证明$0 \cdot 0 = 0$和$0 \cdot s(k) = 0 \cdot k + 0 = 0 + 0 = 0$。接着对$n$进行数学归纳法证明$s(m) \cdot n = mn + n$。对于$n = 0$，两边都等于0。假设$s(m) \cdot k = mk + k$成立。那么
$$ s(m) \cdot s(k) = s(m) \cdot k + s(m) = (mk + k) + s(m) = s(mk + k + m) , $$
并且$m \cdot s(k) + s(k) = (mk + m) + s(k) = s(mk + m + k)$。两者一致，因为加法具有交换性和结合性。最后，$1 \cdot n = s(0) \cdot n = 0 \cdot n + n = n$。

第三部分：对 $n$ 进行归纳。对于 $n = 0$：$m \cdot 0 = 0 = 0 \cdot m$ 由第一部分得出。假设 $mk = km$。则 $m \cdot s(k) = mk + m = km + m = s(k) \cdot m$，由第一部分得出。

第四部分：对 $n$ 进行归纳。对于 $n = 0$，两边均为 0。假设 $(km)j = k(mj)$。则 $(km) \cdot s(j) = (km)j + km = k(mj) + km = k(mj + m) = k(m \cdot s(j))$，由第二部分得出。
:::

::: solution exr:nq-int-order
在$\mathbb{N}$中，$x + t \leq y + t$给出$x \leq y$：由$y + t = (x + t) + k$，约去得$y = x + k$。

1. 设 $a + b' = a' + b$ 和 $c + d' = c' + d$，并假设 $a + d \leq b + c$。将 $b' + c'$ 加到等式两边：
$$ (a + b') + (d + c') \leq (b + c) + (b' + c') . $$
左边是$(a' + b) + (c + d') = (a' + d') + (b + c)$。约去$b + c$得到$a' + d' \leq b' + c'$。逆命题中角色互换，情况相同。
2. 自反性：$a + b \leq b + a$。反对称性：由$a + d \leq b + c$和$c + b \leq d + a$得到$a + d = b + c$，这说明$(a, b) \sim (c, d)$。传递性：把$a + d \leq b + c$和$c + f \leq d + e$相加，两边消去$c + d$，得到$a + f \leq b + e$。可比性：$a + d$和$b + c$在$\mathbb{N}$中是可比较的。
3. 设 $x = [(a, b)]$、$y = [(c, d)]$ 和 $w = [(e, f)]$。该命题是 $(a + e) + (d + f) \leq (b + f) + (c + e)$，即 $a + d \leq b + c$加上 $e + f$。
:::

::: solution exr:nq-minus-times-minus
1. $x \cdot 0 = x(0 + 0) = x \cdot 0 + x \cdot 0$。两边都加上$-(x \cdot 0)$，得到$0 = x \cdot 0$。接下来，$(-x)y + xy = (-x + x)y = 0 \cdot y = 0$。满足$u + v = 0$的数$v$就是$-u$，因为$v = v + (u + (-u)) = (v + u) + (-u) = -u$。所以$(-x)y = -(xy)$。然后$(-x)(-y) = -(x(-y)) = -(-(xy)) = xy$，这里两次使用该规则，并用@chk:nq-int。
2. 第1部分的证明仅使用了规则1和规则2，因此它适用于$\odot$。每个整数都是$m$或$-m$，且与$m \in \mathbb{N}$（@prop:int-from-pairs）有关。对于$m, n \in \mathbb{N}$：
$$ (-m) \odot n = -(m \odot n) = -(mn) = (-m)n, \qquad (-m) \odot (-n) = m \odot n = mn = (-m)(-n) , $$
并且$m \odot (-n) = m(-n)$同样如此。
3. 任何在$\mathbb{Z}$上的乘法运算，若遵守通常规则并扩展$\mathbb{N}$的乘积，则必须得到$(-1)(-1) = 1$。该规则由分配律决定，而非人为约定。
:::

::: solution exr:nq-rat-order
1. 设$(a, b) \sim (a', b')$和$(c, d) \sim (c', d')$，所有四个分母均为正数。假设$ad \leq bc$。乘以$b'd' > 0$，并使用$ab' = a'b$和$cd' = c'd$：
$$ a'd' \cdot bd = (ab') \, d d' \leq (cd') \, b b' = b'c' \cdot bd . $$
由于$bd > 0$，这就得到$a'd' \leq b'c'$。逆命题同样成立。
2. 设$x = \frac{a}{b}$、$y = \frac{c}{d}$、$w = \frac{e}{f}$，且$b, d, f > 0$，和$ad \leq bc$。则$x + w = \frac{af + be}{bf}$与$y + w = \frac{cf + de}{df}$，和
$$ (af + be) \, df = ad f^2 + bdef \leq bc f^2 + bdef = bf \, (cf + de) . $$
接下来，$0 \leq \frac{a}{b}$表示$0 \cdot b \leq 1 \cdot a$，即$a \geq 0$。如果$a, c \geq 0$，则$xy = \frac{ac}{bd}$且$ac \geq 0$和$bd > 0$。
3. 若$b > 0$，则$\frac{a}{b} > 0$当且仅当$a > 0$，由第2部分可知。若$b < 0$，写出$\frac{a}{b} = \frac{-a}{-b}$，其为正当且仅当$-a > 0$，即$a < 0$。
:::

::: solution exr:nq-dense
1. 由$x < y$得$2x < x + y < 2y$，将$x$相加后再加$y$。乘以$\frac12 > 0$。
2. 设$m_1$为$x$与$y$的平均值，设$m_{k + 1}$为$x$与$m_k$的平均值。则$x < \dots < m_3 < m_2 < m_1 < y$，因此数$m_k$互不相同，且位于$x$与$y$之间。
3. 设 $x > 0$。将第一部分应用于 $0 < x$，得 $0 < \frac{x}{2} < x$。所以 $\frac{x}{2}$是一个更小的正有理数。
4. 写出$x = \frac{a}{b}$与$a, b \geq 1$。取$n = b$。然后$\frac{1}{b + 1} < \frac{a}{b}$，因为$b < a(b + 1)$。
:::

::: solution exr:nq-lean-succ-mul
```lean
theorem succ_mul (m n : MyNat) : mul (succ m) n = add (mul m n) n := by
  induction n with
  | zero => rfl
  | succ k ih =>
    show add (mul (succ m) k) (succ m) = add (add (mul m k) m) (succ k)
    rw [ih, add_succ, add_succ, add_assoc, add_assoc, add_comm k m]
```

在`ih`之后，再运用两次`add_succ`，目标是`succ (add (add (mul m k) k) m) = succ (add (add (mul m k) m) k)`。两次运用`add_assoc`对两边进行分组，而`add_comm k m`使它们相等。这是@prop:nq-mul-rules第一部分的第二条规则。
:::

## 提示

::: hint exr:nq-decimals-rational
1. 移动点 $l$ 会得到 $10^l x = B + x$。
2. 设 $y = 10^k x - A$，其中 $A$是数字 $a_1 \cdots a_k$。则 $y$从第一位开始重复，因此 $x = \frac{A + y}{10^k}$。
3. 一个方向是第2部分，另一个是@prop:nq-decimal-repeats。公式给出$0.\overline{9} = \frac{9}{9} = 1$，与@chk:nq-reals一致。
:::

::: hint exr:nq-gap-three
1. 依照@thm:no-rational-square-two的证明。若 3 整除$a^2$，则 3 整除$a$：检验余数 0、1 和 2。
2. $M(b) = \frac{b^2 + 3}{2b}$，结合$M(b)^2 - 3 = \left(\frac{b^2 - 3}{2b}\right)^2$和$b - M(b) = \frac{b^2 - 3}{2b}$。
3. 证明的第二部分用$p = \frac{3}{M(q)} = \frac{6q}{q^2 + 3}$，并用界值3代替界值2。
4. $2 \mapsto \frac74 \mapsto \frac{97}{56} \mapsto \frac{18817}{10864}$，且与$\sqrt3$的误差在$3 \cdot 10^{-9}$以内。
:::

::: hint exr:nq-recursion-parameter
1. 设$F \colon \mathbb{N} \to Y$为定理中的函数。用数学归纳法证明$F(n)$的第一个项是$n$，并令$f(n)$为其第二个项。为证明唯一性，若存在另一解$f'$，则可得函数$n \mapsto (n, f'(n))$，该函数满足与$F$相同的递推关系。
2. $a = 1$ 和 $h(n, x) = s(n) \cdot x$。
3. $Y = \mathbb{N} \times \mathbb{N}$，起点$(0, 1)$和步长$g(u, v) = (v, u + v)$。
:::

::: hint exr:nq-lean-add-cancel
这里是一个证明：

```lean
theorem add_right_cancel' (m n k : MyNat) (h : add m k = add n k) : m = n := by
  induction k with
  | zero => exact h
  | succ j ih =>
    apply ih
    exact MyNat.succ.inj h
```

在这一步中，`h`表明`succ (add m j) = succ (add n j)`，而`MyNat.succ.inj`消去`succ`。这里用到的引理是后继函数的单射性，即@def:peano-system的公理1。
:::

::: hint exr:nq-peano-unique
1. 使用带有$X = P'$、$a = z'$和$g = s'$的定理。
2. 单射：对$n$用归纳法，证明对所有的$m$，由$\varphi(m) = \varphi(n)$可得$m = n$。对$m$使用@lem:nq-zero-or-successor，并使用第二个公理系统的公理 1 和公理 2。满射：$\varphi$的像包含$z'$，并且对$s'$封闭。
3. 对$n$归纳：$\varphi(m + s(n)) = s'(\varphi(m + n)) = s'(\varphi(m) + \varphi(n)) = \varphi(m) + s'(\varphi(n)) = \varphi(m) + \varphi(s(n))$。乘法也类似，只是其中涉及加法。
:::

::: hint exr:nq-ordered-field-contains-q
1. 若$1 < 0$，加上$-1$得$0 < -1$，所以$0 \leq (-1)(-1) = 1$，这与$1 < 0$矛盾。
2. 由数学归纳法证明$\iota(m + n) = \iota(m) + \iota(n)$，然后证明$\iota(mn) = \iota(m)\iota(n)$和$\iota(n) \geq 0$。若$m < n$，则$n = m + s(k)$，且$\iota(n) = \iota(m) + \iota(k) + 1 > \iota(m)$。
3. 若$a + d = b + c$，则$\iota(a) + \iota(d) = \iota(b) + \iota(c)$，所以$\iota(a) - \iota(b) = \iota(c) - \iota(d)$。若$ad = bc$与$b, d \neq 0$，则$\iota(b), \iota(d) \neq 0$由$\mathbb{Z}$上的单射性得出，且$\iota(a)\iota(b)^{-1} = \iota(c)\iota(d)^{-1}$。
:::
