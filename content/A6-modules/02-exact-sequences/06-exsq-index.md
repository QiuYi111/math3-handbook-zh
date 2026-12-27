---
title: 映射的指数
---

## 计数核与余核

对于有限维空间之间的线性映射$f: V \to W$，有$\dim \ker f - \dim \operatorname{coker} f = \dim V - \dim W$(A2，@cor:quo-alternating-sum)。对于阿贝尔群的同态，维数没有意义。但当核和余核有限时，它们的阶有意义，它们的商起到左端的作用。

::: definition def:exsq-index (映射的指数)
设$f: M \to N$是模的同态，其核与余核都有限。映射$f$的**指数**是有理数
$$ i(f) = \frac{|\operatorname{coker} f|}{|\ker f|}. $$ {#eq:exsq-index}
:::

::: lean def:exsq-index
:::

::: example ex:exsq-index-n (乘以 n)
设$n \neq 0$，并设$f: \mathbb{Z} \to \mathbb{Z}$为$f(x) = nx$。则$\ker f = 0$且$\operatorname{coker} f = \mathbb{Z}/n$，所以$i(f) = |n|$。在$\mathbb{Z}/6$上，乘以$2$的核为$\{0, 3\}$，像为$\{0, 2, 4\}$，所以其余核为$\mathbb{Z}/2$，指数为$2/2 = 1$。@fig:exsq-index画出了这两个映射。
:::

::: figure fig:exsq-index {fig=a6-exsq-index width=0.9}
左：在$\mathbb{Z}$上乘以$3$，核为$0$，余核为$\mathbb{Z}/3$，所以指数为$3$。右：在$\mathbb{Z}/6$上乘以$2$，核为$\{0, 3\}$，像为$\{0, 2, 4\}$，所以余核为$\mathbb{Z}/2$，指数为$1$。
:::

## 正合序列中的阶

::: lemma lem:exsq-alternating-product (阶的交错积) {lean="none: this library has only the case of a short exact sequence"}
设$0 \to A_1 \to A_2 \to \cdots \to A_k \to 0$是有限模的正合序列。则
$$ |A_1| \, |A_2|^{-1} \, |A_3| \cdots |A_k|^{(-1)^{k+1}} = 1. $$ {#eq:exsq-alternating-product}
:::

::: proof
对一个短正合序列$0 \to A \to B \to C \to 0$，模$C$同构于$B / A$，所以由拉格朗日定理，$|B| = |A| \, |C|$，结论成立。对较长的序列，设$K_j$是$A_{j-1} \to A_j$的像，即$A_j \to A_{j+1}$的核，且$K_1 = 0$、$K_{k+1} = 0$。序列$0 \to K_j \to A_j \to K_{j+1} \to 0$都是正合的，所以$|A_j| = |K_j| \, |K_{j+1}|$。在交错积中，每个$|K_j|$(其中$2 \le j \le k$)以指数$1$出现一次，以指数$-1$出现一次，所以积为$|K_1|^{\pm 1} |K_{k+1}|^{\pm 1} = 1$。
:::

同样的证明，把阶的乘积换成维数的和，就得到 A2 的@cor:quo-alternating-sum。

## 复合映射的指数

::: theorem thm:exsq-index-product (指数是乘法的) {lean="none: the proof needs the six-term sequence of kernels and cokernels of a composite, a long argument that is not in Lean yet"}
设$f: L \to M$和$g: M \to N$是模的同态，其核与余核都有限。则$gf$的核与余核都有限，且$i(gf) = i(g) \, i(f)$。
:::

::: proof
我们构造一个正合序列
$$ 0 \to \ker f \to \ker gf \to \ker g \to \operatorname{coker} f \to \operatorname{coker} gf \to \operatorname{coker} g \to 0 $$ {#eq:exsq-six-term}
利用蛇引理。取行$0 \to L \to L \oplus M \to M \to 0$和$0 \to M \to M \oplus N \to N \to 0$，其中第一个映射是$x \mapsto (x, 0)$，第二个映射是$(x, y) \mapsto y$。竖直映射左边是$f$，右边是$g$，中间是
$$ \beta: L \oplus M \to M \oplus N, \qquad \beta(x, y) = (f(x) + y, \; g(y)). $$
两个方块都交换：$\beta(x, 0) = (f(x), 0)$，且$\beta(x, y)$的第二个坐标是$g(y)$。各行都是正合的，所以由@thm:exsq-snake得到正合序列
$$ 0 \to \ker f \to \ker \beta \to \ker g \to \operatorname{coker} f \to \operatorname{coker} \beta \to \operatorname{coker} g \to 0. $$
左边的$0$存在，是因为$L \to L \oplus M$是单射；右边的$0$存在，是因为$M \oplus N \to N$是满射。

现在我们确认中间项。如果$\beta(x, y) = 0$，则$y = -f(x)$且$g(f(x)) = 0$。所以$x \mapsto (x, -f(x))$是同构$\ker gf \to \ker \beta$。对于上核，令$\psi: M \oplus N \to N$为$\psi(y, z) = z - g(y)$。它是满射，且$\psi(\beta(x, y)) = g(y) - gf(x) - g(y) = -gf(x)$，所以$\psi$把$\operatorname{im} \beta$映入$\operatorname{im} gf$，并诱导出满射$\operatorname{coker} \beta \to \operatorname{coker} gf$。它还是单射：如果$z - g(y) = gf(x)$，则$(y, z) = \beta(-x, y + f(x))$。所以$\operatorname{coker} \beta \cong \operatorname{coker} gf$，从而@eq:exsq-six-term是正合的。

在@eq:exsq-six-term中，模$\ker gf$夹在有限模$\ker f$和$\ker g$之间，所以它是有限的，$\operatorname{coker} gf$也是有限的。由@lem:exsq-alternating-product，
$$ |\ker f| \, |\ker g| \, |\operatorname{coker} gf| = |\ker gf| \, |\operatorname{coker} f| \, |\operatorname{coker} g|. $$
两边同时除以$|\ker f| \, |\ker g| \, |\ker gf|$，得到$i(gf) = i(f) \, i(g)$。
:::

`TestIndex`中的测试`examples/A6/exact`用一个复合映射检验这条定理。取$h: \mathbb{Z}/2 \to \mathbb{Z}/4$和$h(x) = 2x$，索引为$2$；再取约化$g: \mathbb{Z}/4 \to \mathbb{Z}/2$，索引为$1/2$。则$gh = 0$在$\mathbb{Z}/2$上，核与上核的阶都是$2$，并且$i(gh) = 1 = 2 \cdot \tfrac12$。

## 有限模的映射

::: proposition prop:exsq-index-endomorphism (有限模的索引)
设$f: M \to N$是有限模之间的同态。则$i(f) = |N| / |M|$。特别地，有限模的每个自同态的指数都是$1$。
:::

::: proof
序列$0 \to \ker f \to M \xrightarrow{f} N \to \operatorname{coker} f \to 0$是正合的。由@lem:exsq-alternating-product得$|\ker f| \, |N| = |M| \, |\operatorname{coker} f|$。
:::

::: lean prop:exsq-index-endomorphism
:::

这是$\dim \ker f - \dim \operatorname{coker} f = \dim V - \dim W$的类比。索引只看映射的起点和终点，不看映射本身。无限模之间的映射可以有任意索引：从$\mathbb{Z}$到它自身的$n$映射，其索引为$|n|$。对方阵整数矩阵$A$，只要$\det A \neq 0$，@exr:exsq-index-det表明$i(A) = |\det A|$在$\mathbb{Z}^n$上成立，然后@thm:exsq-index-product又给出$|\det AB| = |\det A| \, |\det B|$。

::: check chk:exsq-index
1. 求乘以$4$在$\mathbb{Z}/6$上的指数，以及映射$\mathbb{Z}/3 \to \mathbb{Z}/6$（$x \mapsto 2x$）的指数。
2. 求$f: \mathbb{Z}^2 \to \mathbb{Z}$（$f(x, y) = 2x + 4y$）的索引。它是否有定义？
3. 设$f: \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}/2$为$f(x) = (3x, x \bmod 2)$。求$\ker f$、$\operatorname{coker} f$和$i(f)$。
:::
