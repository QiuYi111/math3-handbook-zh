---
title: 练习
---

::: exercise exr:ldec-weight {level=1}
设$k = 4$。求$x^3 y^2$的$(1, k - 1)$-加权次数。哪些单项式的加权次数为 3？
:::

::: exercise exr:ldec-count-six {level=1}
设 $k = 3$。统计加权次数不超过 6 的单项式个数，并与 @eq:ldec-count中的估计值比较。
:::

::: exercise exr:ldec-johnson-sixteen {level=1}
计算$n - \sqrt{n(k - 1)}$在$\operatorname{RS}_q[16, 2]$处的值。然后计算$J_{16}(15/16)$。哪一个允许的最大半径$e$更大，在$q = 16$时？
:::

::: exercise exr:ldec-count-lower {level=2}
设 $k \ge 2$ 和 $D \ge 0$。证明对任意整数 $m \ge 0$，有 $N_k(D) \ge (m + 1)(D + 1) - (k - 1)m(m + 1)/2$。对于哪些 $m$ 成立等式？
:::

::: exercise exr:ldec-welch {level=2}
设$1 < k \le n$和$t = \lfloor (n - k)/2 \rfloor$。设$\deg f < k$，且假设$f(\alpha_i) \ne y_i$对至多$t$个索引$i$成立。设$(E, N)$是@eq:bwd-welch的解。由@prop:ldec-divides推导出$N = fE$。
:::

::: exercise exr:ldec-product {level=2}
设 $P, Q \in F[x, y]$ 非零，其在 $(a, b)$ 处的重数分别为 $r$ 和 $s$。证明 $PQ$ 在该处的重数为 $r + s$。
:::

::: exercise exr:ldec-range-better {level=2}
证明 $J_q(\delta) \ge \delta/2 + \delta^2/(8\theta)$ 对于 $0 \le \delta \le \theta$。
:::

::: exercise exr:ldec-tree {level=2}
手动运行 @alg:ldec-roth-ruckenstein 在 $k = 2$ 上 $Q = (y - 1 - x)(y - 1 - 2x)(y - 3)$ 除以 $\mathbb{F}_5$。每个 $s$ 有多少次调用？
:::

::: exercise exr:ldec-unfold {level=2}
一个折叠里德-所罗门码的参数为$n$、$k$和$m$，在它的$n/m$个字母中有$e$个错误。说明当$e/(n/m) < 1 - \sqrt{(k - 1)/n}$且$k \ge 2$时，@alg:ldec-gs如何找到消息。
:::

::: exercise exr:ldec-lean {level=2 lean=true}
在 Lean 4 的 Mathlib 中，设 $p \ne 0$是定义在域上的多项式，设 $a$是$r$重根。证明$(x - a)^r$整除$p$，依据`Polynomial.le_rootMultiplicity_iff`。Mathlib 将多项式 0 的根的重数设为 0。那么对于$p = 0$，哪一个等价方向是错误的？
:::

::: exercise exr:ldec-mean {level=3}
设$c_1, \dots, c_M$为$A^n$的成对词，间距至少为$d$，且满足$1 \le d \le \theta n$。设$y \in A^n$，令$e$为$M$个距离$d(c_i, y)$的平均值。若$e < n J_q(d/n)$成立，则证明@eq:ldec-johnson的第一个不等式对该$e$成立。为何该证明无法得到界$qdn$？
:::

::: exercise exr:ldec-random-linear {level=3}
设 $0 < \rho < \theta$, $0 < \varepsilon < 1 - h_q(\rho)$, $k = \lfloor (1 - h_q(\rho) - \varepsilon)n \rfloor \ge 1$ 和 $s = \lceil 1/\varepsilon \rceil + 1$。随机选取一个矩阵 $G \in \mathbb{F}_q^{k \times n}$。证明概率至少为 $1 - q^{-\varepsilon n}$，每个半径为 $\lfloor \rho n \rfloor$ 的球中包含 $mG$ 的消息少于 $q^s$ 次 $m \in \mathbb{F}_q^k$。
:::

::: exercise exr:ldec-list-count {level=3}
设$k \ge 2$，设$t$为正整数，且$t^2 > 2n(k - 1)$。不借助任何多项式$Q$，证明次数小于$k$、与$y$在至少$t$个位置上相等的多项式至多有$2n/t$个。
:::

::: exercise exr:ldec-soft {level=3}
设 $k \ge 2$。对每一对 $(\alpha_i, \beta)$ 满足 $\beta \in \mathbb{F}_q$，给定一个整数 $m_{i\beta} \ge 0$。对所有 $i$ 和 $\beta$，$Q \ne 0$ 在 $(\alpha_i, \beta)$ 处的带权次数至多为 $D$，且重数至少为 $m_{i\beta}$。

1. 证明：若$\deg f < k$且$\sum_i m_{i, f(\alpha_i)} > D$，则$y - f(x)$整除$Q$。
2. 有多少个线性条件？哪些$m_{i\beta}$给出@thm:ldec-multiplicity？
:::

::: exercise exr:ldec-compute {level=3 compute=true}
对$(n, k) = (16, 2)$、$(32, 4)$、$(64, 4)$和$(255, 32)$，对$r = 1, \dots, 400$运行@alg:ldec-parameters。对每个出现的半径，给出最小的$r$。与$n - \sqrt{n(k - 1)}$比较。然后用种子1解码$\operatorname{RS}_{16}[16, 2]$中一个含11个错误的随机词，并打印列表。
:::

::: exercise exr:ldec-paper {level=4 source=guruswamisudan1999}
设$T \subseteq \mathbb{F}_q^2$为一组$N \ge 1$个点的集合，其中若干点可能具有相同的第一个坐标。设$k \ge 2$，且设$t$为一个正整数，满足$t^2 > N(k - 1)$。

1. 给出显式形式的$r$和$D$，并满足两个性质。首先，存在一个权重次数不超过$D$的多项式$Q \ne 0$，在$T$中的每一点处具有至少$r$重零点。其次，若$\deg f < k$成立，且函数$f$的图像包含至少$t$个$T$的点，则$y - f(x)$整除每一个这样的$Q$。
2. 证明这样的$f$少于$Nt$个。
3. 找出论文中参数的选择，并与你的选择进行比较。
:::
