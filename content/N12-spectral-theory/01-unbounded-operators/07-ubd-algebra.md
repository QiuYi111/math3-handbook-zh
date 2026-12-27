---
title: 逆与和
---

$\mathcal{H}$上的有界算子构成一个代数。无界算子则不然：和与积由@eq:ubd-sum-product定义在定义域的交集与逆像上，而这些集合可能很小。本节汇集仍然成立的性质。

## 逆

::: proposition prop:ubd-closed-inverse (闭算子的逆)
设$A$为闭算子且是一对一的。则$A^{-1}$为闭算子。此外，若$\operatorname{ran} A = \mathcal{H}$，则$A^{-1}$有界。
:::

证明是 @exr:ubd-closed-inverse。反之，若一个算子在$\mathcal{H}$上具有有界的逆，则该算子是闭算子。由@eq:ubd-volterra-resolvent可知，$A_0$是紧Volterra算子$f \mapsto \int_0^x f$的逆。

## 和

::: proposition prop:ubd-closed-sum (闭算子加上一个有界算子)
设$A$为闭算子，设$T$是作用在$\mathcal{H}$上的有界算子。则$A + T$，其定义域为$D(A)$，是闭算子。若$A$是可闭的，则$A + T$也是可闭的，其闭包为$\overline{A} + T$。
:::

证明是 @exr:ubd-closed-sum。$A$ 和 $A + T$ 在 $D(A)$ 上的图范数等价，这是关键所在。

两个无界闭算子之和不一定闭，甚至可能不可闭（@exr:ubd-sum-not-closable）。问题在于$D(A) \cap D(B)$可以很小；也可以$\lVert A x + B x \rVert$很小，而$\lVert A x \rVert$和$\lVert B x \rVert$很大。

## 乘积

乘积的性质比和更差，而且顺序很重要。

::: example ex:ubd-product-closed
设$A$在$\mathcal{H}$上闭合且$T$有界。乘积$A T$，带有$D(A T) = \{ x : T x \in D(A) \}$，是闭合的。设$x_n \in D(A T)$带有$x_n \to x$和$A T x_n \to y$。则$T x_n \to T x$，且$A$闭合，因此$T x \in D(A)$和$A T x = y$。
:::

::: example ex:ubd-product-not-closed
另一种顺序的乘积不一定是闭的。设$T = 0$。则$T A$是$D(A)$上的零算子；当$D(A) \ne \mathcal{H}$时，它不是闭的。而$T A$甚至不一定可闭。在$L^2(\mathbb{R})$上设$A = M_x$，设$e(x) = 1/(1 + |x|)$，固定$h \ne 0$，并设$T f = \langle e, f \rangle h$。则$T A f = \big( \int e(x) \, x f(x) \, dx \big) h$，是泛函乘以$h$。该泛函在$D(M_x)$上无界，因为$x e(x)$不在$L^2$中，所以$T A$不可闭，正如@ex:ubd-not-closable之后所示。
:::

定义域可能坍缩。若$B$是一一的，且其值域与$D(A)$仅在$0$处相交，则$D(A B) = \{ 0 \}$，即使$A$和$B$是稠定的。@exr:ubd-square-domain构造了一个稠定的$A$，满足$D(A^2) = \{ 0 \}$。冯·诺依曼的一个更深刻的例子（@exr:ubd-von-neumann）给出一个闭的稠定算子$T$，满足$D(T) \cap D(T^*) = \{ 0 \}$，其中$T^*$是第2章的伴随算子。

::: remark rem:ubd-algebra-rules
剩下的规则如下。加法与乘法满足结合律：$(A + B) + C = A + (B + C)$和$(A B) C = A (B C)$，两边定义域相同。加法满足交换律。分配律只以$A (B + C) \supset A B + A C$和$(B + C) A = B A + C A$的形式成立。对于$\mathcal{H}$上的有界$T$和$z \in \mathbb{C}$，算子$A + T$、$A + z$和$z A$的定义域为$D(A)$。
:::

::: pitfall
不要约去。$A A^{-1} = I$只在$\operatorname{ran} A$上成立，而$A - A$是$D(A)$上的零算子，不是$\mathcal{H}$上的。恒等式$R(z) (z - A) = I$只在$D(A)$上成立，而$(z - A) R(z) = I$在整个$\mathcal{H}$上成立。
:::

::: check chk:ubd-algebra
1. 设$A$为闭算子。证明$A + 3i$是闭算子，且不使用@prop:ubd-closed-sum。
2. $A_{max}$和$A_{per}$是单射吗？
3. 求当$T = 0$时$D(A_0 T)$和$A_0 T$。
:::
