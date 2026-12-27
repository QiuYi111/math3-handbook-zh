---
title: 噪声能破坏多少
---

数据处理说噪声不能增加信息。在十次复制的链中，每一步做得更多：它至少带走了$36$%的信息。这对所有经过该噪声传送比特的变量都成立吗，还是只对这条链成立？

本节中$p \in [0, 1]$是二元对称信道的噪声，且
$$ \eta = (1 - 2p)^2 . $$ {#eq:mutu-eta}
对$p = 0.1$，这是$0.64$。对$p = \frac12$，输出与输入无关，且$\eta = 0$。

## 噪音之后的两枚硬币

首先比较两枚硬币。通道把概率$a$和$b$变成$a * p$和$b * p$。对$a = 0.9$、$b = 0.5$和$p = 0.1$，新概率是$0.82$和$0.5$。散度从$0.531$降到$0.320$，而$0.64 \cdot 0.531 = 0.340$稍大一些。反过来，$d(0.5 \,\Vert\, 0.9) = 0.737$变成$d(0.5 \,\Vert\, 0.82) = 0.380$，而$0.64 \cdot 0.737 = 0.472$。

::: lemma lem:mutu-two-coins (两枚硬币上的噪声) {lean="none: not in Mathlib"}
设 $a, p \in [0, 1]$ 和 $0 < b < 1$。则
$$ d(a * p \,\Vert\, b * p) \le (1 - 2p)^2 \, d(a \,\Vert\, b) . $$ {#eq:mutu-two-coins-noise}
:::

::: proof
当$p = 0$和$p = 1$时，两边相等。设$0 < p < 1$。则$t = b * p$落在$(0, 1)$中，因为它是$p$和$1 - p$的加权平均。对$s = a * p$也一样。我们把差值看作$a$的函数：
$$ f(a) = (1 - 2p)^2 \, d(a \,\Vert\, b) - d(a * p \,\Vert\, t) , \qquad 0 \le a \le 1 . $$
它是连续的，且$f(b) = 0$。对于$0 < a < 1$，$d(a \,\Vert\, b)$在$a$处的导数是$\log \frac{a}{1 - a} - \log \frac b{1 - b}$。$a * p$的导数是$1 - 2p$。所以
$$ f'(a) = (1 - 2p)^2 \Big( \log \frac a{1 - a} - \log \frac b{1 - b} \Big) - (1 - 2p) \Big( \log \frac s{1 - s} - \log \frac t{1 - t} \Big) , $$
以及 $f'(b) = 0$，因为 $s = t$ 对于 $a = b$。二阶导数是
$$ f''(a) = \frac{(1 - 2p)^2}{\ln 2} \Big( \frac1{a(1 - a)} - \frac1{s(1 - s)} \Big) . $$ {#eq:mutu-second-derivative}

由@eq:mutu-star，得$\lvert 1 - 2s \rvert = \lvert 1 - 2a \rvert \, \lvert 1 - 2p \rvert \le \lvert 1 - 2a \rvert$。由于$s(1 - s) = \frac14 (1 - (1 - 2s)^2)$，我们得到$s(1 - s) \ge a(1 - a)$。因此$f'' \ge 0$在$(0, 1)$上成立。所以由@prop:convex-second-derivative，$f$在那里是凸的，其图像位于点$b$处的切线上方，该切线是直线$0$。所以$f \ge 0$在$(0, 1)$上成立，由连续性，在$0$和$1$处也成立。
:::

$s(1 - s)$这一步正是信息损失的原因：噪声把概率推向$\frac12$，而在那里散度曲线最平缓。

## 一个比特

::: theorem thm:mutu-contraction (一个比特上的噪声) {lean="none: not in Mathlib"}
设$U \to X \to Y$为马尔可夫三元组，其中$U$只有有限多个取值，$X$是一个二进制位，$Y$是输入为$X$、噪声为$p$的二元对称信道的输出。该信道的**强数据处理不等式**为
$$ I(U; Y) \le (1 - 2p)^2 \, I(U; X) . $$ {#eq:mutu-contraction}
:::

::: proof
令$b = \mathbb{P}(X = 1)$，并对每个$u$，当$\mathbb{P}(U = u) > 0$时令$a_u = \mathbb{P}(X = 1 \mid U = u)$。若$b = 0$或$b = 1$，则$X$为常数，且$a_u = b$对所有这样的$u$成立。于是$Y$与$U$独立，两边都等于$0$。

设$0 < b < 1$。由@eq:mutu-mean-divergence（把$U$换成$X$），
$$ I(U; X) = \sum_u \mathbb{P}(U = u) \, d(a_u \,\Vert\, b) . $$
噪声与$U$无关，所以$\mathbb{P}(Y = 1 \mid U = u) = a_u * p$，且$\mathbb{P}(Y = 1) = b * p$。因此$I(U; Y) = \sum_u \mathbb{P}(U = u) \, d(a_u * p \,\Vert\, b * p)$。现在对每一项使用@lem:mutu-two-coins。
:::

所以，无论$U$是什么，对一位比特每做一次噪声操作，保留的信息至多是原来的$\eta$倍。对于十份副本，由$X_0 \to X_{k-1} \to X_k$得$I(X_0; X_k) \le \eta \, I(X_0; X_{k-1})$。于是$I(X_0; X_k) \le \eta^k = (1 - 2p)^{2k}$，即@fig:mutu-processing中的直线。因子$\eta$是单个比特的最优值，正如@exr:mutu-best-constant所示。

## 许多比特

现在设$X^n = (X_1, \ldots, X_n)$为比特，每个比特分别通过自己的噪声信道：$Y_i = X_i + Z_i$模$2$。噪声$Z_1, \ldots, Z_n$是相互独立的比特，且$\mathbb{P}(Z_i = 1) = p$，并且与$(U, X^n)$独立。

::: theorem thm:mutu-contraction-many (许多独立比特上的噪声) {lean="none: not in Mathlib"}
如果$X_1, \ldots, X_n$相互独立，且$U$只有有限多个取值，那么
$$ I(U; Y^n) \le (1 - 2p)^2 \, I(U; X^n) . $$ {#eq:mutu-contraction-many}
:::

这里$U$和$X^n$可以以任意方式相关。比特$X_i$不必是公平的。

::: proof
我们对$n$进行归纳。$n = 1$的情况是@thm:mutu-contraction。设$n \ge 2$，并假设该结论对$n - 1$个比特及所有变量$U$都成立。

*最后一个输出。* 根据链式法则，
$$ I(U; Y^n) = I(U; Y^{n-1}) + I(U; Y_n \mid Y^{n-1}) . $$
固定$Y^{n-1}$的一个正概率取值$y$。噪声$Z_n$与$(U, X_n, Y^{n-1})$独立。所以在已知$Y^{n-1} = y$时，它仍是噪声，概率$p$不变，并且与$(U, X_n)$独立。因此，在该条件下@thm:mutu-contraction成立。对$y$取平均得$I(U; Y_n \mid Y^{n-1}) \le \eta \, I(U; X_n \mid Y^{n-1})$。再次用链式法则，$I(U; X_n \mid Y^{n-1}) = I(U; X_n, Y^{n-1}) - I(U; Y^{n-1})$。合起来，
$$ I(U; Y^n) \le (1 - \eta) \, I(U; Y^{n-1}) + \eta \, I(U; X_n, Y^{n-1}) . $$ {#eq:mutu-many-one}

*第一批输出。* 令$J = I(U; X^{n-1} \mid X_n)$。在已知$X_n = x$时，比特$X_1, \ldots, X_{n-1}$相互独立。它们的噪声彼此独立，也与$(U, X^{n-1})$独立。所以在该条件下归纳假设成立，对$x$取平均得$I(U; Y^{n-1} \mid X_n) \le \eta J$。因此
$$ I(U; X_n, Y^{n-1}) = I(U; X_n) + I(U; Y^{n-1} \mid X_n) \le I(U; X_n) + \eta J . $$ {#eq:mutu-many-two}

*不加条件。* 归纳法还给出$I(U; Y^{n-1}) \le \eta \, I(U; X^{n-1})$。由于$X_n$与$X^{n-1}$相互独立，由@eq:mutu-independent-condition得$I(X^{n-1}; U) \le I(X^{n-1}; U \mid X_n)$。所以
$$ I(U; Y^{n-1}) \le \eta J . $$ {#eq:mutu-many-three}

*求和。* 我们有$1 - \eta \ge 0$。把@eq:mutu-many-two和@eq:mutu-many-three代入@eq:mutu-many-one：
$$ I(U; Y^n) \le (1 - \eta) \eta J + \eta \, I(U; X_n) + \eta^2 J = \eta \big( I(U; X_n) + J \big) . $$
括号由链式法则得$I(U; X_n) + I(U; X^{n-1} \mid X_n) = I(U; X^n)$。
:::

$X_i$相互独立这一条件不能省去。设$X$为公平比特，并令$n = 2$和$U = X_1 = X_2 = X$。则$Y_1$和$Y_2$是对同一比特的两次带噪声观测。当$p = 0.1$时，它们以概率$0.82$一致，直接计数得$I(X; Y_1, Y_2) = 0.742$。但$0.64 \cdot I(X; X_1, X_2) = 0.64$。重复消息可以对抗噪声，而独立比特之间没有重复。

## 哪个问题最不受噪声影响？

设$X^n$为$n$个相互独立的公平比特，设$f$是将$\{0, 1\}^n$映射到$\{0, 1\}$的函数。它是对这个词回答“是”或“否”的问题。带噪声的比特$Y^n$能提供多少关于答案的信息？取$U = f(X^n)$时有$I(U; X^n) = H(U) \le 1$。所以由@thm:mutu-contraction-many得
$$ I(f(X^n); Y^n) \le (1 - 2p)^2 . $$ {#eq:mutu-boolean-bound}

::: example ex:mutu-three-bits (关于三个比特的所有问题)
当$n = 3$时有$2^8 = 256$个函数。当$p = 0.1$时，程序对所有函数计算$I(f(X^3); Y^3)$，@fig:mutu-functions显示了这些值。最大值是$0.5310$，由六个函数取得：只问一位的$x_i$和$1 - x_i$。下一个值是$0.4572$，由三个比特的多数函数，以及在某些位置交换$0$和$1$得到的函数取得。乘积$x_1 x_2$给出$0.3975$。奇偶性$x_1 + x_2 + x_3$模$2$给出$0.1984 = 1 - h(p_3)$，其中$p_3 = 0.244$取自@ex:mutu-ten-copies。

我们手算验证奇偶性。$Y^3$的奇偶性与$X^3$的奇偶性不同，当且仅当错误个数为奇数，其概率为$p * p * p = 0.244$。由对称性，$Y^3$中的其他信息都没有帮助。
:::

::: figure fig:mutu-functions {fig=p5-mutu-functions width=1.0}
当噪声为$0.1$时，三个公平比特的全部$256$个函数的信息量$I(f(X^3); Y^3)$。横轴是使$f = 1$的词的字数。多个函数共用一个点。虚线为$1 - h(0.1) = 0.531$，上方直线为上界$(1 - 2p)^2 = 0.64$。
:::

所以，关于三个比特的任何问题都不如关于一个比特的问题。这对所有$n$都成立吗？

::: remark rem:mutu-courtade-kumar (Courtade–Kumar 猜想) {lean="none: a conjecture"}
Thomas Courtade 和 Gowtham Kumar 提出以下猜想 [@courtadekumar2014]。对所有$n \ge 1$、所有$p \in [0, 1]$和所有$f : \{0, 1\}^n \to \{0, 1\}$，当$X^n$在$\{0, 1\}^n$上均匀分布时，
$$ I(f(X^n); Y^n) \le 1 - h(p) . $$ {#eq:mutu-courtade-kumar}
函数$f(x) = x_1$达到该上界。对于$p = 0.1$，猜想指出$0.531$，而@eq:mutu-boolean-bound证明了$0.64$。

截至2026年12月25日：自2026年9月以来，有若干预印本声称给出了证明或更强的结论，其中包括@chengohari2026；@kytran2026；@mahdavifar2026；@openai2026ba；@openai2026bb；@ky2026。我们不了解有经过同行评审的版本。其中第一份的摘要说，Lean 已检查了其全部证明。在本书中，该命题仍是猜想，且没有证明用到它。
:::

@fig:mutu-contraction将已证明的界与$p \le \frac12$的猜想值作比较。两者关于$\frac12$对称。它们在$p = 0$和$p = \frac12$处相等。当$p \to \frac12$时，$1 - h(p)$与$(1 - 2p)^2$之比趋于$\frac1{2 \ln 2} = 0.721$。

::: figure fig:mutu-contraction {fig=p5-mutu-contraction width=1.0}
强数据处理不等式的因子$(1 - 2p)^2$和一个噪声比特的值$1 - h(p)$，噪声$p$从$0$到$\frac12$。在$p = 0.1$时，这两个值分别是$0.640$和$0.531$。
:::

::: check chk:mutu-contraction
1. 一个比特先后通过两个二元对称信道，先经过噪声$0.1$，再经过噪声$0.2$。哪一个单一信道有同样的效果？验证它的$\eta$等于两个噪声的乘积。
2. 设$X_1, \ldots, X_n$为相互独立的公平比特，令$U = X_1 + \cdots + X_n$模$2$。计算$I(U; Y^n)$，并与@thm:mutu-contraction-many比较。
3. 证明@thm:mutu-contraction-many中的哪一步对$X_1 = X_2$不成立？
:::
