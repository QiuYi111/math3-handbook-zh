---
title: 答案与解法
---

## 自我检测

::: answer chk:arn-opening
1. 每件产品约需 $2 \cdot 49{,}600$ 亿次浮点运算，因此30件产品需 $2{,}976{,}000$ 亿次浮点运算，约等于 $3 \cdot 10^{6}$。这大约是 $1.3 \cdot 10^{12}$ 的 $4.4 \cdot 10^{5}$ 倍少。
2. 由@thm:man-courant-fischer可知，$\lambda_{\max}$是$x^{\mathsf T} A x / x^{\mathsf T} x$在$x \ne 0$上的最大值。
3. $\mathcal{K}_{30}$上最佳 Rayleigh 商是包含$x_{29}$的集合上的最大值。
:::

::: answer chk:arn-arnoldi
1. $A e_1 = e_2$，所以 $h_{11} = 0$，$w = e_2$，$h_{21} = 1$和 $v_2 = e_2$。
2. $A v_j$位于由$v_1, \dots, v_{j + 1}$张成的$\mathcal{K}_{j + 1}$中，且$v_i$对于$i > j + 1$与这些正交。
3. $V_{51}$的51个向量占用$51 \cdot 8 \cdot 10^{6}$个字节，共408兆字节。
:::

::: answer chk:arn-ritz
1. 残差是$9 \cdot 10^{-4}$、$10^{-4}$和$10^{-9}$。只有第三组的残差较小。
2. 每个 Ritz 值都具有$y^{\mathsf T} A y$的形式，其中$y$是单位向量，由@thm:man-courant-fischer可知，这些数位于$[\lambda_{\min}, \lambda_{\max}]$中。
3. 由@thm:arn-minimal可知，对以$[1, 20]$中的切比雪夫点为根的首一多项式$p$，$\lVert p_4(A) v_1 \rVert$不超过$\lVert p(A) v_1 \rVert$，其值为 751.1。
:::

::: answer chk:arn-lanczos
1. $v_1 = (1, 1)^{\mathsf T} / \sqrt{2}$给出$\alpha_1 = 2$、$w = (-1, 1)^{\mathsf T} / \sqrt{2}$、$\beta_1 = 1$和$\alpha_2 = 2$。$T_2 = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$的 Ritz 值为 1 和 3，即$A$的特征值。
2. 对于$i \le j - 2$、$v_i^{\mathsf T} A v_j = (A v_i)^{\mathsf T} v_j = 0$，由于$A v_i \in \mathcal{K}_{i + 1} \subseteq \mathcal{K}_{j - 1}$和$v_j \perp \mathcal{K}_{j - 1}$。
3. 次数为$2 \cdot 10 - 1 = 19$。
:::

::: answer chk:arn-convergence
1. $A$的最小特征值是$-A$的最大特征值，间隙为 1，分布范围为$98$，因此同$\lambda_1$的情形一样，有$\gamma = 1/98$和$\rho = 0.668$。
2. $v_1 \in \mathcal{K}_k$，所以由@eq:arn-theta-max$\theta_1 \ge v_1^{\mathsf T} A v_1$。
3. 在精确运算中，$\mathcal{K}_k$始终与$u_1$正交，因此$\theta_1$以速度$u_j^{\mathsf T} v_1 \ne 0$趋近最大特征值$\lambda_j$；当$u_2^{\mathsf T} v_1 \ne 0$时，这一速度就是$\lambda_2$。在浮点运算中，舍入会在若干步后引入$u_1$的分量。
:::

::: answer chk:arn-finite
1. 该分量最多约为$\varepsilon_{\mathrm{mach}} \lVert A \rVert / 10^{-10} = 2.2 \cdot 10^{-16} \cdot 8 / 10^{-10} \approx 1.8 \cdot 10^{-5}$。
2. 在精确运算中，$\mathcal{K}_k$在每个特征子空间中只包含一个方向，因此由交错定理可知，同一个特征值不会被找到两次。
3. 由@eq:arn-paige可知，新向量只在已收敛的 Ritz 向量方向上产生分量，而这样的向量很少。
:::

::: answer chk:arn-restart
1. 重启后留下一个长度为 5 的分解，再经过$p = 10$步 Lanczos 迭代可恢复到长度 15，因此需要 10 次矩阵向量乘积。
2. 在谱内有$\sigma$时，$A - \sigma I$具有正负特征值，而Cholesky需要正定矩阵。
3. 移位的 QR 步作用于小矩阵$H_m$，$V_m Q$则把存储的向量组合起来。与$A$的乘积只出现在$p$个新的 Arnoldi 步中。
:::

## 练习题

::: solution exr:arn-ritz-2x2
1. $A v_1 = (2, 1)^{\mathsf T}$给出$\alpha_1 = 2$、$w = e_2$、$\beta_1 = 1$和$v_2 = e_2$。然后$A v_2 - \beta_1 v_1 = (0, 2)^{\mathsf T}$、$\alpha_2 = 2$、$w = 0$和$\beta_2 = 0$。
2. $T_1 = (2)$的 Ritz 值为 2，对应$s = 1$，因此残差为$\beta_1 \cdot 1 = 1$。有某个特征值位于$[1, 3]$中，1 和 3 都在其中。
3. $T_2 = A$，其特征值为1和3。
:::

::: solution exr:arn-arnoldi-cost
1. 乘积：$300 \cdot 10^{7} = 3 \cdot 10^{9}$次浮点运算。Gram-Schmidt 方法：$2 n k (k + 1) = 1.806 \cdot 10^{11}$次浮点运算。存储空间：301个向量，每个8兆字节，共2408兆字节。
2. 每步耗费 $10 n + 9 n$ 次浮点运算，共耗费 $300 \cdot 1.9 \cdot 10^{7} = 5.7 \cdot 10^{9}$ 次浮点运算。该过程保持三个向量，占用 24 兆字节。
3. $V_{30}$的30个向量以及残差，共31个向量，占用约248兆字节。
:::

::: solution exr:arn-breakdown
由构造可知，$A v_j$在垂直于$\mathcal{K}_j$的方向上的分量就是$h_{j + 1, j} v_{j + 1} = A v_j - \sum_{i \le j} h_{ij} v_i$。因此，$h_{j + 1, j} = 0$当且仅当$A v_j \in \mathcal{K}_j$。由于对$i < j$有$A v_i \in \mathcal{K}_{i + 1} \subseteq \mathcal{K}_j$，这恰好等价于$A \mathcal{K}_j \subseteq \mathcal{K}_j$。向量$v_j$等于将$A^{j - 1} v$除以一个非零数，再加上一个$\mathcal{K}_{j - 1}$中的向量，因此$A v_j \in \mathcal{K}_j$当且仅当$A^{j} v \in \mathcal{K}_j$。也就是说，存在一个次数为$j$的首一多项式$p$，使得$p(A) v = 0$成立。次数更低的首一多项式都不满足这一条件，因为该过程进行了$j - 1$步，且$v, \dots, A^{j - 1} v$线性无关。因此，$j$是$v$的最小多项式的次数。于是$A V_j = V_j H_j$，再由$H_j s = \theta s$可得$A (V_j s) = \theta V_j s$，其中$V_j s \ne 0$。
:::

::: solution exr:arn-field-of-values
1. Ritz 值对$\lVert s \rVert = 1$可写成$\theta = s^{*} H_k s$，并且对单位向量$y = V_k s$有$s^{*} H_k s = y^{*} A y$。
2. $v_1 = (1, 1)^{\mathsf T} / \sqrt{2}$和$A v_1 = (5, 1)^{\mathsf T} / \sqrt{2}$，所以$h_{11} = 3$，$w = (2, -2)^{\mathsf T} / \sqrt{2}$和$h_{21} = 2$。
3. $x^{*} A x = 1 + 4 \bar{x}_1 x_2$，且$\bar{x}_1 x_2$可取模不超过$\lvert x_1 \rvert \lvert x_2 \rvert \le 1/2$的任意值。因此$W(A)$是圆盘$\lvert z - 1 \rvert \le 2$。Ritz 值 3 位于其边界上，与二重特征值 1 的距离为 2。
:::

::: solution exr:arn-ritz-interlace
$T_k$是对称矩阵$T_{k + 1}$的$k \times k$顺序主子块，因此由@cor:man-interlacing可得这些不等式。假设所有$\beta_j > 0$，且$\theta$同时是这两个矩阵的特征值。它们的特征多项式满足@eq:arn-pi-recurrence，因此由$\pi_{k + 1}(\theta) = \pi_k(\theta) = 0$可得$\pi_{k - 1}(\theta) = 0$。逐步向下推导，会得到$\pi_0(\theta) = 0$，但这与$\pi_0 = 1$矛盾。因此不等式是严格的。
:::

::: solution exr:arn-gauss-degree
1. 由@eq:arn-pi-recurrence之后的论证可得$\pi_k(A) v_1 = \beta_1 \cdots \beta_k \, v_{k + 1}$，因此左边等于$\lVert \pi_k(A) v_1 \rVert^{2} = (\beta_1 \cdots \beta_k)^{2}$。对每个 Ritz 值，右边有$\pi_k(\theta_i) = 0$。
2. $\alpha_1 = 2$和$\pi_1(t) = t - 2$。左边是$\frac{1}{3}(1 + 0 + 1) = 2/3 = \beta_1^{2}$，右边是$\pi_1(2)^{2} = 0$。
:::

::: solution exr:arn-kaniel-paige-vector
1. $\tan^{2} \angle(y, u_1) = \sum_{i \ge 2} c_i^{2} p(\lambda_i)^{2} / (c_1^{2} p(\lambda_1)^{2}) \le \tan^{2} \phi_1 / C_{k - 1}(1 + 2 \gamma)^{2}$，因为当$i \ge 2$时，有$\lvert p(\lambda_i) \rvert \le 1$。
2. $\tan \phi_1 = \sqrt{99}$和$C_{29}(1 + 2/98) = 173.44$，所以该上界是$0.0574$。
3. 这就是@thm:arn-kaniel-paige证明中的计算。结合第一部分，就得到该例题的界$99 \cdot 0.0574^{2} = 0.33$。
:::

::: solution exr:arn-restart-exact-shift
1. $H_m - \mu I$是奇异的，且其前$m - 1$列线性无关，因为$H_m$是不可约的。因此$r_{mm} = 0$，$R Q$的最后一行是 0，而$R Q + \mu I$的最后一行是$\mu e_m^{\mathsf T}$。
2. 第一步之后，$H$呈分块形式：前$(m - 1) \times (m - 1)$块为$H'$，最后一行为$\mu_1 e_m^{\mathsf T}$。$H'$的特征值是$H_m$除这些特征值以外的其他特征值。在下一次QR步骤中，元素$(m, m - 1)$已经为零，所以最后一步旋转是恒等变换。这一步对$H'$的作用，相当于带精确位移的QR步骤。由归纳法，经过$p$步后，对$j = k, \dots, m - 1$中的元素$h^{+}_{j + 1, j}$都为零。
3. $H^{+}$是分块上三角矩阵，前导块为$H_k^{+}$，尾部块的对角线上是位移值。它的特征值就是$H_m$的特征值，因此$H_k^{+}$的特征值就是除这些位移值以外的特征值。
:::

::: solution exr:arn-paige-identity
1. $(T R)_{ij} = \sum_l t_{il} r_{lj}$需要$\lvert i - l \rvert \le 1$和$l < j$，所以$i \le j$。对于$i = j$而言，仅剩下$l = j - 1$，得到$\beta_{j - 1} r_{j - 1, j}$。同样地，$(R T)_{ij} = \sum_l r_{il} t_{lj}$需要$l > i$和$\lvert l - j \rvert \le 1$，所以$i \le j$，而对于$i = j$，仅剩下$l = j + 1$，得到$r_{j, j + 1} \beta_j$。
2. $T R^{\mathsf T} - R^{\mathsf T} T = (R T)^{\mathsf T} - (T R)^{\mathsf T} = -X^{\mathsf T}$，因为$T$是对称的。
3. $s^{\mathsf T} T R s = \theta s^{\mathsf T} R s = s^{\mathsf T} R T s$.
:::

::: solution exr:arn-compute-laplacian
1. 特征值是 $4 - 2 \cos(i \pi / 31) - 2 \cos(j \pi / 31)$。十个最大的不同特征值分别是 7.979477、7.948799、7.918120、7.898017、7.867338、7.827654、7.816557、7.796976、7.746194 和 7.738432。具有 $i \ne j$ 的特征值是二重的。
2. 以`lcg(900, 1)`为起始向量，在`krylov_test.go`中两种模式给出的计数相同：当$k = 80$时为2，当$k = 100$时为4，当$k = 120$时为6，当$k = 150$时为10。直到$k = 150$之前，正交性的丧失并不改变那些重要的瑞茨值。
3. 不做重新正交化时，7.979477和7.948799各出现两次。做完全重新正交化时，7.979477出现一次，7.948799出现两次。特征值7.979477是单特征值，所以它的第二次出现是虚影。特征值7.948799是二重特征值，舍入误差引入了它特征空间中的第二个特征向量。若不完整运行，就无法区分这两种情况。Go测试`TestComputeExercise`检验这些数值。
:::

::: solution exr:arn-lean-det
展开$2 \times 2$矩阵的行列式并验证每个值：

```lean
example (θ : ℝ) (h : θ = 1 ∨ θ = 3) :
    (!![(2 : ℝ), 1; 1, 2] - θ • (1 : Matrix (Fin 2) (Fin 2) ℝ)).det = 0 := by
  rcases h with rfl | rfl <;>
  · rw [Matrix.det_fin_two]
    simp
    norm_num
```
:::

::: hint exr:arn-kaniel-paige-vector
将$y$用$A$的特征向量表示，并对$i \ge 2$使用界$\lvert p(\lambda_i) \rvert \le 1$。
:::

::: hint exr:arn-restart-exact-shift
未约简的上Hessenberg矩阵减去一个特征值后，秩为$m - 1$。
:::

::: hint exr:arn-paige-identity
计算哪些乘积 $t_{il} r_{lj}$ 可以不为零。
:::

::: hint exr:arn-lanczos-paper
第一步失败的情形是新的右向量和左向量正交。选择左起始向量使这种情况发生。
:::

