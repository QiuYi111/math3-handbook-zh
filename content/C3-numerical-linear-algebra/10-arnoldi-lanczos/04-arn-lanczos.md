---
title: Lanczos 过程
---

对于对称矩阵，Arnoldi 过程大大简化。Hessenberg 矩阵变为三对角矩阵，每个新向量只需前两个向量。

## 三项

::: proposition prop:arn-lanczos-recurrence (Lanczos 递推关系)
设$A$为对称矩阵，并假设 Arnoldi 过程运行$k$步而不停止。则$H_k$是$T_k$对称三对角矩阵，其对角线为$\alpha_j = h_{jj}$，相邻斜线的元素为$\beta_j = h_{j + 1, j} = h_{j, j + 1} > 0$，且
$$ \beta_j v_{j + 1} = A v_j - \alpha_j v_j - \beta_{j - 1} v_{j - 1} \qquad (1 \le j \le k) , $$ {#eq:arn-lanczos}
其中$\beta_0 v_0 = 0$。
:::

::: proof
由@thm:arn-arnoldi-relation可知$H_k = V_k^{\mathsf T} A V_k$，它是对称的。对称的上 Hessenberg 矩阵在第一条次对角线以下为零；由对称性，在第一条超对角线以上也为零，因此它是三对角矩阵。元素$h_{j + 1, j}$是范数，所以过程不停止时它们为正，且$h_{j, j + 1} = h_{j + 1, j}$。现在@eq:arn-arnoldi的第$j$列为$A v_j = \beta_{j - 1} v_{j - 1} + \alpha_j v_j + \beta_j v_{j + 1}$。
:::

所以我们不需要计算与$v_1, \dots, v_{j - 2}$的内积：在精确运算中它们为零。这就得到了 Lanczos [@lanczos1950] 的方法。

::: definition def:arn-lanczos (Lanczos 过程)
设$A$为 \(n \times n\) 对称矩阵$n \times n$，且$v \ne 0$。**Lanczos 过程**设定$v_0 = 0$，$\beta_0 = 0$，$v_1 = v / \lVert v \rVert$，并对$j = 1, 2, \dots$
$$ w = A v_j - \beta_{j - 1} v_{j - 1} , \quad \alpha_j = v_j^{\mathsf T} w , \quad w \leftarrow w - \alpha_j v_j , \quad \beta_j = \lVert w \rVert , \quad v_{j + 1} = w / \beta_j . $$
当$\beta_j = 0$时停止。经过$k$步后，$T_k$是$k \times k$对称三对角矩阵，其对角线为$\alpha_1, \dots, \alpha_k$，相邻斜线的元素为$\beta_1, \dots, \beta_{k - 1}$，且
$$ A V_k = V_k T_k + \beta_k v_{k + 1} e_k^{\mathsf T} . $$ {#eq:arn-lanczos-relation}
:::

该过程在减去$\beta_{j - 1} v_{j - 1}$之后计算$\alpha_j$。在精确运算中这没有区别，因为$v_j \perp v_{j - 1}$；在浮点运算中这种顺序更精确，正如 Paige 所证明的。`examples/C3/krylov`中的 Go 函数`Lanczos`增加了@sec:arn-finite的重正交化选项。

::: algorithm alg:arn-lanczos (Lanczos 过程)
1. $v_1 \leftarrow v / \lVert v \rVert$, $\beta_0 \leftarrow 0$
2. 其中$j = 1, 2, \dots, k$
3. | $w \leftarrow A v_j - \beta_{j - 1} v_{j - 1}$
4. | $\alpha_j \leftarrow v_j^{\mathsf T} w$, $\ w \leftarrow w - \alpha_j v_j$
5. | 可选地，将$w$与之前的向量正交化（@sec:arn-finite）
6. | $\beta_j \leftarrow \lVert w \rVert$；若 $\beta_j = 0$，停止
7. | $v_{j + 1} \leftarrow w / \beta_j$
:::

每一步消耗一次矩阵向量乘积和约$9n$次浮点运算，与$j$无关。如果只需要特征值，该过程只保留两个向量和$w$。Ritz 向量$y = V_k s$需要全部$V_k$，或者第二次运行递推，在向量重新出现时形成$y$。

## 正交多项式

设 $A = \sum_{i} \lambda_i u_i u_i^{\mathsf T}$具有正交归一的特征向量 $u_i$，且设 $v_1$为单位向量。对于多项式 $f$和 $g$，定义
$$ \langle f, g \rangle = v_1^{\mathsf T} f(A) \, g(A) \, v_1 = \sum_{i = 1}^{n} w_i f(\lambda_i) g(\lambda_i) , \qquad w_i = (u_i^{\mathsf T} v_1)^{2} . $$ {#eq:arn-spectral-measure}
这是离散测度的内积，即$A$和$v_1$的谱测度。它在$\lambda_i$处放置权重$w_i$，其权重之和为$\lVert v_1 \rVert^{2} = 1$。

设 $\pi_j(t) = \det(t I - T_j)$，其中 $\pi_0 = 1$。按最后一行展开行列式得
$$ \pi_j(t) = (t - \alpha_j) \, \pi_{j - 1}(t) - \beta_{j - 1}^{2} \, \pi_{j - 2}(t) , $$ {#eq:arn-pi-recurrence}
其中$\pi_{-1} = 0$。与写成$\beta_j v_{j + 1} = (A - \alpha_j I) v_j - \beta_{j - 1} v_{j - 1}$的@eq:arn-lanczos比较。对$j$归纳，结合@eq:arn-pi-recurrence可得
$$ v_{j + 1} = \frac{\pi_j(A) \, v_1}{\beta_1 \beta_2 \cdots \beta_j} . $$

所以 Lanczos 向量的正交性说明：$\langle \pi_i, \pi_j \rangle = 0$对$i \ne j$，且$\langle \pi_j, \pi_j \rangle = (\beta_1 \cdots \beta_j)^{2}$。$T_j$的特征多项式是谱测度的首一正交多项式，@eq:arn-pi-recurrence是@thm:bap-three-term的三项递推关系。系数一致：C1 的$\alpha_k$是我们的$\alpha_{k + 1}$，C1 的$\beta_k$是我们的$\beta_k^{2} = \langle \pi_k, \pi_k \rangle / \langle \pi_{k - 1}, \pi_{k - 1} \rangle$。Lanczos 过程计算一个它从未见过的测度的递推关系，用乘以$A$代替积分。

## 作为高斯求积的 Lanczos 方法

把$T_k = S \Theta S^{\mathsf T}$写成$\Theta = \operatorname{diag}(\theta_1, \dots, \theta_k)$，其中$S$正交；设$s_{1i}$为$S$第$i$列的第一个分量。Ritz 值$\theta_i$是$\pi_k$的根，即 C1 的高斯法则的节点。

::: theorem thm:arn-gauss-quadrature (Lanczos 与高斯求积)
设$A$为对称矩阵，并假设 Lanczos 过程从单位向量$v_1$出发运行$k$步，且$\beta_1, \dots, \beta_{k - 1} > 0$。则对每个次数不超过$2k - 1$的多项式$p$，
$$ v_1^{\mathsf T} p(A) \, v_1 = e_1^{\mathsf T} p(T_k) \, e_1 = \sum_{i = 1}^{k} s_{1i}^{2} \, p(\theta_i) . $$ {#eq:arn-gauss}
右边是谱测度@eq:arn-spectral-measure的具有$k$个节点的高斯法则。
:::

::: proof
@thm:arn-minimal的证明（其中$H_k = T_k$）表明：$A^{a} v_1 = V_k T_k^{a} e_1$对$a \le k - 1$成立，且$A^{k} v_1 = V_k T_k^{k} e_1 + c \, v_{k + 1}$成立，其中$v_{k + 1} \perp V_k$（如果$\beta_k = 0$，取$c = 0$）。设$m \le 2k - 1$，并把$m = a + b$写成$0 \le a \le k - 1$，其中$0 \le b \le k$。则
$$ v_1^{\mathsf T} A^{m} v_1 = (A^{a} v_1)^{\mathsf T} (A^{b} v_1) = e_1^{\mathsf T} T_k^{a} V_k^{\mathsf T} \bigl( V_k T_k^{b} e_1 + c' v_{k + 1} \bigr) = e_1^{\mathsf T} T_k^{m} e_1 , $$
其中$c' = 0$，除非$b = k$。@eq:arn-gauss两边关于$p$都是线性的，所以第一个方程成立。对于第二个方程，$e_1^{\mathsf T} p(T_k) e_1 = e_1^{\mathsf T} S p(\Theta) S^{\mathsf T} e_1 = \sum_i s_{1i}^{2} p(\theta_i)$。

节点$\theta_i$是$\pi_k$的根，即该测度的$k$次正交多项式。该求积法则对所有次数小于$k$的多项式精确成立，所以它是用这些节点的插值求积法则，即高斯求积法则@def:qdr-gauss。
:::

权重$s_{1i}^{2}$为正，且总和为$\lVert S^{\mathsf T} e_1 \rVert^{2} = 1$，这对每个高斯法则都成立。该法则对次数$2k - 1$精确，但不能更高。对于$p = \pi_k^{2}$，@eq:arn-gauss的右边为 0，而左边是$(\beta_1 \cdots \beta_k)^{2}$（@exr:arn-gauss-degree）。@fig:arn-gauss显示了$A = \operatorname{diag}(1, \dots, 20)$和元素相同的$v_1$的法则，其中谱测度在从 1 到 20 的每个整数处放置权重$1/20$。用五步时，该法则对$j \le 9$给出$v_1^{\mathsf T} A^{j} v_1$，误差在舍入误差范围内；对$j = 10$的相对误差为$1.05 \cdot 10^{-5}$。

::: figure fig:arn-gauss {fig=c3-arn-gauss width=0.85}
用于$A = \operatorname{diag}(1, \dots, 20)$和元素相同的$v_1$的 Lanczos 方法作为高斯求积。细茎表示谱测度，即每个特征值处的权重$1/20$。粗茎表示五步 Lanczos 的节点$\theta_i$和权重$s_{1i}^{2}$。权重在 1.5091、5.1774、10.5、15.8226 和 19.4909 处分别为 0.1227、0.2368、0.2811、0.2368 和 0.1227。该法则对$v_1^{\mathsf T} A^{j} v_1$精确，其中$j \le 9$。
:::

这一观点给出了二次型$v_1^{\mathsf T} f(A) v_1$的估计$e_1^{\mathsf T} f(T_k) e_1$，例如当$f(t) = 1/t$时 [@golubmeurant2010]。它也给出了第 12 章使用的共轭梯度法的误差估计 [@meurantstrakos2006]。

## 交错

矩阵$T_k$是$T_{k + 1}$去掉最后一行和最后一列。因此可以应用 Cauchy 交错定理。

::: proposition prop:arn-ritz-interlace (Ritz 值相互交错)
设$A$为对称矩阵，并设$\theta_1^{(k)} \ge \dots \ge \theta_k^{(k)}$为$k$步 Lanczos 后的 Ritz 值。如果该过程运行$k + 1$步，则
$$ \theta_1^{(k + 1)} \ge \theta_1^{(k)} \ge \theta_2^{(k + 1)} \ge \theta_2^{(k)} \ge \dots \ge \theta_k^{(k)} \ge \theta_{k + 1}^{(k + 1)} . $$
:::

证明是@exr:arn-ritz-interlace。因此最大的 Ritz 值随$k$增大而增大，最小的则随之减小，正如@fig:arn-opening的扇形图所示。

::: check chk:arn-lanczos
1. 对$A = \operatorname{diag}(1, 3)$和$v = (1, 1)^{\mathsf T}$计算$\alpha_1$、$\beta_1$和$\alpha_2$，并求出$T_2$的 Ritz 值。
2. 为什么 Lanczos 过程对$i \le j - 2$不需要内积$v_i^{\mathsf T} A v_j$？
3. 10 步 Lanczos 的高斯法则能精确积分多少次的多项式？
:::
