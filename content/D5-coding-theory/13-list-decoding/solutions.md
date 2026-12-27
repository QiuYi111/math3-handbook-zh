---
title: 答案与解法
---

## 自我检测

::: answer chk:ldec-opening
1. 它没有。对于 $e = 0$，$y = c$ 的答案必须包含 $c$，而空集不包含。因此，没有任何 $e$ 具有 @def:ldec-radius 中的性质。
2. 设$e \le \lfloor (d - 1)/2 \rfloor$。若$2e \ge d$，则存在词$y$，它到两个距离为$d$的码字的距离都不超过$e$。
3. 例如，可通过消息中的校验和，或通过到$y$的最小距离。也可以利用接收端对每个字母的置信程度。
:::

::: answer chk:ldec-johnson
1. $J_2(3/8) = \frac12(1 - \sqrt{1/4}) = 1/4$。这里$d = 6 \le 8 = \theta n$，且$e < 4$。对于$e = 3$，界为$6/(6 - 6 + 9/8) = 16/3$，所以至多有5个码字。
2. 在$S \cdot S$的估算中，含有$i \ne j$的乘积至多为$\theta n - d$，因为$c_i \ne c_j$。
3. $64 - \sqrt{192} \approx 50.14$，所以 $0 \le e \le 50$。
:::

::: answer chk:ldec-capacity
1. $L = \lceil 33.3 \rceil = 34$。码率约为$1 - 0.469 - 0.03 = 0.501$，因为$(\log_2 L)/n$趋于0。
2. 两个随机词可以相等。独立性是$X_i$及其下标所具有的性质。
3. 不。由@eq:ldec-large-q，$1 - h_q(0.5) \le 0.5$。由$\varepsilon = 0.1$，速率$0.6$至少为$1 - h_q(0.5) + \varepsilon$。因此，当$n$足够大时，某个球中至少包含$q^{0.05n}$个码字。
:::

::: answer chk:ldec-sudan
1. $N_3(4) = 5 + 3 + 1 = 9$. 所以 $D = 4$ 对 $n \le 8$ 足够。
2. $Q = xy - x^2$的加权次数为2，且在所有满足$y = x$的点上值为0。其唯一形式为$y - f(x)$的因式是$y - x$。该算法返回$f = x$，在5个位置上一致。
3. $g(\alpha_i) = 0$给出的$g$的根超过$D$个，仅当$\alpha_i$互不相同。
:::

::: answer chk:ldec-multiplicity
1. 在$(0, 0)$处它是2。在$(1, 1)$处，$Q(x + 1, y + 1)$有线性部分$2y - 3x$且没有常数项，所以它是1。在$(1, 2)$处它是0，因为$Q(1, 2) = 3$。
2. $g^{[1]} = 3x^2 = 0$、$g^{[2]} = 3x = 0$和$g^{[3]} = 1$。通常的导数都是0。
3. $32 \cdot 6 = 192$，第$r = 3$行。
:::

::: answer chk:ldec-gs
1. 有15个方程。$N_2(4) = 15$不够，$N_2(5) = 21$足够。所以$D = 5$、$t = 3$，半径是2。
2. $e = 50$，而$\lfloor 60/2 \rfloor = 30$。
3. 统计$y$中每个元素出现的次数，并返回出现至少$t$次的元素。
:::

::: answer chk:ldec-roots
1. 一次调用$s = 0$，一次调用$s = 1$，因为$Q(0, y) = y^2$仅有根0。则$Q(x, xy) = x^2(y^2 - 1)$给出根1和4，因此需要两次调用$s = 2$。列表为$x$和$-x$。
2. 除以$x$后，多项式变为$y - 1$，唯一答案是1。缺少步骤4时得到$Q(0, y) = 0$，步骤5尝试所有$q$个元素。对于更大的$k$，这可能增长得像$q^k$。
3. 至多 $\lfloor 32/3 \rfloor = 10$。
:::

::: answer chk:ldec-limits
1. $63/128 \approx 0.49$，然后 $1 - 1/8 = 0.875$，以及 $1 - (1/32)^{2/3} \approx 0.90$。
2. 0、1、2 和 3 位错误仅使第一个字母错误。0、4、8 和 12 位错误会使四个字母都错误。
3. 经过超过$\sqrt{64 \cdot 3} \approx 13.86$个点，所以是14。
:::

## 练习题

::: solution exr:ldec-weight
次数是 $3 + 3 \cdot 2 = 9$。单项式 $x^3$ 和 $y$ 的加权次数为 3。
:::

::: solution exr:ldec-count-six
对于$j = 0, 1, 2, 3$有$7, 5, 3, 1$个$i$的值。总和是16。估计值是$49/4 = 12.25$。
:::

::: solution exr:ldec-johnson-sixteen
$16 - \sqrt{16} = 12$和$e$必须更小，所以$e \le 11$。对于$q = 16$，我们有$\theta = 15/16$和$J_{16}(15/16) = \theta = 15/16$。因此@thm:ldec-johnson允许$e < 15$，即$e \le 14$。对于$e = 14$，其上界是$15/(15 - 28 + 196/15) = 225$。第一个半径更小，因为它对所有$q$都成立。
:::

::: solution exr:ldec-count-lower
设 $a = k - 1$ 和 $\ell = \lfloor D/a \rfloor$。右边是 $\sum_{j=0}^{m} (D + 1 - aj)$，而 $N_k(D)$ 是 $m = \ell$ 的和。对于 $m < \ell$，含有 $m < j \le \ell$ 的项缺失，且这些项为正。对于 $j > \ell$，有 $aj \ge D + 1$，因此额外的项至多为 0。当 $m = \ell$ 时取等号。若 $a(\ell + 1) = D + 1$，则也对 $m = \ell + 1$ 成立。
:::

::: solution exr:ldec-welch
设 $Q = N - yE$ 和 $D = t + k - 1$。则 $Q \ne 0$，因为 $E$ 是首一多项式。$N$ 的加权次数至多为 $t + k - 1$，$yE$ 的加权次数为 $t + k - 1$。此外，对所有 $i$ 都有 $Q(\alpha_i, y_i) = 0$。多项式 $f$ 在至少 $n - t \ge t + k > D$ 处与 $y$ 相等。由 @prop:ldec-divides 知，$y - f$ 整除 $Q$。令 $y = f(x)$。则 $N - fE = 0$。
:::

::: solution exr:ldec-product
写$P(x + a, y + b) = P_r + P'$，其中$P_r \ne 0$是总次数为$r$的项的和，而$P'$仅包含更高次的项。同样地，写$Q(x + a, y + b) = Q_s + Q'$。乘积为$P_r Q_s$加上总次数大于$r + s$的项。环$F[x, y]$是整环，因此$P_r Q_s \ne 0$，且其所有项的总次数均为$r + s$。
:::

::: solution exr:ldec-range-better
设$s = \delta/\theta \in [0, 1]$和$w = 1 - s/2 - s^2/8$。则$w > 0$，且$w^2 = 1 - s + s^3/8 + s^4/64 \ge 1 - s$。所以$\sqrt{1 - s} \le w$，且$J_q(\delta) = \theta(1 - \sqrt{1 - s}) \ge \theta(s/2 + s^2/8) = \delta/2 + \delta^2/(8\theta)$。
:::

::: solution exr:ldec-tree
$Q(0, y) = (y - 1)^2(y - 3)$的根为1和3，因此有两次调用$s = 1$。

对于$\gamma = 1$我们得到$Q(x, xy + 1) = x^2(y - 1)(y - 2)(xy - 2)$。除以$x^2$后，$x = 0$处的值为$-2(y - 1)(y - 2)$，其根为1和2。对于$\gamma = 3$我们得到$(xy + 2 - x)(xy + 2 - 2x) \, xy$。除以$x$后，$x = 0$处的值为$4y$，其根为0。

所以有三次调用$s = 2$。所有调用都通过了测试，列表是$1 + x$、$1 + 2x$和$3$。
:::

::: solution exr:ldec-unfold
将各列依次写出。这得到一个长度为$\operatorname{RS}_q[n, k]$的字，其点数为$1, \gamma, \dots, \gamma^{n-1}$。每列最多有$m$个错误值。因此总错误数最多为$em$，且$em < n(1 - \sqrt{(k - 1)/n}) = n - \sqrt{n(k - 1)}$。通过@thm:ldec-guruswami-sudan，该算法找到$f$对应的合适$r$。所以折叠不会使半径变小。收益来自使用这些列的解码器。
:::

::: solution exr:ldec-lean
```lean
import Mathlib.Algebra.Polynomial.RingDivision

open Polynomial

theorem pow_dvd_of_multiplicity {F : Type*} [Field F] {p : F[X]} (hp : p ≠ 0)
    {a : F} {r : ℕ} (h : r ≤ p.rootMultiplicity a) : (X - C a) ^ r ∣ p :=
  (le_rootMultiplicity_iff hp).mp h
```

对于$p = 0$，每一个$x - a$的幂都整除$p$，但根的重数为0。因此，从整除到$r \le 0$的方向在$r \ge 1$中是错误的。
:::

::: solution exr:ldec-mean
在@thm:ldec-johnson的证明中，到$y$的距离仅出现在$S \cdot \varphi(y) = \sum_i (\theta n - d(c_i, y))$中。若$e$是平均值，则这是$M(\theta n - e)$。其余证明仅使用$e < n J_q(d/n)$，因此@eq:ldec-johnson-count及第一个不等式成立。

界限$qdn$需要$q(\theta n d - 2\theta n e + e^2)$是正整数。如果$e$不是整数，这个数值可以接近0。
:::

::: solution exr:ldec-random-linear
假设一个球$B(y, \lfloor \rho n \rfloor)$包含至少$q^s$条消息$m$中的$mG$。这些消息张成一个至少为$s$维的空间，因为$s - 1$维空间只有$q^{s-1}$个元素。所以其中有$s$条线性无关。

固定$y$和线性无关的消息$m_1, \dots, m_s$。则$m_1 G, \dots, m_s G$在$\mathbb{F}_q^n$中线性无关且均匀分布。为此，把$m_i$延拓为一组基；从$G$到“与各基向量相乘所得的乘积”的映射是双射。所有$s$个乘积都落入球内的概率至多为$q^{(h_q(\rho) - 1)ns}$（@thm:chan-ball-entropy）。共有$q^n$个球心，消息的取法至多有$q^{ks}$种。因此，出现坏球的概率至多为
$$ q^{n + ks + (h_q(\rho) - 1)ns} \le q^{n - \varepsilon n s} \le q^{-\varepsilon n} , $$
因为$\varepsilon s \ge 1 + \varepsilon$。列表的元素少于$q^s$个。这是一个常数，但相对于$1/\varepsilon$而言是指数级的，而@thm:ldec-capacity则给出$\lceil 1/\varepsilon \rceil$。
:::

::: solution exr:ldec-list-count
假设存在超过 $2n/t$ 个这样的多项式。取 $M = \lfloor 2n/t \rfloor + 1$ 个，令 $A_i$ 为 $f_i$ 与 $y$ 相等的点的集合。若 $l \in A_i \cap A_j$，则 $f_i(\alpha_l) = f_j(\alpha_l)$。因此 $|A_i \cap A_j| \le k - 1$ 对于 $i \ne j$ 成立。对于位于 $m \ge 1$ 中的各个集合的点，有 $m - \binom{m}{2} \le 1$。所以
$$ n \ge \Bigl| \bigcup_i A_i \Bigr| \ge \sum_i |A_i| - \sum_{i<j} |A_i \cap A_j| \ge tM - \frac{(k - 1)M(M - 1)}{2} . $$
现在 $M - 1 \le 2n/t$ 得到 $(k - 1)(M - 1) \le 2n(k - 1)/t < t$。因此右边大于 $tM/2 > n$，矛盾。
:::

::: solution exr:ldec-soft
1. 设 $g(x) = Q(x, f(x))$。由 @prop:ldec-composition知，$(x - \alpha_i)^{m_{i, f(\alpha_i)}}$整除 $g$，对每个 $i$均成立；对于指数 0，此结论显然成立。这些 $\alpha_i$互不相同，因此这些幂的乘积整除 $g$。其次数大于 $D$，且 $\deg g \le D$或 $g = 0$。故 $g = 0$，且 $y - f$整除 $Q$。
2. 有$\sum_{i, \beta} m_{i\beta}(m_{i\beta} + 1)/2$个条件。对于@thm:ldec-multiplicity，取$m_{i, y_i} = r$，其余都为0。
:::

::: solution exr:ldec-compute
$r$：$e$表示$r$在半径$e$处具有最小的重数。

| $(n, k)$ | 最小 $r$: 半径 | $n - \sqrt{n(k - 1)}$ |
| --- | --- | --- |
| $(16, 2)$ | 1: 10, 2: 11 | 12 |
| $(32, 4)$ | 1: 19, 2: 20, 3: 21, 17: 22 | 22.20 |
| $(64, 4)$ | 1: 45, 2: 47, 3: 48, 5: 49, 38: 50 | 50.14 |
| $(255, 32)$ | 1: 144, 2: 153, 3: 157, 4: 159, 5: 160, 6: 161, 7: 162, 10: 163, 14: 164, 27: 165, 322: 166 | 166.09 |

在所有四种情况下，最后一个半径是界值以下的最大整数，因此不需要更大的$r$。对于$(16, 2)$，数字12本身是不允许的。以种子1为例，11个错误情况下的列表只有一个元素，即发送多项式$3 + 6x$，其中3和6是包`gf`中的元素编号。函数`TestEleven`完成这一操作。
:::

::: solution exr:ldec-paper
1. 设$a = k - 1$，$r = \lceil Na/(t^2 - Na) \rceil$和$D = rt - 1$。与@prop:ldec-parameters一样，用$N$代替$n$，得$1 \le r \le Na$和$N_k(D) > (rt)^2/(2a) \ge Nr(r + 1)/2$。右边是线性条件的个数，所以$Q$存在。多项式$f$与每条竖直线恰交于一点。所以$T$上满足$y = f(x)$的点的横坐标互不相同，且至少有$t$个这样的点。与@thm:ldec-multiplicity一样，$Q(x, f(x))$被一个次数至少为$rt > D$的乘积整除。因此它等于0。
2. $f$的个数最多为$\deg_y Q \le D/a < rt/a \le Nt$。
3. 在其算法的第0步（作者1999年5月的版本），论文取$u = t^2 - Na$，
$$ r = 1 + \left\lfloor \frac{Na + \sqrt{N^2a^2 + 4u}}{2u} \right\rfloor , \qquad D = rt - 1 . $$
它的$k$对应我们的$a$，它的$n$对应我们的$N$，它的$l$对应我们的$D$。该分数是$ux^2 - Nax - 1$的较大根，且大于$Na/u$。所以论文中的$r$至少等于第1部分中的$r$。论文用了稍弱的估计$N_k(D) \ge D(D + 2)/(2a)$，$-1$正来源于此。
:::
