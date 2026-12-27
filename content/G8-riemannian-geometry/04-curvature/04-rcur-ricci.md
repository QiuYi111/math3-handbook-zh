---
title: 里奇曲率与分解
---

::: definition def:rcur-ricci (里奇曲率与标量曲率)
**瑞奇曲率**是双线性形式$\operatorname{Ric}(Y, Z) = \operatorname{tr} \big( X \mapsto R(X, Y) Z \big)$，**标量曲率**是它的迹。在$T_pM$的正交基中
$$ \operatorname{Ric}(Y, Z) = \sum_i \langle R(e_i, Y) Z, e_i \rangle , \qquad \operatorname{scal} = \sum_j \operatorname{Ric}(e_j, e_j) . $$ {#eq:rcur-ricci}
**爱因斯坦度规**是指满足$\operatorname{Ric} = \lambda g$的度规，其中$\lambda$为常数。
:::

由@prop:rcur-symmetries的第3部分可知，形式$\operatorname{Ric}$是对称的。若$e_1 = v$是单位向量，则
$$ \operatorname{Ric}(v, v) = \sum_{i \ge 2} K(e_i, v) , \qquad \operatorname{scal} = \sum_{i \ne j} K(e_i, e_j) . $$ {#eq:rcur-averages}
所以$\operatorname{Ric}(v, v)$等于$n - 1$乘以包含$v$的各平面上$K$的平均值，而标量曲率是对所有配对求和。对于$n = 2$，它们是$\operatorname{Ric} = K g$和$\operatorname{scal} = 2K$。对于常曲率$k$，得$\operatorname{Ric} = (n-1) k \, g$和$\operatorname{scal} = n(n-1) k$。

::: example ex:rcur-einstein-product (一个具有不同平面的爱因斯坦度量)
在$S^2 \times S^2$中，从两个因子取正交归一基$e_1, e_2, f_1, f_2$。只有$e_1, e_2$和$f_1, f_2$的平面曲率为$1$，其余四个平面的曲率为$0$。所以$\operatorname{Ric}(e_i, e_i) = \operatorname{Ric}(f_i, f_i) = 1$。混合项也为零，因为$R$是两个因子张量之和。因此$\operatorname{Ric} = g$。该度量是爱因斯坦度量，但截面曲率取遍从$0$到$1$的所有值。对$n = 3$而言，这不可能发生（@exr:rcur-einstein-three）。
:::

## 第二个贝奇恒等式

导数$\nabla R$和$\nabla \operatorname{Ric}$由@prop:lcc-induced的乘积法则定义。所以$(\nabla_X R)(Y, Z)W$等于$\nabla_X (R(Y, Z) W)$减去分别在$Y$、$Z$和$W$处作用$\nabla_X$的三项。$\operatorname{Ric}$的散度是$1$形式$(\operatorname{div} \operatorname{Ric})(Z) = \sum_i (\nabla_{e_i} \operatorname{Ric})(e_i, Z)$。

::: theorem thm:rcur-bianchi (第二贝奇恒等式)
对于某点处的所有向量$X, Y, Z, W$
$$ (\nabla_X R)(Y, Z) W + (\nabla_Y R)(Z, X) W + (\nabla_Z R)(X, Y) W = 0 . $$ {#eq:rcur-bianchi}
因此 $\operatorname{div} \operatorname{Ric} = \frac{1}{2} \, d \operatorname{scal}$。
:::

::: proof
取$p$处的正常坐标（@prop:rgeo-normal-coordinates）。在$p$处有$g_{ij} = \delta_{ij}$和$\nabla_i \partial_j = 0$。由线性性，令$X, Y, Z, W$为$\partial_i, \partial_j, \partial_k, \partial_l$。在$p$处，$\nabla R$中的三个额外项消失，所以
$$ (\nabla_i R)(\partial_j, \partial_k) \partial_l = \nabla_i \nabla_j \nabla_k \partial_l - \nabla_i \nabla_k \nabla_j \partial_l \quad \text{at } p . $$
把两个循环项相加，并按最后一个下标把六个乘积归并。以$\nabla_k$结尾的两项是$\nabla_i \nabla_j \nabla_k \partial_l - \nabla_j \nabla_i \nabla_k \partial_l = R(\partial_i, \partial_j)(\nabla_k \partial_l)$。这就是$p$处的$0$，因为$R$是张量，且在$p$处$\nabla_k \partial_l = 0$。其余两对因同样的原因消失。

对于第二个结论，记$\nabla_{\partial_m} R$在$p$处的分量为$R_{ijkl;m}$。由@eq:rcur-ricci，得$\operatorname{Ric}_{jk} = \sum_i R_{ijki}$。在$R_{jkli;i} + R_{kili;j} + R_{ijli;k} = 0$中取$l = k$，并对$i$和$k$求和。协变导数与求迹可交换，因为$\nabla g = 0$。由对称性得$\sum_k R_{jkki} = \operatorname{Ric}_{ji}$、$\sum_{i,k} R_{kiki} = -\operatorname{scal}$和$\sum_i R_{ijki} = \operatorname{Ric}_{jk}$。所以$\sum_i \operatorname{Ric}_{ij;i} - \partial_j \operatorname{scal} + \sum_k \operatorname{Ric}_{jk;k} = 0$。两个和相等，且每个都是$\operatorname{div} \operatorname{Ric}$的第$j$个分量。
:::

对于$n \ge 3$，即使只要求$\lambda$是函数，它也必为常数。这就是**舒尔曲率定理**。

::: theorem thm:rcur-schur (舒尔定理)
设$M$连通，且$n \ge 3$。

1. 若$\operatorname{Ric} = \lambda g$对一个函数$\lambda \colon M \to \mathbb{R}$成立，则$\lambda$为常数，且$g$是爱因斯坦度量。
2. 如果在每一点所有平面具有相同的截曲率$k(p)$，则$k$为常数。
:::

::: proof
对于 1，取迹：$\operatorname{scal} = n\lambda$。由于 $\nabla g = 0$，我们有 $(\operatorname{div}(\lambda g))(Z) = \sum_i (e_i \lambda) \langle e_i, Z \rangle = d\lambda(Z)$。所以 @thm:rcur-bianchi表示为 $d\lambda = \frac{n}{2} \, d\lambda$。对于 $n \ne 2$，这给出 $d\lambda = 0$，且在连通流形上 $\lambda$是常数。

对于第2题，@cor:rcur-constant得出$\operatorname{Ric} = (n-1) k \, g$。由第1题可知，函数$(n-1)k$是常数。
:::

两个条件都是必需的。对于$n = 2$，条件2的假设是空的。在两个半径不同且不相交的球面上（不连通流形），$k$不是常数。

## 曲率算子

由对称性 1 和 3 可知，存在一个线性映射$\hat{R} \colon \Lambda^2 T_pM \to \Lambda^2 T_pM$，满足
$$ \langle \hat{R}(x \wedge y), z \wedge w \rangle = R(x, y, w, z) , \qquad \langle x \wedge y, z \wedge w \rangle = \langle x, z \rangle \langle y, w \rangle - \langle x, w \rangle \langle y, z \rangle . $$ {#eq:rcur-operator}
这是**曲率算子**。它是对称的，因此具有正交归一的特征向量基。对于正交归一的$x, y$，有$K(x, y) = \langle \hat{R}(x \wedge y), x \wedge y \rangle$。所以，在$p$处的截面曲率介于$\hat{R}$的最小和最大特征值之间。对于常数曲率$\hat{R} = k \cdot 1$。在$S^2 \times S^2$中，特征值为$1, 1, 0, 0, 0, 0$。对于$n \ge 4$，并非每一个单位向量都可表示为$\Lambda^2 T_pM$的乘积$x \wedge y$，因此截面曲率未必达到两个极值特征值。

## 张量的三部分

$\operatorname{Ric}$对$R$知道多少？设$h, k$是$V$上的对称双线性形式，令
$$ (h \odot k)(x, y, z, w) = h(x, w) k(y, z) + h(y, z) k(x, w) - h(x, z) k(y, w) - h(y, w) k(x, z) . $$ {#eq:rcur-odot}
这种形式属于$\mathcal{R}(V)$。常曲率$c$意味着$R = \frac{c}{2} \, g \odot g$。

::: proposition prop:rcur-decomposition (标量部分、里奇部分和韦伊部分)
设$n \ge 3$。存在唯一的对称形式$P$，以及唯一的$W \in \mathcal{R}(T_pM)$，其里奇形式为$0$，满足
$$ R = P \odot g + W , \qquad P = \frac{1}{n-2} \Big( \operatorname{Ric} - \frac{\operatorname{scal}}{2(n-1)} \, g \Big) . $$ {#eq:rcur-decomposition}
这类形式的$W$构成一个维度为$\frac{1}{12} n(n+1)(n+2)(n-3)$的空间。它对$n = 3$是$0$的，对$n = 4$是$10$的。
:::

::: proof
设$\operatorname{Ric}(T)$为$T \in \mathcal{R}(T_pM)$的里奇形式。对对称的$h$，在$h \odot g$中代入$x = w = e_i$，再求和。得到
$$ \operatorname{Ric}(h \odot g) = (\operatorname{tr} h) \, g + n h - h - h = (\operatorname{tr} h) \, g + (n-2) h . $$ {#eq:rcur-ricci-odot}
如果这是$0$，那么它的迹$(2n - 2) \operatorname{tr} h$是$0$，因此$\operatorname{tr} h = 0$和$h = 0$对$n \ge 3$成立。故$h \mapsto \operatorname{Ric}(h \odot g)$是从对称形式到自身的单射线性映射，且是双射。所以恰好有一个$P$具有$\operatorname{Ric}(P \odot g) = \operatorname{Ric}$，然后$W = R - P \odot g$成立。给定的$P$具有$\operatorname{tr} P = \frac{\operatorname{scal}}{2(n-1)}$，而@eq:rcur-ricci-odot证实了这一点。

因此，从$\mathcal{R}(T_pM)$到对称形式的映射$\operatorname{Ric}$是满射。其核的维数为$\frac{1}{12} n^2(n^2 - 1) - \frac{1}{2} n(n+1) = \frac{1}{12} n(n+1)(n^2 - n - 6)$，且$n^2 - n - 6 = (n+2)(n-3)$。
:::

$W$部分是**韦伊曲率张量**。我们可以再次将$P$分解，一部分是$g$的倍数，另一部分的迹为$0$。记$\operatorname{Ric}_0 = \operatorname{Ric} - \frac{\operatorname{scal}}{n} \, g$
$$ R = \frac{\operatorname{scal}}{2n(n-1)} \, g \odot g + \frac{1}{n-2} \operatorname{Ric}_0 \odot \, g + W . $$ {#eq:rcur-three-parts}
一个度量是爱因斯坦度量当且仅当第二部分是$0$，且$\operatorname{scal}$为常数。对于$n = 3$，我们有$W = 0$，因此$\operatorname{Ric}$决定了$R$。对于$n \ge 4$则不然：$S^2 \times S^2$和一个合适半径的球面都具有$\operatorname{Ric} = g$。第4.7节表明，变化$g \mapsto e^{2u} g$仅将$W$乘以$e^{2u}$。

::: check chk:rcur-ricci
1. 计算$S^2 \times \mathbb{R}$的$\operatorname{Ric}$和$\operatorname{scal}$。它是爱因斯坦度量吗？
2. 哪个半径的球有$S^4(r)$和$\operatorname{Ric} = g$？
3. @thm:rcur-schur的证明在哪里用到了$n \ne 2$？
:::
