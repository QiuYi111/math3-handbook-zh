---
title: 勒贝格准则
---

黎曼准则要求存在一个划分，使其间隙$U(f, P) - L(f, P)$很小（@thm:riemann-criterion）。这个间隙是各段振幅与长度乘积之和。函数$f$振幅小的段，贡献很小；函数$f$振幅大的段，总长度必须很小。勒贝格准则给出了这种划分何时存在。

## 判别法

::: theorem thm:leb-criterion (勒贝格准则)
有界函数$f \colon [a, b] \to \mathbb{R}$黎曼可积，当且仅当$f$的不连续点集$D$的测度为零。
:::

对于一个划分$P$，设其分点为$a = x_0 < \dots < x_m = b$，各段为$J_i = [x_{i-1}, x_i]$，长度为$\Delta x_i$，则间隙为
$$ U(f, P) - L(f, P) = \sum_{i = 1}^{m} \operatorname{osc}(f, J_i) \, \Delta x_i . $$ {#eq:leb-gap}

::: proof
先假设$f$可积。由@prop:leb-oscillation-closed和@prop:leb-countable-union，只需证明每个集合$D_{1/n}$的测度为零。固定$n$和$\varepsilon > 0$，取一个划分$P$使$U(f, P) - L(f, P) < \varepsilon / n$。若某一段$J_i$的内部$(x_{i-1}, x_i)$含有$D_{1/n}$中的点$x$，就称该段是坏的。这时，$J_i$包含围绕$x$的$J_\delta$，其中$\delta$足够小，因此$\operatorname{osc}(f, J_i) \ge \omega_f(x) \ge 1/n$。由@eq:leb-gap，
$$ \frac1n \sum_{\text{bad } i} \Delta x_i \le U(f, P) - L(f, P) < \frac{\varepsilon}{n} , $$
所以坏段的总长度小于$\varepsilon$。$D_{1/n}$中其余的点都是$m + 1$个点$x_i$之一。把每个坏段换成一个包含它的开区间，长度为$\Delta x_i + \varepsilon / m$。用长度为$\varepsilon / (m + 1)$的开区间覆盖每个$x_i$。这些开区间覆盖$D_{1/n}$，总长度小于$3 \varepsilon$。所以$D_{1/n}$的测度为零。

反过来，假设$D$的测度为零，设$|f| \le B$在$[a, b]$上成立。令$\eta > 0$。集合$D_\eta$是$D$的子集，所以测度为零；它又闭又有界，因此是紧集。用总长度小于$\eta$的开区间覆盖它，并只保留其中有限多个，仍能覆盖它。它们的并$G$是有限个互不相交的开区间之并，总长度小于$\eta$。集合$K = [a, b] \setminus G$是有限个闭区间之并，且在每个$x \in K$处都有$\omega_f(x) < \eta$。

对每个$x \in K$，取$\delta_x > 0$使$\operatorname{osc}(f, J_{\delta_x}) < \eta$。开区间$(x - \delta_x, x + \delta_x)$覆盖紧集$K$。取该覆盖的一个勒贝格数$\delta$（@thm:cpt-lebesgue-number）。取一个划分$P$，它包含落在$[a, b]$内的$G$中各区间的端点，并把$K$分成长度小于$\delta$的各段。$P$的每一段都落在$G$的闭包中，或落在$K$中。

落在$G$的闭包中的各段，总长度至多为$\eta$，且每段上都有$\operatorname{osc}(f, J_i) \le 2 B$。$K$中的一段$J_i$直径小于$\delta$，所以它落在某个$(x - \delta_x, x + \delta_x)$中，且有$\operatorname{osc}(f, J_i) \le \eta$。由@eq:leb-gap，
$$ U(f, P) - L(f, P) \le 2 B \eta + \eta (b - a) . $$
当$\eta$足够小时，它小于任意给定的$\varepsilon > 0$。所以由黎曼准则，$f$可积。
:::

@fig:leb-criterion-proof展示了证明后半部分的划分。

::: figure fig:leb-criterion-proof {fig=n3-leb-criterion-proof width=0.85}
@thm:leb-criterion的证明中的一个划分：函数有两个跳跃。跳跃附近的两个短区间总长度很小，且其上振幅很大。其余各段都很短，每段上介于下确界与上确界之间的带很薄。间隙$U(f, P) - L(f, P)$就是这些带的总面积。
:::

## 坏格

该证明提示了一种检验方法。把$[a, b]$切成$n$个长度为$h = (b - a)/n$的小区间，再把这些小区间中振幅至少为$\varepsilon$的那些的长度加起来。

::: algorithm alg:leb-bad-intervals (划分中的坏小区间)
1. 给定$a < b$、$n$、$\varepsilon > 0$，以及$f$在各小区间$J_i$上的振幅$\operatorname{osc}(f, J_i)$
2. 设$h = (b - a)/n$，$\beta = 0$
3. 对每个$i = 1, \dots, n$
4. | 若$\operatorname{osc}(f, J_i) \ge \varepsilon$，则令$\beta = \beta + h$
5. 返回 $\beta$
:::

程序`oscillation`按这一算法运行，小区间从$0$开始编号。第2步到第5步就是下面这几行。

```go file=examples/N3/oscillation/oscillation.go region=bad
h := (b - a) / float64(n)
bad := 0.0
for i := 0; i < n; i++ {
    if osc(i) >= eps {
        bad += h
    }
}
return bad
```

::: proposition prop:leb-bad-length (坏小区间与可积性)
设$f$在$[a, b]$上有界，并设$\beta_n(\varepsilon)$是@alg:leb-bad-intervals的输出。那么$f$可积，当且仅当对每个$\varepsilon > 0$，都有$\beta_n(\varepsilon) \to 0$（当$n \to \infty$时）。
:::

::: proof
设$P_n$是把区间分成$n$个小区间的划分，并设$|f| \le B$。由@eq:leb-gap，坏小区间给出$\varepsilon \beta_n(\varepsilon) \le U(f, P_n) - L(f, P_n)$，全部小区间一起给出$U(f, P_n) - L(f, P_n) \le 2 B \beta_n(\varepsilon) + \varepsilon (b - a)$。如果$f$可积，那么当网格趋于$0$时，两者的差趋于$0$，因为上和与下和分别是$P_n$的黎曼和的上确界与下确界（@thm:riemann-sums-converge）。所以$\beta_n(\varepsilon) \to 0$。反过来，由第二个不等式和黎曼判别法可得可积性。
:::

程序精确计算托马斯函数在一个小区间上的振幅：它是$1/q$，其中$q$是使该小区间内含有分数$p/q$的最小数。当$\varepsilon = 0.1$时，程序对$n = 100$、$1000$和$10\,000$分别给出$\beta_n = 0.44$、$0.048$和$0.0048$。坏小区间是含有$[0, 1]$中满足$q \le 10$的$33$个分数中至少一个的那些。因此$\beta_n$的衰减速度和$1/n$一样快。下一节解释为什么这样的函数是可积的。

::: check chk:leb-criterion
1. 利用@thm:leb-criterion证明$\{1, \frac12, \frac13, \dots\}$的指示函数在$[0, 1]$上可积。
2. 用它来证明康托集的指示函数在$[0, 1]$上可积。它的积分是多少？
3. 在证明的前半部分，为什么划分点$x_i$需要单独覆盖？
:::
