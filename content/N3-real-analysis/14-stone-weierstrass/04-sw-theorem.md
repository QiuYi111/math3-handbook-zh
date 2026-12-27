---
title: Stone-Weierstrass 定理
---

@sec:sw-algebras的两个条件是稠密的必要条件。@sec:sw-lattices的格形式表明，它们也是充分条件。

::: theorem thm:sw-stone-weierstrass (Stone-Weierstrass 定理)
设$K$是紧度量空间，$A$是$C(K)$的子代数，且分离点、不在$K$的任何点处取零。则$A$在$C(K)$中稠密：对每个$f \in C(K)$和$\varepsilon > 0$，都有某个$g \in A$使$\lVert f - g \rVert_\infty < \varepsilon$。
:::

::: proof
如果$K$只有一个点$x$，那么存在某个$g \in A$使$g(x) \ne 0$。每个$f \in C(K)$都是$g$的常数倍，所以$A = C(K)$。

设$K$至少含两个点，并设$L = \overline A$。由@prop:sw-closure-algebra知，$L$是一个代数；由@prop:sw-square-root和@eq:sw-max-min知，它是一个格。把@lem:sw-two-points用于$A$，可知集合$A \subseteq L$对所有点对$x \ne y$都能取到$a$和$b$。于是@thm:sw-lattice适用于$L$，且$L$在$C(K)$中稠密。由于$L$是闭集，所以$L = C(K)$。
:::

::: lean thm:sw-stone-weierstrass
:::

该证明用的是$\sqrt t$的迭代，配上特定的单变量多项式，而不是魏尔斯特拉斯定理。这样我们就得到了该定理的第三种证明。

::: example ex:sw-weierstrass-again (再看多项式)
在$K = [a, b]$上，多项式构成一个代数，它包含$1$和单射函数$x$。由@thm:sw-stone-weierstrass知，它们在$C[a, b]$中稠密。在$[0, 1]$上，偶多项式也稠密，因为它们包含$1$和单射函数$x^2$。每个$f \in C[0, 1]$都是关于$x^2$的多项式的一致极限。
:::

::: example ex:sw-lipschitz (Lipschitz 函数)
$K$上的 Lipschitz 函数构成一个代数（见@ex:sw-algebras）。它包含常数函数；对$x \ne y$，函数$d(\cdot, x)$是 Lipschitz 函数，并把$x$与$y$分开。因此，紧度量空间上的每个连续函数都是 Lipschitz 函数的一致极限。
:::

条件不成立时，定理仍能描述$A$的闭包；@exr:sw-vanishing-point就对在某一点取零的代数说明了这一点。

::: pitfall pit:sw-compact
该定理要求$K$是紧空间。在$\mathbb{R}$上，多项式构成一个包含$1$和$x$的代数，但它们在$C_b(\mathbb{R})$（有界连续函数空间）中不稠密。若多项式$p$满足$\lVert \sin - p \rVert_\infty < 1$，则它在$\mathbb{R}$上有界，因而是常数，记为$p = c$。于是$|\sin x - c| < 1$在$x = \pi/2$和$x = -\pi/2$处都成立，所以$c > 0$且$c < 0$。
:::

还有另一种方式看紧性的作用。证明需要@thm:sw-lattice中的有限覆盖；而在$\mathbb{R}$上，开集$U_y$可能没有有限子覆盖。

::: check chk:sw-theorem
1. 由$e^x$生成的代数在$C[0, 1]$中稠密吗？由$\sin x$生成的代数在$C[0, \pi]$中稠密吗？
2. 设$K$为$\mathbb{R}^2$中的单位圆。证明二元多项式限制到$K$上所得的函数在$C(K)$中稠密。
3. 为什么@thm:sw-stone-weierstrass不适用于$[0, 1]$上不带常数项的多项式？这个代数的闭包是什么？
:::
