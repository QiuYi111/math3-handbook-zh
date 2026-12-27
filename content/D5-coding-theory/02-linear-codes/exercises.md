---
title: 练习
---

::: exercise exr:lcod-min-distance {level=1}
一个二进制码由 $1110100$、$0111010$ 和 $0011101$ 生成。列出它的码字，并求出 $[n, k, d]$。它能检测和纠正多少个错误？哪些三个位置的集合不是信息集？
:::

::: exercise exr:lcod-repetition-dual {level=1}
设 $n \ge 2$。证明长度为 $n$ 的二元重复码的对偶码是偶权码。给出这两个码的生成矩阵和校验矩阵。码 $\{aa \dots a : a \in \mathbb{F}_q\}$ 的对偶码是什么？
:::

::: exercise exr:lcod-count-four-two {level=1}
用 @eq:lcod-count 说明共有 35 个二进制 $[4, 2]$ 码。其中有多少个包含 $1111$？有多少个包含权为 1 的字？证明其中 13 个的 $d = 2$ 成立，且没有一个的 $d = 3$ 成立。
:::

::: exercise exr:lcod-tetracode-syndrome {level=1}
证明权为 1 的 8 个词是四元码除 $C$ 外的 8 个陪集的首项。用校验矩阵 @eq:lcod-tetracode-check 解码 $(2, 0, 1, 2)$ 和 $(1, 2, 1, 0)$。
:::

::: exercise exr:lcod-min-weight {level=2}
设 $c$ 是线性码 $C$ 的一个码字。证明：对每个 $w$，与 $c$ 距离为 $w$ 的码字个数等于权为 $w$ 的码字个数。由此推出 @thm:lcod-min-weight。找出一个满足 $0 \in C$ 的非线性码，使它的最小距离不等于其最小非零权。
:::

::: exercise exr:lcod-columns {level=2}
设 $H$ 是线性码 $C \ne \{0\}$ 的校验矩阵，有 $r$ 行。由 @thm:lcod-columns 推出：$d \ge 3$ 当且仅当没有一列是另一列的倍数，且没有零列。证明此时 $n \le (q^r - 1)/(q - 1)$。
:::

::: exercise exr:lcod-double-dual {level=2}
设 $C$ 和 $D$ 是 $\mathbb{F}_q$ 上长度为 $n$ 的线性码。证明 $(C + D)^{\perp} = C^{\perp} \cap D^{\perp}$ 和 $(C \cap D)^{\perp} = C^{\perp} + D^{\perp}$。
:::

::: exercise exr:lcod-even-weights {level=2}
证明 $\mathbb{F}_3$ 上自正交码的所有权都能被 3 整除。对四元码验证这一点。在 $\mathbb{F}_5$ 上同样的证明是否成立？
:::

::: exercise exr:lcod-half-weights {level=2}
设 $C$ 是一个满足 $k \ge 1$ 的二元 $[n, k, d]$ 码。证明可能所有码字都有偶数权，也可能恰好一半码字有偶数权。证明在每个位置上，要么所有码字都是 0，要么恰好一半码字的值为 1。由此推出 $d \le n 2^{k-1}/(2^k - 1)$，并找出一个满足 $k = 3$ 时取等号的码。
:::

::: exercise exr:lcod-information-sets {level=2}
设 $C$ 是 $[n, k, d]_q$ 码。证明任意 $n - d + 1$ 个位置的集合都包含一个信息集，且存在 $n - d$ 个位置的集合不包含任何信息集。
:::

::: exercise exr:lcod-standard-array {level=2 compute=true}
设 $C$ 由 $100011$、$010101$ 和 $001110$ 生成。用 `StandardArray` 从 `examples/D5/linear` 构建它的标准阵列。用该表解码全部 64 个词，并与在码字中搜索的结果比较。有多少个词的最近码字是唯一的？
:::

::: exercise exr:lcod-lean-difference {level=2 lean=true}
在 Lean 4 和 Mathlib 中，设 $C$ 是一个 `Submodule F (Fin n → F)`。证明两个词之间的距离等于它们差的权重（`hammingDist_eq_hammingNorm`）。证明两个不同码字之间的距离等于一个非零码字的权重。
:::

::: exercise exr:lcod-syndrome-decoding {level=3}
二进制码 $C$ 的一个码字通过错误概率为 $0 < p < 1/2$ 的二进制对称信道传输。证明 $D$ 能以概率 $\sum_e p^{\operatorname{wt}(e)} (1 - p)^{n - \operatorname{wt}(e)}$ 恢复它，该概率是对所选陪集首的求和。证明没有解码器能使该概率在所有码字上的平均值更大。
:::

::: exercise exr:lcod-random-contains {level=3}
再用一个双射重新证明 @prop:lcod-random-contains：在包含 $v$ 的 $[n, k]_q$ 码与 $\mathbb{F}_q^n / \langle v \rangle$ 中维数为 $k - 1$ 的子空间之间建立双射。设 $u$ 和 $v$ 线性无关，且 $2 \le k < n$。求出 $\mathbb{P}(u, v \in C)$，并证明它小于 $\mathbb{P}(u \in C) \, \mathbb{P}(v \in C)$。
:::

::: exercise exr:lcod-self-dual-ones {level=3}
证明二元自对偶码的长度为偶数，并且包含 $11 \dots 1$。证明如果它的所有权都是 4 的倍数，则其长度能被 4 整除。
:::

::: exercise exr:lcod-hardness {level=4 source=berlekamp1978}
在三维匹配问题中，我们有三个互不相交的集合 $X$、$Y$、$Z$，每个有 $m$ 个元素，以及三元组集合 $T$，其中每个三元组属于 $X \times Y \times Z$。问题是：有没有 $m$ 个三元组，使 $3m$ 个元素各恰好出现一次？该问题是 NP 完全的 [@karp1972; @garey1979]。用它证明 @prop:lcod-hard。
:::
