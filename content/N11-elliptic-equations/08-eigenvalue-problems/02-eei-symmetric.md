---
title: 对称算子
---

## 谱定理的应用

设$U \subset \mathbb{R}^n$有界、开且非空。设$A$是对称的，并满足@eq:ewk-elliptic；设$c$有界且可测；设$\rho$可测，并满足$0 < \rho_0 \le \rho \le \rho_1$。我们记
$$ a(u, v) = \int_U \big( A \nabla u \cdot \nabla v + c \, u v \big) \, dx , \qquad \langle u, v \rangle_\rho = \int_U \rho \, u v \, dx . $$ {#eq:eei-forms}
如果存在函数$u \ne 0$∈$H_0^1(U)$，且它满足下面的条件，那么数$\lambda$就是一个*特征值*。
$$ a(u, v) = \lambda \, \langle u, v \rangle_\rho \qquad \text{for all } v \in H_0^1(U) . $$ {#eq:eei-weak}
这个$u$是特征函数。它是$-\operatorname{div}(A \nabla u) + cu = \lambda \rho u$的弱解。$cu$这一项不增加任何代价，而且我们在@sec:eei-stable中需要它。

::: theorem thm:eei-spectrum (对称算子的特征函数)
设$U$、$A$、$c$和$\rho$如上所述。

1. 特征值构成序列$\lambda_1 \le \lambda_2 \le \cdots$，且$\lambda_k \to \infty$。其中每个特征值出现的次数，等于其对应特征子空间的有限维数。对每个$\lambda_k$，存在特征函数$\varphi_k$，满足$\langle \varphi_j, \varphi_k \rangle_\rho = 0$（$j \ne k$）和$\langle \varphi_k, \varphi_k \rangle_\rho = 1$。它们在$L^2(U)$中是完备的。
2. 设$u = \sum_k c_k \varphi_k \in L^2(U)$。则$u \in H_0^1(U)$当且仅当$\sum_k |\lambda_k| c_k^2 < \infty$。此时$a(u, u) = \sum_k \lambda_k c_k^2$，且该级数在$H^1(U)$中收敛。
3. 对每个$k \ge 1$
$$ \lambda_k = \min_{\dim E = k} \ \max_{u \in E, \, u \ne 0} \frac{a(u, u)}{\langle u, u \rangle_\rho} , $$ {#eq:eei-minmax}
其中$E$取遍$H_0^1(U)$中所有维数为$k$的子空间。最小值在$\varphi_1, \dots, \varphi_k$张成的空间上取到。
:::

::: proof
*移位。* 设$K = \frac{1}{\rho_0} \sup c_-$。我们把$c$换成$c + K \rho \ge 0$后，$a(u, u)$增加了$K \langle u, u \rangle_\rho$。特征函数不变，每个特征值增加$K$。所有结论对新问题成立，当且仅当它们对原问题成立。第2部分请注意到$\sum_k c_k^2 < \infty$。于是设$c \ge 0$。

*算子。* 由@prop:psv-poincare，形式$a$是$H_0^1(U)$上的内积，其范数与$H^1(U)$的范数等价。对$u \in L^2(U)$，设$Gu \in H_0^1(U)$为满足$a(Gu, v) = \langle u, v \rangle_\rho$（对一切$v \in H_0^1(U)$，见@thm:ewk-existence）的弱解。$G$是从$L^2(U)$到$H_0^1(U)$的有界算子。设$T$为它在希尔伯特空间$H = H_0^1(U)$上的限制，该空间的内积为$a$。$T$是紧算子，因为$H_0^1(U) \to L^2(U)$是紧的（@thm:esm-rellich-kondrachov）。它是自伴的，因为$a(Tu, v) = \langle u, v \rangle_\rho$在$u$中是对称的，且$v$。对$u \ne 0$，有$a(Tu, u) = \langle u, u \rangle_\rho > 0$，所以$T$的所有特征值都是正的，且$\ker T = \{0\}$。

*第1部分。* $H$是可分的，因为它是$n + 1$个$L^2(U)$的乘积的子空间。由@cor:cst-eigenbasis，它有一个关于$T$的特征向量的完备正交归一系$w_1, w_2, \dots$，对应特征值为$\tau_1 \ge \tau_2 \ge \cdots > 0$。这个系是无限的，因为$H$是无限维的，且$\tau_k \to 0$。按定义，$T w = \tau w$意味着$\langle w, v \rangle_\rho = \tau \, a(w, v)$，对一切$v$成立。所以$w$是$\lambda = \frac1\tau$的特征函数，并且这样能得到全部特征函数。设$\lambda_k = \frac{1}{\tau_k}$，$\varphi_k = \sqrt{\lambda_k} \, w_k$。则
$$ \langle \varphi_j, \varphi_k \rangle_\rho = \sqrt{\lambda_j \lambda_k} \, \tau_j \, a(w_j, w_k) , $$
这是 $1$ 对于 $j = k$，否则是 $0$。$\varphi_k$ 的张成在 $H_0^1(U)$ 中是稠密的，而这个空间在 $L^2(U)$ 中也是稠密的。$\langle \cdot, \cdot \rangle_\rho$ 的范数等价于 $L^2(U)$ 的范数。因此，$\varphi_k$ 是完备的。

*第2部分。* 设$u \in H_0^1(U)$。则$u = \sum_k d_k w_k$在$H$中，且$d_k = a(u, w_k)$，并且$a(u, u) = \sum_k d_k^2$。该级数在$L^2(U)$中也收敛，所以$c_k \sqrt{\lambda_k} = d_k$。由此得到$\sum_k \lambda_k c_k^2 = a(u, u)$。反之，若$\sum_k \lambda_k c_k^2 < \infty$，则$\sum_k \sqrt{\lambda_k} \, c_k w_k$在$H$中收敛。它的极限属于$H_0^1(U)$，且就是$u$，因为该级数在$L^2(U)$中收敛于$u$。

*第3部分。* $T$在$H$中的瑞利商为$\langle u, u \rangle_\rho / a(u, u)$。由@thm:cst-min-max，$\tau_k$等于在$E$上取的（在$E$上的最小值）的最大值，且$w_1, \dots, w_k$张成的空间取到这个最大值。取倒数。
:::

证明与@thm:psv-eigenfunctions的证明相同。其中没有用到$A$或$\partial U$的光滑性。

## 哪些音调会降低

公式@eq:eei-minmax比较两个问题，而无需求解其中一个。

::: corollary cor:eei-monotone (特征值的比较)
1. 设对一切$\xi$，有$A \xi \cdot \xi \le \tilde A \xi \cdot \xi$，且几乎处处有$c \le \tilde c$；两问题具有相同的$\rho$和$U$。则对一切$k$，有$\lambda_k \le \tilde \lambda_k$。
2. 设$c \ge 0$，$\rho \le \tilde \rho$，且两问题具有相同的$A$、$c$和$U$。则对一切$k$，有$\lambda_k \ge \tilde \lambda_k$。
3. 设$\tilde U \subseteq U$是开集且非空，两问题具有相同的$A$、$c$和$\rho$。则对一切$k$，有$\lambda_k(U) \le \lambda_k(\tilde U)$。
:::

::: proof
在第1和第2部分中，@eq:eei-minmax中的商对每个$u$都单调变化，因此它在$E$上的最大值，以及这些最大值的最大值，也朝同一方向变化。第2部分用到了$a(u, u) \ge 0$。第3部分中，$H_0^1(\tilde U)$上的函数经$0$延拓后属于$H_0^1(U)$，且积分保持不变。所以$U$有更多空间$E$可用，其最小值不会更大。
:::

更硬或更小的鼓音调更高，更重的鼓音调更低。这个结论对每一个音调都成立，不只是第一个。当$c = 0$，设$\lambda_k^0$为$-\Delta$在$U$中的特征值。推论和$a_0 |\xi|^2 \le A \xi \cdot \xi \le a_1 |\xi|^2$给出
$$ \frac{a_0}{\rho_1} \, \lambda_k^0 \le \lambda_k \le \frac{a_1}{\rho_0} \, \lambda_k^0 . $$ {#eq:eei-two-sided}
如果$\partial U$是零测集，则韦伊定律（@thm:psv-weyl）表明$\lambda_k$介于$k^{2/n}$的两个正倍数之间。同样，如果同一$U$、同一$\rho$上的两个算子满足$(1 - \varepsilon) A \xi \cdot \xi \le \tilde A \xi \cdot \xi \le (1 + \varepsilon) A \xi \cdot \xi$和$c = \tilde c = 0$，则它们的全部特征值至多相差因子$1 \pm \varepsilon$。所以即使系数不光滑，特征值也是稳定的。

::: example ex:eei-stiff (一半变得更硬)
设$U = (0, 1)$，$\rho = 1$，并令左半区间上$A = 1$，右半区间上$A = \kappa$。@fig:eei-monotone画出了前三个特征值。由第1部分，它们随$\kappa$增大。当$\kappa = 1$时，它们是$9.870$、$39.48$和$88.83$。当$\kappa \to \infty$时，右半区间变成在$x = 1$处固定的刚性杆。左半区间在$x = \frac12$处感受到一个固定端，其特征值$\lambda_k \to 4 k^2 \pi^2$就是$(0, \frac12)$的特征值。由第3部分，这些数是所有$\kappa$的上界。
:::

::: figure fig:eei-monotone {fig=n11-eei-monotone width=0.85}
$-(A u')' = \lambda u$在$(0, 1)$上的前三个特征值随$\kappa$变化的曲线（对数坐标），其中$(0, \frac12)$上$A = 1$，$(\frac12, 1)$上$A = \kappa$。虚线为$\kappa \to \infty$时的极限$4 \pi^2$、$16 \pi^2$和$36 \pi^2$。
:::

## 平滑数据

N9证明了$-\Delta$的特征函数在$U$内部光滑，把边界上的光滑性留给了本卷。

::: proposition prop:eei-regularity (光滑特征函数)
设$u$为如@eq:eei-weak所述的特征函数。

1. 若$A$、$c$和$\rho$在$U$中属于$C^\infty$类，则$u \in C^\infty(U)$，这里允许在零测集上作修改。
2. 若此外$\partial U$属于$C^\infty$类，且$A$、$c$、$\rho$属于$C^\infty(\bar U)$，则$u \in C^\infty(\bar U)$，且在$\partial U$上$u = 0$。
:::

::: proof
函数$u \in H_0^1(U)$是方程$-\operatorname{div}(A \nabla u) + (c - \lambda \rho) u = 0$的弱解。右端项$0$是光滑的。因此第1部分用@thm:edq-interior-smooth，第2部分用@cor:edq-smooth。由@thm:esb-trace-kernel，边界值为$0$。
:::

诀窍是把$\lambda \rho u$移到左边。第4章的定理不要求最后一个系数的符号。如果$A$有跳跃，$\nabla u$也可以有跳跃；第9章给出剩下的结论：对所有有界的$A$，特征函数都是赫尔德连续的。

$\lambda_1$是单重的吗？对$-\Delta$在连通集上，由@prop:psv-first可知是单重的。在连通集上，本节中每个算子都是如此（@exr:eei-simple）。

::: check chk:eei-symmetric
1. @thm:eei-spectrum的证明中哪里用到了$A$的对称性？
2. 设$U$是圆盘，$A = I$，$c = 0$。我们在一个小孔内把$\rho = 1$换成$\rho = 100$。给出新$\lambda_1$的界，且该界对每个小孔都成立。
3. 为什么@cor:eei-monotone的第2部分需要$c \ge 0$？用常数函数$c$和$\rho$举例说明。
4. 正方形$(0, 1)^2$的边界不光滑。其特征函数在闭包上是否光滑？
:::
