---
title: 希尔伯特问题得到解答
---

## 从有界矩阵到光滑函数

回到@sec:edg-opening。能量密度$G$是光滑的，并且满足@eq:edg-convex。由中值定理，$|\nabla G(p)| \le |\nabla G(0)| + a_1 |p|$。因此对有界$U$上的$u \in H^1(U)$，场$\nabla G(\nabla u)$属于$L^2(U)$，而@eq:edg-euler有弱意义：对所有$\varphi \in H_0^1(U)$，$\int_U \nabla G(\nabla u) \cdot \nabla \varphi \, dx = 0$。

::: theorem thm:edg-smooth (变分问题的弱解是光滑的)
设$U \subset \mathbb{R}^n$是开的有界集，且$G \in C^\infty(\mathbb{R}^n)$满足@eq:edg-convex。若$u \in H^1(U)$是$\operatorname{div} \nabla G(\nabla u) = 0$在$U$中的弱解，则$u \in C^\infty(U)$成立。
:::

::: proof
*计划。* 现在还不能对方程求导，所以我们用差商。它们满足系数为$a_0$和$a_1$的线性方程，而@thm:edg-holder使它们霍尔德连续，且常数不依赖于步长$h$。取极限，$\nabla u$是霍尔德连续的。于是@eq:edg-linearized是一个系数霍尔德连续的方程，剩下的由第六章完成。

*差商的方程。* 设$B_{4\rho} \Subset U$是一个球，设$h \ne 0$很小且$v_h = D_k^h u$。对几乎所有的$x \in B_{4\rho}$，令
$$ A_h(x) = \int_0^1 D^2 G \big( (1 - s) \nabla u(x) + s \nabla u(x + h e_k) \big) \, ds . $$
由微积分基本定理，$\nabla G(\nabla u(x + h e_k)) - \nabla G(\nabla u(x)) = h \, A_h(x) \nabla v_h(x)$。函数$u(\cdot + h e_k)$满足与$u$相同的方程。把两个方程相减并除以$h$：
$$ \operatorname{div} (A_h \nabla v_h) = 0 \quad \text{in } B_{4\rho} . $$ {#eq:edg-quotient-equation}
矩阵$A_h$对称且可测，并且对每个$h$满足@eq:ewk-elliptic，其中常数取$a_0$和$a_1$。

*霍尔德连续性。* 由@prop:edq-quotients，$\lVert v_h \rVert_{L^2(B_{4\rho})} \le \lVert \nabla u \rVert$。因此@thm:edg-bounded和@thm:edg-holder给出$|v_h|$及其指数为$\gamma$的霍尔德半范数在$B_{2\rho}$上的界，两者都不依赖于$h$。由@thm:asc-arzela-ascoli，满足$h_j \to 0$的序列$v_{h_j}$在$B_\rho$中一致收敛。对$\varphi \in C_c^\infty(B_\rho)$，有$\int v_h \varphi \, dx = - \int u \, D_k^{-h} \varphi \, dx \to - \int u \, \partial_k \varphi \, dx$。所以极限是$\partial_k u$，并且$\nabla u \in C^{0,\gamma}(\bar B_\rho)$。

线性方程。由@prop:edq-caccioppoli可知，对于@eq:edg-quotient-equation，梯度$\nabla v_h$在$L^2(B_\rho)$中有界。因此$v = \partial_k u$属于$H^1(B_\rho)$，且对某个子列$\nabla v_h \rightharpoonup \nabla v$在$L^2(B_\rho)$中弱收敛。函数$\nabla u$是连续的，所以$A_h \to A = D^2 G(\nabla u)$在$B_\rho$上一致成立。@eq:edg-quotient-equation的极限是$\operatorname{div} (A \nabla v) = 0$，属于$B_\rho$。

*高阶导数。* 矩阵 $A = D^2 G(\nabla u)$在霍尔德意义下连续，因为 $D^2 G$是光滑的，而 $\nabla u$在 $B_\rho$中是有界的且在霍尔德意义下连续。由 @thm:esc-divergence，经尺度变换得到 $B_\rho$，有 $v \in C^{1,\gamma}(\bar B_{\rho/2})$。这对每一个 $k$和每一个球都成立，因此 $u \in C^2(U)$，并且在每个点附近，$D^2 u$是霍尔德连续的。我们现在可以在 @eq:edg-euler中进行求导：
$$ \sum_{i,j=1}^n \partial_{ij} G(\nabla u) \, \partial_{ij} u = 0 \quad \text{in } U . $$ {#eq:edg-nondivergence}
设 $m \ge 1$，且对每个开集 $V \Subset U$，有 $\nabla u$ 属于 $C^{m,\gamma}(\bar V)$。对于 $m = 1$，我们知道这一点。那么 @eq:edg-nondivergence 中的系数也具有相同的性质。@thm:esc-higher 与 $k = m$ 相乘得 $u \in C^{m+2,\gamma}(\bar V)$，所以 $\nabla u$ 属于 $C^{m+1,\gamma}(\bar V)$。由归纳法得 $u \in C^\infty(U)$。
:::

希尔伯特要求解析解。如果$G$是解析的，那么$u$也是解析的。伯恩斯坦于1904年证明了：在平面内具有三阶连续导数的解满足这一性质[@bernstein1904]。所有维度中最后一个未解决的缺口，是$\nabla u \in L^2$与$\nabla u \in C^{0,\gamma}$之间的差距。本章末尾的注释讲述了这个故事。

::: example ex:edg-material (饱和的导体)
设 $G(p) = \frac12 |p|^2 + \frac12 \sqrt{1 + |p|^2}$。温度梯度 $p$的通量为
$$ \nabla G(p) = \Big( 1 + \frac{1}{2 \sqrt{1 + |p|^2}} \Big) \, p . $$
电导率随梯度增大从$1.5$降至$1$。基质$D^2 G(p)$在方向$p$上的特征值为$1 + \frac12 (1 + |p|^2)^{-3/2}$，在正交方向上的特征值为$1 + \frac12 (1 + |p|^2)^{-1/2}$。因此@eq:edg-convex成立，且满足$a_0 = 1$与$a_1 = \frac32$，每个弱解都是光滑的。
:::

::: example ex:edg-area (面积)
设 $G(p) = \sqrt{1 + |p|^2}$，因此 $\int_U G(\nabla u) \, dx$是曲线 $u$的面积。$D^2 G(p)$的特征值为 $(1 + |p|^2)^{-3/2}$和 $(1 + |p|^2)^{-1/2}$。它们没有正的下界，且 @thm:edg-smooth不成立。假设我们已知 $|\nabla u| \le M$。我们将 $G$替换为 $|p| > M$。设 $\tilde G(p) = h(|p|)$，其中 $h(0) = 1$、$h'(0) = 0$和 $h''(r) = (1 + r^2)^{-3/2}$对应于 $r \le M$。对于 $r \ge M$，将 $h''$延续为介于两个正常数之间的光滑函数。$D^2 \tilde G$的特征值为 $h''(r)$和 $\frac{h'(r)}{r}$，这是 $h''$的平均值。因此 $\tilde G$满足 @eq:edg-convex，且 $u$解出 $\tilde G$的方程。最小曲面方程的利普希茨解是光滑的。第11章得到上界 $M$。
:::

这里有一个方程是关键的。对于包含多个未知函数的方程组，@thm:edg-holder的类比在$n \ge 3$中不成立。第12章有一个例子，这是德吉奥吉本人发现的。

::: check chk:edg-hilbert
1. 为什么@thm:edg-smooth的证明从一开始就不用$\partial_k u$？
2. 在何处会因$A_h$中的椭圆常数依赖于$h$而使@thm:edg-smooth失效？
3. $u = |x|$在$B_1$中是否为@eq:edg-euler的弱解，对于满足@eq:edg-convex的某个$G$？
4. 只考虑$G \in C^{2}$。证明还给出什么？
:::

## 没有方程的极小值点 {#sec:edg-minimizers}

本部分是可选的，书的其余部分并不依赖于此。它引向变分法中的N17。

N17 从一个能量 $\int_U G(x, u, \nabla u) \, dx$出发，寻求使其最小的函数。若 $G$在其最后一个变量上是凸的，则在 $W^{1,p}(U)$中存在极小值函数。该极小值函数属于一个索伯列夫空间，而 @thm:edg-smooth则是将其与一个可微函数联系起来的桥梁。

德吉奥吉方法能做上述证明所示的更多内容。我们对@thm:edg-bounded和@thm:edg-holder的证明仅使用了$u$和$-u$的水平不等式。极小值函数直接满足这些不等式。将$u$的能与在$B_\rho$上满足$\eta = 1$、在$B_r$外满足$\eta = 0$的函数$\eta$的能$u - \eta (u - k)_+$进行比较。若$a_0 |p|^2 \le G \le a_1 |p|^2$，则该比较可得
$$ \int_{B_\rho} |\nabla (u - k)_+|^2 \, dx \le C \int_{B_r \setminus B_\rho} |\nabla (u - k)_+|^2 \, dx + \frac{C}{(r - \rho)^2} \int_{B_r} (u - k)_+^2 \, dx , $$ {#eq:edg-minimizer}
并且如@exr:edq-hole所示填上空缺，得到一种类似@eq:edg-levels的不等式。因此，即使$G$不可导，最小化量仍具有霍尔德连续性，从而无需方程。N17 也研究了将$|p|^m$代入$|p|^2$的能函数，此时方程在$\nabla u = 0$处退化。
