---
title: 再生核希尔伯特空间
---

核方法拟合一个函数，例如分类器的决策函数。本节利用核提供一个内积，为这类函数构建一个完备空间。这一构造证明：每个正定核都是某个特征映射的内积。

## 定义

函数向量空间$\mathcal{X} \to \mathbb{R}$具有逐点加法和数乘，即$(f + g)(x) = f(x) + g(x)$和$(a f)(x) = a f(x)$。完备内积空间是作为度量空间关于距离$\lVert f - g \rVert$完备的内积空间（@def:inner-product-space）。

::: definition def:krn-rkhs (再生核希尔伯特空间)
设$\mathcal{H}$是函数$\mathcal{X} \to \mathbb{R}$构成的向量空间，配有内积$\langle \cdot, \cdot \rangle_{\mathcal{H}}$，并且它是完备的。若函数$k \colon \mathcal{X} \times \mathcal{X} \to \mathbb{R}$满足以下条件，则称它是$\mathcal{H}$的再生核：

1. 对每个$x \in \mathcal{X}$有$k(\cdot, x) \in \mathcal{H}$，并且
2. 对每个$f \in \mathcal{H}$和每个$x \in \mathcal{X}$有$f(x) = \langle f, k(\cdot, x) \rangle_{\mathcal{H}}$。

具有再生核的空间称为**再生核希尔伯特空间**，简称RKHS。规则2称为**再生性质**。
:::

::: lean def:krn-rkhs
:::

对$f = k(\cdot, y)$应用规则2，得到$k(x, y) = \langle k(\cdot, y), k(\cdot, x) \rangle_{\mathcal{H}}$。所以由@prop:krn-closure的第1部分可知，$k$是正定核，其特征映射为$\varphi(x) = k(\cdot, x)$，取值于$\mathcal{H}$。

对于$\mathbb{R}^p$上的线性核$\langle x, y \rangle$，该空间是由线性函数$f_w(x) = \langle w, x \rangle$组成的集合，其中$\langle f_w, f_v \rangle_{\mathcal{H}} = \langle w, v \rangle$。它是完备的，因为$\mathbb{R}^p$完备；它包含$k(\cdot, x) = f_x$，并且满足$\langle f_w, f_x \rangle_{\mathcal{H}} = \langle w, x \rangle = f_w(x)$。因此，线性函数的范数就是其权重向量的长度，这正是C4中的支持向量机所最小化的量。

## 求值连续

::: proposition prop:krn-evaluation (求值受范数控制。)
设$\mathcal{H}$是再生核希尔伯特空间，其核为$k$。对所有$f \in \mathcal{H}$和$x, y \in \mathcal{X}$，
$$ |f(x)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{k(x, x)} , \qquad |f(x) - f(y)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{k(x, x) + k(y, y) - 2 k(x, y)} . $$
所以，若$\lVert f_m - f \rVert_{\mathcal{H}} \to 0$，则对每个$x$有$f_m(x) \to f(x)$，并且在每个使$k(x, x)$有界的集合上一致成立。
:::

::: proof
由再生性质和柯西-施瓦茨不等式（@thm:orth-cauchy-schwarz），有$|f(x)| = |\langle f, k(\cdot, x) \rangle_{\mathcal{H}}| \le \lVert f \rVert_{\mathcal{H}} \lVert k(\cdot, x) \rVert_{\mathcal{H}}$，且$\lVert k(\cdot, x) \rVert_{\mathcal{H}}^2 = k(x, x)$。同样地，$f(x) - f(y) = \langle f, k(\cdot, x) - k(\cdot, y) \rangle_{\mathcal{H}}$，而$k(\cdot, x) - k(\cdot, y)$的范数平方为$k(x, x) + k(y, y) - 2 k(x, y)$。最后一条结论是把第一个界应用于$f_m - f$得到的。
:::

::: lean prop:krn-evaluation
:::

对于高斯核，第二个界是$|f(x) - f(y)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{2 - 2 k(x, y)}$。范数较小的函数在距离远小于$\sigma$的两点之间变化很小。因此，对范数施加惩罚就是对尺度$\sigma$上的粗糙程度施加惩罚，@sec:krn-representer正是这样使用的。

## 每一个核都有其对应的空间

::: theorem thm:krn-moore-aronszajn (Moore与Aronszajn)
设$k$是$\mathcal{X}$上的正定核。则存在唯一一个$\mathcal{X}$上函数的再生核希尔伯特空间$\mathcal{H}_k$，其再生核为$k$。函数$k(\cdot, x)$（其中$x \in \mathcal{X}$）张成的空间$\mathcal{H}_0$在$\mathcal{H}_k$中稠密。
:::

::: proof
*张成空间上的内积。* 对于$\mathcal{H}_0$中的$f = \sum_i a_i k(\cdot, x_i)$和$g = \sum_j b_j k(\cdot, y_j)$，令
$$ \langle f, g \rangle_0 = \sum_i \sum_j a_i b_j \, k(x_i, y_j) = \sum_j b_j f(y_j) = \sum_i a_i g(x_i) . $$
中间的表达式仅通过$f$的值依赖于它，右边的表达式仅通过$g$的值依赖于它。因此，该数值不依赖于$f$和$g$如何表示为和的形式。它是双线性的且对称的，$\langle f, f \rangle_0 = a^{\mathsf T} K a \ge 0$由@eq:krn-psd决定，且$\langle f, k(\cdot, x) \rangle_0 = f(x)$。对于每个实数$t$、$0 \le \langle f + t g, f + t g \rangle_0$，它关于$t$是二次的，因此其判别式给出$\langle f, g \rangle_0^2 \le \langle f, f \rangle_0 \langle g, g \rangle_0$。结合$g = k(\cdot, x)$，可得$f(x)^2 \le \langle f, f \rangle_0 \, k(x, x)$。所以$\langle f, f \rangle_0 = 0$迫使$f = 0$，而$\mathcal{H}_0$是一个内积空间。@prop:krn-evaluation的界限在$\mathcal{H}_0$中成立。

*柯西序列逐点收敛。* 设$(f_m)$是$\mathcal{H}_0$中的柯西序列。由界得$|f_m(x) - f_l(x)| \le \lVert f_m - f_l \rVert_0 \sqrt{k(x, x)}$，所以$(f_m(x))$是实数中的柯西序列，极限为$f(x)$。我们断言：若逐点极限为$0$，则$\lVert f_m \rVert_0 \to 0$。范数有界，设上界为$B$。给定$\varepsilon > 0$，取$N$使得对$m, l \ge N$有$\lVert f_m - f_l \rVert_0 < \varepsilon$。固定$m \ge N$，写成$f_m = \sum_i a_i k(\cdot, x_i)$。于是
$$ \lVert f_m \rVert_0^2 = \langle f_m, f_m - f_l \rangle_0 + \sum_i a_i f_l(x_i) \le B \varepsilon + \sum_i a_i f_l(x_i) , $$
最后一个和式当$l \to \infty$时趋于0。因此$\lVert f_m \rVert_0^2 \le B \varepsilon$对所有$m \ge N$成立。

*完备化作为函数空间。* 设$\widehat{\mathcal{H}}$为度量空间$\mathcal{H}_0$的完备化，即其柯西序列的等价类（@thm:cmpl-completion-exists）。把$(f_m)$的等价类映到逐点极限$f$。同一等价类中的两个序列之差是范数趋于0的序列，由界可知它们极限相同。极限相同的两个序列之差是极限为0的柯西序列，由前述断言可知它们属于同一等价类。所以该映射良定义且一一对应，并且是线性的。设$\mathcal{H}_k$为它的像，并令$\langle f, g \rangle = \lim_m \langle f_m, g_m \rangle_0$。极限存在，因为由柯西-施瓦茨不等式，
$$ |\langle f_m, g_m \rangle_0 - \langle f_l, g_l \rangle_0| \le \lVert f_m - f_l \rVert_0 \lVert g_m \rVert_0 + \lVert f_l \rVert_0 \lVert g_m - g_l \rVert_0 . $$
极限与代表元无关：如果$(f'_m)$属于$(f_m)$的类，则$|\langle f_m - f'_m, g_m \rangle_0| \le \lVert f_m - f'_m \rVert_0 \lVert g_m \rVert_0 \to 0$，对$g$也同样成立。极限是双线性的、对称的且$\ge 0$，具有$\lVert f \rVert = \lim_m \lVert f_m \rVert_0$，即完备化的距离。若$\lVert f \rVert = 0$，则$(f_m)$的类就是0的类，因此$f = 0$，因为映射到函数是一一对应的。所以这是一个内积空间，$\mathcal{H}_k$是完备的，且$\mathcal{H}_0$，即常数序列的像，在其中稠密。对于$f$，$(f_m)$的极限为$\langle f, k(\cdot, x) \rangle = \lim_m \langle f_m, k(\cdot, x) \rangle_0 = \lim_m f_m(x) = f(x)$。因此$\mathcal{H}_k$是一个RKHS，其核为$k$。

*唯一性。* 设$\mathcal{G}$为一个RKHS，其核为$k$。它包含$\mathcal{H}_0$，具有$\langle k(\cdot, x), k(\cdot, y) \rangle_{\mathcal{G}} = k(x, y)$，因此具有内积$\langle \cdot, \cdot \rangle_0$。$\mathcal{H}_0$的柯西列在$\mathcal{G}$中收敛，且由@prop:krn-evaluation可知，其在$\mathcal{G}$中的极限等于其逐点极限。所以$\mathcal{G}$包含$\mathcal{H}_k$，且具有相同的内积，$\mathcal{H}_k$在$\mathcal{G}$中是闭的，因为它是完备的。设$g \in \mathcal{G}$，令$d$为其到$\mathcal{H}_k$的距离，取$h_m \in \mathcal{H}_k$满足$\lVert g - h_m \rVert_{\mathcal{G}} \to d$。平行四边形法则给出
$$ \tfrac14 \lVert h_m - h_l \rVert^2 = \tfrac12 \lVert g - h_m \rVert^2 + \tfrac12 \lVert g - h_l \rVert^2 - \big\lVert g - \tfrac12 (h_m + h_l) \big\rVert^2 \le \tfrac12 \lVert g - h_m \rVert^2 + \tfrac12 \lVert g - h_l \rVert^2 - d^2 , $$
趋于0。因此$h_m$收敛到某个$h \in \mathcal{H}_k$，且满足$\lVert g - h \rVert = d$。对于$u \in \mathcal{H}_k$和实数$t$，有$\lVert g - h - t u \rVert^2 \ge d^2$，所以$\langle g - h, u \rangle_{\mathcal{G}} = 0$。由$u = k(\cdot, x)$可得，对每个$x$都有$(g - h)(x) = 0$。因此$g = h \in \mathcal{H}_k$，并且$\mathcal{G} = \mathcal{H}_k$。
:::

::: lean thm:krn-moore-aronszajn
:::

该定理回答了@sec:krn-opening的问题。函数$k$是某个特征映射的内积，当且仅当它是正定核，且$\varphi(x) = k(\cdot, x) \in \mathcal{H}_k$就是它的特征映射。

## Mercer定理

在紧区间上，连续核有一个由特征函数构成的特征映射，正如由谱定理，Gram矩阵有一个由特征向量构成的表示。

::: theorem thm:krn-mercer (梅瑟尔) {lean="none: Mathlib has no spectral theorem for a compact self-adjoint integral operator on L^2 with continuous eigenfunctions, on which the series of Mercer rests"}
设$k$是定义在$[a, b]$上的连续正定核，并对连续函数$f$令$T f(x) = \int_a^b k(x, y) f(y) \, dy$。存在数$\mu_1 \ge \mu_2 \ge \dots \ge 0$和连续函数$e_1, e_2, \dots$，满足$T e_j = \mu_j e_j$，且当$j = l$时$\int_a^b e_j e_l = 1$，否则为$0$，使得
$$ k(x, y) = \sum_j \mu_j \, e_j(x) \, e_j(y) , $$
其中级数在$[a, b] \times [a, b]$上绝对且一致收敛。
:::

Mercer于1909年证明了该定理@mercer1909。它给出了到平方可和序列的特征映射$\varphi(x) = (\sqrt{\mu_j} \, e_j(x))_j$。我们后面不再使用它。

## 链接：希尔伯特空间 {#sec:krn-link-n6 link=N6}

N6 将完备内积空间称为希尔伯特空间，并证明了一个关于它的两个事实，本节在特殊情况下用到了它们。每个闭子空间都有正交投影，这正是上面唯一性部分中用平行四边形法则所作的论证。并且，每个连续线性泛函$\ell$都具有$\ell(f) = \langle f, g \rangle$的形式，其中$g$，这由 Riesz 表示定理得出。

有了这些事实，就有了一个更简短的定义。RKHS 是$\mathcal{X}$上的函数构成的希尔伯特空间，其中每个求值$f \mapsto f(x)$都是连续的。于是 Riesz 定理给出表示在$x$处求值的函数$k(\cdot, x)$，再现性质就是它的定义方程。@prop:krn-evaluation是逆命题。

::: check chk:krn-rkhs
1. 在线性核的线性函数空间中，求$f(x) = 3 x_1 - 4 x_2$在$\mathbb{R}^2$上的$\lVert f \rVert_{\mathcal{H}}$，并在$x = (1, 1)$处验证@prop:krn-evaluation。
2. 设$f = k(\cdot, x_1) - k(\cdot, x_2)$，其中高斯核宽度为1，$x_1 = 0$和$x_2 = 1$在直线上。求$\lVert f \rVert_{\mathcal{H}}^2$。
3. 为何高斯核的RKHS中的每一个函数都必须有界？
:::
