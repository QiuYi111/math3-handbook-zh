---
title: 三个模型
---

本章定理所需的是球面$\mathbb{P}^1$、平面$\mathbb{C}$和单位圆盘$\mathbb{D}$这些曲面。本节说明它们彼此不同，并给出证明的思路。

## 模型及其自同构

::: proposition prop:unfm-models (三个模型) {lean="none: Mathlib has no complex structure on the Riemann sphere, so the statements about it and part 3 are missing, and Lean does not show that the Cayley map is onto the disc"}
1. $\mathbb{P}^1$、$\mathbb{C}$和$\mathbb{D}$都是单连通的（@def:fgrp-simply-connected），且它们中没有两个是双全纯等价的。
2. 上半平面$H = \{ \operatorname{Im} z > 0 \}$通过$z \mapsto \frac{z - i}{z + i}$与$\mathbb{D}$双全纯等价。
3. $\mathbb{P}^1$的每个自同构都有不动点。$\mathbb{C}$的无不动点自同构是平移$z \mapsto z + b$，其中$b \neq 0$。
:::

::: proof
1. 由@prop:fgrp-sphere，球面$S^2$是单连通的。集合$\mathbb{C}$和$\mathbb{D}$是凸集，所以是单连通的。只有$\mathbb{P}^1$是紧的。全纯映射$\mathbb{C} \to \mathbb{D}$是有界整函数，所以由刘维尔定理（@thm:cif-liouville）知它是常数的，因而不是双全纯的。
2. $|z - i| < |z + i|$成立当且仅当$z$到$i$的距离比到$-i$的距离小，即当$\operatorname{Im} z > 0$成立时。其逆映射为$w \mapsto i \frac{1 + w}{1 - w}$。
3. 我们使用@thm:rsurf-automorphisms。$\mathbb{P}^1$的自同构是莫比乌斯变换$\frac{az + b}{cz + d}$。若$c = 0$，它固定$\infty$。若$c \neq 0$，则方程$c z^2 + (d - a) z - b = 0$在$\mathbb{C}$中有根，且该根是不动点。$\mathbb{C}$的自同构是$az + b$，其中$a \neq 0$。若$a \neq 1$，它固定$\frac{b}{1 - a}$。
:::

平面与圆盘同胚，例如通过从$\mathbb{C}$到$\mathbb{D}$的映射$z \mapsto z/(1 + |z|)$。所以拓扑不能区分它们，但复结构可以。圆盘上有非常数的有界全纯函数，而平面上没有。自同构也显示出同样的差别。$\mathbb{P}^1$、$\mathbb{C}$和$H$的自同构分别由$3$个复数、$2$个复数和$3$个实数给出。

## 证明的思路

设$X$为一个单连通的黎曼曲面。我们希望得到从$X$到$\mathbb{P}^1$的一个单射全纯映射。根据黎曼映射定理（@thm:rmt-riemann-mapping），我们知道$\mathbb{C}$中的单连通区域，因此这样的映射问题得以解决。

寻找一个到圆盘的映射$f$，它在一点$p$处满足$f(p) = 0$，且没有其他零点。那么$G = - \log |f|$在$X \setminus \{ p \}$上是正的调和函数，并在$p$处有对数极点。从物理上说，当$X$的边界保持在势$0$时，$G$就是$p$处点电荷的势。在满足$p = 0$的$\mathbb{D}$上，它是$- \log |z|$。所以我们先寻找$G$，然后由$G$求出$f$。

这仅在$G$存在时成立。在$\mathbb{P}^1$上不存在，因为紧致曲面上具有一个对数奇点的调和函数将没有对应的电荷。在$\mathbb{C}$上也不存在。圆盘$|z| < R$的势为$\log(R/|z|)$，当$R \to \infty$趋于无穷时，它趋于$\infty$。第9.4节给出了证明。在这些情形下，我们使用另一个函数——第4.6节中的偶极函数，其奇点类似$1/z$，从而直接得到映射到$\mathbb{P}^1$的结果。

要找到$G$，需要求解定义在曲面上的边值问题。我们不假设在$X$上存在任何全纯函数。佩龙的想法是将调和函数构造为一些容易写出的函数的上包络。第9.2节和第9.3节对此进行了说明。

::: check chk:unfm-models
1. 找出将带状区域$\{ 0 < \operatorname{Im} z < \pi \}$双全纯映射到$\mathbb{D}$的映射。
2. 证明$\mathbb{C} \setminus \{ 0 \}$与$\mathbb{D} \setminus \{ 0 \}$不共形。
3. 找出$H$的一个在$H$中没有不动点的自同构，以及一个恰有一个不动点的自同构。
:::
