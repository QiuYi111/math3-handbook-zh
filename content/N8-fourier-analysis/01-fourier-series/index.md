---
title: 周期函数的傅里叶级数
---

有跳跃的函数能是正弦函数之和吗？方波在$-1$上取$(-\pi, 0)$，在$1$上取$(0, \pi)$，并以$2\pi$为周期重复。每个正弦函数都是光滑的，然而这些和
$$ S_N(\theta) = \frac{4}{\pi} \Big( \sin \theta + \frac{\sin 3\theta}{3} + \dots + \frac{\sin N\theta}{N} \Big) \qquad (N \text{ odd}) $$
随着$N$增大，越来越接近台阶，如@fig:fser-opening所示。

::: figure fig:fser-opening {fig=n8-fser-opening width=0.95}
左图：在$[-\pi, \pi]$上的方波（黑色），以及它的傅里叶级数的部分和$S_1$、$S_3$和$S_5$。每个部分和在跳跃点$\theta = 0$处都取$0$。右图：在$(-\pi, \pi)$上的锯齿波$\theta$，以及它的级数的部分和$S_5$，它在$\pm \pi$处回落至$0$。
:::

## 目标

学完本章后，你可以：

- 计算方波、三角波、锯齿波和泊松核的傅里叶系数，并运用平移、调制、共轭和反射的法则；
- 根据系数的衰减判断函数的光滑程度，并对有界变差函数的系数作估计；
- 用稠密性证明黎曼-勒贝格引理，并用它证明可积函数的系数趋于$0$；
- 在圆周上作函数的卷积，并运用卷积系数的乘积法则；
- 证明系数唯一确定一个可积函数，并证明绝对可和的系数给出一个一致收敛的级数；
- 由简单函数的级数求出像$\sum 1/k^2$这样的级数之和（对奇数$k$求和），以及$\sum \cos(k x)/k^2$。

## 先决条件

从A1你需要正交系上函数的傅里叶系数；从A2你需要离散傅里叶变换（@alg:cip-dft）。从N1你需要分部积分（@thm:integration-by-parts）和M判别法（@thm:weierstrass-m-test）。从N3你需要一致收敛（@thm:nsp-uniform-limit）、魏尔斯特拉斯定理的三角形式（@cor:sw-trigonometric）以及有界变差函数（@def:bv-bounded-variation、@thm:bv-jordan）。从N6你需要空间$L^p$、阶梯函数的稠密性（@thm:lsp-dense）、平移的连续性（@prop:lsp-translation）、在$\mathbb{R}^n$上的卷积（@def:fub-convolution）以及托内利定理（@thm:fub-tonelli）。从N7你需要贝塞尔不等式和帕塞瓦尔恒等式（@prop:hilb-bessel、@thm:hilb-parseval）以及三角系的完备性（@thm:hilb-trig-complete）。

在本卷中，圆上的函数是以$2\pi$为周期的$\theta$的函数，其系数带有因子$\frac{1}{2\pi}$：
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-i n \theta} \, d\theta . $$
第五章使用在$\mathbb{R}^n$上另一种常见的归一化，即$\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$，并把它与这里的归一化联系起来。
