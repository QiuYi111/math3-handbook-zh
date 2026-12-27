---
title: 稠密图中的细分
---

一个图$F$的细分是指将每条边$F$替换为一条路径，且这些路径之间没有内部顶点重合（@def:kur-subdivision）。图$F$的顶点称为分支顶点。当每条路径恰好有两条边时，所得结果称为图$F$的[1-细分]{.idx}。它在图$F$的每条边上增加一个新顶点，每个新顶点的度数为2。

$F$的1-细分是二部图。一部分是$V(F)$，另一部分包含新顶点，每个新顶点在第一部分中有两个邻接点。因此，@lem:drch-embedding适用于$r = 2$。对于$F = K_k$，第一部分有$a = k$个顶点，第二部分有$b = \binom{k}{2}$个顶点。@fig:drch-subdivision展示了$K_5$及其1-细分。

::: figure fig:drch-subdivision {fig=d4-drch-subdivision width=1}
(a) 完全图$K_5$，其 5 个顶点用强调色标出。(b) 其 1-细分：10 条边每条的中部有一个新顶点，画得小而灰。1-细分有 15 个顶点和 20 条边。
:::

Bollobás 和 Thomason，以及独立地 Komlós 和 Szemerédi 证明了：一个有$n$个顶点的图若含$c p^2 n$条边，则必然含有一个$K_p$的细分。因此，有$\varepsilon n^2$条边的图含有一个阶为$\sqrt{n}$的完全图的细分，但路径可以很长。Erdős 问：是否$\varepsilon n^2$条边就能保证含有一个阶为$c \sqrt{n}$的完全图的 1-细分，其中$c$只依赖于$\varepsilon$[@foxsudakov2011，第 3.2 节]。依赖随机选择给出了简短的证明。

::: theorem thm:drch-subdivision (完全图的1-细分) {lean="none: rests on dependent random choice and an embedding; the proof is long"}
设图$G$有$n$个顶点，且至少有$\varepsilon n^2$条边，其中$\varepsilon > 0$。那么，对每个满足$1 \le k \le \varepsilon^{3/2} \sqrt{n}$的整数$k$，$G$都包含$K_k$的 1-细分。
:::

::: proof
$k = 1$情形成立，因为$G$有一个顶点。设$k \ge 2$。由于$G$的边数少于$n^2/2$，所以$\varepsilon < 1/2$。平均度为$d \ge 2 \varepsilon n$。设$r = 2$，$a = k$，且设$m = k + \binom{k}{2}$，即1-细分的顶点数。则$m \le k^2 \le \varepsilon^3 n$。

设$t$为满足$\varepsilon^t \le \sqrt{2/n}$的最小正整数。它存在，因为$\varepsilon < 1$。令$y = \varepsilon^t$，于是$n y^2 \le 2$。式@eq:drch-condition的左边至少为
$$ \frac{(2 \varepsilon n)^t}{n^{t-1}} - \frac{n^2}{2} \left( \frac{\varepsilon^3 n}{n} \right)^t = 2^t n y - \frac{n y}{2} \cdot n y^2 \ge 2^t n y - n y \ge n y . $$
若$t = 1$，则$n y = \varepsilon n \ge \varepsilon^{3/2} \sqrt{n} \ge k$。若$t \ge 2$，则由$t$的取法得$\varepsilon^{t-1} > \sqrt{2/n}$。因此$n y > \varepsilon \sqrt{2n} > \varepsilon^{3/2} \sqrt{n} \ge k$。两种情形下，条件@eq:drch-condition在$a = k$时都成立。

由@thm:drch-lemma可知，$G$中存在至少$k \ge 2$个顶点的集合$U$，其中任意两个顶点至少有$m = k + \binom{k}{2}$个公共邻居。因此$\lvert U \rvert \ge \max(k, 2)$成立，且@lem:drch-embedding给出了$K_k$的1-细分。
:::

Fox 和 Sudakov 的综述取$t = \log n / (2 \log (1/\varepsilon))$，它不必是整数；上面的情形$t \ge 2$则处理取整的问题。

@fig:drch-subdivision-embed展示了$k = 4$的嵌入步骤。$K_4$的1-细分有$4 + 6 = 10$个顶点，因此每一对$U$需要有10个公共邻居。

::: figure fig:drch-subdivision-embed {fig=d4-drch-subdivision-embed width=1}
一个图，包含集合$U = \{u_1, \dots, u_4\}$以及底行从左到右的 12 个额外顶点$w_1, \dots, w_{12}$，其中$u_i$与每个满足$j \ne i$的$w_j$相邻。每对$U$顶点都有 10 个公共邻居。$U$的六对顶点按字典序排列，分别取中间的顶点$w_3, w_2, w_5, w_1, w_6, w_7$，粗边构成$K_4$的 1-细分。
:::

## 这个界限有多好？

该定理给出阶$\varepsilon^{3/2} \sqrt{n}$。Alon、Krivelevich 和 Sudakov [@alonkrivelevichsudakov2003] 用依赖随机选择的一种更长形式证明了更强的结果：一个有$n$个顶点和$\varepsilon n^2$条边的图，含有阶为$\varepsilon \sqrt{n}$的完全图的 1-细分，阶数只差一个常数因子[@foxsudakov2011，定理 8.1]。这回答了 Erdős 的问题。

$\varepsilon$的幂次不能降低[@foxsudakov2011，第8节]。假设对于某个固定的$t \ge 1$，每个这样的图都包含完全图$\varepsilon^{1 - 1/t} \sqrt{n}$的1-细分。考虑具有$p = n^{-1/2 - 1/(2t)}$个顶点的随机图$G(n, p)$。它大约有$p n^2 / 2$条边，因此$\varepsilon$约等于$p/2$，阶数$\varepsilon^{1 - 1/t} \sqrt{n}$的增长趋势约为$n^{1/(2t^2)}$。但$K_{2t+2}$在$G(n, p)$中的1-细分的期望数量趋于0，因此以高概率不存在这样的细分。@exr:drch-subdivision-random给出了计数结果。

该方法也适用于$K_k$以外的其他图。设$F$是有$f \ge 2$个顶点、$q$条边的图。它的 1-细分是二部图，其中$r = 2$，它有$f + q$个顶点。上面的证明表明：在任意有$n$个顶点、$\varepsilon n^2$条边的图中，当$f + q \le \varepsilon^3 n$且$f \le \varepsilon \sqrt{n}$（@exr:drch-subdivision-general）时，都能找到它。

::: check chk:drch-subdivisions
1. 为什么一个图的 1-细分是二部图？哪一部分的度为 2？
2. 在证明中，为什么$\varepsilon < 1/2$，为什么这能保证最小$t$存在？
3. 对于$n = 10^6$和$\varepsilon = 1/4$，@thm:drch-subdivision允许哪一$k$？
:::
