---
title: 伴随算子
---

在A2中，有限维内积空间之间线性映射的伴随算子来自泛函的 Riesz 向量（@thm:cip-adjoint-exists）。同样的构造也适用于希尔伯特空间之间的有界算子，只是用 Riesz-Fréchet 定理（@thm:hilb-riesz-frechet）代替 Riesz 向量。本节中，$H_1$和$H_2$是复希尔伯特空间。

## 希尔伯特空间中的伴随算子

设$T \in B(H_1, H_2)$，$y \in H_2$。泛函$x \mapsto \langle y, T x \rangle$在$H_1$上是线性的；由于$|\langle y, T x \rangle| \le \lVert y \rVert \lVert T \rVert \lVert x \rVert$，它也是有界的。

::: definition def:sptr-hilbert-adjoint (希尔伯特空间中的伴随算子)
设$T \in B(H_1, H_2)$。对每个$y \in H_2$，令$T^* y$为$H_1$中满足下式的唯一向量：
$$ \langle T^* y, x \rangle = \langle y, T x \rangle \quad \text{for all } x \in H_1 , $$ {#eq:sptr-adjoint}
由@thm:hilb-riesz-frechet可知它存在。映射$T^* \colon H_2 \to H_1$称为$T$的**希尔伯特空间伴随算子**。
:::

::: lean def:sptr-hilbert-adjoint
:::

对@eq:sptr-adjoint取共轭，就得到交换两个位置后同样的等式，即$\langle x, T^* y \rangle = \langle T x, y \rangle$。由$T^* y$的唯一性可知，若一个算子满足@eq:sptr-adjoint而不是$T^*$，它就等于$T^*$。

::: theorem thm:sptr-adjoint (伴随算子的性质)
设$T, T_1, T_2$为有界算子，使下面的和与积都有定义，并设$c \in \mathbb{C}$。

1. $T^*$是线性的且有界，且$\lVert T^* \rVert = \lVert T \rVert$。
2. $(T^*)^* = T$.
3. $(T_1 + T_2)^* = T_1^* + T_2^*$，$(c T)^* = \overline{c} \, T^*$，$(T_1 T_2)^* = T_2^* T_1^*$和$I^* = I$。
4. $\lVert T^* T \rVert = \lVert T \rVert^2$.
5. 如果$T \in B(H_1, H_2)$是双射且有有界逆，那么$T^*$也是，并且$(T^*)^{-1} = (T^{-1})^*$。
:::

::: proof
$T^*$的线性以及第3条的法则都来自@eq:sptr-adjoint中的唯一性，正如A2中（@eq:cip-adjoint-rules）一样。例如，$\langle y, T_1 T_2 x \rangle = \langle T_1^* y, T_2 x \rangle = \langle T_2^* T_1^* y, x \rangle$，所以$T_2^* T_1^*$满足定义$(T_1 T_2)^*$的法则。

对第1条，任取$y \in H_2$。由柯西-施瓦茨不等式，
$$ \lVert T^* y \rVert^2 = \langle T^* y, T^* y \rangle = \langle y, T T^* y \rangle \le \lVert y \rVert \lVert T \rVert \lVert T^* y \rVert . $$
所以$\lVert T^* y \rVert \le \lVert T \rVert \lVert y \rVert$，且$\lVert T^* \rVert \le \lVert T \rVert$。对第2条，交换后的等式$\langle T x, y \rangle = \langle x, T^* y \rangle$说明$T$满足定义$(T^*)^*$的法则。再把第1条用于$T^*$，就得到$\lVert T \rVert = \lVert T^{**} \rVert \le \lVert T^* \rVert$。

对第4条，$\lVert T^* T \rVert \le \lVert T^* \rVert \lVert T \rVert = \lVert T \rVert^2$。反过来，对每个$x \in H_1$，
$$ \lVert T x \rVert^2 = \langle T x, T x \rangle = \langle T^* T x, x \rangle \le \lVert T^* T \rVert \lVert x \rVert^2 , $$
所以$\lVert T \rVert^2 \le \lVert T^* T \rVert$。对第5条，第3条给出$T^* (T^{-1})^* = (T^{-1} T)^* = I$和$(T^{-1})^* T^* = (T T^{-1})^* = I$。
:::

::: lean thm:sptr-adjoint
:::

第4条把范数与乘积及伴随联系起来。第8.6节用它来求正规算子的谱半径。

## 四个算子的伴随算子

$\ell^2$上的右移算子$S$的伴随算子是第3章的左移算子$S^*$。对$x, y \in \ell^2$，
$$ \langle y, S x \rangle = \sum_{k \ge 1} \overline{y_{k+1}} \, x_k = \langle S^* y, x \rangle , \qquad S^* y = (y_2, y_3, \ldots) . $$
乘法 $M$ 满足 $\langle g, M f \rangle = \int_0^1 \overline{g(x)} \, x f(x) \, dx = \langle M g, f \rangle$，因为 $x$ 是实数。所以 $M^* = M$。

::: example ex:sptr-volterra-adjoint ($V$的伴随算子)
设$f, g \in L^2[0, 1]$。函数$\overline{g(x)} f(y)$在三角形$y < x$上是可积的，因为$\int_0^1 \!\! \int_0^1 |g(x)| |f(y)| \, dy \, dx = \lVert g \rVert_1 \lVert f \rVert_1 \le \lVert g \rVert \lVert f \rVert$。由富比尼定理，
$$ \langle g, V f \rangle = \int_0^1 \overline{g(x)} \int_0^x f(y) \, dy \, dx = \int_0^1 \Big( \overline{\int_y^1 g(x) \, dx} \Big) f(y) \, dy . $$
所以$(V^* g)(y) = \int_y^1 g(x) \, dx$，即函数$g$从$y$到$1$的积分。同理，$K$的核$\min(x, y) - x y$是实对称的，并且$K^* = K$。
:::

算子$V^* V$曾在前文第3章中提到。对$f(x) = \cos(\pi x/2)$，
$$ V f(x) = \frac{2}{\pi} \sin \frac{\pi x}{2} , \qquad V^* V f(y) = \frac{2}{\pi} \int_y^1 \sin \frac{\pi x}{2} \, dx = \frac{4}{\pi^2} \cos \frac{\pi y}{2} . $$
所以$\cos(\pi x/2)$是$V^* V$的特征函数，对应的特征值为$4/\pi^2$。由@thm:sptr-adjoint的第4部分可知，$\lVert V \rVert^2 = \lVert V^* V \rVert \ge 4/\pi^2$。结合@ex:bop-volterra-norm，可得$\lVert V^* V \rVert = 4/\pi^2$恰好成立。

## 核与值域

伴随算子把关于$T$的值域的问题转化为关于$T^*$的核的问题，后者通常更容易处理。

::: proposition prop:sptr-kernel-range (核与值域)
设 $T \in B(H_1, H_2)$。则
$$ \ker T^* = T(H_1)^\perp , \qquad \overline{T(H_1)} = (\ker T^*)^\perp . $$
同样的情形也成立：$T$与$T^*$互换时，得到$\ker T = T^*(H_2)^\perp$和$\overline{T^*(H_2)} = (\ker T)^\perp$。
:::

::: proof
一个向量$y \in H_2$属于$\ker T^*$当且仅当$\langle T^* y, x \rangle = 0$对所有$x \in H_1$成立。由@eq:sptr-adjoint可知，这等价于$\langle y, T x \rangle = 0$对所有$x$成立，即$y \in T(H_1)^\perp$。对两边取正交补。由@prop:hilb-perp-perp知，$(T(H_1)^\perp)^\perp$是$T(H_1)$的闭包。后两个公式通过将前两个公式应用于$T^*$得到，因为$T^{**} = T$。
:::

::: lean prop:sptr-kernel-range
:::

所以$T$的值域是稠密的，当且仅当$T^*$是单射。对于右移算子，$\ker S^*$由序列$(x_1, 0, 0, \ldots)$构成；事实也确实如此：$S$的值域是闭子空间$\{ x : x_1 = 0 \}$，其余集由$e_1$张成。对于$V$，$V^* g = 0$给出对所有$y$都有$\int_y^1 g = 0$成立，因此$g = 0$。于是$V$的值域是稠密的，正如@prop:bop-volterra-range用逼近法所发现的那样。

## 巴拿赫空间的伴随算子

一个巴拿赫空间没有内积，但它有对偶空间。A2（@def:dual-map）的对偶映射为每个有界算子提供了一个伴随算子。

::: definition def:sptr-banach-adjoint (巴拿赫空间的伴随算子)
设$X$和$Y$为巴拿赫空间，并设$T \in B(X, Y)$。$T$的**巴拿赫空间伴随算子**是映射$T' \colon Y^* \to X^*$，满足$T' g = g \circ T$，即$(T' g)(x) = g(T x)$。
:::

::: lean def:sptr-banach-adjoint
:::

函数$g \circ T$是线性的且有界，满足$\lVert g \circ T \rVert \le \lVert g \rVert \lVert T \rVert$。因此$T'$是一个有界算子，且$\lVert T' \rVert \le \lVert T \rVert$。事实上$\lVert T' \rVert = \lVert T \rVert$。令$x \in X$，其中$T x \ne 0$。第4.3节的范数泛函在其复形式（@exr:hahn-complex-real）下给出一个$g \in Y^*$，满足$\lVert g \rVert = 1$和$g(T x) = \lVert T x \rVert$。于是$\lVert T x \rVert = |(T' g)(x)| \le \lVert T' \rVert \lVert x \rVert$。

$T'$的运算法则与对偶映射的法则相同：$(T_1 + T_2)' = T_1' + T_2'$、$(T_1 T_2)' = T_2' T_1'$和$(c T)' = c \, T'$，但不取共轭。在希尔伯特空间$H$上，两个伴随算子通过@cor:hilb-dual上的映射$J y = \langle y, \cdot \rangle$相联系。对于$y \in H$和$x \in H$，
$$ (T' J y)(x) = \langle y, T x \rangle = \langle T^* y, x \rangle = (J T^* y)(x) , $$
所以 $T' J = J T^*$。

::: example ex:sptr-shift-ell1 ($\ell^1$的右移)
设$S$是$\ell^1$上的右移算子。由@thm:bop-dual-ell1知，每个$g \in (\ell^1)^*$都对某个$b \in \ell^\infty$有$g(x) = \sum_k b_k x_k$的形式。于是
$$ (S' g)(x) = g(S x) = \sum_{k \ge 1} b_{k+1} x_k . $$
所以$S'$是$\ell^\infty$上的左移算子，即$(b_1, b_2, \ldots) \mapsto (b_2, b_3, \ldots)$。
:::

::: check chk:sptr-adjoint
1. 求$i S$和$S^2$在$\ell^2$上的伴随算子。
2. 计算 $V^* 1$ 和 $V^* V 1$。
3. 设$T \in B(H_1, H_2)$是单射。$T^*$的值域必须是稠密的吗？
:::
