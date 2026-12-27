---
title: 规则与例题
---

熵在取幂、取逆、乘积和扩张时遵循相应的规则。

::: proposition prop:kse-rules (系统的熵的规则)
1. 对$k \ge 1$，$h_\mu(T^k) = k \, h_\mu(T)$。
2. 如果$T$可逆，则$h_\mu(T^{-1}) = h_\mu(T)$。
3. $h_{\mu \times \nu}(T \times S) = h_\mu(T) + h_\nu(S)$.
4. 一个标准系统的自然扩展具有与该系统相同的熵。
:::

::: proof
*第一部分.* 设$\xi$为一个有限划分，且设$\zeta = \xi_0^{k-1}$。$T^{-kj}\zeta$与$j < n$的连接是$\xi_0^{kn-1}$，因此$h_\mu(T^k, \zeta) = \lim_n \frac1n H(\xi_0^{kn-1}) = k \, h_\mu(T, \xi)$。故$h_\mu(T^k) \ge k \, h_\mu(T)$。由于$\zeta$细化$\xi$，也有$h_\mu(T^k, \xi) \le h_\mu(T^k, \zeta) = k \, h_\mu(T, \xi)$。这给出了另一个不等式。

*第二部分.* $\xi, T\xi, \dots, T^{n-1}\xi$的连接是$T^{n-1}(\xi_0^{n-1})$，且$T^{n-1}$保持测度。

*第三部分.* 设$\xi$是$X$的有限划分，$\eta$是$Y$的有限划分，令$\xi \times \eta$为由集合$A \times B$组成的划分。$n$步的连接是$\xi_0^{n-1} \times \eta_0^{n-1}$。它是两个相互独立的划分的连接，这两个划分的熵分别为$H(\xi_0^{n-1})$和$H(\eta_0^{n-1})$。所以
$$ h(T \times S, \xi \times \eta) = h_\mu(T, \xi) + h_\nu(S, \eta) , $$ {#eq:kse-product}
而这些划分的上确界是$h_\mu(T) + h_\nu(S)$，它可能有限，也可能无限。我们来证明这些划分就足够了。设$\zeta$是$X \times Y$的一个有限划分。由可数多个生成元生成的σ-代数中的集合属于这些生成元所生成的σ-代数，因为具有这一性质的集合构成一个σ-代数。因此存在矩形$A_i \times B_i$（$i = 1, 2, \dots$），使得$\zeta$的各单元属于这些矩形所生成的σ-代数。设$\xi_n$是由$A_1, \dots, A_n$生成的有限划分，$\eta_n$是由$B_1, \dots, B_n$生成的划分。由@thm:kse-entropy-rules得$H(\zeta \mid \xi_n \times \eta_n) \to 0$。@prop:kse-rate的第3部分给出$h(T \times S, \zeta) \le h_\mu(T) + h_\nu(S)$。

*第四部分.* 设$\varphi : \widehat{X} \to X$为因子映射。由@prop:kse-invariant，$\widehat{T}$的熵至少等于$T$的熵。标准空间的博雷尔集由可数多个集合生成，因此存在$X$的有限划分$\eta_1, \eta_2, \dots$，它们生成$\mathcal{B}$，且$\eta_{n+1}$细化$\eta_n$。设$\zeta_n$是$\widehat{T}^j \varphi^{-1} \eta_n$在$0 \le j \le n$下的连接。则$\zeta_{n+1}$细化$\zeta_n$，且由@thm:mps-natural-extension的第3部分，这些划分生成$\widehat{X}$的博雷尔集。由于$\zeta_n = \widehat{T}^n \varphi^{-1}\big( (\eta_n)_0^n \big)$，
$$ h(\widehat{T}, \zeta_n) = h\big( \widehat{T}, \varphi^{-1} ((\eta_n)_0^n) \big) = h_\mu\big( T, (\eta_n)_0^n \big) = h_\mu(T, \eta_n) \le h_\mu(T) . $$
由@thm:kse-kolmogorov-sinai的第3部分，左边趋于$h(\widehat{T})$。
:::

由第3部分，与旋转作乘积后熵不变。所以在熵上看不出系统内部是否含有旋转。

## 环面的自同构

找一个适合猫映射的生成器并不容易。接下来的证明不需要这样的生成器。它测量一个小盒子被拉伸的程度。

::: proposition prop:kse-cat (二维环面的双曲自同构)
设$A$是整数$2 \times 2$矩阵，满足$\det A = \pm 1$，且其特征值的绝对值都不等于$1$。设$\lambda$为满足$\lvert \lambda \rvert > 1$的特征值。则$\mathbb{T}^2$上的自同构$T_A$的熵为$h_m(T_A) = \log \lvert \lambda \rvert$。
:::

::: proof
特征值$\lambda$和$\pm \lambda^{-1}$是实数，因为两个共轭复特征值的积为$\pm 1$，所以它们的绝对值都是$1$。设$u, s$是它们对应的单位特征向量。记$v = au + bs$和$\lVert v \rVert = \max(\lvert a \rvert, \lvert b \rvert)$。则$A$把$\lvert a \rvert$乘以$\lvert \lambda \rvert$，把$\lvert b \rvert$乘以$\lvert \lambda \rvert^{-1}$。记作$L = \lvert \lambda \rvert$。对$N = 2^i$，设$\xi_N$是把$\mathbb{T}^2$分成$N^2$个正方形的划分。这些划分一个比一个细，并且生成博雷尔集。

*下界。* 取$\delta > 0$足够小，使$0$是唯一满足$\lVert v \rVert \le (L + 1) \delta$的整数向量。取$N$足够大，使同一个正方形中的两点之差对应的向量满足$\lVert v \rVert \le \delta$。设$x$和$y$在$\xi_0^{n-1}$的同一格中，其中$\xi = \xi_N$。对$0 \le j < n$，设$v_j$是满足$\lVert v_j \rVert \le \delta$且$T_A^j y = T_A^j x + v_j$在环面上的向量。向量$A v_j - v_{j+1}$是整数向量，且$\lVert A v_j - v_{j+1} \rVert \le (L + 1) \delta$。所以$v_{j+1} = A v_j$，且$v_{n-1} = A^{n-1} v_0$。$v_0$的第一个坐标$a$满足$L^{n-1} \lvert a \rvert \le \delta$。所以$y - x$位于边长为$2 \delta L^{-(n-1)}$和$2 \delta$的平行四边形内，且
$$ m\big( \xi_0^{n-1}(x) \big) \le 4 \delta^2 L^{-(n-1)} \qquad \text{for each } x . $$ {#eq:kse-cat-cell}
取 $-\log$ 并积分：$H(\xi_0^{n-1}) \ge (n - 1) \log L - \log(4 \delta^2)$。因此 $h_m(T_A) \ge \log L$。

*上界。* 固定$N \ge 2$和$\xi = \xi_N$。取$\delta > 0$，使环面上任意一个满足$\lVert v \rVert \le \delta$的点集至多与$\xi_N$的$4$个正方形相交。对$n \ge 1$，用边长为$\delta L^{-n}$、方向为$u$，以及边长为$\delta$、方向为$s$的平行四边形网格覆盖单位正方形$[0, 1)^2$。至多需要$C L^n$个，且$C$与$n$无关。它们把单位正方形分成$\mathbb{T}^2$的一个划分$\zeta_n$的各个格子。对$0 \le j < n$，$\zeta_n$的一个格子在$T_A^j$下的像是边长为$\delta L^{j-n}$和$\delta L^{-j}$的平行四边形内的一个平行四边形。这两条边都不超过$\delta$。所以这个像至多与$4$个正方形相交，$\zeta_n$的一个格子至多与$T_A^{-j}\xi$的$4$个格子相交。由此得到
$$ H(\xi_0^{n-1}) \le H(\zeta_n) + \sum_{j=0}^{n-1} H(T_A^{-j}\xi \mid \zeta_n) \le \log C + n \log L + n \log 4 . $$ {#eq:kse-cat-upper}
每个 $N$ 对应一个 $h_m(T_A, \xi_N) \le \log L + \log 4$，$h_m(T_A) \le \log L + \log 4$ 由 @thm:kse-kolmogorov-sinai 的第 3 部分得出。

常数$\log 4$在取幂后消失。矩阵$A^k$以特征值$\lambda^k$满足这些条件。所以$k \, h_m(T_A) = h_m(T_A^k) \le k \log L + \log 4$。两边除以$k$，并令$k \to \infty$。
:::

::: example ex:kse-cat (猫映射)
行向量为$(2, 1)$和$(1, 1)$的矩阵有$\lambda = \frac{3 + \sqrt 5}{2}$。所以猫映射的熵为$\log \frac{3 + \sqrt 5}{2} = 0.9624$。行向量为$(3, 1)$和$(2, 1)$的矩阵的迹为$4$，且$\lambda = 2 + \sqrt 3$，所以它的熵为$1.3170$。这两个自同构都有可数勒贝格谱（@thm:kpm-lebesgue），但它们不同构。
:::

## 诱导映射

对于正测度的集合$A$，$T_A$是诱导变换：首次返回到$A$的变换；它所带的测度为$\mu_A = \mu(\cdot \cap A) / \mu(A)$。由卡茨定理，$T_A$的每一步平均对应$T$的$1/\mu(A)$步。所以它应携带$1/\mu(A)$倍的信息。对遍历可逆系统，这是对的：
$$ h_{\mu_A}(T_A) = \frac{h_\mu(T)}{\mu(A)} . $$ {#eq:kse-abramov}
这就是阿布拉莫夫公式@abramov1959。@exr:kse-abramov证明了它在标准空间中的情形。

::: check chk:kse-rules
1. 计算猫映射的平方、它的逆映射、以及它与旋转的乘积的熵。
2. 行向量为$(1, 1)$和$(1, 0)$的矩阵的行列式是$-1$。其自同构的熵是多少？它与猫映射有何关系？
3. 为何@prop:kse-cat中下界证明对具有特征值$1$和$1$的矩阵不成立？
:::
