---
title: 本章小结
---

- 黎曼积分关于极限不封闭。单调极限（@thm:riem-limit-not-integrable）、$d_1$-柯西序列（@thm:riem-not-complete）和有界导数的极限函数（@rem:riem-volterra），都可能没有黎曼积分。
- 可数集的测度为零（@prop:riem-rationals-null，@alg:riem-rationals）。N3 中的里斯积分能对极限积分，但它不给集合以大小，且只在区间上有定义。
- 勒贝格和切分值域：$\sum y_{k-1} |E_k|$与$E_k = \{y_{k-1} \le f < y_k\}$（@def:riem-lebesgue-sum，@alg:riem-lebesgue-sum）。它们围住阶梯函数的积分（@prop:riem-slicing-step），并重新组合成薄片（@eq:riem-layer-cake）。
- 对于连续的 $f$，其集合 $\{f > t\}$ 是可数个开区间的并集（@prop:riem-level-sets-open）；对于极限情况，它们可能达到 $\mathbb{Q} \cap [0, 1]$（@eq:riem-union-of-slices）的恶劣程度。
- 一条长度应在区间上延伸，具有平移不变性，并且可数可加（@def:riem-translation-invariant）。这些规则使得可数集的长度为零，且长度在递增并集上连续（@prop:riem-wish-consequences）。
- 一个维塔利集（@def:riem-vitali-set）表明，不存在一个长度能同时满足所有子集的三条规则（@thm:riem-vitali）。
- 如同自由群（@def:riem-paradoxical）以及巴拿赫与塔斯基构造的球体（$\mathbb{R}^3$）（@thm:riem-banach-tarski），悖论集合没有有限可加的不变大小（@prop:riem-paradox-no-measure，@cor:riem-no-volume-on-all-sets）。
- 体积仅测量$\sigma$-代数中的集合，其主要部分以勒贝格微分定理（@rem:riem-milestone）结束。
