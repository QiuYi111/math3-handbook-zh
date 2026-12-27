---
title: 答案与解法
---

## 自我检测

::: answer chk:asm-opening
1. 这条线是356，所以第三个点是5。直线145和246都经过点4。
2. $8 + 8 - 2 \cdot 4 = 8$.
3. 有$2^3 = 8$个字具有这个支撑。其中$111$和$222$是$111$的倍数。
:::

::: answer chk:asm-designs
1. 有$\lambda_0 = \binom{9}{2}/\binom{3}{2} = 12$个组，过每个点有$\lambda_1 = 8/2 = 4$个组。
2. 不能。因为$2 \le 6 < 16$，费舍尔不等式适用，它要求$b \ge 16$。
3. $\lambda_1 - \lambda_2 = 253 - 77 = 176$.
:::

::: answer chk:asm-transitive
1. 这些平移能把任一位置送到任一其他位置，所以$t = 1$成立，支撑集构成1-设计。当$t = 2$时，15个平移不能在105对点之间传递。
2. 当$\lambda \ge 1$时，含$w < t$个元素的支撑集不含$t$-子集。
3. 只有当$t = n$时才成立，此时只有一个$t$-子集。当$t < n$时，至少有两个。
:::

::: answer chk:asm-theorem
1. 当$t = 5$时，重量$12, 16, \dots, 36$不超过43，所以$s = 7 = d - t$。当$6 \le t \le 11$时，界$n - t \ge 37$仍允许$s = 7 > d - t$。所以$t = 5$。
2. 在第2步中，方程要求$C^T$没有重量为$1, \dots, s - 1$的字，且其最小重量至少为$d - t$。
3. 这里由$w \le 11$得$w - \lfloor (w + 1)/2 \rfloor = \lfloor w/2 \rfloor < 6$，所以$v_0 = 11$。
:::

::: answer chk:asm-golay
1. $\lambda_2 - \lambda_3 = 77 - 21 = 56$.
2. 当$t = 6$时，重量$8, 12, 16$不超过18，所以$s = 3$，但$d - t = 2$。
3. 补集是权为7的253个支撑集。权为16的字在其补集不取的四个位置上取1。所以$\lambda = 253 \cdot \binom{16}{4} / \binom{23}{4} = 253 \cdot 1820/8855 = 52$。
:::

::: answer chk:asm-witt
1. 由@thm:act-orbit-stabilizer可得$244823040/759 = 322560$。
2. 由@thm:asm-witt及@ex:asm-count-systems的论证得$24!/244823040$。
3. 是恒等置换，因为恰有一个自同构把$(1, 2, 3, 4, 5)$映到自身。
:::

::: answer chk:asm-limits
1. $\lambda_1 = 42/6 = 7$，且$b = 43$。费舍尔不等式要求$b \ge 43$，不能排除它。这是6阶平面，由另一个定理排除。
2. $11 + 11 - 2 = 20$.
3. 不是。这是关于设计的命题，其证明依赖于程序。带有证书的独立程序能降低出错的可能。
:::

## 习题

::: solution exr:asm-eight
权为4的两个不同字若支撑集有三个公共位置，它们的和权为2，但最小距离为4。所以每组三个位置至多在一个支撑集中。14个支撑集共含$14 \cdot 4 = 56 = \binom{8}{3}$个三元组，所以每组三个位置恰在一个支撑集中。
:::

::: solution exr:asm-lambda-two
$\lambda_2 = \binom{6}{1}/\binom{2}{1} = 3$、$\lambda_1 = \binom{7}{2}/\binom{3}{2} = 7$和$b = \binom{8}{3}/\binom{4}{3} = 14$。由@prop:asm-avoid，有$14 - 2 \cdot 7 + 3 = 3$个组不经过给定的两个点。
:::

::: solution exr:asm-eleven
$b = \binom{11}{4}/\binom{5}{4} = 330/5 = 66$。一个$S(5, 6, 12)$中，过每个点有$132 \cdot 6/12 = 66$个组；删去该点，就得到$S(4, 5, 11)$的组。
:::

::: solution exr:asm-recursion
我们由$s = t$归纳至$s = 0$，证明每一个$s$-子集都包含在相同数量$\lambda_s$的块中，且满足$\lambda_t = \lambda$。设$S$包含$s < t$，它位于$m$个块中。每个这样的块有$k - s$个点在$S$之外，因此共有$m(k - s)$对。共有$v - s$个点$p \notin S$，而$S \cup \{p\}$位于$\lambda_{s+1}$个块中。所以$m(k - s) = (v - s)\lambda_{s+1}$。由于$k > s$，数量$m$与$S$无关。这些方程的乘积为
$$ \lambda_s = \lambda \prod_{i=s}^{t-1} \frac{v - i}{k - i} , $$
而这就是@eq:asm-lambda-s，因为$\binom{v-s}{t-s} = \prod_{i=s}^{t-1} (v - i) / (t - s)!$。
:::

::: solution exr:asm-quadruples
数$\lambda_2 = (v - 2)/2$和$\lambda_1 = (v - 1)(v - 2)/6$是整数。所以$v$是偶数，且3整除$(v - 1)(v - 2)$，因此3不整除$v$。剩下的余数是2和4。例子中给出$v = 2^r$和$r \ge 2$的系。
:::

::: solution exr:asm-symmetric
由$b k = v \lambda_1$和$b = v$得$\lambda_1 = k$。由@thm:asm-fisher的证明，方阵$M^{\mathsf T}$的零空间为$\{0\}$，所以$M$可逆。设$J$是元素全为1的$v \times v$矩阵。矩阵$M$的每行、每列之和都是$k$，所以$MJ = kJ = JM$。于是$M^{-1} J = \frac{1}{k} J$，$M^{-1} J M = J$。利用$M M^{\mathsf T} = (k - \lambda) I + \lambda J$得$M^{\mathsf T} M = (k - \lambda) I + \lambda J$。它的两个不同行块对应的元素计数两个组的公共点，其值为$\lambda$。
:::

::: solution exr:asm-affine
若$f$是次数不超过$r$的多项式，则用$x_i^2 = x_i$化简后，$f(Ax + a)$也是。这种映射的逆映射具有同样形式。因此每个这样的映射都置换各位置，并把码映到自身。

设$x, y, z$是三个不同的点。向量$x + y$和$x + z$非零且不同，所以在$\mathbb{F}_2$上线性无关。$x', y', z'$也线性无关。因此存在可逆的$A$把$x + y$映到$x' + y'$，把$x + z$映到$x' + z'$，而$u \mapsto A(u + x) + x'$把$x, y, z$映到$x', y', z'$。由@thm:asm-transitive，每个出现的重量$w \ge 3$的字，其支撑集构成3-设计。
:::

::: solution exr:asm-lean
```lean
import Mathlib.Algebra.BigOperators.Group.Finset.Sigma
import Mathlib.Algebra.BigOperators.Ring.Finset

example {α : Type*} [Fintype α] [DecidableEq α] (blocks : Finset (Finset α)) :
    ∑ B ∈ blocks, B.card = ∑ x : α, (blocks.filter (fun B => x ∈ B)).card := by
  simp_rw [Finset.card_filter]
  rw [Finset.sum_comm]
  refine Finset.sum_congr rfl fun B _ => ?_
  simp
```
第一步之后，右边是0和1组成的二重和。第二步交换了两次求和。最后一步说明，对$x$求和得到的是$B$的大小。
:::

::: solution exr:asm-one-weight
设$T$有$t$个元素，并设$N = n - t$。如第1步，$C^T$的距离至少为$d - t = 1$，其对偶$D_T$有$K = 2^{N-k}$个字：0和$K - 1$个权为$w_1$的字。把@thm:macw-krawtchouk用于$D_T$，取$K_1(X) = N - 2X$。则$C^T$中权为1的字数为
$$ \frac{1}{K} \bigl( N + (K - 1)(N - 2w_1) \bigr) = N - 2w_1 + \frac{2w_1}{K} . $$
变成权为1的字的码字，其重量至多为$1 + t = d$。所以它的重量为$d$，且在$T$上全取1。因此这个数是$\lambda$。

对$[7, 4, 3]$码，由$t = 2$、$w_1 = 4$和$K = 2$得$5 - 8 + 4 = 1$。对$[8, 4, 4]$码，由$t = 3$、$w_1 = 4$和$K = 2$得到相同结果。
:::

::: solution exr:asm-forty-eight
设$t = 5$。对偶码中重量不超过43的字是$12, 16, 20, 24, 28, 32, 36$。所以$s = 7 = 12 - 5$，由@thm:asm-assmus-mattson得到5-设计，其$\lambda = 17296 \binom{12}{5} / \binom{48}{5} = 17296 \cdot 792/1712304 = 8$。由@exr:asm-recursion，$\lambda_4 = 8 \cdot 44/8 = 44$、$\lambda_3 = 44 \cdot 45/9 = 220$、$\lambda_2 = 220 \cdot 46/10 = 1012$、$\lambda_1 = 1012 \cdot 47/11 = 4324$、$\lambda_0 = 4324 \cdot 48/12 = 17296$。
:::

::: solution exr:asm-hexads
设$c$和$c'$的重量为6，且支撑集至少有五个公共位置。在这五个公共位置上，商$c_i/c'_i$为1或$-1$，所以某个值$a$至少出现三次。两个支撑集的并至多有$6 + 6 - 5 = 7$个位置。所以$c - ac'$的重量至多为$7 - 3 = 4 < 6$，从而$c = ac'$。

所以这264个字给出$264/2 = 132$个支撑集，且没有五个位置同时出现在两个支撑集中。这些支撑集共含$132 \cdot 6 = 792 = \binom{12}{5}$组五个位置，所以每组五个位置恰在一个支撑集中。
:::

::: solution exr:asm-split
让$O$与$D$共享$j$个位置。两个词的权重之和为$20 - 2j$，它必须在 4 到 20 之间，所以只能是 8、12 或 16。因此$j$为 6、4 或 2。$D$中的五个位置恰好属于一个八元组。它与$D$至少共享五个位置，因此共享六个位置。所以，在$D$上，大小为 6 的集合$O \cap D$构成一个$S(5, 6, 12)$。两个八元组不会给出同一个集合，因为它们最多共享四个位置。因此，具有$j = 6$的八元组共有 132 个。

$D$的补集也是一个十二元组，且$j = 2$说明$O$与它共享六个位置。因此，满足$j = 2$的八元组有 132 个，满足$j = 4$的有$759 - 264 = 495$个。
:::

::: solution exr:asm-seven-unique
设$p$为一点。它位于三个区块中，这些区块将其他点分成三对：$\{a, a'\}$、$\{b, b'\}$和$\{c, c'\}$。其余四个区块都不包含$p$或其中一对点，因此每个区块包含每对点中的一个。若必要，交换$c$与$c'$的名称，使得$abc$是通过$a$和$b$的区块。通过$a$和$b'$的区块不能包含$c$，因为$a$和$c$已在一起。所以它是$ab'c'$。同样地，通过$a'$和$b$的区块是$a'bc'$，最后一个区块是$a'b'c$。因此，每个这样的系统都具有这种形式，且名称之间构成一个同构。
:::

::: solution exr:asm-plane-code
1. 一条直线上有 11 个点，两条不同的直线共享一个点。因此，把$m$条直线相加后，其权重为奇数当且仅当$m$为奇数。一条直线$\ell$与$m$条直线中的每一条都共享奇数个点，即 11 个或 1 个。因此，直线$\ell$与这个和共享的点数为奇数当且仅当$m$为奇数。

2. 设$c \ne 0$的权重为偶数，且设$p \in \operatorname{supp}(c)$。经过$p$的 11 条直线中的每一条都包含支撑集中的另一个点。这些点互不相同，因此$\operatorname{wt}(c) \ge 12$。

设$w = \operatorname{wt}(c)$为奇数，设$x_\ell \ge 1$为直线$\ell$上支撑集中的点的个数。每个点都在 11 条直线上，因此$\sum x_\ell = 11w$。共有 111 条直线，所以$11 w \ge 111$和$w \ge 11$。当$w = 11$时，有$\sum (x_\ell - 1) = 121 - 111 = 10$。支撑集中每一对有序的点都位于一条直线上，因此$\sum x_\ell (x_\ell - 1) = 110$。若$x$是最大的$x_\ell$，则$110 \le 10x$。所以$x = 11$，支撑集就是一条直线。这些直线本身的权重为 11。
:::

::: solution exr:asm-compute
`examples/D5/designs`中的程序`Supports`和`Lambda`几秒钟内就能完成这一操作。八元组给出$t = 5$时的$\lambda = 1$。十二元组给出$t = 5$时的$\lambda = 48$。对于$t = 6$，该数值并不恒定：八元组的六个位置与不属于任何八元组的六个位置，计数不同。
:::

::: hint exr:asm-paper
第一部分取$t = 5$：权重不超过 19 的有$9, 12, 15, 18$，所以$s = 4 = 9 - 5$。在@eq:asm-v0中，左边是$\lfloor w/2 \rfloor$，所以$v_0 = 17$。第二部分中，六个未知数$A_9, A_{12}, \dots, A_{24}$对$r = 0, \dots, 5$满足方程@eq:macw-binomial-moments。解从$A_9 = 4048$、$A_{12} = 61824$和$A_{15} = 242880$开始。每个支撑属于两个码字。
:::
