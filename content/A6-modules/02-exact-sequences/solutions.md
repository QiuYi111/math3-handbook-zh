---
title: 答案与解法
---

## 自我检测

::: answer chk:exsq-diagrams
1. 是的。$f(1) = 2 \neq 0$，所以$f$是一对一的，且$\operatorname{im} f = \{0, 2\} = \ker g$，因为$2x = 0$在$\mathbb{Z}/4$中恰好对应于$x \in \{0, 2\}$。
2. 核是满足 $x$ 且 $9 \mid 6x$ 的元素集合，即 $3 \mid x$，因此核是 $\{0, 3, 6\} \cong \mathbb{Z}/3$。像集是 $6\mathbb{Z}/9\mathbb{Z} = \{0, 3, 6\}$，因此余核是 $\mathbb{Z}/3$。
3. 当 $b(2x) = 2 \cdot 3x$ 对所有 $x$ 都成立时，方块可交换。因此 $b(1) = 3$，且 $b$ 是乘以 $3$。
:::

::: answer chk:exsq-five
1. $a$和$c$是满射的。证明$b$是一对一的，利用了$a$和$c$是一对一的。
2. 是的，$c$是满射的，因为$cg = g'b$是满射的。如果$c(z) = 0$，写出$z = g(y)$。那么$g'(b(y)) = 0$，所以$b(y) = f'(a(x)) = b(f(x))$对于某个$x$成立，因此$y = f(x)$且$z = g(f(x)) = 0$。
3. $a = 1$有核与余核$0$。$b = 2$在$\mathbb{Z}$上的核为$0$，余核为$\mathbb{Z}/2$。$c: 0 \to \mathbb{Z}/2$的核为$0$，余核为$\mathbb{Z}/2$。
:::

::: answer chk:exsq-snake
1. 因为$f'$是单射的。
2. 中间模块 $\mathbb{Z}/2 \oplus \mathbb{Z}/2$被 $2$消灭，因此 $b = 0$。在第3步中，$b(y) = 0$，所以对每一个 $z$都有 $x = 0$和 $\delta(z) = 0$。
3. $d = \gcd(6, 4) = 2$，且该序列是 $0 \to 0 \to 0 \to \mathbb{Z}/2 \xrightarrow{\delta} \mathbb{Z}/4 \xrightarrow{6} \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$。
:::

::: answer chk:exsq-split
1. 是的。设 $s(x) = 4x$。它是有定义的，因为 $3 \cdot 4 = 12 = 0$在 $\mathbb{Z}/6$中，且 $g(s(1)) = 4 \bmod 3 = 1$。
2. 不会。若分裂映射 $s: \mathbb{Z}/2 \to \mathbb{Z}$ 存在，则有 $2s(1) = s(0) = 0$，所以 $s(1) = 0$，于是 $g(s(1)) = 0 \neq 1$。
3. $\mathbb{H} \cdot (0, 1)$。每个 $(a, b)$ 都是 $a(1, i) + (b - ai)(0, 1)$，而 $a(1, i) = (0, c)$ 迫使 $a = 0$。
:::

::: answer chk:exsq-extensions
1. 取 $e = 1$，则 $5e = 5$。而 $f(c) = 10c = 5$ 在 $\mathbb{Z}/25$ 中意味着 $2c \equiv 1 \pmod 5$。所以 $c = 3$。
2. 这样的序列只有一个，因为 $f(1) = 2$ 和 $g(x) = x \bmod 2$ 被强制确定，其不变量为 $c = 1$。所以共有 $2$ 个类：这一个和分裂的那一个。
3. $s(1) = (1, 0)$具有$g(s(1)) = 1$和$2s(1) = 0$，所以$s$是一个分裂。
:::

::: answer chk:exsq-index
1. 乘以 $4$ 在 $\mathbb{Z}/6$ 上的映射，核为 $\{0, 3\}$，像为 $\{0, 2, 4\}$，因此指数为 $1$。映射 $\mathbb{Z}/3 \to \mathbb{Z}/6$ 是单射，像为 $\{0, 2, 4\}$，因此指数为 $2 = 6/3$，正如 @prop:exsq-index-endomorphism 所述。
2. 核包含$(2, -1)$及其所有倍数，因此是无限的，指数未定义。余核是$\mathbb{Z}/2$。
3. $\ker f = 0$。余核是 $\mathbb{Z}^2 / \langle (3, 1), (0, 2) \rangle$，阶为 $|\det| = 6$，而 $(1, 0)$ 在其中的阶为 $6$。所以 $\operatorname{coker} f \cong \mathbb{Z}/6$ 且 $i(f) = 6$。
:::

::: answer chk:exsq-homology
1. $H_1 = \ker 2 = 0$，且 $H_0 = \mathbb{Z}/2$。
2. $r_1 = 0$ 且 $r_2 = 1$，Smith 对角元为 $2$。所以 $H_0 = \mathbb{Z}^2$、$H_1 = \mathbb{Z} \oplus \mathbb{Z}/2$ 且 $H_2 = \mathbb{Z}$，由 $e_2$ 张成。
3. 正合性意味着每个位置都有 $\ker d_k = \operatorname{im} d_{k+1}$，因此每个 $H_k$ 都是 $0$。
:::

## 练习题

::: solution exr:exsq-z3-exact
在第一个 $\mathbb{Z}$ 处：$3n = 0$ 迫使 $n = 0$。在 $\mathbb{Z}/3$ 处：$g$ 是满射。在中间：$\operatorname{im} f = 3\mathbb{Z} = \ker g$。它不分裂：若分裂映射 $s: \mathbb{Z}/3 \to \mathbb{Z}$ 存在，则有 $3s(1) = s(0) = 0$，所以 $s(1) = 0$。
:::

::: solution exr:exsq-ker-coker
1. $\det A = 16 - 24 = -8 \neq 0$，所以$A$在$\mathbb{Q}$和$\ker A = 0$上是一对一的。
2. 各元素的最大公约数是 $2$，两个不变因子的乘积是 $|\det A| = 8$（@prop:snf-minors）。因此，Smith 正规形是 $\operatorname{diag}(2, 4)$，余核是 $\mathbb{Z}/2 \oplus \mathbb{Z}/4$。
3. 余核有 $8 = |\det A|$ 个元素。
:::

::: solution exr:exsq-alternating
设 $K_j$ 是 $V_{j-1} \to V_j$ 的像，且 $K_1 = K_{n+1} = 0$。序列 $0 \to K_j \to V_j \to K_{j+1} \to 0$ 是正合的，所以 $\dim V_j = \dim K_j + \dim K_{j+1}$。在 $\sum_j (-1)^j \dim V_j$ 中，每个满足 $2 \le j \le n$ 的 $\dim K_j$ 都出现两次，符号相反，所以和为 $0$。
:::

::: solution exr:exsq-commute
左方块需要 $\beta \cdot 2x = 2 \cdot \alpha x$，所以 $\beta = \alpha$。右方块需要 $c(x \bmod 2) = \beta x \bmod 2$，所以 $c$ 是模 $2$ 乘以 $\beta$：当 $\beta$ 为奇数时是恒等映射，当 $\beta$ 为偶数时为 $0$。因此，该图可交换当且仅当 $\alpha = \beta$ 且 $c = \beta \bmod 2$。
:::

::: solution exr:exsq-homology-small
$\det d_1 = -2 \neq 0$，所以 $H_1 = \ker d_1 = 0$。各项的最大公约数是 $1$，所以 Smith 标准形为 $\operatorname{diag}(1, 2)$，且 $H_0 = \mathbb{Z}^2 / \operatorname{im} d_1 \cong \mathbb{Z}/2$。
:::

::: solution exr:exsq-not-split
$f$ 和 $g$ 都是 $k[x]$ 线性的：$f(x \cdot a) = 0 = a x^2 = x f(a)$，且 $g(xp) = 0 = x \cdot g(p)$。$f$ 是单射，$g$ 是满射，且 $\operatorname{im} f = kx = \ker g$。若存在分裂映射 $s$，则必有 $x s(1) = s(x \cdot 1) = s(0) = 0$。被 $x$ 零化的 $k[x]/(x^2)$ 的元素，就是 $kx$ 的元素，所以 $s(1) \in kx$ 且 $g(s(1)) = 0 \neq 1$。作为 $k$ 模它是可分裂的，由 @prop:exsq-division-ring-splits 可知 $s(1) = 1$。
:::

::: solution exr:exsq-extension-pq
设 $0 \to \mathbb{Z}/p \xrightarrow{f} E \xrightarrow{g} \mathbb{Z}/q \to 0$ 正合，且令 $g(e) = 1$。则 $g(qe) = 0$，所以 $qe = f(c)$。由于 $q$ 模 $p$ 是单位，存在 $a$，使得 $qa = -c$ 在 $\mathbb{Z}/p$ 中成立。则 $e' = e + f(a)$ 满足 $g(e') = 1$ 且 $qe' = f(c + qa) = 0$。所以 $s(j) = je'$ 是定义良好的同态 $\mathbb{Z}/q \to E$，且 $gs = \mathrm{id}$。此时只有一个类，即分裂类；而当 $q = p$ 时，有 $p$ 个类。
:::

::: solution exr:exsq-snake-three
这里 $m = 6$、$n = 3$ 且 $d = 3$。在 $\mathbb{Z}$ 上乘以 $3$ 的映射，核为 $0$，余核为 $\mathbb{Z}/3$。在 $\mathbb{Z}/6$ 上，它的核为 $\{0, 2, 4\}$，像为 $\{0, 3\}$，所以余核为 $\mathbb{Z}/3$。该序列为 $0 \to 0 \to 0 \to \{0, 2, 4\} \xrightarrow{\delta} \mathbb{Z}/3 \xrightarrow{6} \mathbb{Z}/3 \to \mathbb{Z}/3 \to 0$，其中映射 $6$ 为 $0$，所以 $\delta$ 是同构。对 $\delta(2)$：把 $2$ 提升到 $y = 2 \in \mathbb{Z}$；于是 $b(y) = 6 = f'(1)$，所以 $x = 1$，从而 $\delta(2) = 1 + 3\mathbb{Z}$。
:::

::: solution exr:exsq-index-matrix
$\det A = 6 \neq 0$，所以 $\ker A = 0$。各项的最大公约数为 $1$，所以 Smith 标准形为 $\operatorname{diag}(1, 6)$，余核为 $\mathbb{Z}/6$。指数是 $6$。
:::

::: solution exr:exsq-four-lemma
1. 第一部分的证明有四个步骤，用到了上行在 $A_2$ 和 $A_3$ 处的正合性，以及下行在 $B_2$ 处的正合性。还用到了 $\delta$ 和 $\beta$ 是单射、以及 $\alpha$ 是满射。这些步骤从未用到 $A_5$、$B_5$ 或 $\varepsilon$。
2. 如果行 $A_2 \to A_3 \to A_4 \to A_5$ 和 $B_2 \to B_3 \to B_4 \to B_5$ 是正合的，$\beta$ 和 $\delta$ 是满射，且 $\varepsilon$ 是单射，那么 $\gamma$ 是满射。
3. 各行都是正合的：上行有 $A_1 = A_4 = 0$，下行有 $\ker 0 = \mathbb{Z} = \operatorname{im} 1$ 和 $\ker 1 = 0 = \operatorname{im} 0$。从 $A_2$ 到 $B_3$ 的方块给出 $\gamma \circ 1 = 0 \circ \beta = 0$，所以 $\gamma = 0$，它不是单射。这里 $\beta$ 和 $\delta: 0 \to \mathbb{Z}$ 是单射，但 $\alpha: 0 \to \mathbb{Z}$ 不是满射。
:::

::: solution exr:exsq-compute-homology
两个乘积都是 $0$；对于平面而言，$(-1, 1, 0)$ 和 $(1, -1, 0)$ 都与列向量 $(1, 1, -1)$ 和 $(1, 1, 1)$ 垂直。

环面：$r_1 = 0$，且$d_2$的秩为$1$，Smith 形式为$\operatorname{diag}(1, 0)$。因此$H_0 = \mathbb{Z}$、$H_1 = \mathbb{Z}^{3 - 0 - 1} = \mathbb{Z}^2$和$H_2 = \mathbb{Z}^{2 - 1} = \mathbb{Z}$。

平面：$d_1$的秩为$1$，Smith 标准形中的条目为$1$。$d_2$的$2 \times 2$阶子式分别为$0$、$2$和$2$，因此其 Smith 标准形为$\operatorname{diag}(1, 2)$和$r_2 = 2$。所以$H_0 = \mathbb{Z}^{2 - 1} = \mathbb{Z}$，$H_1 = \mathbb{Z}^{3 - 1 - 2} \oplus \mathbb{Z}/2 = \mathbb{Z}/2$，$H_2 = \mathbb{Z}^{2 - 2} = 0$。这些是`TestHomology`所检验的值。
:::

::: solution exr:exsq-lean-exact
展开 `Function.Exact`，并利用 `intro y`。目标变为 `(y : ZMod 3) = 0 ↔ y ∈ Set.range (fun n => 3 * n)`。重写两边，使得它等价于 $3 \mid y$，当且仅当 $y = 3c$对某个 $c$成立，并从见证者 $c$证明每个方向。

```lean
example : Function.Exact (fun n : ℤ => 3 * n) (fun n : ℤ => (n : ZMod 3)) := by
  intro y
  rw [ZMod.intCast_zmod_eq_zero_iff_dvd, Set.mem_range]
  constructor
  · rintro ⟨c, rfl⟩
    exact ⟨c, by norm_num⟩
  · rintro ⟨c, rfl⟩
    exact ⟨c, by norm_num⟩
```
:::

::: solution exr:exsq-five-onto
设 $u \in B_3$。由于 $\delta$是满射，存在 $v \in A_4$使得 $g_3(u) = \delta(v)$。于是 $\varepsilon(f_4(v)) = g_4(\delta(v)) = g_4(g_3(u)) = 0$，而 $\varepsilon$是单射，所以存在 $w \in A_3$使得 $f_4(v) = 0$和 $v = f_3(w)$。现在 $g_3(u - \gamma(w)) = \delta(v) - \delta(f_3(w)) = 0$，所以存在 $t \in B_2$使得 $u - \gamma(w) = g_2(t)$；又因为 $\beta$是满射，所以 $t = \beta(s)$。于是 $\gamma(f_2(s)) = g_2(\beta(s)) = u - \gamma(w)$，因此 $u = \gamma(w + f_2(s))$。
:::

::: solution exr:exsq-snake-ends
在$\ker b$处：复合映射$\ker a \to \ker b \to \ker c$为$gf = 0$。若$y \in \ker b$且$g(y) = 0$，则$y = f(x)$；又$f'(a(x)) = b(f(x)) = 0$，所以$a(x) = 0$，因为$f'$是单射。在$\operatorname{coker} b$处：$\bar g' \bar f' = 0$，因为$g'f' = 0$。若$\bar g'$把$y'$的类映到$0$，则由$g$是满射可知，存在$z = g(y)$使得$g'(y') = c(z)$成立。所以$g'(y' - b(y)) = 0$，$y' - b(y) = f'(x')$，且$y'$的类是$\bar f'$的$x'$类。映射$\ker a \to \ker b$是$f$的限制，所以当$f$是单射时，它也是单射。若$g'$是满射，则$\operatorname{coker} c$中的每个类都是某个$g'(y')$的类，所以$\bar g'$是满射。
:::

::: solution exr:exsq-extensions-z4
设 $g(e) = 1$。则 $4e \in \ker g$，所以有 $c \in \mathbb{Z}/2$使 $4e = f(c)$，且当 $e$ 变为 $e + f(a)$ 时，$c$ 不变，因为 $4f(a) = f(4a) = 0$。@prop:exsq-zp-extensions 的证明中，将第二步和第三步中的 $p$ 换成 $4$，就表明两个扩张等价当且仅当它们有相同的 $c$。当 $c = 0$ 时，映射 $s(j) = je$ 使序列分裂，且 $E \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$。当 $c = 1$ 时，元素 $4e = f(1)$ 的阶为 $2$，所以 $e$ 的阶为 $8 = |E|$，且 $E \cong \mathbb{Z}/8$，其中 $f(1) = 4$，$g(x) = x \bmod 4$。所以共有 $2$ 个类。
:::

::: solution exr:exsq-index-det
1. 由@thm:snf-smith可知，存在$P$，$Q$具有整数逆元，以及$PAQ = D = \operatorname{diag}(d_1, \dots, d_n)$。则$\det P, \det Q = \pm 1$，因此$\prod d_i = \pm \det A \neq 0$。$D$是一一对应的，所以$A = P^{-1} D Q^{-1}$也是一一对应的。映射$P$和$Q$是$\mathbb{Z}^n$的同构，因此$\mathbb{Z}^n / A\mathbb{Z}^n \cong \mathbb{Z}^n / D\mathbb{Z}^n = \bigoplus \mathbb{Z}/d_i$，阶为$|\prod d_i| = |\det A|$。
2. $i(A) = |\det A| / 1$.
3. $AB$也有$\det \neq 0$，所以$|\det AB| = i(AB) = i(A) \, i(B) = |\det A| \, |\det B|$。
:::

::: solution exr:exsq-three-by-three
1. 设$v_j: B_j \to C_j$为列映射。它们是满射，其核是$A_j$的像。从行$B$到行$C$的蛇引理给出精确序列$0 \to \ker v_1 \to \ker v_2 \to \ker v_3 \to \operatorname{coker} v_1 = 0$。映射$\ker v_j \to \ker v_{j+1}$是$B_j \to B_{j+1}$的限制，且行$A$与行$B$之间的方块可交换，因此在$A_j \cong \ker v_j$下，它们就是行$A$的映射。所以行$A$是短正合的。
2. $C_2 \to C_3$ 是满射，因为 $B_2 \to B_3 \to C_3$ 是满射且等于 $B_2 \to C_2 \to C_3$。复合映射 $C_1 \to C_3$ 等于 $0$，因为 $C_1$ 的每个元素都来自 $B_1$，且 $B_1 \to B_3$ 等于 $0$。单射：设 $z = v_1(b)$ 在 $C_2$ 中映射到 $0$。$b$ 在 $B_2$ 中的像为 $b_2$，其包含 $v_2(b_2) = 0$，因此来自 $a_2 \in A_2$。$a_2$ 在 $A_3$ 中的像映射到 $0$ 在 $B_3$ 中，且 $A_3 \to B_3$ 是单射，因此 $a_2$ 来自 $a_1 \in A_1$。然后 $a_1$ 和 $b$ 在 $B_2$ 中有相同的像，且 $B_1 \to B_2$ 是单射，因此 $b$ 来自 $a_1$ 和 $z = 0$。在 $C_2$ 处的精确性：设 $z_2 = v_2(b_2)$ 在 $C_3$ 中映射到 $0$。$b_2$ 在 $B_3$ 中的像来自 $a_3 \in A_3$，且 $a_3$ 来自 $a_2 \in A_2$。然后 $b_2$ 减去 $a_2$ 的像映射到 $0$ 在 $B_3$ 中，因此来自 $b_1 \in B_1$，且 $z_2$ 是 $v_1(b_1)$ 的像。
:::

::: solution exr:exsq-mod-two
1. 每一个$C_k$都是自由的，因此$2: C_k \to C_k$是一一对应的，其余核是$C_k / 2C_k$。它是一个链映射，因为$d(2x) = 2d(x)$，而$d$诱导了$C/2C$的边界映射。
2. 在长正合序列$H_k(C) \xrightarrow{2} H_k(C) \to H_k(C/2C) \xrightarrow{\delta} H_{k-1}(C) \xrightarrow{2} H_{k-1}(C)$中，映射$2$由乘以$2$诱导。映射$H_k(C) \to H_k(C/2C)$的核是$2H_k(C)$，而映射$\delta$的像是$H_{k-1}(C)[2]$，即映射$2$的核。这给出了短正合序列。
3. 由$H_0 = \mathbb{Z}$、$H_1 = \mathbb{Z}/2$和$H_2 = 0$：在度$0$时，为$\mathbb{Z}/2$、$0$；在度$1$时，为$\mathbb{Z}/2$和$\mathbb{Z}[2] = 0$；在度$2$时，为$0$和$(\mathbb{Z}/2)[2] = \mathbb{Z}/2$。因此每个$H_k(C/2C)$的维数为$1$。模$2$时，$d_1 = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 1 & 0 \end{pmatrix}$和$d_2 = \begin{pmatrix} 1 & 1 \\ 1 & 1 \\ 1 & 1 \end{pmatrix}$的秩均为$1$，所以维数分别为$2 - 1 = 1$、$3 - 1 - 1 = 1$和$2 - 1 = 1$。
:::
