---
title: 练习
---

::: exercise exr:exc-disc-pair {level=1}
设 $n \ge 1$。写出配对 $(D^n, S^{n-1})$ 的约化长正合序列，并用它求出所有 $k$ 对应的 $H_k(D^n, S^{n-1})$。用 @prop:exc-good-pair-quotient 和 $D^n / S^{n-1} \cong S^n$ 验证结果。
:::

::: exercise exr:exc-wedge-mv {level=1}
设 $X = S^1 \vee S^1$，楔点为 $x_0$。设 $U$ 为第一个圆周与第二个圆周上围绕 $x_0$ 的一段开弧之并，设 $V$ 为第二个圆周与第一个圆周上的一段开弧之并。求 $U$、$V$ 和 $U \cap V$ 的同伦型，并用 @thm:exc-mayer-vietoris 计算 $H_n(X)$。与 @eq:exc-wedge 比较。
:::

::: exercise exr:exc-euler-sphere {level=1}
由 @thm:exc-spheres 计算欧拉示性数 $\sum_k (-1)^k b_k(S^n)$。$(n + 1)$-单纯形的边界是一个单纯复形，其拓扑空间同胚于 $S^n$。数出各维度的单纯形个数，并验证这些个数的交错和给出同一个数。
:::

::: exercise exr:exc-pair-point {level=1}
设 $A = \{ 1, -1 \} \subseteq S^1$。用该对的序列计算所有 $n$ 对应的 $H_n(S^1, A)$。再由商空间 $S^1 / A$ 和 @prop:exc-good-pair-quotient 求出这些群。
:::

::: exercise exr:exc-lean-exact {level=1 lean=true}
在 Lean 中证明序列 $\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2$（先乘以 $2$，再模 $2$ 约化）在中间项处正合。在 Mathlib 中，`Function.Exact f g` 指出 `f` 的像是 `g` 的核，形式为 `∀ y, g y = 0 ↔ y ∈ Set.range f`。

```lean
import Mathlib.Algebra.Exact.Basic
import Mathlib.Data.ZMod.Basic

example : Function.Exact (fun n : ℤ => 2 * n) (fun n : ℤ => (n : ZMod 2)) := by
  sorry
```

引理 `ZMod.intCast_zmod_eq_zero_iff_dvd` 把模 $2$ 约化转化为整除性。
:::

::: exercise exr:exc-punctured-space {level=2}
设 $n \ge 2$，设 $X$ 为 $\mathbb{R}^n$ 去掉 $k \ge 1$ 个点。证明 $\tilde{H}_{n-1}(X) \cong \mathbb{Z}^k$，且其余约化同调群为 $0$。（对 $k$ 用归纳法，并取一个包含其中一点的开半空间。）$n = 1$ 时会有什么变化？
:::

::: exercise exr:exc-knot-complement {level=2}
设 $C \subseteq S^3$ 是嵌入的圆周。用 @prop:exc-complements 求 $S^3 \setminus C$ 的同调群。因此，平凡结的补集与三叶结的补集具有相同的同调群。由 @prop:svk-trefoil 证明它们的基本群不同构，并验证这两个群的阿贝尔化都是 $\mathbb{Z}$，正如 @thm:shom-hurewicz 所要求的那样。
:::

::: exercise exr:exc-four-lemma {level=2}
考虑具有正合行的图 @eq:exc-five-rows。

1. 假设 $f_2$ 和 $f_4$ 是满射，$f_5$ 是单射。证明 $f_3$ 是满射。
2. 假设 $f_2$ 和 $f_4$ 是单射，$f_1$ 是满射。证明 $f_3$ 是单射。
3. 行 $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ 与行 $0 \to \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ 的首尾项同构，但其间项不同构。为什么 @prop:exc-five-lemma 不适用？
:::

::: exercise exr:exc-disc-local {level=2}
对闭圆盘，计算点 $x$ 在 $|x| < 1$ 时的局部同调群 $H_k(D^n, D^n - x)$，以及满足 $|x| = 1$ 的点的局部同调群。由此推出：$D^n$ 到自身的同胚把 $S^{n-1}$ 映到 $S^{n-1}$ 上，且 $D^n$ 不同胚于 $\mathbb{R}^n$。
:::

::: exercise exr:exc-rp2-mv {level=2}
把 $\mathbb{R}P^2$ 写成一个开莫比乌斯带 $U$ 与一个开圆盘 $V$ 的并，其中 $U \cap V$ 是一个开圆环。用 @thm:exc-mayer-vietoris 计算 $H_n(\mathbb{R}P^2)$，并与 @eq:exc-two-cell 比较。
:::

::: exercise exr:exc-subdivide-compute {level=2 compute=true}
使用 Go 程序包 `mayervietoris` 中的函数 `Subdivide` 和 `Betti`。将四面体的边界、有 $7$ 个顶点的环面以及有 $6$ 个顶点的射影平面各细分两次。列出各层中各维度的单纯形个数和贝蒂数。验证 @alg:exc-subdivide 的面数和欧拉示性数。
:::

::: exercise exr:exc-mv-compute {level=2 compute=true}
使用 Go 程序包 `mayervietoris` 中的函数 `Sequence`。把有 $6$ 个顶点的射影平面分成一个顶点的星形以及不经过该顶点的三角形构成的闭集。报告三部分的数目 $b_n$ 和秩 $\varphi_n$，并验证 @eq:exc-mv-ranks。解释为什么有理贝蒂数看不出 $H_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$。
:::

::: exercise exr:exc-natural {level=3}
证明 @thm:exc-long-exact 的第2部分。先证明 $\beta_*$ 和 $\gamma_*$ 与 $i_*$ 和 $j_*$ 可交换。然后沿构造 @eq:exc-connecting 在两行中追踪一个元素，并证明第二行中的选择不会改变这个类。
:::

::: exercise exr:exc-mv-from-excision {level=3}
设 $A, B \subseteq X$ 的内部覆盖 $X$。仅用割补，不用小链，证明 @thm:exc-mayer-vietoris 的第1部分。考虑从对 $(B, A \cap B)$ 的序列到对 $(X, A)$ 的序列的映射。由 @thm:exc-excision，每隔一个的映射是同构。证明这样的长正合序列映射会给出形如 @thm:exc-mayer-vietoris 的长正合序列。
:::

::: exercise exr:exc-brouwer-variant {level=3}
1. 设 $Y \subseteq \mathbb{R}^n$ 是紧的、凸的，且有一个内点。证明每个映射 $Y \to Y$ 都有不动点。
2. 设$g \colon D^n \to \mathbb{R}^n$在$g(x) = x$上连续，且在$x \in S^{n-1}$上可积。证明存在$x$，使得$g(x) = 0$成立。
3. 证明当把 $g(x) = x$ 换成 $g(x) \cdot x > 0$ 时，在所有 $x \in S^{n-1}$ 上，第2部分仍然成立。
:::

::: exercise exr:exc-boundary-maps {level=3}
设 $M$ 是一个有边界的 $n$-流形，其边界点集为 $\partial M$。

1. 证明 $\partial M$ 在 $M$ 中是闭集，并且它是一个没有边界点的 $(n-1)$-流形。
2. 设 $f \colon M \to N$ 是带边流形之间的同胚。证明 $f$ 限制到 $\partial M \to \partial N$ 上是同胚。
3. 证明闭圆环 $S^1 \times [0, 1]$ 与闭莫比乌斯带不同胚。比较它们的边界。
:::

::: exercise exr:exc-brouwer-domain {level=4 source=brouwer1912}
布劳威尔对带边流形陈述了区域不变性。设 $M$ 和 $N$ 是无边界的 $n$-流形，$f \colon M \to N$ 连续且为单射。

1. 证明 $f$ 是开的，因此它是到 $N$ 的一个开子集上的同胚。
2. 设 $M$ 是紧的且非空的，$N$ 是连通的。证明 $f$ 是满射。
3. 由此推出 $S^n$ 不能嵌入 $\mathbb{R}^n$，并且当 $m < n$ 时，没有 $n$-流形能嵌入 $m$-流形。
:::

::: exercise exr:exc-eilenberg-steenrod {level=4 source=eilenbergsteenrod1952}
埃伦贝格-斯廷罗德意义下的同调理论对每个对给出群 $h_n(X, A)$，对每个对的映射给出同态 $f_*$，并具有函子性，以及一个自然映射 $\partial \colon h_n(X, A) \to h_{n-1}(A, \varnothing)$。公理如下：同伦的对映射诱导相同的映射；每个对的序列都正合；割补成立，如 @thm:exc-excision 中所述；并且当 $n \ne 0$ 时，$h_n(\text{point}) = 0$。

1. 仅用这些公理，用 $G = h_0(\text{point})$ 表示 $h_n(D^k, S^{k-1})$ 和 $h_n(S^k)$。
2. 证明这些公理对由两个开帽覆盖的球面给出 Mayer-Vietoris 序列。（使用 @exr:exc-mv-from-excision。）
3. 设 $X$ 是有限的 Delta 复形。证明 $h_n(X^k, X^{k-1})$ 是 $h_n(D^k, S^{k-1})$ 的直和，每个 $k$-单纯形对应一个直和项。沿用 @thm:shom-simplicial-singular 的证明的第一步，并验证它只用了公理。
:::
