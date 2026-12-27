---
title: 本章小结
---

- 当对所有靠近$c$的$x$（@def:local-maximum）都有$f(x) \le f(c)$时，$f$在$c$处有局部极大值。若$f$在内部局部极值点$c$处可微，则$f'(c) = 0$（@thm:fermat-extremum）。连续函数在$[a, b]$上的最大值在端点或临界点处取得。
- 罗尔定理：若$f$在$[a, b]$上连续，在$(a, b)$上可导且$f(a) = f(b)$，则存在$c \in (a, b)$（@thm:rolle），使得$f'(c) = 0$。
- 中值定理：在相同条件下，去掉$f(a) = f(b)$，则存在某个$c \in (a, b)$（@thm:mean-value），使得$f(b) - f(a) = f'(c)(b - a)$。柯西形式为$\big(f(b) - f(a)\big) g'(c) = \big(g(b) - g(a)\big) f'(c)$（@thm:cauchy-mean-value）。
- 在区间上：$f' = 0$给出一个常数（@prop:zero-derivative-constant）；$f' \ge 0$给出一个递增函数，而$f' > 0$给出一个严格递增的函数（@prop:derivative-sign-monotone）；$|f'| \le M$给出$|f(x) - f(y)| \le M|x - y|$（@prop:mvt-lipschitz）。
- 导数在它的任意两个值之间取遍所有值（@prop:darboux），所以它没有跳跃（@cor:mvt-no-jump）。
- 洛必达法则：若$f(x) \to 0$且$g(x) \to 0$且$f'(x)/g'(x) \to L$，则$f(x)/g(x) \to L$（@thm:lhopital）。使用前必须验证所有前提条件。
- 当$f$的图像位于每条弦的下方时，它是凸函数（@def:convex-function）。可微的$f$是凸函数当且仅当$f'$递增；二阶可微的$f$是凸函数当且仅当$f'' \ge 0$（@prop:convex-second-derivative）。詹森不等式把均值的$f$用各值的平均值来估计（@prop:jensen-finite）。
- 要绘制图形，需找出定义域、零点、$f'$和$f''$的符号、极值、拐点（@def:mvt-inflection-point）以及函数在两端的行为。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f'$ | $f$的导数；它的符号表明$f$在何处上升、在何处下降 | @sec:mvt-consequences |
| $f''$ | $f$的二阶导数；其符号表明$f$在何处是凸的、何处是凹的 | @sec:mvt-convex |
