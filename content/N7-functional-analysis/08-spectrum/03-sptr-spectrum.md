---
title: 谱
---

第8.1节找到了一些数 $z$，使得 $z - T$没有有界逆，尽管 $T$没有特征值。本节将所有这样的数归结为一个集合，并证明该集合是紧集。在本节中，$X$是复Banach空间，具有 $X \ne \{0\}$，且 $T \in B(X)$。

## 豫解式与谱

::: definition def:sptr-spectrum (豫解集与谱)
一个数$z \in \mathbb{C}$属于$T$的**豫解集**，当$z - T$是$X$到$X$上的双射且有有界逆。此时我们记作
$$ R(z) = (z - T)^{-1} . $$
在豫解集上的映射$z \mapsto R(z)$是算子$T$的**豫解式**。不属于豫解集的数$z$所构成的集合$\sigma(T)$称为算子$T$的**谱**。
:::

::: lean def:sptr-spectrum
:::

由有界逆定理（@thm:omap-bounded-inverse），从$X$到$X$的有界双射始终具有有界逆。因此，$z \in \sigma(T)$当且仅当$z - T$不是单射或不是满射。对于矩阵而言，$z - A$是满射当且仅当它是单射，所以$\sigma(A)$是特征值的集合。

::: theorem thm:sptr-closed-bounded (谱是紧致的)
1. 若$|z| > \lVert T \rVert$，则$z$属于解析集，且
$$ R(z) = \sum_{n=0}^{\infty} \frac{T^n}{z^{n+1}} , \qquad \lVert R(z) \rVert \le \frac{1}{|z| - \lVert T \rVert} . $$ {#eq:sptr-neumann}
2. 设$w$属于解析集，且设$|z - w| < 1/\lVert R(w) \rVert$。则$z$属于解析集，且
$$ R(z) = \sum_{n=0}^{\infty} (w - z)^n R(w)^{n+1} . $$ {#eq:sptr-local}
3. 谱$\sigma(T)$是闭集，且位于闭圆盘$|z| \le \lVert T \rVert$内。因此它是紧集。豫解式在豫解集上是连续的。
:::

::: proof
对于第1部分，写$z - T = z (I - T/z)$，其中$\lVert T/z \rVert < 1$。由诺伊曼级数（@prop:cmap-neumann）可知，该级数对复标量同样成立，且证明相同；于是$I - T/z$具有有界逆$\sum_n T^n/z^n$，其范数至多为$1/(1 - \lVert T \rVert/|z|)$。再除以$z$。

对于第2部分，写
$$ z - T = (w - T) - (w - z) = (w - T) \big( I - (w - z) R(w) \big) . $$
$(w - z) R(w)$的范数小于$1$。所以第二个因子具有逆$\sum_n (w - z)^n R(w)^n$，这再次由@prop:cmap-neumann得到；并且$z - T$具有逆$\sum_n (w - z)^n R(w)^n R(w)$，即@eq:sptr-local。

对于第3部分，第2部分表明豫解集是开集，所以$\sigma(T)$是闭集。第1部分表明它位于该圆盘内。$\mathbb{C}$中的闭有界集是紧集。结合$q = |z - w| \lVert R(w) \rVert < 1$，由@eq:sptr-local得到$\lVert R(z) - R(w) \rVert \le \sum_{n \ge 1} q^n \lVert R(w) \rVert = \lVert R(w) \rVert q/(1 - q)$，当$z \to w$时，它趋于$0$。
:::

::: lean thm:sptr-closed-bounded
:::

第2部分还给出了豫解式的下界。以$w$为中心、半径为$1/\lVert R(w) \rVert$的圆盘内不含$\sigma(T)$的任何点，所以
$$ \lVert R(w) \rVert \ge \frac{1}{\operatorname{dist}(w, \sigma(T))} . $$ {#eq:sptr-distance}
豫解式的范数在谱附近会增大，正如@fig:sptr-matrix对矩阵所示。

## 谱的三个部分

对于一个矩阵，谱中的每一个点都是特征值。对于一个算子，$z - T$可能以三种方式不可逆。

::: definition def:sptr-parts (点谱、连续谱和残余谱)
1. **点谱**$\sigma_p(T)$是所有使得$z - T$不是单射的$z \in \mathbb{C}$构成的集合。这些是$T$的特征值。
2. **连续谱**$\sigma_c(T)$是所有使得$z - T$是单射、值域稠密但不是满射的$z$构成的集合。
3. **剩余谱**$\sigma_r(T)$是所有使得$z - T$是单射但其值域不稠密的$z$构成的集合。
:::

::: lean def:sptr-parts
:::

这三个集合互不相交且位于$\sigma(T)$中。它们覆盖了整个空间：如果$z - T$是一一对应且满射的，则由有界逆定理可知它具有有界逆，且$z \notin \sigma(T)$。所以
$$ \sigma(T) = \sigma_p(T) \cup \sigma_c(T) \cup \sigma_r(T) . $$

## 近似特征值

::: definition def:sptr-approximate (近似特征值)
一个数$z \in \mathbb{C}$是$T$的**近似特征值**，如果存在向量$x_n \in X$满足$\lVert x_n \rVert = 1$和$\lVert (z - T) x_n \rVert \to 0$。向量$x_n$是**近似特征向量**。
:::

::: lean def:sptr-approximate
:::

近似特征值$z$位于$\sigma(T)$中。否则$1 = \lVert R(z) (z - T) x_n \rVert \le \lVert R(z) \rVert \lVert (z - T) x_n \rVert \to 0$。每个特征值都是近似特征值，其中$x_n$是取定的、范数为$1$的特征向量。连续谱中的点$z$也是近似特征值。$z - T$的值域稠密，但不等于整个$X$，所以它不是闭集。由@thm:bop-closed-range可知，$z - T$没有下界，这就给出了$x_n$。

@fig:sptr-approximate展示了乘法算子$M$在$z = \frac12$处的近似特征向量。设$f_n = \sqrt{n} \, \mathbb{1}_{I_n}$，其中$I_n = [\frac12 - \frac{1}{2n}, \frac12 + \frac{1}{2n}]$。则$\lVert f_n \rVert = 1$，且在$I_n$上$|\frac12 - x| \le \frac{1}{2n}$，所以
$$ \Big\lVert \Big( \frac12 - M \Big) f_n \Big\rVert^2 = n \int_{I_n} \Big| \frac12 - x \Big|^2 dx \le \frac{1}{4 n^2} . $$

::: figure fig:sptr-approximate {fig=n7-sptr-approximate width=0.8}
左：函数$f_n = \sqrt{n} \, \mathbb{1}_{I_n}$，其中$n = 2$、$4$、$8$，定义在以$\frac12$为中心、长度为$1/n$的区间$I_n$上。每个函数在$L^2[0, 1]$中的范数都是$1$。右：乘积$(\frac12 - x) f_n(x)$，即$f_n$在$\frac12 - M$下的像，随着$n$增大而缩小。
:::

::: proposition prop:sptr-boundary (谱的边界)
$\sigma(T)$的每一个边界点都是$T$的一个近似特征值。
:::

::: lean prop:sptr-boundary
:::

@exr:sptr-boundary给出了证明，并给出了下界@eq:sptr-distance。

## 平移与乘法

$\ell^2$上各移位的谱填满闭单位圆盘$\overline{\mathbb{D}} = \{ z : |z| \le 1 \}$，但它们的各个部分有所不同。@fig:sptr-shift-parts展示了这些部分。记$\mathbb{D} = \{ z : |z| < 1 \}$为开圆盘。

::: proposition prop:sptr-shift (右移算子的谱)
对于$\ell^2$上的右移算子$S$，$\sigma(S) = \overline{\mathbb{D}}$。点谱为空，剩余谱为$\mathbb{D}$，连续谱是单位圆。
:::

::: proof
由于$\lVert S \rVert = 1$，由@thm:sptr-closed-bounded可知$\sigma(S)$位于$\overline{\mathbb{D}}$中。由@ex:sptr-shift-no-eigenvalue可知，$S$没有特征值。设$|z| \le 1$。由@prop:sptr-kernel-range和$(z - S)^* = \overline{z} - S^*$可知，$z - S$的值域稠密，当且仅当$S^* y = \overline{z} y$只有解$y = 0$。这个方程表明$y_{k+1} = \overline{z} \, y_k$，所以$y = y_1 (1, \overline{z}, \overline{z}^2, \ldots)$。

若$|z| < 1$，则这个$y$位于$\ell^2$中，所以值域不稠密，且$z \in \sigma_r(S)$。若$|z| = 1$，则对所有$k$都有$|y_k| = |y_1|$，并且$y \in \ell^2$迫使$y = 0$。所以值域稠密。由于$\sigma(S)$是闭集且包含$\mathbb{D}$，它包含这个圆周，而这个圆周就是连续谱。
:::

::: lean prop:sptr-shift
:::

::: proposition prop:sptr-left-shift (左移算子的谱)
对于左移算子$S^*$在$\ell^2$上的作用，$\sigma(S^*) = \overline{\mathbb{D}}$。点谱是$\mathbb{D}$，对应的特征向量为$(1, z, z^2, \ldots)$，连续谱是单位圆，残差谱为空集。
:::

::: proof
方程$S^* x = z x$说明$x_{k+1} = z x_k$，因此$x = x_1 (1, z, z^2, \ldots)$。这位于$\ell^2$中，当且仅当$x \ne 0$成立且$|z| < 1$成立时，$x_1 \ne 0$成立。所以$\sigma_p(S^*) = \mathbb{D}$。由于$\lVert S^* \rVert \le 1$成立且谱是闭集，故$\sigma(S^*) = \overline{\mathbb{D}}$。设$|z| = 1$。则$z - S^*$是一一对应，且其像在@prop:sptr-kernel-range中稠密，因为$\overline{z} - S$是一一对应的。因此圆是连续谱。
:::

::: lean prop:sptr-left-shift
:::

::: figure fig:sptr-shift-parts {fig=n7-sptr-shift-parts width=0.8}
两个移位在$\ell^2$上谱的组成部分。左图是右移$S$：开圆盘是剩余谱，圆周是连续谱。右图是左移$S^*$：开圆盘是点谱，圆周仍是连续谱。
:::

两个证明都使用了伴随算子两次。这是一个普遍规则。在希尔伯特空间 $H$ 中，@thm:sptr-adjoint 的第5部分表明，$z - T$ 有有界逆当且仅当 $(z - T)^* = \overline{z} - T^*$ 有有界逆，因为 $T^{**} = T$。所以
$$ \sigma(T^*) = \{ \overline{z} : z \in \sigma(T) \} . $$
由@prop:sptr-kernel-range可知，若$z \in \sigma_r(T)$，则$\overline{z} \in \sigma_p(T^*)$，与两个移位的情形相同。

::: proposition prop:sptr-multiplication ($M$的谱)
对于$L^2[0, 1]$上的乘法$M$，$\sigma(M) = \sigma_c(M) = [0, 1]$。
:::

::: proof
设$z \notin [0, 1]$。函数$h(x) = 1/(z - x)$在$[0, 1]$上连续，满足$|h| \le 1/\operatorname{dist}(z, [0, 1])$，且乘以$h$是$z - M$的有界逆。因此$\sigma(M) \subseteq [0, 1]$。设$z \in [0, 1]$。取包含$z$、长度为$1/n$的区间$I_n \subseteq [0, 1]$。与上面$z = \frac12$的情形相同，$f_n = \sqrt{n} \, \mathbb{1}_{I_n}$给出$\lVert (z - M) f_n \rVert \le 1/n$。所以$z$是近似特征值，且$z \in \sigma(M)$。由@ex:sptr-multiplication-no-eigenvalue知，$z - M$是一一对应。由于$M^* = M$，由@prop:sptr-kernel-range知其像稠密。所以$z \in \sigma_c(M)$。
:::

::: lean prop:sptr-multiplication
:::

::: check chk:sptr-spectrum
1. 设$P$是希尔伯特空间到一个既非$\{0\}$也非整个空间的闭子空间的正交投影。求$\sigma(P)$和$R(z)$。
2. 求$2 S$在$\ell^2$上的谱及其三个部分。
3. 直接证明$T$的每个近似特征值$z$都满足$|z| \le \lVert T \rVert$。
:::
