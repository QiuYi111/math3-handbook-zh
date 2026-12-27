---
title: 练习
---

::: exercise exr:kazh-integers {level=1}
对$\theta \in \mathbb{R}$，让$k \in \mathbb{Z}$在$\mathbb{C}$上按乘以$e^{ik\theta}$作用。设$S \subseteq \mathbb{Z}$有限且$\varepsilon > 0$。找一个$\theta$，使$v = 1$是$(S, \varepsilon)$不变的，且没有非零向量$\neq 0$被固定。乎？
:::

::: exercise exr:kazh-free {level=1}
证明$F_2$不具有性质(T)，首先通过商群，然后通过在树上的作用来完成。
:::

::: exercise exr:kazh-complete {level=1}
计算有$n \geq 2$个顶点的完全图的间隔。为什么完全图不构成扩张图族？
:::

::: exercise exr:kazh-constant-one {level=1}
对$\lambda_1 = 1$计算@eq:kazh-zuk-constant的数$\varepsilon$。证明每边有$m \geq 2$个顶点的完全二部图有$\lambda_1 = 1$。
:::

::: exercise exr:kazh-generators {level=2}
设$(S, \varepsilon)$是$G$的 Kazhdan 对，且设$S'$是生成$G$的有限集。找一个$\varepsilon' > 0$，使$(S', \varepsilon')$是 Kazhdan 对。
:::

::: exercise exr:kazh-plane {level=2}
阶为$q \geq 2$的射影平面有$q^2 + q + 1$个点，直线数相同。每条直线有$q + 1$个点，每个点在$q + 1$条直线上，任意两点恰好共一条直线。把每个点和它所在直线连起来。求此图$A$的特征值，并证明$\lambda_1 > \frac12$。
:::

::: exercise exr:kazh-index {level=2}
设$H$是群$G$的一个有限指数子群，且具有性质(T)。证明$H$也具有性质(T)。提示：让$H$作用于$\mathcal{H}$通过$\alpha$，并考察满足$f(gh) = \alpha(h)^{-1}f(g)$的映射$f \colon G \to \mathcal{H}$，其中$h \in H$为任意元素。
:::

::: exercise exr:kazh-one-end {level=2}
证明具有性质 (T) 的无限群恰好有一个端。
:::

::: exercise exr:kazh-extension {level=3}
设$N$是$G$的正规子群。证明：若$N$和$G/N$具有性质 (T)，则$G$也具有性质 (T)。
:::

::: exercise exr:kazh-embedding {level=3}
设$\Gamma$是有限连通图，有$n$个顶点，每个顶点的度为$d \geq 2$，间隔为$\lambda_1$。设$\varphi$把顶点映入希尔伯特空间，使得对所有$x, y$有$a\,d(x, y) \leq \|\varphi(x) - \varphi(y)\| \leq b\,d(x, y)$，其中$a > 0$。证明对每个满足$d^{r+1} \leq \frac n2$的整数$r \geq 1$，都有$\frac ba \geq r\sqrt{\lambda_1/2}$。这对扩张图族说明了什么？
:::

::: exercise exr:kazh-free-pair {level=3}
设$F \subseteq SL(2, \mathbb{Z})$是$u^2$和$l^2$生成的群。它由@ex:hypg-sanov可知是自由群。证明$(\{ e_1, e_2, u^2, l^2 \}, \frac15)$是$(\mathbb{Z}^2 \rtimes F, \mathbb{Z}^2)$的凯泽丹对。
:::

::: exercise exr:kazh-explicit {level=4 source=shalom1999}
证明$\frac15$在@thm:kazh-relative中可以被$\sin 15^\circ = \frac{\sqrt6 - \sqrt2}{4} = 0.2588$替代。提示：将测度替换为属于各集合的投影，并利用同一向量在不相交集合中的部分是正交的这一性质。
:::

::: exercise exr:kazh-frobenius {level=2 compute=true}
设$G$是包含$21$个元素、由$a$和$t$生成、满足关系$a^7 = t^3 = 1$和$tat^{-1} = a^2$的群，且设$S = \{ a, a^{-1}, t, t^{-1} \}$。求最大的$\varepsilon$，使得$\Delta^2 - \varepsilon\Delta$可表示为$\mathbb{R}[G]$中的平方和。然后使用@alg:kazh-squares与$\varepsilon = 1.835$，以及分母$10^2$、$10^3$和$10^6$。哪些数$\varepsilon'$被证明了？
:::

::: exercise exr:kazh-lean-gap {level=2 lean=true}
七生成元群的@cor:kazh-triangular假设为$\frac12 < 1 - \frac{\sqrt2}{3}$。在Lean中证明这一点。
:::

## 谈谈它

1. 不用公式，解释为什么一个群若其所有元素都只把某个向量移动一点，就必定固定某个向量。
2. 一位朋友计算了十个素数$p$下$SL(3, \mathbb{Z}/p)$的间隙，并声称这证明了$SL(3, \mathbb{Z})$具有性质（T）。你如何回答？
