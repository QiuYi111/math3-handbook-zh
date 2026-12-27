---
title: 相对熵与 Sanov 定理
---

Cramér 定理讨论的是样本均值。对取有限个值的变量，我们可以问得更多：一整组频率分布出现的可能性有多大？答案仍是指数形式，指数就是相对熵。证明只是数序列，完全不用倾斜。

## 骰子的频率

把公平的骰子掷$n$次，记录每个面所占的比例。@fig:ldev-sanov的(a)图画出每种长度下$20$次实验的这六个比例，长度分别是$n = 30$、$300$和$3000$。由大数定律，它们趋近于$\frac16$，波动幅度按$1/\sqrt{n}$缩小。偏离均匀分布太远的频率分布，例如六点占三分之一，会以指数速度变得罕见。

::: figure fig:ldev-sanov {fig=p3-ldev-sanov width=1.0 panels=2}
公平骰子的经验规律。（a）在长度分别为$n = 30$、$300$和$3000$的各$20$轮试验中，各面$1, \ldots, 6$出现的比例（numpy 随机种子$8$），每种长度用一种颜色，并用线连接；虚线为$\frac16$。（b）$n$个骰子（点数）之和$S_n$的指数$-\frac1n \log \mathbb{P}(S_n \ge 4n)$，精确计算的值，与极限$0.043253$（实线）对比，该极限是@fig:ldev-tilting的倾斜骰子的相对熵。
:::

设$A = \{1, \ldots, k\}$为有限字母表，设$X_1, X_2, \ldots$独立同分布，其分布$\mu$定义在$A$上，其中对每个$a$都有$\mu_a > 0$。我们把$A$上的分布视为单纯形$\Delta = \{\nu \in \mathbb{R}^k : \nu_a \ge 0, \ \sum_a \nu_a = 1\}$中的一个向量。

::: definition def:ldev-type (类型)
序列$x = (x_1, \ldots, x_n) \in A^n$的类型是$A$上质量为$L(x)_a = \#\{i : x_i = a\}/n$的分布$L(x)$。若每个$n\nu_a$都是整数，则$A$上的分布$\nu$称为长度为$n$的类型。它的类型类是$T_n(\nu) = \{x \in A^n : L(x) = \nu\}$。样本的经验分布是$L_n = L(X_1, \ldots, X_n)$。
:::

## 相对熵

::: definition def:ldev-relative-entropy (相对熵)
设$\nu$和$\mu$是$A$上的分布。$\nu$相对于$\mu$的**相对熵**是
$$ H(\nu \mid \mu) = \sum_{a \in A} \nu_a \log \frac{\nu_a}{\mu_a} , $$
其中$0 \log 0 = 0$；若对某个$a$有$\nu_a > 0 = \mu_a$，则$H(\nu \mid \mu) = \infty$。对任意空间上的分布，若$\nu$关于$\mu$有密度（@thm:radn-radon-nikodym），则$H(\nu \mid \mu) = \int \log \frac{d\nu}{d\mu} \, d\nu$；否则$\infty$。
:::

对于两枚硬币，正面概率为$x$的硬币相对于公平硬币的相对熵$H$为$I(x)$，由@eq:ldev-coin-rate给出。一般地，$H(\nu \mid \mu) \ne H(\mu \mid \nu)$，而@chk:ldev-sanov要求给出一个例子。

::: proposition prop:ldev-gibbs (吉布斯不等式)
设$\nu$和$\mu$是$A$上的分布。

1. $H(\nu \mid \mu) \ge 0$，等号成立当且仅当 $\nu = \mu$。
2. 设$f : A \to \mathbb{R}$，设$\theta \in \mathbb{R}$，设$\Lambda(\theta) = \log \sum_a \mu_a e^{\theta f(a)}$，并设$\mu_\theta$为质量$\mu_a e^{\theta f(a) - \Lambda(\theta)}$的倾斜分布。则
$$ H(\nu \mid \mu) = \theta \sum_a \nu_a f(a) - \Lambda(\theta) + H(\nu \mid \mu_\theta) . $$ {#eq:ldev-gibbs}
:::

::: proof
1. 若$H(\nu \mid \mu) = \infty$，则无需证明。否则设$B = \{a : \nu_a > 0\}$。由于$\log t \le t - 1$，且仅当$t = 1$时取等号，
$$ -H(\nu \mid \mu) = \sum_{a \in B} \nu_a \log \frac{\mu_a}{\nu_a} \le \sum_{a \in B} \nu_a \Big( \frac{\mu_a}{\nu_a} - 1 \Big) = \sum_{a \in B} \mu_a - 1 \le 0 . $$
等号要求对每个$a \in B$都有$\mu_a = \nu_a$，于是$\sum_{a \in B} \mu_a = 1$，从而$\mu = \nu$。
2. 分布$\mu$和$\mu_\theta$对同一组字母赋予正质量，因此两边同时为无穷大。否则，对每个满足$\nu_a > 0$的$a$，
$\log \frac{\nu_a}{\mu_a} = \log \frac{\nu_a}{\mu_\theta(a)} + \theta f(a) - \Lambda(\theta)$。乘以$\nu_a$，再对$a$求和。
:::

## 类型法

一个序列的概率只取决于它的类型。统计每种类型的序列数可得到精确的界；这就是**类型法**。

::: proposition prop:ldev-types-count (类型计数)
1. $k$个字母上长度为$n$的类型有$\binom{n + k - 1}{k - 1}$种，最多为$(n + 1)^k$。
2. 设$\nu$为一种长度为$n$的类型，且设$x \in T_n(\nu)$。则$\mathbb{P}\big((X_1, \ldots, X_n) = x\big) = e^{-n(h(\nu) + H(\nu \mid \mu))}$，其中$h(\nu) = -\sum_a \nu_a \log \nu_a$。
3. 对每个长度为$n$的类型$\nu$，
$$ (n + 1)^{-k} \, e^{-n H(\nu \mid \mu)} \le \mathbb{P}(L_n = \nu) \le e^{-n H(\nu \mid \mu)} . $$ {#eq:ldev-types}
:::

::: proof
1. 一个类型就是取一组计数$n_1, \ldots, n_k \ge 0$，其和为$n$，用“隔板法”计数得到$\binom{n + k - 1}{k - 1}$。每个计数都在$\{0, \ldots, n\}$中，因此最多有$(n + 1)^k$种取法。
2. 这个序列有 $n\nu_a$ 个字母 $a$，所以它的概率是 $\prod_a \mu_a^{n\nu_a} = \exp\big(n \sum_a \nu_a \log \mu_a\big)$，且 $\sum_a \nu_a \log \mu_a = -h(\nu) - H(\nu \mid \mu)$。
3. 记$\mathbb{P}^\nu$为$X_i$独立同分布且分布为$\nu$时的概率。对$\mu$以及把$\mu$换成$\nu$的情形应用第二部分，得到
$$ \mathbb{P}(L_n = \nu) = \# T_n(\nu) \, e^{-n h(\nu)} e^{-n H(\nu \mid \mu)} = \mathbb{P}^\nu(L_n = \nu) \, e^{-n H(\nu \mid \mu)} . $$
上界由$\mathbb{P}^\nu(L_n = \nu) \le 1$得出。对于下界，我们证明在$\mathbb{P}^\nu$下，$\nu$是最可能的类型。设$\nu'$是另一个长度为$n$的类型，记$m_a = n\nu_a$和$l_a = n\nu'_a$。则
$$ \frac{\mathbb{P}^\nu(L_n = \nu')}{\mathbb{P}^\nu(L_n = \nu)} = \prod_a \frac{m_a!}{l_a!} \, \nu_a^{\,l_a - m_a} . $$
对整数$m, l \ge 0$，$m!/l! \le m^{m - l}$成立：这是因为当$m \ge l$时，它是至多$m - l$个不超过$m$的因子的乘积；当$m < l$时，它是$l - m$个大于$m$的因子的乘积的倒数。所以这个比值至多为$\prod_a (n\nu_a)^{m_a - l_a} \nu_a^{l_a - m_a} = n^{\sum_a (m_a - l_a)} = 1$。若某个字母满足$\nu_a = 0$，则$m_a = 0$，此时当$l_a > 0$时该因子为$0$，当$l_a = 0$时为$1$。因此，$\mathbb{P}^\nu(L_n = \nu)$是至多$(n + 1)^k$个和为$1$的数中最大的一个，并且至少为$(n + 1)^{-k}$。
:::

对于$n = 10$次掷骰子有$\binom{15}{5} = 3003$种类型，对于$n = 100$有$96\,560\,646$种。数量增长如同$n$的幂，而概率则呈指数变化。@fig:ldev-types展示了长度为$20$的三字母类型的分布。

::: figure fig:ldev-types {fig=p3-ldev-types width=1.0 panels=2}
长度类型 $n = 20$ 由三个字母表示，配合 $\mu = (0.5, 0.3, 0.2)$。 (a) $231$ 类型作为三角形 $\Delta$ 的点，周围有曲线 $H(\nu \mid \mu) = 0.05$、$0.2$ 和 $0.5$，围绕 $\mu$（交叉点）。(b) 每种类型对应 $\frac1n \log \mathbb{P}(L_n = \nu)$ 与 $-H(\nu \mid \mu)$。所有点位于 @eq:ldev-types 的线段 $y = -H$ 和线段 $y = -H - 3\log(21)/20$ 之间。
:::

## 桑诺夫定理

::: theorem thm:ldev-sanov (有限字母表上的桑诺夫定理)
设$\mu$是定义在$A$上的法则，对每个$a$满足$\mu_a > 0$，设$L_n$为独立同分布的$n$个字母的经验法则，其分布为$\mu$。对每个集合$\Gamma \subseteq \Delta$，其相对于$\Delta$的内点为$\Gamma^\circ$。
$$ -\inf_{\nu \in \Gamma^\circ} H(\nu \mid \mu) \le \liminf_{n \to \infty} \frac1n \log \mathbb{P}(L_n \in \Gamma) \le \limsup_{n \to \infty} \frac1n \log \mathbb{P}(L_n \in \Gamma) \le -\inf_{\nu \in \Gamma} H(\nu \mid \mu) . $$
特别地，$L_n$的分布满足$\Delta$上的大偏差原理，其速率函数为$H(\cdot \mid \mu)$。
:::

这就是**桑诺夫定理**。

::: proof
上界。$L_n$的值仅包含长度为$n$的类型。由@prop:ldev-types-count，
$$ \mathbb{P}(L_n \in \Gamma) = \sum_{\nu \in \Gamma, \ \nu \text{ a type}} \mathbb{P}(L_n = \nu) \le (n + 1)^k \, e^{-n \inf_\Gamma H(\cdot \mid \mu)} , $$
且$\frac1n \log (n + 1)^k \to 0$。

下界。设$\nu \in \Gamma^\circ$。定义长度为$n$的类型$\nu^{(n)}$：当$a < k$时取$\nu^{(n)}_a = \lfloor n\nu_a \rfloor / n$，并取$\nu^{(n)}_k = 1 - \sum_{a < k} \nu^{(n)}_a$。每个质量与$\nu_a$之差至多为$(k - 1)/n$，故$\nu^{(n)} \to \nu$；当$n$充分大时$\nu^{(n)} \in \Gamma$。由于每个$\mu_a > 0$，映射$\nu \mapsto H(\nu \mid \mu)$在$\Delta$上连续，故$H(\nu^{(n)} \mid \mu) \to H(\nu \mid \mu)$。由@eq:ldev-types，
$$ \frac1n \log \mathbb{P}(L_n \in \Gamma) \ge \frac1n \log \mathbb{P}(L_n = \nu^{(n)}) \ge -\frac{k \log(n + 1)}{n} - H(\nu^{(n)} \mid \mu) \to -H(\nu \mid \mu) . $$
对$\nu \in \Gamma^\circ$取上确界。为得到大偏差原理，注意$H(\cdot \mid \mu)$连续，因而是下半连续的；对闭集$F$取$\Gamma = F$，对开集$G$取$\Gamma = G$，分别应用两个界。于是第一种情形下$\bar\Gamma = F$，第二种情形下$\Gamma^\circ = G$。
:::

桑诺夫针对$\mathbb{R}$上的分布证明了这个定理，所用拓扑为分布的弱收敛[@sanov1957]。有限情形已包含主要思想：一个集合的概率由其最可能的分布决定，而分布的数量在指数尺度上并不重要。

## 克拉默速率作为最小的相对熵

样本均值是经验分布的函数：当$A \subseteq \mathbb{R}$时，$S_n/n = \sum_a a \, (L_n)_a$。所以桑诺夫定理包含了有限分布的克拉默定理，其速率由最小值给出。

::: theorem thm:ldev-contraction (有限字母表上的压缩原理)
设$A \subseteq \mathbb{R}$为有限集，设$\mu$是$A$上的分布，且对每个$a$有$\mu_a > 0$，设$I$为它的速率函数。对每个严格介于$\min A$与$\max A$之间的$x$，
$$ I(x) = \min \Big\{ H(\nu \mid \mu) : \nu \in \Delta, \ \sum_a a \, \nu_a = x \Big\} , $$
并且最小值只在满足$\Lambda'(\theta) = x$的倾斜分布$\mu_\theta$处取得。
:::

::: proof
设$\nu$的均值为$x$。在@eq:ldev-gibbs中取$f(a) = a$，对每个$\theta$，
$$ H(\nu \mid \mu) = \theta x - \Lambda(\theta) + H(\nu \mid \mu_\theta) \ge \theta x - \Lambda(\theta) , $$
所以$H(\nu \mid \mu) \ge I(x)$。由@thm:ldev-cramer证明的第 4 步，存在$\theta$使$\Lambda'(\theta) = x$。于是由@prop:ldev-tilted-mean，$\mu_\theta$的均值为$x$；又由@eq:ldev-gibbs及$\nu = \mu_\theta$，得到$H(\mu_\theta \mid \mu) = \theta x - \Lambda(\theta) = I(x)$。若$H(\nu \mid \mu) = I(x)$，则$H(\nu \mid \mu_\theta) = 0$，再由@prop:ldev-gibbs的第一部分得$\nu = \mu_\theta$。
:::

这个名称源于一个一般事实。设分布$\nu_n$满足大偏差原理，且具有好的速率函数$J$，即集合$\{J \le a\}$都是紧集。若$f$连续，则$\nu_n$在$f$下的像也满足大偏差原理，其速率函数为$y \mapsto \inf\{J(\nu) : f(\nu) = y\}$[@dembozeitouni1998，定理 4.2.1]。在紧单纯形$\Delta$上，任何下半连续的速率函数都是好的。映射$f$把$L_n$中的信息压缩为一个数。

对于骰子和$x = 4$，函数`Gibbs`找出满足$\theta = 0.174629$的@fig:ldev-tilting的倾斜分布，再由`RelEntropy`得到$H(\mu_\theta \mid \mu) = 0.043253$。测试检查它是否等于由`Rate`算出的值$I(4)$。它还检查另一个均值为$4$的分布，即质量为$\frac12$分别落在$3$和$5$上的分布，其相对熵更大。这个定理也解释了@sec:ldev-upper中的表格：已知骰子的均值为$4$或更大时，最可能的情形是每个面出现的频率符合倾斜分布。@fig:ldev-sanov的图（b）显示$\mathbb{P}(S_n \ge 4n)$的指数趋近于$0.043253$。

::: check chk:ldev-sanov
1. 计算$H(\mu \mid \nu)$，代入$\nu = (0.4, 0.6)$和$\mu = (0.5, 0.5)$的硬币，与$H(\nu \mid \mu) = 0.020136$比较。
2. 由$3$个字母组成、长度为$4$的序列有多少种？列出其中满足$\nu_1 = 0$的那些。
3. 设公平骰子的$\Gamma = \{\nu : \nu_6 \ge \frac13\}$。在$\Gamma$中，哪种分布律的相对熵最小？请根据对称性猜一猜。
:::
