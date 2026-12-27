---
title: 练习
---

::: exercise exr:fred-degenerate-rank {level=1}
设$a_1, \dots, a_m, b_1, \dots, b_m$在$[0, 1]$上连续，设$T$为作用于$L^2[0, 1]$上的积分算子，其核为$\sum_{i=1}^m a_i(x) b_i(y)$。

1. 证明$T$的值域包含于$a_1, \dots, a_m$的线性张成之中，且当$b_1, \dots, b_m$线性无关时，两者相等。
2. 求具有核函数$(x + y)^2$的积分算子的秩。
3. 证明$K$的值域具有无限维性。
:::

::: exercise exr:fred-diagonal {level=1}
设$d = (d_n)$是有界序列，$T_d x = (d_1 x_1, d_2 x_2, \ldots)$定义在$\ell^p$上（$1 \le p < \infty$），或定义在$c_0$上。证明$T_d$是紧算子当且仅当$d_n \to 0$。
:::

::: exercise exr:fred-distance-compact {level=1}
1. 证明对每个紧算子$T \in B(\ell^2)$，都有$\lVert S - T \rVert \ge 1$。使用@prop:fred-weak-to-norm。
2. 设$u_n = \sqrt{n} \, \mathbf{1}_{[1 - 1/n, 1]}$属于$L^2[0, 1]$。证明$u_n \rightharpoonup 0$和$\lVert M u_n \rVert \to 1$。由此推出，对$L^2[0, 1]$上每个紧算子$T$，都有$\lVert M - T \rVert \ge 1$。
:::

::: exercise exr:fred-sum-kernel {level=2}
取实数标量，设$T$是作用于$C[0, 1]$上的积分算子，其核为$x + y$。

1. 求解$f - \lambda T f = 1$。对哪些$\lambda$无解或有多个解？
2. 设 $\lambda_0 = 4 \sqrt3 - 6$。求 $I - \lambda_0 T$的核。对于哪些 $a, b \in \mathbb{R}$，$f - \lambda_0 T f = a + b x$可解？
:::

::: exercise exr:fred-shift-powers {level=2}
关于$\ell^2$：

1. 证明 $\operatorname{ind} S^k = -k$ 和 $\operatorname{ind} (S^*)^k = k$。
2. 证明$S^j (S^*)^k$在$j, k \ge 0$下是Fredholm算子，并求其指标。当$j = k$时，求其核。
3. 证明对$k \ge 1$和每个紧算子$T$，$S^k + T$不可逆。
:::

::: exercise exr:fred-ideal-hilbert {level=2}
设$H$为希尔伯特空间，其算子@def:sptr-hilbert-adjoint的伴随算子为$T^*$。

1. 证明$T \in B(H)$是紧算子当且仅当$T^* T$是紧算子。使用$\lVert T x \rVert^2 = \langle x, T^* T x \rangle$。
2. 设$\mathcal{J} \ne \{0\}$是$B(\ell^2)$的双边理想。证明$\mathcal{J}$包含每个形如$x \mapsto \langle u, x \rangle v$的算子，因而包含每个有限秩算子。
3. 推得，$B(\ell^2)$的每一个闭的双边理想$\mathcal{J} \ne \{0\}$都包含所有紧算子。
:::

::: exercise exr:fred-rank-two-spectrum {level=2}
取复数标量。设$T$是$L^2[0, 1]$上的积分算子，核为$\sum_{i=1}^m a_i(x) b_i(y)$，其中$a_i, b_i$连续，且$a_1, \dots, a_m$线性无关。设$B_{ij} = \int_0^1 b_i a_j$，如第9.1节所述。

1. 证明：$z \ne 0$是$T$的特征值，当且仅当它是矩阵$B$的特征值，且两种情形下的特征子空间维数相同。
2. 第一部分保持在$[0, 2\pi]$上，计算$[0, 2\pi]$上的积分。求核为$\cos(x - y)$的积分算子在$L^2[0, 2\pi]$上的谱及其特征子空间。
:::

::: exercise exr:fred-power-compact {level=3}
设$X$为复巴拿赫空间，$T \in B(X)$，且对某个$m \ge 1$，$T^m$是紧算子。设$z \ne 0$。

1. 找出一个算子$Q$，它是$T$的多项式，满足$z^m - T^m = (z - T) Q = Q (z - T)$。
2. 证明$z - T$是弗雷德霍姆算子，指标为$0$。沿路径$z - t T$（$0 \le t \le 1$）应用@prop:fred-open。
3. 推得$z - T$是单射当且仅当它是满射，且$\sigma(T)$是可数集，其唯一的可能极限点是$0$。
4. 在$\ell^2 \times \ell^2$上定义$T(x, y) = (y, 0)$。证明$T$不紧，$T^2 = 0$和$\sigma(T) = \{0\}$。
:::

::: exercise exr:fred-alternative-index {level=3}
本题证明带指标的@thm:fred-alternative。设$T \in B(X)$为紧算子。

1. 证明$I - T$的值域具有有限余维。仅使用@thm:fred-schauder、@thm:fred-riesz以及@prop:fred-solvability第二部分前半段的证明。
2. 由@prop:fred-open沿路径$I - t T$应用，可得$\operatorname{ind} (I - T) = 0$。
3. 证明@thm:fred-alternative的第1部分。
4. 证明$I - T$的值域的余维数为$\dim \ker(I - T')$，并推出@thm:fred-alternative的第2部分。验证每一步都没有用到该定理。
:::

::: exercise exr:fred-schauder-weak-star {level=3}
本题证明带弱*拓扑的@thm:fred-schauder。设$T \in B(X, Y)$为紧算子，$(g_n)$是$Y^*$中的有界序列。

1. 证明$Y_0$是$T(X)$的闭包，且是可分的。
2. 证明子列$(g_{n_k})$在$Y_0$的每一点都收敛。使用@prop:wtop-sequential。
3. 证明$(g_{n_k})$在$T(\overline{B}_X)$的紧闭包上一致收敛，并推得$(T' g_{n_k})$在$X^*$中收敛。
4. 设$S \in B(X, Y)$，且$S'$是紧算子。对$S'$应用第1至第3部分，由此推出$S$是紧算子。
:::

::: exercise exr:fred-coordinate-projections {level=3}
设$X$为$\ell^p$（$1 \le p < \infty$）或$c_0$，并设$P_n x = (x_1, \dots, x_n, 0, \ldots)$。

1. 证明对每个紧集$L \subseteq X$，在$y$上$P_n y \to y$一致成立。
2. 由此推出：若$Z$是巴拿赫空间，则每个紧算子$T \in B(Z, X)$都是有限秩算子$P_n T$在范数意义下的极限。
3. 在$\ell^1$上定义$T x = (\sum_k x_k) e_1$。证明对每个$n$，都有$\lVert T - T P_n \rVert = 1$。
:::

::: exercise exr:fred-fredholm1903 {level=4 source=fredholm1903}
弗雷德霍姆的理论建立在一个行列式上。设$k$在$[0, 1]^2$上连续，取复数值，并令
$$ c_n = \int_0^1 \!\! \cdots \! \int_0^1 \det \big( k(x_i, x_j) \big)_{i, j \le n} \, dx_1 \cdots dx_n , \qquad d(\lambda) = \sum_{n \ge 0} \frac{(-\lambda)^n}{n!} \, c_n , $$
其中$c_0 = 1$。

1. 对于第9.1节的核$\sum_{i=1}^m a_i(x) b_i(y)$和矩阵$B$，证明$c_n$等于$n!$乘以$B$的所有$n$阶主子式之和。由此推出$d(\lambda) = \det(I - \lambda B)$。
2. 用两种方法计算核$1 + x y$的$d$。
3. 设$|k| \le \beta$。利用哈达玛不等式$|\det(v_1, \dots, v_n)| \le \prod_i |v_i|$，证明$|c_n| \le n^{n/2} \beta^n$。由此推出：对每个连续核，$d$都是$\lambda$的整函数。
:::

::: exercise exr:fred-riesz1918 {level=4 source=riesz1918}
设$X$为巴拿赫空间，$T \in B(X)$是紧算子，$N_k$和$R_k$是第9.4节中的链。设$p$和$q$是@prop:fred-chains中最小的整数。

1. 证明 $p = q$。
2. 证明$X = N_p \oplus R_p$，且$T$分别把$N_p$和$R_p$都映射到自身。
3. 证明$I - T$把$R_p$映射到自身，且有有界逆；并证明在$N_p$上$(I - T)^p = 0$。
4. 在@ex:fred-chains-example中找出$p$、$N_p$和$R_p$。
:::

::: exercise exr:fred-nystrom-compute {level=2 compute=true}
使用@alg:fred-nystrom，配合$f - \lambda A f = 1$的梯形法则，取$\lambda = 1$、$2$和$2.9$，节点数分别为$n = 10$、$100$和$1000$。

1. 列出$x = 1$处的误差。证明它随网格步长的变化类似$C h^2$，并求$C$作为$\lambda$的函数。
2. 解释为什么$\lambda = 2.9$时的误差比$\lambda = 1$时大得多。
:::

::: exercise exr:fred-lean {level=2 lean=true}
在 Lean 的 Mathlib 中，设`X`为复巴拿赫空间，`T : X →L[ℂ] X`是紧算子，且`c ≠ 0`。证明`c`是`T`的特征值，或属于预解集，如@thm:fred-spectrum所述。使用`hT.hasEigenvalue_or_mem_resolventSet hc`。
:::

::: exercise exr:fred-completely-continuous {level=3}
算子$T \in B(X, Y)$称为完全连续的，如果$x_n \rightharpoonup x$可推出$T x_n \to T x$按范数收敛。

1. 设$X$是自反的。证明每个完全连续的$T$都是紧算子。使用@thm:wtop-reflexive-ball。
2. 证明$\ell^1$上的恒等算子是完全连续的，但不是紧算子。使用第7.2节的 Schur 定理。
:::

::: exercise exr:fred-diagonal-fredholm {level=2}
1. 沿用@exr:fred-diagonal中$\ell^2$上的记号，证明$T_d$是弗雷德霍姆算子当且仅当只有有限多个$d_n$等于$0$，且$\liminf |d_n| > 0$。求其指标。
2. 证明 $M$ 在 $L^2[0, 1]$ 上不是Fredholm算子。
:::

::: exercise exr:fred-bifurcation {level=2}
取实数标量，并设$\lambda \in \mathbb{R}$。考虑$u \in C[0, 1]$中的方程$u(x) = \lambda x \int_0^1 y \sin u(y) \, dy$。

1. 证明每个解都形如$u = a x$，其中$a = \lambda \varphi(a)$，且$\varphi(a) = \int_0^1 y \sin(a y) \, dy$。
2. 证明$u = 0$是$|\lambda| \le 3$的唯一解。
3. 对每个$\lambda > 3$，存在一个解$u \ne 0$。
:::
