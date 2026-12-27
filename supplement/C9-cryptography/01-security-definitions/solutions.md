---
title: 解答
---

> 本节为节选，部分内容未收录。

## 自我检验

::: answer chk:secd-opening


3. 可以，取一个只含一个元素的集合$\mathcal{K}$。读到该程序的人知道$\mathrm{Dec}$和唯一的密钥，因而能解密每个客户的每条消息。任何遵循克尔克霍夫原则的安全性断言对它都不成立。
:::

::: answer chk:secd-perfect
1. 取$m = \texttt{AA}$、$m' = \texttt{AB}$和$c = \texttt{XX}$。概率是$1/26$和 0。
2. 不可以。它有 255 个密钥和 256 条消息，违反@thm:secd-shannon的第 1 部分。看到$c$的敌手知道$m \ne c$。
3. 由@thm:secd-shannon，它至少需要 7 个密钥。$\mathbb{Z}/7$上的密钥流有 7 个。
:::

::: answer chk:secd-games
1. $p_0 = p_1 = 1$、$\Pr[b' = b] = 1/2$，优势为 0。
2. 由@eq:secd-two-forms、$\Pr[b' = b] = 1/2 + (0.3 - 0.7)/2 = 0.3$，优势为$0.2$。它交换答案 0 和 1。

:::

::: answer chk:secd-distinguish
1. $\Delta(X, Y) = \frac12(3 \cdot \frac1{12} + \frac14) = \frac14$。最优区分器只在值 4 上输出 1。
2. 真实距离是$0.256150$。混合界是一个上界，不一定能取到。
3. 一个单份副本的区分器，优势为$2^{-20}/2^{10} = 2^{-30}$，它还会抽取$2^{10} - 1$个样本。
:::

::: answer chk:secd-efficient
1. 它不高效，因为 $\log_2 \lambda$ 满足每一个固定指数。同理，只要 $\log_2 \lambda \ge c$，其倒数就低于 $\lambda^{-c}$，所以它可忽略。
2. 不可以。对$c = 6$，界$\lambda^{-6}$在所有大于 1 的 2 的幂处都失效，因此不存在$\lambda_0$。
3. 一步写一个字母，所以高效算法$\mathrm{Enc}$和$\mathcal{A}$只能读写多项式长度的字。
:::

::: answer chk:secd-reductions
1. 每个运行时间为$t$的敌手在$\mathsf{G}$中的优势至多为$100 \cdot 2^{-60}$，它低于$2^{-53}$。
2. $\mathcal{B}$自己抽取了$m$，所以它知道$m$。游戏$\mathsf{G}'$只对$\mathcal{B}$隐藏位$b$和密钥。对$\mathcal{A}$重要的是，它看到的是一个服从正确分布律的密文。
3. 不可以，方向错了。它给出的是“分解容易”时的攻击。安全性证明必须表明：凡是攻破方案的人，都能进行分解。
:::

::: answer chk:secd-game-hopping
1. 它给出$q(q-1)/2^{65}$，约为$1/2$。这用处不大，因为此时两个游戏之间可能相差二分之一。
2. 差至多为$2^{-80} + 0 + 2^{-80} + 2^{-79} = 2^{-78}$。
3. 它变为原来的 100 倍。当$\delta$平方时，$\log(1/\delta)$加倍，运行次数也加倍。
:::

::: answer chk:secd-link-d12
1. 对密钥流，每一对$(m, c)$都有一个密钥。对两个世界中的每个$m_0$，答案都是“是”，因此它什么也说明不了。该论证需要的消息数比密钥数多。
2. NP 困难性允许存在这样的算法：它对几乎所有密钥都能攻破密码，而在少数密钥上失败。于是使用随机密钥的用户并不安全。
3. 它是答案为“是”的证书。该检验计算$\mathrm{Dec}(k, c)$，并将它与$m$比较。
:::

## 习题











::: solution exr:secd-negligible-six
函数 1、3 和 4 是可忽略的。对函数$2^{-g(\lambda)}$，条件@eq:secd-negligible对所有足够大的$\lambda$都给出$g(\lambda) \ge c \log_2 \lambda$。

1. 这里$g = \lambda/100$，它对$\log_2 \lambda$的每个倍数都成立。
2. 它对$c = 101$失效。
3. 这里$g = \sqrt\lambda - 50 \log_2 \lambda$，且对每个$c$，$\sqrt\lambda$都满足$(50 + c) \log_2 \lambda$。
4. 这里$g = (\log_2 \lambda)^2$，且当$\lambda \ge 2^c$时$\log_2 \lambda \ge c$。
5. 这是$\lambda^{-10}$，它对$c = 11$失效。
6. 它对所有奇数$\lambda > 1$都在$c = 4$处失效。偶数$\lambda$没有帮助，因为该条件说的是所有大的$\lambda$。
:::

::: solution exr:secd-two-forms
由全概率公式和$\Pr[b = 0] = \Pr[b = 1] = \frac12$，
$$ \Pr[b' = b] = \tfrac12 \Pr[b' = 0 \mid b = 0] + \tfrac12 \Pr[b' = 1 \mid b = 1] = \tfrac12 (1 - p_0) + \tfrac12 p_1 . $$
相减并取$\frac12$，再取绝对值。公平的那一位给出两个权重$\frac12$。若$\Pr[b = 1] = 0.9$成立，则总是回答 1 的对手有$p_0 = p_1 = 1$，并且以概率$0.9$答对，尽管它什么也学不到。
:::

::: solution exr:secd-tv-map
设$\mathcal{D}$是$f(X)$与$f(Y)$之间的最佳区分器，由@prop:secd-tv-optimal保证其存在。算法$\mathcal{D}'(x) = \mathcal{D}(f(x))$是$X$与$Y$之间的区分器，因为$f$的随机选择与输入无关。它的优势就是$\mathcal{D}$的优势。因此$\Delta(f(X), f(Y)) = \mathrm{Adv}(\mathcal{D}) = \mathrm{Adv}(\mathcal{D}') \le \Delta(X, Y)$。

若$f$是单射且没有随机选择，则存在从$T$到$S$的映射$g$，使得对所有$x$都有$g(f(x)) = x$。对$g$的不等式给出$\Delta(X, Y) \le \Delta(f(X), f(Y))$，因此等号成立。对于该例子，总取$X = 0$和$Y = 1$，并令$f$为常数。
:::

::: solution exr:secd-negligible-rules
1. 给定$c$。选取$\lambda_0 \ge 2$，使得$\nu$与$\nu'$从$\lambda_0$起至多相差$\lambda^{-(c+1)}$。于是$\nu(\lambda) + \nu'(\lambda) \le 2\lambda^{-(c+1)} \le \lambda^{-c}$，因为$\lambda \ge 2$。对于$\mu \le \nu$，$\nu$的$\lambda_0$即可满足要求。
2. 存在正整数$C$和$d$，使得对所有$\lambda \ge 1$都有$p(\lambda) \le C\lambda^d$：取$d$至少为其次数，取$C$至少为各项系数绝对值之和。选取$\lambda_0 \ge C$，使得从$\lambda_0$起有$\nu(\lambda) \le \lambda^{-(c + d + 1)}$。于是$p(\lambda)\nu(\lambda) \le C\lambda^{-c-1} \le \lambda^{-c}$。
3. 该和至多有$p(\lambda)$项，且每一项至多为$\nu(\lambda)$。因此它至多为$p(\lambda)\nu(\lambda)$。规则 2 和规则 1 的第二部分完成证明，其中用到规则 2 的$\lambda_0$。
:::

::: solution exr:secd-five-messages
1. 取$m = 0$、$m' = 1$和$c = 4$。消息 0 需要密钥 4，而该密钥不存在，所以其概率为 0。消息 1 需要密钥 3，所以其概率为$1/4$。
2. $m$的密文在除$m + 4$外的四个元素上均匀分布。对于$m \ne m'$，这两个分布在$m + 4$和$m' + 4$处相差$1/4$。因此它们的距离为$\frac12(\frac14 + \frac14) = \frac14$。对于$m = m'$，距离为 0。由@prop:secd-tv-optimal，两个世界之间的最佳差值为$1/4$；由@prop:secd-two-forms，最佳优势为$1/8$。随机选择为$m_0$和$m_1$的对手得到此类值的平均，因此不会更好。
:::

::: solution exr:secd-difference
以$F$拆分$A$和$B$。由于$\Pr[A \setminus F] = \Pr[B \setminus F]$，
$$ \Pr[A] - \Pr[B] = \Pr[A \cap F] - \Pr[B \cap F] . $$
右端的两项都在 0 与$\Pr[F]$之间，所以它们的差在$-\Pr[F]$与$\Pr[F]$之间。对于该例子，掷一枚公平硬币，令$A = F$为正面这一事件，并令$B$为空集。于是$A \setminus F$和$B \setminus F$为空，且$\lvert \Pr[A] - \Pr[B] \rvert = \frac12 = \Pr[F]$。
:::






::: solution exr:secd-runs
1. $128 \log 2/(2 \cdot 0.0001) = 443614.2$，所以运行 443615 次。$40 \log 2/(2 \cdot 0.0025) = 5545.2$，所以运行 5546 次。
2. 所有$n$次运行失败的概率为$(1 - \varepsilon)^n \le e^{-\varepsilon n}$，当$n \ge \log(1/\delta)/\varepsilon$时这一概率至多为$\delta$。对于给定的数，有$40 \log 2/0.1 = 277.3$，所以 278 次运行足以代替 1387 次。
3. 在搜索中，一次成功就结束工作，检验也能显示这一点。在投票中，任何单个答案都无法检验。正确答案的盈余约为$2\varepsilon n$，它必须大于随机波动，后者的量级为$\sqrt n$。这需要大小为$1/\varepsilon^2$的$n$。
:::

::: solution exr:secd-shannon-second
令$N = \lvert \mathcal{K} \rvert = \lvert \mathcal{M} \rvert = \lvert \mathcal{Y} \rvert$。在@thm:secd-shannon之后我们看到，当$\lvert \mathcal{M} \rvert = \lvert \mathcal{Y} \rvert$时，$\mathrm{Enc}$不使用随机选择。

令密钥均匀，并令每一对$(m, c)$恰好有一个密钥。则对所有$m$和$c$都有$\Pr[\mathrm{Enc}(K, m) = c] = 1/N$，并且@prop:secd-perfect-forms中的形式 3 成立。

现在设密码是完全保密的。对固定密钥，映射$m \mapsto \mathrm{Enc}(k, m)$由正确性可知是单射，因此它是从$\mathcal{M}$到$\mathcal{Y}$的双射。固定$c \in \mathcal{Y}$。在任意密钥下，都有某条消息映到$c$；由@def:secd-cipher，每个密钥都有正概率。因此对某个$m$有$\Pr[\mathrm{Enc}(K, m) = c] > 0$，再由形式 3，对每个$m$都成立。对每个$m$，选取满足$\mathrm{Enc}(k_m, m) = c$的密钥$k_m$。由第 1 部分的证明，这些密钥$k_m$互不相同。它们共有$N$个，所以每个密钥都是某个$k_m$。若密钥$k$把$m$送到$c$，并且$k = k_{m'}$，则$m = \mathrm{Dec}(k, c) = m'$。因此$k_m$是消息对$(m, c)$的唯一密钥。所以$\Pr[K = k_m] = \Pr[\mathrm{Enc}(K, m) = c]$，并且由形式 3，这个数对所有$m$都相同。所有$N$个密钥都有相同的概率，所以密钥是均匀的。
:::

::: solution exr:secd-indist-equivalence
1. 设$\mathcal{D}$是高效区分器，记$a_X(\lambda) = \Pr[\mathcal{D}(1^\lambda, X_\lambda) = 1]$，同样地记$a_Y$和$a_Z$。自反性：$\lvert a_X - a_X \rvert = 0$。对称性：$\lvert a_X - a_Y \rvert = \lvert a_Y - a_X \rvert$。传递性：同样的$\mathcal{D}$，在同样的时间内，是这三对之间的区分器，并且$\lvert a_X - a_Z \rvert \le \lvert a_X - a_Y \rvert + \lvert a_Y - a_Z \rvert$。由假设，两项都是可忽略的，因此适用@prop:secd-negligible-rules的规则 1。
2. 设$\mathcal{D}$是对像的高效区分器。令$\mathcal{D}'(1^\lambda, z) = \mathcal{D}(1^\lambda, f(1^\lambda, z))$。它的时间至多为$f$和$\mathcal{D}$的两个多项式之和，因此是高效的。它在$X$与$Y$之间的优势，就是$\mathcal{D}$在像之间的优势，因此是可忽略的。这些像是多项式长度的字，因为$f$没有时间写出更多。
3. 对每个$\lambda$，@prop:secd-tv-optimal给出了每个$\mathcal{D}$的优势的上界$\Delta(X_\lambda, Y_\lambda)$。适用@prop:secd-negligible-rules的规则 1。

对于长度为$\lambda$步的链，三角不等式给出$\lambda$个函数之和。每个函数都是可忽略的，但它们的$\lambda_0$可能逐步增大，如@pit:secd-common-bound中所见。需要一个公共的界，例如取一个随机选取一步的区分器。
:::

::: solution exr:secd-approximate-secrecy
对于密文$c$，令$S(c) = \{\mathrm{Dec}(k', c) : k' \in \mathcal{K}\}$。它至多有$\lvert \mathcal{K} \rvert$个元素。固定一条消息$u$，并令$C = \mathrm{Enc}(K, u)$。对于消息$m$，令$\mathcal{D}_m$在$m \in S(c)$时返回 1。由正确性，它在$\mathrm{Enc}(K, m)$上总是返回 1。因此假设给出$\Pr[m \in S(C)] \ge 1 - \varepsilon$。对所有$m$求和得
$$ (1 - \varepsilon) \lvert \mathcal{M} \rvert \le \sum_{m \in \mathcal{M}} \Pr[m \in S(C)] = \mathbb{E}\bigl[\lvert S(C) \cap \mathcal{M} \rvert\bigr] \le \lvert \mathcal{K} \rvert . $$
对于$\lvert \mathcal{K} \rvert = 2^{128}$和$\lvert \mathcal{M} \rvert = 2^{256}$，这给出$\varepsilon \ge 1 - 2^{-128}$。因此，对某对消息，一个时间不受限制的对手几乎总是正确的。小误差救不了短密钥。只有限制时间才能做到这一点。
:::














::: solution exr:secd-semantic-sampler
1. 模拟器$\mathcal{A}'(1^\lambda, h)$抽取一个新密钥$k'$，并返回$\mathcal{A}(1^\lambda, \mathrm{Enc}(k', 0^{\ell(\lambda)}), h)$。给定一个采样器，$\mathcal{B}$抽取$(m, h, y)$，发送$m_0 = 0^{\ell(\lambda)}$和$m_1 = m$，用$\mathcal{A}$和$c$运行$h$，如果输出为$y$就回答 1。正如@thm:secd-semantic的证明中那样，$p_1$和$p_0$分别是$\mathcal{A}$和$\mathcal{A}'$的成功概率，它们的差为$2\,\mathrm{Adv}(\mathcal{B})$。该证明从未用到$y$是$m$的函数这一点。
2. 设$\mathcal{A}$是单条消息游戏中的高效对手。采样器先运行它的第一部分，得到$m_0$、$m_1$和$\mathcal{A}$的状态$\sigma$。再抽取$b \leftarrow \{0, 1\}$，返回$m = m_b$、$h = (m_0, m_1, \sigma)$和$y = b$。把$\mathcal{A}$的第二部分当作能获得提示的算法，它的成功概率为$\Pr[b' = b]$。任意$\mathcal{A}'$只能看到$h$，而它与$b$独立，所以成功概率至多为$\frac12$。定义只约束两者之差，因此还要考虑返回$1 - b'$的算法。它的成功概率为$1 - \Pr[b' = b]$。由假设可得$\Pr[b' = b] \le \frac12 + \nu(\lambda)$和$1 - \Pr[b' = b] \le \frac12 + \nu'(\lambda)$，其中$\nu$与$\nu'$都可忽略。因此$\mathrm{Adv}(\mathcal{A}) \le \nu + \nu'$。
3. 对消息$m$，令$g(m) = \Pr[\mathcal{A}(1^\lambda, \mathrm{Enc}(k, m)) = f(m)] - \Pr[\mathcal{A}(1^\lambda, \mathrm{Enc}(k', 0^{\ell(\lambda)})) = f(m)]$。由于$m$与密钥独立，@eq:secd-semantic是$\lvert \mathbb{E}[g(m)] \rvert$对$m$的分布取期望。绝对值不小于$\varepsilon$的平均值意味着存在一个取值满足$\lvert g(m) \rvert \ge \varepsilon$。取这个$m$和$y = f(m)$。若一个对手针对这个$\lambda$以$m$和$y$作为建议，它在单消息博弈中至少有$\varepsilon/2$的优势。
:::













::: solution exr:secd-lean
```lean
example {G : Type*} [Group G] (m c : G) : ∃! k : G, m * k = c := by
  exact (Group.mulLeft_bijective m).existsUnique c
```
双射对每个值恰好取一次，`Function.Bijective.existsUnique`陈述了这一点。同样的证明适用于任意群上的填充，无论该群是否有限。只有均匀密钥才需要有限群。
:::
