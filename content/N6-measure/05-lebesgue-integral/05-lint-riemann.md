---
title: 黎曼积分与N3的积分
---

黎曼把定义域分成小区间，把函数值乘以区间长度再相加。勒贝格把值域分成薄层，把高度乘以测度再相加。@fig:lint-riemann-lebesgue展示了同一个函数的这两种求和方式。对于$[a, b]$上的连续函数，这两种和都趋于同一个数。本节证明，只要黎曼积分存在，这两种积分就相等。

::: figure fig:lint-riemann-lebesgue {fig=n6-lint-riemann-lebesgue width=0.95}
函数$f(x) = 1 + \sin(3x)/2 + x/4$在$[0, 3]$上。左图：一个黎曼和，共$12$列，每列宽$\frac14$，每列取$f$在该列上的最小值。右图：一个勒贝格和，各层高度为$\frac14$。每层下方的集合是$f$高于该层顶部的集合，因此这些层位于图像下方，其中一些集合是两个区间的并。
:::

## 黎曼可积函数

::: theorem thm:lint-riemann (黎曼可积函数)
设$f : [a, b] \to \mathbb{R}$是黎曼可积的。则$f$在$[a, b]$上关于勒贝格测度是可测且可积的，并且
$$ \int_{[a, b]} f \, dm = \int_a^b f(x) \, dx . $$
:::

::: proof
黎曼可积函数有界，所以对某个常数$c$，$f + c \ge 0$成立。这个常数在两种意义下积分相同，所以由@thm:lint-linear，可以设$f \ge 0$。令$P_n$把$[a, b]$分成$2^n$等份，令$s_n$在每段开区间上等于$f$的下确界，在$P_n$的点上等于$f$。如同 N3 中证明@thm:leb-riemann-agree那样，$s_n$是阶梯函数，$0 \le s_1 \le s_2 \le \dots \le f$，且$\int_a^b s_n = L(f, P_n) \to \int_a^b f$。阶梯函数是简单函数，它对$m$的积分就是其黎曼积分。

在每个$f$连续且不属于任何$P_n$的点处，$s_n(x) \to f(x)$。根据勒贝格判别法（@thm:leb-criterion），不连续点构成零测集，而所有$P_n$上的点也是可数的。因此存在零测集$N$，使它之外$s_n \to f$成立。于是由@prop:mfn-ae-change可知$f$可测，因为勒贝格测度是完备的。简单函数$s_n \mathbf{1}_{N^c}$在每一点都递增地趋于$f \mathbf{1}_{N^c}$。由@thm:lint-simple-increasing和@prop:lint-zero-ae，
$$ \int f \, dm = \int f \mathbf{1}_{N^c} \, dm = \lim_n \int s_n \mathbf{1}_{N^c} \, dm = \lim_n L(f, P_n) = \int_a^b f(x) \, dx . $$
:::

我们保持符号$\int_a^b f(x) \, dx$表示在$[a, b]$上以勒贝格测度的积分。点的测度为$0$，因此在$[a, b]$、$(a, b)$和$[a, b)$上的积分相等。

N3 的积分也与这一积分一致。设$u$是@def:leb-upper-function中的上函数，它几乎处处是积分有界的阶梯函数$\varphi_n \uparrow u$的极限。简单函数$\varphi_n - \varphi_1 \ge 0$几乎处处递增到$u - \varphi_1$。如同上面的证明，由@thm:lint-simple-increasing得到$\int (u - \varphi_1) \, dm = \lim \int_a^b (\varphi_n - \varphi_1)$，它是有限的。所以$u$可积，且$\int u \, dm$就是 N3 中的积分。N3 中的勒贝格可积函数几乎处处是两个上函数之差（@def:leb-integrable），所以这两种积分也一致。

## 广义积分

广义积分是当$b \to \infty$时，在$[a, b]$上积分序列的极限。对于非负函数，它在$[a, \infty)$上的勒贝格积分就是这个极限。

::: theorem thm:lint-improper (广义积分)
设$f : [a, \infty) \to \mathbb{R}$在每个$[a, b]$上黎曼可积。则$f$在$[a, \infty)$上关于勒贝格测度可积，当且仅当$\int_a^\infty |f(x)| \, dx$收敛。此时
$$ \int_{[a, \infty)} f \, dm = \int_a^\infty f(x) \, dx = \lim_{b \to \infty} \int_a^b f(x) \, dx . $$
在使$f$无界的端点上也有相同的结论，例如$(0, 1]$上$f$的积分$\int_0^1$。
:::

::: proof
由@thm:lint-riemann，函数$f$在每个$[a, n]$上可测，因此在它们的并$[a, \infty)$上也可测。先设$g \ge 0$在$[a, \infty)$上可测。我们来证明$\int g \, dm = \lim_{b \to \infty} \int g \mathbf{1}_{[a, b]} \, dm$。右边至多等于左边，并且它是关于$b$的递增函数的极限。设$\varphi \le g$是简单函数。测度$\nu(E) = \int \varphi \mathbf{1}_E \, dm$关于@sec:lint-simple是连续的，因此当$b \to \infty$沿整数趋于无穷时，有$\int \varphi \mathbf{1}_{[a, b]} \, dm \to \int \varphi \, dm$。每一项都至多为$\int g \mathbf{1}_{[a, b]} \, dm$。所以$\int \varphi \, dm$至多为右边，它的上确界$\int g \, dm$也是如此。

将此应用于$g = |f|$，并在每个$[a, b]$上使用@thm:lint-riemann：得$\int |f| \, dm = \lim_b \int_a^b |f(x)| \, dx$。它有限当且仅当$|f|$的广义积分收敛。这时对$f^+$和$f^-$做同样的步骤，再相减。函数$f^+ = \max(f, 0)$在$f$连续的每一点都连续，所以由@thm:leb-criterion，它在每个$[a, b]$上黎曼可积，$f^-$也一样。$f$在端点上无界的情形也相同，只需把$[a, b]$替换为$[c, 1]$和$c \to 0^+$。
:::

所以勒贝格积分只处理绝对收敛的广义积分。其他的会被遗漏，如下例所示。@fig:lint-sinc画出了它。

::: figure fig:lint-sinc {fig=n6-lint-sinc width=0.9}
函数$\sin x / x$在$(0, 4\pi]$上，$|\sin x| / x$用虚线表示。函数$\sin x / x$的波峰符号交替、幅度递减，因此广义积分收敛。函数$|\sin x| / x$的所有波峰都在轴上方。在$[(n - 1)\pi, n\pi]$上的波峰面积至少为$2/(n\pi)$，而这些数构成的级数和为无穷大。
:::

::: proposition prop:lint-sinc (函数 sin x / x)
广义黎曼积分$\int_0^\infty \frac{\sin x}{x} \, dx$收敛，但$\frac{\sin x}{x}$关于$(0, \infty)$上的勒贝格测度不可积。
:::

::: proof
N1 表明广义积分收敛（@exr:tech-sin-over-x）。在$[(n - 1)\pi, n\pi]$上有$x \le n\pi$，所以
$$ \int_{(n - 1)\pi}^{n\pi} \frac{|\sin x|}{x} \, dx \ge \frac{1}{n\pi} \int_{(n - 1)\pi}^{n\pi} |\sin x| \, dx = \frac{2}{n\pi} . $$
所以 $\int_0^{N\pi} \frac{|\sin x|}{x} \, dx \ge \frac{2}{\pi} \sum_{n=1}^N \frac1n \to \infty$，而 @thm:lint-improper表明 $\frac{\sin x}{x}$不可积。
:::

$\int (\sin x / x)^+ \, dm$和$\int (\sin x / x)^- \, dm$都是$\infty$。所以$\sin x / x$在$(0, \infty)$上的勒贝格积分不存在，尽管广义积分的值是$\pi/2$。这个理论要求函数之和的积分总是等于积分之和，并且重排不改变积分值，代价就在这里。

## 电脑上的勒贝格和

::: algorithm alg:lint-level-sum (勒贝格和与黎曼和)
1. 给定$f$在$[0, 1]$上，板高为$2^{-n}$，且有$M$个间距相等的单元，其中点为$x_i$
2. 对每个$i$，把$1/M$加到第$k = \lfloor 2^n f(x_i) \rfloor$块板的测度上。
3. 返回勒贝格和 $\sum_k k \, 2^{-n} \cdot (\text{measure of slab } k)$ 和黎曼和 $\frac1M \sum_i f(x_i)$
:::

步骤 2 中各块板的测度是在网格上估计的。所以勒贝格和是简单函数$2^{-n} \lfloor 2^n f \rfloor$的积分，它把$f$向下取整到板的网格上。测度在每块板的中点处赋予权重$1/M$。步骤 2 和步骤 3 是

```go file=examples/N6/integral/integral.go region=levels
h := math.Ldexp(1, -n) // the height 2^-n of a slab
count := map[int]int{} // slab k = [k h, (k + 1) h) -> number of cells
for i := 0; i < m; i++ {
    x := (float64(i) + 0.5) / float64(m)
    count[int(math.Floor(f(x)/h))]++
}
sum := 0.0
for k, c := range count {
    sum += float64(k) * h * float64(c) / float64(m)
}
return sum
```

测验使用$f(x) = x \sin(1/x)$，它在$[0, 1]$上的精确积分是$\frac12 \sin 1 + \frac12 (\cos 1 - \frac{\pi}{2} + \operatorname{Si}(1)) \approx 0.37853$，其中$\operatorname{Si}(1) = \int_0^1 \frac{\sin t}{t} \, dt$。取$M = 2^{20}$时，黎曼和与它之差不超过$10^{-5}$，并且对每个$n$，勒贝格和都比黎曼和小不到$2^{-n}$。@exr:lint-level-compute要求给出误差。

::: check chk:lint-riemann
1. $\mathbf{1}_{\mathbb{Q} \cap [0, 1]}$是黎曼可积的吗？它是勒贝格可积的吗？若是，积分是多少？
2. $\int_1^\infty \frac{\cos x}{x^2} \, dx$作为勒贝格积分存在吗？
3. 为什么在同一网格上，@alg:lint-level-sum的勒贝格和位于黎曼和之下？
:::
