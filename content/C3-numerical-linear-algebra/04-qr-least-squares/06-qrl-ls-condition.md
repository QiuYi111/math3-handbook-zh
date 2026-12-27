---
title: 最小二乘的条件化
---

设$A$为$m \times n$且列满秩，令$x$最小化$\lVert b - A x \rVert_2$。由条件A1，$x$满足正规方程$A^{\mathsf T} A x = A^{\mathsf T} b$（@thm:normal-equations）和$R x = Q^{\mathsf T} b$（@thm:least-squares-qr），且@prop:lsq-sensitivity界定了当$b$变化时$x$的变化量。本节引入$A$的变化，并比较三种计算$x$的方法。

## b 与值域的夹角

设$r = b - A x$为残差。它与$A$的值域正交，因此$b = A x + r$是正交和。我们定义$b$与值域之间的夹角$\theta \in [0, \pi/2]$为
$$ \cos \theta = \frac{\lVert A x \rVert_2}{\lVert b \rVert_2} , \qquad \sin \theta = \frac{\lVert r \rVert_2}{\lVert b \rVert_2} . $$ {#eq:qrl-theta}
$\theta$小表示拟合好。@fig:qrl-ls-geometry展示了示意图。

::: figure fig:qrl-ls-geometry {fig=c3-qrl-ls-geometry width=0.85}
$\mathbb{R}^3$中$n = 2$的最小二乘问题。该平面是$A$的值域。向量$b$（黑色）分解为它在平面上的投影$A x$（强调色）和残差$r = b - A x$（灰色），残差与平面正交。$b$与平面之间的夹角$\theta$衡量数据的拟合程度。
:::

## A 与 b 的变化

::: theorem thm:qrl-ls-perturbation (最小二乘的敏感性)
设$A \in \mathbb{R}^{m \times n}$列满秩，设$x$为$b$的最小二乘解，其残差为$r$，夹角为$\theta < \pi/2$，并设$\kappa = \kappa_2(A)$。对于矩阵$E$和向量$f$，满足$\lVert E \rVert_2 \le \varepsilon \lVert A \rVert_2$和$\lVert f \rVert_2 \le \varepsilon \lVert b \rVert_2$，设$x + \delta x$为$A + E$的最小二乘解，且满足$b + f$。则
$$ \delta x = A^{+} (f - E x) + (A^{\mathsf T} A)^{-1} E^{\mathsf T} r + O(\varepsilon^{2}) , $$ {#eq:qrl-ls-first-order}
其中$A^{+} = (A^{\mathsf T} A)^{-1} A^{\mathsf T}$，且
$$ \frac{\lVert \delta x \rVert_2}{\lVert x \rVert_2} \le \varepsilon \Bigl( \frac{2 \kappa}{\cos \theta} + \kappa^{2} \tan \theta \Bigr) + O(\varepsilon^{2}) . $$ {#eq:qrl-ls-perturbation}
:::

::: proof
当$0 \le t \le 1$较小时且$\varepsilon$较小时，矩阵$A + t E$具有满列秩，因此方程$A + t E$与$b + t f$的解$x(t)$是唯一的。该解满足正规方程$(A + t E)^{\mathsf T} (A + t E) x(t) = (A + t E)^{\mathsf T} (b + t f)$，其系数是$t$的多项式，所以$x(t)$在0附近是$t$的光滑函数。在$t = 0$处求导得
$$ A^{\mathsf T} A \, x'(0) + (E^{\mathsf T} A + A^{\mathsf T} E) x = A^{\mathsf T} f + E^{\mathsf T} b . $$
由于$b - A x = r$，这是$A^{\mathsf T} A \, x'(0) = A^{\mathsf T} (f - E x) + E^{\mathsf T} r$，而$\delta x = x(1) - x(0) = x'(0) + O(\varepsilon^{2})$得出@eq:qrl-ls-first-order。

对于上界$\lVert A^{+} \rVert_2 = 1/\sigma_n$和$\lVert (A^{\mathsf T} A)^{-1} \rVert_2 = 1/\sigma_n^{2}$，其中$\sigma_n$是$A$的最小奇异值。所以
$$ \lVert x'(0) \rVert_2 \le \frac{\varepsilon \lVert b \rVert_2 + \varepsilon \lVert A \rVert_2 \lVert x \rVert_2}{\sigma_n} + \frac{\varepsilon \lVert A \rVert_2 \lVert r \rVert_2}{\sigma_n^{2}} . $$
除以$\lVert x \rVert_2$，并使用$\kappa = \lVert A \rVert_2 / \sigma_n$。由@eq:qrl-theta、$\lVert b \rVert_2 \cos \theta = \lVert A x \rVert_2 \le \lVert A \rVert_2 \lVert x \rVert_2$和$\lVert r \rVert_2 = \lVert b \rVert_2 \sin \theta$可知。因此三个项最多分别为$\varepsilon \kappa / \cos \theta$、$\varepsilon \kappa$和$\varepsilon \kappa^{2} \tan \theta$。由于$\kappa \le \kappa / \cos \theta$，该和至多等于@eq:qrl-ls-perturbation的右边。
:::

$\kappa^{2} \tan \theta$这一项来自$E^{\mathsf T} r$：一个$A$的变换会改变取值范围，残差在新范围内获得一个分量。当拟合良好时，该界限约为$\kappa \varepsilon$。当残差较大时，每种方法都会出现$\kappa^{2}$，因为它属于问题本身。

## 用Householder QR法求最小二乘解

::: algorithm alg:qrl-lsq (用Householder QR法求最小二乘解)
1. 用@alg:qrl-householder-qr对$A$进行因式分解，保留向量$v_k$和数值$\beta_k$
2. $c \leftarrow b$；对于$k = 1, \dots, n$：将$I - \beta_k v_k v_k^{\mathsf T}$应用于$c$
3. 用回代法求解$R x = c_{1 : n}$。
4. 残差的范数是 $\lVert c_{n + 1 : m} \rVert_2$
:::

不显式构造矩阵$Q$，主要计算量为$2 m n^{2} - \tfrac23 n^{3}$次浮点运算。正规方程的计算量为$m n^{2} + \tfrac13 n^{3}$；当$m \gg n$时，约为前者的一半。

::: theorem thm:qrl-ls-backward-stable (用 Householder QR 求最小二乘是向后稳定的)
设$A \in \mathbb{R}^{m \times n}$列满秩，且$\hat{x}$是在@eq:bks-model下用@alg:qrl-lsq计算得到的。则$\hat{x}$是下列问题的精确最小二乘解：
$$ \min_{y} \lVert (b + \Delta b) - (A + \Delta A) y \rVert_2 , \qquad \lVert \Delta a_j \rVert_2 \le \tilde{\gamma}_{mn} \lVert a_j \rVert_2 , \quad \lVert \Delta b \rVert_2 \le \tilde{\gamma}_{mn} \lVert b \rVert_2 . $$ {#eq:qrl-ls-backward}
:::

::: proof
第2步将第1步对$A$列所计算的反射同样应用于$b$。因此，$b$是证明@thm:qrl-householder-stable多一列，具有相同的正交$Q$：
$$ A + \Delta A_1 = Q \begin{bmatrix} \hat{R} \\ 0 \end{bmatrix} , \qquad b + \Delta b = Q \hat{c} , $$
其中$\lVert \Delta a_j^{(1)} \rVert_2 \le \tilde{\gamma}_{mn} \lVert a_j \rVert_2$和$\lVert \Delta b \rVert_2 \le \tilde{\gamma}_{mn} \lVert b \rVert_2$成立。由@thm:dls-triangular-backward，第3步计算得到的$\hat{x}$满足$(\hat{R} + \Delta R) \hat{x} = \hat{c}_{1 : n}$，且$\lvert \Delta R \rvert \le \gamma_n \lvert \hat{R} \rvert$。设
$$ \Delta A = \Delta A_1 + Q \begin{bmatrix} \Delta R \\ 0 \end{bmatrix} , \qquad \text{so} \qquad A + \Delta A = Q \begin{bmatrix} \hat{R} + \Delta R \\ 0 \end{bmatrix} . $$
对于每一个 $y$，
$$ \lVert (b + \Delta b) - (A + \Delta A) y \rVert_2^{2} = \lVert \hat{c}_{1 : n} - (\hat{R} + \Delta R) y \rVert_2^{2} + \lVert \hat{c}_{n + 1 : m} \rVert_2^{2} , $$
因为$Q$是正交的，且$y = \hat{x}$的第一项为0。矩阵$Q [\Delta R; 0]$的第$j$列的范数至多为$\gamma_n \lVert \hat{r}_j \rVert_2 \le \gamma_n (1 + \tilde{\gamma}_{mn}) \lVert a_j \rVert_2$，这给出了$\Delta a_j$的上界。
:::

由@eq:qrl-ls-perturbation，该定理把$\hat{x}$的误差限制为$u (\kappa / \cos \theta + \kappa^{2} \tan \theta)$的常数倍（一阶）。残差小时，正规方程更差。在浮点运算中构造$A^{\mathsf T} A$时，在一个条件数为$\kappa^{2}$的矩阵中（@prop:dls-normal-equations-condition），会产生相对大小为$u$的误差，因此无论$\theta$如何，其误差都是$u \kappa^{2}$的量级。

## 实验

测验`TestLeastSquares`构建包含$m = 40$、$n = 10$、$\lVert A \rVert_2 = 1$、$\kappa_2(A) = \kappa$的问题，一个范数为1的解$x$，以及一个范数为$\rho$的残差$r$，该残差与$A$的像空间正交。它设定$b = A x + r$，因此精确解是已知的。@fig:qrl-ls-sensitivity展示了$\rho = 10^{-10}$和$\rho = 1$的相对误差。

残差小时，QR 遵循$u \kappa$，正规方程遵循$u \kappa^{2}$：在$\kappa = 10^{6}$处，误差分别为$4.0 \cdot 10^{-12}$和$1.3 \cdot 10^{-5}$。在$\kappa = 10^{9}$处，$u \kappa^{2} \approx 10^{2}$，计算得到的$A^{\mathsf T} A$不是正定矩阵，Cholesky 会停止。残差大时，两种方法都遵循$u \kappa^{2}$，QR 好 1.3 到 20 倍。测试检查 QR 误差保持在$100 u (\kappa + \kappa^{2} \rho)$以下。

::: figure fig:qrl-ls-sensitivity {fig=c3-qrl-ls-sensitivity width=0.95}
最小二乘解的相对误差相对于$\kappa_2(A)$的图；两个轴都按 10 的幂刻度，针对$m = 40$和$n = 10$。(a) 范数为$10^{-10}$的残差。(b) 范数为 1 的残差。黑点：Householder QR。强调色点：使用 Cholesky 的正规方程。灰线为$u \kappa$和$u \kappa^{2}$。缺少强调色点表示 Cholesky 失败的矩阵。
:::

## 增广系统

残差和解一起满足$r + A x = b$和$A^{\mathsf T} r = 0$。这是一个方阵线性方程组。

::: definition def:qrl-augmented-system (增广系统)
设$A \in \mathbb{R}^{m \times n}$和$\alpha > 0$。最小二乘问题$A$和$b$的**增广系统**是
$$ K_\alpha \begin{bmatrix} r / \alpha \\ x \end{bmatrix} = \begin{bmatrix} b \\ 0 \end{bmatrix} , \qquad K_\alpha = \begin{bmatrix} \alpha I_m & A \\ A^{\mathsf T} & 0 \end{bmatrix} . $$ {#eq:qrl-augmented}
:::

第一个块行是$r + A x = b$，第二个是$A^{\mathsf T} r / \alpha = 0$。因此，当且仅当$x$是最小二乘解、残差为$r$时（@thm:normal-equations），$(r/\alpha, x)$精确求解@eq:qrl-augmented。

::: proposition prop:qrl-augmented (增广矩阵的谱)
设$A \in \mathbb{R}^{m \times n}$满足$m \ge n$，奇异值为$\sigma_1 \ge \dots \ge \sigma_n$，并设$\alpha > 0$。对称矩阵$K_\alpha$有特征值$\alpha$，重数至少为$m - n$，以及$2n$个特征值。
$$ \lambda_i^{\pm} = \frac{\alpha}{2} \pm \sqrt{\frac{\alpha^{2}}{4} + \sigma_i^{2}} \qquad (i = 1, \dots, n) . $$ {#eq:qrl-augmented-eigenvalues}
所以，$K_\alpha$非奇异当且仅当$A$列满秩，此时它有$m$个正特征值和$n$个负特征值。
:::

::: proof
设$A = U \Sigma V^{\mathsf T}$为完全 SVD，其中$u_i$是$U$的列，$v_i$是$V$的列。对$i > n$，$A^{\mathsf T} u_i = 0$，所以$K_\alpha (u_i, 0) = (\alpha u_i, 0)$：这些是$\alpha$的$m - n$个线性无关特征向量。对$i \le n$，试$(s u_i, t v_i)$。由于$A v_i = \sigma_i u_i$和$A^{\mathsf T} u_i = \sigma_i v_i$，
$$ K_\alpha \begin{bmatrix} s u_i \\ t v_i \end{bmatrix} = \begin{bmatrix} (\alpha s + \sigma_i t) u_i \\ \sigma_i s v_i \end{bmatrix} . $$
当$\alpha s + \sigma_i t = \lambda s$和$\sigma_i s = \lambda t$成立时，这是$\lambda (s u_i, t v_i)$，即当$(s, t)$是$\begin{bmatrix} \alpha & \sigma_i \\ \sigma_i & 0 \end{bmatrix}$的特征向量时。其特征值是$\lambda^{2} - \alpha \lambda - \sigma_i^{2} = 0$的根，即@eq:qrl-augmented-eigenvalues。找到的$m - n + 2n = m + n$个特征向量正交，因此就是全部。根$\lambda_i^{-}$为 0 当且仅当$\sigma_i = 0$；否则$\lambda_i^{-} < 0 < \alpha < \lambda_i^{+}$。
:::

$\alpha$的选取很重要。当$\alpha = 1$和$\lVert A \rVert_2 = 1$时，有$\lambda_1^{+} \approx 1.618$和$\lvert \lambda_n^{-} \rvert \approx \sigma_n^{2}$，因此$\kappa_2(K_1) \approx 1.618 \kappa^{2}$，与正规方程一样糟糕。当$\alpha = \sigma_n / \sqrt{2}$时，有$\lambda_n^{-} = -\alpha$和$\kappa_2(K_\alpha) \approx \sqrt{2} \kappa$[@bjorck1996，第2章]。检验`TestAugmentedEigenvalues`针对$\kappa = 100$得到$\kappa_2(K_\alpha) = 141.9$。

增广系统不形成$A^{\mathsf T} A$。当$A$稀疏时，$K_\alpha$保持稀疏，用第3章的主元选取法进行稀疏$L D L^{\mathsf T}$分解即可求解。

::: check chk:qrl-ls-condition
1. 对于$b \in \operatorname{range}(A)$，$\theta$和界限@eq:qrl-ls-perturbation是什么？
2. 为什么@thm:qrl-ls-backward-stable的证明需要对$A$的列和$b$使用相同的$Q$？
3. 当$\alpha = 1$且$\sigma_n = 10^{-3}$时，特征值$\lambda_n^{-}$保留两位有效数字是多少？
:::
