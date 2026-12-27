---
title: 连续性
---

对多项式$p$，@ex:cont-limit-algebra得到了$\lim_{x \to a} p(x) = p(a)$：极限等于函数值。对@ex:cont-no-limit中的$H$，这在0处不成立，$H$的图像在那里断开。在中学里，连续函数是指图像可以不抬笔一笔画出的函数。这个定义逐点把这一想法精确化：当$x$在$a$附近发生微小变化时，$f(x)$在$f(a)$附近也发生微小变化。

再取$f(x) = x^2$在$a = 1$处。依照@ex:cont-limit-proofs的方法（$\delta = \min(1, \varepsilon/3)$），只需$|x - 1| < 0.0033$，就能得到$|x^2 - 1| < 0.01$。这是@fig:cont-epsilon-delta的盒子，但现在盒子的中心是图像上的点$(a, f(a))$，且点$x = a$是允许的。

::: definition def:continuous-at (一点处的连续性)
设$f : D \to \mathbb{R}$和$a \in D$。函数$f$在$a$处是**连续**的，当且仅当对于每一个$\varepsilon > 0$，都存在一个$\delta > 0$，使得
$$ |f(x) - f(a)| < \varepsilon \quad\text{for all } x \in D \text{ with } |x - a| < \delta . $$
如果$f$在$a$处不连续，则它在$a$处不连续，且$a$是$f$的一个间断点。
:::

这个定义与@def:function-limit有两点不同：$a$必须在$D$内，且$L$是$f(a)$。若$a$是$D$中的一点，且$D$的其他点可以任意接近它，则两个定义一致：$f$在$a$处连续当且仅当$\lim_{x \to a} f(x) = f(a)$。这是我们最常用的形式。若$a$附近没有$D$的其他点，如$D = \{1, 2, 3\}$中$a = 1$的情形，则$\delta$很小时只留下$x = a$，每个$f$在$a$处都连续。

::: definition def:continuous-on (一个集合上的连续性)
设$f : D \to \mathbb{R}$和$S \subseteq D$。函数$f$在$S$上连续，是指它在$S$的每一点都连续。**连续函数**是在其定义域每一点都连续的函数。
:::

用@thm:sequential-criterion可知，连续性是关于序列的陈述，这也是我们在大多数证明中所采用的方式。

::: corollary cor:cont-sequential (序列连续性)
函数$f : D \to \mathbb{R}$在$a \in D$处连续，当且仅当对$D$中每个满足$x_n \to a$的序列$(x_n)$，都有$f(x_n) \to f(a)$。
:::

::: proof
满足$x_n = a$的项有$f(x_n) = f(a)$，所以它们不改变结论。对其余的项，用@thm:sequential-criterion并取$L = f(a)$。若$a$附近没有$D$的其他点，则$D$中每个趋于$a$的序列从某个下标起等于$a$，两边都成立。
:::

::: lean cor:cont-sequential
:::

所以连续函数与序列极限可交换：$f(\lim x_n) = \lim f(x_n)$。@sec:cont-limit-algebra中的规则给出了最初的连续函数。

::: theorem thm:continuity-algebra (连续函数的和、积与商)
设$f$和$g$在$a \in D$处连续。则$f + g$、$cf$对每个数$c$，以及$fg$在$a$处连续。若$g(a) \ne 0$，则$f/g$在$a$处连续。
:::

::: proof
设$D$中的$x_n \to a$。由@cor:cont-sequential，$f(x_n) \to f(a)$且$g(x_n) \to g(a)$。于是由@thm:limit-algebra得$f(x_n) + g(x_n) \to f(a) + g(a)$，$cf$和$fg$同理，因此由@cor:cont-sequential得连续性。对于$f/g$，其定义域是满足$g(x) \ne 0$的$x \in D$的集合，且其中任一序列满足$g(x_n) \to g(a) \ne 0$，所以$f(x_n)/g(x_n) \to f(a)/g(a)$。
:::

::: proposition prop:polynomials-continuous (多项式是连续的)
每一个多项式$p(x) = c_0 + c_1 x + \dots + c_k x^k$在$\mathbb{R}$上连续。每一个有理函数$p/q$，由多项式$p$和$q$构成，在每个$a$处连续，前提是$q(a) \ne 0$成立。
:::

::: proof
常数函数是连续的，可取任意$\delta$。函数$x \mapsto x$是连续的，取$\delta = \varepsilon$即可。由@thm:continuity-algebra并对$j$归纳，每个幂$x^j = x \cdot x^{j - 1}$都连续，所以每个$c_j x^j$都连续，它们的和也连续。关于$p/q$的结论是@thm:continuity-algebra中的商的部分。
:::

有些函数不是由$x$通过四则运算构造出来的。对于这些函数，我们回到定义本身。

::: example ex:cont-sqrt (另外两个连续函数)
1. 绝对值。由三角不等式（@thm:reals-triangle）得不等式$\big||x| - |a|\big| \le |x - a|$，它表明在每个$a$处取$\delta = \varepsilon$即可。所以$x \mapsto |x|$在$\mathbb{R}$上连续。
2. $[0, \infty)$的平方根。在$a > 0$处，
$$ \left|\sqrt x - \sqrt a\right| = \frac{|x - a|}{\sqrt x + \sqrt a} \le \frac{|x - a|}{\sqrt a} , $$
所以$\delta = \varepsilon\sqrt a$即可。在$a = 0$处，当$0 \le x < \varepsilon^2$时$\sqrt x < \varepsilon$，所以$\delta = \varepsilon^2$即可。$\delta$的选取取决于$a$：在0附近必须更小。第6章将结合一致连续性再讨论这个问题。
:::

接下来是复合。如果$g$在$a$处连续，且$f$在$g(a)$处连续，那么$x$的微小变化会带来$g(x)$的微小变化，进而带来$f(g(x))$的微小变化。@fig:cont-composition展示了这两步过程。

::: figure fig:cont-composition {fig=n1-composition-continuity width=0.8}
$f \circ g$在$a$处的连续性，分两步看。目标是$f(b)$附近半宽为$\varepsilon$的区间，其中$b = g(a)$。由$f$在$b$处连续，可得到$b$附近半宽为$\eta$的区间，$f$把它映入目标区间。由$g$在$a$处连续，可得到$a$附近半宽为$\delta$的区间，$g$把它映入中间区间。
:::

::: theorem thm:composition-continuous (连续函数的复合)
设$g : D \to \mathbb{R}$和$f : E \to \mathbb{R}$，对所有$x \in D$都有$g(x) \in E$。若$g$在$a$处连续，且$f$在$b = g(a)$处连续，则$f \circ g$在$a$处连续。
:::

::: proof
设$\varepsilon > 0$。由于$f$在$b$处连续，存在一个$\eta > 0$，使得对所有满足$|y - b| < \eta$的$y \in E$，都有$|f(y) - f(b)| < \varepsilon$。由于$g$在$a$处连续，把其中的$\varepsilon$换成$\eta$，存在一个$\delta > 0$，使得对所有满足$|x - a| < \delta$的$x \in D$，都有$|g(x) - b| < \eta$。对于这样的$x$，令$y = g(x)$：则有$y \in E$和$|y - b| < \eta$，因此$|f(g(x)) - f(g(a))| < \varepsilon$。
:::

例如$\sqrt{1 + x^2}$在$\mathbb{R}$上连续：它是取值为正的多项式的平方根。同样地，对每个多项式$p$，$|p(x)|$都连续。连续性还能保持函数值在该点附近的符号，第六章用这一事实证明介值定理。

::: proposition prop:cont-sign (连续函数在一点附近保持其符号。)
设$f$在$a$处连续，且$f(a) > 0$成立。则存在一个$\delta > 0$，使得对所有$x \in D$，只要$|x - a| < \delta$成立，就有$f(x) > f(a)/2 > 0$。所有符号取反时结论同样成立。
:::

::: proof
取$\varepsilon = f(a)/2$应用@def:continuous-at。当$|x - a| < \delta$时，得到$f(x) > f(a) - \varepsilon = f(a)/2$。
:::

::: pitfall pit:cont-limit-of-composition
对于极限而言，与连续性不同，外函数必须是连续的。设 $g(x) = 0$ 对所有 $x$ 成立，且设 $f(y) = 1$ 在 $y \ne 0$ 和 $f(0) = 0$ 上成立。则 $\lim_{x \to 0} g(x) = 0$ 与 $\lim_{y \to 0} f(y) = 1$，但 $f(g(x)) = 0$ 对所有 $x$ 成立，因此 $\lim_{x \to 0} f(g(x)) = 0 \ne 1$。当 $f$ 在极限 $g$（即 @exr:cont-limit-composition）处连续时，“$\lim f(g(x)) = f(\lim g(x))$”的规则成立。
:::

::: remark rem:cont-domain-matters (定义域很重要)
连续性取决于定义域。函数$H$作为定义在$\mathbb{R}$上的函数，在0处不连续。把它限制在$[0, \infty)$上，就是常数1，是连续的。函数$1/x$在$D = \mathbb{R} \setminus \{0\}$上每一点都连续，因此是连续函数，尽管它的图像分成两段。它在0处没有定义，所以谈不上在0处是否连续。
:::

::: check chk:cont-continuity
1. 求一个$\delta$，说明$x^2$在$a = 3$处连续，其中$\varepsilon = 0.1$。
2. 在哪些点上$\dfrac{x + 1}{x^2 - 4}$是连续的？请列出所使用的结论。
3. 用@cor:cont-sequential证明$H$在0处不连续，只需用一个数列。
:::
