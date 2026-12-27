---
title: 练习
---

::: exercise exr:asm-eight {level=1}
扩展汉明码 $[8, 4, 4]$ 有 14 个权重为 4 的码字。证明这些码字的支撑集构成一个 $3$-$(8, 4, 1)$ 设计，不要使用本章的定理。
:::

::: exercise exr:asm-lambda-two {level=1}
计算 $S(3, 4, 8)$ 的 $\lambda_2$、$\lambda_1$ 和 $b$。有多少个区组不包含给定的两个点？
:::

::: exercise exr:asm-eleven {level=1}
求 $S(4, 5, 11)$ 的区组数：先用 @thm:asm-lambda-s 计算，再通过 $S(5, 6, 12)$ 中过某一固定点的区组来求。
:::

::: exercise exr:asm-recursion {level=2}
给定一个 $t$-$(v, k, \lambda)$ 设计和一个 $s$ 元子集 $S$，其中 $s < t$。数一数满足 $p \notin S$ 且 $S$ 和 $p$ 都在块 $B$ 中的点与块组成的对 $(p, B)$ 的个数。证明 $(k - s) \lambda_s = (v - s) \lambda_{s+1}$，并用归纳法推出 @thm:asm-lambda-s。
:::

::: exercise exr:asm-quadruples {level=2}
设 $v \ge 4$。证明：只有当 $v$ 除以 6 的余数为 2 或 4 时，$S(3, 4, v)$ 才可能存在。对哪些 $v$，@ex:asm-hamming-family 能给出这样的设计？
:::

::: exercise exr:asm-symmetric {level=2}
一个满足 $2 \le k < v$ 的 $2$-$(v, k, \lambda)$ 设计恰好有 $b = v$ 个区组。证明任意两个不同的区组恰好相交于 $\lambda$ 个点。先证明 $\lambda_1 = k$，再计算 $M^{\mathsf T} M = M^{-1} (M M^{\mathsf T}) M$。
:::

::: exercise exr:asm-affine {level=2}
设 $m \ge 2$，且 $0 \le r \le m$。证明：当 $A$ 可逆时，$\mathbb{F}_2^m$ 上的映射 $x \mapsto Ax + a$ 把 $\operatorname{RM}(r, m)$ 映到自身。证明这些映射可以把任意三个点组成的集合映到任意另一个这样的集合。$\operatorname{RM}(r, m)$ 的码字给出哪些设计？
:::

::: exercise exr:asm-lean {level=2 lean=true}
在 Lean 4 和 Mathlib 中，设 `blocks` 是有限类型上点的集合的有限集的 `Finset`。用 `Finset.sum_comm` 证明：所有区组的大小之和，等于对所有点 $x$ 求包含该点的区组数并求和（每个点记为 $x$）。
:::

::: exercise exr:asm-one-weight {level=3}
设 $C$ 为二元 $[n, k, d]$ 码，其中 $d \ge 2$，并设 $t = d - 1$。假设 $C^{\perp}$ 恰好有一个非零权重 $w_1 \le n - t$。直接用 @thm:macw-krawtchouk 证明：每个 $t$ 元子集恰好位于
$$ \lambda = n - t - 2w_1 + \frac{2w_1}{2^{n-t-k}} $$ {#eq:asm-one-weight}
……个权重为 $d$ 的码字的支撑集之中。对 $[7, 4, 3]$ 码和 $[8, 4, 4]$ 码验证这一点。
:::

::: exercise exr:asm-forty-eight {level=3}
长度为 48 的扩展二次剩余码是一个自对偶 $[48, 24, 12]$ 码，其非零权重为 $12, 16, \dots, 36, 48$，且有 17296 个权重为 12 的码字。证明这些码字构成一个 $5$-$(48, 12, 8)$ 设计。计算它的参数 $\lambda_0, \dots, \lambda_4$。
:::

::: exercise exr:asm-hexads {level=3}
不用 @thm:asm-assmus-mattson，证明 $\mathcal{G}_{12}$ 中权重为 6 的码字的支撑集构成一个 $S(5, 6, 12)$。证明两个权重为 6 且支撑集有五个公共位置的码字互为倍数，然后进行计数。
:::

::: exercise exr:asm-split {level=3}
设 $D$ 为 $\mathcal{G}_{24}$ 的一个十二元组。证明八元组与 $D$ 公共位置的个数只能是 2、4 或 6，并且大小为 6 的集合 $O \cap D$ 构成 $D$ 上的一个 $S(5, 6, 12)$。每种情况各有多少个八元组？
:::

::: exercise exr:asm-seven-unique {level=3}
证明任意两个斯坦纳系统 $S(2, 3, 7)$ 都同构。从过同一个点的三个区组开始。
:::

::: exercise exr:asm-plane-code {level=3}
假设存在一个阶为10的射影平面，设$C$是其直线所张成的长度为111的二进制码。

1. 设 $c \in C$。证明：若 $\operatorname{wt}(c)$为偶数，则每条直线与 $\operatorname{supp}(c)$共有偶数个公共点；若 $\operatorname{wt}(c)$为奇数，则共有奇数个公共点。
2. 证明$C$的最小距离为11，且权为11的码字是直线。
:::

::: exercise exr:asm-compute {level=3 compute=true}
列出 $\mathcal{G}_{24}$ 的 759 个八元组，并验证 42504 个五元位置集合中的每一个都恰好包含在一个八元组中。然后找出最大的 $t$，使十二元组构成一个 $t$-设计。
:::

::: exercise exr:asm-paper {level=4 source=assmusmattson1969}
设 $C$ 为自对偶 $[24, 12, 9]_3$ 码。它的所有码字权重都能被 3 整除。

1. 证明重量为9、12和15的字的支撑集构成5-设计。
2. 由麦克威廉斯恒等式求出$C$的重量分布，并证明这些设计的$\lambda = 6$、$576$和$8580$。
3. 找出论文中给出此类设计的定理。把它的假设和证明翻译成我们的记号，再与@thm:asm-assmus-mattson比较。
:::
