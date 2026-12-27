---
title: 答案与解法
---

## 自我检测

::: answer chk:zfc-russell
1. 三者皆是。数字$1$不属于自身，因为$\{1\} \ne 1$，即$\{1\} \notin \{1\}$；而$\{\{1\}\} \notin \{\{1\}\}$因为$\{\{1\}\} \ne \{1\}$。因此这个集合就是$A$本身。它不是$A$的元素：它有三个元素，而$\{1\}$和$\{\{1\}\}$各只有一个。
2. 兰兰扮演$r$，「$y$给$x$刮胡子」扮演$x \in y$。
3. 这个映射将每个$x$映射到$x$，因此对角集$\{x \in U : x \notin f(x)\}$是$\{x \in U : x \notin x\}$。每个集合都在$U$中，所以这是$\{x : x \notin x\} = R$。
:::

::: answer chk:zfc-language
1. $\neg \exists z \, (z \in x \wedge z \in y)$.
2. $\exists y \, \bigl( y \in x \wedge \forall z \, (z \in x \to z = y) \bigr)$.
3. 这是一个类，因为$x \in x$是含有一个自由变量的公式。由基础公理可知，没有集合满足$x \in x$（@thm:zfc-no-self-member），所以这个类没有元素，它是集合$\emptyset$。
:::

::: answer chk:zfc-separation
1. 对每个$z$：$z \in \{a, a\}$当且仅当$z = a$或$z = a$，当且仅当$z = a$，当且仅当$z \in \{a\}$。由外延性公理，这两个集合相等。
2. $A \setminus (A \setminus B) = \{x \in A : x \notin A \setminus B\}$. 对于 $x \in A$，条件 $x \notin A \setminus B$表示 $x \notin A$ 或 $x \in B$，此处意味着 $x \in B$。因此，该集合是 $\{x \in A : x \in B\} = A \cap B$。
3. $\bigcap \mathcal{F} = \{3\}$.
:::

::: answer chk:zfc-pairing-union
1. $\bigcup \{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\} = \{\emptyset, \{\emptyset\}\}$，以及$\bigcup \bigcup \{\{\{\emptyset\}\}\} = \bigcup \{\{\emptyset\}\} = \{\emptyset\}$。
2. 若 $x \in \bigcup \mathcal{P}(A)$，则存在 $B \subseteq A$ 使得 $x \in B$，因此 $x \in A$。若 $x \in A$，则 $x \in A$ 且 $A \in \mathcal{P}(A)$，因此 $x \in \bigcup \mathcal{P}(A)$。
3. 配对得到$\{a, b\}$和$\{c\} = \{c, c\}$，再次配对得到$\{\{a, b\}, \{c\}\}$，并集得到$\{a, b\} \cup \{c\} = \{a, b, c\}$。扩展性使结果唯一。
:::

::: answer chk:zfc-infinity-replacement
1. $S(S(S(\emptyset))) = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$. 它有三个元素。
2. 不对，它包含$\{\emptyset\}$，但不包含$S(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}$，也就是这个集合本身。
3. $F[\{\emptyset, \{\emptyset\}\}] = \{\{\emptyset\}, \{\{\emptyset\}\}\}$。由配对公理得到$\{\emptyset\}$和$\{\{\emptyset\}\}$，再配对一次就得到像。这里不需要替换公理，因为有限集合的像只要把元素逐个列出，由配对公理和并集公理就能得到。
:::

::: answer chk:zfc-foundation-choice
1. 只有$\emptyset$。其他三个元素中各自包含$\emptyset$或$\{\emptyset\}$，且二者都是该集合的元素。
2. 若$\{a, \{a\}\} = a$，则$a \in \{a, \{a\}\} = a$，这被@thm:zfc-no-self-member所禁止。
3. 设$f(X)$是$X$在自然数顺序下的最小元素。每个非空子集$\omega$都有最小元素（第二章），因此$f$由一个公式定义，并且在$\mathcal{P}(\omega) \times \omega$中通过分离得到其集合形式。
:::

::: answer chk:zfc-hereditarily-finite
1. $6 = 2^1 + 2^2$，所以 $d(6) = \{d(1), d(2)\} = \{\{\emptyset\}, \{\{\emptyset\}\}\}$。$9 = 2^0 + 2^3$，所以 $d(9) = \{\emptyset, \{\emptyset, \{\emptyset\}\}\}$。$\{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$的代码是 $2^1 + 2^3 = 10$。
2. $11 = 2^0 + 2^1 + 2^3$，所以这些元素的编码是$0$、$1$和$3$。它们的并集是$\emptyset \cup \{\emptyset\} \cup \{\emptyset, \{\emptyset\}\} = \{\emptyset, \{\emptyset\}\}$，编码为$3$。
3. 每个遗传有限集都是有限的，而$\omega$是无限的（@exr:zfc-successors-differ）。
:::

::: answer chk:zfc-lean
1. `ZFSet.mem_sep`。它的参数`p`遍历类型为`ZFSet → Prop`的所有性质，而 Lean 可以对它们进行量化，因此一条定理就能覆盖每一个公式。
2. 后继 $S(n) = n \cup \{n\}$：集合 `n` 加入元素 `n`。
3. 它使用了`hU : r ∈ U`和情形假设`h : r ∉ r`，二者共同说明`r`在`U`中且满足$x \notin x$。
:::

## 练习题

::: solution exr:zfc-union-power
1. $\bigcup A = \{\emptyset, \{\emptyset\}\}$、$\bigcup B = \{\emptyset, \{\emptyset\}\}$和$\bigcup \bigcup B = \{\emptyset\}$。并集，应用一次或两次。
2. $A \cap B = \{\{\emptyset\}\}$和$A \setminus B = \{\emptyset, \{\emptyset, \{\emptyset\}\}\}$通过分离法得到。$A \cup B = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}, \{\{\emptyset\}\}\}$通过配对与并集得到。
3. $\mathcal{P}(B) = \{\emptyset, \{\{\emptyset\}\}, \{\{\{\emptyset\}\}\}, B\}$和$\mathcal{P}(\bigcup B) = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$，由幂集得出。
:::

::: solution exr:zfc-which-sets
1. 一个集合：它是$\mathcal{P}(\omega)$，由无穷性和幂集构成。
2. 一个正类：它是 $\mathbf{V}$（@thm:zfc-no-universal-set）。
3. 一个集合，由$\omega$分离得到。它在基础公理下等于$\omega$。
4. 它是一个真类，不是集合。如果它是集合$B$，那么对每个集合$y$，集合$\{\emptyset, y\}$都在$B$中，所以$y \in \bigcup B$，于是$\bigcup B$就会包含所有集合。
5. 一个集合：它是通过配对和并集构成的$\bigcup \{a, b\} = a \cup b$。
:::

::: solution exr:zfc-formulas
1. $\forall z \, (z \in x \to z \in y)$.
2. $\forall w \, (w \in z \leftrightarrow w = x \vee w = y)$.
3. $\forall w \, \bigl( w \in z \leftrightarrow \exists u \, (u \in x \wedge w \in u) \bigr)$.
4. $\forall w \, \bigl( w \in z \leftrightarrow \forall u \, (u \in w \to u \in x) \bigr)$.
:::

::: solution exr:zfc-codes-small
1. $2^1 + 2^2 = 6$，$2^0 + 2^1 + 2^2 = 7$和$2^3 = 8$。
2. $20 = 2^2 + 2^4$和$d(4) = \{d(2)\}$，所以$d(20) = \{\{\{\emptyset\}\}, \{\{\{\emptyset\}\}\}\}$。$100 = 2^2 + 2^5 + 2^6$，所以$d(100) = \{\{\{\emptyset\}\}, \{\emptyset, \{\{\emptyset\}\}\}, \{\{\emptyset\}, \{\{\emptyset\}\}\}\}$。
3. 在二进制表示中恰好有两位为1的编码是$3, 5, 6, 9, 10, 12$。
:::

::: solution exr:zfc-no-universal
1. 若$r_A \in A$，则由$r_A$的定义，$r_A \in r_A$当且仅当$r_A \notin r_A$。这与事实矛盾，所以$r_A \notin A$。
2. $r_A \subseteq A$，所以 $r_A \in \mathcal{P}(A)$，且 $r_A \notin A$由第一部分得出。
3. 如果$U$包含每个集合，那么$\mathcal{P}(U) \subseteq U$成立，但第2部分不允许发生这种情况。
:::

::: solution exr:zfc-separation-replacement
1. 取$a = \{\emptyset\}$和$\psi(x, y) = (x \ne \emptyset \wedge y = x) \vee (x = \emptyset \wedge y = \{\emptyset\})$。然后$F(\emptyset) = \{\emptyset\}$、$F(\{\emptyset\}) = \{\emptyset\}$和$F(\{\{\emptyset\}\}) = \{\{\emptyset\}\}$，所以$F[A] = \{\{\emptyset\}, \{\{\emptyset\}\}\}$，即$\{x \in A : x \ne \emptyset\}$。
2. 使得$x$不满足$\varphi$的值会落在像集中。如果它为$\emptyset$且$\emptyset$不满足$\varphi$，或$\emptyset \notin A$，那么像集中将包含分离集合中没有的元素。
3. 固定 $a \in A \setminus B$，并令 $\psi(x, y) = (x \notin B \wedge y = x) \vee (x \in B \wedge y = a)$。它在 $A$ 上的像为 $A \setminus B$。
:::

::: solution exr:zfc-pairing-replacement
1. $\emptyset$的唯一子集是$\emptyset$。$\{\emptyset\}$的两个子集是$\emptyset$和$\{\emptyset\}$。由外延性公理可知，所列集合的元素正好是这些。
2. 设 $\psi(x, y) = (y = a)$。在 $\{\emptyset\}$ 上它取一个值 $a$，因此像 $\{a\}$ 是一个集合。
3. 像集为$\{a\}$：$\{\emptyset, \{\emptyset\}\}$的两个元素都映射到$a$。
4. 证明需要从一个集合开始。从任意集合中分离出$A$，则得到$\emptyset = \{x \in A : x \ne x\}$，无穷公理给出这样的集合$A$。
:::

::: solution exr:zfc-no-loops
1. 集合 $\{a, b, c\}$ 非空。它的元素 $a$ 与它相交于 $c$，$b$ 与它相交于 $a$，$c$ 与它相交于 $b$。因此它没有 $\in$-极小元，而基础公理不允许这样。
2. 同样的论证适用于 $\{a_1, \dots, a_n\}$：每个 $a_i$ 都包含 $a_{i-1}$，而 $a_1$ 包含 $a_n$。
3. 如果 $x = \{x\}$，那么 $x \in x$。如果 $x = \{\{x\}\}$，那么 $x \in \{x\} \in x$，这是一个长度为 2 的环。
:::

::: solution exr:zfc-intersection
1. $x \in \bigcap \{A, B\}$ 当且仅当对 $y = A$ 和 $y = B$ 都有 $x \in y$，当且仅当 $x \in A \cap B$。
2. 如果 $x \in \bigcap \mathcal{F}$，那么对每个 $y \in \mathcal{F}$ 都有 $x \in y$，特别地，对 $y = X$ 成立。如果 $\mathcal{F}$ 非空，取 $X \in \mathcal{F}$；那么 $\bigcap \mathcal{F} \subseteq X \subseteq \bigcup \mathcal{F}$。
3. 对于 $\mathcal{F} = \emptyset$，条件 $y \in \mathcal{F}$ 总不成立，因此每个 $x$ 都满足这个公式。这个类是 $\mathbf{V}$，它不是集合。
:::

::: solution exr:zfc-hf-power-code
1. 由 @thm:zfc-ackermann，$c(y)$ 中的 1 位是 $y$ 中元素的编码，$n$ 中的 1 位是 $x$ 中元素的编码。因此，$y \subseteq x$ 当且仅当 $c(y)$ 中每个 1 位都是 $n$ 的 1 位。
2. $\mathcal{P}(x)$ 的元素是 $x$ 的子集 $y$，而 $c(y)$ 取遍 $n$ 的子掩码。$c$ 的公式给出这个和。
3. $3$ 的子掩码是 $0, 1, 2, 3$，所以 $c(\mathcal{P}(d(3))) = 1 + 2 + 4 + 8 = 15$，这是 $H_3 = \mathcal{P}(H_2)$ 的编码。$5$ 的子掩码是 $0, 1, 4, 5$，所以 $c(\mathcal{P}(d(5))) = 1 + 2 + 16 + 32 = 51$。
:::

::: solution exr:zfc-rank-codes
1. 如果对 $n$ 的每个 1 位 $i$，它的元素 $d(i)$ 都是 $d(n)$ 的子集，那么 $d(n)$ 是传递的。由 @exr:zfc-hf-power-code，这意味着 $i$ 是 $n$ 的子掩码。
2. 用第 1 部分的方法检验，对 `n` 的每个 1 位 `i` 都有 `i &^ n == 0`，编码为 $0, 1, 3, 7, 11, 15, 23, 31, 39, 47, 55, 63$。
3. $H_4$有6个传递集，其编码为$0, 1, 3, 7, 11, 15$。$H_5$有4131个传递集。
:::

::: solution exr:zfc-singletons-proper
1. 对每个集合 $y$，集合 $\{y\}$ 属于 $\mathbf{S}$，所以 $y \in \bigcup \mathbf{S}$。
2. 包含每个集合的集合不存在（@thm:zfc-no-universal-set），所以$\mathbf{S}$不是集合。
3. 对于 $y \ne \emptyset$，集合 $\{\emptyset, y\}$ 有两个元素，它包含 $y$，也包含 $\emptyset \in \{\emptyset, \{\emptyset\}\}$。因此，这个类的并集将包含每个集合。
:::

::: solution exr:zfc-successors-differ
1. 对于 $n = 0$，集合 $s_0 = \emptyset$ 没有元素。假设该命题对每个 $k \le n$ 成立。那么 $s_{n+1} = \{s_0, \dots, s_{n-1}\} \cup \{s_n\} = \{s_0, \dots, s_n\}$。如果对每个 $k < n$ 都有 $s_n \ne s_k$，那么它有 $n + 1$ 个元素；而这是成立的，因为 $s_k$ 有 $k$ 个元素，$s_n$ 有 $n$ 个。
2. 如果$m \ne n$，则$s_m$和$s_n$元素个数不同。
3. 一个归纳集包含每一个$s_n$，且它们互不相同，因此它有一个与$\mathbb{N}$建立双射的子集。
:::

::: solution exr:zfc-hf-finite
1. 设 $x \in H_n$。沿着一条链 $x = y_0 \ni y_1 \ni \dots$，由 @lem:zfc-stages 可知集合 $y_k$ 属于 $H_{n-k}$，因此每个 $y_k$ 都属于某个 $H_m$，并且是有限的。
2. 设 $x$ 在第二种意义下是有限可承继的，并假设 $Y = \{y \in T(x) : y \notin \mathrm{HF}\}$ 非空。由基础公理，它有元素 $y$ 满足 $y \cap Y = \emptyset$。$y$ 的每个元素都在 $T(x)$ 中而不在 $Y$ 中，所以在 $\mathrm{HF}$ 中。集合 $y$ 是有限的，因为它位于从 $x$ 出发的链上。因此 $y$ 是 $\mathrm{HF}$ 的有限子集，而 $y \in \mathrm{HF}$ 正如 @thm:zfc-hf-model 的证明中那样。这与 $y \in Y$ 矛盾。因此 $Y$ 为空，且 $x \in T(x)$ 属于 $\mathrm{HF}$。
3. 基础公理给出元素 $y$。没有它，满足 $x = \{x\}$ 的集合 $x$ 有 $T(x) = \{x\}$，而从 $x$ 出发的所有链都经过有限集合，但 $x$ 不属于任何 $H_n$。
:::

::: solution exr:zfc-hf-arith
1. $c(x \cup y)$ 的 1 位是 $x$ 或 $y$ 中元素的编码，即 $m$ 或 $n$ 的 1 位。把“或”换成“且”做同样的推理，就得到交集。
2. $\{x, y\}$ 的元素编码是 $m$ 和 $n$，所以它的编码有这两个 1 位；当 $m = n$ 时还有那一个 1 位。并集 $\bigcup x$ 是 $x$ 的元素的并集，因此第 1 部分对其中每个元素都适用。
3. 由 $S(x) = x \cup \{x\}$ 得 $c(S(x)) = m \mathbin{|} 2^m$。$m$ 的第 $m$ 位为 0，因为 $m < 2^m$，所以或运算就是求和。这就是事实 $x \notin x$。
4. $c(S(d(3))) = 3 + 8 = 11$，并且 $c(\bigcup d(11)) = 0 \mathbin{|} 1 \mathbin{|} 3 = 3$。
:::

::: solution exr:zfc-hf-foundation
1. $n \ge 1$，因为 $H_0$ 是空集。集合 $y$ 属于 $H_n = \mathcal{P}(H_{n-1})$，所以 $y \subseteq H_{n-1}$。如果 $z \in y \cap x$，那么 $z \in x \cap H_{n-1}$，这与 $n$ 的选取矛盾。
2. 该证明只用到阶段 @lem:zfc-stages 和对 $\mathbb{N}$ 的最小数原理。它没有用到 $\mathrm{HF}$ 之外集合的基础公理。
3. 如果 $x_0 \in H_n$，由 @lem:zfc-stages 得 $x_k \in H_{n-k}$，所以 $x_n \in H_0 = \emptyset$，这是假的。因此这样的序列最多在 $n$ 步后停止。
:::

::: solution exr:zfc-fraenkel
1. 用归纳法。$W_0 = \omega$ 是传递的，因为每个自然数都是比它小的自然数构成的集合（第 2 章）。如果 $W_n$ 是传递的且 $y \in W_{n+1}$，那么 $y \in W_n$ 或 $y \in \mathcal{P}(W_n)$。两种情况下都有 $y \subseteq W_n \subseteq W_{n+1}$。
2. $\omega \subseteq W_0$，所以 $\omega \in W_1$。设 $a \in W_m$，$b \in W_n$ 和 $x \in W_n$，其中 $n \ge m$。那么 $\{a, b\} \subseteq W_n$，所以 $\{a, b\} \in W_{n+1}$。把第 1 部分用两次，$\bigcup x$ 的每个元素都在 $W_n$ 中，所以 $\bigcup x \in W_{n+1}$。$x$ 的每个子集都是 $W_n$ 的子集，所以在 $W_{n+1}$ 中。于是 $\mathcal{P}(x) \subseteq W_{n+1}$，且 $\mathcal{P}(x) \in W_{n+2}$。
3. $\omega \notin \omega$。假设 $\mathcal{P}^n(\omega) \notin W_n$，且 $\mathcal{P}^{n+1}(\omega) \in W_{n+1}$。在定义的两种情形下，由第 1 部分都有 $\mathcal{P}^{n+1}(\omega) \subseteq W_n$。于是 $\mathcal{P}^n(\omega) \in W_n$，矛盾。
4. 如果该集合属于 $W_n$，由第 1 部分它是 $W_n$ 的子集，而 $\mathcal{P}^n(\omega) \in W_n$ 与第 3 部分矛盾。由于每个 $\mathcal{P}^n(\omega)$ 都属于 $\mathbf{M}$，映射 $n \mapsto \mathcal{P}^n(\omega)$ 下 $\omega$ 的像在 $\mathbf{M}$ 中缺失。
:::

::: solution exr:zfc-mirimanoff
1. 从 $x$ 的元素 $y$ 出发的链延伸为链 $x \ni y \ni \dots$，因此它是有限的。从元素都是普通的集合出发的链 $x \ni x_1 \ni \dots$，本身也是从 $x_1$ 出发的链，因此是有限的。
2. $\Omega$ 的元素都是普通的，所以由第 1 部分 $\Omega$ 是普通的，且 $\Omega \in \Omega$。那么 $\Omega \ni \Omega \ni \Omega \ni \dots$ 是无限链，所以 $\Omega$ 不是普通的。矛盾。
3. 无限链 $x_0 \ni x_1 \ni \dots$ 通过对 $\omega$ 做替换给出集合 $\{x_0, x_1, \dots\}$，它没有 $\in$-极小元。所以在基础公理下，每个集合都是普通的，第 2 部分再次证明了 @thm:zfc-no-universal-set。
:::
