---
title: 链接：均匀分布与所有分布
---

本节证明 P1 未经证明就用到的两个事实：在$[0, 1]$上均匀概率存在且唯一，并且每个分布函数都对应直线上某个概率。后面的章节不依赖本节。

## 均匀概率

P1 陈述了@thm:uniform-interval-exists：在$[0, 1]$的博雷尔集上，存在唯一的概率$\mathbb{P}$，使得对$0 \le c \le d \le 1$，有$\mathbb{P}([c, d]) = d - c$。证明如下。

存在性。$[0, 1]$的博雷尔集就是$\mathbb{R}$中位于$[0, 1]$内的博雷尔集。设$\mathbb{P}$为这些集合上的勒贝格测度。由@prop:omeas-borel-measurable知它是测度，由@thm:omeas-interval知$\mathbb{P}([c, d]) = d - c$，且$\mathbb{P}([0, 1]) = 1$。

唯一性。设$\mathbb{Q}$是另一个这样的概率测度。则$\mathbb{Q}(\{c\}) = \mathbb{Q}([c, c]) = 0$，所以$\mathbb{Q}((c, d]) = d - c$也成立。用$\nu(B) = \mathbb{Q}(B \cap [0, 1])$把$\mathbb{Q}$延拓到$\mathbb{R}$的博雷尔集上。则对所有$a < b$都有$\nu((a, b]) = m((a, b] \cap [0, 1])$，所以$\nu$与测度$B \mapsto m(B \cap [0, 1])$在由@sec:omeas-extension生成的代数$\mathcal{A}$上一致。两者都是有限的，所以由@thm:omeas-extension知它们相等，即$\mathbb{Q} = \mathbb{P}$。

同样的论证给出任意区间$[a, b]$上的均匀概率，此时$\mathbb{P}(B) = m(B)/(b - a)$；也给出单位正方形上的均匀概率，此时$\mathbb{P}(B) = m_2(B)$。

## 每一个分布函数

P1证明了：分布函数$F$递增、右连续，并且当$-\infty$时趋于$0$，当$\infty$时趋于$1$（@thm:cdf-properties）。逆命题需要用到测度。

::: corollary cor:omeas-cdf-exists
设$F : \mathbb{R} \to [0, 1]$为递增且右连续，其中$F(x) \to 0$为$x \to -\infty$，$F(x) \to 1$为$x \to \infty$。则在$\mathbb{R}$的博雷尔集类上存在唯一一个概率测度$\mu$，对每个$x$满足$\mu((-\infty, x]) = F(x)$，即为$\mu = \mu_F$。
:::

::: proof
由@thm:omeas-stieltjes可知，存在唯一的博雷尔测度$\mu_F$满足$\mu_F((a, b]) = F(b) - F(a)$。令$a \to -\infty$趋于负无穷：由从下方的连续性得$\mu_F((-\infty, b]) = F(b) - 0 = F(b)$。令$b \to \infty$趋于正无穷：$\mu_F(\mathbb{R}) = 1$。任何满足$\mu((-\infty, x]) = F(x)$的概率测度都有$\mu((a, b]) = F(b) - F(a)$，因此由@thm:omeas-stieltjes中的唯一性可知它就是$\mu_F$。
:::

由P1的@thm:cdf-determines-distribution可知，实直线上的分布律与它的分布函数包含相同的信息。

## 分位数变换

实直线上的每个分布律都可以用$(0, 1)$上的勒贝格测度来构造，正如P1用@thm:inverse-transform中的随机变量所展示的那样。设$G(u) = \inf \{ x : F(x) \ge u \}$是$F$的分位数函数（@def:quantile-function），其中$0 < u < 1$。@fig:omeas-quantile展示了$G$对一个含两段光滑部分和一个跳跃的分布律如何起作用。

::: figure fig:omeas-quantile {fig=n6-omeas-quantile width=0.75}
分布函数$F$在$[0, 1)$上的密度为$\frac12$，在$1$处有大小为$\frac14$的跳跃，在$[2, 3)$上的密度为$\frac14$。从高度$u = 0.1, 0.3, 0.6, 0.7, 0.85, 0.95$出发的箭头先移到图象上，再向下到$G(u) = 0.2, 0.6, 1, 1, 2.4, 2.8$。所有落在$u \in (\frac12, \frac34]$中的 u 都映到$1$处的跳跃点，没有$u$落入平坦部分$(1, 2)$。
:::

所以$G$把$(0, 1)$上的长度变成$\mu_F$的质量。

::: proposition prop:omeas-quantile
设$F$如@cor:omeas-cdf-exists所述，设$G$为其分位数函数。对于$u \in (0, 1)$和$x \in \mathbb{R}$，
$$ G(u) \le x \iff u \le F(x). $$ {#eq:omeas-switch}
对于每一个博雷尔集$B \subseteq \mathbb{R}$，集合$G^{-1}(B) = \{ u \in (0, 1) : G(u) \in B \}$也是一个博雷尔集，且
$$ m(G^{-1}(B)) = \mu_F(B). $$ {#eq:omeas-quantile}
:::

::: proof
若$u \le F(x)$，则$x$属于集合$\{ y : F(y) \ge u \}$，所以它的下确界$G(u)$至多为$x$。反过来，由于$F$递增，集合$\{ y : F(y) \ge u \}$是一条半直线；又由于$F$右连续，它包含左端点。因为$0 < u < 1$，这个集合既非空，也不是整个$\mathbb{R}$。所以$F(G(u)) \ge u$；并且若$G(u) \le x$，则$F(x) \ge F(G(u)) \ge u$。

由@eq:omeas-switch，$G^{-1}((-\infty, x]) = (0, F(x)] \cap (0, 1)$，当$F(x) < 1$时这是长度为$F(x)$的区间，当$F(x) = 1$时长度为$1$。使得$G^{-1}(B)$为博雷尔集的集合$B$构成一个$\sigma$-代数，因为原像与补集、可数并运算可交换，并且它包含半直线$(-\infty, x]$。因此它包含所有博雷尔集。于是$\nu(B) = m(G^{-1}(B))$是博雷尔集上的概率测度，满足$\nu((-\infty, x]) = F(x)$，再由@cor:omeas-cdf-exists得$\nu = \mu_F$。
:::

取@fig:omeas-quantile中的$F$和$B = \{1\}$，由此得到$m((\frac12, \frac34]) = \frac14 = \mu_F(\{1\})$，这正是那个跳跃。用P1的话说，当$U$在$(0, 1)$上均匀分布时，$G(U)$的分布函数为$F$。

::: check chk:omeas-link-p1
1. 在$[0, 1]$的均匀概率下，求$\mathbb{P}(\mathbb{Q} \cap [0, 1])$以及康托集的概率。
2. 求$F(x) = 1 - e^{-x}$（其中$x \ge 0$）和$F = 0$（其中$x < 0$）的分位数函数，并检验$u = \frac12$处的@eq:omeas-switch。
3. 对于@fig:omeas-quantile中的$F$，求$m(G^{-1}((1, 2)))$，并借助图象解释答案。
:::
