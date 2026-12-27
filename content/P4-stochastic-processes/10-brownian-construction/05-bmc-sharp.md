---
title: 指数 1/2 是最优的
---

增量矩无法给出 $\frac12$ 或更高的阶。这并不是方法的缺陷。P3 的二次变分在每个区间上（无论多短）都排除了高于 $\frac12$ 的阶。

::: proposition prop:bmc-not-holder (没有高于 1/2 的阶) {lean="none: the proof needs the sums of squared increments and a Borel-Cantelli argument, a long proof that is not in Lean yet"}
设$B$为布朗运动。几乎必然地，不存在满足 $0 \le a < b$ 的区间 $[a, b]$，也不存在 $\gamma > \frac12$，使得 $B$ 的路径在 $[a, b]$ 上关于 $\gamma$ 阶霍尔德连续。
:::

::: proof
固定有理数 $0 \le a < b$，并令
$$ Q_n = \sum_{k=1}^{2^n} \big(B_{t_k} - B_{t_{k-1}}\big)^2 , \qquad t_k = a + k (b - a) 2^{-n} . $$
过程 $W_t = B_{a+t} - B_a$ 是布朗运动（@thm:brown-invariance）。$Q_n$ 是它在 $[0, b - a]$ 上沿网格大小为 $(b - a) 2^{-n}$ 的划分的平方和，而这些网格大小的和是有限的。所以 $Q_n \to b - a$ 几乎必然成立（@thm:brown-quadratic-variation）。设 $\Omega_{a,b}$ 为概率为 $1$ 的事件，在此事件上该结论成立，并令 $\Omega_0$ 为所有有理数对对应的 $\Omega_{a,b}$ 的交。它的概率为 $1$，因为这些对是可数的。

设 $\omega \in \Omega_0$，并假设路径在某个区间 $[a', b']$ 上关于阶 $\gamma > \frac12$ 霍尔德连续，常数为 $L$。在 $[a', b']$ 中选取有理数 $a < b$。那么
$$ Q_n \le 2^n \, L^2 \big((b - a) 2^{-n}\big)^{2\gamma} = L^2 (b - a)^{2\gamma} \, 2^{-n (2\gamma - 1)} \to 0 . $$
但 $Q_n \to b - a > 0$，矛盾。
:::

事件 $\Omega_0$ 是在区间、阶和常数确定之前就固定好的。这一点很重要：区间有不可数多个，为每个区间各找一个零测集证明不了什么。

@fig:bmc-quadratic 展示了这两种效应。平方和稳定在区间长度附近，尽管每个平方都趋于 $0$。一条阶为 $\gamma > \frac12$ 的路径会使平方和降到 $0$。

::: figure fig:bmc-quadratic {fig=p4-bmc-quadratic width=1.0 panels=2}
二进制网格上步长平方的和。（a）对 $[0, 1]$ 上的和 $Q_n$，五条模拟路径各有 $2^{16}$ 步，numpy 种子为 $1$ 到 $5$，图中横轴为 $n$。在 $n = 16$ 时，五条都落在 $0.991$ 与 $0.999$ 之间。（b）种子为 $1$ 的路径在网格 $n = 4$ 和 $n = 12$ 上，在 $[0, t]$ 上的和作为 $t$ 的函数。虚线为 $t$。
:::

::: example ex:bmc-orders (平方和看不到的东西)
设 $X_t = \int_0^t B_s \, ds$。其路径具有连续导数 $B$，因此在每个 $[0, T]$上是利普希茨连续的。由于同样的原因，它们具有二次变差 $0$。平方和能够察觉 $B$与更平滑过程 $X$之间的差异，但无法区分 $X$与常数。
:::

阶数恰好为 $\frac12$ 时，会发生什么？在 @fig:bmc-holder 中，$\gamma = 0.5$ 的商仍在增长。第 $n$ 层中 $2^n$ 个独立步长的最大者大小约为 $2^{-n/2} \sqrt{2 n \ln 2}$，所以 $2^{n/2} M_n$ 像 $\sqrt{n}$ 一样增长。下一个结果把这一点变成证明。

::: proposition prop:bmc-half (阶 1/2 也不行) {lean="none: the proof needs a block argument on dyadic increments, a long argument that is not in Lean yet"}
几乎必然地，$B$ 的路径在任何正长度区间上都不关于 $\frac12$ 阶霍尔德连续。
:::

::: proof
同上，只要有一个端点为有理数的区间 $[a, b]$ 就足够了，而由 @thm:brown-invariance 的平移和伸缩性，可取 $[0, 1]$。设 $L > 0$。变量 $Z_{n,k} = 2^{n/2} (B_{(k+1) 2^{-n}} - B_{k 2^{-n}})$，$0 \le k < 2^n$，是独立的，服从分布 $N(0, 1)$。令 $q = \mathbb{P}(\lvert Z_{n,k} \rvert \le L) < 1$。若路径关于阶 $\frac12$ 霍尔德连续，常数为 $L$，则对所有 $n$ 和 $k$ 有 $\lvert Z_{n,k} \rvert \le L$。对每个 $n$，其概率至多为 $q^{2^n}$，它趋于 $0$。所以它的概率为 $0$，而对 $L = 1, 2, \ldots$ 的并是零测集。
:::

这两个结果都针对整个区间，对单个时刻没有任何说明。第11章求出最大步长的确切大小，而 @exr:bmc-paley1933 表明路径在任何时刻都不具有高于 $\frac12$ 的阶。

::: check chk:bmc-sharp
1. 一条路径在 $[0, 1]$ 上关于 $\frac34$ 阶霍尔德连续。估计它在网格 $D_n$ 上步长平方的和。
2. 为什么@prop:bmc-not-holder说明几乎不存在在区间上连续可导的路径？
3. 在 @prop:bmc-half 的证明中，哪里用到了步长的独立性？
:::
