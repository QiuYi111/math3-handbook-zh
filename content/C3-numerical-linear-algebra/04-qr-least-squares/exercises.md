---
title: 练习
---

::: exercise exr:qrl-house-34 {level=1}
使用@sec:qrl-householder的符号法则。

1. 对$x = (3, 4)$求$\alpha$、满足$v_1 = 1$的向量$v$以及$\beta$。验证$(I - \beta v v^{\mathsf T}) x = \alpha e_1$。
2. 对$x = (-3, 4)$做同样的事。
:::

::: exercise exr:qrl-givens-34 {level=1}
1. 证明当$c = \tfrac35$且$s = \tfrac45$时，该旋转把$(3, 4)$映到$(5, 0)$。
2. 对$(a, b) = (3, 4)$和$(a, b) = (4, 3)$分别按@alg:qrl-givens执行。每种情况走哪一分支？
3. 求把$(3, 4)$变为$(0, 5)$的旋转，即让第一个分量为零的旋转。
:::

::: exercise exr:qrl-cost-2n {level=1}
设 $m = 2n$。

1. 用@prop:qrl-householder-cost计算只求$R$时Householder QR的浮点运算次数，以及求$R$和$Q$的前$n$列时的浮点运算次数。
2. 计算正规方程的浮点运算次数：$A^{\mathsf T} A$（利用对称性）、$A^{\mathsf T} b$和Cholesky分解。哪一种更省？
:::

::: exercise exr:qrl-pivot-hand {level=1}
设$A$的列向量为$a_1 = (1, 0, 0)$和$a_2 = (2, 2, 1)$。

1. 列主元法首先选取哪一列？
2. 用Gram-Schmidt方法对置换后的列进行计算，求$A \Pi = Q R$中的$\lvert r_{11} \rvert$、$\lvert r_{12} \rvert$和$\lvert r_{22} \rvert$。
3. 检查@eq:qrl-pivot-decreasing，并验证$\lvert r_{11} r_{22} \rvert$等于由$a_1$和$a_2$张成的平行四边形的面积。
:::

::: exercise exr:qrl-reflection-product {level=2}
1. 证明Householder反射$H = I - 2 v v^{\mathsf T}/(v^{\mathsf T} v)$有一次特征值$-1$，特征值$1$的重数为$m - 1$。由此得出$\det H = -1$。
2. 证明一个$k$次反射的乘积是正交矩阵且行列式为$(-1)^{k}$。
3. 对阶数为 $n$ 的方阵使用 Householder QR 分解时，采用 $n - 1$ 或 $n$ 个反射。这如何决定 $\det A$ 的符号，与 $R$ 的对角线元素之间的关系？
:::

::: exercise exr:qrl-cgs-mgs-same {level=2}
在精确运算中，@alg:qrl-cgs和@alg:qrl-mgs计算出相同的$Q$和$R$。对$j$进行归纳，证明在@alg:qrl-mgs中，减去$q_i$之前的向量$w$为$a_j - \sum_{l < i} r_{lj} q_l$。
:::

::: exercise exr:qrl-augmented-nonsingular {level=2}
设 $A \in \mathbb{R}^{m \times n}$ 和 $\alpha > 0$。不借助奇异值分解，证明 $K_\alpha$ 为 @eq:qrl-augmented 中的非奇异矩阵，当且仅当 $A$ 具有满列秩。假设 $K_\alpha (y, z) = 0$，并将第一块行与 $y$ 取内积。
:::

::: exercise exr:qrl-padded-two {level=2}
设$A$的列向量为$a_1 = (3, 4)$和$a_2 = (2, 1)$。

1. 运行 @alg:qrl-mgs于 $A$。
2. 手算对$4 \times 2$矩阵@eq:qrl-padded进行@alg:qrl-householder-qr运算。验证$\beta_1 = \beta_2 = 1$，验证$v_k = (e_k, q_k)$，并确认三角因子为$-R$。
:::

::: exercise exr:qrl-hessenberg-rq {level=2}
设$H$为阶数为$n$的上赫申伯格矩阵，其由旋转变换分解为$H = Q R$，即@eq:qrl-hessenberg-qr。

1. 证明$R G_1^{\mathsf T}$在对角线以下的位置仅有非零元素，且位于位置$(2, 1)$。
2. 由数学归纳法证明$R Q = R G_1^{\mathsf T} \cdots G_{n - 1}^{\mathsf T}$是上赫申伯格矩阵。
3. 证明 $R Q = Q^{\mathsf T} H Q$，因此 $R Q$ 的特征值为 $H$。
:::

::: exercise exr:qrl-lean-rotation {level=2 lean=true}
在Lean中证明一个二阶矩阵，其行分别为$(c, -s)$和$(s, c)$，且$c^{2} + s^{2} = 1$是正交矩阵。`Matrix.mem_orthogonalGroup_iff`将成员关系转化为$A A^{\mathsf T} = I$，而`Matrix.mul_fin_two`按元素计算乘积。

```lean
import Mathlib

theorem rotation_mem_orthogonalGroup (c s : ℝ) (h : c ^ 2 + s ^ 2 = 1) :
    !![c, -s; s, c] ∈ Matrix.orthogonalGroup (Fin 2) ℝ := by
  sorry
```
:::

::: exercise exr:qrl-wy-two {level=2}
设 $H_1 = I - \beta_1 v_1 v_1^{\mathsf T}$ 和 $H_2 = I - \beta_2 v_2 v_2^{\mathsf T}$。

1. 展开$H_1 H_2$，并利用$H_1 H_2 = I - Y T Y^{\mathsf T}$求出$T$，用于$Y = [v_1 \; v_2]$。与@eq:qrl-wy比较。
2. 对于$m = 3$、$v_1 = (1, 1, 0)$和$v_2 = (0, 1, 1)$，结合$\beta_1 = \beta_2 = 1$，计算$T$，并在向量$e_1$上验证公式。
:::

::: exercise exr:qrl-rotation-error {level=3}
设$c$和$s$为浮点数，且$c^{2} + s^{2} = 1$精确成立，设$\hat{y}$为$G x$在$x \in \mathbb{R}^{2}$下的计算值，具有$y_1 = c x_1 + s x_2$和$y_2 = -s x_1 + c x_2$。

1. 使用@eq:bks-model来证明$\lvert \hat{y}_i - y_i \rvert \le \gamma_2 (\lvert c \rvert \lvert x_1 \rvert + \lvert s \rvert \lvert x_2 \rvert)$对$i = 1, 2$成立。
2. 得出 $\hat{y} = G x + f$ 与 $\lVert f \rVert_2 \le \sqrt{2} \gamma_2 \lVert x \rVert_2$ 的结论。这是对一次旋转情形下 @lem:qrl-apply-reflection 的类比。
3. 在实际计算中，$c$和$s$会被求出，并且仅近似满足$c^{2} + s^{2} = 1$。说明如何修改论点。
:::

::: exercise exr:qrl-padded-q {level=3}
设$q \in \mathbb{R}^{m}$的范数为1，设$P = I - v v^{\mathsf T}$与$v = (1, q) \in \mathbb{R}^{1 + m}$，是@thm:qrl-mgs-householder关于$n = 1$的反射。

1. 证明$P$是一个反射。
2. 证明 $P e_1 = (0, -q)$ 和 $P (0, z) = (-q^{\mathsf T} z, z - q q^{\mathsf T} z)$。
3. 利用第2部分说明，垫补矩阵的正交因子的前$n$列在精确算术中是$(0, -Q)$。
:::

::: exercise exr:qrl-kappa-squared {level=3}
本题说明$\kappa^{2} \tan \theta$项可以达到@thm:qrl-ls-perturbation。设$0 < \varepsilon < 1$且
$$ A = \begin{bmatrix} 1 & 0 \\ 0 & \varepsilon \\ 0 & 0 \end{bmatrix} , \qquad b = \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} . $$

1. 求 $x$、$r$、$\kappa_2(A)$ 和 $\tan \theta$。
2. 设$E$在位置$(3, 2)$处有唯一的非零项$\delta$。求$A + E$的最小二乘解（精确解）。
3. 证明$\lVert \delta x \rVert_2 / \lVert x \rVert_2 = (\lVert E \rVert_2 / \lVert A \rVert_2) \kappa^{2} \tan \theta + O(\delta^{2})$，并与@eq:qrl-ls-first-order比较。
:::

::: exercise exr:qrl-augmented-scaling {level=3}
设$A$的奇异值为$\sigma_1 \ge \dots \ge \sigma_n > 0$，且设$\kappa = \sigma_1 / \sigma_n$。

1. 对于$m > n$，使用@prop:qrl-augmented证明$K_\alpha$的最小特征值是$\min(\alpha, \lvert \lambda_n^{-} \rvert)$，最大特征值是$\lambda_1^{+}$。
2. 对于$\alpha = \sigma_n / \sqrt{2}$，证明$\kappa_2(K_\alpha) = \tfrac12 + \sqrt{\tfrac14 + 2 \kappa^{2}} \le 1 + \sqrt{2} \kappa$。
3. 对于$\sigma_1 = 1$和$\alpha = 1$，证明$\kappa_2(K_1) \ge 1.618 \kappa^{2}$。因此$K_1$的条件数与$A^{\mathsf T} A$一样差。
:::

::: exercise exr:qrl-kahan-singular {level=4 source=kahan1966}
设$K = K_n(\theta) = D U$如@prop:qrl-kahan证明所示。

1. 证明$U^{-1}$的$(i, j)$项等于$c (1 + c)^{j - i - 1}$，对于$j > i$。
2. 用$(1 + c)^{n - 1} s^{1 - n}$界住$K^{-1}$中的每一个元素，并得出$\sigma_n(K) \ge s^{n - 1} / (n (1 + c)^{n - 1})$。
3. 用@prop:qrl-kahan证明$c (1 + c)^{n - 2} \le \lvert r_{nn} \rvert / \sigma_n \le n (1 + c)^{n - 1}$。代入$n = 50$和$\theta = 1.2$计算两边，并与`TestKahan`的值$2.0 \cdot 10^{6}$比较。
:::

::: exercise exr:qrl-lauchli {level=4 source=lauchli1961}
三阶兰兰矩阵是
$$ A = \begin{bmatrix} 1 & 1 & 1 \\ \varepsilon & 0 & 0 \\ 0 & \varepsilon & 0 \\ 0 & 0 & \varepsilon \end{bmatrix} . $$

1. 计算 $A^{\mathsf T} A$ 及其特征值，并证明 $\kappa_2(A) = \sqrt{3 + \varepsilon^{2}}/\varepsilon$。
2. 设 $\varepsilon^{2} < u$，因此得 $\operatorname{fl}(1 + \varepsilon^{2}) = 1$。证明计算出的 $A^{\mathsf T} A$是奇异的，所以法方程失效。
3. 对$A$手算进行经典Gram-Schmidt和修改型Gram-Schmidt过程。仅对$\operatorname{fl}(1 + \varepsilon^{2}) = 1$四舍五入，其余运算保持精确。证明经典方法得到$\hat{q}_2^{\mathsf T} \hat{q}_3 = \tfrac12$，修改型方法得到$\hat{q}_2^{\mathsf T} \hat{q}_3 = 0$。计算$\hat{q}_1^{\mathsf T} \hat{q}_2$的值，分别对应两种方法。
:::

::: exercise exr:qrl-orthogonality-compute {level=3 compute=true}
重复实验@fig:qrl-orthogonality。

1. 对于$\kappa = 10, 10^{2}, \dots, 10^{14}$，构建一个$60 \times 12$矩阵$A = U \Sigma V^{\mathsf T}$，使用$\kappa_2(A) = \kappa$，并计算$\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2$在@alg:qrl-cgs、@alg:qrl-mgs、@alg:qrl-cgs2以及Householder QR情况下的结果。
2. 将经典方法和修正方法的斜率在十的幂尺度上进行拟合，并与 2 和 1 比较。
:::

## 谈谈它

- 经典Gram-Schmidt在$u \kappa^{2}$处失去正交性，然而Krylov求解器仍使用它，需运行两次。何时更便宜或更具并行性的方法值得付出两倍的算术开销？
- $\kappa^{2} \tan \theta$这一项属于问题本身，而非解法。如果数据不符合，何谓精确计算最小二乘解？
