---
title: 伴随矩阵
---

对于有界算子$T$在$\mathcal{H}$上的伴随算子，满足$\langle T^* y, x \rangle = \langle y, T x \rangle$对所有$x, y$（@def:sptr-hilbert-adjoint）。对于定义域为某集合的算子，我们保持该公式，并询问它在哪些$y$下有意义。

::: definition def:sadj-adjoint (闭包算子的伴随算子)
设$A$是$\mathcal{H}$中的一个算子，其定义域$D(A)$是稠密的。设$D(A^*)$是$y \in \mathcal{H}$的集合，其中存在一个$z \in \mathcal{H}$。
$$ \langle y, A x \rangle = \langle z, x \rangle \quad \text{for all } x \in D(A) , $$ {#eq:sadj-adjoint}
并将$A^* y = z$放入。算子$A^*$，其定义域为$D(A^*)$，是**稠定义算子**$A$的伴随算子，或是$A$的伴随算子。
:::

向量$z$是唯一的，因为一个与密集集$D(A)$正交的向量是$0$。这就是要求$D(A)$为密集集的原因。唯一性使$A^*$成为一个线性算子。根据雷兹和弗雷歇定理（@thm:hilb-riesz-frechet），$y \in D(A^*)$当且仅当$|\langle y, A x \rangle| \le C \lVert x \rVert$对某个$C$和所有$x \in D(A)$成立。若$A$有界且$D(A) = \mathcal{H}$，定义给出了@def:sptr-hilbert-adjoint的伴随算子，其满足$D(A^*) = \mathcal{H}$。

有两个规则直接从@eq:sadj-adjoint推出。如果$A \subset B$且$D(A)$是稠密的，则有$B^* \subset A^*$：更大的算子在@eq:sadj-adjoint中给出更多条件，因此满足这些条件的$y$更少。并且$(\lambda A)^* = \bar\lambda A^*$适用于$\lambda \ne 0$。

::: example ex:sadj-multiplication-adjoint (乘法算子)
设$(X, \mu)$为一个$\sigma$-有限测度空间，$g$是定义在$X$上的可测函数。设$M_g f = g f$在$D(M_g) = \{ f \in L^2(\mu) : g f \in L^2(\mu) \}$上，且由@prop:ubd-multiplication-dense可知其稠密。则$M_g^* = M_{\bar g}$，定义域相同。包含关系$M_{\bar g} \subset M_g^*$是恒等映射$\int \overline{\bar g h} \, f \, d\mu = \int \bar h \, g f \, d\mu$；另一包含关系是@exr:sadj-multiplication-adjoint。特别地，当$g$为实数时，$M_g^* = M_g$成立。
:::

## 弱导数

对于微分算子，我们需要一个关于函数的事实：该函数与所有$m$阶导数的测试函数的积分消失。

::: lemma lem:sadj-weak-derivative (导数为零的函数)
设$(a, b)$为有界区间，$m \in \{1, 2\}$，且$g \in L^2(a, b)$在$\int_a^b \bar g \, \varphi^{(m)} \, dx = 0$上对所有$\varphi \in C_c^\infty(a, b)$成立。则$g$几乎处处等于次数小于$m$的多项式。
:::

::: proof
固定 $\psi_0 \in C_c^\infty(a, b)$ 与 $\int \psi_0 = 1$。对于 $\chi \in C_c^\infty(a, b)$，函数 $\chi - (\int \chi) \psi_0$ 的积分为 $0$，因此对于 $\varphi(x) = \int_a^x (\chi - (\int \chi) \psi_0)$，它是 $\varphi'$，它位于 $C_c^\infty(a, b)$ 中。对于 $m = 1$，关于此 $\varphi$ 的假设给出 $\int (\bar g - k) \chi = 0$ 以及 $k = \int \bar g \, \psi_0$。由于 $C_c^\infty(a, b)$ 在 $L^2(a, b)$ 中稠密，$\bar g = k$ 几乎处处成立。对于 $m = 2$，关于同一 $\varphi$ 的假设给出 $\int \bar g \, \chi' = c \int \chi$ 以及 $c = \int \bar g \, \psi_0'$。由于 $\int x \chi' = - \int \chi$，函数 $\bar g + c x$ 满足带有 $m = 1$ 的假设，所以它是常数。
:::

::: example ex:sadj-momentum-adjoint (最小动量的伴随量)
设$A_c = -i \frac{d}{dx}$在$C_c^\infty(0, 1)$上，如@sec:sadj-opening所示。我们证明$A_c^* = A_{\max}$，算子$-i \frac{d}{dx}$在$H^1(0, 1)$上。

$H^1(0, 1)$中的函数是绝对连续的，因此对它们成立分部积分。若$v \in H^1(0, 1)$和$u \in C_c^\infty(0, 1)$，则边界项消失且$\langle v, A_c u \rangle = \langle -i v', u \rangle$。所以$A_{\max} \subset A_c^*$。

反过来，设 $v \in D(A_c^*)$、$w = A_c^* v$ 和 $W(x) = \int_0^x w$。对于 $\varphi \in C_c^\infty(0, 1)$，分部积分得到 $\int \bar w \varphi = - \int \bar W \varphi'$，而 @eq:sadj-adjoint 表明 $\int \bar w \varphi = -i \int \bar v \varphi'$。相减得，$\int \overline{(i v + W)} \, \varphi' = 0$ 对所有 $\varphi$ 成立。由 @lem:sadj-weak-derivative 与 $m = 1$，可知 $i v + W = c$ 为常数，因此 $v = i W - i c$ 属于 $H^1(0, 1)$ 和 $v' = i w$，即 $w = -i v'$。
:::

## 伴随函数的图像

回想第一章中图$\Gamma(A)$所在的希尔伯特空间$\mathcal{H} \oplus \mathcal{H}$。设$J(x, y) = (-y, x)$。则$J$是酉算子，且$J^2 = -1$。

::: proposition prop:sadj-adjoint-graph (伴随算子的图像)
设$D(A)$稠密。则$\Gamma(A^*) = (J \Gamma(A))^\perp$。特别地，$A^*$是闭的。
:::

证明是@exr:sadj-adjoint-graph：条件$(y, z) \perp J(x, A x) = (-A x, x)$就是条件$\langle y, A x \rangle = \langle z, x \rangle$，即@eq:sadj-adjoint。正交补是闭的，所以$A^*$是闭的。@fig:sadj-graph展示了$\mathcal{H} = \mathbb{R}$的情形。

::: figure fig:sadj-graph {fig=n12-sadj-graph width=0.85}
左图：$\mathbb{R} \oplus \mathbb{R}$中$A x = \frac{1}{2} x$的图像，它在$J$下的像（即把图像旋转一个直角得到的图形），以及该像的正交补，也就是$A^*$的图像。这里$A^* = A$。右图：如果一个图像的闭包含有满足$z \ne 0$的向量$(0, z)$，那么这个闭包不是某个算子的图像。
:::

::: theorem thm:sadj-closable (可闭性与伴随算子)
设$A$稠密定义。

1. $A$可闭当且仅当$D(A^*)$稠密。
2. 如果$A$可闭，则$\bar A = A^{**}$，且$(\bar A)^* = A^*$。
:::

::: proof
由于$J$是酉算子，它把正交补映射为正交补，而$J^{-1} = -J$把子空间映到它的$J$上。由@prop:sadj-adjoint-graph得$\Gamma(A^*) = J (\Gamma(A)^\perp)$，所以$\Gamma(A)^\perp = J \Gamma(A^*)$；再由@thm:hilb-decomposition。
$$ \overline{\Gamma(A)} = \Gamma(A)^{\perp\perp} = (J \Gamma(A^*))^\perp . $$ {#eq:sadj-graph-closure}
假设$D(A^*)$稠密。那么@prop:sadj-adjoint-graph适用于$A^*$，且@eq:sadj-graph-closure的右边是$\Gamma(A^{**})$。因此图像的闭包是某个算子的图像，$A$可闭，且$\bar A = A^{**}$。

假设$D(A^*)$不稠密，取$z \ne 0$与$D(A^*)$正交。对$y \in D(A^*)$，有$\langle (0, z), (-A^* y, y) \rangle = \langle z, y \rangle = 0$，所以$(0, z) \in (J \Gamma(A^*))^\perp = \overline{\Gamma(A)}$。含有满足$z \ne 0$的$(0, z)$的闭子空间不是图像，因此$A$不可闭（@prop:ubd-closable-criterion）。

最后，一个集合与它的闭包有相同的正交补，且$J \overline{\Gamma(A)} = \overline{J \Gamma(A)}$。所以$\Gamma((\bar A)^*) = (J \Gamma(\bar A))^\perp = (J \Gamma(A))^\perp = \Gamma(A^*)$。
:::

例如，由@ex:sadj-momentum-adjoint得$A_{\max}^* = A_c^{**} = \bar A_c$，而@exr:sadj-derivative-adjoint直接计算了它。

## 核、和与积

::: proposition prop:sadj-kernel-range (伴随算子的核)
如果$D(A)$是稠密的，则$\ker A^* = (\operatorname{ran} A)^\perp$。
:::

::: proof
向量$y$位于$\ker A^*$中，当且仅当@eq:sadj-adjoint对$z = 0$成立，即$\langle y, A x \rangle = 0$对所有$x \in D(A)$成立。
:::

这是对有定义域的算子适用的@prop:sptr-kernel-range。由于$(\operatorname{ran} A)^{\perp\perp}$是$\operatorname{ran} A$的闭包，$A$的值域稠密当且仅当$A^*$是单射。我们将$A - z$代替$A$来使用它，并结合@prop:sadj-sum-product的第3部分。

::: proposition prop:sadj-sum-product (和与积)
设$A$和$B$为$\mathcal{H}$中的算子。

1. 如果$D(A + B) = D(A) \cap D(B)$稠密，则$A^* + B^* \subset (A + B)^*$。
2. 如果$D(A)$、$D(B)$和$D(B A)$都稠密，则$A^* B^* \subset (B A)^*$。
3. 如果$D(A)$稠密，$B$有界且$D(B) = \mathcal{H}$，则$(A + B)^* = A^* + B^*$和$(B A)^* = A^* B^*$。特别地，对$z \in \mathbb{C}$有$(A - z)^* = A^* - \bar z$。
:::

::: proof
对$y \in D(A^*) \cap D(B^*)$和$x \in D(A) \cap D(B)$，有$\langle y, (A + B) x \rangle = \langle (A^* + B^*) y, x \rangle$；这就是第1部分。对$y \in D(A^* B^*)$，即$y \in D(B^*)$与$B^* y \in D(A^*)$，以及$x \in D(B A)$，$\langle y, B A x \rangle = \langle B^* y, A x \rangle = \langle A^* B^* y, x \rangle$；这就是第2部分。

对第3部分，$D(B^*) = \mathcal{H}$。如果$y \in D((A + B)^*)$，则$x \mapsto \langle y, A x \rangle = \langle y, (A + B) x \rangle - \langle B^* y, x \rangle$在$D(A)$上有界，所以$y \in D(A^*)$。如果$y \in D((B A)^*)$，则$D(B A) = D(A)$，且$x \mapsto \langle B^* y, A x \rangle = \langle y, B A x \rangle$有界，所以$B^* y \in D(A^*)$。两种情况下，伴随算子的定义域都不大于右边的定义域，其余部分由第1、2部分给出。
:::

包含关系可以是严格的。设$A$稠密定义且无界，并设$B = -A$。则$(A + B)^* = 0$在$\mathcal{H}$上成立，而$A^* + B^*$在$D(A^*)$上是$0$。并且$D(A^*) \ne \mathcal{H}$：否则$A^*$将是闭的且处处有定义，因此有界，从而$A \subset A^{**}$也有界。

::: check chk:sadj-adjoint
1. 设$A$在稠密定义域$D \ne \mathcal{H}$上有界。$A^*$是什么？$\bar A$是什么？
2. 为什么$(\bar A_c - z)^* = A_{\max} - \bar z$成立？@prop:sadj-kernel-range对$\bar A_c - z$的值域说明了什么？
:::
