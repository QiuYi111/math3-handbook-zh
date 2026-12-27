---
title: 向量范数
---

域$F^n$上的范数（其中$F = \mathbb{R}$或$\mathbb{C}$）是一个函数$x \mapsto \lVert x \rVert$，它对所有$x \ne 0$都是正的，满足$\lVert cx \rVert = |c| \, \lVert x \rVert$，并满足三角不等式（@def:rn-norm）。A2（@eq:man-p-norms）中的1-范数、2-范数和最大范数是同一族中的三个成员。这里$F^n$中的向量都是列向量，$y^* = \bar y^{\mathsf T}$表示共轭转置，因此$y^* x = \sum_i \bar y_i x_i$。

## p-范数

::: definition def:cond-p-norm (p-范数)
设 $1 \le p < \infty$。向量 $x \in F^n$ 的 **$p$-范数** 是
$$ \lVert x \rVert_p = \Big( \sum_{i=1}^n |x_i|^p \Big)^{1/p} , $$ {#eq:cond-p-norm}
并有$\lVert x \rVert_\infty = \max_i |x_i|$。
:::

例：对于$x = (3, -4, 12)$、$\lVert x \rVert_1 = 19$、$\lVert x \rVert_2 = \sqrt{169} = 13$和$\lVert x \rVert_\infty = 12$。该包`norms`的测试`TestPNorms`使用函数`PNorm`来验证这些值。

$\lVert x \rVert_\infty$这个名字很贴切，因为当$p \to \infty$时，有$\lVert x \rVert_p \to \lVert x \rVert_\infty$。事实上，若$m = \lVert x \rVert_\infty$，则$m \le \lVert x \rVert_p \le n^{1/p} m$，且$n^{1/p} \to 1$。当$p < 1$时，公式@eq:cond-p-norm不能给出一个范数：取$p = \frac12$，向量$e_1$和$e_2$的范数都是1，但$e_1 + e_2$的范数是$(1 + 1)^2 = 4$。

@fig:cond-unit-balls画出了平面上的单位球$\{x : \lVert x \rVert_p \le 1\}$。它们随$p$增大而变大：若$p \le q$，则$\lVert x \rVert_q \le \lVert x \rVert_p$。要看出这一点，把$x$缩放一下，使$\lVert x \rVert_p = 1$。这时每个$|x_i| \le 1$，所以$|x_i|^q \le |x_i|^p$，从而$|x_i|^q$之和至多为1。

::: figure fig:cond-unit-balls {fig=c3-cond-unit-balls width=0.6}
$p$-范数的单位球在$\mathbb{R}^2$中，$p = 1, 1.5, 2, 4$和$\infty$由内向外排列。它们都在距离1处与坐标轴相碰。在对角线上，边界点是$2^{-1/p} (1, 1)$。1-范数的单位球是菱形，它的对偶，即$\infty$-范数的单位球，是正方形。
:::

## 霍尔德不等式

$p$-范数的三角不等式对$p \ne 1, 2, \infty$来说并不显然。它可以由一个关于乘积的不等式推出。对$1 \le p \le \infty$，共轭指数$q$由$1/p + 1/q = 1$定义，其中当$p = 1$时$q = \infty$，当$p = \infty$时$q = 1$。

::: theorem thm:cond-holder (赫尔德不等式)
设 $1 \le p \le \infty$，令 $q$ 为共轭指数。对所有 $x, y \in F^n$，
$$ |y^* x| \le \sum_{i=1}^n |x_i| \, |y_i| \le \lVert x \rVert_p \, \lVert y \rVert_q . $$ {#eq:cond-holder}
对每个$x$，都存在一个$y \ne 0$，使这两个不等式都取等号。
:::

::: proof
第一个不等式是模的三角不等式。当$p = 1$时，第二个不等式成立，因为$|y_i| \le \lVert y \rVert_\infty$；而$p = \infty$的情形只需把$x$和$y$互换。所以设$1 < p < \infty$。我们先证明杨氏不等式
$$ ab \le \frac{a^p}{p} + \frac{b^q}{q} \qquad (a, b \ge 0) . $$ {#eq:cond-young}
若$a = 0$或$b = 0$成立，则显然成立。否则对数是凹函数且$1/p + 1/q = 1$，所以
$$ \log\Big( \frac{a^p}{p} + \frac{b^q}{q} \Big) \ge \frac1p \log a^p + \frac1q \log b^q = \log ab . $$
现在考虑$x, y \ne 0$，其他情况显然成立。设$a_i = |x_i| / \lVert x \rVert_p$和$b_i = |y_i| / \lVert y \rVert_q$。则$\sum_i a_i^p = \sum_i b_i^q = 1$，而@eq:cond-young给出
$$ \sum_i a_i b_i \le \frac1p \sum_i a_i^p + \frac1q \sum_i b_i^q = \frac1p + \frac1q = 1 . $$
乘以 $\lVert x \rVert_p \, \lVert y \rVert_q$。

对于等式，设$x \ne 0$和$1 < p < \infty$，并令$y_i = x_i |x_i|^{p-2}$，当$x_i = 0$时取$y_i = 0$。则$\bar y_i x_i = |x_i|^p$，所以$y^* x = \lVert x \rVert_p^p$。由于$(p - 1) q = p$，$\lVert y \rVert_q = (\sum_i |x_i|^p)^{1/q} = \lVert x \rVert_p^{p/q}$，和$\lVert x \rVert_p \, \lVert y \rVert_q = \lVert x \rVert_p^{1 + p/q} = \lVert x \rVert_p^p$。对于$p = 1$，取$y_i = x_i / |x_i|$，或当$x_i = 0$时取$y_i = 0$。对于$p = \infty$，取$y = e_k$，其中$|x_k|$是最大模。
:::

对于$p = 2$这是柯西-施瓦茨不等式。等号成立的情况给出了$p$-范数作为最大值的公式：
$$ \lVert x \rVert_p = \max_{\lVert y \rVert_q = 1} |y^* x| . $$ {#eq:cond-p-norm-max}
对于每一个$y$，函数$x \mapsto |y^* x|$满足三角不等式，且最多存在这样的函数也满足。因此$\lVert x + z \rVert_p \le \lVert x \rVert_p + \lVert z \rVert_p$，即闵可夫斯基不等式，且$p$-范数对每一个$p \ge 1$都是一个范数。

## 对偶范数

公式@eq:cond-p-norm-max将$p$-范数与$q$-范数配对。每一个范数都有这样的搭档。

::: definition def:cond-dual-norm (对偶范数)
设$\lVert \cdot \rVert$是$F^n$上的一个范数。其**对偶范数**是
$$ \lVert y \rVert_D = \max_{x \ne 0} \frac{|y^* x|}{\lVert x \rVert} = \max_{\lVert x \rVert = 1} |y^* x| . $$ {#eq:cond-dual-norm}
**共轭向量** $x \ne 0$是一个向量 $y$，满足 $\lVert y \rVert_D = 1$ 和 $y^* x = \lVert x \rVert$。
:::

最大值存在，因为范数的单位球是闭而有界的，就像算子范数（@def:man-operator-norm）一样。对偶范数是一个范数：它是正的，因为当$y \ne 0$时$|y^* y| > 0$；它作为函数$y \mapsto |y^* x|$的最大值，满足三角不等式。由定义可得到赫尔德不等式的一般形式：
$$ |y^* x| \le \lVert y \rVert_D \, \lVert x \rVert . $$ {#eq:cond-dual-holder}
由@thm:cond-holder可知，$p$-范数的对偶是$q$-范数。因此，1-范数与$\infty$-范数互为对偶，而2-范数是其自身的对偶。测试`TestDualVector`检验了`DualVector`在$p = 1, 2, 3$和$\infty$情况下的对偶向量。

::: proposition prop:cond-dual-dual (对偶的对偶)
对偶范数的对偶就是原来的范数：对一切$x \in F^n$都有$\lVert x \rVert_{DD} = \lVert x \rVert$。等价地说，每个$x \ne 0$都有一个对偶向量。
:::

::: proof
由@eq:cond-dual-holder得$|y^* x| \le \lVert y \rVert_D \, \lVert x \rVert$，所以$\lVert x \rVert_{DD} \le \lVert x \rVert$。为证另一个不等式，设$x \ne 0$和$x_0 = x / \lVert x \rVert$。范数的单位球$B$是闭的、凸的，并且以$0$为内点，$x_0$在它的边界上。一个有内点的闭凸集在边界的每一点处都有支撑超平面[@hornjohnson2013，第5.5节]。所以存在$F^n$上的非零实线性函数$\ell$，使得对所有$z \in B$都有$\ell(z) \le \ell(x_0)$。$F^n$上的每个实线性函数都具有形式$\ell(z) = \operatorname{Re}(y^* z)$；又因为$\ell(0) = 0 < \ell(x_0)$，我们可以把$y$缩放，使$\ell(x_0) = 1$。对$z \in B$，选取$\theta$，使$e^{i\theta} y^* z = |y^* z|$。于是$e^{i\theta} z \in B$，且$|y^* z| = \ell(e^{i\theta} z) \le 1$。所以$\lVert y \rVert_D \le 1$。又有$|y^* x_0| \le 1$和$\operatorname{Re}(y^* x_0) = 1$，因此$y^* x_0 = 1$、$\lVert y \rVert_D = 1$以及$y^* x = \lVert x \rVert$。这个$y$是$x$的一个对偶向量，它证明了$\lVert x \rVert_{DD} \ge \lVert x \rVert$。
:::

例：$x = (3, -4, 12)$的对偶向量为$y = (1, -1, 1)$（对应1-范数），为$y = x/13$（对应2-范数），为$y = (0, 0, 1)$（对应$\infty$-范数）。对偶向量不必唯一。对于$\infty$-范数和$x = (1, 1)$，每一个$y = (t, 1 - t)$满足$0 \le t \le 1$都是一个对偶向量。

## 绝对值范数与单调范数

$p$-范数只看矩阵元素的大小。并非每个范数都如此：对可逆的$M$，$\lVert x \rVert = \lVert Mx \rVert_2$是一个范数；但当$M$的行是$(1, 1)$和$(0, 1)$时，它在$(1, 1)$和$(1, -1)$处给出的值不同。我们用$|x|$表示由各元素绝对值$|x_i|$组成的向量；当每个$i$都满足$|x_i| \le |y_i|$时，记为$|x| \le |y|$。

::: definition def:cond-absolute-norm (绝对值范数与单调范数)
若$F^n$上的范数对所有$x$都满足$\lVert\, |x| \,\rVert = \lVert x \rVert$，它就是**绝对的**。若$|x| \le |y|$总能推出$\lVert x \rVert \le \lVert y \rVert$，它就是**单调的**。
:::

$p$-范数既是绝对的又是单调的。鲍尔、施特尔和维茨加尔证明了这两个性质是等价的[@bauerstoerwitzgall1961]。这一性质还有第三种用对角矩阵表述的形式，后面各章用的正是这种形式。

::: proposition prop:cond-absolute-monotone (绝对范数是单调的。)
对于$F^n$上的范数，下列条件等价。

1. 范数是单调的。
2. 范数是绝对的。
3. 对于每一个对角矩阵 $D = \operatorname{diag}(d_1, \dots, d_n)$，算子范数是 $\lVert D \rVert = \max_i |d_i|$。
:::

::: proof
(1) 推出 (2)：向量 $x$ 和 $|x|$ 的模相同，因此 $|x| \le \big|\, |x| \,\big|$ 和 $\big|\, |x| \,\big| \le |x|$ 相等，由单调性得到 $\lVert x \rVert$ 与 $\lVert\, |x| \,\rVert$ 之间的两个不等式。

(2) 推出 (1)：设范数是绝对范数，且 $|x| \le |y|$。把 $x$ 和 $y$ 分别换成 $|x|$ 和 $|y|$，范数不变。我们可以逐项增大，从 $|x|$ 变到 $|y|$，所以只需证明增大一个分量不会使范数减小。固定除第 $k$ 个分量以外的所有分量。设 $f(t)$ 是向量在第 $k$ 个分量取 $t$ 时的范数，其中 $t$ 为实数。由三角不等式，函数 $f$ 是凸函数；又因为范数是绝对范数，它是偶函数。对于 $0 \le s \le t$ 且 $t > 0$，写出 $s = \lambda t + (1 - \lambda)(-t)$，其中 $\lambda = (t + s)/(2t)$。于是 $f(s) \le \lambda f(t) + (1 - \lambda) f(-t) = f(t)$。

(1) 推出 (3)：逐项可得 $|Dx| \le \max_i |d_i| \cdot |x|$，因此 $\lVert Dx \rVert \le \max_i |d_i| \, \lVert x \rVert$。若 $|d_k|$ 最大，则 $\lVert D e_k \rVert = |d_k| \, \lVert e_k \rVert$，所以上界可以达到。

(3) 推出 (1)：设 $|x| \le |y|$。当 $y_i \ne 0$ 时，令 $d_i = x_i / y_i$，否则令 $d_i = 0$，此时 $x_i = 0$ 也成立。则 $x = Dy$ 且 $|d_i| \le 1$，所以 $\lVert x \rVert \le \lVert D \rVert \, \lVert y \rVert \le \lVert y \rVert$。
:::

反例：上面的范数 $\lVert x \rVert = \lVert Mx \rVert_2$ 不是绝对范数，因为 $(1, 1)$ 的范数是 $\sqrt5$，而 $(1, -1)$ 的范数是 1。它也不是单调的：$x = (1, 0)$ 的范数是 1，而 $y = (1, -\frac12)$ 满足 $My = (\frac12, -\frac12)$，范数为 $1/\sqrt2$，尽管 $|x| \le |y|$。

::: check chk:cond-vector-norms
1. 求 $\lVert x \rVert_1$、$\lVert x \rVert_2$、$\lVert x \rVert_4$ 和 $\lVert x \rVert_\infty$ 对 $x = (1, -2, 2)$ 的值。
2. 求 1-范数和 $\infty$-范数的对偶向量 $x = (1, -2, 2)$。
3. 证明 $\lVert x \rVert = 2|x_1| + |x_2|$ 是 $\mathbb{R}^2$ 上的绝对范数，并求其对偶范数。
:::
