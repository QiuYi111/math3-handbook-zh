---
title: 练习
---

::: exercise exr:cont-linear-limits {level=1}
由@def:function-limit证明$\lim_{x \to 2} (3x - 1) = 5$和$\lim_{x \to -1} (4 - 2x) = 6$。对这两个极限，各给出一个在$\varepsilon = 0.01$时可用的$\delta$。
:::

::: exercise exr:cont-quadratic-limit {level=1}
由@def:function-limit证明$\lim_{x \to 3} x^2 = 9$。先将范围限制在$|x - 3| < 1$，并估计$|x + 3|$。给出一个在$\varepsilon = 0.1$时可用的$\delta$，并在两点$x = 3 \pm \delta$处检验它。
:::

::: exercise exr:cont-rational-limit {level=1}
由@def:function-limit证明$\lim_{x \to 1} \dfrac{1}{x + 1} = \dfrac12$和$\lim_{x \to 2} \dfrac{x^2 - 4}{x - 2} = 4$。
:::

::: exercise exr:cont-one-sided-compute {level=1}
求给定点处的左右极限，判断极限是否存在。

1. 求$f(x) = \dfrac{|x|}{x}$在$0$处的（左右极限，并判断极限是否存在）。
2. 求$f(x) = \lfloor x \rfloor$在$2$和$2.5$处的（左右极限，并判断极限是否存在）。
3. 求$f(x) = \dfrac{x^2 + x}{|x|}$在$0$处的（左右极限，并判断极限是否存在）。
4. 求$f(x) = \sqrt{x - 1}$在$1$处的（左右极限，并判断极限是否存在），其中定义域为$[1, \infty)$。
:::

::: exercise exr:cont-infinity-compute {level=1}
由@def:limit-at-infinity证明$\lim_{x \to \infty} \dfrac{3x + 2}{x - 1} = 3$，并给出一个在$\varepsilon = 0.01$时可用的$M$。然后利用@sec:cont-limit-algebra的法则求$\lim_{x \to \infty} \dfrac{x^2}{x^2 + 1}$和$\lim_{x \to -\infty} \dfrac{x^3 + 1}{2x^3 - x}$。
:::

::: exercise exr:cont-classify-ex {level=1}
对每个函数，找出其不连续的点，并将每个不连续点分类为跳跃间断、可去间断或本质间断。

1. $f(x) = x - \lfloor x \rfloor$.
2. $f(x) = \dfrac{x^2 - 9}{x - 3}$，$x \ne 3$，且$f(3) = 0$。找出不连续点并分类。
3. $f(x) = \dfrac{1}{x - 1}$，$x \ne 1$，且$f(1) = 0$。找出不连续点并分类。
4. $f(x) = x^2$（$x \le 1$）和$f(x) = 2x - 1$（$x > 1$）。找出不连续点并分类。
:::

::: exercise exr:cont-one-point {level=2}
当$x$为有理数时，令$f(x) = x$；当$x$为无理数时，令$f(x) = 0$。证明$f$在 0 处连续，在每个$a \ne 0$处不连续。再给出一个恰在 1 和 2 两点连续的函数。
:::

::: exercise exr:cont-sequential-infinity {level=2}
叙述无穷远处极限的序列准则：$\lim_{x \to \infty} f(x) = L$当且仅当对定义域中满足$x_n \to \infty$的每个数列$(x_n)$，都有$f(x_n) \to L$。仿照@thm:sequential-criterion的证明，证明两个方向。在第二个方向中，怎样选出点$x_n$？
:::

::: exercise exr:cont-max-min {level=2}
设$f$和$g$在$a$处连续。证明$\max(f, g)$和$\min(f, g)$在$a$处连续。利用恒等式$\max(u, v) = \tfrac12\big(u + v + |u - v|\big)$，并找出$\min$的类似恒等式。
:::

::: exercise exr:cont-cancellation {level=2 compute=true}
编写一个简短程序，对$x = 10^{-k}$、$k = 1, \dots, 17$，以`float64`类型打印$(\sqrt{1 + x} - 1)/x$和$1/(\sqrt{1 + x} + 1)$。

1. 对哪些$k$，第一个公式与$\tfrac12$在 6 位上一致？对哪些$k$，它给出 0？
2. 利用 1 附近`float64`数间距的大小（约为$2.2 \times 10^{-16}$）来解释第一个公式为什么失效。
3. 证明当$x \to 0$时两个公式的极限都是$\tfrac12$，并解释为什么第二个公式是更好的程序。
:::

::: exercise exr:cont-lipschitz {level=2}
若函数$f$在$D$上满足$|f(x) - f(y)| \le K|x - y|$对所有$x, y \in D$成立，则称它是 Lipschitz 函数，常数为$K$。证明这样的函数在$D$的每一点连续，且$\delta$只依赖于$\varepsilon$。证明$|x|$、$\sqrt{x^2 + 1}$和$1/x$在$[1, \infty)$上都是 Lipschitz 函数，并分别求出一个常数。
:::

::: exercise exr:cont-limit-composition {level=2}
设$\lim_{x \to a} g(x) = b$，且$f$在$b$处连续。证明$\lim_{x \to a} f(g(x)) = f(b)$。利用这一结果求$\lim_{x \to 0} \sqrt{4 + x^2}$和$\lim_{x \to \infty} \sqrt{\dfrac{9x + 1}{x + 2}}$。解释为什么@pit:cont-limit-of-composition并不与这一结果矛盾。
:::

::: exercise exr:cont-monotone-jumps {level=3}
设$f$在$[a, b]$上是递增的。

1. 设$a < c_1 < c_2 < \dots < c_k < b$是$f$有跳跃$j_1, \dots, j_k$的点。证明$j_1 + \dots + j_k \le f(b) - f(a)$。
2. 由此推出：对每个$n \ge 1$，在$(a, b)$中大于$1/n$的跳跃至多有$n\big(f(b) - f(a)\big)$个。
3. 用第 2 部分给出@prop:monotone-discontinuities-countable的另一个证明，这个证明列出间断点，而不是把它们映到$\mathbb{Q}$中。
:::

::: exercise exr:cont-additive {level=3}
设$f : \mathbb{R} \to \mathbb{R}$连续，且对所有$x$和$y$满足$f(x + y) = f(x) + f(y)$，并设$c = f(1)$。

1. 证明对每个整数$n$，$f(0) = 0$、$f(-x) = -f(x)$和$f(nx) = n f(x)$成立。
2. 证明对每个有理数$p/q$，都成立$f(p/q) = c\,p/q$。
3. 利用连续性及@thm:reals-rationals-dense证明对所有$x$有$f(x) = cx$。
:::

::: exercise exr:cont-jumps-at-rationals {level=3}
把有理数列为$r_1, r_2, r_3, \dots$（由第 10 章 F1，它们可数），并令
$$ f(x) = \sum_{n \,:\, r_n < x} \frac{1}{2^n} , $$
即对满足$r_n < x$的所有$n$求和$2^{-n}$。利用第 4 章证明：对每个$x$，该级数收敛。证明$f$递增，在$r_n$处有跳跃$2^{-n}$，并且在每个无理数处连续。
:::

::: exercise exr:cont-doubling {level=3}
设$f : \mathbb{R} \to \mathbb{R}$连续，且对所有$x$满足$f(2x) = f(x)$。证明$f$是常数。去掉连续性后结论还成立吗？
:::

::: exercise exr:cont-thomae-volterra {level=4 source=abbott2015}
证明：不存在在每个有理数处连续、在每个无理数处不连续的函数$f : \mathbb{R} \to \mathbb{R}$。托马函数（@prop:cont-thomae）表明相反的情形是可能的。请按以下步骤进行。

1. 对于$n \ge 1$，若存在一个以$x$为中心的开区间，使得在此区间上$f$的任意两个值之差的绝对值小于$1/n$，则称点$x$对$n$是“好的”。证明：$f$在$x$处连续当且仅当$x$对每一个$n$都是“好的”。
2. 证明：对$n$而言好的点构成集合$G_n$，它具有如下性质：$G_n$中的每个点都落在$G_n$内的某个开区间中。
3. 假设$f$恰好在有理数处连续。将有理数排列成$r_1, r_2, \dots$，并构造闭区间$I_1 \supseteq I_2 \supseteq \dots$，满足$I_n \subseteq G_n$和$r_n \notin I_n$。用@prop:reals-nested-intervals在所有区间中找到一点，从而推出矛盾。
:::

## 讨论一下

- 在学校里，我们通过代入$x = a$来求极限。与同伴讨论：这种方法何时给出正确答案？各举一例：一例给出错误答案，一例得不到答案。
- 极限的定义形式是“对每一个$\varepsilon$，存在一个$\delta$”。如果将顺序反过来，变为“存在一个$\delta$，使得对每一个$\varepsilon$”，会有什么变化？哪些函数满足这个反向陈述？
- 连续函数的图像总是可以一笔画成，不用抬笔吗？请结合@fig:cont-thomae和$1/x$讨论。
- 用@fig:cont-epsilon-delta向朋友说明数$\varepsilon$和$\delta$的含义，并解释为什么$\varepsilon$越小，所需的$\delta$也越小。
- 小项目：对于$f(x) = x^2$，在$a = 1$处，对$\varepsilon < 1$有效的最大$\delta$是从1到方程$x^2 = 1 \pm \varepsilon$的两个解中较近的那一个的距离。编写一个程序，对$\varepsilon = 0.5, 0.1, 0.01, 0.001$，输出这个$\delta$和@ex:cont-limit-proofs的$\delta = \min(1, \varepsilon/3)$。求当$\varepsilon \to 0$时它们比值的极限，并用图像在1处的斜率解释这一结果。
