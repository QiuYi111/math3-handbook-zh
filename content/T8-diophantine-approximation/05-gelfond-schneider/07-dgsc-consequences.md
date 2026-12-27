---
title: 后果
---

$\log2/\log3$是一个超越数吗？这个问题看似涉及两个未知数。但商是指数：$3^{\log2/\log3} = 2$。如果指数是代数且无理，则值$2$将是超越数。

::: corollary cor:dgsc-quotient (对数的商) {lean="none: it rests on the theorem of this chapter"}
设$\lambda_1$和$\lambda_2$为复数，使得$e^{\lambda_1}$和$e^{\lambda_2}$为代数数，且$\lambda_2 \neq 0$成立。则$\lambda_1/\lambda_2$为有理数或超越数。
:::

::: proof
设$\beta = \lambda_1/\lambda_2$，且假设它为代数且无理。由@prop:dgsc-logarithms可知数$e^{\beta\lambda_2} = e^{\lambda_1}$是超越数。这与假设矛盾。
:::

::: example ex:dgsc-log-quotients (整数的对数)
数 $\log2/\log3 = 0.63092\ldots$是无理数。如果它能被正整数$p/q$表示，则会得到$2^q = 3^p$，这与唯一分解定理相矛盾。这个论证是初等的，但它对高次代数数没有说明。由@cor:dgsc-quotient可知，该数是超越数。同样，$\log_{10}2 = 0.30102\ldots$也是超越数。商$\log8/\log4 = \frac32$是有理数。

现在取$\lambda_1 = \log2$和$\lambda_2 = i\pi$。商不是实数，因此不是有理数，而是超越数。所以$\log2/\pi$也是超越数。
:::

::: example ex:dgsc-x-to-x (一个具有超越解的方程)
函数$x^x$在$x \geq 1$上递增，且$x^x = 2$在此区间内有唯一解，$x = 1.55961\ldots$假设该解是一个最简分数$p/q$。则$p^p = 2^qq^p$，因此$q$的每一个素因子都整除$p$。故得$q = 1$和$p^p = 2$，这不可能成立。若$x$是代数数且无理，则$x^x$将是超越数。所以$x$是超越数。
:::

## 角度

::: corollary cor:dgsc-triangle (三角形的角) {lean="none: it rests on the theorem of this chapter"}
设三角形的三条边长都是代数数。对于三角形的每个角$\theta$（以弧度计），$\theta/\pi$是有理数或超越数。
:::

::: proof
设$u$和$v$是夹角的两边，$w$是它们的对边。由余弦定理，$\cos\theta = (u^2 + v^2 - w^2)/(2uv)$。这是代数数。因此$\sin\theta$是代数数，因为$\sin^2\theta = 1 - \cos^2\theta$。由此$e^{i\theta} = \cos\theta + i\sin\theta$是代数数。现在对$\lambda_1 = i\theta$和$\lambda_2 = i\pi$应用@cor:dgsc-quotient。
:::

在边长分别为$3$、$4$、$5$的三角形中，最小角满足$\theta/\pi = 0.20483\ldots$。在三边都是整数的三角形中，只有$60$、$90$和$120$度的角是$\pi$的有理倍数（@exr:dgsc-integer-triangle）。所以这里$\theta/\pi$是超越数。换句话说，这个角（以度计）是一个超越数。

::: pitfall pit:dgsc-products (只有商)
该定理并未涉及$\log2 \cdot \log3$或$2^{\log3}$。在第一个数中，两个对数并非商。在第二个数中，指数$\log3$是超越数。它也未提及诸如$2^{\sqrt2} + 2^{\sqrt3}$这样的和，因为两个超越数的和可能是代数数。
:::

三个对数呢？假设$\log2$、$\log3$和$\log5$满足$\beta_1\log2 + \beta_2\log3 + \beta_3\log5 = 0$，且代数数$\beta_i$不全为零。对于两个对数，@cor:dgsc-quotient可以回答这个问题。对于更多对数，本章的方法不够，第六章有贝克定理。

::: check chk:dgsc-consequences
1. $\log_49$是超越数吗？$\log_927$是吗？
2. 证明$e^{\pi\sqrt3}$是超越数。
3. 一个三角形的三边分别为$1$、$1$、$\sqrt2$。属于@cor:dgsc-triangle的哪种情况？
:::
