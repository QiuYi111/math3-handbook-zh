---
title: 一致连续性与利普希茨映射
---

在@def:mcont-continuous中，数$\delta$可能依赖于点$x$。在$(0, 1]$上，函数$1/x$连续，而在$0$附近，为达到同样的$\varepsilon$，所需的$\delta$越来越小。第三章遇到过在所有点上都用同一个$\delta$的映射，并用它们把映射延拓到完备化（@thm:cmpl-extension）。本节研究这类映射。

::: definition def:mcont-uniformly-continuous (一致连续映射)
一个映射$f \colon X \to Y$是**一致连续映射**，如果对每个$\varepsilon > 0$，都存在$\delta > 0$，使得
$$ d_Y(f(x), f(y)) < \varepsilon \quad \text{for all } x, y \in X \text{ with } d_X(x, y) < \delta . $$
:::

::: lean def:mcont-uniformly-continuous
:::

与连续性的唯一区别在于词的顺序不同。连续性说的是：对每个$x$和每个$\varepsilon$，都有一个$\delta$。一致连续性说的是：对每个$\varepsilon$，都有一个$\delta$，它对所有$x$都适用。对于区间上的实值函数，这就是N1中的@def:uniformly-continuous。一致连续的映射是连续的。

两个序列表明一个映射不是一致连续的。如果存在一个$\varepsilon > 0$以及点$x_n, y_n$，满足$d(x_n, y_n) \to 0$和$d(f(x_n), f(y_n)) \ge \varepsilon$，那么不存在$\delta$能适用于这个$\varepsilon$。在$(0, 1]$上，点$x_n = 1/n$和$y_n = 1/(n + 1)$说明了这一点，对应$1/x$，且满足$\varepsilon = 1$。在$\mathbb{R}$上，点$x_n = n$和$y_n = n + 1/n$说明了对$x^2$（@exr:mcont-square-not-uniform）的情况。

::: theorem thm:mcont-heine-cantor (Heine-Cantor 定理)
设$K$为紧致度量空间。每个连续映射$f \colon K \to Y$都是一致连续的。
:::

::: proof
假设$f$不是一致连续的。那么，对某个$\varepsilon > 0$，不存在$\delta$，所以对每个$n$，都存在点$x_n, y_n \in K$，使得$d(x_n, y_n) < 1/n$且$d(f(x_n), f(y_n)) \ge \varepsilon$成立。由于$K$是序列紧致的（@thm:cpt-sequential-equivalence），存在一个子列$x_{n_k}$收敛于点$x \in K$。于是$d(y_{n_k}, x) \le d(y_{n_k}, x_{n_k}) + d(x_{n_k}, x) \to 0$，故$y_{n_k} \to x$也成立。由在$x$处的连续性，$f(x_{n_k})$和$f(y_{n_k})$都趋于$f(x)$。因此$d(f(x_{n_k}), f(y_{n_k})) \to 0$，这与$d(f(x_{n_k}), f(y_{n_k})) \ge \varepsilon$矛盾。
:::

::: lean thm:mcont-heine-cantor
:::

对于$K = [a, b]$，这是N1定理（@thm:heine-cantor）。@exr:mcont-heine-cantor-lebesgue给出了一个利用勒贝格数的第二证明，更接近于海涅1872年的证明。

## 利普希茨映射与霍尔德映射

证明一致连续性最简单的方法，是用距离之间的不等式。

::: definition def:mcont-lipschitz (利普希茨映射)
一个映射 $f \colon X \to Y$ 是一个 **利普希茨映射**，当存在一个数 $L \ge 0$ 使得
$$ d_Y(f(x), f(y)) \le L\, d_X(x, y) \quad \text{for all } x, y \in X . $$
这样的$L$是$f$的利普希茨常数。
:::

::: lean def:mcont-lipschitz
:::

满足常数$L > 0$的利普希茨映射是均匀连续的，其常数为$\delta = \varepsilon / L$。@sec:mcont-continuity的例子是利普希茨映射。到一个集合的距离具有常数$1$，在$C[a, b]$上点评映射也具有常数$d_\infty$。积分的常数为$b - a$，适用于$d_\infty$，而对$d_1$则为$1$。等距映射的常数为$1$。在N1中，皮卡定理使用了单变量的利普希茨条件（@def:lipschitz）。

设可微函数$f$定义在区间上，且对所有$x$都有$|f'(x)| \le L$。由中值定理（@thm:mean-value）得$|f(x) - f(y)| = |f'(\xi)|\, |x - y| \le L |x - y|$。所以$\sin$在$\mathbb{R}$上是利普希茨函数，常数为$1$；$x^2$在$[-R, R]$上是利普希茨函数，常数为$2R$。反之，可微的利普希茨函数满足$|f'| \le L$，因为每个差商的绝对值不超过$L$。

有些函数在没有利普希茨常数的情况下也是一致连续的。平方根函数在$[0, 1]$上于紧集上连续，因此由@thm:mcont-heine-cantor可知其是一致连续的。但它不是利普希茨函数，因为$\sqrt{x}/x = 1/\sqrt{x}$在接近$0$时无界。它满足一个与距离幂次相关的不等式。

::: definition def:mcont-holder (赫尔德连续映射)
设$0 < \alpha \le 1$。当存在数$C \ge 0$使得下式成立时，称映射$f \colon X \to Y$是以指数$\alpha$**赫尔德连续的**：
$$ d_Y(f(x), f(y)) \le C\, d_X(x, y)^\alpha \quad \text{for all } x, y \in X . $$
:::

::: lean def:mcont-holder
:::

指数为$1$时得到利普希茨映射。赫尔德连续映射是一致连续的，当$C > 0$时可取$\delta = (\varepsilon/C)^{1/\alpha}$。指数至多为$1$，因为在区间上，更大的指数不给出新内容：若函数满足$|f(x) - f(y)| \le C|x - y|^\alpha$和$\alpha > 1$，则它在每点的导数为$0$，因此它是常数。

::: example ex:mcont-powers (幂函数$x^\alpha$)
设 $0 < \alpha \le 1$。对于 $0 \le y \le x$，
$$ x^\alpha - y^\alpha \le (x - y)^\alpha . $$
为验证这一点，令$s = y$，$t = x - y$，并除以$(s + t)^\alpha$。要证的结论变成：对$u = s/(s + t)$和$v = t/(s + t)$，即$[0, 1]$中满足$u + v = 1$的两个数，有$1 \le u^\alpha + v^\alpha$。这成立，因为$u^\alpha \ge u$且$v^\alpha \ge v$。所以$x \mapsto x^\alpha$在$[0, \infty)$上以指数$\alpha$赫尔德连续，且$C = 1$。在$[0, 1]$上，它以指数$\beta > \alpha$不赫尔德连续，因为$x^\alpha / x^\beta$在$0$附近无界。
:::

@fig:mcont-holder画出了其中三个函数的图像。指数越小，图像在$0$附近越陡。

::: figure fig:mcont-holder {fig=n3-mcont-holder width=0.5}
$x$、$x^{1/2}$和$x^{1/4}$在$[0, 1]$上的图像。每条曲线与其指数$\alpha$都满足$|x^\alpha - y^\alpha| \le |x - y|^\alpha$。指数越小，在$0$处上升越陡。
:::

## 连续模

一致连续中的常数$\delta$可以汇总成一个函数。对每个步长$\delta$，取$f$在该步长上的最大变化量。

::: definition def:mcont-modulus (连续性模)
映射$f \colon X \to Y$的**连续模**是函数
$$ \omega_f(\delta) = \sup \{ d_Y(f(x), f(y)) : x, y \in X, \ d_X(x, y) \le \delta \} , \qquad \delta \ge 0 . $$
其值位于$[0, \infty]$。
:::

::: lean def:mcont-modulus
:::

连续模随$\delta$增大而不减，且$\omega_f(0) = 0$。它一次描述了本节的全部性质。

::: proposition prop:mcont-modulus (用连续模刻画一致连续性)
设 $f \colon X \to Y$。

1. 映射$f$一致连续，当且仅当$\delta \to 0^+$时$\omega_f(\delta) \to 0$。
2. 映射$f$以指数$\alpha$和常数$C$赫尔德连续，当且仅当对所有$\delta \ge 0$有$\omega_f(\delta) \le C \delta^\alpha$。特别地，$f$是以常数$L$的利普希茨映射，当且仅当$\omega_f(\delta) \le L \delta$。
:::

::: proof
1. 设$f$一致连续，且$\varepsilon > 0$。按@def:mcont-uniformly-continuous取$\delta$。对$\eta < \delta$，每对满足$d(x, y) \le \eta$的点都有$d(f(x), f(y)) < \varepsilon$，因此$\omega_f(\eta) \le \varepsilon$。反之，设$\omega_f(\delta) \to 0$且$\varepsilon > 0$。取$\delta$使$\omega_f(\delta) < \varepsilon$。则由$d(x, y) < \delta$得$d(f(x), f(y)) \le \omega_f(\delta) < \varepsilon$。
2. 若$\omega_f(\delta) \le C\delta^\alpha$，取$\delta = d(x, y)$。反之，若$d(f(x), f(y)) \le C d(x, y)^\alpha$，则每对满足$d(x, y) \le \delta$的点都有$d(f(x), f(y)) \le C\delta^\alpha$。
:::

::: lean prop:mcont-modulus
:::

::: example ex:mcont-sqrt-modulus (平方根的连续模)
设$f(x) = \sqrt{x}$在$[0, 1]$上，且设$0 \le \delta \le 1$。差值$\sqrt{a + \delta} - \sqrt{a} = \delta / (\sqrt{a + \delta} + \sqrt{a})$随$a$增大而减小。因此，在长度不超过$\delta$的一步上，最大变化出现在$a = 0$处，且
$$ \omega_f(\delta) = \sqrt{\delta} . $$
这趋近于$0$，且至多为$\delta^{1/2}$，但对小的$\delta$，不存在界$L\delta$。@fig:mcont-sqrt-modulus展示了这两步。
:::

::: figure fig:mcont-sqrt-modulus {fig=n3-mcont-sqrt-modulus width=0.6}
$\sqrt{x}$在$[0, 1]$上的图像，画出了两个步长相同的步段$\delta = 0.16$。在$0$处的步段上，图像上升$\sqrt{\delta} = 0.4$，是这种长度的步段中上升最多的。在$0.6$处的步段上，图像上升约$0.097$。
:::

对$x^2$在$[0, 1]$上，步长$\delta$上的最大变化在右端，且$\omega(\delta) = 1 - (1 - \delta)^2 = 2\delta - \delta^2$。对$x^\alpha$在$[0, 1]$上，最大变化在$0$，且$\omega(\delta) = \delta^\alpha$。

## 由样本求连续模

实际中，函数常常只由区间上样本点$x_1 < x_2 < \dots < x_n$处的值给出。步长为$\delta$时，样本的模是满足$x_j - x_i \le \delta$的所有点对中最大的$|y_i - y_j|$，其中$y_i = f(x_i)$。检查所有点对所需的时间与$n^2$成正比。沿样本滑动的窗口效果更好。

::: algorithm alg:mcont-modulus (样本值的模)
1. 给定样本$(x_1, y_1), \dots, (x_n, y_n)$，其中$x_1 < \dots < x_n$，以及步长$\delta \ge 0$
2. 置$\ell = 1$，$\omega = 0$，并令$Q_{\max}$和$Q_{\min}$为空的索引队列
3. 对$r = 1, 2, \dots, n$
4. | 从$Q_{\max}$的后端删除满足$y_i \le y_r$的索引$i$，再把$r$加入后端
5. | 从$Q_{\min}$的后端删除满足$y_i \ge y_r$的索引$i$，再把$r$加入后端
6. | 当$x_r - x_\ell > \delta$时，把$\ell$增加$1$
7. | 从两个队列的前端删除小于$\ell$的索引
8. | 置$\omega = \max(\omega, y_{\text{front of } Q_{\max}} - y_{\text{front of } Q_{\min}})$
9. 返回 $\omega$
:::

在第$r$步，窗口包含索引$\ell, \dots, r$，即位于$x_r$左侧距离不超过$\delta$的样本。队列$Q_{\max}$保存窗口中值$y_i$递减的索引。当一个更靠后的索引的值不小于它时，它就被移出；而这样的索引再也不可能成为包含该靠后索引的窗口中值最大的索引。所以$Q_{\max}$的前端是窗口最大值对应的索引，$Q_{\min}$的前端是窗口最小值对应的索引。两者之差是结束于$r$的所有点对中最大的变化量。每个满足$x_j - x_i \le \delta$的点对都在$r = j$的窗口中，因此对$r$取最大值就是连续模。

每个索引进入每个队列一次，并至多离开一次，而$\ell$只增不减。因此总工作量与$n$成正比。本章的Go程序按如下方式实现第4至第8步。

```go file=examples/N3/modulus/modulus.go region=window
for len(maxq) > 0 && ys[maxq[len(maxq)-1]] <= ys[r] {
    maxq = maxq[:len(maxq)-1] // r beats the last candidate for the maximum
}
maxq = append(maxq, r)
for len(minq) > 0 && ys[minq[len(minq)-1]] >= ys[r] {
    minq = minq[:len(minq)-1] // r beats the last candidate for the minimum
}
minq = append(minq, r)
for xs[r]-xs[lo] > delta {
    lo++ // the window keeps the samples within delta of xs[r]
}
for maxq[0] < lo {
    maxq = maxq[1:]
}
for minq[0] < lo {
    minq = minq[1:]
}
w = math.Max(w, ys[maxq[0]]-ys[minq[0]])
```

包的测试在$1025$个点$i/1024$上对样本$\sqrt{x}$进行测试，并在步长$\delta = k/1024$处精确得到$\omega(\delta) = \sqrt{\delta}$。若$\omega(\delta) \approx C\delta^\alpha$，则$\log \omega(\delta) \approx \log C + \alpha \log \delta$。因此，拟合点$(\log \delta, \log \omega(\delta))$所得直线的斜率可用来估计赫尔德指数。对$x^{1/4}$、$x^{1/2}$和$x$，程序求得的斜率分别为$0.25$、$0.5$和$1$。@exr:mcont-modulus-compute把这一方法用于连续模不是幂函数的函数。

::: check chk:mcont-uniform
1. 证明$f(x) = 1/x$在$[1, \infty)$上一致连续，并求出一个利普希茨常数。
2. 求$f(x) = |x|$在$\mathbb{R}$上、以及$f(x) = \sin x$在$\mathbb{R}$上步长为$\delta \le \pi$时的连续模。
3. 证明一致连续函数$f \colon (0, 1) \to \mathbb{R}$有界。
:::
