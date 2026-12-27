---
title: étalé 空间
---

本节将预层的茎粘合成一个在 $X$ 上的空间。它的连续截面构成一个层；每个层都可以由这样的空间得到，这种空间在每点附近都像底空间。

## 芽作为点

::: definition def:shv-etale (Étalé 空间)
设 $F$ 是 $X$ 上的预层。它的**étalé 空间** $\operatorname{Et}(F)$ 是各茎 $F_x$（$x \in X$）的不交并，带有把 $F_x$ 映到 $x$ 的映射 $\pi \colon \operatorname{Et}(F) \to X$。它的拓扑以如下集合组成的族为基：对开集 $U$ 和截面 $s \in F(U)$，集合 $\{ [s]_x : x \in U \}$。
:::

::: lean def:shv-etale
:::

这些集合构成一个基。若芽 $g$ 属于由 $s \in F(U)$ 和 $t \in F(V)$ 给出的集合，则 $g = [s]_x = [t]_x$，因此 $s$ 和 $t$ 在 $x$ 附近的开集 $W$ 上一致。由 $s|_W$ 组成的集合包含 $g$，并且包含于这两个集合中。每个截面 $s \in F(U)$ 给出映射 $\hat{s} \colon U \to \operatorname{Et}(F)$，$x \mapsto [s]_x$，满足 $\pi \circ \hat{s} = 1_U$。它是连续的，因为由 $t \in F(V)$ 给出的集合的原像，就是使 $s$ 和 $t$ 有相同芽的点集，而由 @eq:shv-germ 可知这个集合是开的。

映射 $\pi$ 是连续的，并且是一个*局部同胚*：每个芽都有一个开邻域，即由某个 $s \in F(U)$ 给出的集合，使得 $\pi$ 把它双射地映到开集 $U$ 上。由于 $\pi$ 也把基本开集映为开集，这个双射是同胚，其逆映射为 $\hat{s}$。

## 层与局部同胚

设 $p \colon E \to X$ 是局部同胚。由 @prop:shv-continuous，截面 $\Gamma(-, p)$ 构成一个层。étalé 空间给出反向构造，这两个构造在层上互为逆。

::: theorem thm:shv-etale-equivalence (层与局部同胚对应) {lean="none: Mathlib has the étalé space as a type but no topology on it, no proof that the projection is a local homeomorphism and no equivalence between sheaves and local homeomorphisms"}
设 $X$ 是一个空间。

1. 设 $F$ 是 $X$ 上的预层。映射 $s \mapsto \hat{s}$ 构成态射 $F \to \Gamma(-, \pi)$，它是同构当且仅当 $F$ 是层。
2. 给定局部同胚$p \colon E \to X$，把$e \in E$映到经过$e$的局部截面在$p(e)$处的芽的映射，是$X$上的同胚$E \to \operatorname{Et}(\Gamma(-, p))$。

因此，$\mathsf{Sh}(X)$等价于局部同胚$E \to X$构成的范畴，其中态射是$X$上的连续映射。
:::

::: proof
对于 1，$\widehat{s|_V} = \hat{s}|_V$，所以这些映射构成到层的态射。若它是同构，则$F$是层。设$F$是层。由@prop:shv-germs-equal，具有相同芽的截面相等，所以$s \mapsto \hat{s}$是单射。设$\sigma \colon U \to \operatorname{Et}(F)$是连续截面，且$x \in U$。则对某个$s \in F(V)$有$\sigma(x) = [s]_x$，而$x$是$W_x = \sigma^{-1}(\text{set of } s) \cap V$的邻域，且在其上$\sigma = \hat{s}$。由@prop:shv-germs-equal，这些局部截面在重叠处一致，所以它们粘合成$t \in F(U)$，满足$\hat{t} = \sigma$。

对于 2，每个$e \in E$都有开邻域$V$，使得$p$把它同胚地映到开集$U$上，并且$(p|_V)^{-1}$是经过$e$的截面。经过$e$的两个截面在其相交的开集上一致，因此这个芽与截面的选取无关。满足$s(x) = e$的$U$上的截面$s$把$x$附近的一个小开集映到$V$中，并在其上等于$(p|_V)^{-1}$。因此，每个芽恰好来自$E$中的一个点。基本开集对应的是$s(U)$这些集合，它们在$E$中是开的。这两个构造都是函子性的，第 1 和第 2 部分给出了等价关系所需的自然同构。
:::

该定理的要点是：层是一个在 $X$ 上方的空间 $\operatorname{Et}(F)$，其局部形状与 $X$ 相同。它在 $U$ 上的截面就是 $\pi$ 在 $U$ 上的连续截面。

## 常值层与局部常值层

设 $A$ 是一个集合。常值预层 $P_A$ 的茎全都是 $A$，且 $a \in P_A(U)$ 在每个 $x \in U$ 处的芽就是 $a$。因此 $\operatorname{Et}(P_A) = X \times A$，其基本开集是 $U \times \{a\}$，即 $A$ 上离散拓扑的积拓扑。

::: definition def:shv-constant (常值层与局部常值层)
设 $A$ 是一个集合。**常值层** $\underline{A}$ 在 $X$ 上定义；它在 $U$ 上的截面是局部常值函数 $U \to A$，即关于 $A$ 上离散拓扑的连续映射。若每个点都有一个开邻域 $U$，使得 $F$ 在 $U$ 的开子集上的限制同构于某个常值层，则称层 $F$ 为**局部常值层**。
:::

::: lean def:shv-constant
:::

取 $A$ 为离散的，则 $\underline{A} = C(-, A)$，所以由 @prop:shv-continuous 可知它是层。当 $U$ 有互为开集的连通分支 $U_1, \dots, U_n$ 时，局部常值函数就是在每个分支上各取一个值，且 $\underline{A}(U) \cong A^n$。@fig:shv-etale 画出了 $\underline{\{0, 1\}}$ 在 $\mathbb{R}$ 上的 étalé 空间。

::: figure fig:shv-etale {fig=f6-shv-etale width=0.95}
取值为 $\{0, 1\}$ 的常值层在 $\mathbb{R}$ 上的 étalé 空间。左图：étalé 空间 是 $\mathbb{R}$ 的两个副本，分别位于高度 $0$ 和 $1$，并投影到 $\mathbb{R}$。在 $U = (0, 1) \cup (2, 3)$ 上的截面要在两个区间上各选一个副本，所以共有 $2^2 = 4$ 个截面，图中画出了其中一个。右图：在连通集 $U = (0, 3)$ 上，截面不能从一个副本跳到另一个副本，因为这种跳跃不连续。因此共有 $2$ 个截面，即两个副本。
:::

::: example ex:shv-etale (三个 étalé 空间)
1. *覆盖。* 对于 $p \colon \mathbb{R} \to S^1$、$p(t) = (\cos 2 \pi t, \sin 2 \pi t)$，每个开弧 $A \ne S^1$ 的原像是若干不交开区间的并，每个区间都同胚地映到 $A$ 上。因此 $p$ 是局部同胚，由 @thm:shv-etale-equivalence 可知它的 étalé 空间仍是 $\mathbb{R}$。它的截面层 $F$ 满足：对每个开弧 $A \ne S^1$ 和 $F(S^1) = \varnothing$，有 $F(A) \cong \mathbb{Z}$，如 @fig:shv-covering 所示。因此 $F$ 是局部常值的；但因为它 $\underline{\mathbb{Z}}(S^1) = \mathbb{Z}$，所以它不是常值层。
2. *连续函数。* 层 $C$（定义在 $\mathbb{R}$ 上）的 étalé 空间不是豪斯多夫空间。$0$ 和 $\max(0, x)$ 在 $0$ 处的芽不同，但围绕它们任取一对基本开集，这两个开集都在 $0$ 附近、满足 $x < 0$ 的点上方相交。
3. *跨度空间。* 在跨度空间上，取值 $\{0, 1\}$ 的常值预层 $P$ 的 étalé 空间 $\operatorname{Et}(P)$ 有 $6$ 个点，每个点上方有两个。它在 $\{a, b\}$ 上的连续截面就是那些 $4$ 对，如 @fig:shv-equalizer 所示。
:::

::: figure fig:shv-covering {fig=f6-shv-covering width=0.95}
螺旋线 $p \colon \mathbb{R} \to S^1$，$t \mapsto (\cos 2 \pi t, \sin 2 \pi t)$ 的截面层。左图：圆上方的螺旋线，以及圆上的一段弧 $A$，其中画出了 $A$ 的三个提升。右图：圆在点 $(1, 0)$ 处剪开，角度 $\theta$ 如 $[0, 2 \pi)$ 所示。在避开 $(1, 0)$ 的弧上，截面是满足 $n \in \mathbb{Z}$ 的函数 $s_n(\theta) = \theta / (2 \pi) + n$。因此对每个开弧 $A \ne S^1$，有 $F(A) \cong \mathbb{Z}$。沿一个截面绕圆一周会让 $n$ 增加 $1$，所以 $F(S^1) = \varnothing$。
:::

::: check chk:shv-etale
1. $\underline{\{0, 1\}}$在$(0, 1) \cup (1, 2) \cup (3, 4)$上有多少个分段？
2. 映射$\mathbb{R} \to \mathbb{R}$、$t \mapsto t^2$是局部同胚吗？那么映射$\mathbb{R} \setminus \{0\} \to \mathbb{R}$、$t \mapsto t^2$呢？
3. 为什么对每个预层$F$，$\pi \colon \operatorname{Et}(F) \to X$都是开的？
:::
