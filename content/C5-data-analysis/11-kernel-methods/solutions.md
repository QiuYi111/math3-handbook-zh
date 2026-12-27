---
title: 答案与解法
---

## 自我检测

::: answer chk:krn-opening
1. $\varphi(x) = (1, 2, 5)$和$\varphi(y) = (0, -1, 1)$，其内积为$0 - 2 + 5 = 3$。另外，$\langle x, y \rangle = -2$和$\lVert x \rVert^2 \lVert y \rVert^2 = 5 \cdot 1 = 5$，它们的和为3。
2. $6 - x_1^2 - x_2^2$的零点集是以原点为圆心、半径为$\sqrt6 \approx 2.449$的圆。它把内环和外环分开，因为$x_1^2 + x_2^2$在内环上至多为1.75，在外环上至少为7.31。
3. $\binom{13}{3} = 286$.
:::

::: answer chk:krn-kernels
1. Gram矩阵是$\begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$，其迹为3，行列式为1。两个特征值均为正数。
2. 不对。在单独一个点$x = 0$处，Gram矩阵是$k(0, 0) = -1 < 0$。
3. $\exp(-d^2 / (2 \sigma^2)) = 1/2$给出$d = \sigma \sqrt{2 \ln 2} \approx 1.177 \, \sigma$。
:::

::: answer chk:krn-rkhs
1. $f = f_w$与$w = (3, -4)$结合，所以$\lVert f \rVert_{\mathcal{H}} = 5$。在$x = (1, 1)$处，$|f(x)| = 1 \le 5 \sqrt{k(x, x)} = 5 \sqrt2$。
2. $\lVert f \rVert_{\mathcal{H}}^2 = k(0, 0) + k(1, 1) - 2 k(0, 1) = 2 - 2 e^{-1/2} \approx 0.787$.
3. 由@prop:krn-evaluation，对每个$x$有$|f(x)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{k(x, x)} = \lVert f \rVert_{\mathcal{H}}$。
:::

::: answer chk:krn-representer
1. $K = (1)$，所以$\alpha = 3 / (1 + \lambda)$和$\hat f(x_1) = 3 / (1 + \lambda)$：$\lambda = 1$为1.5，$\lambda = 2$为1。
2. 于是$J(f)$只通过取值$f(x_i)$依赖于$f$。给极小元加上任意一个与$S$正交的函数$g \ne 0$，这些取值不变，因为$g(x_i) = \langle g, k(\cdot, x_i) \rangle_{\mathcal{H}} = 0$，所以得到另一个极小元。
3. 每一项$k(x, x_i)$趋于0，因此拟合趋于$m = \bar y$。
:::

::: answer chk:krn-svm
1. 2，0.5 和 0.
2. 8个支持向量。间隔大于1的点在略微移动后，间隔仍然大于1，所以原来的$(f^*, \beta^*)$和$\lambda^*$仍满足KKT条件。
3. 这一步使$\lambda_r$改变$y_r t$，使$\lambda_s$改变$-y_s t$，所以$\sum_i \lambda_i y_i$的改变量为$y_r^2 t - y_s^2 t = 0$。起点$\lambda = 0$满足该方程。
:::

::: answer chk:krn-kpca
1. $J \mathbf{1} = 0$，所以$K_c \mathbf{1} = J K J \mathbf{1} = 0$。当$\mu_j > 0$时，$\mathbf{1}^{\mathsf T} u_j = \mathbf{1}^{\mathsf T} K_c u_j / \mu_j = (K_c \mathbf{1})^{\mathsf T} u_j / \mu_j = 0$。所以每个主成分的得分均值都是0。
2. 于是$K = X X^{\mathsf T}$，且$K_c = X_c X_c^{\mathsf T}$，后者是中心化数据的Gram矩阵。由@prop:eym-gram-trick，这些得分就是第三章的主成分得分（符号可能相反）。
3. $\operatorname{tr} K_c \approx 41.64 / 0.167 \approx 249.3$，以及$(41.64 + 34.55) / 249.3 \approx 0.306$，约为30.6%。
:::

::: answer chk:krn-random-features
1. 当所有$b_j = 0$时，@thm:krn-random-features的证明给出$\mathbb{E} \langle z(x), z(y) \rangle = \mathbb{E} \cos \langle w, x - y \rangle + \mathbb{E} \cos \langle w, x + y \rangle = k(x, y) + \exp(-\lVert x + y \rVert^2 / (2 \sigma^2))$。第二项使估计有偏。
2. $D \ge 8 \ln(200) / 0.05^2 \approx 16\,955$.
3. 它的均值是$k(x, x) = 1$。它等于$1 + \frac1D \sum_j \cos(2 \langle w_j, x \rangle + 2 b_j)$，一般不等于1。
:::

## 练习题

::: solution exr:krn-gram-three
利用$a = e^{-1/2} \approx 0.6065$和$b = e^{-2} \approx 0.1353$，
$$ K = \begin{pmatrix} 1 & a & b \\ a & 1 & a \\ b & a & 1 \end{pmatrix} . $$
各阶顺序主子式为1、$1 - a^2 = 1 - e^{-1} \approx 0.632$和$\det K = 1 - 2 a^2 - b^2 + 2 a^2 b \approx 0.345$。它们都为正，所以$K$是正定矩阵。
:::

::: solution exr:krn-square-features
$\langle x, y \rangle^2 = x_1^2 y_1^2 + 2 x_1 x_2 y_1 y_2 + x_2^2 y_2^2 = \langle \varphi(x), \varphi(y) \rangle$。其次，$(\langle x, y \rangle + 1)^2 = \langle x, y \rangle^2 + 2 \langle x, y \rangle + 1$，这正是特征$(1, \sqrt2 \, x_1, \sqrt2 \, x_2, x_1^2, \sqrt2 \, x_1 x_2, x_2^2)$的内积。
:::

::: solution exr:krn-hinge-margin
间隔为$(-1)(-0.3) = 0.3 > 0$，所以该点被正确分类。它的合页损失为$1 - 0.3 = 0.7$。它的间隔小于1，所以$\lambda^*_i = C$。
:::

::: solution exr:krn-not-kernel
(a) $k(1, 1) = -1 < 0$。(b) $k(\pi/2, \pi/2) = \cos \pi = -1 < 0$。(c) 在0、0.9和1.8处的Gram矩阵的各行为$(1, 1, 0)$、$(1, 1, 1)$和$(0, 1, 1)$，因为只有点0和1.8之间的距离大于1。当$c = (1, -1, 1)$时，$c^{\mathsf T} K c = 3 - 2 - 2 = -1 < 0$。
:::

::: solution exr:krn-closure-tensor
$\sum_{r, s} u_r(x) v_s(x) u_r(y) v_s(y) = \sum_r u_r(x) u_r(y) \sum_s v_s(x) v_s(y) = k_1(x, y) k_2(x, y)$，因此@prop:krn-closure的第一部分适用。正半定矩阵$M = \sum_l \mu_l v_l v_l^{\mathsf T}$是向量$a_i = (\sqrt{\mu_l} \, v_{li})_l$的Gram矩阵，如同@thm:krn-svm-dual的证明所示。对于一般核函数，固定点$x_1, \dots, x_n$。则$K_1$和$K_2$是向量在$\mathbb{R}^n$中的Gram矩阵，将第一部分应用于$u(x_i) = a_i$和$v(x_i) = b_i$在$n$个点集合上的情形，可知$K_1 \circ K_2$是Gram矩阵。
:::

::: solution exr:krn-gaussian-second
由@eq:krn-cos-normal，$k(x_i, x_l) = \mathbb{E} \cos \langle w, x_i - x_l \rangle = \mathbb{E} [\cos \langle w, x_i \rangle \cos \langle w, x_l \rangle + \sin \langle w, x_i \rangle \sin \langle w, x_l \rangle]$。乘以$c_i c_l$后再求和。两个平方之和的期望至少为0，而且$k$是对称的。
:::

::: solution exr:krn-ridge-linear
$(X^{\mathsf T} X + \lambda I) X^{\mathsf T} = X^{\mathsf T} X X^{\mathsf T} + \lambda X^{\mathsf T} = X^{\mathsf T} (X X^{\mathsf T} + \lambda I)$。含$\lambda I$的两个矩阵都是正定的，因此可逆。在左端乘以$(X^{\mathsf T} X + \lambda I)^{-1}$，在右端乘以$(X X^{\mathsf T} + \lambda I)^{-1}$。把恒等式用于$y$，并与$x$作内积。当$n = 10^4$且$p = 10$时，第二种形式更省算力。它用大约$n p^2 = 10^6$次运算得到$X^{\mathsf T} X$，并解一个规模为10的方程组；而第一种形式要用大约$3 \cdot 10^{11}$次运算分解一个规模为$10^4$的矩阵。
:::

::: solution exr:krn-centring
由@prop:krn-centring，得$(K_c)_{ii} = \lVert \tilde\varphi_i \rVert^2$。由条目$K_{il} - r_i - r_l + r$、$\operatorname{tr} K_c = \sum_i K_{ii} - 2 n r + n r = \sum_i K_{ii} - n r$可知。对于高斯核$K_{ii} = 1$，因此得$\operatorname{tr} K_c = n (1 - r)$。当$\sigma \to \infty$时，矩阵$K$的每个元素都趋于1，因此$r \to 1$，$\operatorname{tr} K_c \to 0$：所有特征都汇聚在一起。
:::

::: solution exr:krn-schur-strict
设 $c^{\mathsf T} (A \circ B) c = 0$。在证明@thm:krn-schur时，每一项 $\mu_l (c \circ v_l)^{\mathsf T} A (c \circ v_l)$都不小于 0，所以每一项都为 0。由于$A$是正定的，故对每个满足 $\mu_l > 0$的 $l$，有 $c \circ v_l = 0$。于是 $B_{ii} c_i^2 = \sum_l \mu_l v_{li}^2 c_i^2 = 0$，再由 $B_{ii} > 0$得 $c_i = 0$。在例子中，取 $A = I$，并取对角元为 1 和 0 的对角矩阵 $B$。则 $A \circ B = B$是奇异矩阵。
:::

::: solution exr:krn-min-kernel
函数$k(\cdot, x)$在$[0, x]$上是$t$，在$[x, 1]$上是$x$。它连续且分段线性，在 0 处取值为 0，斜率在$(0, x)$上是 1，在$(x, 1)$上是 0。有限和仍保持这些性质。于是$\int_0^1 k(\cdot, x)' k(\cdot, y)' \, dt$是$[0, \min(x, y)]$的长度，即$k(x, y) = \langle k(\cdot, x), k(\cdot, y) \rangle_0$。两边都是双线性的，所以它们在$\mathcal{H}_0$上一致。用这种形式，再现性质可写为$\int_0^x f'(t) \, dt = f(x) - f(0) = f(x)$。完备化后得到的函数空间由满足$f(x) = \int_0^x g(t) \, dt$且$\int_0^1 g^2$有限的函数组成。
:::

::: solution exr:krn-representer-offset
固定$\beta$时，该问题是以$u = y - \beta \mathbf{1}$为响应的核岭回归，因此由@prop:krn-ridge得$\alpha = A^{-1} u$。残差为$u - K A^{-1} u = \lambda A^{-1} u$，因为$I - K A^{-1} = (A - K) A^{-1}$。目标函数变为
$$ \lambda^2 u^{\mathsf T} A^{-2} u + \lambda u^{\mathsf T} A^{-1} K A^{-1} u = \lambda u^{\mathsf T} A^{-1} (\lambda I + K) A^{-1} u = \lambda u^{\mathsf T} A^{-1} u . $$
这是关于$\beta$的凸二次函数，在$\mathbf{1}^{\mathsf T} A^{-1} (y - \beta \mathbf{1}) = 0$处取最小值。一般情况下$\beta \ne \bar y$。当$\mathbf{1}$是$K$的特征向量时，两者一致；当$\lambda \to \infty$时，两者也一致。
:::

::: solution exr:krn-svm-dual-direct
以$\lambda_i, \eta_i \ge 0$为乘子，拉格朗日函数为
$$ \frac12 \lVert f \rVert_{\mathcal{H}}^2 + C \sum_i \xi_i - \sum_i \lambda_i \big(y_i (f(x_i) + \beta) - 1 + \xi_i\big) - \sum_i \eta_i \xi_i . $$
设$h = \sum_i \lambda_i y_i k(\cdot, x_i)$。由再现性质得$\sum_i \lambda_i y_i f(x_i) = \langle f, h \rangle_{\mathcal{H}}$，因此含$f$的项为$\frac12 \lVert f - h \rVert^2 - \frac12 \lVert h \rVert^2$，在$f = h$处取最小值。含$\beta$的项为$-\beta \sum_i \lambda_i y_i$，只有当$\sum_i \lambda_i y_i = 0$时才有下界。含$\xi_i$的项为$(C - \lambda_i - \eta_i) \xi_i$，只有当$\lambda_i + \eta_i = C$时才有下界；结合$\eta_i \ge 0$得$\lambda_i \le C$。此时对偶函数为$\sum_i \lambda_i - \frac12 \lVert h \rVert^2$，且由@eq:krn-finite得$\lVert h \rVert^2 = \sum_{i, l} \lambda_i \lambda_l y_i y_l K_{il}$。由 Slater 条件可得强对偶性，证明方式与@thm:krn-svm-dual相同。
:::

::: solution exr:krn-aronszajn
设 $P = \mathcal{H}_1 \times \mathcal{H}_2$，其中 $\langle (f_1, f_2), (g_1, g_2) \rangle = \langle f_1, g_1 \rangle + \langle f_2, g_2 \rangle$。它是完备的。设 $T(f_1, f_2) = f_1 + f_2$和 $e_x = (k_1(\cdot, x), k_2(\cdot, x))$。由再现性质得$\langle u, e_x \rangle = (T u)(x)$，因此$T$的零空间$N$是与所有$e_x$正交的$u$构成的集合，且$N$是闭的。设$M$是与$N$正交的$u$构成的集合。它是闭的，因而完备；在@thm:krn-moore-aronszajn的证明中，用平行四边形法则，可将每个$u$分解为$u_M + u_N$，其中$u_M \in M$，$u_N \in N$。于是$T u = T u_M$，$T$在$M$上是一一的，且由勾股定理得$\lVert u_M \rVert \le \lVert u \rVert$。因此范数$\lVert T u \rVert = \lVert u_M \rVert$就是所断言的最小值，且$T$把$M$映满$\mathcal{H} = T(P)$，并保持内积。所以$\mathcal{H}$是完备的。每个$e_x$都属于$M$，且$T e_x = k_1(\cdot, x) + k_2(\cdot, x)$。对$f = T u$，有$\langle f, T e_x \rangle_{\mathcal{H}} = \langle u_M, e_x \rangle = \langle u, e_x \rangle = f(x)$。因此$\mathcal{H}$的再现核为$k_1 + k_2$，并由@thm:krn-moore-aronszajn中的唯一性知它是$\mathcal{H}_{k_1 + k_2}$。
:::

::: solution exr:krn-rahimi
由$\cos a \cos b + \sin a \sin b = \cos(a - b)$得$\langle \tilde z(x), \tilde z(y) \rangle = \frac1D \sum_j \cos \langle w_j, x - y \rangle$。各项相互独立，取值于$[-1, 1]$，均值为$k(x, y)$，这由@eq:krn-cos-normal得出。将@thm:hoeffding与$b - a = 2$结合得$2 \exp(-2 D \varepsilon^2 / 4) = 2 \exp(-D \varepsilon^2 / 2)$。在$2D$个坐标下，映射$z$对@def:krn-random-features的界为$2 \exp(-2 D \varepsilon^2 / 8) = 2 \exp(-D \varepsilon^2 / 4)$，所以$\tilde z$有更好的界。
:::

::: hint exr:krn-tumour-cv
用固定种子将400个肿瘤样本一次性分成5折。用其余四折的均值和标准差对每一折标准化。报告所选参数对的测试误差，而不是网格中最小的测试误差。随机特征使用所选宽度。
:::

::: hint exr:krn-cars-width
拟合294辆汽车相对于均值的偏差，再加回均值。测试误差的最小值区域很宽。当$\lambda$较小且宽度较大时，$K + \lambda I$接近奇异，因此要检查 Cholesky 因子。
:::

::: hint exr:krn-smo-steps
对偶目标为$\frac12 \sum_i \lambda_i (1 + G_i)$，所以每步代价为$O(n)$。绘制$\log_{10} \delta$随步数变化的图。
:::

::: solution exr:krn-lean-gram
这个矩阵是向量$\varphi(x_i)$的格拉姆矩阵，因此Mathlib中的定理适用于复合映射$\varphi \circ x$。

```lean
import Mathlib.Analysis.InnerProductSpace.GramMatrix

open Matrix
open scoped InnerProductSpace

theorem krn_feature_gram {X E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (φ : X → E) {n : ℕ} (x : Fin n → X) :
    (Matrix.of fun i j => ⟪φ (x i), φ (x j)⟫_ℝ).PosSemidef :=
  Matrix.posSemidef_gram ℝ (φ ∘ x)
```
:::
