---
title: 练习
---

::: exercise exr:tfr-induction-facts {level=1}
用超限归纳法证明以下各命题，并可用@prop:tfr-induction-three的三种情况。

1. 设$F(0) = \emptyset$、$F(\alpha + 1) = F(\alpha) \cup \{F(\alpha)\}$，且对极限$\lambda$，有$F(\lambda) = \bigcup_{\beta < \lambda} F(\beta)$。则对每个$\alpha$，$F(\alpha) = \alpha$。
2. 设$g(0) = 1$、$g(\alpha + 1) = g(\alpha) + 1$，且对极限$\lambda$，有$g(\lambda) = \lambda$。计算$g(3)$、$g(\omega)$和$g(\omega + 2)$。然后证明：对每个$\alpha < \omega$，$g(\alpha) = \alpha + 1$成立；对每个$\alpha \ge \omega$，$g(\alpha) = \alpha$成立。
:::

::: exercise exr:tfr-ranks-small {level=1}
在集合$A = \{1, 2, \dots, 12\}$上，当$y$整除$x$且$y \ne x$时，设$y \mathrel{R} x$。

1. 依照@sec:tfr-well-founded的规则，计算$A$中每个元素的秩。
2. 从$12$给出最长的递减链。
3. 证明$n$的秩等于$n$的素因子个数（含重数）。
:::

::: exercise exr:tfr-which-well-founded {level=1}
哪些关系是良基的？对于每一个不是良基的关系，给出一个非空集合，其中没有最小元素。

1. $y \mathrel{R} x \iff y > x$，关于$\omega$。
2. $y \mathrel{R} x \iff y \subsetneq x$，在$\omega$的有限子集集合上。
3. $y \mathrel{R} x \iff y = x + 1$，关于$\omega$。
4. $y \mathrel{R} x \iff |y| < |x|$，在整数集上，其中$|y|$是绝对值。
5. $\in$ 在任意集合上。
6. 一个无环的有限关系$x_0 \mathrel{R} x_1 \mathrel{R} \dots \mathrel{R} x_k \mathrel{R} x_0$，具有$k \ge 0$。证明你的答案。
:::

::: exercise exr:tfr-which-extensional {level=1}
下列哪些关系是扩展性的（@def:tfr-extensional）？

1. $<$在$\omega$上。
2. $\in$，在集合$\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$上。
3. $\in$，在集合$\{\{\emptyset\}, \{\{\emptyset\}\}\}$上。
4. $\{1, 2, 3, 6\}$上的真整除关系。
5. $\{1, 2, 4, 8\}$上的真整除关系。
:::

::: exercise exr:tfr-wf-induction-proof {level=2}
证明@prop:tfr-well-founded-induction。然后用它证明：如果$R$在$A$上是良基的，$F$和$F'$是$A$上的函数，且对每个$x$都有$F(x) = G(x, F \restriction \operatorname{pred}_R(x))$和$F'(x) = G(x, F' \restriction \operatorname{pred}_R(x))$，那么$F = F'$。
:::

::: exercise exr:tfr-descending {level=2}
设$R$是集合$A$上的一个关系。

1. 若$R$是良基的，则在$A$中不存在序列$(x_n)_{n \in \omega}$，使得对每个$n$都有$x_{n+1} \mathrel{R} x_n$。
2. 假设$R$不是良基的，并设$X$是$A$的非空子集，它没有最小元。按第1部分的方法构造一个序列：先选$x_0$，然后由$x_n$依次选出每个$x_{n+1}$。说明构造时做了哪些选择。第七章给出了允许这些选择的原则，即依赖选择公理。
3. 证明：对于有限集合$A$，无需选择公理：$R$是良基的当且仅当它没有环。
:::

::: exercise exr:tfr-iterates {level=2}
设$f$和$g$为正常函数。

1. 证明$f \circ g$是正常的。
2. 证明若$f(\alpha) > \alpha$，则迭代$f^n(\alpha)$严格递增，因此其上确界是一个极限序数。
3. 对于$f(\alpha) = \omega + \alpha$，计算$n \le 3$中各项迭代$f^n(1)$及它们的上确界。与$\sup_n f^n(0)$比较。
4. 对于$h(\alpha) = \alpha + 1$，计算$\sup_n h^n(0)$。它是$h$的不动点吗？@thm:tfr-fixed-point的哪条假设不成立？
:::

::: exercise exr:tfr-hf-ranks {level=2}
每个集合上的成员关系都是良基的，所以传递有限集$T$的每个元素在$(T, \in)$中都有一个秩。

1. 证明$x$的秩与包含$x$的传递集$T$无关。
2. 计算$\emptyset$、$\{\emptyset\}$、$\{\{\emptyset\}\}$、$\{\emptyset, \{\emptyset\}\}$和$\{\{\{\emptyset\}\}\}$的秩。
3. 证明自然数$n$的秩为$n$。
4. 证明：遗传有限集的秩为$n$，当且仅当它属于$H_{n+1}$而不属于$H_n$，其中$H_n$是@sec:zfc-hereditarily-finite中的集合。
:::

::: exercise exr:tfr-which-normal {level=2}
下列哪些类函数是正规的？对每一个不是正规的，指出@def:tfr-normal的哪条条件不成立。

1. $f(\alpha) = \alpha + 2$.
2. $f(0) = 5$, $f(\alpha + 1) = f(\alpha) + 1$, $f(\lambda) = \sup_{\beta < \lambda} f(\beta)$.
3. $f(0) = 0$, $f(\alpha + 1) = f(\alpha) + 2$, $f(\lambda) = \sup_{\beta < \lambda} f(\beta) + 1$.
4. $f(\alpha) = \sup \{\beta + 1 : \beta < \alpha\}$.
:::

::: exercise exr:tfr-recursion-proof {level=3}
证明@thm:tfr-recursion-wf。称集合$D \subseteq A$是向下封闭的，如果由$y \mathrel{R} x$和$x \in D$可推出$y \in D$。称函数$g$为近似，如果它的定义域是向下封闭的集合$D$，并且对每个$x \in D$都有$g(x) = G(x, g \restriction \operatorname{pred}_R(x))$。

1. 证明：两个逼近在它们定义域的交集上取值相同。
2. 对于$x \in A$，设$\downarrow x$是包含$x$的向下封闭最小集合。证明它存在，并用@prop:tfr-well-founded-induction证明每个$x$都有一个定义域为$\downarrow x$的逼近。
3. 证明这些近似值的并集就是定理中的函数$F$，且该函数是唯一的。
4. 指出证明中哪里用到了替换公理。
:::

::: exercise exr:tfr-fixed-point-proof {level=3}
证明 @thm:tfr-fixed-point。设 $f$为正常且 $\beta = \sup_n f^n(\alpha)$。

1. 证明$f(\beta) = \beta$，在文本所列的两种情形中：迭代过程在不动点处停止，或迭代序列严格递增。
2. 证明$\alpha \le \beta$，并且每个不动点$\delta \ge \alpha$都满足：对每个$n$都有$f^n(\alpha) \le \delta$。由此得出，$\beta$是$\ge \alpha$的最小不动点。
3. 设$S$是非空的不动点集。证明$\sup S$是不动点。$S$有最大元的情况单独处理。
4. 证明存在一个正常函数$g$，其值为$f$的不动点，且按递增顺序排列。
:::

::: exercise exr:tfr-mostowski-proof {level=3}
完成@thm:tfr-mostowski的证明。设$R$在$A$上是良基且外延的，并设$\pi$和$T$如证明中所述。

1. 证明$\pi$是单射。对满足如下条件的$x$组成的集合应用@prop:tfr-well-founded-induction：对每个$y \in A$，$\pi(x) = \pi(y)$可推出$x = y$。
2. 证明$\pi(y) \in \pi(x)$蕴含$y \mathrel{R} x$。
3. 设$T'$是传递集，$\sigma : A \to T'$是到$y \mathrel{R} x \iff \sigma(y) \in \sigma(x)$的双射。证明对每个$x$都有$\sigma(x) = \{\sigma(y) : y \mathrel{R} x\}$。由此得出$\sigma = \pi$和$T' = T$。
:::

::: exercise exr:tfr-collapse-omega {level=3}
1. 计算$(\omega, <)$的莫斯托夫斯基坍缩。用归纳法证明你的答案。
2. 在$\omega$上，设$\prec$为序$1 \prec 2 \prec 3 \prec \dots \prec 0$：正整数上的通常序，其中$0$位于所有正整数之后。计算$(\omega, \prec)$的坍缩及其像。
3. 给$\omega \times \omega$赋予字典序。计算点$(1, 0)$、点$(1, 3)$和点$(2, 0)$的坍缩。
:::

::: exercise exr:tfr-hartogs {level=4 source=hartogs1915}
本题证明哈托格斯定理，且不使用选择公理。设$X$为一个集合。

1. 证明：$(Y, <)$（其中$Y \subseteq X$，且$<$是$Y$上的良序）构成集合$W(X)$，可由$\mathcal{P}(X) \times \mathcal{P}(X \times X)$由分离公理得到。
2. 将$W(X)$中的每一对映到它的序型，即它的莫斯托夫斯基坍缩（@ex:tfr-collapse-well-order）的像。用替换公理证明这些序型构成集合$h(X)$。
3. 证明：$h(X)$是这样的序数$\alpha$组成的集合：存在单射$\alpha \to X$；$h(X)$是序数；且不存在单射$h(X) \to X$。
4. 假设对任意两个集合$A$和$B$，存在单射$A \to B$或单射$B \to A$。证明每个集合都可以良序化。
5. 读注释中关于哈托格1915年论文的摘要。他在哪套公理系统中工作？他的结果说明了集合的可比性和选择公理的什么关系？
:::

::: exercise exr:tfr-cantor-derived {level=4 source=cantor1883}
对于实数的一个闭集$P$，其导集$P'$是它的极限点集合。这些是$x$，使得围绕$x$的每一个开区间都包含$P$中的一个点，且该点不同于$x$。定义$P^{(0)} = P$、$P^{(\alpha + 1)} = (P^{(\alpha)})'$和$P^{(\lambda)} = \bigcap_{\beta < \lambda} P^{(\beta)}$用于极限$\lambda$。

1. 对于$P = \{0\} \cup \{1/n : n \ge 1\}$，计算$P'$和$P''$。证明$P = \{0\} \cup \{1/m + 1/n : m, n \ge 1\}$是闭集，并计算$P'$、$P''$和$P'''$。
2. 证明每个$P^{(\alpha)}$都是闭集，并且当$\alpha \le \beta$时，$P^{(\beta)} \subseteq P^{(\alpha)}$成立。
3. 证明：若$P^{(\alpha + 1)} = P^{(\alpha)}$，则对每个$\beta \ge \alpha$都有$P^{(\beta)} = P^{(\alpha)}$。
4. 证明：存在可数序数$\alpha$，使得$P^{(\alpha + 1)} = P^{(\alpha)}$成立。将每个满足$P^{(\alpha + 1)} \ne P^{(\alpha)}$的$\alpha$对应到端点是有理数的区间，该区间与$P^{(\alpha)}$恰好有一个交点，并证明这个映射是单射。
5. 读注释中关于康托尔点集论文的内容。康托尔用哪些数来索引导集？迭代导出了关于闭集的哪个定理？
:::

::: exercise exr:tfr-collapse-compute {level=2 compute=true}
在$A = \{a, b, c, d, e, f\}$上，设$R$由以下数对组成：
$$ a \mathrel{R} b , \quad b \mathrel{R} c , \quad a \mathrel{R} d , \quad b \mathrel{R} d , \quad a \mathrel{R} e , \quad c \mathrel{R} e , \quad d \mathrel{R} f , \quad e \mathrel{R} f . $$

1. 计算秩时使用@alg:tfr-rank，并验证$R$是扩展性的。
2. 计算每个点作为集合的坍缩$\pi(x)$，并求其Ackermann码@alg:tfr-collapse。
3. 添加一个点 $g$ 与 $a \mathrel{R} g$。关系是否仍具扩展性？$g$ 的代码是什么？
:::
