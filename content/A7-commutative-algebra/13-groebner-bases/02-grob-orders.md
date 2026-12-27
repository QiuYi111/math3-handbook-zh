---
title: 单项式序
---

除法需要知道哪个项在前。有多个变量时，就有选择的余地。

::: definition def:grob-monomial-order (单项式序)
$P$上的**单项式序**是$P$的单项式上的全序，满足两个性质。

1. 若$x^\alpha > x^\beta$，则对每一个单项式$x^\gamma$都有$x^\alpha x^\gamma > x^\beta x^\gamma$。
2. 对每个单项式$x^\alpha$，都有$x^\alpha \ge 1$。
:::

::: lean def:grob-monomial-order
:::

若$x^\beta$整除$x^\alpha$，则$x^\alpha \ge x^\beta$：将$x^{\alpha - \beta} \ge 1$乘以$x^\beta$即可。对$n = 1$，只有一种单项式序，即$1 < x < x^2 < \cdots$。对$n \ge 2$，我们使用三种序。设$\alpha \ne \beta$，并设$|\alpha| = \alpha_1 + \dots + \alpha_n$为$x^\alpha$的次数。

- *字典序*（lex）：当$\alpha - \beta$的第一个非零分量为正时，有$x^\alpha > x^\beta$。这是 A4 第 11 章中的序。
- *分次字典序*（grlex）：当$|\alpha| > |\beta|$时，有$x^\alpha > x^\beta$；或者当$|\alpha| = |\beta|$时，按字典序有$x^\alpha > x^\beta$。
- *反序格雷词序*（grevlex）：当 $x^\alpha > x^\beta$ 大于 $|\alpha| > |\beta|$，或者 $|\alpha| = |\beta|$ 成立且 $\alpha - \beta$ 的最后一个非零项为负数时。

每条规则只看$\alpha - \beta$和一个数的符号，而这个符号随$\alpha - \beta$的符号变化。这种关系是传递的，因为满足$x^\alpha > x^\beta$的那些$\alpha - \beta$构成的集合对加法封闭。对于字典序，设$u$和$v$都在这个集合里。$u + v$的第一个非零分量位于$u$和$v$的第一个非零分量位置中较小的那个，并且为正。对于 grlex 和 grevlex，次数相加。若两个次数都是$0$，grlex 就化为字典序。在 grevlex 中，$u + v$的最后一个非零分量此时位于两个位置中较大的那个，并且为负。性质 1 成立，是因为$\gamma$抵消了；性质 2 成立，是因为$\alpha - 0$没有负分量。这三种序都满足$x_1 > x_2 > \dots > x_n$。

在字典序中，$x > y^{100}$。分次序先比较次数，所以在分次序中$y^{100} > x$。在二元情形，grlex 与 grevlex 相同：次数相等时，$\alpha - \beta$的分量是$a, -a$，两种规则都只需判断$a > 0$是否成立。从三个变量起，两者就不同了。在 grlex 中，$xz > y^2$，因为$xz$中$x$的幂更高。在 grevlex 中，$y^2 > xz$，因为$y^2$中$z$的幂更低。@fig:grob-orders说明了这一点。

::: figure fig:grob-orders {fig=a7-grob-orders width=0.95}
单项式$x^ay^b$在（a）和（b）中画在$(a, b)$处，数字从最小的单项式开始数。（a）$x$和$y$中次数不超过$3$的十个单项式，按字典序排列。（b）同样的单项式按 grlex 排列，在这里它与 grevlex 相同。（c）和（d）是$x, y, z$中次数为$2$的六个单项式，分别按 grlex 和 grevlex 排列。斜杠标出$xz$和$y^2$，它们交换了位置。
:::

::: proposition prop:grob-well-ordered (单项式序是良序)
固定一个单项式顺序于$P$。每一个非空的单项式集合都有最小元素。因此不存在无限序列$x^{\alpha(1)} > x^{\alpha(2)} > \cdots$。
:::

::: proof
设$M$为一个非空的单项式集合。根据迪克森引理（A4，@thm:noeth-dickson），$M$中有限多个元素$m_1, \dots, m_s$生成理想$(M)$。每一个$m \in M$都是某个$m_i$的倍数（A4，@lem:noeth-monomial-membership），因此$m \ge m_i$。$m_1, \dots, m_s$中的最小者即是$M$中的最小元素。无限递减序列将是一个没有最小元素的集合。
:::

::: lean prop:grob-well-ordered
:::

在$k[x, y]$的字典序中，$x$之下有无穷多个单项式，即$y$的所有幂。该命题仍说明每次下降都会停止，但没有给出步数的上界。性质 2 是必需的：若$1 > x$，则$1 > x > x^2 > \cdots$永不终止。

## 首项

::: definition def:grob-leading-term (首项)
固定一个单项式顺序，且设$f \in P$非零。多项式$f$的**首项**是其单项式中最大的一项。我们记作$\mathrm{LT}(f) = \mathrm{LC}(f)\,\mathrm{LM}(f)$，其中*首项单项式*$\mathrm{LM}(f)$的系数为$1$，*首项系数*$\mathrm{LC}(f) \in k$不为零。
:::

::: lean def:grob-leading-term
:::

所以$\mathrm{LT}(f)$包含系数。零多项式没有首项。对$f = 2xz - 3y^2$，在字典序和 grlex 中首项是$2xz$，在 grevlex 中首项是$-3y^2$。

对于非零的 $f, g$，性质1给出 $\mathrm{LT}(fg) = \mathrm{LT}(f)\,\mathrm{LT}(g)$：最大单项式的乘积大于其他所有乘积。若满足 $f + g \ne 0$，则 $\mathrm{LM}(f + g)$ 至多等于 $\mathrm{LM}(f)$ 和 $\mathrm{LM}(g)$ 中的较大者；当首项相互抵消时，它恰好更小。

::: definition def:grob-initial-ideal (初始理想)
固定一种单项式序，设$I$是$P$的理想。**初始理想**$\operatorname{in}(I)$是由所有形如$\mathrm{LM}(f)$的单项式生成的单项式理想，其中$f \in I$非零。
:::

::: lean def:grob-initial-ideal
:::

A4 以字典序写出$\mathrm{LM}(I)$作为初始理想。初始理想取决于序。有$\operatorname{in}((0)) = (0)$，并且$\operatorname{in}(I) = P$当且仅当$I = P$。每个单项式$m \in \operatorname{in}(I)$都是$I$中某个元素的首项单项式。对某些$\mathrm{LM}(f)$整除$m$，且$m = \mathrm{LM}((m/\mathrm{LM}(f))\, f)$。

生成元的首项单项式不必生成$\operatorname{in}(I)$。对于$I = (xy - 1, y^2 - 1)$，单项式$x$由@eq:grob-hidden可知属于$\operatorname{in}(I)$，但不属于$(xy, y^2)$。

::: check chk:grob-orders
1. 将$x^3$、$xyz$、$y^4$、$xz^2$、$y^2z$按字典序（lex）、广义字典序（grlex）和广义反字典序（grevlex）从大到小排列。
2. 在三种序下分别求$f = 3x^2z^2 - 5xy^3 + 7x^3$的$\mathrm{LT}(f)$。
3. 对于$k[x, y]$的单项式，当一个的次数小于另一个时，称$x^\alpha$大于$x^\beta$，在次数相等时用字典序决定大小。@def:grob-monomial-order的哪一性质失效了？
:::
