---
title: 良好收缩的集合
---

@thm:ldiff-lebesgue-differentiation中的球可以换成其他集合。它们不必包含$x$，也不必以$x$为中心。只需占满以$x$为中心的某个球的一个固定比例的部分。

::: definition def:ldiff-shrink-nicely (良好收缩的集合)
$\mathbb{R}^n$中的可测集列$E_1, E_2, \dots$**良好收缩**到$x$，是指存在半径$r_k \to 0$和常数$\kappa > 0$，使得
$$ E_k \subseteq B(x, r_k) \qquad \text{and} \qquad m(E_k) \ge \kappa \, m(B(x, r_k)) \qquad \text{for every } k . $$
:::

::: proposition prop:ldiff-nicely (在良好收缩的集合上取平均)
设$x$是$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$的勒贝格点，且$E_k$良好收缩到$x$。则
$$ \lim_{k \to \infty} \frac{1}{m(E_k)} \int_{E_k} f \, dm = f(x) . $$
:::

::: proof
如同@eq:ldiff-average-error，取$B_k = B(x, r_k)$，有
$$ \Big| \frac{1}{m(E_k)} \int_{E_k} f \, dm - f(x) \Big| \le \frac{1}{\kappa \, m(B_k)} \int_{B_k} |f(y) - f(x)| \, dy , $$
由@eq:ldiff-lebesgue-point可知，它趋于$0$。
:::

在$\mathbb{R}$上，区间$(x, x + h_k]$和$(x - h_k, x]$在$h_k \to 0$下良好地收缩到$x$，同时$r_k = 2h_k$和$\kappa = \frac14$也是如此。同样，dyadic区间也如此：对于每个$k$，$x$位于某个区间$I_k = (j 2^{-k}, (j + 1) 2^{-k}]$内，且$I_k \subseteq B(x, 2^{1-k})$与$m(I_k) = \frac14 m(B(x, 2^{1-k}))$。当$\nu = g \cdot m$与$g$在$[0, 1]$上可积时，dyadic比值$\nu(I_k) / m(I_k)$的@fig:radn-ratios因此在$g$的每个勒贝格点处趋于$g(x)$，几乎处处成立。这就是@sec:radn-theorem的承诺。

在$\mathbb{R}^2$中，正方形$[0, h]^2$随$h \to 0$良好收缩到角点$0$。细长矩形则不是，如@fig:ldiff-nicely所示。条件$m(E_k) \ge \kappa \, m(B(x, r_k))$保证这些集合不会比球薄太多。

::: figure fig:ldiff-nicely {fig=n6-ldiff-nicely width=0.95}
左图：包含$x = 0.3$的二进区间$I_k$（对应$k = 1, \dots, 5$，以强调色显示），每个区间都在窗口$B(x, 2^{1-k})$（灰色）内。右图：$h = 1$分别为$0.7$和$0.45$时的矩形$[0, h] \times [0, h^2]$，以及以$0$为圆心、经过其远角的四分之一圆弧（虚线）。包含这种矩形的圆盘$B(0, r)$满足$r \ge h$，所以矩形至多填满圆盘的$\frac{h}{\pi}$部分。这一部分趋于$0$，因此这些矩形并不良好收缩。
:::

加权平均也是局部平均。这也涵盖了@def:lsp-mollifier中的磨光函数。

::: proposition prop:ldiff-approximate-identity (近似恒等)
设$\varphi$是$\mathbb{R}^n$上的有界可测函数，在$B(0, 1)$外等于$0$，且满足$\int \varphi = 1$，并令$\varphi_\varepsilon(x) = \varepsilon^{-n} \varphi(x / \varepsilon)$。当$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$时，$f * \varphi_\varepsilon(x) \to f(x)$在$f$的每个勒贝格点$x$处趋于$\varepsilon \to 0$，所以几乎处处成立。
:::

::: proof
设$|\varphi| \le L$。则$\varphi_\varepsilon$在$B(0, \varepsilon)$外等于$0$，满足$|\varphi_\varepsilon| \le L \varepsilon^{-n}$和$\int \varphi_\varepsilon = 1$，由@prop:lint-translation可知。所以
$$ |f * \varphi_\varepsilon(x) - f(x)| = \Big| \int (f(x - y) - f(x)) \, \varphi_\varepsilon(y) \, dy \Big| \le \frac{L}{\varepsilon^n} \int_{B(0, \varepsilon)} |f(x - y) - f(x)| \, dy . $$
映射$y \mapsto x - y$把$B(0, \varepsilon)$映到$B(x, \varepsilon)$上，并保持勒贝格测度（@prop:omeas-dilation）。所以右端等于$L \, m(B(0, 1))$乘以$|f(z) - f(x)|$在$B(x, \varepsilon)$上的平均值，而该平均值趋于$0$。
:::

对于磨光函数$\varphi$和$f \in L^p(\mathbb{R}^n)$（$1 \le p < \infty$），$f * \varphi_\varepsilon \to f$在$L^p$中成立（@prop:lsp-mollify），现在也几乎处处成立。

::: check chk:ldiff-nicely
1. 当$h \to 0$时，区间$(x + h, x + 2h)$是否良好收缩到$x$？相应的$r$和$\kappa$分别是什么？
2. 当$h \to 0$时，$\mathbb{R}^2$中的圆盘$B(x, h^2)$是否良好收缩到$x$？圆盘$B(x + (h, 0), h)$呢？
:::
