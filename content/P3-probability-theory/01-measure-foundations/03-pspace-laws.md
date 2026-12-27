---
title: 随机元素及其分布律
---

在@sec:pspace-three-models中，整个抛掷序列是一个对象，即$\{0, 1\}^{\mathbb{N}}$中的一个点。本卷还需要其他这样的对象。取简单随机游走$S_0 = 0$，$S_k = \xi'_1 + \cdots + \xi'_k$，步长为$\xi'_i = 2 \xi_i - 1 = \pm 1$，并用直线段把点$(k/n, S_k/\sqrt{n})$（$k = 0, \ldots, n$）依次连接起来。所得的是$[0, 1]$上的随机连续函数，即空间$C[0, 1]$中的一个点。第13章要求当$n \to \infty$时这个函数的分布律，答案是布朗运动。本节给这类对象起名，并定义它们的分布律。

## 随机元素

::: definition def:pspace-random-element (随机元素)
设$(\Omega, \mathcal{F}, \mathbb{P})$是概率空间，$(E, \mathcal{E})$是可测空间。$E$上的一个**随机元素**是映射$X \colon \Omega \to E$，使得对每个$B \in \mathcal{E}$都有$X^{-1}(B) \in \mathcal{F}$。
:::

随机变量是以博雷尔集为可测结构的$\mathbb{R}$上的随机元素（P1，@def:random-variable）。随机向量是以博雷尔集为可测结构的$\mathbb{R}^n$上的随机元素。随机序列是以乘积σ-代数为可测结构的$\mathbb{R}^{\mathbb{N}}$上的随机元素，这个σ-代数由形如$\{ x : x_k \in B \}$的集合生成，其中$k \ge 1$且$B$是博雷尔集。随机函数是$C[0, 1]$上的随机元素，其可测结构由范数$\| x \|_\infty = \sup_t |x(t)|$所给的博雷尔集组成。定义要求对$\mathcal{E}$中的每个集合都检验，实际上只要在一个生成元上检验就够了。

::: proposition prop:pspace-measurable-generator (生成器上的可测性)
设$\mathcal{E} = \sigma(\mathcal{C})$，其中$\mathcal{C}$是$E$的一族子集。映射$X \colon \Omega \to E$是$E$上的随机元素，当且仅当对每个$C \in \mathcal{C}$都有$X^{-1}(C) \in \mathcal{F}$。
:::

::: proof
一个方向显然。对另一个方向，设$\mathcal{G} = \{ B \subseteq E : X^{-1}(B) \in \mathcal{F} \}$。取原像保持补集和可数并，即$X^{-1}(B^c) = X^{-1}(B)^c$和$X^{-1}(\bigcup B_k) = \bigcup X^{-1}(B_k)$。所以$\mathcal{G}$是σ-代数。由假设它包含$\mathcal{C}$，因此包含$\sigma(\mathcal{C}) = \mathcal{E}$。
:::

证明的思路是“良集原理”：收集具有该性质的集合，证明它们构成一个σ-代数，并证明生成集也具有该性质。P1，@prop:rv-halflines是半射线的情形。

::: example ex:pspace-coordinates (序列与向量由其坐标表示)
从$\Omega$到$\mathbb{R}^{\mathbb{N}}$的映射$X = (X_1, X_2, \ldots)$是随机序列，当且仅当每个$X_k$都是随机变量。集合$\{ x : x_k \in B \}$生成乘积σ-代数，这类集合的原像是$\{ X_k \in B \}$。同样，$X = (X_1, \ldots, X_n)$是随机向量，当且仅当每个$X_k$都是随机变量，因为$\mathbb{R}^n$的博雷尔集由乘积$B_1 \times \cdots \times B_n$生成（N6第7.1节）。在@sec:pspace-three-models中，数位映射$D$是$\{0, 1\}^{\mathbb{N}}$上的随机元素，因为每个数位$d_k$都是随机变量。
:::

::: example ex:pspace-random-function (由函数值看随机函数)
设 $X \colon \Omega \to C[0, 1]$，并用 $X_t(\omega) = X(\omega)(t)$表示时间 $t$时的值。则 $X$是随机函数当且仅当每个 $X_t$都是随机变量。

如果$X$是随机函数，那么$X_t$是$X$与映射$x \mapsto x(t)$的复合；该映射在$C[0, 1]$上连续，所以是博雷尔的。反过来，假设每个$X_t$都是随机变量。$C[0, 1]$中的闭球是
$$ \{ x : \| x - y \|_\infty \le r \} = \bigcap_{t \in \mathbb{Q} \cap [0, 1]} \{ x : |x(t) - y(t)| \le r \} , $$
因为连续函数由它在有理点上的取值决定。所以这个球的原像是可数个事件$\{ |X_t - y(t)| \le r \}$的交，它本身是事件。开球是与之同心、半径为$r - \frac1k$的闭球的并。空间$C[0, 1]$可分，因为顶点坐标有理的多边形在其内稠密。所以每个开集都是可数个开球的并，而开球生成博雷尔集。@prop:pspace-measurable-generator所作的一般性说明完成了证明。

所以开头段落中的随机游走路径是随机函数。它在时刻$t$的取值是两个$S_k$的线性函数，因而是随机变量。第13章中所有路径连续的过程也适用同样的论证。
:::

::: example ex:pspace-limits (随机变量的极限)
设$X_1, X_2, \ldots$是随机变量。那么$\sup_n X_n$、$\inf_n X_n$、$\limsup_n X_n$和$\liminf_n X_n$都是$[-\infty, \infty]$中的随机元素，而$X_n$收敛的集合是事件。

对上确界，$\{ \sup_n X_n \le x \} = \bigcap_n \{ X_n \le x \}$；对每个$x$，这都是事件；而半直线$[-\infty, x]$生成$[-\infty, \infty]$的博雷尔集。下确界是$-\sup_n (-X_n)$，且$\limsup_n X_n = \inf_m \sup_{n \ge m} X_n$。该序列在$\mathbb{R}$中收敛，恰好当$\liminf_n X_n = \limsup_n X_n$并且二者都有限；这个集合是$[-\infty, \infty]^2$中随机向量在对角线上的原像。第4章用这个例子说明强定律中的事件$\{ S_n / n \to \mu \}$。
:::

## 随机元素的分布律

::: definition def:pspace-law (分布律)
随机元素$X$（取值于$(E, \mathcal{E})$）的*分布律*是$\mathcal{E}$上的概率$\mu_X$，由下式给出
$$ \mu_X(B) = \mathbb{P}(X \in B) = \mathbb{P}\big( X^{-1}(B) \big) , \qquad B \in \mathcal{E} . $$ {#eq:pspace-law}
两个随机元$X$和$Y$属于$E$，它们可能来自不同的概率空间。若$\mu_X = \mu_Y$，则称它们在分布上相等，记为$X \stackrel{d}{=} Y$。
:::

按N6的说法，概率律是像测度$\mathbb{P} \circ X^{-1}$（@prop:mfn-image-measure）。$\mu_X$是概率，这一点同@prop:pspace-three-models的证明：原像保持不相交并。对随机变量，概率律是P1的分布@def:distribution，由@thm:pspace-law-unique知它由分布函数确定。对随机向量，概率律是联合分布，由联合分布函数确定。

随机序列的分布由它前$n$项的分布对所有$n$确定。集合族$\{ x : x_1 \in B_1, \ldots, x_n \in B_n \}$构成π-系统，生成乘积σ-代数，其概率由$(X_1, \ldots, X_n)$的联合分布给出。由@thm:pspace-law-unique，两个随机序列同分布当且仅当它们有相同的有限维分布。同样，由@ex:pspace-random-function和集合族$\{ x : x(t_1) \in B_1, \ldots, x(t_n) \in B_n \}$构成的π-系统，随机函数的分布由它在有限多个时刻取值的联合分布确定。@exr:pspace-cylinder-sigma要求在$\{0, 1\}^{\mathbb{N}}$中说明细节。

::: example ex:pspace-law-first-head (第一个正面出现的分布)
在@sec:pspace-three-models的每个模型中，设$T$为第一个正面出现的位置；没有正面出现时，令$T = \infty$。那么$T$是$\{1, 2, \ldots\} \cup \{\infty\}$上的随机元，以所有子集为事件：$\{T = k\}$是一个柱集，$\{T = \infty\}$是诸柱集$C(0, \ldots, 0)$的交。它的分布是几何分布$\mu_T(\{k\}) = 2^{-k}$，其中$\mu_T(\{\infty\}) = 0$。在二进制数字模型中，$T(x) = k$当且仅当$2^{-k} \le x < 2^{-k+1}$。两个变量$T$是不同空间上的映射，但它们同分布。事件@ex:pspace-first-head-even就是$\{ T \in B \}$，其中$B$是偶数集；其分布下的概率$\mu_T(B) = \frac13$只依赖于分布。
:::

分布忘掉了概率空间。我们只关心$X$本身的东西，如事件$\{ X \in B \}$的概率、期望或方差，都只依赖$\mu_X$。所以一个模型可以换成同分布的另一个模型，如@sec:pspace-three-models。对多个随机变量，起作用的也是联合分布。但$X$和$Y$的分布不能确定$X + Y$的分布，如P1的@pit:jd-marginals-not-enough所示。

每个分布都有模型。若$\mu$是$(E, \mathcal{E})$上的概率，则取$\Omega = E$、$\mathcal{F} = \mathcal{E}$、$\mathbb{P} = \mu$和$X(\omega) = \omega$。那么$X$就是分布为$\mu$的随机元，即P1的典型模型（@prop:rv-canonical）。反复抛掷的典型模型是@sec:pspace-three-models的乘积模型。

::: pitfall pit:pspace-measurable-target (目标上的σ-代数很重要)
随机元素的可测性取决于目标上的σ-代数。若目标$\{0, 1\}^{\mathbb{N}}$的所有子集都是事件，则数字映射$D$就不是随机元。取$[0, 1)$的一个非Borel子集$V$，例如第1.8节P1中的Vitali集。映射$D$是一一对应，所以$D^{-1}(D(V)) = V$，而集合$D(V)$的原像不是事件。目标上的σ-代数越大，可测越难；越小，可测越易。所以总要说清目标上的σ-代数。
:::

::: check chk:pspace-laws
1. 设$X$为一个随机变量。证明$X^2$和$|X|$均为随机变量，且满足@prop:pspace-measurable-generator。
2. 设$U$在$[0, 1)$上均匀分布，令$T(x) = k$在$2^{-k} \le x < 2^{-k+1}$上成立，考虑随机变量$T(U)$。求$\mathbb{P}(T(U) \ge 3)$。
3. 两个随机变量同分布。它们是否一定在概率为$1$的集合上相等？
:::
