---
title: 勒贝格-斯蒂尔切斯测度
---

递增函数$F$可以给区间$(a, b]$赋予权重$F(b) - F(a)$，就像N3中Riemann积分和Stieltjes积分那样。在$F$平坦的地方，区间没有权重；在$F$跳跃的地方，单个点带有权重。本节把这种权重变成测度。@fig:omeas-stieltjes展示了一个既有光滑部分又有两个跳跃的函数$F$，以及由它产生的测度。

::: figure fig:omeas-stieltjes {fig=n6-omeas-stieltjes width=0.95}
左图：$F(x) = \frac14\big(1 - \cos\frac{\pi x}{3}\big) + 0.3\,[x \ge 1] + 0.2\,[x \ge 2]$在$[0, 3]$上，在$0$之前$F = 0$，在$3$之后$F = 1$。在每次跳跃处，实心点是$F(x)$，空心点是左极限。右图：测度$\mu_F$，由$(0, 3)$上的密度$F'(x) = \frac{\pi}{12} \sin\frac{\pi x}{3}$，加上位于$1$处的点质量$0.3$和位于$2$处的点质量$0.2$组成。
:::

对于这个$F$，区间$(0.5, 2]$得到
$$ \mu_F((0.5, 2]) = F(2) - F(0.5) = 0.875 - 0.0335 = 0.8415. $$
点质量在其中贡献了$0.5$。区间$(0.5, 2)$不含$2$处的质量，得到的是$0.6415$。

## 右连续性

哪些函数可以给出测度？假设$\mu$是定义在Borel集上的测度，在有界集上有限，且对所有$a < b$都有$\mu((a, b]) = F(b) - F(a)$。那么$F$是递增的。区间$(a, b + \frac1n]$递减到$(a, b]$，所以由从上连续性得$F(b + \frac1n) \to F(b)$：$F$右连续。区间$(b - \frac1n, b]$递减到$\{b\}$，所以
$$ \mu(\{b\}) = F(b) - F(b-), $$ {#eq:omeas-atom}
这就是$F$在$b$处的跳跃大小。这些条件就是我们所需要的一切。

::: definition def:omeas-stieltjes (勒贝格-斯蒂尔切斯测度)
设$F : \mathbb{R} \to \mathbb{R}$递增且右连续。$F$的**勒贝格-斯蒂尔切斯测度**是$\mathbb{R}$的Borel集上的测度$\mu_F$，满足
$$ \mu_F((a, b]) = F(b) - F(a) \quad \text{for all } a < b. $$ {#eq:omeas-stieltjes}
:::

## 存在性与唯一性

::: theorem thm:omeas-stieltjes (勒贝格-斯蒂尔切斯测度)
1. 对每个递增的右连续函数$F : \mathbb{R} \to \mathbb{R}$，恰有一个Borel测度$\mu_F$满足@eq:omeas-stieltjes。两个这样的函数$F$和$G$给出相同的测度，当且仅当$F - G$是常数。
2. $\mathbb{R}$上每个在有界集上有限的Borel测度$\mu$，都是其分布函数对应的$\mu_F$。
$$ F_\mu(x) = \mu((0, x]) \text{ for } x \ge 0, \qquad F_\mu(x) = -\mu((x, 0]) \text{ for } x < 0. $$ {#eq:omeas-distribution-function}
:::

证明先在@sec:omeas-extension中$\mathcal{A}$所成的代数上定义$\mu_0$，再把它延拓。只需处理$\mu_0$的可数可加性，而这正是@thm:omeas-interval中区间链的证明，只是用$F$代替了长度。

::: proof
*预测度。*通过$F(\infty) = \lim_{x \to \infty} F(x)$和$F(-\infty) = \lim_{x \to -\infty} F(x)$来延拓$F$，因为$F$递增，这两个极限在$[-\infty, \infty]$中存在。对不交并$A = \bigcup_{i=1}^{p} (a_i, b_i]$，令$\mu_0(A) = \sum_i (F(b_i) - F(a_i))$。沿$(a, b]$的分解求和会相消，得到$F(b) - F(a)$；而$A$的两种写法有共同的加细，所以$\mu_0$定义良好且有限可加。

可数可加性。设$(a, b] = \bigcup_j (a_j, b_j]$，为一个不相交并集，先考虑$a, b$有限的情况。对每个$n$，前$n$个部分互不相交且位于$(a, b]$内，因此有限可加性给出$\sum_{j \le n} (F(b_j) - F(a_j)) \le F(b) - F(a)$，在极限情况下得到$\sum_j \mu_0((a_j, b_j]) \le \mu_0((a, b])$。

对于另一个不等式，固定$\varepsilon > 0$。这里使用右连续性。选择$\delta > 0$与$F(a + \delta) - F(a) < \varepsilon$，并对每个$j$选择$\eta_j > 0$与$F(b_j + \eta_j) - F(b_j) < \varepsilon 2^{-j}$。开区间$(a_j, b_j + \eta_j)$覆盖紧区间$[a + \delta, b]$，因此其中有限多个足以覆盖。如同证明@thm:omeas-interval一样，从中选出一个链$(\alpha_1, \beta_1), \dots, (\alpha_N, \beta_N)$，满足$\alpha_1 < a + \delta$、$\beta_N > b$和$\alpha_{i+1} < \beta_i$。由于$F$是递增的，故$F(\beta_i) - F(\alpha_{i+1}) \ge 0$和
$$ F(b) - F(a + \delta) \le F(\beta_N) - F(\alpha_1) \le \sum_{i=1}^{N} \big(F(\beta_i) - F(\alpha_i)\big) \le \sum_{j} \big(F(b_j + \eta_j) - F(a_j)\big). $$
最后一个和至多为 $\sum_j (F(b_j) - F(a_j)) + \varepsilon$。取 $\delta$，
$$ \mu_0((a, b]) = F(b) - F(a) < \sum_j \mu_0((a_j, b_j]) + 2\varepsilon. $$
设$\varepsilon \to 0$。若$a = -\infty$或$b = \infty$，就对$(a, b] \cap (-n, n] = \bigcup_j (a_j, b_j] \cap (-n, n]$应用有界情形，并令$n \to \infty$；左边趋于$F(b) - F(a)$。$\mathcal{A}$中的一般集合是有限个不交区间的并，它的可数分解可拆成每个区间的分解。所以$\mu_0$是预测度。它是$\sigma$-有限的，因为$\mu_0((-n, n]) = F(n) - F(-n) < \infty$。

*延拓。*由@thm:omeas-extension，$\mu_0$延拓为$\sigma(\mathcal{A})$（即Borel集）上的测度，且延拓唯一。任何满足@eq:omeas-stieltjes的Borel测度都与$\mu_0$在$\mathcal{A}$上一致，所以它就是这一延拓。给$F$加一个常数不会改变$\mu_0$。若$\mu_F = \mu_G$，则对所有$x$都有$F(x) - F(0) = G(x) - G(0)$，这可由对区间$(0, x]$或$(x, 0]$应用定义得到。

*第2部分。*如本节开头所述，$F_\mu$递增且右连续；在$0 \le a$、$a < 0 \le b$、$b < 0$三种情形中都有$F_\mu(b) - F_\mu(a) = \mu((a, b])$。由第1部分的唯一性，得$\mu = \mu_{F_\mu}$。
:::

## 例

::: example ex:omeas-stieltjes-examples
1. $F(x) = x$给出Borel集上的勒贝格测度，见@cor:omeas-length-unique。
2. $F = 1_{[0, \infty)}$给出了狄拉克测度$\delta_0$：由@eq:omeas-atom可知，它赋予点$0$质量$1$，且对任何不包含$0$的区间，其质量为$\mu_F((a, b]) = 0$。
3. $F(x) = \lfloor x \rfloor$给出了在$\mathbb{Z}$上的计数测度：每个整数的测度为$1$，开区间$(n, n + 1)$的测度为$0$。
4. 如果$F$有连续导数$f \ge 0$，则$\mu_F((a, b]) = \int_a^b f$。第6章说明$B \mapsto \int_B f \, dm$是测度。它在区间$(a, b]$上与$\mu_F$一致，所以在每个Borel集上两者相等（@prop:salg-sigma-finite-uniqueness）。
:::

康托函数给出一个新型的例子。把N3（@prop:bv-cantor-function）中的康托函数$c$在$0$左侧延拓为$0$，在$1$右侧延拓为$1$。它递增且连续，所以有勒贝格-斯蒂尔切斯测度$\mu_c$。@fig:omeas-cantor-measure展示了$c$以及$\mu_c$如何分布其质量。

::: figure fig:omeas-cantor-measure {fig=n6-omeas-cantor-measure width=0.95}
左：康托函数$c$。右：第$4$阶段$\mu_c$的质量。$C_4$的$16$个区间各长$\frac1{81}$，每个得到质量$\frac1{16}$，所以表示平均密度的条高为$\frac{81}{16}$。空隙的质量为$0$。在第$n$阶段，条高为$(3/2)^n$，总宽度为$(2/3)^n$。
:::

::: proposition prop:omeas-cantor-measure
测度$\mu_c$没有原子，给康托集$C$测度$1$，给它的补集测度$0$。所以$\mu_c$与勒贝格测度集中在不交的集合上：$\mu_c(\mathbb{R} \setminus C) = 0$和$m(C) = 0$。
:::

::: proof
函数$c$连续，所以由@eq:omeas-atom可知，没有点具有正质量。$C$的补集是可数个开区间的并，$c$在这些开区间上为常数：即被去掉的中间三分之一段，以及半直线$(-\infty, 0)$和$(1, \infty)$。对$c$在其上为常数的开区间$(a, b)$，有$\mu_c((a, b)) = c(b-) - c(a) = 0$。所以$\mu_c(\mathbb{R} \setminus C) = 0$，且$\mu_c(C) = c(1) - c(0) = 1$。又由@prop:omeas-cantor得$m(C) = 0$。
:::

所以$\mu_c$既不是点质量之和，也不由密度给出，因为对零测集$C$的积分是$0$（第5章）。第9章和第10章把每个勒贝格-斯蒂尔切斯测度分成这样的三部分：点质量、带密度的一部分，以及像$\mu_c$这样的一部分。

## 在区间并上计算$\mu_F$

如果区间$(a_i, b_i]$有重叠，总和$\sum_i (F(b_i) - F(a_i))$会将重叠部分计算两次，因此我们首先合并它们。

::: example ex:omeas-stieltjes-merge
在$F(x) = \frac{x}{2}$上有$[0, 1)$，在$[1, 2)$上有$F = \frac34$，在$[2, 3)$上有$F(x) = \frac34 + \frac{x - 2}{4}$；在$0$之前$F = 0$，从$3$起$F = 1$。它在$1$处跳跃$\frac14$。取并集$(\frac12, \frac32] \cup (0, 1]$。直接相加得$(F(\frac32) - F(\frac12)) + (F(1) - F(0)) = \frac12 + \frac34 = \frac54$，它把$(\frac12, 1]$（其原子在$1$）算了两次。并集是$(0, \frac32]$，测度为$F(\frac32) - F(0) = \frac34$。
:::

::: algorithm alg:omeas-stieltjes (有限个区间并的勒贝格-斯蒂尔切斯测度)
1. 给定 $F$ 和区间 $(a_1, b_1], \dots, (a_p, b_p]$
2. 去掉空区间，并按$a_i$对剩余区间进行排序。
3. 设定$s = 0$和$i = 1$
4. 当 $i \le p$
5. | 设$(a, b) = (a_i, b_i)$和$j = i + 1$
6. | 当$j \le p$和$a_j \le b$成立时：设定$b = \max(b, b_j)$和$j = j + 1$
7. | 设$s = s + F(b) - F(a)$和$i = j$
8. 返回 $s$
:::

Go 包`outer`用精确分数执行这些步骤。它的测试对$F = \lfloor x \rfloor$检查@ex:omeas-stieltjes-merge和$\mu_F((\frac12, 3]) = 3$。

::: check chk:omeas-stieltjes
1. 设$F$为@fig:omeas-stieltjes的分布函数，求$\mu_F(\{1\})$、$\mu_F([1, 2))$和$\mu_F((2, \infty))$。
2. 既然我们使用区间$(a, b]$，为什么$F$必须是右连续的，而不是左连续的？
3. 求一个递增的右连续函数$F$，使其满足$\mu_F = \delta_0 + \delta_1 + m|_{[0,1]}$，其中$m|_{[0,1]}(B) = m(B \cap [0, 1])$。
:::
