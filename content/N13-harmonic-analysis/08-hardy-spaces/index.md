---
title: Hardy空间与原子分解
---

希尔伯特变换不将$L^1(\mathbb{R})$映射到$L^1(\mathbb{R})$。对于哪些可积函数$f$，$Hf$是可积的？

块$1_{[0, 1]}$不是其中之一，因为它的变换只按$\frac{1}{\pi x}$衰减。差值$1_{[0, 1]} - 1_{[3, 4]}$是其中之一。两个尾部相互抵消，变换按$\frac{1}{x^2}$衰减（@fig:hhs-opening）。

::: figure fig:hhs-opening {fig=n13-hhs-opening width=0.95}
左边：$f = 1_{[0, 1]}$和$f_3 = 1_{[0, 1]} - 1_{[3, 4]}$的变换。右边：$x > 10$时的绝对值，采用对数坐标，并画有直线$\frac{1}{\pi x}$和$\frac{3}{\pi x^2}$。$f$的积分是$1$，$f_3$的积分是$0$。
:::

积分为$0$是必要的，但不充分。正确的空间是Hardy空间$H^1$。它由简单的部分组成：每部分位于一个立方体上，积分为$0$，并且不超过它的立方体所允许的大小。

## 目标

学完本章后，你可以：

- 识别原子，并将简单的函数表示为原子的和；
- 证明 Calderón-Zygmund 算子将 $H^1$ 映射到 $L^1$。
- 用大极大函数将一个可积函数分解成原子；
- 证明：在直线上，$f \in H^1$成立当且仅当$f$和$Hf$都可积；
- 用 BMO 函数描述$H^1$上的有界线性泛函。
- 证明若$\operatorname{div} E = 0$和$\operatorname{curl} B = 0$，则乘积$E \cdot B$属于$H^1$；
- 在$H^1$与$L^2$之间进行插值；
- 计算阶跃函数的$\lVert Hf \rVert_1$，以及表的二进原子。

## 预备知识

你需要$L^1$上的Calderón-Zygmund算子（@lem:hcz-extension，@thm:hcz-weak）、极大函数的界（@prop:ldiff-maximal-lp，@thm:hmx-dyadic，@thm:hmx-majorant）以及Poisson核（@prop:hmx-poisson）。第8.6节用到BMO（@def:hbm-bmo），第8.7节用到Hardy-Littlewood-Sobolev不等式（@thm:hip-hls）。

除非文中另有说明，函数取复值。与第7章相同，$\ell(Q)$是立方体$Q$的边长，$f_Q$是$f$在$Q$上的平均值，$rQ$与立方体中心相同、边长为原来的$r$倍，且$Q^* = 2 \sqrt n \, Q$。记作$g_t(x) = t^{-n} g(x / t)$。常数$C$可以逐行改变。
