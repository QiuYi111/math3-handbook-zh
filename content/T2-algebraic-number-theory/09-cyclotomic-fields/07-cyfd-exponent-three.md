---
title: 指数 3
---

对于指数$3$，我们可以证明整个定理，包括两种情形。证明是在环$\mathbb{Z}[\omega]$中进行的无限递降，其中$\omega = \zeta_3$且$\lambda = 1 - \omega$。它也是其他指数第二种情形的范例。

## 环及其立方

环$\mathbb{Z}[\omega]$具有唯一分解性（@prop:cyfd-euclidean），它的单位是$\pm1, \pm\omega, \pm\omega^2$。由@lem:cyfd-lambda，元素$\lambda$是素元，其剩余域为$\mathbb{F}_3$，且$\lambda^2$是$3$乘以一个单位。对$x \neq 0$，设$v(x)$为$\lambda$在$x$中的指数。于是$v(3) = 2$且$v(9) = 4$，并且对每个整数$n \neq 0$，$v(n)$为偶数。

::: lemma lem:cyfd-cubes (模 9 的立方数)
若$\lambda \nmid x$在$\mathbb{Z}[\omega]$中，则$x^3 \equiv 1$或$x^3 \equiv -1 \pmod 9$。
:::

::: proof
剩余域有类$0, 1, -1$，所以$x \equiv \pm1 \pmod\lambda$。我们可以把$x$换成$-x$，所以设$x = 1 + \lambda t$。于是$x - \omega = \lambda(t + 1)$，且$x - \omega^2 = \lambda t + (1 - \omega)(1 + \omega) = \lambda(t - \omega^2)$，因为$1 + \omega = -\omega^2$。所以
$$ x^3 - 1 = (x - 1)(x - \omega)(x - \omega^2) = \lambda^3 \, t(t + 1)(t - \omega^2) . $$
模$\lambda$，后三个因子是$t$、$t + 1$和$t - 1$，其中一个是$0$。所以$\lambda^4$整除$x^3 - 1$。
:::

::: lean lem:cyfd-cubes
:::

::: lemma lem:cyfd-unit-three (模 3 的单位)
若$\mathbb{Z}[\omega]$的单位$u$模$3$同余于$1$或$-1$，则$u = 1$或$u = -1$。
:::

::: proof
我们有$\omega - 1 = -\lambda$和$\omega^2 - 1 = -\lambda(1 + \omega)$，两者的$v = 1$都是1。数$\omega + 1 = -\omega^2$和$\omega^2 + 1 = -\omega$是单位，它们都不能被$3$整除。$-\omega$和$-\omega^2$也是如此。
:::

::: lean lem:cyfd-unit-three
:::

## 定理

递降会改变方程。即使我们从$x^3 + y^3 = z^3$开始，下一个方程右边也会出现一个单位。因此我们对所有单位一起证明该定理。@fig:cyfd-descent显示了证明中重复的步骤。

::: theorem thm:cyfd-three (指数 3) {lean="none: this library has the statement only for integers, not for the Eisenstein integers"}
设$u$为$\mathbb{Z}[\omega]$的单位。则方程$x^3 + y^3 = uz^3$在$\mathbb{Z}[\omega]$中没有满足$xyz \neq 0$的解。特别地，不存在满足$x^3 + y^3 = z^3$且$xyz \neq 0$的整数$x, y, z$。
:::

::: proof
假设存在一个解，满足$xyz \neq 0$。若某个素元同时整除$x, y, z$中的两个数，则它的立方整除第三个数，并且它整除第三个数。我们用该素元分别除$x$、$y$、$z$。经过有限步后，这三个数两两互素。因此，$\lambda$至多整除其中之一个，共有三种情况。

*情形A：$\lambda \nmid xyz$。* 由@lem:cyfd-cubes可知，方程在模$9$下为$\pm1 \pm 1 \equiv \pm u$。左边是$0$或$\pm2$。若为$0$，则$9$整除一个单位，这是错误的。若为$\pm2$，则$9$整除$2 - u$或$2 + u$。这些数都不是$0$，它们的范数至多为$(2 + 1)^2 = 9$。但$\operatorname{N}(9) = 81$。因此情形A不可能成立。

*情形B：$\lambda \mid z$。* 我们证明存在另一个同类型的解$x_1^3 + y_1^3 = u_1z_1^3$，其三个数两两互素，$\lambda \nmid x_1y_1$，且$v(z_1) = v(z) - 1$。同时$\lambda \mid z_1$。这样我们就可以无限重复这一步，这是不可能的，因为正整数$v(z), v(z_1), \dots$不可能无限减小。

模 $9$，左边 $x^3 + y^3$是 $0$或 $\pm2$。它能被 $\lambda$整除，而 $2$不能。所以 $x^3 + y^3 \equiv 0 \pmod 9$，且 $3v(z) \geq 4$。所以 $v(z) \geq 2$。现在我们因式分解：
$$ (x + y)(x + \omega y)(x + \omega^2 y) = uz^3 . $$
三个因子中两两之差是单位乘以$\lambda y$，所以它有$v = 1$。三个因子的指数$v$之和为$3v(z) \geq 6$。因此其中一个因子能被$\lambda^2$整除，另外两个因子恰好有$v = 1$。若我们把$y$换成$\omega y$或$\omega^2 y$，则$y^3$不变。所以我们可以假设$\lambda^2$整除$x + y$，于是$v(x + y) = 3v(z) - 2$。

不是$\lambda$的相伴元、且整除两个因子的素数，也整除$\lambda y$和$\lambda x$，如@lem:cyfd-coprime所示。因此它整除$x$和$y$，这是错误的。所以这三个数
$$ \frac{x + y}{\lambda} , \quad \frac{x + \omega y}{\lambda} , \quad \frac{x + \omega^2 y}{\lambda} $$
两两互素，且它们的乘积是$u(z/\lambda)^3$。由唯一分解，它们每个都是一个单位乘以一个立方数。我们写
$$ x + y = \varepsilon_1\lambda a^3 , \quad x + \omega y = \varepsilon_2\lambda b^3 , \quad x + \omega^2 y = \varepsilon_3\lambda c^3 . $$ {#eq:cyfd-three-factors}
这里$a, b, c$两两互素，$\lambda \nmid bc$，且$3v(a) = 3v(z) - 3$，所以$v(a) = v(z) - 1 \geq 1$。由于$1 + \omega + \omega^2 = 0$，我们有
$$ (x + y) + \omega(x + \omega y) + \omega^2(x + \omega^2 y) = 0 . $$
我们代入@eq:cyfd-three-factors，并除以$\varepsilon_2\omega\lambda$。这样得到单位$\varepsilon$和$u_1$，使得
$$ b^3 + \varepsilon c^3 = u_1 a^3 . $$ {#eq:cyfd-descent}
右边能被$\lambda^3$整除，所以也能被$3$整除。由@lem:cyfd-cubes得$\pm1 \pm \varepsilon \equiv 0 \pmod 3$。因此$\varepsilon = \pm1$被@lem:cyfd-unit-three整除，并且$\varepsilon = \varepsilon^3$。新解为$x_1 = b$，$y_1 = \varepsilon c$，$z_1 = a$。

*情形C：$\lambda \mid x$或$\lambda \mid y$。* 方程关于$x$和$y$对称，所以设$\lambda \mid x$。则$\lambda \nmid yz$，且$uz^3 = x^3 + y^3 \equiv y^3 \pmod{\lambda^3}$。由@lem:cyfd-cubes得$\pm u \equiv \pm 1 \pmod 3$，所以$u = \pm1$且$u = u^3$。因此$(uz)^3 + (-y)^3 = x^3$。这是情形B中带单位$1$的一类解。所以情形C也不可能成立。
:::

::: figure fig:cyfd-descent {fig=t2-cyfd-descent width=0.95}
一步下降。三个因子关于$\lambda$的指数分别为$3v(z) - 2$、$1$和$1$。各部分的立方根$b$、$c$和$a$构成一个新的解，其中$\lambda$的指数减少了$1$。
:::

这一步利用了唯一分解性质两次，一次用于最大公因数，一次用于立方。它还利用了我们已知所有单位这一事实。

::: example ex:cyfd-three-sharp (几乎满足方程的解)
- 方程$1^3 + 2^3 = 9$有$v(9) = 4$。所以$x^3 + y^3$能被$\lambda^4$整除，但$4$不是$3$的倍数。如证明中所示，数$1 + 2 = 3$、$1 + 2\omega$和$1 + 2\omega^2$的指数分别为$2$、$1$、$1$。
- 对于一个不是单位的整数$u$，可能存在解。例如$1^3 + 1^3 = 2 \cdot 1^3$，和$17^3 + 37^3 = 6 \cdot 21^3$。
- 在$xyz = 0$中，有诸如$x = -y$、$z = 0$这样的解。在$\mathbb{Z}[\omega]$中也有$1^3 + (-\omega)^3 = 0$。
:::

该定理指出，曲线$x^3 + y^3 = 1$上只有有理点$(1, 0)$和$(0, 1)$。第9节计算了同一曲线在有限域上的点，在那里它有很多点。

::: check chk:cyfd-exponent-three
1. 计算$v(x + y)$、$v(x + \omega y)$和$v(x + \omega^2 y)$在$x = 1$、$y = 8$时的值。
2. 如果只需方程$x^3 + y^3 = z^3$，为什么定理必须允许单位$u$？
3. 证明$x^3 + y^3 = 3z^3$在$\mathbb{Z}[\omega]$中没有满足$\lambda \nmid xyz$的解。
:::
