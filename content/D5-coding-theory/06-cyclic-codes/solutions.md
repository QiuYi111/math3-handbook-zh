---
title: 答案与解法
---

## 自我检测

::: answer chk:cycc-opening
1. 第一个是，因为移位交换了$1010$和$0101$。第二个不是，因为$1100$移位后得到$0110$。
2. $x^3 + 2x^4 = 2 + x^3$，对应码字$(2, 0, 0, 1)$。
3. $\mathbb{F}_q^n$，因为码字的移位及其倍数张成整个空间。
:::

::: answer chk:cycc-ideals
1. $g = 1 + x + \dots + x^{n-1}$ 和 $h = x - 1$。
2. $2^{15 - 11} = 16$.
3. 在$R_7$中，这个码字是$x^5 (1 + x + x^3)$，而$x$是可逆元。所以$1 + x + x^3 \in C$。
:::

::: answer chk:cycc-encoding
1. $m = x^3$和$x^6 \bmod g = 1 + x^2$。因此码字是$1010001$。
2. $1 + x + x^2 + x^3 + x^5 + x^6$的余数是$x + x^2 = x^4 \bmod g$。因此错误出现在第4位，发送的是$1111111$。
3. 4，在位置$0, 1, 2, 3$。沿着圆周另一方向需要5个位置。
:::

::: answer chk:cycc-zeros
1. $T = \{0, 1, 2, 4, 8\}$，维数为10。该码含有汉明码中所有偶重量的字。
2. 对所有这些码字，和$c_0 + \dots + c_{n-1} = c(1)$都等于0。
3. $2^3 = 8$个，维数分别是$23, 22, 12, 12, 11, 11, 1, 0$。
:::

::: answer chk:cycc-idempotent
1. 对于重复码$1 + x + \dots + x^{n-1}$，因为它的变换在0处为1，其余处为0。对于偶重量码$x + x^2 + \dots + x^{n-1}$。
2. 生成多项式为$C$的校验多项式$h$的循环码。其定义集是$T$的补集。
3. 不，因为$(1 + x)^2 = 1 + x^2$。它生成偶权码，其幂等元是$x + x^2$。
:::

::: answer chk:cycc-qr
1. 对于$71$、$73$、$79$、$89$和$97$都成立。
2. $10^2 - 10 + 1 = 91 < 103$，所以最小的奇数重量至少是11。
3. 在$W_0 = d^2 = 1$中。当$d$为偶数时，乘积$c c'$等于0。
:::

::: answer chk:cycc-limits
1. $15 \cdot 4 = 60$.
2. 它的定义集合是$3^{-1} T = 5 T = \{5, 3, 6\}$。因此它是具有$g = 1 + x^2 + x^3$的码。
3. @cor:cycc-odd-distance。它的证明给出最小距离为$12 - 1$。
:::

## 练习题

::: solution exr:cycc-length-nine
陪集$\{0\}$、$\{3, 6\}$和$\{1, 2, 4, 8, 7, 5\}$分别给出因式$1 + x$、$1 + x + x^2$和$1 + x^3 + x^6$。各子集的乘积如下：

| $g$ | $\dim$ | $g$ | $\dim$ |
| --- | --- | --- | --- |
| $1$ | 9 | $1 + x^3 + x^6$ | 3 |
| $1 + x$ | 8 | $(1 + x)(1 + x^3 + x^6)$ | 2 |
| $1 + x + x^2$ | 7 | $1 + x + \dots + x^8$ | 1 |
| $1 + x^3$ | 6 | $x^9 - 1$ | 0 |
:::

::: solution exr:cycc-sum-zero
和是$c(1)$。它等于0，当且仅当$x - 1$整除$c(x)$。由于$x - 1$整除$x^n - 1$，该码是循环码，其生成多项式为$g = x - 1$。所以$h = 1 + x + \dots + x^{n-1}$是它自身的反转，对偶码是重复码。码字$11 \dots 1$的和是$n$，因此它属于该码，当且仅当$\mathbb{F}_q$的特征整除$n$。
:::

::: solution exr:cycc-other-seven
$h = (1 + x)(1 + x + x^3) = 1 + x^2 + x^3 + x^4$，$h^* = 1 + x + x^2 + x^4$。校验矩阵的行是$1110100$、$0111010$和$0011101$。消息$m = 1 + x$需要计算$x^3 + x^4$模$g$。这里$x^3 = 1 + x^2$，$x^4 = x + x^3 = 1 + x + x^2$，所以余数是$x$。码字是$0101100$。
:::

::: solution exr:cycc-smallest
包含$c$的循环码也包含$R_n$中的理想$(c)$，且$(c)$是循环码。在$\mathbb{F}_q[x]$中，它属于由$c(x)$和$x^n - 1$生成的理想，这个理想的首一生成元是gcd（@prop:ufd-pid-bezout）。这个生成元整除$x^n - 1$，所以它就是生成多项式。当$c = 0$时，它就是$x^n - 1$。

对于$1111000$、$c = 1 + x + x^2 + x^3 = (1 + x)^3$以及与$x^7 - 1$的最大公约数是$1 + x$。该码是偶权码。
:::

::: solution exr:cycc-lattice
理想的交与和都是理想。码字同时属于两个码，当且仅当$g_1$和$g_2$都整除它。因此$C_1 \cap C_2$的生成多项式是$\operatorname{lcm}(g_1, g_2)$，它整除$x^n - 1$。和集属于$\mathbb{F}_q[x]$中的理想$(g_1, g_2)$，所以它的生成多项式是$\gcd(g_1, g_2)$。

$C_1 \cap C_2$的幂等元是$e_1 e_2$。它同时属于两个码。对同时属于两个码的$c$，有$e_1 e_2 c = e_1 c = c$。
:::

::: solution exr:cycc-dual-zeros
由@thm:cycc-dual可知，$C^{\perp}$的生成多项式是$x^k h(1/x)$的常数倍。它的根是$h$的根的倒数，即$\alpha^j$中满足$j \notin T$的根。因此定义集为$T' = \{-j : j \notin T\}$。

$C \subseteq C^{\perp}$当且仅当$T' \subseteq T$。这说明$j \notin T$推出$-j \in T$。自对偶意味着$T' = T$。但$0 \in T'$当且仅当$0 \notin T$，所以这种情况永远不会发生。
:::

::: solution exr:cycc-four-codes
有且仅有两个分圆陪集时（@prop:cycc-count），共有四个码。其中一个是$\{0\}$，因此$K_1$必须包含所有非零剩余类。$K_1$中的所有元素都是$q$的幂，因此都是单位。所以每个非零剩余类都是单位，$n$是素数，且$q$生成该群。反之，若$n$是素数，且$q$生成该群，则$K_1$包含全部$n - 1$个非零剩余类。

当$q = 2$时，素数是$3, 5, 11, 13$和$19$。
:::

::: solution exr:cycc-crc16
1. $g(1) = 4 = 0$在$\mathbb{F}_2$中成立。未被检测到的错误字$e$是$g$的倍数，因此$e(1) = 0$，其权为偶数。
2. 两个错误构成形如$x^i (1 + x^j)$的错误字，其中$1 \le j \le 32766$，位于$32767$位的一个块中。由于$g(0) \ne 0$，$g$能整除该错误字，仅当$x^j = 1$模$g$成立，即仅当$32767$整除$j$。在$32768$位的块中，位置0和$32767$处的错误检测不到。
3. 两端都是1的模式有$2^{15}$个，只漏掉了$g$。该比例为$2^{-15}$。
:::

::: solution exr:cycc-hamming-q
因为$q \equiv 1 \pmod{q - 1}$，所以$n = 1 + q + \dots + q^{r-1} \equiv r$。从而$\gcd(n, q - 1) = \gcd(r, q - 1) = 1$。

$\alpha$的阶是$n$。设$\alpha^i = a \alpha^j$满足$a \in \mathbb{F}_q^\times$。则$a = \alpha^{i-j}$满足$a^n = 1$和$a^{q-1} = 1$，所以$a = 1$和$i \equiv j \pmod n$。

所以$\alpha$的$n$个幂，作为$\mathbb{F}_q$上的列，从这$n$类成比例的向量中各取一个向量。由@thm:cycc-zeros可知，定义集为$K_1$的码由$\sum_i c_i \alpha^i = 0$给出。这是如@def:hgol-hamming中所述的码。
:::

::: solution exr:cycc-repeated
1. 在特征为2时，$x^n - 1 = (1 + x)^n$。因此这类码对$0 \le i \le n$有$g = (1 + x)^i$，且$i$越大，码越小。
2. 这里$g = 1 + x^{n/2}$。码字为$u(x) + x^{n/2} u(x)$，其中$\deg u < n/2$；这些码字就是形如$(u, u)$的字。
3. 对于$f = \sum_i f_i x^i$，我们得到$f^2 = \sum_i f_i x^{2i}$；经过$a$步后得到$R_n$中的$f^n = \sum_i f_i x^{ni} = f(1)$。若$f$是幂等的，则$f = f^n = f(1)$，所以$f$为0或1。若元素$e \in C$对所有$c \in C$都满足$ec = c$，则$e^2 = e$，且它生成$C$。所以只有$\{0\}$和整个空间各有一个。
:::

::: solution exr:cycc-idempotent-power
由@prop:ffc-coset-degree可知，域$\mathbb{F}_q[x]/(f_i)$有$q^{d}$个元素，其中$d$整除$m$。因此$q^d - 1$整除$q^m - 1$，且域中每个非零元素的$q^m - 1$次幂都等于1。$g$的分量$i$为0，当且仅当$f_i$整除$g$。所以$e = g^{q^m - 1}$在这些$i$处的分量为0，在其余位置为1。

由@prop:cycc-crt可知，$C$是第一类$i$处为0的元组集合。因此，$e \in C$、$e^2 = e$和$ec = c$恰好构成$c \in C$。特别地，$C$由$e$生成。在$C$上具有$ec = c$的元素，在第二类$i$处的分量均为1，因此在$C$中是唯一的。幂等元的分量为0或1。若它生成$C$，则其分量在第二类处恰好为1。

对于$n = 7$，我们有$m = 3$和$e = g^7 = g \cdot g^2 \cdot g^4$。在$R_7$中，$g^2 = 1 + x^2 + x^6$，且$g^4 = 1 + x^4 + x^5$。$g$与$g^2$的乘积是$x + x^5 + x^6$。再乘以$g^4$得$x + x^2 + x^4$。
:::

::: solution exr:cycc-perfect-differences
在$u = -1$的证明中，$d^2$个差值是$d$个0和另外$d^2 - d$个差值。全部$p - 1 = d^2 - d$个非零剩余值都出现，所以每个恰好出现一次。

例如，当$p = 7$且$B = \{0, 1, 3\}$时，差为$1, 3, 2$，它们的相反数为$6, 4, 5$。
:::

::: solution exr:cycc-burst-correct
设$W$为在前$\min(2b, n)$个位置之外全为0的字的空间。设$c \in W$为一个码字。设$u$为$c$在前$b$个位置上的部分，并设$v = u - c$。则$u$和$v$要么为0，要么是长度至多为$b$的突发错误，且它们具有相同的伴随式。由假设$u = v$，所以$c = 0$。因此$W \cap C = \{0\}$，且$\min(2b, n) + k \le n$。由于$k \ge 1$，这得出$2b \le n - k$。

在该程序中，$g = (1 + x + x^2)(1 + x + x^4)$整除$x^{15} - 1$。长度至多为3的突发错误共有$15 \cdot (1 + 1 + 2) = 60$个。`TestBurstCorrection`（位于`examples/D5/cyclic`）找到60个不同的非零伴随式。这里$n - k = 6 = 2 \cdot 3$，所以具有相同$n - k$的码都不能纠正更长的突发错误。
:::

::: hint exr:cycc-qr-self-dual
1. 由@exr:cycc-dual-zeros可知，$C^{\perp}$的定义集为$\{-j : j \notin Q\}$。当$p \equiv 7 \pmod 8$时，$-N = Q$，所以它是$Q \cup \{0\}$。那么$C$是$C^{\perp}$与由$11 \dots 1$张成的空间之和。计算扩展码字的点积，并比较维数。
2. 生成幂等元的平移张成$C$。由@alg:cycc-qr可知其权为$(p - 1)/2$，所以每个扩展平移的权为$(p + 1)/2$，是4的倍数。用@prop:lcod-even-weights。当$p = 47$时，平方根界给出$d \ge 8$，而$11$是从此往后的第一个模4余3的数。
3. 这里$-1 \in Q$，所以$C^{\perp}$的定义集为$N \cup \{0\}$。
:::

::: solution exr:cycc-qr-weights
`TestResidueWeights`输出这些数字。不超过中间位置的非零值为

| $p$ | 当$0 < w \le (p + 1)/2$时的非零$A_w$ |
| --- | --- |
| 7 | $A_3 = A_4 = 7$ |
| 17 | $A_5 = 34$, $A_6 = A_7 = 68$, $A_8 = A_9 = 85$ |
| 23 | $A_7 = 253$, $A_8 = 506$, $A_{11} = A_{12} = 1288$ |
| 31 | $A_7 = 155$, $A_8 = 465$, $A_{11} = 5208$, $A_{12} = 8680$, $A_{15} = A_{16} = 18259$ |

一个码字的补码也是一个码字，所以 $A_{p-w} = A_w$。每行的第一个 $w$是最小距离。

扩展码有$A_{2i-1} + A_{2i}$个权为$2i$的码字，其中$A_{2i-1}$个在$\infty$处为1。自同构把$\infty$移到每个位置，所以在$p + 1$个位置中的每个位置上，这些码字在该处为1的个数都相同。用两种方法数1：$(p + 1) A_{2i-1} = 2i (A_{2i-1} + A_{2i})$。
:::

::: solution exr:cycc-lean-factor
```lean
import Mathlib.Algebra.CharP.Two
import Mathlib.Algebra.Polynomial.Basic
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic.LinearCombination

open Polynomial

/-- The factorization of x ^ 7 - 1 over the field with two elements. -/
example : (X ^ 7 - 1 : (ZMod 2)[X]) = (X + 1) * (X ^ 3 + X + 1) * (X ^ 3 + X ^ 2 + 1) := by
  have h : (2 : (ZMod 2)[X]) = 0 := by
    have h2 : (2 : ZMod 2) = 0 := rfl
    rw [show (2 : (ZMod 2)[X]) = C 2 from rfl, h2, C_0]
  linear_combination (-(X ^ 6 + X ^ 5 + 2 * X ^ 4 + 2 * X ^ 3 + X ^ 2 + X + 1)) * h
```

在整数环中，乘积为$x^7 + 2x^6 + 2x^5 + 4x^4 + 4x^3 + 2x^2 + 2x + 1$。它与$x^7 - 1$相差最后一行的多项式的两倍。
:::
