---
title: 练习
---

::: exercise exr:fmr-five {level=1}
找出$\{1, \dots, 9\}$的一个含五个元素且不含三项等差数列的子集。用奇偶性相同的元素对进行检验。
:::

::: exercise exr:fmr-digits {level=1}
计算$3$的倍数集的上密度，以及十进制位数为偶数的正整数集的上密度。第二个集合的上巴拿赫密度是多少？
:::

::: exercise exr:fmr-longer-blocks {level=1}
设$E$为区间$[m^3, m^3 + m^2]$（$m \ge 1$）的并集。计算两种密度，并与@ex:fmr-blocks比较。
:::

::: exercise exr:fmr-density-zero {level=1}
设$E$为形如$4^k + j \cdot 2^k$的数的集合，其中$k \ge 1$且$0 \le j < k$。证明$E$中包含任意长度的等差数列，且$d^*(E) = 0$。
:::

::: exercise exr:fmr-base-three {level=2}
证明由@ex:fmr-base-three得到的$S$不含三项等差数列。
:::

::: exercise exr:fmr-finite-back {level=2}
利用@cor:fmr-finite证明@thm:fmr-szemeredi，包括关于所有$a$的集合的表述。
:::

::: exercise exr:fmr-van-der-waerden {level=2}
由@thm:fmr-szemeredi推导出范德瓦尔登定理（@thm:prc-vdw）。此外你得到了什么？这是否是范德瓦尔登定理的一个新证明？
:::

::: exercise exr:fmr-rotation {level=2}
设$T$为按无理数$\alpha$的旋转，设$A = [0, \delta)$，且$0 < \delta \le \frac12$。不利用@thm:fmr-compact，对每个$k \ge 2$计算@eq:fmr-positive中的平均的极限。与弱混合映射的极限比较。
:::

::: exercise exr:fmr-more-than-half {level=2}
设 $d^*(E) > \frac12$。证明对每个整数 $n$，有 $E \cap (E - n) \ne \emptyset$。证明 $\frac12$不能被更小的数替代。
:::

::: exercise exr:fmr-one-is-enough {level=2}
设 $\delta > 0$，且假设 $r_3(N) < \delta N$ 对某个 $N$ 成立。证明对所有充分大的 $M$，有 $r_3(M) < \delta M$。利用 $r_3(27) = 11$ 找到一个 $M_0$，使得对所有 $M \ge M_0$，有 $r_3(M) < 0.41 \, M$。
:::

::: exercise exr:fmr-squares {level=3}
设$(X, \mathcal{B}, \mu, T)$为系统，且$\mu(A) > 0$。证明存在$n \ge 1$，使得$\mu(A \cap T^{-n^2}A) > 0$。对函数$1_A$使用@thm:kpm-herglotz的测度，并应用魏尔关于多项式的定理（@thm:uqe-weyl-polynomial）。由此对满足$d^*(E) > 0$的整数集$E$能得出什么？
:::

::: exercise exr:fmr-syndetic {level=3}
设$T$是遍历的，且$\mu(A) > 0$。证明满足$\mu(A \cap T^{-n}A \cap T^{-2n}A) > 0$的$n \ge 1$的集合是syndetic的。（提示：研究@thm:fmr-roth在区间$[M, M + N)$上的平均。）
:::

::: exercise exr:fmr-skew {level=3}
证明斜积$F(x, y) = (x + \alpha, y + x)$是第一个坐标σ-代数的紧扩张。通过观察$L^2$中的一条轨道，证明$F$没有离散谱。
:::

::: exercise exr:fmr-product {level=3}
设$T$是一个遍历映射，$S$是一个弱混合映射，二者均在标准空间上可逆。证明$T \times S$是遍历的，并且它是第一个坐标σ-代数$\mathcal{Y}$的弱混合扩张。
:::

::: exercise exr:fmr-many {level=4 source=varnavides1959}
设$\delta > 0$。证明存在$c > 0$和$N_0$，使得当$N \ge N_0$时，$\{1, \dots, N\}$的每个至少含$\delta N$个元素的子集都至少含$c N^2$个三项等差数列。（提示：对固定的$m$，统计与$A$有多个公共点的$m$项等差数列。）
:::

::: exercise exr:fmr-commuting {level=4 source=furstenbergkatznelson1978}
使用弗斯滕伯格与卡茨内尔森的定理（本卷不予证明）：*若$T_1, \dots, T_k$是可逆映射，彼此可交换，且保持概率测度$\mu$，又$\mu(A) > 0$，则$\liminf_{N} \frac1N \sum_{n=1}^{N} \mu(T_1^{-n}A \cap \dots \cap T_k^{-n}A) > 0$。*

1. 对可逆映射推导@thm:fmr-multiple-recurrence。
2. 对$E \subseteq \mathbb{Z}^d$，设$d^*(E)$为当$N \to \infty$时，$E$在立方体$M + [0, N)^d$中（其中$M \in \mathbb{Z}^d$）的最大占比的上极限。设$d^*(E) > 0$，并设$V \subseteq \mathbb{Z}^d$有限。证明存在$a \in \mathbb{Z}^d$和$n \ge 1$，使得对所有$v \in V$，$a + nv \in E$。
3. 因此，满足$d^*(E) > 0$的集合$E \subseteq \mathbb{Z}^2$包含一个角$(a, b), (a + n, b), (a, b + n)$，其中$n \ge 1$。由此推出罗特定理。（提示：$a + 2b$。）
:::

::: exercise exr:fmr-compute {level=2 compute=true}
对$N \le 40$计算$r_3(N)$，每个取值给出一个最大集合。当$N$取何值时，有$r_3(N) > r_3(N-1)$？当$N = 40$时，最大集合与@ex:fmr-base-three有什么关系？
:::

::: exercise exr:fmr-lean {level=2 lean=true}
用 Lean 和 Mathlib 证明$r_3(9) = 5$。Mathlib 把$\{0, \dots, n - 1\}$中不含三项等差数列的子集的最大大小记作`rothNumberNat n`。
:::

## 谈一谈

一位朋友说：“素数有无穷多个。所以塞迈雷迪定理说明，素数中包含任意长度的等差数列。”这个说法错在哪里？对哪些素数集合，这个论证才成立？为什么不存在这样的集合？
