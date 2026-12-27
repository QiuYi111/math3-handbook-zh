---
title: 移位与截断
---

## 移位

::: definition def:chcx-shift (复形的移位)
设$C$为复形，$n \in \mathbb{Z}$。复形$C$的**移位**$n$是复形$C[n]$，其中
$$ C[n]^i = C^{i+n}, \qquad d_{C[n]} = (-1)^n d_C . $$ {#eq:chcx-shift}
对态射$f\colon A \to B$，态射$f[n]\colon A[n] \to B[n]$在次数$i$处为$f^{i+n}$，不带符号。
:::

::: lean def:chcx-shift
:::

所以$C[1]$是$C$向左移动一位，微分变号，如@fig:chcx-shift所示。位于次数$0$的对象$M$变为$M[n]$，在次数$-n$处有$M$。变号不改变核与像，所以
$$ H^i(C[n]) = H^{i+n}(C), \qquad H^i(f[n]) = H^{i+n}(f) . $$
平移是$\mathsf{Ch}(\mathcal{A})$的一个自同构，具有$C[n][m] = C[n+m]$。若$f - g = ds + sd$，则$f[n] - g[n]$是$d_{B[n]}s' + s'd_{A[n]}$，具有$s' = (-1)^n s$。因此，平移也是$\mathsf{K}(\mathcal{A})$的一个自同构。

::: figure fig:chcx-shift {fig=a10-chcx-shift width=0.95}
复形及其移位。项$C^i$在$C[1]$中位于次数$i - 1$，并且每个微分都改变了符号。
:::

不带符号的话，会得到一个复形$C'$，它通过次数$i$处的$(-1)^i$同构于$C[1]$。符号仍然是正确的选择。它来自@sec:chcx-hom-tensor的符号规则。而且在第 2 章中，复形$A[1]$是态射$A \to B$的锥的商，其微分是$-d_A$。

## 截断

我们在次数$n$处切一个复形，并希望保留其一侧的上同调。所以切口处的项必须改变。

::: definition def:chcx-truncation (截断) {lean="none: Mathlib has no the truncations of a complex"}
设$C$是阿贝尔范畴中的复形，$n \in \mathbb{Z}$。复形$C$在$n$处的**截断**有两种形式：
$$ \tau^{\le n} C\colon \ \cdots \to C^{n-2} \to C^{n-1} \to Z^n(C) \to 0 \to \cdots $$
$$ \tau^{\ge n} C\colon \ \cdots \to 0 \to C^n/B^n(C) \to C^{n+1} \to C^{n+2} \to \cdots $$
:::

存在标准态射 $\tau^{\le n}C \to C \to \tau^{\ge n}C$。第一个在 $H^i$ 上、当 $i \leq n$ 时是同构，当 $i > n$ 时其值满足 $H^i(\tau^{\le n}C) = 0$。第二个在 $H^i$ 上、当 $i \geq n$ 时是同构，当 $i < n$ 时其值满足 $H^i(\tau^{\ge n}C) = 0$。@fig:chcx-truncation 展示了这两者。

::: figure fig:chcx-truncation {fig=a10-chcx-truncation width=0.95}
一个复形及其在 $n = 1$ 处的截断。彩色点标出上同调可能非零的次数。在 $\tau^{\le 1}C$ 中，最后一项是 $Z^1$；在 $\tau^{\ge 1}C$ 中，第一项是 $C^1/B^1$。两者都保留 $H^1$。
:::

::: proposition prop:chcx-truncation (截断与商) {lean="none: the statement uses the truncations of a complex, which Mathlib does not have"}
设 $C$ 是阿贝尔范畴中的一个复形。

1. 序列 $0 \to \tau^{\le n}C \to C \to C/\tau^{\le n}C \to 0$ 是正合的，标准态射 $C/\tau^{\le n}C \to \tau^{\ge n+1}C$ 是拟同构。
2. 如果$f$和$g$同伦，那么$\tau^{\le n}f$和$\tau^{\le n}g$也同伦，$\tau^{\ge n}f$和$\tau^{\ge n}g$也同伦。
3. 若对每个 $i \neq n$ 都有 $H^i(C) = 0$，则 $H^n(C)[-n] \leftarrow \tau^{\le n}C \to C$ 是拟同构。
:::

::: proof
对于第1部分，商 $Q = C/\tau^{\le n}C$ 为
$$ \cdots \to 0 \to C^n/Z^n(C) \to C^{n+1} \to C^{n+2} \to \cdots . $$
它的第一个微分是单射，且这个微分的像是 $B^{n+1}(C)$。到 $\tau^{\ge n+1}C$ 的态射在次数 $n+1$ 上是商映射 $C^{n+1} \to C^{n+1}/B^{n+1}(C)$，在更高次数上是恒等映射。因此 $H^n(Q) = 0$，并且在次数为 $i \geq n + 1$ 时，两个复形的上同调都是 $H^i(C)$。

对于第2部分，设 $f - g = ds + sd$。在次数为 $i \leq n$ 时，各 $s^i$ 的取值落在次数为 $i - 1 \leq n - 1$ 的部分，而截断在这些次数上保留完整的项。因此它们构成截断态射之间的同伦。关于 $\tau^{\ge n}$ 的结论由对偶得到。

第3部分的包含是一个准同构，因为上述$n$的上同调是$0$。另一个态射是度数为$n$的商映射$Z^n(C) \to H^n(C)$。
:::

*粗暴截断*不顾结构地截断：$\sigma^{\ge n}C$ 在次数 $i \geq n$ 上取项 $C^i$，在次数 $i < n$ 上取 $0$；$\sigma^{\le n}C$ 在次数 $i \leq n$ 上取项 $C^i$。有正合序列 $0 \to \sigma^{\ge n+1}C \to C \to \sigma^{\le n}C \to 0$。它们在任何加法范畴中都成立，但会在切口处产生上同调：$H^n(\sigma^{\ge n}C) = Z^n(C)$。它们也不作用于 $\mathsf{K}(\mathcal{A})$。复形 $\mathbb{Z} \xrightarrow{1} \mathbb{Z}$ 在次数 $0$ 和 $1$ 上可缩，而它的 $\sigma^{\ge 1}$ 是 $\mathbb{Z}[-1]$，后者不可缩。

::: check chk:chcx-shift
1. 链复形按 $C^i = C_{-i}$ 来读。它的哪一项位于 $C[1]$ 的链次数 $n$？
2. 计算复形 $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ 在次数 $0$ 和 $1$ 上的 $\tau^{\le 0}$ 与 $\tau^{\ge 0}$。
3. 计算 @eq:chcx-periodic 的复形的 $\tau^{\le n}$。它在次数 $n$ 上的上同调是什么？
:::
