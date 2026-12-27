---
title: 西格尔定理
---

一个接近 $1$ 的 $L(s, \chi)$ 的零点对应一个较小的 $L(1, \chi)$ 值。因此我们寻求这个值的下界。这个下界必须优于 $q$ 任意次幂的值，无论其指数多么小。

## 四个级数的乘积

两位实函数在第6.6节中给出了零点的排斥现象。我们再次取相同的四个函数，但现在是函数本身，而不是它们的对数导数。对于$D = -3$和$D = -4$，乘积从如下开始
$$ \zeta(s) \, L(s, \chi_{-3}) \, L(s, \chi_{-4}) \, L(s, \chi_{-3} \chi_{-4}) = 1 + \frac{1}{4^s} + \frac{1}{9^s} + \frac{4}{13^s} + \frac{1}{16^s} + \frac{2}{25^s} + \cdots $$
一个靠近$4$的$p \equiv 1 \pmod{12}$的零点，伴随着一个小的$0$值。所以我们寻找这个值的下界。它必须比@fig:ansg-four-factors的任何一个幂次都好，不管指数多小。

::: figure fig:ansg-four-factors {fig=t3-ansg-four-factors width=0.9}
$b(n)$的系数对应于$D = -3$和$D = -4$以及$n \le 200$。每个$n$均以圆圈标记，并带有$b(n) > 0$。没有负系数，且$13, 37, 61, 73, \dots$的素数取值为$4$。
:::

::: lemma lem:ansg-four-factors (四个因数)
设$\chi_1$对$q_1$及$\chi_2$对$q_2$为实字符，设$\chi_1 \chi_2$为其乘积，是一个对$q_1 q_2$的字符。对于$\sigma > 1$，令
$$ F(s) = \zeta(s) \, L(s, \chi_1) \, L(s, \chi_2) \, L(s, \chi_1 \chi_2) = \sum_{n = 1}^\infty \frac{b(n)}{n^s} . $$ {#eq:ansg-four-factors}

1. 所有$b(n)$都是实数，$b(n) \ge 0$，以及$b(1) = 1$。
2. 若$\chi_1$、$\chi_2$不是主部且不同的本原特征诱导出它们，则$F$在$\sigma > 0$上是全纯的，仅在$s = 1$处有一个一阶极点。该极点处的留数为$\lambda = L(1, \chi_1) L(1, \chi_2) L(1, \chi_1 \chi_2) > 0$。
:::

::: proof
*第一部分。* 我们将四个级数@lem:anpr-log-l相加。对于$\sigma > 1$，这得到一个$F(s)$的对数级数：
$$ \sum_p \sum_{k = 1}^\infty \frac{1 + \chi_1(p^k) + \chi_2(p^k) + \chi_1 \chi_2 (p^k)}{k \, p^{ks}} = \sum_p \sum_{k = 1}^\infty \frac{(1 + \chi_1(p^k))(1 + \chi_2(p^k))}{k \, p^{ks}} . $$
每个因子$1 + \chi_i(p^k)$是$0$、$1$或$2$。因此这是一个Dirichlet级数$G(s) = \sum_{n \ge 2} \frac{g(n)}{n^s}$，具有$g(n) \ge 0$。然后$F = e^G = \sum_m \frac{G^m}{m!}$。所有级数都绝对收敛，因此我们可以将它们相乘并合并相同$n$的项。这得到$b(n) \ge 0$。数值$1$仅来自$m = 0$，所以$b(1) = 1$。

*第二部分.* 由@lem:anzr-two-characters可知，字符$\chi_1 \chi_2$不是主字符。因此，后三个因子在$\sigma > 0$处是全纯的，且$\zeta(s)$在其简单极点处的留数为$1$。三个值在$1$处均为正，由@thm:anpr-lower-bound可知。
:::

此处无需说明$\chi_1 \chi_2$是原始的。例如$\chi_{-3} \chi_{-15}$是模$45$的特征。它在$3$的倍数处为$0$，其余情况下为$\chi_5$。@exr:ansg-local-factors通过欧拉乘积找出$b(p^k)$。

## 1 之后的值

下一个引理从下方给出这种乘积的下界。我们围绕点$2$展开，此时各系数呈现出符号。

::: lemma lem:ansg-disc (1 左侧的一个下界)
设$b_n \ge 0$，且$b_1 \ge 1$。设$f(s) = \sum b_n n^{-s}$在$\sigma > 1$处收敛，并设$\lambda \ge 0$。假设$f(s) - \frac{\lambda}{s - 1}$可以全纯延拓到包含圆盘$|s - 2| \le \frac43$的区域。设$B \ge 1$为它在圆周$|s - 2| = \frac43$上绝对值的一个上界。则对$\frac78 \le s < 1$成立。
$$ f(s) \ge \frac12 - \frac{\lambda}{1 - s} \, (16 B)^{6(1 - s)} . $$ {#eq:ansg-disc}
:::

::: proof
对$|s - 2| < 1$，我们写$f(s) = \sum_{m \ge 0} a_m (2 - s)^m$。$n^{-s}$的$m$阶导数是$(-\log n)^m n^{-s}$。所以
$$ a_m = \frac{(-1)^m}{m!} f^{(m)}(2) = \frac{1}{m!} \sum_{n = 1}^\infty \frac{b_n \log^m n}{n^2} \ge 0 , \qquad a_0 = f(2) \ge 1 . $$
此外$\frac{\lambda}{s - 1} = \frac{\lambda}{1 - (2 - s)} = \sum_m \lambda (2 - s)^m$。因此函数$f(s) - \frac{\lambda}{s - 1}$的系数为$a_m - \lambda$。它的级数在半径为$\frac43$的圆盘内收敛，且由柯西界得$|a_m - \lambda| \le B \big( \frac34 \big)^m$。

设$\frac78 \le s < 1$，所以$1 < 2 - s \le \frac98$。由于$\frac34 \cdot \frac98 = \frac{27}{32}$，满足$m \ge M$的项之和至多为$\frac{32}{5} B \big( \frac{27}{32} \big)^M$。在满足$m < M$的项中，我们略去所有$a_m$，只保留$a_0 \ge 1$：
$$ \sum_{m < M} (a_m - \lambda)(2 - s)^m \ge 1 - \lambda \sum_{m < M} (2 - s)^m = 1 - \lambda \, \frac{(2 - s)^M - 1}{1 - s} . $$
现在我们加上$\frac{\lambda}{s - 1} = -\frac{\lambda}{1 - s}$。分子中的$-1$被约去，于是
$$ f(s) \ge 1 - \frac{\lambda (2 - s)^M}{1 - s} - \frac{32}{5} B \Big( \frac{27}{32} \Big)^M . $$
设$M$为使最后一项不超过$\frac12$的最小整数。由于$\frac{1}{\log(32/27)} < 5.9$，我们有$M \le 5.9 \log(12.8 B) + 1 < 6 \log(16 B)$。最后，由$2 - s = 1 + (1 - s) \le e^{1 - s}$得$(2 - s)^M \le (16 B)^{6(1 - s)}$。
:::

我们需要$B$用于两个函数。在圆$|s - 2| = \frac43$上，有$|s - 1| \ge \frac13$和$\frac{|s|}{\sigma} \le \frac{3}{\sqrt 5} < 1.342$，即从原点引出的切线上的值。因此@eq:anch-l-tail给出$|L(s, \chi)| \le 1.342 \, q$对于$\chi \neq \chi_0$，以及$|L(1, \chi)| \le q$。同样地，$|\zeta(s)| \le \frac{1}{|s - 1|} + 1 + \frac{|s|}{\sigma} \le 5.342$也成立。故得$\big| \frac{\lambda}{s - 1} \big| \le 3 N$，其中$N$是模长的乘积。

- 对于$f(s) = \zeta(s) L(s, \chi)$，其中$\chi \neq \chi_0$是模$q$的实特征，系数为@lem:anpr-positive中的数$r(n) \ge 0$，且$\lambda = L(1, \chi)$。这里$N = q$，取$B = 16 q$就够了：
$$ \zeta(s) L(s, \chi) \ge \frac12 - \frac{L(1, \chi)}{1 - s} \, (256 \, q)^{6(1 - s)} . $$ {#eq:ansg-two-below}
- 对于@lem:ansg-four-factors第 2 部分的四个因子，有$N = (q_1 q_2)^2$，因为乘积的模为$q_1 q_2$。这里$5.342 \cdot 1.342^3 + 3 < 16$。所以取$B = 16 N$就够了：
$$ F(s) \ge \frac12 - \frac{\lambda}{1 - s} \, \big( 256 \, (q_1 q_2)^2 \big)^{6(1 - s)} . $$ {#eq:ansg-four-below}

在左侧$\le 0$的点$s \in [\frac78, 1)$处，留数$\lambda$不能很小。

## 定理

::: theorem thm:ansg-siegel (西格尔定理)
对每个$\varepsilon > 0$，存在一个数$C(\varepsilon) > 0$，使得对每个$q > 1$和每个模$q$的实本原特征$\chi$，有
$$ L(1, \chi) \ge C(\varepsilon) \, q^{-\varepsilon} . $$ {#eq:ansg-siegel}
:::

::: proof
设$\delta = \min\big( \frac{\varepsilon}{24}, \frac18 \big)$。我们问一个问题：是否存在模大于$1$的实本原特征，其 L 函数在区间$[1 - \delta, 1)$内有零点？

*情形 1：不存在这样的特征。* 设$\chi$是模$q > 1$的实本原特征。函数$L(s, \chi)$在$[1 - \delta, \infty)$上取实值且连续，在$s > 1$上为正，在$1 - \delta \le s \le 1$上无零点。所以$L(1 - \delta, \chi) > 0$。由@eq:anzf-negative得$\zeta(1 - \delta) < 0$。所以@eq:ansg-two-below在$s = 1 - \delta$处的左边为负，且
$$ L(1, \chi) \ge \frac{\delta}{2} \, (256 \, q)^{-6 \delta} \ge \frac{\delta}{2} \cdot 256^{-6\delta} \, q^{-\varepsilon} . $$ {#eq:ansg-case-one}

*情形 2：存在这样的特征。* 在给出$\chi$之前，我们选取满足要求的特征$\chi_1$，使其模$q_1$尽可能小，并选取$L(s, \chi_1)$的一个零点$\beta_1 \in [1 - \delta, 1)$。这三者都只依赖于$\varepsilon$。

设$\chi \neq \chi_1$是模$q > 1$的实本原特征。我们把@eq:ansg-four-below用于$\chi_1$和$\chi$在点$s = \beta_1$处的值。在该点$F(\beta_1) = 0$，因为$L(\beta_1, \chi_1) = 0$且其余因子有限。由于$1 - \beta_1 \le \delta$，我们得到
$$ L(1, \chi_1) \, L(1, \chi) \, L(1, \chi_1 \chi) = \lambda \ge \frac{1 - \beta_1}{2} \, \big( 256 \, (q_1 q)^2 \big)^{-6\delta} . $$
由上文，我们对每个模$Q$的特征$\psi \neq \chi_0$（@exr:ansg-upper-l-one）使用$|L(1, \psi)| \le \log Q + 2$。所以
$$ L(1, \chi) \ge \frac{1 - \beta_1}{2 \, (\log q_1 + 2)(\log(q_1 q) + 2)} \, (256 \, q_1^2)^{-6\delta} \, q^{-12\delta} . $$ {#eq:ansg-case-two}
这里$q^{-12\delta} \ge q^{-\varepsilon/2}$。对数带来的损失很小：$\log(q_1 q) + 2 \le \big( \log q_1 + 2 + \frac2\varepsilon \big) q^{\varepsilon/2}$，因为当$y = q^{\varepsilon/2}$时$\log y \le y$。因此$L(1, \chi) \ge C q^{-\varepsilon}$，其中$C > 0$依赖于$\varepsilon$、$q_1$和$\beta_1$，但不依赖于$\chi$。

*特征$\chi_1$本身。* 数$L(1, \chi_1)$是正的。若把$C$换成$C$和$L(1, \chi_1) \, q_1^\varepsilon$中较小的那个，则@eq:ansg-siegel对$\chi = \chi_1$也成立。
:::

这就是**关于 L 函数的西格尔定理**。

::: example ex:ansg-quarter (一个四分之一时的两种情形)
设$\varepsilon = \frac14$，所以$\delta = \frac{1}{96}$。问题是，是否有某个$L(s, \chi)$满足$1 - \frac{1}{96} \le s < 1$的零点？

在情形 1 中，不等式@eq:ansg-case-one变为$L(1, \chi) \ge \frac{1}{192} (256 q)^{-1/16} = \frac{1}{192 \sqrt 2} \, q^{-1/16}$。当$q = 163$时，其值为$0.00268$，而实际值为$0.2461$。所以这里取$C\big( \frac14 \big) = \frac{1}{272}$就够了。

在情形 2 中，存在模数$q_1$和零点$\beta_1 \ge 1 - \frac{1}{96}$，且@eq:ansg-case-two表明
$$ L(1, \chi) \ge \frac{1 - \beta_1}{2 \sqrt 2 \, (\log q_1 + 2)(\log(q_1 q) + 2)} \cdot \frac{1}{(q_1 q)^{1/8}} . $$
当$q$较大时，这是一个不错的界。但我们不知道$q_1$和$\beta_1$的值，因为尚未发现这样的零点。
:::

::: check chk:ansg-siegel
1. 在情形 2 中，为什么不能在四个函数的乘积中取$\chi = \chi_1$？
2. 证明选取模数尽可能小的$q_1$。这有必要吗？
3. 如果乘积$F(s)$中不含$\zeta(s)$，哪一步会失败？
:::
