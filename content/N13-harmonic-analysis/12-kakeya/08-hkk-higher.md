---
title: 更多维度
---

## 这个猜想

::: definition def:hkk-conjecture (Kakeya集猜想) {lean="none: a conjecture, and Mathlib has no Besicovitch sets"}
$\mathbb{R}^n$中的**Kakeya集猜想**指出：每个在每个方向都含有单位线段的紧集，其豪斯多夫维数为$n$。
:::

对$n = 2$，这就是@thm:hkk-davies。在更高维中，Córdoba的重叠论证太弱，因为与给定管子夹角很小的管子多得多。但简单的计数仍能得出一半的结果。过同一点的管子之并称为*丛*（@fig:hkk-bush）。除去该点，丛中的管子几乎互不相交。因此，若许多管子交于一点，它们的并很大；若每一点只有少数管子相交，并也很大。

::: figure fig:hkk-bush {fig=n13-hkk-bush width=0.7}
空间中一丛$19$根长度为$1$、宽度为$\delta = 0.05$的管子。它们的方向两两相距至少$0.2$。在距公共点$r$处，一个点最多能同时落在两根管子里，且这两根管的方向差至多约为$\frac{\delta}{r}$。
:::

::: theorem thm:hkk-bush (这丛管子) {lean="none: new; Mathlib has no maximal function over tubes"}
设$n \ge 2$。存在$c > 0$，使得对所有Borel集$E \subseteq \mathbb{R}^n$，$0 < \delta < 1$，$0 < \lambda \le 1$和$S = \{e : K_\delta 1_E(e) \ge \lambda\}$，
$$ |E| \ge c \, \delta^{(n-1)/2} \, \lambda^{(n+1)/2} \, \sigma(S)^{1/2} . $$ {#eq:hkk-bush}
因此，$\mathbb{R}^n$中每个在每个方向都含单位线段的集合，其豪斯多夫维数至少为$\frac{n+1}{2}$。
:::

::: proof
*管子。* 设$\sigma(S) > 0$和$|E| < \infty$。设$e_1, \dots, e_N$是$S$中满足$|e_j - e_k| \ge \delta$（对$j \ne k$）极大的一族方向。以这些方向为中心、半径为$\delta$的帽覆盖$S$，因此$N \ge c \, \delta^{-(n-1)} \sigma(S)$。对每个$j$，存在沿方向$e_j$的管子$T_j$，满足$|T_j \cap E| \ge \frac\lambda2 |T_j|$，且$|T_j| = c_n \delta^{n-1}$。

*丛。* $|T_j \cap E|$之和至少为$c N \lambda \delta^{n-1}$。这是$\sum_j 1_{T_j}$在$E$上的积分。因此$|E| > 0$，并且存在点$x \in E$，它至少属于$\mu$根管子，其中
$$ \mu = \frac{c N \lambda \delta^{n-1}}{|E|} . $$ {#eq:hkk-multiplicity}

*球外部分。* 取包含$x$的管子$T_j$，并令$r = \frac\lambda8$。对$T_j$在$x$周围半径为$r$的球内的部分，沿方向$e_j$的长度至多为$2r$。因此其测度至多为$2r |T_j| = \frac\lambda4 |T_j|$，而$T_j \cap E$在球外的部分测度至少为$\frac\lambda4 |T_j|$。

*重叠部分。* 设$y$为一点，且$|y - x| \ge r$成立。若$x$和$y$都在$T_j$中，则$y - x$垂直于$e_j$的分量至多为$\delta$。因此，$y - x$与直线$\mathbb{R} e_j$之间夹角的正弦至多为$\frac\delta r = \frac{8\delta}{\lambda}$。方向$e_j$两两之间的距离至少为$\delta$，所以至多有$C\lambda^{-(n-1)}$个方向满足这一条件。故
$$ C \lambda^{-(n-1)} \, |E| \ge \sum_{T_j \ni x} \big| \{ y \in T_j \cap E : |y - x| \ge r \} \big| \ge \mu \, \tfrac\lambda4 \, c_n \delta^{n-1} . $$ {#eq:hkk-outer}
由@eq:hkk-multiplicity可得$|E|^2 \ge c \lambda^{n+1} \delta^{2(n-1)} N \ge c \lambda^{n+1} \delta^{n-1} \sigma(S)$，即@eq:hkk-bush。

*维数。* 对于$M = \frac{n+1}{2}$，有$\sigma(S)^{1/2} \ge c \, \sigma(S)^M$成立。所以只要$n - s_0 = \frac{n-1}{2}$，@eq:hkk-dimension就成立，即$s_0 = \frac{n+1}{2}$，并且可以应用@lem:hkk-dimension。
:::

::: example ex:hkk-bush (一丛灌木的大小)
设$n = 3$，并让每根管子穿过$0$在最大$\delta$-分离集的每个方向上。共有约$\delta^{-2}$根管子，每根体积约为$\delta^2$。它们填满了半径为$\frac12$的球的一个固定部分。在距离$r$处，约有$r^{-2}$根管子重叠。因此，完整的管簇已经尽可能大。如果每个点至多在$\delta^{-1}$根管子中，则并集的体积至少为$c \, \delta$。如果某个点在多于$\delta^{-1}$根管子中，则仅它的管簇体积就超过$c \, \delta$。这一折中带来损失$\delta^{(n-1)/2} = \delta$，以及维数$2$。
:::

## 已知什么

沃尔夫用一把*刷子*替换了树丛，即与给定一根管子相交的那些管子。他在1995年证明，维数至少为$\frac{n+2}{2}$[@wolff1995]。

下面给出$n = 3$的粗略计数，涉及约$\delta^{-2}$根方向分离的管子。设它们并集的体积为$V$。体积之和约为$1$，所以并集中的典型点在$\mu = \frac1V$根管子中。沿一根管子$T$从头到尾追踪，它由$\delta^{-1}$段长度为$\delta$的片段组成，每段上约有$\mu$根其他管子穿过。所以$T$的刷子有$\frac\mu\delta$根管子。每根都靠近一个包含$T$的轴的平面，这样的平面有$\delta^{-1}$个，它们的$\delta$-邻域各不相同。在其中一个平面里，管子的情况与平面内相同，而柯尔多巴的界@eq:hkk-overlap说它们在相差一个对数因子的意义下互不相交。不同平面只在$T$附近相交。所以刷子的体积约为$\frac\mu\delta \, \delta^2 = \mu\delta$，至多相差对数因子。由$V \ge \mu\delta$和$\mu = \frac1V$得到$V \ge \delta^{1/2}$，进而得到维数$3 - \frac12 = \frac52$。管簇只给出$V \ge \delta$。这个计数假设大多数管子以较大角度穿过$T$。一般情形需要更仔细的处理，@exr:hkk-wolff给出了这一特例的完整处理。

我们不证明当前的结果。

::: remark rem:hkk-known (维度的下界) {lean="none: results without proof here"}
1. 对于$n = 3$，沃尔夫的界是$\frac52$。王与扎尔在2025年的一篇预印本中证明，$\mathbb{R}^3$中每个这样的集合的豪斯多夫维数都是$3$[@wangzahl2025]。古思、王与扎尔有一个更简短的证明[@guthwangzahl2026]。所以该猜想对$n = 3$成立。
2. 对于$n = 4$，Katz 与扎尔证明了界$3.059$[@katzzahl2021]。Choudhuri 于2026年的一篇预印本给出了$3.073$[@choudhuri2026]。
3. 截至2026年12月，对于$n \ge 4$，还没有经过同行评审的猜想证明。一篇日期为2026年9月24日的 OpenAI 预印本声称证明了$n = 4$的情形[@openai2026af]。最大函数的界$\lVert K_\delta f \rVert_n \le C_\varepsilon \delta^{-\varepsilon} \lVert f \rVert_n$比该猜想更强。对于$n = 2$，它可由@thm:hkk-cordoba推出。对于$n = 3$，它在2025年12月的综述[@zahl2025]中还是一个未解决的问题。一篇日期为2026年9月23日的 OpenAI 预印本声称证明了$n = 3$的情形[@openai2026ae]。一篇日期为2026年10月25日的 OpenAI 预印本声称，对每个$n \ge 2$，该猜想和这个界都成立[@openai2026aj]。撰写本文时，这三篇 OpenAI 预印本都尚未经过同行评审，本章也不使用它们。
:::

在有限域上，Dvir 用一页代数对所有维数解决了同一个问题（@exr:hkk-finite-fields）。

## 限制与管状区域

为什么第11章的限制问题需要管子？在本节中，$E$是第11章的延拓算子，而不是@thm:hkk-bush的集合。它把球面上的一个小帽变成波，且在管子上大小不变（@eq:hrs-knapp）。每个方向取一个小帽，我们就可以按自己的意愿放置这些管子。所以，延拓算子的界就是任意管子重叠的界。

::: proposition prop:hkk-restriction-kakeya (限制问题推出 Kakeya 问题) {lean="none: new; Mathlib has no restriction estimates"}
设$n \ge 2$，并假设@rem:hrs-conjectures的限制猜想在$\mathbb{R}^n$中成立。那么$\mathbb{R}^n$中每个有界集合，若它在每个方向上都有单位线段，其盒计数维数就是$n$。
:::

思路如下，细节见@exr:hkk-box。该猜想特别说明，对每个$s > \frac{2n}{n-1}$，$E$把$L^\infty(\sigma)$映到$L^s(\mathbb{R}^n)$（@eq:hrs-restriction-conjecture）。我们取$g = \sum_j \pm g_j$，对每个方向$e_j$取一个半径为$\delta$的调制帽。那么对所有符号都有$|g| \le 1$。由辛钦不等式，对各符号取平均就得到$\int (\sum_j |E g_j|^2)^{s/2} \, dx$的界。函数$|E g_j|$在长为$\delta^{-2}$、宽为$\delta^{-1}$的管子上至少为$c \, \delta^{n-1}$。按$\delta^2$缩放后，这些管子的长为$1$、宽为$\delta$，于是得到
$$ \int \Big( \sum_j 1_{T_j} \Big)^{s/2} dx \le C \, \delta^{2n - (n-1)s} . $$ {#eq:hkk-square-tubes}
当$s$接近$\frac{2n}{n-1}$时，指数接近$0$。所以管子不能重叠太多。

Tao 在1999年证明了 Bochner–Riesz 猜想蕴含限制猜想 [@tao1999]。所以它对每个方向上都有单位线段的集合有同样的推论。

Bourgain 在反向使用了这类管子的界，改进了 Stein 和 Tomas 在$\mathbb{R}^3$中的指数 [@bourgain1991]。此后，限制问题和 Kakeya 问题就一起被研究了。

::: check chk:hkk-higher
1. @thm:hkk-bush和沃尔夫定理分别对$n = 2$、$3$和$10$给出了什么界限？
2. @thm:hkk-bush的证明在哪里用到了方向分离？
3. 为什么指数$s = \frac{2n}{n-1}$是@eq:hkk-square-tubes中的自然极限？
:::
