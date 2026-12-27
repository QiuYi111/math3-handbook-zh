---
title: coarea 公式
---

设$f$把$\mathbb{R}^n$映射到一个维数更小的空间，维数为$k$。这些*切片*$f^{-1}(y)$铺满$\mathbb{R}^n$，一般维数是$n - k$。对于投影$f(x) = (x_1, \dots, x_k)$，富比尼定理说，$A$的体积等于其各切片测度的积分。如果$f$是任意利普希茨映射，切片是弯曲的，并且在$f$变化快的地方，切片彼此靠得很近。雅可比量度量了这种切片的密度。

## 可测集的切片

::: lemma lem:arco-slices (几乎所有的切片都是可测的)
设$1 \le k \le n$，设$f \colon \mathbb{R}^n \to \mathbb{R}^k$是利普希茨映射，且设$A \subset \mathbb{R}^n$是勒贝格可测集。

1. 若$|A| = 0$，则$\mathcal{H}^{n-k}(A \cap f^{-1}(y)) = 0$几乎对所有$y \in \mathbb{R}^k$成立。
2. 对几乎每一个$y$，集合$A \cap f^{-1}(y)$是$\mathcal{H}^{n-k}$-可测的。
3. 函数$y \mapsto \mathcal{H}^{n-k}(A \cap f^{-1}(y))$在$\mathbb{R}^k$上是勒贝格可测的。
:::

::: proof
第1部分就是@thm:arco-eilenberg，取$s = n$，因为$\mathcal{H}^n(A) = |A|$。

*紧集。* 设$A = K$是紧集。所有切片都是紧集，这就是第2部分。对于$\delta > 0$，设$h_\delta(y)$为$\omega_{n-k} 2^{-(n-k)} \sum_i (\operatorname{diam} W_i)^{n-k}$在$K \cap f^{-1}(y)$的所有可数覆盖下的下确界，覆盖由非空*开*集$W_i$组成，直径至多为$\delta$。每个集合$U$都包含在开集里，这些开集的直径可以任意接近$\operatorname{diam} U$。所以在切片上有$\mathcal{H}^{n-k}_\delta \le h_\delta$和$h_{2\delta} \le \mathcal{H}^{n-k}_\delta$，并且当$\delta \to 0$时，$h_\delta(y)$递增到$\mathcal{H}^{n-k}(K \cap f^{-1}(y))$。

集合$\{h_\delta < t\}$是开集。事实上，设$h_\delta(y) < t$，并设$W$为覆盖$K \cap f^{-1}(y)$的若干集合之并，其和小于$t$。我们断言，对所有靠近$y$的$y'$，$K \cap f^{-1}(y') \subset W$成立。若不然，则有$y_j \to y$和$x_j \in K \setminus W$满足$f(x_j) = y_j$。$x_j$的一个极限点$x$属于紧集$K \setminus W$，且$f(x) = y$，矛盾。所以$h_\delta$是博雷尔函数，其极限也是博雷尔函数。

*可测集。* 写成$A = K_1 \cup K_2 \cup \dots \cup Z$，其中$K_1 \subset K_2 \subset \dots$是紧集，且$|Z| = 0$。由第1部分可知，对几乎每个$y$，$Z$的切片测度为$0$。对这些$y$，$A$的切片可测，其测度是$K_j$的切片测度的极限。
:::

## 行列式的公式

::: lemma lem:arco-split (分离核)
设$1 \le k < n$，设$L \colon \mathbb{R}^n \to \mathbb{R}^k$和$P \colon \mathbb{R}^n \to \mathbb{R}^{n-k}$是线性的。假设$M = (L, P) \colon \mathbb{R}^n \to \mathbb{R}^k \times \mathbb{R}^{n-k}$可逆。对$w \in \mathbb{R}^{n-k}$设$G_0(w) = M^{-1}(0, w)$。则
$$ J_L = J_{G_0} \, |\det M| . $$ {#eq:arco-split}
:::

::: proof
设$Q = (Q_1, Q_2)$为正交矩阵，使得$Q_2$的$n - k$列构成$\ker L$的一组基。则$L Q_2 = 0$，且
$$ M Q = \begin{pmatrix} L Q_1 & 0 \\ P Q_1 & P Q_2 \end{pmatrix} , \qquad |\det M| = |\det L Q_1| \, |\det P Q_2| . $$
由于$L L^{\mathsf T} = (LQ)(LQ)^{\mathsf T} = (L Q_1)(L Q_1)^{\mathsf T}$，我们有$J_L = |\det L Q_1|$。向量$x = G_0(w)$是$\ker L$中满足$Px = w$的元素。所以$G_0 = Q_2 (P Q_2)^{-1}$。$Q_2$的列是标准正交的，故$J_{G_0} = |\det P Q_2|^{-1}$。
:::

证明显示了$J_L$对$m \ge N$的意义。矩阵$L Q_1$是其核的正交补空间上的映射$L$，而$J_L$是它的体积因子。

## 定理

::: theorem thm:arco-coarea (共面积公式)
设$1 \le k \le n$，设$f \colon \mathbb{R}^n \to \mathbb{R}^k$为利普希茨函数，且设$A \subset \mathbb{R}^n$为勒贝格可测函数。则
$$ \int_A Jf(x) \, dx = \int_{\mathbb{R}^k} \mathcal{H}^{n-k} \big( A \cap f^{-1}(y) \big) \, dy . $$ {#eq:arco-coarea}
:::

这就是**共面积公式**。对于$k = n$，两边都是面积公式在$m = N = n$时的情形，因为$\mathcal{H}^n$是$\mathbb{R}^n$上的勒贝格测度。所以假设$k < n$。

::: proof
称右边为$\mu(A)$。由@lem:arco-slices可知，两边在不相交的可测集上都是可数可加的，且当$|A| = 0$成立时，两者均为$0$。因此，我们可以假设$f$在$A$的每一点上可导。我们还可以逐个处理集合$\{Jf > 0\}$和$\{Jf = 0\}$，并将每个集合分割为可数多部分。

*第1步：$Jf > 0$在$A$上。* 对$x \in A$，$Df(x)$的$k$行线性无关。我们可以用$n - k$个单位向量把它们补成一组基。于是存在一个把$\mathbb{R}^n$投影到$n - k$个坐标上的投影$P$，使得$(Df(x), P)$可逆。这样的$P$只有有限个，可以假设其中一个对所有$x \in A$都成立。映射
$$ h \colon \mathbb{R}^n \to \mathbb{R}^k \times \mathbb{R}^{n-k} , \qquad h(x) = (f(x), Px) , $$ {#eq:arco-straighten}
是利普希茨的，且$Dh(x)$对$x \in A$可逆。由@lem:lipf-linearization，可以进一步分割$A$，使$h$在$A$上单射，且其逆映射$h(A) \to A$是利普希茨的。由@thm:lipf-kirszbraun，这个逆映射有利普希茨延拓$G \colon \mathbb{R}^n \to \mathbb{R}^n$。设$C = h(A)$，它是可测集。

映射$h$把切片拉直（@fig:arco-coarea显示的是弯曲的切片）。点$x \in A$满足$f(x) = y$，当且仅当存在$w$使$h(x) = (y, w)$。记$C_y = \{ w : (y, w) \in C \}$和$G_y(w) = G(y, w)$，这可以写成
$$ A \cap f^{-1}(y) = G_y(C_y) , \qquad G_y \text{ is injective on } C_y . $$
由托内利定理可知，对几乎每一个$y$（@thm:fub-complete），$C_y$是可测的。$G_y \colon \mathbb{R}^{n-k} \to \mathbb{R}^n$的面积公式给出
$$ \mathcal{H}^{n-k}(A \cap f^{-1}(y)) = \int_{C_y} JG_y(w) \, dw . $$ {#eq:arco-slice-area}

我们计算$JG_y$。Lipschitz 映射 $G \circ h$ 与 $x \mapsto x$ 在 $A$ 上相等，因此它们在 $A$ 的几乎每一点处有相同的导数（@exr:lipf-level）。使 $G$ 不可微的 $z \in C$ 所成的集合测度为 $0$，它在 $G$ 下的像也具有相同的测度。由链式法则，对几乎所有 $x \in A$ 有 $DG(h(x)) \, Dh(x) = I$。由于 $h$ 把零测集映为零测集，因此对几乎所有 $z = (y, w) \in C$ 以及 $x = G(z)$，
$$ DG(z) = Dh(x)^{-1} = (Df(x), P)^{-1} , \qquad JG_y(w) = \frac{Jf(x)}{Jh(x)} , $$
其中第二个公式是@lem:arco-split。由托内利定理，对几乎每个$y$，这对几乎每个$w \in C_y$成立。我们把@eq:arco-slice-area在$y$上积分，然后对单射$h$在$A$上使用@cor:arco-change：
$$ \mu(A) = \int_C \frac{Jf(G(z))}{Jh(G(z))} \, dz = \int_A \frac{Jf(x)}{Jh(x)} \, Jh(x) \, dx = \int_A Jf \, dx . $$

*第2步：$Jf = 0$在$A$上。* 我们需要证明$\mu(A) = 0$，并且可以假设$|A| < \infty$。设$L$是$f$的一个常数，$B$是$\mathbb{R}^k$的闭单位球，且$0 < \varepsilon \le 1$。我们增加$k$个新变量$w$，并令
$$ F \colon \mathbb{R}^n \times \mathbb{R}^k \to \mathbb{R}^k , \qquad F(x, w) = f(x) + \varepsilon w . $$ {#eq:arco-new-variables}
然后 $DF \, DF^{\mathsf T} = Df \, Df^{\mathsf T} + \varepsilon^2 I$。最小特征值是 $\varepsilon^2$，其余特征值至多为 $L^2 + 1$。因此 $0 < JF \le \varepsilon \, (L^2 + 1)^{(k-1)/2}$ 在 $A \times B$ 上成立。步骤1适用于 $F$ 在该集合上的情况。具有 $S_y = (A \times B) \cap F^{-1}(y)$ 和 $c = (L^2 + 1)^{(k-1)/2}$
$$ \int_{\mathbb{R}^k} \mathcal{H}^n(S_y) \, dy = \int_{A \times B} JF \le \varepsilon \, c \, \omega_k \, |A| . $$ {#eq:arco-small-slices}
现在固定$y$，并使用Eilenberg不等式对$S_y$、维度$n$以及投影$(x, w) \mapsto w$，其常数为$1$。$S_y$在$w \in B$上的切片是$\{ x \in A : f(x) = y - \varepsilon w \} \times \{w\}$。由$\varphi(y) = \mathcal{H}^{n-k}(A \cap f^{-1}(y))$和$c_1 = \frac{\omega_{n-k} \omega_k}{\omega_n}$可得
$$ \int_B \varphi(y - \varepsilon w) \, dw \le c_1 \, \mathcal{H}^n(S_y) $$
对每个$y$成立。左边是普通积分，因为$\varphi$是勒贝格可测的。我们对$y$积分。对每个$w$，$\varphi(y - \varepsilon w)$在$y$上的积分是$\mu(A)$。所以由托内利定理和@eq:arco-small-slices得到$\omega_k \, \mu(A) \le c_1 \, \varepsilon \, c \, \omega_k \, |A|$。令$\varepsilon \to 0$，得到$\mu(A) = 0$。
:::

::: figure fig:arco-coarea {fig=n20-arco-coarea width=0.95}
$u(x, y) = (x^2 - 1)^2 + y^2$的等值线。(a) 等值线$\frac14$、$1$和$4$。(b) 同一条等值线$t$取值为$t$和$t + \frac1{10}$时的两条线之间的条带。条带在$|Du|$小的地方宽，在$|Du|$大的地方窄。某点处条带的宽度约为$\frac{1}{10 |Du|}$，所以条带上$|Du|$的积分约为$\frac{1}{10}$乘以该线的长度。
:::

## 变量替换

::: corollary cor:arco-coarea-change (切片上的积分)
设$1 \le k \le n$，且设$f \colon \mathbb{R}^n \to \mathbb{R}^k$为利普希茨函数。设$g \colon \mathbb{R}^n \to [0, \infty]$为勒贝格可测的。则对几乎每一个$y$，$g$在$f^{-1}(y)$上的限制是$\mathcal{H}^{n-k}$-可测的，其积分是$y$的可测函数，且
$$ \int_{\mathbb{R}^n} g \, Jf \, dx = \int_{\mathbb{R}^k} \Big( \int_{f^{-1}(y)} g \, d\mathcal{H}^{n-k} \Big) dy . $$ {#eq:arco-coarea-change}
如果$g$是实值且可测的，且$g \, Jf$可积，则对几乎每一个$y$，$g$在$f^{-1}(y)$上的限制是$\mathcal{H}^{n-k}$可积的，且该公式成立。
:::

::: proof
写出$g = \sum_j c_j 1_{A_j}$，其中$c_j > 0$，$A_j$可测。由@lem:arco-slices可知，存在一个零测集，使得对所有其他$y$以及所有$j$，$A_j$的截面都是可测的。将@eq:arco-coarea对$A_j$乘以$c_j$，相加，并使用单调收敛定理。若$g \, Jf$可积，则对$g^+$和$g^-$应用第一部分。对几乎每一个$y$，两个内积分都是有限的，因此可以相减。
:::

在例外点$y$处，没有任何结论。切片上的积分可能不存在；即使函数$g$连续，切片也可能有无限测度。第二部分对每个可积函数$g$都成立，因为$Jf$被@eq:arco-jacobian-bound所界。

::: example ex:arco-line-distance (到一条直线的距离)
在$\mathbb{R}^3$中，令$f(x) = \sqrt{x_1^2 + x_2^2}$为到$x_3$轴的距离。它是常值$1$，且在轴外$|Df| = 1$。水平集$f^{-1}(r)$（$r > 0$）是半径为$r$的圆柱面。对于函数$g \ge 0$，余面积公式给出
$$ \int_{\mathbb{R}^3} g \, dx = \int_0^\infty \Big( \int_{f = r} g \, d\mathcal{H}^2 \Big) dr . $$
对于集合$\{ f \le a , \ 0 \le x_3 \le h \}$这一部分，内层的面积是$2 \pi r h$，体积是$\int_0^a 2\pi r h \, dr = \pi a^2 h$。
:::

::: check chk:arco-coarea
1. 对于$f(x) = (x_1, \dots, x_k)$，你会得到哪个定理？
2. 对于哪些$f \colon \mathbb{R}^n \to \mathbb{R}$，@eq:arco-coarea的右边对每个$A$都等于$0$？
3. 第二步用了$\mathbb{R}^{n+k}$中的埃伦伯格不等式。把常数放大到十倍可以吗？
:::
