---
title: 答案与解法
---

## 自我检测

::: answer chk:rmc-opening
1. 点的顺序是 $00, 10, 01, 11$，所以这个字是 $x_1 + x_2$。
2. 有$2^{32}$个函数，其中64个是图形的词。
3. 在$2^{5-3} = 4$点。
:::

::: answer chk:rmc-definition
1. $k = 1 + 6 + 15 = 22$，速率是$22/64 = 11/32$。
2. 不对。字母1位于点110和111，因此这个词是$x_1 x_2$，度数为2。
3. $5 \cdot 2^4 = 80$.
:::

::: answer chk:rmc-plotkin
1. $k = 1 + 7 + 21 + 35 = 64$，所以 $[128, 64, 16]$。该码是自对偶的，因为 $7 = 2 \cdot 3 + 1$。
2. $[48, 13, 16]$，因为 $\min(2 \cdot 8, 24) = 16$。
3. $\operatorname{RM}(r, 4)$的对偶码是$\operatorname{RM}(3 - r, 4)$，因此$r \le 3 - r$。这些是$\operatorname{RM}(0, 4)$和$\operatorname{RM}(1, 4)$，也是零码$\operatorname{RM}(-1, 4)$。
:::

::: answer chk:rmc-zeros
1. 在49个点中，它至多有$3 \cdot 7 = 21$个零点。
2. $4 = 1 \cdot 3 + 1$，所以 $a = b = 1$ 和 $d = (4 - 1) \cdot 4^0 = 3$。
3. 多项式$x_1^2 - x_1$不为零，但在$\{0, 1\}^m$的所有点上其值为0。
:::

::: answer chk:rmc-majority
1. 每个$x_i$有8票，每票2分。该定理允许$2^{4-1-1} - 1 = 3$个错误。
2. 项$x_1 x_2$、$x_1 x_3$和$x_1 x_4$可能出现。则对$\{b, b + e_1\}$的求和依赖于$b$，而@prop:rmc-votes不适用。
3. 有4票支持$S = \{1, 2\}$。两个不同方格中的错误，例如标有数字0和4的点，使其中两票无效。
:::

::: answer chk:rmc-hadamard
1. $F = (1, 1, -1, 1)$和$\widehat{F} = (2, -2, 2, 2)$。四个值的大小均为2，因此有四个最近的词，距离为$(4 - 2)/2 = 1$。
2. 距离是32，因此可以纠正15个错误。那么其大小至少为$64 - 30 = 34$。
3. 两封信以至少$0.8$的概率传递消息中的某一位比特。
:::

::: answer chk:rmc-limits
1. $9 = 2 \cdot 4 + 1$，所以速率是$1/2$。相对距离是$2^{-4} = 1/16$。
2. 对所有 $R < 0.6$。
3. 平方和为$4^m$除以@eq:rmc-parseval，且每个这样的平方至少为$4^m/16$。因此最多有16个。
:::

## 练习题

::: solution exr:rmc-dim-24
$k = 1 + 4 + 6 = 11$和$d = 4$，所以$[16, 11, 4]$，可纠正1个错误。对偶码$\operatorname{RM}(1, 4)$是$[16, 5, 8]$，可纠正3个错误。
:::

::: solution exr:rmc-extended-743
单项式$1, x_1, x_2, x_3$的行是$11111111$、$01010101$、$00110011$和$00001111$。例程中的代码包含$11111111$、$00011110$、$00101101$和$01001011$，这四个词彼此独立。将后三个读作八个位置的坐标$x_1, x_2, x_3$，得到点$000, 001, 010, 100, 111, 110, 101, 011$，且这些点互不相同。因此，这种点的顺序将$\operatorname{RM}(1, 3)$转化为例程的代码。
:::

::: solution exr:rmc-transform-and
列表$(1, 1, 1, -1)$变为$(2, 0, 0, 2)$，然后变为$(2, 2, 2, -2)$。所有尺寸均为2，因此有四个距离为1的最近词：即$0$、$x_1$、$x_2$和$x_1 + x_2 + 1$。
:::

::: solution exr:rmc-hadamard-12
两行之间的距离为6，一行与另一行的负向量之间的距离也为6。一行与其自身的负向量之间的距离为12。因此，24个词具有距离$d = 6$和长度$2d$，由@prop:cbd-plotkin-2d可知，最多有$4d = 24$个。这12行的第一个字母始终是0。去掉这个字母后，我们得到12个长度为11、距离为6的词。由@thm:cbd-plotkin可知，最多有$6/(6 - 11/2) = 12$个。
:::

::: solution exr:rmc-dim-q
函数$\prod_i (1 - (x_i - b_i)^{q-1})$在$b$处为1，在所有其他点处为0，且在每个变量上的次数为$q - 1$。因此，$\mathbb{F}_q^m$上的每一个函数都是这种多项式。共有$q^{q^m}$个函数，也有同样数量的多项式，所以每个函数对应一个多项式。

维度是取值于$\{0, \dots, q - 1\}$且分量和不超过$r$的指数向量的个数。对于$q = 3$和$m = 2$，这个数值为6，对应$r = 2$。对于$r = 3$，新增的向量为$(2, 1)$和$(1, 2)$，总数变为8。
:::

::: solution exr:rmc-uuv-dual
乘积$(a - b) \cdot u + b \cdot (u + v) = a \cdot u + b \cdot v$为0，因此这些码字位于对偶码中。映射$(a, b) \mapsto (a - b, b)$是一一对应的，因此构成一个维度为$(n - k_1) + (n - k_2)$的空间。这是对偶码的维度。

$r = m$ 的对偶码是 $\{0\}$，$r = 0$ 的对偶码是偶权码。设 $1 \le r \le m - 1$。由归纳假设可知，$a$ 遍历 $\operatorname{RM}(m - r - 2, m - 1)$，$b$ 遍历 $\operatorname{RM}(m - r - 1, m - 1)$，且第一个码包含在第二个码中。设 $u = a + b$。码字为 $(u, u + a)$，且 $u$ 也遍历 $\operatorname{RM}(m - r - 1, m - 1)$。对于 $r \le m - 2$，由 @prop:rmc-recursion 得到 $\operatorname{RM}(m - r - 1, m)$。对于 $r = m - 1$，$a = 0$ 和 $u$ 为常数，从而得到 $\operatorname{RM}(0, m)$。
:::

::: solution exr:rmc-flats
集合$b + V$由$r$个独立的线性方程给出。将每一个方程写成$\ell_i(x) = 1$的形式，其中$\ell_i$为一次项。这里的关键词是$\ell_1 \cdots \ell_r$，因此它位于$\operatorname{RM}(r, m)$中。它的权重是$2^{m-r}$，即最小距离。

每种$2^r$有$V$个平移。对于$\operatorname{RM}(2, 4)$，有35个二维子空间，可得140个字。对于$\operatorname{RM}(2, 5)$，有155个三维子空间，可得620个字。

对于$r = 1$，权为$2^{m-1}$的字是$a \cdot x + b$，其中$a \ne 0$，并且它在子空间$a \cdot x = 0$的一个平移上取值为1。对于$r = m - 1$，权为2，两个点$p \ne p'$构成集合$p + \{0, p + p'\}$。
:::

::: solution exr:rmc-grid
对$m$进行归纳。对于$m = 1$，该多项式最多有$d_1$个根。设$m \ge 2$，其中$f = \sum_{j \le t} h_j x_m^j$，且$h_t \ne 0$、$t \le d_m$。由归纳假设，$h_t$在$\prod_{i < m} (|A_i| - d_i)$个或更多点$x'$处非零。在每个这样的点，$f(x', x_m)$的次数为$t$，因此它在$|A_m| - d_m$个或更多值$x_m \in A_m$处非零。

对于$x_1^2 x_2^2$在$\mathbb{F}_5$上，这得到$3 \cdot 3 = 9$个或更多点。取$d = 4$的命题最多有20个零点，因此至少有5个点。真实数目是16。
:::

::: solution exr:rmc-bent
由@eq:rmc-parseval，$2^m$个平方$\widehat{F}(a)^2$的和为$4^m$。因此其中有一个至少为$2^m$，即$|\widehat{F}(a)| \ge 2^{m/2}$。再由@eq:rmc-nearest，距离不超过$2^{m-1} - 2^{m/2-1}$。

对于$x_1 x_2 + x_3 x_4$，和式@eq:rmc-wht等于关于$(x_1, x_2)$的和与关于$(x_3, x_4)$的和的乘积。由@exr:rmc-transform-and，每个因子是$2$或$-2$。因此所有$\widehat{F}(a)$都是$4$或$-4$，距离为$(16 - 4)/2 = 6 = 2^3 - 2$。
:::

::: solution exr:rmc-lean
```lean
import Mathlib.Algebra.MvPolynomial.SchwartzZippel

open MvPolynomial Finset

theorem card_zeros_le {F : Type*} [Field F] [Fintype F] [DecidableEq F] {m : ℕ}
    {f : MvPolynomial (Fin m) F} (hf : f ≠ 0) :
    #{x : Fin m → F | eval x f = 0} * Fintype.card F ≤
      f.totalDegree * Fintype.card F ^ m := by
  have h := schwartz_zippel_totalDegree hf (univ : Finset F)
  have hq : (0 : ℚ≥0) < Fintype.card F := by exact_mod_cast Fintype.card_pos
  rw [Fintype.piFinset_univ, card_univ, div_le_div_iff₀ (pow_pos hq m) hq] at h
  exact_mod_cast h
```
左边的因子$|F|$避免了指数$m - 1$，因为当$m = 0$时，该指数为负。此时$f$是非零常数，两边都为0。
:::

::: solution exr:rmc-cyclic
1. $Mx + b$的每个坐标都是关于$x$的次数至多为1的多项式。因此，次数至多为$r$的单项式变成至多$r$个这样的因子的乘积。经$x_i^2 = x_i$化简后，其次数仍至多为$r$。
2. 乘以$\alpha$是$\mathbb{F}_2^m$上的可逆线性变换。由第1部分，字$x \mapsto c(\alpha x)$属于该码。它在$1, \alpha, \dots$处的字母是$c(\alpha), c(\alpha^2), \dots, c(1)$，因为$\alpha^{2^m - 1} = 1$。这是一个循环移位。
3. 由@prop:rmc-extended-hamming的证明，在0处没有字母的字恰好是满足$\sum_{j} c(\alpha^j) \alpha^j = 0$的$c$。因此，字属于该码当且仅当它的多项式以$\alpha$为根。零点是$\alpha$及其共轭$\alpha^2, \alpha^4, \dots, \alpha^{2^{m-1}}$。
:::

::: solution exr:rmc-vote-erasures
设$|S| = j \le r$，并假设所有更大集合的系数都正确。共有$2^{m-j} \ge 2^{m-r}$票。至多$s$票未投出，因此至少投出$2^{m-r} - s > 2e$票。这些票中至多$e$票是错的，不足一半。因此多数票等于$a_S$。按@thm:rmc-majority的证明，继续处理下一个次数。相减时，擦除的字母仍保持擦除。
:::

::: solution exr:rmc-beyond
设$c$是$x_1 \cdots x_r$中的字，它有$2^{m-r}$个字母1。设$y$在这些位置的一半处为1，其余位置为0。则$y$与$0$和$c$的距离都是$2^{m-r-1}$。解码器对$y$只返回一个词，因此它必对两者之一出错。

对于$r = 0$，字$c$恒为1，且$y$中1和0的个数相同。每个字母都是给$a_{\varnothing}$的一票，因此票数相等，算法返回0。
:::

::: solution exr:rmc-local-r
均匀选取$x \in \mathbb{F}_2^m$。在$S$外与$x$一致的点上，加上$y$的$2^r$个字母。无错误时，由@prop:rmc-votes，和为$a_S$。我们读到的每个点都是均匀的，因此其字母出错的概率至多为$\delta$。所以至少有一个字母出错的概率至多为$2^r \delta$。

对于$\delta < 2^{-r-1}$，即错误少于$2^{m-r-1}$个时，这比抛硬币更好。这与@thm:rmc-majority中的界限相同。
:::

::: solution exr:rmc-compute
由@thm:rmc-distance，距离为16，因此总能纠正7个错误，解码器的错误就意味着程序缺陷。我们的运行在7个错误时没有给出错误结果。在平局时取$a$最大的首个，其他计数如下：

| 错误 | 错误结果 | 平局 |
| --- | --- | --- |
| 8 | 375 | 737 |
| 9 | 2435 | 4207 |
| 10 | 6603 | 7778 |

这些是单次运行的计数，另一个生成器会提供其他数值。
:::

::: hint exr:rmc-paper
1. 字$g$是码字。第一个结论用最小距离。第二个结论中，假设发送的字至多有$2^{m-r-1} - 1$个错误，并使用@thm:rmc-majority。
2. $w$个字母的和需要$w - 1$次加法。有10个二次系数，每个有8票，每票含4个字母；有5个一次系数，每个有16票，每票含2个字母。总计为$240 + 80 = 320$。
3. 将描述与@prop:rmc-votes进行比较，并根据@alg:rmc-majority中的规则处理平局情况。
:::
