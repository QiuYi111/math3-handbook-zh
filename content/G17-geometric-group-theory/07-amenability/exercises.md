---
title: 练习
---

::: exercise exr:amen-cube {level=1}
设$F$是满足$0 \leq p, q, r < n$的点$(p, q, r) \in \mathbb{Z}^3$构成的立方体。计算常用六个生成元对应的$|\partial F| / |F|$。
:::

::: exercise exr:amen-product {level=1}
证明$F_2 \times \mathbb{Z}$不可均质，尽管它有一个正规子群$\mathbb{Z}$是可均质的。
:::

::: exercise exr:amen-tree-balls {level=1}
计算$F_2$中球$F = B(r)$的$|\partial F| / |F|$，并求$r \to \infty$时的极限。
:::

::: exercise exr:amen-squares {level=1}
证明$\mathbb{Z}$上每一个不变的有限可加测度给平方数集$Q = \{ 0, 1, 4, 9, \dots \}$赋予测度$0$。
:::

::: exercise exr:amen-two-normal {level=2}
设$M$和$N$是$G$的可均质正规子群。证明$MN$是可均质的。
:::

::: exercise exr:amen-return-integers {level=2}
设$S = \{ 1, -1 \}$在$\mathbb{Z}$中。证明经过$2n$步后回到$0$的概率$p_{2n}(1)$满足$\sqrt{\pi n} \, p_{2n}(1) \to 1$。$\|A\|$是多少？
:::

::: exercise exr:amen-sl2 {level=2}
证明$SL(2, \mathbb{Z})$不可均质，先用@ex:hypg-sanov。然后给出一个不用自由群的证明。把不变测度移到向量$(1, 0)$的轨道上，并使用平面中的两个集合$|x| > |y|$和$|x| < |y|$。
:::

::: exercise exr:amen-finite-normal {level=2}
设$N$是$G$的有限正规子群。证明$G$可均质当且仅当$G/N$可均质。不要假设$G$是有限生成的。
:::

::: exercise exr:amen-solvable-sets {level=3}
把$BS(1, 2)$的元素写成映射$u \mapsto 2^ku + d$，其中$k \in \mathbb{Z}$、$d \in \mathbb{Z}[\frac12]$。生成元是$a \colon u \mapsto u + 1$和$t \colon u \mapsto 2u$以及它们的逆元。找出满足$|\partial F_n| / |F_n| \leq \frac4n$的有限集$F_n$，并精确计算比值。
:::

::: exercise exr:amen-compact {level=3}
可均质群$G$通过同胚作用在非空紧度量空间$X$上。证明在$X$上存在一个 Borel 概率测度$\nu$，使得对所有$g \in G$和所有 Borel 集$E$都有$\nu(gE) = \nu(E)$。证明$F_2$在无限简约词空间（左乘并约简）上的作用不保持任何概率测度。
:::

::: exercise exr:amen-four-pieces {level=3}
证明一个悖论性分解至少包含四块。证明一个具有恰好四块的群包含一个秩为$2$的自由群。
:::

::: exercise exr:amen-chou {level=4 source=chou1980}
设$G$是一个有限生成的初等可约群，其中每个元素的阶都是有限的。证明$G$是有限的。由此推得格里戈里奇克群$\mathfrak{G}$是可约的，但不是初等可约的。
:::

::: exercise exr:amen-ball-norms {level=2 compute=true}
计算$\lambda_R$关于@prop:amen-finite-bounds的值，$R \leq 10$取$x^{\pm 1}, y^{\pm 1}$和$F_2$时的值（海森堡群）。证明对$F_2$，只用$|x|$的函数就够了，所以一个有$R + 1$行的矩阵会给出$\lambda_R$。这些数趋近$\|A\|$的速度有多快？
:::

::: exercise exr:amen-lean-gap {level=2 lean=true}
对$F_2$，不等式@eq:amen-cheeger的第一部分断言$\frac18 \leq 1 - \frac{\sqrt3}{2}$。在 Lean 中证明这一点。
:::

## 谈一谈

1. 用硬币解释为什么平面格点中的大正方形是“贫的”，而树是“富的”。
2. 一位朋友说，指数增长的群不可能可均质，因为它的球有很大的边界。错在哪里？
