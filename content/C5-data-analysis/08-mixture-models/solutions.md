---
title: 答案与解法
---

## 自我检测

::: answer chk:gmm-opening
1. 长型的权重是0.6924，因此约有69%的喷发属于这种情况。
2. 正态密度只有一个峰，位于其均值处。均值72.31处于等待分布两个峰之间的谷底，很少有等待值落在该位置，且曲线在两个峰处都过低。
3. 不对。长型在54处也有正密度。责任值为$0.3076 f(54; 54.20, 4.95^2) / f(54) = 0.997$，接近1但低于1。
:::

::: answer chk:gmm-mixtures
1. $d = 2 + 3 \cdot 2 + 3 \cdot 3 = 17$.
2. 内层求和的所有项都至少为0，因此该求和值不小于其中任意一项，而对数函数是递增的。
3. 密度在$x = \mu_j$处最大，此时等于$(2\pi)^{-1} \det(\varepsilon I)^{-1/2} = (2\pi\varepsilon)^{-1}$。因此该部分至多为$1 / (4\pi\varepsilon)$。
:::

::: answer chk:gmm-em
1. $\mathcal{Z}$有$2^{299}$个元素，E步计算$299 \cdot 2 = 598$个责任值。
2. 吉布斯不等式（@thm:mle-gibbs）：Kullback-Leibler 散度至少为 0。
3. $F(q, \theta_t) = \ell(\theta_t)$，由@prop:gmm-elbo中等号成立的情况得出。
:::

::: answer chk:gmm-gaussian
1. $N_1 = 1 + 0.5 + 0 = 1.5$ 和 $\hat\mu_1 = (1 \cdot 0 + 0.5 \cdot 2 + 0 \cdot 4) / 1.5 = \frac23$。
2. 对于一个远离所有成分的点，每个$a_{ij}$都是很大的负数，$e^{a_{ij}}$舍入为0，所以和的对数会是$-\infty$。取出最大的$a_{ij}$后，最大的项是$e^0 = 1$，和介于1与$k$之间。
3. $B = S^{1/2} \Sigma^{-1} S^{1/2}$，当$\Sigma = S$时等于$I$。
:::

::: answer chk:gmm-hard
1. $\gamma_{i1} = e^{-1/2} / (e^{-1/2} + e^{-3/2}) = 1 / (1 + e^{-1}) = 0.731$.
2. 该点需要唯一的最近中心。出现并列时，两个责任值各自趋于$\frac12$。
3. k-means 为每只鸟分配一个标签，并没有概率模型。到中心点的距离并不能说明每个聚类出现的可能性。
:::

::: answer chk:gmm-convergence
1. 包含$k$个成分的拟合也可以看作包含$k + 1$个成分的拟合，只是多了一个权重为0的成分。因此，在更大的族中，最大似然值至少同样大。
2. 由$\frac12 \log 221 = 2.70$。
3. 各成分有重叠，而且似然在某些方向上是平坦的，因此参数难以确定。
:::

::: answer chk:gmm-missing
1. 所有$x_i$都被观测到，因此每个M步都计算同一批数的均值和方差。
2. 在极限处，EM的填补项多出$m \tau^2 = 6 \cdot 373.25 = 2239.5$，因为$E(y_i^2 \mid x_i) = \hat y_i^2 + \tau^2$：填补值是一个带有$\tau^2$的猜测。
3. 直线收敛后，就按因子$m / n = 0.4$。
:::

## 练习题

::: solution exr:gmm-resp-hand
两个正态密度函数共享同一个常数，所以
$$ \gamma_1(x) = \frac{e^{-x^2/2}}{e^{-x^2/2} + e^{-(x - 2)^2/2}} = \frac{1}{1 + e^{(x^2 - (x - 2)^2)/2}} = \frac{1}{1 + e^{2x - 2}} . $$
在$x = 1.5$处是$1 / (1 + e) = 0.269$，且$\gamma_2 = 0.731$。
:::

::: solution exr:gmm-density-hand
用$\varphi(1) = 0.24197$表示标准正态密度，第二成分在1处的密度为$\frac12 \varphi\big(\frac{1 - 3}{2}\big) = 0.12099$。因此$f(1) = 0.3 \cdot 0.24197 + 0.7 \cdot 0.12099 = 0.07259 + 0.08469 = 0.1573$。第二成分的责任值更大，为$0.08469 / 0.1573 = 0.538$，尽管它的均值更远，因为它有更大的权重和更宽的分布。
:::

::: solution exr:gmm-params-hand
四者都有$k - 1$个权重和$kp$个均值。协方差相加，分别有（a）$kp(p+1)/2$个，（b）$kp$个，（c）$k$个和（d）$p(p+1)/2$个。对于$k = 3$和$p = 4$，总数分别为44、26、17和24。
:::

::: solution exr:gmm-one-normal-bounded
1. $k = 1$ 中每个责任都是 1，因此 $Q(\theta \mid \theta') = \ell(\theta)$，而 @thm:gmm-m-step 表示 $\ell$ 在 $\mu = \bar x$ 和 $\Sigma = S$ 处最大。在那里，二次型相加得到 $\sum_i (x_i - \bar x)^{\mathsf T} S^{-1} (x_i - \bar x) = n \operatorname{tr}(S^{-1} S) = np$，因此是 $\ell = -\frac n2 \log\det(2\pi S) - \frac{np}{2}$。
2. 设所有点都满足$v^{\mathsf T} x_i = c$，其中$\lVert v \rVert = 1$。取$\mu = \bar x$和$\Sigma_s = (I - v v^{\mathsf T}) + s^2 v v^{\mathsf T}$。则$\det\Sigma_s = s^2$和$\Sigma_s^{-1} = (I - v v^{\mathsf T}) + s^{-2} v v^{\mathsf T}$。由于$v^{\mathsf T}(x_i - \bar x) = 0$，二次型与$s$无关，且当$s \to 0$时$\ell = c' - n \log s \to \infty$。
:::

::: solution exr:gmm-elbo-kl
这里 $F(q, \theta) = E \log Y$ 和
$$ E \, Y = \sum_{z} q(z) \frac{f(x, z; \theta)}{q(z)} = f(x; \theta) . $$
对数是凹函数，因此詹森不等式给出$E \log Y \le \log E \, Y = \ell(\theta)$。在等号成立的情况下，此方法需要使用@exr:exp-jensen-cases第3部分中的詹森不等式的严格形式：对于严格凹函数，等号成立当且仅当$Y$为常数。则$f(x, z; \theta) = c \, q(z)$对所有$z$成立，对$z$求和得到$c = f(x; \theta)$，且$q = f(\cdot \mid x; \theta)$。
:::

::: solution exr:gmm-label-switching
1. 对每个$\pi$都有$\pi f(x; \mu, \sigma^2) + (1 - \pi) f(x; \mu, \sigma^2) = f(x; \mu, \sigma^2)$。因此整段参数只给出一个密度，模型在该处不可识别，即使不计成分顺序也是如此。在这样的点上，数据无法估计$\pi$。
2. 平均值具有权重$\frac12, \frac12$，两个均值都是$\frac12(\mu_1 + \mu_2)$，两个方差都是$\frac12(\sigma_1^2 + \sigma_2^2)$。它的两个成分相同，因此是一个正态分布。对于等待时间，这是$\mathcal{N}(67.28, 40.44)$，其单个峰位于数据的谷底。返回$\theta$和$\theta^\sigma$的运行描述的是同一个拟合，所以在平均之前必须先匹配成分，例如按均值排序。
:::

::: solution exr:gmm-weights-lagrange
代入 $L = \sum_j N_j \log \pi_j - \lambda (\sum_j \pi_j - 1)$。则 $\partial L / \partial \pi_j = N_j / \pi_j - \lambda = 0$ 得到 $\pi_j = N_j / \lambda$，且约束条件给出 $\lambda = \sum_j N_j = n$。因此有 $\pi_j = N_j / n > 0$，且约束条件 $\pi_j \ge 0$ 成立。拉格朗日条件仅给出一个临界点。此处为最大值，因为 $\sum_j N_j \log \pi_j$ 在权重的凸集上是凹函数。通过 $\log u \le u - 1$ 的证明直接将 $\hat\pi$ 与所有其他点进行比较，因此无需导数或二阶检验。
:::

::: solution exr:gmm-fisher
1. $\nabla \ell(\theta') = \sum_z \nabla_\theta f(x, z; \theta') / f(x; \theta')$是有限个导数的和。函数$Q(\cdot \mid \theta')$在$\theta'$处的梯度是
$$ \sum_z f(z \mid x; \theta') \frac{\nabla_\theta f(x, z; \theta')}{f(x, z; \theta')} = \sum_z \frac{\nabla_\theta f(x, z; \theta')}{f(x; \theta')} , $$
相同的和。
2. 在内部极值点处，$Q(\cdot \mid \theta')$的梯度为 0，因此由第 1 部分得 $\nabla \ell(\theta') = 0$。
3. 根据第1部分，该步骤为$\theta_{t+1} = \theta_t + s \nabla \ell(\theta_t)$，对$\ell$进行梯度上升。
:::

::: solution exr:gmm-m-step-calculus
1. 由$P = \Sigma^{-1}$可知，$Q_j$中依赖于$\mu$和$P$的部分是$\frac12 \sum_i \gamma_{ij} \big( \log\det P - (x_i - \mu)^{\mathsf T} P (x_i - \mu) \big)$。$\mu$中的梯度为$\sum_i \gamma_{ij} P (x_i - \mu)$，在$\mu = \hat\mu_j$处为0。由$\partial \log\det P / \partial P = P^{-1}$和$\partial \operatorname{tr}(P A) / \partial P = A$可知，$P$中的梯度为$\frac12 \big( N_j P^{-1} - \sum_i \gamma_{ij} (x_i - \mu)(x_i - \mu)^{\mathsf T} \big)$，在$P^{-1} = \hat\Sigma_j$处为0。权重由@exr:gmm-weights-lagrange得出。
2. 写 $\phi(P) = -\log\det P + \operatorname{tr}(P S)$。在一条线上 $P + tA$，$-\log\det(P + tA) = -\log\det P - \sum_l \log(1 + t \nu_l)$，其中 $\nu_l$是 $P^{-1/2} A P^{-1/2}$的特征值，且在 $t$上是凸的。因此 $\phi$是凸的，对于集合中的任意 $P^*$和 $P$，有 $\phi(P) \ge \phi(P^*) + \operatorname{tr}\big( \nabla\phi(P^*) (P - P^*) \big)$。取 $P^* = \Sigma_\varepsilon^{-1}$。则 $\nabla\phi(P^*) = S - \Sigma_\varepsilon = -K$与 $K = U \operatorname{diag}(\max(\lambda_l, \varepsilon) - \lambda_l) U^{\mathsf T}$，后者是半正定的。$K$的每个对角元素除非满足 $\max(\lambda_l, \varepsilon) = \varepsilon$否则为 0，所以 $K (P^* - \varepsilon^{-1} I) = 0$。因此
$$ \phi(P) - \phi(P^*) \ge \operatorname{tr}\big( K (P^* - P) \big) = \operatorname{tr}\big( K (\varepsilon^{-1} I - P) \big) \ge 0 , $$
由于两个正半定矩阵乘积的迹至少为0，且对集合中的每一个$P$，$\varepsilon^{-1} I - P$都是正半定的。作为$g(\Sigma) = \phi(\Sigma^{-1})$，矩阵$\Sigma_\varepsilon$在集合上最小化$g$。
:::

::: solution exr:gmm-hard-unequal
1. 将$\gamma_{ij}$的分子和分母同时除以$\pi_c \exp(-d_{ic} / (2\sigma^2))$。每个含有$l \ne c$的项变为$(\pi_l / \pi_c) \exp(-(d_{il} - d_{ic}) / (2\sigma^2))$，仍趋于0，因为固定因子不会改变极限。
2. 当$\pi_1 e^{-\lVert x - \mu_1 \rVert^2 / (2\sigma^2)} = \pi_2 e^{-\lVert x - \mu_2 \rVert^2 / (2\sigma^2)}$时，$\gamma_1(x) = \frac12$，即$\lVert x - \mu_1 \rVert^2 - \lVert x - \mu_2 \rVert^2 = 2\sigma^2 \log(\pi_1 / \pi_2)$。取中点$c = \frac12(\mu_1 + \mu_2)$，左边为$2 (x - c)^{\mathsf T} (\mu_2 - \mu_1)$。所以该集合是超平面$(x - c)^{\mathsf T} u = \sigma^2 \log(\pi_1 / \pi_2) / \lVert \mu_2 - \mu_1 \rVert$，其中$u$是从$\mu_1$指向$\mu_2$的单位向量。当$\pi_1 > \pi_2$时，它向$\mu_2$移动，因此较重的成分占据更多空间。该偏移随$\sigma$趋于0。
:::

::: solution exr:gmm-missing-factor
1. 对于$i \in \mathcal{M}$，观测密度为$\int f(x_i) f(y \mid x_i) \, dy = f(x_i)$。因此似然函数为$\prod_i f(x_i; \mu_x, \sigma_{xx}) \prod_{i \in O} f(y_i \mid x_i; \alpha, \beta, \tau^2)$。从$(\mu_x, \sigma_{xx}, \alpha, \beta, \tau^2)$到五个矩的映射（其中$\mu_y = \alpha + \beta \mu_x$、$\sigma_{xy} = \beta \sigma_{xx}$和$\sigma_{yy} = \tau^2 + \beta^2 \sigma_{xx}$）是一一对应的，且两个因子没有共同的参数。第一个因子是正态样本，由$\bar x$和$\frac1n \sum_i d_i^2$使其达到最大。第二个因子是关于$O$的$n - m$个指标的正态线性模型，由最小二乘直线和$\tau^2 = \mathrm{RSS}_O / (n - m)$使其达到最大。
2. 这些是@thm:gmm-missing-normal在极限过程中的取值，因此EM算法收敛到最大似然估计。
3. $\hat\mu_y = 104.19$，相关系数为$\hat\sigma_{xy} / (\hat\sigma_{xx} \hat\sigma_{yy})^{1/2} = 0.8639$。
:::

::: solution exr:gmm-dlr-rate
由于 $M(\theta')$ 最大化 $Q(\cdot \mid \theta')$，$\nabla_1 Q(M(\theta'), \theta') = 0$ 对于 $\theta'$ 接近 $\theta^*$，其中 $\nabla_1$ 是第一个参数的梯度。在 $\theta^*$ 处求导，使用 $M(\theta^*) = \theta^*$：$\nabla_{11} Q \, J + \nabla_{12} Q = 0$，因此得到 $J = I_c^{-1} \nabla_{12} Q(\theta^* \mid \theta^*)$。将 $Q(\theta \mid \theta') = \ell(\theta) + H(\theta \mid \theta')$ 写成 @thm:gmm-em-ascent 证明中的形式。于是有 $\nabla_{12} Q = \nabla_{12} H$。由 @exr:gmm-fisher 且将 $H$ 替换为 $Q$，可得 $\nabla_1 H(\theta' \mid \theta') = \sum_z \nabla_\theta f(z \mid x; \theta') = 0$ 对所有 $\theta'$ 成立，对该恒等式的导数在 $(\theta^*, \theta^*)$ 处给出 $\nabla_{11} H + \nabla_{12} H = 0$。因此有 $\nabla_{12} Q = I_m$ 与 $I_m = -\nabla_{11} H(\theta^* \mid \theta^*)$，由于 $H(\cdot \mid \theta^*)$ 在 $\theta^*$ 处最大（由吉布斯不等式），该式为半正定。此外，$I_c = I_o + I_m$。因此有 $J = I_c^{-1} I_m = I - I_c^{-1} I_o$。矩阵 $J$ 与对称矩阵 $I_c^{-1/2} I_m I_c^{-1/2} = I - I_c^{-1/2} I_o I_c^{-1/2}$ 具有相同的特征值。第一种形式是半正定的，因此特征值至少为 0。第二种形式是 $I$ 减去一个正定矩阵，因此特征值小于 1。矩阵 $I_m$ 是在给定数据下潜在变量的费舍尔信息：即完整样本会增加的信息量。
:::

::: solution exr:gmm-wu
M 步在每一个 $\theta_t$处都有极值点，因此该序列存在。所有 $\theta_t$都位于紧集 $K = \{\ell \ge \ell(\theta_0)\}$中，依据 @thm:gmm-em-ascent，且 $\ell(\theta_t)$单调收敛至极限 $\ell^*$，该极限有限，因为 $\ell$在 $K$上连续。令 $\theta_{t_s} \to \bar\theta$。取一个进一步的子列，有 $\theta_{t_s + 1} \to \tilde\theta$在 $K$中。对每一个 $\theta$，有 $Q(\theta_{t_s + 1} \mid \theta_{t_s}) \ge Q(\theta \mid \theta_{t_s})$，由连续性可得 $Q(\tilde\theta \mid \bar\theta) \ge Q(\theta \mid \bar\theta)$：M 步映射是闭合的。由连续性得 $\ell(\tilde\theta) = \ell(\bar\theta) = \ell^*$。将 @thm:gmm-em-ascent应用于从 $\bar\theta$到 $\tilde\theta$的步骤：得 $0 = \ell(\tilde\theta) - \ell(\bar\theta) \ge Q(\tilde\theta \mid \bar\theta) - Q(\bar\theta \mid \bar\theta) \ge 0$。因此 $\bar\theta$也最大化 $Q(\cdot \mid \bar\theta)$，且由于 $\Theta$是开集，而 $f(x, z; \theta)$在 $\theta$处可微，根据 @exr:gmm-fisher的第2部分可知，$\bar\theta$是 $\ell$的一个临界点，且满足 $\ell(\bar\theta) = \ell^*$。
:::

::: solution exr:gmm-bic-faithful
程序打印出@sec:gmm-convergence表中各行的数值。对于$k = 3$，按平均等待时间计算的权重和均值分别为：在$(55.18, 4.56)$处为0.362，在$(79.19, 3.84)$处为0.324，在$(84.49, 1.89)$处为0.314。对于$k = 4$，它们分别为：在$(52.10, 4.52)$处为0.240，在$(72.48, 4.40)$处为0.327，在$(79.50, 2.98)$处为0.133，在$(84.63, 1.89)$处为0.300。等待时间分布较宽的长喷发成分（在$k = 2$处）会分裂为短等待后的喷发和长等待后的喷发。短喷发则保持在一起。
:::

::: solution exr:gmm-waits-bic
对数似然值分别为$-1210.49$、$-1157.54$、$-1156.28$和$-1150.34$，BIC值分别为2432.38、2343.59、2358.17和2363.39，因此$k = 2$的BIC值最小。在$k = 4$时，该规则去掉了20次运行中的3次。每次结束于$\ell = -1141.51$，权重分别为0.0636、0.2594、0.6736和0.0033，均值分别为49.52、55.96、80.59和108.00。方差分别为1.04、27.27、48.06和$10^{-6}$。最后一个成分对应最长等待时间108分钟，这种等待只出现一次。它的权重为$1/299 < 2/299$，方差达到下限：这正是@thm:gmm-unbounded第1部分中的尖峰。其BIC值为2345.72。把下限设为$10^{-7}$后，方差降到$10^{-7}$。这个尖峰只包含一个点，只有一个特征值，因此$\ell$增加$\frac12 \log 10 = 1.15$，BIC值下降$\log 10 = 2.30$至2343.41，低于$k = 2$时的值。若不用该规则，对$k$的选择将取决于下限。
:::

::: solution exr:gmm-penguins-doubt
按数据文件中的顺序，将342只完整的鸟从0开始编号。编号为72和130的鸟是阿德利企鹅，最大责任值分别为0.711和0.797。编号为277、282、304、306、328和338的鸟是奇鲁普企鹅，最大责任值分别为0.881、0.662、0.832、0.553、0.621和0.898。它们对gentoo聚类组的责任值保留三位有效数字后为0，因此疑虑在阿德利企鹅与奇鲁普企鹅之间。混合模型与k-means的调整兰德指数为0.8242。
:::

::: solution exr:gmm-auto-rate
程序得到
$$ J = \begin{pmatrix} 0.015075 & -7.0516 \\ -9.858 \cdot 10^{-6} & 0.009077 \end{pmatrix} , $$
特征值为 0.020937 和 0.003216，对应 $m / n = 0.015075$。$\beta$的误差在开始时为 $-3.58 \cdot 10^{-4}$，经过五步后分别为 $-6.02 \cdot 10^{-6}$、$-1.21 \cdot 10^{-7}$、$-2.52 \cdot 10^{-9}$、$-5.28 \cdot 10^{-11}$和$-1.11 \cdot 10^{-12}$。比值为 0.0168、0.0201、0.0208、0.0209 和 0.0209，且趋近于最大特征值。它超过 $m / n$，因为有孔的汽车较轻：它们的 $d_i$之和为 $-2807$，因此 $C$将截距与斜率耦合在一起。
:::

::: solution exr:gmm-lean-log
```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic.Linarith

theorem gmm_log_le_sub_one (x : ℝ) (hx : 0 < x) : Real.log x ≤ x - 1 :=
  Real.log_le_sub_one_of_pos hx

theorem gmm_log_le_sub_one' (x : ℝ) (hx : 0 < x) : Real.log x ≤ x - 1 := by
  have h := Real.add_one_le_exp (Real.log x)
  rw [Real.exp_log hx] at h
  linarith
```
第二个证明在$y + 1 \le e^y$处应用$y = \log x$，得到$\log x + 1 \le e^{\log x} = x$，而`linarith`将1移到另一边。结合$x = \pi_j / \hat\pi_j$，该不等式给出@thm:gmm-m-step的权重，结合$x = Y$则得到从Jensen到Gibbs的步骤。
:::
