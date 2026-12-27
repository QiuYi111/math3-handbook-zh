---
title: 对并集封闭的集合族
---

## 这个猜想

::: definition def:sunf-union-closed (并封闭集合族)
若对任意$A, B \in \mathcal{F}$都有$A \cup B \in \mathcal{F}$，则称集合族$\mathcal{F}$为**并封闭集合族**。点$i$在有限非空集合族$\mathcal{F}$中的*频率*，是$\mathcal{F}$中包含$i$的成员所占的比例。
:::

幂集$\mathcal{P}([n])$是并封闭的，且每个点的频率都是$\frac 12$。集合族$\emptyset$、$\{1\}$、$\{1, 2\}$也是并封闭的。在这个集合族中，点1的频率是$\frac 23$，点2的频率是$\frac 13$。任意有限个集合都生成一个并封闭集合族：取它们中一个或多个的所有并集。@fig:sunf-union-closed展示了一个例子。

::: figure fig:sunf-union-closed {fig=d7-sunf-union-closed width=1}
$\emptyset$与集合$12$、$23$和$34$的所有并集构成的集合族。它共有七个成员。一条线从一个集合向上连到比它大的集合。右边的数字是频率：点2和点3出现在七个成员中的五个里。
:::

::: remark rem:sunf-frankl (弗兰克尔（Frankl）的猜想)
**并封闭集猜想**说：在每一个至少含有一个非空成员的有限并封闭集合族中，都存在某个点的频率至少为$\frac 12$。P. Frankl 于1979年提出这个问题，至今仍未解决。幂集表明$\frac 12$是最好的可能值。集合族$\{\emptyset\}$必须排除，因为它没有任何点。
:::

这个猜想在许多特殊集合族中已被证明 [@bruhnschaudt2015]。如果某个成员含有一个或两个点，则其中某个点的频率至少为$\frac 12$（@exr:sunf-small-member）。但对一般的集合族，四十多年来人们不知道任何常数界。2022年11月，J. Gilmer 证明了第一个这样的界，其常数为$0.01$[@gilmer2022]。他的思路很简短。取两个独立的随机成员$A$和$B$。如果每个点的频率都很小，那么并集$A \cup B$的熵就比$A$的熵大。但$A \cup B$是同一集合族中的随机成员，而均匀随机成员具有最大的可能熵。

几天之内，几位作者找到了这个论证能得到的最佳常数 [@chaselovett2022; @alweisshuang2024]。它是
$$ \psi = \frac{3 - \sqrt 5}{2} = 0.38196\ldots $$ {#eq:sunf-psi}

## 一个一元不等式

设$\varphi = \frac{1 + \sqrt 5}{2} = 1.618\ldots$为黄金分割比，且$\lambda = \frac 1\varphi = \varphi - 1 = 0.618\ldots$。由$\varphi^2 = \varphi + 1$可得
$$ \psi = 2 - \varphi = 1 - \lambda = \lambda^2 . $$ {#eq:sunf-golden}

如果一个点以概率$x$从$A$中缺失，且与其他点无关，那么它以概率$x^2$从$A \cup B$中缺失。因此我们比较$h(x^2)$与$h(x)$。

::: lemma lem:sunf-entropy-inequality (正方形的熵)
对于$0 \le x \le 1$，我们有$h(x^2) \ge \varphi \, x \, h(x)$。等号成立当且仅当$x = 0$、$x = \lambda$或$x = 1$。
:::

@fig:sunf-inequality展示了两边的商。它仅在一点处取值$\varphi$，且在该点图形与直线相切。因此，依靠粗略估算的证明无法成立。我们计算导数的零点。

::: figure fig:sunf-inequality {fig=d7-sunf-inequality width=0.68}
$\frac{h(x^2)}{x \, h(x)}$（$0 < x < 1$）。它在两端都趋于2，最小值为$\varphi$，在$x = \lambda = \frac 1\varphi$处取得。
:::

::: proof
计划：把两边之差乘以$\ln 2$，记为$g$。它在$0$和$\lambda$处有二重零点，在1处有一个零点。如果还有一个零点，那么由罗尔定理，$g'''$将有三个零点，但$g'''$只有两个。

*第一步：求导数。* 在$[0, 1]$上设$g(x) = \ln 2 \cdot \big( h(x^2) - \varphi x \, h(x) \big)$。它是连续的，且有$g(0) = g(1) = 0$。对于$0 < x < 1$，写出$\ln(1 - x^2) = \ln(1-x) + \ln(1+x)$，并利用$2 - \varphi = \psi$和$1 + x - \varphi x = 1 - \lambda x$。于是
$$ g(x) = -\psi x^2 \ln x - (1-x)(1 - \lambda x) \ln(1-x) - (1 - x^2) \ln(1+x) . $$ {#eq:sunf-g}
导数中没有对数的项是$-\psi x + (1 - \lambda x) - (1 - x) = (1 - \psi - \lambda) x = 0$。由于$1 + \lambda = \varphi$，
$$ g'(x) = -2 \psi x \ln x + (\varphi - 2 \lambda x) \ln(1-x) + 2x \ln(1+x) . $$ {#eq:sunf-g-one}
再求两次导数，利用$\varphi - 2\lambda = \psi$，得到
$$ g'''(x) = -\frac{2\psi}{x} + \frac{2\lambda}{1-x} - \frac{\psi}{(1-x)^2} + \frac{4 + 2x}{(1+x)^2} . $$
乘以$x (1-x)^2 (1+x)^2$（它在$(0, 1)$上为正），并利用@eq:sunf-golden。结果是多项式
$$ N(x) = -2\psi + 3 \varphi x - 4x^2 - \varphi x^3 . $$
在$(0, 1)$上，$N''(x) = -8 - 6 \varphi x < 0$，所以$N$是严格凹的。它的值为$N(0) = -2\psi < 0$、$N(\frac 12) = 0.46\ldots > 0$和$N(1) = 4\varphi - 8 < 0$。因此$N$，从而$g'''$，在$(0, 1)$内恰有两个零点。

*第二步：已知的零点。* 由@eq:sunf-golden，$h(\lambda^2) = h(1 - \lambda) = h(\lambda)$，以及$\varphi \lambda = 1$。所以$g(\lambda) = 0$。把$\ln(1 - \lambda) = 2 \ln \lambda$和$\ln(1 + \lambda) = \ln \varphi = -\ln \lambda$代入@eq:sunf-g-one。得到
$$ g'(\lambda) = \big( -2 \psi \lambda + 2 \varphi - 4 \lambda^2 - 2 \lambda \big) \ln \lambda = 0 , $$
这是因为$\psi \lambda + \lambda = (3 - \varphi) \lambda = 3\lambda - 1 = 3\varphi - 4$和$\varphi - 2 \lambda^2 = \varphi - 2(2 - \varphi) = 3\varphi - 4$。另外，对$x \to 0$有$g'(x) \to 0$。所以$g$在$g'(0) = 0$处有单侧导数，且$g'$在$[0, 1)$上连续。

*第三步：两端附近。* 当$x \to 0$时，在@eq:sunf-g中，最后两项是$x + (\frac 12 - \varphi) x^2 + O(x^3)$和$-x + \frac 12 x^2 + O(x^3)$。所以$g(x) = x^2 \big( \psi \ln \frac 1x - \lambda + O(x) \big)$，并且对所有充分小的$x > 0$，它都是正的。当$x = 1 - s$且$s \to 0$时，@eq:sunf-g的第一项和第三项是$O(s)$，第二项是$s (\psi + \lambda s) \ln \frac 1s$。所以对所有充分小的$s > 0$，$g(1 - s) = s \big( \psi \ln \frac 1s + O(1) \big)$都是正的。

*第四步：没有其他零点。* 假设对某个$x_0 \ne \lambda$在$(0, 1)$中，有$g(x_0) \le 0$。若$x_0 < \lambda$，则$g$在$(0, x_0]$中有零点，因为它在0附近为正。若$x_0 > \lambda$，则它在$[x_0, 1)$中有零点，因为它在1附近为正。所以$g$在$[0, 1]$中至少有四个零点：点$0$、$\lambda$、1和一个新的零点。由罗尔定理，$g'$在每两个相邻零点之间都有一个零点，并且它在$0$和$\lambda$处也等于零。这使$g'$在$[0, 1)$中有五个零点。于是$g''$在$(0, 1)$中至少有四个零点，而$g'''$至少有三个零点。这与第一步矛盾。所以$g > 0$在$(0, 1)$上除$\lambda$外成立。
:::

## 两个变量

::: lemma lem:sunf-two-variables (乘积的熵)
对所有$x, y \in [0, 1]$，
$$ h(xy) \ge \frac{\varphi}{2} \big( x \, h(y) + y \, h(x) \big) . $$ {#eq:sunf-two-variables}
:::

::: proof
若$x = 0$或$y = 0$，则两边都是0。设$x, y > 0$。对$t \ge 0$，设$f(t) = e^t \, h(e^{-t})$。写出$x = e^{-s}$和$y = e^{-t}$，其中$s, t \ge 0$，并用$xy$除@eq:sunf-two-variables。它变成
$$ f(s + t) \ge \frac{\varphi}{2} \big( f(s) + f(t) \big) . $$

首先证明$f$是凹函数。对$t > 0$，级数$-\ln(1 - e^{-t}) = \sum_{j \ge 1} \frac 1j e^{-jt}$给出
$$ \ln 2 \cdot f(t) = t + (e^t - 1) \sum_{j \ge 1} \frac{e^{-jt}}{j} = t + 1 - \sum_{j \ge 1} \frac{e^{-jt}}{j(j+1)} , $$
因为在第一个乘积中，$e^{-(j-1)t}$的系数是$\frac 1j$，而$e^{-jt}$的总系数是$\frac{1}{j+1} - \frac 1j$。在$t = 0$处，右边是$1 - 1 = 0 = f(0)$。每个函数$-e^{-jt}$都是凹函数，而凹函数的收敛和仍是凹函数。所以$f$在$[0, \infty)$上为凹。

现在设$u = \frac{s+t}{2}$。对$e^{-u}$求导，除以$e^{-2u}$，@lem:sunf-entropy-inequality给出$f(2u) \ge \varphi f(u)$。由凹性，$f(u) \ge \frac 12 (f(s) + f(t))$。这两步合起来就是所求结论。
:::

## 适用于所有集合族的常数

::: theorem thm:sunf-gilmer (Gilmer 的方法，常数 ψ)
设 $\mathcal{F}$ 是一个有限的并集闭家族，包含至少一个非空集合。则某个点至少出现在 $\psi \, \lvert \mathcal{F} \rvert$ 个 $\mathcal{F}$ 的集合中，其中 $\psi = \frac{3 - \sqrt 5}{2} = 0.38196\ldots$
:::

::: proof
计划：假设所有频率都小于 $\psi$。逐点揭示一个随机联合点。在每一步中，其熵至少等于单个随机成员的熵，且在某一步中更大。这与规则1相矛盾。

我们称所有成员的并集中的点为$1, \dots, n$，记作$n \ge 1$。如果$\mathcal{F}$只有一个成员，则该成员非空，其上的点频率为1。因此设$\lvert \mathcal{F} \rvert \ge 2$，并假设每个点$i$的频率为$p_i < \psi$。

*第一步，随机集合。* 设$A$和$B$是$\mathcal{F}$中独立的均匀随机成员，且设$U = A \cup B$。若$i \in A$成立，则令$A_i = 1$；否则令$A_i = 0$，并设$A_{<i} = (A_1, \dots, A_{i-1})$。同样地定义$B_i$、$B_{<i}$、$U_i$和$U_{<i}$。列表$U_{<i}$是关于对$(A_{<i}, B_{<i})$的函数。由链式法则和规则4，
$$ H(U) = \sum_{i=1}^n H(U_i \mid U_{<i}) \ge \sum_{i=1}^n H(U_i \mid A_{<i}, B_{<i}) . $$ {#eq:sunf-union-chain}

*第二步，一个点。* 固定 $i$。对每个以正概率取到的 $A_{<i}$ 的值 $\alpha$，令 $q(\alpha) = \mathbb{P}(A_i = 0 \mid A_{<i} = \alpha)$。由于 $B$ 与 $A$ 分布相同，因此也具有 $\mathbb{P}(B_i = 0 \mid B_{<i} = \beta) = q(\beta)$。我们有 $U_i = 0$ 当且仅当 $A_i = 0$ 且 $B_i = 0$。集合 $A$ 和 $B$ 是独立的，所以
$$ \mathbb{P}(U_i = 0 \mid A_{<i} = \alpha, \, B_{<i} = \beta) = q(\alpha) \, q(\beta) . $$
设$x = q(A_{<i})$和$y = q(B_{<i})$。这两个是来自$[0, 1]$的独立随机数，具有相同的分布。最后一个公式与@lem:sunf-two-variables给出
$$ H(U_i \mid A_{<i}, B_{<i}) = \mathbb{E}[h(xy)] \ge \frac{\varphi}{2} \, \mathbb{E}\big[ x \, h(y) + y \, h(x) \big] = \varphi \, \mathbb{E}[x] \, \mathbb{E}[h(x)] . $$
最后一步使用了$x$和$y$的独立性。这里$\mathbb{E}[x] = \mathbb{P}(A_i = 0) = 1 - p_i$和$\mathbb{E}[h(x)] = H(A_i \mid A_{<i})$由条件熵的定义得出。
$$ H(U_i \mid A_{<i}, B_{<i}) \ge \varphi (1 - p_i) \, H(A_i \mid A_{<i}) . $$ {#eq:sunf-one-point}

*第3步，求和。* 由$p_i < \psi$得$\varphi (1 - p_i) > \varphi (1 - \psi) = \varphi \lambda = 1$。数字$H(A_i \mid A_{<i})$均不小于0，它们的和为$H(A) = \log_2 \lvert \mathcal{F} \rvert > 0$。因此至少有一个为正数，且@eq:sunf-union-chain与@eq:sunf-one-point给出
$$ H(U) \ge \sum_{i=1}^n \varphi (1 - p_i) \, H(A_i \mid A_{<i}) > \sum_{i=1}^n H(A_i \mid A_{<i}) = \log_2 \lvert \mathcal{F} \rvert . $$
但$\mathcal{F}$是并集封闭的，所以$U$的所有值都是$\mathcal{F}$的成员。根据规则1，$H(U) \le \log_2 \lvert \mathcal{F} \rvert$。这与规则1矛盾。
:::

数$\psi$是无理数，而频率是有理数。因此，该定理中的点的频率严格大于$\psi$。

::: example ex:sunf-hundred (一百个集合)
在含有100个成员的并集封闭族中，该定理给出一个点，使其至少出现在$38.196\ldots$个成员中，因此至少出现在39个成员中。该猜想说是50个。
:::

::: pitfall pit:sunf-infinite (该族必须是有限的)
对于无限族，无法计算频率，人们可能会要求某个点出现在无限多个成员中。但这可以不成立。对$k \ge 1$，令$A_k$为无限集$\{k, k+1, k+2, \dots\}$。两个这样的集合的并集是较大的那个，所以该族是并集封闭的。但每个点$i$只出现在$i$个集合中，即出现在$A_1, \dots, A_i$中。
:::

## 除此之外还知道什么

常数$\psi$是这个证明能达到的极限，因为该证明也适用于仅近似满足并集封闭性的族；对这类族，$\psi$是真实界。Z. Chase 和 S. Lovett 把这一点精确化了[@chaselovett2022]。存在$[n]$的子集族，其中几乎所有对$A, B$都满足$A \cup B$在该族中，且所有频率都接近$\psi$（@exr:sunf-nearly-closed）。所以要得到更好的常数，需要一种不适用于这些族的论证。

成员$A$和$B$不必独立。W. Sawin 证明，适当的依赖关系可给出一个略大于$\psi$的常数；L. Yu 计算出了这样的常数，约为$0.38234$[@yu2023]。S. Costa 和 A. Sadhu 于2026年10月1日的一篇预印本声称该常数为$0.38288$[@costasadhu2026]。该文未经同行评审，本章不使用它。从该结果到$\frac 12$的那一步仍是未解决的问题。

::: check chk:sunf-union-closed
1. 族$\mathcal{F}$的成员为$\{1, 2\}$、$\{3, 4\}$和$\{1, 2, 3, 4\}$。它是并集封闭的吗？找出所有频率。
2. @thm:sunf-gilmer的证明在哪里用到了$\mathcal{F}$是并集封闭的这一性质？
3. 设有限并集封闭族中的所有点都有相同的频率$p$。该定理对$p$说明了什么？
:::
