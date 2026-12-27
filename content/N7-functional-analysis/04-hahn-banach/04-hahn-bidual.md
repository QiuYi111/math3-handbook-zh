---
title: 双对偶
---

对偶空间$X^*$是巴拿赫空间（@prop:bop-dual-complete），所以它本身也有对偶。通过取值，$X$中的每个向量都给出$X^*$上的一个泛函。A2对全部线性泛函组成的对偶空间讨论过这个取值映射，它把空间映到双对偶（@def:dual-evaluation-map）。对于赋范空间，我们使用有界泛函。

::: definition def:hahn-bidual (双对偶与自然嵌入)
设$X$为赋范空间。$X$的**双对偶**是其对偶$X^{**} = (X^*)^*$的对偶。$X$到$X^{**}$的**自然嵌入**是映射$J \colon X \to X^{**}$，定义为
$$ (J x)(f) = f(x) \qquad \text{for } f \in X^* . $$
:::

::: lean def:hahn-bidual
:::

## 嵌入保持范数

::: proposition prop:hahn-bidual-isometry (自然嵌入是等距映射)
设$X$为赋范空间。映射$J$是线性的，且对每个$x \in X$都有$\lVert J x \rVert = \lVert x \rVert$。所以$J$是单射，并且是$X$到$X^{**}$的子空间$J(X)$上的等距同构。若$X$是巴拿赫空间，则$J(X)$在$X^{**}$中是闭的。
:::

::: proof
对于固定的$x$，映射$f \mapsto f(x)$在$X^*$上是线性的，且$|f(x)| \le \lVert f \rVert \lVert x \rVert$。所以$J x \in X^{**}$，且$\lVert J x \rVert \le \lVert x \rVert$。映射$J$是线性的，因为每个$f$都是线性的。由@cor:hahn-separates-points，
$$ \lVert x \rVert = \max \{ |f(x)| : \lVert f \rVert \le 1 \} = \lVert J x \rVert . $$
若$X$完备，则$J(X)$也完备，因为$J$保持距离。度量空间的完备子空间是闭集。
:::

::: lean prop:hahn-bidual-isometry
:::

## 嵌入是满射吗？

在线性代数中，取值映射$V \to V^{**}$是满射，当且仅当$V$是有限维的（@prop:dual-double-dual-infinite）。赋范空间的自然嵌入则不同，因为$X^*$中只有有界泛函。对每个有限维空间，它都是满射；对某些无限维空间，它也是满射。

设 $1 < p < \infty$，且 $1/p + 1/q = 1$。由 @thm:bop-dual-ellp 知，$\ell^p$ 上的每个线性泛函 $\varphi_b(x) = \sum_k b_k x_k$ 都恰好对应一个 $b \in \ell^q$，且 $\lVert \varphi_b \rVert = \lVert b \rVert_q$。设 $\Phi \in (\ell^p)^{**}$。则 $b \mapsto \Phi(\varphi_b)$ 是 $\ell^q$ 上的有界线性泛函。对同一定理交换 $p$ 与 $q$，存在一个 $a \in \ell^p$，使得对所有 $b \in \ell^q$ 都有 $\Phi(\varphi_b) = \sum_k a_k b_k$。右边是 $\varphi_b(a) = (J a)(\varphi_b)$。所以 $\Phi = J a$，且 $J$ 对 $\ell^p$ 是满射。

::: example ex:hahn-bidual-c0 ($c_0$ 的二共轭空间)
由第三章，$c_0^* = \ell^1$ 至 $a \mapsto \varphi_a$，以及 $(\ell^1)^* = \ell^\infty$（@thm:bop-dual-ell1）。因此，每个 $\Phi \in c_0^{**}$ 都由一个 $b \in \ell^\infty$ 给出，且 $\Phi(\varphi_a) = \sum_k a_k b_k$、$b_k = \Phi(\varphi_{e_k})$。对 $x \in c_0$，线性泛函 $J x$ 满足 $(J x)(\varphi_{e_k}) = x_k$，所以它由 $b = x$ 给出。因此，$J(c_0)$ 是 $\ell^\infty = c_0^{**}$ 的子空间 $c_0$，它是一个真闭子空间。例如，$\Phi(\varphi_a) = \sum_k a_k$ 由 $b = \mathbf{1}$ 给出，但它不是任何 $x \in c_0$ 的 $J x$。
:::

若赋范空间上的 $J$ 是满射，则称它为自反空间。第六章研究自反空间。当 $1 < p < \infty$ 时，空间 $\ell^p$ 是自反的；而 @ex:hahn-bidual-c0 表明 $c_0$ 不是自反的。

## 完备化

第一章指出，每个赋范空间都有一个完备化（@thm:bsp-completion），并将其由柯西序列的构造留给了@exr:bsp-completion-proof。二共轭空间提供了一种更简洁的完备化构造方法。

设$X$为赋范空间。二共轭空间$X^{**}$是$X^*$的对偶空间，因此由@prop:bop-dual-complete可知它是巴拿赫空间。设$\widehat{X}$为$J(X)$在$X^{**}$中的闭包。则$\widehat{X}$是巴拿赫空间的一个闭子空间，因此也是巴拿赫空间。映射$J \colon X \to \widehat{X}$保持范数，由@prop:hahn-bidual-isometry可知。$J(X)$在$\widehat{X}$中稠密，这是由其定义可知。所以$(\widehat{X}, J)$是$X$在@thm:bsp-completion意义下的完备化。该定理的唯一性部分表明，它与通过柯西序列构造的完备化在等距同构意义下是相同的。

例如，设 $X = c_{00}$，并赋予上确界范数。由 @sec:bop-dual 知，其对偶空间是 $\ell^1$，故 $X^{**} = \ell^\infty$。如同 @ex:hahn-bidual-c0，$J(c_{00})$ 是 $\ell^\infty$ 中的 $c_{00}$。它在 $\ell^\infty$ 中的闭包是 $c_0$，即 $c_{00}$ 的完备化。

::: check chk:hahn-bidual
1. 设 $X = \mathbb{R}^2$，赋予范数 $\lVert \cdot \rVert_1$。通过配对 $\langle a, x \rangle$，将 $X^*$ 与 $\mathbb{R}^2$（赋予范数 $\lVert \cdot \rVert_\infty$）等同起来，并将 $X^{**}$ 与 $\mathbb{R}^2$（赋予范数 $\lVert \cdot \rVert_1$）等同起来。在这些坐标下，$J$ 是什么？
2. 在 @ex:hahn-bidual-c0 中，哪个 $\Phi \in c_0^{**}$ 由 $b_k = k/(k + 1)$ 给出？证明对于任何 $x \in c_0$，它都不是 $J x$。
3. 证明$J(X)$在$X^{**}$中是闭集，当且仅当$X$是完备的。
:::
