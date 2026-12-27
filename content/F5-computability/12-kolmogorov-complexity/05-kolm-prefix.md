---
title: 前缀复杂度
---

程序$p$（$U$的）和它的扩展$p0$都可能停机，所以$U$的程序不能看作抛硬币的结果。前缀机解决了这个问题。

## 前缀机与克劳夫不等式

字符串集$S$是*无前缀的*，如果$S$中没有一个成员是另一个成员的真前缀。@sec:kolm-descriptions的码$\hat{s}$构成一个无前缀集。

::: definition def:kolm-prefix-free (前缀机)
**前缀自由机** 是其定义域为前缀自由的机器。对于这样的机器 $M$ 记 $K_M(x) = \min \{ |p| : M(p) = x \}$。
:::

::: lean def:kolm-prefix-free
:::

除$\{ \varepsilon \}$外的前缀自由集就是 D12 意义下的前缀码。D12 中的 Kraft 不等式（@prop:grd-kraft）约束它的有限部分，而该不等式也适用于无限集。

::: proposition prop:kolm-kraft (Kraft不等式) {lean="none: the proof is long and is left to a later pass"}
如果$S$是前缀自由字符串集，则$\sum_{p \in S} 2^{-|p|} \le 1$。
:::

::: proof
设$F \subseteq S$有限，且$\ell = \max_{p \in F} |p|$。每个$p \in F$恰好是$2^{\ell - |p|}$个长度为$\ell$的字符串的前缀；对不同的$p$，这些集合互不相交，因为$F$是前缀自由的。长度为$\ell$的字符串有$2^\ell$个，所以$\sum_{p \in F} 2^{\ell - |p|} \le 2^\ell$。对$S$的求和是其有限子集上和的上确界。
:::

@fig:kolm-kraft把$e = 0, \dots, 6$的码$\hat{e}$画成二叉树的叶子。深度为$\ell$的叶子占据它下方测度为$2^{-\ell}$的区间，而前缀自由集的叶子占据互不相交的区间。所有码$\hat{e}$合起来的测度为$\sum_{k \ge 0} 2^k \cdot 2^{-(2k + 1)} = 1$。

::: figure fig:kolm-kraft {fig=f5-kolm-kraft width=0.9}
$e = 0, \dots, 6$的码$\hat{e}$画成二叉树的叶子：$0$、$100$、$101$、$11000$、$11001$、$11010$、$11011$。每个叶子下方是区间$[0, 1)$，其测度为$2^{-|\hat{e}|}$。七个测度之和为$7/8$，而$e \ge 7$的码填满区间$111$。
:::

## 前缀复杂度

一个通用的前缀自由机器还差一步，因为程序 $e$ 的定义域可能不是前缀自由的。对每个 $e$，令 $M'_e$ 是这样的机器：在输入 $p$ 时，它用交错方式（@alg:halt-dovetail）同时运行 $M_e$ 在所有字符串上的计算，直到看到 $p$ 停机。如果直到看到 $p$ 停机为止，没有任何字符串是 $p$ 的前缀，也没有任何字符串以 $p$ 为前缀，那么 $M'_e$ 输出 $M_e(p)$；否则它永远运行下去。$M'_e$ 的定义域是前缀自由的，并且当 $M_e$ 是前缀自由的时候，$M'_e = M_e$ 也是前缀自由的。令 $V(\hat{e} \, p) = M'_e(p)$。那么 $V$ 是一个前缀自由机器，因为要让 $\hat{e} \, p$ 成为 $\hat{e'} \, p'$ 的前缀，必须有 $e = e'$，且 $p$ 必须是 $p'$ 的前缀。

$x$ 的**前缀自由复杂度**是 $K(x) = K_V(x)$。字母 $K$ 也被用来表示停机集，但自变量 $x$ 能区分两者。@thm:kolm-invariance 的证明给出：对每个前缀自由机器 $M = M_e$，都有 $K(x) \le K_M(x) + |\hat{e}|$。由于 $V$ 是机器，所以 $C(x) \le K(x) + c$。由克拉夫特不等式，$\sum_x 2^{-K(x)} \le 1$；而 $\sum_x 2^{-C(x)}$ 发散，因为由 @prop:kolm-upper，有 $C(\mathrm{str}(n)) \le \log_2(n + 1) + c$。

## 停机概率

::: definition def:kolm-omega (停机概率)
设 $M$ 是前缀自由机器，令 $\Omega_M = \sum_{p \in \mathrm{dom}\, M} 2^{-|p|}$。**柴廷的 $\Omega$** 是 $\Omega = \Omega_V$。
:::

::: lean def:kolm-omega
:::

逐位地把公平抛硬币的结果作为程序输入给 $M$，只有在它需要新的一位时才继续抛硬币。由于定义域是前缀自由的，会停止的那些运行对应互不相交的事件，$\Omega_M$ 是 $M$ 停机的概率。所以 $\Omega_M$ 是 $M$ 的*停机概率*，并且由 @prop:kolm-kraft，有 $0 \le \Omega_M \le 1$。

对 $p$ 中满足 $|p| < s$ 的那些程序 $2^{-|p|}$ 求和，但只计入 $M$ 在 $s$ 步之内停机的程序，所得之和记作 $\Omega_{M, s}$。这些有理数可以由 $s$ 算出，它们不会减小，极限是 $\Omega_M$。所以 $\Omega_M$ 是从下方逼近的，就像在 @prop:kolm-from-above 中，$C$ 是从上方逼近的一样。对于 $H$，下面的算法以另一种方式排列各阶段，但有同样的性质。实数 $\alpha$ 称为*可计算的*，如果有一个程序能对输入 $n$，算出有理数 $q_n$，且满足 $|\alpha - q_n| \le 2^{-n}$。对于 $\Omega$，从下方的逼近永远给不出这样的误差界。

::: theorem thm:kolm-omega-halting ($\Omega$决定停止) {lean="none: the statement uses a universal prefix-free machine, which this library has not stated yet"}
设 $M$ 是这样的前缀自由机器：它的定义域不可判定。

1. 如果有理数 $r$ 满足 $\Omega_M - 2^{-n} \le r < \Omega_M$，那么一个知道 $r$ 的程序，对每个满足 $|p| \le n$ 的 $p$，都能判断 $M$ 在 $p$ 上是否停机。
2. $\Omega_M$ 不可计算。特别地，它是无理数。
3. 有了 $\Omega_M$ 的二进制展开的前 $n$ 位，程序就能对每个满足 $|p| \le n$ 的 $p$，判断 $M$ 是否在 $p$ 上停机。
:::

::: proof
1. 对 $s = 0, 1, \dots$ 逐个计算 $\Omega_{M, s}$，直到出现 $\Omega_{M, s} > r$。这迟早会发生，因为极限大于 $r$。令 $|p| \le n$。那么 $M$ 在 $p$ 上停机，当且仅当 $p$ 被计入 $\Omega_{M, s}$。如果 $M$ 在某个没有被计入的 $p$ 上停机，那么 $\Omega_M \ge \Omega_{M, s} + 2^{-|p|} > r + 2^{-n} \ge \Omega_M$。
2. 假设 $q_n$ 如可计算实数的定义那样。那么 $r = q_{n + 2} - 2^{-n - 1}$ 介于 $\Omega_M - 2^{-n}$ 和 $\Omega_M - 2^{-n - 2}$ 之间，并且取 $n = |p|$ 时，用第1部分就能判断 $M$ 在 $p$ 上是否停机。这样 $M$ 的定义域就是可判定的。每个有理数都可计算，所以 $\Omega_M$ 是无理数。
3. 设 $a$ 是前 $n$ 位构成的二进制小数 $0.\omega_1 \dots \omega_n$。那么 $a \le \Omega_M \le a + 2^{-n}$，且两个不等号都是严格的，因为 $\Omega_M$ 是无理数。取 $r = a$，应用第1部分。
:::

由 s-m-n 定理（@thm:halt-smn），存在一个处处可计算的 $g$，使得 $M_{g(e)}$ 在空串上运行 $\varphi_e(e)$，而在其他字符串上没有输出。于是 $M'_{g(e)} = M_{g(e)}$，所以 $V$ 在 $\widehat{g(e)}$ 上停机，当且仅当 $e \in K$ 成立（@def:halt-halting-set）。因此 $V$ 的定义域不可判定（@thm:halt-halting），并且 @thm:kolm-omega-halting 适用于 $\Omega$。柴廷证明了：存在常数 $c$，使得对所有 $n$，都有 $K(\omega_1 \dots \omega_n) \ge n - c$ [@chaitin1975]。Martin-Löf 用有效检验定义了随机序列 [@martinlof1966]，Schnorr 和 Levin 证明，这些正是具有上述性质的序列 [@li2019]。我们不加证明地陈述这些结果。Levin 独立发现了前缀自由复杂度 [@levin1974]。

## $\Omega$ 的增长过程

$\Omega$ 本身是无法计算的，但一个小的前缀自由机器能展示它的近似值。设 $H$ 是满足 $H(\hat{e}) = \mathrm{str}(\varphi_e(0))$ 的机器，它不在其他任何程序上停机。它的定义域是所有满足 $\varphi_e(0) \downarrow$ 的码 $\hat{e}$ 构成的前缀自由集合，而这个集合由 @thm:rice-rice 可知是不可判定的。每个码 $\hat{e}$ 的权重为 $2^{-(2 |\mathrm{str}(e)| + 1)}$。在 Go 中，`RunH` 就是 $H$，而 `OmegaStages` 计算下面这些和。

::: algorithm alg:kolm-omega ($\Omega_H$ 的下方逼近)
输入：最后一个阶段 $S$。

1. 对每个 $e < S$，在输入 $0$ 上运行 $P_e$ $S$ 步。如果它在 $t$ 步后停机，那么 $\hat{e}$ 就在第 $\max(e + 1, t)$ 阶段加入。
2. 对 $s = 0, \dots, S$，设 $\Omega_{H, s}$ 为到第 $s$ 阶段为止已经加入的那些 $e$ 所对应的 $2^{-(2 |\mathrm{str}(e)| + 1)}$ 的精确和。
:::

空程序 $P_0$ 立即停机，所以 $\Omega_{H, 1} = 1/2$。接着有 $\Omega_{H, 4} = 25/32$、$\Omega_{H, 64} = 8017/8192$ 和 $\Omega_{H, 1024} = 2078365/2097152 \approx 0.991042$。在第 $1024$ 阶段，$e < 1024$ 中有 $153$ 个程序在 $1024$ 步内还没有停机。@fig:kolm-omega 显示了各个阶段。每个 $\Omega_{H, s}$ 都是下界，但没有哪个阶段能说明总和还要上升多远。

::: figure fig:kolm-omega {fig=f5-kolm-omega width=1.0}
$\Omega_{H, s}$ 的下近似值，来自 `OmegaStages`，在对数尺度上画出 $s = 1, \dots, 1024$。每当程序 $P_e$ 停机时，它们就以 $2^{-(2 |\mathrm{str}(e)| + 1)}$ 的幅度跳跃上升，并且 $\Omega_{H, 1024} \approx 0.991042$。
:::

::: check chk:kolm-prefix
1. $\{ 0, 10, 110, 111 \}$ 是前缀自由集吗？请在克拉夫特不等式中计算它的和。
2. 为什么 $U$ 的定义域不是前缀自由的？
3. 在 @thm:kolm-omega-halting 的第3部分中，哪里用到了 $\Omega_M$ 是无理数这一点？
:::
