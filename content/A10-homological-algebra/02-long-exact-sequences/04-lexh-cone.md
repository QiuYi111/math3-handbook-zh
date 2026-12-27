---
title: 锥
---

## 两个复形之间的复形

一个复形可以判断态射 $f\colon A \to B$ 是否是拟同构。它是 @lem:chcx-row-cone 给出的复形 $E$。

::: definition def:lexh-cone (态射的锥)
设 $f\colon A \to B$ 是加法范畴中复形间的态射。**态射的锥** $f$ 是复形 $\operatorname{cone}(f)$，其中
$$ \operatorname{cone}(f)^i = A^{i+1} \oplus B^i, \qquad d(a, b) = (-da,\ fa + db) . $$ {#eq:lexh-cone}
它带有两个复形态射
$$ B \xrightarrow{\ \iota\ } \operatorname{cone}(f) \xrightarrow{\ \pi\ } A[1], \qquad \iota(b) = (0, b), \qquad \pi(a, b) = a . $$ {#eq:lexh-iota-pi}
:::

::: lean def:lexh-cone
:::

如第一章所述，字母 $a$ 和 $b$ 表示从对象 $X$ 出发的态射。我们有 $d^2(a, b) = (d^2a,\ -fda + dfa + d^2b) = 0$。第一个分量中的负号使这成立，它也是移位 $A[1]$ 的符号。所以 $\iota$ 和 $\pi$ 与微分交换，而 $A[1]$ 带着自己的微分出现，正如 @sec:chcx-shift 所承诺的。@fig:lexh-cone 画出了这三个箭头。

::: figure fig:lexh-cone {fig=a10-lexh-cone width=0.95}
$f$ 的锥。上行是 $A[1]$，微分为 $-d$；下行是 $B$。彩色箭头 $f$ 连接它们。由两条路径组成的正方形给出 $fda$ 和 $-fda$，因此 $d^2 = 0$。
:::

::: example ex:lexh-cones (三个锥)
1. *一个对象的映射。* 设 $u\colon M \to N$ 是阿贝尔范畴中的态射，看作次数 $0$ 中的复形态射。那么 $\operatorname{cone}(u)$ 在次数 $-1$ 和 $0$ 中是 $M \xrightarrow{u} N$。它的上同调是 $H^{-1} = \ker u$ 和 $H^0 = \operatorname{coker} u$。
2. *$\mathbb{Z}$ 上的 $6$ 倍乘法。* 锥是 $\mathbb{Z} \xrightarrow{6} \mathbb{Z}$，其中 $H^{-1} = 0$，$H^0 = \mathbb{Z}/6$。一般地，若 $C$ 是无挠群构成的复形，则 $n\colon C \to C$ 的锥的上同调就是 $C/nC$ 的上同调。@prop:lexh-ses-cone 说明了原因。
3. *恒等映射。* $\operatorname{cone}(1_A)$ 的项为 $A^{i+1} \oplus A^i$ 和 $d(a, a') = (-da,\ a + da')$。令 $h(a, a') = (a', 0)$。那么
$$ dh(a, a') + hd(a, a') = (-da',\ a') + (a + da',\ 0) = (a, a') . $$ {#eq:lexh-cone-identity}
所以对每个复形 $A$，$\operatorname{cone}(1_A)$ 都是可缩的。
:::

## 锥的序列

::: proposition prop:lexh-cone-sequence (锥的序列) {lean="none: the proof is long and is left to a later pass"}
设 $f\colon A \to B$ 是阿贝尔范畴中复形间的态射。序列
$$ 0 \to B \xrightarrow{\ \iota\ } \operatorname{cone}(f) \xrightarrow{\ \pi\ } A[1] \to 0 $$ {#eq:lexh-cone-ses}
是精确的，其连接态射$H^i(A[1]) = H^{i+1}(A) \to H^{i+1}(B)$是$H^{i+1}(f)$。因此存在一个长正合序列
$$ \cdots \to H^i(A) \xrightarrow{H^i(f)} H^i(B) \xrightarrow{H^i(\iota)} H^i(\operatorname{cone}(f)) \xrightarrow{H^i(\pi)} H^{i+1}(A) \xrightarrow{H^{i+1}(f)} H^{i+1}(B) \to \cdots . $$ {#eq:lexh-cone-long}
:::

::: proof
这个序列在每一维都正合。设 $a\colon X \to A^{i+1}$ 满足 $da = 0$。它提升为 $(a, 0)$，并且 $d(a, 0) = (0, fa) = \iota(fa)$。由 @prop:lexh-delta-formula，连接态射把 $[a]$ 送到 $[fa]$。
:::

::: corollary cor:lexh-cone-qis (锥作的判断)
阿贝尔范畴中复形的态射 $f$ 是拟同构，当且仅当 $\operatorname{cone}(f)$ 无环。
:::

::: proof
在@eq:lexh-cone-long中，所有$H^i(\operatorname{cone}(f))$都是$0$当且仅当所有$H^i(f)$是同构。
:::

::: lean cor:lexh-cone-qis
:::

这再次是 @lem:chcx-row-cone，证明更短。

::: algorithm alg:lexh-cone (锥的矩阵)
输入：两个有限秩自由模的有界复形，以及态射 $A \to B$ 的矩阵 $f^i$。输出：$\operatorname{cone}(f)$ 的微分矩阵。

1. 对于每一个$i$，使用$A^{i+1}$的基，接着使用$B^i$的基。
2. 把 $-d_A^{i+1}$ 放在从 $A^{i+1}$ 到 $A^{i+2}$ 的块中，把 $f^{i+1}$ 放在从 $A^{i+1}$ 到 $B^{i+1}$ 的块中，把 $d_B^i$ 放在从 $B^i$ 到 $B^{i+1}$ 的块中。
:::

```go file=examples/A10/lexh/cone.go region=cone
put(d, 0, 0, -1, a.D(i+1))
put(d, a.Dim(i+2), 0, 1, f(i+1))
put(d, a.Dim(i+2), a.Dim(i+1), 1, b.D(i))
```

## 可缩的锥

::: theorem thm:lexh-cone-contractible (可缩的锥) {lean="none: the proof is long and is left to a later pass"}
加法范畴中复形的态射 $f\colon A \to B$ 是同伦等价，当且仅当 $\operatorname{cone}(f)$ 可缩。
:::

::: proof
设 $h$ 是同伦，满足 $dh + hd = 1$，作用于 $\operatorname{cone}(f)$ 上。它有四个分量：
$$ h(a, b) = (pa + gb,\ ta + qb) $$
用$p\colon A^{i+1} \to A^i$、$g\colon B^i \to A^i$、$t\colon A^{i+1} \to B^{i-1}$和$q\colon B^i \to B^{i-1}$，对每一个$i$进行计算。
$$ \begin{aligned} dh(a, b) &= \bigl(-dpa - dgb,\ fpa + fgb + dta + dqb\bigr), \\ hd(a, b) &= \bigl(-pda + gfa + gdb,\ -tda + qfa + qdb\bigr) . \end{aligned} $$ {#eq:lexh-contraction}
和是 $(a, b)$。比较第一分量中含 $b$ 的项：有 $gd = dg$，所以 $g\colon B \to A$ 是复形态射。第一分量中含 $a$ 的项给出 $gf - 1 = dp + pd$。第二分量中含 $b$ 的项给出 $1 - fg = dq + qd$。所以 $g$ 是 $f$ 在 $\mathsf{K}(\mathcal{A})$ 中的逆。

反之，设 $g$ 是复形态射，满足 $gf - 1 = dp + pd$ 和 $1 - fg = dq + qd$。令 $h_0(a, b) = (pa + gb,\ qb)$。这是 $h$ 取 $t = 0$，并且 @eq:lexh-contraction 给出
$$ dh_0 + h_0d = 1 + N, \qquad N(a, b) = \bigl(0,\ (fp + qf)a\bigr) . $$
这里 $N^2 = 0$。另外，$dh_0 + h_0d$ 与 $d$ 交换，因为 $d(dh_0 + h_0d) = dh_0d = (dh_0 + h_0d)d$。所以 $N$ 与 $d$ 交换。令 $h = h_0(1 - N)$。那么
$$ dh + hd = (dh_0 + h_0d)(1 - N) = (1 + N)(1 - N) = 1 . $$
所以$\operatorname{cone}(f)$是合同的。
:::

需要加入 $N$ 的修正，因为两个同伦 $p$ 和 $q$ 是分别选取的。所以可缩的锥对应同伦等价，无环的锥对应拟同构。

::: check chk:lexh-cone
1. 设$A$是阿贝尔范畴中的一个复形。$0\colon A \to 0$的锥是什么？$0\colon 0 \to A$的锥是什么？
2. 设 $P$ 在次数 $-1$ 和 $0$ 上为 $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$，准同构为 $f\colon P \to \mathbb{Z}/2$。记 $\operatorname{cone}(f)$。它是否无环？是否可缩？
3. $d(a, b) = (da,\ fa + db)$ 出了什么问题？
:::
