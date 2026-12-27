---
title: 补充阅读
---

## 历史

凯利在 1879 年提出一个问题：牛顿法从给定的复数起点出发，会求出多项式的哪个根？他解决了二次的情形，并发现三次的情形很难 [@cayley1879]。博特歇在 1904 年证明，接近$\infty$的多项式与幂映射共轭 [@bottcher1904]。迭代理论始于儒利亚 [@julia1918] 和法图 [@fatou1919] 的论文，他们用的工具是蒙特尔的正规族。儒利亚的论文是为 1918 年巴黎科学院大奖赛写的。他们证明了完全不变性、排斥周期点和逆轨道的稠密性、每个吸引周期都吸引一个临界点，以及@thm:jul-dichotomy。儒利亚的论文获奖。法图的论文分三个长篇同时发表，两人各自独立得出了许多相同的结果。蒙特尔关于遗漏值的定理给了他们工具，使 Julia 集很大。此后这个领域沉寂了六十年。计算机图像让它重新受到关注：Brooks 和 Matelski 在 1978 年画出了参数集 [@brooks1981]，Mandelbrot 在 1980 年画出了它并进行了研究 [@mandelbrot1980]。杜阿迪和哈伯德证明了$M$是连通的，并在 Orsay 讲义中建立了它的组合结构 [@douady1982；@douady1984]。石仓证明了$\partial M$的维数是$2$ [@shishikura1998]，Klebanoff 解释了尖点附近逃逸计数中的$\pi$ [@klebanoff2001]。

## 后续内容

N41《全纯动力系统》用 N29 中的工具研究黎曼球面上的有理映射。在其中，博特歇坐标和外部射线描述$J_c$和$M$；苏利文定理说明 Fatou 集的每个分支最终都是周期的；$M$是否局部连通这一公开问题也会再次出现。

## 其他书籍

[@devaney2003] 在本章的水平上讨论实情形和复情形的二次族。[@carleson1993] 是一本简短的研究生教材，[@milnor2006] 是标准教材；两者都证明了@thm:jul-dichotomy和蒙特尔关于遗漏值的定理。

在 Mathlib [@mathlib2026] 中，`Function.IsFixedPt` 是一个不动点，`Function.IsFixedPt.iterate` 在迭代下保持该不动点，而 `Function.iterate_add_apply` 将 $f^{m+n}$（@exr:jul-lean）分裂。`Polynomial.Chebyshev.T_two` 和 `Polynomial.Chebyshev.T_mul` 给出了 @thm:jul-chebyshev 所基于的切比雪夫多项式，`Polynomial.newtonMap` 是上一节的牛顿映射。Julia 集、Mandelbrot 集和 Fatou 集目前尚未包含在 Mathlib 中。
