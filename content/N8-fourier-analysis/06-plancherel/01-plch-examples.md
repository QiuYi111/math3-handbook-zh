---
title: 两个积分
---

第五章计算了矩形函数$\chi = \mathbf{1}_{[-1/2, 1/2]}$以及$e^{-|x|}$（@ex:ftr-four）的变换。

盒子有 $\hat \chi(\xi) = \frac{\sin \pi \xi}{\pi \xi}$。@sec:ftr-table写了三角函数 $\max(1 - |x|, 0)$为 $\chi * \chi$，并在 $x = 0$处应用了傅里叶逆变换。结果是 @eq:ftr-sinc-square，或
$$ \int_{-\infty}^{\infty} \Big( \frac{\sin \pi \xi}{\pi \xi} \Big)^2 d\xi = 1 = \int_{-\infty}^{\infty} \chi(x)^2 \, dx . $$ {#eq:plch-box}

函数$e^{-|x|}$的变换为$\frac{2}{1 + 4\pi^2 \xi^2}$和$\int e^{-2|x|} \, dx = 1$。代入$t = 2\pi \xi$，则得$t = \tan u$。
$$ \int_{-\infty}^{\infty} \frac{4 \, d\xi}{(1 + 4\pi^2 \xi^2)^2} = \frac{2}{\pi} \int_{-\infty}^{\infty} \frac{dt}{(1 + t^2)^2} = \frac{2}{\pi} \int_{-\pi/2}^{\pi/2} \cos^2 u \, du = 1 . $$ {#eq:plch-exp}
所以 $\int \frac{d\xi}{(1 + 4\pi^2 \xi^2)^2} = \frac14$。在两个例子中都有 $\lVert \hat f \rVert_2 = \lVert f \rVert_2$。对于傅里叶级数，这是第三章的帕塞瓦尔恒等式（@thm:ltwo-parseval-fejer）。第六章第二节证明了对每一个施瓦茨函数在直线上成立。

## 在$L^2$中的函数但不在$L^1$中的函数

设$s(x) = \frac{\sin \pi x}{\pi x}$，有$s(0) = 1$。由于$s(x)^2 \le \min(1, \frac{1}{\pi^2 x^2})$，函数$s$属于$L^2(\mathbb{R})$，且$\int s^2 = 1$由@eq:plch-box得出。它不可积。对于$k \ge 1$和$x \in [k, k+1]$，有$|s(x)| \ge \frac{|\sin \pi x|}{\pi (k + 1)}$，且$\int_k^{k+1} |\sin \pi x| \, dx = \frac{2}{\pi}$。因此
$$ \int_0^N |s(x)| \, dx \ge \frac{2}{\pi^2} \sum_{k=1}^{N-1} \frac{1}{k + 1} , $$
调和级数发散。数值上，$\int_{-R}^{R} |s| = 2.1057$、$3.0389$和$3.9721$对应于$R = 10$、$100$和$1000$。每个因子$10$在$R$中大约增加$\frac{4}{\pi^2} \ln 10 = 0.9332$。

所以积分$\int s(x) e^{-2\pi i x \xi} \, dx$对于任何$\xi$都不绝对收敛，且@def:ftr-fourier-transform不定义$s$的变换。然而，@prop:ftr-dirichlet-integral反转了盒子：积分$s(x) e^{2\pi i x \xi}$在$[-R, R]$上的积分趋向于$\chi(\xi)$当$|\xi| \ne \frac12$趋于无穷。由于$s$是偶函数，$e^{-2\pi i x \xi}$也具有相同性质。$s$的变换应为$\chi$。

设$s_R = s \, \mathbf{1}_{[-R, R]}$，其可积。函数$s(x) e^{-2\pi i x \xi}$的奇部积分得$0$，且$\sin \pi x \cos 2\pi x \xi = \frac12 \big( \sin \pi (1 + 2\xi) x + \sin \pi (1 - 2\xi) x \big)$。由$\int_{-R}^{R} \frac{\sin \pi a x}{\pi x} \, dx = \frac{2}{\pi} \operatorname{Si}(\pi a R)$对实数$a$成立，其中$\operatorname{Si}(y) = \int_0^y \frac{\sin t}{t} \, dt$为奇函数，得
$$ \hat s_R(\xi) = \frac{1}{\pi} \Big( \operatorname{Si}\big(\pi R (1 + 2\xi)\big) + \operatorname{Si}\big(\pi R (1 - 2\xi)\big) \Big) . $$ {#eq:plch-truncated}

如$R \to \infty$，当$\operatorname{Si}(\pi R (1 \pm 2\xi))$趋近于$\pm\frac{\pi}{2}$或$0$时，由狄利克雷积分可知，$\hat s_R \to \chi$在每个$\xi \ne \pm\frac12$处成立。收敛并非一致的，正如@fig:plch-truncation所示：就第二章傅里叶级数而言（@thm:fejr-gibbs），靠近跃变点的峰值趋于$\frac12 + \frac{1}{\pi} \operatorname{Si}(\pi) = 1.0895$，而非趋于$1$。在$L^2$中的距离表现更佳。该距离由@eq:plch-truncated、$\lVert \hat s_R - \chi \rVert_2 = 0.2237$、$0.1125$和$0.0563$对$R = 2$、$8$和$32$计算得出。第6.3节表明，该距离等于$\lVert s - s_R \rVert_2$，且趋于$0$。

::: figure fig:plch-truncation {fig=n8-plch-truncation width=0.95}
$\hat s_R$的变换对$\frac{\sin \pi x}{\pi x}$截断到$[-R, R]$的结果，在$R = 2$和$R = 8$情况下，用虚线框$\chi$表示。在$\xi = \pm \frac12$附近出现过冲；在$R = 8$时，峰值为$1.0962$，出现在$\xi = 0.4375$。
:::

## 本章计划

第6.2节证明了$\lVert \hat f \rVert_2 = \lVert f \rVert_2$适用于施瓦茨函数。第6.3节将变换推广到$L^2(\mathbb{R}^n)$，其中$s$的变换为$\chi$。第6.4至6.7节讨论了埃尔米特函数、乘积、希尔伯特变换以及$L^p$在$p \ne 2$中的情形。

::: check chk:plch-examples
1. $e^{-|x|}$是否在$L^1(\mathbb{R})$和$L^2(\mathbb{R})$中？是否在$\frac{1}{1 + |x|}$中？
2. 由@eq:plch-truncated求$\hat s_R(0)$及其当$R \to \infty$趋近时的极限。
3. 为什么$\lVert \hat s_R - \chi \rVert_2$对于$R = 32$接近其对于$R = 8$值的一半？
:::
