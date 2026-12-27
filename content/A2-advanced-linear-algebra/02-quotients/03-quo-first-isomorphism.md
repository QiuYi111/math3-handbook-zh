---
title: 第一个同构定理
---

一个在$W$上为零的线性映射无法区分$W$的一个陪集中的两个向量。因此，它给出一个作用于$V/W$的映射。本节将这一结论精确化，并利用它证明每一个像都是商空间。

## 从商空间出发的映射

::: theorem thm:quo-universal (从商空间出发的映射)
设$W$是$V$的一个子空间，设$T \colon V \to U$是满足$W \subseteq \ker T$的线性映射。则存在唯一一个线性映射$\bar{T} \colon V/W \to U$，满足$\bar{T} \circ q = T$，即对每个$v$∈$V$，有$\bar{T}(v + W) = T(v)$。
:::

::: proof
定义$\bar{T}(v + W) = T(v)$。这与代表元的选择无关：若$v + W = v' + W$，则$v - v'$属于$W$，所以$T(v) - T(v') = T(v - v') = 0$。这正是@prop:well-defined-quotient-map中的论证。映射$\bar{T}$是线性的，因为$\bar{T}((u + W) + (v + W)) = \bar{T}((u + v) + W) = T(u + v) = T(u) + T(v)$，对数乘也是如此。这样的映射只有一个，因为$\bar{T} \circ q = T$确定了它在每个陪集$q(v)$上的值，而$q$是满射。
:::

::: lean thm:quo-universal
:::

称$T$通过$V/W$分解：映射$T$是先作商映射$q$，再作$\bar{T}$。条件$W \subseteq \ker T$不能去掉。若对$W$中某个$w$有$T(w) \neq 0$，那么$0 + W = w + W$需要同时取$T(0) = 0$和$T(w)$两个值。

从$V/W$出发的每一个线性映射都是这样产生的。如果$S \colon V/W \to U$是线性的，那么$T = S \circ q$是线性的且在$W$上为零，且$\bar{T} = S$。因此，线性映射$V/W \to U$与在$W$上为零的线性映射$V \to U$相匹配。

## 第一个同构定理

::: theorem thm:quo-first-isomorphism (第一同构定理)
设$T \colon V \to U$为线性映射，则$\bar{T}(v + \ker T) = T(v)$是同构
$$ V / \ker T \cong \operatorname{im} T . $$ {#eq:quo-first-iso}
:::

::: proof
将@thm:quo-universal与$W = \ker T$结合应用，并将$\bar{T}$视为映射到$\operatorname{im} T$的映射。该映射是满射，因为每个$T(v)$都是$\bar{T}(v + \ker T)$。它是一一对应的：若$\bar{T}(v + \ker T) = 0$，则$T(v) = 0$，所以$v$属于$\ker T$，且$v + \ker T$是零陪集。
:::

::: lean thm:quo-first-isomorphism
:::

$\ker T$的陪集就是$T$的纤维：$v + \ker T$是所有满足$T(x) = T(v)$的$x$的集合，由@thm:solution-structure得出。因此该定理说明，将每个纤维收缩为一个点，就得到像的副本。@fig:quo-first-isomorphism展示了从$\mathbb{R}^2$到$\mathbb{R}$的$T(x, y) = x + y$的情况。

::: figure fig:quo-first-isomorphism {fig=a2-quo-first-isomorphism width=0.95}
映射$T(x, y) = x + y$。左图：它的纤维是直线$x + y = c$，即$\ker T$的陪集。右图：每个纤维映到$\mathbb{R}$中的同一点$c$。映射$\bar{T}$把每条直线映到它所对应的点，并且是同构$\mathbb{R}^2/\ker T \cong \mathbb{R}$。
:::

当$V$是有限维时，由@thm:quo-dimension和@eq:quo-first-iso得$\dim V - \dim \ker T = \dim \operatorname{im} T$。这是A1（@thm:rank-nullity-maps）的秩-零度定理，此处给出了一个新证明。这个新证明说明了该定理为何成立：像空间就是把$V$中的核压缩掉后得到的空间，而压缩一个子空间恰好消去它的维数。

::: example ex:quo-polynomials-at-point (模一个在某点为零的多项式)
设 $V = \mathbb{R}[x]$，且设 $T \colon V \to \mathbb{R}$将 $p$映到 $p(2)$。映射 $T$是线性的，且是满射；它的核 $W$是所有满足 $p(2) = 0$的多项式构成的集合。由 @thm:quo-first-isomorphism得 $V/W \cong \mathbb{R}$。两个多项式属于同一个陪集，当且仅当它们在 2 处取值相同。这里 $V$和 $W$都是无限维的，所以不能用 @thm:quo-dimension求 $\dim V/W$，但同构给出了它：$\dim V/W = 1$。
:::

::: example ex:quo-matrices-trace (模迹为零的矩阵)
迹 $\operatorname{tr} \colon M_n(F) \to F$是线性的，且是满射。它的核是迹为 0 的矩阵构成的空间 $W$。因此 $M_n(F)/W \cong F$，而两个矩阵属于同一个陪集，当且仅当它们的迹相同。由 @thm:quo-dimension得 $\dim W = n^2 - 1$。
:::

::: pitfall pit:quo-not-a-subspace-of-v (商空间不是子空间)
空间 $V/W$不是 $V$的子空间。它的元素是 $V$的子集，而不是 $V$中的向量。$W$在 $V$中的补空间 $C$通过 $c \mapsto c + W$与 $V/W$同构，但补空间有很多个，$W$并不选定其中任何一个。商空间不需要选择；这就是后面几章使用商空间的原因。
:::

::: check chk:quo-first-isomorphism
1. 设 $T \colon \mathbb{R}^3 \to \mathbb{R}^2$为 $T(x, y, z) = (x + y, y + z)$。描述 $\ker T$的陪集，并给出 @thm:quo-first-isomorphism的同构。
2. 当 $W$是 $x$轴时，$T(x, y) = x$在 $\mathbb{R}^2$上是否通过 $\mathbb{R}^2 / W$分解？当 $W$是 $y$轴时呢？
:::
