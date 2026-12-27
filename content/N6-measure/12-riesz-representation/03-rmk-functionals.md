---
title: 正线性泛函
---

映射$f \mapsto f(0)$在$C_c(\mathbb{R})$上是线性的，并且在非负函数上取非负值。

::: definition def:rmk-positive-functional (正线性泛函)
在$C_c(X)$上的**正线性泛函**是线性映射$\Lambda : C_c(X) \to \mathbb{R}$，对每一个$f \ge 0$满足$\Lambda f \ge 0$。
:::

正泛函是单调的：若$f \le g$，则$\Lambda g - \Lambda f = \Lambda(g - f) \ge 0$。由于$-|f| \le f \le |f|$，可得$|\Lambda f| \le \Lambda |f|$。

::: example ex:rmk-functionals (正泛函)
1. 在点 $x \in X$ 处的求值 $\Lambda f = f(x)$。
2. 积分 $\Lambda f = \int_{\mathbb{R}^n} f \, dm_n$。
3. $C_c(\mathbb{R})$上的和$\Lambda f = \sum_{k \in \mathbb{Z}} f(k)$。只有有限多项不为$0$，因为$f$的支集有界。
4. $\Lambda f = \int f \, d\mu$这一积分适用于在紧集上有限的 Borel 测度$\mu$。函数$f \in C_c(X)$是 Borel 可测的，并且满足$|f| \le M \mathbf{1}_{\operatorname{supp} f}$，其中$M = \max |f|$，因此$f$是可积的。
:::

第四个例子覆盖了其余情况：前三个例子分别是关于$\delta_x$、$m_n$以及在$\mathbb{Z}$上的计数测度的积分。下一节的定理说明，每个正泛函都是这种形式的积分。

正泛函在支撑集包含于固定紧集$K$的函数上是有界的。设$\lVert f \rVert_X$为$f$的一致范数，即$|f|$在$X$上的上确界。由@thm:rmk-urysohn-lch，取$U = X$，存在一个$\varphi$，满足$K \prec \varphi$。若$\operatorname{supp} f \subseteq K$，则$-\lVert f \rVert_X \varphi \le f \le \lVert f \rVert_X \varphi$，所以
$$ |\Lambda f| \le \Lambda \varphi \, \lVert f \rVert_X . $$ {#eq:rmk-bound}
所以，若$f_k \to f$一致成立，且所有支撑集都包含于$K$，则$\Lambda f_k \to \Lambda f$。

对于$X = [a, b]$，答案已由 N3 给出。在那里，$C_c([a, b])$就是整个$C[a, b]$，并且@prop:bv-riesz-positive把正泛函写成$\Lambda f = \int_a^b f \, d\alpha$，其中$\alpha$是递增函数。$\alpha(t)$的值是$\Lambda h_{t, n}$的极限，其中坡形函数$h_{t, n}$在$[a, t]$上为$1$，在$t + 1/n$之后为$0$。这些坡形函数递减趋于$[a, t]$的示性函数。因此，若$\Lambda f = \int f \, d\mu$对应有限测度$\mu$，则由控制收敛定理（@thm:mct-dominated），对$a < t < b$有$\alpha(t) = \mu([a, t])$。@fig:rmk-stieltjes对一个含点质量的泛函说明了这一点。

::: figure fig:rmk-stieltjes {fig=n6-rmk-stieltjes width=0.95}
泛函$\Lambda f = \int_0^1 2x f(x) \, dx + \frac12 f(\frac12)$定义在$C[0, 1]$上。图中曲线是$t \mapsto \Lambda h_{t, n}$，分别对应$n = 4$和$n = 16$；粗曲线是$\alpha(t) = \mu([0, t])$，它在$t < \frac12$时等于$t^2$，在$\frac12 \le t < 1$时等于$t^2 + \frac12$，且$\alpha(1) = \Lambda 1 = \frac32$。$\alpha$在$\frac12$处的跃变就是该点质量。
:::

一般的空间$X$没有序结构，所以不存在函数$\alpha$。我们改为在接近开集、紧集示性函数的函数上检验$\Lambda$。

::: check chk:rmk-functionals
1. $\Lambda f = f(0) - f(1)$是$C_c(\mathbb{R})$上的正泛函吗？
2. 对于@fig:rmk-stieltjes中的泛函，计算$\Lambda 1$和$\Lambda g$，其中$g(x) = x$。
3. 设$\Lambda f = \sum_{k \in \mathbb{Z}} f(k)$和$K = [0, 2]$。求一个$\varphi$，满足$K \prec \varphi$，并给出它的界@eq:rmk-bound。
:::
