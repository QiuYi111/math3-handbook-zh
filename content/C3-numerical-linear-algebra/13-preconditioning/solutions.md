---
title: 答案与解法
---

## 自我检测

::: answer chk:pcd-opening
1. $M = 4I$，所以$z_k = r_k / 4$。因子$1/4$在$\beta_k$中约去，在$\alpha_k$中恢复，所以$x_k$不变。
2. $\sqrt{103.1 / 9.96} \approx 3.2$.
3. 用$M = A$求解的问题，就是我们一开始的问题。
:::

::: answer chk:pcd-forms
1. 由$\langle x, y \rangle = x^{\mathsf T} M^{-1} y$以及@prop:pcd-pcg可得。
2. 右预条件（@prop:pcd-left-right-norms）。
3. 向量 $z_j = M_j^{-1} v_j$。固定 $M$后，再求解得 $x_k = M^{-1} V_k y_k$。
:::

::: answer chk:pcd-equivalence
1. $\kappa(M^{-1} A) \le 4 / 0.5 = 8$.
2. $2 \times 2$的主子矩阵（取第$i$行和第$j$行）是正定的，所以$\hat{a}_{ij}^{2} < \hat{a}_{ii} \hat{a}_{jj} = 1$。
3. 取$S$为正对角矩阵。$S T S$的对角线是$S^{2} D_T$，所以$(S^{2} D_T)^{-1/2} S T S (S^{2} D_T)^{-1/2} = D_T^{-1/2} T D_T^{-1/2}$。
:::

::: answer chk:pcd-incomplete
1. 填充层次$0 + 0 + 1 = 1$。
2. 每个被舍去的更新项都加到所在行的对角元上，所以$R$的每行之和为零，即$R e = 0$。
3. 它不是Z矩阵：$a_{14} = 2 > 0$。
:::

::: answer chk:pcd-splitting
1. $\check{L}$ 的 @eq:pcd-ssor-factor。
2. 在以1为中心、半径为$0.5^{3} = 0.125$的圆盘内。
3. $\lVert A M - I \rVert_F^{2}$是每一列的一项之和，而第$j$列的项仅依赖于$m_j$。
:::

::: answer chk:pcd-saddle
1. $m = 8$。块分解是$K$与$\operatorname{diag}(A, -S)$的合同变换，由Sylvester惯性定律，其中有$m$个负特征值。
2. $\varphi / (\varphi - 1) = \varphi^{2} \approx 2.618$成立，其中$\varphi = (1 + \sqrt{5})/2$，因为$\varphi - 1 = 1/\varphi$。
3. $S$需要求解$m$个以$A$为系数矩阵的方程组，并且是稠密的$m \times m$矩阵。其计算量与求解本身相当。
:::

::: answer chk:pcd-next
1. 每一步都进行全局信息交换，使$\kappa$的界与子域个数无关。
2. 它是一个固定的线性映射；当平滑对称且收敛时，它是对称正定的。
3. Jacobi、多项式预条件子和稀疏近似逆。
:::

## 解答

::: solution exr:pcd-pcg-hand
1. $z_0 = (1/4, 2/3)$，$r_0^{\mathsf T} z_0 = 19/12$，$A p_0 = (5/3, 9/4)$，$p_0^{\mathsf T} A p_0 = 23/12$，所以$\alpha_0 = 19/23$。PCG在$n = 2$步结束，所以$x_2 = A^{-1} b = (1/11, 7/11)$。
2. $r_1 = b - \alpha_0 A p_0 = (-26/69, 13/92)$，和 $r_0^{\mathsf T} M^{-1} r_1 = -26/276 + 26/276 = 0$。
:::

::: solution exr:pcd-scaling-2x2
$A$的特征值为$(101 \pm \sqrt{9805})/2$，即100.0101和0.9899，因此$\kappa(A) \approx 101.03$。缩放后的矩阵对角线元素为1，非对角线元素为$1/10$，其特征值为1.1和0.9，因此$\kappa = 11/9$。当$q = 2$时，定理只给出$\kappa(E A E) \ge 0.611$，这比$\kappa \ge 1$给出的结果更弱。事实上，对于$2 \times 2$矩阵，对角线元素相等是最优的。对于$2 \times 2$正定对称（SPD）矩阵，$\kappa + 1/\kappa + 2 = \operatorname{tr}^{2} / \det$，因此$\kappa$随$\operatorname{tr}^{2} / \det$增长。$E A E$的行列式在因子$e_1^{2} e_2^{2}$范围内固定，而迹$a_{11} e_1^{2} + a_{22} e_2^{2}$在乘积固定时，当两项相等时取最小值。
:::

::: solution exr:pcd-ic0-tridiagonal
消去步骤$k$只改变元素$(k + 1, k + 1)$，改变量为$l_{k + 1, k} u_{k, k + 1}$。这两个位置都在模式中，因此不会跳过更新。所以IC(0)等于精确分解，对对称正定矩阵而言就是Cholesky分解。没有位置被填充。
:::

::: solution exr:pcd-breakdown
第2行：$l_{21} = -2/3$、$u_{22} = 3 - 4/3 = 5/3$，$(2, 4)$处的填入$4/3$被舍去。第3行：$l_{32} = -6/5$、$u_{33} = 3 - 12/5 = 3/5$、$u_{34} = -2$。第4行：$l_{41} = 2/3$，$(4, 2)$处的填入$4/3$被舍去，对角元素变为$3 - 4/3 = 5/3$，然后是$l_{43} = -10/3$和$u_{44} = 5/3 - 20/3 = -5$。对于$v = (1, \sqrt{2}, 1, 0)$，$A v = (3 - 2\sqrt{2}, 3\sqrt{2} - 4, 3 - 2\sqrt{2}, 0) = (3 - 2\sqrt{2}) v$。
:::

::: solution exr:pcd-three-eigenvalues
$K$的行是$(1, 0, 1)$、$(0, 1, 0)$和$(1, 0, 0)$、$S = B A^{-1} B^{\mathsf T} = 1$、$P = I$。第二个坐标对应特征值1和特征向量$(0, 1, 0)$，该特征向量张成$B$的零空间。第一和第三个坐标构成$\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$，其对应$\lambda^{2} - \lambda - 1 = 0$。
:::

::: solution exr:pcd-left-right
1. $\lVert r_k \rVert \le \lVert M \rVert \lVert M^{-1} r_k \rVert \le \lVert M \rVert \epsilon \lVert M^{-1} b \rVert \le \lVert M \rVert \lVert M^{-1} \rVert \epsilon \lVert b \rVert$.
2. 两个迭代值都是$x = t M^{-1} b = t (1, 1/2)$。右预条件最小化$(1 - t)^{2} + (1 - t/2)^{2}$，因此$t = 6/5$。左预条件最小化$(1 - t)^{2} + (1 - t/2)^{2} / 4$，因此$t = 18/17$。
:::

::: solution exr:pcd-neumann
$B = D^{1/2} (I - D^{-1} A) D^{-1/2}$相似于$I - D^{-1} A$。该矩阵的第$i$行的元素绝对值之和为$\sum_{j \ne i} \lvert a_{ij} \rvert / a_{ii} < 1$，因此$\rho(B) \le \lVert I - D^{-1} A \rVert_\infty < 1$。对于$k = 2$，$p_2 = I + B = 2I - D^{-1/2} A D^{-1/2}$；作为$A$的预条件子时，这给出$M^{-1} = 2 D^{-1} - D^{-1} A D^{-1}$。
:::

::: solution exr:pcd-spai-columns
证明与@prop:pcd-spai-columns相同。对于三对角矩阵，$J_j = \{ j - 1, j, j + 1 \}$和$I_j = \{ j - 2, \dots, j + 2 \}$，因此每个问题都是$5 \times 3$。
:::

::: solution exr:pcd-split-symmetric
$(C^{-1} A C^{-\mathsf T})^{\mathsf T} = C^{-1} A^{\mathsf T} C^{-\mathsf T}$是同一个矩阵，且对$y = C^{-\mathsf T} x \ne 0$有$x^{\mathsf T} C^{-1} A C^{-\mathsf T} x = y^{\mathsf T} A y > 0$。对于$M = \operatorname{diag}(1, 2)$和$A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$，$M^{-1} A$的行是$(2, 1)$和$(1/2, 1)$。最后，$\langle M^{-1} A x, y \rangle_M = x^{\mathsf T} A y = \langle x, M^{-1} A y \rangle_M$。
:::

::: solution exr:pcd-ilu1-diagonal
$(i, j)$处的1级元来自$l_{ik} u_{kj}$，其中两个元都是0级，因此$i$和$j$是$k$的邻点，且索引更大。在自然序中，它们就是$k + 1$和$k + m$。所以填入位置在$(k + m, k + 1)$，即在$L$中的偏移$m - 1$处。当$k$不在网格的最后一行或最后一列时，该填入位置存在，共剩下$(m - 1)^{2}$个点。对$m = 8$而言，这等于49。
:::

::: solution exr:pcd-equivalence-proof
$M^{-1/2} A M^{-1/2}$是对称的，因此$A x = \lambda M x$有特征向量$x_1, \dots, x_n$，满足$x_i^{\mathsf T} M x_j = \delta_{ij}$且$\lambda_i$为实数，它们是$M^{-1} A$的特征值。对于$x = \sum c_i x_i$，有$x^{\mathsf T} A x = \sum \lambda_i c_i^{2}$和$x^{\mathsf T} M x = \sum c_i^{2}$。因此瑞利商落在$[\lambda_{\min}, \lambda_{\max}]$中，并能取到两端。
:::

::: solution exr:pcd-van-der-sluis
证明见正文。正定性给出$\lvert \hat{a}_{ij} \rvert < 1$和$\lambda_{\min}(B) > 0$。行中非零元的界给出$\lVert \hat{A} \rVert_\infty \le q$。
:::

::: solution exr:pcd-meijerink
舍去非对角元后，严格对角占优仍然保持。设$S$严格对角占优，对角元为$a = s_{11} > 0$，Schur补元素为$t_{ij} = s_{ij} - s_{i1} s_{1j} / a$。则$t_{ii} - \sum_{j \ne i} \lvert t_{ij} \rvert \ge s_{ii} - \sum_{j \ne i, 1} \lvert s_{ij} \rvert - \lvert s_{i1} \rvert \sum_{j \ne 1} \lvert s_{1j} \rvert / a$。最后一个和小于$a$，因此该界至少为$s_{ii} - \sum_{j \ne i} \lvert s_{ij} \rvert > 0$。对于$i \ne j$，$s_{i1} s_{1j} \ge 0$，因此$t_{ij} \le s_{ij} \le 0$，Schur补仍是Z矩阵。所以每个主元都是正的，Z矩阵的符号关系传递到$L$和$U$。
:::

::: solution exr:pcd-saddle-three
证明见正文。对于$P = \operatorname{diag}(A, -S)$，方程组@eq:pcd-saddle-eig的第二个方程变为$B u = -\lambda S v$。对于$\lambda \ne 1$，这得到$1/(\lambda - 1) = -\lambda$，即$\lambda^{2} - \lambda + 1 = 0$，其根为$(1 \pm \sqrt{3} i)/2$。
:::

::: solution exr:pcd-mic-order
取$c = 0$。在MIC中，$R = L U - A$的非对角元非负，且每行之和为零。所以$-R$是加权图拉普拉斯矩阵，$x^{\mathsf T} R x \le 0$，且$M^{-1} A$的特征值至少为1。行和条件使$R$在光滑向量上很小，在光滑向量上$A$也很小。Gustafsson借助扰动给出$-x^{\mathsf T} R x \le C h^{-1} x^{\mathsf T} M x$的界；该扰动使主元不会过于接近非对角元。因此$\lambda_{\max}(M^{-1} A) \le 1 + C h^{-1}$。
:::

::: solution exr:pcd-survey
Benzi描述了因式分解近似逆$A^{-1} \approx Z D^{-1} W^{\mathsf T}$，它们通过乘积来应用，适合并行机。他还介绍了多级ILU方法：按独立集重排，并对Schur补递归。这些方法用于单层ILU失效的大型非结构化问题。
:::

::: solution exr:pcd-compute
该程序对$m = 15, 31, 63, 127$给出以下迭代次数：无预条件子和Jacobi分别为27、58、118、237；SSOR为16、23、34、49；IC(0)为16、29、51、99；MIC为16、24、36、54。无预条件子、Jacobi和IC(0)的迭代次数在$h$减半时大约翻倍，即$h^{-1}$。SSOR和MIC的迭代次数约增长1.5倍，接近$\sqrt{2}$，即$h^{-1/2}$。这正是$\sqrt{\kappa}$中@fig:pcd-kappa-h的斜率所对应的规律。
:::

::: solution exr:pcd-lean
```lean
import Mathlib

example : ((1 + Real.sqrt 5) / 2) ^ 2 - (1 + Real.sqrt 5) / 2 - 1 = 0 := by
  have h : Real.sqrt 5 ^ 2 = 5 := Real.sq_sqrt (by norm_num)
  linear_combination (1 / 4 : ℝ) * h
```
:::
