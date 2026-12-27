---
title: 哪些界成立？
---

对于$f \in L^2(\mathbb{R})$，希尔伯特变换$Hf$是$L^2(\mathbb{R})$中的函数，满足
$$ \widehat{Hf}(\xi) = -i \operatorname{sgn}(\xi) \, \hat f(\xi) . $$ {#eq:hht-symbol}
函数$-i \operatorname{sgn} \xi$，乘以$\hat f$，是$H$的*符号*；N8称其为乘数。由@thm:plch-hilbert-unitary、$\lVert Hf \rVert_2 = \lVert f \rVert_2$、$H^2 = -I$及$Hf$可知，对实数$f$，结果为实数。最后这一事实得出$H \overline f = \overline{Hf}$，由此N8的公式$\langle Hf, g \rangle = - \langle f, Hg \rangle$变为
$$ \int_{\mathbb{R}} (Hf) \, g \, dx = - \int_{\mathbb{R}} f \, (Hg) \, dx \qquad (f, g \in L^2(\mathbb{R})) . $$ {#eq:hht-transpose}

::: example ex:hht-pairs (两对)
1. 对于$a < b$，由@exr:plch-hilbert-interval知$H 1_{[a, b]}(x) = \frac1\pi \log \big| \frac{x - a}{x - b} \big|$。该函数在$b$附近为正，在$a$附近为负。
2. 由@thm:plch-hilbert-unitary后面的例可知，$\frac{1}{1 + x^2}$的希尔伯特变换是$\frac{x}{1 + x^2}$。第一个函数在$L^1$中。第二个函数对每个$p > 1$都在$L^p$中，但不在$L^1$中。
:::

$-i \operatorname{sgn} \xi$这个符号如果用$\xi / r$代替$\xi$与$r > 0$，则不会改变；但如果用$-\xi$代替$\xi$，则会改变其符号。因此
$$ H\big( f(r \, \cdot) \big)(x) = (Hf)(rx) , \qquad H\big( f(- \, \cdot) \big)(x) = -(Hf)(-x) , $$ {#eq:hht-symmetry}
且$H$与平移可交换（@exr:hht-scaling）。我们考虑一个界$\lVert Hf \rVert_q \le C \lVert f \rVert_p$，其中用$f(rx)$替换了$f(x)$。左边得到因子$r^{-1/q}$，右边得到因子$r^{-1/p}$。对于$p \ne q$，可以选取$r$使该界不成立。所以只有$q = p$这一种情况。

这块区域排除了$p = \infty$和$p = 1$。事实上，对于$f \in L^1$中的$\int f \ne 0$，$Hf$永远不可积，依据是@exr:hht-mean-zero，其中用到@sec:hht-weak中$H$到$L^1$的延拓。原因仍然是尾部$\frac{1}{\pi x} \int f$。

到目前为止，$H$只在$L^2(\mathbb{R})$上有定义。设$f \in L^p$。在几乎每个满足$f(x) \ne 0$的$x$处，积分$\frac1\pi \int \frac{f(y)}{x - y} \, dy$都不绝对收敛，所以无法由此定义$Hf$。我们分三步进行：

1. 界$\lVert Hf \rVert_p \le C \lVert f \rVert_p$在$L^2 \cap L^p$上把$H$延拓到$L^p$，适用于$1 < p < \infty$（@sec:hht-riesz）。
2. $L^1 \cap L^2$上的弱型界把$H$延拓到$L^1$，极限按测度收敛（@sec:hht-weak）。
3. 对于$1 \le p < \infty$，截断积分对几乎所有$x$收敛到$Hf(x)$（@sec:hht-truncations）。

::: check chk:hht-opening
1. $x$取哪些值时$H 1_{[0,1]}(x) = 0$成立？
2. 函数$f$属于$L^2(\mathbb{R})$，且$Hf = f$。$f$是什么？
3. 线性算子$T$对$r > 0$满足$T(f(r \, \cdot)) = r^{-1} (Tf)(r \, \cdot)$。哪些指数能满足$\lVert Tf \rVert_q \le C \lVert f \rVert_p$，其中$f, Tf \neq 0$？
:::
