---
title: 相消波
---

## 两个积分

比较两个相位在$[-1, 1]$的情况。第一个是$x$：
$$ \int_{-1}^1 e^{i\lambda x} \, dx = \frac{2 \sin\lambda}{\lambda} . $$ {#eq:hos-linear}
波在每处都有长度 $\frac{2\pi}{\lambda}$，每个完整波的积分是 $0$。只有区间两端剩余，它们给出大小 $\frac1\lambda$。

对于相位$x^2$设$F(u) = \int_0^u e^{it^2} \, dt$。变量替换$t = \sqrt\lambda \, x$得到
$$ I(\lambda) = \int_{-1}^1 e^{i\lambda x^2} \, dx = \frac{2}{\sqrt\lambda} \, F(\sqrt\lambda) . $$ {#eq:hos-fresnel}
我们必须知道$F(u)$在大$u$时的情形。我们分部积分，如同本章所述。对于$0 < u < v$
$$ \int_u^v e^{it^2} \, dt = \int_u^v \frac{1}{2it} \, \frac{d}{dt} \big( e^{it^2} \big) \, dt = \Big[ \frac{e^{it^2}}{2it} \Big]_u^v + \int_u^v \frac{e^{it^2}}{2it^2} \, dt . $$
右边的模最多为 $\frac{1}{2u} + \frac{1}{2v} + \frac12 \big( \frac1u - \frac1v \big) = \frac1u$。因此，$F(v)$在$v \to \infty$下有极限$F(\infty)$，且$|F(\infty) - F(u)| \le \frac1u$。由@prop:res-fresnel可知，该极限为$\sqrt{\frac\pi8} \, (1 + i) = \frac{\sqrt\pi}{2} \, e^{i\pi/4}$。我们已证明
$$ \big| I(\lambda) - \sqrt{\pi/\lambda} \, e^{i\pi/4} \big| \le \frac2\lambda \qquad (\lambda > 0) . $$ {#eq:hos-fresnel-size}

$\lambda^{-1/2}$的大小远大于$\frac1\lambda$。@fig:hos-cancel说明了原因。在$x = 0$处，相位$x^2$的导数为$0$，因此该处波长较长。在$|x| \le \lambda^{-1/2}$处，相位$\lambda x^2$最多变化$1$。越远处波长变短并相互抵消。

::: figure fig:hos-cancel {fig=n13-hos-cancel width=0.9}
$e^{i\lambda x^2}$在$[-1, 1]$上的实部为$\lambda = 50$。在$|x| \le \lambda^{-1/2} = 0.141$区域（阴影部分）内，相位最多变化$1$。在此区域之外，正波与负波相互抵消。
:::

::: example ex:hos-size (尺寸)
对于$\lambda = 100$，@eq:hos-fresnel-size的主要项的模为$\sqrt{\frac{\pi}{100}} = 0.1772$。@eq:hos-linear中的积分的模为$0.0101$。对于相位$x^k$在$k \ge 2$下的区域，其中$\lambda |x|^k \le 1$的长度为$2 \lambda^{-1/k}$，且积分具有此数量级（@exr:hos-quartic对于$k = 4$）。
:::

## 仅以极限形式收敛的积分

$e^{it^2}$的模是$1$，因此这个函数在$\mathbb{R}$上不可积。数$F(\infty)$是一个*广义积分*，即在有限区间上的积分的极限。同样地
$$ \int_{-\infty}^\infty e^{i\lambda x^2} \, dx = \lim_{u, v \to \infty} \int_{-u}^v e^{i\lambda x^2} \, dx = \sqrt{\pi/\lambda} \, e^{i\pi/4} . $$ {#eq:hos-improper}
如同支配收敛定理对广义积分不成立一样，我们证明在有限区间上的界限，且该界限与区间无关，最后取极限。如果也满足$\lambda \to \infty$，则对于固定的$\lambda$，先在区间内取极限。

::: check chk:hos-opening
1. 对于哪些$x$，相位$\lambda x^2$与其在$x = 1$处的值之差最多为$1$，当$\lambda$很大时？
2. 使用@eq:hos-improper求$\int_{-\infty}^\infty e^{i\lambda (x^2 + 2x)} \, dx$作为一个广义积分。
3. 为何@eq:hos-fresnel-size在$\lambda$很小时无作用？
:::
