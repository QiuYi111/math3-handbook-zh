---
title: 第二与第三同构定理
---

由第一个同构定理可以再推出两个同构。它们比较的是和的商与商的商。两者都来自找一个核与像都合适的映射。

## 第二个同构定理

::: theorem thm:quo-second-isomorphism (第二个同构定理)
设$U$和$W$是$V$的子空间。则$u + (U \cap W) \mapsto u + W$是同构。
$$ U / (U \cap W) \cong (U + W) / W . $$ {#eq:quo-second-iso}
:::

::: proof
设 $T \colon U \to (U + W)/W$把 $u$映到 $u + W$。它是线性的，因为它是 $U + W$限制在 $U$上的商映射。它是满射：陪集 $(u + w) + W$等于 $u + W$，因为 $w$属于 $W$。它的核是 $U$中满足 $u \in W$的 $u$构成的集合，即 $U \cap W$。现在应用 @thm:quo-first-isomorphism。
:::

::: lean thm:quo-second-isomorphism
:::

这个定理说：把 $U$加到 $W$上，所增加的维数等于 $U$在 $W$之外的那部分。在有限维时，@thm:quo-dimension把 @eq:quo-second-iso化为
$$ \dim U - \dim (U \cap W) = \dim (U + W) - \dim W , $$
这就是 A1 中的维数公式（@thm:dimension-of-sum）。@fig:quo-diamond画出了这四个空间，以及定理所匹配的两个商空间。

::: figure fig:quo-diamond {fig=a2-quo-diamond width=0.8}
第二同构定理的四个子空间，每条边都通向更大的空间。第一种颜色的两条边对应同构的商空间，$U/(U \cap W) \cong (U + W)/W$。交换 $U$与 $W$，另外两条边也有同样的结论。
:::

::: example ex:quo-two-planes (空间中的两个平面)
设 $U$和 $W$是 $\mathbb{R}^3$中过 0 的两个不同平面。它们交于一条直线 $L = U \cap W$，且 $U + W = \mathbb{R}^3$。定理说 $U/L \cong \mathbb{R}^3/W$。两边都是直线：$L$在 $U$中的陪集，是 $U$中平行于 $L$的直线；而 $W$的陪集，是平行于 $W$的平面。$U$中每条平行于 $L$的直线，恰好位于一个平行于 $W$的平面内。
:::

## 第三个同构定理

::: theorem thm:quo-third-isomorphism (第三同构定理)
设 $U \subseteq W$是 $V$的子空间。则 $W/U$是 $V/U$的子空间，且 $(v + U) + W/U \mapsto v + W$是同构。
$$ (V/U) / (W/U) \cong V/W . $$ {#eq:quo-third-iso}
:::

::: proof
由$W/U$中形如$w + U$的陪集组成的集合，其中$w$在$W$中，在$V/U$的运算下封闭，因此是子空间。令$T \colon V/U \to V/W$把$v + U$送到$v + W$。由@thm:quo-universal作用于商映射$V \to V/W$，它是良定义的；这个商映射在$U$上为零，因为$U \subseteq W$。它是满射。它的核是$v + U$组成的集合，其中$v$在$W$中，即$W/U$。现在应用@thm:quo-first-isomorphism。
:::

::: lean thm:quo-third-isomorphism
:::

用话说：先对 $U$取商，再对 $W$的像取商，等同于直接对 $W$取商。@fig:quo-third-isomorphism画出了这三个映射。

::: figure fig:quo-third-isomorphism {fig=a2-quo-third-isomorphism width=0.8}
第三同构定理。从 $V$出发的两个商映射，以及核为 $W/U$的映射 $V/U \to V/W$，构成一个交换三角：先经 $q_U$再沿右侧下行，等同于 $q_W$。
:::

## 商空间的子空间

@thm:quo-third-isomorphism的证明用到了：每个介于 $U$与 $V$之间的子空间 $W$，都给出 $V/U$的一个子空间 $W/U$。$V/U$的每个子空间都是这种形式。

::: theorem thm:quo-correspondence (商空间的子空间)
设$U$是$V$的子空间，商映射为$q \colon V \to V/U$。映射$W \mapsto W/U = q(W)$和$S \mapsto q^{-1}(S)$是$W$（即$V$中包含$U$的子空间）与$S$（即$V/U$的子空间）之间的互逆双射。它们保持包含关系。
:::

::: proof
原像 $q^{-1}(S)$是子空间，因为 $q$是线性的。它包含 $U = q^{-1}(0)$。由于 $q$是满射，$q(q^{-1}(S)) = S$。若 $W$包含 $U$，则 $q^{-1}(q(W))$是所有满足 $v$的 $v + U = w + U$的集合，其中 $w$在 $W$中，即 $v \in w + U \subseteq W$。所以 $q^{-1}(q(W)) = W$。两个映射都保持包含关系，像和原像都是如此。
:::

::: lean thm:quo-correspondence
:::

所以 $V/U$的子空间，与 $V$中位于 $U$之上的那部分子空间一一对应。例如，给定一条直线 $L$，$\mathbb{R}^3/L$中的直线对应 $\mathbb{R}^3$中包含 $L$的平面。

::: check chk:quo-more-isomorphisms
1. 在$\mathbb{R}^4$中，$U$由$e_1, e_2$张成，$W$由$e_2, e_3$张成。求@eq:quo-second-iso两边的维数。
2. 当$W$是平面时，$\mathbb{R}^3$的哪些子空间对应于$\mathbb{R}^3/W$的子空间？
:::
