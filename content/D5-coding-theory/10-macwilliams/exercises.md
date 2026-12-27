---
title: 练习
---

::: exercise exr:macw-repetition {level=1}
求长度为 3 的重复码在$\mathbb{F}_2$和$\mathbb{F}_3$上的权重枚举子。用@thm:macw-identity计算对偶码的权重枚举子，并用列表验证二进制的情形。
:::

::: exercise exr:macw-even-four {level=1}
计算长度为 4、由所有偶权重码字构成的二进制码的未检测错误概率。当$p = 1/2$时，这个概率是多少？
:::

::: exercise exr:macw-k2 {level=1}
设$n = 4$，$q = 2$。对$i = 0, \dots, 4$计算$K_2(i)$。用它来数$\{0000, 1111\}$的对偶码中权重为 2 的码字个数。
:::

::: exercise exr:macw-undetected-dual {level=2}
设$C$为长度为$n$的二元线性码，设$(A'_i)$为$C^{\perp}$的权重分布。证明$P_{\mathrm{ud}}(C, p) = |C^{\perp}|^{-1} \sum_i A'_i (1 - 2p)^i - (1 - p)^n$。对$[127, 120, 3]$汉明码和$p = 0.001$，计算$P_{\mathrm{ud}}$。
:::

::: exercise exr:macw-dual-sum {level=2}
设 $x \in \mathbb{F}_q$。证明 $\sum_{a \in \mathbb{F}_q} \chi_a(x)$在 $x = 0$时为 $q$，在 $x \ne 0$时为 0。
:::

::: exercise exr:macw-coset {level=2}
设$C$为长度为$n$的二元线性码，设$b \in \mathbb{F}_2^n$。证明
$$ \sum_{u \in C} x^{n - \operatorname{wt}(b + u)} y^{\operatorname{wt}(b + u)} = \frac{1}{|C^{\perp}|} \sum_{v \in C^{\perp}} (-1)^{b \cdot v} (x + y)^{n - \operatorname{wt}(v)} (x - y)^{\operatorname{wt}(v)} . $$ {#eq:macw-coset}
:::

::: exercise exr:macw-symmetry {level=2}
证明对每一个$K_k(n) = (-1)^k \binom{n}{k}$，有$q$；且对$q = 2$和$0 \le i \le n$，有$K_k(n - i) = (-1)^k K_k(i)$。由@thm:macw-krawtchouk推得，若二进制码$C$包含$11\dots1$，则$C^{\perp}$仅具有偶数权重。
:::

::: exercise exr:macw-lean {level=2 lean=true}
在带 Mathlib 的 Lean 4 中，设$\psi$是有限域$F$上取值于$\mathbb{C}$的加法特征，且$\psi \ne 0$。用`AddChar.sum_eq_zero_iff_ne_zero`证明$\sum_x \psi(x) = 0$。
:::

::: exercise exr:macw-mds-length {level=3}
设$C$是$\mathbb{F}_q$上的线性 MDS 码，长度为$n$，维数为$k$，其中$2 \le k \le n$。由$A_{d+1}$的公式证明$d \le q$，即$n \le q + k - 1$。对偶码给出什么？
:::

::: exercise exr:macw-constant-weight {level=3}
设$C \ne \{0\}$是$\mathbb{F}_q$上长度为$n \ge 2$的线性码，其中所有非零码字的权重都等于$w$。假设$C^{\perp}$的最小距离至少为 3。用幂矩证明$|C| = (q - 1)n + 1$。$C^{\perp}$是什么码？
:::

::: exercise exr:macw-ternary {level=3}
设$C$是$\mathbb{F}_3$上长度为$n$的自对偶码。它的权重都能被 3 整除，且$n$能被 4 整除。Gleason 还证明了：当$m = \lfloor n/12 \rfloor$时，有$W_C = \sum_{j=0}^{m} c_j \psi^{n/4-3j} \eta^j$，其中$\psi = x^4 + 8xy^3$，$\eta = y^3 (x^3 - y^3)^3$。证明$d \le 3 \lfloor n/12 \rfloor + 3$。第三章哪个码取等号？
:::

::: exercise exr:macw-half {level=3}
设$q = 2$，$d \ge 1$，$n = 2d$。证明$\beta = 1 + K_1 + \frac{1}{d} K_2$等于$\frac{2}{d} (X - d)(X - 2d)$。由此推出$A_2(2d, d) \le 4d$。举出一个在$d = 4$时取等号的码。
:::

::: exercise exr:macw-golay-punctured {level=3}
1. 证明$\mathcal{G}_{23}^{\perp}$由满足$(x, 0) \in \mathcal{G}_{24}$的$x$组成。利用$\mathcal{G}_{23}$具有$d = 7$这一事实，求它的权重分布。
2. 证明$\mathcal{G}_{23}$由这些字及其补字组成。求它的权重分布。
3. 用类似的方法求$\mathcal{G}_{11}^{\perp}$和$\mathcal{G}_{11}$的权重分布。
:::

::: exercise exr:macw-lloyd {level=3}
设$C \ne \mathbb{F}_q^n$是定义在$\mathbb{F}_q$上的完美线性码，其半径为$t$。

1. 证明：对每个非零的$v \in C^{\perp}$，都有$L_t(\operatorname{wt}(v)) = 0$。对$\chi(v \cdot w)$在所有$w \in \mathbb{F}_q^n$上求和。
2. 推出$C^{\perp}$至多有$t$个不同的非零权重。证明不存在$[90, 78, 5]$二元码。
:::

::: exercise exr:macw-compute {level=3 compute=true}
用精确分数，对$d \in \{4, 6, 8\}$和$d \le n \le 24$求解$A_2(n, d)$的线性规划，并检查每个证书。把结果与@fig:cbd-opening中$n \le 9$的结果比较，也与 Brouwer 表@brouwer2026中的上界比较。对哪些$(n, d)$，整数部分等于最佳上界？
:::

::: exercise exr:macw-paper {level=4 source=macwilliams1963}
设$C$为一个$[n, k]_q$码，其权重分布为$(A_i)$和$(A'_i)$，分别对应$C$和$C^{\perp}$。

1. 设$T$是$r$个位置的集合。设$C_T$是$C$中在$T$上全为 0 的码字集合，$D_T$是$C^{\perp}$中在$T$外全为 0 的字集合。证明$\dim C_T = k - r + \dim D_T$。
2. 不用特征，推出当$0 \le r \le n$时
$$ \sum_{i=0}^{n} \binom{n - i}{r} A_i = q^{k-r} \sum_{i=0}^{n} \binom{n - i}{n - r} A'_i . $$ {#eq:macw-paper}
3. 由这些方程推出@thm:macw-identity。然后找出论文的主要定理，并把它的记号翻译成我们的记号。
:::
