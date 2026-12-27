---
title: 三次方程
---

不可约三次方程的群在其三个根上是传递的（@prop:ftgt-transitive）。三次置换的传递群的阶能被3整除，因为一个根的轨道有3个元素。$S_3$中阶能被3整除的子群是$A_3$和$S_3$。因此，由@thm:cgal-discriminant-square可判断是哪一个。

::: theorem thm:cgal-cubic (三次方程的群) {lean="none: the proof is long and is left to a later pass"}
设$K$的特征为0，设$f \in K[x]$是一个不可约三次多项式，根为$\alpha_1, \alpha_2, \alpha_3$，判别式为$\Delta$。则$L = K(\alpha_1, \sqrt\Delta)$是$f$的分裂域，且
$$ \operatorname{Gal}(f) = \begin{cases} A_3, & \text{if } \Delta \text{ is a square in } K, \text{ and then } [L : K] = 3, \\ S_3, & \text{otherwise, and then } [L : K] = 6 . \end{cases} $$
:::

::: proof
由上面的讨论，群$G$是$A_3$或$S_3$，而@thm:cgal-discriminant-square的第2部分能判断是哪一个。由@thm:ftgt-fundamental得$[L : K] = \lvert G\rvert$。

对于生成元，写出$f = a(x - \alpha_1)(x - \alpha_2)(x - \alpha_3)$和$\delta = (\alpha_1 - \alpha_2)(\alpha_1 - \alpha_3)(\alpha_2 - \alpha_3)$。然后$f'(\alpha_1) = a(\alpha_1 - \alpha_2)(\alpha_1 - \alpha_3)$，所以
$$ \alpha_2 - \alpha_3 = \frac{a\delta}{f'(\alpha_1)}, \qquad \alpha_2 + \alpha_3 = -\frac{b}{a} - \alpha_1 , $$
其中$b$是$x^2$的系数。两者都在$K(\alpha_1, \delta)$中，所以$\alpha_2$和$\alpha_3$也在其中，且$L = K(\alpha_1, \delta)$。最后$K(\alpha_1, \delta) = K(\alpha_1, \sqrt\Delta)$，因为$\sqrt\Delta = \pm a^2\delta$。
:::

所以三次方程的检验很简短：检查$f$在$K$中是否有根，计算$\Delta$，再看它是否为平方。

::: example ex:cgal-cubic-groups (第二章中的两个三次多项式)
在第二章中，@sec:splf-splitting比较了$x^3 - 2$与$x^3 - 3x + 1$，并说明判别式能够区分它们。二者在$\mathbb{Q}$上都不可约：它们在$\pm 1, \pm 2$中都没有根。

1. $x^3 - 3x + 1$有$\Delta = 81 = 9^2$，所以它的群是$A_3$，而$L = \mathbb{Q}(\alpha_1)$的次数为3。根是$2\cos(2\pi k/9)$对于$k = 1, 2, 4$，因为$(2\cos t)^3 - 3(2\cos t) = 2\cos 3t$和$2\cos(2\pi k/3) = -1$。映射$\alpha \mapsto \alpha^2 - 2$将$2\cos t$映射到$2\cos 2t$，因此它将每个根映射到另一个根，并生成该群。域$L$是第九单位根域（@thm:cycl-galois-group）的实子域$\mathbb{Q}(\zeta_9 + \zeta_9^{-1})$。
2. $x^3 - 2$的判别式为$\Delta = -108 = (6\sqrt{-3})^2$。它在$\mathbb{Q}$中不是平方，所以它的群是$S_3$，正如@prop:splf-cbrt2-s3手工计算所得。$A_3$的不动域是$\mathbb{Q}(\sqrt{-3}) = \mathbb{Q}(\omega)$，其中$\omega = e^{2\pi i/3}$，这就是@prop:ftgt-s3所附在$\langle\rho\rangle$上的域。
:::

实根的个数不能决定群：$x^3 - 3x + 1$有三个实根，$x^3 - 2$有一个实根。两个群及其子域格见@fig:cgal-cubic-lattices。在两种情形中，$\sqrt\Delta$都标出$G \cap A_3$的不动域。

::: figure fig:cgal-cubic-lattices {fig=a5-cgal-cubic-lattices width=0.95}
两个三次方程的$G$子群与$L$子域。左图：$x^3 - 3x + 1$，有$\sqrt\Delta = 9 \in \mathbb{Q}$，所以$G = A_3$，并且$\mathbb{Q}$与$L$之间没有别的域。右图：$x^3 - 2$，有$\sqrt\Delta = 6\sqrt{-3}$，所以$G = S_3$，并且$A_3$与$\mathbb{Q}(\sqrt{-3})$用重音标出并对应。右格点中的三个三次域未画出。
:::

正判别式意味着有三个实根，但它不一定是平方。三次多项式$x^3 - 4x + 2$在素数2处由 Eisenstein 判别法可知不可约，且$\Delta = 256 - 108 = 148 = 2^2 \cdot 37$。所以它有三个实根，群为$S_3$。

::: pitfall pit:cgal-cubic-reducible (三次多项式必须是不可约的)
检验法要求$f$不可约。三次多项式$x^3 - x = x(x - 1)(x + 1)$的判别式为$\Delta = -4(-1)^3 = 4 = 2^2$，是一个平方，但它的群是平凡群，不是$A_3$。三次多项式$x(x^2 - 2)$的判别式为$\Delta = 32$，不是平方，它的群的阶为2，不是6。对于可约的三次多项式，其群就是它的二次因式的群。
:::

例子越多，循环三次域就越显眼。在@ex:cgal-cubic-discriminants的六个三次多项式中，有三个的判别式是平方：$x^3 - 3x + 1$、$x^3 - 7x + 7$和$x^3 + x^2 - 2x - 1$。它们都有三个实根，这是必然的：循环三次域包含一个根，就包含全部三个根，而实根说明它是实域。

::: check chk:cgal-cubics
1. 求$x^3 - 3x - 1$在$\mathbb{Q}$上的群。
2. 求$x^3 - 2$在$\mathbb{Q}(\sqrt{-3})$上的群。
3. 是否存在一个定义在$\mathbb{Q}$上的不可约三次多项式，具有$\Delta < 0$且其 Galois 群为$A_3$？
:::
