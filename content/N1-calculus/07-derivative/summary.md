---
title: 本章小结
---

- $f$在$a$处的导数是差商的极限：$f'(a) = \lim_{h \to 0} \big(f(a + h) - f(a)\big)/h$（@def:derivative）。它是切线$y = f(a) + f'(a)(x - a)$（@def:tangent-line）的斜率，也是$f$在$a$处的变化率。
- $f$在$a$处可导，且$f'(a) = L$，当且仅当$f(a + h) = f(a) + Lh + h\,\varepsilon(h)$，其中$\varepsilon(h) \to 0 = \varepsilon(0)$（@prop:linear-approximation）。切线是唯一一条经过$(a, f(a))$、且误差相对于$h$很小的直线。
- 可导函数必定连续（@thm:differentiable-continuous）。反过来不成立：角点（$|x|$）、垂直切线（$\sqrt[3]{x}$）和振荡（$x\sin(1/x)$）都可能不可导。
- 法则：$(f + g)' = f' + g'$，$(cf)' = cf'$，$(fg)' = f'g + fg'$和$(f/g)' = (f'g - fg')/g^2$（@thm:derivative-rules）；$(x^n)' = n x^{n - 1}$（@prop:power-rule）。
- 链式法则：$(f \circ g)'(a) = f'(g(a))\,g'(a)$（@thm:chain-rule）。
- 若$f$连续且严格单调，且$f'(a) \ne 0$，则$(f^{-1})'(f(a)) = 1/f'(a)$（@thm:inverse-derivative）。由此，当有理数$r$和$x > 0$时，$(x^r)' = r x^{r - 1}$（@cor:der-rational-power）。
- 高阶导数：$f'' = (f')'$和$f^{(n)} = (f^{(n - 1)})'$（@def:higher-derivative）。当$f^{(k)}$存在且连续时，$f$属于$C^k$类（@def:class-ck）；$x^k|x|$属于$C^k$类，但不属于$C^{k+1}$类。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f'$ | $f$的导数，在$a$处取值为$f'(a)$ | @sec:der-definition |
| $\frac{df}{dx}$ | $f$的导数，用莱布尼茨记号表示 | @sec:der-definition |
| $f'_{+}$, $f'_{-}$ | 函数$f$在$a$处的右导数和左导数 | @sec:der-definition |
| $f''$, $f^{(n)}$ | 二阶导数和阶数为$n$的导数 | @sec:der-higher |
| $C^k$, $C^\infty$ | 具有$k$阶连续导数的函数，以及光滑函数 | @sec:der-higher |
