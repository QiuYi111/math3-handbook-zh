---
title: 答案与解法
---

## 自我检测

::: answer chk:qrl-opening
1. $\hat{Q}^{\mathsf T} \hat{Q}$的$(i, j)$项为$\hat{q}_i^{\mathsf T} \hat{q}_j$。当这些数在$i = j$时为1、其余为0，即当$\hat{Q}^{\mathsf T} \hat{Q} = I$时，各列恰好是标准正交的。一个矩阵的2-范数仅当它是零矩阵时才为0。
2. 比值是$7.8 \cdot 10^{-11} / 9.5 \cdot 10^{-16} \approx 8 \cdot 10^{4}$。两个预测值分别是$u \kappa$和$u$，对应比值为$\kappa = 10^{6}$。测得比值约小12倍，因为豪斯霍尔德QR的损失大于$u$，而修正Gram-Schmidt的损失略小于$u \kappa$。
3. 在减去$q_i$之前，$w = a_j - \sum_{l < i} r_{lj} q_l$。向量$q_l$与$l < i$垂直于$q_i$，所以$q_i^{\mathsf T} w = q_i^{\mathsf T} a_j$。
:::

::: answer chk:qrl-householder
1. $\lVert x \rVert_2 = 5$且$x_1 < 0$，所以$\alpha = 5$。接着$v_1 = -3 - 5 = -8$，又$v = (-8, 4)/(-8) = (1, -\tfrac12)$。最后$\beta = 1 + \lvert x_1 \rvert / \lVert x \rVert_2 = \tfrac85$。
2. 由@eq:qrl-beta，得$\beta = 1 + \lvert x_1 \rvert / \lVert x \rVert_2$，又由$0 \le \lvert x_1 \rvert \le \lVert x \rVert_2$。
3. 对于$m = n = 1000$，@prop:qrl-householder-cost产生$2 n^{3} - \tfrac23 n^{3} = \tfrac43 n^{3} \approx 1.33 \cdot 10^{9}$次浮点运算。LU分解需要$\tfrac23 n^{3} \approx 6.7 \cdot 10^{8}$次，约为一半。
:::

::: answer chk:qrl-givens
1. 由于$\lvert b \rvert = \lvert a \rvert$，最后一支路径为：$t = b/a = -1$，$\tau = -\sqrt{2}$，$c = 1/\tau = -1/\sqrt{2}$，$s = t/\tau = 1/\sqrt{2}$和$r = a \tau = \sqrt{2}$。检验：$c a + s b = 1/\sqrt{2} + 1/\sqrt{2} = \sqrt{2}$和$-s a + c b = 1/\sqrt{2} - 1/\sqrt{2} = 0$。
2. 乘积仅改变第$i$行和第$k$行。在每一列中，它从两个旧项计算出两个新项，共需4个乘积和2个求和。
3. 反射的行列式是$-1$，旋转的行列式是$c^{2} + s^{2} = 1$。
:::

::: answer chk:qrl-stability
1. 矩阵$\hat{P}$不是正交矩阵，因为一般情况下$\hat{\beta} \ne 2/(\hat{v}^{\mathsf T} \hat{v})$。证明需要一个精确的正交变换，这样一系列步骤才能逆向撤销，而不会使误差增长。对$x$而言，精确的$P$就是这样的变换，计算结果与$P b$相差一个小的$f$。
2. 反射$P_k$由工作矩阵第$k$步的计算列定义，每一步一个，而每一列$j$都经过相同的步骤。它们不依赖于$j$。
3. 不，它指出$\hat{R}$是邻近矩阵的精确因子。前向误差$\hat{R} - R$也取决于从$A$到$R$的映射的条件。
:::

::: answer chk:qrl-gram-schmidt
1. 它们在第3行不同：经典Gram-Schmidt计算$q_i^{\mathsf T} a_j$，而修改型Gram-Schmidt计算$q_i^{\mathsf T} w$。经典Gram-Schmidt需要$a_j$直到循环结束，除了$w$。
2. 法向量是$v_k = (e_k, q_k)$，它满足$v_k^{\mathsf T} v_k = 1 + \lVert q_k \rVert_2^{2} = 2$，且$\beta_k = 2/(v_k^{\mathsf T} v_k)$。
3. 它从$1.7 \cdot 10^{-14}$增长到$5.6 \cdot 10^{-9}$，约是原来的$3 \cdot 10^{5}$倍，而$\kappa$增加了$10^{6}$。
:::

::: answer chk:qrl-ls-condition
1. 于是$r = 0$，所以$\theta = 0$，$\cos \theta = 1$和$\tan \theta = 0$。该界为$2 \kappa \varepsilon$：该问题的敏感性与方阵线性方程组相同。
2. 该论证需要一个正交矩阵$Q$与$A + \Delta A = Q [\hat{R}; 0]$和$b + \Delta b = Q \hat{c}$，使得$\hat{x}$最小化$\lVert Q^{\mathsf T} ((b + \Delta b) - (A + \Delta A) y) \rVert_2$。使用两个不同的正交矩阵时，两个反向误差不会属于同一个最小二乘问题。
3. $\lambda_n^{-} = \tfrac12 - \sqrt{\tfrac14 + 10^{-6}} \approx -10^{-6}$，保留两位数字$-1.0 \cdot 10^{-6}$。
:::

::: answer chk:qrl-pivoting
1. 在第$k$步，程序选取第$k$行至第$m$行中范数最大的一列；此后的反射不改变各列在第$k$行至第$m$行的范数。最终的$R$中，第$k + 1$列在这些行上的范数为$\sqrt{r_{k, k + 1}^{2} + r_{k + 1, k + 1}^{2}}$，至多为$\lvert r_{kk} \rvert$。所以$\lvert r_{k + 1, k + 1} \rvert \le \lvert r_{kk} \rvert$。
2. $U^{-1} = \begin{pmatrix} 1 & c & c + c^{2} \\ 0 & 1 & c \\ 0 & 0 & 1 \end{pmatrix}$，以及$c + c^{2} = c (1 + c)$。乘以$U$来检验：$U$的第一行与$U^{-1}$的第三列的乘积是$(c + c^{2}) - c \cdot c - c \cdot 1 = 0$。
3. 解是$x$与$T y_{1 : k} = c_{1 : k}$的组合，且$y_{k + 1 : n}$为自由变量。由于$x = \Pi Z y$与$\Pi Z$正交，故有$\lVert x \rVert_2^{2} = \lVert y_{1 : k} \rVert_2^{2} + \lVert y_{k + 1 : n} \rVert_2^{2}$，其值对$y_{k + 1 : n} = 0$而言是最小的。
:::

## 习题

::: solution exr:qrl-house-34
1. $\alpha = -5$，$v_1 = 3 + 5 = 8$，$v = (1, \tfrac12)$，$\beta = 2/(1 + \tfrac14) = \tfrac85$。然后$v^{\mathsf T} x = 3 + 2 = 5$，且$x - \tfrac85 \cdot 5 \, v = (3, 4) - 8 (1, \tfrac12) = (-5, 0)$。
2. $\alpha = 5$，$v_1 = -3 - 5 = -8$，$v = (1, -\tfrac12)$，$\beta = \tfrac85$。然后$v^{\mathsf T} x = -3 - 2 = -5$，且$x + 8 v = (-3, 4) + (8, -4) = (5, 0)$。
:::

::: solution exr:qrl-givens-34
1. $c \cdot 3 + s \cdot 4 = \tfrac{9 + 16}{5} = 5$ 和 $-s \cdot 3 + c \cdot 4 = \tfrac{-12 + 12}{5} = 0$。
2. 对于$(3, 4)$，由$\lvert b \rvert > \lvert a \rvert$得$t = \tfrac34$、$\tau = \tfrac54$、$s = \tfrac45$、$c = \tfrac35$、$r = 5$。对于$(4, 3)$，运行最后一个分支：$t = \tfrac34$、$\tau = \tfrac54$、$c = \tfrac45$、$s = \tfrac35$、$r = 5$。
3. 我们需要 $3 c + 4 s = 0$ 和 $-3 s + 4 c = 5$。第一个给出 $(c, s) = \lambda (4, -3)$，第二个给出 $25 \lambda = 5$。所以 $c = \tfrac45$ 和 $s = -\tfrac35$。
:::

::: solution exr:qrl-cost-2n
1. $R$只需$2 (2n) n^{2} - \tfrac23 n^{3} = \tfrac{10}{3} n^{3}$次浮点运算，而取$R$的$Q(:, 1{:}n)$需要$\tfrac{20}{3} n^{3}$次。
2. $A^{\mathsf T} A$利用对称性需要$m n^{2} = 2 n^{3}$次运算，$A^{\mathsf T} b$需要$2 m n = 4 n^{2}$次运算，Cholesky分解需要$\tfrac13 n^{3}$次运算。按主导项计，总运算量为$\tfrac73 n^{3}$，低于当$R$时豪斯霍尔德QR的$\tfrac{10}{3} n^{3}$。
:::

::: solution exr:qrl-pivot-hand
1. $\lVert a_1 \rVert_2 = 1$和$\lVert a_2 \rVert_2 = 3$，所以$a_2$在前面。
2. $r_{11} = 3$和$q_1 = (2, 2, 1)/3$。接着$r_{12} = q_1^{\mathsf T} a_1 = \tfrac23$、$w = a_1 - \tfrac23 q_1 = (\tfrac59, -\tfrac49, -\tfrac29)$和$r_{22} = \lVert w \rVert_2 = \sqrt{45}/9 = \sqrt{5}/3 \approx 0.745$。豪斯霍尔德QR给出的数相同，只差符号。
3. $3 \ge 0.745$。面积为$\lVert a_1 \times a_2 \rVert_2 = \lVert (0, -1, 2) \rVert_2 = \sqrt{5}$，且$r_{11} r_{22} = 3 \cdot \sqrt{5}/3 = \sqrt{5}$。
:::

::: solution exr:qrl-reflection-product
1. $H v = v - 2 v = -v$，并且对每个与$v$正交的$w$都有$H w = w$。这些是$1 + (m - 1)$个线性无关的特征向量，而行列式是特征值的乘积，即$-1$。
2. 正交矩阵的乘积仍是正交矩阵，因为 $(H_1 H_2)^{\mathsf T} H_1 H_2 = H_2^{\mathsf T} H_2 = I$。行列式具有乘法性，所以 $k$ 次反射的乘积的行列式是 $(-1)^{k}$。
3. $A = Q R$ 与 $Q$ 是所用的 $k$ 次反射的乘积，因此 $\det A = (-1)^{k} r_{11} \cdots r_{nn}$。若某一步中 $x = 0$，且 `House` 返回 $\beta = 0$，则该步不使用反射，不计入次数。
:::

::: solution exr:qrl-cgs-mgs-same
假设两种方法得到相同的$q_1, \dots, q_{j - 1}$且它们标准正交。在修正 Gram-Schmidt 方法中，在减去$q_i$之前，对$i$作归纳可得$w = a_j - \sum_{l < i} r_{lj} q_l$。因此 $q_i^{\mathsf T} w = q_i^{\mathsf T} a_j - \sum_{l < i} r_{lj} q_i^{\mathsf T} q_l = q_i^{\mathsf T} a_j$，与经典 Gram-Schmidt 方法中的系数相同。系数一致，所以最终的$w = a_j - \sum_{i < j} r_{ij} q_i$一致，$r_{jj}$和$q_j$也一致。
:::

::: solution exr:qrl-augmented-nonsingular
设 $K_\alpha (y, z) = 0$，即 $\alpha y + A z = 0$ 和 $A^{\mathsf T} y = 0$。则 $0 = y^{\mathsf T} (\alpha y + A z) = \alpha \lVert y \rVert_2^{2} + (A^{\mathsf T} y)^{\mathsf T} z = \alpha \lVert y \rVert_2^{2}$，所以 $y = 0$，进而 $A z = 0$。若 $A$ 满列秩，则 $z = 0$，且 $K_\alpha$ 非奇异。若存在某个 $z \ne 0$ 使 $A z = 0$，则 $K_\alpha (0, z) = 0$，且 $K_\alpha$ 奇异。
:::

::: solution exr:qrl-padded-two
1. $r_{11} = 5$和$q_1 = (0.6, 0.8)$。然后$r_{12} = q_1^{\mathsf T} a_2 = 1.2 + 0.8 = 2$，$w = (2, 1) - 2 (0.6, 0.8) = (0.8, -0.6)$，$r_{22} = 1$和$q_2 = (0.8, -0.6)$。
2. 填充后的矩阵两列为 $(0, 0, 3, 4)$ 和 $(0, 0, 2, 1)$。第1步：$x = (0, 0, 3, 4)$、$\alpha = -5$，得 $x - \alpha e_1 = (5, 0, 3, 4)$，所以 $v_1 = (1, 0, 0.6, 0.8) = (e_1, q_1)$ 和 $\beta_1 = 2/2 = 1$。对第2列，得 $v_1^{\mathsf T} (0, 0, 2, 1) = 2$，新列为 $(0, 0, 2, 1) - 2 v_1 = (-2, 0, 0.8, -0.6)$。第2步处理第2到第4行：$x = (0, 0.8, -0.6)$、$\alpha = -1$，得 $x - \alpha e_1 = (1, 0.8, -0.6)$，所以在完整坐标下得 $v_2 = (0, 1, 0.8, -0.6) = (e_2, q_2)$，以及 $\beta_2 = 1$。三角因子是 $\begin{pmatrix} -5 & -2 \\ 0 & -1 \end{pmatrix} = -R$。
:::

::: solution exr:qrl-hessenberg-rq
1. $G_1^{\mathsf T}$ 从右侧作用，把 $R$ 的第1、2列替换为它们的线性组合。$R$ 的第2列在第1、2行非零，第1列仅在第1行非零。所以新的第1、2列只可能在第1、2行非零，对角线下只有 $(2, 1)$ 非零。
2. 假设 $R G_1^{\mathsf T} \cdots G_{k - 1}^{\mathsf T}$ 除条目 $(i + 1, i)$（其中 $i < k$）外是上三角矩阵。旋转 $G_k^{\mathsf T}$ 组合第 $k$ 列和第 $k + 1$ 列。第 $k + 1$ 列尚未处理，因此在第 $k + 1$ 行以下为零。第 $k$ 列在第 $k$ 行以下为零，因为先前的旋转只对 $i < k$ 在 $(i + 1, i)$ 处产生非零元。所以新列在第 $k + 1$ 行以下为零，对角线以下的新非零元至多在 $(k + 1, k)$ 处。
3. $R = Q^{\mathsf T} H$，所以 $R Q = Q^{\mathsf T} H Q$，它与 $H$ 相似。
:::

::: solution exr:qrl-lean-rotation
用`Matrix.mem_orthogonalGroup_iff`之后，目标是 $A \cdot \operatorname{star} A = 1$。战术`ext`和`fin_cases`把它拆成四个元素，再用`simp`和`Matrix.mul_apply`、`Fin.sum_univ_two`把每个元素写成两个乘积之和。在 $\mathbb{R}$ 上，数的 star 值就是该数本身。四个元素是 $c^{2} + s^{2} = 1$、$c s - s c = 0$、$s c - c s = 0$ 和 $s^{2} + c^{2} = 1$。对角元素由假设经 `linear_combination h` 得到，非对角元素由 `ring` 得到。

```lean
import Mathlib

theorem rotation_mem_orthogonalGroup (c s : ℝ) (h : c ^ 2 + s ^ 2 = 1) :
    !![c, -s; s, c] ∈ Matrix.orthogonalGroup (Fin 2) ℝ := by
  rw [Matrix.mem_orthogonalGroup_iff]
  ext i j
  fin_cases i <;> fin_cases j <;>
    simp [Matrix.mul_apply, Fin.sum_univ_two] <;>
    first | linear_combination h | ring
```
:::

::: solution exr:qrl-wy-two
1. $H_1 H_2 = I - \beta_1 v_1 v_1^{\mathsf T} - \beta_2 v_2 v_2^{\mathsf T} + \beta_1 \beta_2 (v_1^{\mathsf T} v_2) v_1 v_2^{\mathsf T}$。这就是 $I - Y T Y^{\mathsf T}$，其中
$$ T = \begin{pmatrix} \beta_1 & -\beta_1 \beta_2 v_1^{\mathsf T} v_2 \\ 0 & \beta_2 \end{pmatrix} , $$
对 $k = 2$，这就是@eq:qrl-wy。
2. $v_1^{\mathsf T} v_2 = 1$，所以 $T = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix}$。直接计算得 $H_2 e_1 = e_1$ 和 $H_1 e_1 = e_1 - v_1 = (0, -1, 0)$。由公式得 $Y^{\mathsf T} e_1 = (1, 0)$、$T (1, 0) = (1, 0)$、$Y (1, 0) = v_1$ 和 $e_1 - v_1 = (0, -1, 0)$。
:::

::: solution exr:qrl-rotation-error
1. $\hat{y}_1 = (c x_1 (1 + \delta_1) + s x_2 (1 + \delta_2))(1 + \delta_3)$，其中 $\lvert \delta_i \rvert \le u$。由@lem:bks-gamma-rules得 $\hat{y}_1 - y_1 = c x_1 \theta_2 + s x_2 \theta_2'$，其中 $\lvert \theta_2 \rvert, \lvert \theta_2' \rvert \le \gamma_2$。对 $\hat{y}_2$ 也成立。
2. 由柯西-施瓦茨不等式 $\lvert c \rvert \lvert x_1 \rvert + \lvert s \rvert \lvert x_2 \rvert \le \sqrt{c^{2} + s^{2}} \lVert x \rVert_2 = \lVert x \rVert_2$，所以每个 $\lvert f_i \rvert \le \gamma_2 \lVert x \rVert_2$，且 $\lVert f \rVert_2 \le \sqrt{2} \gamma_2 \lVert x \rVert_2$。
3. 把计算出的 $\hat{c} = c (1 + \epsilon_1)$ 和 $\hat{s} = s (1 + \epsilon_2)$ 写出，其中 $c^{2} + s^{2} = 1$ 精确成立，而 $\lvert \epsilon_i \rvert$ 是 $u$ 的小倍数。$\hat{c}$ 和 $\hat{s}$ 的相对误差并入 $\delta_i$，上界变为 $\tilde{\gamma}_1 \lVert x \rVert_2$，常数更大。
:::

::: solution exr:qrl-padded-q
1. $v^{\mathsf T} v = 1 + \lVert q \rVert_2^{2} = 2$，所以 $P = I - 2 v v^{\mathsf T}/(v^{\mathsf T} v)$。
2. $v^{\mathsf T} e_1 = 1$，所以 $P e_1 = e_1 - v = (0, -q)$。对于 $(0, z)$，$v^{\mathsf T} (0, z) = q^{\mathsf T} z$，所以 $P (0, z) = (0, z) - (q^{\mathsf T} z)(1, q) = (-q^{\mathsf T} z, z - q q^{\mathsf T} z)$。
3. 在精确运算中，$\tilde{A} = \tilde{Q} [-R; 0]$，所以 $\tilde{Q}$ 的前 $n$ 列是 $\tilde{A} (-R)^{-1} = (0, -A R^{-1}) = (0, -Q)$。对 $n = 1$，这就是第2部分：$\tilde{Q} e_1 = P e_1 = (0, -q)$。
:::

::: solution exr:qrl-kappa-squared
1. $A^{\mathsf T} b = (1, 0)$ 和 $A^{\mathsf T} A = \operatorname{diag}(1, \varepsilon^{2})$，所以 $x = (1, 0)$、$A x = (1, 0, 0)$ 和 $r = (0, 0, 1)$。奇异值为 1 和 $\varepsilon$，所以 $\kappa_2(A) = 1/\varepsilon$，且 $\tan \theta = \lVert r \rVert_2 / \lVert A x \rVert_2 = 1$。
2. $A + E$的列是$(1, 0, 0)$和$(0, \varepsilon, \delta)$，它们是正交的。所以$x_1 = 1$和$x_2 = (0, \varepsilon, \delta)^{\mathsf T} b / (\varepsilon^{2} + \delta^{2}) = \delta / (\varepsilon^{2} + \delta^{2})$。
3. $\lVert \delta x \rVert_2 / \lVert x \rVert_2 = \delta / (\varepsilon^{2} + \delta^{2}) = \delta / \varepsilon^{2} + O(\delta^{3})$。取 $\lVert E \rVert_2 / \lVert A \rVert_2 = \delta$ 和 $\kappa^{2} \tan \theta = 1/\varepsilon^{2}$，即得所证结论。在@eq:qrl-ls-first-order中，有 $E x = 0$ 和 $E^{\mathsf T} r = (0, \delta)$，所以 $\delta x = (A^{\mathsf T} A)^{-1} (0, \delta) = (0, \delta/\varepsilon^{2})$：只有含 $r$ 的项存在。
:::

::: solution exr:qrl-augmented-scaling
1. 特征值是 $\alpha$ 和 $\lambda_i^{\pm}$。由于 $\lambda_i^{+} \lambda_i^{-} = -\sigma_i^{2}$ 和 $\lambda_i^{+} + \lambda_i^{-} = \alpha$，$\lvert \lambda_i^{-} \rvert = \sqrt{\alpha^{2}/4 + \sigma_i^{2}} - \alpha/2$ 随 $\sigma_i$ 增大，且 $\lambda_i^{+} > \alpha$。所以最小的是 $\min(\alpha, \lvert \lambda_n^{-} \rvert)$，最大的是 $\lambda_1^{+}$，后者大于 $\lvert \lambda_1^{-} \rvert = \lambda_1^{+} - \alpha$。
2. 当 $\alpha = \sigma_n/\sqrt{2}$ 时，有 $\sigma_n^{2} = 2 \alpha^{2}$ 和 $\lvert \lambda_n^{-} \rvert = \sqrt{\alpha^{2}/4 + 2 \alpha^{2}} - \alpha/2 = \tfrac32 \alpha - \tfrac12 \alpha = \alpha$。所以 $\kappa_2(K_\alpha) = \lambda_1^{+}/\alpha = \tfrac12 + \sqrt{\tfrac14 + \sigma_1^{2}/\alpha^{2}} = \tfrac12 + \sqrt{\tfrac14 + 2 \kappa^{2}}$。由于 $\sqrt{a + b} \le \sqrt{a} + \sqrt{b}$，这个值至多为 $1 + \sqrt{2} \kappa$。
3. $\lambda_1^{+} = \tfrac12 + \sqrt{\tfrac54} \approx 1.618$，且 $\lvert \lambda_n^{-} \rvert = \sigma_n^{2} / (\sqrt{\tfrac14 + \sigma_n^{2}} + \tfrac12) \le \sigma_n^{2} \le 1 = \alpha$。所以 $\kappa_2(K_1) \ge 1.618/\sigma_n^{2} = 1.618 \kappa^{2}$。
:::

::: solution exr:qrl-kahan-singular
1. 这是@prop:qrl-kahan的证明中的计算，将 $n$ 换成 $j$：$U^{-1}$ 的第 $j$ 列解 $U w = e_j$，该方程只涉及前 $j$ 行和列。
2. $K^{-1} = U^{-1} D^{-1}$ 的 $(i, j)$ 元素是 $(U^{-1})_{ij} s^{1 - j}$。对 $j = i$，它是 $s^{1 - i} \le s^{1 - n}$；对 $j > i$，它是 $c (1 + c)^{j - i - 1} s^{1 - j} \le (1 + c)^{n - 1} s^{1 - n}$。所以 $\lVert K^{-1} \rVert_2 \le \lVert K^{-1} \rVert_F \le n (1 + c)^{n - 1} s^{1 - n}$，且 $\sigma_n = 1/\lVert K^{-1} \rVert_2 \ge s^{n - 1}/(n (1 + c)^{n - 1})$。
3. 取 $\lvert r_{nn} \rvert = s^{n - 1}$ 时，第2部分给出上界，@prop:qrl-kahan 的第3部分给出下界。对 $\theta = 1.2$，有 $c = 0.3624$，上、下界分别为 $c (1 + c)^{48} = 1.0 \cdot 10^{6}$ 和 $50 (1 + c)^{49} = 1.9 \cdot 10^{8}$。该值 $2.0 \cdot 10^{6}$ 接近下界。
:::

::: solution exr:qrl-lauchli
1. $A^{\mathsf T} A = \mathbf{1} \mathbf{1}^{\mathsf T} + \varepsilon^{2} I$，其中 $\mathbf{1} = (1, 1, 1)$。其特征值为 $3 + \varepsilon^{2}$，对应 $\mathbf{1}$；以及 $\varepsilon^{2}$，重数为 2，对应与 $\mathbf{1}$ 正交的向量。矩阵 $A$ 的奇异值是这些特征值的平方根，所以 $\kappa_2(A) = \sqrt{3 + \varepsilon^{2}}/\varepsilon$。
2. 对角线上的元素 $1 + \varepsilon^{2}$ 四舍五入后为 1，其余元素均为 1。计算得到的矩阵是 $\mathbf{1} \mathbf{1}^{\mathsf T}$，秩为 1。
3. 两种方法都得到 $r_{11} = 1$ 和 $\hat{q}_1 = (1, \varepsilon, 0, 0)$，然后得到 $r_{12} = 1$、$w = (0, -\varepsilon, \varepsilon, 0)$ 和 $\hat{q}_2 = (0, -1, 1, 0)/\sqrt{2}$。所以两种方法的 $\hat{q}_1^{\mathsf T} \hat{q}_2 = -\varepsilon/\sqrt{2}$ 相同。对第3列，两种方法都计算 $r_{13} = 1$。经典 Gram-Schmidt 方法计算 $r_{23} = \hat{q}_2^{\mathsf T} a_3 = 0$，得 $w = (0, -\varepsilon, 0, \varepsilon)$ 和 $\hat{q}_3 = (0, -1, 0, 1)/\sqrt{2}$，其中 $\hat{q}_2^{\mathsf T} \hat{q}_3 = \tfrac12$。修正 Gram-Schmidt 方法由 $w = a_3 - \hat{q}_1 = (0, -\varepsilon, 0, \varepsilon)$ 计算 $r_{23}$，得 $r_{23} = \varepsilon/\sqrt{2}$、$w = (0, -\tfrac{\varepsilon}{2}, -\tfrac{\varepsilon}{2}, \varepsilon)$ 和 $\hat{q}_3 = (0, -1, -1, 2)/\sqrt{6}$，其中 $\hat{q}_2^{\mathsf T} \hat{q}_3 = 0$。$\hat{R}$ 的对角线元素，经典方法为 $1$、$\sqrt{2} \varepsilon$、$\sqrt{2} \varepsilon$，修正方法为 $1$、$\sqrt{2} \varepsilon$、$\sqrt{3/2} \, \varepsilon$。
:::

::: solution exr:qrl-orthogonality-compute
程序包`qr`的测试`TestOrthogonality`完成第1部分。例如，对 $\kappa = 10^{6}$ 它会输出 $8.7 \cdot 10^{-7}$、$1.7 \cdot 10^{-11}$、$6.9 \cdot 10^{-16}$ 和 $7.2 \cdot 10^{-16}$。这些数值与开头一节的表不同，因为该测试用 $\kappa$ 的指数作为随机 $U$ 和 $V$ 的种子，而`TestOpening`使用另一个种子。

1. 经典方法从$u \kappa^{2}$开始沿用至$\kappa = 10^{7}$，在$10^{9}$之后为一阶精度。修正方法在整个区间上遵循$u \kappa$。另外两个方法始终低于$10^{-15}$。
2. 兰兰用经典方法拟合损失相对于$\log_{10}$在$\log_{10} \kappa$范围内的变化（当$\kappa \le 10^{7}$时），得到的斜率接近2。在整个范围内，修正方法得到的斜率接近1，但不同矩阵之间存在波动。
:::
