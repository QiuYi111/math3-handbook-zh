---
title: 答案与解法
---

## 自测

::: answer chk:clf-opening
1. 它在400个训练肿瘤中犯了37个错误，因此正确识别了$363 / 400 = 0.9075$个。在测试集上，它正确识别了$156 / 169 = 0.923$个。
2. 它将每一个恶性肿瘤误判为良性，因此产生59个错误，错误率为0.349。
3. 在测试集上选出的阈值是贴合这一测试集的。于是它的测试误差成了训练误差，对于新肿瘤来说偏乐观。
:::

::: answer chk:clf-bayes
1. 在$x = 1.4236$处，两个项$\pi_k f_k(x)$相等，因此$p(x) = 1/2$。在$x = 0$处，$p(0) = 0.3 e^{-2} / (0.7 + 0.3 e^{-2}) = 0.0548$。
2. $p_k(x)$的和为1，所以最大值至少为$1/K$。因此$R^* = 1 - E[\max_k p_k(X)] \le 1 - 1/K$。
3. 用$c_0 = 3 c_1$，阈值是$c_0 / (c_0 + c_1) = 3/4$。
:::

::: answer chk:clf-lda
1. 每一对类别在一条线上取值相等。一般地，边界是从同一点出发的三条半直线。如果三个均值共线，则边界至多是两条平行线（如果中间类从不是概率最大的类，则只有一条）。
2. 两个均值给出20个数，两个协方差矩阵给出$2 \cdot 55 = 110$，一个先验给出1：共131个。LDA 需要$20 + 55 + 1 = 76$。
3. $w^T B w$和$w^T S_W w$都乘以$c^2$。所以只有$w_1$的方向被固定，其长度可以任选，例如取$w_1^T S_W w_1 = 1$。
:::

::: answer chk:clf-logistic
1. 几率是$0.8 / 0.2 = 4$，对数几率是$\log 4 = 1.386$。
2. 各类别在$\ell$中只通过项$y_i \eta_i$出现，而这些项关于$\beta$是线性的。它们的二阶导数为0。
3. 是的，以$(1, 1)$、$(1, 2)$、$(1, 3)$为行的矩阵具有满列秩。若$b$能分离，它将满足$b_0 + b_1 \le 0$、$b_0 + 2 b_1 \ge 0$和$b_0 + 3 b_1 \le 0$。第一式和第三式给出$b_0 + 2 b_1 \le 0$，因此$b_0 + 2 b_1 = 0$。再由$b_0 + b_1 = -b_1 \le 0$和$b_0 + 3 b_1 = b_1 \le 0$得$b_1 = 0$和$b_0 = 0$。不存在能分离的$b \ne 0$，因此适用@thm:clf-logistic-existence。
:::

::: answer chk:clf-irls
1. $p_i = 1/2$ 和 $w_i = 1/4$，所以 $z_i = 0 + (1 - 1/2) / (1/4) = 2$。
2. 沿分离方向，每个$p_i$都趋于$y_i$，因此梯度$X^T (y - p)$趋于0，而$|\beta|$不断增大。这种检验会在远离任何最大值的地方看到很小的梯度，因为最大值根本不存在。
3. 将每个元素的分子和分母都乘以$e^{-c}$。
:::

::: answer chk:clf-knn
1. 每个训练点到自身的距离为0，到其他点的距离为正数。因此，它自己的最近邻是自身，并属于自己的类别。
2. 每个点都被分到训练集中的多数类别；若出现平局，则由最近点的类别决定。
3. 在$0.05$与$2 \cdot 0.05 \cdot 0.95 = 0.095$之间。
:::

::: answer chk:clf-roc
1. 曲线从$(0, 0)$上升到$(0, 1)$，再延伸到$(1, 1)$，其 AUC 为 1。
2. 函数$e^s$是递增的，因此$e^{s_i} > e^c$当且仅当$s_i > c$，而且分数的顺序和并列关系不变。点$(F, T)$是同一个点。
3. 每个点都被称为正点。灵敏度为 1，特异度为 0。
:::

## 练习题

::: solution exr:clf-bayes-1d
当先验概率相等时，若$f_1(x) > f_0(x)$，类别 1 获胜，即$(x - b)^2 < (x - a)^2$，即$x > m = (a + b)/2$。一个类别 0 的点在超过$m$时出错，出错概率为$1 - \Phi((m - a)/s) = \Phi(-(b - a)/(2 s))$。一个类别 1 的点在低于$m$时出错，出错概率相同。当权重各为$1/2$时，$R^* = \Phi(-(b - a)/(2 s))$。
:::

::: solution exr:clf-logit
各 logit 分别是$\log (1/9) = -2.197$、$0$和$\log 99 = 4.595$。取$t = \log (p / (1 - p))$，得$\sigma(t) = 1 / (1 + (1 - p)/p) = p$。最后，$1 - \sigma(t) = e^{-t} / (1 + e^{-t}) = 1 / (e^t + 1) = \sigma(-t)$。
:::

::: solution exr:clf-sens-spec
灵敏度是$56 / 59 = 0.949$，特异度是$100 / 110 = 0.909$，错误率是$13 / 169 = 0.077$。良性肿瘤患者关心的是特异度：在 110 名这样的患者中，有 10 人收到假警报。
:::

::: hint exr:clf-penguins-two
共有 151 只阿德利企鹅和 68 只帽带企鹅，两种企鹅都有两种喙部测量数据。先把这两种测量值标准化。如果 IRLS 无法收敛，就用@thm:clf-logistic-existence检验这两个类别是否可分。
:::

::: solution exr:clf-cost-matrix
与@thm:clf-bayes-optimal的证明一样，$g$的期望成本是$\int \sum_k C_{k g(x)} \, p_k(x) f(x) \, dx$。在每一点$x$，当$g(x)$使$\sum_k C_{kl} \, p_k(x)$在$l$上取最小值时，被积函数最小。对于$K = 2$，令$c_0 = C_{01}$，并令$c_1 = C_{10}$。判为类别 1 的成本是$c_0 (1 - p(x))$，判为类别 0 的成本是$c_1 p(x)$，因此当$p(x) > c_0 / (c_0 + c_1)$时类别 1 获胜。
:::

::: solution exr:clf-concave
对数似然对$\beta$的依赖只通过$X \beta$。如果对某个$v \ne 0$有$X v = 0$，那么对所有$t$都有$\ell(\beta + t v) = \ell(\beta)$，因此$\ell$在一条直线上是常数，不是严格凹的。@eq:clf-loglik的每一项关于$\eta_i$都是严格凹的，所以$\eta \mapsto \ell$关于$\eta = X \beta$是严格凹的。如果$\hat\beta$是极大值点，那么每个极大值点都有相同的$X \beta = X \hat\beta$，所有极大值点组成的集合是$\hat\beta + \ker X$。
:::

::: solution exr:clf-softmax-hessian
点$i$的项是$\ell_i = \eta_{i y_i} - \log \sum_l e^{\eta_{il}}$。它关于$\eta_{ik}$的导数是$\mathbf{1}\{y_i = k\} - p_{ik}$，并且$\partial p_{ik} / \partial \eta_{il} = p_{ik} (\delta_{kl} - p_{il})$。由于$\partial \eta_{ik} / \partial \beta_k = x_i$，由链式法则可得梯度和各个分块。取$v = (v_1, \dots, v_K)$，令$a_k = x_i^T v_k$。点$i$给$-v^T \nabla^2 \ell \, v$加上一项
$$ \sum_{k, l} a_k \, p_{ik} (\delta_{kl} - p_{il}) \, a_l = \sum_k p_{ik} a_k^2 - \Big( \sum_k p_{ik} a_k \Big)^2 , $$
当$P(Y = k) = p_{ik}$时，$a_Y$的方差。它至少为 0。写成矩阵形式为$\operatorname{diag}(p) - p p^T = E[e_Y e_Y^T] - E[e_Y] E[e_Y]^T$，即$e_Y$的协方差矩阵。
:::

::: solution exr:clf-first-step-midpoint
最小二乘法的截距是$a = \bar r - \gamma^T \bar x$。这里$\bar r = 4 n_1 / n - 2 = 0$，且$\bar x = (\hat\mu_0 + \hat\mu_1) / 2$。因此，第一步在$\gamma^T \big( x - \frac12 (\hat\mu_0 + \hat\mu_1) \big) > 0$时判为类别 1。由@prop:clf-first-step和$S_W = (n - 2) \hat\Sigma$可知，斜率是$\gamma = c' \hat\Sigma^{-1} d$，其中$c' > 0$。所以规则是$w^T x - \frac12 (\hat\mu_1 + \hat\mu_0)^T w > 0$，其中$w = \hat\Sigma^{-1} d$。这就是@eq:clf-lda-odds的 LDA 规则，其中$\log (\hat\pi_1 / \hat\pi_0)$这一项在两类样本数相等时为 0。
:::

::: solution exr:clf-auc-small
各组按分数从高到低依次为：0.9（一个正样本）、0.8（一个正样本）、0.7（一个负样本）、0.6（两个正样本和一个负样本）、0.3（一个正样本）、0.2 和 0.1（负样本），其中$n_1 = 5$，$n_0 = 4$。曲线上升到$(0, 0.4)$，水平延伸到$(0.25, 0.4)$，再沿对角线到$(0.5, 0.8)$，上升到$(0.5, 1)$，再水平延伸到$(1, 1)$。各区域的面积分别为$0.1 + 0.15 + 0.25 + 0.25 = 0.75$。按点对计算，正样本的得分为$4, 4, 2.5, 2.5, 2$个负样本，总和为 15，并且$15 / 20 = 0.75$。
:::

::: hint exr:clf-digits-k
1-NN、3-NN 和 5-NN 的错误个数分别是 7、9 和 9。边界上的许多像素几乎总是 0。标准化时会把它们除以很小的标准差，于是那里的一点噪声就和数字的笔画一样重要了。
:::

::: hint exr:clf-ridge-path
取$\lambda = 0.1$为 1 和 10 时，IRLS 分别需要 11 步、9 步和 8 步；每次拟合在测试集上都产生 2 个错误。由于类别是分离的，当$\lambda$趋于 0 时，$|\beta|$无界增大。
:::

::: solution exr:clf-lean-sigmoid
Mathlib 中有这个恒等式：`Real.sigmoid_neg`。

```lean
import Mathlib.Analysis.SpecialFunctions.Sigmoid

theorem clf_sigmoid_neg (x : ℝ) : Real.sigmoid (-x) = 1 - Real.sigmoid x :=
  Real.sigmoid_neg x
```
:::

::: hint exr:clf-tumour-four
取前 10 个测量值时，测试错误数为 9、10、12 和 12。取全部 30 个测量值时，LDA 的错误数为 7，QDA 为 8，惩罚逻辑模型为 2。
:::

::: solution exr:clf-excess-risk
由@thm:clf-bayes-optimal的证明可知，$1 - R(g) = E[p_{g(X)}(X)]$，所以$R(g) - R^* = E[p_{g^*(X)}(X) - p_{g(X)}(X)]$。当$g = g^*$时，差值为 0。在两者不相同的地方，差值为$\max(p, 1 - p) - \min(p, 1 - p) = |2 p - 1|$。为证明第二个结论，假设$g(x) \ne g^*(x)$。那么$p(x)$和$\hat p(x)$位于$1/2$的两侧，或其中一个等于它，所以$|2 p - 1| = 2 |p - \tfrac12| \le 2 |p - \hat p|$。
:::

::: solution exr:clf-fisher-nearest-mean
取$w_j = L^{-T} v_j$时，有$w_j^T S_W w_j = v_j^T v_j = 1$，并且$\sum_j w_j w_j^T = L^{-T} \big( \sum_j v_j v_j^T \big) L^{-1} = L^{-T} L^{-1} = S_W^{-1}$。如果$\lambda_j = 0$，那么$0 = w_j^T B w_j = \sum_k n_k (w_j^T (\hat\mu_k - \bar x))^2$，所以对所有$k$都有$w_j^T \hat\mu_k = w_j^T \bar x$。先验概率相等时，LDA 最小化
$$ (x - \hat\mu_k)^T \hat\Sigma^{-1} (x - \hat\mu_k) = (n - K) \sum_j \big( w_j^T x - w_j^T \hat\mu_k \big)^2 . $$
含$\lambda_j = 0$的项与$k$无关。至多$K - 1$个特征值为正，因此前$K - 1$个坐标起决定作用。
:::

::: solution exr:clf-separation-limits
设计行是$(1, -1)$、$(1, 0)$、$(1, 0)$、$(1, 1)$。向量$b = (0, 1)$在类别 0 上给出$x_i^T b = -1, 0$，在类别 1 上给出$0, 1$，因此它能分离两类，并在两点$x = 0$处取等号。$x = 0$处的两个点有相同的$\eta = \beta_0$，且分属两类，所以它们对应的项之和等于$\log \sigma(\beta_0) + \log (1 - \sigma(\beta_0)) \le -2 \log 2$。因此$\ell \le -2 \log 2$。沿$\beta = (0, t)$，另外两项趋于 0，和趋于$-2 \log 2$。由@thm:clf-logistic-existence可知，不存在极大值点。没有$b$能完全分离：两个点$x = 0$在类别 0 中需要$b_0 < 0$，在类别 1 中需要$b_0 > 0$。如果$b$能完全分离，则当$t \to \infty$时每一项$-\log (1 + e^{-t s_i x_i^T b})$趋于 0，并且总有$\ell < 0$，所以$\sup \ell = 0$。
:::

::: solution exr:clf-auc-ranks
一个分数的秩是比它小的分数个数加上$(t + 1)/2$，其中$t$是等于该分数的分数个数（包括它自己）。对一个正样本 $i$，把这些计数分成负样本和正样本两部分。负样本部分给出$N_i = \#\{\text{negatives below}\} + \frac12 \#\{\text{negatives tied}\}$，把各个$N_i$相加，得到@eq:clf-auc的配对数$n_0 n_1 \cdot \mathrm{AUC}$。正样本部分给出$i$在正样本中的秩，这些秩的和是$n_1 (n_1 + 1)/2$。
:::

::: solution exr:clf-cover-hart
令$m = \min(p, 1 - p) \le 1/2$，于是$R^* = E[m]$，且$2 p (1 - p) = 2 m (1 - m)$。因为$1 - m \ge 1/2$，所以$2 m (1 - m) \ge m$，由此得$R^* \le R_{\mathrm{NN}}$。函数$m \mapsto 2 m (1 - m)$是凹的，由 Jensen 不等式得$E[2 m (1 - m)] \le 2 E[m] (1 - E[m])$。设有$K$个类别，令$r = 1 - \max_k p_k$，则$R^* = E[r]$。其余$K - 1$个后验概率之和为$r$，由柯西-施瓦茨不等式，它们的平方和至少为$r^2 / (K - 1)$。因此$1 - \sum_k p_k^2 \le 1 - (1 - r)^2 - r^2 / (K - 1) = 2 r - K r^2 / (K - 1)$。它关于$r$是凹的，由 Jensen 不等式得$R_{\mathrm{NN}} \le R^* (2 - K R^* / (K - 1))$。
:::

::: solution exr:clf-albert-anderson
取$n \times r$矩阵$X_1$的各列作为$X$的列空间的一组基。每个$X \beta$都等于某个$\gamma$下的$X_1 \gamma$，而且$\ell(\beta)$只依赖于$\gamma$。一个$b$，当且仅当存在$X_1 \gamma = X b$，使$\gamma \ne 0$对$X_1$成立时，它满足$X b \ne 0$时正好分离两类。由于$X_1$列满秩，所以对它可以应用@thm:clf-logistic-existence。它恰好在没有这样的$b$时给出极大值点$\hat\gamma$，并且$\hat\gamma$是唯一的。于是$\ell$的极大值点就是满足$X \beta = X_1 \hat\gamma$的那些$\beta$，即集合$\hat\beta + \ker X$。
:::
