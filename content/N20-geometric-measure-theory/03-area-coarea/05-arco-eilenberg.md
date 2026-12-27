---
title: Eilenberg 的不等式
---

平面上面积为$1$的集合可以有若干长的切片，但不会很多。集合的面积控制着其切片长度之积分的上界。Eilenberg不等式对任意维数$s$的集合（整数维或非整数维）以及任意利普希茨映射的水平集切片都成立这一结论。由于集合是任意的，我们需要一种即使函数不可测也能用的积分。对$g \colon \mathbb{R}^k \to [0, \infty]$，*上积分*为
$$ \int^* g(y) \, dy = \inf \Big\{ \int h(y) \, dy : h \ge g , \ h \text{ measurable} \Big\} . $$ {#eq:arco-upper-integral}
对可测的$g$，它就是积分。

::: theorem thm:arco-eilenberg (Eilenberg 的不等式)
设$k \ge 1$是整数，$s \ge k$是实数。设$A \subset \mathbb{R}^n$是任意集合，设$f \colon A \to \mathbb{R}^k$是利普希茨连续的。则
$$ \int^*_{\mathbb{R}^k} \mathcal{H}^{s-k} \big( A \cap f^{-1}(y) \big) \, dy \le \frac{\omega_{s-k} \, \omega_k}{\omega_s} \operatorname{Lip}(f)^k \, \mathcal{H}^s(A) . $$ {#eq:arco-eilenberg}
:::

这是**埃伦伯格不等式**。对于$s = k$，测度$\mathcal{H}^0$计数点，且$\omega_0 = 1$，因此常数为$1$。在右边我们使用$0 \cdot \infty = 0$。

::: proof
设$L = \operatorname{Lip}(f)$。若$L = 0$，则$f$为常数，除一个$y$外所有切片都是空的。两边都是$0$。若$L > 0$且$\mathcal{H}^s(A) = \infty$，则无需证明。因此设$L > 0$且$\mathcal{H}^s(A) < \infty$。

对$j \in \mathbb{N}$，用可数多个集合$U_1, U_2, \dots$覆盖$A$，每个集合的直径至多为$\frac1j$，且
$$ \frac{\omega_s}{2^s} \sum_i (\operatorname{diam} U_i)^s \le \mathcal{H}^s(A) + \frac1j . $$ {#eq:arco-eilenberg-cover}
可以去掉不与$A$相交的集合。设$V_i$是$f(A \cap U_i)$在$\mathbb{R}^k$中的闭包（@fig:arco-eilenberg）。它是紧的，且$\operatorname{diam} V_i \le L \operatorname{diam} U_i$。令
$$ g_j(y) = \frac{\omega_{s-k}}{2^{s-k}} \sum_i (\operatorname{diam} U_i)^{s-k} \, 1_{V_i}(y) , $$ {#eq:arco-eilenberg-function}
是$\mathbb{R}^k$上的博雷尔函数。对固定的$y$，切片$A \cap f^{-1}(y)$被满足$y \in V_i$的那些$U_i$覆盖。因此$\mathcal{H}^{s-k}_{1/j}(A \cap f^{-1}(y)) \le g_j(y)$，且当$j \to \infty$时
$$ \mathcal{H}^{s-k}(A \cap f^{-1}(y)) \le \liminf_{j \to \infty} g_j(y) . $$
右边是$y$的博雷尔函数。由法图引理（@thm:mct-fatou），上积分至多为$\liminf_j \int g_j$。

集合$V_i$位于$\mathbb{R}^k$中。由等直径不等式（@thm:hcov-isodiametric），$|V_i| \le \omega_k 2^{-k} (L \operatorname{diam} U_i)^k$。因此
$$ \int g_j \, dy \le \frac{\omega_{s-k} \, \omega_k}{2^s} L^k \sum_i (\operatorname{diam} U_i)^s \le \frac{\omega_{s-k} \, \omega_k}{\omega_s} L^k \Big( \mathcal{H}^s(A) + \frac1j \Big) . $$
对于$j \to \infty$我们得到@eq:arco-eilenberg。
:::

::: figure fig:arco-eilenberg {fig=n20-arco-eilenberg width=0.8}
$f(x, y) = x$时证明的思路。集合$U_i$覆盖曲线$A$，短横线是各部分$A \cap U_i$的影子$V_i$。过$y$的虚线与$A$只相交于满足$y \in V_i$的集合$U_i$。因此这些集合覆盖该切片，其个数是$y$上方影子数。
:::

证明把每个覆盖集按其影子的面积计入积分。我们用到两个推论。

- 若$\mathcal{H}^s(A) = 0$，则对几乎所有的$y$，有$\mathcal{H}^{s-k}(A \cap f^{-1}(y)) = 0$。
- 若$\mathcal{H}^s(A) < \infty$，则$\mathcal{H}^{s-k}(A \cap f^{-1}(y)) < \infty$几乎对所有$y$成立。

一个维数为$s$的集合，在几乎每一个$y$处的切片维数至多为$s - k$。对于单个$y$而言，这种情况可能不成立：一条线段的维数为$1$，而由平行直线切出的一个切片可能是整个线段。

::: example ex:arco-circle-slices (直线上的圆上各点)
设$A$为单位圆，$f(x, y) = x$，且$s = k = 1$。对于$|x| < 1$，切片有两个点。@eq:arco-eilenberg的左边是$2 \cdot 2 = 4$，右边是$2\pi$。不等式严格成立，因为$f$会缩短圆上非水平的部分。一般地，一条长度为$\ell$的曲线与垂直线相交时，在长度为$w$的区间上平均至多有$\frac{\ell}{w}$个交点。
:::

::: example ex:arco-nonmeasurable (为何使用上积分)
设$E \subset [0, 1]$是不可测集，且$A = E \times \{0\} \subset \mathbb{R}^2$。对于$f(x, y) = x$和$s = k = 1$，切片函数是$1_E$，它不可测。上积分是$E$的外测度。右边也取相同的值。所以@eq:arco-eilenberg中等号成立。
:::

对于可测集$A \subset \mathbb{R}^n$和$s = n$，下一节的共面积公式给出了更好的常数，即用$1$代替$\frac{\omega_{n-k} \omega_k}{\omega_n}$。这个公式的证明需要埃伦伯格不等式，但不需要它的精确常数。

::: check chk:arco-eilenberg
1. 证明中哪里用到了目标空间是$\mathbb{R}^k$，而不是更大的空间？
2. 设$A \subset \mathbb{R}^2$有$\mathcal{H}^{3/2}(A) < \infty$。你知道$A$与直线$x_1 = c$的交点情况吗？
3. 该定理对$f(A)$在$s = k$中说了什么？
:::
