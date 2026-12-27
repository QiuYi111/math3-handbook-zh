---
title: 答案与解法
---

## 自我检测

::: answer chk:macw-opening
1. 这些字是$000, 110, 101, 011$，所以$W = x^3 + 3xy^2$。
2. 只有$\{0\}$。当 $0 < p < 1$ 时，每个非零码字都会以正概率作为错误出现。
3. 权重为$i \ge d$的非零码字作为错误的概率是$p^i (1 - p)^{n-i} \le p^d$，这样的码字有$|C| - 1$个。
:::

::: answer chk:macw-characters
1. $\chi(4) = \omega^{8} = \omega^3$。由$\mathbb{F}_5$中的$2x = 1$，得到$x = 3$。
2. 共有 8 个，所有值均为 1 或 $-1$，因为 $p = 2$。
3. 字 110 在对偶码中，所以和是 2。对于 100，它是$1 - 1 = 0$。
:::

::: answer chk:macw-identity
1. $W_{C^{\perp}} = \frac{1}{2}((x + y)^n + (x - y)^n)$。这些是$(x + y)^n$中 $y$ 的幂次为偶数的项，所以$C^{\perp}$ 是所有偶权重字的码。
2. $W_C = (x^2 + y^2)^2$，且恒等式给出$\frac{1}{4}(2x^2 + 2y^2)^2$，是同一个多项式。这里$C$必须是自对偶的：它是$\{0000, a, a + 1111, 1111\}$与$\operatorname{wt}(a) = 2$的组合，且这些词的所有乘积均为0。
3. 在@prop:macw-code-sum中：当 $v \notin C^{\perp}$ 时，乘积$u \cdot v$以相同的频率取到所有值。
:::

::: answer chk:macw-krawtchouk
1. 不。我们有$K_1(0) = 4$和$K_1(3) = -2$，所以$A'_1 = (4 - 6)/4$，这是负数。
2. 对于$i = n/2$。因此$A'_1 = K_1(0)/2 = n/2$。这些是权重为1的词，在$n/2$位置上其中$u$为0的情况。
3. 这里 $d = 3$，所以 $A_3 = 4(q - 1)$ 和 $A_4 = (q^2 - 1) - 4(q - 1) = (q - 1)(q - 3)$。
:::

::: answer chk:macw-gleason
1. 这里 $m = 0$，所以 $W = \varphi^2$。
2. $d \le 4 \cdot 1 + 4 = 8$.
3. $W = x^2 + y^2$，且$\tau$将其变为$x^2 - y^2$。代换$\sigma$不会改变它。
:::

::: answer chk:macw-lp
1. 三个点对的汉明距离分别是 1、2 和 1。每对都计两次，所以分布是$(1, \frac{4}{3}, \frac{2}{3}, 0)$。
2. $\beta = 1 + K_1/(2d - n)$，如@ex:macw-plotkin所示。它在 0 处的值为$1 + n/(2d - n)$。
3. 尚无结果，因为需要$\beta_k \ge 0$。必须先找出精确分数形式的正确$\beta$。
:::

## 练习题

::: solution exr:macw-repetition
在$\mathbb{F}_2$上，我们有$W = x^3 + y^3$。对偶码有$\frac{1}{2}((x + y)^3 + (x - y)^3) = x^3 + 3xy^2$，其码字为$000, 110, 101, 011$。在$\mathbb{F}_3$上，我们有$W = x^3 + 2y^3$。对偶码有$\frac{1}{3}((x + 2y)^3 + 2(x - y)^3) = x^3 + 6xy^2 + 2y^3$。
:::

::: solution exr:macw-even-four
有6个权值为2的词和1个权值为4的词，所以$P_{\mathrm{ud}} = 6p^2(1 - p)^2 + p^4$。对于$p = 1/2$来说，这是$7/16$。
:::

::: solution exr:macw-k2
这里$K_2(X) = \frac{1}{2}((4 - 2X)^2 - 4)$，相应的值为$6, 0, -2, 0, 6$。该码有$A_0 = A_4 = 1$，所以$A'_2 = (6 + 6)/2 = 6$。
:::

::: solution exr:macw-undetected-dual
对偶码$C^{\perp}$的恒等式是$W_C(x, y) = |C^{\perp}|^{-1} W_{C^{\perp}}(x + y, x - y)$。令$x = 1 - p$、$y = p$，于是$x + y = 1$、$x - y = 1 - 2p$。再由@eq:macw-undetected即得该公式。

汉明码的对偶码是单形码，共有127个权值为64的码字。所以
$$ P_{\mathrm{ud}} = \frac{1 + 127(1 - 2p)^{64}}{128} - (1 - p)^{127} . $$
对于$p = 0.001$，这个概率约为$2.43 \cdot 10^{-6}$。一个分组以约$0.119$的概率出错。
:::

::: solution exr:macw-dual-sum
由于$\operatorname{Tr}(ax) = \operatorname{Tr}(xa)$，有$\chi_a(x) = \chi_x(a)$。所以和为$\sum_a \chi_x(a)$；若$\chi_x$是平凡特征，即$x = 0$，则@prop:macw-character-sum给出$q$。否则，和为0。
:::

::: solution exr:macw-coset
令$f(w) = x^{n - \operatorname{wt}(w)} y^{\operatorname{wt}(w)}$，并用两种方法计算$S = \sum_{v \in C^{\perp}} \sum_w (-1)^{b \cdot v} (-1)^{v \cdot w} f(w)$。对$v$求和$(-1)^{v \cdot (b + w)}$：按@prop:macw-code-sum，对码$C^{\perp}$，当$b + w \in C$时其和为$|C^{\perp}|$，否则为0。所以$S$等于$|C^{\perp}|$乘左边。对$w$的求和由@eq:macw-word-transform给出，于是$S$等于右边的和。
:::

::: solution exr:macw-symmetry
取$i = n$时，式@eq:macw-generating的右边是$(1 - z)^n$，由此得到$K_k(n)$。取$q = 2$时，对应$n - i$的右边是$(1 + z)^i (1 - z)^{n-i}$。这就是式$i$的右边，其中把$z$换成了$-z$。

若$C$包含$11\dots1$，加上这个码字就表明$A_i = A_{n-i}$。所以$\sum_i A_i K_k(i) = \sum_i A_i K_k(n - i) = (-1)^k \sum_i A_i K_k(i)$。当$k$为奇数时，和为0，于是$A'_k = 0$。
:::

::: solution exr:macw-lean
```lean
import Mathlib.Algebra.Group.AddChar
import Mathlib.Analysis.Complex.Basic

theorem sum_character {F : Type*} [Field F] [Fintype F]
    (ψ : AddChar F ℂ) (h : ψ ≠ 0) : ∑ x, ψ x = 0 :=
  AddChar.sum_eq_zero_iff_ne_zero.2 h
```

Mathlib 用加法记加法特征群，因此它的单位元（平凡特征）是 0。
:::

::: solution exr:macw-mds-length
因为$k \ge 2$，$d + 1 = n - k + 2 \le n$。由@eq:macw-mds
$$ A_{d+1} = \binom{n}{d+1} \bigl( (q^2 - 1) - (d + 1)(q - 1) \bigr) = \binom{n}{d+1} (q - 1)(q - d) . $$
没有$A_i$是负数，所以$d \le q$。结合$d = n - k + 1$，就得到$n \le q + k - 1$。

对偶码是维数为$n - k$的 MDS 码（@prop:cbd-mds-dual）。若$n - k \ge 2$，同一结果给出$n \le q + (n - k) - 1$，即$k \le q - 1$。
:::

::: solution exr:macw-constant-weight
令$M = |C|$，$N = (q - 1)n$。这里$A'_1 = A'_2 = 0$，所以由@eq:macw-power-moments得到
$$ w(M - 1) = \frac{MN}{q} , \qquad w^2 (M - 1) = \frac{MN(N + 1)}{q^2} . $$
将第二个方程除以第一个：$w = (N + 1)/q$。将其代入第一个方程：$(N + 1)(M - 1) = MN$，所以$M = N + 1$。

令$M = q^r$。对偶码$C^{\perp}$的校验矩阵有$r$行、n = $n = (q^r - 1)/(q - 1)$列。由于最小距离至少为 3，所以没有一列是另一列的倍数。因此，在$\mathbb{F}_q^r$中每条过0的直线上各取一列，而$C^{\perp}$就是汉明码。
:::

::: solution exr:macw-ternary
依照@thm:macw-mallows-sloane的证明。令$N = n/4 = 3m + v$，其中$v \in \{0, 1, 2\}$，并假设$d > 3m + 3$，于是$d \ge 3m + 6$。令$x = 1$，$z = y^3$，$f = 1 + 8z$，$h = z(1 - z)^3/f^3$。则$W_C = f^N \sum_{j \le m} c_j h^j = 1 + O(z^{m+2})$，所以$f^{-N}$中$h^{m+1}$的系数为0。用$\phi = f^3 (1 - z)^{-3}$作拉格朗日反演，得
$$ -\frac{N}{m + 1} [z^m] \, 8 f^{2-v} (1 - z)^{-3m-3} . $$
各因子的系数都非负，且最后一个因子中$z^m$的系数为正。所以这个数为负，矛盾。码$\mathcal{G}_{12}$有$n = 12$和$d = 6$，所以取等号。
:::

::: solution exr:macw-half
对于$n = 2d$我们有$K_1 = 2(d - X)$和$K_2 = \frac{1}{2}((2d - 2X)^2 - 2d) = 2(X - d)^2 - d$。所以
$$ \beta = 2(d - X) + \tfrac{2}{d} (X - d)^2 = \tfrac{2}{d} (X - d)(X - 2d) . $$
当$d \le X \le 2d$时，它至多为0，而$\beta_1 = 1$和$\beta_2 = 1/d$都是正数。所以由@thm:macw-lp得$A_2(2d, d) \le \beta(0) = 4d$。当$d = 4$时，扩展汉明码$[8, 4, 4]$有$16 = 4d$个码字。
:::

::: solution exr:macw-golay-punctured
1. 删去$\mathcal{G}_{24}$的最后一个字母，得到$\mathcal{G}_{23}$。所以$x \in \mathcal{G}_{23}^{\perp}$当且仅当$(x, 0)$与$\mathcal{G}_{24}$正交，即当且仅当$(x, 0) \in \mathcal{G}_{24}$。非零权值只在8、12、16之中，共有$2^{11} - 1 = 2047$个非零码字。对偶码$\mathcal{G}_{23}$没有权为1或2的码字。当$n = 23$时，用$K_1$和$K_2$得
$$ \begin{aligned} A_8 + A_{12} + A_{16} &= 2047 , \\ 23 + 7A_8 - A_{12} - 9A_{16} &= 0 , \\ 253 + 13A_8 - 11A_{12} + 29A_{16} &= 0 . \end{aligned} $$
解是 $A_8 = 506$、$A_{12} = 1288$ 和 $A_{16} = 253$。

2. 若$(x, 0) \in \mathcal{G}_{24}$，则$x \in \mathcal{G}_{23}$。所以$\mathcal{G}_{23}$包含第1部分的$2^{11}$个字。它还包含$11\dots1$，其权重为奇数，因此也包含它们的补集。这些都是$2^{12}$字。权重$0, 7, 8, 11, 12, 15, 16, 23$出现$1, 253, 506, 1288, 1288, 506, 253, 1$次。

3. 同样，对偶码$\mathcal{G}_{11}^{\perp}$有$3^5$个码字，权值为0、6和9。这里$A_6 + A_9 = 242$、$22 + 4A_6 - 5A_9 = 0$，所以$A_6 = 132$、$A_9 = 110$。变换给出$\mathcal{G}_{11}$的分布：权值$0, 5, 6, 8, 9, 11$各出现$1, 132, 132, 330, 110, 24$次。
:::

::: solution exr:macw-lloyd
1. 所有 $w$ 上的 $\chi(v \cdot w)$ 之和为 0，由 @prop:macw-code-sum 对码 $\mathbb{F}_q^n$ 得出。由于 $C$ 是完美的，每个 $w$ 都是 $c + e$，且恰好包含一个 $c \in C$ 和一个 $e$，其权重至多为 $t$。由于 $\chi(v \cdot c) = 1$、@eq:macw-sphere-sum 给出
$$ 0 = \sum_{c \in C} \; \sum_{\operatorname{wt}(e) \le t} \chi(v \cdot (c + e)) = |C| \, L_t(\operatorname{wt}(v)) . $$

2. 多项式$L_t$的次数为$t$，所以至多有$t$个零点。对码$[90, 78, 5]$，半径为2的球含$1 + 90 + 4005 = 2^{12}$个码字，所以它将是完美码。但$L_2(X) = 2(X^2 - 91X + 2048)$，而$91^2 - 4 \cdot 2048 = 89$不是完全平方数。所以$L_2$没有整数零点，但$C^{\perp}$有非零码字。
:::

::: solution exr:macw-compute
我们的程序（包`weights`中的@alg:macw-lp）给出这些整数部分。

| $d$ | $n$ | $n$、$n + 1$、$\dots$的界的整数部分 |
|:--|:--|:--|
| 4 | 4 到 24 | 2, 2, 4, 8, 16, 25, 42, 85, 170, 292, 512, 1024, 2048, 3640, 6553, 13107, 26214, 47662, 87381, 174762, 349525 |
| 6 | 6 到 24 | 2, 2, 3, 4, 6, 12, 24, 40, 64, 128, 256, 425, 682, 1289, 2373, 4443, 7723, 13775, 24107 |
| 8 | 8 到 24 | 2, 2, 2, 3, 4, 5, 8, 16, 32, 50, 81, 145, 290, 571, 1024, 2048, 4096 |

当$d = 4$且$n \le 9$时，只有$n = 9$与@fig:cbd-opening不同，这里用25代替了20。布劳威尔的表从$n = 6$开始。在那里，该界等于$d = 4$和$n = 6, 7, 8, 14, 15, 16$、$d = 6$和$n = 6, 7, 9, 10, 11, 12, 14, 15, 16$以及$d = 8$和$n = 8, 9, 10, 12, 14, 15, 16, 22, 23, 24$的最佳上界。
:::

::: hint exr:macw-paper
第一部分，$C_T$是$C$与所有在$T$上为0的词的空间的交集。使用$(U \cap V)^{\perp} = U^{\perp} + V^{\perp}$和维数。第二部分，对所有具有$r$个元素的$T$，求和$|C_T|$与$|D_T|$。权为$i$的词属于$C_T$，对应$\binom{n-i}{r}$个集合$T$。第三部分，乘以$t^r$，并对$r$求和。左边变为$W_C(1 + t, 1)$，右边变为$|C^{\perp}|^{-1} W_{C^{\perp}}(q + t, t)$。这是码$C^{\perp}$在$y = 1$处的恒等式。
:::
