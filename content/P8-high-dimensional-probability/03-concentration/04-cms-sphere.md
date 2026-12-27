---
title: 球面
---

高斯向量的方向在球面上均匀分布（@lem:rvd-direction）。因此，高斯空间中的集中性应当给出球面上的集中性。尺度发生变化：向量$g$的长度接近$\sqrt n$，而点$\theta = g/\lvert g \rvert$的长度为$1$。高斯空间中数量级为$1$的波动，在球面上变为数量级为$1/\sqrt n$的波动。

::: theorem thm:cms-sphere (球面上的集中性) {lean="none: Mathlib has the surface measure but no concentration on the sphere"}
存在一个具有这一性质的通用常数$c > 0$。设$n \ge 1$，并设$f : S^{n-1} \to \mathbb{R}$为$1$-利普希茨函数。则对所有$t \ge 0$
$$ \mathbb{P}\big( \lvert f(\theta) - \mathbb{E} f(\theta) \rvert \ge t \big) \le 2 e^{-c n t^2} , $$ {#eq:cms-sphere}
那么$c = \frac1{9\pi^2}$就足够了。两个尾部各有界$e^{-cnt^2}$。
:::

函数$f(x/\lvert x \rvert)$在原点附近变化很快，若$f$不是常数，则它不是利普希茨的。因子$\lvert x \rvert$修正了这一点。函数
$$ F(x) = \lvert x \rvert \, f\Big( \frac{x}{\lvert x \rvert} \Big) \quad (x \ne 0) , \qquad F(0) = 0 $$ {#eq:cms-extension}
将$f$延拓为$\mathbb{R}^n$上的齐次函数。@fig:cms-extension展示了平面上的一个例子。

::: figure fig:cms-extension {fig=p8-cms-extension width=1.0 panels=2}
(a) 圆上的函数$f(\xi) = \xi_1 \xi_2$，以角度（度）为自变量。(b) 它在平面上的延拓$F(x) = x_1 x_2/\lvert x \rvert$。这些曲线是$F$对取值$\pm 0.2$、$\pm 0.4$和$\pm 0.6$的等值集（负值时用虚线），截到距原点$2$处。灰色线是坐标轴，圆的半径为$1$。
:::

::: proof
我们可以从$f$中减去一个常数，并假设$\mathbb{E} f(\theta) = 0$。

*延拓是利普希茨的。* 由于$f$的均值为$0$，对每个$\xi$都有$\lvert f(\xi) \rvert = \lvert \mathbb{E}[f(\xi) - f(\theta)] \rvert \le \mathbb{E} \lvert \xi - \theta \rvert \le 2$。令$\lvert x \rvert \ge \lvert y \rvert > 0$。则
$$ F(x) - F(y) = \big( \lvert x \rvert - \lvert y \rvert \big) f\Big( \frac{x}{\lvert x \rvert} \Big) + \lvert y \rvert \Big( f\Big( \frac{x}{\lvert x \rvert} \Big) - f\Big( \frac{y}{\lvert y \rvert} \Big) \Big) . $$
第一项的绝对值不超过$2 \lvert x - y \rvert$。第二项不超过$\lvert y \rvert \, \big\lvert \frac{x}{\lvert x \rvert} - \frac{y}{\lvert y \rvert} \big\rvert$，由@exr:cms-extension-constant，它不超过$\lvert x - y \rvert$。当$y = 0$时，有$\lvert F(x) \rvert \le 2 \lvert x \rvert$。因此，$F$是$3$-利普希茨的。

*从$g$到$\theta$。* 设$\theta = g/\lvert g \rvert$。它以概率$1$有定义；由@lem:rvd-direction，它在球面上均匀分布，且与$\lvert g \rvert$独立。因此$\mathbb{E} F(g) = \mathbb{E} \lvert g \rvert \cdot \mathbb{E} f(\theta) = 0$。由@eq:cms-gauss-mgf取$L = 3$，得
$$ \mathbb{E} \exp\big( \lambda \lvert g \rvert f(\theta) \big) \le e^{9\pi^2\lambda^2/8} \qquad (\lambda \in \mathbb{R}) . $$
设$m = \mathbb{E} \lvert g \rvert$。对$\theta$的每个固定值$\xi$，詹森不等式（@prop:lsp-jensen）给出$\mathbb{E} \exp(\lambda \lvert g \rvert f(\xi)) \ge \exp(\lambda m f(\xi))$。由独立性和Tonelli定理
$$ \mathbb{E} \exp\big( \lambda m f(\theta) \big) \le e^{9\pi^2\lambda^2/8} . $$ {#eq:cms-sphere-mgf}

*尾部。* 由切诺夫界，对$\lambda \ge 0$有$\mathbb{P}(f(\theta) \ge t) \le \exp(-\lambda m t + 9\pi^2\lambda^2/8)$。取$\lambda = 4mt/(9\pi^2)$得$\exp(-2m^2t^2/(9\pi^2))$。当$n \ge 2$时，由@exr:rvd-variance-half有$m^2 \ge n - 1 \ge \frac n2$；当$n = 1$时，有$m^2 = \frac2\pi > \frac12$。因此$\mathbb{P}(f(\theta) \ge t) \le e^{-nt^2/(9\pi^2)}$。对$-f$的同样界给出@eq:cms-sphere。
:::

指数$n$是最优的。函数$f(\xi) = \xi_1$的方差为$\frac1n$，因此其偏离均值不可能小于量级$1/\sqrt n$（@exr:cms-exponent）。常数$\frac1{9\pi^2} = 0.0113$远非最佳。等周不等式给出中位数附近（@prop:cms-half-measure）的界$\frac14$。

::: example ex:cms-subspace (到子空间的距离)
设$V \subseteq \mathbb{R}^n$是维数为$k$的子空间，且$1 \le k < n$。距离$d(\theta, V)$是$\theta$到$V^\perp$的投影长度，并且是$1$-利普希茨的。由@prop:rvd-gallery，$V^\perp$的每个标准正交基都给出$\mathbb{E} \, d(\theta, V)^2 = \frac{n-k}n$。

我们可以计算均值。$g$到$V^\perp$的投影是$V^\perp$维标准高斯向量，其长度为$\lvert g \rvert \, d(\theta, V)$，其中各因子相互独立。所以
$$ \mathbb{E} \, d(\theta, V) = \frac{\mathbb{E} \lvert g^{(n-k)} \rvert}{\mathbb{E} \lvert g^{(n)} \rvert} , $$ {#eq:cms-subspace-mean}
其中$g^{(j)}$是$\mathbb{R}^j$中的标准高斯向量。当$n = 1{,}000$且$k = 900$时，该值为$0.3155$，接近$\sqrt{0.1} = 0.3162$，标准差为$0.021$。
:::

::: check chk:cms-sphere
1. 哪一部分证明使用了$\mathbb{E} f(\theta) = 0$？
2. 对于哪个$t$，@eq:cms-sphere（取$c = \frac1{9\pi^2}$）能对$n = 1$说明些什么？
3. 设$f$在$\mathbb{R}^n$中半径为$\sqrt n$的球面上是$1$-Lipschitz的。对于$f(\sqrt n \, \theta)$可得到什么界？
:::
