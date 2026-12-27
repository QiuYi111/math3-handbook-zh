---
title: 子空间、商空间与对偶
---

新的自反空间可由旧的空间构造而来。本节说明：自反性传递到闭子空间、同构空间、对偶空间以及商空间。另一方面，若一个空间包含$c_0$或$\ell^1$的一个副本，则该空间不是自反的。

::: theorem thm:refl-subspace (闭子空间)
设$X$为一个自反空间，设$M$是$X$的一个闭子空间。则$M$为自反空间。
:::

::: lean thm:refl-subspace
:::

@exr:refl-subspace用@thm:hahn-norming证明了该定理。

## 同构空间

::: proposition prop:refl-isomorphic (同构空间)
设$X$为自反空间，设$T \colon X \to Y$为赋范空间的同构（@def:bsp-isomorphism）。则$Y$为自反空间。
:::

::: proof
设$J_X$和$J_Y$为典范嵌入，设$\Psi \in Y^{**}$。对$f \in X^*$，泛函$f \circ T^{-1}$在$Y$上有界。因此$\Phi(f) = \Psi(f \circ T^{-1})$定义了一个$\Phi \in X^{**}$，且对某个$x \in X$有$\Phi = J_X x$。对$g \in Y^*$我们得到
$$ \Psi(g) = \Psi \big( (g \circ T) \circ T^{-1} \big) = \Phi(g \circ T) = g(T x) . $$
所以 $\Psi = J_Y (T x)$。
:::

::: lean prop:refl-isomorphic
:::

所以，自反性不依赖于等价范数的选择。空间$c_0$和$\ell^1$不与任何自反空间同构，也不存在使它们自反的等价范数。@exr:refl-strict-not-enough为$c_0$提供了一个等价的严格凸范数。该空间仍是非自反的，因此米尔曼–佩蒂斯定理需要一致凸性。

由@thm:refl-subspace可知，一个巴拿赫空间若含有与$c_0$或$\ell^1$同构的闭子空间，则它不是自反的。例如，设$v_k$是$[0, 1]$上的连续函数，它在中点$[\frac1{k+1}, \frac1k]$处取值$1$，在此区间外为$0$，并且在两半上都是线性的。映射$x \mapsto \sum_k x_k v_k$从$c_0$到$C[0, 1]$保持范数，因为各$v_k$的支撑只在端点相交，而在端点处每个$v_k$都为$0$。所以$C[0, 1]$包含$c_0$的一个等距副本，这再次证明了$C[0, 1]$不是自反的。

## 导数在$L^p$中的函数

上述两个结果给出了不是$L^p$空间的自反空间。在下一个例子中，@eq:refl-sobolev-iso同时控制一个函数及其导数的范数。

::: example ex:refl-sobolev (导数在$L^p$中的函数)
设$1 \le p < \infty$，设$W^{1,p}$为在$[0, 1]$上绝对连续且满足$f' \in L^p[0, 1]$的函数$f$构成的空间，其范数为$\lVert f \rVert_p + \lVert f' \rVert_p$。我们证明$W^{1,p}$在$1 < p < \infty$下是自反的，在$p = 1$下不是自反的。

设$T f$是$[0, 2]$上的函数，它在$[0, 1]$上等于$f$，在$(1, 2]$上等于$f'(t - 1)$。则$\lVert T f \rVert_p^p = \lVert f \rVert_p^p + \lVert f' \rVert_p^p$。由$a + b \le 2^{1 - 1/p} (a^p + b^p)^{1/p}$（$a, b \ge 0$），
$$ 2^{1/p - 1} \big( \lVert f \rVert_p + \lVert f' \rVert_p \big) \le \lVert T f \rVert_p \le \lVert f \rVert_p + \lVert f' \rVert_p . $$ {#eq:refl-sobolev-iso}
所以$T$是$W^{1,p}$到它在$L^p[0, 2]$中的像的同构。

该像是闭的。设$T f_n \to h$在$L^p[0, 2]$中，并设$g(t) = h(t + 1)$对$t \in [0, 1]$成立。则由 Hölder 不等式可得$f_n \to h$和$f_n' \to g$属于$L^p[0, 1]$，从而$L^1[0, 1]$。由@thm:ldiff-ftc得$f_n(x) = f_n(0) + \int_0^x f_n'$。我们在$x \in [0, 1]$上积分，得知数列$f_n(0)$收敛于某个$c$。因此$f_n$一致收敛于$f(x) = c + \int_0^x g$，而后者绝对连续且满足$f' = g$。于是$h = T f$几乎处处成立。

对于$1 < p < \infty$，空间$L^p[0, 2]$是自反的（@prop:refl-ellp）。由@thm:refl-subspace可知，$T$的像是自反的，且由@prop:refl-isomorphic可知，$W^{1,p}$也是自反的。

对于$p = 1$令$(V g)(x) = \int_0^x g$。则$V$将$L^1[0, 1]$映射到$W^{1,1}$，满足$(V g)' = g$和$\lVert V g \rVert_1 \le \lVert g \rVert_1$。所以$\lVert g \rVert_1 \le \lVert V g \rVert \le 2 \lVert g \rVert_1$，且$V$的像是完备的，因而是闭的。若$W^{1,1}$是自反的，则此像也是自反的，因而$L^1[0, 1]$也是自反的，与@thm:refl-not-reflexive矛盾。
:::

## 对偶

::: theorem thm:refl-dual-reflexive (一个空间及其对偶)
设$X$为巴拿赫空间。则$X$是自反空间当且仅当$X^*$是自反空间。
:::

::: proof
设$X$为自反的，且设$\xi \in X^{***}$。则$f = \xi \circ J$是$X$上的有界泛函。每个$\Phi \in X^{**}$都等于某个$x$的$J x$。
$$ \xi(\Phi) = \xi(J x) = f(x) = (J x)(f) = \Phi(f) . $$
因此$\xi$是$f$在$X^*$的典范嵌入下的像，且$X^*$是自反的。

反过来，设$X^*$是自反的，并假设$J(X) \ne X^{**}$。子空间$J(X)$是闭的，因为$X$是完备的。由@prop:hahn-distance可知，存在一个$\xi \in X^{***}$，它在$J(X)$上满足$\xi = 0$，且满足$\xi \ne 0$。由于$X^*$是自反的，对某个$f \in X^*$及所有$\Phi \in X^{**}$有$\xi(\Phi) = \Phi(f)$。对每个$x \in X$，有$0 = \xi(J x) = f(x)$。因此$f = 0$且$\xi = 0$，矛盾。
:::

::: lean thm:refl-dual-reflexive
:::

$\ell^1$的对偶是$\ell^\infty$，而$\ell^1$不是自反的。由定理和@prop:refl-isomorphic可知，$\ell^\infty$不是自反的。同样地，$L^\infty[0, 1]$与$L^1[0, 1]^*$在@thm:refl-l1-dual的意义下是等距的，因而也不是自反的。这完成了引言中空间列表的讨论。对于$\ell^\infty$，还有另一个证明：它包含$c_0$作为闭子空间。

## 商空间

::: corollary cor:refl-quotient (商空间)
设$X$为自反空间，设$M$为闭子空间，则$X/M$为自反空间。
:::

::: proof
设$\pi \colon X \to X/M$为商映射。对于$g \in (X/M)^*$，函数$g \circ \pi$属于反归集$M^0$，且$\lVert g \circ \pi \rVert \le \lVert g \rVert$，因为$\lVert \pi x \rVert \le \lVert x \rVert$。若$\lVert \pi x \rVert < 1$，则$\lVert x - m \rVert < 1$对某个$m \in M$成立，且$|g(\pi x)| = |(g \circ \pi)(x - m)| \le \lVert g \circ \pi \rVert$。因此$\lVert g \rVert = \lVert g \circ \pi \rVert$。每一个$f \in M^0$都是$g \circ \pi$关于$g(\pi x) = f(x)$的，且$g$受到相同的估计限制。所以$g \mapsto g \circ \pi$是$(X/M)^*$到$M^0$的等距同构。

零化子$M^0$是$X^*$的一个闭子空间。对偶$X^*$由@thm:refl-dual-reflexive可知是自反的，因此$M^0$由@thm:refl-subspace可知是自反的。由@prop:refl-isomorphic可知，$(X/M)^*$是自反的。空间$X/M$是完备的（@thm:bsp-quotient-banach），所以$X/M$由@thm:refl-dual-reflexive可知是自反的。
:::

::: lean cor:refl-quotient
:::

::: check chk:refl-properties
1. 收敛序列的空间$c$是自反的吗？使用一个闭子空间。
2. 设$X = \ell^2 \times \ell^1$，其范数为$\lVert x \rVert_2 + \lVert y \rVert_1$。$X$是自反空间吗？
3. 设$X$是自反的，设$T \colon X \to Y$是到巴拿赫空间$Y$的有界线性满射。证明$Y$是自反的。使用有界逆算子定理（@thm:omap-bounded-inverse）。
:::
