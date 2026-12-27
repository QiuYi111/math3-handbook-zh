---
title: 阶段检测答案
---

这些是@sec:s17-milestone-check的答案。@sec:s17-are-you-ready的答案和它的题目在同一页。每个答案后面的括号里都注明了本书中需要重读的章节。

1. 根号要求$x \ge 1$，分母要求$x \ne 3$。所以定义域是所有满足$x \ge 1$且$x \ne 3$的数。再看$g(x) = (x - 2)^2 - 3 \ge -3$，于是每个$y \ge -3$都能取到，等号在$x = 2 + \sqrt{y + 3}$时成立。所以值域是$[-3, \infty)$。（@sec:dom-domain，@sec:dom-range。）
2. $y = 2(x - 3)^2 - 1$。将$\sqrt x$的图像向左平移2个单位，关于$x$轴翻折，再向上平移1个单位。（@sec:tr-left-right、@sec:tr-stretch、@sec:tr-reflect、@sec:tr-combine。）
3. (a) 偶函数。(b) 奇函数。(c) 既非奇函数也非偶函数，因为$(x + 1)^2$在1处的值为4，在$-1$处的值为0。它的偶函数部分是$x^2 + 1$，奇函数部分是$2x$。（@sec:eo-even、@sec:eo-odd、@sec:eo-split。）
4. $2x - 3 = x + 3$得$x = 6$，$2x - 3 = -(x + 3)$得$x = 0$。两者都满足$x + 3 \ge 0$，所以解是0和6。在$-2 \le x \le 1$上，两式之和为$(1 - x) + (x + 2) = 3$。在这个范围之外，值更大：左侧为$-2x - 1$，右侧为$2x + 1$。最小值为3，在区间$[-2, 1]$上取到。（@sec:abs-equations、@sec:abs-pieces。）
5. $f(g(x)) = (x - 1) + 1 = x$，其中$x \ge 1$。$g(f(x)) = \sqrt{x^2} = |x|$对一切实数$x$成立。它们不是互为反函数：$g(f(-2)) = 2$。但$g$是$f$限制在$x \ge 0$上之后的反函数。（@sec:fcomp-row、@sec:fcomp-domain、@sec:finv-restrict。）
6. $f(x) = 2 + \frac{7}{x - 3}$. 若 $f(a) = f(b)$，则 $\frac{7}{a - 3} = \frac{7}{b - 3}$，因此 $a = b$。解 $y = \frac{2x + 1}{x - 3}$ 得 $x$，故 $x(y - 2) = 3y + 1$。因此 $f^{-1}(x) = \frac{3x + 1}{x - 2}$。函数 $f$ 的定义域是 $x \ne 3$，值域是 $y \ne 2$。对于反函数，它们互换：定义域是 $x \ne 2$，值域是 $y \ne 3$。（@sec:finv-one-to-one，@sec:finv-inverse 和 @sec:rfn-reciprocal。）
7. $2x^3 - 3x^2 + 4x - 5 = (x^2 + 1)(2x - 3) + 2x - 2$，所以结果是$2x - 3 + \frac{2x - 2}{x^2 + 1}$。用2作综合除法，得到一行1、2、0，余数为2：$x^3 - 4x + 2 = (x - 2)(x^2 + 2x) + 2$。（@sec:pdiv-long、@sec:pdiv-synthetic、@sec:pdiv-fractions。）
8. 由因式定理$p(2) = 8 + 4k - 2 + 6 = 0$，所以$k = -3$。于是$x^3 - 3x^2 - x + 6 = (x - 2)(x^2 - x - 3)$，根为2和$\frac{1 \pm \sqrt{13}}{2}$。（@sec:rft-remainder、@sec:rft-factor。）
9. 候选值是$\pm 1$、$\pm 2$、$\pm 3$、$\pm 6$、$\pm \frac12$和$\pm \frac32$。在1处的值为0，并且$2x^3 - x^2 - 7x + 6 = (x - 1)(2x^2 + x - 6) = (x - 1)(2x - 3)(x + 2)$。有理根是1、$\frac32$和$-2$。对于$x^3 - 3x - 1$，候选值只有$\pm 1$，它们对应的函数值是$-3$和1。（@sec:rrt-theorem、@sec:rrt-search。）
10. 首项是$-x^3$，所以图像左端上升、右端下降。$y$轴截距为2。$x$轴在$-1$处与图像相切（这是重根），在2处穿过图像。在$x < 2$时图像在轴上方，但$-1$处除外；在$x > 2$时图像在轴下方。（@sec:pgr-ends、@sec:pgr-multiplicity、@sec:pgr-sketch。）
11. $f(x) = \frac{(x - 2)(x + 1)}{(x - 1)(x + 1)}$，定义域为$x \ne \pm 1$。在定义域上$f(x) = \frac{x - 2}{x - 1} = 1 - \frac{1}{x - 1}$。间断点在$\left(-1, \frac32\right)$。渐近线是$x = 1$和$y = 1$。截距是$x = 2$和$y = 2$。图像是一条以$(1, 1)$为中心的双曲线，两支分别位于中心左上方和右下方的区域。（@sec:rfn-vertical、@sec:rfn-horizontal、@sec:rfn-sketch。）
12. $x^2 + 3x = (x - 1)(x + 4) + 4$，所以斜渐近线是$y = x + 4$。差值$\frac{4}{x - 1}$当$x > 1$时为正，所以图像在斜线上方。（@sec:rfn-slant。）
13. 零点标记是$-2$（重根）、1和4。符号为：在$(-\infty, -2)$和$(-2, 1)$上为$+$，在$(1, 4)$上为$-$，在$(4, \infty)$上为$+$。解为$x = -2$和$1 \le x \le 4$。（@sec:sgn-chart、@sec:sgn-polynomial。）
14. $\frac{x + 3}{x - 1} - 2 = \frac{5 - x}{x - 1} \ge 0$。画出标有1和5的符号表，得到$1 < x \le 5$。错误在于：当$x < 1$时，因式$x - 1$为负，乘以它后不等号方向要改变。例如，$x = 0$满足$x \le 5$，但$\frac{3}{-1} = -3 < 2$。（@sec:sgn-rational。）
15. 定义域是$x \ge -2$。当$-2 \le x < 0$时，左边不小于0，右边小于0，所以每个这样的$x$都是解。当$x \ge 0$时，两边都不小于0，可以平方：$x + 2 > x^2$，即$(x - 2)(x + 1) < 0$，得$0 \le x < 2$。解集为$-2 \le x < 2$。（@sec:sgn-abs-roots。）
