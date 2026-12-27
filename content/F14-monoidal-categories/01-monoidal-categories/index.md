---
title: 由向量空间、集合和函子得到的单态范畴
---

三个因子的乘积需要加括号，两种加括号的方式得到两个不同的集合（@fig:mnct-brackets）。我们用双射来移动括号，然后就不管它了。什么时候可以不管它？

::: figure fig:mnct-brackets {fig=f14-mnct-brackets width=0.9}
用树表示给三个集合的乘积加括号的两种方式，以及它们对元素的作用。左边先结合$x$和$y$，右边先结合$y$和$z$。结合子$\alpha$把$((x, y), z)$映到$(x, (y, z))$。
:::

本卷研究对象可以相乘的范畴：集合、向量空间、群的表示、函子。乘积只在不计同构时才是结合的，而这些同构是结构的一部分。F6中的定义要求它们满足两个方程：五边形和三角形。

两个方程够吗？@sec:mnct-unit利用它们证明了$\lambda_I = \rho_I$，@sec:mnct-scalars由此推出$I$的自同态相互交换。这就同时解释了为什么线性映射$K \to K$相互交换，以及为什么恒等函子的自然自同态相互交换。

@sec:mnct-functors和@sec:mnct-equivalence用函子、伴随对和等价来比较单态范畴。@sec:mnct-cocycle讨论按群分次的向量空间，并把结合子乘以标量。早在两个元素的群时，就出现了一个符号，无法通过改变乘积来消除。一个 Go 程序`cocycle`用来检验这类标量满足五边形恒等式。

## 目标

学完本章后，你可以：

- 写出十一个例子中的结合子和单位映射；
- 利用五边形和三角形证明关于单位对象的方程；
- 证明单态范畴中的标量相互交换；
- 判断一个函子是松弛单态（lax）、反松弛单态（oplax）还是强单态（strong monoidal），并复合这类函子；
- 沿伴随和等价转移单态结构；
- 由3-上循环构造单态范畴，并证明其结合子中的符号无法消除。

## 先决条件

你需要从F6中了解单子范畴（@def:mcc-monoidal）和单子函子（@def:mcc-monoidal-functor）的定义，自然变换（@def:fnt-natural），带有单位和余单位的伴随（@thm:adj-unit-counit），以及等价（@thm:eqv-criterion）。例子中使用了向量空间的张量积（@thm:tp-universal）、模的张量积（@thm:tnsm-universal）、双模（@def:lmod-bimodule）和表示（@def:rgal-representation）。
