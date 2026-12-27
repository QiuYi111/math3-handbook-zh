---
title: 练习
---

::: exercise exr:cbd-singleton-743 {level=1}
将$[7, 4, 3]$码与 Singleton 界作比较。当$n = 7$且$k = 4$时，该界允许的最大$d$是多少？证明没有二元线性码能达到这个值。
:::

::: exercise exr:cbd-hamming-ten {level=1}
计算$A_2(10, 5)$、$A_2(11, 6)$和$A_3(10, 5)$的汉明界。对于$A_2(10, 5)$，前两个中哪一个界更好？
:::

::: exercise exr:cbd-plotkin-eight {level=1}
计算$A_2(8, 5)$的 Plotkin 界。通过改变码长来改进它，并找出一个能达到新界的码。
:::

::: exercise exr:cbd-exact-distance {level=2}
设 $1 \le d \le n$。证明存在一个长度为 $n$、使用 $q$ 个字母、包含 $A_q(n, d)$ 个词且最小距离恰好为 $d$ 的码。
:::

::: exercise exr:cbd-singleton {level=2}
再从@lem:cbd-change-length证明@thm:cbd-singleton。对于线性码，用校验矩阵给出第三种证明。
:::

::: exercise exr:cbd-hamming {level=2}
证明：码$C$在汉明界中取等号，当且仅当每个词到恰好一个码字的距离至多为$t$。证明这样的码至少有两个词时，最小距离为$2t + 1$，所以完全码的最小距离绝不会是偶数。
:::

::: exercise exr:cbd-mds-dual {level=2}
不用矩阵证明@prop:cbd-mds-dual。假设$C^{\perp}$包含一个权至多为$k$的非零词，并使用$C$的一个包含其支撑的信息集。
:::

::: exercise exr:cbd-binary-mds {level=2}
设$3 \le d \le n - 1$。证明$A_2(n, d) \le 2^{n - d}$，所以这里没有二元码能达到 Singleton 界，无论线性与否。从长度为$d + 1$的三个词开始。
:::

::: exercise exr:cbd-plotkin-even {level=2}
设$d \le n < 2d$。证明$A_2(n, d) \le 2 \lfloor d/(2d - n) \rfloor$。当词数$M$为奇数时，利用每一列至多分离$(M^2 - 1)/4$对。求$A_2(7, 5)$和$A_2(8, 6)$。
:::

::: exercise exr:cbd-clique {level=2 compute=true}
利用`examples/D5/bounds`中的`LargestCode`，对$3 \le n \le 7$计算$A_2(n, 3)$。将这些值与 Singleton 界、汉明界和 Plotkin 界作比较。然后用$A_2(n, 3) = A_2(n + 1, 4)$、@exr:cbd-plotkin-even和@prop:cbd-plotkin-2d手推证明这五个上界。
:::

::: exercise exr:cbd-lean-singleton {level=2 lean=true}
在 Lean 4 中陈述并用 Mathlib 证明 Singleton 界。以`Fin q`为字母表，用`hammingDist`，并对保留前$n - d + 1$个坐标的映射应用`Fintype.card_le_of_injective`。
:::

::: exercise exr:cbd-plotkin {level=3}
设$C$是一个包含$M \ge 2$个码字的码，所有码字之间的距离至少为$d > \theta n$，且满足$M = d/(d - \theta n)$。证明任意两个不同的码字之间的距离恰好为$d$，并且在每一个坐标上，每个字母恰好出现在$M/q$个码字中。
:::

::: exercise exr:cbd-varshamov {level=3}
设$d \ge 4$为偶数，$d \le n$，并且$1 \le k \le n - 2$。证明：如果$V_2(n - 2, d - 3) < 2^{n - 1 - k}$，则存在最小距离至少为$d$的二元$[n, k]$码。说明这个条件弱于@eq:cbd-varshamov，并对$n = 8$、$k = 4$、$d = 4$比较两者。
:::

::: exercise exr:cbd-random-linear {level=3}
设$G$是一个在$\mathbb{F}_q$和$1 \le d_0 \le n$上均匀分布的$k \times n$矩阵，且 bound 使得某些$m \ne 0$满足$\operatorname{wt}(mG) < d_0$的概率。由此推得，若$(q^k - 1) V_q(n, d_0 - 1) < q^n$成立，则存在一个最小距离至少为$d_0$的$[n, k]_q$码。该条件是比@prop:cbd-random-linear中的条件更弱还是更强？
:::

::: exercise exr:cbd-asymptotic {level=3}
证明@eq:cbd-large-q对$0 < \delta < 1$和每个$q > 1/(1 - \delta)$成立，并求出$\lim_{q \to \infty} \alpha_q(\delta)$。另外证明当$\theta \le \delta < 1$时，$\alpha_q(\delta) = 0$。
:::

::: exercise exr:cbd-singleton-paper {level=4 source=singleton1964}
设$C$为长度为$n$、使用$q$个字母、包含$q^k$个码字且最小距离为$n - k + 1$的码，无论是否为线性码。

1. 证明：在任意$k$个位置上，长度为$k$的每个词恰好出现在一个码字中。
2. 证明：若$k = 2$，则$n \le q + 1$；若$k \ge 2$，则$n \le q + k - 1$。
3. 设$C$是$\mathbb{F}_q$上的线性码，且$d = n - k + 1$。证明$C$恰好有$\binom{n}{d} (q - 1)$个权为$d$的词。用四元码验证这一点。
:::
