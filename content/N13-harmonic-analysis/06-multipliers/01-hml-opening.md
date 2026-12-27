---
title: 哪些符号？
---

对$\mathbb{R}^n$上有界可测的$m$和$f \in L^2(\mathbb{R}^n)$，函数$T_m f \in L^2(\mathbb{R}^n)$由$\widehat{T_m f} = m \hat f$（@def:fpde-multiplier）给出。在$L^2$上，$T_m$的范数为$\lVert m \rVert_\infty$（@exr:fpde-multiplier-norm）。我们要求对函数$f \in L^2 \cap L^p$有估计$\lVert T_m f \rVert_p \le C \lVert f \rVert_p$。

对于希尔伯特变换的符号$-i \operatorname{sgn} \xi$，这样的界在$1 < p < \infty$（@thm:hht-riesz）中成立。符号$e^{i\xi^2}$则表现出另一种行为，有一类函数可以说明这一点。

::: example ex:hml-chirp (一个啁啾和一个高斯函数)
设$m(\xi) = e^{i\xi^2}$在$\mathbb{R}$上，且$f(x) = e^{-\pi a x^2}$与$a > 0$。则$\hat f(\xi) = a^{-1/2} e^{-\pi \xi^2 / a}$由@thm:ftr-gaussian得出。由$c = a / \pi$可得
$$ m(\xi) \hat f(\xi) = a^{-1/2} e^{-\pi z \xi^2} , \qquad z = \frac1a - \frac i\pi = \frac{1 - ic}{a} . $$
高斯函数的变换对复数$z$也成立，其实部为正，因为两边在$z$上都是解析的。因此
$$ T_m f(x) = (1 - ic)^{-1/2} e^{-\pi a x^2 / (1 - ic)} , \qquad |T_m f(x)| = (1 + c^2)^{-1/4} \, e^{-\pi a x^2 / (1 + c^2)} . $$ {#eq:hml-chirp-image}
所以图像在高度上缩小了$(1 + c^2)^{-1/4}$倍，在宽度上扩大了$(1 + c^2)^{1/2}$倍。由于$\int e^{-p \pi b x^2} dx = (pb)^{-1/2}$，范数之间的比值为
$$ \frac{\lVert T_m f \rVert_p}{\lVert f \rVert_p} = (1 + c^2)^{\frac12 \left( \frac1p - \frac12 \right)} \qquad (1 \le p \le \infty) . $$ {#eq:hml-chirp}
$c$这个数在$f$变窄时增大。对于$p < 2$，指数为正，因此比值无界。对于$p = 4$和$c = 1$、$3$、$10$，比值分别为$0.917$、$0.750$和$0.562$（@fig:hml-chirp）。
:::

::: figure fig:hml-chirp {fig=n13-hml-chirp width=0.95}
高斯$f = e^{-\pi a x^2}$及其在$e^{i\xi^2}$下的像的模（虚线），其中$c = a / \pi = 1$、$3$和$10$。在$L^2$中这些范数相等。在$L^4$中，像的范数是$f$的范数的$0.917$、$0.750$和$0.562$倍。
:::

对于$p > 2$而言，比值很小，但这无济于事。图像$g = T_m f$在符号$\overline m$下回到$f$，在那里比值很大。这给出了下一个命题。

::: proposition prop:hml-chirp (啁啾不是乘子) {lean="none: new; Mathlib has no multipliers on Lp"}
设 $1 \le p \le \infty$与 $p \ne 2$，设 $q \ne 0$是定义在 $\mathbb{R}^n$上的实二次型。对于符号 $m = e^{iq(\xi)}$，不存在常数 $C$使得 $\lVert T_m f \rVert_p \le C \lVert f \rVert_p$对所有 $f \in \mathcal{S}(\mathbb{R}^n)$成立。
:::

@exr:hml-chirp给出了证明。在固定时间$t \ne 0$处，薛定谔方程的解具有这样的符号（@thm:fpde-schrodinger）。因此，$L^p$中的数据无法给出在$L^p$中具有有界性的解，除非是$p = 2$。

$e^{i\xi^2}$有什么问题？它具有模长$1$，且是光滑的，但其导数会增长。在八度$2^j \le \xi < 2^{j+1}$上，它绕圈约$4^j / 2$次。符号函数只有一个跳跃。本章的定理使这种差异变得精确。平面上一个圆盘的指示函数在每条直线上最多有两个跳跃，因此没有关于直线的定理能排除它。第12.7节表明，它不是$p \ne 2$的乘子。

::: check chk:hml-opening
1. 对于哪些$p$，在@ex:hml-chirp中的所有高斯分布$f$上都有$\lVert T_m f \rVert_p \le \lVert f \rVert_p$？
2. 哪个算子的符号是$e^{2\pi i a \xi}$？在$L^p$上计算其范数。
3. $e^{i\xi^2}$和$e^{i\xi^2 + i\xi}$的模相同。这两个算子有什么关系？
:::
