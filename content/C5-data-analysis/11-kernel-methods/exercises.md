---
title: 练习
---

::: exercise exr:krn-gram-three {level=1}
写出宽度为1的高斯核在直线上点0、1、2处的格拉姆矩阵。用其各阶顺序主子式证明它是正定的。
:::

::: exercise exr:krn-square-features {level=1}
证明$\langle x, y \rangle^2 = \langle \varphi(x), \varphi(y) \rangle$在$\mathbb{R}^2$上对$\varphi(x) = (x_1^2, \sqrt2 \, x_1 x_2, x_2^2)$成立。求核$(\langle x, y \rangle + 1)^2$到$\mathbb{R}^6$的一个特征映射。
:::

::: exercise exr:krn-hinge-margin {level=1}
一个标记为$-1$的训练点有$f(x) + \beta = -0.3$。它被正确分类了吗？求它的铰链损失，以及由@prop:krn-support-vectors得到的乘子$\lambda^*_i$的值。
:::

::: exercise exr:krn-not-kernel {level=1}
证明下列函数都不是$\mathbb{R} \times \mathbb{R}$上的正定核：(a)$-x y$；(b)$\cos(x + y)$；(c)$|x - y| \le 1$时取1、否则取0的函数。对于 (c)，可试取点 0、0.9 和 1.8。
:::

::: exercise exr:krn-closure-tensor {level=2}
给出@prop:krn-closure第3部分的另一个证明。若$k_1(x, y) = \langle u(x), u(y) \rangle$，其中$u(x) \in \mathbb{R}^a$；且$k_2(x, y) = \langle v(x), v(y) \rangle$，其中$v(x) \in \mathbb{R}^b$，则证明$k_1 k_2$是$\mathbb{R}^{ab}$中特征$(u_r(x) v_s(x))_{r, s}$的内积。然后证明每个半正定的$n \times n$矩阵都是$n$个$\mathbb{R}^n$中向量的格拉姆矩阵，并由此得出对所有核的结论。
:::

::: exercise exr:krn-gaussian-second {level=2}
由@eq:krn-cos-normal给出@prop:krn-gaussian的另一个证明。证明：当$w$服从均值为0、协方差为$\sigma^{-2} I$的正态分布时，$c^{\mathsf T} K c = \mathbb{E} \big[ (\sum_i c_i \cos \langle w, x_i \rangle)^2 + (\sum_i c_i \sin \langle w, x_i \rangle)^2 \big]$成立。
:::

::: exercise exr:krn-ridge-linear {level=2}
设 $X \in \mathbb{R}^{n \times p}$ 和 $\lambda > 0$。证明 $X^{\mathsf T} (X X^{\mathsf T} + \lambda I)^{-1} = (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T}$，并得出线性拟合在 @sec:krn-representer 中两种形式一致。对于 $n = 10^4$ 和 $p = 10$，哪种形式更便宜？
:::

::: exercise exr:krn-centring {level=2}
证明$\operatorname{tr} K_c / n$是$\lVert \tilde\varphi_i \rVert^2$的均值，且对高斯核有$\operatorname{tr} K_c = n (1 - r)$，其中$r$是$K$所有元素的均值。$\sigma \to \infty$时$\operatorname{tr} K_c$会怎样？
:::

::: exercise exr:krn-schur-strict {level=3}
设$A$正定，$B$半正定，且对所有$i$有$B_{ii} > 0$。证明$A \circ B$正定。举例说明：当有一个$B_{ii} = 0$时，$A \circ B$是奇异的。
:::

::: exercise exr:krn-min-kernel {level=3}
设 $k(x, y) = \min(x, y)$在 $[0, 1]$上。证明每个 $f$属于函数 $k(\cdot, x)$的线性张成 $\mathcal{H}_0$，是连续且分段线性的，具有 $f(0) = 0$，并且满足 $\langle f, g \rangle_0 = \int_0^1 f'(t) g'(t) \, dt$。验证该形式下的再现性质。
:::

::: exercise exr:krn-representer-offset {level=3}
带偏置项的核岭回归在$f$和$\beta$上最小化$\sum_i (y_i - f(x_i) - \beta)^2 + \lambda \lVert f \rVert_{\mathcal{H}}^2$。设$A = K + \lambda I$。证明最小值满足$\beta = \mathbf{1}^{\mathsf T} A^{-1} y / \mathbf{1}^{\mathsf T} A^{-1} \mathbf{1}$和$\alpha = A^{-1} (y - \beta \mathbf{1})$。$\beta = \bar y$是否与@alg:krn-ridge中一样？
:::

::: exercise exr:krn-svm-dual-direct {level=3}
不用点$a_i$，推导@eq:krn-svm-dual。写出@eq:krn-soft-svm在$\mathcal{H} \times \mathbb{R} \times \mathbb{R}^n$中关于松弛变量$\xi_i$的拉格朗日函数，并在$\mathcal{H}$中配方，对$f$求最小。
:::

::: exercise exr:krn-aronszajn {level=4 source=aronszajn1950}
设$k_1$和$k_2$是核，对应的空间为$\mathcal{H}_1$和$\mathcal{H}_2$。证明$\mathcal{H}_{k_1 + k_2}$是由$f_1 + f_2$组成的函数集合，其中$f_i \in \mathcal{H}_i$满足$\lVert f \rVert^2 = \min \{ \lVert f_1 \rVert^2 + \lVert f_2 \rVert^2 : f_1 + f_2 = f \}$。
:::

::: exercise exr:krn-rahimi {level=4 source=rahimi2007}
设$\tilde z(x) = D^{-1/2} (\cos \langle w_j, x \rangle, \sin \langle w_j, x \rangle)_{j = 1, \dots, D} \in \mathbb{R}^{2D}$，其中$w_j$如@def:krn-random-features。证明$\mathbb{E} \langle \tilde z(x), \tilde z(y) \rangle = k(x, y)$，且误差超过$\varepsilon$的概率至多为$2 \exp(-D \varepsilon^2 / 2)$。坐标数相同时，$z$和$\tilde z$哪个的界更好？
:::

::: exercise exr:krn-tumour-cv {level=2 compute=true}
在@sec:krn-svm的400个训练肿瘤上，对网格@fig:krn-tumours中的$\sigma$和$C$做5折交叉验证，选出高斯支持向量机的参数，并统计测试误差。对标签$\pm 1$（按符号分类）的核岭回归做同样的事；再用$D = 100$和$D = 1000$个随机傅里叶特征做线性支持向量机，同样统计误差。
:::

::: exercise exr:krn-cars-width {level=2 compute=true}
对@fig:krn-ridge中的汽车数据，在@sec:krn-representer的划分上计算核岭回归的测试均方误差，宽度从1到200，$\lambda = 0.1$取0.1和10。在同一划分上，把最好的结果与第2章的三次样条比较。
:::

::: exercise exr:krn-smo-steps {level=2 compute=true}
在环数据上运行@alg:krn-svm-smo，取$\sigma = 1$和$C = 10$，记录每一步的$\delta$和对偶目标。多少步能达到$\delta \le 10^{-3}$、$10^{-6}$和$10^{-9}$？与依次处理各对的@alg:ldual-svm-coordinate比较。
:::

::: exercise exr:krn-lean-gram {level=2 lean=true}
在 Lean 中使用 Mathlib，证明 @prop:krn-closure 的第一部分：实内积空间中特征的 Gram 矩阵是半正定的。Mathlib 中关于向量的结论为 `Matrix.posSemidef_gram`。

```lean
import Mathlib.Analysis.InnerProductSpace.GramMatrix

open Matrix
open scoped InnerProductSpace

theorem krn_feature_gram {X E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (φ : X → E) {n : ℕ} (x : Fin n → X) :
    (Matrix.of fun i j => ⟪φ (x i), φ (x j)⟫_ℝ).PosSemidef := by
  sorry
```
:::

::: lean exr:krn-lean-gram
:::

## 谈谈它

- 肿瘤的结果主要由宽度和惩罚项决定。谁应选择它们，以及基于哪些数据？
- 核方法会保留所有训练数据点来对新样本进行分类。这会对数据中人员的隐私产生什么影响？
- 高斯支持向量机画出的边界，并不是谁写下的公式。什么时候你会更愿意用一条医生能看懂的线性规则？
