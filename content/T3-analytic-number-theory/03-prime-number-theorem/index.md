---
title: 素数定理
---

到200为止共有46个素数。图@fig:anpt-opening中的阶梯每遇到一个素数就上升一步。在阶梯附近看不出规律：113之后有长为14的间隔，然后是127和131。但退后看，阶梯像一条略微弯曲的光滑曲线。虚线在每一点$x$处的斜率是$\frac{1}{\log x}$。它终止于$49.1$，只高出三步。

::: figure fig:anpt-opening {fig=t3-anpt-opening width=0.95}
对于$x \le 200$，到$x$为止的素数个数$\pi(x)$画成阶梯。虚线是$\operatorname{li}(x) = \int_2^x \frac{dt}{\log t}$，点线是$\frac{x}{\log x}$。
:::

素数定理指出：$\pi(x) \sim \frac{x}{\log x}$。换句话说，在很大的数$x$附近，大约每$\log x$个数中有一个是素数。T1和N5陈述了这个定理，本章证明它。证明分为三部分。函数$-\frac{\zeta'(s)}{\zeta(s)}$的系数出现在素数幂处。zeta函数在直线$\sigma = 1$上没有零点，所以$-\frac{\zeta'(s)}{\zeta(s)}$在那条直线上只有极点$s = 1$。然后用一个围道积分把这个知识从函数带回到系数之和。

第三部分是关于满足$a_n \ge 0$的数列的一个一般定理，我们再次用它来研究莫比乌斯函数。本章还介绍了塞尔伯格公式，由此可以不借助复数来证明这个定理。最后，你不必列出所有素数，就能算出$10^{10}$以内的素数个数。

## 目标

学完本章后，你可以：

- 在$\pi(x)$、$\theta(x)$、$\psi(x)$的表述之间转换，也能与第$n$个素数之间转换，并附带误差项；
- 按$\frac{1}{\log x}$的幂展开$\operatorname{li}(x)$，并说明展开到哪一项为止；
- 证明纽曼定理，并由此推导出素数定理。
- 解释为什么$\zeta(s)$在直线$\sigma = 1$上出现零点会与素数定理矛盾；
- 运用维纳与伊凯哈拉定理，并说明为何需要$a_n \ge 0$。
- 证明$\mu(n)$一直到$x$的和为$o(x)$，并求出$\sum \frac{\mu(n)}{n}$；
- 证明塞尔伯格公式，并说明初等证明中如何使用它。
- 在约$x^{3/4}$步内算出$\pi(x)$。

## 预备知识

第一章中，你需要部分求和（@thm:ands-partial-summation）、积分公式（@prop:ands-integral-formula）、$\mu$和$\Lambda$的级数（@prop:ands-first-series）、双曲线法以及梅滕斯定理。T1给出函数$\theta$和$\psi$（@def:cheb-theta-psi）以及切比雪夫界（@thm:cheb-bounds）。N5给出留数定理（@thm:res-residue-theorem）、$\zeta(s)$到$\sigma > 0$的解析延拓（@thm:gz-zeta-continuation）以及“$\zeta(1 + it) \ne 0$”这一定理（@thm:gz-no-zeros-line）。字母$p$始终表示素数。
