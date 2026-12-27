---
title: 自伴算子与正规算子
---

在A2中，自伴矩阵的特征值是实数（@thm:cip-self-adjoint-real），正规矩阵在标准正交基下是对角的。在希尔伯特空间中，第一个结论对谱成立，第二个结论的两条推论对正规算子成立。本节中$H \ne \{0\}$是复希尔伯特空间，且$T \in B(H)$。与A2一样，$T$是自伴的，当且仅当$T^* = T$；是正规的，当且仅当$T^* T = T T^*$。

## 数值域

$\langle x, T x \rangle$在单位向量上的取值可确定谱的位置，正如在 A2 中它们确定矩阵特征值的位置。

::: definition def:sptr-numerical-range (数值域)
**算子**$T$的数值范围是集合
$$ W(T) = \{ \langle x, T x \rangle : x \in H, \ \lVert x \rVert = 1 \} . $$
:::

::: lean def:sptr-numerical-range
:::

由柯西-施瓦茨不等式，$W(T)$位于半径为$\lVert T \rVert$的闭圆盘内。每个特征值$z$都在$W(T)$内：对单位特征向量$x$，有$\langle x, T x \rangle = z$。若$T$是自伴的，则$\langle x, T x \rangle = \langle T x, x \rangle$，这正是$\langle x, T x \rangle$的共轭。因此$W(T)$是实数。

托普利茨和豪斯多夫证明了$W(T)$是凸的。对于矩阵，这就是@exr:cip-numerical-range，而@exr:sptr-toeplitz-hausdorff将其推广到有界算子。对于$2 \times 2$矩阵，$W(A)$是以特征值为焦点的实心椭圆（@exr:spec-numerical-range-normal）。@fig:sptr-numerical-range展示了这一点：
$$ A = \begin{pmatrix} i & 2 \\ 0 & 1 \end{pmatrix} , $$
焦点为$i$和$1$。对角线上方的元素$2$是短轴长。对于正规的$2 \times 2$矩阵，椭圆是扁的，$W(A)$是两特征值之间的线段。对任意正规矩阵，$W(A)$是特征值的凸包，因为$x$的坐标$y_j$在特征向量的标准正交基下满足$\langle x, A x \rangle = \sum_j \lambda_j |y_j|^2$。

::: figure fig:sptr-numerical-range {fig=n7-sptr-numerical-range width=0.55}
上三角矩阵$A$的数值域：对角线为$i$、$1$，上方元素为$2$；这是焦点为$i$、$1$（点）、短轴长为$2$的实心椭圆。边界点（小圆）来自@alg:sptr-numerical-range，角度为$24$。
:::

$W(A)$的边界来自埃尔米特矩阵。对角度$t$，令$G_t = \frac12 (e^{-it} A + e^{it} A^*)$，它是自伴的。则$\operatorname{Re} (e^{-it} \langle x, A x \rangle) = \langle x, G_t x \rangle$。由A1的瑞利商，$\langle x, G_t x \rangle$在单位向量上的最大值是$G_t$的最大特征值$\mu_t$，在特征向量$x_t$处取到。因此$W(A)$位于半平面$\operatorname{Re} (e^{-it} w) \le \mu_t$内，点$\langle x_t, A x_t \rangle$在其边界上。

::: algorithm alg:sptr-numerical-range (数值范围的边界)
1. 给定复数$n \times n$矩阵$A$和角度个数$m$
2. 对于$k = 0, \dots, m - 1$：设$t = 2 \pi k/m$和$G_t = \frac12 (e^{-it} A + e^{it} A^*)$
3. 用幂法在$G_t + c I$上求$G_t$的最大特征值对应的单位特征向量$x$，其中$c$是$G_t$的弗罗贝尼乌斯范数
4. 返回 $p_k = \langle x, A x \rangle$
:::

```go file=examples/N7/spectrum/spectrum.go region=numerical-range
p := make([]complex128, m)
for k := 0; k < m; k++ {
    t := 2 * math.Pi * float64(k) / float64(m)
    h := rotatedHermitian(a, t)
    x := topVector(h, frobenius(h))
    p[k] = inner(x, apply(a, x))
}
```

平移$c I$使$G_t + c I$的所有特征值至少为$0$，因此幂法能找出最大特征值。对于行为$(0, 1)$和$(0, 0)$的若尔当块，点$p_k$的模在舍入误差范围内为$\frac12$。

## 自伴算子

::: theorem thm:sptr-self-adjoint (自伴算子的谱)
设$T \in B(H)$为自伴算子，并设
$$ a = \inf \{ \langle x, T x \rangle : \lVert x \rVert = 1 \} , \qquad b = \sup \{ \langle x, T x \rangle : \lVert x \rVert = 1 \} . $$
然后 $\sigma(T) \subseteq [a, b]$，且 $a$ 和 $b$ 均在 $\sigma(T)$ 中。特别地，$\sigma(T)$ 是实数。
:::

::: lean thm:sptr-self-adjoint
:::

@exr:sptr-self-adjoint给出了证明，其中的下界为$\lVert (z - T) x \rVert \ge \operatorname{dist}(z, [a, b]) \, \lVert x \rVert$。

对于对称$2 \times 2$矩阵，数$a$和$b$是两个特征值。@fig:sptr-self-adjoint显示行为$(2, 1)$和$(1, 0)$的矩阵。在单位向量$x = (\cos\theta, \sin\theta)$上，
$$ \langle x, T x \rangle = 2 \cos^2\theta + 2 \sin\theta \cos\theta = 1 + \cos 2\theta + \sin 2\theta = 1 + \sqrt2 \, \sin \Big( 2\theta + \frac{\pi}{4} \Big) . $$
所以$a = 1 - \sqrt2$和$b = 1 + \sqrt2$是$\lambda^2 - 2\lambda - 1 = 0$的根。

::: figure fig:sptr-self-adjoint {fig=n7-sptr-self-adjoint width=0.8}
对于$0 \le \theta \le \pi$，对称矩阵（行$(2, 1)$、$(1, 0)$）在单位向量$x = (\cos\theta, \sin\theta)$上的值$\langle x, T x \rangle$。虚线表示最小值$a$和最大值$b$，圆点标出取到极值的角。
:::

乘法算子$M$是自伴的；当$\lVert f \rVert = 1$时，$\langle f, M f \rangle = \int_0^1 x |f(x)|^2 \, dx$∈$[0, 1]$。因此由$\sigma(M) \subseteq [0, 1]$得@thm:sptr-self-adjoint。@fig:sptr-approximate的近似特征向量移到任意$z \in [0, 1]$上，给出另一方向的包含关系。所以$\sigma(M) = [0, 1]$再次成立，这次无需计算逆。

::: proposition prop:sptr-numerical-norm (由数值域得到范数)
设$T \in B(H)$为自伴算子，则$\lVert T \rVert = \sup \{ |\langle x, T x \rangle| : \lVert x \rVert = 1 \}$。
:::

::: proof
设$c$为上确界。则$c \le \lVert T \rVert$由柯西-施瓦茨不等式可得，且$|\langle u, T u \rangle| \le c \lVert u \rVert^2$对所有$u$成立。设$x$和$y$为单位向量。由于$\langle x, T y \rangle = \langle T x, y \rangle$是$\langle y, T x \rangle$的共轭，
$$ \langle x + y, T (x + y) \rangle - \langle x - y, T (x - y) \rangle = 2 \langle y, T x \rangle + 2 \langle x, T y \rangle = 4 \operatorname{Re} \langle y, T x \rangle . $$
由平行四边形法则可知，左边的模至多为 $c (\lVert x + y \rVert^2 + \lVert x - y \rVert^2) = 4 c$。若 $T x \ne 0$，取 $y = T x/\lVert T x \rVert$。则 $\operatorname{Re} \langle y, T x \rangle = \lVert T x \rVert \le c$。因此 $\lVert T \rVert \le c$。
:::

::: lean prop:sptr-numerical-norm
:::

## 正规算子

一个自伴算子是正规的，幺正算子也是如此，具有$U^* U = U U^* = I$。一个正规算子与正规矩阵共享两个事实。

::: theorem thm:sptr-normal-radius (正规算子)
设$T \in B(H)$是正规的。

1. 对每个$x \in H$，$\lVert T x \rVert = \lVert T^* x \rVert$，且对每个$z \in \mathbb{C}$，$\ker (z - T) = \ker (\overline{z} - T^*)$。
2. $T$没有残差谱。
3. $\lVert T^2 \rVert = \lVert T \rVert^2$，且$r(T) = \lVert T \rVert$。
:::

::: proof
第一部分，$\lVert T x \rVert^2 = \langle T x, T x \rangle = \langle x, T^* T x \rangle = \langle x, T T^* x \rangle = \lVert T^* x \rVert^2$。算子$z - T$的伴随算子是$\overline{z} - T^*$，且它是正规的，因为$z - T$与$\overline{z} - T^*$的乘积都等于$|z|^2 - \overline{z} T - z T^* + T^* T$。所以$\lVert (z - T) x \rVert = \lVert (\overline{z} - T^*) x \rVert$，且两个核相等。

第二部分中，设$z - T$是一一的。由第一部分可知，$\overline{z} - T^*$是一一的，因此$z - T$的值域由@prop:sptr-kernel-range可知是稠密的。所以$z \notin \sigma_r(T)$。

第三部分，将第一部分应用于向量$T x$：$\lVert T^2 x \rVert = \lVert T^* T x \rVert$。所以由@thm:sptr-adjoint得$\lVert T^2 \rVert = \lVert T^* T \rVert = \lVert T \rVert^2$。每个$T$的幂都是正规的，因此由归纳法得$\lVert T^{2^k} \rVert = \lVert T \rVert^{2^k}$。沿这些幂$n = 2^k$，格尔福德公式（@thm:sptr-gelfand）给出$r(T) = \lVert T \rVert$。
:::

::: lean thm:sptr-normal-radius
:::

对于自伴算子$M$，这得到$r(M) = \lVert M \rVert = 1$。对于$V$，它给出一个判别准则：$r(V) = 0 < 2/\pi = \lVert V \rVert$，因此$V$不是正规算子。右移算子也不是正规的，因为$S^* S = I$和$S S^* \ne I$，事实上它具有残余谱。

::: check chk:sptr-self-adjoint
1. 求对角矩阵的$W(T)$，该矩阵的元素为$1$和$i$。
2. 设 $T = S + S^*$ 在 $\ell^2$ 上。证明 $T$ 是自伴算子，并且 $\sigma(T) \subseteq [-2, 2]$。
3. 求@thm:sptr-self-adjoint对$T = M^2$的$a$和$b$。
:::
