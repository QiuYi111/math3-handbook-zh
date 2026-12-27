---
title: 保测系统与实例
---

取数字$0.1$，将其加倍，去掉整数部分。反复做这一步。计算机说轨道经过$55$步后到达$0$并停留在那里。你手算得到$\frac{1}{10}, \frac15, \frac25, \frac45, \frac35$，接着又是$\frac15$，所以轨道会永远在这四个点间循环。@fig:mps-opening展示了这两种结果。哪一个是对的？这两种结果各自说明了另一个数的轨道怎样？

::: figure fig:mps-opening {fig=n16-mps-opening width=0.95}
从$0.1$出发的$x \mapsto 2x \bmod 1$的前$70$步。上：在浮点运算中，轨道大约前$50$步跟随真实轨道，从第$55$步起误差变为$0$。下：$\frac{1}{10}$的精确轨道从第二个点起周期为$4$。
:::

计算机无法区分的两个初始点，其轨道可能不同。所以本书不问一个点会去向何处，而是问有多少个点会到达给定的位置；对许多映射来说，这个数量不随时间变化。本章定义这类映射，构造后续各章都会用到的例子，并说明系统在什么情况下不能分成两部分。

## 目标

学完本章后，你可以：

- 证明一个映射保持测度，可从若干集合或傅里叶系数出发；
- 构造旋转、环面映射、伯努利移位和马尔可夫移位，并说明其中哪些是可逆的。
- 用转移算子寻找并检验一个不变密度；
- 通过乘积、斜积和因子构造新系统，并使系统可逆。
- 从算子$f \mapsto f \circ T$读出可逆性和遍历性；
- 用五种方法证明一个系统是否遍历；
- 计算精确轨道和不变密度。

## 先决条件

从N6需要图像测度（@def:mfn-image）、有限测度的唯一性定理（@thm:salg-uniqueness）、Tonelli定理（@thm:fub-tonelli）、变量替换公式（@thm:cvar-change-of-variables）以及Riesz定理（@thm:rmk-riesz）。从N3需要Stone-Weierstrass定理（@thm:sw-stone-weierstrass），从P3需要扩张定理和Kolmogorov零一律（@thm:indep-kolmogorov-extension，@thm:indep-kolmogorov-01）。N10讲移位和柱集（@def:symb-shift，@def:symb-cylinder）。

勒贝格测度是$m$，定义在$[0, 1)$上，也定义在直线上和环面$\mathbb{T}^d = \mathbb{R}^d / \mathbb{Z}^d$上。零测集是测度为$0$的集合。
