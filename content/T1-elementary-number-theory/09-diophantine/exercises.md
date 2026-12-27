---
title: 练习
---

::: exercise exr:dio-factor {level=1}
求$x^2 - y^2 = 45$在正整数范围内的所有解。然后求$xy = 2x + 3y$在正整数范围内的所有解。
:::

::: exercise exr:dio-leg {level=1}
求所有一条直角边等于12的毕达哥拉斯三元组。然后求所有一条直角边等于15的本原三元组。
:::

::: exercise exr:dio-4n3 {level=1}
证明$x^2 + y^2 = 4n + 3$没有整数解。然后证明$x^2 + y^2 + z^2 = 8n + 7$没有整数解。
:::

::: exercise exr:dio-cubes-mod-9 {level=1}
证明$x^3 + y^3 + z^3 = 9n \pm 4$没有整数解。
:::

::: exercise exr:dio-hyp-leg {level=2}
求所有$b$为偶数且满足$c - b = 1$的本原三元组$(a, b, c)$。然后求所有满足$c - a = 2$的毕达哥拉斯三元组，并判断其中哪些是本原的。
:::

::: exercise exr:dio-sum-cube {level=2}
证明$x^2 + y^2 = z^3$有无穷多组正整数解，且满足$\gcd(x, y) = 1$。提示：展开$(a + bi)^3$。
:::

::: exercise exr:dio-ellipse-points {level=2}
用@prop:dio-conic-line的方法求椭圆$x^2 + 3y^2 = 1$的所有有理点。哪个点对应于$t = 1$？
:::

::: exercise exr:dio-congruent {level=2}
检验@fig:dio-right-triangle中的三角形确实具有所述斜边和面积。证明$n$和$nk^2$要么都全等，要么都不全等。然后解释为什么1、4和9不是同余数。
:::

::: exercise exr:dio-legendre-apply {level=2}
使用@thm:dio-legendre判断$x^2 + y^2 = 13z^2$、$x^2 + y^2 = 7z^2$和$x^2 + 2y^2 = 11z^2$中哪些方程有非零解。若存在解，求出该解。
:::

::: exercise exr:dio-rational-slope {level=2}
利用过$(-1, 0)$的直线，求$x^2 - 2y^2 = 1$的所有有理点。证明：$t = p/q$与$q^2 - 2p^2 = \pm 1$会给出一个整数点，并求出$t = 2/3$和$t = 5/7$对应的点。
:::

::: exercise exr:dio-three-z {level=3}
不用@thm:dio-legendre，用无限下降法证明$x^2 + y^2 = 3z^2$除$(0, 0, 0)$外没有整数解。
:::

::: exercise exr:dio-cube-plus-one {level=3}
利用$\mathbb{Z}[i]$（@sec:sqs-gaussian）的唯一分解性，证明$y^2 = x^3 - 1$只有一个整数解$(1, 0)$。这是勒贝格定理中$m = 3$的情形。
:::

::: exercise exr:dio-berggren {level=3}
设$(a, b, c)$为一个本原三元组，其中$a$为奇数，且不等于$(3, 4, 5)$。定义$a' = a + 2b - 2c$、$b' = 2a + b - 2c$和$c' = 3c - 2a - 2b$。

1. 证明$A(a, b, c) = B(a, -b, c)$和$C(a, b, c) = B(-a, b, c)$，以及$B(a', b', c') = (a, b, c)$。
2. 证明 $a'^2 + b'^2 = c'^2$ 和 $0 < c' < c$。
3. 证明$a'$是奇数，证明$b' \neq 0$，并证明$a'$和$b'$不同时为负。
4. 由此得出：每个本原三元组，若其中$a$为奇数，都在树中恰好出现一次。
:::

::: exercise exr:dio-sqrt-minus-two {level=3}
利用$N(\rho) \leq \frac34 N(\beta)$证明$\mathbb{Z}[\sqrt{-2}]$中的带余除法。然后证明$\mathbb{Z}[\sqrt{-2}]$中的欧几里得引理和唯一分解定理，并证明：两个互素元素的乘积若是立方数，则每个元素至多相差一个符号为立方数。
:::

::: exercise exr:dio-catalan {level=4 source=mihailescu2004}
以米哈伊莱斯库（Mihăilescu）证明的形式陈述卡塔兰猜想。说明指数之一为2的情形如何归结为@sec:dio-cubic中的方程，并介绍米哈伊莱斯库证明的主要工具。
:::

::: exercise exr:dio-wiles {level=4 source=wiles1995}
陈述威尔斯关于半稳定椭圆曲线的论文的主要定理。说明它是如何通过弗雷曲线推出费马大定理的，以及泰勒和威尔斯的论文在这方面起了什么作用。
:::

::: exercise exr:dio-mordell-table {level=2 compute=true}
用`Search`列出$0 < |k| \leq 50$和$|x| \leq 10^4$下$y^2 = x^3 + k$的整数点。有多少个$k$使该列表为空？哪个$k$的点最多，哪个含有$x$最大的点？
:::
