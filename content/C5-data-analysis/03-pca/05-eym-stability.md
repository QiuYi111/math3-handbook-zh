---
title: 主成分的稳定性
---

342只企鹅是更大总体的一个样本，1797个数字也是如此。另取一个样本会得到不同的载荷。本节问的是，样本方向能偏离总体方向多远。

设行向量 $x_1, \dots, x_n$ 是取自 $\mathbb{R}^p$ 上某个分布的独立样本，该分布的均值为 $\mu$，协方差矩阵为 $\Sigma$。本节中的 $\Sigma$ 指各行所服从分布的协方差矩阵（同 P2），而不是奇异值组成的矩阵。假设该分布的四阶矩有限。样本协方差 $S$ 是 $\Sigma$ 的估计，并且由大数定律，当 $n \to \infty$ 时 $S \to \Sigma$。因此，我们把 $S$ 看作对 $\Sigma$ 的一个扰动：
$$ S = \Sigma + E , \qquad E = S - \Sigma . $$
设$\lambda_j(\Sigma)$和$\lambda_j(S)$为按降序排列的特征值。设$\Gamma_k$包含$\Sigma$的前$k$个正交特征向量，即真正的主方向，而$V_k$包含样本的前$k$个因子载荷。

## 特征值与子空间

特征值是稳定的。由韦尔定理（@cor:man-weyl），对每个 $j$ 都有 $\lvert \lambda_j(S) - \lambda_j(\Sigma) \rvert \le \lVert E \rVert_2$。方向则另当别论，C3 已经说明了这一点。如果 $\lambda_1(\Sigma) = \lambda_2(\Sigma)$，那么 $\gamma_1$ 与 $\gamma_2$ 所在平面内的每个单位向量都可以作为第一主方向。此时，一个很小的 $E$ 就能把 $v_1$ 转到该平面内的任意方向。扰动下保持不变的是一个子空间，其特征值与其他特征值分得开。

C3 用两个同维子空间之间的典型角 $\theta_1, \dots, \theta_k$（@def:ept-canonical-angles）来衡量它们的距离。矩阵 $\sin \Theta$ 是对角矩阵，对角元素为 $\sin \theta_i$，并且 $\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 = \sin \theta_{\max}$（@eq:ept-sin-theta）。当 $k = 1$ 时，该角是 $\gamma_1$ 和 $v_1$ 两条直线在 $[0, \pi/2]$ 中的夹角。这里比较的是直线而非向量，因为载荷的正负号可以任意选取。

::: theorem thm:eym-direction-stability (主子空间的稳定性) {lean="none: Mathlib has the eigenvalues of a Hermitian matrix, but not the canonical angles between two subspaces or the Davis-Kahan bound"}
设$\Sigma$和$S$为对称$p \times p$矩阵，$1 \le k < p$，和
$$ \delta = \lambda_k(S) - \lambda_{k+1}(\Sigma) > 0 . $$
于是
$$ \lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le \frac{\lVert S - \Sigma \rVert_2}{\delta} . $$ {#eq:eym-stability}
如果$g = \lambda_k(\Sigma) - \lambda_{k+1}(\Sigma) > 0$和$\lVert S - \Sigma \rVert_2 \le g / 2$，那么$\delta \ge g / 2$和$\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le 2 \lVert S - \Sigma \rVert_2 / g$。
:::

::: proof
我们以 C3 的形式（@thm:ept-davis-kahan）应用 Davis–Kahan 定理，取 $A = \Sigma$、$E = S - \Sigma$ 和 $A + E = S$。取 $\hat X = V_k$，则 $S V_k = V_k \hat \Lambda_1$，其中 $\hat \Lambda_1 = \operatorname{diag}(\lambda_1(S), \dots, \lambda_k(S))$。它的元素位于 $[a, b]$ 中，其中 $a = \lambda_k(S)$、$b = \lambda_1(S)$。将 $\Sigma = [\Gamma_k, \Gamma'] \operatorname{diag}(\Lambda_1, \Lambda_2) [\Gamma_k, \Gamma']^{\mathsf T}$ 按 $\Lambda_2 = \operatorname{diag}(\lambda_{k+1}(\Sigma), \dots, \lambda_p(\Sigma))$ 分块。落在 $\Lambda_2$ 中的每个特征值至多为 $\lambda_{k+1}(\Sigma) = a - \delta$，因此位于 $(a - \delta, b + \delta)$ 之外。该定理给出 $\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le \lVert E V_k \rVert_2 / \delta \le \lVert E \rVert_2 / \delta$。

第二个结论由韦尔定理得出，习题 @exr:eym-direction-stability 要求证明它。
:::

界 @eq:eym-stability 的分母中用的是样本特征值 $\lambda_k(S)$ 构成的间隙 $\delta$；第二种形式用的是真实间隙 $g$。在这些四阶矩条件下，P2 的中心极限定理给出：在 $1 / \sqrt n$ 的量级上，$S - \Sigma$ 的元素可以有多大。于是角度是 $1 / (g \sqrt n)$ 量级的：它随样本量增大而缓慢减小，随间隙增大而很快减小。对于一组彼此接近的特征值，单个方向不稳定；但只要这一组与其余特征值分开，整组对应的子空间就是稳定的。

## 模拟样本

图 @fig:eym-stability 展示了间隙对模拟数据的影响。每个子图都从均值 0、协方差为 $\mathbb{R}^2$ 的正态分布中抽取 200 个样本，每个样本大小为 $n = 50$（随机种子 20260302）。左图 $\Sigma = \operatorname{diag}(4, 1)$ 对应间隙 $g = 3$，右图 $\Sigma = \operatorname{diag}(1.2, 1)$ 对应间隙 $g = 0.2$。两图中真实的第一主方向都是 $e_1$。

::: figure fig:eym-stability {fig=c5-eym-stability width=0.95}
从均值 0、协方差分别为 $\operatorname{diag}(4, 1)$（左）和 $\operatorname{diag}(1.2, 1)$（右）的正态分布中抽取 200 个样本，每个样本大小为 $n = 50$，图中画出这些样本的第一主方向，每条线段都经过原点（随机种子 20260302）。真实的第一主方向是水平轴。左图中，与水平轴夹角的中位数为 3.8 度，最大为 14.6 度；右图中，中位数为 28.3 度，最大为 89.8 度。
:::

间隙大时，每个样本方向与 $e_1$ 的夹角都在 15 度以内。间隙小时，方向可以在整个半圆内任意游走，夹角中位数为 28.3 度，最大为 89.8 度。程序对每个样本用 $\delta > 0$ 检查 @eq:eym-stability：左图 200 个样本全部满足，右图有 194 个满足。右图中这个界常常大于 1，给不出任何信息；间隙很小时，这恰恰是如实的结果。

## 企鹅的自助法

对真实数据，$\Sigma$ 是未知的，所以改用 P2 中的自助法 [@efron1979] 来估计方向的波动范围。从 342 只企鹅中有放回地抽取 342 只，重新标准化后再计算其第一载荷。然后记录该载荷所在的直线与 $v_1$ 所在直线的夹角。做 1000 次重抽样（随机种子 20260303），夹角的中位数为 1.8 度，第 95 百分位数为 4.3 度。

因此，企鹅的第一载荷 $v_1 = (0.455, -0.400, 0.576, 0.548)$ 是可靠的。这与 @thm:eym-direction-stability 一致：间隙 $\lambda_1 - \lambda_2 = 2.754 - 0.773$ 相对于 342 只鸟的相关系数矩阵的抽样误差来说很大。对数字数据来说，相邻特征值之间的间隙，如 $\lambda_9 = 40.31$ 和 $\lambda_{10} = 37.01$，都很小。除前几个外，单个载荷都是不稳定的，只有把它们中的若干个合起来张成的空间才可信。

::: check chk:eym-stability
1. 为什么我们测量两条载荷所在直线之间的夹角，而不是两个向量之间的夹角？
2. 设 $g = 1$，且 $\lVert S - \Sigma \rVert_2 = 0.1$。按 @thm:eym-direction-stability，$\sin \theta_{\max}$ 有什么上界？
3. 如果 $\lambda_1(\Sigma) = \lambda_2(\Sigma) > \lambda_3(\Sigma)$，那么由 $S$ 能算出哪个稳定的对象？
:::
