---
title: 同时给出的多个区间
---

一项研究很少只报告一个区间。Ana 可能要两两比较三种电池品牌，一项调查可能为二十个地区各给出一个比例，一个模型可能有多个参数。@ex:cint-hundred 表明，在众多 95% 区间中总有一些会遗漏真实值。本节给出同时都正确的区间。

设 $\theta_1, \ldots, \theta_k$ 为参数，$C_1, \ldots, C_k$ 为用同一组数据算出的集合。这一族区间的**同时覆盖**是
$$ P_\theta(\theta_1 \in C_1, \ldots, \theta_k \in C_k) , $$
每一组都覆盖其参数的概率。当这个概率对每一个$\theta$都至少为$1 - \alpha$时，该族具有同时水平$1 - \alpha$。若每一组的水平为0.95，且各组相互独立，则同时覆盖率为$0.95^k$：当$k = 3$时为0.86，当$k = 20$时为0.36。

::: proposition prop:cint-bonferroni (邦费罗尼区间)
如果每个$C_j$都是$\theta_j$的水平为$1 - \frac{\alpha}{k}$的置信集，那么这个集合族具有同时水平$1 - \alpha$，无论这些集合之间的依赖关系如何。
:::

::: proof
只要至少有一个集合没有覆盖，该族就失败。根据并集界（@thm:union-bound），
$$ P_\theta\Bigl(\bigcup_{j=1}^k \{\theta_j \notin C_j\}\Bigr) \le \sum_{j=1}^k P_\theta(\theta_j \notin C_j) \le k \cdot \frac\alpha k = \alpha . $$
:::

::: lean prop:cint-bonferroni
:::

S22 曾把这条规则用作多重检验的修正。代价是区间变宽。对于$k = 3$个正态区间，临界值$z_{\alpha/2}$从1.96增大到$z_{0.0083} = 2.39$，对于$k = 20$个则增大到$z_{0.00125} = 3.02$。当各次遗漏很少同时发生时，这个界接近精确值。当各集合之间强相关时（如下面的带状区域），存在更好的族。

## 分布函数的带状区域

关于$F$的带状区域是一族区间，对每个$x$各有一个区间，这样的区间有无穷多个。Bonferroni 规则在此失效。Dvoretzky、Kiefer 和 Wolfowitz 的不等式（@thm:desc-dkw）直接给出这个带状区域：取$\varepsilon = \sqrt{\frac{\ln(2/\alpha)}{2n}}$，
$$ P\bigl( F_n(x) - \varepsilon \le F(x) \le F_n(x) + \varepsilon \text{ for every } x \bigr) \ge 1 - \alpha . $$
所以带状区域$F_n \pm \varepsilon$对整个函数$F$具有同时水平$1 - \alpha$。当$n = 100$、$\alpha = 0.05$时，$\varepsilon = 0.136$。在$\frac12$附近，对一个值$F(x)$的点态 Wald 区间，其半宽约为$1.96 \cdot 0.05 = 0.098$。该带状区域只宽40%，却同时覆盖所有$x$。

## 两个参数的区域

对于正态样本，$\mu$和$\sigma$的区间使用相同的数据，所以这两个陈述并不独立。$(\mu, \sigma)$的联合置信区域可以利用$\bar X_n$和$S_n^2$的独立性（@thm:sdist-normal-sample）。

::: example ex:cint-region (睡眠数据的区域)
设$c = \sqrt{0.95} = 0.9747$，$a = 1 - c = 0.0253$。考虑所有满足下列条件的$(\mu, \sigma)$组成的集合$R$：
$$ \frac{(n-1) S_n^2}{\chi^2_{n-1, a/2}} \le \sigma^2 \le \frac{(n-1) S_n^2}{\chi^2_{n-1, 1-a/2}} \quad \text{and} \quad \lvert \bar X_n - \mu \rvert \le z_{a/2} \frac{\sigma}{\sqrt n} . $$
第一个条件是关于$S_n^2$的事件，概率为$c$。第二个是关于$\bar X_n$的事件，概率为$c$，因为在那里$\sigma$是真实值。这两个事件相互独立，所以$P(R \ni (\mu, \sigma)) = c^2 = 0.95$恰好成立。

对于睡眠差值，$z_{a/2} = 2.236$，由第一个条件得$0.805 \le \sigma \le 2.472$。对每个$\sigma$，第二个条件给出$\mu \in 1.58 \pm 0.707\sigma$。所以$R$是一个梯形：在$\sigma = 0.805$处，$\mu$从1.01到2.15，在$\sigma = 2.472$处从$-0.17$到3.33（@fig:cint-region）。

Bonferroni 规则给出另一个区域：$\mu$的97.5%$t$区间$[0.54, 2.62]$，以及$\sigma$的97.5%区间$[0.805, 2.477]$，构成一个矩形，其同时水平至少为0.95。
:::

::: figure fig:cint-region {fig=p2-cint-region width=1}
由睡眠差值得到的$(\mu, \sigma)$的两个95%置信区域。梯形（高亮）是@ex:cint-region的精确区域：$\sigma$较小时，$\mu$的范围也较窄。矩形（虚线）由两个97.5%区间的乘积得到，根据 Bonferroni 规则，其水平至少为0.95。圆点标出估计值$(1.58, 1.23)$。
:::

梯形揭示了矩形所掩盖的这一点：只有当$\sigma$较大时，数据才允许均值远离1.58。第6章由检验来构造这类区域；检验与置信集之间的对偶性，使从一种推出另一种成为例行步骤。

::: pitfall pit:cint-selected (在观察之后选定的区间)
如果一项研究计算了二十个区间，却只报告其中最远离零的那一个，那么它声明的水平就是错的。所报告的区间正因为极端才被选中，其覆盖率远低于95%。只有当$k$计入所有计算过的区间、而不只是报告中的区间时，Bonferroni 规则才能防范这个问题。
:::

::: check chk:cint-simultaneous
1. 一份报告给出了12个独立参数的95%区间。这12个区间全都覆盖其参数的概率是多少？
2. 按 Bonferroni 规则要达到同时水平0.95，12个区间每个必须具有什么水平？每个区间使用哪个正态分位点？
3. 给出$n = 400$时90% DKW 带状区域的宽度$2\varepsilon$。
:::
