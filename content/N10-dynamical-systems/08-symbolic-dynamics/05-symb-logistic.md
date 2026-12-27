---
title: 超越 4 的逻辑斯蒂映射
---

本节回到开头的例子。当$\mu > 4$时，逻辑斯蒂映射$f(x) = \mu x (1 - x)$会把$[0, 1]$中的某些点推出区间，而永远不离开的点构成一个康托尔集$\Lambda$。@fig:symb-opening的名称把$\Lambda$上的$f$变成$\Sigma_2$上的移位。

## 保留下来的点集

设$\mu > 4$。$f$的最大值为$f(\frac12) = \mu/4 > 1$。方程$f(x) = 1$有两个根$a$和$1 - a$，其中
$$ a = \frac{1 - \sqrt{1 - 4/\mu}}{2} \in \Big( 0, \frac12 \Big) . $$
设$I_0 = [0, a]$和$I_1 = [1 - a, 1]$。$[0, 1]$中的点满足$f(x) \in [0, 1]$，当且仅当$x \in I_0 \cup I_1$。离开$[0, 1]$的点永不返回：若$x < 0$，则$f(x) < x$；若$x > 1$，则$f(x) < 0$；因此轨道递减到$-\infty$。映射$f$在$I_0$上递增，在$I_1$上递减，并把它们各自映满$[0, 1]$。

设$\Lambda_n$为满足$1 \le k \le n$时$f^k(x) \in [0, 1]$的所有$x \in [0, 1]$组成的集合，并设$\Lambda = \bigcap_n \Lambda_n$为轨道始终留在$[0, 1]$中的点的集合。

::: definition def:symb-itinerary (符号行程)
设$\mu > 4$和$x \in \Lambda$。$x$的**行程**是序列$S(x) = s_0 s_1 s_2 \ldots \in \Sigma_2$，当$f^k(x) \in I_0$时$s_k = 0$，当$f^k(x) \in I_1$时$s_k = 1$。
:::

对词$w = w_0 \ldots w_{n-1}$，设$I_w$为对所有$0 \le k < n$满足$f^k(x) \in I_{w_k}$的$x \in [0, 1]$的集合。那么$\Lambda_n$是长度为$n$的$w$所对应的$2^n$个集合$I_w$的并。例如，$S(0) = \overline{0}$，$S(1) = 1\overline{0}$，而不动点$1 - 1/\mu$满足$S = \overline{1}$。按定义，$S(f(x)) = \sigma(S(x))$。

::: lemma lem:symb-intervals (一个词对应的区间)
设$\mu > 4$，并设$g_0 \colon [0, 1] \to I_0$和$g_1 \colon [0, 1] \to I_1$分别是$f$在$I_0$上和$I_1$上的逆映射。对每个长度为$n$的词$w$，
$$ I_w = g_{w_0} \circ g_{w_1} \circ \cdots \circ g_{w_{n-1}} ([0, 1]) , $$
是一个非空闭区间，且$f^n$把它映满$[0, 1]$。这$2^n$个区间$I_w$互不相交，且对$j = 0, 1$有$I_{wj} \subseteq I_w$。
:::

::: proof
对$n$用归纳法证明。当$n = 1$时，区间$I_{w_0} = g_{w_0}([0, 1])$被$f$映满$[0, 1]$。对更长的词$w = w_0 w'$，点$x$位于$I_w$中，当且仅当$x \in I_{w_0}$且$f(x) \in I_{w'}$，即$x = g_{w_0}(y)$，其中$y \in I_{w'}$。所以$I_w = g_{w_0}(I_{w'})$。因为$g_{w_0}$是其像上的同胚，所以它是闭区间，且$f^n = f^{n-1} \circ f$把它映满$f^{n-1}(I_{w'}) = [0, 1]$。长度相同但不同的两个词$n$在某个位置$k$首次不同，于是它们的点$f^k(x)$分别落在互不相交的集合$I_0$和$I_1$中。包含关系$I_{wj} \subseteq I_w$正是定义。
:::

@fig:symb-logistic-cantor展示了$\mu = 5$时的前四个阶段。区间$I_w$在直线上的顺序并不是二进制数$w$的顺序，因为$g_1$会翻转方向。在$I_1$的两个子区间中，位于$I_{10}$中的那个在右边。

::: figure fig:symb-logistic-cantor {fig=n10-symb-logistic-cantor panels=2 width=1.0}
当$\mu = 5$时、且$a = 0.2764$时的集合$\Lambda$。(a)$f^2$在$\Lambda_1$上的图像，在高度$1$处截断：有四条陡峭的分支，每条都把满足$w$的区间$I_w$（长度为$2$）映满$[0, 1]$。(b)$\Lambda_n$阶段的图形，$n = 1, \ldots, 4$，每阶段有$2^n$个区间。这里在$\Lambda_1$上有$|f'| \ge \sqrt5$，而$\Lambda_n$中的区间长度至多为$a \cdot 5^{-(n-1)/2}$。
:::

## 编码定理

导数$f'(x) = \mu (1 - 2x)$在$I_0 \cup I_1$上于内端点$a$和$1 - a$处取到最小绝对值：
$$ |f'(x)| \ge \mu (1 - 2a) = \mu \sqrt{1 - 4/\mu} = \sqrt{\mu^2 - 4\mu} \qquad (x \in I_0 \cup I_1) . $$ {#eq:symb-expansion}
界$c = \sqrt{\mu^2 - 4\mu}$大于$1$，当且仅当$\mu^2 - 4\mu - 1 > 0$，即$\mu > 2 + \sqrt5 = 4.236$。当$\mu = 4.5$时，它为$1.5$；当$\mu = 5$时，它为$\sqrt5$。

::: theorem thm:symb-logistic (超越 4 的逻辑斯蒂映射)
设$\mu > 4$。集合$\Lambda$是紧闭的，没有孤立点，也不含任何区间，所以它与康托尔集同胚。行程$S \colon \Lambda \to \Sigma_2$是同胚，满足$S \circ f = \sigma \circ S$，是从$\Lambda$上的$f$到$\Sigma_2$上的移位的共轭。
:::

我们对$\mu > 2 + \sqrt5$证明该定理。当$4 < \mu \le 2 + \sqrt5$时，在$a$和$1 - a$附近导数小于$1$，证明需要用到$f$的某个迭代，它在$\Lambda$上扩张；@exr:symb-logistic-proof对$\mu = 4.1$且$f^2$的情形验证了这一点。

::: proof
设$\mu > 2 + \sqrt5$和$c = \sqrt{\mu^2 - 4\mu} > 1$。设$w$为长度为$n$的词。由@lem:symb-intervals知，$f^{n-1}$把$I_w$映满$I_{w_{n-1}}$，长度为$a$，且途中各点都留在$I_0 \cup I_1$内。由链式法则和@eq:symb-expansion，在$I_w$上有$|(f^{n-1})'| \ge c^{n-1}$，所以由中值定理
$$ |I_w| \le a\, c^{-(n-1)} . $$ {#eq:symb-length}

对$s \in \Sigma_2$，区间$I_{s_0 \ldots s_{n-1}}$非空、闭且嵌套，因此它们的交集非空，而由@eq:symb-length知交集中只有一个点$x(s)$。点$x \in \Lambda$满足$S(x) = s$，当且仅当$x$属于所有这些区间。所以$S$是从$\Lambda$到$\Sigma_2$的双射，其逆映射为$s \mapsto x(s)$。

逆映射是连续的：如果$s$和$t$的前$n$个符号相同，那么$x(s)$和$x(t)$落在同一个区间$I_w$中，所以$|x(s) - x(t)| \le a\, c^{-(n-1)}$。集合$\Lambda$是紧空间$\Sigma_2$在连续映射下的像，因此是紧的；而从紧空间到度量空间的连续双射是同胚。所以$S$是同胚，且$S \circ f = \sigma \circ S$前面已经说明。由@prop:symb-cantor知，$\Lambda$没有孤立点。它不含任何区间，因为由@eq:symb-length知，它包含在一个由若干互不相交、长度至多为$a\, c^{-(n-1)}$的区间组成的并集中。所以$\Lambda$是康托尔集，通过$h \circ S$与$C$同胚。
:::

关于移位的所有结论现在对$\Lambda$上的$f$都成立。由@thm:symb-shift知，$f$恰好有$2^n$个满足$f^n(x) = x$的点，它们都在$\Lambda$中，且在$\Lambda$中稠密。由@prop:symb-dense-orbit知存在一条轨道在$\Lambda$中稠密，并且$\Lambda$中不同的轨道可被分开。$[0, 1]$中在$\Lambda$之外的点会逃向$-\infty$。当$\mu = 4$时没有点逃逸，$\Lambda = [0, 1]$，且$f$通过@prop:orb-tent-logistic与帐篷映射共轭；@sec:symb-markov又编码了帐篷映射。第 7 章追踪逻辑斯蒂族从$\mu = 0$到$4$的变化。

## 计算行程

行程是通过迭代$f$并与$\frac12$比较算出的，因为$I_0$在$\frac12$的左边，$I_1$在其右边。反过来，从一个词到它的区间要使用@lem:symb-intervals，利用逆分支。
$$ g_0(y) = \frac{1 - \sqrt{1 - 4y/\mu}}{2} , \qquad g_1(y) = \frac{1 + \sqrt{1 - 4y/\mu}}{2} . $$

::: algorithm alg:symb-itinerary (μ > 4 的逻辑斯蒂映射的行程和点)
1. 输入：$\mu > 4$，以及一个点$x \in [0, 1]$和一个长度$n$，或者一个词$w = w_0 \ldots w_{n-1}$
2. 行程：对$k = 0, \ldots, n - 1$，若$x \notin [0, 1]$（轨道逃逸）就停止；否则，如果$x < \frac12$就记录$s_k = 0$，否则记录$s_k = 1$，并令$x \leftarrow f(x)$
3. 点：$[\ell, r] \leftarrow [0, 1]$
4. 对$k = n - 1$递减到$0$：$[\ell, r] \leftarrow g_{w_k}([\ell, r])$，当$w_k = 1$时交换两端
5. 返回长度至多为 $a\, c^{-(n-1)}$×@eq:symb-length的行程 $s_0 \ldots s_{n-1}$或区间 $I_w = [\ell, r]$。
:::

包`shift`中的函数`Itinerary`和`Point`按照步骤2以及步骤3至5进行。

```go file=examples/N10/shift/shift.go region=point
branch := func(sym int, y float64) float64 {
    r := math.Sqrt(1 - 4*y/mu)
    if sym == 0 {
        return (1 - r) / 2
    }
    return (1 + r) / 2
}
lo, hi = 0, 1
for k := len(s) - 1; k >= 0; k-- {
    lo, hi = branch(s[k], lo), branch(s[k], hi)
    if lo > hi {
        lo, hi = hi, lo
    }
}
return lo, hi
```

浮点数形式的行程仅在有限步内可靠。由@eq:symb-expansion可知，$f^k(x)$的误差按$c^k$增长，所以在双精度下，最多约$52 \log 2/\log c$个符号正确，其中$89$对应$\mu = 4.5$。由于$c$只是$|f'|$的一个下界，实际正确的个数更少，对于$\mu = 4.5$约为$33$。反向过程没有这个限制，因为当$c > 1$时，各分支$g_j$是收缩的。

::: check chk:symb-logistic
1. 对于$\mu = 4.5$，求$a$，并验证$I_0 = [0, \frac13]$和$I_1 = [\frac23, 1]$。
2. $\Lambda$中哪个点的行程是$\overline{0}$，哪个点的行程是$\overline{1}$？
3. 对于$\mu = 5$，有多少个$\Lambda$的点满足$f^4(x) = x$，其中又有多少个点具有素周期$4$？
:::
