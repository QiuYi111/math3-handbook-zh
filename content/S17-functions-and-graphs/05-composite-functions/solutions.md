---
title: 答案与解法
---

## 自我检测

::: answer chk:fcomp-row
1. $f(3) = 1$，所以 $(g \circ f)(3) = g(1) = 2$。$g(3) = 12$，所以 $(f \circ g)(3) = f(12) = 19$。$(g \circ f)(x) = (2x - 5)^2 + (2x - 5) = 4x^2 - 18x + 20$。
2. $f \circ f$: $1 \mapsto 3$, $2 \mapsto 3$, $3 \mapsto 3$, $4 \mapsto 2$. $g \circ g$: $1 \mapsto 4$, $2 \mapsto 4$, $3 \mapsto 1$, $4 \mapsto 4$.
3. $(g \circ f)(2) = g(3) = 1$和$(f \circ g)(4) = f(2) = 3$。
4. $f(3x) - 1 = \big(s_{-1} \circ (f \circ m_3)\big)(x)$.
:::

::: answer chk:fcomp-order
1. $(f \circ g)(x) = 2(x - 3) = 2x - 6$和$(g \circ f)(x) = 2x - 3$在任何$x$上都不相等，因为$-6 \ne -3$。
2. 是的。$b(c - 1) = 3 \cdot (-3) = -9$和$d(a - 1) = (-3) \cdot 3 = -9$。两个复合函数都是$-8x - 9$。
3. 对$x \ne -1$，$(h \circ g \circ f)(x) = \frac{1}{(x + 1)^2}$；对$x \ne 0$，$(f \circ g \circ h)(x) = \frac{1}{x^2} + 1$。
:::

::: answer chk:fcomp-domain
1. $9 - x^2 \ge 0$给出$[-3, 3]$。$x^2 - 9 \ne 0$给出所有$x$，除了$\pm 3$。
2. 定义域是$[1, \infty)$，在此有$(g \circ f)(x) = (x - 1) + 1 = x$。图像是从点$(1, 1)$向右延伸的$y = x$射线。
3. 内层函数$x^2 + 16$的值域是$[16, \infty)$，因此复合函数的值域为$[4, \infty)$。对于$x^4 - 2x^2$，令$u = x^2 \ge 0$，并令$g(u) = (u - 1)^2 - 1$。顶点$u = 1$在$x = \pm 1$处取得，因此值域为$[-1, \infty)$。
:::

::: answer chk:fcomp-split
1. $f(x) = 3x - 2$和$g(u) = \sqrt u$；$f(x) = x^2 + 1$和$g(u) = u^3$；$f(x) = x + 5$和$g(u) = \frac2u$。
2. $B(x) = x + 1$和$A(u) = -2u + 3$。
3. $(u - 1)(u - 9) = 0$给出$x = \pm 1$和$x = \pm 3$。$(u + 2)(u - 1) = 0$只给出$u = 1$，因为$u = x^2 \ge 0$，所以$x = \pm 1$。
:::

::: answer chk:fcomp-iterate
1. $f^2(x) = 3 - (3 - x) = x$。因此每个偶数次迭代都是恒等映射，并且$f^{100}(5) = 5$。
2. $x^2 - 6 = x$给出$(x - 3)(x + 2) = 0$，因此解为3和$-2$。$\frac x4 + 3 = x$给出$x = 4$。
3. $p = \frac{2}{1 - 1/3} = 3$，且$f^n(0) = 3 + \frac{0 - 3}{3^n} = 3 - \frac{3}{3^n}$。
:::

## 练习题

::: solution exr:fcomp-values
(a) $g(5) = 26$ (b) $f(10) = 19$ (c) $f(5) = 9$ (d) $g(2) = 5$ (e) $f(5) = 9$ (f) $g(-1) = 2$
:::

::: solution exr:fcomp-formulas
$(g \circ f)(x) = (3x + 2)^2 - 1 = 9x^2 + 12x + 3$. $(f \circ g)(x) = 3(x^2 - 1) + 2 = 3x^2 - 1$. $(f \circ f)(x) = 3(3x + 2) + 2 = 9x + 8$. $(g \circ g)(x) = (x^2 - 1)^2 - 1 = x^4 - 2x^2$.
:::

::: solution exr:fcomp-table
(a) $g \circ f$: $1 \mapsto 3$, $2 \mapsto 2$, $3 \mapsto 1$, $4 \mapsto 4$. $f \circ g$: $1 \mapsto 1$, $2 \mapsto 2$, $3 \mapsto 4$, $4 \mapsto 3$. $f \circ f$: $1 \mapsto 4$, $2 \mapsto 3$, $3 \mapsto 2$, $4 \mapsto 1$.

(b) $f \circ f$将1与4互换，将2与3互换。因此$f^4 = (f \circ f) \circ (f \circ f)$把每个$x$变回它自身：$f^4(x) = x$对$x = 1, 2, 3, 4$成立。
:::

::: solution exr:fcomp-graph-read
$(f \circ g)(0) = f(4) = 2$，$(f \circ g)(4) = f(2) = 3$，$(g \circ f)(2) = g(3) = 1$，$(f \circ f)(0) = f(1) = 2$和$(g \circ g)(1) = g(2) = 0$。
:::

::: solution exr:fcomp-fixed
(a) $x^2 - 2x = x$给出$x(x - 3) = 0$：0和3。(b) $3x - 4 = x$给出2。(c) $\frac1x = x$给出$x^2 = 1$：$-1$和1。(d) $x^3 = x$给出$x(x - 1)(x + 1) = 0$：$-1$，0和1。
:::

::: solution exr:fcomp-iterate-values
(a) $f(2) = 4$，$f^2(2) = f(4) = 10$和$f^3(2) = f(10) = 28$。

（b）$f^2(x) = 3(3x - 2) - 2 = 9x - 8$和$f^3(x) = 3(9x - 8) - 2 = 27x - 26$。但$\big(f(x)\big)^2 = 9x^2 - 12x + 4$是另一个函数：在$x = 0$处，第一个是$-8$，第二个是4。
:::

::: solution exr:fcomp-domain
(a) $(g \circ f)(x) = \frac{1}{\sqrt x - 4}$。需要$x \ge 0$和$\sqrt x \ne 4$，所以定义域是$[0, 16) \cup (16, \infty)$。$(f \circ g)(x) = \sqrt{\frac{1}{x - 4}}$。需要$x \ne 4$和$\frac{1}{x - 4} \ge 0$，所以定义域是$(4, \infty)$。

(b) $(g \circ f)(x) = (\sqrt{x - 1})^2 = x - 1$，定义域为$[1, \infty)$。$(f \circ g)(x) = \sqrt{x^2 - 1}$，定义域为$|x| \ge 1$，即$(-\infty, -1] \cup [1, \infty)$。
:::

::: solution exr:fcomp-decompose
(a) $f(x) = x^2 - 3x$和$g(u) = u^4$。(b) $f(x) = 5 - 2x$和$g(u) = \sqrt u$。(c) $f(x) = x^2 + 1$和$g(u) = \frac{1}{u^3}$。(d) $f(x) = x + 1$和$g(u) = u^2 + 3u - 2$。(e) $f(x) = x - 2$，$g(u) = 1 + u^2$和$h(v) = \sqrt v$，因此该函数为$h \circ g \circ f$。其他答案也可能。
:::

::: solution exr:fcomp-commute
(a) 根据@prop:fcomp-linear-commute，代入$a = 2$和$b = 1$，条件为$1 \cdot (c - 1) = d \cdot 1$，所以$d = c - 1$。这些函数对所有$c$都是$g(x) = cx + c - 1$，例如$3x + 2$和$-x - 2$。

(b) $g(-1) = -c + c - 1 = -1$。理由：设$g$与$f$可交换。那么$f(g(-1)) = g(f(-1)) = g(-1)$，因为$f(-1) = -1$。所以$g(-1)$是$f$的不动点。由@thm:fcomp-linear-iterate，$f$唯一的不动点是$-1$，因此$g(-1) = -1$。
:::

::: solution exr:fcomp-range
（a）内层函数$x^2 + 9$的值域是$[9, \infty)$，因此值域为$[3, \infty)$。

(b) 内层函数$x^2 + 4$的值域是$[4, \infty)$。对于$u \ge 4$，$0 < \frac1u \le \frac14$，并且$\left(0, \frac14\right]$中每个$y$都是$\frac1u$，对$u = \frac1y \ge 4$而言。值域是$\left(0, \frac14\right]$。

(c) 令$u = x^2 \ge 0$，外层函数是$u^2 - 4u + 1 = (u - 2)^2 - 3$。顶点$u = 2$在$x = \pm\sqrt 2$处取得，且每个$u \ge 0$都能取到。因此值域是$[-3, \infty)$。

(d) 令$u = x^2 \ge 0$，外层函数是$(u + 2)^2 - 3$。对于$u \ge 0$，其值至少为$4 - 3 = 1$，且每个$y \ge 1$都在$u = \sqrt{y + 3} - 2 \ge 0$处取到。值域是$[1, \infty)$。
:::

::: solution exr:fcomp-solve
（a）代入$u = x^2 + x$。然后$u^2 - 8u + 12 = (u - 2)(u - 6) = 0$。方程$x^2 + x = 2$给出$(x - 1)(x + 2) = 0$，而$x^2 + x = 6$给出$(x - 2)(x + 3) = 0$。解为$-3$、$-2$、1 和 2。

(b) $(u - 9)(u + 2) = 0$，其中$u = x^2$。根$u = -2$不可能，且$x^2 = 9$给出$x = \pm 3$。

(c) 定义域是$x \ge 0$。令$u = \sqrt x$，则$x = u^2$和$u^2 - 5u + 6 = (u - 2)(u - 3) = 0$。于是$\sqrt x = 2$或$\sqrt x = 3$，所以$x = 4$或$x = 9$。检验：$4 - 10 + 6 = 0$和$9 - 15 + 6 = 0$。
:::

::: solution exr:fcomp-parity
(a) 对每个$x$，$(g \circ f)(-x) = g(f(-x)) = g(-f(x)) = g(f(x)) = (g \circ f)(x)$。第二步利用了$f$是奇函数，第三步利用了$g$是偶函数。

(b) $(g \circ f)(x) = |x^3| - 1 = |x|^3 - 1$，且$|-x|^3 - 1 = |x|^3 - 1$。因此它是偶函数。

(c) $(g \circ f)(x) = x^3 + 1$。它在$-1$处的值是0。这与它在1处的值2不同，也与$-2$不同。因此它既不是偶函数也不是奇函数。
:::

::: solution exr:fcomp-linear-iterate
(a) $p = \frac{4}{1 - 1/3} = 6$.

（b）由@thm:fcomp-linear-iterate，$f^n(0) - 6 = \frac{0 - 6}{3^n}$，得$f^n(0) = 6 - \frac{6}{3^n}$。

（c）我们需要$\frac{6}{3^n} < 0.01$，即$3^n > 600$。由于$3^5 = 243$和$3^6 = 729$，最小的$n$是6。
:::

::: solution exr:fcomp-tank
(a) $f(w) = 0.9w + 50$。不动点是$p = \frac{50}{1 - 0.9} = 500$。

(b) $f^n(300) - 500 = 0.9^n (300 - 500)$，所以经过$n$周，池塘中含有$500 - 200 \cdot 0.9^n$升。对于$n = 4$：$500 - 200 \cdot 0.6561 = 368.78$升。

（c）我们需要$200 \cdot 0.9^n < 50$，也就是$0.9^n < 0.25$。现在有$0.9^{13} = 0.254\dots$和$0.9^{14} = 0.228\dots$，所以答案是14周。
:::

::: hint exr:fcomp-inner
(a) $2f(x) + 3 = 4x^2 + 1$给出$f(x) = 2x^2 - 1$。(b) 用$u = 2x + 3$表示右边：$4x^2 + 12x + 10 = (2x + 3)^2 + 1$，因此$f(u) = u^2 + 1$。(c) 不。比较$x = 2$和$x = -2$：两者都给出$f(4)$。
:::

::: hint exr:fcomp-involution
(a) 将$f(f(x))$的分子和分母同乘$x - 1$。还要检验对每个$x$，$f(x) \ne 1$，以确保$f(f(x))$有定义。(b) $f(f(x)) = a^2 x + ab + b$。需要$a^2 = 1$和$b(a + 1) = 0$。答案是$f(x) = x$和$f(x) = -x + b$，其中$b$任意。
:::

::: hint exr:fcomp-cycle
(a) 2和$-1$。(b) 展开两边：两边都是$x^4 - 4x^2 - x + 2$。(c) $x^2 + x - 1$的根是$\frac{-1 \pm \sqrt 5}{2}$。对这些根利用$x^2 = 1 - x$来计算$f(x) = -1 - x$。
:::

::: hint exr:fcomp-heron
（a）证明$f(x) - \sqrt 2 = \frac{x^2 + 2 - 2\sqrt 2\, x}{2x}$。（b）（a）的右边至少为0。（c）所有$x_n$都大于1，因此$x_{n + 1} - \sqrt 2 < \frac{(x_n - \sqrt 2)^2}{2}$。从$x_1 - \sqrt 2 < 0.09$开始。
:::

::: hint exr:fcomp-nested-abs
（a）每一步都是第2章和第4章中的平移或折叠。最后的图像有零点$\pm 2$和0，峰值$(\pm 1, 1)$。（b）由外向内求解：$\big||x| - 1\big| - 1 = \pm\frac12$，然后$|x| - 1 = \pm\frac32$或$\pm\frac12$。共有六个解：$\pm\frac12$、$\pm\frac32$和$\pm\frac52$。
:::

::: hint exr:fcomp-dedekind
（a）有$N + 1$个条目，却只有$N$个元素。（b）取（a）的$i < j$。若$i \ge 1$，对$f\big(f^{i - 1}(x)\big) = f\big(f^{j - 1}(x)\big)$用单射性，使两个下标都减1。重复直到$i = 0$，并令$k = j - i$。（c）对每个$x$，从（b）中选取$k_x$，并令$m$为所有$k_x$的乘积。（d）满足$f(1) = f(2) = f(3) = 1$的函数。
:::
