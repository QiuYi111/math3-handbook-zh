---
title: 练习
---

::: exercise exr:eym-iris-share {level=1}
150 朵鸢尾花数据的协方差矩阵的特征值为 4.2282、0.2427、0.0782 和 0.0238。求总方差、每个主成分所占的比例，以及充分解释 95% 方差所需的最少主成分个数。
:::

::: exercise exr:eym-rank-one {level=1}
设 $A = \begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$。求其奇异值分解（SVD），秩为 1 的最佳近似 $A_1$，以及误差 $\lVert A - A_1 \rVert_2$ 和 $\lVert A - A_1 \rVert_F$。
:::

::: exercise exr:eym-double-centre {level=1}
一条直线上有三个点，位置分别是 0、1 和 3。写出它们平方距离构成的矩阵$D$，并用@eq:eym-double-centre计算它的双重中心化矩阵$B$。证明$B$的秩为 1，并求出经典多维标度法在一维中给出的点的位置。
:::

::: exercise exr:eym-ky-fan-small {level=1 compute=true}
设$A = X_c$是鸢尾花数据经过中心化的$150 \times 4$矩阵。由@exr:eym-iris-share和$\sigma_j^2 = (n - 1) \lambda_j$的特征值求出它的奇异值。然后求秩为 1 的近似在 2-范数、弗罗贝尼乌斯范数、核范数和 Ky Fan 2-范数下的最小误差，并指出同时达到这四种最小误差的矩阵。
:::

::: exercise exr:eym-gauge-monotone {level=2}
给出@prop:eym-gauge-monotone的第二个证明。设$0 \le x_i \le y_i$对所有$i$成立。证明$x$位于$2^\nu$个向量$D y$的凸包中，其中$D$遍历所有对角线元素为$\pm 1$的对角矩阵。对$\nu$进行归纳。然后由$\Phi$的凸性得出$\Phi(x) \le \Phi(y)$。
:::

::: exercise exr:eym-ui-gauge {level=2}
本习题补充了@prop:eym-ui-gauge中的两个细节。

1. 设$m = 2$和$n = 3$。对于交换$x \in \mathbb{R}^2$中两个条目的置换$P$，写出满足$\operatorname{diag}(Px) = \tilde P \operatorname{diag}(x) \tilde P'^{\mathsf T}$的正交矩阵$\tilde P$和$\tilde P'$。
2. 设$\Phi(x) = \lvert x_1 \rvert + 2 \lvert x_2 \rvert$定义在$\mathbb{R}^2$上，它是一个不对称的范数。用$\operatorname{diag}(1, 0)$和$\operatorname{diag}(0, 1)$证明$N(A) = \Phi(\sigma(A))$不是$2 \times 2$矩阵上的范数。
:::

::: exercise exr:eym-gram-trick {level=2}
用$X_c = U \Sigma V^{\mathsf T}$的薄奇异值分解证明@prop:eym-gram-trick。当$n = 100$和$p = 20000$时，比较$G$和$S$的特征值问题的主要计算量。
:::

::: exercise exr:eym-two-norm-unique {level=2}
设$A = \operatorname{diag}(2, 1)$和$k = 1$。证明每个满足$1 \le b \le 3$的$B = \operatorname{diag}(b, 0)$都是 2-范数下秩为 1 的最佳近似。其中哪一个在弗罗贝尼乌斯范数下最佳？解释这为什么不与@thm:eym-frobenius-unique矛盾。
:::

::: exercise exr:eym-standardize {level=2 compute=true}
设$Z$是未经标准化的$X$处的数据向量，其相关矩阵为$R = Z^{\mathsf T} Z / (n - 1)$。证明$R$的特征值之和等于$p$，因此凯泽准则保留特征值满足$\lambda_j > 1$的主成分。用企鹅数据验证这个和。然后计算企鹅原始数据的协方差矩阵的特征值，其中喙和鳍的测量值以毫米为单位，体重分别以克和以千克为单位。在每种情况下，求凯泽准则保留的主成分个数、第一主成分所占的比例，以及在第一主成分上载荷最大的变量。这对协方差矩阵的主成分说明了什么？
:::

::: exercise exr:eym-schatten-direct {level=3}
设$1 \le p < \infty$和$\operatorname{rank} B \le k$。直接由@eq:eym-weyl-shift证明$\lVert A - B \rVert_{S_p}^p \ge \sum_{j > k} \sigma_j^p$，不使用规范函数。再用同样的方法证明@thm:eym-mirsky-approximation的 2-范数情形。这两个证明分别替代了一般证明中的哪一步？
:::

::: exercise exr:eym-frobenius-unique {level=3}
1. 设$A = \operatorname{diag}(1, 1, 0)$，$k = 1$。证明：对 span$e_1$与$e_2$中的每个单位向量$w$，$B = A w w^{\mathsf T}$都是秩为 1 的 Frobenius 范数最佳逼近。因此@thm:eym-frobenius-unique需要$\sigma_k > \sigma_{k+1}$。
2. 证明弗罗贝尼乌斯范数下的每个最佳近似$B$都满足$B = PA$，其中$P$是到$B$的列空间上的正交投影。
:::

::: exercise exr:eym-torgerson {level=3}
1. 证明点$Y = Q_r \Lambda_r^{1/2}$的@thm:eym-torgerson均值为 0，即$\mathbf{1}^{\mathsf T} Y = 0$。
2. 四个点构成一个循环，相邻两点相距 1，相对两点相距 2。验证这构成一个度量。写出$D$，计算$B$及其特征值，并得出结论：任何$\mathbb{R}^k$中的点都不可能有这些距离。
:::

::: exercise exr:eym-direction-stability {level=3}
证明@thm:eym-direction-stability的第二个论断。用韦伊定理（@cor:man-weyl）证明$\lambda_k(S) \ge \lambda_k(\Sigma) - \lVert S - \Sigma \rVert_2$，并在$\lVert S - \Sigma \rVert_2 \le g / 2$成立时推出$\delta \ge g / 2$。然后令$p = 2$和$\Sigma = \operatorname{diag}(1, 0)$。对每个$\varepsilon > 0$，找出满足$\lVert S - \Sigma \rVert_2 = \frac12 + \varepsilon$的$S$，使其第一主方向与$\Sigma$的第一方向垂直。因此，条件$\lVert S - \Sigma \rVert_2 \le g / 2$不能减弱。
:::

::: exercise exr:eym-mirsky-gauge {level=4 source=mirsky1960}
如 Mirsky 所做的那样，证明@prop:eym-ui-gauge的逆命题：对每个对称规范函数$\Phi$，函数$A \mapsto \Phi(\sigma(A))$满足三角不等式。设$\Phi^D(y) = \max \{ x^{\mathsf T} y : \Phi(x) \le 1 \}$为对偶规范函数。证明$\Phi^D$是对称规范函数，并且满足$\Phi(x) = \max \{ x^{\mathsf T} y : \Phi^D(y) \le 1 \}$。然后用 von Neumann 迹不等式@eq:cond-trace-inequality证明
$$ \Phi(\sigma(A)) = \max \{ \operatorname{tr}(B^{\mathsf T} A) : \Phi^D(\sigma(B)) \le 1 \} , $$
是$A$的线性函数的最大值。
:::

::: exercise exr:eym-ppca {level=4 source=tipping1999}
按照Tipping和Bishop的方法推导@thm:eym-ppca。经过$\hat \mu = \bar x$后，将模型的对数似然写为$\ell = -\frac n2 \bigl( p \log 2\pi + \log \det C + \operatorname{tr}(C^{-1} S_n) \bigr)$。证明在驻点处有$S_n C^{-1} W = W$。写出奇异值分解（SVD）$W = U L R^{\mathsf T}$，并证明$U$的每一列满足$l_j > 0$时，是$S_n$对应于特征值$\lambda$的特征向量，且满足$l_j^2 = \lambda - \sigma^2$。然后求出$\hat \sigma^2$，并证明最大值取自$q$个最大的特征值。
:::

::: exercise exr:eym-digits-tails {level=2 compute=true}
使用包`examples/C5/pca`或自己的程序对这些数字进行处理。

1. 找出能包含80%、90%和95%方差的最少成分数量。
2. 对于$k = 1, \dots, 40$，根据该矩阵的奇异值计算$X_c - A_k$的2-范数、弗罗贝尼乌斯范数和核范数。将它们与$X_c$的奇异值尾部进行比较。
3. 在$k = 13$处，比较三个相对误差以及Ky Fan 2-范数的误差。
:::

::: exercise exr:eym-cities-chord {level=2 compute=true}
使用`cities.csv`中的20个城市，以及一个半径为6371 km的球体。

1. 将大圆距离平方，进行双重中心化，并计算$B$的正特征值和负特征值的个数。
2. 对弦长距离$2 \cdot 6371 \sin(\theta_{ij} / 2)$做同样的处理，其中$\theta_{ij}$是从地心看两座城市之间的夹角。证明$B$的秩为3，并且在三维空间中进行经典尺度法能恢复弦长距离。
3. 对于大圆距离，二维和三维分别占正特征值的多少比例？
:::

::: exercise exr:eym-lean-trace {level=2 lean=true}
在 Lean 中使用 Mathlib，证明实对称矩阵的迹等于其特征值之和。应用于$S$，这说明总方差$\operatorname{tr} S$等于各分量的方差$\lambda_j$之和。引理`Matrix.IsHermitian.trace_eq_sum_eigenvalues`以转换为标量的形式表述这一结论，而`simpa`去掉了该转换。

```lean
import Mathlib.Analysis.Matrix.Spectrum

theorem eym_trace_eq_sum_eigenvalues {n : Type*} [Fintype n] [DecidableEq n]
    (S : Matrix n n ℝ) (hS : S.IsHermitian) :
    S.trace = ∑ i, hS.eigenvalues i := by
  sorry
```
:::

::: lean exr:eym-lean-trace
:::

## 谈谈它

- 凯泽准则、平行分析和方差贡献率对数字数据给出的成分数分别为14、9和13。你会报告哪一个？其余的你会怎么说明？
- 自助法表明，企鹅数据的第一个载荷是稳定的。载荷稳定，是否意味着它测量的是这些鸟类的某种真实特征？
- 经典尺度法把伦敦和拉各斯几乎压缩到同一个点上。一张地图即使会扭曲某些距离，什么时候仍然有用？
