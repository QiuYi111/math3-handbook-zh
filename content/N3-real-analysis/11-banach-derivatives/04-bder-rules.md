---
title: 链式法则与中值不等式
---

微积分的法则适用于赋范空间之间的映射，其证明与N1中的相同。中值定理是例外。其等式形式在映射到平面时失效，取而代之的是一个不等式。

## 链式法则

::: theorem thm:bder-chain-rule (链式法则)
设$U \subseteq X$和$V \subseteq Y$为开集，设$f \colon U \to Y$和$g \colon V \to Z$带有$f(U) \subseteq V$。设$f$在$a$处可导，且$g$在$b = f(a)$处可导。则$g \circ f$在$a$处可导，且
$$ D(g \circ f)(a) = Dg(b) \, Df(a) . $$ {#eq:bder-chain-rule}
:::

::: proof
设$A = Df(a)$和$B = Dg(b)$，令$r_f$和$r_g$分别为$f$在$a$处和$g$在$b$处的余项。对于较小的$h$，令$k = f(a + h) - f(a) = A h + r_f(h)$。则
$$ g(f(a + h)) - g(f(a)) - B A h = B \, r_f(h) + r_g(k) . $$
第一项的范数至多为$\lVert B \rVert \, \lVert r_f(h) \rVert$，它是$o(\lVert h \rVert)$。对于第二项，取$\eta > 0$，使$\lVert h \rVert < \eta$时有$\lVert r_f(h) \rVert \le \lVert h \rVert$。则$\lVert k \rVert \le (\lVert A \rVert + 1) \lVert h \rVert$。令$\varepsilon > 0$，再取$\delta > 0$，使$\lVert k \rVert < \delta$时有$\lVert r_g(k) \rVert \le \varepsilon \lVert k \rVert$。对于$\lVert h \rVert < \min(\eta, \delta / (\lVert A \rVert + 1))$，我们得到$\lVert r_g(k) \rVert \le \varepsilon (\lVert A \rVert + 1) \lVert h \rVert$。所以第二项也是$o(\lVert h \rVert)$，而由@thm:nsp-bounded-continuous可知$BA$是有界线性映射。
:::

::: lean thm:bder-chain-rule
:::

用文字说，复合的导数是导数的复合。对于$X = Y = Z = \mathbb{R}$，这就是 N1 的链式法则（@thm:chain-rule）。对于来自$\mathbb{R}$的$f$，有$Df(a) h = h f'(a)$，其中$f'(a) \in Y$是曲线$f$的速度。

不同可微映射的和与倍数也是可微的，其导数为$D(f + g) = Df + Dg$和$D(c f) = c \, Df$，因为余项相加。一个从$x \mapsto (f(x), g(x))$到$Y_1 \times Y_2$的映射（以最大范数定义）在$a$处可微，当且仅当$f$和$g$可微，其导数为$h \mapsto (Df(a) h, Dg(a) h)$。结合@eq:bder-bilinear与链式法则，可得乘积法则。

::: corollary cor:bder-product-rule (乘积法则)
设$b \colon Y_1 \times Y_2 \to Z$为有界双线性映射，且$f \colon U \to Y_1$和$g \colon U \to Y_2$在$a$处可微。则$p(x) = b(f(x), g(x))$在$a$处可微，且
$$ Dp(a) h = b(Df(a) h, g(a)) + b(f(a), Dg(a) h) . $$
:::

::: lean cor:bder-product-rule
:::

乘积法则涵盖实值函数的乘积、两条曲线在$\mathbb{R}^n$中的点积，以及取值于$L(X)$的两个映射的乘积。

## 中值不等式

对于可微的$f \colon [a, b] \to \mathbb{R}$，中值定理给出$f(b) - f(a) = f'(\xi)(b - a)$，其中$\xi$是某个点（@thm:mean-value）。对于平面中的曲线，这个结论不成立。@fig:bder-mean-value画出$[0, 2\pi]$上的圆$f(t) = (\cos t, \sin t)$：这里$f(2\pi) - f(0) = 0$，但速度$f'(t)$的长度对所有$t$都是$1$。仍然成立的是一个不等式。

::: figure fig:bder-mean-value {fig=n3-bder-mean-value width=0.85}
（a）单位圆$f(t) = (\cos t, \sin t)$，$0 \le t \le 2\pi$，带速度箭头。曲线回到起点，且速度不为零。（b）$[0, \pi/2]$上的四分之一圆。弦$f(\pi/2) - f(0)$的长度为$\sqrt2$，向量$\frac{\pi}{2} f'(\pi/4)$的方向相同，长度为$\pi/2$。这条弦不具有形式$\frac{\pi}{2} f'(\xi)$，但它的长度至多为$\frac{\pi}{2} \max |f'|$。
:::

::: lemma lem:bder-mean-value-curve (曲线的中值不等式)
设$\varphi \colon [0, 1] \to Y$连续，且在$(0, 1)$的每一点可导，那里有$\lVert \varphi'(t) \rVert \le M$。则$\lVert \varphi(1) - \varphi(0) \rVert \le M$。
:::

::: proof
设$\varepsilon > 0$，令$T$是满足以下条件的$t \in [0, 1]$的集合：
$$ \lVert \varphi(s) - \varphi(0) \rVert \le (M + \varepsilon) s + \varepsilon \qquad \text{for all } s \in [0, t] . $$
集合$T$是一个包含$0$的区间。设$c = \sup T$。由连续性，每个不等式在$s = c$处成立，所以$c \in T$成立。由在$0$处的连续性，$T$包含一个小区间$[0, \eta]$，所以$c > 0$成立。假设$c < 1$。则$\varphi$在$c$处可微，并且对于$c$附近的$s > c$，
$$ \lVert \varphi(s) - \varphi(c) \rVert \le \lVert \varphi'(c) \rVert (s - c) + \varepsilon (s - c) \le (M + \varepsilon)(s - c) . $$
由$c \in T$可知，得$\lVert \varphi(s) - \varphi(0) \rVert \le (M + \varepsilon) s + \varepsilon$对这些$s$成立。所以$T$包含大于$c$的点，这矛盾。故$c = 1$，且$\lVert \varphi(1) - \varphi(0) \rVert \le M + 2 \varepsilon$。设$\varepsilon \to 0$。
:::

::: lean lem:bder-mean-value-curve
:::

该证明不使用一个点$\xi$，因此在任意赋范空间中都成立。从$a$到$b$在$X$中的线段是集合$[a, b] = \{ a + t (b - a) : 0 \le t \le 1 \}$。

::: theorem thm:bder-mean-value (中值不等式)
设$U \subseteq X$为开集，设$f \colon U \to Y$可导，且线段$[a, b]$位于$U$内。则
$$ \lVert f(b) - f(a) \rVert \le \sup_{x \in [a, b]} \lVert Df(x) \rVert \; \lVert b - a \rVert . $$
更一般地，对每个$T \in L(X, Y)$，
$$ \lVert f(b) - f(a) - T (b - a) \rVert \le \sup_{x \in [a, b]} \lVert Df(x) - T \rVert \; \lVert b - a \rVert . $$ {#eq:bder-mean-value}
:::

::: proof
第一种形式是第二种形式中$T = 0$的情形。设$g(x) = f(x) - T x$，则$Dg(x) = Df(x) - T$，并令$M$为@eq:bder-mean-value中的上确界。令$\varphi(t) = g(a + t(b - a))$对于$t \in [0, 1]$。映射$t \mapsto a + t(b - a)$的导数为$s \mapsto s (b - a)$，所以由链式法则有$\varphi'(t) = Dg(a + t(b - a))(b - a)$，且$\lVert \varphi'(t) \rVert \le M \lVert b - a \rVert$。由@prop:bder-unique，映射$\varphi$连续。@lem:bder-mean-value-curve给出$\lVert g(b) - g(a) \rVert \le M \lVert b - a \rVert$，它是@eq:bder-mean-value。
:::

::: lean thm:bder-mean-value
:::

第二种形式是我们最常用的。它说明，在$Df$接近$T$的集合上，$f$接近其线性部分$T$。集合$C$是凸集，是指其中任意两点之间的线段都包含在该集合内。在满足$\lVert Df \rVert \le M$的凸开集上，映射$f$是 Lipschitz 的，常数为$M$。球是凸的，因此在每一点附近导数有界的映射是局部 Lipschitz 的。

## 导数为零

中值不等式与连通性共同给出以下结果，该结果在第六章中已经预告过。

::: proposition prop:bder-zero-derivative (导数为零)
设$U \subseteq X$是开且连通的，$f \colon U \to Y$可微，且对每个$x \in U$都有$Df(x) = 0$。则$f$在$U$上为常数。
:::

::: proof
设$x \in U$，且设$B(x, r) \subseteq U$。球是凸的，因此结合界$0$，由@thm:bder-mean-value可知$f$在$B(x, r)$上为常数。固定$x_0 \in U$，令$A = \{ x \in U : f(x) = f(x_0) \}$。$A$中的每一点在$A$中都有一个球，$U \setminus A$中的每一点在$U \setminus A$中都有一个球。所以$A$和$U \setminus A$是开集，且$A$包含$x_0$。由于$U$是连通的（@def:mcon-connected），$U \setminus A$是空集，且$f = f(x_0)$在$U$上成立。
:::

::: lean prop:bder-zero-derivative
:::

证明是@exr:mcon-discrete-values第1部分的局部常值函数版本。集合$U$必须是连通的：在两个不相交球的并集上，取两个值的函数导数为零。

::: check chk:bder-rules
1. 设$\gamma \colon \mathbb{R} \to \mathbb{R}^n$可微，且对所有$t$都有$|\gamma(t)| = 1$。用乘积法则证明$\gamma(t) \cdot \gamma'(t) = 0$。
2. 设$f(A) = A^3$在$L(X)$上。计算$Df(A) H$。
3. 设$f \colon U \to Y$在开球$U = B(0, 1)$上满足$\lVert Df(x) \rVert \le 2$。证明对$x \in U$有$\lVert f(x) - f(0) \rVert \le 2$。
:::
