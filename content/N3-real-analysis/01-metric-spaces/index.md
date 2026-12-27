---
title: 距离：从实例看度量空间
---

城市中由方格组成的街道上，一台配送机器人沿街道行驶。对这台机器人而言，从一个角落到另一个角落的距离，是它必须行驶的街区数量，而不是两者之间的直线距离。拼写检查器将单词“metric”与“matrix”进行比较，并询问需要更改多少个字母。一位数论学家称两个整数接近，当它们的差能被一个高次幂的2整除。这些都是一种衡量两个事物之间距离的方式。他们达成了一些共同规则，而这些规则足以定义极限、连续性以及N1中的许多分析内容。

::: figure fig:ms-opening {fig=n3-ms-opening width=0.75}
平面上距离原点不超过1的点，用三种方式从 $(x, y)$ 到 $(0, 0)$ 来度量。这三种方式分别是：$|x| + |y|$（其角上的平方，$d_1$）、$\sqrt{x^2 + y^2}$（圆盘，$d_2$）和 $\max(|x|, |y|)$（正方形，$d_\infty$）。点 $q = (0.6, 0.6)$ 在后两种方式下距离原点不超过1，但在第一种方式下不满足。
:::

“哪些点靠近这个点？”这个问题没有唯一答案。它取决于我们选择的距离，而@fig:ms-opening展示了平面上三种不同的答案。本章收集了平面内点与点之间、球面上点与点之间、序列、函数、单词以及有理数之间的多种距离。然后从中提炼出它们共同遵循的三条规则。若一个集合配备了一个符合这些规则的函数，则称为度量空间，全书其余部分的分析都是在度量空间中进行的。

## 目标

学完本章后，你可以：

- 检验一个给定函数的三个度量公理，并利用柯西-施瓦茨不等式或进行简要情形分析来证明三角不等式。
- 在平面上，用出租车距离、欧几里得距离和最大距离计算距离；在序列空间$\ell^1$、$\ell^2$和$\ell^\infty$中，以及在函数空间中，用统一距离和$L^1$距离计算距离。
- 计算汉明距离、编辑距离，并计算有理数的$p$-进绝对值；
- 使用超度量不等式，证明一个超度量空间中两个球要么嵌套，要么不相交；
- 在多种度量下画出球，并计算直径和点到集合的距离。
- 识别等距变换，并比较$X \times Y$上的乘积度量。

## 先决条件

从 N1 中，你需要绝对值与三角不等式（@def:reals-absolute-value、@thm:reals-triangle、@prop:reals-abs-rules），上确界与下确界（@def:reals-supremum、@def:reals-infimum），有界数集（@def:reals-bounded），以及数列极限（@def:sequence-limit）。你还需要非负项级数与比较判别法（@def:series-converges、@thm:comparison-test），有界函数的一致范数（@def:uniform-norm、@prop:fs-norm-rules），以及连续函数的积分及其法则（@thm:continuous-integrable、@thm:integral-properties、@prop:ri-positive-integral）。从 F1 中，你需要函数与单射（@def:function、@def:injective），笛卡尔积（@def:cartesian-product），以及素数（@def:prime）与算术基本定理（@thm:fundamental-theorem-arithmetic）。
