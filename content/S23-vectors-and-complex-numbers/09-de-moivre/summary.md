---
title: 本章小结
---

1. 棣莫弗公式：若$z = r(\cos\theta + i\sin\theta)$且$r > 0$，则对每个整数$n$，都有$z^n = r^n(\cos n\theta + i\sin n\theta)$。
2. 要计算$z^n$，先把$|z|$升到$n$次幂，再把辐角乘以$n$。结果$n\theta$是$z^n$的一个辐角，通常不是主辐角。
3. 该公式只适用于整数$n$。除以$2$后，辐角相同的数会给出不同的值。
4. 展开$(\cos\theta + i\sin\theta)^n$并比较实部和虚部，可得$\cos n\theta$和$\sin n\theta$，例如$\cos 3\theta = 4\cos^3\theta - 3\cos\theta$。
5. 当$|z| = 1$时，$z^n + z^{-n} = 2\cos n\theta$和$z^n - z^{-n} = 2i\sin n\theta$。展开$(z + z^{-1})^n$，可以把$\cos^n\theta$写成$\theta$的倍角的余弦。
6. 和$\sum_{k = 0}^{n - 1} \cos k\theta$是一个几何级数的实部。当$\theta$不是$2\pi$的倍数时，它等于$\frac{\sin(n\theta/2)}{\sin(\theta/2)} \cos\frac{(n - 1)\theta}{2}$。
7. 对于$\theta = 2\pi/n$，$\cos k\theta$与$\sin k\theta$的和为$0$：箭头闭合成一个正多边形。
8. 依定义$e^{i\theta} = \cos\theta + i\sin\theta$，且$z = re^{i\theta}$是$z$的指数形式。则$e^{i\alpha}e^{i\beta} = e^{i(\alpha + \beta)}$和$(e^{i\theta})^n = e^{in\theta}$。
9. $e^{i\alpha} = e^{i\beta}$当且仅当$\alpha - \beta$是$2\pi$的倍数。
10. $\cos\theta = \frac{1}{2}(e^{i\theta} + e^{-i\theta})$ 和 $\sin\theta = \frac{1}{2i}(e^{i\theta} - e^{-i\theta})$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e^{i\theta}$ | 单位圆上的数 $\cos\theta + i\sin\theta$ | @sec:exponential-form |
