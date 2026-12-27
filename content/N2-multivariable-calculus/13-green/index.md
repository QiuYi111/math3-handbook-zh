---
title: 格林定理
---

微积分基本定理指出：$\int_a^b f'(x) \, dx = f(b) - f(a)$。一个导数在区间上的积分，只取决于函数在两个端点处的值，这两个端点构成区间的边界。格林定理是同一结论在更高一维的表述。平面区域内偏导数组合的二重积分，只取决于区域边界曲线上场的值：
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$

@fig:green-circulation-cells展示了这一思想。将区域分割成许多小方格，并沿每个小方格逆时针绕行。每条内边被使用了两次，一次正向，一次反向，因此其贡献相互抵消。只剩下区域边界上的边。对于每个小方格，其环绕的线积分接近其面积乘以其中心处的数值$\partial Q / \partial x - \partial P / \partial y$，这些项的总和构成二重积分的一个黎曼和。

::: figure fig:green-circulation-cells {fig=n2-circulation-cells width=0.8}
一个区域被切成边长为$1/2$的网格小方格。每个方格上有一个小的逆时针箭头圈。两个方格共有的边上，两个箭头方向相反，它们的线积分相互抵消。粗线是这些方格的并集的边界，上面留有剩余的箭头。
:::

我们先对矩形证明该定理，它可由富比尼定理和微积分基本定理推出。然后对第10章中两个方向上都由两个函数围成的区域证明。我们也对能切成有限个这种区域的区域证明，包括带孔的区域。对于由分段$C^1$简单闭曲线围成的一般区域，需要用到乔丹曲线定理，这里只陈述，不证明。接着我们用线积分计算面积，平面仪和鞋带公式都是这样做的。最后，我们把定理理解为关于场穿过曲线的通量的陈述。

## 目标

学完本章后，你可以：

- 陈述格林公式，并说明区域边界的定向，以及当区域有孔洞时的情况；
- 证明该定理对矩形及基本区域成立，并解释内边界的项为何相互抵消。
- 利用该定理的两个方向，通过二重积分计算线积分，也通过线积分计算二重积分；
- 用线积分计算区域的面积，用鞋带公式计算多边形的面积。
- 计算一个场围绕曲线的环量及其穿过曲线的通量，并将其与标量旋度和散度联系起来。

## 先决条件

从N1你需要微积分基本定理和换元法（@thm:ftc-second、@thm:substitution）。从第四章你需要偏导数（@def:partial-derivative）。

从第10章你需要盒子区域和一般区域上的二重积分、两者的富比尼定理，以及积分的可加性（@def:riemann-integral-box、@def:integral-over-region、@thm:fubini-box、@thm:fubini-region、@prop:volume-additive）。从第12章你需要向量场及其沿分段$C^1$曲线的线积分（@def:vector-field、@def:line-integral-vector）、重参数化和改变方向的影响（@thm:line-integral-reparametrization），以及环绕数（@def:winding-number）。
