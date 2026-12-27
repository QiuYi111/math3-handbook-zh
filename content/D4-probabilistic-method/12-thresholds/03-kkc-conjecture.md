---
title: 猜想及其分数形式
---

@thm:kkc-q-le-pc给出$q(\mathcal{F}) \le p_c(\mathcal{F})$，而@prop:kkc-log-gap表明，$p_c$可以比$q$大一个$\ln \ell$数量级的因子。卡恩和卡拉伊猜测，对数因子是最坏情况。

::: remark rem:kkc-conjecture (卡恩和卡拉伊的猜想，强形式)
2007年，卡恩和卡拉伊猜想：当$|X| \ge 2$时，$p_c(\mathcal{F}) \le K \, q(\mathcal{F}) \, \ln |X|$，其中$K$为常数[@kahnkalai2007]。今天使用的形式用较小的量$\ell(\mathcal{F})$代替了$|X|$。它说：存在一个常数$K$，具有如下性质。对每个有限集$X$，以及$X$的每个非平凡上集$\mathcal{F}$，若$\ell(\mathcal{F}) \ge 2$，则
$$ p_c(\mathcal{F}) \le K \, q(\mathcal{F}) \, \ln \ell(\mathcal{F}) . $$
该常数与$X$或$\mathcal{F}$无关。
:::

条件 $\ell \ge 2$ 仅避免 $\ln 1 = 0$。若满足 $\ell = 1$，则极小元素是某个包含 $a$ 个点的集合 $A$ 的点，且 $\mathcal{F}$ 是与 $A$ 相交的集合族。然后是 $q = 1/(2a)$ 和 $p_c = 1 - 2^{-1/a} \le (\ln 2)/a = 2 \ln 2 \cdot q$。两种情形均符合 @sec:kkc-park-pham 的形式 $p_c \le K q \big( \lfloor \log_2 \ell \rfloor + 1 \big)$。

这个猜想很强，因为$q$通常容易求出，只差一个常数因子。对于开头部分的完美匹配，一个顶点处的三元组构成一个覆盖，所以$q \ge 1/\big((n - 1)(n - 2)\big)$，而@sec:kkc-consequences表明$q$至多为$n^{-2}$的数量级。因此该猜想立即给出$p_c$的一个$\ln n / n^2$数量级的界，这正是约翰松、卡恩和武的结论。困难的部分是在不知道$\mathcal{F}$的结构时，给出$p_c$的上界。

## 弱覆盖

塔拉格兰提出过该猜想的一种形式，其中用一个更大的量代替了$q$[@talagrand2010]。覆盖中每个集合只使用一次。弱覆盖可以给一个集合赋予分数权重。

::: definition def:kkc-fractional (弱覆盖，分数期望阈值)
设$\mathcal{F}$是一个非平凡上集，其极小元族为$\mathcal{H}$。$\mathcal{F}$的一个*弱覆盖*是一个从$X$的子集到$[0, \infty)$的函数$g$，满足
$$ \sum_{T \subseteq S} g(T) \ge 1 \quad \text{for each } S \in \mathcal{H} . $$
它在$p$处的成本为$\sum_{T \subseteq X} g(T) \, p^{|T|}$。当上集有一个弱覆盖，它在$p$处的成本至多为$1/2$时，称该上集是*弱$p$-小的*。**分数期望阈值**$q_f(\mathcal{F})$是使$\mathcal{F}$为弱$p$-小的所有$p \in [0, 1]$的上确界。
:::

::: lean def:kkc-fractional
:::

一个固定弱覆盖的成本关于$p$不递减。所以如果$\mathcal{F}$是弱$p$-小的，那么它对每个$p' \le p$都是弱$p'$-小的。覆盖$\mathcal{G}$的指示函数，即在$\mathcal{G}$上取$1$、别处取$0$的函数，是一个成本相同的弱覆盖。因此每个$p$-小的上集都是弱$p$-小的。

::: proposition prop:kkc-fractional (分数阈值位于两者之间) {lean="none: `q_f ≤ p_c` needs a duality argument; the proof is long"}
每个非平凡上集$\mathcal{F}$，$q(\mathcal{F}) \le q_f(\mathcal{F}) \le p_c(\mathcal{F})$。
:::

::: proof
这个上移在$q$处是$q = q(\mathcal{F})$-小的，因此它是弱$q$-小的，并由上确界的定义得$q \le q_f$。

对于第二个上界，设$g$是点$p$处代价至多为$1/2$的弱覆盖，且设$Y = \sum_{T \subseteq X_p} g(T)$。若$X_p \in \mathcal{F}$，则$X_p$包含某个$S \in \mathcal{H}$，且$Y \ge \sum_{T \subseteq S} g(T) \ge 1$，因为$g \ge 0$。由切比雪夫不等式（@thm:markov-inequality），
$$ \mu_p(\mathcal{F}) \le \mathbb{P}(Y \ge 1) \le \mathbb{E}[Y] = \sum_{T \subseteq X} g(T) \, \mathbb{P}(T \subseteq X_p) = \sum_{T \subseteq X} g(T) \, p^{|T|} \le \frac{1}{2} . $$
所以 $p \le p_c(\mathcal{F})$，因为 $\mu_p(\mathcal{F})$是严格递增的。这在每个 $p$处成立，其中 $\mathcal{F}$是弱 $p$-小的，因此上确界 $q_f(\mathcal{F})$至多为 $p_c(\mathcal{F})$。
:::

兰兰猜想了界 $p_c \le K q_f \ln \ell$。由于 $q \le q_f$，这个结果弱于卡恩与卡拉伊的猜想。该结论最早于2019年由K. 弗兰克斯顿、J. 卡恩、B. 纳拉亚南和J. 巴克证明 [@frankston2021]。在 @sec:kkc-park-pham 中，它是更强定理的一个推论。

## 离散程度指标

$q_f$及因此对$q$的上界，来自一个不偏袒任何小集合的随机最小元素。证明@prop:kkc-log-gap时，正是通过均匀随机横截线实现了这一点。

::: definition def:kkc-spread (离散程度度量)
设$\mathcal{H}$为$X$的非空子集族，且设$\tau > 0$。在$\mathcal{H}$上的概率测度$\nu$称为**扩张测度**，参数为$\tau$，或$\tau$-扩张，当
$$ \nu \big( \{ S \in \mathcal{H} : T \subseteq S \} \big) \le \tau^{|T|} \quad \text{for each } T \subseteq X . $$
族 $\mathcal{H}$ 在 $\tau$ 意义下是扩张的，当且仅当 $\mathcal{H}$ 上的均匀测度在 $\tau$ 意义下是扩张的。
:::

::: lean def:kkc-spread
:::

对于$T = \emptyset$，条件表示为$1 \le 1$。对于单个点$x$，它说明随机元素满足$x$的概率至多为$\tau$。对于较大的$T$，该界限随$|T|$下降，如同一个点独立选取且概率为$\tau$的集合的情况。

::: proposition prop:kkc-spread-bound (散布测度可以控制阈值。) {lean="none: a double count with the spread measure; the proof is long"}
设$\mathcal{F}$是一个非平凡上集，其极小元族$\mathcal{H}$带有$\tau$-散布测度。则$\mathcal{F}$的每个弱覆盖在每个$p \ge \tau$处的成本至少为$1$。特别地，有$q_f(\mathcal{F}) \le \tau$和$q(\mathcal{F}) < \tau$。
:::

::: proof
设$\nu$为测度，设$S$是$\mathcal{H}$中的一个随机元素，其分布为$\nu$，设$g$为弱覆盖。每个$S$的取值满足$\sum_{T \subseteq S} g(T) \ge 1$。对$S$求平均：
$$ 1 \le \mathbb{E} \Big[ \sum_{T \subseteq S} g(T) \Big] = \sum_{T \subseteq X} g(T) \, \nu \big( \{ S : T \subseteq S \} \big) \le \sum_{T \subseteq X} g(T) \, \tau^{|T|} . $$
所以在$\tau$处的成本至少为$1$，在$p \ge \tau$处的成本至少同样大。因此$\mathcal{F}$不是对$p \ge \tau$的弱$p$-小，且$q_f(\mathcal{F}) \le \tau$。一个覆盖给出一个成本相同的弱覆盖，所以@sec:kkc-expectation的最小成本$c(p)$满足$c(\tau) \ge 1 > 1/2$。由于$\mathcal{F}$在$q = q(\mathcal{F})$处是$q$-小，我们得到$q(\mathcal{F}) \ne \tau$，因而$q(\mathcal{F}) < \tau$。
:::

逆命题也相差一个因子$2$。由线性规划的对偶性，若$\mathcal{F}$不是弱$p$-小，则存在$\mathcal{H}$上的某个概率测度$\nu$，使得对每个$T$都有$\nu(\{ S : T \subseteq S \}) \le 2 p^{|T|}$。因此$q_f$反映了在极小元素上最优测度的分散程度。我们未使用这一事实。

::: example ex:kkc-pm-spread ($K_n$的完美匹配被分散了)
设$n$为偶数，设$M$是$K_n$的一个均匀随机完美匹配。一个不是匹配的边集$T$不可能包含在任何完美匹配中。若$T$是一个包含$t$条边的匹配，则包含$T$的完美匹配就是其余$n - 2t$个顶点的完美匹配。
$$ \mathbb{P}(T \subseteq M) = \frac{(n - 2t - 1)!!}{(n - 1)!!} = \frac{1}{(n - 1)(n - 3) \cdots (n - 2t + 1)} . $$
分母是$(n - 1)!!$的$n/2$个因子中最大的$t$个的乘积。它们的几何平均至少不小于全部$n/2$个因子的几何平均，即$\big( (n - 1)!! \big)^{2/n}$。所以有$\mathbb{P}(T \subseteq M) \le \tau^t$，其中$\tau = \big( (n - 1)!! \big)^{-2/n}$，且均匀测度是$\tau$-散布的。由@prop:kkc-spread-bound，对含完美匹配的图构成的上集$\mathcal{F}$有$q(\mathcal{F}) < \tau$。取@eq:kkc-pm-q-low即得@fig:kkc-gap的区间，而@fig:kkc-spread显示了小$n$时的根。
:::

::: figure fig:kkc-spread {fig=d4-kkc-spread width=1}
在$K_n$的完美匹配上的均匀测度是散布的。对$n = 6$、$8$、$10$、$12$以及一个有$t$条边的匹配$T$，点表示$\mathbb{P}(T \subseteq M)$的$t$次方根，同色虚线为$\tau = \big( (n - 1)!! \big)^{-2/n}$。对$n = 6$，根为$0.2$、$0.2582$与$0.4055 = \tau$。每条曲线在$t = n/2$处达到其对应的直线，此时$T$是一个完整匹配。
:::

如果没有任何小集合包含在族中很大一部分成员里，就称这个族是散布的。在@sec:kkc-consequences中，小的$\tau$可通过下一节的定理得到阈值。

::: check chk:kkc-conjecture
1. 设$\mathcal{H}$是$m$个点的集合中所有大小为$k$的子集所成的族，共有$\binom{m}{k}$个。求最小的$\tau$，使得当$k = 2$且$m = 4$时，$\mathcal{H}$是$\tau$-散布的。
2. 给出一个不是某个覆盖的指示函数的上集 $\mathcal{F}_3$ 关于 @ex:kkc-three-families 的弱覆盖。
3. 设$\mathcal{H} = \{ S \}$只含一个点数为$s \ge 1$的集合$S$。求最小的$\tau$，使得$\mathcal{H}$是$\tau$-散布的。对含$S$的集合构成的上集，@prop:kkc-spread-bound给出什么？
:::
