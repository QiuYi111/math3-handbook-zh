---
title: 方向集合与直线
---

本节列出三个最近的定理，未附证明。截至2026年12月24日的出版记录如下。本卷中任何证明均不使用这些定理。

## 例外方向的紧致上界

::: theorem thm:mdns-sharp-exceptional (锐利的例外界限)
设$A \subset \mathbb{R}^2$为博雷尔集，且$0 \le u \le \min(\dim_H A, 1)$。则
$$ \dim_H \{ \theta \in [0, \pi) : \dim_H p_\theta(A) < u \} \le \max(2u - \dim_H A, \, 0) . $$ {#eq:mdns-sharp-exceptional}
:::

这是 Ren 和 Wang 预印本中的一个定理 [@renwang2023]。它建立在他们关于 Furstenberg 集的定理基础之上，并采用了 Orponen 和 Shmerkin 的方法 [@orponenshmerkin2023; @orponenshmerkin2026]。一个更早的关于 $\dim_H A > 1$ 的上界是 $\max(u + 1 - \dim_H A, 0)$，该结果归因于 Peres 和 Schlag [@renwang2023]。@fig:mdns-exceptional 对这三个结果进行了比较。

::: figure fig:mdns-exceptional {fig=n20-mdns-exceptional width=0.8}
三个关于方向集合维数的上界，对应$\dim_H p_\theta(A) < u$，针对$\dim_H A = \log 4/\log 3 = 1.2619$。精确上界为$0$，误差在$u = \frac12 \dim_H A = 0.6309$以内。
:::

取 @ex:mdns-product 的 $C \times C$。对于 $u \le 0.6309$，具有 $\dim_H p_\theta < u$ 的方向集合的维数为 $0$。对于 $u = 1$，界限为 $2 - 1.2619 = 0.7381$，而 Kaufman 的界限为 $1$。

## Furstenberg 集

平面上的直线有两个参数，例如斜率和在$0$处的高度（如果直线不竖直）。因此，一个直线族的豪斯多夫维数介于$0$和$2$之间。

::: definition def:mdns-furstenberg (Furstenberg 集)
设$0 < s \le 1$，$0 < t \le 2$。若存在一个直线族$\mathcal{L}$，使得$\dim_H \mathcal{L} \ge t$，且对每个$\ell \in \mathcal{L}$都有$\dim_H(E \cap \ell) \ge s$，则称集合$E \subset \mathbb{R}^2$为一个$(s, t)$-**Furstenberg 集**。
:::

::: theorem thm:mdns-furstenberg (平面中的 Furstenberg 集)
每个$(s, t)$-Furstenberg 集$E$都满足
$$ \dim_H E \ge \min \Big( s + t, \ \frac{3s + t}{2}, \ s + 1 \Big) . $$ {#eq:mdns-furstenberg}
:::

Orponen 和 Shmerkin 证明了：存在某个$\varepsilon = \varepsilon(s, t) > 0$，使$\dim_H E \ge 2s + \varepsilon$对所有$s \in (0, 1)$和$t \in (s, 2]$成立[@orponenshmerkin2023]。他们随后证明了@eq:mdns-furstenberg对豪斯多夫维数与 packing 维数相等的族$\mathcal{L}$成立，该论文发表于 2026 年[@orponenshmerkin2026]。Ren 和 Wang 处理了所有族[@renwang2023]。他们的论文是 2023 年的预印本，第三版于 2025 年 1 月发布。

每个方向都有一条直线的情形对应$t = 1$，界为$\frac{3s + 1}{2}$。当$s = 1$时，对每个$t \ge 1$，界为$2$。因此，每个方向都包含一条直线的平面集的维数是$2$。

集合$A$中的点$(a, b)$确定直线$y = ax + b$。在$x$处，这些直线的高度$ax + b$（相差一个常数因子）是$A$的一个投影。因此，例外方向变成竖直线，而直线族与每条竖直线只交于一个小集合。

## 空间中的 Kakeya 集

若紧集$K \subset \mathbb{R}^n$在每个方向上都包含一条长度为$1$的线段，则称它为 Kakeya 集。这样的集合可以是零测集。在平面上，它们的维数为$2$，这是 Davies 的定理[@davies1971]。

::: theorem thm:mdns-kakeya (空间中的 Kakeya 集)
$\mathbb{R}^3$中的每个 Kakeya 集都具有豪斯多夫维数$3$。
:::

这是 Wang 和 Zahl 的定理[@wangzahl2025]，是 2025 年 2 月的预印本。Guth、Wang 和 Zahl 在 2026 年给出了一个更简短的证明[@guthwangzahl2026]。该定理不涵盖当$n \ge 4$时的$\mathbb{R}^n$。

::: check chk:mdns-furstenberg
1. 对于哪个$u$，@thm:mdns-sharp-exceptional中的界等于 Kaufman 的界？
2. 在@eq:mdns-furstenberg中的三个项中，哪一个对于$s = \frac12$和$t = 1$是最小的？
3. 对哪些$s$和$t$，$E = \mathbb{R}^2$是$(s, t)$-Furstenberg 集（@def:mdns-furstenberg）？是否对某些$s$和$t$，单条直线$E$也是这样的集合？
:::
