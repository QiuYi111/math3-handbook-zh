---
title: 练习
---

::: exercise exr:isog-two-kernel {level=1}
设$\phi$为@fig:isog-opening的 2-同源。（a）证明$\ker \phi = \{O, (0, 0)\}$。（b）证明$\phi$把$(1, 0)$和$(-1, 0)$都映到$(0, 0)$。（c）证明过点$P$的$\phi$的纤维是$\{P, P + (0, 0)\}$。
:::

::: exercise exr:isog-deg-three {level=1}
利用第 3 章的除法多项式证明$\deg[3] = 9$。推出当$p \neq 3$时$\#E[3] = 9$，以及此时$\psi_3$有 4 个不同的根。
:::

::: exercise exr:isog-negation {level=1}
证明$(x, y) \mapsto (x, -y)$是同源$[-1]$。求它的次数和常数$c_{[-1]}$，并证明$[-1]$是自身对偶。
:::

::: exercise exr:isog-frobenius-degrees {level=1}
设$y^2 = x^3 + x + 1$是$\mathbb{F}_5$上的一条曲线，$E$为它，$a = -3$。（a）求$\varphi - 1$、$\varphi + 1$和$\varphi + 3$的次数。（b）证明它们可分离，并求其核的大小。（c）证明$\varphi + 3$的核与$E(\mathbb{F}_5)$只交于$O$。
:::

::: exercise exr:isog-lean-partner {level=1 lean=true}
@prop:isog-two-isogeny的 2-同源把$y^2 = x^3 + ax^2 + bx$映到$y^2 = x^3 + a'x^2 + b'x$，其中$a' = -2a$，$b' = a^2 - 4b$。在 Lean 中证明$a'^2 - 4b' = 16b$。由此推出像曲线是非奇异的。
:::

::: exercise exr:isog-image-x3-x2-x {level=2}
设$E$为$y^2 = x^3 + x^2 + x$。（a）分别用@prop:isog-two-isogeny和 Vélu 公式求核为$\{O, (0, 0)\}$的 2-同源的像，并核对两种结果。（b）计算两个 j-不变量，并证明这两条曲线在$\overline{\mathbb{Q}}$上不同构。
:::

::: exercise exr:isog-i-squared {level=2}
设$E$为$y^2 = x^3 - x$。（a）证明$[i](x, y) = (-x, iy)$把$E$映到自身，且$[i]^2 = [-1]$。（b）求$\deg[i]$和$c_{[i]}$。（c）证明$\widehat{[i]} = [-i] = [i]^3$。
:::

::: exercise exr:isog-three-isogenous {level=2}
在$y^2 = x^3 + 1$中，第 9.3 节用到了$\psi_3$的根$x_Q = 0$。（a）证明另外三个 3 阶子群满足$x_0^3 = -4$，且它们都不是定义在$\mathbb{Q}$上的。（b）证明 Vélu 公式对每个子群给出$y^2 = x^3 - 30x_0^2x + 253$。（c）证明这三个像都有$j = -12288000$。
:::

::: exercise exr:isog-weil-two {level=2}
设$E$为$y^2 = (x - e_1)(x - e_2)(x - e_3)$，$T_i = (e_i, 0)$。（a）证明$f_{2,T_i} = x - e_i$。（b）证明对$i \neq j$有$e_2(T_i, T_j) = -1$。（c）验证$e_2(T_1 + T_2, T_1) = e_2(T_1, T_1)\,e_2(T_2, T_1)$。
:::

::: exercise exr:isog-velu-compute {level=2 compute=true}
设$E$为$\mathbb{F}_{101}$上的曲线$y^2 = x^3 + x + 1$，有 105 个点且$j = 34$。（a）求$\psi_3$在$\mathbb{F}_{101}$中的根。（b）对每个根，计算`Velu`给出的像曲线、它的 j-不变量和点数。（c）对每个同源，求核中$E(\mathbb{F}_{101})$中点的个数，以及$E(\mathbb{F}_{101})$的像的大小。（d）对$y^2 = x^3 + 2x + 3$运行`TwoGraph`，描述该分量：顶点数、循环和叶子。
:::

::: exercise exr:isog-isogenous-count {level=2}
（a）设$\phi : E \to E'$为$\mathbb{F}_q$上曲线的同源，其系数在$\mathbb{F}_q$中。证明$\varphi_{E'}\phi = \phi\varphi_E$，并推出$\#E(\mathbb{F}_q) = \#E'(\mathbb{F}_q)$。（b）在$\mathbb{F}_{101}$上，求核为$\{O, (100, 0)\}$的$y^2 = x^3 + 2x + 3$的 2-同源的像，并验证两条曲线都有 96 个点。
:::

::: exercise exr:isog-homomorphism-tori {level=3}
设$E$和$E'$是$\mathbb{C}$上的曲线，其格分别为$\Lambda$和$\Lambda'$；设$\phi$来自环面上的全纯映射。（a）利用@thm:ctor-maps证明$\phi$是群同态。（b）证明对某个满足$c\Lambda \subseteq \Lambda'$的$c \neq 0$，有$\ker \phi \cong c^{-1}\Lambda'/\Lambda$，从而$\#\ker \phi$是$c\Lambda$在$\Lambda'$中的指数。（c）对$[n]$，$c$是多少？$\#\ker[n]$又是多少？
:::

::: exercise exr:isog-deg-quadratic {level=3}
仿照@lem:ecff-quadratic的证明来证明@prop:isog-deg-quadratic，其中@thm:isog-dual是第 6 章未加证明引用的事实。
:::

::: exercise exr:isog-roots-of-unity {level=3}
证明@prop:isog-roots-of-unity。（a）用@thm:isog-weil-properties的第 3、4 部分证明$\mu_n \subseteq K$。（b）推出当$n \geq 3$时$E[n] \not\subseteq E(\mathbb{Q})$。（c）证明当$p \nmid n$时$\mu_n$有$n$个元素，并推出$\mathbb{F}_q$上的$n \mid q - 1$。（d）是否存在$\mathbb{F}_{19}$上的某条曲线$E$使$E[5] \subseteq E(\mathbb{F}_{19})$成立？
:::

::: exercise exr:isog-no-zero-divisors {level=3}
(a) 证明$\operatorname{End}(E)$没有零因子。(b) 证明：在$\operatorname{Hom}(E, E')$中，$n\phi = 0$且$n \neq 0$可推出$\phi = 0$。(c) 证明$\operatorname{End}(E)$的单位是次数为 1 的自同态，并求出$y^2 = x^3 - x$的$\operatorname{End}(E)$中的四个单位。
:::

::: exercise exr:isog-dual-frobenius {level=3}
设$E$是$\mathbb{F}_p$上迹为$a$的曲线。（a）证明$\hat{\varphi} = a - \varphi$和$c_{\hat{\varphi}} = a$。（b）利用$[p] = \hat{\varphi}\varphi$证明当$p \nmid a$时$E[p] \cong \mathbb{Z}/p$，而当$p \mid a$时$E[p]$是平凡的。（c）与第 6 章超奇异曲线的定义作比较。
:::

::: exercise exr:isog-velu1971 {level=4 source=velu1971}
Vélu 的公式来自平移 [@velu1971]。设$T = (e, 0)$是$y^2 = f(x)$上的 2 阶点。（a）证明对$P = (x, y) \neq O, T$有$x(P + T) = e + f'(e)/(x - e)$。（b）由$X = x(P) + (x(P + T) - e)$推出对$G = \{O, T\}$有@eq:isog-velu-map。（c）证明$X(P + T) = X(P)$。（d）对$f = x^3 + ax^2 + bx$和$e = 0$，证明 Vélu 曲线经过$x \mapsto x - a$后变为@prop:isog-two-isogeny的曲线。
:::

::: exercise exr:isog-deuring1941 {level=4 source=deuring1941}
Deuring 求出了超奇异曲线的四元数代数 [@deuring1941]。设$E$为$\mathbb{F}_p$上的曲线$y^2 = x^3 - x$，满足$p \equiv 3 \pmod 4$、$\beta = [i]$和$\gamma = \varphi$。设$\alpha = a + b\beta + c\gamma + d\beta\gamma$，其中$a, b, c, d$为整数。（a）求$\hat{\alpha}$。（b）证明$\deg \alpha = a^2 + b^2 + p(c^2 + d^2)$。（c）推出$1, \beta, \gamma, \beta\gamma$在$\mathbb{Z}$上线性无关。（d）对$\beta\gamma$和$1 + \gamma$，求@thm:isog-endomorphism-classification第 1 部分中的$t$和$\deg$。
:::

## 讨论

1. 第 4 章手工写出了一个 2-同源及其配对。Vélu 公式和对偶对此说明了什么？
2. 为什么弗罗贝尼乌斯会破坏等式$\#\ker \phi = \deg \phi$？为什么它在有限域上仍然有用？
3. 讲解：利用@fig:isog-i-action说明，为什么在$y^2 = x^3 - x$上$\operatorname{End}(E)$比$\mathbb{Z}$大。
4. 项目：用`TwoGraph`画出$\mathbb{F}_{101}$上若干曲线的 2-同源分量图，并把这些分量的形状与迹联系起来。
