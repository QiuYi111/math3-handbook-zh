---
title: 原始递归谓词
---

一个测试，例如“$x$是素数吗？”，是一个只取$0$和$1$两个值的函数。第1章把一个集合称为可判定的，是指它的指示函数是可计算的（@def:rgm-decidable）。本节讨论哪些测试是原始递归的，并发现数论中常用的测试都是原始递归的，此外，一种搜索的限制形式也是如此。

::: definition def:prec-bounded-minimization (原始递归谓词，有界最小化)
谓词$P \subseteq \mathbb{N}^k$称为**原始递归谓词**，如果它的指示函数$\chi_P$（在$P(x)$成立时$\chi_P(x) = 1$，否则$\chi_P(x) = 0$）是原始递归函数。

对于谓词$P \subseteq \mathbb{N}^{k + 1}$，$P$的**有界最小化**是函数
$$ \mu y \le z \, [P(x, y)] = \begin{cases} \text{the least } y \le z \text{ with } P(x, y) & \text{if there is one,} \\ z + 1 & \text{otherwise,} \end{cases} $$
其中$k + 1$是自变量$x$和$z$。
:::

::: lean def:prec-bounded-minimization
:::

有界最小化是一种搜索，最多在$z$处停止，所以它总有值。值$z + 1$表示搜索失败。第4章去掉这个界限后，搜索就可能永远进行下去。

## 封闭规则

::: theorem thm:prec-closure (封闭规则) {lean="none: the proof is long and is left to a later pass"}
设$f \colon \mathbb{N}^{k + 1} \to \mathbb{N}$和$b \colon \mathbb{N}^k \to \mathbb{N}$是原始递归函数，设$P, Q$是原始递归谓词。

1. 有界和$\sum_{y < z} f(x, y)$与有界积$\prod_{y < z} f(x, y)$都是关于$x$和$z$的原始递归函数。
2. 谓词$\neg P$、$P \wedge Q$和$P \vee Q$，以及关系$x = y$、$x < y$和$x \le y$都是原始递归的。
3. $\exists y < z \, P(x, y)$和$\forall y < z \, P(x, y)$是$x$与$z$的原始递归谓词，带有$y \le z$的形式也是原始递归的。
4. 分情况定义：如果$P_1, \dots, P_n \subseteq \mathbb{N}^k$是原始递归谓词，每个$x$恰好满足其中一个，并且$f_1, \dots, f_n$是原始递归函数，那么当$P_i(x)$成立时取$f_i(x)$的函数是原始递归的。
5. 有界最小化$\mu y \le z \, [P(x, y)]$是原始递归的，$x \mapsto \mu y \le b(x) \, [P(x, y)]$也是原始递归的。
:::

::: proof
1. 设 $s(x, z) = \sum_{y < z} f(x, y)$。则 $s(x, 0) = 0$ 及 $s(x, z + 1) = s(x, z) + f(x, z)$，这是原始递归。从 $1$ 开始并将乘积放入步骤中，可得相同的乘积。
2. $\chi_{\neg P} = 1 \mathbin{\dot -} \chi_P$、$\chi_{P \wedge Q} = \chi_P \cdot \chi_Q$ 和 $P \vee Q$ 都是 $\neg(\neg P \wedge \neg Q)$。关系 $x = y$ 的指示函数是 $\overline{\operatorname{sg}}(|x - y|)$，关系 $x < y$ 的指示函数是 $\operatorname{sg}(y \mathbin{\dot -} x)$，而 $x \le y$ 是 $x < y \vee x = y$。这些都是由 @prop:prec-arithmetic 中的函数复合而成的。
3. $\exists y < z \, P(x, y)$ 的指示函数是 $\operatorname{sg}\bigl(\sum_{y < z} \chi_P(x, y)\bigr)$，$\forall y < z \, P(x, y)$ 的指示函数是 $\prod_{y < z} \chi_P(x, y)$。对于 $y \le z$，将 $z$ 换成 $z + 1$。
4. 该函数为$\sum_{i = 1}^{n} f_i(x) \cdot \chi_{P_i}(x)$，因为对满足$P_i(x)$的$i$，$\chi_{P_i}(x)$取$1$，而对其他情况取$0$。
5. 我们断言
$$ \mu y \le z \, [P(x, y)] = \sum_{w \le z} \prod_{y \le w} \bigl(1 \mathbin{\dot -} \chi_P(x, y)\bigr). $$ {#eq:prec-mu-sum}
当没有 $y \le w$ 满足 $P(x, y)$ 时，关于 $w$ 的乘积为 $1$，否则为 $0$。如果 $y_0$ 是满足 $P(x, y)$ 的最小 $y \le z$，则乘积恰在 $w < y_0$ 时为 $1$，因此和是 $y_0$。如果不存在这样的 $y$，则每个乘积都是 $1$，和是 $z + 1$。由第1部分和第2部分，右端是原始递归的。对于界 $b(x)$，与 $b$ 复合。
:::

这些规则使我们能用日常数学语言书写原始递归定义：连接词、有界量词、分情况讨论以及“不超过某个界的最小 $y$”。F2（@def:pa-delta-zero）中的有界公式由原子公式 $s = t$ 和 $s < t$ 经连接词及有界量词 $\exists y < t$ 和 $\forall y < t$ 构成。算术中的项 $t$ 表示由 $0$、后继、$+$ 和 $\cdot$ 的复合，所以是原始递归的；界 $t$ 是原始递归的界 $b(x)$。因此，由第2部分和第3部分，有界公式在 $\mathbb{N}$ 中定义的每个集合都是原始递归谓词。

## 除法与质数

对于$d \ge 1$，$x$除以$d$的商和余数是
$$ \operatorname{quot}(x, d) = \mu q \le x \, [\, x < (q + 1) \cdot d \,], \qquad \operatorname{rem}(x, d) = x \mathbin{\dot -} d \cdot \operatorname{quot}(x, d), $$
因为 $q = \operatorname{quot}(x, d)$ 是满足 $x < (q + 1)d$ 的最小 $q$，且不超过 $x$。对于 $d = 0$，这些公式给出 $x + 1$ 和 $x$；任取一个都可以。有了它们，当且仅当 $\operatorname{rem}(x, d) = 0$ 时，$d \ge 1$ 整除 $x$。

::: proposition prop:prec-nth-prime (质数) {lean="none: Mathlib has no proof that the n-th prime is primitive recursive"}
以下函数是原始递归函数：

1. 谓词“$x$是质数”；
2. 函数 $n \mapsto p_n$，其中 $p_0 = 2$，$p_1 = 3$，$p_2 = 5, \dots$ 按递增顺序列出质数；
3. $p$ 在 $x$ 中的指数 $\operatorname{ex}(p, x)$，即当 $p \ge 2$、其中 $x \ge 1$ 时，使 $p^e$ 整除 $x$ 的最大 $e$，当 $x = 0$ 或 $p \le 1$ 时取 $0$。
:::

::: proof
1. 当且仅当 $x \ge 2$ 且 $\forall d < x \, [\, d \le 1 \vee \operatorname{rem}(x, d) \ne 0 \,]$ 时，$x$ 是质数。这是对原始递归谓词的有界量词。
2. 设 $p$ 为质数。每个质数 $q \le p$ 整除 $p!$，所以在 $p! + 1$ 中余 $1$。数 $p! + 1 \ge 2$ 有质因数，而它不在这些质数之中，所以它是大于 $p$ 且至多为 $p! + 1$ 的质数。因此，$p$ 之后的下一个质数是
$$ \operatorname{next}(p) = \mu y \le p! + 1 \, [\, y > p \wedge y \text{ prime} \,], $$
带有原始递归界的有界最小化。然后 $p_0 = 2$ 和 $p_{n + 1} = \operatorname{next}(p_n)$，即递归 $\operatorname{Rec}(2, g)$，其中 $g(n, p) = \operatorname{next}(p)$。
3. 对于 $p \ge 2$ 和 $x \ge 1$，有 $p^e > e$，所以 $p^{x + 1}$ 不整除 $x$，指数至多为 $x$。因此 $\operatorname{ex}(p, x) = \mu e \le x \, [\, \operatorname{rem}(x, p^{e + 1}) \ne 0 \,]$，并用分情况定义在 $x = 0$ 或 $p \le 1$ 时取值 $0$。
:::

@fig:prec-bounded 画出对 $\operatorname{next}(7)$ 的搜索。界 $7! + 1 = 5041$ 远大于答案 $11$，但界只需存在：搜索在首次命中处停止。

::: figure fig:prec-bounded {fig=f5-prec-bounded width=1.0}
有界最小化 $\mu y \le 7! + 1 \, [\, y > 7 \wedge y \text{ prime} \,]$ 是对 $y = 0, 1, 2, \dots$ 的扫描。质数 $2$、$3$、$5$ 和 $7$ 未通过检验 $y > 7$，数 $8$、$9$ 和 $10$ 不是质数，扫描停在 $11$。只有当每个更小的 $y$ 都未通过时，扫描才会到达界 $5041 = 71^2$；其质因数 $71$ 大于 $7$，正如 @prop:prec-nth-prime 的证明所保证的。
:::

## 编码是原始递归的

第1章用 $\pi(m, n) = T(m + n) + n$（@eq:rgm-pairing）编码数对，用
$$ \operatorname{code}() = 0, \qquad \operatorname{code}(a_1, \dots, a_k) = 1 + \pi(a_1, \operatorname{code}(a_2, \dots, a_k)), $$
长度为 $\operatorname{lh}(z)$、元素为 $\operatorname{entry}(z, i)$（@thm:rgm-sequence-coding）。第1章证明了这些函数是可计算的。它们也是原始递归的，这正是第4章和第9章所需的。

::: proposition prop:prec-coding (编码是原始递归的) {lean="none: the proof needs the n-th prime as a primitive recursive function, which this library has not stated yet"}
配对 $\pi$、它的两个分量 $\pi_1$ 和 $\pi_2$、函数 $\operatorname{cons}(a, z) = 1 + \pi(a, z)$、对每个 $k \ge 1$ 的函数 $(a_1, \dots, a_k) \mapsto \operatorname{code}(a_1, \dots, a_k)$、长度 $\operatorname{lh}$ 以及元素 $\operatorname{entry}$ 都是原始递归的。
:::

::: proof
$T(d) = \operatorname{quot}(d(d + 1), 2)$，因此$\pi$是原始递归的。由于$T(m + n) \ge m + n$，$m$和$n$都至多为$\pi(m, n)$。所以
$$ \pi_1(z) = \mu m \le z \, [\, \exists n \le z \;\, \pi(m, n) = z \,], \qquad \pi_2(z) = \mu n \le z \, [\, \exists m \le z \;\, \pi(m, n) = z \,]. $$
于是 $\operatorname{cons}$ 是复合，而 $\operatorname{code}(a_1, \dots, a_k) = \operatorname{cons}(a_1, \operatorname{cons}(a_2, \dots \operatorname{cons}(a_k, 0) \dots))$ 是 $k$ 个 $\operatorname{cons}$ 的复合。

为解码，设 $\operatorname{hd}(z) = \pi_1(z \mathbin{\dot -} 1)$ 和 $\operatorname{tl}(z) = \pi_2(z \mathbin{\dot -} 1)$。若 $z = \operatorname{code}(a_1, \dots, a_k)$，其中 $k \ge 1$，则 $z - 1 = \pi(a_1, \operatorname{code}(a_2, \dots, a_k))$，所以 $\operatorname{hd}(z) = a_1$ 且 $\operatorname{tl}(z) = \operatorname{code}(a_2, \dots, a_k)$。设 $\operatorname{tl}^{(i)}$ 为 $\operatorname{tl}$ 作用 $i$ 次，即原始递归 $t(z, 0) = z$、$t(z, i + 1) = \operatorname{tl}(t(z, i))$。对于 $i < k$，$\operatorname{tl}^{(i)}(z)$ 是非空序列 $(a_{i + 1}, \dots, a_k)$ 的编码，它至少为 $1$，且 $\operatorname{tl}^{(k)}(z) = 0$。由于 $\operatorname{cons}(a, w) > w$，编码 $z$ 至少为 $k$。因此
$$ \operatorname{lh}(z) = \mu i \le z \, [\, \operatorname{tl}^{(i)}(z) = 0 \,], $$
而 $\operatorname{entry}(z, i)$ 在 $1 \le i \le \operatorname{lh}(z)$ 时为 $\operatorname{hd}(\operatorname{tl}^{(i - 1)}(z))$，否则为 $0$，这是分情况定义。
:::

F2 为算术公式编号（@def:inc-godel-number），并用有界循环检查一个数是否编码一个公式或推导。它的编码是质数幂的乘积，质数从 $p_1 = 2$ 起按第1章的方式计数，比这里晚一位。利用 @thm:prec-closure、@prop:prec-nth-prime 和 @prop:prec-coding，每个这样的检查都是原始递归谓词。这正是哥德尔所使用的形式，第9章将回到这一点。

::: check chk:prec-predicates
1. 计算 $\mu y \le 10 \, [\, y^2 > 30 \,]$ 和 $\mu y \le 4 \, [\, y^2 > 30 \,]$。
2. 用 @eq:prec-mu-sum 将 $\mu y \le 3 \, [\, y \ge 2 \,]$ 计算为和之积。
3. 计算 $\pi_1(7)$、$\pi_2(7)$ 和 $\operatorname{lh}(z)$，其中 $z = \operatorname{code}(1, 0)$。
:::
