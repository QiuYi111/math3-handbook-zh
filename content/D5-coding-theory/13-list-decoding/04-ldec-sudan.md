---
title: 苏丹算法
---

伯利坎普-韦尔奇算法求出$E$和$N$，使得$N(\alpha_i) = y_i E(\alpha_i)$对所有$i$成立（@eq:bwd-welch）。令$Q(x, y) = N(x) - yE(x)$。这是一个二元多项式，在所有接收点$(\alpha_i, y_i)$处都为0。消息是它的一个因式：$N = fE$给出$Q = -E \cdot (y - f)$。但是$Q$关于$y$的次数为1，所以它只能容纳一个消息。为了找到多个消息，我们允许$y$的更高次幂。

我们需要$Q(x, f(x))$的次数。如果$\deg f < k$，那么单项式$x^i y^j$就成为次数至多为$i + (k - 1)j$的多项式。在@fig:ldec-monomials中，这个数至多为12。

::: definition def:ldec-weighted-degree (加权次数)
设$k \ge 2$。单项式$x^i y^j$的$(1, k - 1)$-**加权次数**是$i + (k - 1)j$。多项式$Q(x, y) \ne 0$的$(1, k - 1)$-加权次数是$Q$中单项式加权次数的最大值。我们用$N_k(D)$表示加权次数至多为$D$的单项式个数。
:::

::: lean def:ldec-weighted-degree
:::

::: figure fig:ldec-monomials {fig=d5-ldec-monomials width=0.72}
单项式 $x^i y^j$ 与 $i + 3j \le 12$，共 $k = 4$ 个。共有 $N_4(12) = 35$ 个。这超过 32，因此存在一个多项式 $Q$，包含这些单项式，用于 $\operatorname{RS}_{32}[32, 4]$。
:::

::: proposition prop:ldec-interpolation (二维插值)
设$k \ge 2$和$D \ge 0$，并令$\ell = \lfloor D/(k - 1) \rfloor$。

1. 于是有
$$ N_k(D) = (\ell + 1)(D + 1) - \frac{(k - 1)\ell(\ell + 1)}{2} > \frac{(D + 1)^2}{2(k - 1)} . $$ {#eq:ldec-count}
2. 若$N_k(D) > n$，则对每个$y \in \mathbb{F}_q^n$，都存在一个加权次数至多为$D$的多项式$Q \ne 0$，使得对每个$1 \le i \le n$都有$Q(\alpha_i, y_i) = 0$。
:::

::: proof
对于第一部分，令$a = k - 1$。对每个满足$0 \le j \le \ell$的$j$，$i$有$D + 1 - aj$个取值，对$j$求和就得到该公式。写$D + 1 = a\ell + s$，其中$1 \le s \le a$。展开后得$2a N_k(D) - (D + 1)^2 = a^2 \ell + 2as - s^2$。这为正，因为$s^2 \le as$。

对于第二部分，未知数是$Q$的$N_k(D)$个系数。每个条件$Q(\alpha_i, y_i) = 0$都是一条不含常数项的线性方程。从这些系数到$n$个值的线性映射，秩至多为$n$。由@thm:rank-nullity-maps，其核的维数至少为$N_k(D) - n > 0$。
:::

::: lean prop:ldec-interpolation
:::

::: proposition prop:ldec-divides (多处一致会带来一个因式)
设$k \ge 2$，并设$Q \ne 0$的加权次数至多为$D$，且对所有$i$都有$Q(\alpha_i, y_i) = 0$。若对超过$D$个指标$i$都有$\deg f < k$和$f(\alpha_i) = y_i$，则$y - f(x)$整除$Q(x, y)$。
:::

::: proof
多项式$g(x) = Q(x, f(x))$的次数至多为$D$，或为 0。对每个满足$f(\alpha_i) = y_i$的指标，都有$g(\alpha_i) = Q(\alpha_i, y_i) = 0$。所以$g$有超过$D$个不同的根。由@thm:pring-roots得$g = 0$。

把$Q$看作以$\mathbb{F}_q[x]$中的元素为系数、关于$y$的多项式。多项式$y - f$关于$y$是首一的，所以由@thm:pring-division可得$Q = (y - f)P + g_0$，其中$g_0 \in \mathbb{F}_q[x]$。令$y = f(x)$，则$g_0 = Q(x, f(x)) = 0$。
:::

::: lean prop:ldec-divides
:::

::: definition def:ldec-sudan (Sudan 算法)
设$2 \le k \le n$，并设$D$是使$N_k(D) > n$成立的最小正整数。**Sudan 算法**用于解$\operatorname{RS}_q[n, k]$，它就是@alg:ldec-sudan。
:::

::: lean def:ldec-sudan
:::

::: algorithm alg:ldec-sudan (苏丹)
1. 输入：两两不同的点$\alpha_1, \dots, \alpha_n$，维数$k \ge 2$和词$y$
2. $D \leftarrow$使$N_k(D) > n$成立的最小正整数
3. 用高斯消元法，找出所有加权次数至多为$D$的非零多项式$Q \ne 0$，使得对所有$i$都有$Q(\alpha_i, y_i) = 0$。
4. 找出所有满足$\deg f < k$的多项式$f$，使得$y - f(x)$整除$Q$（第 13.7 节）
5. 输出：在至少$D + 1$个指标$i$上满足$f(\alpha_i) = y_i$的多项式$f$
:::

::: theorem thm:ldec-sudan (苏丹)
设$2 \le k \le n$，并设$D$如@def:ldec-sudan所述。对每个$y$，Sudan 算法恰好返回所有次数小于$k$的多项式$f$，这些多项式至多在$n - D - 1$个指标$i$上不满足$f(\alpha_i) \ne y_i$。这样的多项式至多有$D/(k - 1)$个。半径满足
$$ n - D - 1 \ge n - \bigl\lceil \sqrt{2n(k - 1)} \, \bigr\rceil . $$ {#eq:ldec-sudan-radius}
:::

::: proof
由@prop:ldec-interpolation可知存在多项式$Q$。设$f$与$y$至多在$n - D - 1$处不一致，则它至少在$D + 1$处一致，由@prop:ldec-divides可知第 4 步会找到它。第 5 步保留它，并删去其余所有项。

若非零多项式$y - f_1, \dots, y - f_m$都对不同的$f_i$有$Q$能被它们整除，则把$Q$看作以$y$为变量的多项式时，$f_i$是它在整环$\mathbb{F}_q[x]$中的$m$个根。由@thm:pring-roots得$m \le \deg_y Q \le D/(k - 1)$。

对于半径，设$D \ge 1$。由$D$的选取，有$N_k(D - 1) \le n$，而@eq:ldec-count给出$D^2 < 2(k - 1)n$。因此$D < \sqrt{2n(k - 1)}$，且由于$D$是整数，有$D + 1 \le \lceil \sqrt{2n(k - 1)} \, \rceil$。当$D = 0$时，最后一个不等式也成立。
:::

::: lean thm:ldec-sudan
:::

::: example ex:ldec-sudan-hand (同一个词对应两个码字)
取$\operatorname{RS}_5[5, 2]$，用点$0, 1, 2, 3, 4$。该码有$d = 4$，并能纠正一个错误。我们收到$y = (0, 1, 2, 2, 1)$。当$D = 2$时，有 6 个单项式$1, x, y, x^2, xy, y^2$，且$6 > 5$。在五个点$(0, 0), (1, 1), (2, 2), (3, 2), (4, 1)$处为零的多项式是
$$ Q = y^2 - x^2 = (y - x)(y + x) . $$
这些因式给出$f_1 = x$和$f_2 = -x$。它们各自与$y$在$D + 1 = 3$处一致。所以当有两个错误时，消息是$x$或$-x$，而$y$并不能确定是哪一个。
:::

@fig:ldec-sudan展示了另一个有两个答案的词。

::: figure fig:ldec-sudan {fig=d5-ldec-sudan width=0.75}
$\operatorname{RS}_{13}[13, 2]$的一个词及$Q = 3(y - 2x - 1)(y + x - 1)(y - 4x^2 - 12x - 11)$的零点。直线$y = 2x + 1$和$y = 1 - x$各自经过五个接收点，最后一个因式经过其余四个点。
:::

这里$D = 4$，半径为$13 - 5 = 8$，而唯一译码时为 5。$Q$的第三个因式不是答案，因为$\deg f = 2$且$k = 2$。

## 当它纠正更多错误时

Sudan 算法绝不会比第 8 章的算法差。令$D' = \lfloor (n + k - 1)/2 \rfloor$。满足$j \le 1$的单项式足以用于$N_k(D') \ge 2(D' + 1) - (k - 1) > n$。所以$D \le D'$，半径至少为$n - D' - 1 = \lfloor (n - k)/2 \rfloor$。

当$n \to \infty$、且$k/n \to R > 0$时，只使用满足$j \le \ell$的单项式，其中固定$\ell \ge 1$。这样的单项式至少有$(\ell + 1)(D + 1) - (k - 1)\ell(\ell + 1)/2$个。当$D/n$接近$1/(\ell + 1) + \ell R/2$时，这个数大于$n$。所以错误比例趋于
$$ \max_{\ell \ge 1} \Bigl( \frac{\ell}{\ell + 1} - \frac{\ell R}{2} \Bigr) , $$ {#eq:ldec-sudan-rate}
其中$\ell = 1$给出$(1 - R)/2$。当$\ell \ge 2$时，$\ell$项超过$(1 - R)/2$当且仅当$R < 1/(\ell + 1)$。所以对长码而言，Sudan 算法能纠正超过一半的距离，当且仅当$R < 1/3$。估计式@eq:ldec-sudan-radius给出分数$1 - \sqrt{2R}$。它只在$R < 3 - 2\sqrt{2} \approx 0.17$时显示出改进。

::: check chk:ldec-sudan
1. 计算$N_3(4)$。当$k = 3$时，使$D = 4$足够用的最大码长$n$是多少？
2. 在@ex:ldec-sudan-hand中，设$y = (0, 1, 2, 3, 4)$。证明$Q = (y - x) \cdot x$可能是第 3 步的结果。算法返回哪个$f$？
3. @prop:ldec-divides的证明用到了点$\alpha_i$互不相同这一事实。用在哪里？
:::
