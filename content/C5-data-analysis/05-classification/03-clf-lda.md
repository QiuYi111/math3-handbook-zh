---
title: 判别分析
---

估计贝叶斯分类器的第一种方法是为每个类别的密度函数$f_k$建模，并将估计值代入@eq:clf-posterior。最简单的模型是让每个类别都服从多元正态分布。

## 高斯类别

设类别$k$服从正态密度$f_k$，其均值为$\mu_k$，协方差矩阵$\Sigma_k$正定（@prop:sdist-mvn-density）。常数$-\frac p2 \log 2\pi$对所有类别都相同，因此贝叶斯分类器选择使得分最大的类别$k$。
$$ \delta_k(x) = \log \pi_k - \tfrac12 \log \det \Sigma_k - \tfrac12 (x - \mu_k)^T \Sigma_k^{-1} (x - \mu_k) . $$ {#eq:clf-qda-score}

::: theorem thm:clf-lda-linear (当所有类别具有相同协方差矩阵时，分类边界是线性的)
假设所有类别具有相同的协方差矩阵$\Sigma$。则贝叶斯分类器选择使得分最大的类别$k$，其得分是
$$ \delta_k(x) = x^T \Sigma^{-1} \mu_k - \tfrac12 \mu_k^T \Sigma^{-1} \mu_k + \log \pi_k , $$
$x$的仿射函数。若$\mu_k \ne \mu_l$，则类别$k$与$l$相等的集合是一个超平面。对于两个类别，对数几率是
$$ \log \frac{p_1(x)}{p_0(x)} = w^T x + c , \qquad w = \Sigma^{-1} (\mu_1 - \mu_0) , \quad c = \log \frac{\pi_1}{\pi_0} - \tfrac12 (\mu_1 + \mu_0)^T w . $$ {#eq:clf-lda-odds}
:::

::: proof
在@eq:clf-qda-score中取$\Sigma_k = \Sigma$时，展开的二次型中的$-\frac12 \log \det \Sigma$项和$-\frac12 x^T \Sigma^{-1} x$项对每个类别都相同。去掉它们后得到所述的$\delta_k$。差值$\delta_k - \delta_l$是仿射函数，其梯度为$\Sigma^{-1} (\mu_k - \mu_l)$，当$\mu_k \ne \mu_l$时不为零，因此其零集是一个超平面。对于两个类别，$\log (p_1 / p_0) = \log (\pi_1 f_1) - \log (\pi_0 f_0) = \delta_1 - \delta_0$，展开后得到$w$和$c$。
:::

::: lean thm:clf-lda-linear
:::

在先验概率相等的情况下，$\delta_k$最大的那个是距离$x$最近的$\mu_k$，这里的距离是$\Sigma$的马氏距离。当协方差不同时，项$-\frac12 x^T \Sigma_k^{-1} x$不再抵消，边界变为二次曲面。

## 代入式规则

训练集有$n_k$个类别$k$的点，其中包含$n = \sum_k n_k$。用$\hat\pi_k = n_k / n$估计$\pi_k$，用类均值$\hat\mu_k$估计$\mu_k$，用类样本协方差$\hat\Sigma_k$（除以$n_k - 1$）估计$\Sigma_k$。合并协方差为
$$ \hat\Sigma = \frac{1}{n - K} \sum_{k=1}^K (n_k - 1) \, \hat\Sigma_k . $$

::: definition def:clf-lda (线性判别分析与二次判别分析)
**线性判别分析**（**LDA**）是选择最大得分 @eq:clf-qda-score，其中 $\pi_k$、$\mu_k$ 和每一个 $\Sigma_k$ 均被替换为 $\hat\pi_k$、$\hat\mu_k$ 和总体 $\hat\Sigma$。**二次判别分析**（**QDA**）则在 $\Sigma_k$ 被替换为 $\hat\Sigma_k$ 的情况下完成相同操作。
:::

::: lean def:clf-lda
:::

规则将贝叶斯公式当作估计值真实成立来使用。LDA 估计$Kp$的均值和$p(p+1)/2$协方差项；QDA 估计$K p (p+1) / 2$协方差项。对于肿瘤的10个均值测量值，LDA 有55个参数，QDA 有110个参数。

::: algorithm alg:clf-lda (判别分析)
训练点 $x_i \in \mathbb{R}^p$ 有类别 $y_i \in \{1, \dots, K\}$，每个类别包含 $n_k > p$ 个点，这些点并不全部位于同一个超平面内；可选择合并或独立的协方差；一个新的点 $x$。
1. 对每一类$k$，计算$\hat\pi_k$、$\hat\mu_k$和$\hat\Sigma_k$。
2. 若合并协方差，将每个$\hat\Sigma_k$替换为$\hat\Sigma$。
3. 用 Cholesky 分解对 $\hat\Sigma_k = L_k L_k^T$ 进行因式分解（@thm:cholesky），得到 $\log \det \hat\Sigma_k = 2 \sum_j \log (L_k)_{jj}$。
4. 对于新点，解$L_k z_k = x - \hat\mu_k$并设定$\hat\delta_k(x) = \log \hat\pi_k - \sum_j \log (L_k)_{jj} - \frac12 |z_k|^2$。
5. 返回具有最大$\hat\delta_k(x)$的类。后验估计值为$\hat p_k(x) = e^{\hat\delta_k(x)} / \sum_l e^{\hat\delta_l(x)}$。
:::

拟合成本为 $O(n p^2 + K p^3)$ 操作，每个新点成本为 $O(K p^2)$。$n_k$ 的条件使得每个 $\hat\Sigma_k$ 为正定。包 `classify` 中的函数 `FitGaussian` 执行步骤 1 到 3，而 `Predict` 执行步骤 4 和 5。

在@fig:clf-lda-qda中，协方差矩阵不同，因此贝叶斯边界是二次曲线，QDA 沿其弯曲处变化。从同一分布中生成的 2000 个新点（种子为 20260602），LDA 出现 420 次错误，QDA 出现 360 次错误。

::: figure fig:clf-lda-qda {fig=c5-clf-lda-qda width=0.95}
两个模拟班级（种子值 20260502），每班 100 分：班级 0（实心）服从均值为 $(0, 0)$、协方差为 $I$的正态分布；班级 1（空心）服从均值为 $(2, 1)$、协方差沿对角线拉伸的正态分布。直线是 LDA 边界，曲线是 QDA 边界。LDA 将 200 个训练点中的 38 个误分类，QDA 误分类 31 个。
:::

在肿瘤数据上，我们取10个平均测量值以及@sec:clf-opening的划分。在169个测试肿瘤上，LDA犯9个错误，QDA犯10个错误。在训练集上，QDA的错误更少，为24个，而LDA为29个，因为QDA需要拟合更多的参数。在所有30个测量值的情况下，LDA在测试集上犯7个错误，QDA犯8个错误。

## 费舍尔判别法

兰兰问了一个不同的问题，没有假设高斯模型：类别的最佳分离方向是哪个？通过类内和类间矩阵来衡量类内的分散程度和类间的分散程度。
$$ S_W = \sum_{k=1}^K \sum_{i : y_i = k} (x_i - \hat\mu_k)(x_i - \hat\mu_k)^T , \qquad B = \sum_{k=1}^K n_k (\hat\mu_k - \bar x)(\hat\mu_k - \bar x)^T , $$
以$\bar x$为所有$n$点的均值。注意$S_W = (n - K) \hat\Sigma$。投影$w^T x$的类内平方和为$w^T S_W w$，类间平方和为$w^T B w$。

::: definition def:clf-fisher (费舍尔线性判别法)
设$S_W$为正定矩阵。对于$w \ne 0$，定义$J(w) = w^T B w / w^T S_W w$。**费歇尔线性判别**是一个方向$w_1$，它最大化$J$。对于$j > 1$，方向$w_j$在所有满足$w^T S_W w_i = 0$的$w \ne 0$中最大化$J$，其中对所有$i < j$成立。值$w_j^T x$是$x$的判别坐标。
:::

::: lean def:clf-fisher
:::

::: theorem thm:clf-fisher (兰兰的方向解了一个广义特征问题。)
设$S_W = L L^T$为Cholesky分解，设$C = L^{-1} B L^{-T}$的特征值为$\lambda_1 \ge \dots \ge \lambda_p \ge 0$，对应的正交特征向量为$v_1, \dots, v_p$。则$w_j = L^{-T} v_j$满足
$$ B w_j = \lambda_j S_W w_j , \qquad J(w_j) = \lambda_j , $$
且$w_j$是$j$阶@def:clf-fisher的方向。至多$K - 1$个$\lambda_j$为正。
:::

::: proof
映射$w \mapsto v = L^T w$是非零向量的双射。它给出$w^T S_W w = v^T v$和$w^T B w = v^T C v$，因此$J(w)$是$C$在$v$处的瑞利商。矩阵$C$是对称且半正定的，因此它具有陈述（@thm:spectral-real）中的特征向量。约束$w^T S_W w_i = 0$表示为$v^T v_i = 0$。写出$v = \sum_i c_i v_i$。在$i < j$的约束条件下，有$c_i = 0$成立于$i < j$，且
$$ J(w) = \frac{\sum_{i \ge j} \lambda_i c_i^2}{\sum_{i \ge j} c_i^2} \le \lambda_j , $$
当且仅当$v = v_j$时取等号。由于$B = L C L^T$，可得$B w_j = L C v_j = \lambda_j L v_j = \lambda_j S_W w_j$。最后，由$B = \sum_k n_k d_k d_k^T$结合$d_k = \hat\mu_k - \bar x$和$\sum_k n_k d_k = 0$，可知$d_k$至多张成$K - 1$维空间。因此$C$的秩至多为$K - 1$，最多有$K - 1$个正特征值。
:::

::: lean thm:clf-fisher
:::

方程$B w = \lambda S_W w$是一个广义特征问题，Cholesky分解将其转化为一个普通的对称问题。对于两类情况，Fisher方向是LDA边界法线方向。

::: proposition prop:clf-fisher-lda (费舍尔判别与LDA在两分类情况下一致。)
令$K = 2$且$d = \hat\mu_1 - \hat\mu_0 \ne 0$。于是$B = (n_0 n_1 / n) \, d d^T$，且$w_1$是$S_W^{-1} d$的倍数，而后者是 LDA 正规$\hat\Sigma^{-1} (\hat\mu_1 - \hat\mu_0)$.
:::

::: proof
由于 $\bar x = (n_0 \hat\mu_0 + n_1 \hat\mu_1) / n$，我们有 $\hat\mu_0 - \bar x = -(n_1 / n) d$ 和 $\hat\mu_1 - \bar x = (n_0 / n) d$。因此 $B = (n_0 n_1^2 + n_1 n_0^2) n^{-2} \, d d^T = (n_0 n_1 / n) \, d d^T$。这不等于 0，所以 $C = L^{-1} B L^{-T}$是半正定且非零，且 $\lambda_1 > 0$。然后 $B w_1 = (n_0 n_1 / n)(d^T w_1) \, d$，且 $B w_1 = \lambda_1 S_W w_1$结合 $\lambda_1 > 0$得到 $S_W w_1 \propto d$。最后 $S_W = (n - 2) \hat\Sigma$。
:::

::: lean prop:clf-fisher-lda
:::

兰兰给出方向而无阈值；LDA 添加来自先验的阈值$c$@eq:clf-lda-odds。在肿瘤数据上，该程序找到 Fisher 方向以及与 15 个数字平行的 LDA 正常方向。

企鹅展示了方向作为图像的应用。我们取了342只企鹅，其喙长、喙深、鳍足长度和体重均经过标准化处理，分为三个物种。非零特征值为$\lambda_1 = 15.02$和$\lambda_2 = 2.32$，其余两个特征值在四舍五入后为零，如@thm:clf-fisher中关于$K = 3$所述。@fig:clf-fisher绘制了企鹅在两个方向上的位置。

::: figure fig:clf-fisher {fig=c5-clf-fisher width=0.95}
它们在两个判别坐标上的342只企鹅：阿德利企鹅（实心）、奇鲁普企鹅（空心）和哥特奥企鹅（叉号）。第一个坐标（$\lambda_1 = 15.02$）将哥特奥企鹅置于最左侧。第二个坐标（$\lambda_2 = 2.32$）将奇鲁普企鹅置于阿德利企鹅之上。线性判别分析错误地将其中4只企鹅定位，这些企鹅已被圈出。
:::

我们将每个方向进行缩放，使得各物种沿该方向的组内方差为1。第一个方向是$w_1 = (-0.48, 2.05, -1.21, -1.04)$，在标准化测量值上表现为深喙、长鳍肢和重身体：帝企鹅具有浅喙和长鳍肢。第二个方向是$w_2 = (2.28, 0.04, -0.19, -1.37)$，表现为长喙和轻身体，这标志着金图企鹅。对全部342只企鹅应用线性判别分析（LDA），有4只被错误分类：一只阿德利企鹅被误判为金图企鹅，三只金图企鹅被误判为阿德利企鹅。

::: check chk:clf-lda
1. 三个平面上的类且具有共同协方差时，边界集合的形状是什么？
2. QDA 对两个类别的 10 个肿瘤测量值估计了多少个数值，包括均值、协方差和一个先验概率？
3. 为什么$J(c w) = J(w)$对每一个$c \ne 0$成立，这说明了$w_1$的长度如何？
:::
